# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**401-450**（第 9/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

---

### 401. [Light Shouldn't Distort Geometry in Feed-Forward 3D Reconstruction](https://arxiv.org/abs/2612.10200)

**<font color=#1a73e8>作者：</font>** Chanyoung Kim, Donghyun Kim, Yilin Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-view 3D reconstruction models should ideally recover the underlying scene geometry regardless of lighting. However, varying illumination across views severely distorts the 3D geometry predicted by feed-forward models, even when the scene and camera poses remain fixed. Where does this geometric invariance break down? To find out, we systematically analyze how varying illumination affects geometry accuracy across recent feed-forward 3D reconstruction models. Across these models, we find that specific global attention layers are highly sensitive to illumination changes, shifting attention away from corresponding regions across views. Surprisingly, restoring patch queries, keys, and values in a single global attention layer can repair severely degenerate reconstructions, closing 76-88% of the camera pose accuracy gap on LightCity. Building on these findings, we train lightweight adapters in the illumination-sensitive global attention layers while keeping the backbones frozen. The resulting models substantially narrow the camera pose gap to uniform illumination across all four backbones, improve depth and point map accuracy even where these are never supervised, and generalize well to unseen datasets.

---


### 402. [T-LRM: teporal-aware LRM for multi-view dynamic scene reconstruction](https://arxiv.org/abs/2612.10215)

**<font color=#1a73e8>作者：</font>** Jiahao Wu, Jie Liang, Zhipeng Cheng 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large Reconstruction Models (LRMs) have recently emerged as the dominant paradigm for feed-forward 3D reconstruction. However, existing 3D foundation models are primarily designed for static scenes or monocular dynamic inputs, making them difficult to extend to high-quality multi-view dynamic scene reconstruction. A straightforward frame-by-frame inference strategy is computationally expensive and fails to exploit the strong temporal redundancy inherent in multi-view videos. To address these limitations, we propose TLRM, a Temporal-aware LRM framework that extends existing 3D foundation models to temporally aware multi-view dynamic reconstruction in a training-free manner. Our key insight is that multi-view dynamic videos contain substantial spatial redundancy across time. By identifying dynamic regions while sharing temporally consistent static tokens, redundant computation can be substantially reduced while avoiding direct interactions between dynamic tokens from different timestamps. Based on this observation, we introduce a Temporal-aware Token Merging strategy that averages static tokens across timestamps for shared processing while preserving dynamic tokens for timestamp-specific processing. The proposed framework is lightweight, plug-and-play, and can be seamlessly integrated into different feed-forward reconstruction architectures without retraining. Extensive experiments on multiple benchmark datasets demonstrate that TLRM achieves multi-fold inference acceleration while maintaining comparable reconstruction quality.

---


### 403. [Identifying Informative Configurations for Training Machine Learning Potentials](https://arxiv.org/abs/2612.10220)

**<font color=#1a73e8>作者：</font>** Songze Huo, Xiao-Ming Cao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Identifying informative configurations is central to data-efficient training of machine learning potentials (MLPs). Model-dependent uncertainty estimates may overlook critical configurations when knowledge of the target system is limited, whereas configurational sparsity does not necessarily imply high training value. Here, we reveal a reversal in the relative effectiveness of configurational density and committee disagreement in identifying large prediction errors as fine-tuning progresses. Exploiting this complementarity, we formulate a joint probabilistic framework that progressively shifts configuration selection from density-guided exploration, enabled by a continuous normalizing flow, to uncertainty-driven model refinement. For Pt$_{13}$, fine-tuning on 256 selected configurations recovers the reference PBE global minimum motif, which is not preserved upon relaxation by potentials trained using committee disagreement or farthest point sampling alone. For liquid water, fine-tuning on only 16 revPBE0-D3 reference configurations reproduces the reference liquid structure and yields a more accurate equilibrium density than either baseline with 32 configurations, without an auxiliary $\Delta$-MLP. Our findings establish a strategy for data-efficient adaptation of pretrained MLPs by accounting for the evolving informativeness of configurations during learning.

---


### 404. [EvoSight: Learning from Self-Verification for Evolving Visual Agents](https://arxiv.org/abs/2612.10223)

**<font color=#1a73e8>作者：</font>** Changsong Wen, Kele Shao, Yannian Gu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual agents use tools to inspect images and perform numerical computations, incorporating the resulting evidence into multi-step reasoning. However, incorrect visual premises can still produce precise, internally consistent computational results, allowing perceptual errors to propagate through subsequent reasoning. To address this problem, we propose EvoSight, a self-evolving visual agent equipped with a self-verification harness to detect and correct such errors. The harness coordinates parallel checks by EvoSight to independently verify visual facts and assess whether conclusions are supported by tool outputs, integrating the findings into feedback to guide the model's subsequent reasoning. We further develop an autonomous training framework in which EvoSight analyzes harness feedback from successful corrections to identify its weaknesses and derive learning preferences. It then selects teacher trajectories aligned with these preferences and uses them to update its parameters. By combining self-verification with harness-guided training, EvoSight-35B-A3B improves average accuracy over the SFT baseline by 4.9% across four visual reasoning benchmarks. On the challenging BabyVision benchmark, EvoSight achieves a 5.7% accuracy gain even without test-time self-verification, supporting the effectiveness of training with harness feedback.

---


### 405. [How Much of a Retrieval Gain Is Noise?](https://arxiv.org/abs/2612.10224)

**<font color=#1a73e8>作者：</font>** Raghav Kachroo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image and video retrieval benchmarks give each test item several text queries, such as five captions per image or about forty per video, but results are reported as if every query were independent. We measure what this hides. When items have many queries, error bars are about 3x too small: on MSVD's human captions as on a benchmark built from paraphrases. On MSVD, 4 of 10 comparisons between fine-tuned models look significant only under the usual calculation, and two training runs of the same recipe look significantly different about half the time. With five captions per image (COCO, Flickr30k) the effect is smaller (1.2-1.3x), but the test sets are small: on Flickr30k, two fine-tuned models need a gap of about 1.8 R@1 points to be detected reliably (80% power), so a single-run gain of one or two points needs an interval before it is claimed. Training seeds add about as much noise again. We suggest three simple fixes and release a tool that applies them.

---


### 406. [Graph2Hyper: On-the-Fly Predictor Synthesis with One Hypernetwork for Drifting Graph Streams](https://arxiv.org/abs/2612.10231)

**<font color=#1a73e8>作者：</font>** Yue Hou, Shangzhe Li, Junran Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graphs encountered in practice rarely arrive as a single static snapshot. Instead, they are observed as a stream of tasks whose distributions drift over time, and a deployed model is expected to integrate each new task while preserving what it has already learned. A common remedy is to attach a separate classification head to every incoming task. Such a remedy is wasteful in computation and leaves cross-task regularities unexploited. We propose Graph2Hyper, a lean framework that replaces the per-task head paradigm with a single hypernetwork that synthesizes task-conditioned predictors on the fly, conditioned on the current graph alone. The hypernetwork pairs a frozen, task-shared layer that retains cross-task knowledge with a lightweight task-conditioned layer that captures task-dependent variation. To condition this synthesis, we summarize each task into a task signature obtained by pooling propagated node representations, and accumulate signatures into a compact signature bank that supports rehearsal-free signature matching at inference. To further sharpen within-task discrimination, we introduce class anchors that act as dynamic, task-aware biases on node representations through a learnable mapping. We theoretically show that hypernetwork-mediated parameter sharing is functionally equivalent to interpolating across per-task heads, and that this interpolation tightens the continual generalization bound. Extensive experiments demonstrate that Graph2Hyper attains state-of-the-art accuracy while keeping the trainable parameter budget nearly constant as the task stream grows.

---


### 407. [IntraRec: Untrained 3D Anomaly Detection via Intra-Instance Structural Recurrence](https://arxiv.org/abs/2612.10232)

**<font color=#1a73e8>作者：</font>** Xuanming Cao, Juan Du  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Industrial 3D anomaly detection methods typically rely on reference samples to learn normality, but collecting such samples can be challenging for new products. Existing zero-shot methods often transfer pretrained knowledge to unseen categories and may also rely on auxiliary training data. We propose IntraRec, an untrained 3D anomaly detection method that characterizes normality through structural recurrence within a single test object, without relying on pretrained models or additional training samples. Our key observation is that normal local structures often have geometrically similar counterparts in other regions of the same industrial component, whereas local anomalies can disrupt this structural consistency. IntraRec combines multi-scale geometric descriptors with region-wise matching (RWM) to obtain spatially diverse evidence of normality. For each query patch, IntraRec excludes the region containing the query anchor and retrieves the closest geometric match from each remaining region. The distances associated with the strongest cross-region matches are aggregated to obtain a patch-level anomaly score, and the resulting scores are mapped back to the original point-cloud resolution. This design reduces trivial support from overlapping neighborhoods and prevents any single region from contributing multiple matches. Experiments on synthetic and real-world point clouds demonstrate the effectiveness of IntraRec in anomaly detection. These results support the use of intra-instance structural recurrence as a reference for normality in training-free industrial inspection.

---


### 408. [FBD-CLIP: Discriminative Alignment via Foreground-Background Collaborative Decomposition for Long-Text CLIP Fine-Tuning](https://arxiv.org/abs/2612.10258)

**<font color=#1a73e8>作者：</font>** Yiyang Yao, Shanglin Liu, Xianghui Zeng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Contrastive Language-Image Pre-training (CLIP) struggles with long-text scenarios where captions are dense and structured, a limitation stemming from its predominantly short-caption training. Inspired by the figure-ground segregation principle in human visual perception, we propose FBD-CLIP, a fine-tuning framework that explicitly separates foreground and background to enhance structured representation of dense visual scenes. FBD-CLIP first performs collaborative decomposition on both visual and textual modalities to construct foreground and background training views, then aligns them through a discriminative objective: view-wise contrastive losses align the two modalities within each view, while cross-view suppression keeps foreground and background distinguishable without losing their correlation. Extensive experiments show that FBD-CLIP achieves state-of-the-art performance on long-text retrieval without sacrificing short-caption capability. Moreover, our discriminative alignment strategy can be integrated into existing CLIP fine-tuning frameworks in a plug-and-play manner, consistently boosting their performance without additional inference cost. The code is available at this https URL.

---


### 409. [Mean-Field Reinforcement Learning for Large-Scale Populations](https://arxiv.org/abs/2612.10267)

**<font color=#1a73e8>作者：</font>** Weimin Yuan, Dingwen Pan, Hien Van Nguyen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Addressing the robust guidance of large-scale stochastic swarm systems within unknown reward landscapes, existing control methodologies frequently struggle due to the curse of dimensionality and the accumulation of high-frequency stochastic noise associated with population scaling. This paper presents Leader-Follower Mean-Field Reinforcement Learning Control (MFRLC), an RL framework that integrates mean-field theory to achieve efficient regulation of the population via a single leader. By leveraging the mean-field approximation to decouple high-dimensional observations into scale-invariant macroscopic statistical features, we effectively circumvent the curse of dimensionality. This mechanism mitigates microscopic Brownian motion perturbations, thereby providing the leader with a fixed-dimensional and more stable macroscopic state representation. Furthermore, to address the challenges of sparse rewards and the control of inertial systems, the framework incorporates physics-informed potential-based reward shaping and Ornstein-Uhlenbeck exploration mechanisms. Empirical evaluations across diverse scenarios show that MFRLC converges in fewer training iterations and achieves a favorable return-effort trade-off, with competitive or lower control costs and better task success, while exhibiting robust scalability and scale generalization capabilities.

---


### 410. [Relay-Router: A Model Routing System for Real-World Agents](https://arxiv.org/abs/2612.10269)

**<font color=#1a73e8>作者：</font>** Pengfei Yao, Junhao Yu, Chuanrui Hu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Model routing aims to deliver frontier agent quality at lower inference cost, yet routers calibrated on list prices and static single-turn benchmarks falter in real-world workflows. In practice, task bottlenecks often surface only after environment interaction, making upfront dispatch unreliable; meanwhile, frequent mid-task switching triggers costly prefix-cache rewrites, and weaker models inflate both step counts and multi-turn rework. We present Relay-Router, which jointly models prefix-cache billing and usage inflation offline to select partner models by actual cost under quality constraints. At runtime, a fine-tuned 4B discriminative router leverages paired model cards and retrieved same-pair outcomes for two-stage relay routing: clear routine requests go directly to the weak model, while remaining tasks run on the strong model for the first three working steps before a single optional handoff. This bounds cache-rewrite overhead while adapting to recurring tasks without retraining. We also build a controlled user simulator grounded in large-scale real session statistics for fair, closed-loop multi-turn evaluation of task quality and actual cost. Across three model pairs in single-turn, multi-turn, and cross-harness multi-agent evaluations on TwinRouterBench*, Relay-Router matches strong-model pass rates (-0.5% on average, -2.1% at worst) while cutting mean actual cost by about 42% (up to 62%). At matched cost, it outperforms random routing by 3.0% on average, surpassing eight mainstream baselines (vs. 2.4% for the runner-up, R2-Router).

---


### 411. [IntrinsicGrid: Fast Material-Aware 3D Intrinsic Decomposition and Editing on Sparse Voxel Grids](https://arxiv.org/abs/2612.10270)

**<font color=#1a73e8>作者：</font>** Zihang Zhang, Fumihiko Ino  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D intrinsic decomposition separates a scene into reflectance and shading from posed multi-view images for view-consistent editing, but the images constrain only the product of the two components. Existing methods address this ambiguity with 2D pixel priors that can cross surface boundaries or with pretrained albedo predictors whose outputs change across views. Both choices limit 3D decomposition accuracy. Moreover, neural fields take hours to optimize per scene, and global cluster edits modify every surface in that cluster. We present IntrinsicGrid, which stores and optimizes density, RGB reflectance, scalar shading, and a view-dependent residual on a sparse voxel grid from RGB images alone without a neural network. On this 3D grid, local priors compare neighboring surface voxels using the colors observed across all training views for an initial decomposition. Because local priors leave separated surfaces and inter-material brightness unaligned, a kernel density estimate groups voxels of similar reflectance into materials, and grid connectivity divides each material into regions. Alignment pulls each material toward one reflectance, and calibration sets the relative brightness across materials from boundary shading continuity. On the NeRF-Synthetic and Synthetic4Relight datasets, IntrinsicGrid achieves the highest reflectance peak signal-to-noise ratio without ground-truth scale correction, and stays highest on NeRF-Synthetic under a shared brightness rule. Across three datasets, IntrinsicGrid trains in 3.7 to 8.9 minutes on average, 28 to 83 times faster than IntrinsicNeRF. Once trained, the grid supports direct edits of reflectance, shading, and density per voxel, region, or material without retraining.

---


### 412. [CalibHAI: Uncertainty-Enhanced Human-AI Aggregation with Adaptive Calibration](https://arxiv.org/abs/2612.10274)

**<font color=#1a73e8>作者：</font>** Xuehan Zhao, Minhui Zhang, Jiaqi Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As a key form of human--AI collaboration, human--AI aggregation combines human and AI predictions to improve the reliability of final decisions. Existing aggregation methods incorporate sample features and combine human predictions with AI predictive distributions to produce joint predictive distributions. However, they typically represent human predictions as deterministic hard labels, causing a mismatch between the confidence and accuracy of the joint predictions. This raises two challenges: (1) how to incorporate structured human uncertainty into aggregation, and (2) how to adaptively calibrate human--AI joint predictions across samples. To address these challenges, we propose CalibHAI, a calibrated human--AI aggregation framework that reduces calibration error through a novel aggregation module that leverages category-level human uncertainty. It further improves confidence calibration by rescaling the aggregated logits using an instance-dependent temperature constrained within a fixed range. Experiments on five classification datasets with real human annotations and one multimodal dataset with newly collected annotations show that, compared with advanced human--AI aggregation methods, CalibHAI consistently achieves higher accuracy and reduces expected calibration error by 22.0% on average.

---


### 413. [Temporally Enhanced Global 3D Human Pose Estimation from Radar Point Clouds](https://arxiv.org/abs/2612.10279)

**<font color=#1a73e8>作者：</font>** Dohee Cho, Daniel Sungho Jung, Kyoung Mu Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding human motion from millimeter-wave (mmWave) radar point clouds enables privacy-preserving applications in healthcare and autonomous driving, yet remains challenging due to sparse, noisy observations. Two major challenges motivate our framework. First, accurate human localization from radar point clouds is difficult due to low spatial resolution and frequent spurious points, making it challenging to distinguish human and non-human points. Second, radar point clouds in individual frames provide incomplete human body information due to missing points in body regions caused by radar sensing limitations. To address these challenges, we propose TEMPER, a temporally enhanced framework for global 3D human pose estimation from radar point clouds. To tackle human localization, we introduce a human distance token that distinguishes human from non-human radar points and a joint vote clustering module for accurate human pelvis localization. To complement incomplete per-frame observations, we introduce motion-aligned temporal modeling that leverages temporal context to recover missing human body information across frames. In addition, building on human localization, we introduce a local--global refinement module that improves local human pose estimation by leveraging global human position information. As a result, TEMPER achieves state-of-the-art performance in 3D human pose estimation from radar point clouds through accurate human localization and temporal modeling. Code will be released.

---


### 414. ["Not just the things that are good for one of us": How Modularity Can Support Shared Robot Co-design by Family Members](https://arxiv.org/abs/2612.10293)

**<font color=#1a73e8>作者：</font>** Lingyun Chen, Zhennan Yi, Kaiwen Sun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Domestic robots increasingly enter homes shared by multiple family members, yet a shared home does not imply shared expectations of technology. Designing one robot for a family therefore involves negotiating how different preferences can coexist within one shared robot and what makes that robot "ours." We conducted modular robot co-design sessions with 11 families (N=29, ages 6-87), asking members to design robots individually, compare preferences, and collaboratively construct one shared robot. Families built negotiated sharedness by broadening some ideas to serve multiple members, allowing different preferences to coexist within the same robot, and prioritizing some needs or uses over others based on family values. Modularity supported these negotiations by enabling families to revise particular components, preserve personal differences as options, and personalize configurations for different members. We show how modularity can function as a material resource for negotiating sharedness and derive design implications for configurable shared robots.

---


### 415. [Strong Post-Training from Permissive, Reasoning-Dominant, Web-Scale Pretraining](https://arxiv.org/abs/2612.10296)

**<font color=#1a73e8>作者：</font>** Ali Elganzory, Harsh Raj, Marianna Nezhurina 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Can front-loading instruction and reasoning data into pre-training make permissive-first pretraining competitive with traditional non-permissive mixtures after post-training? We compare 1.7B-parameter models pretrained on 300B tokens under a fixed recipe across four pre-training datasets, of which two are permissive. We first look at Tulu3 SFT and DPO, where such enrichment via front-loading improves reasoning and instruction scores in every pre-training dataset. At matched pretraining compute, both enriched permissive mixtures outperform the tested unenriched non-permissive references on the reasoning-and-instruction suite. At 16K context, they also score above both enriched non-permissive references. We then perform further reasoning SFT on the Tulu3 SFT checkpoints using the same 30K samples OpenThoughts3 dataset. Enriched models from both permissive and non-permissive pre-training datasets achieve substantial further gains on math/code/reasoning. Without front-loading, reasoning SFT outcome strongly drops for all pre-training datasets. Additional controls on MixtureVitae as a permissive mixture show that excluding the OpenThoughts3 reasoning traces data from pretraining reduces strongly subsequent post-training gain on reasoning evals. The beneficial front-loading effect is not restricted to OpenThoughts3 - similar gains are obtained when using other reasoning corpora for post-training. While front-loading reasoning/instruct boosts math/code/reasoning capabilities in post-training for both permissive and non-permissive pre-training mixtures, the permissive mixtures still show gap on general language understanding evals. These results establish front-loading reasoning and instruction data as a route to strong post-training under permissive data constraint and show that pretraining composition strongly determines the effectiveness of successive post-training.

---


### 416. [FALD-Stereo: Frequency-Aware Low-Rank Distillation for Efficient Stereo Matching](https://arxiv.org/abs/2612.10300)

**<font color=#1a73e8>作者：</font>** Ao Xu, Junlong Qiu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Lightweight stereo matching networks use efficient 2D aggregation but have limited context for disparity boundaries and weakly textured regions. Stereo foundation models provide stronger priors at a computational cost that limits real-time deployment. We propose \method, a frequency-aware low-rank distillation framework for efficient stereo matching. Image-high-pass-guided spatial masks route the correlation volume into complementary detail and context branches. A shallow detail branch preserves boundary-sensitive cues, while pooled key/value attention at the context bottleneck captures long-range dependencies. Selective offline distillation uses cached predictions from frozen stereo and monocular teachers. Cross-teacher agreement gates residual and ordinal supervision at pixels with low stereo confidence and stable monocular structure, alongside ground-truth supervision. Teachers are absent from inference. \method obtains 0.48 EPE and 1.99\% Bad 3.0 on Scene Flow and 1.72\% D1-all on KITTI 2015. The student uses 34G MACs and runs in 19 ms at KITTI resolution on RTX 3090, offering a favorable accuracy--efficiency trade-off among representative lightweight real-time baselines.

---


### 417. [NIMBUS: Benchmarking Data and Model Design for Long-Horizon Nowcasting](https://arxiv.org/abs/2612.10303)

**<font color=#1a73e8>作者：</font>** Doyi Kim, Yeeun Seong, Minseok Seo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Precipitation nowcasting has made substantial progress with data-driven models, yet extending forecast lead times remains underexplored. Recent studies have incorporated multimodal observations, numerical weather prediction (NWP) outputs, broader spatial context, and sophisticated refinement techniques. However, because these components are often introduced together with new architectures, it remains unclear whether reported gains arise from architectural advances or from data composition and experimental design. The lack of public multimodal datasets further limits systematic and reproducible evaluation. To address these limitations, we introduce NIMBUS, a public multimodal benchmark supporting precipitation forecasts of up to six hours. Under a unified setting, NIMBUS enables controlled analysis of modality composition, input context, fusion strategies, refinement techniques, and model architectures, allowing their individual contributions to be systematically isolated. In contrast to prior work, our experiments show that adding more input modalities does not yield monotonic improvements. Neither broader spatial context nor diffusion-based refinement consistently improves performance across all settings. By incorporating effective design choices identified through our analysis, a standard 3D U-Net achieves competitive long-horizon forecasting performance, while comparisons with generative models reveal distinct trade-offs between precipitation detection, intensity preservation, and spatial fidelity. These findings highlight the importance of evaluating data and model design choices alongside architectural advances, establishing NIMBUS as a reproducible foundation for extended precipitation nowcasting research.

---


### 418. [Straight Flows on Curved Spaces: Optimal Couplings and Spectral Chords for Riemannian Flow Matching](https://arxiv.org/abs/2612.10304)

**<font color=#1a73e8>作者：</font>** Wenjie Cai, Zhe Zhao, Nianping Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Riemannian flow matching (RFM) regresses conditional velocities along geodesics, simulates its paths numerically on meshes, and fixes two inputs beyond the network: the coupling that pairs noise with data and the conditional path family. We optimize both, guided by one thesis: few-step generation on a manifold depends on how straight the transport trajectories are, not on how smooth the velocity field is. We prove that the RFM objective splits exactly into a reducible fit term and an irreducible conditional-variance floor set by the coupling. Building on the classical non-crossing property of optimal transport, we show that the floor is zero for every coupling that minimizes the expected squared geodesic distance on a complete manifold, including the optimal plan inside each training batch. On compact manifolds with an absolutely continuous base, optimal couplings also avoid the cut locus, where independent pairing yields discontinuous targets, a failure mode with no Euclidean analogue. For the population optimal map and the exact field, exponential-map Euler sampling is exact at any step count. We then remove RFM's last simulation with spectral chords, closed-form paths that decode straight lines in the Laplace-Beltrami embedding and train 13x faster. Optimal coupling makes these chords viable: independently paired chords teleport across the embedded medial axis (94% on a genus-1 mesh, 11% under optimal coupling), and our endpoint bound separates the fit from this defect, which the coupling shrinks 12x. Across spheres, tori, hyperbolic planes, SPD manifolds, meshes, four earth-science benchmarks, and fire and flood events on a real land mesh, optimal couplings lower irreducible training floors 15-80x and reach converged quality at a shared threshold in 2-8 Euler steps, versus 12-20 for independent pairing.

---


### 419. [CrossSeg3D: Segment 3D Instances Online across Embodiments via Nonlinear Spatiotemporal State Estimation](https://arxiv.org/abs/2612.10305)

**<font color=#1a73e8>作者：</font>** Enze Zhu, Kan Wei, Yongkang Zou 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online 3D instance segmentation equips embodied agents with incremental object-level understanding of 3D scenes, yet existing methods remain tailored to indoor scenarios. Across diverse embodiments deployed in confined indoor and open outdoor environments, sensing heterogeneity induces spatial scale variation in current instance measurements, while object motion misaligns memory states with these measurements, jointly compromising persistent instance modeling. To address these spatiotemporal challenges, we propose CrossSeg3D, the first unified framework for cross-embodied online 3D instance segmentation, which formulates instance evolution as nonlinear spatiotemporal state estimation. Specifically, grounded in scale-group invariance, the Spatial Measurement Calibrator (SMC) combines global canonicalization with local modulation to map scale-variant measurements into a common query space. Conditioned on these measurements, the Temporal State Predictor (TSP) predicts the motion-driven evolution of memory states under an advection-reaction prior before confidence-gated association and recurrent update. Extensive experiments establish CrossSeg3D as the new state-of-the-art across aerial, ground-level, and indoor scenarios, with unified cross-embodiment training further widening its margins over competing methods.

---


### 420. [TianMu-Video: Advancing the Quality-Cost Pareto Frontier in E-Commerce Video Generation](https://arxiv.org/abs/2612.10308)

**<font color=#1a73e8>作者：</font>** TianMu Team, Qi Wang, Hairui Peng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scalable e-commerce video generation requires product fidelity, faithful demonstrations, and accurate selling-point communication at sustainable cost. We present TianMu-Video, a framework combining model-aware agent design with domain post-training. Production configurations pair native multi-shot or image-assisted shot-by-shot generation with fixed workflows or adaptive execution. For LTX and H3, post-training combines supervised fine-tuning, preference and reward optimization, and few-step distillation using curated livestream footage and scenario-driven synthetic data. Human evaluation on matched production requests found 91.8% of TianMu-Video outputs usable, compared with 95.0% for Seedance 2.0, while its mean end-to-end cost per 20-second video was approximately 1/155 as high. In a separate blinded comparison under matched generation conditions, reviewers preferred the final post-trained generator over its base checkpoint in 76.4% of the 263 pairs with a decisive preference. This technical report documents the production strategies, training practices, and evaluation methodology underlying this quality-cost trade-off.

---


### 421. [PAGen: Policy-Aware Agentic 3D Scene Generation for Embodied Navigation](https://arxiv.org/abs/2612.10313)

**<font color=#1a73e8>作者：</font>** Jinpeng Xue, Yanqi Bao, Jing Huo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training embodied navigation policies requires diverse sim ulation environments, making agentic 3D scene genera tion a scalable source of training data. Existing methods primarily prioritize visual realism and physical plausibil ity, often overlooking scene navigability and training util ity, resulting in scenes-data whose difficulty may be poorly matched to the current policy model and costly to regener ate. We propose PAGen, a policy-in-the-loop agentic 3D scene generation framework that leverages policy execu tion feedback to assess generated scenes-data and provide guidance to edit data following the navigation policy ca pabilities. Specifically, we introduce Task-Difficulty-Aware Scene Planning, which estimates the initial scene difficulty based on the policy model and translates the task descrip tion and estimated difficulty into a structured scene rep resentation to guide scene generation. Then, Execution Grounded Diagnosis is designed for comparing policy roll outs under standard and oracle-assisted settings, combin ing task outcomes, behavioral traces, and spatial evidence to identify informative scenes and derive editing requests. Based on these requests, Constrained Scene Editing im plements constraint-compliant local modifications to gener ated scenes, enabling efficient iterative refinement without full-scene regeneration. Experiments on HM3D V1, HM3D V2, and HSSD demonstrate that PAGen improves down stream navigation policy performance over existing 3D scene generation methods while increasing data efficiency and reducing generation this http URL page: https:// this http URL.

---


### 422. [Robust Aggregation in Arbitrary Spaces via Quantile Distance Minimization](https://arxiv.org/abs/2612.10318)

**<font color=#1a73e8>作者：</font>** Andreas Nienkötter, Ang Bian, Xiaoyi Jiang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Aggregation is a fundamental concept in science. A universal framework for aggregation is provided by the generalized median. Given a set of objects $O = \{o_1,...,o_n\}$ in a domain $\mathcal{D}$, along with a distance function $\delta : \mathcal{D} \times \mathcal{D} \rightarrow \mathbb{R}_0^+$, the generalized median is an object $\bar{o} \in \mathcal{D}$ that minimizes the sum of distances between $\bar{o}$ and all elements in $O$. This concept has numerous applications, ranging from computer vision (e.g. single rotation averaging), machine learning (e.g. ensemble classification, consensus clustering), bioinformatics to social sciences. However, a recent study reveals that this framework exhibits non-robust behavior in the presence of outliers. In particular, non-metric distance functions often lead to non-robust aggregation. Even when metric distance functions are used, while robustness from the breakdown point perspective can be achieved, estimation inaccuracies still persist. Thus, there is a need of robust aggregation. In this paper, we extend the generalized median framework to enable robust aggregation. Instead of minimizing the sum of distances, we propose using the quantile of distances. To enable gradient-based optimization in continuous domains, we introduce a differentiable formulation by employing a soft computation of rank operators. Experiments conducted on three continuous domains (vectors, 3D rotations and a test time augmentation task) and two discrete domains (rankings and clusterings) clearly demonstrate that the proposed framework achieves robust estimation in the presence of outliers, for both metric and non-metric distances with over 50% outliers. This work helps bridge a gap in the current literature for aggregation in arbitrary spaces.

---


### 423. [Are Hypergraph Benchmarks Truly Higher Order? An Information Theoretic Evaluation](https://arxiv.org/abs/2612.10327)

**<font color=#1a73e8>作者：</font>** Yanming Xia, Angelica Aviles-Rivero  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Do existing hypergraph benchmarks truly require higher order information? Surprisingly, we find that many do not. We introduce an information theoretic framework for quantifying the task relevant information lost when a hypergraph is reduced to its clique expansion. Within this framework, we introduce the \emph{mutual information gap}, $\Delta I = I(HG;Y)-I(G;Y)$, which quantifies the task relevant information lost under clique expansion. We prove that $\Delta I$ is exactly equal to the gap in Bayes optimal cross entropy, thereby characterizing the irreducible loss in optimal predictive performance incurred by clique expansion. Using complementary generative and neural mutual information estimators, we show that synthetic benchmarks exhibit substantial mutual information gaps, whereas several widely used real world hypergraph benchmarks retain nearly all task relevant information in their clique expanded graph representations. These findings suggest that many existing benchmarks contain little task relevant information beyond pairwise graph structure. More broadly, our framework provides a principled criterion for distinguishing the intrinsic higher order information content of a benchmark from the performance of a particular learning model, establishing a rigorous foundation for future higher order benchmark design.

---


### 424. [Spectral Re-Basin for Aligning Neural Weights](https://arxiv.org/abs/2612.10330)

**<font color=#1a73e8>作者：</font>** Ya-Wei Eileen Lin, Thomas Dagès, Daniel Herbst 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Linear mode connectivity is often analysed through exact parameter symmetries, especially hidden-unit permutations that leave the network function unchanged. Yet, many relationships between trained networks are not captured by bijective coordinate relabelings: widths may differ, neurons may split or clone, and explicit parameter symmetries may be broken. In this paper, we introduce spectral re-basin, taking an operator perspective on hidden-unit geometry to align neural weights through the functional geometry of hidden units. Specifically, we represent each hidden layer as a graph of neurons built from layerwise descriptors (weights or activations), associate it with a graph shift operator, and study two coupled objects: layerwise graph functional symmetries, which preserve the relational geometry, and intertwining correspondences across layers from two models, which align their graph structures. We show that permutations arise as a special case of this viewpoint and derive results for non-bijective constructions. Our analysis connects correspondence quality to preserved spectral modes, functional exchangeability of neurons, and bounds on endpoint distortion and linear path barriers. These findings suggest that neural weight alignment with low interpolation barriers need not rely on exact parameter symmetries but can be obtained from broader spectral operator compatibility in hidden-unit geometry.

---


### 425. [Bridge-WAM: Bridging Predictive World Modeling and One-Step Vision-Language-Action Control](https://arxiv.org/abs/2612.10340)

**<font color=#1a73e8>作者：</font>** Yan Zhang, Zhiqiang Dong, Rongjian Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reducing action-generation steps is useful only if a robot policy retains high task success. We present Bridge-WAM, a framework for one-step vision-language-action control that combines predictive visual training with interval-based action generation. During adaptation, an auxiliary image expert predicts visual latents at multiple future horizons alongside an action expert. The experts share current-observation context, while a structured attention mask keeps future visual tokens outside the action path. To reduce iterative sampling cost, both branches learn MeanFlow interval velocities. Motivated by the evolution of future observations from the current scene, we center their Gaussian sources on current visual latents and available action context, respectively. Visual supervision shapes the shared representation during training. At deployment, the policy uses only the context and action expert. Using LoRA adaptation of pretrained weights and training of added modules, Bridge-WAM achieves 98.5% average success across four LIBERO suites with one action-expert call and 174.471 ms median full-pipeline latency on an RTX 3090. Our ten-step LoRA-adapted pi0.5 reference records 86.75% success and 526.721 ms latency. The one-step operating point thus combines 11.75 percentage points higher recorded success with 66.9% lower median latency. Flow-matching comparisons assess performance across sampling budgets. RoboTwin and a real-robot paper-cup task further characterize deployment scope.

---


### 426. [On the Reliability of Neural Surrogates for Control: From Closed-Loop Data](https://arxiv.org/abs/2612.10341)

**<font color=#1a73e8>作者：</font>** Wenshuo Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Existing studies of neural surrogates for control typically generate training data on demand with numerical solvers, using richly exciting inputs. In many real systems, however, the only data at hand are closed-loop logs of a conservative incumbent controller, which carry little excitation and are constrained by safety. This creates a lab-to-field gap: surrogates trained on idealized data provide accurate action responses for controller design, whereas surrogates trained on real logs can predict the logged trajectories accurately yet misrepresent the system's response to the actions a new controller would take. As a result, a new controller that looks better on the surrogate may bring no improvement once deployed, or may even perform worse than the incumbent, up to destabilizing the closed loop. We therefore study three progressive questions: (1) What is the failure mechanism of neural surrogates trained on such logs? (2) Can we tell, before deployment, whether a new controller will be harmful, and whether it will be near-optimal? (3) Can this failure be mitigated? These questions bear on whether AI can be trusted and used responsibly in high-stakes domains such as energy, manufacturing, and infrastructure.

---


### 427. [Depicting Proteins in Cells: Sequence-Conditioned Generation of Subcellular Localization Images](https://arxiv.org/abs/2612.10350)

**<font color=#1a73e8>作者：</font>** Yuhang Zhang, Bo Li, Lawrence Minghao Sun 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Subcellular localization is fundamental to understanding protein function and identifying drug targets. Because localization is jointly determined by the protein sequence and the cellular context, predicting how an uncharacterized protein is distributed within a given cell requires modeling both. Yet most computational methods predict compartment labels from the sequence alone, ignoring the cell. Recent generative models instead synthesize the protein image within a given cell, but lack a unified evaluation and suffer from train--test homology leakage. To address these issues, we formulate the problem as sequence-conditioned image generation and introduce PICLoc, a Protein-In-Cell Localization benchmark. Built from 87,523 immunofluorescence fields of view of 13,603 proteins across 42 cell lines in the Human Protein Atlas, PICLoc provides a homology-aware split that separately evaluates generalization to unseen proteins, unseen cell lines, and both. It also defines a unified protocol that assesses localization accuracy, image realism, and pixel fidelity. Under this protocol, representative methods retrained on PICLoc generalize poorly in all three settings despite relying on complex training pipelines. Motivated by these findings, we further propose PICFlow, a flow-matching model that generates the protein image conditioned on the cell's reference stains, a regression prior, and a learned protein representation fused with cell features via slot-based compartment routing. PICFlow achieves superior performance over all retrained methods across the three settings. Ablation studies validate its design, and the slot routing offers an interpretable view of how each protein is distributed across compartments.

---


### 428. [Generator Disagreement Acquisition for Sample-Efficient Molecular Discovery](https://arxiv.org/abs/2612.10352)

**<font color=#1a73e8>作者：</font>** Zakaria Shams Siam, Syed Arsalaan Nadim, Vijil Chenthamarakshan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Goal-directed molecular design often emphasizes the best molecule found, whereas practical discovery campaigns require multiple promising candidates under a limited budget of expensive oracle evaluations. In parent-conditioned search, however, a parent's observed reward need not reflect its ability to generate valuable offspring. This motivates selecting parents using predicted offspring reward distributions rather than their own scores alone. We introduce Generator Disagreement Acquisition (GDA), a closed-loop framework that allocates oracle queries at the parent level. GDA samples offspring from each candidate parent and combines the mean and dispersion of their surrogate-predicted rewards to select which parents supply candidates for oracle evaluation. This dispersion, termed generator disagreement, measures variation in predicted rewards across offspring rather than disagreement among predictors for a fixed molecule. Oracle feedback updates both the surrogate and the parent pool. We evaluate GDA on six tasks across DOCKSTRING and GEAM. All methods start from the same 512 labeled molecules and receive 800 additional oracle evaluations. With random-forest ensembles, GDA reaches $100$ top-$1\%$ hits in all five seeds on all six tasks, with lower mean oracle burden than each tested external baseline that reaches this count. Among the compared discovery methods, GDA achieves the highest mean final top-$1\%$ hit yield on two DOCKSTRING tasks (F2 and PPAR) and one GEAM task (FA7). Holding the other GDA components fixed, the disagreement bonus adds more than $100$ hits on average on each of these three tasks, with gains in every seed. These results support parent-level acquisition from predicted offspring distributions as a sample-efficient strategy for identifying multiple high-scoring candidates for downstream evaluation.

---


### 429. [Position Matters in the Overlap: Analyzing Chunk Alignment for Long RGB Sequences](https://arxiv.org/abs/2612.10353)

**<font color=#1a73e8>作者：</font>** Hanna Bae, Sojeong Song, Gyojin Han 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Estimating dense geometry and camera parameters from image sequences has shifted from classical multi-stage pipelines toward feed-forward models. However, scaling such models to long sequences remains challenging as memory and computational costs grow rapidly with sequence length. A common solution partitions the sequence into overlapping chunks, reconstructs each independently, and aligns adjacent chunks over their shared overlap, making chunk alignment critical to global reconstruction quality. Existing methods improve this alignment by selecting or weighting reliable correspondences or favoring context-balanced overlap regions. However, how alignments induced by individual overlap positions differ and relate to the full-overlap alignment has not been quantitatively characterized. We therefore analyze how individual overlap positions relate to the full-overlap alignment. We observe a consistent position-dependent residual pattern and find that residual directions remain informative across the overlap, while reliable magnitude estimates are concentrated in interior positions. Motivated by this, we propose BIRD, which decomposes the overlap into per-position alignments, aggregates directional estimates across the full overlap, and estimates magnitudes from interior positions. These components are combined into a single Sim(3) correction to refine the full-overlap alignment without additional feed-forward inference. Integrated into VGGT-Long and SwiftVGGT, BIRD improves trajectory accuracy on KITTI Odometry, the Waymo Open Dataset, and Virtual KITTI 2, reducing ATE on KITTI by 18.7% for VGGT-Long and 9.7% for SwiftVGGT.

---


### 430. [OVSQA: No-Reference Quality Assessment for Novel View Synthesis via Hierarchical Object-View-Scene Modeling](https://arxiv.org/abs/2612.10359)

**<font color=#1a73e8>作者：</font>** Jie Hao, Shuo Yang, Huiyu Duan 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> As novel view synthesis (NVS) becomes increasingly important for immersive experiences and 3D content creation, reliable scene quality assessment methods are essential for evaluating synthesized content and guiding reconstruction optimization. However, widely used spatial aggregation and view averaging methods can obscure distortions confined to individual objects or a small subset of views, weakening their influence on overall quality judgments. To address this issue, we propose OVSQA, a no-reference scene quality assessment framework that organizes quality information through hierarchical object-view-scene modeling. At the object-to-view level, the model captures local quality cues through object-region encoding and inter-region interaction, and then adaptively fuses them with global quality representation. At the view-to-scene level, learned view aggregation and distribution-aware residual correction incorporate inter-view quality variations and low-quality tail statistics into scene quality prediction. Extensive experiments demonstrate that OVSQA achieves state-of-the-art (SOTA) performance on benchmark datasets, while ablation studies confirm the effectiveness of the proposed components. Qualitative results show that with only scene-level supervision, the model can reveal local quality differences and assign higher aggregation weights to noticeably degraded views. Furthermore, we use predicted object quality to select associated 3D Gaussians for targeted optimization. Under the same additional iteration budget, this strategy yields larger foreground-instance PSNR gains than whole-scene optimization in most evaluated cases, highlighting the potential of quality assessment to guide reconstruction optimization.

---


### 431. [Omni-H3-AV: Scaling Universal Audio-Video Restoration to Infinite Horizons](https://arxiv.org/abs/2612.10365)

**<font color=#1a73e8>作者：</font>** Zihao He, Songhua Liu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified audio-video restoration faces conflicting failure modes: modern multi-degradation footage suffers blurred typography and over-warmed whites, whereas century-old archival cinema suffers chunk-boundary color flashes and speech enhancers that erase musical accompaniment. Naive unification breaks because text classifier-free guidance drifts chromatically, long bidirectional attention exhausts accelerator memory, and unconstrained acoustic denoising treats violin or singing as structured noise. We present Omni-H3-AV, built on Open-H3 with decoupled visual and acoustic trajectories: a daylight-neutral visual LoRA trained with pixel-space white-balance, anti-clutter, and stroke guards pairs with an optional bounded 3D post-refiner, while a discriminative speech front-end and partial-noise Audio DiT sit behind a semantically vetoed dual-route gate with tonal-notch music protection. Without long-video retraining, training-free $3\times 17$ stride phase-locking and progressive per-row AdaLN masks sustain flat $O(1)$ accelerator memory across long horizons. Across modern video super-resolution, paired multilingual benchmarks, minute-long archival sound films, and out-of-distribution audio routing audits, Omni-H3-AV eliminates seam flashes, preserves typographic and chromatic neutrality, and cleans dialogue while leaving musical harmonics intact. Code and resources are available at this https URL .

---


### 432. [Post-Hoc Domain-Specific Subject Refinement for Generated Commercial Imagery](https://arxiv.org/abs/2612.10368)

**<font color=#1a73e8>作者：</font>** Qiqi Gao, Jiafeng Mao, Xingchao Yang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Subject-driven image generation is a core need in commercial production. While recent image generation and editing models can produce realistic commercial imagery, their outputs are often unusable in practice due to inconsistent fine-grained subject details such as logos, text, and materials. We therefore treat subject correction as a problem in its own right. Given a generated image with acceptable layout, pose, and background, we refine only the subject-specific errors, guided by a reference. We argue that what matters is not architecture but supervision data: what a model should correct and preserve can be shaped directly through how its training data is built. We propose a reusable triplet data construction paradigm that organizes heterogeneous sources into a unified supervision format. This formulation enables a lightweight post-hoc refiner to learn both reference-guided subject correction and preservation of accepted scene content. We instantiate the refiner using an existing OminiControl/FLUX.1-dev backbone with LoRA, without task-specific modules, auxiliary losses, or inference-time spatial guidance. Experiments on controlled test cases and real upstream-generator failures show that domain-aligned triplet supervision yields the best foreground correction while keeping background drift comparable to mask-restricted methods, across product appearance, transparent objects, and illumination mismatch.

---


### 433. [Agreement of chest CT report metrics with radiologist-adjudicated errors](https://arxiv.org/abs/2612.10377)

**<font color=#1a73e8>作者：</font>** Hanbin Ko, Rong Yang, Ji Young Lee 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Claims of progress in radiology report generation rest on automated metrics rather than radiologist review. It remains unclear whether these metrics, most validated on chest radiographs, follow clinical errors in chest computed tomography (CT) reports, which can contain errors of different consequence and are written as structured templates and free prose. We present CERA-Bench, 200 chest CT report pairs with 489 radiologist-adjudicated errors labeled by category, anatomic region, and criticality, each reference presented in structured and prose form with identical content. Across 16 existing metrics, agreement with adjudicated error counts reached at most Kendall tau = 0.58. Within this limited agreement, most metrics followed critical errors less closely than minor errors and changed their scores when only the reference format changed, and several reported errors on pairs with identical content. A simple fine-tuned baseline reached tau = 0.78, showing these properties are attainable. CERA-Bench and the baseline are publicly released.

---


### 434. [Counterfactual Reward Learning for Autonomous Driving](https://arxiv.org/abs/2612.10382)

**<font color=#1a73e8>作者：</font>** Eray Çakar, Shadi Hamdan, Jiazhi Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Assessing the quality of driving behavior is a key capability for autonomous driving. Existing methods are typically designed in simulation and rely on privileged information, making them inapplicable to real-world driving videos. Recent work infers rewards from videos as a byproduct of video prediction, but such models often conflate inherent uncertainty with undesirable behavior. To ensure robustness across a wide range of driving behaviors, from expert maneuvers to traffic violations and collisions, we construct Counterfactual CARLA (COCA), a dataset of counterfactual driving scenarios in CARLA. Using COCA, we train a reward prediction model (RELACS) that scores driving behavior directly from visual observations without relying on privileged information or future prediction. Despite being trained on synthetic data, RELACS generalizes well to real-world driving scenarios and proves practically useful for data curation by effectively identifying high-quality subsets that preserve downstream driving performance.

---


### 435. [RoadSplat: Feed-forward Road Surface Reconstruction with Meshgrid Gaussian](https://arxiv.org/abs/2612.10383)

**<font color=#1a73e8>作者：</font>** Dahang Huang, Kangwei Liu, Bo Zheng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate 3D road reconstruction is crucial for autonomous driving. Recent 3D Gaussian Splatting (3DGS) methods achieve high-fidelity rendering but rely on time-consuming per-scene optimization. Feed-forward architectures bypass this bottleneck but predict unconstrained primitives, causing severe geometric fragmentation on texture-less asphalt. To resolve this, we propose RoadSplat, an optimization-free, feed-forward 3DGS framework. RoadSplat introduces a strong geometric prior by anchoring Gaussian primitives to a trajectory-guided reference meshgrid. Furthermore, a height-adaptive pillar sampling mechanism lifts multi-view features into a structured Bird's-Eye-View (BEV) representation. This design robustly recovers the true 3D topology and decodes physical attributes in a single forward pass. Extensive experiments on large-scale datasets demonstrate that RoadSplat achieves state-of-the-art rendering fidelity and geometric consistency. By eliminating per-scene optimization, our method delivers a superior accuracy-efficiency trade-off while simultaneously outputting accurate 2D semantic maps. Our project page is at this https URL

---


### 436. [No Sigmoid Required: Exact Feasibility for Constrained $q$EHVI](https://arxiv.org/abs/2612.10384)

**<font color=#1a73e8>作者：</font>** Shuhei Watanabe, Kaito Baba  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Constrained multi-objective optimization is essential for engineering design, requiring sample-efficient batch evaluation strategies due to costly simulations. Although Bayesian optimization using $q$CEHVI is highly effective, estimating its probability of feasibility (PoF) relies on a sigmoid relaxation, which introduces bias and a tunable parameter. Naïve marginalization can eliminate the sigmoid, but we find that it can lead to overestimation of the acquisition function for $Q>1$ when running points are spatially concentrated. This paper theoretically analyzes this error's source and derives an unbiased, low-variance Rao-Blackwellized (RB) estimator that replaces the candidate feasibility indicator with its exact conditional expectation. Using a synthetic problem that reproduces a concentrated scenario, we first verify that the RB approach suppresses the overestimation in the infeasible region. Furthermore, our approach resolves the sigmoid-induced PoF overestimation, improving sample efficiency near the feasibility boundary. Experiments on real-world benchmark problems demonstrate that our method yields stable performance, eliminating the parameter sensitivity of the sigmoid relaxation.

---


### 437. [A Scalable Configuration-Search Framework for Multi-Agent Path Finding with Precedence Constraints](https://arxiv.org/abs/2612.10390)

**<font color=#1a73e8>作者：</font>** Viraj Parimi, Brian C. Williams  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Multi-Agent Path Finding with Precedence Constraints (MAPF-PC) requires agents to visit ordered goal sequences while satisfying arbitrary acyclic dependencies among goals. Existing MAPF-PC solvers coordinate complete single-agent paths with CBS-PC providing completeness and optimality but demonstrated only at the scale of dozens of agents, while PBS-PC reaches hundreds by sacrificing both guarantees. Scalable MAPF methods based on priority inheritance and lazy configuration search do not transfer directly to MAPF-PC because active goals depend on task progress, and an agent blocked by precedence constraints may be unable to resolve the blockage itself. We extend these paradigms to MAPF-PC by augmenting joint configurations with task progress and introducing precedence donation, which propagates priority through the dependency graph to agents that own the blocking goals. Building on this mechanism, we introduce three planners. PIBT-PC is a fast online solver that constructs one joint move at a time but is incomplete. LaCAM-PC embeds PIBT-PC within lazy configuration search to revisit earlier coordination decisions, achieving completeness. LaCAM*-PC further retains and rewires the explored configuration graph, providing anytime improvement and eventual optimality. We also release a benchmark of over 5,000 fixed-assignment instances spanning fourteen maps, varying goal-sequence lengths and precedence structures. Our methods solve up to 91.7% of the 5,020 standard instances, compared with 2.6% and 24.0% for CBS-PC and PBS-PC respectively, and the LaCAM variants remain within 3% of their sum of loss on jointly solved instances. They can also scale to instances with up to 6,000 agents and 12,000 goals, more than an order of magnitude beyond the previously reported MAPF-PC frontier.

---


### 438. [FlashVoro: Fast and Memory-Efficient Training and Inference for Power Foam](https://arxiv.org/abs/2612.10391)

**<font color=#1a73e8>作者：</font>** Tianyu Xiong, Rui Li, Jiaqi Yang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Power Foam fits a scene by rasterizing textured power cells and can render it by tracing their shared faces. FlashVoro exploits different forms of reuse in the two operations. Training kernels recompute directional weights at each texture site and sum geometry derivatives within each cell. At inference, a packed face walk fetches the neighbor only after choosing an exit, and one RTX ray-sphere query skips empty cells before the walk begins. With a fixed eye-cell start, the new implementation reduces mean tracing time from 5.541 to 1.627 ms on Kitchen and Garden. Sphere entry reduces it further to 1.254 ms. Eight-lobe directional appearance occupies 66 rather than 112 bytes per site. The training kernels reduce late-stage tensor allocation, although peak device memory over the full training command can increase. Across 11 scenes on one RTX PRO 6000 Blackwell, FlashVoro averages 11.93 minutes to train and 943 frames/s. VoroTracing takes 3.59 times as long to train and released Power Foam takes 2.74 times as long. FlashVoro renders at 1.41 times and 5.41 times their native frame rates, respectively. Mean held-out LPIPS is 0.266 for FlashVoro, 0.256 for VoroTracing, and 0.295 for Power Foam.

---


### 439. [Compact Second-Scale Vital-Sign Forecasting via Persistence-Anchored Residual Learning](https://arxiv.org/abs/2612.10393)

**<font color=#1a73e8>作者：</font>** Lijie Zhou, Luran Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Short-horizon forecasting of physiological vital signs is essential for real-time signal quality assurance and early anomaly detection in intensive care units. This paper investigates persistence-anchored residual learning, a compact modeling framework that constrains neural forecasters to inherit the stability of persistence baselines while learning context-dependent corrections. We evaluate this approach on four 1 Hz physiological channels from the BIDMC dataset: heart rate (HR), pulse rate (PULSE), respiratory rate (RESP), and oxygen saturation (SpO$_2$). Given a 60 s observation window, the method centers each channel on its most recent valid observation and uses explicit observation masking to handle missing data. The Persistence-Anchored GRU (PA-GRU) uses a zero-initialized readout on a 32-unit gated recurrent unit and has 5,352 parameters. It reproduces persistence at initialization. Experiments demonstrate that direct forecasting formulations degrade 49.5-68.9% relative to persistence on validation data, whereas residual formulations consistently improve upon it. With an identical backbone, PA-GRU achieves 42.0% lower MSE than its direct counterpart. On 11 held-out records (899 windows), PA-GRU reduces MSE by 12.0% versus persistence and 49.4% versus a 15 s linear trend, outperforming both baselines on all test records. Channel-wise analysis reveals a metric-dependent trade-off: RMSE decreases uniformly by 2.5-10.5% across all channels, while MAE decreases for HR (7.3%) and PULSE (4.8%) but increases for RESP (12.8%) and SpO$_2$ (32.3%). These results demonstrate that persistence anchoring provides a robust and efficient framework for compact short-horizon forecasting in resource-constrained clinical monitoring.

---


### 440. [PhyTS: A Benchmark for Weak-Signal Recovery in Physics Time Series](https://arxiv.org/abs/2612.10394)

**<font color=#1a73e8>作者：</font>** PhyTS Collaboration, Benedict Armstrong, Jeroen Audenaert 等 27 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce PhyTS, a benchmark suite of precision physics time series datasets for machine learning, spanning experiments in gravitational-wave detection, dark matter searches, neutrino mass determination, and stellar variability detection. Despite their diverse physics goals, these domains share a common challenge: recovering weak, structured signals and estimating underlying physical parameters from noise-dominated measurements. Unlike standard sequence modeling benchmarks such as audio and speech, these data exhibit non-Gaussian and non-stationary noise, long-range temporal correlations, detector-specific systematics, irregular sampling, and signals that are sparse, weak, or only partially modeled. As a result, they provide a challenging testbed for evaluating whether modern AI methods can support downstream scientific inference. We provide standardized tasks, data splits, and evaluation protocols for denoising, signal recovery, and parameter inference across physics domains, along with baseline results. By unifying diverse weak-signal inference problems under a common framework, this benchmark aims to enable reproducible evaluation and accelerate the development of more robust, interpretable, and physically grounded methods for physics time series analysis.

---


### 441. [AutoResearch Arena: An Evidence-Linked Benchmark for Auto-research Agents](https://arxiv.org/abs/2612.10395)

**<font color=#1a73e8>作者：</font>** Jianbiao He, Dawei Wang, Ruofeng Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AutoResearch Arena benchmarks end-to-end computational research using shared task specifications and adapters that preserve each agent framework's native workflow. Unlike evaluations that rely heavily on fixed baselines, our suite includes four from-scratch tasks and one with PPO starter code, preserving each framework's native workflow. The benchmark reports final-artifact scores, trajectories from logged measurements, and six-dimensional process assessments grounded in plans, experiment traces, reports, and execution logs. Across seven frameworks and four model configurations, 125 of 140 evaluation conditions yielded valid task scores. Where scores were comparable, the leading framework varied by task and model. An audit of one run uncovered an unsupported sensitivity claim and a change to the final estimator with no recorded retest. Separate measurement audits found that trajectory metrics were sensitive to logging choices and that agreement between two judges varied by process dimension. Code and benchmark results are available in the GitHub repository and on the live leaderboard.

---


### 442. [VSurf: Feed-forward Visual Surface Learning with Structured Scene States](https://arxiv.org/abs/2612.10398)

**<font color=#1a73e8>作者：</font>** Zipeng Wang, Zehao Wu, Dan Xu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering coherent 3D surfaces from multi-view images is a fundamental task in computer vision. Existing visual geometry transformers produce redundant and potentially inconsistent per-view pointmaps, while methods based on spatially unstructured global states struggle to preserve fine-grained geometric details. In this work, we introduce VSurf, a feed-forward framework that reconstructs coherent 3D surfaces from unposed multi-view images. VSurf consolidates noisy multi-view geometry predictions into Structured Scene States, a spatially organized sparse 3D representation that enables global geometric reasoning while preserving local surface details. Specifically, VSurf employs contractive voxelization to accommodate unbounded geometry, followed by a voxel transformer that interleaves global voxel self-attention with cross-attention to frontend context features. We further incorporate 3D geometric priors into cross-attention through a parameter-free positional embedding that lifts frontend context tokens into a shared 3D coordinate space. The resulting scene states are progressively upsampled through a sparse convolutional surface decoder to recover detailed, surface-aligned oriented this http URL experiments across diverse datasets demonstrate that VSurf achieves superior geometric accuracy and surface normal consistency over existing feed-forward methods, with consistent improvements across multiple geometry transformer frontends. Project page: this https URL.

---


### 443. [CoRE: Learning to Retrieve Context-Compatible Normal References for Multivariate Time Series Anomaly Detection](https://arxiv.org/abs/2612.10399)

**<font color=#1a73e8>作者：</font>** Weixu Wang, Xiaobo Zhou, Xin Qiao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent representation-based methods have advanced multivariate time series anomaly detection (MTSAD) by measuring deviations between test samples and normal references in latent space. However, prevailing approaches typically pool references across all operating contexts and perform global matching. Consequently, a context-incompatible response may still match normal references from another context, making context-dependent anomalies difficult to detect. To overcome this limitation, we propose CoRE, a novel Context-Compatibility-guided Reference Retrieval framework that evaluates each response only against normal references compatible with its preceding context. To ensure reliable retrieval in dynamically evolving systems, CoRE employs evolution-refined compatibility learning, which first establishes stable state-level regions and then refines them with evolution cues to distinguish similar states following different trends. CoRE further combines reference deviation with context-response incompatibility for anomaly scoring, thereby mitigating misleading cross-context matches and making context-dependent anomalies more distinguishable. Extensive experiments on five real-world datasets demonstrate that CoRE achieves state-of-the-art (SOTA) performance.

---


### 444. [PQC Migration: End-to-End Performance Profiling of Quantum Cryptographic Algorithms in QUIC](https://arxiv.org/abs/2612.10400)

**<font color=#1a73e8>作者：</font>** Rahul, Manjesh K. Hanawal, Sameer G. Kulkarni 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Post-quantum signatures make the TLS 1.3 handshake several times larger, and QUIC limits what a server may send to an unvalidated client to three times the bytes it has received. We measure how this limit interacts with the ClientHello and with the certificate. We implement in aioquic, on the final FIPS 203 and FIPS 204 algorithms, three ClientHello key-share strategies, the four certificate-size reductions named in the IETF guidance for post-quantum TLS (cached information, compression, abridged certificates and Trust Anchor IDs), and landmark-relative and standalone Merkle Tree Certificates with an issuance log, two cosigners and trust anchor negotiation. Over 672 configurations, four emulated networks and 1.19 million verified handshakes, the round-trip count follows from flight size against budget in every cell, and the key share sets the budget. A three-certificate ML-DSA-44 chain takes two round trips (126 ms on LTE against 65 ms for ECDSA); abridging and Trust Anchor IDs halve the flight but still overflow. A landmark-relative Merkle Tree Certificate restores one round trip (65 ms), but only behind a post-quantum ClientHello, whose second datagram doubles the budget; after an X25519 ClientHello the same certificate stalls. A standalone Merkle Tree Certificate stalls even with an ECDSA key, and HelloRetryRequest adds a round trip in our measurement without ever saving one.

---


### 445. [The Missing Certificate: Sparse Sinkhorn for Semi-Relaxed Optimal Transport](https://arxiv.org/abs/2612.10410)

**<font color=#1a73e8>作者：</font>** XiaXue Ouyang, Xuan Jiang, Jiadi Lv 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Semi-relaxed optimal transport (SROT) enforces one marginal exactly while relaxing the other, making it suitable for comparing measures with unequal reliability. Although Sinkhorn iterations efficiently solve entropic SROT, each iteration requires dense Gibbs kernel actions with quadratic time complexity. Existing importance sparsification rules for OT do not directly extend to SROT: at the one-hard-marginal boundary, their sampling certificates degenerate to a trivial hard-marginal bound and lose the entrywise information required for effective kernel sampling. We introduce SparSROT, an importance-sparsified Sinkhorn method based on a new computable upper bound for the unknown optimal SROT plan. The resulting SROT-specific certificate combines both the distribution prior with local Gibbs geometry. By constructing a sparse kernel with $s=\widetilde O(N)$ entries, SparSROT reduces the per-iteration cost from $O(N^2)$ to the near-linear complexity $\widetilde O(N)$ with sample size $ N$. Theoretically, we establish a high-probability guarantee showing that the sparse SROT value consistently approximates its dense counterpart. Experiments on synthetic benchmarks, generative modeling, and computer vision applications show that SparSROT achieves accurate approximation and favorable runtime scaling while preserving the task-level gains of dense SROT.

---


### 446. [Tolerance-Aware Reservoir Property Prediction from Wireline Logs: Representation Complementarity, Decision Sensitivity, and Offline Transfer](https://arxiv.org/abs/2612.10411)

**<font color=#1a73e8>作者：</font>** Minjie Chen, Jiawei Xin, Chengfeng Wu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predicting petrophysical reservoir properties from wireline logging curves is challenging due to co-existing continuous regression targets, discrete default-state boundaries, and asymmetric operational tolerance metrics where standard squared-error loss diverges from industrial utility. We investigate a modular framework coupling target-specific gradient-boosted trees, whole-well deep sequence networks, conditional distribution estimation, and metric-aligned action decoding. Across two offline benchmarks, the public North Sea Volve/PDDA dataset (9 training, 4 test wells) and an internal industrial dataset (80 training, 10 blind wells), the methods show distinct representation regimes. On Volve, a target-specific tree with a joint water-saturation gate attains a pooled RMSE of 0.10619, outperforming the five-log random-forest baseline (0.11082) and an 18-stage dual-backbone sequence chain trained from scratch (0.14695). On the internal benchmark, hierarchical tree-sequence fusion elevates the five-fold well-grouped composite score from 80.88 to 81.63. Controlled leave-one-module-out ablations, factorial interaction tests, and sensitivity sweeps under frozen base learners confirm that gains are target-dependent: sequence models add vital context across thin beds (below 0.5 m), lithologic transitions, and fluid boundary gates, yet contribute zero gain to continuous porosity regression in homogeneous intervals, while the full sequence pipeline fails to transfer to the small public set. Grounded across 94 boreholes, this study establishes metric-aligned decoding and complementary fusion as conditionally robust strategies while delineating explicit transfer boundaries for deep sequence architectures.

---


### 447. [SuperArt: Articulated Object Decomposition with Consistent Superquadrics](https://arxiv.org/abs/2612.10413)

**<font color=#1a73e8>作者：</font>** Daeun Lee, Minkyun Seo, Tiago Novello 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Superquadric decomposition provides compact and interpretable representations of 3D objects. Recent works have explored superquadrics for jointly modeling the geometry and motion of articulated objects through per-instance optimization. Meanwhile, current feed-forward methods process point clouds from each articulation state independently, making it difficult to obtain consistent decompositions and recover motion. To this end, we present SuperArt, a framework that jointly recovers a shared superquadric decomposition and articulated motion from multi-state point clouds. It alternates attention within and across states to predict shared geometry and groups superquadrics that move together. Each group is assigned a shared screw axis and state-specific joint parameters. On PartNet-Mobility, it achieves competitive L1 Chamfer errors with less variation across states than per-state decomposition methods. Beyond reconstruction, our superquadric representation yields more accurate articulation estimates than the baselines without primitive representations. We further demonstrate its applicability to robotic manipulation and rearticulable object generation.

---


### 448. [AmodalMate: Amodal 3D Completion for Assembly via Mating-Guided Interface Repair](https://arxiv.org/abs/2612.10420)

**<font color=#1a73e8>作者：</font>** Hongxing Fan, Zhe Huang, Xiaofan Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Amodal 3D completion aims to recover the complete 3D geometry of a partially occluded object from a single image. For parts in an assembly, visual plausibility alone is insufficient: when the hidden region contains the mating interface, even small geometric errors can prevent two parts from fitting together. We formulate amodal 3D completion for assembly, where the completed part must both match the visible evidence and fit a mating part whose complete 3D geometry is given. We propose AmodalMate, an agentic framework that uses the mating part to recover the hidden interface rather than relying solely on generic shape priors. It first generates a 3D candidate with pretrained 2D amodal completion and image-to-3D models. AmodalMate then performs mating-guided interface repair by diagnosing the candidate against the mating part, deciding whether to create, reshape, or reposition the interface, or to correct the upstream stage that introduced the error, implementing the repair as a geometry program, and verifying the fit by trial assembly. To avoid solving recurring defects from scratch, it distills verified repair programs into a reusable skill library and adapts them to new parts without updating model weights. We further construct a benchmark of mechanical part pairs with partially to completely occluded mating interfaces. Experiments show that AmodalMate substantially improves both reconstruction quality and assembly success over pipelines that combine existing amodal 3D completion and assembly methods, while nearly eliminating interpenetration between the assembled parts. Project page: this https URL.

---


### 449. [Distributed Natural Policy Gradient Primal-Dual Methods for Constrained Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.10422)

**<font color=#1a73e8>作者：</font>** Chenhua Fan, Xuanyu Cao, Honghao Wei  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-agent systems arise in many real-world applications, including connected vehicles, robot teams, and wireless networks. Distributed reinforcement learning enables agents in these systems to learn coordinated policies using local observations and communication with their neighbors. In many applications, however, agents must also satisfy safety or resource constraints defined at the system level. Enforcing such constraints is challenging because no agent can evaluate the global cost from its local observations alone. Existing natural policy gradient primal-dual methods provide convergence guarantees for single-agent constrained Markov decision processes, whereas existing decentralized learning methods primarily address unconstrained objectives or agent-specific constraints. In this paper, we develop a distributed natural policy gradient primal-dual method for learning decentralized policies under a global cost constraint. Each agent updates its policy using the conditional advantages of the reward and constraint components affected by its actions and coordinates a Lagrange multiplier with its neighbors, without exchanging policy parameters or using gradient tracking. We further introduce an efficient event-triggered communication mechanism to reduce multiplier broadcasts. Under tabular softmax policies, self-local costs, and strict feasibility of a product policy, we establish $O(M^{-1/5})$ bounds for both the average squared primal Lagrangian stationarity residual and the constraint violation of the output mixture policy. Here, $M$ counts all rollouts under the specified conditional sampling oracle with a fixed batch size, excluding the cost of acquiring conditional initial states. Experiments on a cognitive-radio network illustrate the learning performance and communication savings of the proposed approach.

---


### 450. [ParaOmniAgent: Towards Native Omnimodal Agent with Active Tool Use and Parallel Collaboration](https://arxiv.org/abs/2612.10424)

**<font color=#1a73e8>作者：</font>** Keda Tao, Yuxuan Wang, Zhenghao Xing 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-form video understanding requires localizing and integrating sparse evidence within a constrained context budget, where passive perception offers limited flexibility for acquiring query-relevant observations. Although video agents inspired by "thinking with images" introduce interactive visual tools, many still rely on coarse initial frame scans to localize candidate regions, which has challenged the resolution of the fundamental trade-off between temporal coverage and sampling density. To this end, we introduce ParaOmniAgent, a native omnimodal agent that synergizes active media exploration with parallel sub-agent delegation. ParaOmniAgent actively interrogates audio-visual streams, dynamically modulating sampling density and spatial resolution according to reasoning demands while retaining directly acquired raw media for cross-round reasoning. To alleviate the context memory bottleneck, we design a SubAgent tool that executes delegated subtasks in parallel within isolated contexts, guided by task-specific prompts from the main agent, and returns concise textual findings. To operationalize this framework, we couple mixed agentic supervised fine-tuning with Joint Main--Sub Group Sequence Policy Optimization (JMS-GSPO). By propagating trajectory-level advantages from the main agent, JMS-GSPO jointly optimizes main agent orchestration and sub-agent perception without requiring auxiliary subtask rewards. Extensive experiments demonstrate that ParaOmniAgent achieves state-of-the-art performance, consistently outperforming the agentic and static models. Compared with the end-to-end baseline, ParaOmniAgent delivers average absolute gains of 8.3, 16.2, 5.8, and 12.4 percentage points on the VQA, TG, AVQA, and L-AVQA tasks, respectively, while using fewer total tokens.

---


> [!TIP]
> 当前位于：**401-450**（第 9/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
