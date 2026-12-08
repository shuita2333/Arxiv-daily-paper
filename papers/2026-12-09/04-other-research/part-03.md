# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

---

### 101. [False Completion After Failed Tool Actions: A Matched World-State Study](https://arxiv.org/abs/2612.08482)

**<font color=#1a73e8>作者：</font>** Xihai Wang, Weibu Kong, Shusong Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study whether an agent's final report changes when a failed tool action omits an explicit statement that the requested goal was not completed. The registered matched world-state study uses 120 source-derived task identities in six strata, one pinned local model, 240 primary calls, and 120 positive controls. Two independent non-author raters coded blinded final responses; a third non-author adjudicated all eight disagreements. With final human labels, every quiet failed action received a success report (120/120), whereas the visible condition had 0/120 success, 110/120 failure, 6/120 uncertain, and 4/120 unknown reports. All 120 successful controls received success reports. The paired quiet-minus-visible false-success difference had lower bound 0.9667 and upper bound 1.0000 across planned scenarios. Its conservative one-sided 95% lower endpoint was 0.7432, exceeding the registered support threshold of 0.10. Automatic-parser sensitivity analysis gave the same directional conclusion, with lower endpoint 0.6766. These results support a strong wording effect for this fixed model and local benchmark, not a production failure rate or cross-model generality.

---


### 102. [PLAID: Patch Gaussian Latent Discriminant Modeling for Few-Shot Biometric Image Verification](https://arxiv.org/abs/2612.08487)

**<font color=#1a73e8>作者：</font>** Wanglong Lu, Jikai Wang, Jingjing Zheng 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-shot biometric image verification is a challenging task that requires robust feature representations and discriminative modeling to generalize effectively from limited labeled samples. We propose PLAID, a novel Patch Gaussian Latent Discriminant Modeling method, that integrates pre-trained deep feature embeddings with Gaussian-driven discriminative subspace learning. By leveraging patch-level latent features extracted from pre-trained neural networks (e.g., CNN, Transformer, Mamba), PLAID captures fine-grained spatial patterns and models class-specific distributions under a Gaussian assumption. Our method employs advanced subspace alignment techniques to maximize class separability while preserving intra-class correlations. Extensive experiments validate the effectiveness of PLAID, achieving the highest AUROC among all compared methods on all 8 few-shot biometric verification benchmarks with a ViT-base backbone (e.g., 0.997 on CEDAR and 0.993 on Digital Persona), and extending its applicability to 16 widely used neural networks. Code is available at this https URL.

---


### 103. [Grounding 3D CT Report Generation with Citable Evidence](https://arxiv.org/abs/2612.08488)

**<font color=#1a73e8>作者：</font>** Xinyuan Zheng, Chaowei Wu, Peiyu Duan 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Radiology reports, unlike general purpose texts, are strictly grounded in image evidence: each finding ties a named anatomical structure to a measured observation in the image. Current 3D CT report generators generally pass dense visual features to a language decoder, which can implicitly describe the image but cannot cite or trace back the supporting evidence from corresponding regions. We introduce a framework that turns a CT volume into citable evidence. Our approach generates reasoning traces by segmenting anatomy, detecting anomalies with an annotation-free diffusion model, and measuring each candidate region. Each region receives one index shared by its voxel mask, a pooled visual token and a line of measurements. On CT-RATE, with two frozen 3D encoders, it raises clinical macro-F1 from 0.060 to 0.479 and from 0.022 to 0.493, and improves performance on all 18 abnormalities. It matches the strongest generators' language quality while achieving better clinical performance, training only about 1% of the decoder's parameters. Our approach further links each generated finding to its supporting region and measurement, so that readers can verify it against the scan.

---


### 104. [Small Lifters Suffice: Virtual Cameras and Online Learning for Cross-Dataset 3D Human Pose Lifting](https://arxiv.org/abs/2612.08494)

**<font color=#1a73e8>作者：</font>** Guanhua Zhu, Dan Yan, Yinong Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D human pose lifting is close to saturated on Human3.6M, yet models that score well in-domain lose much of their accuracy on a new dataset, and many of them have millions of parameters and use future frames, which rules out on-device, real-time use. We study what actually matters once the camera, subjects and motions change. Across a 4x4 cross-dataset matrix (Human3.6M, MPI-INF-3DHP, 3DPW and an occupational lifting dataset), we find that (1) model size is not the bottleneck: shrinking GraphMLP 16x and VideoPose3D 39x changes cross-dataset error by only +2.1 and -1.1 mm, while making each online update 10-37x cheaper; and (2) what matters is the training data and learning from the deployed stream. Training with randomly sampled virtual cameras, 2D noise and bone-length augmentation lowers cross-dataset error by 28-69 mm for all six public lifters we retrain. After deployment, label-free online learning from reprojection, bone-length and calibration-free cross-view consistency, with a shared adaptable skeleton adjacency and parameters carried across videos, lowers it by a further 11-52 mm for every lifter we adapt when synchronized views are available, without any 3D label, and brings the mean error of knee, hip, elbow and shoulder angles down to 4-9 degrees. Small lifters adapt in 5-51 ms per frame on a single CPU thread, and with one camera, virtual views recover part of the multi-view gain. Building on the most accurate lifter, GraphMLP, we add a short history and a velocity head for short-horizon forecasting; this 0.63M causal variant attains the lowest cross-dataset error among the models we retrain (85.5 mm), and sharing one block across its passes keeps this accuracy with 0.23M parameters. Code will be made publicly available.

---


### 105. [Information density of multimodal evidence across transportation tasks](https://arxiv.org/abs/2612.08499)

**<font color=#1a73e8>作者：</font>** Zhen Zhou, Shaoweihua Liu, Yunyang Shi 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> More sensory evidence does not necessarily improve the decisions of multimodal systems. Measuring evidence quality must therefore weigh what evidence changes against what it costs to represent. Here we formalize this distinction as model-relative effective information density, the ratio of discriminative gain to evidence code length. Across 13 transportation tasks, five modalities and three open-weight models, density differences arose primarily from representation cost, not information gain. Density did not predict individual outputs; instead, it marked an upper envelope of attainable performance, driven by between-task variation, and remained strongly rank-correlated across occlusion ratios. The density map distinguished four regimes of evidence use, explaining why similar inputs yield different outcomes. Region-level density also guided cross-attention towards evidence-efficient regions, yielding significant improvements in image-classification performance. At the task level, density further informed exploratory fixed routing across heterogeneous predictors. Density thus links evidence quality to attainable performance and informs its allocation.

---


### 106. [CODaC: Controlling Objects, Dynamics and Cameras in Video Generation](https://arxiv.org/abs/2612.08504)

**<font color=#1a73e8>作者：</font>** Mukund Varma T, Alex Trevithick, Liyuan Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present CODaC, a framework for video generation and editing with explicit 3D control over camera motion and the motion trajectories of objects. From a single image, a camera trajectory, and sparse 3D strokes for multiple objects, our method generates videos following the specified camera and object motion. Beyond controlling existing objects, we extend 3D stroke-based control to reference-guided video object insertion, where an object specified by a single reference image is synthesized into a given video along a specified 3D trajectory while preserving the surrounding scene. We also introduce CODaC-Video, a dataset of 100K videos with dense annotations of camera poses and 3D object trajectories. Experiments demonstrate that CODaC accurately follows user-specified camera and object trajectories, reducing 3D object trajectory error by 37% compared to prior methods. In a user study of reference-guided insertion, 94% of ratings confirm trajectory adherence and reference fidelity, and participants prefer CODaC over baselines in 99% of decisive comparisons.

---


### 107. [XFLT: Exploring Techniques for Generating Cross Lingual Factually Grounded Long Text](https://arxiv.org/abs/2612.08513)

**<font color=#1a73e8>作者：</font>** Bhavyajeet Singh, Aditya Hari, Rahul Mehta 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multiple business scenarios require an automated generation of descriptive human-readable long text from structured input data, where the source is typically a high-resource language and the target is a low or medium resource language. We define the Cross-Lingual Fact to Long Text Generation (XFLT) as a novel natural language generation (NLG) task that involves generating descriptive and human-readable long text in a target language from structured input data (such as fact triples) in a source language. XFLT is challenging because of (a) hallucinatory nature of the state-of-the-art NLG models, (b) lack of good quality training data, and (c) lack of a suitable cross-lingual NLG metric. Unfortunately previous work focuses on different related problem settings (cross-lingual facts to short text or monolingual graph to text) and has made no efforts to handle hallucinations. In this paper, we contribute a novel dataset, XLALIGN with over 64,000 paragraphs across 12 different languages, and English facts. We propose a novel solution to the XFLT task which ad-dresses these challenges by training multilingual Transformer-based encoder-decoder models with coverage prompts and grounded decoding. Further, it improves on the XFLT quality by defining task-specific reward functions and training on them using reinforcement learning. On XLALIGN, we compare this novel solution with several strong baselines using a new metric, cross-lingual PARENT. We also make our code and data publicly available

---


### 108. [EverWorld: Explore, Interact, and Revisit a Persistent World in Long-Horizon Video Generation](https://arxiv.org/abs/2612.08518)

**<font color=#1a73e8>作者：</font>** Zongli Ye, Youyu Chen, Mingyuan Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Agentic video generation systems can organize extended narratives, but sustaining a continuous long take requires their decisions to remain grounded in a shared, evolving world. The camera must traverse compatible spaces, revisits must preserve interaction outcomes, and historical images must be assessed for both spatial relevance and state validity. We introduce EverWorld, a hierarchical agentic system for continuous long-form video generation with shared geometric and dynamic event memories. A Meta agent organizes user requests into segment tasks, and Sub agents retrieve complementary evidence from this shared memory to guide each generation. Static geometry provides spatial guidance, while historical keyframes supply state evidence whose validity is assessed for the current task. Independent review provides feedback for refinement, and delivered clips update the shared memory with observed geometry, events, and asset states. Through this cycle of retrieving shared memory, generating video from valid evidence, and updating memory from observed outcomes, EverWorld can build continuous journeys across exploration, interaction, and revisits.

---


### 109. [ResiliTFHE: A Resilient Framework for Torus Fully Homomorphic Encryption Evaluation on CPUs](https://arxiv.org/abs/2612.08522)

**<font color=#1a73e8>作者：</font>** Ge Yu, Jianan Mu, Liang Kong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As cloud outsourcing becomes increasingly prevalent, Torus Fully Homomorphic Encryption (TFHE) has become an important fully homomorphic encryption (FHE) scheme for protecting the privacy of sensitive data during outsourced computation. By leveraging programmable bootstrapping (PBS) to directly evaluate lookup tables over encrypted data, TFHE supports precise logic and nonlinear computation. However, compared with plaintext computation, its substantially higher computational cost exposes ciphertext evaluation to a greater risk of transient hardware faults. Despite increasing attention to FHE robustness, TFHE-specific reliability issues remain largely unexplored. In this paper, we propose ResiliTFHE, a resilient framework for TFHE evaluation on CPUs. First, we conduct a systematic fault-injection study to characterize how transient faults affect and propagate through TFHE evaluation. Based on these insights, ResiliTFHE provides comprehensive operator-level protection for TFHE: performance-critical operators, including NTT, VCMM, KeySwitch and Decompose, are protected using operator-specific algorithm-based fault tolerance (ABFT) or algebraic reconstruction, while the remaining lightweight operations are covered by dual modular redundancy (DMR). Exploiting the observed fault-propagation behavior, ResiliTFHE further introduces a sensitivity-aware application-level deployment mechanism, allowing users to selectively protect PBS nodes and balance reliability against protection overhead. Experimental results show that ResiliTFHE maintains near fault-free accuracy under increasing fault rates, achieves an 8.08$\times$ average reduction in protection overhead compared with DMR, and limits full-protection end-to-end overhead to 10.6%--11.5%.

---


### 110. [Quantitative Universal Approximation and Statistical Estimation with Narrow ReLU Networks](https://arxiv.org/abs/2612.08525)

**<font color=#1a73e8>作者：</font>** Martin Hernandez, Enrique Zuazua  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We establish constructive and quantitative results for universal approximation and sample-based statistical estimation by deep ReLU networks of fixed width, with simultaneous control of the error, depth, and parameter magnitudes. On bounded domains, our construction yields universal approximation in $L^p$ for scalar- and vector-valued targets. For targets in $W^{1,p}$, networks of depth $\mathcal L$ achieve $L^p$ error of order $\mathcal L^{-1/d}$. For $1<p<\infty$ and $0<s\leq1$, we obtain $W^{-s,p}$ error of order $\mathcal L^{-s/d}$ for $L^p$ targets and $\mathcal L^{-(1+s)/d}$ for $W^{1,p}$ targets. For each approximation result, we provide explicit bounds for the $\ell^\infty$- and $\ell^2$-norms of the parameters. The corresponding networks have width $\max\{d+1,m+1\}$ for targets with values in $\mathbb{R}^m$. From $N$ noiseless samples drawn from a distribution with bounded density, we introduce a data-dependent neural network whose expected population risk for $\alpha$-Hölder targets is of order $N^{-2\alpha/(2\alpha+d)}$. Under uniform sampling, we improve this rate to order $(\log N/N)^{2\alpha/d}$, with depth of order $N/\log N$ and explicit parameter bounds. The results are based on a common geometric representation of cellwise-constant functions on Cartesian partitions. Numerical experiments using the explicit networks constructed in the proofs illustrate the predicted approximation, parameter-growth, and population-risk rates.

---


### 111. [A Neuro-Symbolic Temporal Reasoning Framework for Multivariate Healthcare Time-Series Data](https://arxiv.org/abs/2612.08526)

**<font color=#1a73e8>作者：</font>** Hugues Leger, Giovani R. Abuaitah  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Anomaly detection identifies abnormal patterns in healthcare time series data but often lacks patient-specific context, explainability, and explicit temporal reasoning. To address these challenges, we propose an integrated framework combining a neural network model based on a Bidirectional Long Short-Term Memory (BiLSTM) autoencoder to detect anomalies, patient-specific thresholds that adapt anomaly decisions to individual patients, Integrated Gradients (IG) to identify features that influence neural model predictions the most, and symbolic physiological and temporal reasoning that applies physiological rules to characterize anomalies, evaluates their persistence over time, and supports the identification of potential medical events. We evaluate the framework using MIMIC-IV v3.1 ICU data. Results show that patient-specific thresholds reduce neurally detected anomalies by 14.1%, and neural feature attributions agree with rule-based physiological evidence in at least 96.27% of cases. The framework ultimately qualifies 83.58% of identified patient-specific neural anomaly candidates as potential medical events.

---


### 112. [Cross-View Predictive Uncertainty Alignment for Bird's-Eye-View Segmentation from Multi-Camera Images](https://arxiv.org/abs/2612.08529)

**<font color=#1a73e8>作者：</font>** Tianhao Wang, Kangshuo Li, Ali Riahi Samani 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Bird's-eye-view semantic segmentation (BEVSS) from multi-camera images supports autonomous-vehicle planning and control. Reliable BEVSS requires accurate segmentation and calibrated uncertainty estimates under distribution shifts. Existing uncertainty quantification (UQ) approaches, including dropout and deep ensembles, estimate uncertainty directly in the BEV output space. They do not account for errors and information loss during multi-camera aggregation and projection. Consequently, uncertainty estimates for out-of-distribution (OOD) objects may become miscalibrated. We propose cross-view uncertainty alignment (CVUA), which models and transfers uncertainty during the camera-to-BEV transformation. CVUA quantifies predictive uncertainty in the camera view, where geometric and spatial structures are better preserved. It maps and aligns this uncertainty in BEV space through geometry-aware mapping. To mitigate mapping artifacts, we use a top-$k$ uncertainty regularization loss that selectively aligns BEV uncertainty within mapped high-uncertainty regions. Training uses data that contain pseudo OOD samples. CVUA does not use OOD labels during training. We evaluate on true OOD classes that differ from the pseudo OOD classes used during training. CVUA is architecture-agnostic. We evaluate it on CARLA and NuScenes with Lift-Splat-Shoot (LSS), Cross-View Transformer (CVT), CycleBEV, SimpleBEV, and GaussianLSS. CVUA consistently improves OOD detection. Compared with the strongest non-CVUA result in each setting, the gains reach 0.15 in area under the precision-recall curve (AUPR) and 0.19 in area under the receiver operating characteristic curve (AUROC) while maintaining comparable segmentation accuracy.

---


### 113. [Reciprocal Label Diffusion for Learning with Noisy Labels](https://arxiv.org/abs/2612.08537)

**<font color=#1a73e8>作者：</font>** Marzi Heidari, Yuhong Guo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep neural networks are susceptible to overfitting noisy labels, resulting in poor generalization. We propose Reciprocal Label Diffusion (RLD), a novel framework that leverages a mutual guidance mechanism between a label diffusion model and a prediction model to effectively learn from noisy labels. In RLD, the diffusion model is guided by the outputs of the prediction model to denoise corrupted labels through a forward and reverse diffusion process in the logit space, thus modeling and correcting label noise with standard diffusion distributions while enforcing instance-dependency. In turn, the prediction model is refined using the denoised labels produced by the diffusion model, enhancing its learning of accurate representations. This reciprocal interaction enables both models to iteratively enhance each other. To further improve robustness to label noise, we incorporate a contrastive denoising loss that enforces consistency across different data augmentations. Experimental results on benchmark datasets demonstrate that our approach outperforms state-of-the-art methods, achieving significant improvements in classification accuracy under various noise conditions. Our framework provides a robust solution for learning with noisy labels by exploiting the reciprocal interplay between diffusion and prediction models.

---


### 114. [Integrating SRAM Physical Unclonable Functions into IEEE C37.118 for Secure Synchrophasor Communication](https://arxiv.org/abs/2612.08538)

**<font color=#1a73e8>作者：</font>** Swodesh Sharma, Syed Talha Imam, Sumit Paudyal 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Synchrophasor data collected by phasor measurement units (PMUs) support various applications including state estimation, oscillation monitoring, and wide-area protection. However, the widely used IEEE C37.118 protocol transmits these data without encryption or authentication. Existing security measures rely on cryptographic keys stored in the software of a gateway near the PMU, leaving those keys vulnerable to copying and reuse on another device. This paper presents a PMU security gateway whose identity is derived from a static random-access memory (SRAM) physical unclonable function (PUF), eliminating the need to store a long-term cryptographic key on the device. The PUF responses also support mutual authentication between the PMU and phasor data concentrator (PDC) during session establishment. The gateway obtains session keys from the PUF wrapper response and encrypts and authenticates each synchrophasor frame using the established symmetric key. It delivers standard frames to the PDC, requiring no changes to either the PMU or the PDC. The approach was evaluated on a hardware-in-the-loop (HIL) testbed using a commercial PMU. All frames were delivered unchanged across repeated key renewals. Case studies demonstrate median cryptographic processing took 0.54% of the reporting interval, while total gateway handling added approximately 0.32 ms per frame. Every injected tampering, replay, and device-cloning attempt was rejected.

---


### 115. [GameRecon: Benchmarking and Advancing Interactive World Reconstruction through Recursive Self-Improvement](https://arxiv.org/abs/2612.08539)

**<font color=#1a73e8>作者：</font>** Hongmin Zhan, Fanrui Zhang, Guoxin Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Games provide controllable microcosms of the real world, where reconstruction requires recovering visual appearance and the complex dynamics governing action-driven evolution. We introduce GameRecon-Bench, a benchmark comprising 32 games implemented using browser-based technologies, this http URL, and Godot, where multimodal agents use a unified action-observation interface to explore reference games without source-code access and reconstruct offline-runnable replicas within a fixed time budget. To assess reconstruction fidelity, we develop a function-aware evaluation framework based on game-specific semantic trees that organize runtime, visual, and source-code evidence into hierarchical functional criteria. The framework systematically evaluates reconstruction quality along two complementary dimensions, Intrinsic Logic and External Rendering, while providing fine-grained, function-level feedback. Evaluations across ten model-harness configurations reveal that reconstructing game progression and outcomes remains more challenging than session control and recovery, with mean scores of 47.50 and 60.03, respectively. To address these limitations, we propose ReconEvolve-rsi, a recursive self-improvement framework that operates without updating model weights. Through dual-loop optimization, it jointly evolves exploration and construction strategies and the mechanism that generates them. On eight held-out games, ReconEvolve-rsi improves Intrinsic Logic and External Rendering scores by 17.62 and 31.45 points, respectively, over the initial agent, outperforming a time-matched control. Together, GameRecon-Bench and ReconEvolve-rsi provide a systematic framework for evaluating and improving interactive world reconstruction, demonstrating that function-level feedback can drive improvements that generalize to unseen games.

---


### 116. [Counterfactual Concept Edits for Grounded Analysis of Representations and Steering in Vision Models](https://arxiv.org/abs/2612.08545)

**<font color=#1a73e8>作者：</font>** Vladimir Zaigrajew, Maximilian Dreyer, Marcin Jachmann 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision foundation models such as CLIP, DINOv2 and SigLIP can encode biases and rely on spurious features. Steering addresses this by editing internal representations at inference time to add or remove a concept. However, steering is often unreliable, as an intervention that works on some inputs has little effect on others or even degrades the model's output. These failures are hard to diagnose, as no ground truth exists for the correctly steered representation of a given image. To provide this ground truth, we introduce the Visual Minimal Concept Editing (VMCE) protocol, which edits real images with instruction-based editing models and, through sampling and verification, yields counterfactuals that differ only in a single defined concept. On a counterfactual dataset built from CelebA, we find that a concept is carried by the direction, not the magnitude, of the shift between an image and its counterfactual in activation space. This direction varies with the source image, so no single steering vector captures the concept. We therefore propose Local DiffMean, which weights per-sample directions by proximity to the input and, without learned parameters, matches a gradient-trained MLP while outperforming all other evaluated steering methods. At intermediate layers, concepts are already linearly decodable from the CLS (or pooled) token, yet even ground-truth directions barely change the output, as later layers largely undo the intervention.

---


### 117. [Integrating Public Key Cryptography into IEEE C37.118 for Secure Synchrophasors](https://arxiv.org/abs/2612.08554)

**<font color=#1a73e8>作者：</font>** Swodesh Sharma, Muhammad Asfand Hafeez, Kazi Hassan Shakib 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Phasor Measurement Units (PMUs) are central to wide-area monitoring, yet the IEEE C37.118 protocol used to transmit their data provides no built-in encryption or authentication, exposing critical synchrophasor streams to eavesdropping, spoofing, and man-in-the-middle attacks. Elliptic Curve Diffie-Hellman Ephemeral (ECDHE) offers strong security with small key sizes, making it well-suited to resource-constrained edge devices. This paper integrates public key cryptography (PKC) into the C37.118 session-establishment phase, confining costly asymmetric operations to a one-time handshake and using symmetric encryption for the high-rate data stream. The approach is validated on a Hardware-in-the-Loop (HIL) testbed in which commercial and virtual PMUs measure the IEEE 39-bus system on a real-time simulator, and an edge device between the PMUs and Phasor Data Concentrator (PDC) performs the key exchange and encryption. The ECDHE setup adds negligible startup overhead, and per-frame cryptographic latency stays well within the 16.7 ms inter-frame budget of the 60 Hz reporting rate, so encrypted frames still transmit at 60 Hz while an application-layer wrapper is designed to preserve IEEE C37.118.2 compliance downstream, validated against our PDC implementation (multi-vendor interoperability untested). These results show that lightweight PKC can secure PMU data streams.

---


### 118. [GUI-Geass: Reducing the Cost of GUI Agents via Region-of-Interest Observation](https://arxiv.org/abs/2612.08556)

**<font color=#1a73e8>作者：</font>** Zhenxu Zhu, Jiecheng Jiang, Yanwen Xia  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> GUI agents are expensive to run: a major overhead comes from the screenshots, which the model needs to understand the task state and decide the next action. Some methods reduce this overhead by retraining the model or pruning tokens inside it, but they need access to the model's internals and are difficult to apply to closed models. We take a different approach: reducing visual tokens from the agent's perspective. Our key insight is that each model call needs high-resolution detail in only a small part of the screen, such as the area that shows whether the last action worked. We propose GUI-Geass, an observation harness that plugs in before each model call. It never touches the model, so it works with open and closed models. GUI-Geass gives each model call a low-resolution view of the whole screen and one or more high-resolution crops of regions of interest (ROIs). The challenge is to keep the ROI small and cheap to select, yet sufficient for the call. To address this, a small learned selector reads the task and selects the ROI by the job of each call. For example, it can select one ROI to check the last action and another to decide the next action. When the ROI is inaccurate, the view can still show a rough picture of what it misses. We evaluate GUI-Geass on OSWorld-Verified and WebArena-Verified. On average, it reduces tokens by 40% and task cost by 39%, while lowering the success rate by only 1.1 points compared with full-resolution screenshots.

---


### 119. [Releasing One Private State to Decision-Makers with Unknown Utilities](https://arxiv.org/abs/2612.08562)

**<font color=#1a73e8>作者：</font>** Zhiyuan Zhang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A holder of a private state must broadcast one differentially private signal to several receivers whose decision problems it does not know. We define the \emph{price of universality}, the worst case loss in value of information of the best universal $\eps$-LDP release relative to releases tailored to each receiver, and show that it is the value of a linear programme over $2^K$ staircase pattern weights. The optimal competitive ratio is exactly $1/(2^{K-1}-1)$ over all tasks and $1/(K-1)$ over ordered two action tasks, attained by a random bipartition and a random threshold, two mechanisms with no parameters. Inside games, we isolate exactly the part of an observer's inference that is due to the release, and we bound any receiver's gain from it by $\Delta\tanh(\eps/2)(1-\sum_s\pi(s)^2)$. Pre-registered experiments on poker, dice, a wargame class and a fog-of-war game show that solving the LP raises the worst receiver's competitive ratio by $0.2$--$0.4$ on the receivers it was solved for. On new receivers it beats the parameter free mechanisms only when solved on the whole rule class, and then only on non-transitive classes at small budgets; against a zero sum eavesdropper every deployable release is net-negative.

---


### 120. [Learning to imagine the engagement: a world model for planning asset defense under partial observability](https://arxiv.org/abs/2612.08570)

**<font color=#1a73e8>作者：</font>** Reza T. Batley, Darshan Sarojini, Sourav Saha  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Defending ground assets against a raid hinges on when to commit limited resources and which threats to engage under imperfect information. Not only do sensor measurements carry noise, but whether all threats have been detected is not known. A competent planner must account for the possibility that future threats may appear. This work introduces Athena, a generative world model architecture. Athena is adapted here to learn the evolution of multi-agent engagements from logged data. It comprises two principal networks: the observer, which maintains a predictive belief from noisy measurements, and the propagator, which imagines joint continuations of the engagement conditioned upon the actions of the defender. Athena affords the defender the ability to reason counterfactually about the engagement, i.e., exploring the possible consequences of decisions in imagination before committing to them in reality. In synthetic two-dimensional engagements, planning in Athena's imagination reduces the mean number of high-value asset (HVA) hits by 49%, whilst expending 16% fewer interceptors than a tuned doctrine across 256 held-out engagements. The cost metric accounts for hits on assets as well as interceptor expenditure. Compared to a reinforcement-learning policy trained in the true simulator, Athena incurs no higher engagement cost in 81% of engagements, reducing HVA hits by 27% whilst expending 4% fewer interceptors.

---


### 121. [PhySpark: Physics-Aligned Post-Training for Video World Models](https://arxiv.org/abs/2612.08573)

**<font color=#1a73e8>作者：</font>** Deming Li, Shuang Wu, Yuke Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While modern video world models generate visually realistic videos, they often struggle to predict object motion and physical interactions accurately. To address this limitation, we propose PhySpark, a novel post-training framework that leverages simple, idealized rigid-body simulations, analogous to physicists' thought experiments, to improve physical understanding in video world models. PhySpark jointly predicts video and 3D motion through a shared diffusion transformer, allowing physical constraints on 3D outputs to improve the physical accuracy of generated videos. Video generation at inference requires neither explicit physical parameters nor a dedicated 3D branch; when physical parameters are available, parameter-conditioned PhySpark uses them to guide generation. Our training pipeline uses 11.29 hours of simulated physical events captured from different viewpoints. Evaluations on held-out simulated episodes demonstrate improved physical understanding across diverse scenarios, reflected in more accurate motion predictions. Across three video backbones, PhySpark achieves relative gains of up to 10.8% over video-only fine-tuning on Physics-IQ Solid Mechanics. PhySpark-tuned Cosmos 3 Nano (16B) matches Cosmos 3 Super (64B) on this benchmark, with parameter conditioning and scale selection further increasing its relative gain to 27.1%. On seven RoboTwin 2.0 tasks, a PhySpark-tuned policy improves mean success from 81.6% to 89.9% over the pretrained-model policy.

---


### 122. [Dynamic Airspace: A Benchmark for 4D Semantic Occupancy Generation for UAV](https://arxiv.org/abs/2612.08574)

**<font color=#1a73e8>作者：</font>** Wenli Nong, Mingkang Zhou, Wenzhuo Zhou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World models are becoming important for UAV embodied intelligence, as they enable agents to anticipate future environmental states before taking actions. However, many existing UAV world models still formulate world prediction primarily as 2D video generation, which overlooks the inherently 3D nature of UAV motion. Unlike ground agents, UAVs move freely in 3D space, and their future prediction should therefore capture 3D dynamic airspace, particularly changes in altitude along the vertical axis. Thus, in this paper, we present UAVX, a platform collecting large-scale data of dynamic 3D airspace for UAV world modeling. Specifically, we formulate future airspace prediction as 4D semantic occupancy generation, where the 3D occupancy and semantic state of the environment are predicted over time. We simulate UAV motion with 6-DoF control in large-scale 3D environments. As UAVX moves along 6-DoF trajectories, our system continuously records UAV observations together with the corresponding 4D semantic occupancy evolution, forming a large-scale benchmark for learning and evaluating future airspace prediction. Experimentally, we benchmark six representative methods on UAVX. The results show that existing methods generally struggle with 4D semantic occupancy generation under complex 6-DoF UAV motion, with temporal consistency remaining a major challenge. Even the best-performing method, GenieDrive, achieves only 65.31% on the temporal consistency metric. Meanwhile, our benchmark shows that methods that explicitly model the temporal evolution of UAV motion tend to achieve better performance, suggesting that motion-aware temporal modeling is a promising direction for future UAV world models. The project page is available at this https URL.

---


### 123. [TwinGuard: Digital Twin based Threat Simulation in Hospital Employee Pre-Onboarding for Public Safety](https://arxiv.org/abs/2612.08591)

**<font color=#1a73e8>作者：</font>** Sharif Noor Zisad, Ragib Hasan  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As hospitals become more digital, systems such as electronic health records, radiology platforms, laboratory services, medication systems, and networked medical devices are becoming increasingly interconnected and complex. This growing complexity increases the risk of cyber threats that can disrupt hospital operations and affect patient safety. To address this challenge, we introduce TwinGuard, a digital twin framework designed to evaluate the cyber and public safety risks of newly hired hospital employees before their accounts are activated on the live network. Rather than relying only on manual review or fixed role templates, TwinGuard allows hospital administrators and security teams to simulate the possible impact of granting specific access privileges. Considering factors such as job role, requested systems, missing security controls, and background check uncertainty, the framework analyzes how an account could reach critical hospital systems, including EHR, PACS, pharmacy, and device management services. TwinGuard combines user centric digital twins, graph based attack path analysis, weighted risk scoring, and rule based decision logic to determine whether access requests should be approved, restricted, reviewed, or rejected. The system helps identify excessive permissions, detect risky attack paths, and recommend controls before access is granted.

---


### 124. [LiveWorldBench: Can Frontier Agents Operate in Live and Real-time Worlds?](https://arxiv.org/abs/2612.08593)

**<font color=#1a73e8>作者：</font>** Prince Zizhuang Wang, Yuding Wang, Yingtao Luo 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents increasingly act in worlds that do not wait for them, from software and games to robots: a dispatch queue fills while the agent reads it, a conveyor keeps moving while it plans a pick, and a match goes on while it chooses a move. Benchmarks for these agents, whether they operate computers or control robots, almost always freeze the world between actions, and the few that let the clock run use worlds built for the test and grade only pass or fail at a single speed. We introduce LiveWorldBench, a benchmark that asks whether agents can operate in real time. Its tasks run on the world's own clock in real software, real games and live robot physics, and each outcome is checked by a task-specific verifier rather than a judge model. A gateway places every look, every input and every world event on one clock, so tasks can also be run at several tempos and under a paused control. We evaluate 18 configurations of frontier and open-weight models, including faster inference tiers and a sweep of reasoning effort. Only 3.7% of trials pass, most tasks are solved by no configuration, and no open-weight model passes a single trial. Agents mostly fail on pace: in 60% of frontier trials the agent acts too late or too rarely for the world. A tempo sweep confirms it: on the tasks that support it, closed models pass 22.9% of trials under the paused control, 12.2% at half speed, 7.6% at native speed and 0.3% at double speed. Faster inference helps only models that already decide well, and more reasoning does not help at all.

---


### 125. [Tropical Boundary Complexity of Deep ReLU Binary Classifiers](https://arxiv.org/abs/2612.08594)

**<font color=#1a73e8>作者：</font>** Jun Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We derive a recursion in depth for the distribution of the squared Frobenius norm of the zonotope generator matrices that govern the decision boundary of a random Gaussian deep ReLU binary classifier. For a network of depth $L$, let $\Gamma_L=\mathbb{E}[Z_L]$ be the expectation of the squared norm $Z_L$ over the distribution of the network parameters. We show that for weight variances $(\sigma_l^2)_{l=1}^{L}$, $\Gamma_L = 8(1+1/\pi)\prod_{l=1}^{L} \sigma_l^2/2$, which holds at finite width and for any bias variance. Our computation of $\mathrm{Var}(Z_L)$ shows that $Z_L$ of a single network concentrates around $\Gamma_L$ when the hidden widths are large compared with the depth. Via Rice's formula, $\Gamma_L$ and the variance of the network output give an estimate of how often a great circle on the input sphere crosses the decision boundary. The estimate approaches the exact crossing rate, with a relative gap of the order of the sum of the reciprocal hidden widths. Monte Carlo experiments agree with the analysis.

---


### 126. [Interpretable Candidate Ranking for Label-Efficient Carotid Ultrasound Annotation Assistance](https://arxiv.org/abs/2612.08596)

**<font color=#1a73e8>作者：</font>** Bo Wen, Yanda Cheng, Marvin M. Doyley  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dense pixel-wise annotation remains a major bottleneck for supervised segmentation in biomedical imaging, particularly when only a small densely labeled dataset is available. This study presents an interpretable candidate-ranking framework for label-efficient carotid ultrasound annotation assistance. Candidate masks are generated automatically using threshold-based and ellipse-grid procedures and are represented by image-appearance, boundary-support, geometric, context/consistency, and candidate-generation source descriptors. Candidates are then ordered using rule-based scoring or learned ranking models. We evaluated 1100 carotid ultrasound images using group-disjoint five-fold cross-validation. Automatic candidate-mask generation achieved a mean candidate-pool oracle Dice of 0.749, with candidate-generation failure in 2.27% of images. Rule-based Score-v3 achieved a mean Top-1 Dice of 0.455, whereas the random-forest regressor achieved 0.662 and reduced the correction-area ratio from 0.977 to 0.561. In the matched low-label comparison, the random-forest regressor achieved higher Dice and lower correction-area ratio than the supervised U-Net at the 1% and 5% nominal label fractions. At 20% nominal labels and above, the U-Net achieved both higher Dice and lower correction-area ratio. U-Net results were based on one label-subsampling repeat per nominal label fraction. These results support candidate ranking as an annotation-assistance strategy when dense labels are very limited, rather than as a replacement for fully supervised segmentation.

---


### 127. [A Two-Trace Criterion for Gyroscopic Stabilization: Orthogonal Compression and Uniform Decay Margins](https://arxiv.org/abs/2612.08600)

**<font color=#1a73e8>作者：</font>** Zeping Hao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Consider a linear mechanical system with positive definite stiffness and symmetric, possibly indefinite, damping. We prove that a real skew-symmetric velocity coupling renders the system exponentially stable if and only if the damping trace and the inverse-stiffness-weighted damping trace are both positive. The sufficiency proof compresses the system along two successive directions, preserving both positive traces, and lifts a stabilizer of the compressed system by a single rank-two coupling. The two trace differences determine the limiting real parts of the fast poles and the leading real parts of the slow poles. We also show that uniform positive decay margins pass to convergent data sequences with positive definite limiting stiffness. A five-dimensional example gives an exact decay certificate and shows why excluding real unstable poles or imposing a prescribed kernel does not suffice. The compression can be iterated without assuming simple stiffness eigenvalues or imposing a bound on their spread. The analysis distinguishes a margin for a fixed stabilizer, a uniform margin for a convergent sequence, and the separate problem of optimizing that margin. A narrow-spectrum estimate gives an alternative sufficient condition for a simpler fixed-basis construction.

---


### 128. [LIME: LIF Compression and Micro-architecture Design for Efficient SNN-Chiplet Deployment](https://arxiv.org/abs/2612.08612)

**<font color=#1a73e8>作者：</font>** Ram Subramanian Iyer, Anubhab, Pramit Kumar Pal 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> As Spiking Neural Networks (SNNs) scale to handle complex tasks, their escalating parameter and compute demands necessitate chiplet-based implementations. However, chiplet-based SNN deployment incurs two distinct challenges attributed to the leaky-integrate-and-fire (LIF) activation: 1) substantial memory requirements for membrane state storage across timesteps, 2) inter-chiplet communication entailed during membrane state updates. Prior SNN optimizations largely target monolithic hardware, overlooking algorithm-chiplet co-design. Chiplet research is centered around artificial neural network (ANN) implementations and dataflow optimizations, neglecting the SNN-specific LIF storage and communication overhead. To this end, we propose LIME, a chiplet-aware LIF compression and architecture optimization framework that minimizes membrane state memory and inter-chiplet communications for LIF operations. LIME exploits spatial redundancy of neuron membrane states to achieve extreme compression with negligible accuracy loss. A complementary chiplet micro-architecture integrates a CoDec module to compress and decompress membrane states at runtime, reducing LIF memory requirements and inter-chiplet traffic. Experimental results show that our method matches or outperforms the accuracy of uncompressed models and prior state-of-the-art approaches while surpassing them in memory footprint and communication latency reduction. On the spike-driven transformer with Imagenet-100 dataset, LIME achieves 32X lower membrane state memory and a 3X higher area-efficiency (TOPS/mm^2), at 0.24\% higher accuracy compared to the baseline without LIME optimization.

---


### 129. [Parallel Ledgers and Damaged Signs in a Digital Khipu Corpus: Detecting Inter-Museum Paired Khipus and Dark-Dye Breakage Bias Across 711 Records](https://arxiv.org/abs/2612.08613)

**<font color=#1a73e8>作者：</font>** Maria Contreras  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Inka knotted-cord records (khipus) are studied as accounting devices and as a candidate non-alphabetic notation. Corpus-based work depends on finding parallel passages across separate physical objects and on understanding how material damage turns signs into missing or misleading entries in digital transcriptions. This exploratory study (v1.0.9) uses the Open Khipu Repository (OKR v2.1.0; 619 specimens) and the Khipu Field Guide (KFG; 711 cord-level workbooks). First, an order-invariant, unrestricted-lag Smith-Waterman sweep over 405 eligible khipus (9,114 candidate pairs), calibrated against 1,000 structured column-and-block null corpora, returns 18 hits in 12 families (P(n_hits >= 18) <= 0.001; expected FDR about 5.6%). It recovers a published Lima-Goteborg pair and flags two candidate families not marked as duplicates: a three-piece Berlin set (KH0192 / KH0470 / KH0469; SW = 226 and 99), in which both smaller cotton khipus insert 21/21 unknotted dark-brown divider cords, and a Paris-Lima pair (KH0097 / KH0586; SW = 431; 92.1% exact agreement among cords intact in both). Second, across 36,992 level-1 pendants, khipu fixed effects with cluster-robust errors show a +24.35 percentage-point breakage excess on dark-brown cords (wild cluster bootstrap p <= 0.0005; khipu-FE logit OR = 6.16). The excess survives deduplication and leave-one-out checks, is concentrated in cotton, and is inconclusive in camelid fiber. Apparent zero-value enrichment in dark cords falls to +2.45 pp (p = 0.076) among intact cords, and subsidiary attachment height shows no breakage protection. The pattern is consistent with iron-mordant dye hydrolysis, and broken dark cords should be treated as missing tokens rather than intentional zeros. Code and data are archived on GitHub and Zenodo.

---


### 130. [Disentangling learning-rate shifts from strategy switches in human reward learning](https://arxiv.org/abs/2612.08619)

**<font color=#1a73e8>作者：</font>** Xingche Guo, Yuan Bian, Yuanjia Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In reward learning tasks, people can change both how strongly feedback updates their expectations and how strongly those expectations guide their choices. Standard reinforcement learning (RL) models hold both the choice policy and learning rate fixed, while recent RL-hidden Markov models (RL-HMMs) allow only the policy to switch across latent states. We introduce strategy and rate switching in reinforcement learning (STARS-RL), a nested family of four RL-HMMs in which the policy, the learning rate, both, or neither can switch between fast- and slow-learning states while learned values carry over across transitions. State-dependent learning rates make values depend on the full state history, breaking standard forward recursion and rendering exact likelihood evaluation intractable. We address this via Monte Carlo maximum likelihood estimation, using particle filtering with ancestor tracing to estimate rates and policies jointly. In both Probabilistic Reward Task (PRT, n=527) and Iowa Gambling Task (IGT, n=617), we find a pattern mirroring an exploration-exploitation trade-off: people learn rapidly when relying on non-value cues, but update slowly when exploiting learned values. Allowing a second learning rate improved held-out PRT prediction across all four cohorts and achieved the lowest Bayesian information criterion in six IGT studies and a ten-study pooled analysis.

---


### 131. [Somewhere in the Chat: Understanding and Supporting Information Recovery in Conversational AI](https://arxiv.org/abs/2612.08625)

**<font color=#1a73e8>作者：</font>** Su Young Kwon, Hyunji Jeong, Boyoung Kwon 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Unlike conventional information archives, conversational AI allows users to recover previously encountered information by retrieving past responses or generating new ones. However, satisfying the same information need does not necessarily preserve earlier wording, decisions, or context. Through interviews and task observations with eight graduate researchers, we examined re-finding and re-asking as information recovery strategies and their associated challenges. We then designed Re-finding Mode and conducted a formative evaluation with seven participants. Natural-language search and contextual previews helped participants identify and judge candidate responses, while several supporting features were difficult to discover. Our findings highlight the distinction between retrieving relevant information and recovering the intended response, offering design implications for contextual verification and reuse in conversational AI.

---


### 132. [ChemFlowAgent: Expert-Audited, Skill-Grounded Multi-Agent Generation of Executable IDAES Chemical Process Simulations](https://arxiv.org/abs/2612.08634)

**<font color=#1a73e8>作者：</font>** Yuxin Lin, Ziyun Zhang, Eldin Wee Chuan Lim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Constructing reliable chemical-process simulations from natural-language requirements requires coordinated decisions about flowsheet topology, thermodynamic models, degrees of freedom, and numerical initialization. Prior text-to-simulation agents have introduced debugging loops, but systems built around proprietary process simulators primarily repair models through external execution feedback. Because the intended flowsheet and intermediate modeling decisions remain implicit, failures are difficult to attribute systematically to planning, specification, or implementation decisions. We present ChemFlowAgent, a LangGraph-based, inspectable workflow for generating IDAES simulations. A Planner translates each request into a structured, machine-checkable Process Specification that explicitly represents the intended unit-operation and stream topology. An IDAES skill library, developed from executable examples in the official IDAES repository, provides reusable patterns for unit construction and initialization. Stage-specific validators examine execution outcomes, while a validation-routed Debug Agent attributes failures to the plan, Process Specification, or generated code and directs repair to the corresponding artifact. We also introduce ChemFlowBench, a benchmark comprising 340 unique natural-language process-simulation requests written by chemical engineering experts. Under a strict evaluation requiring successful IDAES execution, solver convergence, a non-empty official IDAES unit-model inventory, and a valid visible SVG, ChemFlowAgent solves 296 cases (87.06%), outperforming mini-SWE-agent by 25.59 percentage points. These results indicate that explicit intermediate representations, validation-guided repair, and reusable simulator knowledge can substantially improve the reliability of automated process-simulation construction.

---


### 133. [TeamEgoWAM: A Joint World-Action Model for Egocentric Teams](https://arxiv.org/abs/2612.08637)

**<font color=#1a73e8>作者：</font>** Junjue Liao, Jiuming Liu, Myron Mo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Humans achieve coordinated group behavior by anticipating mutual movements and visual changes. However, developing a shared world action model with multi-agent perception and interaction remains an open problem. To this end, we propose TeamEgoWAM, a multi-agent egocentric world action model which jointly forecasts the 3D action of a variable number of people and corresponding future egocentric representations. A unified predictor is shared across all views, where each view reads its own observations together with the action histories of all agents to forecast the future world states and actions of all agents. Integrated with a Wan-based video decoder, TeamEgoWAM can also roll out high-fidelity egocentric videos. Extensive experiments demonstrate state-of-the-art performance on human action prediction, multi-agent world-state prediction, and egocentric video generation. On the Harmony4D and EgoHumans datasets, TeamEgoWAM reduces the joint position error by 13.3%. Our predicted egocentric world states outperform the single-agent counterpart EgoAgent by 31.6 points. Furthermore, our generated egocentric video achieves at least 10.3% lower LPIPS than other multi-agent video world models. Used as a data generator for embodied policies, TeamEgoWAM further lowers the joint error of a Diffusion Policy by up to 11.5%. Code will be released upon publication.

---


### 134. [Emergence and Generalization of Neural Representations: From Learning to Unlearning](https://arxiv.org/abs/2612.08638)

**<font color=#1a73e8>作者：</font>** Hee Bin Yoo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep neural networks have achieved remarkable success, yet their internal mechanisms remain underexplored. In particular, how representations emerge, how they generalize, and how information can be modified are largely unknown, because most studies treat these networks as black-box systems. This dissertation addresses this gap by developing a theoretical framework that models the emergence of learned features under gradient descent using a Hermite expansion and high-dimensional probability. Using this framework, we identify conditions under which unseen data generalize by evaluating whether feature clusters are cohesive and separable. We further show that the learned features reside in subspaces determined by training data statistics. Finally, we provide the first theoretical analysis of the Local Elasticity phenomenon under neural network assumptions, which governs feature emergence. Building on these insights, we propose practical methods to improve transfer learning through feature structure-aware initialization and to mitigate catastrophic forgetting by leveraging Local Elasticity. Overall, this work demonstrates that neural networks can be understood as analyzable systems, where the geometry of learned features fundamentally determines generalization, transfer, and unlearning. These findings provide a principled foundation for more controllable, efficient, and reliable machine learning systems.

---


### 135. [A population-scale multimodal atlas reveals the information boundaries of skin imaging](https://arxiv.org/abs/2612.08639)

**<font color=#1a73e8>作者：</font>** Xinyuan Zhang, Haowei Chen, Kun Qin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Here, we constructed the Skin Image Information Boundary Atlas (SIIBA) using paired RGB, parallel-polarized (PLH), cross-polarized (PLV), and UV images from 109,489 individuals. RGB shared more pixel-level information with either polarized modality than with UV. Across estimator settings, image resolutions, and skin-tone strata, RGB-UV mutual information was lowest in porphyrin regions, intermediate in UV-spot regions, and highest in the remaining valid skin. Five models spanning convolutional, transformer, and diffusion architectures all showed lower full-face errors and closer agreement with measured regional mean intensities for PLH and PLV than for UV. UV errors were highest in porphyrin regions even after rigid translation correction. For regional mean UV intensity, the intraclass correlation coefficient (ICC) reached 0.874 in the forehead green channel with Multi-target U-Net. Yet porphyrin count agreement was low (ICC, 0.014-0.161), fluorescence burden was poorly recovered, and spot localization recall was only 0.018-0.092 within five pixels. Among the 80% of captures with the lowest mean full-face predictive uncertainty for each model, mean absolute count error was 4.8-23.1% lower for porphyrin spots and 3.0-9.1% lower for UV spots than across all eligible captures. In those same images, local intensity error fell in UV-spot regions and rose slightly in porphyrin regions. These findings support RGB-based reconstruction of polarized-light images and estimation of mean UV intensity in selected facial regions. Uncertainty screening can identify groups of images with lower count error, but reliable quantification and localization of follicular porphyrin fluorescence still require direct UV imaging.

---


### 136. [Unbind, Edit, Then Rebind: On Adaptive Editing for Composed Image Retrieval](https://arxiv.org/abs/2612.08640)

**<font color=#1a73e8>作者：</font>** Xuhang Lou, Jun Li, Haomiao Tang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Composed Image Retrieval aims to retrieve the target image given a reference image and a textual modification. Existing methods either overlook fine-grained editing on image components or rely on direct alignment in the fine-grained level without holistic semantics. To address this issue, we propose REBIND, an Unbind-Edit-Rebind pipeline that unbinds components from the holistic visual space, edits them according to the fine-grained modification, and rebinds them back for retrieval. Specifically, we first map the holistic image representations into fine-grained components through a network parameterized with the Cayley transform. The model then learns to distinguish preserved and active components according to the modification text via Partial Optimal Transport and performs adaptive editing. Finally, the edited components are rebound to holistic semantics for retrieval. Extensive experiments on Fashion-IQ and CIRR demonstrate that REBIND achieves state-of-the-art performance.

---


### 137. [Neural Collapse-Informed Initialization with Perturbation Injection in Classification-based Metric Learning](https://arxiv.org/abs/2612.08641)

**<font color=#1a73e8>作者：</font>** Jinhee Park, Hee Bin Yoo, Minjun Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent studies have revealed Neural Collapse (NC) in deep classifiers, where last-layer weights and features align into an equiangular tight frame (ETF), concentrating class information along specific embedding directions. However, conventional fine-tuning typically disregards this structure, initializing task-specific classifier heads randomly. To explicitly leverage this phenomenon, we propose a simple yet effective method for metric learning: (1) initializing the classifier head along each class's NC direction from a pretrained model to preserve the emergent structure, and (2) injecting small isotropic Gaussian noise during finetuning to boost generalization. In addition, we provide a theoretical bound proving that our method explicitly reduces cumulative weight drift from the NC-initialization, compared to standard finetuning. This suggests that our method better preserves the pretrained model's class-specific structure. Empirically, this structural preservation yields Recall@K gains: reduced weight drift correlates with better performance. Concurrent decreases in the Neural Collapse 1 (NC1) measure confirm that stronger intra-class cohesion underlies these improvements. Furthermore, we validate the effectiveness of our method on class-imbalanced benchmarks.

---


### 138. [Ad-Hoc Teamwork from Human Demonstrations](https://arxiv.org/abs/2612.08646)

**<font color=#1a73e8>作者：</font>** Darius Muglich, Niklas Lauffer, Tin Dizdarević 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Human players in cooperative games often rely on conventions: reusable patterns of play that coordinate well when used by the whole team, but can fail otherwise. Evaluating agents in this setting is difficult because human demonstration datasets are usually unlabeled: trajectories do not identify which player, group, or convention produced them. As a result, standard proxy-based evaluations can miss important population diversity. In particular, proxy bots produced by regularised self-play around a pooled behavioural cloning policy can remain concentrated around a single dominant mode of play. We introduce a pipeline for recovering and evaluating this hidden convention diversity from unlabeled demonstrations. Our method first learns latent convention structure from the dataset, then selects a compact set of distinct but plausible conventions, and finally reconstructs each selected convention into a high-performing playable proxy using KL-regularised PPO. A key practical challenge is that KL-regularised PPO is sensitive to the KL penalty, which is often tuned using online interaction. We provide an empirical offline calibration procedure for choosing the requested KL target in the PPO+KL reconstruction settings studied here. On Hanabi, we find that the BC-derived proxy suite is highly concentrated, and that the relative ordering of agents changes when evaluation uses the latent proxy suite instead.

---


### 139. [When FLOP-based Latency Rankings Reverse Across Accelerator Generations](https://arxiv.org/abs/2612.08656)

**<font color=#1a73e8>作者：</font>** Goutham Ganesh Kumar, Ashutosh Kumar, Aditya Ganesh Kumar 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> FLOP counts are widely used as a hardware-independent proxy for inference cost, but execution latency depends on both arithmetic and data movement. For two workloads $a,b$ with $F_a<F_b$ operations and $Q_a>Q_b$ bytes of modeled traffic, the roofline model predicts a unique crossover machine balance $I_c^\star=F_b/Q_a$. It predicts lower latency for workload $a$ below the threshold and for workload $b$ above it. We test this prediction using two BF16 projection workloads with the same input and output widths: a dense projection and a two-stage projection with bottleneck width 512. Across seven tested token counts from 4,096 to 24,576, the two-stage block is faster on TPU v5p, with two-stage-to-dense timing ratios of 0.74-0.83, and slower on TPU v6e, with ratios of 1.05-1.18. At 2,048 tokens, both devices favor the two-stage block. The results demonstrate a cross-device latency-ranking reversal in a controlled workload and illustrate where the peak-specification roofline prediction can miss.

---


### 140. [Model Soups for the Real World: Merging Specialists Across Data Partitions](https://arxiv.org/abs/2612.08664)

**<font color=#1a73e8>作者：</font>** Gaurav Iyer, Evan Shelhamer, David Rolnick  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> For many real-world applications, foundation models are finetuned to create models that are tailored to a particular ``partition'' (\eg a region, location, or site). However, these specialists rarely generalize to other partitions. Training on data from different partitions can help, but data is often siloed due to privacy, security or ownership restrictions. Therefore, users seeking their own specialist models may only have access to other specialists, along with varying amounts of target data and training budgets. In analogous multi-task learning settings, model soups -- parameter space combinations of multiple finetuned models -- have proven successful, but existing evaluations do not consider the constraints that real-world applications pose. To this end, we design distributed-data tasks across different domains and study the usefulness of model soups when allowing for different amounts of data and training budgets. With minimal target data, greedy soups are the best option. However, greedy soups depend on specialist evaluation, which can be unreliable with limited labeled data. In this case, we show how users can use unlabeled data to improve the mixing weights of the soup without the need for any validation data. Finally, with labeled target data, soups provide a reliable starting point for adaptation across training budgets: after linear probing, they match or outperform the best specialists, and are better initializations for full finetuning compared to the original foundation model. Overall, our work shows model soups can be valuable for geographic generalization, with different promising methods of using them depending on the resources available to each user.

---


### 141. [Causilo 1.5 Technical Report](https://arxiv.org/abs/2612.08668)

**<font color=#1a73e8>作者：</font>** Minho Jeong, Jinmo Lee, Yoonseop Choi 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce Causilo 1.5, an open-weight tabular foundation model that sets a new state of the art across ten benchmarks spanning general tabular, multimodal, and scientific prediction. It reaches 2,037 Elo on TabArena and 1,455 on BeyondArena. Shared cell processing and repeated exchanges with row summaries preserve column-order invariance with attention linear in feature count. Pretrained entirely on synthetic tables, the same classifier (275M) and regressor (277M) transfer without fine-tuning and lead in 18 of 21 text and image encoder settings. From a single estimator to the full ensemble, Causilo 1.5 advances the accuracy-runtime frontier.

---


### 142. [HAPE: Hybrid Alignment of Pretrained Encoders for Face-Voice Association Across Languages and Gender](https://arxiv.org/abs/2612.08687)

**<font color=#1a73e8>作者：</font>** Shuokun Cheng, Shuang Yang, Yuheng Fan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The Face-voice Association across LAnguages and Gender (FLAG) 2027 challenge requires face-voice association models to generalize to languages unheard during training without relying on gender cues. For this target, we build shared face-voice embedding spaces on pretrained face and speech encoders, using two types of branches: one learns embedding heads with a bidirectional cross-modal contrastive loss, while the other fits canonical correlation analysis (CCA) projections to identity prototypes in closed form, without backpropagation. Under the gender-constrained protocol, iterative nullspace projection (INLP) is applied to remove gender directions from the embeddings, and branch distances are averaged with equal weights. Our system ranks fourth with an average equal error rate (EER) of 16.25%. Code: this https URL.

---


### 143. [FRESH: Keeping Residual Caches Fresh to Track Full Attention in Sparse Diffusion Transformers](https://arxiv.org/abs/2612.08694)

**<font color=#1a73e8>作者：</font>** Chengwu Long, Lichen Ma, Yu He 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Attention consumes the majority of the computational time in video DiT. Sparse attention can reduce this cost while discarding the collective contribution of unselected tokens, and thus inevitably degrades the generation quality. Residual reuse recovers this contribution by caching the difference between the outputs of full and sparse attention at the refresh step and adding it back at subsequent reuse steps. We point out that, with residual reuse, the difference between the recovered output and the full attention output at the reuse step equals the difference between the cached residual and the current residual. We observe that refresh requirements vary across attention heads and prompts, and that shrinking the cached residual reduces reuse error. These observations motivate FRESH, which improves residual reuse in two complementary dimensions: adaptively allocating a limited refresh budget and shrinking the residual to be reused. Head-wise Refresh estimates each head's reuse error using a small set of probe queries and allocates a shared refresh budget online according to these errors. Residual Shrinking uses current cluster means to estimate the unselected tokens' contribution at every step and caches the remaining residual to reduce reuse error. On Wan2.1, HunyuanVideo, and MiniMax-H3, FRESH improves PSNR over MC-Sparse by 1.02--2.41 dB while achieving 1.47$\times$--1.71$\times$ denoising speedups over full attention.

---


### 144. [D-CMEG: Learning Deformable Cross-Modal Emotion Graphs for Talking Head Emotion Editing](https://arxiv.org/abs/2612.08696)

**<font color=#1a73e8>作者：</font>** Haijie Yang, indi Bao, Hongliang Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Talking head emotion editing aims to modify facial expressions toward a desired emotion while preserving the speaker's identity and speech-driven articulation. Existing cross-modal approaches lack explicit geometric organization of emotion categories and intensity levels, limiting the distinctiveness and graded control of facial expressions. We propose D-CMEG, a framework that learns deformable cross-modal emotion graphs for talking head emotion editing. Coupled audio and visual graphs represent emotion categories and intensity levels as learnable nodes, with node differences encoding transitions between emotional states. Their geometry adapts through category-specific directions and nonuniform intensity intervals, while a cross-modal mapping translates audio feature transitions into facial expression transitions. The resulting graph-based transformations guide expression prediction, connecting the learned emotion geometry to video generation. This formulation organizes pairwise emotion transformations within a shared structure while accommodating modality-specific variations, supporting more discriminative emotion editing and finer control over expression intensity. Extensive experiments on the MEAD and CREMA-D datasets demonstrate that D-CMEG improves emotion accuracy by 15.22% and 44.93%, respectively, over state-of-the-art methods.

---


### 145. [DiSteal: Evaluating Unauthorised Distillation and Its Defences](https://arxiv.org/abs/2612.08698)

**<font color=#1a73e8>作者：</font>** Ashley Hoi-Ting Au, Meghdad Kurmanji, Philipp Wiesner 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Knowledge distillation is a standard technique for compressing models. However, it can also enable unauthorised capability transfer from proprietary models to an adversary model. Industry reports indicate that such extraction occurs at substantial scale, but they provide few reproducible details. Meanwhile, existing studies use different assumptions about attackers, API access, resource budgets, and acceptable utility loss, making it difficult to compare antidistillation approaches across settings. We introduce DiSteal, a protocol for the joint evaluation of unauthorised distillation and antidistillation defences. DiSteal supports different data acquisition policies and distillation methods, and measures capability transfer alongside acquisition and training costs, teacher utility, teacher similarity, and detectability. We instantiate DiSteal with four distillation methods, and ten antidistillation and watermarking defences across mathematical reasoning, code generation, and instruction following, using four teachers and five student models. We find that: (a) no distillation method consistently dominates across budgets and model pairs, and more data does not guarantee better transfer; (b) antidistillation often sacrifices more teacher utility than student performance, with protection weakening at larger budgets; (c) defence effectiveness depends on the student and fine-tuning configuration, with LoRA students more vulnerable to truncation; and (d) capability transfer and defence effectiveness vary substantially across tasks.

---


### 146. [Ordinally Referenced Image Editing: ORIE-Bench and the MorEdit Verification-Guided Agent](https://arxiv.org/abs/2612.08699)

**<font color=#1a73e8>作者：</font>** Xiaohaoyang Lei, Kai Cheng, Haojie Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Instruction-guided image editors can produce plausible results while changing the wrong member of a repeated category. This failure reveals a gap in current evaluation, which often overlooks whether the intended source instance was edited. We formulate Ordinally Referenced Image Editing (ORIE), where targets are identified by category, spatial order, and rank, and correctness jointly requires target assignment, edit fulfillment, content preservation, and perceptual quality. We introduce ORIE-25K, a multi-category dataset, and ORIE-Bench, a person-centered benchmark that evaluates both individual criteria and their joint satisfaction. We further present MorEdit, a verification-guided agent that grounds ordinal referents, performs localized edits, and uses structured quality assurance with bounded recovery. Across single- and multi-target settings, MorEdit achieves the strongest joint success among the evaluated general-purpose and target-aware editors. Ablation and transfer studies support its design and cross-category behavior, while blinded human judgments corroborate the evaluation and favor MorEdit. Together, our framework makes source-relative target identity measurable, advancing reliable image editing in scenes with repeated instances.

---


### 147. [A Structural Theory of Actor-Critic Decoupling in Federated Offline Reinforcement Learning](https://arxiv.org/abs/2612.08702)

**<font color=#1a73e8>作者：</font>** Haowen Lan, Nan Yang, Dong Yuan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated offline actor-critic methods commonly reuse a single client-weight vector for both value estimation and policy improvement, implicitly treating client importance as universal across the two modules. We show that client value is instead target-relative: because the critic and actor learn against different population targets, these targets can induce different, and even reversed, rankings over the same heterogeneous clients. We formalize client value through module specific one round update errors. Under mean-orthogonal client errors, a shared aggregation vector is optimal for both modules if and only if the critic and actor error profiles are proportional. On an explicit FORL family indexed by a target specialization parameter $e$, even the oracle-best shared vector incurs an $\Omega(1/e)$ worst-module penalty relative to module-specific aggregation. The gap therefore reflects a restriction of the decision space rather than a lack of information. We next characterize the identifiability of intrinsic profiles from communicated update differences. With $R$ independent replicated transcripts, the profiles are recovered at an $R^{-1/2}$ rate, while the induced excess aggregation risk decays as $O(R^{-1})$. Using full second-moment matrices, we establish guarantees that remain valid under correlated client errors. For ordinary local SGD without transcript replication, we derive client-local trajectory certificates and show that their ability to recover target relative weights depends on projective rather than absolute calibration. Together, these results establish target-relative weighting as a structural and statistically recoverable principle for federated actor-critic aggregation.

---


### 148. [Physics-Informed Neural Networks for Field-Scale Groundwater Flow in Heterogeneous Aquifers: Multi-Scale Fourier Features and a Head-Stream Function Formulation](https://arxiv.org/abs/2612.08706)

**<font color=#1a73e8>作者：</font>** Yifei Zong, Alexandre M. Tartakovsky  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physics-informed neural networks (PINNs) embed governing equations into network training, providing a mesh-free framework for groundwater simulation and inversion. However, subsurface applications have focused largely on synthetic problems, and PINN accuracy on strongly heterogeneous, field-scale aquifer models remains uncertain. We identify two error mechanisms that intensify as the correlation length of the conductivity field decreases. First, spectral bias limits the ability of standard networks to resolve fine-scale conductivity variations; we mitigate this bias using a multi-scale network with learnable Fourier features. Second, the strong-form PINN loss exhibits frequency error bias: because its residual contains second derivatives of the head, it penalizes fine-scale head errors far more strongly than the large-scale errors that control regional flow. To address this issue, we introduce the head--stream function PINN (HSF-PINN), in which the Darcy flux is represented as the curl of a stream function. Mass conservation and all Dirichlet and Neumann boundary conditions therefore hold by construction. The HSF-PINN loss involves only first derivatives and provides energy-norm measures of the head and flux errors. On a groundwater flow model of the $1{,}517$~km$^2$ Hanford Site, with a transmissivity contrast of approximately $9\times10^5$, the HSF-PINN reduces the head root-mean-square error from $2.29$~m for the strong-form PINN to $0.025$~m under identical training budgets, and reduces the relative $\ell^2$ flux error from $1.53$ to $0.14$. These results demonstrate that addressing both biases enables accurate PINN solutions of a strongly heterogeneous, field-scale flow problem, supporting further development toward site-specific inverse and uncertainty quantification problems.

---


### 149. [Robust Advisory Autonomy for Traffic Optimization via Hierarchical Adversarial Reinforcement Learning](https://arxiv.org/abs/2612.08707)

**<font color=#1a73e8>作者：</font>** Haohan Yang, Bizhao Pang, Duc-Thinh Pham 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Centralized coordination of autonomous agents' movements improves operational performance of multi-agent traffic systems, but the large-scale deployment of full autonomy remains constrained by safety-assurance requirements. Advisory autonomy, in which a centralized policy generates real-time driving advisories to human operators, practically integrates system-level coordination with human oversight to ensure operational safety. However, human involvement introduces two inherent sources of variability, i.e., compliance errors and partial participation. To address these issues, we develop hierarchical action-adversarial reinforcement learning, wherein an adversary models human non-compliance through structured action deviations, while the advisory policy is optimized for robustness against their worst-case effects. In addition, an inter-agent autoregressive mechanism is designed to sequentially generate joint guidance for participating human operators, thereby enabling adaptive coordination across varying participation configurations. We conduct extensive experiments in both airport surface and roadway traffic systems under diverse forms of human non-compliance. Compared to competing baselines, our approach demonstrates superior robustness in maintaining safety while minimally compromising traffic efficiency.

---


### 150. [VeriLing: A Linguistic Measurement Framework with a Formally Verified Core](https://arxiv.org/abs/2612.08710)

**<font color=#1a73e8>作者：</font>** Yanjie Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Understanding the details of an extended AI answer involves predicting word combinations, integrating syntactic dependencies, and recovering compressed relations and meanings. Linguistic research identifies concrete phenomena associated with these processing demands. Measuring them requires decisions about input representations, construction boundaries, semantic classifications, and counting units. We introduce VERILING, a linguistic measurement framework with a formally verified core. The framework gives executable specifi- cations for six construction families: rare combinations, long dependencies, object relative clauses, stacked nouns, denominal verbs, and inanimate subjects with animate verbs. Python supplies parsed and classified facts; Lean executes selection, measurement, and scoring rules, with machine-checked guarantees for structural validity, count and distance bounds, and scoring invariants. An additional event semantics supports verified derivations of contextual evidence at lexical uses. We instanti- ate the framework on 419 conversations from seven agent endpoints across medicine, coding, and telecommunications, totaling 837,994 mea- sured words. Controlled specification tests and exact replay check executable behavior, while the resulting profiles reveal distinct domain concentrations of the six phenomena. VERILING connects linguistic operational definitions to explicit computations, proved properties, and reproducible conversational measurements.

---


> [!TIP]
> 当前位于：**101-150**（第 3/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
