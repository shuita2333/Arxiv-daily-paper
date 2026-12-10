# 📦 其他研究 | 2026年12月11日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

---

### 51. [Layer-Wise Analysis of SAM 2.1 Hiera-B+ Visual Encoder Representations for Flow-Based Anomaly Localization](https://arxiv.org/abs/2612.14147)

**<font color=#1a73e8>作者：</font>** Yingyi Chou, Shin-Jye Lee, Michał Woźniak  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate industrial anomaly localization is essential for automated inspection, where defective samples are often rare or unavailable during training. One-class methods address this setting by learning visual patterns from normal samples and assigning anomaly scores to test-time deviations. Many feature-based approaches rely on pretrained encoders, while normalizing flows estimate the likelihoods of their extracted representations. Prior layer-selection studies have mainly considered ImageNet-pretrained CNNs and architectures with predefined intermediate feature sets. Meanwhile, SAM-based anomaly methods have emphasized prompts, masks, or adaptation rather than block-level representation selection for flow-based density modeling. Consequently, layer selection for the segmentation-pretrained SAM 2.1 Hiera-B+ visual encoder remains insufficiently characterized. We present SAM-flow, which keeps the visual encoder frozen and assigns an independently parameterized, position-conditioned normalizing-flow decoder to each selected output. Under an MVTec AD protocol, we compare dense, depth-spaced, stage-end, final-embedding-only, individual-output, and leave-one-output-out configurations in terms of Image AUROC, Pixel AUROC, AUPRO, and decoder parameters. The depth-spaced four-output configuration O4, comprising L1, L6, L12, and L18, emerges as the preferred performance-cost configuration: it attains the highest AUPRO of 93.38% and remains within 0.13 percentage points of All-layer in Image AUROC and 0.11 points in Pixel AUROC while requiring 84% fewer decoder branches and 88.2% fewer trainable decoder parameters. No independently evaluated Hiera block output records a higher value than O4 in any of the three metrics, and omitting any of O4's four outputs lowers AUPRO and Pixel AUROC, supporting their conditional complementarity for localization.

---


### 52. [Recovering Degradations with Generative Models: A Consistency-Aware Distillation Network for Infrared and Visible Image Fusion](https://arxiv.org/abs/2612.14148)

**<font color=#1a73e8>作者：</font>** Hongwei Yu, Daoqing Zha, Jiawei Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Infrared and visible image fusion (IVIF) is capable of providing high-quality fusion results for real-world complex environments. Current approaches further develop dedicated strategies for more challenging degradation scenarios. However, they typically introduce priors of particular degradation to guide restoration, thereby limiting the ability to produce robust fusion results under different degradations. Generative models can alleviate this dependence by learning scene distributions, but unconstrained generation may introduce content inconsistent with source images. To handle these issues, we propose a consistency-aware distillation network with generative models for the degraded IVIF task, termed CADFusion. The central insight of our approach lies in exploiting generative capabilities to learn latent distributions for achieving fusion images. We establish this generation-fusion paradigm by formulating a distillation pipeline. Multimodal generative models provide image-conditioned guidance during distillation, which helps reduce content drift while enriching the details of fused images. Furthermore, the efficient-aggregation block (EAB) can capture salient fusion tokens with low cost. Extensive experiments under various degradations on two datasets demonstrate that our method produces visually appealing fused images and exhibits favorable performance on down-stream tasks.

---


### 53. [RallyTT:A Motion-Capture Dataset with Benchmarks for Multi-Skill Control and Interaction Modeling in Humanoid Table Tennis](https://arxiv.org/abs/2612.14158)

**<font color=#1a73e8>作者：</font>** Qilin Wang, Ziteng Feng, Yuming Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Table tennis is a challenging testbed for embodied intelligence, requiring precise racket control, rapid responses to fast ball dynamics, diverse stroke execution, and opponent-aware decision-making. These capabilities require high-quality motion capture data. However, existing datasets mainly target visual perception or partial-body sensing and lack the high-frequency full-body kinematics needed for physics-based humanoid control.
To address this limitation, we introduce RallyTT, a full-body table-tennis motion capture dataset, containing 1,513 sequences and over 2 million frames collected at 240~Hz from eight skilled players using Xsens IMU suits. Its single-player subset covers 17 fine-grained stroke skills, while its paired-interaction subset captures realistic rallies, including counter-drive, counter-smash and rallies.
We establish two benchmark tasks based on RallyTT. The multi-skill control benchmark trains a skill-conditioned humanoid controller to execute stable ball returns across all 17 skills. For the interaction benchmark, we train a cross-attention CVAE on paired rally motions to predict a player's body motion conditioned on the opponent's motion history.
Experiments show that RallyTT can effectively increase return counts in both single-skill and multi-skill control. For example, Forehand Slice improves by 58% on the single-skill benchmark, while adaptive multi-skill performance improves by 91%. Results on the interaction benchmark further show that paired rally data supports effective opponent-conditioned response prediction. Together, these findings establish RallyTT as a valuable resource for physically grounded sports control and interaction-aware embodied intelligence.

---


### 54. [LePallas: Lean-Assisted Formal Verification of TPU Pallas Kernels](https://arxiv.org/abs/2612.14168)

**<font color=#1a73e8>作者：</font>** Tianle Liu, Zeyu Wang, Sihan Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While custom TPU Pallas kernels are widely deployed to drive the performance of large-scale machine learning workloads, they are vulnerable to subtle defects in block tiling, output-block revisits, asynchronous Direct Memory Access (DMA) synchronization, or discrepancies with JAX references. We present LePallas, a Lean 4 formal verification framework that verifies TPU Pallas kernels against these defects directly on their Mosaic MLIR through two complementary workflows. First, for standalone execution safety, LePallas parses the lowered IR into an AST and proves, against a Lean 4 execution model of TPU grids, VMEM memory, and asynchronous DMA, that the kernel respects tiling and on-chip memory rules and that its DMA transfers are race-free. Second, for functional equivalence against a JAX reference, LePallas encodes the kernel's Mosaic MLIR and the reference program through two independent translators into a common Lean 4 value model, and proves that they agree functionally and numerically. For the execution safety workflow, across 202 open source TPU Pallas kernels supported, the framework certifies the reliability of 138 kernel implementations. Among the 64 kernels without LePallas's certification, 26 are confirmed to have violations. For the JAX equivalence workflow, across 240 open source TPU Pallas kernels supported, the framework certifies the reliability of 155 kernel implementations. Among the 85 kernels without LePallas's certification, 39 are confirmed to have violations.

---


### 55. [NOVA: Neural Observation for Informative-Redundant View Auditing in Learning with Noisy Labels](https://arxiv.org/abs/2612.14176)

**<font color=#1a73e8>作者：</font>** Ruiyi Su, Yuanzhuo Xu, Pengfei Sun 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning with noisy labels (LNL) aims to recover clean-label patterns from corrupted supervision, and it largely relies on the early-learning effect, where deep networks tend to fit clean and simple patterns before gradually memorizing noise. However, existing methods mainly exploit the early-learning effect at the classifier output (e.g., loss/confidence) or the feature representation layer, while overlooking the rest of the network's ability to distinguish clean data from noisy data. Motivated by this limitation, we propose NOVA, a neuron-centric framework that audits the early-learning effect at the neuron/channel granularity. To efficiently extract early-learning information across the entire network, NOVA extends neuron-importance propagation to noisy supervision and derives a conditional upper bound on the approximation error induced by noisy-label importance estimation under fixed layer-wise neuron budgets. Moreover, we introduce a hierarchical monotone dynamic programming strategy to allocate layer-wise selection quotas, enabling robust sample discrimination from informative neurons and redundant neurons. Extensive experiments show that NOVA selects more clean samples and improves accuracy, demonstrating its ability to effectively mine implicit early-learning effects in deep networks.

---


### 56. [CompVecFont: Component-aware Autoregressive Generation for Vector Fonts](https://arxiv.org/abs/2612.14178)

**<font color=#1a73e8>作者：</font>** Hao Yuan, Cheng Xu, Xing Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The automatic generation of high-quality vector fonts remains challenging, particularly for Chinese, which contains a large number of structurally complex glyphs. Existing font generation methods mainly fall into two categories: 1) methods that synthesize raster glyph images, and 2) methods that directly generate vector outlines. The former can produce visually pleasing results but cannot provide editable vector glyphs, while the latter often fails to construct complete and correct shapes for complex Chinese characters. One possible reason is that conventional SVG representations describe a glyph as a set of contours without considering the recurring component structures of Chinese characters. In this paper, we propose CompVecFont, a component-aware raster-vector autoregressive framework for high-quality Chinese vector font generation. More specifically, we introduce Component-SVG, a vector representation that organizes a glyph into semantic component instances and their corresponding contours. We also develop an automatic pipeline to convert whole-glyph SVGs into Component-SVGs and construct a large-scale component-structured vector font dataset. Based on this representation, our framework jointly models component image tokens and Component-SVG tokens. The image tokens provide dense visual information for learning glyph appearance from content and style conditions, while the Component-SVG tokens preserve component structures, contour geometry, and editability. Both qualitative and quantitative experiments have been conducted to demonstrate that our method achieves competitive results compared with existing raster and vector font generation methods. Furthermore, it can directly generate complete and editable Component-SVG glyphs, providing a practical solution for large-scale Chinese vector font generation.

---


### 57. [Out of Nowhere: Geometry-Grounded, Training-Free Insertion of Vulnerable Road Users for Stress-Testing Driving Models](https://arxiv.org/abs/2612.14180)

**<font color=#1a73e8>作者：</font>** Nima Sedaghat  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The events that decide the safety of a driving model (a child darting out from behind a parked car) are almost absent from recorded fleet data and dangerous to stage. We present a pipeline that inserts such events into real monocular driving video and uses them to stress-test open driving models. Current video editors are not made for this: text-driven editors cannot be told where the child should go, and most insertion models that follow a box or a trajectory must be trained for the task and can still leave the box empty. Our pipeline needs no training. A scenario is written like a test protocol and a planner turns it into a path in the scene and a box in every frame, so each inserted child comes with planned ground truth: 2D boxes and 3D ground-plane positions, occlusion masks, the reveal frame and the time to collision. The renderer is a training-free wrapper around a pretrained video diffusion model: it changes only the sampling loop, not the model. An SDEdit-style masked-blend pass turns a person-shaped hint in the box into a child that fits the scene, and keeps the source unchanged outside the edited region; without the hint, the same pass leaves the box empty. Pinning the real car's latent makes the child emerge from behind the car, not painted over it. We build OoN-Bench, a corner-case benchmark inspired by Euro NCAP child tests, in which every threat clip has a matched clip without the child, so that, together with perception controls, scenario failures can be told apart from synthesis artifacts. We test four open driving models, with a 2D detector as a perception reference, and measure whether they perceive the child and whether their plans change because of it. On windows with the child verified visible, 1 s after it appears, the models perceive it in only 35-71% of cases, against 84% for the detector; the plans cross the child's path as often with the child as without it.

---


### 58. [Skill Discovery as a New Mode of Transcendence in AI models](https://arxiv.org/abs/2612.14182)

**<font color=#1a73e8>作者：</font>** Nazim Abdeerhmane Aouni  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Understanding when artificial intelligence systems use skills beyond those demonstrated by their training sources is an important research question. Prior work on transcendence has studied gains from denoising, selection, generalization, and composition, while leaving skill discovery as an open question. We formalize skill discovery relative to a closure of expert behaviors and introduce a controllable framework based on sorting trajectories, where expert algorithms and their compositions can be checked explicitly. Using this framework, we examine circumstances under which a model uses a genuinely new skill through imitation alone, temperature sampling, and external reward feedback at test time. Discovery occurs occasionally, including under imitation and sampling on short arrays. With test-time reward feedback, the model sometimes selects a valid novel solution that outperforms those in the experts' closure.

---


### 59. [EvoMAN: An Evolution-Driven Memory-Augmented Network for Infrared and Visible Video Fusion](https://arxiv.org/abs/2612.14183)

**<font color=#1a73e8>作者：</font>** Enlong Wang, Jiawei Li, Yunpeng Hua 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Infrared and visible video fusion is a crucial technique for perceptual systems in dynamic scenes, aiming to generate video streams by integrating thermal cues with fine details. Existing methods commonly conduct temporal modeling within short windows, thereby providing only a narrow view of scene evolution. Consequently, the fused results fail to leverage long-range motion context. This limitation may lead to temporal inconsistency when moving objects undergo transient occlusion or interference. To resolve this limitation, we propose an evolution-driven memory-augmented network, termed EvoMAN. Our key insight is to formulate temporal cues as a reusable evolution prior and propagate historical prior knowledge beyond adjacent frames. Specifically, we first extract modality-specific temporal cues from infrared and visible sequences and integrate them into a joint evolution prior that characterizes scene dynamics. Then, a memory bank stores and retrieves informative prior items, enabling the network to access non-adjacent motion context. Finally, the retrieved information is incorporated into spatial-temporal aggregation to modulate current spatial features, emphasizing dynamic targets while maintaining a stable background. Extensive experiments on multiple benchmarks demonstrate that EvoMAN produces fused videos with superior spatial quality and temporal coherence compared with state-of-the-art methods.

---


### 60. [PUG: Prior-Guided Anisotropy for Expressive 3D Gaussian Human Avatars](https://arxiv.org/abs/2612.14184)

**<font color=#1a73e8>作者：</font>** Zhaoxin Shi, Shutong Zhou, Zhongyi Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Creating photorealistic and animatable human avatars with 3D Gaussian Splatting remains challenging under large articulated motion, where photometric optimization can trade off Gaussian center offsets against anisotropic rendered footprints and produce pose-specific geometry. We find that the deformation field used for animation already encodes local geometric cues about how Gaussian support should rotate, contract, and remain oriented. Based on this observation, we present PUG, a prior-guided framework that converts this LBS geometry into detached guidance for pose-dependent anisotropy while retaining residual prediction for non-kinematic effects. For expressive full-body avatars, PUG further combines local pose and global expression conditioning with higher-resolution deformation fields in articulation-dense hands and face regions. Experiments on three multi-view capture datasets show that PUG improves fidelity and perceptual quality over representative baselines. Driven-pose diagnostics show reduced non-geometric anisotropy, while monocular-video-driven and cross-pose animation demonstrate generalization to unseen poses. Our code is available at this https URL.

---


### 61. [How Missing Labels Change Focal-Loss Comparisons in Pedestrian Attribute Recognition](https://arxiv.org/abs/2612.14191)

**<font color=#1a73e8>作者：</font>** Houssam El Mir  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Purpose. To determine whether treating unannotated attributes as negatives changes the comparison between binary cross-entropy and focal loss in pedestrian attribute recognition.
Methods. We combined PETA and PA-100K into a dataset with 20 target attributes. PA-100K had no mapped annotation for 14 of them. We rescored 12 ResNet-18 checkpoints, trained and selected with unannotated entries encoded as negatives, without changing the models or checkpoint selection. We compared scoring policies at a fixed threshold of 0.5 and separately evaluated per-attribute thresholds fitted on validation labels eligible under each policy.
Results. At threshold 0.5, excluding unannotated entries increased mean macro-F1 by 1.31 to 4.00 percentage points across the four loss settings and shifted the highest-scoring focal-loss setting from alpha = 0.50 to alpha = 0.75. With thresholds fitted on observed validation labels, alpha = 0.50 instead achieved the highest mean (62.42 percent versus 61.68 percent for binary cross-entropy). None of the attributes met the original 5 percent rarity cutoff when prevalence was calculated using observed training labels.
Conclusion. Label coverage and decision thresholds can change the ranking of the same trained models. These results quantify the effect of the evaluation protocol, not the effect of excluding unannotated entries during training.

---


### 62. [HeteroMix: Dominance-Aware Time-Frequency Fusion for Heterogeneous Multivariate Time Series Forecasting](https://arxiv.org/abs/2612.14203)

**<font color=#1a73e8>作者：</font>** Furong Peng, Zhaotong Meng, Enshuang Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In multivariate forecasting, channels may follow different patterns, and the balance between trend and periodic behavior may change over time within a channel. HeteroMix addresses this variation through parallel temporal and spectral forecasts without imposing a fixed additive decomposition. Both branches process channels independently with shared parameters. A gate derived from autocorrelation, spectral peak concentration, and entropy assigns a mixing weight to each channel and input window. A structural consistency loss penalizes errors in cross-period changes and forecast-horizon shape. We evaluate the model on seven long-horizon datasets, four traffic datasets, and controlled synthetic series. HeteroMix has the lowest reported average mean squared error (MSE) and mean absolute error (MAE) on four of the seven long-horizon datasets. At prediction horizon 96, it also has the lowest reported MSE and MAE on all four traffic datasets, although rankings vary at shorter horizons. In the locked synthetic experiment, the temporal branch has lower test MSE than the spectral branch in trend-dominant, periodic-dominant, and mixed windows. Adaptive fusion does not outperform the best validation-fitted fixed weight.

---


### 63. [Autonomous Driving as Physical AI Coach for High-Performance Driving](https://arxiv.org/abs/2612.14212)

**<font color=#1a73e8>作者：</font>** Makoto Suminaka, Hiroshi Yasuda, Jonathan Y. Goh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Acquiring high-performance driving skills at the limits of vehicle dynamics is difficult, as it requires precise coordination of control inputs and bodily perception of acceleration and load transfer, which is unavailable outside the actual environment. This study investigates whether autonomous driving (AD) systems can serve as embodied teaching agents by providing physically experienced demonstrations. We compare AD ride-along with video-based observation in a between-subject study (N = 8). Despite the small sample size, results from this pilot study show consistent trends that motivate a larger confirmation study: AD ride-along led to greater performance improvement, better short-term retention, and stronger transfer to a reversed track, along with increased utilization of speed and lateral acceleration. These findings suggest that embodied exposure enabled recalibration of perceived control limits, supporting the development of generalizable skills rather than memorization of the trajectory and control. This highlights the potential of AD systems as an expert demonstration for driving skill acquisition. These results are exploratory and should be interpreted as hypothesis-generating rather than confirmatory.

---


### 64. [3D Convolutional Neural Network Fusion Model for Lung Nodule Detection](https://arxiv.org/abs/2612.14216)

**<font color=#1a73e8>作者：</font>** Yejin Chen, Wenxiu Shi, Peng Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Lung Cancer is one of the most common types of cancer worldwide. It is also one of the deadliest types of cancer. However, research indicates that early detection of lung cancer significantly improves chances of survival. Using computed tomography(CT) scans of the human lungs, radiologists can detect dangerous nodules in early stages. In this work, we proposed a novel lung nodule detection fusion model based on 3D convolutional neural network. We first extract lung area in lung CT scans and then use four state-of-art object detectors including Retina, Retina U-net, Mask R-CNN, Faster R-CNN+ to detect the location of potential lung nodules. After the predictions of the four models, we fusing the results using proposed Group Prediction-box Suppression(GPS), which is proved to be better performance than Non-Maximum Suppression(NMS) in multiple models result fusion for 3D CNN based objective detectors. The proposed model fusion architecture was validated on the public dataset from Luna16 lung nodule detection challenge, the performance exceeds the best result in published ranking board with a FROC score 0.9513. Furthermore, Batch Normalization [4] and weight initialization of convolution kernel by Xavier uniform [3] are used to obtain a good result.

---


### 65. [A Multifaceted Evaluation Protocol for Training-Free Open-Vocabulary Segmentation](https://arxiv.org/abs/2612.14218)

**<font color=#1a73e8>作者：</font>** Tianyi Chen, Leqian Cheng, Jingwen Qian 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training-free open-vocabulary segmentation aims to localize image regions according to category names at inference time without fine-tuning pre-trained neural networks. Existing benchmarks typically summarize performance using mean intersection-over-union (mIoU) over compact vocabularies, leaving performance under vocabulary ambiguity and cross-target variation insufficiently characterized. They also offer little qualitative analysis of potential failure cases. To address these limitations, we propose a benchmark for training-free open-vocabulary segmentation that jointly evaluates the effectiveness, robustness, cross-dataset performance under documented native configurations, and efficiency. CorrCLIP achieves the highest mean mIoU among the evaluated training-free methods on the four compact targets. FreeDA scores above the other three methods that refine dense maps with vision foundation models. Training-free approaches are generally sensitive to vocabulary ambiguity, and their averaged accuracy can hide large drops on individual evaluation targets. We also analyze efficiency and characterize distinct failure modes with qualitative examples. The benchmark and source code are available at this https URL

---


### 66. [TMerge: Serializable Execution for Concurrent AI Agents at Parallel Speed](https://arxiv.org/abs/2612.14219)

**<font color=#1a73e8>作者：</font>** Yiying Zhang, Yutong Huang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This year has seen a huge surge in general-purpose AI agents and harnesses that help humans accomplish various computer-related tasks. As AI agents become more capable, there is an increasing need to run multiple agent tasks or sub-agents concurrently and for humans and agents to work in the same computer workspace. Concurrent execution in the same envi- ronment creates consistency and contention issues. A cleaner way is to run each agent task, and each human, in an isolated virtualized environment forked from a unified base workspace. A key challenge in this forking method is merging the work done in separate virtualized workspaces.
We present TMerge, a system for efficient and correct execution of concurrent multi-agent and human-agent collaboration. The key idea is to merge an agent's work by re-executing its cheap tool calls on the latest committed workspace while reusing its expensive model calls: TMerge's validated replay reuses each recorded model reply whose rebuilt input is unchanged and calls the model again only where the input changed. Evaluation results on 40 task groups from OSWorld, WorkBench, AppWorld, TerminalBench, and WebArena show that TMerge outperforms serial execution by 32% on average and existing solutions by up to 61%, while producing results as correct as serial execution.

---


### 67. [TIPBO: TabPFN-Informed Priors for High-Dimensional Bayesian Optimization](https://arxiv.org/abs/2612.14220)

**<font color=#1a73e8>作者：</font>** Ruinan Wang, Ian Nabney, Mohammad Golbabaee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Bayesian optimization has long struggled with the curse of dimensionality: in high-dimensional spaces, limited evaluations weakly constrain surrogate models and make performance depend heavily on structural assumptions. Recent high-dimensional BO (HDBO) methods introduce such structure through embeddings, subspaces, learned surrogates, and other restrictions, often reporting gains over standard Gaussian-process BO (GPBO). We show that these comparisons can be confounded by benchmark geometry: many analytic benchmarks commonly used in HDBO place the optimum at the origin or have optima with identical coordinate values, favoring optimizers whose candidate-generation geometry aligns with these structures. We therefore re-evaluate representative HDBO methods under a meta-tuned, 10-seed protocol on 50 shifted-weighted analytic tasks and 20 real-world high-dimensional tasks. This reassessment shows that standard GPBO can remain highly competitive: BO with dimension-scaled priors (BO-DSP), which simply scales its automatic relevance determination (ARD) lengthscale prior with ambient dimension, often matches or outperforms specialized HDBO methods. Motivated by these findings, we propose TabPFN-Informed Priors for Bayesian Optimization (TIPBO), which uses a Tabular Prior-Data Fitted Network (TabPFN) to strengthen rather than replace the GP surrogate. TIPBO converts TabPFN predictive means and input gradients into a prior-mean signal and an ARD lengthscale prior for a residual GP, preserving GP posterior uncertainty for acquisition. Against six representative baseline methods, TIPBO achieves a mean rank of 1.49 in regret-AUC across 70 benchmark tasks and ranks in the top two on 65 of 70 tasks.

---


### 68. [QUASAR: Query-Adaptive Sparse Attention with Recovery for Video Generation](https://arxiv.org/abs/2612.14231)

**<font color=#1a73e8>作者：</font>** Jingru Li, Gaojun Li, Zhi Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long spatiotemporal attention in video Diffusion Transformers becomes an inference bottleneck as sequences grow. Existing sparse attention methods can be tightly coupled to sparse-operator implementations, while accuracy compensation may be insufficient or overly complex, limiting the speed-accuracy trade-off of sparse attention. We propose QUASAR, which uses a block-relevance score to select KV blocks for exact computation and restores the contributions of the remaining blocks. Selection has two variants: Full-Domain scores all legal KV blocks, while Candidate-Constrained applies the same score within a candidate set provided by an external sparse-attention method. Recovery estimates the contributions of unselected blocks within the selection domain by default from block summaries of their key/value statistics and combines them with exact attention under the same normalization, with Recovery states at different query granularities. We prove a candidate coverage theorem, an exact selected-set change bound, and a hierarchical recovery bound that separates value dispersion, mass mismatch, and branch normalization. In Wan2.1, QUASAR with per-query Recovery at 85% sparsity achieves VBench AVG5 of 0.8301 (Dense: 0.8347) with 1.54x end-to-end speedup. At 720p, QUASAR reaches up to 2.41x end-to-end speedup with more than 93% sparsity while retaining AVG5 0.8215, within 0.0053 of dense attention. Results across sparse-attention backends, video models, KV-block geometries, and hardware demonstrate portability of QUASAR.

---


### 69. [DiGAConv: Diffusion-driven Guidance-modulated Adaptive Convolution for Pansharpening](https://arxiv.org/abs/2612.14232)

**<font color=#1a73e8>作者：</font>** Chenghao Yue, Ran Ran, Yu Zhong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Standard convolutional kernels in pansharpening often face challenges due to spatial invariance, resulting in limited adaptability and efficiency in feature extraction. To tackle these issues, we introduce an innovative approach called Diffusion-driven Guidance-modulated Adaptive Convolution (DiGAConv), which utilizes structural guidance to modulate convolutional kernels. In our method, guidance is extracted from ground truth (GT) images during the training phase, while during inference, a diffusion model generates similar guidance conditioned solely on the available inputs. Our approach is supported by Singular Value Decomposition (SVD) analysis, demonstrating that such guidance can elevate kernel rank when appropriate, addressing insufficient feature extraction in heterogeneous fusion tasks. We have designed a comprehensive three-stage training strategy to ensure robust guidance generation and present DGNet, a highly efficient network constructed using DiGAConv. Extensive experimental evaluations on WorldView-3, GaoFen-2, and QuickBird datasets reveal consistently competitive performance in both reduced and full-resolution scenarios. Additionally, the extension of our method to the hyperspectral image super-resolution on CAVE and HARVARD datasets further confirms the generalization capabilities of our approach. To the best of our knowledge, this represents the first work to incorporate GT-derived guidance into adaptive convolutions specifically for pansharpening. Code will be available at this https URL.

---


### 70. [How Many Failures Make a Problem Hard? Sampling-Aware Filter-by-Failure Benchmark Construction](https://arxiv.org/abs/2612.14233)

**<font color=#1a73e8>作者：</font>** Abhishek Anand  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A common way to build a hard benchmark is to keep only problems a reference model fails. When the model samples its answers, one failure is weak evidence: on four open-weight models and up to 2,400 integer-key math problems, at 4k-8k token budgets where most failures are truncations, the reference model's accuracy on the kept set with fresh attempts, which we call the residual accuracy, is still 15-24% on mixed pools (34% for one model on MATH-500 alone), and four failed attempts leave 4-5% (10%). Filtering below the evaluation token budget raises it: after one failed attempt at 4k tokens, the two thinking models score 41-45% at 8k. After $n$ failed attempts the residual accuracy is the discrete hazard of the pass@$k$ curve, so it can be estimated by a ratio of unbiased pass@$k$ estimates or a zero-inflated Beta-binomial (ZIBB) fit; on fresh attempts from a new seed (three models) the formula-free estimates are within 0.006 of the measured values, though lower at most $n$ for two of them. With matched settings, four to five failed attempts reach 5% on our mixed pools at the main token budgets as point estimates (four to eight if the upper end of a nominal 95% interval must be at most 5%); at 32k tokens (16k for one; two seeds each) the point estimates are six to seven, a rule rise clear for one of three models. The rules cover only the reference model and the pools they were estimated on. The effect persists with thinking disabled and for a 32B model (both at 4k), at temperature 1.0 and at 16k-32k tokens, where it is clearly larger after one failure for two of three models. Smaller targets depend on problems with small but nonzero solve rates, which 8-16 attempts cannot resolve; with 128 attempts on the rarely solved problems, partly model-based hybrid estimates of the 1% rule have nominal 95% intervals (coverage unchecked) that include the ZIBB's extrapolation.

---


### 71. [CEPlace: Nonsmooth Global Placement via Collapse-Expand Alternation](https://arxiv.org/abs/2612.14236)

**<font color=#1a73e8>作者：</font>** Shuai Wang, Kaitong Jiang, Shilian Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mainstream global placement (GP) methods optimize smooth surrogates of wirelength and density, whereas placement quality is evaluated by the nonsmooth exact half-perimeter wirelength (HPWL) and linear total grid overflow. Optimizing these metrics directly faces three difficulties. First, local updates rarely correct large-scale misplacement. Second, the metrics give too few update directions: the HPWL subgradient acts only on the extreme pins of a net, and the overflow derivative is zero inside connected overloaded regions. Third, during joint optimization, the overflow penalty suppresses multi-step wirelength-driven rearrangement. We propose CEPlace, a nonsmooth GP framework. First, a learned macro-aware model predicts cluster positions to construct the starting placement and correct large-scale misplacement. Then, CEPlace alternates two steps to supply the missing update directions and shield wirelength-driven rearrangement from the overflow penalty: a Collapse step removes the density term and rearranges cells along the HPWL subgradient within shrinking anchor boxes; an Expand step jointly optimizes wirelength and overflow, moving groups of cells with two-level cluster shifts and spreading cells inside overloaded regions with minimum-cost flow displacements. Final refinement optimizes on the evaluation grid. On 24 designs from ISPD2005, ISPD2011, and DAC2012, with one parameter set and an overflow bound of 0.1, CEPlace reduces the HPWL at the end of GP by an average of 1.53%, 2.10%, and 2.53% across designs in the three suites, respectively, relative to DREAMPlace 4.1 and achieves the lowest HPWL among the five evaluated methods on 15 designs. Notably, on the four designs with over $10^6$ movable cells, the reduction averages 3.75%.

---


### 72. [ATLAS: Agentic Template-Centric Log Search for Interactive Root Cause Analysis](https://arxiv.org/abs/2612.14245)

**<font color=#1a73e8>作者：</font>** Sayantan Pal, Arpit Mittal, Hezhi Xie 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> System logs provide critical observability into modern software environments, yet extracting actionable insights is increasingly impeded by the rigidity of standard retrieval methods. Engineers are currently forced to rely on keyword-driven searches that lack semantic flexibility, making debugging workflows vulnerable to log evolution and ineffective when diagnosing unprecedented failure modes. We present ATLAS, an agentic, template-centric log search framework that treats log templates rather than raw log lines as the fundamental retrieval unit. ATLAS combines compact embedding models with hybrid retrieval strategies like query reformulation, lexical reranking, and introduces LogEmbed, a log-specific contrastive encoder, to bridge the semantic gap between natural language queries and structured log templates. We introduce TEMPLAR, a public benchmark for template-level log retrieval. ATLAS delivers significant gains over strong baselines, with Natural Language queries improving from negligible to MRR=0.38. In industrial deployment, ATLAS reduces investigation cycles from weeks to days while achieving 98% log compression with full semantic searchability.

---


### 73. [Evolving Gaussian Subspace: Physics-Based Deformation Reconstruction with Adaptive Skinning Weights](https://arxiv.org/abs/2612.14247)

**<font color=#1a73e8>作者：</font>** Yuhan Wu, Ruihan Gao, Yiyi Cai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Inferring material parameters of deformable objects from real-world interactions requires repeated equilibrium solves and sensitivity analyses, which are expensive in full-order finite element models. We introduce Evolving Gaussian Subspace, an inverse simulation framework that adapts a low-dimensional deformation subspace to each observed frame. Within this subspace, Gaussian skinning weights blend local affine transformations to produce a smooth deformation field. By jointly optimizing the Gaussian kernels and affine transformations under the prescribed boundary condition, we adapt the skinning weights to capture localized deformations caused by probe indentation. We then hold each frame's adapted subspace fixed and estimate a shared, spatially varying material field from the observed responses. We evaluate our method on the public PokeFlex dataset and introduce PokeRTrace, a benchmark pairing visual observations with force measurements. The estimated material field predicts responses to unseen interactions and transfers directly to a full-order finite element model without refitting. Material identification with our method is approximately 30x faster than with the full-order finite element method.

---


### 74. [SCALE: Size-Conditioned Approximation of Data Shapley via Local Expansions](https://arxiv.org/abs/2612.14248)

**<font color=#1a73e8>作者：</font>** Xiaokai Mao, Jinfei Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data Shapley offers a principled framework for data valuation, but direct computation is prohibitive because it requires retraining models on an exponential number of subsets. Existing methods based on coalition sampling or influence approximations often remain computationally expensive or yield inaccurate estimates. In this paper, we propose \textsc{SCALE} (\textbf{S}ize-\textbf{C}onditioned \textbf{A}pproximation of Data Shapley via \textbf{L}ocal \textbf{E}xpansions), which constructs shared reference models at different coalition sizes in a continuous training-weight space and applies first- and second-order local expansions to approximate coalition utilities or marginal contributions. By exploiting the polynomial structure of these approximations and known within-size inclusion probabilities, \textsc{SCALE} obtains analytical Data Shapley estimates without coalition sampling or per-coalition retraining. Across seven classification benchmarks, \textsc{SCALE} reduces RMSE by $2.3\times$--$323\times$ over influence baselines, reaches the reported accuracy targets in less time than the matched sampling baselines, and outperforms both families in label detection and data removal on a noisy CIFAR-10 MLP.

---


### 75. [X-PEC: eXplainable & eXecutable Pairwise Embedding Comparison](https://arxiv.org/abs/2612.14257)

**<font color=#1a73e8>作者：</font>** Mohammad Reza Ghasemi Madani, Rina Carines Cabral, Joonho Paik 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Assessing whether two representation spaces are structurally consistent is critical for multilingual retrieval, clustering, and data auditing. Conventional measures such as cosine similarity, CCA, and CKA summarize pairwise correspondence or global dependence but do not test whether two spaces preserve local neighborhood topology, allowing localized or distributed misalignment to hide behind strong aggregate scores. We introduce X-PEC (eXplainable and eXecutable Pairwise Embedding Comparison), a graph-spectral framework that unifies mismatch detection, localization, and alignment. X-PEC constructs q-nearest neighbor graphs over paired instances and compares their normalized Laplacians, aggregating multiple spectral directions via a Ky-Fan discrepancy to capture structural disagreement dispersed across semantic regions. Further, the leading eigendirections of the Laplacian difference yield spectral attribution scores that localize corrupted instances and improve detection under distributed mismatch. Finally, we show that under matched training budgets, augmenting standard alignment objectives with X-PEC reduces cross-lingual discrepancy and improves neighborhood-level retrieval.

---


### 76. [Beyond Shared Metrics: Learning Target-Aware Metrics for Protein-Ligand Affinity Ranking](https://arxiv.org/abs/2612.14272)

**<font color=#1a73e8>作者：</font>** Kelin Wu, Xin Hong, Jingbo Hu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Protein--ligand affinity ranking is a fundamental task in drug discovery, where candidate molecules are prioritized according to their relative binding affinity for a given target. Recent protein--ligand retrieval models have substantially improved representation learning, yet they all rely on a shared scoring metric across protein targets. This assumption overlooks the heterogeneous criteria by which different targets distinguish ligand variations. We show theoretically that, as target-specific ranking preferences become increasingly heterogeneous, no single shared metric can simultaneously satisfy all protein targets. Motivated by this insight, we propose DrugLens, a target-aware scoring framework that preserves a shared Lorentz representation space while learning lightweight target-aware metrics through target-conditioned adaptation. Extensive experiments demonstrate that DrugLens establishes state-of-the-art performance on affinity-ranking benchmarks, improves activity-cliff prediction, and efficiently adapts to previously unseen protein targets using only five labeled ligands, highlighting the practical value of target-aware metrics for drug discovery.

---


### 77. [R2V-LiDARGen: Cross-Embodiment LiDAR Generation from Roadside Infrastructure to Vehicles](https://arxiv.org/abs/2612.14275)

**<font color=#1a73e8>作者：</font>** Runyi Huang, Yuheng Shi, Yichen Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large-scale and diverse LiDAR data are crucial for autonomous driving, but collecting vehicle-side LiDAR at scale requires repeated deployment of instrumented vehicles, resulting in substantial acquisition costs. Roadside sensors provide elevated, broad-coverage observations that can be reused to synthesize LiDAR from multiple target-vehicle viewpoints. Existing geometry-based roadside-to-vehicle (R2V) methods, however, are limited to transforming observed measurements and cannot reliably recover weakly observed structures or reproduce the sampling characteristics of real vehicle-mounted LiDAR. To address these limitations, we propose R2V-LiDARGen, a generative framework that converts synchronized roadside observations into vehicle-side LiDAR. R2V-LiDARGen combines geometry-aware pseudo-image projection with pseudo-to-camera latent adaptation and leverages a vehicle-domain generative prior to preserve scene correspondence while modeling target-sensor characteristics. To the best of our knowledge, R2V-LiDARGen is the first generative framework specifically designed for roadside-to-vehicle LiDAR generation. Experiments on the R2V-Dataset show that R2V-LiDARGen achieves state-of-the-art performance among the evaluated roadside-to-vehicle LiDAR generation methods, with an overall Chamfer Distance (CD) of 1.7035, reducing CD by 2.56% relative to geometry-based RS2AD-LiDAR and 30.34% relative to an adapted RangeLDM, demonstrating the effectiveness of the proposed method.

---


### 78. [Larynx segmentation in mid-sagittal speech production real-time MRI](https://arxiv.org/abs/2612.14291)

**<font color=#1a73e8>作者：</font>** Yubin Zhang, Xuan Shi, Kevin Huang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The spatiotemporal dynamics and coordination of laryngeal movements remain incompletely characterized. This study introduces a larynx segmentation and analysis pipeline for mid-sagittal speech production real-time MRI using Mask2Former, combining supervised learning with semi-supervised refinement. Our results suggest sufficient segmentation performance with 33-79 annotations per participant (25-60% of 794 training samples / 6 participants) using a 5% marginal gain threshold. Additional annotations beyond this yield diminishing returns. Semi-supervised learning achieves modest improvements but sometimes degrades performance and cannot reach the fully supervised upper bound. Results from a sample phonetic study on Mandarin tones demonstrate the capability of mid-sagittal speech production real-time MRI to capture spatiotemporal laryngeal dynamics, including both intrinsic and extrinsic pitch control and laryngeal constriction mechanisms. The proposed pipeline opens new avenues for studying laryngeal behaviors in linguistic contrasts such as voicing, tone, and phonation types using real-time MRI. Code repository: this https URL.

---


### 79. [Geometric quality assessment of 3D-printed concrete using structure from motion point clouds](https://arxiv.org/abs/2612.14292)

**<font color=#1a73e8>作者：</font>** Honghui Du, Binyao Guo, Yushu Pan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Assessing the geometric quality of 3D-printed concrete calls for a clear procedure to determine how well a printed component matches its intended design and where closer inspection is needed. A component can appear close to the design overall while containing regions with substantial deviations, so an average score alone gives an incomplete assessment. We present a point-cloud workflow that connects overall shape assessment with the location and extent of local deviations, providing guidance for geometric quality inspection of 3D-printed concrete. The workflow compares aligned point clouds reconstructed through structure from motion and multi-view stereo with a common CAD reference. It combines surface distances, differences in surface-normal orientation, and spatial maps to describe how much the printed shape differs from the design and where those differences occur. A case study of nine specimens shows that a smaller average distance does not necessarily indicate closer agreement throughout the component. Distance distributions identify specimens with larger local deviations, while the maps locate the affected regions. Reading these outputs together distinguishes broadly distributed shape differences from deviations concentrated in part of a specimen. The workflow supports comparison between printed components and helps direct further inspection toward regions that an overall score alone can obscure.

---


### 80. [Learning to find printed layers in concrete point clouds](https://arxiv.org/abs/2612.14293)

**<font color=#1a73e8>作者：</font>** Honghui Du, Binyao Guo, Yushu Pan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Wider adoption of 3D concrete printing in construction calls for systematic quality assessment throughout layer-by-layer fabrication. Measurements of individual layers are needed to assess geometric consistency and track changes during printing, making boundary identification a basic requirement for automated inspection. We learn horizontal boundaries from existing manual height records and shape profiles of aligned structure-from-motion point clouds. The archive contains 96 scans from 26 specimens, with 141 internal boundaries in 70 multi-layer scans. Given a known layer count, Extra-Trees reduces boundary MAE by 31.8% against mean training positions (0.689 to 0.470 original coordinate units), improving on 23 of 26 held-out specimens. Dice agreement is 95.42% versus 93.47%, evaluated within manual outer limits. Model rankings change with unseen shapes and higher layer counts; smaller boundary errors do not always improve thickness measurements. The method supports repeated layer measurement, but physical scale and curved-seam accuracy remain unverified.

---


### 81. [SpireNet: Search-Free Reinforcement Learning across Six Characters in Slay the Spire 2](https://arxiv.org/abs/2612.14299)

**<font color=#1a73e8>作者：</font>** Haobo Huang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A deck-building agent selects cards long before it knows which enemies and rewards it will encounter. We describe SpireNet, a family of six character-specific policies trained by asynchronous reinforcement learning and deployed greedily in the original game engine. On build 0.114.0, six public checkpoints won 5,510 of 6,000 ordinary solo Ascension-10 games on standard development panels. Each character played 1,000 runs. Because several characters share seeds, the panels contain 2,400 distinct seed strings. A bootstrap preserving that overlap gives a 95% interval of 91.07-92.58% around the 91.83% equal-character win rate. The endpoints also reveal a gap between practicing and acquiring a strategy. A Silent specialist gained 6.8 percentage points (pp) when given a Shiv deck in combat and 0.9 pp over its parent from natural starts. With the released Silent weights frozen, moderate external steering raised the share of end decks meeting a Shiv criterion from 0.65% to 33.25%. The paired win-rate change was +0.60 pp, with a 95% interval spanning zero. For Defect, small-model continuation won more games at a fixed compute deadline. In a separate equal-update comparison, direct expansion outperformed a distilled initialization. We document the policies' ancestry, trace one recorded decision from an offered card to its later use, and provide programmatic checks of the checkpoints, outcomes, and paired comparisons.

---


### 82. [STRATA: Certified Per-Subpopulation Privacy Bounds for Long-Tail Vision under Differential Privacy](https://arxiv.org/abs/2612.14300)

**<font color=#1a73e8>作者：</font>** Sabari Shanmugam, Nick Barnes, Jing Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Vision models trained on sensitive, long-tailed data are protected by differential privacy, which reports a single privacy level for the whole dataset. Whether that protection reaches the rare classes as tightly as the common ones is not checked, although those classes are often the ones that matter most. We introduce STRATA, a stratified one-run audit that certifies a privacy lower bound for each subpopulation, and a detection-power theory that states when that certificate is informative. The fewer examples a group has, the less power the audit has, so a weak result on the rare tail can reflect the audit's limited power rather than the tail's safety. The certificate is a per-decile privacy bound, valid across all deciles at once under arbitrary dependence. STRATA pairs it with a cheap, reference-free proxy that shows the direction of leakage. The tail memorises more than the head, a 2.4x gap on CIFAR-100-LT that holds across four DP optimizers and exceeds the certified privacy disparity. The certified bound shows how much, wherever the audit has the power to measure it. On the small tail it starts low and rises toward the proxy's ordering as more shadow models are added, on CIFAR-100-LT and Tiny-ImageNet-LT, with ImageNet-100-LT as a larger-scale feasibility check. STRATA thereby finds, at a given shadow budget, the privacy level below which the audit can no longer certify the rarest classes, the ones that most need protection.

---


### 83. [Collision Avoidance Driving Behavior Reference Models (CA-DBRMs): An emerging safety tool for ADS researchers, developers and regulators](https://arxiv.org/abs/2612.14304)

**<font color=#1a73e8>作者：</font>** Johan Engström, Gustav Markkula, Amitai Bin-Nun 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This chapter summarizes the findings from a breakout session at the 2026 Automated Transportation Symposium (ATS 2026) on collision avoidance driver behavior reference models (CA-DBRMs). CA-DBRMs can be seen as a way to operationalize the notion of the level of safety of a competent and careful human driver, as used in the UNECE ADS Global Technical Regulation for ADS, and there is recent convergence around the idea of using CA-DBRMs to define preventable boundaries in scenario-based collision avoidance testing. The DBRM research field is relatively new, has grown rapidly, and there is still significant diversity in the approaches adopted for model development and validation. While CA-DBRMs hold great promise as a tool for ADS safety evaluation, focused research efforts as well as consensus-building initiatives like the 2026 ATS CA-DBRM breakout session are needed to bring the field to a more mature state.

---


### 84. [Price, Don't Erase: An Amplitude Budget That Generalizes Per-Token Normalization](https://arxiv.org/abs/2612.14305)

**<font color=#1a73e8>作者：</font>** Meiying Xue, Bing Zhou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Standard transformers normalize each token independently at the block input, discarding amplitude information by projecting tokens onto a fixed-radius hypersphere. We demonstrate that this de facto industry standard is a degenerate, silently expensive corner of a broader design space. Erasing amplitude at the read leaves it unpriced by the training loss, so the optimizer parks an unbounded activation outlier at a structural fixed point of causal attention. Our survey of public checkpoints up to 32B parameters finds these outliers in every model that leaves the residual write unnormalized, while every model that constrains it stays below that range. They are precisely what causes naive low-bit quantization to collapse. Crucially, we show the pathology is separable from attention's functional requirements: quantization failure is driven by the outlier's extreme amplitude, not by the attention its position receives. To address this, we price amplitude rather than discarding it. We introduce a one-parameter amplitude budget that generalizes per-token normalization, recovering standard normalization as its zero-amplitude limit; its interior is a parameter-free, strictly causal normalizer that suppresses outlier formation. Consequently, models trained with our budget survive naive per-tensor INT8 quantization on real integer kernels, up to 0.78B parameters, where standard baselines collapse, while holding the residual stream at several times the baseline's effective rank. Our approach keeps the attention the sink receives, adds no parameters and negligible compute, and modestly improves pre-training loss.

---


### 85. [DeSMo: Unlocking the Potential of Image Data for Video DiTs via Decoupling Subject-Motion](https://arxiv.org/abs/2612.14313)

**<font color=#1a73e8>作者：</font>** Jie Qin, Yiming Hao, Jiayi Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Subject-to-video (S2V) generation requires preserving a reference subject's identity while synthesizing text-guided actions in new contexts. Existing training pipelines commonly learn reference conditioning from image-video pairs, tying the scale and diversity of subject supervision to the availability of suitable target videos. We observe that image pairs depicting the same subject across poses, viewpoints, or scenes already reveal which appearance cues should persist through visual changes, while pretrained video models provide a prior for temporal dynamics. Motivated by this complementarity, we introduce Decoupling of Subject and Motion (DeSMo), a novel S2V framework that learns reference conditioning from large-scale image pairs while preserving pretrained motion generation capabilities. DeSMo first trains a motion controller on static clips and ordinary dynamic videos to establish static and dynamic generation modes. It then freezes the controller and pretrained backbone and learns reference conditioning from image pairs under static supervision. An independent reference correction branch decouples reference computation from the controller's intermediate representations, while a learnable aggregation head fuses their velocity predictions with that of the unmodified backbone. This design enables dedicated subject adaptation without paired target videos and supports dynamic video synthesis by switching the controller to its dynamic mode at inference. Built on Wan2.1-1.3B and trained with 1.4M image pairs for reference adaptation, DeSMo outperforms the evaluated 1.3B baselines on six of seven metrics on the Single-Domain split of OpenS2V-Eval.

---


### 86. [Beyond Detection: Unified Memory-Guided Forensics for Localising, Attributing, and Discovering Audio-Visual Forgeries](https://arxiv.org/abs/2612.14314)

**<font color=#1a73e8>作者：</font>** Tharindu Fernando, Clinton Fookes  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Audio-visual forgery detectors increasingly achieve high detection accuracy, but forensic analysis requires more than deciding whether a video is manipulated: it requires localising the evidence in space and time, attributing it to a source when possible, and recognising when that evidence does not match known manipulations. We address these tasks through a unified memory-guided architecture with evolving manipulation-family evidence for localisation and discovery, and stable source-specific evidence for attribution. Forensic-consistency gating evolves known-family evidence using representation compatibility, localisation reliability, and cross-modal consistency, while label-free discovery expands the taxonomy for unexplained deployment evidence. We also introduce FOCAL, a controlled benchmark spanning face-region, off-face, and narrative-audio manipulations with matched controls. Across LAV-DF, AV-Deepfake1M, and DDL, our method improves temporal localisation, with particularly large gains at strict temporal IoU: AP@0.95 reaches 69.21 versus 45.84 on LAV-DF and 38.95 versus 12.13 on AV-Deepfake1M. On FOCAL, the margin over the strongest baseline increases as the manipulated evidence moves away from conventional face and voice priors. Existing baselines do not jointly provide generator attribution and open-world forensic discovery; our frozen attribution bank achieves 90.8% generator attribution accuracy, while unseen generators are routed to their correct family at 96.5--97.8% and a fully held-out manipulation family is recovered with an OSCR of 0.75 or above.

---


### 87. [Back to Structure: Refining Object State Predictions in World Models with Latent Graph Representations](https://arxiv.org/abs/2612.14321)

**<font color=#1a73e8>作者：</font>** Yipeng Li, Zezhong Ding, Xike Xie  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> World models predict scene evolution by learning how objects change and interact. Their learned perception and dynamics components provide a reusable foundation, yet the underlying object relations are often left implicit, lacking explicit structural inductive biases. This motivates a relational plug-in that brings explicit structure to predictions while reusing pretrained components. It must fit the host's existing prediction interfaces and refine states without distorting its learned representations. We therefore introduce RelWorld, a graph-structured plug-in that organizes object dependencies through latent graph representations without retraining the host. RelWorld comprises two core components for input-side and output-side adaptation. Temporal discrete interaction modeling maintains history-dependent edge modes to selectively route relational messages to the frozen predictor. Building on the resulting predictions, continuous relation-weighted state refinement learns directed cross-object influences to produce bounded state corrections within the host's learned space, retaining its original prediction as a reference. Extensive experiments across six pretrained hosts show that RelWorld's plug-in adaptation outperforms unmodified hosts and representative plug-ins in video prediction, physical scene understanding, and goal-conditioned planning, while requiring less than 5\% of the host training time for additional adaptation.

---


### 88. [Topology-Aware Ensemble Learning with Native-Resolution Refinement for UAV Pavement Crack Segmentation](https://arxiv.org/abs/2612.14325)

**<font color=#1a73e8>作者：</font>** Dejene Mengistu Sime  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate segmentation of pavement cracks in unmanned aerial vehicle (UAV) imagery is difficult because cracks are thin, fragmented and visually similar to background textures. This report presents NEST-CRACK, a benchmark-oriented framework combining heterogeneous segmentation models, native resolution residual refinement and topology-aware supervision. The released model uses a MiT-B0 encoder with stride-2 initial embedding, a UPer decoder and an optional residual head that jointly processes RGB information and segmentation logits. Training combines binary cross-entropy, Dice and a centreline loss. An ensemble-aware objective additionally optimizes one member against ground-truth masks through a fixed probability mixture of the other models. The complete seven-member system uses weighted probability fusion and four-view flip augmentation. On the hidden 300-image UAV-CrackX test set, the system achieved 82.83% mean intersection over union (mIoU), 68.00% crack IoU and 80.96% crack F1, recording the highest displayed mIoU. The released standalone model achieved 81.73% mIoU. Earlier ensemble members used unlabelled submission images, making the full system transductive. The public release includes two checkpoints and a supervised reference implementation, but not the complete historical ensemble pipeline.

---


### 89. [A Transfer Learning Framework for Cross-Lingual Visual Speech Recognition with Script-Aware Transliteration](https://arxiv.org/abs/2612.14327)

**<font color=#1a73e8>作者：</font>** Chowdhury Isfatul Karim, Animesh Bhattacharjee, Md Golam Tawhid Fahad 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual speech recognition (VSR) has advanced rapidly for Latin-script languages with abundant labeled video, yet non-Latin scripts such as Bengali and Arabic remain underserved due to data scarcity and native Unicode labels that inflate the decoder output space and couple visual learning to script-specific tokenization rather than articulatory content. We present a systematic, reproducible study of cross-lingual VSR transfer with script-aware transliteration, adapting a Visual Efficient Conformer encoder initialized from an LRS2-trained checkpoint to Arabic (Lip Reading in the Wild-Arabic, LRW-AR) and Bengali (LipBengal) under a single fixed protocol. Native labels are normalized to Latin transliterations via finite-state transducers, aligning the label space so that one pretrained visual encoder transfers across two typologically distinct scripts without architectural change. Across controlled ablations of transfer strategy, encoder freezing, learning rate, and preprocessing, the fully optimized model reaches 79.77% accuracy (20.23% word error rate, WER) on LRWAR and 45.83% accuracy (54.19% WER) on LipBengal; the correct word appears within the top-10 predictions for 94.64% of LRW-AR and 74.73% of LipBengal test clips. Our analysis yields actionable guidelines for lowresource, non-Latin VSR: transfer visual frontends rather than language-specific decoders, prioritize learning-rate tuning over encoder-freezing schedules, and invest in scriptaware preprocessing, which alone reduces Bengali WER by 35 points before any architectural change. We further provide a structured error analysis (viseme ambiguity, shortword CTC segmentation, and recoverable top-K rankings) and real-time inference measurements, establishing, to our knowledge, the first visual-only transfer benchmarks on both datasets and supporting inclusive captioning for underserved language communities.

---


### 90. [Text-to-Image Faithfulness Metrics Track Intent, Not Realization](https://arxiv.org/abs/2612.14328)

**<font color=#1a73e8>作者：</font>** Chayan Malkari, Pranav Sai Reddi, Akhil Kuchibhotla 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image diffusion models often fail to render what a prompt asks for, and a growing set of faithfulness metrics is used to detect these failures. We show that three widely used metric families (Causal Relevance, cross-attention, VQAScore) agree with human judgment at high rates for the wrong reason: they behave like a predictor that ignores the image and relies on the prompt. This pattern was invisible in prior validation because the baselines used (chance, positional heuristics, attention scrambling) pass whether a metric reads the image or the prompt. We audit cross-attention across two diffusion architectures (UNet via SDXL, MMDiT via FLUX.1-dev), VQAScore (BLIP-VQA-base) on MMDiT, and Causal Relevance on multi-step generation chains (SD1.5), using prompts with person subjects. Our analysis includes an exhaustive sweep over 1,824 head-layer-timestep-quartile combinations (456 head-layer cells x 4 denoising quartiles) in MMDiT enabled by a custom attention extraction pipeline. No aggregation of cross-attention rescues it, and Causal Relevance is confounded by a compositional lock in the generation pipeline. On subject-attribute binding, the tested faithfulness metrics track what the prompt requested rather than what the image rendered on the cases where a faithfulness metric is deployed to detect the difference.

---


### 91. [Towards Autonomous Scientific Intelligence](https://arxiv.org/abs/2612.14331)

**<font color=#1a73e8>作者：</font>** Siqi Zhang, Xiaohong Liu, Zongbo Han 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Scientific research seeks to uncover the underlying principles governing the natural world through observation, reasoning, hypothesis generation and empirical validation. Although artificial intelligence (AI) has substantially advanced scientific modelling, prediction and exploration, existing systems remain largely focused on predefined tasks and problem spaces, with limited capacity for open-ended scientific discovery. We argue that realizing the full potential of AI for Science (AI4S) requires advances in intelligence itself, towards greater generality, scientific capabilities approaching or surpassing human expertise, and increasing autonomy. To this end, we introduce Autonomous Scientific Intelligence (ASI) as a research paradigm for advancing the intelligence required for autonomous scientific discovery. We characterize scientific intelligence in terms of its competence, generality and autonomy, and propose levels of scientific autonomy based on the progressively expanding scope of scientific exploration, from predefined research tasks to the autonomous exploration of solution, hypothesis and question spaces. We further discuss emerging technological approaches that may support progress towards this vision. We also outline the potential of ASI to address fundamental challenges in biomedicine, and examine its scientific and ethical implications. Ultimately, we envision the co-evolution of scientific knowledge and scientific intelligence, expanding the frontiers of human knowledge.

---


### 92. [Perturbation-Prior Routing Regularization for Sparse Visual Expert Adapters](https://arxiv.org/abs/2612.14334)

**<font color=#1a73e8>作者：</font>** Yufei Gao, Jiaqi Li, Yameng Zhang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Sparse visual expert adapters can assign label-preserving views to different experts, yet prediction consistency alone does not specify how much clean-view computation should be retained. We introduce Ordered Conditional Expert Set Evolution (Ordered CESE), a layerwise routing regularizer conditioned on perturbation category. At each adapted block, the clean view supplies reference expert identities that are detached in the routing losses. The objective anchors appearance views to the highest-ranked clean expert, imposes a lower bound on clean-set probability mass for degradation and an upper bound for occlusion, and softly orders reference mass across these categories. The constraints act on full router probabilities before hard top-$k$ selection and are combined with balancing computed separately within each layer. They apply only during training; inference uses one image with the same architecture and active expert budget. In the primary five-seed CIFAR-100 comparison with ViT-B/16, Ordered CESE improves clean accuracy by 0.50 percentage points and mean accuracy over 95 CIFAR-100-C conditions by 0.96 points over matched multiview training. Routing analysis records changes in both reference mass and selected expert identities. Gains depend on expert budget and protocol; follow-up tests establish neither a uniquely preferred fixed order nor stable Tiny-ImageNet or held-out gains.

---


### 93. [Beyond Achromatic Pixels: Camera-Agnostic Color Constancy via Cross-Camera Color Mapping](https://arxiv.org/abs/2612.14336)

**<font color=#1a73e8>作者：</font>** Shuwei Li, Kun Tan, Xin Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Learning-based color constancy achieves high accuracy on the cameras seen during training but often generalizes poorly to unseen cameras. To better understand this limitation, we analyze cross-camera color constancy and find that chromatic surface colors are substantially more affected by camera changes, limiting the transferability of learned color-to-illuminant associations across cameras. Motivated by this observation, we propose CACM, a camera-agnostic color constancy framework that generalizes to an unseen test camera without requiring its information. During training, CACM first learns a color space mapping between different cameras and illuminants, and performs large-scale online camera augmentation over publicly available cameras, exposing the estimator to diverse real and virtual camera responses. During inference, CACM progressively refines the illuminant estimate so that subsequent predictions operate on increasingly white-balanced inputs. Extensive experiments on standard cross-camera benchmarks demonstrate strong accuracy and generalization performance.

---


### 94. [FreshDebt: Freshness-Aware Scheduling for Shared Feature Pipelines](https://arxiv.org/abs/2612.14343)

**<font color=#1a73e8>作者：</font>** Lu Yi, Gangzhen Qian, Kainan Zhou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When feature updates compete for a worker, the shorter task may refresh one output while the longer task feeds several. FreshDebt ranks ready tasks by the overdue age they could remove at estimated local completion. It discounts each gain by the distance to the affected output, divides the sum by estimated task cost, and gives priority to tasks that have waited too long. In a replay of Texas housing sales with synthetic bursts, FreshDebt cut integrated freshness debt by 54.6% relative to shortest-job-first (SJF) with the same wait guard. Mean absolute forecast error was 1.45% above the fresh-input reference for FreshDebt and 1.43% for base SJF. FreshDebt also incurred less mean debt than SJF on eight equity-price series. On the housing trace, tighter targets favored a current-debt rule, and higher loads in the burst sweep favored base SJF.

---


### 95. [DuplexWorld-Omni: Live benchmarking of full-duplex audio-visual agents on everyday tasks](https://arxiv.org/abs/2612.14354)

**<font color=#1a73e8>作者：</font>** Aryan Vijay Bhosale, Kaousheik Jayakumar, Harshit Rajgarhia 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Personal AI assistants must perceive and understand changes in their surroundings while interacting with them and simultaneously maintaining a conversation with the user. Existing benchmarks do not evaluate full-duplex audio-visual interaction in evolving environments where an assistant's actions shape subsequent events and task outcomes. We introduce DuplexWorld-Omni, a benchmark for real-time audio-visual full-duplex interaction comprising 360 three-stage tasks across five simulated environments: computer use, smart homes, Minecraft, pedestrian navigation and in-car assistance. Each task evaluates tool use across three stages and audio-visual perception through three cues that require agents to distinguish relevant events from distractors. We extend the $\tau^2$-bench framework with streaming video and interactive simulated environments to evaluate audio-visual perception and tool use during ongoing conversations. The strongest audio-visual speech system, a closed cascaded baseline, completes all three task stages in only 31.7% of tasks, handles 49.0% of user audio cues and only 32.6% of positive visual cues. Through extensive evaluation across 9 systems over 1,133 hours of live audio-visual evaluation, we show that models struggle to perceive audio-visual cues and complete tasks while maintaining full-duplex interaction.

---


### 96. [Koopman Flow Maps: Mode Structure for Flow Map Matching](https://arxiv.org/abs/2612.14356)

**<font color=#1a73e8>作者：</font>** Dhruv Shah, Jorge Cortes  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We exploit the connection between dynamical systems and few-step generative models to introduce Koopman Flow Maps (KFMs), a structured parametrization for flow map matching obtained from a Koopman mode decomposition. KFMs can be trained from scratch and possess several structural advantages. We characterize the class of flow maps that can be represented exactly using a Koopman representation. We show that the standard (Lagrangian, Eulerian, Progressive) loss functions used to train unstructured flow maps all arise from the same self-consistency metric when written through the KFM parametrization. This self-consistency metric closely mirrors the invariance-based objectives minimized in data-driven Koopman approximations of dynamical systems. Empirically, with matched training budgets and backbone architectures, KFMs outperform their unstructured counterparts on image generation, suggesting that the Koopman structure provides a better inductive bias for building few-step generative models. Finally, as in the Koopman analysis of fluid flows, the learned modes and eigenvalues of a KFM decompose a few-step generative model into interpretable components.

---


### 97. [Adaptive Sensing for Cooperative Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.14359)

**<font color=#1a73e8>作者：</font>** Sehyeok Kang, Se-Young Yun  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In many reinforcement learning settings, observations are treated as fixed inputs provided by the environment. However, embodied agents can often control how they acquire information, requiring them to determine both how to act and what to observe. This challenge becomes more pronounced in multi-agent systems, where agents must adapt their sensing decisions to local situations and roles while coordinating toward a shared objective. To formalize active sensing in such cooperative settings, we introduce Sensing Control for Optimized Perception and Execution in MARL (SCOPE), a cooperative multi-agent active sensing formulation in which each agent selects a task action that affects the environment and a sensing action that determines its subsequent observation. In environments formulated under SCOPE, sensing influences task performance only indirectly through future observations, making credit assignment for sensing decisions challenging. We therefore propose Counterfactual Adaptive Sensing Assignment (CASA), which separates task and sensing policies and introduces a sensing-specific critic. CASA assigns sensing-specific credit by counterfactually comparing the selected sensing mode with alternative modes under the same local context. Experiments on SCOPE-formulated variants of cooperative MARL benchmarks show that CASA consistently outperforms fixed, random, and learned sensing baselines. Additional analyses and real-robot experiments show that the sensing policy adapts to task contexts and agent roles, demonstrating successful sim-to-real transfer.

---


### 98. [GeoSurprise: Geometry-Aware Spatial Surprise Diffusion for Low-Altitude Remote Sensing Shadow Removal](https://arxiv.org/abs/2612.14367)

**<font color=#1a73e8>作者：</font>** Yuqian Meng, Ding Yuan, Yangyan Deng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cast shadows in low-altitude remote sensing (LARS) imagery obscure surface appearance and hinder downstream visual understanding. Existing LARS shadow-removal methods face three major challenges: (1) scarcity of real paired datasets; (2) ambiguity between dark non-shadow and cast-shadow regions across diverse urban land-cover types; (3) high-resolution inference constrained by model input size, with detail loss from downsampling or illumination inconsistency from tiling. To address these issues, we make three contributions: (1) CCSR, a large real-world urban LARS shadow-removal dataset comprising over 11K aligned shadow/shadow-free pairs, evaluation images at 2K+/4K+ resolutions, and 4.44 km$^2$ of ground coverage; (2) GeoSurprise, a diffusion framework that models cast shadows as anomalous illumination attenuation within locally geometry-consistent surface neighborhoods and introduces geometry-aware spatial surprise (SpS) to measure this anomaly, thereby providing explicit spatial guidance for restoration and reducing over-correction of intrinsically dark regions; and (3) a hierarchical fusion strategy in Lab space for full-resolution restoration, providing multi-scale neighborhood context for SpS estimation and recursively fusing global references with local restorations to preserve illumination consistency and detail fidelity. Experiments on UAV-SC and CCSR show that GeoSurprise outperforms representative competing methods while supporting reliable restoration on high-resolution LARS imagery.

---


### 99. [LongTermSeg3D: Online Zero-Shot 3D Instance Segmentation with Long-Term Map Updating](https://arxiv.org/abs/2612.14370)

**<font color=#1a73e8>作者：</font>** Xinyang Zhu, Bo Feng, Li Yao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online zero-shot 3D instance segmentation is a challenging task for embodied applications. Existing methods have achieved promising results by leveraging the rich 2D segmentation priors provided by visual foundation models (VFMs). However, these methods generally assume that the scene remains unchanged. In long-term observations, this assumption may no longer hold, as objects can move or disappear, leaving outdated instances and geometry in the reconstructed map. Detecting such changes is challenging due to occlusions, incomplete observations, and continuously updated instance identities. To address these challenges, we propose an online framework that combines open-vocabulary 3D instance segmentation with long-term scene updating. Our framework maintains instance submaps over a shared global map and integrates disjoint merging with multi-observation change verification. It tracks submaps through updates and merges to identify and remove outdated instances and geometry while maintaining consistent 3D segmentation results. Extensive experiments on ScanNet200 and SceneNN demonstrate that our method also improves instance segmentation performance in static scenes. Evaluations on 3RScan and Flat further show its effectiveness in long-term scene updating.

---


### 100. [StreamST: Real-Time Streaming Space-Time Video Super-Resolution with Diffusion Models](https://arxiv.org/abs/2612.14373)

**<font color=#1a73e8>作者：</font>** Peilin Sun, Guo-Hua Wang, Xiaohao Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Space-time video super-resolution (STVSR) aims to increase both the spatial resolution and frame rate of videos. Existing diffusion-based methods achieve strong restoration quality, but their high inference cost limits real-time processing of continuous video streams. To address this limitation, we propose StreamST, to the best of our knowledge, the first diffusion-based framework for real-time streaming STVSR. StreamST aggregates temporal context through block-causal modeling, restores the input frames at high resolution in a single step, and uses them to guide intermediate frame generation. To exploit spatial priors from image super-resolution models, we introduce rolling reference memory (RRM) and image prior distillation (IPD). RRM enhances selected input frames with an image super-resolution model and keeps the latest reference available to subsequent chunks even after it leaves the history window. IPD transfers spatial priors from an image super-resolution teacher to the video model, improving detail restoration and perceptual quality. Experiments on both synthetic and real-world benchmarks show that StreamST achieves competitive perceptual quality while delivering 1080p video at 48 FPS in real time, $40.3\times$ faster than existing diffusion-based STVSR methods such as OSDEnhancer.

---


> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
