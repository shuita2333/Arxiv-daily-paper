# 📦 其他研究 | 2026年12月07日

> 本类共 **323** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-323](./part-07.md)

---

### 51. [Observability-Aware Surface-Driven Liver Navigation: Calibrated Per-Target Certificates and Sensing Decisions](https://arxiv.org/abs/2612.04794)

**<font color=#1a73e8>作者：</font>** Bowen Xiang, Haoran Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Objective: Surface-driven liver navigation estimates where hidden targets moved but not, per target, whether the estimate can be trusted, whether more surface data could help, or what to measure instead. We answer these three questions with measured error rates. Methods: Nested Gaussian conditioning of a finite-element registration posterior splits each target's uncertainty into an access floor, a model-error floor, a sensor-limited and an acquisition-limited part, each mapped to an action: escalate to a subsurface modality, improve the model, improve sensing, or acquire more views. The probability that the error is within a tolerance certifies the target, and an identifiability rule states which error terms surface data can calibrate. Certificates and calls were tested on real phantom deformation from two sources, an independent nonlinear simulator and one porcine liver in vivo, with pre-registered criteria. Results: On an independent laboratory's phantoms (pre-registered; simulated surface crops), 95% coverage was 0.954, and 1.3% of targets certified at 5mm exceeded 5mm, against 7.3% of all targets. Small anterior views broke the certificates through rigid-pose ambiguity; larger views restored them. In simulation, calls made before incision held and goal-oriented views beat strain-energy guidance. In vivo, the pre-registered test failed. Conclusion: Per-target certificates can be calibrated and turned into sensing decisions, but only with interior error calibrated on comparable tissue and a view that fixes the rigid pose. Significance: The method gives surfacedriven navigation a per-target test of whether surface data suffice and of what to measure next, such as intraoperative ultrasound.

---


### 52. [GEAR: Bridging the Planner-Actor Gap via Gradient-Aligned Policy Extraction](https://arxiv.org/abs/2612.04799)

**<font color=#1a73e8>作者：</font>** Yao-Hui Li, Xin Li, Hasnaa Bennis 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hybrid model-based reinforcement learning (MBRL) integrates lookahead planning with actor-critic optimization for exceptional sample efficiency. However, this decoupled architecture suffers from a critical planner-actor mismatch. Existing policy alignment methods face a structural dilemma: forward KL triggers mode-covering objective conflicts, while reverse KL relies on brittle proxies that bottleneck expressivity. To address this challenge, we propose Gradient-Embedded Alignment Regularization (GEAR), a unified in-sample extraction framework. At its core, we derive a first-order geometric alignment metric from the continuous-time Hamilton-Jacobi-Bellman (HJB) equation to evaluate action evolution against the local value gradient. By embedding this metric as an absolute modulation weight, GEAR eliminates spurious imitation and transforms the inherently diffuse forward KL into a focused, mode-seeking objective. Evaluations on the challenging HumanoidBench suite demonstrate GEAR achieves significantly higher sample efficiency and asymptotic performance than state-of-the-art baselines. The project code is available at this https URL.

---


### 53. [NLtoInsight: A Multi-Agent Framework for Large Scale Scientific Data Exploration](https://arxiv.org/abs/2612.04801)

**<font color=#1a73e8>作者：</font>** Ishrat Jahan Eliza, Arleth Salinas, Zhimin Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Scientists face major visualization challenges with increasingly massive and complex datasets that reach terabytes or petabytes, which demand custom infrastructure, substantial computational power, and deep visualization expertise to transform into meaningful, explorable visualizations. To address this barrier, we propose a new framework, NLtoInsight, that provides a natural language interface, enabling non-visualization experts to explore complex, large-scale scientific data without writing a single line of code to handle the underlying computational and visualization complexity. NLtoInsight is designed as a multi-agent system that combines dataset context with empirical performance to automate insight generation from large-scale dataset exploration in a resource-constrained setting. We evaluate NLtoInsight on four scientific datasets ranging from gigabytes to petabytes, across 88 natural language queries, with various time budgets, using commodity hardware. Alongside, we conduct user studies with domain scientists and visualization experts. The results show that NLtoInsight's results are valid for 76.2\% of key insights, compared with 56.4\% for a single-agent ReAct baseline with the same inputs, while making estimated resource-fidelity trade-offs and limitations explicit through an inspectable workflow.

---


### 54. [Your 3D Tracker Can Do Better Without Retraining](https://arxiv.org/abs/2612.04828)

**<font color=#1a73e8>作者：</font>** Seokyeong Lee, Jahyeok Koo, Seokju Cho 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D point tracking remains constrained by the scarcity of ground-truth annotations, limiting the generalization of learned trackers to real-world scenes. Recent advances have primarily addressed this limitation through improved tracking architectures and training strategies, yet depth drift and jitter often persist in real-world predictions. In this paper, we show that 3D point trackers can be improved without retraining through per-scene, post-hoc optimization. We identify two sources of geometric redundancy that constrain time-varying tracking errors: repeated observations of static points provide constraints on frame-dependent depth and camera-scale inconsistencies, while trajectories on the same moving object constrain its motion despite noisy individual depth estimates. Building on this insight, we introduce TrackOpt, which refines pretrained 3D tracks by aligning static observations in a shared world coordinate system and fitting coherent motion to groups of tracks belonging to the same moving object. Across diverse pretrained trackers, TrackOpt improves APD by up to 6.5 points on TAP-Vid-3D and 5.8 points on HOT3D through post-hoc refinement, without retraining. Our code will be publicly released upon acceptance.

---


### 55. [HiDi: Long-Horizon World Model Pretraining in High-Dimensional Semantic Space](https://arxiv.org/abs/2612.04834)

**<font color=#1a73e8>作者：</font>** Mirlan Karimov, Boyang Zheng, Julian Wiederer 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Driving world models typically operate in highly compressed latent spaces learned with a reconstruction objective, trading away semantic structure for compactness. The high-dimensional features of frozen foundation encoders carry strong semantics, and representation autoencoders have shown that they can be generated directly for images. However, they are widely believed to be unsuited to long-horizon autoregressive generation, as rollouts degrade rapidly. In this work, we challenge this belief. We introduce HiDi, the first world model to generate long-horizon driving video autoregressively in the uncompressed 768-dimensional feature space of a frozen DINOv2-B encoder, with a single flow matching transformer and no feature compression. High dimensionality does not preclude long-horizon generation: short-chunk rollouts deteriorate in both 768- and 16-dimensional spaces. Predicting chunks of frames jointly lowers FVD at 16 s about eightfold over single-frame targets, and self-rollout fine-tuning reduces the remaining exposure bias. On four driving evaluation sets, HiDi is on par with the strongest prior model, Orbis 2, and surpasses it after self-rollout fine-tuning with a single predictor, 2.4x fewer parameters, about 40% less training data, and 2.1x faster generation. Its internal features retain the semantics of the encoder, reaching 61.6 mIoU on Cityscapes and 3.67 RMSE on KITTI depth, outperforming Orbis 2. Code and model weights will be released.

---


### 56. [ViTAE: Towards Bridging the Visual-Tactile Gap Through Cross-Prompted Context Prediction](https://arxiv.org/abs/2612.04844)

**<font color=#1a73e8>作者：</font>** Chen Guo, Ting Zhang, Aiping Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Learning coordinated and complementary visual-tactile representations is essential for robots to interact with the physical world. Existing multimodal self-supervised learning relies on inter-modal global information alignment or intra-modal semantic structures reconstruction. However, inherent spatial inconsistencies exist between visual and tactile images impede cross-modal semantic alignment, which remains under-explored in existing methods. To address this issue, we present Visual-Tactile masked AutoEncoder (ViTAE) by collaborating masked data modeling with a challenge pretext task, called cross-prompted context prediction. The task takes source modality to predict the target modality conditioned on contextual prompts in latent space, thereby enhancing implicit spatial interaction between vision and touch. ViTAE constructs an architecture with the encoder followed by parallel decoder and predictor branches. For masked data modeling, it extends uni-modal encoder-decoder to multimodal for reconstructing masked raw visual and tactile images. For cross-prompted context prediction, a predictor takes patch latent from the encoder, conditioned on learnable queries and contextual prompts, to predict patches latent of the target modality. Experimental results demonstrate that ViTAE achieves competitive performance on extensive visual-tactile downstream tasks.

---


### 57. [Parallax: Streaming Polyp Segmentation via Spatial and Temporal References](https://arxiv.org/abs/2612.04845)

**<font color=#1a73e8>作者：</font>** Yuyan Zhang, Lei Zhang, Maozhe Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online video polyp segmentation is challenging because polyps often exhibit subtle appearance differences from surrounding mucosa, and these differences must be tracked across frames despite camera motion and illumination changes. Existing methods typically strengthen frame-wise features or aggregate temporal context, but do not explicitly connect local appearance contrast with its persistence over time. Rather than designing intricate feature extractors or complex temporal aggregators, we formulate online video polyp segmentation directly around these two comparisons. We present Parallax, a streaming segmentation framework built on a Spatial Reference and a Temporal Reference. Within each frame, the Spatial Reference estimates a feature distribution from predicted contextual regions and represents each location by its standardized deviation from this distribution. Across frames, the Temporal Reference transports a fixed-size matrix state via local correspondences and updates it through a Protected Delta rule, which projects queries, keys, and erase directions onto the subspace orthogonal to the reference direction, reducing interference from dominant contextual responses and preserving discriminative cues in memory. Notably, even the single-frame baseline equipped only with the Spatial Reference outperforms previous video polyp segmentation methods that exploit temporal context. With both references, Parallax achieves 88.06% Dice on challenging SUN-SEG-Hard subset, while running at 85.5 images/s, approximately 2$\times$ the throughput of STDDNet and 4$\times$ that of SALI, with constant memory overhead independent of video length.

---


### 58. [EWC-IA3: Adapter Geometry Determines Forgetting in Continual Parameter-Efficient Fine-Tuning](https://arxiv.org/abs/2612.04849)

**<font color=#1a73e8>作者：</font>** Xiaoyan Li, Lanpei Li, Massimo Coppola 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continual PEFT methods often treat forgetting as a standalone problem, adding mechanisms to isolate task updates while largely overlooking adapter parameterization. We find that pretrained models naturally exhibit a diagonal-dominant activation-space Fisher, which should reduce cross-task interference. Unfortunately, we show that LoRA induces interference through the cross-factor coupling of its parameterization. Instead, the diagonal-dominant Fisher structure of the pretrained model is preserved by IA$^3$, maintaining the favorable geometry of pretrained features. When IA$^3$ is trained sequentially, it does not introduce additional cross-task interference, even without an explicit interference-control mechanism. On the 100-task ImageNet-R stream, IA$^3$ adapted sequentially (Seq-IA$^3$) reaches 65.21% accuracy, close to the strongest continual learning baseline at 66.62%. Furthermore, the diagonal-dominant Fisher structure of IA$^3$ aligns naturally with EWC's diagonal approximation; incorporating EWC enables IA$^3$ to further improve accuracy to 72.02% on the same benchmark stream. In vision-language experiments, it achieves the strongest continual learning performance while retaining zero-shot transfer capabilities. Overall, this paper shows that parameterization matters in continual learning, and suboptimal PEFT adapters can increase forgetting by adding parameter coupling. Code is available at this https URL.

---


### 59. [MOTSR: Learning Multi-Order Temporal Dynamics with Spatial Residuals for Generalizable AI-Generated Video Detection](https://arxiv.org/abs/2612.04851)

**<font color=#1a73e8>作者：</font>** Hang Wang, Chao Shen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in video generation have made AI-generated videos increasingly realistic, posing significant challenges to reliable authenticity verification. Although temporal dynamics provide valuable forensic cues, summarizing them with predefined statistics may discard discriminative structure in frame-level feature trajectories. Furthermore, temporal modeling alone may overlook spatial characteristics relevant to video authenticity. To address these limitations, we propose MOTSR, a dual-branch framework that learns multi-order temporal dynamics with spatial residuals for generalizable AI-generated video detection. Specifically, we derive first- and second-order differences from pretrained visual features and jointly encode them with the original frame representations to capture multi-order temporal patterns. In parallel, a lightweight convolutional branch learns fine-grained forensic representations from high-pass spatial residuals. Both branches are jointly optimized using fused and auxiliary classification objectives, while their video-level logits are averaged for final prediction. Extensive experiments on five benchmarks covering 46 generators demonstrate that MOTSR achieves a mean AP of 98.34\%, AUC of 98.38\%, and ACC of 89.73\%, consistently outperforming 18 representative baselines. Code and pretrained models will be released at this https URL.

---


### 60. [BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation](https://arxiv.org/abs/2612.04855)

**<font color=#1a73e8>作者：</font>** Weikai Huang, An Yan, Luyu Yang 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating 3D assets from text, images, or multiple views requires reconciling semantic understanding with geometric precision. Yet existing 3D generators largely specialize in individual input modalities, and it remains unclear how to unify them without sacrificing generation quality. We introduce BLIP-3D, a unified model for text-to-3D, image-to-3D, and multi-view-to-3D generation. BLIP-3D conditions a shared native 3D generator on complementary vision-language and dense visual representations. To train it, we release two datasets: BLIP3D-Real, 646K real assets sampled from Sketchfab and Software Heritage that we filter, clean, and annotate with multi-granularity captions and per-part material descriptions, and BLIP3D-Synthetic, 482K new synthetic assets for concepts that real collections lack. Beyond unifying these tasks, we systematically investigate the representations, architectures, and data needed for unified 3D generation. Our analysis reveals that dense visual features are essential for geometric fidelity, while vision-language representations improve material generation and compositional understanding. Surprisingly, text and images largely share the same generative computations, but fusing the stages of 3D generation offers little benefit over a cascaded architecture. Across three tasks, BLIP-3D outperforms strong open baselines: in image-to-3D it improves geometry and all seven material metrics, and annotators prefer it in 60% of comparisons, against 22% for the next model; in text-to-3D it is closest to the reference objects, preferred in 67% of comparisons, and binds attributes to the right parts in 90% of compositional prompts, against 58% for TRELLIS-text; and with four unposed views it raises opposite-side similarity from .804 to .858. We release weights, data, benchmark, and code.

---


### 61. [Is One Unified Embedding Good Enough? Decoupling Tactile Representations via Physics-Oriented Expert Post-Training](https://arxiv.org/abs/2612.04871)

**<font color=#1a73e8>作者：</font>** Chen Guo, Wenxi Liu, Wei Zhai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding physical interactions involves inferring object properties and contact states from tactile cues that reflect local deformation and force variations. Optical tactile sensors capture these cues as visual patterns that encode intertwined physical factors. Current methods typically learn a unified embedding to support diverse tactile data and tasks from such observations, while static and dynamic tasks rely on different aspects of contact information. In this paper, we propose \textbf{TA}ctile \textbf{L}ow-rank \textbf{D}ecoupled \textbf{E}xperts (TALDE), a self-supervised post-training framework that promotes tactile property specialization through decoupled low-rank experts built upon pretrained tactile encoders. Guided by physics-oriented proxy objectives, experts are encouraged to specialize in geometric structure, mechanical response, and temporal dynamics without physical annotations or downstream task supervision. Experts complement the original unified embedding with physics-oriented features, enhancing its versatility across both static and dynamic tactile tasks. TALDE achieves consistent improvements across diverse tactile encoders and benchmarks, averaging 7.5\% in roughness recognition and 13.3\% in slip detection compared to pretrained baselines. Further analyses reveal complementary representation utility, and distinct expert responses associated with the physical properties.

---


### 62. [The Edge of Stability Modifies Non-Euclidean Mirror Descent Geometries](https://arxiv.org/abs/2612.04880)

**<font color=#1a73e8>作者：</font>** Salah R. Chikhi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When training neural networks with large step sizes, gradient descent typically operates at the edge of stability (EoS), where the sharpness of the loss remains close to $2/\eta$ and the loss oscillates while decreasing over longer timescales. In this paper, we investigate how the edge of stability affects mirror descent. We empirically observe that, across a range of mirror maps and neural network architectures, the largest eigenvalue of the Hessian preconditioned by the mirror metric approaches the same threshold $2/\eta$. We also characterize how the asymmetry of the Bregman divergence affects descent at large step sizes. Our main contribution is the empirical proof of an EoS and the derivation of a central flow for mirror descent, a differential equation approximating its time-averaged trajectory. Unlike in gradient descent, where the oscillations induce an implicit regularization of the loss, we find that in mirror descent they also modify the geometry of the optimizer itself. In particular, for separable mirror maps, the oscillations can either increase or decrease the effective learning rate of each coordinate, depending on the choice of mirror map. Our preliminary experiments show that the proposed central flow closely tracks the evolution of the training loss and generalized sharpness of mirror descent at the edge of stability.

---


### 63. [RoBlock: Wide and Deep Scaling of Recommender Systems via Embedding Collapse Mitigation](https://arxiv.org/abs/2612.04890)

**<font color=#1a73e8>作者：</font>** Guoming Li, Jian Yang, Junwei Pan 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern industrial recommender systems rely on scaling model capacity to improve performance, yet their effectiveness is fundamentally limited by embedding rank collapse, where embedding matrices lose representational capacity as models grow. Existing solutions focus mainly on width-wise scaling via multi-embedding, which parallelizes multiple embedding tables and has shown success in alleviating collapse. However, these methods configure only the initial embedding layer and fail to address depth-wise embedding collapse, which intensifies with increasing model depth and restricts benefits of deeper architectures. We propose RoBlock, a stackable building block that delivers dimensionally-robust embeddings by mitigating collapse across width and depth. RoBlock integrates three key components: (1) spectrum rebalancing through rank-1 update normalization to restore the spectrum distribution of embeddings, (2) an embedding decoupler guided by the Hilbert-Schmidt Independence Criterion (HSIC) to extract independent components while preserving spectrum robustness, and (3) embedding regeneration via a field-wise multi-head router to regenerate non-collapsed embedding sets, achieving benefits of multi-embedding within each block. Theoretical analysis establishes sufficient conditions under which RoBlock mitigates both width- and depth-wise collapse, and extensive experiments confirm that RoBlock consistently alleviates embedding collapse across layers and delivers significant gains with notable efficiency, and that the gains amplify as model width and depth scale.

---


### 64. [CROSS-TRACE: Cost-Sensitive Linkage Auditing for Heterogeneous Security Alerts under Uncertain Evidence](https://arxiv.org/abs/2612.04900)

**<font color=#1a73e8>作者：</font>** Halil Dursunoglu, Kaan Sulkalar  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Two security monitors may report alarms without recording whether they refer to the same event. We study the cost of checking those links before deciding whether the monitors' combined benign false-alarm rate meets a specified limit. Using constructed pairings of HAI industrial scores and CIC-IDS2017 network scores, we examine exact finite-population bounds when the second monitor's alarm total is uncertain and some linkage replies may be incorrect. A cost-sensitive planner chooses the next record to inspect, but its predictions cannot alter the conditions for a valid decision. With 400 constructed benign pairs, the same marginal alarm counts allow combined false-positive rates between 5.25% and 10.25%. Active ordering can reduce verification work relative to random inspection, although a cheapest-first rule performs as well or better in some scenarios. The experiments establish properties of a controlled linkage audit, not independent corroboration or field performance.

---


### 65. [Dynamic Mechanomyography Analysis for Muscle-State-Aware Closed-Loop Functional Electrical Stimulation](https://arxiv.org/abs/2612.04904)

**<font color=#1a73e8>作者：</font>** Xiao Jin, Cong Liub, Bo Xiao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Continuous monitoring during functional electrical stimulation (FES) is challenging because stimulation artifacts can obscure surface electromyography. We developed an integrated mechanomyography--FES (MMG--FES) framework that uses muscle mechanical responses to guide stimulation. A capacitive MEMS microphone-based module recorded MMG during active FES across nine muscle groups. Root mean square (RMS), mean power frequency, spectral entropy, and dynamic indices characterized response amplitude, spectral organization, and temporal evolution. An exploratory long short-term memory classifier evaluated three index-derived operational categories (Maintain, Escalate, and Stop) using a random 70:30 sequence-level split. A five-round feasibility study involved five male participants receiving MMG-guided ($n=3$) or fixed-duration ($n=2$) stimulation. Mean cumulative stimulation time was 129.8~min versus 181.6~min, respectively, corresponding to 28.5\% less stimulation time. In post-recovery elbow-flexion assessments using a 2~kg dumbbell, all feedback participants showed higher task MMG RMS and lower within-task RMS variability in the final round than in the first. Additional tests showed comparable RMS during 1.5~h of wear, simulated perspiration, and ambient noise, while loose attachment attenuated the response. These findings support stimulation-compatible MMG sensing and preliminary feasibility of feedback-guided stimulation; strength gains and comparative training efficacy require further evaluation.

---


### 66. [GAMMA: A Feed-Forward 4D Gaussian Reconstruction Model for Novel View Synthesis of Monocular Videos](https://arxiv.org/abs/2612.04905)

**<font color=#1a73e8>作者：</font>** Weiqi Zhang, Junsheng Zhou, Xuancheng Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present GAMMA, a feed-forward model that reconstructs 4D Gaussian Splatting from monocular videos, enabling dynamic novel view synthesis in real-time. Most existing approaches for dynamic scene modeling require multi-view videos as input or costly per-scene optimization. In contrast, GAMMA learns a unified 4D scene representation from monocular videos and directly predicts 4D Gaussian primitives within seconds. The key insight of GAMMA lies in its unified Gaussian reconstruction model, which jointly estimates temporally consistent geometry, appearance, and motion from the input video. We train GAMMA on a mixture of synthetic and real-world videos, and it reconstructs an input clip in a single forward pass without per-scene optimization. The reconstructed GAMMA representation supports interactive scene exploration via real-time rendering across timesteps and local viewpoints. Extensive experiments demonstrate that GAMMA outperforms existing methods in both reconstruction fidelity and efficiency. Project Page: this https URL

---


### 67. [TachinPose-VET: Egocentric 3D Hand Tracking with Vision, Electromagnetic, and Tactile Sensing](https://arxiv.org/abs/2612.04906)

**<font color=#1a73e8>作者：</font>** Baojun Guo, Yingtian Xu, Yi Liu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Egocentric (EGO) data play a critical role in training robot foundation models. High-quality egocentric data for embodied foundation models can be substantially more useful when paired with accurate hand pose and contact information; such information is currently acquired primarily using sensing gloves. However, sensing gloves alter the visual appearance of the hand, degrading the performance of hand trackers designed for bare hands and thereby reducing hand-tracking accuracy. We present TachinPose-VET, an egocentric 3D hand tracking framework that fuses stereo vision with wrist-local electromagnetic sensing (EMF) and full-hand tactile signals from TachinGlove_Pro-E gloves under optical motion capture (MoCap) supervision. We evaluate four modality configurations on a dataset of 161 synchronized MoCap-supervised sessions using a session-disjoint split. Compared with the EgoHand-based stereo visual baseline, the full model reduces Procrustes-aligned mean per-joint position error (PA-MPJPE) by 27.47%, wrist-relative MPJPE (Rel-MPJPE) by 14.04%, and camera-space absolute MPJPE (Abs-MPJPE) by 4.63%. EMF observations account for most of the articulation improvement, while tactile signals provide additional gains when fused with EMF.

---


### 68. [Deterministic and Probabilistic Spatio-Temporal Interaction Order Prediction from Human Mobility](https://arxiv.org/abs/2612.04908)

**<font color=#1a73e8>作者：</font>** Jing Li, Abed Matinpour, Manos Papagelis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Forecasting future interactions among moving agents--who meets whom, where, when, for how long, and in what order--supports epidemic modeling, crowd management, and urban planning. Existing mobility forecasting methods mainly model individual trajectories, while temporal link prediction often omits locations and durations. Moreover, mobility uncertainty allows multiple plausible interaction sequences from the same observations. We study Spatio-Temporal Interaction Order Prediction (ST-IOP) in deterministic and probabilistic settings. For deterministic ST-IOP, we propose InteractDiff, an event-level discrete diffusion framework forecasting location transitions and dwell durations, and deriving interactions and their temporal order from spatio-temporal overlap. For probabilistic ST-IOP, we introduce InteractDiff++, an inference-time extension retaining reachability-constrained mobility paths per agent and sampling joint scenarios to estimate interaction-occurrence and conditional ordering probabilities without retraining. Across three simulated and two real-world datasets, InteractDiff outperforms strong trajectory baselines in trajectory accuracy by ~30%, interaction F1 by up to ~40.5%, and Kendall's tau by ~16% on simulated benchmarks, and leads across metrics on both real-world datasets. Ablation and sensitivity analyses validate key model components and examine the effects of temporal and spatial configurations. Held-out-agent experiments demonstrate generalization. Furthermore, InteractDiff++ preserves trajectory coverage while capturing alternative futures, recovering ~90% of ground-truth interactions across sampled scenarios and estimating occurrence and ordering probabilities.

---


### 69. [Born-FTT:Quantum-Inspired Density Estimation via Neural Functional Tensor Trains](https://arxiv.org/abs/2612.04912)

**<font color=#1a73e8>作者：</font>** Yani Feng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative modeling aims to learn high-dimensional probability distributions. Tensor train (TT) representations provide an efficient low-rank framework for modeling such distributions. Building on the probabilistic interpretation of quantum states, discrete TT-based generative models have been developed for high-dimensional discrete distributions, while their extension to continuous distributions remains less explored. We propose Born-FTT, a continuous quantum-inspired density estimation framework that represents a wavefunction as a neural functional tensor train (FTT), whose TT-core functions are parameterized by neural networks. The density is obtained by Born's rule: squaring the FTT representation and dividing by a normalization factor. This guarantees nonnegativity, tractable normalization, direct sampling and calculations of marginal distributions. We establish a Jensen-Shannon divergence bound that explicitly captures the dependence on the FTT rank, dimension, and smoothness through its TT-truncation term, along with an arbitrarily small network-approximation term. Experiments on density estimation, real-world data, PDEs, and statistical mechanics show that Born-FTT achieves competitive performance compared against related generative models.

---


### 70. [Geometry-Aware Neural Rendering for High-Resolution Novel View Synthesis](https://arxiv.org/abs/2612.04927)

**<font color=#1a73e8>作者：</font>** Jialiang Wang, Runmin Zhang, Wuhao Tan 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-resolution feed-forward 3D Gaussian Splatting (3DGS) remains constrained by costly geometric reconstruction and difficulty preserving fine appearance details. Rendering refiners can improve visual quality but may produce source-inconsistent details when cross-view correspondences are learned implicitly. We present GeoSharp, a geometry-aware neural rendering framework that uses reliable coarse geometry to guide high-resolution appearance reconstruction at both the primitive and image levels. Specifically, we construct point-wise neural Gaussian primitives on shared 3D points recovered from low-resolution geometry, encoding high-resolution source appearance in compact features for lightweight image-space decoding. A geometry-aware refinement network then uses Gaussian-derived correspondences and deformable source feature aggregation to recover source-consistent details in a single forward pass. Extensive experiments on three benchmarks demonstrate that GeoSharp achieves state-of-the-art performance in 2K novel view synthesis, while maintaining high rendering and refinement efficiency.

---


### 71. [ObliqueLoc: Continuous Oblique-View UAV Geo-Localization Using a Georeferenced 2D Map](https://arxiv.org/abs/2612.04930)

**<font color=#1a73e8>作者：</font>** Yu Liu, Xiaoran Zhang, Kejie Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continuous geo-localization of oblique-view UAV imagery is challenging when a reference map provides horizontal coordinates but no landmark elevations. We present ObliqueLoc, a framework that estimates horizontal position and heading from monocular image sequences using a georeferenced 2D map without map-side elevation or a preconstructed 3D reference model. Given calibrated camera intrinsics, pitch and roll, relative height, and an initial geographic prior, ObliqueLoc reconstructs local geometry from overlapping image windows and aligns its horizontal projection with the map to recover metric scale and an initial global trajectory. It then refines horizontal position and heading through bearing constraints that do not require reconstructed landmark depths. An uncertainty-aware temporal estimator connects successive windows, guides map search, and propagates estimates when visual updates are unavailable. We also introduce ObliqueUAV, a real-world benchmark comprising 139 trajectories and 145,166 sampled frames with frame-level reference poses. Experiments on MovingDrone and ObliqueUAV evaluate localization accuracy and output continuity. On ObliqueUAV, the proposed method achieves 100% valid-output coverage and a median horizontal error of 3.386 m. These results support map-referenced localization without map-side elevation, while highlighting limitations in heading accuracy and computational cost.

---


### 72. [Efficient Bandit Convex Optimization on the Euclidean Ball via Shared Orthogonal Basis Maintenance](https://arxiv.org/abs/2612.04942)

**<font color=#1a73e8>作者：</font>** Linzhe He, Lijun Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> One-point bandit convex optimization against an adaptive adversary admits optimal dimension dependence in regret with second-order exploration, yet existing Newton-type methods incur high per-round computational cost due to dense matrix factorizations and constrained quadratic projections. On a $d$-dimensional Euclidean ball, we address this bottleneck by maintaining a single orthogonal basis in which the diagonal of the accumulated Hessian approximates the full matrix up to a constant factor. Using this shared basis, Gaussian sampling avoids matrix inversion, one round-robin matching of Jacobi rotations restores approximate diagonality in $\mathcal{O}(d^2)$ operations, and a diagonally preconditioned ball step contracts the quadratic optimality gap in $\mathcal{O}(d)$ operations. Combined with a single scalar curvature test for epoch restarts, the algorithm achieves a high-probability regret bound of $\mathcal{O}(\min\{T, d L_0 \sqrt{L(d+L)T}\})$ under conditionally centered subgaussian noise while using $\mathcal{O}(d^2)$ operations and $\mathcal{O}(d^2)$ memory per round, where $L_0 = \log(edT)$ and $L = C_0 \log(edT/\delta)$.

---


### 73. [GeoProblem Factory: A Visual Interaction System for Solvable and Controllable Geometric Problem Generation by Leveraging Symbolic Deduction Engine](https://arxiv.org/abs/2612.04943)

**<font color=#1a73e8>作者：</font>** Zhuoxuan Jiang, Yanpeng Li, Tianyang Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We propose a novel system, GeoProblem Factory, designed to effectively generate high-quality geometry problems for intelligent education. The system enables to efficiently produce batches of geometry problems for teachers and students, either to save time and manual effort or to support personalized learning. Generating geometry problems is particularly challenging, as it requires ensuring both solvability and controllability from a pedagogical perspective. To address these issues, we adopt a state-of-the-art pipeline method based on a symbolic deduction engine and develop a visual interaction demo. This demo allows users to easily refine the generated problems through visual operations. It provides two modes for inputting controllable information: specifying knowledge points or supplying a reference problem. Moreover, the system can automatically generate a preliminary geometric diagram corresponding to each problem for further refinement. Through human-machine interaction, the system can more efficiently produce high-quality geometry problems than ever.

---


### 74. [CSA: Training-Free Test-Time Adaptation via Correlation Space Transformation](https://arxiv.org/abs/2612.04958)

**<font color=#1a73e8>作者：</font>** Chenhao Ding, Jizhou Han, Xin Jin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper aims to address the class-level cross-modal misalignment that limits existing training-free test-time adaptation methods. Existing methods mainly focus on single-modal correction, leaving the class-level correspondence between the two modalities unadapted under distribution shifts. We observe that a residual cross modal gap persists between visual and textual representations after single-modal adaptation, and that reducing it directly improves recognition. Based on this observation, we propose Correlation Space trAnsformation (CSA), a training-free framework that constructs a target-adaptive cross-modal joint space from category-matched visual-textual statistics. A reliability-aware gating mechanism further adaptively integrates the joint-space predictions with the original CLIP predictions. CSA requires neither backpropagation nor parameter updates. Extensive experiments demonstrate that CSA consistently outperforms existing methods across diverse distribution-shift scenarios while improving both cross-modal alignment and test-time generalization.

---


### 75. [CAMSR: Content-Aware State Space Model for Lightweight Image Super-Resolution](https://arxiv.org/abs/2612.04965)

**<font color=#1a73e8>作者：</font>** Xiaoyan Lei, Biao Luo, Wenlong Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Mamba has demonstrated significant potential in image super-resolution due to its linear computational complexity and excellent long-range modeling capabilities. Existing studies typically employ multi-directional scanning to overcome Mamba's inherent causal constraints, enhancing spatial relationship modeling. However, multi-directional scanning significantly increases computational overhead, undermining Mamba's advantage in terms of computational complexity. In this work, we conduct a systematic analysis of multi-directional scanning schemes through LAM visualization results and quantitative metric evaluation. Then, we propose CAMSR, a non-causal lightweight super-resolution model based on Mamba that achieves similar content perception. Specifically, it uses a content-aware sequence generator to cluster content-similar feature tokens and generate a reordered sequence of similar feature clusters. Subsequently, a content-aware state-space equation facilitates long-range pixel interactions and captures global context through prompt learning. Finally, spatial and channel-level attention mechanisms further refine features, achieving an effective balance between reconstruction quality and computational complexity. The experimental results demonstrate that our approach achieves superior performance compared with state-of-the-art methods while using fewer parameters. The code is available at this https URL.

---


### 76. [Feature-Mesh: Semantic Mesh Reconstruction for Open-Vocabulary 3D Segmentation within One Minute](https://arxiv.org/abs/2612.04966)

**<font color=#1a73e8>作者：</font>** Zhen Ling, Runsong Zhu, Zhixin Duan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary 3D segmentation is an important task for many downstream applications. However, existing methods typically rely on time-consuming optimization-based solutions, which severely limit their applicability. In this paper, we introduce Feature-Mesh, an efficient solution for accurate 3D segmentation by proposing a semantic mesh representation that encodes vertex-wise language features based on basic mesh properties. To reconstruct the semantic mesh, we first integrate 3D priors from a 3D foundation model into the classical Truncated Signed Distance Function (TSDF) framework to recover basic properties, including geometry and appearance. Subsequently, we develop an optimization-free lifting approach for reconstructing vertex-wise language features, which consists of three key designs: principal CLIP feature compression, multi-view mesh feature fusion, and mesh-based feature smoothing. Extensive experiments on two standard benchmarks demonstrate that our method achieves superior performance while significantly improving reconstruction efficiency by 50-290$\times$ (i.e., $\leq$ 1 minute on average). Beyond the open-vocabulary setting, the same representation naturally extends to 3D instance segmentation and 3D visual question answering with superior performance over baselines, confirming its generality.

---


### 77. [AgriTATSR: Agricultural Task-Aware Thermal Super-Resolution for Crop Water Stress Assessment](https://arxiv.org/abs/2612.04969)

**<font color=#1a73e8>作者：</font>** Phan Nguyen Phu, Minh Tran Quang, Sang Nguyen Quang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable crop water stress assessment requires physiologically meaningful thermal imagery, yet low-cost UAV-mounted sensors often produce low-resolution thermal observations that limit accurate Crop Water Stress Index (CWSI) estimation. To address this issue, we propose AgriTATSR, an RGB-guided task-aware thermal image super-resolution framework for agricultural water stress monitoring. AgriTATSR consists of an Attentive Structural Guidance Stream (ASGS), which extracts hierarchical high-frequency structural priors from high-resolution RGB images, and a Selective Physiological Gating Stream (SPGS), which progressively integrates these priors through Efficient Spatial Processing Groups (ESPGs). By combining multi-scale feature extraction, spatial gating, and efficient channel attention, ESPG selectively enhances physiologically meaningful thermal structures while preserving computational efficiency. Under multi-objective supervision, AgriTATSR jointly optimizes reconstruction fidelity and downstream CWSI-based drought classification performance. Experiments on a multi-species greenhouse dataset show that the proposed method achieves an F1-score of 84.03%, while maintaining competitive reconstruction quality and edge-deployment efficiency on an NVIDIA Jetson Nano 4GB.

---


### 78. [Adapting SAM2 for Video Amodal Segmentation with Self-Guided Temporal Propagation](https://arxiv.org/abs/2612.04970)

**<font color=#1a73e8>作者：</font>** Eunjin Son, Sang Jun Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video amodal segmentation (VAS) predicts the complete shape of a target object, including occluded regions. This task is inherently challenging because amodal perception is ill-posed with multiple plausible solutions and under-constrained when observable cues are limited. Existing methods often rely on frame-wise additional inputs to supplement insufficient visual evidence. However, these requirements limit practicality by tying the model's inference process to these auxiliary inputs. In this paper, we propose SAMVAS, a SAM2-based VAS framework. By leveraging its tracking-based design, our method maintains the target across frames using only an initial prompt. To adapt SAM2 to amodal segmentation, we further introduce visibility-guided memory selection and self-prompt propagation strategies. By filtering unreliable memory features and adaptively updating target locations, our framework achieves self-guided temporal propagation across complex changes in position and shape. We evaluate SAMVAS on synthetic and real-world VAS datasets. Experimental results show that our approach consistently outperforms existing methods and demonstrates the effectiveness of adapting SAM2 to amodal perception.

---


### 79. [Fit2Mix: Zero-Shot Time Series Forecasting with 2k Parameters](https://arxiv.org/abs/2612.04974)

**<font color=#1a73e8>作者：</font>** Xiang Ao, Fanda Fan, Jianfeng Zhan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Universal zero-shot time series forecasting requires a single shared model to handle heterogeneous sampling frequencies, lookback lengths, and horizons across domains. From a Bayesian decision view, experience-driven forecasting seeks future trajectories with maximum posterior support given observed history. Existing Time Series Foundation Models (TSFMs), however, entangle pattern and reliability matching with local dynamics extrapolation in one high-capacity backbone, incurring heavy parameter and computational overhead. We argue that local dynamics (periodicity, damped trends, and short-term residuals) vary continuously across series and are best extrapolated on the fly from the visible lookback window, whereas reliability-matching rules based on historical backtesting and sample support transfer cleanly across domains. Following this principle, we propose Fit2Mix, concentrating all cross-source pretraining into a hierarchical matching readout of only 2,430 (2.4K) shared parameters. For each request, Fit2Mix fits complementary local operators on the visible history to roll out candidate trajectories, runs multi-origin historical backtesting inside the lookback window to extract dimensionless error and cycle-support features, infers full-horizon convex combination weights, and fuses short-term and long-history state banks within a volatility-bounded neighborhood. Across 125 tasks spanning the 28-task LTSF and 97-task cross-domain GIFT-Eval benchmarks, Fit2Mix cuts shared parameters by 3-5 orders of magnitude, uses only 57.2 MiB peak CPU memory at 66.8 ms single-request latency, outperforms lightweight pretrained models and mainstream TSFMs, and matches recent 100M-scale foundation models.

---


### 80. [Closed-Loop Velocity Matching for Physics-Guided Shape Optimization in Generative Latent Spaces](https://arxiv.org/abs/2612.04976)

**<font color=#1a73e8>作者：</font>** Maohua Yan, Runze Mao, Zhi X. Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Optimizing 3D shapes in the latent space of a pretrained generator can improve their physical performance, such as stiffness or drag. However, direct gradient descent on the physical objective concentrates changes in regions where the decoder responds strongly, often deforming the shape in unintended ways. Recent flow-based corrections keep the shape plausible, but each correction can undo part of the physical gain, and repeated corrections can turn the shape into a different design. Both problems arise because what the surface should do is left implicit. Classical level-set optimization makes it explicit as a normal velocity designed on the boundary. Adopting this perspective, we formulate physical shape optimization through a frozen 3D decoder as surface-motion control and introduce Closed-Loop Velocity Matching (CLVM). Each iteration has three stages. First, motion design specifies a target boundary velocity directly on the surface from physical sensitivities and constraints. Second, velocity matching finds the latent update that best reproduces this motion under a Sobolev metric. Finally, cumulative displacement feedback measures the gap between realized and intended surface changes and corrects subsequent requests. CLVM thus steers the motion of the surface. At matched physical gain, it preserves the input shape better than the tested baselines on both structural stiffness (Hunyuan3D-2.1) and aerodynamic drag (3DShape2VecSet). It also yields smoother geometry with less erosion of load and support surfaces.

---


### 81. [Task-Oriented Variable-Rate DCVC-RT for Object Detection](https://arxiv.org/abs/2612.04981)

**<font color=#1a73e8>作者：</font>** Dang Bui Dinh, Truong Vu Xuan, Duy Pham The 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Practical neural video codecs primarily optimize reconstruction fidelity, whereas machine-centric analytics require rate-efficient preservation of task-relevant information. This paper adapts DCVC-RT, a practical single-model variable-rate neural video codec, for object detection by reformulating its P-frame optimization under detector-feature supervision. We jointly adapt the inter-frame DMC and a cloned YOLOv5s frontend using a quality-conditioned rate-task objective, while keeping the intra-frame codec and teacher branch frozen; the detector backend is not involved in fine-tuning. The proposed adaptation retains DCVC-RT's recurrent coding structure and module-bank-based rate control, requires no detection annotations during codec fine-tuning, and introduces no additional semantic bitstream. On eight SFU-HW-Objects-v1 Class-C and Class-D sequences, using actual coded-stream rates, DCVC-RT-VCM achieves average HEVC-anchored BD-rates of -62.7%/-64.6% for mAP@0.5/mAP@[0.5:0.95], compared with -54.9%/-58.1% for pretrained DCVC-RT. At matched bitrates, it also achieves the highest detection accuracy among actual-bitstream methods at four of six evaluated rates, while codec-only throughput remains essentially unchanged. These results demonstrate that task-oriented adaptation can shift a practical variable-rate neural codec toward more favorable rate-detection operating points without altering its inference topology.

---


### 82. [PhotonJEPA: Self-Supervised Learning in Low Light with Single-Photon Cameras](https://arxiv.org/abs/2612.04983)

**<font color=#1a73e8>作者：</font>** Tzofi Klinghoffer, Siddharth Somasundaram, Paul Pu Liang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Single-photon cameras record binary photon detections rather than image intensities. In extremely low light, individual frames contain little recognizable structure. Existing methods typically reconstruct intensity images before applying vision models, but reconstruction becomes unreliable when photons are scarce and objects move. We instead ask: can a video foundation model learn to perceive directly from sparse photon measurements? We introduce PhotonJEPA, a self-supervised adaptation of V-JEPA for single-photon cameras. A photon adapter learns to convert binary measurements into spatiotemporal tokens, while a masked student learns to predict features from a teacher observing an independent, higher-flux photon realization, without reconstruction or task labels. These features support activity recognition, detection, and tracking through lightweight supervised probes. Across simulated and real low-light data, PhotonJEPA outperforms baselines on activity recognition and detection, and is competitive on tracking. Analysis reveals that PhotonJEPA encodes correspondences over time. Our results demonstrate that pretrained video representations can transfer to sparse photon measurements, offering an alternative to reconstruct-first low-light perception.

---


### 83. [Homographic Navigation: Learning to Guide Planar Capture from a Single Reference Image](https://arxiv.org/abs/2612.04993)

**<font color=#1a73e8>作者：</font>** Dominik Kroupa, Marek Vaško, Adam Herout  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Planar alignment is usually solved after capture, by estimating a homography between an arbitrary image and a reference. We instead consider homographic navigation: guiding the camera itself to a prescribed view of a planar target, specified by a single reference image. We focus on the perception core of such guidance, i.e. recognizing the artifact and estimating its homography.
From the single annotated reference image, we generate unlimited synthetic training data via homographic augmentation and train a single-shot model for joint recognition and localization of multiple artifacts (physical objects with a rectangular planar target) through sparse keypoint prediction. This initial model then pseudo-labels frames harvested from unlabeled in-the-wild videos, allowing it to bootstrap itself by gradually learning from increasingly difficult real data. To address precision under limited model input resolution, we introduce a two-pass inference scheme with global detection followed by localized refinement, and a Stable Warp training strategy that significantly improves accuracy, particularly in the high-precision regime.
Experiments on a new benchmark of real smartphone captures of 23 artifacts show that HomoNav clearly outperforms a broad range of sparse and dense matchers in overall accuracy, although it operates on strongly downscaled inputs and must also recognize the artifact.

---


### 84. [In4Graph: Incremental Global-Temporal 4D Scene Graph Generation for Dynamic Human Environments](https://arxiv.org/abs/2612.04994)

**<font color=#1a73e8>作者：</font>** Jaewon Bae, Ue-Hwan Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scene graphs provide embodied agents with a structured representation for maintaining knowledge of their surroundings. Dynamic human environments, however, require both a persistent estimate of the current scene state and human-object events with their temporal extent. Existing 3D scene graph methods typically emphasize persistent scene structure, while many 4D approaches focus on time-varying interactions; jointly modeling both remains underexplored. We formulate incremental global-temporal 4D scene graph generation, in which a system incrementally updates a persistent scene graph while recognizing sparse human-object events and estimating their temporal support from streaming 3D observations. We introduce In4Graph, a dual-branch framework that models global and temporal relations in separate semantic spaces while enabling information exchange between them. Persistent scene context supports temporal reasoning, and temporally refined object features update global node representations. We also introduce Virtual4DSG, a VirtualHome-based benchmark containing synchronized 3D observations, persistent object identities, human motion, human-object event intervals, and final-state global relation annotations. On Virtual4DSG, In4Graph improves global scan-level R@100 by 4.9 points and temporal scan-level R@10 by 17.3 points over the strongest fully comparable baselines. Ablations show that bidirectional exchange improves both tasks over no exchange.

---


### 85. [EasySwitch: Flexible Reference Switching for Long-Horizon Consistent Streaming Avatars](https://arxiv.org/abs/2612.05000)

**<font color=#1a73e8>作者：</font>** Guangyuan Li, Shuolin Xu, Xiaoda Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Although existing streaming avatar methods support continuous audio-visual generation, they still face challenges in applications such as e-commerce advertising. These applications require avatars to switch between reference subjects and faithfully reproduce them when revisited, while maintaining avatar and background consistency. However, reference subject information may be lost as temporal context evolves, and its use during generation may unintentionally alter the avatar or background, leading to long-horizon inconsistency. To address these challenges, we propose EasySwitch, which decouples persistent reference storage from content-dependent reference use. Specifically, we design a persistent reference memory that retains semantic and appearance features by reference ID across video chunks. Meanwhile, we introduce a content-adaptive reference modulator that selectively fuses these features according to the content being generated. We construct EasySwitch-bench to evaluate reference switching and revisiting. Experiments on this benchmark and two public datasets show improved reference fidelity, avatar similarity, and visual quality over the evaluated baselines. Our code will be made publicly available.

---


### 86. [Fusion-Conditioned Unimodal Learning Improves Multimodal Performance with Missing Modalities](https://arxiv.org/abs/2612.05004)

**<font color=#1a73e8>作者：</font>** Haotian Zheng, Chendi Wang, Peiran Yu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Missing modalities are common in real-world multimodal learning applications. Models therefore need features that support prediction from individual modalities while remaining effective when combined with other modalities. A natural solution is to train each modality-specific model independently and then combine their representations. However, we observe that even when each encoder achieves its best single-modality performance with its own classifier, the learned features may still discard information essential for multimodal fusion. To address this issue, we investigate how to learn modality-specific encoders that preserve information useful for fusion while maintaining strong predictive performance when modalities are missing. To this end, we propose Bilevel Conditional Optimization for Multimodal Learning (BiCOM) to connect single-modality learning with multimodal fusion. BiCOM alternates between two steps: (1) freezing the current fusion classifier and training auxiliary encoders to estimate how much each main encoder's single-modality loss could be reduced; and (2) updating the main encoders and fusion classifier using penalties on these gaps together with the full-input loss. This encourages the learned features to support both single-modality prediction and multimodal fusion. Our experiments demonstrate that BiCOM performs well under missing-modality settings. Specifically, when one randomly selected modality is missing in half of the test examples, BiCOM ranks first on three of five benchmarks and achieves the highest average macro-F1 among nine methods, exceeding the best baseline average by 1.54 macro-F1 points. Moreover, with complete inputs, BiCOM is the only method to rank among the top two on all five benchmarks and also achieves the highest average macro-F1, demonstrating that BiCOM matches or outperforms leading methods even when all modalities are available.

---


### 87. [RCPT: Towards Reliable Confidence Post-Training in Object Detection](https://arxiv.org/abs/2612.05020)

**<font color=#1a73e8>作者：</font>** Xiaohan Zhang, Wangping Xu, Xiaokai Bai 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Confidence scores are fundamental to object detection. Improving confidence reliability therefore offers a general opportunity to enhance detection performance and benefit a wide range of applications. To this end, we propose Reliable Confidence Post-Training (RCPT), a general post-training framework that exploits diverse detection paths to provide complementary, path-specific supervision of prediction correctness. By optimizing confidence scores through proper scoring rules, RCPT improves both confidence reliability and the discrimination between correct and false detections. Extensive experiments across diverse detector architectures, modalities, and detection tasks demonstrate simultaneous improvements in confidence calibration and detection performance. These improvements also benefit downstream applications that rely on detection confidence. With modest additional training costs and no additional inference-time overhead, RCPT provides a readily transferable solution for improving detection across existing detection systems.

---


### 88. [Conserving Relevance in Explaining Transformers with Layer-Wise Relevance Propagation](https://arxiv.org/abs/2612.05029)

**<font color=#1a73e8>作者：</font>** Ukyo Hayashi, Yoshimasa Tsuruoka  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Layer-wise Relevance Propagation (LRP) is widely used in computer vision to explain the predictions of neural networks: the method propagates relevance layer by layer from the output back to the input pixels while conserving the total relevance. LRP has been extended to Transformers, but no existing extension simultaneously achieves numerical stability, distributes relevance to the query and key, and conserves relevance in Transformers. We build on Attention-Aware LRP (AttnLRP), which is numerically stable and distributes relevance to the query and key but does not conserve relevance in attention, owing to linearization error and the structural bias of softmax. To satisfy all three, we extend AttnLRP with two propagation rules, each of which eliminates one of these causes. (1) Softmax-IG is a softmax propagation rule based on Integrated Gradients that eliminates linearization error; its discretized version includes the softmax rule of AttnLRP as a special case, and its linearization error asymptotically converges to zero as the number of integration points grows. (2) Bias-to-V redirects the relevance that would otherwise flow into the structural bias to the value. In experiments using ten Vision Transformer models, we show that the propagation rules obtained by integrating both proposed rules into AttnLRP stably distribute relevance to the query and key while conserving total relevance in attention, and thus in Transformers, as the number of integration points increases. We also show that, for most models, explanation performance, as measured by a segmentation test, can be improved by incorporating one or both of the proposed propagation rules.

---


### 89. [Enacting Authenticated-OCI in WPA2, can you KRACK?](https://arxiv.org/abs/2612.05034)

**<font color=#1a73e8>作者：</font>** Anand Agrawal, Ashlin Chirakkal, Urbi Chatterjee 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The WPA2 security protocol suite in Wi-Fi suffers from an attack called Key Reinstallation Attack (KRACK) since 2017 and its severity has led to the proposal of a new security protocol suite, called WPA3. However, WPA3 may also suffer KRACK due to a vulnerability in its DragonFly authentication mechanism. KRACK exploits a vulnerability (CVE-2017-13077) in which a repetition of M3 in the 4-way handshake (4WH) by a channel-based MitM attacker causes the supplicant, i.e., Wi-Fi client, to install a known pairwise transient key (PTK). In this paper, we address the problem of KRACK by including authenticated operating channel information (A-OCI) in 4WH. A-OCI includes three pieces of information: a signature, the operating channel frequency, and the operating channel number. These elements, totaling 23 bytes, are contained within the Robust Security Network (RSN) field that has capacity of up to 256 bytes in packets of 4WH. We implement our proposed solution in the existing code base of WPA2, and rebuild and update the executable of hostapd and wpa_supplicant v2.9 in Ubuntu 20.04. To verify and validate, we ensured that the libraries are sufficient, and then confirm the presence of updated RSN information in the 4WH messages in Wi-Fi traffic. We modify an existing formal verification framework of WPA2 in Tamarin prover, and show that, unlike state-of-the-art, our proposed solution satisfies the integrity of i) operating channel, ii) nonce, and iii) authentication in the handshake. Using a Wi-Fi fuzzer, called Greyhound, we show that the updated WPA2 supplicant is robust to the attacks related to KRACK. We analytically show that our proposed solution can satisfy the proposed amendments in WPA3, i.e., protected management frame (PMF) and operating channel validation (OCV), yet does not require to adopt WPA3 in legacy devices, which is a challenging task.

---


### 90. [Reconstruction-Based Sobolev Supervision for Time Series Forecasting](https://arxiv.org/abs/2612.05039)

**<font color=#1a73e8>作者：</font>** Haochen Xu, Linduo Huang, Songqiao Han 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Standard training objectives for time series forecasting primarily penalize pointwise value errors, providing limited explicit supervision over how predictions evolve over the forecasting horizon. Derivative alignment offers a natural way to capture such temporal evolution, while numerical differentiation of discrete observations is highly sensitive to noise and high-frequency perturbations. We propose Sobolev Loss, a forecasting objective that enables value and derivative supervision through differentiable function reconstruction. Specifically, it reconstructs predicted and target sequences as smooth functions, aligns their reconstructed values and analytic derivatives at the original timestamps, and supervises the reconstruction residuals to preserve information outside the smooth representation. We perform residual autocorrelation diagnostics on the training data to automatically calibrate variable-specific reconstruction bandwidths, avoiding additional validation-based hyperparameter tuning. Sobolev Loss modifies only the training objective, leaving model architectures and inference procedures unchanged. Extensive experiments across diverse datasets, forecasting horizons, and forecasting backbones, including deep time-series models and time-series foundation models, demonstrate broad improvements in forecasting accuracy and provide evidence of improved temporal fidelity.

---


### 91. [InterWeave: Bring Human-Object Interactions into 3D Scenes via Hierarchical Motion and Contact Generation](https://arxiv.org/abs/2612.05040)

**<font color=#1a73e8>作者：</font>** Yukang Gao, Xingyu Chen, Yi Gu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating human-object-scene interactions (HOSI) requires coordinating scene-scale navigation and object transport with fine-grained hand-object contact. Existing human-object interaction (HOI) datasets capture detailed human-object motions without scene geometry, whereas human-scene interaction (HSI) datasets lack articulated object manipulation, leaving paired supervision for both capabilities scarce. We present \textbf{InterWeave}, a data and generation framework for full-body HOSI synthesis with articulated hands in indoor scenes. InterWeave voxelizes HOI swept volumes on a metric grid shared with indoor scenes to enable geometry-aware scene grounding and continuous collision verification, yielding 24 hours of motion (13,910 sequences) across 54 scenes. Building on this data, InterWeave decomposes generation across scene and contact scales. A global-to-local diffusion model first generates scene-compatible human and object trajectories together with body articulation from dynamic voxel observations. Given this coarse rollout, an object-centric refiner preserves the established scene-level motion and jointly denoises only contact-related articulation and a dense hand--surface relation field, using persistent surface anchors to suppress contact drift over time. Experiments show that InterWeave consistently outperforms prior methods on HOSI generation and transfers well to unseen scenes.

---


### 92. [Distributional Estimation of 3D Object Orientation](https://arxiv.org/abs/2612.05063)

**<font color=#1a73e8>作者：</font>** Minjoon Kim, Chunghyun Park, Minsu Cho  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The orientation of a 3D object relative to its canonical frame is often ambiguous: a symmetric object, for instance, admits multiple equally valid orientations that no single-output regressor can faithfully represent. Existing methods struggle to handle this ambiguity: they either predict a single orientation, enforce symmetry only under pre-defined group assumptions, or rely on costly test-time augmentation to make their predictions robust. We propose a distributional approach that models 3D object orientation as a distribution over SO(3), accommodating both finite and continuous groups without any group-specific architectural bias. To this end, we develop an SO(3)-equivariant framework in which a truncated Wigner-D expansion encodes multiple valid orientations as a continuous, multi-modal distribution. On the ShapeNet benchmark, our method surpasses the prior state of the art across all categories under single-pass inference. Without test-time rotation augmentation, it also matches the accuracy of the prior state of the art with 50-vote test-time augmentation to within 0.5 percentage points at roughly 12x lower latency, showing that explicit distributional modeling is both accurate and efficient.

---


### 93. [When Unknowns Share the Domain: Semantic Exit Competition for CLIP-Based Open-Set Test-Time Adaptation](https://arxiv.org/abs/2612.05068)

**<font color=#1a73e8>作者：</font>** Yongguang Li, Jindong Li, He Kong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-set test-time adaptation requires a model to recognize known classes, reject unknown samples, and reliably adapt online to an unlabeled test stream. Existing CLIP-based OS-TTA methods are typically evaluated using cross-dataset unknown samples, where dataset-specific differences may provide shortcuts for rejection and thus hinder adequate assessment of task-relevant unknown classes that are semantically close to known ones. To address this limitation, we establish a within-dataset OS-TTA evaluation protocol on 11 benchmarks widely used in CLIP-based TTA. Our experiments show that semantically related unknown samples can strongly align with known-class text prototypes, leading to high known-class confidence and potentially contaminating subsequent online adaptation. We therefore propose Semantic Exit Competition (SECO), a framework that complements the known label space with task-relevant semantic exits and lets them compete with known-class explanations. Its Retention--Risk Competition (RRC) module jointly measures global known-space retention and local attraction to the most competitive semantic exits, producing an instance-wise open-set decision. The Selective Residual Memory Correction (RMC) module further maintains reliable known and unknown visual memories, filters ambiguous samples during memory admission, and contrasts their support to recalibrate subsequent predictions using only previously observed test samples. SECO keeps all CLIP parameters frozen and requires no target annotations or parameter updates. Across the 11 within-dataset benchmarks, it achieves the best average performance of 65.01% HOS and 82.96% AUROC, while remaining highly competitive under a conventional cross-dataset protocol.

---


### 94. [Dynamic Prediction of Diagnostic Success for Formative Triage in AI-simulated Patient Encounters](https://arxiv.org/abs/2612.05076)

**<font color=#1a73e8>作者：</font>** Xinyu Li, Zijian Li, Mengyu Xia 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI-simulated patients allow medical students to practise clinical reasoning while generating digital records of dialogue, notes, reflections and platform actions. Assessing clinical reasoning during these encounters remains challenging because final diagnoses provide limited information about reasoning processes, whereas direct observation is resource-intensive. Whether these digital records can provide signals for formative support before encounter completion remains uncertain. We examined whether dynamic predictive modelling could function as a triage mechanism for formative review by repeatedly estimating, as each student's record accumulated, the probability of diagnostic non-success, defined as a final differential diagnosis that did not fully identify the case reference diagnoses. We retrospectively developed and validated case-specific models using 5,338 records from 718 students across eight diagnostic cases at two Chinese medical schools. Students had up to 120 minutes per case, with estimates updated every five minutes. Student-grouped nested cross-validation yielded AUCs of 0.665-0.857 at 60 minutes and 0.746-0.910 at 120 minutes. After recalibration, 60-minute estimates had calibration slopes of 0.891-1.033. Across the eight cases, mean 120-minute cross-school AUCs were 0.831 and 0.733 after larger- and smaller-cohort training, respectively. Recalibration with target-school outcomes improved calibration after model transfer. The locally validated estimates could help instructors prioritise ongoing encounters for educator review and could also provide a basis for prospective evaluation of model-triggered, process-focused support. Future studies should determine whether model-guided review or support improves learning while preserving students' responsibility for diagnostic reasoning.

---


### 95. [Fast and Interpretable Sequence Classification through Lazy Rule Learning](https://arxiv.org/abs/2612.05078)

**<font color=#1a73e8>作者：</font>** Pengju Li, Xinying Liu, Mudi Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sequence classification is a crucial pattern recognition issue with many applications in various domains. However, existing methods primarily focus on improving the predictive accuracy, with only a few attempts to enhance interpretability. These approaches are often hindered by high computational cost in classifier construction, difficulty in providing precise explanations for each individual sequence, etc. To address these issues, we propose a fast and interpretable sequence classification method that independently learns the local optimal rule for each test sequence using a lazy learning strategy. Each rule is only made up of one short and discriminative subsequence and its corresponding class label, offering a more accurate and transparent classification decision. Extensive experiments on real-world data sets demonstrate that our method achieves competitive predictive performance while offering more concise explanations and favorable computational efficiency compared with existing interpretable sequence classification approaches.

---


### 96. [R$^3$-Seg: Relate, Refine, and Retrospect for Open-Vocabulary Road-Scene Segmentation](https://arxiv.org/abs/2612.05079)

**<font color=#1a73e8>作者：</font>** Dianyu Yin, Guanxi Fu, Mengfan Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary road-scene segmentation, gaining much attention in autonomous driving recently, requires generalization to both unseen categories and new visual domains. However, appearance shifts can disrupt the pretrained alignment between pixel features and category semantics. Supervision over a limited set of categories can also bias adaptation toward supervised classes. To address these challenges, we propose R$^3$-Seg, a model that uses category relations to transfer semantic knowledge beyond supervised classes, while preserving pretrained pixel-semantic alignment. It integrates a graph attention network, refinement of pixel-category alignment, and cross-view knowledge retrospection to enhance cross-domain and unseen-category generalization. Across the Cityscapes, ACDC, BDD100K, and Mapillary Vistas datasets, R$^3$-Seg obtains average mIoUs of 59.92% and 62.07% under the inductive and transductive protocols, respectively. Both averages are the highest among the compared methods. Meanwhile, R$^3$-Seg retains over 95% of its clean-input mIoU under an 80% reduction in either brightness or contrast, which demonstrates strong stability and robustness.

---


### 97. [Symbolic Knowledge Distillation for Auditable Credit Scoring at GXS Bank](https://arxiv.org/abs/2612.05081)

**<font color=#1a73e8>作者：</font>** Yihang Zhang, Arif Nurhidayat, Tianhui Tan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Financial institutions face a trade-off between predictive performance and transparency in credit scoring. Black-box models can learn complex patterns from diverse underwriting data, but banks also need scoring logic that can be inspected, reproduced, and integrated into existing decision systems. Working with GXS Bank, a Singapore digital bank, we developed TRACE-SR (TRansparent, Auditable Credit Equations via Symbolic Regression) for thin-file, self-employed applicants. The pipeline trains a high-capacity teacher and distills its predictions into compact equations through symbolic regression. Domain experts guide feature selection and review candidates under constraints on complexity, temporal stability, and the direction of selected feature effects. Governed selection produced a compact 14-term equation with an out-of-time AUC of 0.769, compared with 0.801 for the teacher. During a four-month pilot in the bank's production environment, the selected model scored incoming applications without affecting credit decisions. It met all reported prespecified checks for coverage, latency, score reproducibility, and score stability, and produced term-contribution records for the bank's reason-code mapping. These results establish the pipeline's operational feasibility within the bank's constraints; mature-outcome validation and approval gates now define the path to decision use.

---


### 98. [WSDD11: A Comprehensive Benchmark Dataset and Baseline for Wheat Disease Recognition](https://arxiv.org/abs/2612.05085)

**<font color=#1a73e8>作者：</font>** Yuli Zhang, Shijie Wang, Haojie Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Wheat disease recognition is critical for crop yield improvement and global food security. However, existing wheat disease datasets often suffer from limited category coverage, sample redundancy, or annotation errors, limiting their representation of the visual diversity of wheat diseases. To address these limitations, we introduce Wheat Surface Disease Dataset 11 (WSDD11), a comprehensive benchmark comprising 6,575 images across 11 categories of common wheat diseases, providing diverse and reliably annotated samples. Wheat disease images exhibit substantial variation across temporal stages and lesion appearance scales, while showing high visual similarity across different disease categories. These challenges make it difficult for uni-modal visual representations to simultaneously maintain intra-disease semantic consistency and capture subtle inter-disease distinctions. To this end, we propose Text-guided Disease Adaptation of CLIP (TGDA-CLIP), utilizing CLIP's cross-modal alignment capability to enhance disease-specific visual representation learning under the guidance of textual semantics. Technically, TGDA-CLIP leverages Residual Stage Adapter to make CLIP image encoder sensitive to wheat diseases. To obtain refined disease-specific features, we employ position-aware learnable text prompts to interact with visual representations. The prompts can extract shared lesion patterns from visual evidence, while leveraging position encodings to dynamically recalibrate their lesion-specific vectors. Furthermore, to mitigate the training-inference discrepancy introduced by text prompts, we design Global Dual Distillation to transfer refined disease-specific knowledge back to the original CLIP visual branch, acquiring an implicit text-descriptive capacity. Extensive experiments verify that TGDA-CLIP outperforms state-of-the-art methods on WSDD11 and three public plant disease benchmarks.

---


### 99. [EgoWearGen: Egocentric Video Generation for Diverse Wearable Cameras from Third-Person Videos](https://arxiv.org/abs/2612.05088)

**<font color=#1a73e8>作者：</font>** Gen Li, Jian Wang, Chengan He 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Egocentric video is valuable for training embodied agents, but collecting it at scale is expensive, and each recording is tied to a fixed camera placement. We present EgoWearGen, a framework that converts third-person videos into egocentric videos conditioned on explicit target camera poses, and we demonstrate it on six wearable camera placements across the head, face, chest, and wrists. We first estimate depth from the exocentric video and render the resulting point cloud from the target camera. This render provides camera motion and coarse scene layout, but under large viewpoint changes it is sparse and incomplete, weakening both scene content and camera control. To address both issues, we condition explicitly on Plücker embeddings of the target camera and introduce Cross-View Predictive Embedding (CVPE), which combines the exocentric video with the render to predict a dense semantic representation of the target view. By predicting features, not pixels, the model focuses on high-level content and layout and leaves ambiguous appearance to the generator. We inject this representation into a video diffusion model in a noise-dependent manner, guiding generation from global viewpoint and layout to local appearance and details. For in-the-wild videos without camera annotations, we further estimate the target camera trajectories from the exocentric video, extending the framework beyond calibrated datasets. Our method outperforms state-of-the-art baselines in video quality and camera accuracy. EgoWearGen opens a path to generating egocentric data for diverse wearable cameras from widely available third-person videos.

---


### 100. [In a New Light: Recursive Goal Branching for Scientific Discovery](https://arxiv.org/abs/2612.05089)

**<font color=#1a73e8>作者：</font>** Zijie Xing, Xingyue Liu, Ivor Tsang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Scientific discovery requires agents to move beyond existing knowledge, leveraging exploratory evidence to continuously refine their hypotheses and research strategies. However, current approaches typically operate under a fixed goal, limiting exploration to the questions and evidence anticipated by the original task formulation. In practice, empirical observations often surface unresolved questions beyond the goal motivating their acquisition, and pursuing these questions can uncover evidence that fixed-goal exploration misses. Building on this insight, we propose Recursive Goal Branching (\textbf{RGB}), a framework that expands exploration from solution trajectories to research goals themselves. Rather than repeatedly searching for solutions to a fixed goal, \textbf{RGB} identifies underexplored observations from existing explorations and uses them to generate new, standalone goals. Searching over goals, however, presents a fundamental challenge: identifying investigations that remain relevant to the original goal while offering novel evidence beyond what previous explorations have uncovered. To address this challenge, \textbf{RGB} performs observation-conditioned {goal exploration}, combining structured goal mutations with prospective scoring to prioritize promising investigations. By recursively exploring selected goals in independent contexts and integrating the resulting evidence, \textbf{RGB} enables agents to discover information beyond the scope of their original goals. Across multiple scientific benchmarks, \textbf{RGB} consistently outperforms standard agent baselines and existing inference-time scaling approaches. These results highlight goal-space exploration as a complementary dimension of scientific exploration, enabling agents to move beyond searching for better solutions toward discovering what to investigate next.

---


> [!TIP]
> 当前位于：**51-100**（第 2/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-323](./part-07.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
