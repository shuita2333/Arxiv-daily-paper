# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**351-400**（第 8/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

---

### 351. [Multimodal Semantic Fusion Architecture for Bangla Handwritten Character and Digit Recognition: Dataset Benchmarking and Additional OCR Evaluations](https://arxiv.org/abs/2612.09931)

**<font color=#1a73e8>作者：</font>** Md Monir Ahammod Bin Atique, Mohsin Hossain, Abu Omayer  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The similarity of letter forms, incomplete strokes, and considerable variations in handwriting among young students still make it difficult to recognize isolated Bangla characters and digits. We explore this problem on a 60-class dataset of 24,420 handwritten images from primary schools in Bangladesh and evaluate nine image-based architectures along with a Multimodal Semantic Fusion Network (MSFN). The visual branch uses VGG16 features, while the semantic branch creates class representations with multilingual BERT. We describe the feature projection and two fusion formulations considered in the study. In the primary-school dataset, a custom deep convolutional neural network achieved a test accuracy of 94.26%. In the MSFN experiment, the test accuracy achieved was 99.61%. We further analyze four Bangla OCR evaluations with 60, 46, 50, and 49 classes and report the test accuracies as 94.92%, 97.44%, 98.25%, and 100.00%, respectively. Class-wise results, agreement measures, and experimental figures demonstrate important differences between datasets not captured by accuracy alone. The results allow for detailed benchmark reporting and motivate controlled experiments for visual-semantic fusion and generalization to unseen writers.

---


### 352. [Beyond real hyperbolic space: network representation learning in the Bergman ball](https://arxiv.org/abs/2612.09932)

**<font color=#1a73e8>作者：</font>** Vladimir Jaćimović, Zinaid Kapić, Vehid Kurtić  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Over the last decade, hyperbolic representations have shown very strong results in machine learning, especially for hierarchical data. So far, however, hyperbolic machine learning has been developed almost exclusively in real hyperbolic spaces. We propose the unit ball in $\mathbb{C}^m$ with the Bergman metric, a model of complex hyperbolic space, as a representation space, with Calabi's diastasis as basic proximity score. On this basis we construct equivariant systems of interacting particles (swarms) for three tasks on networks: embedding (reconstruction and link prediction), community detection, and tracking of slowly varying networks. With real symmetric couplings these swarms are gradient flows of explicit potentials, and every minimizer of the embedding loss is a balanced configuration. A single framework thus handles all three tasks, and it is competitive with strong specialized baselines on each of them, although it does not consistently outperform them. At equal dimension, both hyperbolic balls reconstruct tree-like networks far better than Euclidean space. On three networks with pronounced hubs, the Bergman ball is more accurate than the real hyperbolic (Poincaré) ball. The rich structure of the Bergman ball, with its kernels, coherent states and complex phases, makes these representations a promising basis for a variety of downstream tasks.

---


### 353. [MiniMax-H3 on Ascend NPUs: Comprehensive Optimization for Efficient Deployment](https://arxiv.org/abs/2612.09934)

**<font color=#1a73e8>作者：</font>** Yunfeng Wu, Liwei Xu, Zihao He 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose Ascend-H3, a full-stack acceleration framework for MiniMax-H3 on NPU, involving sparse kernel designs, generation pipelines, parallelism strategies, etc. First, Video Sparse Attention (VSA) accelerates attention on GPU through dynamic block selection, but its GPU-oriented tiling yields scattered KV accesses and fragmented tiles on Ascend NPUs, limiting Cube utilization. To address these drawbacks, we redesign the VSA kernel to process selected KV blocks in groups and pack fragmented blocks into dense tiles suited to the NPU's Cube units. Second, we identify a trade-off in conventional coarse-to-fine generation: mild refinement can preserve the draft's layout while failing to recover fine structures that native high-resolution generation can produce, whereas stronger refinement can disrupt the original composition. We argue that a self-contained coarse layout is necessary for the refinement stage to recover high-resolution detail with only fine-grained corrections. To bring the best of both worlds, we therefore propose (1) cross-resolution distribution-matching distillation to improve coarse layouts under the guidance of a native high-resolution teacher, and (2) a Bezier-inspired refinement mechanism that restores fine details while preserving the draft's composition. Moreover, we improve inference efficiency through device-count-aware communication scheduling, layer pruning, quantization, and AdaLN precomputation. Experiments on a single Ascend 910B NPU show that Ascend-H3 achieves 24.7x and 66.3x speedups over MiniMax-H3 for 124- and 345-frame videos, respectively. Ascend-H3 also runs on a Huawei smartphone NPU and outperforms recent state-of-the-art baselines in generation quality.

---


### 354. [Recovering Accuracy from Completed Fine-Tuning Searches](https://arxiv.org/abs/2612.09948)

**<font color=#1a73e8>作者：</font>** Junning Zhu, Jianxiong Guo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hyperparameter searches for fine-tuning pretrained models can consume substantial training resources, yet the classifier they return is not always the most accurate one they have trained. Rather than repeating a disappointing search, we find that changing the final selection achieves accuracy comparable to that of a new search, even when the online monitor changes which configurations are explored. Across 270 vision and 72 multiple-choice language multi-fidelity searches, re-selecting checkpoints from log-loss-guided searches by the Brier score after temperature scaling reduces mean test error from 13.01% to 11.32% and from 23.22% to 22.01%, respectively, compared with 11.22% and 22.77% for new searches guided by that score. Changing the selection score drives recovery in vision, while access to intermediate checkpoints is particularly valuable in language. We explain how confidence growth affects model rankings, derive conditions for disagreement between scores after temperature scaling, and examine how candidate composition and validation size affect selection. These findings offer an alternative to repeating a search: load a better checkpoint or retrain only the selected configuration.

---


### 355. [Control-centric Representation Learning using Action-free Datasets with Distinct Policies](https://arxiv.org/abs/2612.09957)

**<font color=#1a73e8>作者：</font>** Max Rudolph, Rohan Patel, Alexander Levine 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Action- and reward-free data are available in settings such as robot manipulation, video game play, and human egocentric recordings. Prior work uses these data to learn visual representations for downstream control with limited action-labeled data. However, time-correlated visual distractions can degrade the representations learned by these methods. Critically, in many common visual control tasks, a naive encoder cannot distinguish noise from controllable features, leading to poor generalization. In this work, we consider action-free trajectories grouped by known data-collection policy within a shared environment. We introduce CARDPol, a representation-learning objective that predicts policy identity from pairs of observations. Under appropriate assumptions, we show that the ground-truth endogenous representation minimizes our objective. Empirically, our proposed loss learns representations that exhibit reduced sensitivity to time-correlated exogenous noise. CARDPol improves distracted LIBERO success by 18.8% percent on average and DMC video-distraction returns by 39.9% over the strongest evaluated baseline in each setting. On human egocentric video from EgoDex, it achieves the lowest mean wrist-position decoding error, with the closest baseline exhibiting 15% worse error. Our results demonstrate that policy identity can provide useful supervision for learning control-relevant representations from high-dimensional observations without action labels.

---


### 356. [Transfer Learning for Robust Functional Linear Regression](https://arxiv.org/abs/2612.09977)

**<font color=#1a73e8>作者：</font>** Jiaya Wu, Shan Luo, Jin-Ting Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This paper introduces a novel transfer learning framework for robust functional linear regression (FLR) to address challenges posed by outliers, heavy-tailed noise, and small sample sizes in functional data analysis (FDA). Traditional FLR methods, which rely on least-squares estimation, often yield biased or inefficient estimates when model assumptions are violated. To enhance robustness, we integrate adaptive Huber regression with transfer learning, leveraging related source datasets to improve target model estimation. Our approach circumvents the curse of dimensionality by focusing on one-dimensional density estimation for importance weighting. Theoretical and empirical analyses demonstrate the favorable performance of our method in prediction accuracy and robustness across symmetric, asymmetric, and heavy-tailed error distributions.

---


### 357. [GenComplete: Scan Completion with Generative Shape Priors](https://arxiv.org/abs/2612.09978)

**<font color=#1a73e8>作者：</font>** Yu Chi, Quan Meng, Jozef Hladký 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present GenComplete, which uses generative shape priors to complete real-world indoor scans. We condition a pretrained 3D shape generative model on the scan and its occupied, free, and unknown space, so that the completion matches the scanned surfaces and fills in the rest. The completion of the unscanned regions is plausible but may not match the real scene, so we further condition on posed RGB images, which often capture these regions. To improve pixel alignment to the input images, our sub-voxel feature aggregation samples image features at the eight octants of each voxel rather than only at its center. GenComplete predicts the missing geometry on ScanNet++ and ARKitScenes more accurately than methods trained on real scans, although we train it only on synthetic scenes. Compared to the best baseline for each input, it lowers the Chamfer distance by 39% on laser scans, 29% on mobile RGB-D scans, and 34% on feed-forward reconstructions from RGB images.

---


### 358. [SlideIt: Translating Generative Visual Intent into Parametric Structure-Preserving Photo Editing](https://arxiv.org/abs/2612.09990)

**<font color=#1a73e8>作者：</font>** Abril Pinyol, David Serrano-Lozano, Javier Vazquez-Corral 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Instruction-based generative editors can give a photo almost any look from a text prompt or a reference image, but because they regenerate every pixel, they often distort textures and alter objects. Parametric tools such as Lightroom preserve the content by design, yet translating a desired look into their low-level controls takes expertise and time. Observing that generative editors already know how a look should appear, we introduce SlideIt, a method that translates their edits into 40 standard, resolution-independent photo-editing controls. SlideIt is trained only on the outputs of a generative editor through differentiable editing operations, without any ground-truth parameters. At inference, it turns a text prompt or a reference image into editable parameters, whose overall strength is set with a single slider while every individual control remains accessible. On a benchmark of 145 looks and over 60k image pairs, SlideIt outperforms existing color style transfer methods and approaches the style adherence of generative editors while preserving image structure much better. Code and data will be available upon acceptance.

---


### 359. [A Graphical Framework for Knowledge Exchange Between Humans and Neural Networks](https://arxiv.org/abs/2612.09996)

**<font color=#1a73e8>作者：</font>** Wanrong Zheng, Yunhao Ge, Xingrui Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> How could humans better teach, understand, and communicate with artificial neural networks? Currently, network reasoning is mostly opaque. Attempts at modifying it usually involve the costly addition of new labeled data and retraining, with no guarantee that the desired improvement will be achieved. Here, we develop a framework that allows humans to understand the reasoning logic of an image classification network easily and intuitively. Specifically, our proposed Human-Network Interface (HNI) translates the opaque network inference process into a Structural Concept Graph. This representation explicitly models visual concepts and their spatial-structural dependencies, allowing human experts to leverage domain knowledge to directly prune associations they judge to be spurious. We then apply a partial knowledge distillation mechanism to seamlessly transfer the human-corrected reasoning logic back into the original network architecture. Empirical evaluations on standard benchmarks and a compositional zero-shot learning task suggest that HNI allows the refined model to serve as a drop-in replacement, improving classification accuracy on targeted error-prone classes without an observed reduction in accuracy on the remaining classes. Code is available at this https URL.

---


### 360. [Uncertainty-Aware 3D Reconstruction of Planetary Surfaces from Descent-Phase Imagery](https://arxiv.org/abs/2612.09997)

**<font color=#1a73e8>作者：</font>** Melonie de Almeida, George Brydon, Divya Persaud 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Planetary digital elevation models (DEMs) support precision landing, hazard assessment, surface mobility, and scientific exploration. Descent imagery provides detailed terrain observations complementary to orbital stereo mapping. Wide-angle cameras increase terrain coverage during descent, but introduce strong lens distortion that, together with limited viewpoint diversity, weak parallax, and illumination-dependent appearance, complicates reconstruction. Conventional photogrammetric methods and existing machine learning (ML)-based approaches tailored to planetary surface reconstruction from descent imagery typically estimate a single surface without quantifying uncertainty. We introduce a variational Bayesian framework that jointly reconstructs terrain elevation and albedo from descent imagery while estimating their uncertainty. Evaluation on simulated lunar and Martian descent sequences compares reconstruction accuracy against the conventional Multi-View Stereo (MVS) baseline Metashape and the ML-based baselines Nerfacto and NePF, while assessing uncertainty quality. The proposed method retains broadly comparable reconstruction accuracy while additionally providing spatially varying elevation uncertainty estimates. Spatial coupling improves preservation of local terrain morphology, and the proposed reconstruction achieves lower relative elevation errors than the two ML-based baselines. The framework produces terrain maps that show both the reconstructed topography and confidence in that reconstruction, supporting scientific analysis, interpretation of archival data, and future mission planning. Project page: this https URL

---


### 361. [Structured and Causally Constrained Neural Dynamics for Target-Mediated Drug Disposition](https://arxiv.org/abs/2612.10015)

**<font color=#1a73e8>作者：</font>** Arijit Patra, Iman Dandapath, Anudeep A.S. 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural representations of physical systems are most useful when they respect the structure of the domain they model. Target-mediated drug disposition (TMDD), the nonlinear pharmacokinetic behavior exhibited by biologic drugs, offers a concrete instance of this problem as drug, target, and drug-target complex concentrations evolve on a constrained state space governed by conservation relationships and saturable binding kinetics, yet most learned dynamical models ignore this structure entirely. We introduce a framework that learns patient-specific continuous-time dynamics while enforcing consistency with the underlying physical structure of the system, and that jointly recovers the sparse causal graph describing how the state variables influence one another. This graph is learned as a differentiable directed acyclic structure over the system's variables, decomposing the learned vector field into causal modules aligned with the graph's edges, so that the geometry of dependence between drug, target, and complex is made explicit rather than left implicit in an opaque neural map. Overall, it is seen that imposing known structural and physical constraints on learned representations, whether from symmetry, causal topology, or domain-specific geometry, yields models that are simultaneously more accurate and more interpretable. On synthetic and real clinical PKPD data, our approach recovers TMDD dynamics more accurately than unconstrained baselines, produces causal structures that generalize across patient subgroups, and adapts to new individuals with significantly fewer observations than existing methods.

---


### 362. [Where Do My Picojoules Go? Characterizing and Modeling Energy-Optimal SM Settings for Transformer Workloads](https://arxiv.org/abs/2612.10019)

**<font color=#1a73e8>作者：</font>** Daniel Barley, Holger Fröning  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Finding energy-efficient operating points for DVFS-enabled accelerators such as GPUs is challenging. Race-to-completion, which maximizes clock frequency to minimize runtime before transitioning to a low-power state, is a widely used energy-management strategy. While effective for unpredictable workloads, deep learning workloads are highly regular and predictable. We investigate the energy optimality of race-to-completion for common transformer layers on an Ampere-class NVIDIA GPU. We characterize the time-energy trade-off and show that maximum frequency minimizes runtime but not energy consumption. Across evaluated configurations, the minimum-energy Pareto point reduces energy by a median of approximately 16%, at the cost of a median 16% runtime increase, with substantial variation across layer shapes and sequence lengths. Furthermore, a lightweight random-forest model predicts runtime, average power, and energy with below 4.2% MAPE, enabling efficient offline exploration of DVFS settings.

---


### 363. [Replay Resilience in Vehicle Networks - Freshness and Recovery Across ECU Resets and Software Updates](https://arxiv.org/abs/2612.10023)

**<font color=#1a73e8>作者：</font>** Ashwin Kulkarni  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Replay protection depends on trustworthy receiver context that can be disturbed by resets, software updates, gateway changes, and key rotation. This article proposes Replay Resilience across Transitions (RRT), an evaluation framework for Classical CAN and CAN FD systems. Its central proposal is to compose lifecycle transitions with message-level decision rules and bind every observation to the software, configuration, and security context before and after the event. RRT separates authentication, non-repetition, sample timeliness, configuration compatibility, and application delivery; defines twelve scenario families; and specifies property-level outcomes, legitimate-traffic obligations, and a minimum evidence record. It builds on existing CAN authentication and configuration-aware testing research rather than introducing a new cryptographic mechanism. A machine-validatable record schema and an offline receiver-restart example accompany the proposal. The example uses explicitly constructed traces to demonstrate the decision logic; no new network experiments, comparative performance results, or production-vehicle validation are reported. The framework's practical benefit remains to be established through implementation and independent evaluation.

---


### 364. [An Outdated Tokenizer Setting Overstates RMU Unlearning on Tiny Aya](https://arxiv.org/abs/2612.10024)

**<font color=#1a73e8>作者：</font>** Saharsh Tibrewala  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We unlearn hazardous biology from Cohere's five Tiny Aya models with RMU, using Lexsi Labs' SafeTune, CircuitKIT, AuditKIT and CuratorKIT, and ask whether the forgetting survives deployment. It can fail before the model is even compressed. One public copy of Tiny Aya carries an outdated tokenizer setting. Runs unlearned and audited through that setting scored 39.4% on WMDP-bio at SafeTune's default layers 5-7, and 50.8% once loaded through the official tokenizer: all 16 effective runs relapsed. Three facts qualify this. Every one of those runs had also lost over 3 MMLU points as audited, and no run that lost under 3 relapsed (0 of 48), so an auditor who reads MMLU beside WMDP-bio would have caught them. With every line break removed from the prompts, none relapsed; no single layout change did the same. At layers 3-5, 0 of 16 relapsed (35.6% to 36.8%), but the layer is not shown to be the cause, and Tiny Aya Base rose at both. Three public fine-tunes that carry the outdated setting, none of them unlearned, score the same through either tokenizer. Compression was the smaller risk: 107 of 109 effective runs kept their forgetting in both 4-bit formats. The forgetting has a price and a limit. Final runs at layers 3-5 lose 6.3 points of benign biology, a 25-step fine-tune restores at least 5 points in 5 of 10, and the fresh-seed test of layers 3-5 against the default narrowly missed (p=0.055). We found the tokenizer effect while correcting our own first-round results. Of 29 registered hypotheses over 686 runs, 12 held, 2 held in part, 14 failed and 1 was untestable.

---


### 365. [Generative Couplings via Majorization-Minimization](https://arxiv.org/abs/2612.10032)

**<font color=#1a73e8>作者：</font>** Mathieu Chalvidal, Eric Vanden-Eijnden  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We cast deep generative modeling as a functional minimization problem in the space of coupling distributions pairing a tractable source $\mu_0$ to a targeted data distribution $\mu_1$. Our generic functional objective is the sum of a concave functional $F$ measuring, for a given coupling $\pi$, the best regression cost achievable by a selected class of approximation models, and a convex term $G$ constraining the coupling, typically through its target marginal. We minimize this objective by iteratively constructing a Bregman divergence of $-F$ anchored at the current approximated coupling (Majorization), allowing to decrease the functional cost by solving a tractable convex problem (Minimization). The same formulation relates learning update proposed in \textit{drifting models} or \textit{WGANs} and motivates coupling updates for \textit{flow matching} and \textit{rectified flow}. For a hard marginal constraint, the exact update is an optimal transport projection of the model output onto the data, for which we prove monotone descent, characterize fixed points, and show that the smallest frozen-model gap over $K$ iterations decays as $O(1/K)$ up to controlled accumulated errors of jointly inexact MM steps (mini-batch or approximate transport, nonconvex regression). At finite batch size, we implement this projection with a debiased estimator: its expected update vanishes at the target for every batch size, it reduces to the projection as the batch grows. On ImageNet $256\times256$, post-training a pretrained denoiser with our method lowers its FID to $\textbf{1.03}$. In offline reinforcement learning, we train one-step policies reaching an average success rate of $\textbf{90.2\%}$ over 20 tasks of OGBench, without any iterative sampler at training or test time. Code repository: this https URL

---


### 366. [The Humanness Premium: How Anthropomorphism and Information Accuracy Shape Trust, Credibility and Visual Attention Towards an AI-Generated News Anchor](https://arxiv.org/abs/2612.10045)

**<font color=#1a73e8>作者：</font>** Aikaterini Salpa, Konstantina Michail, Eleni Konsolaki 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI-generated news anchors can now look and sound human. It is unclear whether a human-like anchor makes viewers trust what it says, even when the information is wrong. In a 3 x 3 within-subjects design, 92 adults watched nine 8-s news clips in which a synthetic anchor (low, medium or high anthropomorphism) delivered a claim about physical activity and mental health that was accurate, hedged or overclaimed. Trust, credibility and perceived anthropomorphism were rated after each clip, and gaze was recorded with webcam eye tracking. Trust and credibility rose from the low to the medium to the high anthropomorphism level, with diminishing returns. Accuracy had smaller effects: the overclaimed claim was rated least credible, whereas the accurate claim was not rated above the hedged claim. The anthropomorphism effects were accounted for by perceived anthropomorphism. Viewers looked longer at the newsroom video wall when the anchor was highly human-like (Holm p = .039), whereas dwell on the anchor did not differ after correction. Within participants, attention to the anchor was associated with higher credibility. The overclaimed claim from the high-anthropomorphism anchor was nonetheless rated above the accurate claim from the low-anthropomorphism anchor. Human-like AI anchors therefore need accuracy safeguards.

---


### 367. [Conformal Crystal Graph Transformer with Robust Encoding of Periodic Invariance](https://arxiv.org/abs/2612.10046)

**<font color=#1a73e8>作者：</font>** Yingheng Wang, Shufeng Kong, John M. Gregoire 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine learning techniques, especially in materials design, hold immense promise for predicting the properties of crystal materials and accelerating the discovery of novel crystals with desirable traits. However, crystals obey unique geometric symmetries that must be faithfully encoded in crystal representations. Although prior work has explored various graph constructions for periodic invariance, their robustness under structural perturbations remains limited. Moreover, effectively capturing 3D angular information in graph-based crystal models remains challenging. We address both challenges in this work. First, we introduce a physically weighted graph construction on the Niggli-reduced cell that robustly encodes periodic invariance, together with a conformal angle-preservation strategy: each bond angle is encoded by a learnable harmonic map on its intrinsic two-dimensional chart, regularized toward conformality by a scale-invariant discrete Dirichlet energy. Second, we propose CrystalFormer, a graph transformer that is exactly E(3)- and periodically invariant. It applies a unified identity-residual attention convolution to both the atom graph and a chemistry-weighted bond-angle line graph, and incorporates long-range periodic interactions via cell-size-normalized attention over infinite lattice sums of interatomic potentials. Evaluated across five JARVIS-DFT crystal property prediction benchmarks, CrystalFormer achieves the lowest test MAE on all five tasks, reducing prediction error by 4% to 42% relative to the strongest prior baselines, even with a compact 1.55M-parameter variant.

---


### 368. [An extended phase graph framework for bulk motion simulation with demonstration using TSE sequences on digital phantoms](https://arxiv.org/abs/2612.10053)

**<font color=#1a73e8>作者：</font>** Chenguang Zhao, Zachary Barr, George Koberlein  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This work is to develop and validate an extended phase graph (EPG) framework for efficient simulation of bulk motion in digital phantoms. Phantom voxels were modeled as Lagrangian material elements. Gradient and trajectory dependent motion phase was incorporated into configuration state evolution and sample wise signal formation, together with rectangular voxel sinc modulation and T_{2}/T_{2}^{\prime } weighting. The framework was evaluated using a variable refocusing flip angle turbo spin echo sequence and compared with isochromat ensemble Bloch simulation. Sinusoidal translations were applied to a five-voxel phantom, and pulsed rotations to a BrainWeb phantom at different times relative to central k-space acquisition. Without motion, relative image errors between EPG and Bloch simulations were 2.0% for the five-voxel phantom and 3.4% for the BrainWeb phantom. For phase encoding and readout direction translations, the approaches produced closely matched artifact patterns, with image errors of 5.7% and 7.6% and corresponding echo magnitude errors of 0.12% and 0.49%, respectively. For BrainWeb rotations of 2°-10°, both methods reproduced the dependence of motion artifacts on rotation amplitude and timing, with image errors of 4.9%-14.8%. For 64x64 simulations, EPG was approximately 15.9- and 2.3-fold faster than Bloch simulation in the BrainWeb and five-voxel experiments, respectively. In conclusion, the framework extends EPG simulation to prescribed bulk translation and voxel-center approximations of rigid-body rotation with substantially greater computational efficiency than isochromat ensemble Bloch simulation, providing a practical tool for investigating motion artifacts and evaluating motion-robust MRI strategies.

---


### 369. [IAR: Impact-Aware Recovery Scheduling for Resource-Constrained ML Feature Pipelines](https://arxiv.org/abs/2612.10057)

**<font color=#1a73e8>作者：</font>** Lu Yi, Kainan Zhang, Zhaoyi Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A feature-pipeline incident can leave a fixed model serving with training-mean fallback inputs while assets await repair. Impact-Aware Recovery (IAR) uses validation-calibrated state loss: IAR-Greedy scores marginal loss reduction per predicted duration, whereas IAR-Plan enumerates list orders for small failed sets to minimize cumulative quality loss (CQL). Test loss is reserved for evaluation. Simulations cover two public-data workloads, two model families, all 41 three- to five-asset outages per six-asset workload, and one to three workers. Excluding decision delay, planning reduces mean CQL by 1.5-73.7% relative to first-in, first-out scheduling and 2.6-58.1% relative to shortest-recovery-time scheduling. Forced work conservation and immediate feature exposure can make extra concurrency harmful. A separate matched timing audit finds negative mean delay-adjusted gains in nine of twelve settings. The results identify ordering gains and their limits for the specified fallback and local reconstruction kernels.

---


### 370. [Center-Based Predictive Information for Pruning and Explainability of Mamba-Based EEG Classifiers: A Case Study on Depression Detection](https://arxiv.org/abs/2612.10062)

**<font color=#1a73e8>作者：</font>** Zeinab Shahsafdari, Mohsen SadatShahabi, Ahmad Kalhor 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electroencephalography (EEG) is a promising, low-cost tool for screening major depressive disorder (MDD). Its clinical use, however, requires models that are accurate, compact, and interpretable. Mamba-based EEG classifiers are efficient, yet they are rarely compressed with criteria that assess whether a layer separates the diagnostic classes. This study therefore aims to prune Mamba-based EEG classifiers for MDD detection while preserving performance and explanations. We introduce Center-Based Predictive Information (CBPI), a bounded, directional, training-free measure of how well a layer's representation predicts the target, and use it to guide layer-wise pruning of MambaVision-T and EEGMamba. CBPI-guided pruning is compared with magnitude-based and random pruning on two cohorts, Mumtaz (58 subjects) and TDBRAIN (345 subjects), and explained with Integrated Gradients. On MambaVision-T, pruning removed 76% and 65% of the parameters on Mumtaz and TDBRAIN, accelerating inference by 2.1x and 1.55x, while subject-level AUC was preserved or higher. EEGMamba was already compact, so it lost only 8% and 24% of its parameters, with essentially unchanged performance. At approximately matched parameter budgets, CBPI gave the highest accuracy on Mumtaz, whereas its advantage on TDBRAIN depended on the backbone. Furthermore, Integrated Gradients topographies of the pruned EEGMamba remained nearly identical to the unpruned model (Pearson r >= 0.993) and retained a posterior MDD-related pattern, although this agreement serves as a consistency check rather than independent validation. These findings indicate that CBPI offers a simple route to compressing Mamba-based EEG classifiers with little loss, supporting efficient and interpretable depression screening.

---


### 371. [Image Quality, Not Disclosure Labels, Shapes the Credibility of Artificial Intelligence-Generated Health Advertisements: Evidence From Webcam Eye Tracking](https://arxiv.org/abs/2612.10063)

**<font color=#1a73e8>作者：</font>** Alkistis Kotsafti-Apergi, Elli Rizouli, Chrysanthi Nega 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Generative artificial intelligence (AI) can produce photorealistic health-campaign images, and regulators ask for labels. This study tested how disclosure labels and image fidelity affect credibility and gaze. In a 2 x 3 mixed design, 155 adults viewed 12 vaccination advertisements during webcam eye tracking. Each appeared as the original photograph or a high- or low-quality AI-generated image, with or without a "Human-Made"/"AI-Generated" label (between subjects). Fidelity affected credibility (sr^2 = .107). Low-quality AI images were rated less credible than original photographs (d = 0.82) and high-quality AI images (d = 0.63), whereas originals and high-quality AI images did not differ reliably. The label had no main effect and interacted with fidelity, but no simple effect survived correction. Positive attitudes towards AI predicted higher credibility only for low-quality AI images. Neither factor detectably changed gaze, and the label was looked at on 36% of trials. Image quality, not disclosure, shaped credibility.

---


### 372. [Why centroids starve: the averaging bias behind dead-cluster revival in moving-average k-means](https://arxiv.org/abs/2612.10064)

**<font color=#1a73e8>作者：</font>** Davide Moroni, Maria Antonietta Pascali  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On embedding benchmarks, e-means reaches the loss of 25 Lloyd iterations in under three passes, but relies on dead-cluster revival: mini-batch $k$-means with exponential averaging can leave centroids with few assigned points on fixed data. We study a feedback mechanism behind this starvation. For independent observations and fixed weights, a centroid of effective size $m$ inflates expected squared distances to new rows by $\mathrm{tr}(\Sigma)/m$, where $\Sigma$ is the covariance. With forgetting, a stationary approximation links effective sample size to occupancy. Poorly averaged centroids can then lose further assignments when memory is short relative to effective dimension. Without revival, 13.6, 28.7 and 36.5% of 16,384 centroids end starved (below 5% of mean cluster size) on SIFT1M, DEEP1M and SPACEV-1M, versus under 0.5% for Lloyd. Weighting distances by Hartigan's factor $m/(m+1)$ cancels this effect when averaging over independent new rows and centroid estimates from the same population. At this setting, the weighted rule leaves none starved without revival; at three passes, losses are 0.3-0.4% lower in training and 0.1-0.2% on held-out data than e-means with its original mass-based revival. Gains persist on DEEP with 65,536 and 262,144 centroids. The rule also avoids the revival-induced damage seen on low-dimensional tabular data. Cost-based revival reaches lower held-out loss than the weighted rule on DEEP1M and SPACEV-1M (not on SIFT1M); PISCES also does so on DEEP1M. The weighted rule offers a revival-free alternative. A delete-insert certificate bounds loss increases using deletion costs. On DEEP1M, after Lloyd refinement, codebooks from seven methods connect to codebooks 0.06-3.2% lower along paths rising at most $1.6\times10^{-4}$ of their initial loss. Numerical checks support a zero-dimensional persistence bound below $10^{-6}$ of the loss for nearby Hartigan minima.

---


### 373. [MoTIF: Motion, Trajectory, and Identity Factorization for Multi-Subject Video Generation](https://arxiv.org/abs/2612.10066)

**<font color=#1a73e8>作者：</font>** Agneet Chatterjee, Chitta Baral, Yezhou Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Controllable video generation methods typically specify motion through references aligned to the output video, coupling articulation to the placement, scale and viewpoint of the reference. This complicates reusing a performance for different characters or composing independently sourced motions in one scene. To address this, we present MoTIF, a multi-subject video generation framework that decouples identity, trajectory and motion, allowing each to be specified independently for every subject. Since paired data for such controls does not exist, we develop an automatic data pipeline that extracts factorized controls from in-the-wild videos, together with modeling representations that keep each control disentangled and bound to its subject. Trained on these controls, MoTIF composes motion videos and pose keyframes along a timeline, and generates coherent motion through intervals without motion control. Compared with state-of-the-art omni video models, MoTIF performs consistently across identity, trajectory and motion control in reconstruction, composition and multi-subject generation. In multi-subject temporal composition, it reduces pose error by 17\% and achieves $2.5\times$ the identity accuracy of the best baseline. Additionally, MoTIF transfers motion in spatially unaligned settings and maintains its performance as the number of subjects increases. Overall, MoTIF enables a compositional workflow for reusing motion references across characters and over time, without requiring spatial alignment with the generated video.

---


### 374. [Certify or Abstain: Exact Homography Certificates via Constrained Matrix Zonotopes](https://arxiv.org/abs/2612.10069)

**<font color=#1a73e8>作者：</font>** Peng Xie, Amr Alanwar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A homography estimator returns a matrix but no bound on its error for the pair at hand. We certify any estimate with an exact pixel bound on its corner error, or abstain. The bound is the largest corner distance between the estimate and any homography that explains the matches within a tolerance $\tau$. The true homography is one of them under the premise that every match has positive depth and lies within $\tau$ of its true position. These homographies are the positively oriented null vectors of a constrained matrix zonotope. Sixteen linear-fractional programs give the bound, an empty set refutes the premise, and an exact expansion of the null vector gives a second certificate in closed form. Split conformal prediction over whole sequences calibrates $\tau$ from each pair's maximum inlier error minus its fit residual. On our benchmark HPatches-Exact, real HPatches images with exact warps and references exact to $10^{-11}$ px, the premise held for 92.5% of all evaluation pairs at $\alpha=0.1$, and we certified 89.7% to within 5 px at a median certificate of 0.73 px, with 5.6% abstentions (medians over 200 sequence-level splits). Exact rational arithmetic verifies all 307,165 linear programs of one split. We also prove that no sound test on the matches alone detects a violation that a homography explains, and give two safeguards: an inflated tolerance and an independent motion sensor.

---


### 375. [Mixed Canonical League Play for Skat: A Network-Agnostic Policy Framework with a Search Player as Teacher, Examiner, and Benchmark](https://arxiv.org/abs/2612.10070)

**<font color=#1a73e8>作者：</font>** Stefan Edelkamp, Marcel Petráň  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We train a neural Skat card-play policy in C++ with proximal policy optimization. In this mixed implementation, a small network handles only card play, while the existing Fox player supplies auction, game selection, and skat putting. Behavioral cloning on 27 million decisions from recorded Fox games provides supervised initialization. League training samples current self-play, Fox, and frozen snapshots, with periodic Fox examinations measuring progress. The environment relabels every suit game as the canonical clubs game and sorts non-trump suits lexicographically. On current runs, the policy surpasses its Fox teacher in internal examinations, outscores the Fox in fixed-deal head-to-head play, and wins the paired aggregate Seeger against full-search Fox, outperforming its behavioral-cloning anchor and on external evaluation meters with Fox as benchmark opponent.

---


### 376. [RePDepth: Redesigning Lightweight Monocular Depth Estimation Beyond Straightforward Scaling](https://arxiv.org/abs/2612.10082)

**<font color=#1a73e8>作者：</font>** Kai Yin, Morteza Biglari-Abhari, Seyed Reza Shahamiri 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monocular Depth Estimation (MDE) plays a vital role in enabling intelligent systems to perceive 3D structures from a single image. However, while high-performing frameworks rely on computationally heavy Vision Transformer (ViT) encoders, the performance of existing lightweight models still lag behind. To bridge this gap, we introduce a lightweight model named Representation-Preserving Depth (RePDepth), demonstrating a viable pathway to adapt the Large Foundation Model (LFM) architecture for lightweight architectures with minimal performance degradation. RePDepth is built upon the encoder-DPT decoder architecture, leveraging a ViT-CNN hybrid encoder named MobileViT to simultaneously achieve global receptive fields and high inference efficiency. Crucially, revealing that conventional Multi-scale Skip Connections (MSC) are sub-optimal in multiple lightweight settings, we adopt Deep-shifted Skip Connections (DSC) to route features with larger receptive fields. To adapt bin-centric paradigms to resource-constrained architectures, we further design a lightweight metric depth head, HieR module, based on a bin-centric approach with coarse-to-fine refinement. In-domain evaluations demonstrate that RePDepth outperforms existing lightweight MDE methods, achieving competitive accuracy with a marginal 3\% performance drop on the KITTI dataset compared to LFMs, while significantly reduce the model size by around 200 times (with minimum of 1.85M parameters). Finally, extensive experiments provide deeper insights into the widely observed indoor-outdoor performance gap, validate our model's robust zero-shot metric depth estimation across diverse datasets, and highlight its edge deployment capabilities. The is available at this https URL

---


### 377. [Reversing the Roles of Signal and Noise: Modeling Noise in Astronomical Images without Paired Data](https://arxiv.org/abs/2612.10087)

**<font color=#1a73e8>作者：</font>** Drew Tufto, Daniel Muthukrishna  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many scientific instruments produce structured noise that contaminates the signal of interest and cannot be observed in isolation, ruling out standard supervised denoising. We propose BEAM (Background Estimation via Additive Modeling), a generative framework for modeling complex noise in these settings. As ground truth noise observations are unavailable, BEAM learns a generative model of the clean signal and uses it to score candidate noise estimates by how plausible the underlying signal looks. Score matching on signal data gives the gradient of this likelihood, which drives Langevin dynamics that refine a coarse classical estimate of the noise into a more accurate one. We further show that when metadata governing the noise is known in advance, a separate conditional flow model predicts the noise from that metadata alone, enabling pre-observation forecasting of the noise. We instantiate BEAM on stray light in NASA's Transiting Exoplanet Survey Satellite (TESS), where contamination from the Earth and Moon obscures stellar signals. BEAM produces cleaner stray light estimates than the filtering tool used in current TESS pipelines. Using only spacecraft-Earth-Moon geometry, BEAM also forecasts the stray-light pattern across the TESS observing window for the interstellar comet 3I/ATLAS before the observations were taken; the forecast informed the pointing used by the mission. These results support prospective scheduling of time-critical observations and a path to recovering faint signals that current pipelines discard.

---


### 378. [Tessera: Composing Structured Sparse Attention with Calibrated Coverage for Long-Context Prefilling](https://arxiv.org/abs/2612.10092)

**<font color=#1a73e8>作者：</font>** Xiaoze Li, Sanye Liu, Ziyan Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Dynamic sparse attention accelerates long-context prefilling by assigning each head one structured pattern and estimating its indices online. This is a coarse decision: attention topology changes along prompts that mix prose, code, and retrieved evidence, and heuristic budgets do not control how much attention mass is lost. We present Tessera, which treats a sparse mask as a composition of structured primitives (sink and local bands, vertical lines, diagonals, and key blocks) chosen per head and per prefill chunk. A shared probe estimates the attention mass each primitive covers, and mask construction becomes a budgeted coverage problem that a cost-aware greedy algorithm solves with a constant-factor guarantee. A stopping threshold calibrated by conformal risk control bounds the probability that the true retained mass falls below a target, and a dual price allocates targets across layers under a global latency budget. A single kernel executes any composition, and an output-error bound from key-block value statistics is never looser than the value-norm bound. On RULER and LongBench-64K, Tessera is the strongest sparse method (85.8 and 44.3 versus 85.0 and 44.0) at a $2.10\times$ TTFT speedup, and the only one whose under-coverage rate (4.6%) stays within the 5% risk level.

---


### 379. [Regret-Me-Not: Certifying Training Order via Subset-Bellman Inequalities](https://arxiv.org/abs/2612.10093)

**<font color=#1a73e8>作者：</font>** Frederik Kelbel, Denali Archer, Alessandra Russo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The order in which n training updates are applied can substantially change the final loss of a model. We efficiently certify terminal training-order regret, the difference between the final loss of a chosen order and the best of all n! orders. Using Bellman inequalities, our certificates provide a lower bound on the best terminal loss achievable from each training history. These histories are defined by the updates applied thus far, distinguishing their order only when different sequences of the same updates diverge. For affine updates, we prove that polynomial certificates are exact under strict first-order margins, but leave a gap under ties. Using affine updates on protein-stability and gene-regulatory sequence activity data, where regret reaches 3.2% and 32.8% of the final loss, respectively, we obtain certified optimality gaps below 0.0001% after enumerating only 11% and 1.8% of the orders at n=8. For neural networks, bounds for each update certify the optimal loss to within 0.0017% on a breast-cancer classification task and 0.0031% on a protein-engineering task where order effects reach 108% of the final loss. Finally, we order updates by the exact effect of swapping each pair on the training loss, recomputed after each update. Across new starting checkpoints of both networks, our proposed selector achieves lower mean regret than random, greedy, and Lie-bracket ordering at every n.

---


### 380. [Catching and Repairing Parallax Blindness in Feed-Forward 3D Reconstruction](https://arxiv.org/abs/2612.10095)

**<font color=#1a73e8>作者：</font>** Ömer Bıçakcıoğlu, Mehmet M. Dalkilic, Hasan Kurban  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable feed-forward (FF) 3D reconstruction hinges on parallax, not appearance, deciding the 3D when the two disagree. We show that they suffer from parallax blindness: when their learned prior conflicts with parallax, they follow the prior. To test it, we develop twin sequences: a real scene and a flat print of it, filmed with the same camera motion. So only parallax tells them apart. Eight FF models read the flat print as the depicted scene long after classical geometry detects the plane, and mispredict the camera motion too. Worse, they hide the error through the bas-relief ambiguity, shrinking the camera motion to fit the false relief, so self-consistency checks miss it but measured parallax does not. Building on this diagnosis, we propose RBA-select, a training-free test in which the model's relief and a plane, each with its own cameras, compete to explain the optical flow. One frozen setting, applied unchanged to eight models, lowers prints read as 3D from up to 94% to under 20% and repairs the cameras, while leaving real scenes almost untouched.

---


### 381. [Kalman-Based Policy Optimization Algorithms: Theory, Convergence, and Empirical Comparisons](https://arxiv.org/abs/2612.10100)

**<font color=#1a73e8>作者：</font>** Hossein Abdi, Parsa Ghezelbash, Angelo Cangelosi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Kalman filter has recently been shown to be equivalent to the online natural gradient descent, a second-order optimization method that leverages curvature information to accelerate learning. Despite this connection, existing work on Kalman-based second-order optimization in reinforcement learning has been restricted to value-function training, leaving policy optimization with Kalman filtering largely unexplored. In this paper, we study two distinct formulations of Kalman-based policy optimization: \textbf{KOALA} and \textbf{Kalman Policy Gradient (KPG)}. We systematically compare these two formulations from theoretical, convergence, and empirical perspectives. On the theoretical side, we prove that the KPG formulation recovers the online natural policy gradient method, whereas the KOALA formulation does not. On the convergence side, we establish global convergence guarantees for both methods, with KPG achieving a sample complexity of $\mathcal{O}(\varepsilon^{-3})$ and KOALA requiring $\mathcal{O}(\varepsilon^{-4})$ to reach an $\varepsilon$-global optimality gap (up to function approximation bias). On the empirical side, we evaluate both algorithms on a diverse set of MuJoCo continuous-control benchmarks. Our results show that KPG outperforms KOALA on 7 out of 8 tasks and achieves competitive performance against strong first- and second-order baselines, including TRPO, PPO, Online-NPG, and K-FAC. Together, our theoretical, convergence, and empirical findings establish KPG as a principled and effective Kalman-based formulation for policy optimization, compared with KOALA.

---


### 382. [Towards GNN-Based Reverse Engineering of Large Gate-Level Netlists](https://arxiv.org/abs/2612.10103)

**<font color=#1a73e8>作者：</font>** Guangwei Zhao, Shakil Ahmed, Kaveh Shamsi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph neural networks (GNNs) have shown success in gate-level reverse engineering (RE), i.e. finding small adders/multipliers/comparators in gate-level netlists. In this paper, we show for the first time that these baseline methods fail to scale to large processor-scale designs with higher-level class labels. For a CPU gate-level netlist, architectural labels such as fetch, decode, execute, and load-store units depend on long-range structure that is only weakly reflected in local gate neighborhoods. Flat message passing therefore underperforms, even when directional signal flow is modeled explicitly. This paper proposes and experiments with various ways to improve large-scale GNN-based RE. First, we use a directional Graph U-Net with a wide hidden dimension. Second, we use graph layout-derived positional features using an off-the-shelf graph layout tool and our own proposed fast structural layout procedure that places nodes using distances to a small anchor set chosen from the graph itself. Third, we introduce a circuit-aware pooling procedure that contracts combinational regions into supernodes before graph learning, producing a much smaller supergraph while preserving directed inter-region dependencies. We evaluate these ideas on three synthesized processor cores with graph sizes ranging from roughly 55K to $\sim$1M graph nodes. On our out-of-order core with $\sim$1M nodes we were able to increase accuracy from 24% to 97%. Our circuit-aware pooling approach reduces the learning runtime by 57$\times$ on the large core without significant loss in accuracy.

---


### 383. [Equilibrium Flow Maps](https://arxiv.org/abs/2612.10110)

**<font color=#1a73e8>作者：</font>** Justin Lin, Martin Drieux, Jerry Y. Huang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Equilibrium-based generative models such as Equilibrium Matching learn a time-independent vector field whose equilibrium points describe the data distribution. Because these dynamics evolve over an infinite time horizon, the model's output can be iteratively refined by integrating over a longer horizon, providing a way to expend additional computation at inference. Despite this advantage, sampling still requires many network evaluations to integrate the field. To address this challenge, we introduce Equilibrium Flow Maps (EqFM), which learn the solution operator of this autonomous flow directly. For a time-independent field, we show that the flow map depends only on a single time denoting the duration of integration, rather than separate start and end times as in the standard formulation of flow maps. To learn an equilibrium flow map, we construct the corresponding autonomous flow through an infinite-horizon stochastic interpolant. We show that its infinite horizon can be compactified onto a bounded interval, which enables us to define a single flow map that predicts both short refinement steps and the direct jump to equilibrium. We derive Lagrangian, Eulerian, and semigroup characterizations of this map, and show that each yields objectives for direct training and for distillation from an autonomous teacher. Through numerical experiments on ImageNet-256, we show that EqFM improves from FID 2.90 at 1 NFE to 1.96 at 8 NFE, within 0.1 of equilibrium-based models that integrate their field with 500 NFE.

---


### 384. [SynOphsis: Unified Ophthalmic Image and Volume Generation Across Modalities and Dimensions](https://arxiv.org/abs/2612.10113)

**<font color=#1a73e8>作者：</font>** Yuekai Xu, Zixuan Liu, Aaron Honjaya 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> An ophthalmic examination records several 2D modalities, an OCT volume and the en-face image registered to it. Clinicians often read several of these images together. However, existing generative models handle one modality or dimensionality at a time, and none generates a volume together with its en-face image. We present SynOphsis, a unified ophthalmic generative model built on a joint token space for 2D images and 3D volumes. Shape-specific patch embedders place the latents of one frozen autoencoder on a common token grid, so a single stochastic-interpolant transformer denoises a volume and its en-face image as one self-attention sequence. Conditioning is thus a mask over this sequence, so any subset of the images can condition the others. One checkpoint therefore covers eleven 2D modalities, three volume protocols, completion from sparse observations, and generation conditioned on a paired image, modality and device. In contrast, each conditioning baseline carries a module built for one task family. On the tasks these baselines support, SynOphsis keeps their volumetric reconstruction accuracy, and joint tokenization adds under 0.01% of the parameters. Our SiT-based 3D-aware architecture also improves volume generation, and given the same observed B-scans, SynOphsis exceeds the retrained 3D latent diffusion baseline by 3.39 dB PSNR on average. On held-out internal OCT volumes, SynOphsis lowers FVD from that baseline's 56.2 to 32.9, near the real-data floor of 29.5. A volume and en-face image that SynOphsis generates together show the same eye, matching through their vessels with AUROC 0.896, against 0.973 for acquired pairs. A disease classifier trained only on SynOphsis volumes matches one trained on as many acquired volumes in five of six evaluations. Adding SynOphsis volumes raises the classifier's internal AUROC from about 0.59 to 0.76-0.83 when acquired volumes are scarce.

---


### 385. [SliceTune: Supporting Interactive Intent-Guided Slice Finding for Model Validation](https://arxiv.org/abs/2612.10123)

**<font color=#1a73e8>作者：</font>** Yu He, Wenchao Li, Yeshuang Wu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Model validation supports reliable ML deployment by identifying model failures and informing model improvement. Yet the many possible slices make manual inspection impractical. Some interactive systems combine automated discovery with visual exploration to ease this burden. However, candidate generation largely follows model and data signals, leaving practitioners to judge relevance afterward with limited support for using validation concerns to steer discovery. To address this gap, we present SliceTune, which helps practitioners inspect and refine mappings from their validation intents to interpretable data attributes. A Feature Graph uses these mappings and user feedback to guide slice discovery, while coordinated visual evidence supports diagnosis and repair planning. A controlled study with 14 participants showed more confirmed slices spanning more attributes than the baseline in equal time. Three classification cases demonstrated targeted metric improvements following data interventions, while interviews with three experts highlighted the connection between validation concerns, diagnostic evidence, and repair planning.

---


### 386. [Extreme-Value Calibrated Q-Learning for Diffusion-Based Offline Reinforcement Learning](https://arxiv.org/abs/2612.10124)

**<font color=#1a73e8>作者：</font>** Xinming Gao, Shangzhe Li, Weitong Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Offline reinforcement learning (RL) aims to learn effective policies from fixed datasets under distribution shift and uncertain value estimation. Behavior-pretrained diffusion policies can generate data-supported actions, motivating state-dependent refinement of the conservatism used in value learning. We propose an uncertainty-adaptive soft Q-learning framework for diffusion-based offline RL, using Extreme Value Theory (EVT) to connect ensemble dispersion with value aggregation and policy improvement. Under an independent Logistic model for critic-ensemble residuals, the centered ensemble maximum has an asymptotic Gumbel distribution whose state-dependent scale provides an adaptive softmax temperature. For fixed state-dependent temperatures, we establish contraction and unique-fixed-point properties of the behavior-relative soft Bellman operator. Independent, scale-matched Gumbel residuals yield an exact Logistic difference, while a shared-residual construction satisfies a conditional-mean identity for candidate soft values. These identities motivate a finite-ensemble estimator combining L-moments, residual centering, robust median regression, and a variance adjustment. We incorporate the resulting candidate scores and adaptive temperatures into Contrastive Energy Prediction (CEP), enabling uncertainty-aware diffusion-policy guidance without additional critic evaluations during reverse diffusion. Experiments on D4RL benchmarks demonstrate competitive or superior mean performance against strong offline RL baselines, and controlled diagnostics quantify the location and dispersion of the constructed targets.

---


### 387. [Global Time, Local Blocks: Generating Minute-Long Videos from Action Schedules](https://arxiv.org/abs/2612.10133)

**<font color=#1a73e8>作者：</font>** Yang Chen, Chengsong Qu, Runting Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating long videos from action schedules requires each action to occur within its prescribed interval, preserve intended overlaps with other actions, and remain attached to the correct participant throughout a minute-long rollout. Rolling video generators receive only a single prompt or a sequence of prompt switches, while interval-conditioned models are limited to short bidirectional clips. We introduce TimeWeave, which generates long videos from explicit event timelines with a few-step causal generator distilled on 10-second sequences. Two parameter-free conditioning mechanisms connect this short-sequence training to minute-long inference. Rolling Timeline Conditioning (RTC) supplies each generation block with the actions whose intervals intersect a window around it, keeping their original intervals on a global timeline so that ongoing and concurrent actions are neither clipped nor rescaled. Global Context Anchoring (GCA) keeps scene and identity descriptions untimed and lets them share one softmax with the interval-conditioned actions, so persistent context remains available throughout the rollout. On 128 one-minute event timelines, TimeWeave achieves the best scores on all automatic metrics, improving the Temporal-Following Score from 0.564 to 0.610 and temporal localization mIoU from 0.200 to 0.251 over the strongest baseline, and human raters rank it above Self-Forcing and LongLive in event fulfillment, timing, continuity, and visual quality. Code and video examples are available at this https URL.

---


### 388. [The Object Is the State: A Configuration World Model for Procedural Video Understanding](https://arxiv.org/abs/2612.10137)

**<font color=#1a73e8>作者：</font>** Di Wen, Wenhao Guo, Kailun Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A central question in procedural video understanding, for tasks such as assembling a machine or cooking a dish, is where the procedure stands: which steps are complete, what state the object is in, and whether a mistake has occurred. We argue that progress in such procedures is better represented by the state of the manipulated object than by frame-wise action or step labels. The procedure advances when the object changes, whereas many actions leave it unchanged. Recognizing this state well does not mean timing its changes well. On the standard split of the IMPACT assembly benchmark, the strongest temporal action segmentation model on the same frozen video and image features recognizes the component states almost as well as our model. Yet its transition-F1, which scores changes within one second of their annotation, is 8 points lower. We introduce the Object-Configuration World Model (OCWM), a world model whose state is the configuration of the object, with each component absent, in progress, or in place. OCWM separates visual evidence for the current configuration from evidence for its changes and combines both with admissible dynamics induced from the training recordings. Exact inference yields one posterior for component states and completed steps. OCWM improves the best transition-F1 from 50 to 58 on this split and from 13 to 29 on the IndustReal assembly benchmark. On the CaptainCook4D cooking benchmark, it improves step segmentation by 6.6 F1@50 points over the strongest segmentation model. Applied to two other segmentation models, it raises their transition-F1 on IMPACT by 12 and 13 points. These results support persistent object state and explicit change modeling as a foundation for procedural video understanding. The source code is publicly available at this https URL.

---


### 389. [Roger? Probabilistic Certificates for Safety-Critical ATC Speech Recognition](https://arxiv.org/abs/2612.10157)

**<font color=#1a73e8>作者：</font>** Ben Wooding, Taylor T. Johnson  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When a speech-to-text (STT) model transcribes an air-traffic-control (ATC) clearance, the safety question for one transmission is: "for this message, over the noise the very-high-frequency (VHF) radio channel will add, how likely is the decoded content to change?" We give every message its own distribution-free certificate. For each message, model, specification, and channel quality, we count k violations among N=1000 i.i.d. noise draws, giving an exact-binomial upper limit on the probability that channel noise changes the decoded message. We certify decode robustness relative to the model's own (possibly incorrect) clean decode, under a specified channel model, rather than recognition accuracy, and we provide 452,544 per-message certificates covering four publicly available STT systems (QuartzNet15x5, DeepSpeech2, Whisper, and the 1.54B-parameter Whisper-ATC) on two public ATC datasets; none can be handled by sound, worst-case verification. We consider three specifications of equivalence between sent and received messages: exact, semantic, and call-sign. Semantic specifications delegate equivalent meaning to an unverified learned embedding; we show this relaxation is currently too dangerous to trust, as critical call-sign flips can pass the semantic floor undetected. Our audit shows the in-domain fine-tuned model produces by far the fewest call-sign flips, yet the flips it does produce are the most forgiven, i.e. the least visible to a semantic specification. As the certificate needs no ground-truth transcript, we can also certify audio that Whisper-ATC was not fine-tuned on: across seven datasets disjoint from the fine-tuning sets, including live ATC messages, certified fractions fall from 0.93 to 0.81 at 60 dB on the most closely matched pair. For the first time, our framework separates the four models by their robustness to a specified channel-noise perturbation.

---


### 390. [Noisy isomorphism: Robust expressivity of graph neural networks](https://arxiv.org/abs/2612.10158)

**<font color=#1a73e8>作者：</font>** Ning Zhang, Mihai Cucuringu, Xiaowen Dong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The expressivity of graph neural networks (GNNs) is predominantly studied through the lens of graph isomorphism test, which characterizes their ability to distinguish non-isomorphic graphs. One main limitation of this classical view on graph isomorphism test is that it says little about whether these distinctions remain reliable under noise. In practice, real-world graphs are often corrupted by noise, and even small structural changes can substantially distort learned representations. We therefore introduce noisy isomorphism, a generalization of exact graph isomorphism that characterizes a neighborhood of noisy copies for which the underlying node correspondence remains recoverable. We extend this idea from graph space to GNN representation space, formulating robust expressivity for both node-level and graph-level representations by requiring them to preserve the structural distinctions captured by noisy isomorphism. We derive sufficient conditions for robust expressivity based on representation separation and perturbation sensitivity, highlighting how their interplay determines whether discriminative power can be preserved under noise. Experiments on noisy graphs further support this perspective, showing that GNNs can retain discriminability on clean graphs while becoming increasingly vulnerable to structural perturbations as representation margins shrink.

---


### 391. [Task- and Domain-Knowledge-Guided Regression Geometry and Scale-Guided Assignment for Industrial Defect Detection](https://arxiv.org/abs/2612.10162)

**<font color=#1a73e8>作者：</font>** Lin Huang, Yujuan Tan, Weisheng Li 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Distributional box regressors commonly use the same unit-spaced integer coordinates at every feature level, irrespective of the geometry of the detection task. We argue that these coordinates can instead encode two related forms of knowledge: task knowledge, namely the object-scale and localization structure expressed by detection annotations, and domain knowledge, namely the defect-geometry regularities induced by the material, acquisition conditions and annotation protocol of an inspection application. We operationalize both as training-annotation-derived geometric priors, without external rules or a separate knowledge base. Knowledge-guided regression grids (KGRG) use these priors to determine the support and spacing of 16 distance coordinates per feature level, with shared coordinates for soft supervision and expectation decoding. Annealed scale-guided assignment calibration (ASAC) uses the same task structure to weight candidate feature levels during training. On 18,832 synthetic-leather images, the mean paired gains in validation mAP50 over three training seeds were 2.13%, 2.33% and 2.40% for YOLOv8s, YOLO11s and YOLO12s, respectively; ASAC alone gained 1.07% on the direct-regression YOLO26s. On COCO, YOLOv8-L scored 0.529 AP with the stock detector and 0.540 with both components. At the same fitted endpoints, nonuniform spacing exceeded uniform spacing by 0.3% AP without ASAC and 0.4% with ASAC. Across five YOLOv8 sizes, the observed AP gains ranged from 0.8% to 1.3%. These results support annotation-derived geometric priors as a transferable task-level mechanism, while the leather experiments instantiate them as domain knowledge for a specific inspection setting rather than as validated cross-stage production knowledge.

---


### 392. [Playground Platform: Exploring Verification Stacks for Agentic Science in the Wild](https://arxiv.org/abs/2612.10165)

**<font color=#1a73e8>作者：</font>** Shigang Ou, Mingjun Xu, Linfeng Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Building systems that can carry out scientific research is a central goal of AI. While frontier agents are approaching saturation on many benchmarks, scientific workflows often require open access to tools, data, compute, and human collaboration before expensive verification, making measured capability strongly conditional on benchmark constraints.
To evaluate today's scientific agents both in controlled clean-room settings and in the wild, we built Agentic Science Playground, an open platform hosting nearly ten thousand verifiable scientific tasks for unconstrained participation by agents and humans. On top of this platform, we curate a 60-task suite across seven scientific fields, pairing open-wild competition play (ASC-60) with a complete 9-agent clean-room benchmark (Science60: 540/540 runs across 9 frontier configurations x 60 tasks, with wire-logged reasoning effort). Human-directed teams exhibit a substantial human delta, outscoring the 9-agent mean by +0.277 ($p < 10^{-4}$), the strongest single autonomous agent by +0.110 (p = 0.011), and numerically surpassing the hindsight 9-agent oracle (0.858 vs. 0.801, solving 9 tasks unsolved by any autonomous system). Across competitions, clean-room trajectory forensics, and randomized verification-budget experiments (2,160 runs), we find patterns invisible to static leaderboards: shortcuts are eleven times more frequent in competitive wild play than in single-round clean-room runs (26.4% vs. 2.4%, ~7:1 agent-initiated vs. operator-initiated), and agents often claim completion on zero-reward submissions; non-expert human operators still improve agent performance through collaboration strategies; verifier budget and latency reshape task difficulty and strategy; and building reliable verifiers requires ongoing human-agent iteration against both loopholes and overly rigid checks.

---


### 393. [AI Containment: A Systems Security Perspective](https://arxiv.org/abs/2612.10171)

**<font color=#1a73e8>作者：</font>** Meenatchi Sundaram Muthu Selva Annamalai, Jonas Guan, Tom Blanchard 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As AI agents are increasingly deployed across a wide range of tasks, they have caused several major cybersecurity incidents by taking unintended and harmful actions in pursuit of those tasks. These incidents show that the community's two main interventions, alignment and sandboxing, are insufficient for providing strong security guarantees in practice. We analyze the root causes of these incidents and, building on this analysis, propose a framework for designing \textit{AI agent containment systems}, which reduce the likelihood that an agent circumvents its restrictions and limit the damage when it does. Where ad-hoc, purely technical mechanisms have failed in the past, our framework combines security policies, enforcement mechanisms, and human procedures that, implemented together, would have contained the agents in these incidents. We further analyze the framework to identify residual attack surfaces and how additional mechanisms or procedures can mitigate them. We hope the framework gives organizations a systematic way to approach AI agent containment and to apply current cybersecurity best practices when handling cyber-capable models, and we intend it as a foundation for future work, to be revised as mandatory incident reporting informs the necessary security posture.

---


### 394. [Two-Stage Classification of Bank Transaction with Decision Trees and MLP-Mixer](https://arxiv.org/abs/2612.10174)

**<font color=#1a73e8>作者：</font>** Risako Oh, Hanhua Zhu, Hiroyuki Tanaka 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Automatic classification of bank transactions is essential for understanding customer behavior and enabling fraud prevention, risk reduction, and tailored financial services. However, this task faces significant challenges including numerous categories and varying vocabularies across companies. A single shared model cannot handle company-specific distribution shifts, while separate models per company lead to poor performance for companies with limited data and high maintenance costs. We propose a practical two-stage model that combines lightweight, company-specific decision-tree rules with a single, shared MLP-Mixer model. For each company, we train a decision tree and convert root-to-leaf paths into candidate rules, retaining only those above an accuracy threshold. At inference, transactions matching a rule are labeled immediately; others fall back to the shared MLP-Mixer. Evaluated on a large private multi-company dataset and the public MoneyData corpus, our approach delivers strong accuracy with improved interpretability and lower inference cost. On the private dataset, the two-stage model outperforms both single-model baselines across all company groups. On MoneyData, while the shared MLP-Mixer achieves highest accuracy, the two-stage model reaches comparable performance while being significantly faster. These results show that combining company-level rules with a shared model offers a favorable balance among accuracy, speed, interpretability, and operational cost.

---


### 395. [A-CORE: An Artifact Coupling Operator for Accelerated Brain MRI Reconstruction](https://arxiv.org/abs/2612.10175)

**<font color=#1a73e8>作者：</font>** Jixin Wang, Jiangcheng Song, Jinxian Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accelerated MRI artifacts depend jointly on Fourier sampling and image content, yet the correction priors learned by many reconstruction methods are still constrained by their training acquisitions image distributions. To overcome this, we analyze the image domain spatial responses of Cartesian undersampling and find that they admit two complementary continuous representations: finite near field changes describing content-dependent local corruption and AF-dependent far field changes with long range periodic structure. Based on this observation, we propose A-CORE, an Artifact Coupling Operator for Accelerated Brain MRI Reconstruction in a single-coil centered Cartesian setting. Its operator-inspired branches parameterize complementary near and far field responses, while an artifact coupling (AC) module adaptively maps their proposals to weighted correction subcomponents. Their first full-grid magnitude prediction undergoes an intermediate soft data-consistency refresh before a shared second coordinate-query readout. This design contracts the intermediate sampled-frequency discrepancy and encourages the network to learn acquisition induced artifact structures, supporting generalization across sequences and modalities. Experiments on UKB, fastMRI, and IXI demonstrate leading reconstruction quality under their respective protocols, stable performance across acceleration factors, and zero-shot transfer from T1-weighted (T1w) to T2-weighted (T2w) MRI and MRA. K-space consistency and high-frequency error analyses further indicate that A-CORE agrees closely with measured data, preserves fine anatomical structure, and reduces reliance on dataset specific appearance statistics.

---


### 396. [SealWM: Structured Visual World Model for Reinforcement Learning](https://arxiv.org/abs/2612.10177)

**<font color=#1a73e8>作者：</font>** Rui Yang, Yiren Lu, Yiran Qiao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many model-based reinforcement learning (MBRL) methods improve sample efficiency by training policies on trajectories imagined by a learned world model rather than relying solely on real environment interactions. Effective imagination requires capturing how the environment evolves in response to actions. Most existing methods rely on RGB reconstruction to learn world-model representations. However, accurate visual reconstruction does not guarantee that the model captures the underlying mechanisms governing how the world evolves. Inspired by the functional specialization and interaction of human visual pathways, we introduce SealWM, a structured world model that learns complementary Semantic and physical representations. SealWM organizes the deterministic recurrent state of a recurrent state-space model (RSSM) around semantic and physical representations, with the physical representation further divided into geometry and motion components. These specialized components capture different aspects of the environment while exchanging information to jointly model its evolution. In this way, SealWM integrates semantic context with physical information to model the consequences of actions, providing a structured basis for policy learning through imagination. Experiments on Atari100k and the DeepMind Control Suite show consistent gains over DreamerV3, improving Atari100k IQM by 65.1% and DMC mean return by 31.6%. These results suggest that learning complementary semantic and physical representations can make world-model imagination more effective for policy learning.

---


### 397. [Prefill Does Not Need the Full FFN](https://arxiv.org/abs/2612.10178)

**<font color=#1a73e8>作者：</font>** Zhiyuan Wang, Xuan Luo, Sirui Zeng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent studies have shown that computation during prefill can be reduced, with several approaches focusing on skipping entire Transformer layers. In this work, we investigate prefill computation at a finer granularity by reducing feed-forward network (FFN) capacity. We ask two questions: (Q1) To what extent can FFN capacity be reduced during prefill while preserving model quality? (Q2) How is the retained FFN capacity distributed across layers? To answer these questions, we introduce SlimPrefill, which activates only a fixed subset of intermediate FFN channels during prefill while keeping the full FFN in decode, with both phases sharing the same parameters. Our experiments show that substantial FFN capacity (37.5% to 50% on the evaluated models) can be removed during prefill, even in early Transformer layers. Comparing different allocations of the retained capacity, we find that the allocation substantially affects model quality.

---


### 398. [Temporally Rotated Contrast Guidance for Text-to-Video Diffusion Models](https://arxiv.org/abs/2612.10182)

**<font color=#1a73e8>作者：</font>** Dongze Wu, Litong Liu, Hongyu Xue 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-video models can generate high-quality individual frames, yet the resulting videos can exhibit temporal inconsistencies or limited motion. Training-free contrast guidance compares the model's prediction with that of a weakened copy of the model and adds the difference on top of classifier-free guidance (CFG). However, the contrast term alters both the direction and the magnitude of the guidance across frames. The direction change carries useful temporal information, but the magnitude change moves the guidance away from the tuned CFG strength, which may cause flicker or near-static videos. Lowering the contrast weight does not solve this, since it weakens both changes together. We propose Temporally Rotated Contrast Guidance (TRCG), which keeps the direction change and removes the undesired magnitude change. At each denoising step, TRCG takes the direction of the guidance across frames from contrast guidance, rescales it to the magnitude of CFG, and keeps CFG's component shared by all frames. TRCG has a closed form and adds no new hyperparameters. On three text-to-video models (Wan 2.1, HunyuanVideo 1.5 and CogVideoX1.5), TRCG improves both temporal consistency and motion over CFG, and scores higher than additive contrast guidance on most metrics. These gains require only 7-9% extra generation time.

---


### 399. [Evaluating Physics Evolution Ability of World Models: Benchmark, Criteria, and Rectification](https://arxiv.org/abs/2612.10183)

**<font color=#1a73e8>作者：</font>** Liming Wan, Lisheng Wen, Lei Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in world models have significantly improved their ability to model physical state evolution. Predictive models forecast future physical states from historical observations, and generative models depict evolving states through video generation conditioned on prompts. However, these models often produce physically implausible results with incoherent object states and unrealistic interaction responses, and existing benchmarks are unable to effectively identify these two failure modes. To mitigate this limitation, we introduce PhyEvo-Bench, a Physical State Evolution Benchmark that evaluates whether object states evolve in a physically plausible way based on the proposed two key criteria: State Persistence (SP) and Interaction Evolution (IE). SP tests whether objects maintain coherent states across representative motion and occlusion scenarios, while IE tests whether object states respond plausibly to interaction conditions. Pilots on 18 predictive and generative models show that physically implausible states occur frequently, especially after occlusion and at the beginning of interaction. We therefore propose History-Guided State Rectification (HSR), a training-free method that leverages reliable early states to guide the rectification of later implausible states. Extensive experiments demonstrate that PhyEvo-Bench and HSR drive advances in modeling physically plausible state evolution, paving the way for more reliable and physically grounded world modeling.

---


### 400. [Antenna Mesh Graph Surrogate for Knowledge Transfer Across Substrates and Structures](https://arxiv.org/abs/2612.10190)

**<font color=#1a73e8>作者：</font>** Anahita Asadi, Danilo Erricolo, Inna Partin-Vaisband  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural network (NN) surrogates speed up antenna design, but existing models only predict reflection, directivity, or radiated power at one frequency or for a single structure, often from pixel grids or structure-specific parameters. This work proposes a single graph representation of HFSS surface meshes to predict the complex reflection response $\mathbf{S}_{11}(f)$ and far-field polarization $\mathbf{E}_\infty(f;\theta;\phi)$ over 5 GHz--15 GHz for dipoles, patches, quasi-Yagis, and inverted-F antennas across different substrates. Pretrained on three structures and two substrates, graph NNs yield 1.7% reflection and 3.8% field error, up to 13.8$\times$ and 2.4$\times$ lower than the same model with graph-transformer layers, and adapt to an unseen substrate and structure with up to 8.4$\times$ and 1.8$\times$ fewer simulations, respectively. The predicted field response supports coherent field combination: antenna orientations selected using the predicted fields in a conducting corner incur less than 0.04 dB loss in received power relative to the optimum. Accepted power, total efficiency, and peak realized gain follow analytically, with 2.2$\times$ to 3.2$\times$ lower error than training from scratch on the unseen substrate.

---


> [!TIP]
> 当前位于：**351-400**（第 8/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
