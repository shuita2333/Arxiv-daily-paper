# 📦 其他研究 | 2026年12月01日

> 本类共 **485** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

---

### 201. [QuoRem: One Quotient-Remainder Parent for Temporal Precision Switching in Diffusion Transformers](https://arxiv.org/abs/2611.36084)

**<font color=#1a73e8>作者：</font>** Junzhao Huang, Tai Yu, Yiming Zhou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion transformers (DiTs) process thousands of image tokens per step, so speedup requires quantizing both weights and activations for integer Tensor Cores. Static W8A8 caps speedup, while static W4A4 degrades layout and detail. Switching between W8A8 and W4A4 across steps combines 8-bit fidelity with 4-bit speed, yet existing methods hold two separate models in memory, shift 4-bit weights negative via naive bit-slicing, leave token-shared activation shifts uncentered, or use rigid one-way schedules. We present QuoRem, a single-parent framework that runs W8A8 and adapter-free W4A4 from one checkpoint at 1.00 byte per weight (B/w). Offline, an offset quotient-remainder decomposition splits each 8-bit weight losslessly into a nearly unbiased 4-bit quotient plane ($\mathbf{Q}$) and a 4-bit remainder plane ($\mathbf{R}$). Online, 4-bit steps subtract the shared token mean before quantization and restore it via one vector-matrix product across $(\mathbf{Q}, \mathbf{R})$ without low-rank branches. Along the trajectory, a one-pass Waterline profiler models early layout drift and late detail loss to unify one-switch and multi-phase schedules, while PlaneFold folds weight planes in place only at switches with negligible overhead. Across four DiT backbones, QuoRem halves the GPU memory of dual-checkpoint baselines, reaches up to $2.18\times$ speedup over BF16 with half the steps in 4-bit, and sets the best Pareto frontier of speed and fidelity.

---


### 202. [LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction](https://arxiv.org/abs/2611.36088)

**<font color=#1a73e8>作者：</font>** Jiaming Wang, Yufei Chen, Jiangtao Wu 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Short-term visual quality and action following offer limited evidence of whether an interactive world model remains reliable during extended use. We introduce LongWM-Bench, a benchmark of 300 tasks with target rollout durations of 60-180 seconds. Two task suites evaluate sustained control and revisit memory through combined inputs, repeated changes in control, and six families of trajectories with delayed and repeated revisits. We combine automatic visual and motion measurements with checklists tailored to each scene to assess visual quality, temporal consistency, revisit retention, physical and causal validity, and camera responses to actions. Evaluating 12 interactive world models reveals distinct capability profiles: models with similar appearance consistency differ substantially in revisit retention, while accurate camera responses can coexist with weak physical and causal validity. Coherent scene evolution remains a common weakness in our evaluation. These findings highlight the need to evaluate whether generated worlds remain controllable, retain previously observed content, and evolve coherently throughout interaction.

---


### 203. [Prominence and Boundary Strength Modulation in Speech Synthesis](https://arxiv.org/abs/2611.36104)

**<font color=#1a73e8>作者：</font>** Pauline Mas, Kévin Vythelingum, Jonathan Chevelu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In Text-to-Speech synthesis (TTS), the prediction and control of prosody from text is a difficult challenge. Previous studies have shown that prosodic annotations from an oracle benefit TTS models, improve their prosodic rendering as well as their controllability, and can be predicted solely from text. In this paper, we investigate different strategies of prosodic modulation and control in a FastSpeech2 architecture, using prominence and boundary strength as representation. We compare the performance of several prosody-informed TTS systems, trained with internal continuous predictors and/or data-driven labels, on a French audiobook dataset. Their controllability is tested by providing them with external prosodic guidance. Labelbased systems exhibit the best controllability in our experiments, while prosody-awareness especially improves boundary strength modulation.

---


### 204. [UFU-Do53-EXF and UFU-DoH-EXF: Datasets for DNS Exfiltration Detection](https://arxiv.org/abs/2611.36105)

**<font color=#1a73e8>作者：</font>** Cristiano Lopes Martins Borges, Rodrigo Sanches Miani  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Data exfiltration through the Domain Name System (DNS) remains a relevant cybersecurity challenge, as DNS is an essential network service that can be misused as a covert channel for unauthorized data transfer. This paper introduces two complementary datasets, UFU-Do53-EXF and UFU-DoH-EXF, designed to support the study of data exfiltration in conventional DNS over port 53 and DNS over HTTPS. The proposed methodology combines controlled generation of benign and malicious traffic, PCAP packet captures, a reproducible PCAP-to-Flow processing pipeline, and protocol-specific feature extraction. After normalization, UFU-Do53-EXF comprises 5,351,064 samples, whereas UFU-DoH-EXF comprises 1,048,575 TCP/443 flows. Together, the datasets support the analysis of exfiltration behavior in both clear-text and encrypted DNS traffic. Supervised baseline evaluations using widely adopted machine learning classifiers indicate that the proposed representations are consistent and capture discriminative patterns for distinguishing benign traffic from exfiltration activity.

---


### 205. [When Data Selection Pays for Itself: Fixed-Budget Value, Evidence, and What to Test Next](https://arxiv.org/abs/2611.36110)

**<font color=#1a73e8>作者：</font>** Yuxiang Luo, Zhengxuan Zhang, Chen Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Selection already improves the data a model trains on, and the improvements are not one kind of gain. Deduplication and coverage, quality and diversity, and target relevance remove different examples, pay for the decision in different places, and leave different objects to reuse. A retained fraction of the pool does not say which of those gains was bought. Once the cost of choosing the data shares a budget with training, the same budget also changes which data are worth choosing, so subtracting a selector's cost from a subset chosen in advance is only one of the decisions. Deduplication that counts its overhead, compute-constrained comparisons, and selectors that update during training already locate pieces of this map. The practical value of a plan is the performance it attains under a stated total budget and a stated reuse condition: where the gain comes from, where the cost is paid, what can be reused, and which change of model, target, pool, or stage triggers a re-check.

---


### 206. [HotSpotter to HardSpotter: Animal Re-Identification from Local Matches Above Chance](https://arxiv.org/abs/2611.36112)

**<font color=#1a73e8>作者：</font>** Fedor Zolotarev, Aleksandr Algasov, Ekaterina Nepovinnykh 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Re-identifying individual animals from photographs underpins population estimation and the management of threatened species, but it is also quite difficult due to challenging imaging conditions, long term changes and subtle differences that distinguish individuals. A major obstacle is ground truth, since labeling a dataset is the very task that needs to be automated. Earlier methods, such as HotSpotter, required little prelabeled data, matching generic local features, with results easily visualized. More recent and more accurate end-to-end multispecies models, such as MiewID and MegaDescriptor, are trained on extensive labeled training data, relying on zero-shot transfer for new, unlabeled species, while sacrificing interpretability. We propose HardSpotter, a local feature method that closes the accuracy gap without labels and is inherently interpretable. Working with generic HesAffNet features and HardNet8 descriptors the key question is how to separate true inter-image matches from coincidences. Using a gallery of descriptors for each species, HardSpotter does this by fitting a normalizing flow that maps the descriptors invertibly to an approximately-normal distribution; the chance level of a match then follows easily. Matching features are also compared using DINOv3 local tokens to ensure that they come from the same body part. The aggregate matching score of an image pair is a simple sum over its accepted matches. Despite requiring no labeled individual ids, HardSpotter achieves substantially higher mean top-1 accuracy on WildlifeDatasets, a suite of 29 animal re-identification datasets, than all tested supervised and unsupervised methods, with the sole exception of the recent, supervised WildFusion, which HardSpotter trails by less than 1%.

---


### 207. [Greedy Resource Allocation for Online Estimation of Independent Bernoulli Processes](https://arxiv.org/abs/2611.36123)

**<font color=#1a73e8>作者：</font>** Yash Satsangi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We consider the problem in which an agent must select informative observations under resource constraints to continuously monitor a set of hidden variables in an online setting. Existing approaches model this problem as a partially observable Markov decision process and use planning methods to solve it. However, these approaches assume either a model of the world or a simulator, and they do not characterize the optimal policy for learning online. To this end, we abstract the problem to the simple case of estimating the parameters of n independent Bernoulli distributions when, at each time step, the agent observes only the outcome it chooses. We show that minimizing the cumulative mean squared error is equivalent to maximizing a cumulative reward that we derive, and our main result shows that long-term reasoning is not required: the policy that is greedy with respect to this reward is optimal. Since the reward depends on the unknown parameters, we build on this result to develop an upper-confidence-bound (UCB) policy and bound, at each round, the gap between the reward of its action and that of the greedy action. Experiments show that the UCB policy and epsilon-greedy both outperform random and round-robin selection

---


### 208. [Randomized Manifold Smoothing for Formal Robustness to Semantic Perturbations](https://arxiv.org/abs/2611.36126)

**<font color=#1a73e8>作者：</font>** Daniya Niazi, Alaa Anani, Bernt Schiele 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Model predictions can be sensitive to small, unrelated variations in the input, which questions the reliability of the model. Randomized smoothing provides robustness guarantees against small, adversarial perturbations, giving a certifiably robust predictor for such perturbations. However, these perturbations are applied across all directions of the ambient space, irrespective of the underlying data manifold. Consequently, its guarantees largely cover perturbations of the input that are not seen in reality rather than semantically meaningful variations in the data. To address this, we introduce \textbf{Randomized Manifold Smoothing}, which adapts the smoothing distribution to local data geometry by shaping Gaussian perturbations along principal directions of a locally estimated subspace. This yields anisotropic certificates over locally supported variations while retaining the statistical certification machinery of randomized smoothing. We evaluate manifold smoothing across image classification, semantic segmentation, interpretable concept representations, and vision-language retrieval tasks, including semantic distribution shifts. Across these settings, we show that manifold smoothing consistently preserves task performance while providing stronger robustness guarantees along semantically meaningful perturbations compared to standard randomized smoothing in high-dimensional data and representation spaces.

---


### 209. [Beyond Graph Information Bottleneck: Creating Bimodal Edge Score Distributions for GNN Explanation](https://arxiv.org/abs/2611.36137)

**<font color=#1a73e8>作者：</font>** Taewook Ham, Cheonwoo Lee, Myeong Kong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-hoc explanation for graph neural networks(GNNs) aims to interpret their predictions by identifying the subgraphs most responsible for a decision. Since discrete subgraphs are not differentiable, existing explainers produce continuous edge-importance scores as output, often yielding blurry, mixed score distributions. The main challenge is the absence of edgelevel ground-truth labels, as only the predictions of GNNs are provided as training data. We present BEEP, Bimodal Edge Explanation via Polarization, which converts weak predictionpreserving signals into explicit edge supervision during training. As a result, it markedly improves explanation accuracy while sharply polarizing edges into important versus unimportant ones. We demonstrate that BEEP creates improved shapes of score distributions compared with strong baselines, resulting in more separable explanatory subgraphs. Experiments on four benchmarks show that BEEP improves the accuracy of edge-level explanations over state-of-the-art baselines. To ensure reproducibility, our code is available at this https URL.

---


### 210. [Variational Mode Decomposition as Weighted Fuzzy $c$-Means](https://arxiv.org/abs/2611.36138)

**<font color=#1a73e8>作者：</font>** Yuya Ohmichi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Variational mode decomposition (VMD) decomposes a signal into modes of small bandwidth and is usually computed by the alternating direction method of multipliers (ADMM). We show that its constrained variational problem is equivalent to weighted fuzzy $c$-means (FCM) with weighting exponent $m = 2$, with frequencies as data points and the power spectrum as their weights. Its quadratic-penalty form corresponds to FCM with a noise cluster at distance $\delta = 1/\sqrt{2\alpha}$, where $\alpha$ is the penalty factor. The ADMM fixed-point conditions coincide with the corresponding FCM membership and center conditions. In the constrained form, these conditions are independent of $\alpha$ and the dual-ascent parameter. The resulting FCM-based algorithm updates only the center frequencies during iteration, requires no dual-ascent parameter and requires $\alpha$ only in the quadratic-penalty form. We extend the equivalence to multivariate VMD (MVMD) and two-dimensional VMD, with conjugate frequency pairs as data points in the latter. For successive MVMD (SMVMD), we derive an FCM-based algorithm using FCM memberships to express the optimal mode for a fixed center at each extraction step. For both MVMD and SMVMD, the computational cost per iteration of the FCM-based algorithm is independent of the number of channels. In experiments with synthetic data, the FCM-based algorithms achieved results comparable to those of ADMM with fewer iterations and shorter computing times. This equivalence provides a basis for applying the theory and methods developed for FCM to VMD.

---


### 211. [Single-Photon Autofocus](https://arxiv.org/abs/2611.36144)

**<font color=#1a73e8>作者：</font>** Sachin Shah, Levi Burner, Christopher A. Metzler  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This work introduces and demonstrates a framework for autofocus with single-photon, binary images. In combination with a highly sensitive single-photon avalanche diode (SPAD) camera, our approach successfully focuses on objects moving upwards of 700k pixels per second in normal office lighting conditions. As light levels decrease towards darkness, our approach remains fast, allowing autofocus in 5 ms in lighting equivalent to a full moon's illumination.
Our theory is based on a curious observation---on single-photon frames, conventional contrast metrics often produce inverted focus curves. That is, metrics which are normally maximized when the image is in focus are instead minimized. By considering the Poisson statistics of photon arrival, we explain this behavior and derive when this inversion occurs for the commonly used pixel variance focus metric; show that, as a result of pile-up, simply averaging the photon count serves as an effective SPAD focus metric; and validate the predictions with in-lab experiments.

---


### 212. [VGGT-$μ$: Lightweight Relative Pose Regression at Scale](https://arxiv.org/abs/2611.36151)

**<font color=#1a73e8>作者：</font>** Ludvig Dillén, David Nordström, Xinyue Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Estimating camera poses from a set of images is a core problem in 3D vision. Feed-forward reconstruction models, such as VGGT, tackle this problem by jointly predicting camera poses and depth maps in a single forward pass. While powerful, these models' runtime and memory requirements grow rapidly with the number of input images. In practice, many applications, such as visual localization and odometry, require only camera poses. Thus, we propose VGGT-$\mu$, a lightweight recurrent model that replaces feed-forward reconstruction with feed-forward pose regression, scaling to thousands of images thanks to low-resolution input, low parameter count, and no depth prediction. With only 120M parameters, VGGT-$\mu$ rivals its bigger brother, VGGT-$\Omega$, on pose benchmarks. Relying on relative pose regression, VGGT-$\mu$ handles disconnected view graphs while providing metric poses and information matrices for anisotropic pose averaging. For example, VGGT-$\mu$ reconstructs 1,500 frames in 4 seconds using 9 GiB of VRAM, whereas VGGT-$\Omega$ runs out of memory and $\pi^3$ is less accurate despite requiring 18 minutes and 79 GiB. Code and model weights at this https URL}{this https URL.

---


### 213. [Fewer Steps, Better Plans: Sampling Variance in Flow-Matching Navigation World Models](https://arxiv.org/abs/2611.36153)

**<font color=#1a73e8>作者：</font>** Po-Heng Chen, Maks Ovsjanikov, Leonidas Guibas 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Navigation world models use one backbone and one dense multi-step sampler both to generate future frames and to rank candidate plans. We ask whether planning needs the capacity and integration accuracy that generation does. To answer this within one training run, we train MatNWM, whose feed-forward layers nest four granularities, alongside an identically trained monolithic baseline. Using MatNWM as a controlled probe, we find that the two tasks have asymmetric demands. Visual realism requires full granularity and many neural function evaluations (NFEs). In contrast, planning ranks candidates by expected outcome, meaning low-variance cost estimates are required rather than sharp samples. We trace this difference to the optimizer's curse: selecting the best of many noisy single-rollout scores rewards favorable noise. While a single NFE collapses to the conditional mean and distorts sharp turns, we show that averaging two 2-NFE rollouts balances both effects, and coarse Euler integration provides stable cost estimates without retraining. To this end, few-step Euler alone makes 49-NFE planning $11.6\times$ faster with no loss in accuracy. Utilizing MatNWM's smallest granularity further raises this speedup to $15.4\times$, while realistic future predictions can still be generated with MatNWM at full granularity. We plan to release the model weights and source code.

---


### 214. [PixLUT: Nanosecond ImageNet Classification with LUT-based Convolutional Architectures on Pure FPGA Fabric](https://arxiv.org/abs/2611.36160)

**<font color=#1a73e8>作者：</font>** Hans Farrell Soegeng, Sarthak Ketanbhai Modi, Thomas Peyrin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Low-latency, high-throughput vision inference has become increasingly important for real-time applications. FPGAs target this regime. When every neuron is mapped onto the lookup tables (LUTs) that form the FPGA's native logic, a fully unrolled network runs with massive parallelism, nanosecond latency and low power. However, such fully unrolled LUT-based networks have been limited to flat architectures (multilayer perceptrons and tree ensembles over a flattened input) without the spatial understanding that convolutions provide. In this work, we present PixLUT, a convolutional network that is fully unrolled on pure FPGA fabric, with no DSPs, block RAM or multipliers, and trained end to end with differentiable LUT neurons whose inputs are selected through structured sparsity. Averaged over three seeds, PixLUT achieves 74.9% top-1 accuracy on CIFAR-10, 48.6% on CIFAR-100, 27.2% on Tiny ImageNet and 11.1% on ImageNet-1k (32x32), classifying one image per clock at 200-204 MHz with 59-75 ns latency. To the best of our knowledge, this is the first convolutional network built entirely from native FPGA logic and fully unrolled at one image per clock to scale up to ImageNet-1k, routed on a single FPGA.

---


### 215. [StereoHand: Geometry-Aware Hand Motion Reconstruction from Egocentric Stereo Videos](https://arxiv.org/abs/2611.36203)

**<font color=#1a73e8>作者：</font>** Kerui Ren, Linning Xu, Tenghui Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering metric world-space hand motion from egocentric video provides essential geometric demonstrations for embodied learning. Monocular approaches achieve plausible 2D alignment but incur centimeter-scale errors in absolute 3D position, whereas calibrated stereo remains vulnerable to camera tracking drift that corrupts world-space trajectories. To overcome both limitations, we present StereoHand, a unified framework that jointly resolves metric hand localization and stereo camera tracking through a shared geometric foundation model. Specifically, we fuse geometric and stereo foundation features through cross-view alignment and reliability gating to regress MANO parameters in metric camera coordinates. Simultaneously, dense matching descriptors from the same geometric backbone drive a stereo SLAM backend, constraining local rig bundle adjustment and a global keyframe graph with cross-view and temporal correspondences. Across in-domain and out-of-domain benchmarks, StereoHand reduces Abs-MPJPE from 161.05 mm for ACE-Ego-Hand to 16.24 mm on GenHumanEgo and lowers ATE RMSE by 90.3% relative to stereo DROID-SLAM on EgoSuite. Ultimately, by coupling feed-forward geometric priors with explicit stereo constraints, StereoHand delivers accurate, globally consistent hand trajectories for embodied learning.

---


### 216. [Fast Weights Recurrent Transformer](https://arxiv.org/abs/2611.36210)

**<font color=#1a73e8>作者：</font>** Ivan Anokhin, Daria Yasafova, Tianyu Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The key--value (KV) cache of softmax attention can be viewed as a nonlinear fast-weight network, yet standard sliding-window caching updates it through first-in-first-out (FIFO) replacement. By dropping the requirement for sequence-parallel training, we build on recurrent Transformers and replace FIFO updates with sparse, content-dependent gated refinement of a fixed-size KV memory. On FineWeb, learned refinement reduces validation loss significantly relative to FIFO-based recurrent Transformers at tested memory sizes up to 128 entries. On associative-recall and needle-in-a-haystack tasks, it learns faster and supports successful retrieval in settings where FIFO-based baselines fail, respectively.

---


### 217. [Easy Peeler: Towards Efficient Modular Medical Image Registration](https://arxiv.org/abs/2611.36211)

**<font color=#1a73e8>作者：</font>** Xi Jia, Fuping Wu, Rima Mustafa 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deformable image registration estimates dense spatial correspondences between images and underpins longitudinal analysis, multimodal image fusion, atlas construction, population studies, treatment planning and image-guided intervention. Despite its broad utility, developing specialised registration solutions remains challenging because performance depends strongly on anatomy, imaging modality, dataset characteristics and available computational resources.
We introduce Easy Peeler, a modular image registration framework that decouples image representation from deformation estimation. Easy Peeler combines a fixed pretrained visual encoder with a lightweight transition--decoder that adapts extracted features for dense deformation prediction, eliminating the need to learn task-specific visual representations from scratch.
Across ten public biomedical image registration datasets spanning multiple anatomies, modalities and dimensionalities, Easy Peeler matched or exceeded widely used learning-based baselines while reducing training compute in most settings. These results demonstrate that pretrained visual representations can serve as a reusable foundation for dense correspondence, enabling efficient adaptation across heterogeneous registration tasks.
We release Easy Peeler as an open and reproducible framework designed to make high-performance medical image registration more accessible. By reducing task-specific training requirements and supporting the reuse of pretrained representations, Easy Peeler provides a practical approach to efficient and modular registration across biomedical imaging applications.

---


### 218. [InfoSceneBench: Benchmarking Joint Constraint Satisfaction in Information-Rich Image Generation](https://arxiv.org/abs/2611.36216)

**<font color=#1a73e8>作者：</font>** Li-Ang Xu, Xian-Ling Mao, Rong-Cheng Tu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating information-rich images---such as posters, flowcharts, and technical diagrams---requires text-to-image models to render specified text accurately, bind visual attributes to the intended elements, follow prescribed layouts, and ensure that labels, values, and other scene elements preserve their intended associations and logical relationships. Existing benchmarks typically assess text rendering separately from attribute binding and layout, while more comprehensive assessments have largely focused on specific domains, such as commercial design. However, whether models can jointly satisfy these requirements across diverse information-rich scenes remains insufficiently evaluated. To address this gap, we introduce \textbf{InfoSceneBench}, a benchmark comprising 1,260 prompts across six scene families, 31 subcategories, and three difficulty levels, with each prompt combining requirements for text, visual attributes, layout, and information relationships. We further equip InfoSceneBench with \textbf{InfoScene-Eval}, a four-dimensional evaluation framework assessing text rendering, attribute binding, layout control, and semantic-functional consistency through OCR-based text matching, targeted visual verification, and independent holistic assessment. Experiments with 16 generation configurations reveal distinct capability profiles across the four dimensions and lower performance at higher difficulty levels. On 385 human-annotated images, InfoScene-Eval achieves a Spearman correlation of 0.856 with human judgments. The benchmark dataset and evaluation code are provided in the supplementary material.

---


### 219. [Context-Aware Trust Management for Autonomous Networks: A Modular Framework toward 6G](https://arxiv.org/abs/2611.36221)

**<font color=#1a73e8>作者：</font>** Daniel Cho, Loay Abdelrazek, Rim El Malki  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Networks are evolving toward autonomous operation: closed automation loops, increasing levels of autonomy, and, in the 6G era, AI-native network functions (NFs) that configure, heal, and optimize themselves with minimal human involvement. Static, identity-based security decisions are no longer sufficient: an autonomous network can only act as fast and as safely as the trust it places in its own functions, services, and data, so trust must be evaluated continuously, per context, and adapted over time, in line with zero-trust continuous evaluation. This paper presents a modular framework for context-aware trust management (TM) in autonomous networks. We define context for the radio access network (RAN) domain, instantiated on cloud-native distributed and central units (DUs/CUs), identifying two context categories, asset context and services context, the latter subdivided into 3GPP services (the F1, E1, and Xn interfaces and their procedures) and non-3GPP application support services. We identify the required components, namely context metrics aggregation, trust calculation, trust level thresholding, response strategies, and a knowledge base, and formalize them as an ontology in the form of an explicit graph of components and data flows. A simple trust evaluation model makes the framework actionable: per-context trust scores are computed as weighted aggregations of normalized security metrics, combined into an overall NF score, and compared against a dynamic trust level threshold that adapts to performance indicators, impact and risk assessments, and historical scores. We describe the sequence flow and three deployment options: centralized in a security orchestrator, distributed across NFs, and realized as an O-RAN rApp/xApp suite feeding the closed automation loops. The framework complements existing security controls and enables granular, context-dependent decisions, from 5G toward 6G.

---


### 220. [On the Low Rank Theory of Data Shapley: A Kernel Perspective](https://arxiv.org/abs/2611.36228)

**<font color=#1a73e8>作者：</font>** Donghwan Rho, Seungcheol Shin, Myungjoo Kang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data Shapley offers a principled framework for data valuation, but remains costly to compute at scale. Although FreeShap avoids repeated model fine-tuning through kernel regression, evaluating many sampled coalitions remains computationally demanding. Low-rank kernel approximation offers a natural acceleration strategy, but its effect on individual Data Shapley values is poorly understood. We investigate how kernel approximation relates to prediction and Data Shapley. Our analysis shows that kernel approximation error controls errors in individual Data Shapley values, whereas predictive agreement alone does not guarantee Shapley agreement. Together with our experiments, these results indicate that eigendecomposition is more reliable than Nyström approximation for Data Shapley. Guided by this analysis, we propose LRFShap, which accelerates coalition evaluation using shared low-dimensional kernel features. Across three downstream tasks, LRFShap achieves performance comparable to FreeShap at suitable ranks, with speedups of up to 22x on data selection. Our code is available at this https URL.

---


### 221. [Do Segmentation Encoders Learn Diagnostic Representations? A Skin-Lesion Classification Study](https://arxiv.org/abs/2611.36242)

**<font color=#1a73e8>作者：</font>** Javier Guinea-Pérez, Alessandro Ceressi, Anaida Fernández García 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Promptable segmentation foundation models transfer well across segmentation tasks, but their usefulness as image-level diagnostic representations remains unclear. We evaluate whether SAM2/Hiera-based encoders can serve as frozen embeddings for skin-lesion classification. The original SAM2 encoder and a medically fine-tuned MedSAM2 encoder are compared with DINOv2 across multiple dermatology datasets using a common frozen-feature protocol and lightweight downstream classifiers. SAM2-derived embeddings transfer partially to diagnosis, and the medically fine-tuned MedSAM2 improves over the original SAM2 encoder on average. However, DINOv2 achieves the strongest average macro-F1 and obtains the highest point estimate on all evaluated datasets. These results suggest that medical segmentation fine-tuning can improve representation transfer, but segmentation-oriented pretraining does not necessarily yield the most discriminative embeddings for skin-lesion classification.

---


### 222. [Partition-Invariant Federated Class-Incremental Learning via Closed-Form Aggregation of Sufficient Statistics](https://arxiv.org/abs/2611.36249)

**<font color=#1a73e8>作者：</font>** Alejandro Dopico-Castro, Oscar Fontenla-Romero, Bertha Guijarro-Berdiñas 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated Class-Incremental Learning (FedCIL) requires a model to recognize an expanding set of visual categories while its training data remain distributed across clients that cannot share them. Most existing methods treat this as an iterative optimization problem, repeatedly fine-tuning the network and averaging updates whenever new classes appear, which is costly and makes the global model sensitive to the client data distribution. Strong pretrained visual representations raise a more basic question: if such a representation is kept fixed, does learning the classifier still require iterative federated optimization? We show that it does not. With fixed features, classifier learning becomes a closed-form statistical estimation problem: clients share compact summaries of their data instead of gradients, and the server combines them into the same classifier that centralized training on that data would produce. A separate difficulty is specific to the incremental setting: classifiers of newly introduced classes receive no evidence from previously learned ones. We address it with a replay of stored feature embeddings coordinated across clients, without storing or transmitting raw images. We instantiate both ideas in FedIAL, a Federated and Incremental Analytic class Learning algorithm. On CIFAR-100 and TinyImageNet, FedIAL improves final accuracy by 5.6 and 13.8 points over the strongest baseline, with a single synchronization cycle per task and over 90% less energy than generative-replay methods. On the domain-shifted ImageNet-R, a single, bounded adaptation of the representation before incremental learning recovers nearly all the accuracy of continuous adaptation (72.00 vs. 72.20) at a quarter of the energy.

---


### 223. [One Adapter, One Pass: Are Modular Adapters Necessary for Class-Incremental Learning?](https://arxiv.org/abs/2611.36251)

**<font color=#1a73e8>作者：</font>** Alejandro Dopico-Castro, Oscar Fontenla-Romero, Bertha Guijarro-Berdiñas 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pre-trained models ease class-incremental learning, in which new classes must be learned over time without forgetting previous ones, since a frozen backbone can be complemented with a lightweight adapter and an analytic classifier. However, if the adapter keeps learning, the statistics stored by the classifier become obsolete, and a growing trend instead isolates knowledge in additional adapters. In this work, we question whether multiple adapters are necessary. We show that a substantial part of the forgetting of a single adapter that keeps learning stems from classifier obsolescence rather than from a loss of representation quality. Once this obsolescence is corrected through closed-form drift compensation and feature distillation, a single adapter outperforms multi-adapter methods on all three benchmarks, with one forward pass instead of one per task and about 11x less energy consumption. Finally, a controlled study shows that isolating knowledge in separate adapters only helps when tasks are clearly distinct; otherwise, even ideal isolation suffers from classifier obsolescence, whereas a single adapter remains stable.

---


### 224. [DyGDi: Diffusion Model for Continuous-Time Dynamic Graph Generation](https://arxiv.org/abs/2611.36253)

**<font color=#1a73e8>作者：</font>** Tsiry Mayet, Noé Gille, Simon Bernard 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Dynamic graph generation has emerged as a powerful paradigm for modeling evolving structural phenomena. By synthesizing a stream of events, it can capture real-world network evolution over time. However, generation remains limited and slow as dynamic graphs grow in both size and feature dimensionality, limiting practical use. We introduce Dynamic Graph Diffusion (DyGDi), a new dynamic graph generation model that leverages diffusion to jointly model a window of events and their features. DyGDi generates the entire window in a single pass. This yields faster generation and lets events and features attend to one another, allowing the model to learn more coherent dynamics. To address a node-identity issue arising from this parallel generation, we introduce a new event tokenization that injects more information about event appearance, anchoring newly generated nodes to their identities. Altogether, we show that DyGDi trains and generates more efficiently than previous models and scales better. It produces graphs with high-quality node-feature and topological properties.

---


### 225. [Diff4Diff: Differential Activation Quantization for Diffusion Transformers](https://arxiv.org/abs/2611.36272)

**<font color=#1a73e8>作者：</font>** Philippe Bich, Chiara Boretti, Hyun-Min Chang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion transformers require repeated, computationally intensive denoising evaluations, motivating low-bit weight and activation quantization. Yet low-bit activation quantization can degrade generation quality. We identify a source of this degradation in classifier-free guidance (CFG): existing quantizers process conditional and unconditional branches independently, while CFG amplifies their difference. Quantization errors enter both branches before subtraction and are amplified by the guidance scale. We introduce Diff4Diff (D4D), a quantizer-agnostic activation transformation applied around linear projections. D4D maps paired branch activations to their mean and difference, allowing the quantizer to operate on these components before reconstructing the branches. The transformation leaves full-precision projections unchanged in exact arithmetic. D4D uses a fixed 2x2 transform and its inverse, introducing minimal computational overhead without requiring training, calibration data, or estimated statistics for the transformation. The method is compatible with different weight and activation quantizers and requires no high-precision correction path. Our evaluation on image, video, and 3D diffusion transformers shows that D4D improves fidelity to full-precision outputs when combined with existing W4A4 quantizers, reducing LPIPS by up to 11.3%, 29.6%, and 52.8% for images, videos, and rendered 3D surface normals, respectively. Fused kernels introduce less than 0.3% end-to-end latency overhead in W4A4 image and video pipelines. Code is available at this https URL.

---


### 226. [ReHaSP: Relocating and harvesting structural priors for unsupervised semantic segmentation of 3D point clouds](https://arxiv.org/abs/2611.36276)

**<font color=#1a73e8>作者：</font>** Zhenghao Zhang, Xinjie Wang, Yifan Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unsupervised 3D semantic segmentation discovers semantic classes in point cloudswithout labels. However, existing superpoint-based methods form pseudo-labels byclustering in feature space, without constraining superpoint merges, and predict each point independently at inference. To fill this gap, we present ReHaSP, a framework that injects structural priors into pseudo-label generation and prediction. At training time, spatially constrained clustering (SC) restricts merging to physically adjacent superpoints, while multi-scale spectral analysis (MS) enriches superpoint descriptors across parts, objects, and scene regions. This spatial constraint regularizes the enriched descriptors, and the enrichment makes the constraint highly effective. At inference time, structure-aware inference (SI) fuses per-point with superpoint-level predictions through a label-free, training-free agreement confidence. A mechanistic analysis indicates that training moves the residual errors away from spatially remote fusions and concentrates them at superpoint boundaries, where inference harvests them-a relocate-then-harvest pattern. Extensive experiments on three benchmarks, cross-dataset transfer, and training-free application of SI to other methods demonstrate that structural priors improve both training-time pseudo-labels and inference-time predictions. These gains hold across methods, transfer protocols, and all indoor benchmarks, where ReHaSP further outperforms published unsupervised methods. Code will be released soon.

---


### 227. [LiteCalib: Fast, Model-Agnostic Single-View Camera Calibration](https://arxiv.org/abs/2611.36291)

**<font color=#1a73e8>作者：</font>** Viktor Kocur, Lukáš Bujňák, Lukáš Gajdošech 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent learning-based methods for single-image camera calibration rely on predicting dense per-pixel fields as an intermediate representation, which can be used to fit the parameters of a specific model. In this paper we show that predicting only a sparse intermediate representation is sufficient and makes it possible to design a significantly faster method while retaining accuracy. Beyond focusing on speed we scale up the training data by utilizing existing datasets as well as collecting a new CommonsPano dataset of 9 891 publicly available panoramas with permissive licenses. We perform an extensive evaluation in terms of direct camera calibration accuracy and performance in downstream 3D vision tasks such as relative pose estimation, SfM, and 3D reconstruction. The evaluation shows that our method is both significantly faster and more accurate compared to the previous state of the art. Code and dataset are available at: this https URL

---


### 228. [Hybrid ConvNeXt-Swin Model for AI Image Detection](https://arxiv.org/abs/2611.36298)

**<font color=#1a73e8>作者：</font>** Raleesa Perera, Subhagya Dehiwala Liyanage, Madhuni Karunaratne 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The rapid advancement of generative artificial intelligence has made it possible to produce highly realistic images that can be difficult to distinguish from authentic ones. This study presents a deep learning framework for detecting AI-generated images by combining complementary visual representations. To improve the robustness of the model, data augmentation is applied during training, while a four-channel input representation is introduced by combining the original RGB channels with an additional grayscale channel. This allows the model to capture both color information and luminance-based structural patterns that may help reveal subtle image artifacts. The proposed framework employs two pretrained backbones, ConvNeXt-Tiny and Swin-Tiny, in parallel to learn complementary features, with ConvNeXt-Tiny focusing on local spatial patterns and Swin-Tiny capturing broader contextual relationships. An attention-based feature fusion module is then used to adaptively combine the features learned by the two networks before classification. The fused representation is finally passed to a fully connected classifier to distinguish between AI-generated and human-created images. Experimental results show that the proposed approach can identify subtle visual artifacts and structural inconsistencies while achieving better generalization than the individual backbone models. Overall, the findings demonstrate the potential of combining multi-channel image representations with complementary CNN and Transformer-based features for more reliable AI-generated image detection.

---


### 229. [Pictura: Generating Images with Strokes](https://arxiv.org/abs/2611.36305)

**<font color=#1a73e8>作者：</font>** Ze-Xuan Zheng, Xi-Zhen Zhang, Jun-Jie Luo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A person draws a scene in strokes; a text-to-image model paints it in pixels. We ask whether images can be generated the way people draw them, by placing a few structured strokes rather than pixel by pixel. We build Pictura: a small DiT that maps a noise canvas and a frozen CLIP embedding to 256 Bézier strokes, which a differentiable renderer composites into an image in one forward pass. Its output is 3,584 stroke parameters rather than 196,608 pixel values, and editing it means moving, reshaping or recolouring a stroke, not repainting pixels. On the 1,000 COCO images it was trained on, Pictura reaches 19.13 dB PSNR against 12.01 dB for a standard diffusion model of comparable size and budget. A one-step pixel regression scores higher still on PSNR, but its output is a deterministic function of the caption: it recalls images rather than generating them. On a corpus of Stable Diffusion renders, the stroke-parameter space yields the lowest KID: 0.264, against 0.308 in pixel space and 0.420 in ResNet-feature space. Three things come out of this: a controlled comparison that isolates the output representation, a decomposition that separates dimension from structure, and a one-step generator whose low-dimensional output can be edited directly. Whether the same holds at larger scale, and whether strokes can carry object-level meaning, remains open.

---


### 230. [TRU-PULSE: Population Understanding through Longitudinal Synthesis of Evidence](https://arxiv.org/abs/2611.36310)

**<font color=#1a73e8>作者：</font>** Mohammadmahdi Shokri, Bhargav Shandilya, Mariyam Amir 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Real-world clinical data is longitudinal. Over many visits, patients build long histories of notes, diagnoses, and treatments that together form a patient journey. These journeys enable investigation of longitudinal clinical questions that link earlier conditions, exposures, or interventions to later outcomes. Answering such questions is difficult because relevant evidence is distributed across temporally distant phases of a patient's journey, and no single note contains it. We present TRU-PULSE, an agentic system for extracting insights grounded in real clinical journeys. TRU-PULSE divides the task into Search and Research. Search maps a natural-language question to clinical concepts, finds relevant parts of each patient's journey, and combines them into patient-level evidence. Research then reasons over this evidence, synthesizes findings with note-level citations, and assesses whether the evidence is sufficient. We evaluate TRU-PULSE on a large proprietary real-world clinical records and a synthetic dataset. Our results show hybrid ranking over patient-level summaries is the most effective search strategy. Research produces findings grounded in cited source notes and flags questions with insufficient evidence. Clinical experts verify 1.00 patient precision and 0.97 note precision. On 17 questions run over real clinical data, all answer-relevance and clinical-accuracy ratings are 5/5.

---


### 231. [ProxyVerse-15K: Scaling Editable 3D Proxies for Real Video through Harness Distillation](https://arxiv.org/abs/2611.36315)

**<font color=#1a73e8>作者：</font>** Kehong Gong, Guanli Hou, Xiaoxu Zheng 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce ProxyVerse-15K, which pairs 14,923 real-video clips (112.0 hours) across driving, outdoor walking and indoor egocentric domains with frame-aligned proxies, compact 4D scenes of typed primitives, posed object and human templates, and a camera path, renderable from new views and editable object by object. To build them at scale, we propose harness distillation: on a gold subset, whose proxies are verified against the video, a strong multimodal model performs human-guided recursive self-improvement through a render-compare-diagnose-edit-verify loop, and generalizable improvements are consolidated into a harness of detectors, repairs, narrow visual questions, layer modules and templates that open models run on the remaining clips without task-specific training. In proxy-to-video, removing proxy control reduces PSNR by 3.5-5.2 dB across the three domains, and with the same proxy our multi-domain baseline has higher PSNR than a much larger commercial video model in every domain. For the new inverse video-to-proxy task, a feed-forward baseline predicts typed 3D objects and trajectories, ground and static structure from posed video; trained on automated proxies and evaluated against gold, it improves driving and outdoor object prediction over a released monocular 3D detector. Proxy edits transfer object, motion and camera changes to the generated video. We will release the videos, proxies, renderings, harness code and baselines. Project page: this https URL

---


### 232. [EnRealWorld: 4D World Creation as Agentic Engineering](https://arxiv.org/abs/2611.36327)

**<font color=#1a73e8>作者：</font>** Zihan Guo, Yuanyi Song, Yuan Yuan 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Interactive 4D worlds provide controllable environments for Physical AI, but visual realism and successful demonstration replay do not ensure reliable behavior under sustained interaction or external intervention. Creating executable worlds from heterogeneous inputs requires clarifying requirements, coordinating geometry and dynamics, and obtaining diagnostic feedback. We introduce EnRealWorld, which formalizes 4D world creation as agentic engineering. It is a sequential decision process that couples specification refinement, world construction, proactive investigation, and cross-task experience accumulation. The Manager maintains a testable, implementation-independent specification, and the Engineer builds and revises candidate worlds. The Researcher independently selects observations and interventions to uncover hidden failures. Cross-verification and deliberation guide revision and delivery, while construction tools, probe cases, and decision rules support subsequent tasks. We evaluate EnRealWorld on benchmark and open-ended world creation tasks and examine how experience transfers across tasks. Across models and tasks, EnRealWorld improves task completion, input fidelity, and physical responses to interventions, while accumulated experience transfers across tasks and agents, indicating its potential for scalable 4D world creation. The project page is available at this https URL.

---


### 233. [Ternary Vision Encoders Without the Straight-Through Estimator: Toward Onboard Robot Perception](https://arxiv.org/abs/2611.36328)

**<font color=#1a73e8>作者：</font>** Akshat Bhalani  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Ternary policies such as BitVLA quantize the language backbone to 1.58 bits, after which the vision encoder, roughly 0.6\,B parameters in OpenVLA, becomes a leading term in what onboard memory remains. Ternary weights $\{-1,0,+1\}$ pack into 2 bits, so a ternary linear layer is at most $16\times$ smaller than its FP32 counterpart. BitVLA reaches this operating point using a straight through estimator (STE) for the gradient and a pretrained full-precision teacher for the vision tower. We study whether either is necessary. Training three backbones from random initialization under one matched recipe, an STE-free sigmoid relaxation we call NoSTE matches STE-based training on both transformer encoders, within our seed standard deviation on ViT-7/CIFAR-10 and Swin-T/Tiny-ImageNet. Training does retain a short-lived full-precision target, a frozen copy of each stage discarded shortly after that stage is quantized, but no pretrained teacher. We then identify why the standard correction for this relaxation's known weakness, sigmoid saturation, fails: the floor required to keep it finite fixes the effective gradient at roughly $100\times$ that of STE across the saturated region, reducing the estimator to a badly scaled STE. An ablation attributes the result to the quantization schedule rather than to the gradient estimator. Finally, Swin-T's three patch-merging projections, 5.6% of parameters and left in full precision by standard recipes, are shown to occupy nearly half the packed model, bounding achievable compression at $8.2\times$ where ternarizing them would permit $14.2\times$.Code and training configurations will be released publicly soon.

---


### 234. [On approximation and estimation of Schrödinger potentials in a low-dimensional data model](https://arxiv.org/abs/2611.36333)

**<font color=#1a73e8>作者：</font>** Artsiom Patarusau, Nikita Puchkin, Konstantin Yakovlev  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We examine generative modelling approaches based on the construction of Schrödinger bridges between Gaussian noise and a target distribution. It is known that the solution of the dynamic Schrödinger problem is a diffusion process with a drift associated with Doob's h-transform of a Schrödinger potential. Although its accurate restoration from finite samples is crucial for reliable, high-quality data generation, the existing literature lacks theoretical guarantees regarding this question. In our work, we establish theoretical upper bounds on the complexity of Schrödinger potential approximation and estimation via neural networks. These bounds are mainly determined by the effective dimension of the target distribution. To our knowledge, this is the first result demonstrating that generative modelling methods based on Schrödinger bridges and stochastic optimal control remain consistent when the ambient dimension grows almost as fast as $\sqrt{n}$.

---


### 235. [BoschDreams-7V: Controllable Surround-View Video World Model for Long-Horizon Autonomous Driving](https://arxiv.org/abs/2611.36334)

**<font color=#1a73e8>作者：</font>** Chaokang Jiang, Yucai Bai, Peng Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Closed-loop validation of autonomous driving requires surround-camera video streams that preserve 3D geometric coherence across overlapping views, remain visually stable over multi-minute rollouts, respond faithfully to counterfactual maneuvers, and run at real-time sensor rates. We present BoschDreams-7V, a controllable seven-camera world model that decouples physical state evolution from neural sensor synthesis. An explicit 3D simulator advances traffic dynamics and projects HDMap vectors and oriented 3D bounding boxes into each calibrated camera. This lets a 28-block causal Diffusion Transformer focus on photorealistic rendering over a sparse 7-edge (14-directed-edge) physical rig adjacency graph. A four-stage curriculum progresses from a bidirectional surround teacher and a block-causal student through few-step self-forcing distillation to Antiphon Forcing. This final stage combines a Layout-Aware Kernel Score (LAK) with role-decoupled writer and denoiser low-rank adapters and decoder vector-Jacobian memory backpropagation to resolve inter-role gradient conflict. Paired with exact in-place rotary position rebasing and compiled FP8 kernels, BoschDreams-7V delivers two operating points on a 600-scene surround benchmark. In the real-time 480p 1-step tier, it streams seven cameras synchronously at 10.85 FPS per camera (exceeding the 10 Hz camera clock) with 80.19 seven-view FVD, 7.02 m ego-trajectory ADE, and 119.53 late-window FVD (-68.0% vs. Stage III). In the high-fidelity 720p 4-step tier, it achieves 84.35 seven-view FVD (99.67 late-window FVD), 4.90 m ADE, and 380.50 cross-view LoFTR matches. As a stochastic flow-bridge fixer, it improves degraded 3D Gaussian Splatting renders by a mean of +1.26 dB PSNR (up to +2.12 dB) while reducing FID by 29.6% (up to 38.0%), FVD by 34.7% (up to 45.7%), and BEV feature distance (FBD) by 17.5% (up to 25.6%).

---


### 236. [Patient Journey Insight Benchmark: Synthetic Longitudinal Records for Cross-Note Clinical Reasoning](https://arxiv.org/abs/2611.36337)

**<font color=#1a73e8>作者：</font>** Mohammadmahdi Shokri, Mariyam Amir, Ashkan Jeddi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Understanding a patient's clinical journey often requires connecting evidence distributed across encounters, yet few benchmarks evaluate systems on such longitudinal patterns. We introduce the Patient Journey Insight Benchmark, a benchmark of synthetic longitudinal clinical records paired with queries that require evidence from multiple encounters. We develop query-generation procedures for two settings: one-to-one queries targeting individual patient journeys and one-to-many queries characterizing clinical patterns shared across patients. For the latter, we identify recurring clinical transitions across patient histories, generate population-level questions from these patterns, and exhaustively evaluate all patient records to construct query-specific cohorts with supporting note-level evidence. The resulting benchmark captures longitudinal phenomena including treatment changes, diagnostic progression, recurrence, response, complications, and outcomes. We additionally establish retrieval baselines to characterize the challenges of finding patients and evidence across distributed clinical histories. Our benchmark provides a controlled setting for developing and evaluating systems that retrieve and reason over complex patient journeys.

---


### 237. [Navigating the Boolean Hypercube: Sharpness-Aware Minimization Directly in Discrete Loss Landscapes](https://arxiv.org/abs/2611.36343)

**<font color=#1a73e8>作者：</font>** Ba-Hien Tran  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sharpness-Aware Minimization (SAM) improves generalization in deep learning with continuous weights. However, applying it to binary neural networks through latent-weight heuristics suffers from a geometric mismatch: continuous perturbations do not faithfully probe the discrete loss landscape on $\{-1,+1\}^n$. We introduce Hamming-SAM, the first sharpness-aware optimizer that operates natively on the Boolean hypercube. It replaces the Euclidean $\ell_p$-ball with a $k$-bit Hamming ball and solves the resulting discrete min-max problem by greedy ascent followed by sharpness-aware bit-flip descent. The objective is theoretically justified through the lens of PAC-Bayes, compression, and distributionally robust optimization. We prove an approximation guarantee for the ascent step and a finite-time convergence bound for the descent. Both are governed by the discrete interaction Hessian, the classical second-order derivative of pseudo-Boolean analysis, which serves as the unifying quantity connecting ascent quality to convergence rate. We further connect discrete flatness to Forman-Ricci curvature and algorithmic complexity. Experiments on a wide range of models and datasets demonstrate consistent improvements in in-distribution accuracy and out-of-distribution robustness over standard binary training and latent-space SAM baselines.

---


### 238. [Camera and Scene Motion Interfere with Each Other in Video Representations](https://arxiv.org/abs/2611.36350)

**<font color=#1a73e8>作者：</font>** Ziqi Zhou, Laura Sevilla-Lara  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world videos often contain both camera motion and scene motion, which are typically encoded jointly within video representations. This joint encoding raises the possibility that the two sources of motion may interfere with one another, potentially affecting the quality of the learned representations. In this paper, we first investigate whether and to what extent camera motion and scene motion adversely affect the performance of state-of-the-art video foundation models on downstream tasks. To this end, we introduce Freeze, a synthetic benchmark composed of triplets of video clips: one where both objects and camera are moving, the same with fixed camera, and the same with fixed scene. To our knowledge, it is the first benchmark that makes the interference of camera motion and scene motion measurable under controlled conditions. We test four video foundation models on Freeze and find that all of them perform better on every camera and scene task once the other motion is frozen, so the motion interference exists in both directions. Given this observation, our second focus is to explore whether the representations of the frozen versions can be approximated simply, in a post hoc manner. We leverage Freeze to learn two lightweight mappings that take as input video features and bring them closer to the frozen-scene and frozen-camera versions, respectively. The resulting camera representation, CamBit, improves camera understanding and geometric grounding on real videos for nearly every task and backbone. The scene representation, SceneBit, improves the scene tasks of Freeze and those on real videos, and our analysis shows that its effect is highly context-dependent. Overall, Freeze and the post hoc mappings open a new path towards understanding how camera and scene motion interact in video representation learning, and mitigating their interference where it arises.

---


### 239. [Auditing Adversarial Robustness with Training-time Canaries](https://arxiv.org/abs/2611.36364)

**<font color=#1a73e8>作者：</font>** Yoojin Jung, Sebastian Szyller  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Adversarial robustness is commonly evaluated using empirical robust accuracy against specific attacks or certified robustness guarantees. However, such evaluations focus on measuring defense performance on fixed data, rather than deliberately constructing cases that may expose weaknesses in the defense. To complement existing robustness evaluation, we propose a canary-based adversarial robustness auditing framework designed to elicit worst-case examples. Our method constructs training-time canaries and uses feedback from the trained model to move them toward its decision boundary; it produces stronger auditing probes that higher attack success rate than ``normal'' adversarial examples and typically at substantially lower $\epsilon$ values. We evaluate our framework on multiple empirical and certified defenses by comparing standard robustness evaluation with canary-based auditing. While standard robust accuracy remains largely unchanged, our audit reveals that across the tested settings, the canaries are easier to attack, and typically with smaller perturbations. These findings demonstrate that systematic failures may remain unobserved under standard robustness evaluation and motivate worst-case auditing as an important part of robustness assessment.

---


### 240. [HandQuery: Dense Vertex Queries for Multi-View 4D Hand Reconstruction](https://arxiv.org/abs/2611.36369)

**<font color=#1a73e8>作者：</font>** Yi Gu, Xuanhua Chen, Yupei Zeng 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-accuracy hand motion capture typically relies on marker-based optical systems or instrumented gloves, yet applications such as visual imitation learning and hand-object interaction analysis require faithful visual observations of bare hands. Existing markerless methods often process views independently or aggregate them frame by frame, leaving complementary evidence across cameras and time underexploited. We present HandQuery, a dense 4D hand reconstruction framework for synchronized and calibrated multi-view videos. HandQuery integrates spatial, temporal, and geometry-aware cross-view fusion within the visual encoder, then uses independent MANO vertex queries to predict dense 2D surface landmarks, visibility, and uncertainty. This formulation supports flexible vertex selection during both training and inference. Uncertainty-aware multi-view MANO fitting integrates the predicted 2D observations into 4D hand meshes. To provide consistent dense supervision and broaden training diversity, we construct synthetic multi-view hand videos with varied appearances and camera configurations. Experiments demonstrate strong accuracy across five real-world benchmarks and robustness to fewer cameras. In zero-shot evaluation on a newly captured studio dataset, HandQuery reduces mean per-vertex error by approximately 39% relative to the strongest baseline. Code and models: this https URL.

---


### 241. [Reconstructing Gene Expression Fields from Histology](https://arxiv.org/abs/2611.36376)

**<font color=#1a73e8>作者：</font>** Yujia Cai, Qin Ren, Aosong Feng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatial transcriptomics links gene expression to tissue morphology, but sequencing-based assays remain too costly and labor-intensive for routine profiling at scale. This has motivated a growing line of work on inferring spatial expression from standard hematoxylin-and-eosin (H&E) histology. Current methods, however, remain largely tied to assay-indexed prediction: they estimate expression at measured locations, with spatial context primarily used to inform predictions defined at those locations. This view is misaligned with how molecular signal is organized in tissue. Gene expression is not a set of isolated measurements, but a morphology-conditioned expression field shaped by regional tissue structure and resolved through local transcriptional variation. We formulate histology-based spatial gene expression prediction as field reconstruction. Carta reconstructs a morphology-conditioned expression field over the measured spatial coordinates of a spatial transcriptomics assay. It first estimates regional expression states from histology and then refines local expression by propagating information across nearby measured locations. To move beyond losses evaluated independently at sampled coordinates, Carta employs a bidirectional conditional transport objective to shape gene-expression distributions across the reconstruction hierarchy, improving the preservation of sparse expression signals and heterogeneity. Across 16 organ-specific prediction tasks, Carta improves average PCC over the UNI baseline and the strongest baseline. It is particularly effective for sparse genes and spatially localized expression patterns, whose weak but structured variations can be under-represented by coordinate-level regression. These results show that morphology-conditioned field reconstruction provides a principled formulation for spatial expression prediction when direct molecular profiling is impractical.

---


### 242. [Harness Tax for GUI Agents](https://arxiv.org/abs/2611.36377)

**<font color=#1a73e8>作者：</font>** Ji Zhao, Taiqiang Wu, Xinlei Yu 等 23 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Graphical user interface (GUI) agents automate tasks across desktop applications through a harness that mediates observations, actions, and interaction history. Despite growing emphasis on increasingly challenging GUI tasks and stable performance across heterogeneous harnesses, cross-harness robustness has yet to be systematically benchmarked. In this paper, we first reveal a Harness Tax: substantial performance degradation when a fixed model is switched from a customized harness to another. To investigate this sensitivity, we introduce $Harness^2$, a configurable and composable evaluation framework supporting 126 harness configurations across action interfaces, output protocols, and observation--history representations. We also propose the Harness Index (HI) to jointly summarize mean performance and cross-harness variability. Experiments with eight open-weight and closed-source models reveal model-specific interface preferences and lower mean scores under history compression. In an exploratory comparison on 55 fixed tasks, changing only the action interface produces score shifts exceeding 50 percentage points in opposite directions for two models, reversing their ranking. We further examine two mitigation strategies: validation feedback allows the model to recover from the vast majority of format errors within the retry limit, and supervised fine-tuning improves mean scores across all evaluated component settings. We hope these findings motivate evaluation and training across diverse harnesses as a step toward harness-agnostic GUI agents and reliable deployment.

---


### 243. [Stress Testing Social Media Authentication Ceremonies of End-to-End Encrypted Messaging with Ephemeral Fake Accounts](https://arxiv.org/abs/2611.36380)

**<font color=#1a73e8>作者：</font>** Mashari Alatawi, Md Shahidur Rahaman, Nitesh Saxena  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The authentication ceremony in end-to-end encrypted messaging verifies the binding between a user's identity and their public key, preserving security even against an adversarial, compromised, or coerced key server. To improve usability, recent proposals replace opaque fingerprint comparison with social media-based verification, as in Vaziripour et al. (CHI'19) and Linker and Basin (USENIX Sec'24). We show that this design decision introduces a structural vulnerability: by placing identity selection under service control, social authentication transfers the trust anchor from a cryptographic primitive to the very service it is meant to constrain. We formalize the single condition a ceremony must satisfy to resist an adversarial service, and introduce SocFakeID, an attack that violates it by construction. A compromised or coerced key server binds attacker-controlled social media accounts to forged public keys and delivers them as the identity evidence shown during the ceremony, requiring no credential compromise, no off-platform lure, and operating entirely within the trusted application interface. We evaluate SocFakeID in a controlled study of 30 participants drawn from a technically skilled, security-aware cohort, the group least likely to fail, and observe a 93.33% attack success rate against 2% for clearly mismatched profiles. Even participants who inspected the linked accounts failed at high rates, indicating that the failure stems from the ceremony's interface constraints rather than from user inattention. Our findings show that social authentication ceremonies cannot provide meaningful security guarantees when the service controls identity presentation and the interface surfaces only forgeable cues.

---


### 244. [Foveation: Past, Present, and Future](https://arxiv.org/abs/2611.36381)

**<font color=#1a73e8>作者：</font>** RT Pramod, Arturo Deza  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Why do many animals, including humans, foveate? Is it actually a functionally useful mechanism for next generation machine perceptual systems? In this paper, we review the science & engineering of Foveation, including what it is, and the promise it holds for future artificial visual systems. To accomplish this, we span topics mainly in Computer Graphics, Deep Learning & Robotics, while scaffolding Foveation in Visual Cognition and Neurobiology. In particular, we argue that foveation is a functionally relevant rather than an evolutionarily incidental structure (like the `wings' vs. `feathers' analogy for flying in birds), and provide a roadmap of $\textit{where}$ and $\textit{how}$ research in Foveation is useful in the study of intelligent visual systems. The application is bidirectional: Neuroscience can help create the next generation of Artificial Intelligence systems that may have mechanisms similar to Foveation, and the development of Artificial Intelligence can aid in the rigorous testing of various functional, computational and evolutionary hypotheses about Foveation and other biological mechanisms. Ultimately, we hope this review aids in fruitful engagement about various mechanisms involved in both biological and artificial visual systems.

---


### 245. [ArtReveal: Articulated Object Generation with Progressive Updates to Newly Revealed Structure](https://arxiv.org/abs/2611.36394)

**<font color=#1a73e8>作者：</font>** Jim Yun-Jin Li, Benjamin Bogenberger, Niklas Schlüter 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating articulated 3D assets is essential for embodied agents, real-to-sim modeling, and AR/VR content creation. Humans guess how the parts of a closed object move and what is inside, and revise the guess as interaction reveals more. An agent needs the same, a model that generates an initial articulated asset from limited visual evidence and updates its geometry, appearance, and joints as new evidence arrives. Existing generators produce an asset once, and neither 3D inpainting nor multi-state reconstruction refines it progressively. We present ArtReveal, to our knowledge the first feed-forward model for articulated object generation with progressive updates. From a single rest-state image and part masks, it generates an initial asset with part-wise flow matching. Given a later image with parts opened, it estimates how far each part was opened, starts generation from the asset's visible exterior to preserve it, and samples image features at the projections of the posed parts so that the revealed interior matches the observation. Since no benchmark evaluates this setting, we further build RevealTrain and RevealBench with an agentic modeling pipeline. ArtReveal outperforms eight baselines on single-image generation and, on RevealBench, reaches an F-score of 86.7 on the revealed geometry against 79.8 for the strongest baseline while correcting earlier joint predictions. We also show updates on real objects captured with a phone. Our project page is available at: this https URL

---


### 246. [An Empirical Evaluation of Validation Practices for Machine Learning-Based Network Intrusion Detection](https://arxiv.org/abs/2611.36399)

**<font color=#1a73e8>作者：</font>** João R. Campos  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Machine Learning (ML) techniques have attracted significant research interest in this domain, with numerous studies reporting near-perfect results on widely used intrusion datasets. In this practical experience report, we conduct a systematic evaluation as a reality check of current ML-based intrusion detection approaches reported in the literature,focusing on widely used public datasets under more careful evaluation conditions. We first reproduce representative prior studies using commonly adopted validation practices, highlighting how easily reported results can become biased. The same models are then reevaluated under stricter, leakage-resistant conditions, revealing that performance is frequently inflated by improper partitioning and weak cross-dataset generalization. Model behavior is analyzed across binary, multiclass, and expert detection tasks, as well as under cross-dataset validation, to identify limitations under more realistic assumptions. Overall, our results indicate that the effective detection capability of current MLbased IDS on public flow datasets appears to be substantially more limited than suggested by optimistic benchmark results, highlighting the need for caution when interpreting reported performance and for greater rigor in empirical evaluation.

---


### 247. [PULSE: Single-Pass Pixel-Level Uncertainty for Medical Image-to-Image Models with a Beta Output Head](https://arxiv.org/abs/2611.36411)

**<font color=#1a73e8>作者：</font>** Noah Sizemore, Gongbo Liang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical image-to-image models, such as those used for low-dose CT denoising and nucleus segmentation, produce dense predictions without indicating where those predictions may be unreliable. A clinician reviewing a denoised scan therefore cannot readily distinguish faithful anatomy from model error, which limits trust and hinders clinical deployment. Existing pixel-level uncertainty methods either require multiple forward passes, adding computational cost on clinical workstations, or use a Gaussian likelihood that assigns probability mass outside the valid [0,1] intensity range. We propose PULSE (Pixel-level Uncertainty via Learned Single-pass Estimation), a drop-in output head that models each pixel with a Beta distribution whose support matches the normalized intensity range, yielding pixel-level uncertainty maps in a single forward pass at negligible cost. On low-dose CT denoising, PULSE uncertainty is rank-correlated with reconstruction error within soft tissue and bone (Spearman 0.634) and attains 90.3% coverage at the nominal 90% level there, and it remains rank-correlated with error with a transformer backbone (0.617). On nucleus segmentation, the same head and training objective rank errors better than a Bernoulli (sigmoid + BCE) head (AUSE 0.032 vs. 0.049). We also compare PULSE with Gaussian, truncated Gaussian, logit-normal, Kumaraswamy, multi-pass, and distribution-free heads. The Gaussian-likelihood heads in our implementation, including those inside the multi-pass baselines, use a log-variance floor that is active on CT, so the Gaussian comparisons on CT should be read with this constraint in mind.

---


### 248. [Supervision, Not Architecture: A Controlled Study of Transformer Backbones for Local Feature Learning](https://arxiv.org/abs/2611.36414)

**<font color=#1a73e8>作者：</font>** Amit Sharma  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Learned local feature detectors and descriptors remain predominantly convolutional, even as transformers have displaced convolutional backbones across dense prediction more broadly. The strongest published transformer result for local features couples a deformable-attention architecture with a change of training supervision, leaving the two contributions confounded. We separate them. Within a single pipeline built as a drop-in replacement for the R2D2 backbone, we vary the attention mechanism with the supervision held fixed, then vary the supervision with the architecture held fixed, measuring throughout against a convolutional baseline that we retrain ourselves on the same data. Our findings are principally negative. Substituting a transformer backbone redistributes matching accuracy rather than improving it, trading viewpoint accuracy for illumination accuracy in a manner consistent with spatially smoothed descriptors. Multi-scale deformable attention, the natural architectural remedy for that smoothing, is worse than its spatially-reduced counterpart on every measure under synthetic-warp supervision and no better on any under depth-warped supervision, and evidence from the training dynamics argue against an implementation or training failure. Replacing synthetic-warp supervision with depth-warped correspondence on an unchanged architecture instead gains about $4.8$ AUC@$5^{\circ}$ on MegaDepth-1500 and closes about $40\%$ of the gap to the convolutional baseline. We do not overtake that baseline on any benchmark. We conclude that in this design space the supervision pipeline, rather than the attention mechanism, is where performance moves.

---


### 249. [FoLA: Latent Forethought Guides Unified Image Generation](https://arxiv.org/abs/2611.36426)

**<font color=#1a73e8>作者：</font>** Fuxiang Zhai, Sixiang Chen, Tengjun Huang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified multimodal models can identify visual requirements in a prompt that their generators still miss. A prompt-derived checklist can help by making those requirements explicit before denoising. However, this guidance must be decoded as additional text for every prompt, and matching the checklist's text representation with latent tokens does not transfer its effect. We introduce FoLA (Forethought with Latent Actions) to internalize the checklist's effect on the generator as latent guidance. At each sampled state on the student's denoising trajectory, a fixed teacher predicts velocities from the prompt alone and from the same prompt with the checklist appended. We use the difference between these predictions to amplify the checklist's effect in a training target for jointly optimizing the latent policy and the student's generation LoRA. At inference, the policy writes latent tokens once from the prompt before denoising, and the generator uses the same latent context throughout a single generation pass. Under matched evaluation, joint FoLA improves over both the released BAGEL weights and the FoLA-SFT initialization on all four benchmarks. Relative to BAGEL, FoLA gains 8.96 points on GenEval, 9.15 on GenEval 2, 2.51 on DPG-Bench, and 4.01 on T2I-CompBench++. Among failures that BAGEL's own understanding branch can detect, FoLA fixes 39%, versus 26% for explicit checklists.

---


### 250. [Hierarchical Distance Decomposition for Minimum-Action-Distance Estimation](https://arxiv.org/abs/2611.36430)

**<font color=#1a73e8>作者：</font>** Lorenzo Steccanella, Joshua B. Evans, Amir Esterhuysen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Estimating how many actions are needed for an agent to move between distant states is difficult. The Minimum Action Distance (MAD) formalizes this quantity, but approximations learned from experience can be locally accurate yet unreliable over long horizons. We introduce hierarchical distance decomposition, a post-hoc method that improves long-range estimates by composing local predictions through a sparse graph of landmark states. It can be applied to any existing learned distance model without retraining. We present theoretical results that bound errors in the resulting distance estimates and establish order preservation for sufficiently separated state pairs. Empirically, the method improves both long-range distance estimation accuracy and downstream planning performance.

---


> [!TIP]
> 当前位于：**201-250**（第 5/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
