# 📦 其他研究 | 2026年12月21日

> 本类共 **333** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-333](./part-07.md)

---

### 201. [AdaRelate: Learning to Acquire Multiscale Evidence for EEG Emotion Recognition](https://arxiv.org/abs/2612.28615)

**<font color=#1a73e8>作者：</font>** Qilin Li, Bianna Chen, Zelin Song 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Emotion-related EEG structure spans individual channels, geometry-defined regions, and relations between regions, yet the useful scale and target change with each recording. Existing static and sample-adaptive graphs generally instantiate a broad relational representation in one pass, before the value of its constituent computations is known. AdaRelate instead formulates recognition as reliability-anchored sequential hierarchical evidence acquisition. A training-fitted low-order anchor supplies initial class logits. A graph-constrained actor-critic then selects a REGION, CHANNEL, RELATION, or STOP action; only the selected shared expert is evaluated, and its evidence conditions the next decision. A strictly forward accumulator incorporates preceding windows within each trial. Matched single-window comparisons favour AdaRelate over instance-adaptive graphs on four datasets. At six expert calls, three-seed comparisons give gains of 0.54-0.71 percentage points over the strongest alternative router without history. On MPED, a matched three-seed evaluation yields 66.81% Accuracy, against 65.87% for one-shot top-$k$, 65.64% for no-RL routing, and 65.42% for legal random. The original MPED component analysis attributes 7.42 points to the anchor and 6.06 points to forward history. Evidence-nulling diagnostics show that acquired evidence changes subsequent actions and stopping decisions, and four-dataset maps reveal distinct channel, region, and relation allocations. Call-matched stopping controls and held-out-session evaluation further support adaptive evidence acquisition. The results support a hierarchical EEG interface that combines a reliable prediction base with sample-conditioned computation.

---


### 202. [DyNeCo: Dynamics-Guided Predictive Compression of Neural Population Activity](https://arxiv.org/abs/2612.28624)

**<font color=#1a73e8>作者：</font>** Yik San Cheng, Runkai Zhao, Weidong Cai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large-scale calcium imaging reveals the evolving activity of distributed neural populations, yet the resulting high-dimensional recordings are costly to store and model. Under severe compression, the challenge is not simply to preserve prominent or predictable fluorescence patterns, but to retain the information needed to characterize how neural populations evolve. Neural dynamics reflect both field-specific activity and coordinated interactions across distributed populations, where dominant local patterns are not necessarily the most informative for predicting population evolution. We therefore posit that learning how neural states evolve across populations can guide what information survives compression. To this end, we propose a two-stage framework for dynamics-guided predictive neural compression. First, we integrate binary spherical quantization (BSQ) into joint-embedding predictive learning to obtain compact discrete neural representations. We then introduce a structured neural dynamics model that captures field-local spatiotemporal evolution, exchanges predictive summaries across imaging fields, and incorporates visual and behavioral conditions. Crucially, rather than treating the compressed representations as fixed, we jointly fine-tune the encoder through future-state prediction, allowing neural dynamics to guide information preservation within a limited bit budget. Experiments on the MICrONS functional imaging dataset of mouse visual cortex show average relative improvements of 1.41%, 1.15%, and 3.62% in pupil decoding, visual stimulus classification, and neural population activity decoding, respectively, compared with predictive compression without dynamics guidance at matched compression ratios of 32 to 256 times. These results suggest that modeling neural state evolution can improve the information preserved by compact neural representations.

---


### 203. [Policy-Guided Latent Subgoal Learning for Hierarchical Offline Multi-Agent Goal-Conditioned Reinforcement Learning](https://arxiv.org/abs/2612.28626)

**<font color=#1a73e8>作者：</font>** Shiyi Yang, Rongpeng Li, Niannian Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Hierarchical goal-conditioned reinforcement learning (GCRL) methods such as HIQL address long horizons through high-level subgoal selection and low-level action execution. Nevertheless, HIQL-CTDE, a hierarchical extension to offline cooperative multi-agent learning under centralized training with decentralized execution (CTDE), encounters a representation supervision gap: centralized value learning does not supervise the separate local subgoal encoders, whose outputs are detached during hierarchical policy optimization. We propose Policy-Guided Latent Subgoal Learning (PGLS) to connect these components. PGLS combines centralized goal-conditioned advantage-weighted regression with bottom-up low-level policy guidance. During training, a reference policy learned from uncompressed local observation pairs guides the latent-subgoal-conditioned policy to retain action-relevant behavior; execution remains fully decentralized. Experiments across all 45 configurations of the AntMaze and AntSoccer suites in MangoBench show that PGLS substantially improves upon HIQL-CTDE and compares favorably with representative offline multi-agent GCRL baselines.

---


### 204. [TRACE: Temporal Relevance Attribution for Clinical Explanations](https://arxiv.org/abs/2612.28628)

**<font color=#1a73e8>作者：</font>** He-Kai Cheng, Joyce Tzu-Yu Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Irregularly sampled multivariate clinical time series are central to intensive care unit (ICU) risk prediction, yet deployable models must be both highly accurate and faithfully interpretable. Practitioners currently face a sharp trade-off: inherently interpretable architectures often rely on heuristic attention mechanisms without strict faithfulness guarantees, while rigorous post-hoc methods such as Integrated Gradients incur prohibitive computational costs. We introduce Temporal Relevance Attribution for Clinical Explanations (TRACE), a framework that resolves this tension through architecture-attribution co-design, achieving top predictive performance together with single-pass, mathematically exact attribution. TRACE structurally reduces to an affine map for any fixed input, enabling a single backward pass to exactly decompose the prediction logit into signed per-variable, per-timestep contributions with a completeness gap at floating-point round-off; its temporal coefficients are unique, with no reference input or linearization rule to choose. On PhysioNet-2012, PhysioNet-2019, and MIMIC-III, TRACE achieves the best AUROC and AUPRC among interpretable models and the highest AUPRC of all baselines. Under a graded remove-and-retrain evaluation (gROAR) that sweeps retention budgets with trend and equivalence testing, TRACE is the only interpretable model whose ranking beats a random mask at every budget, and perturbation tests without retraining confirm its ranking. Its top-k degradation is comparable to that of Integrated Gradients, yet it runs 49-78x faster and preserves machine-precision faithfulness, with a mean relative completeness gap below 10^-13 in double precision. Together, these results show that predictive accuracy, attribution faithfulness, and computational efficiency need not be traded off in clinical time-series modeling.

---


### 205. [Region-of-Interest Warping for Efficient Semantic Segmentation of Driving Scenes](https://arxiv.org/abs/2612.28637)

**<font color=#1a73e8>作者：</font>** Timo Bartels, Danish Nazir, Jan Piewek 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A deep neural network (DNN) for semantic segmentation classifies each pixel of an input image. Typically, this is done by convolutional neural networks or transformers, which assign to each pixel the same amount of computational effort regardless of its position in the image. However, the spatial distribution of errors of such networks is not uniform across the image as most segmentation errors in automotive data occur close to the horizon. This is due to smaller-sized objects (relatively more object contours) and a more uniform class prior close to the horizon. We exploit this fact and propose a horizon-aligned image transformation as novel image pre-processing method for improved efficiency. We aim at significantly decreasing the computational complexity (FLOPs) of DNNs while roughly keeping performance (mIoU) by warping the input image so that high-error regions (close to the horizon) retain high resolution, while low-error regions are spatially downsampled. Our method can be applied to most semantic segmentation DNN architectures, even without training or fine-tuning on the warped representations, although the latter is an option. We evaluate on various automotive benchmarks, such as Cityscapes, KITTI, and A2D2, and also prove applicability to tasks beyond semantic segmentation, which are panoptic segmentation and object detection. On Cityscapes, at about the same mIoU performance, we decrease the FLOPs for a variety of network topologies (CNNs, transformers) by up to 71%, and increase the frames per second (fps) on an NVIDIA A100 GPU hardware by up to 56%. Our proposed region-of-interest warping method for dense prediction tasks turns out to be more effective than current state-of-the-art pruning, while not excluding its combined usage.

---


### 206. [Spatially Generalizable 3D Human Pose Estimation Using Distributed Streamlined mmWave Radars](https://arxiv.org/abs/2612.28641)

**<font color=#1a73e8>作者：</font>** Qian Li, Lihao Wang, Bo Liang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Millimeter-wave (mmWave) radar offers privacy advantages and robustness to lighting variations for 3D human pose estimation. However, limited spatial generalization and the cost of high-resolution radar hardware hinder its widespread application. To address these challenges, we introduce mmSpaceRig, a synchronized capture system comprising six low-cost 1T3R radars, one 3T4R radar, and five cameras. Using this system, we construct mmSpace, a benchmark containing 619K temporally aligned frames across six human positions, six orientations, and four radar layouts. We further propose mmGeoFuse, a geometry-aware multi-view framework for 3D human pose estimation from 1T3R radar point clouds. Specifically, mmGeoFuse estimates pelvis locations and body poses in each radar's local coordinate system, aligns per-view predictions using known sensor geometry, and refines bone orientations using complementary views and temporal information. Compared with the best-performing 3T4R radar baseline, our six-1T3R configuration reduces absolute MPJPE by 87.6% on unseen positions and 47.7% on unseen orientations. Ablation studies identify explicit geometric fusion as a key contributor to generalization across unseen radar layouts. Moreover, a configuration using only four 1T3R radars matches or outperforms the 3T4R baseline on the evaluated position and orientation tests.

---


### 207. [Video Polygon Annotator A Tool for Key-Frame Polygon Annotation of Video](https://arxiv.org/abs/2612.28642)

**<font color=#1a73e8>作者：</font>** Anubhab Maity, Sushmita Mitra  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The Video Polygon Annotator (VPA) provides a desktop application for manual polygon based video annotation. Users can draw polygons around regions of interest on selected key frames, and VPA generates binary masks and an annotated video from their annotations. The application stores polygon coordinates in JSON files and saves binary masks as PNG images. It runs on Windows without requiring users to install Python and supports annotation tasks across different research domains. This paper presents the annotation workflow, installation procedure, application outputs, current features and scope for future development.

---


### 208. [Safe to Switch: Target-Covered Off-Policy Evaluation via Policy Replacement](https://arxiv.org/abs/2612.28655)

**<font color=#1a73e8>作者：</font>** Yanxiao Zhao, Xiaolin Qin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Offline reinforcement learning enables policy learning from existing data when further interaction is costly or unsafe. However, target occupancy coverage and linear realizability of the target's action values alone do not guarantee sample-efficient off-policy evaluation. We show that target coverage suffices under replacement-policy linear realizability, using safe partial corrections to logged returns. Replacement policies retain a drawn logger action or replace it with a fresh target draw, with arbitrary probabilities across stages, states and drawn actions. At every stage, every replacement policy's action values must be linear on all state-action pairs in known features, with uniform feature and parameter norm bounds. For a fixed target, our estimator achieves error at most $\varepsilon$ with probability at least $1-\delta$ using $\widetilde{O}(C_e H^6 d/\varepsilon^2)$ iid complete trajectories from one unknown fixed Markov logger, without logger probabilities or model oracles. Here $C_e$ bounds target-to-logger occupancy ratios, $H$ is the horizon and $d$ the feature dimension. The sample bound has logarithmic norm dependence and no state or action cardinality factor. Separate families establish strict representation and coverage relaxations: replacement-policy values admit a two-dimensional feature map while all-policy dimension is unbounded, and finite target coverage coexists with infinite mixture coverage. The finite-sample guarantee and both separations are formalized in Lean 4.

---


### 209. [Agents Recognize Source Inconsistency but Rarely Act on It: Decision-Time Mediation for Grounded Resolution](https://arxiv.org/abs/2612.28658)

**<font color=#1a73e8>作者：</font>** Mohan Li, Chengyu Yu, Martin Gjoreski 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agents routinely combine heterogeneous information, including user instructions, external web observations, and agent-maintained state, to make decisions. These sources can disagree in ways that leave no principled basis for privileging one source from the available evidence. Existing work typically assumes a predefined correct source, an authority hierarchy, or an adversarially injected signal; less studied is the broader case where multiple plausible sources support incompatible decision-relevant claims and the conflict remains unresolved at decision time. We term this problem Source Inconsistency (SOIN) and study whether agents can recognize it, how they behave when it remains unresolved, and whether explicit SOIN checking can improve grounded resolution. Across five models and controlled web-agent settings, we find a pronounced recognition--behavior gap: explicit SOIN detection reaches up to 100.00%, yet spontaneous resolution remains low, with agents instead showing systematic, source-dependent commitment. We introduce a training-free, model-agnostic pre-action mechanism that explicitly checks for SOIN and makes the checking result available to downstream mediation. In conflict cases, providing the full checking result raises grounded task success to 62.51--100.00%, reaching 99.13--100.00% for four of the five models, while success on no-conflict cases remains 98.82--100.00% and performance approaches the oracle condition for most models. The same recognition--behavior gap and intervention benefit persist when DOM-derived and visual observations disagree. Taken together, these results establish unresolved source inconsistency as a distinct reliability problem for agents and show that explicit SOIN checking provides a practical bridge from conflict recognition to grounded resolution.

---


### 210. [Reusing Learned Degradation Models via Counter-Degradation Guidance for Diffusion Dehazing](https://arxiv.org/abs/2612.28660)

**<font color=#1a73e8>作者：</font>** Miso Park, Boseok Jang, Bushin Choi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent diffusion-based dehazing methods increasingly rely on learned haze generators to produce realistic training data for real-world restoration. However, once the restoration model has been trained, the degradation model is typically discarded, despite retaining explicit knowledge of how haze affects the diffusion prediction. We revisit this unused knowledge and propose Haze Counter-Degradation Guidance (HazeCDG), a training-free framework that reuses a pretrained haze generator to improve an already trained diffusion restorer at inference time. HazeCDG compares the pretrained haze generator with its frozen backbone at the same diffusion state, so that their prediction difference reveals how the learned haze process locally changes the diffusion prediction. It then constructs a counter-degradation reference by reversing this learned degradation change and guides the restoration prediction toward it while preserving the relative prediction offset between the restoration and degradation models. Across real-world haze benchmarks, HazeCDG substantially reduces residual haze while preserving the perceptual strengths of the original restorer, bringing DiffDehaze into the performance range of recent dedicated dehazing methods. Importantly, these gains are obtained while keeping both the degradation and restoration models frozen; HazeCDG requires no retraining, test-time parameter adaptation, or manually tuned guidance scale. Our results demonstrate that degradation models learned for data synthesis can remain valuable after training as complementary sources of inference-time knowledge for diffusion restoration.

---


### 211. [SpikeRWKV: Efficient Spatiotemporal Representation Learning with Receptance Weighted Key-Value Modeling for Spiking Vision](https://arxiv.org/abs/2612.28671)

**<font color=#1a73e8>作者：</font>** Yusen Qiu, Long Chen, Jiangrong Shen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spiking neural networks (SNNs) offer an energy-efficient backbone for event-based vision, where accurate recognition requires both spatial modeling of scene structure and temporal modeling of how events unfold. Spiking Transformers capture global spatial dependencies through self-attention, yet the dense pairwise query-key interactions of self-attention scale quadratically with the number of spatial tokens, ignore spike sparsity, and leave temporal information to the implicit dynamics of spiking neurons. This calls for a spike-compatible framework that couples efficient global spatial aggregation with explicit temporal modeling. To this end, we propose SpikeRWKV, which performs joint spatiotemporal modeling through weighted key-value (WKV) recurrence over binary spikes. Spatially, bidirectional WKV scans along two orthogonal axes aggregate global context with linear complexity. Along time, the Temporal WKV SCAN with learnable decay carries historical spike activity across timesteps in a recurrent state. Selective Spike Gating then introduces channel competition within each head, so that the aggregated responses are selectively transmitted as binary spikes. Experiments show that SpikeRWKV achieves the best accuracy on CIFAR10-DVS and N-Caltech101, matches or exceeds the strongest baselines on CIFAR-10, CIFAR-100, DVS-Gesture and N-CARS, and reaches the best ImageNet-1K accuracy at its $\sim$16.6M-parameter budget.

---


### 212. [Panode: World Exploration via Incremental Panoramic Node Generation](https://arxiv.org/abs/2612.28675)

**<font color=#1a73e8>作者：</font>** Yajiao Xiong, Youyu Luan, Xiaoyu Zhou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating explorable worlds from a single image is a foundational capability for interactive content creation. Existing methods mostly expand the world through perspective video generation, leading to error accumulation over long-range exploration. To address this, we present Panode, which recasts world exploration as sparse panoramic node generation. Instead of densely sampling frames, we build up the world from a sequence of panoramic nodes, each producing a full 360 observation. At each node, a generative model jointly completes the panoramic RGB and depth, yielding a geometry-consistent omnidirectional observation. The new RGB-D panorama is then lifted into a 3D Gaussian scene and refined via sliding-window optimization over recent nodes. For efficient exploration, we further design an active trajectory planner that chooses the next node by balancing exploration value against motion feasibility. By tightly coupling generation, reconstruction, and planning, Panode progressively expands a single image into a coherent, explorable world. Experiments demonstrate that Panode achieves strong generation quality and exploration efficiency.

---


### 213. [FedLiMuon: Memory-Efficient and Communication-Efficient Federated Muon Algorithms](https://arxiv.org/abs/2612.28684)

**<font color=#1a73e8>作者：</font>** Zijun Ye, Feihu Huang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Muon optimizer, which updates matrix parameters via orthogonalized gradient momentum, has recently surpassed the popular AdamW optimizer in pre-training large matrix-valued models. Meanwhile, its federated variants have been developed to solve distributed large models. However, these existing federated Muon algorithms still suffer from high state memory and high communication complexity in training large models. In the paper, thus, we propose a memory-efficient and communication-efficient federated Muon algorithms (FedLiMuon) algorithm for training large models. Specifically, our FedLiMuon builds on the low-rank compression of momentum to obtain reduce state memory and a bidirectional compressed communication protocol that simultaneously reduces both uplink and downlink communication of momentum from $\mathcal{O}(mn)$ to $\mathcal{O}((m+n)\hat{r})$, where $\hat{r} = \hat{r}_1+\hat{r}_2$, and $\hat{r}_1 \ll \min(m,n)$ and $\hat{r}_2 \ll \min(m,n)$ are target low ranks for the global and local momentum, respectively. Meanwhile, we proposed an accelerated variant of FedLiMuon (FedLiMuon$^+$) based on the momentum-based variance reduced technique. In theory, we provide a solid convergence analysis of our methods. In particular, we prove that for finding an $\varepsilon$-stationary solution of non-convex optimization, our FedLiMuon$^+$ simultaneously has a lower sample complexity of $\mathcal{O}(\varepsilon^{-3})$, a lower communication complexity of $\mathcal{O}((m+n)\hat{r}\varepsilon^{-2})$ and a lower memory of $\mathcal{O}((m+n)\hat{r}_2)$. Extensive experimental results on pre-training CNNs, ViT and NanoGPT validate effectiveness of our methods.

---


### 214. [From Sparse and Missing Labels to Expert-Validated 3D Tumor Masks: An Iterative Semi-Automated Framework for CT](https://arxiv.org/abs/2612.28685)

**<font color=#1a73e8>作者：</font>** Venkata Narayana Bommanaboina, Syed Qasim Gilani, Dmytro Fishman  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate 3D tumor annotations are essential for training deep learning models for medical image segmentation. However, creating these annotations manually is time-consuming and requires radiology expertise. Many publicly available CT datasets also contain only weak annotations, such as lesion markings on key slices, or no lesion labels at all. To address this challenge, we propose a semi-automated human-in-the-loop framework that generates expert-validated 3D tumor annotations with minimal radiologist involvement. To the best of our knowledge, our framework is among the first to address both weakly annotated and completely unlabeled CT datasets within a single annotation pipeline. For weakly annotated datasets, nnInteractive converts 2D lesion markings into initial 3D pseudo-labels. For unlabeled datasets, organ-specific nnU-Net models generate pseudo-labels automatically. Unlike existing approaches that require repeated manual corrections, our framework only requires radiologists to accept or reject the generated annotations. Accepted cases are added to the training dataset to improve the segmentation model, while rejected cases are revisited in later iterations using the updated model. The framework was evaluated on DeepLesion and PanTS, generating 1,014 expert-validated 3D annotations with recorded average review times below one minute per case. Retraining with validated PanTS annotations improved kidney tumor segmentation and downstream performance across both evaluated test sets. However, DeepLesion-derived annotations did not consistently improve liver and pancreas segmentation, highlighting the importance of dataset compatibility. Overall, our framework demonstrates that interactive AI can efficiently generate expert-validated 3D tumor annotations from weakly annotated and unlabeled CT datasets while reducing radiologist effort.

---


### 215. [SIFT: Spatio-Temporal Poisoning Defense for Heterogeneous Federated Learning](https://arxiv.org/abs/2612.28701)

**<font color=#1a73e8>作者：</font>** Jingchun Zhang, Zhuoran Ma, Yang Wei 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Currently, extensive efforts have been made to defend against poisoning attacks in Federated Learning (FL). However, most existing defenses fall short in a more general and practical scenario, i.e., Non-IID FL. The core problem of current defenses lies in the fact that they are inherently incapable of distinguishing the natural drift induced by heterogeneous data distributions from the adversarial perturbations deliberately crafted by attackers. To address this, we propose \sysname, a novel defense framework tailored to Non-IID poisoning attacks from a two-perspective consideration. First, we empirically observe that in contrast to traditional distance or angular metrics, the Wasserstein distance amplifies the disparity between the natural bias introduced by Non-IID data and adversarial perturbations. Therefore, we propose a Wasserstein distance-based distributional alignment strategy to quantify subtle, layer-wise gradient deviations, enabling the identification of malicious perturbations that may be obscured within normal client variability. Second, despite the data heterogeneity of Non-IID FL, the gradient evolution trajectory of benign clients tends to follow a consistent direction over time, whereas malicious clients continue to generate gradients that deviate from the expected trajectory as much as possible to reduce the performance of the global model, leading to relative randomness of gradients. Leveraging this insight, {\sysname} designs an adaptive discriminative gap amplification mechanism, which dynamically calibrates per-client detection thresholds by tracking long-term behavioral biases. Extensive experiments on standard FL benchmarks evaluate the effectiveness of {\sysname}. Specifically, under Non-IID settings, {\sysname} achieves an average TPR of 96.24\% and an average FPR of 2.37\%, significantly outperforming state-of-the-art defenses.

---


### 216. [Certifying Segmentation Performance Gains Under Benchmark Reweighting](https://arxiv.org/abs/2612.28719)

**<font color=#1a73e8>作者：</font>** Trong Cuong Tran, Binh Minh Tran  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A segmentation model can stay ahead of a rival yet lose the performance margin required to justify replacing it. We investigate how changes in the composition of a fixed benchmark affect comparisons based on pooled mean intersection over union. We distinguish changes in the relative frequencies of recorded groups from changes in the observations representing each group. Across the Cityscapes, MUSES and Foggy Driving datasets, allowing one observation to carry twice the weight of another permitted 40 of 135 pairwise rankings to reverse. Preserving the original group proportions still permitted 39 of these reversals, whereas changing only group weights permitted six. We bound the difference between the two pooled scores under a common reweighting. We show how to reuse a verified bound across weight ratios and characterise the limits of retuning it. At a twofold cap, search and competing proofs left 35 of 631 eligible claims open. The paired bound resolved 28 of these across 21 model pairs. In a retrospective comparison, only the paired bound established a quarter-point gain on all three matched Cityscapes fits. In a separate five-seed test fixed before training, counterexamples alone ruled out replacement. These decisions concern fixed predictions on recorded observations. They show how the required gain and the choice of admissible weights affect whether a replacement can be justified.

---


### 217. [High-Fidelity Dynamic 3D Reconstruction with Persistent Topology and Dense Correspondence](https://arxiv.org/abs/2612.28722)

**<font color=#1a73e8>作者：</font>** Laura Neschen, Aymen Merrouche, Stefanie Wuhrer 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present ShapeFlow, a method for high-fidelity reconstruction of arbitrary deforming objects, ensuring persistent topology and dense temporal correspondences. Existing methods face different limitations: mesh deformation models typically rely on a predefined template, while neural 4D representations do not necessarily preserve consistent surface topology over time. To address these limitations, we introduce a new 4D representation that combines implicit, explicit and sparse elements. Given temporal observations of visual data, ShapeFlow represents the dynamic object as an implicit canonical shape and an explicit as-rigid-as-possible deformation model. Implicit and explicit geometry are linked through differentiable mesh extraction. This allows to simultaneously model geometry of arbitrary objects and extract dense correspondences over time. A sparse grid structure ensures efficient processing and mesh extraction at high resolution. The output is a high-fidelity deforming mesh with persistent surface topology, which benefits many downstream applications such as texture transfer or animation. Experiments demonstrate that ShapeFlow outperforms state-of-the-art correspondence methods, and performs on par with strong baselines for dynamic 3D reconstruction, while offering the advantage of producing a persistent topology.

---


### 218. [Bridging Scene Generation and Reconstruction through Anchor-Guided Correspondences](https://arxiv.org/abs/2612.28724)

**<font color=#1a73e8>作者：</font>** Jinshen Zhang, Tianhao Zhao, Hang Long 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering a 3D scene from a single image requires both faithful reconstruction of visible surfaces and plausible synthesis of occluded regions. However, coupling reconstruction with 3D generation is hindered by a coordinate mismatch between camera-centric and canonical object spaces. We present PAGE (Perception-Anchored Generation), a unified framework that bridges these two paradigms via continuous 3D spatial anchors. Using image patches as a shared reference, Patch Anchoring predicts 3D anchors that localize reconstruction features within the generator's frame. Anchor-Field Cross-Attention then conditions synthesis on these anchored features using spatial attention biases derived from anchor voxel distances. Explicit geometric supervision constrains both anchor positions and patch-voxel correspondences; crucially, this differentiable spatial coupling enables generative objectives to supervise the reconstruction backbone, imparting holistic structural priors that complement visible surface supervision. On 3D-FRONT, PAGE surpasses prior methods in geometry and appearance, generalizes to real-world scenes, and improves reconstruction accuracy over VGGT across diverse datasets. The learned correspondences further enable 3D instance segmentation, appearance and material editing, and physical simulation.

---


### 219. [Street to Earth: Image Geo-localization with Earth Embedding Fields](https://arxiv.org/abs/2612.28734)

**<font color=#1a73e8>作者：</font>** Zichao Zeng, Junyuan Liu, Xinglei Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image geo-localization is commonly formulated as retrieval against geo-referenced ground-level images, aerial imagery, or rendered maps. However, such reference galleries can be costly to collect, store, update, and scale to dense geographic coverage. Recent Earth observation foundation models offer a simpler reference source: broadly available satellite observations are transformed into location-indexed, compact, precomputed embedding fields which are easy to update and rich in natural and built-environment semantics. We formulate Street-view to Earth-embedding Geo-Localization (S2EGL), a task setting that localizes street-view images against dense Earth embedding fields. To support systematic evaluation, we align multi-city street-view data with several Earth embedding sources and design approaches for both labeled-gallery retrieval and dense city-scale search. We further benchmark combinations of visual foundation models and Earth embeddings under a unified cross-representation alignment framework. As a lightweight spatial baseline for this setting, we introduce Spatial Earth-Embedding Kernel (SEEK), which aggregates center and neighboring Earth embeddings with shared kernel weights to address local spatial mismatch. Within-city experiments across multiple visual encoders and Earth embedding models establish S2EGL baselines and show consistent retrieval gains from local Earth embedding structure. Compared with higher-dimensional reference descriptors, low-dimensional Earth descriptors reduce storage by up to 132 times and speed up exact search by up to 66 times.

---


### 220. [When Segmentation Shapes Explanation: A Preliminary Study of LIME Reliability in Administrative Document Image Classification](https://arxiv.org/abs/2612.28747)

**<font color=#1a73e8>作者：</font>** Quentin Telnoff, Emanuela Boros, Mickael Coustaty 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Local post-hoc explanations are widely used to interpret deep document classifiers, yet their reliability depends on design choices rarely examined jointly. We present a controlled empirical study of LIME on RVL-CDIP using a ResNet-50 classifier, investigating segmentation, masking baseline, distance function, kernel width, model output, and perturbation budget. We evaluate explanations through consistency, correctness, and local fidelity properties. Segmentation strongly affects stability by defining the interpretable representation and its dimensionality, while the perturbation budget governs the variability of surrogate estimates. Coarse grids and OCR-based representations achieve stable explanations with fewer perturbations than finer superpixel or hybrid segmentations. OCR-derived regions additionally align with document text, although their observed advantage partly reflects lower dimensionality rather than semantic structure alone. Our findings highlight interactions between representation, sampling, and locality, providing practical guidance for configuring LIME for document images.

---


### 221. [When Do Pathwise Policy Gradients Beat REINFORCE? Smoothing and Support in World Models and Simulators](https://arxiv.org/abs/2612.28750)

**<font color=#1a73e8>作者：</font>** Jie Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A policy gradient inside a model -- an exact simulator or a learned world model -- can be computed pathwise, by differentiating returns through the model (first order, FO), or from sampled returns via a score-function estimator such as REINFORCE or PPO (zeroth order, ZO). Practice has switched between the two without a mechanistic account: Dreamer moved from pathwise gradients (V1, and V2 on continuous control) to REINFORCE (V3), while imitation trackers require different reference mechanisms by estimator (PPO needs resets to reference states; differentiable physics needs demonstration replay). We argue that the estimator matters less than two problem properties: how the objective is smoothed, and where the optimizer has support. We establish three results. (1) An imperfect reference creates a spurious local maximum beyond a scale-free threshold; sufficient exploration noise removes it, and since noisy FO and ZO have identical expected gradients at every noise level, noise -- not the estimator -- decides escape, while a mass rule decides which peak wins. (2) A regression world model also smooths the dynamics, but only within its data coverage, and this limit binds both estimators. (3) ZO needs start states near the solution at a cost exponential in task length, whereas FO needs short rollouts anchored near the reference. Pre-registered tests on a 22-parameter pendulum and a 1D contact wall confirm these predictions, and ablations on low-dimensional sparse-reward control tasks agree with them.

---


### 222. [AnySole: Visual-Tactile Human Motion Reconstruction under Visual Failure](https://arxiv.org/abs/2612.28751)

**<font color=#1a73e8>作者：</font>** Yuxuan Fang, Zhe Li, Shengyu Fang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human motion is driven by continuous physical interaction between the body and the environment. Monocular vision struggles to observe this process when the body is occluded, leaves the field of view, or the video is interrupted, whereas wearable multimodal plantar sensors continuously record foot-ground contact and foot inertial information; how to keep recovering human motion as vision degrades and is eventually lost, however, still lacks systematic study. We present AnySole, a visual-tactile human motion reconstruction framework for visual failure. AnySole builds a unified motion representation with modality-specific encoding and shared motion decoding. Through modality-combination pre-training and visual-degradation-aware adaptation, the model fuses both modalities when vision is reliable, compensates for missing motion evidence with touch when vision degrades, and recovers body pose from plantar signals alone when vision is completely lost, while an independent tactile-inertial branch recovers the root trajectory. On newly collected synchronized monocular video, plantar signals and motion capture data, we evaluate AnySole under lower-body occlusion, scene occlusion and temporal dropout. AnySole improves motion reconstruction under visual degradation by exploiting touch, and continues to recover human pose and trajectory when vision is completely lost.

---


### 223. [Brain-Guided Personalized Calibration for EEG-to-Image Retrieval Beyond Encoder Adaptation](https://arxiv.org/abs/2612.28754)

**<font color=#1a73e8>作者：</font>** Kilichbek Haydarov, Xuhui Liu, Yuqian Fu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> EEG-to-image retrieval encoders generalise poorly to unseen subjects, which motivates calibrating the encoder to each new subject, the user, with labelled recordings or unlabelled test-time adaptation. We show that such calibration leaves a systematic retrieval bias, as the user's predictions remain concentrated on a small set of gallery images, known as hubs. These hubs are partly specific to the user and stable across recording sessions. The bias they cause persists after fine-tuning, and averaging more repeated EEG responses makes the errors more systematic. To address this residual bias, we introduce Brain-Guided Personalized Calibration (BrainPC), which takes a short unlabelled recording of the user, made before use, as the bank of an existing hubness correction. BrainPC estimates a penalty for each gallery image from the user's own responses, so that each query is then scored on its own, without updating the encoder. On THINGS-EEG2, BrainPC improves each of 13 EEG encoders, including the five most recent published ones. With 627 labels, it adds 2.5 to 2.7 points of top-1 accuracy, 17 to 21% more, on top of every encoder calibration chosen without test data, from a linear head to full fine-tuning. Its gain grows with the label budget, reaching 8.5 points on four encoders fully fine-tuned on all the user's labels, so that half the labelled data with BrainPC outperforms all of it without. Transductive corrections fitted on the test batch gain more when that batch is balanced or well averaged, as on the benchmark, but BrainPC needs no batch and its gain does not depend on one. BrainPC also improves fMRI retrieval for all eight people in NSD.

---


### 224. [Order-Invariant Online Learning Forces an Exponential Family](https://arxiv.org/abs/2612.28764)

**<font color=#1a73e8>作者：</font>** Thomas L. Lee, William Toner  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In machine learning, one of the main remaining challenges is how to learn sequentially. When data is exchangeable, the order in which it arrives carries no information, so an ideal online learner should reach the same state whatever the data ordering. We ask when online natural-gradient descent, a common method for online learning, has this property. Treating each update as a flow, the effect of swapping two observations is measured by a Lie bracket, and order invariance means that these brackets vanish. We show that this happens if and only if the model is an exponential family and the learning rate after $\nu$ observations is $1/(\nu+d)$. The update is then the conjugate Bayesian update: a running average of the sufficient statistic. With a constant learning rate, natural-gradient descent is order dependent for every model. We also prove a more general result: for any preconditioner, if a gradient learner is order-invariant then its loss has the same form as an exponential family log-likelihood. Order invariance therefore requires that the features through which the data enter the loss are fixed in advance; they cannot be learned by the same updates.

---


### 225. [MosaicPFN: Behavioral Operator Tables for Agent World Modeling](https://arxiv.org/abs/2612.28765)

**<font color=#1a73e8>作者：</font>** Hongjun Xu, Jiaxin Bai  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Interactive agents need environment models that predict how actions change a partially observed world, infer the rule governing each object, and reuse those rules in new layouts. A program can explain interactions in one layout without separating each object's rule from its connections to other objects. When states, inputs, and outputs are finite, we can express the local rule as an equivalent lookup table indexed by the object's current state and input. Inferring the rule then amounts to predicting the missing rows of this behavioral operator table from a partial trace. We introduce MosaicPFN (Mechanism-Oriented System Analysis and In-Context Composition), a prior-data fitted network pretrained on synthetic systems of interacting objects. In one forward pass, the frozen network predicts missing observations and table rows while inferring which objects influence one another and which table each object follows. Across 16 forward benchmark cells, MosaicPFN-M far outperforms external baselines, with a mean negative log-likelihood of 0.3749 versus 1.0070 for the strongest external learned baseline. In a four-domain transfer test, filling a designated blank with a table inferred from another layout improves target-object prediction for MosaicPFN-M in every domain. The largest gains over a mismatched source occur in Aliased Physics and Synthetic Autumn.

---


### 226. [Pine Voice 1.0: Real-Time Reasoning for Complex Tasks](https://arxiv.org/abs/2612.28768)

**<font color=#1a73e8>作者：</font>** Hao Fu, Rui Jin, Arvin Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Complex spoken tasks require agents to reason about goals, constraints, and actions while keeping the conversation moving. We present Pine Voice 1.0, a deployed voice agent powered by Pine Live-R1, a model that adaptively interleaves reasoning, spoken responses, tool calls, and speech control. By choosing the order and length of these chunks, the model reasons toward the next conversational decision without waiting to resolve the entire task. This design enables a balance between reasoning and responsiveness. We also introduce pine-negotiate, a benchmark crafted from real-world negotiation cases and evaluated by task success. Pine Voice achieves 85.2% accuracy, exceeding the strongest evaluated baseline by 9.6 percentage points, with a median latency of 0.75 seconds to first audio. It also achieves an 87.3% pass rate on $\tau$-voice 1.0. This report presents the technical details of Pine Live-R1 and how it supports production-ready real-time voice agents.

---


### 227. [Fact-Checking in Türkiye: A Large-Scale Computational Analysis of Institutional Practices and Content](https://arxiv.org/abs/2612.28775)

**<font color=#1a73e8>作者：</font>** Enes Altuncu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Fact-checking is an increasingly prominent public-interest practice, yet systematic evidence on the content and practices of fact-checkers remains limited. This study examines the Turkish fact-checking ecosystem by comparing signatories of the International Fact-Checking Network (IFCN), non-signatories, and the state-run Centre for Countering Disinformation (DMM), with English-language IFCN and/or EFCSN members as a reference group, using 136,688 claim-level records (18,576 of them Turkish). Combining metadata analysis with full-text natural language processing, including manually validated multilingual claim matching and cross-lingual topic modelling, it examines publication patterns, verdicts, claim overlap, topics, actors, language, tone, and verification depth, and whether group differences persist after accounting for topic and year. The two Turkish independent groups share broadly similar agendas but differ in their verdict practices: non-signatories classify 98% of substantively labelled claims as false, whereas among IFCN signatories misleading verdicts account for 39% of ratings, largely driven by Teyit. Organisations generally agree on whether to reject matched claims, but this largely reflects the prevalence of rejected claims, and they differ more often in the verdict category. The DMM stands apart through brief refutations, uniformly false verdicts, and a narrower, less diverse topical agenda. Claim overlap is limited, while the Turkish independent groups respond rapidly to major domestic events such as the Kahramanmaras earthquakes and the 2023 general elections. Most contrasts remain similar after adjustment for topic and year, although differences in readability and tone are not consistent within groups. Given the small number of organisations per Turkish group, the findings are descriptive and do not establish causal effects of IFCN membership or institutional type.

---


### 228. [Optimization subject to Approachability](https://arxiv.org/abs/2612.28776)

**<font color=#1a73e8>作者：</font>** Alireza AmaniHamedani, Neil Walton  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We consider a repeated game with vector payoffs where one player aims to minimize a convex function of the long-run average payoff while approaching a feasible target set. Given the adversarial nature of the optimization, the best the player can achieve is the optimal approachable level of the objective. We call this problem optimization subject to approachability.
We combine online learning with scalar zero-sum games to guarantee asymptotic optimality without knowing this level in advance. For a smooth objective without constraints, a gradient method bounds objective excess by $O((\log T)/T)$ with exact scalar responses. With smooth objectives and constraints, combining two gradient rules at different penalty levels bounds objective excess and constraint violation by $O(\sqrt{\log(T)/T})$, which is optimal up to a $\sqrt{\log (T)}$ factor These results reformulate Blackwell's classical theory of set approachability as an optimization problem to find the optimal approachable level.

---


### 229. [Weights Aren not Enough: Weight-Space LoRA Backdoor Detection Measures Training Distribution, Not Backdoors](https://arxiv.org/abs/2612.28778)

**<font color=#1a73e8>作者：</font>** Srivathsa H. Honyal, Pranav M Pawar, Mithun Mukherjee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Public hubs such as Hugging Face host numerous low-rank adaptation (LoRA) adapters from unverified sources, raising security concerns. Backdoored adapters behave normally until a hidden trigger appears, producing an attacker-selected output. Weight-space detectors identify such adapters without executing them. The detector we audit achieves an area under the receiver operating characteristic curve (AUC) of 1.00 with zero false positives across three base models. However, its benchmark does not verify whether the backdoors actually work. We reproduce the poisoning procedure at a higher poison rate, train 400 adapters, and evaluate their behavior on triggered prompts. Only 60 (15%) exhibit reliable backdoor behavior. Although the detector flags 280 adapters (70%), it identifies only 24 of the 60 working backdoors (40%), suggesting that its scores reflect training intensity rather than backdoor functionality. We further evaluate two detector-agnostic attacks. Distributing updates across all layers reduces detection from 100% to 21% while preserving backdoor functionality. Training on datasets matching the defender's clean adapters results in zero detections among 52 working backdoors, requiring knowledge of only two of eight datasets. All corresponding scores remain below the published detection thresholds. Attack-specific detectors achieve perfect separation, indicating that discriminative information remains in the weights. The limitation lies in the decision rule, which identifies updates that are spikier than clean ones. Examining all layers detects the distributed attack without false positives but fails against the data-matched attack. These findings demonstrate that perfect weight-space detection scores may reflect benchmark characteristics rather than actual backdoor functionality, emphasizing the need for behavioral validation of adapter security.

---


### 230. [Beyond Binary Selection: Fuzzy Granular Routing for Audio-Visual Test-Time Adaptation](https://arxiv.org/abs/2612.28781)

**<font color=#1a73e8>作者：</font>** Yuanpeng He, Lijian Li, Chung-ju Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In audio-visual test-time adaptation, a model can assign high confidence to a prediction driven by a corrupted modality. Minimizing entropy can reinforce that error, while discarding every uncertain prediction wastes information about the distribution of classes in a batch. We propose Fuzzy Granular Routing (FGR), a source-free method that uses agreement between weakly and strongly augmented views to decide how each unlabeled example contributes to adaptation. Reliable examples guide evidential alignment, moderately reliable ones receive gentle entropy sharpening, and uncertain ones encourage diversity across the batch. An inverse-risk controller balances these objectives online, while a trust floor restores the source parameters and suspends further updates when reliable examples remain scarce. FGR adapts only the query, key, and value projections of the first fusion block, about 1.1% of the backbone, and leaves the inference graph unchanged. On Kinetics50-C and VGGSound-C, FGR outperforms READ across all 15 video corruptions on each benchmark. When both modalities degrade together on Kinetics50-C, FGR raises mean accuracy from 11.8% to 20.3% across twelve combinations of video noise and recorded environmental sounds.

---


### 231. [Black-Box Parameter Recovery of Multilayer Transformers in FP16: Attack on Pythia-14M](https://arxiv.org/abs/2612.28787)

**<font color=#1a73e8>作者：</font>** Jiaqi Zheng, Shi Tang, Zirui Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We demonstrate end-to-end black-box parameter extraction of a pretrained multilayer Transformer under native FP16 inference. Our attack requires only continuous input embeddings and the corresponding residual outputs before the final LayerNorm. To overcome FP16 rounding errors, we introduce zero-carrier and asymmetric-scale probing to isolate attention signals and reconstruct intermediate hidden states. We further exploit the even--odd decomposition of GELU to recover feed-forward parameters. Using $408,640$ query sequences on Pythia-14M, we recover the exact six-layer ordering, correctly assign all $24$ attention heads, and match $94.89%$ of feed-forward neurons with both input and output cosine similarities above $0.95$. The recovered model achieves a relative residual error of only $0.866%$ on held-out random embeddings.

---


### 232. [Prediction of SLA Violation and Resolution Time in ITSM: Multi-Task Learning and Time Binning](https://arxiv.org/abs/2612.28790)

**<font color=#1a73e8>作者：</font>** Ranya El Hadri, Daniel Beqaj, Ali Ait-Bachir  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> ITSM tickets contain heterogeneous information combining textual, categorical, and numerical data. In this study, we investigate the use of real data to predict SLA violations and ticket resolution time of tickets. We adapt the MMoTE multi-task model to our use case and combine it with Dual Embedding Architecture, then we study the impact of time binning to time predection. Finally we evaluate the proposed approach on two real-world datasets from our ITSM platform. Results show that the model achieves Weighted F1 scores of 0.77 and 0.78 for SLA violation prediction. While exact resolution-time regression remains difficult, reformulating resolution time as a three-class classification problem provides more stable results, achieving Weighted F1 scores of 0.73 and 0.70 in the final architecture comparison. Overall, the results demonstrate the potential of combining semantic and structured features with operationally relevant prediction objectives for ITSM ticket prediction.

---


### 233. [Discourse-Level Watermarking using Rhetorical Structure Theory](https://arxiv.org/abs/2612.28797)

**<font color=#1a73e8>作者：</font>** Charlie McMichael, Dmitri Roussinov, Serge Sharoff  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) generated text is increasingly difficult to distinguish from human writing. However, many existing text watermarking schemes remain vulnerable to paraphrasing and other meaning-preserving transformations. To address this limitation, we propose, to the best of our knowledge, the first discourse-level watermarking framework grounded in Rhetorical Structure Theory (RST). Rather than relying on lexical choices, our approach exploits rhetorical relations and their hierarchical organisation as a carrier of watermarking signals.
We realise the approach as a prompt-based, black-box pipeline that requires no access to model internals and can be applied to off-the-shelf LLMs. We evaluate its effectiveness and robustness across multiple datasets and text generation settings. Experimental results demonstrate competitive detection performance prior to paraphrasing, with true positive rates of 97-99% at a false positive rate of 1%. Compared with PostMark, a strong black-box watermarking baseline, our approach improves robustness to paraphrasing by approximately 15 percentage points overall and 18 percentage points on the OpenGen dataset, without materially degrading output quality.
These findings identify discourse structure as a promising and largely unexplored dimension of text watermarking, opening new opportunities for reliable provenance verification of LLM-generated content in settings where rewriting is expected.

---


### 234. [AffectEdit: What Should an Affective Image Editing Metric Measure?](https://arxiv.org/abs/2612.28798)

**<font color=#1a73e8>作者：</font>** Kilichbek Haydarov, Digbalay Bose, Sanjoy Chowdhury 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image editors can now change the emotion an image conveys, yet it is unclear whether the metrics that score such affective edits agree with human judgments. We collect AffectEdit, 1,406 edits from five editing models, each rated by about five human raters for how well it conveys the target emotion while keeping the scene. Measured on these ratings and on two control sets, every metric we examine from the affective-editing literature favours one of two failing edits, a content swap that replaces the scene or an identity edit that changes nothing, and even a published composite that adds a scene term to its emotion term ranks replaced scenes among its best edits. We trace these errors to how the scene is measured and how the two terms are combined. A controlled comparison shows that a scene measure that compares what the two images depict must gate the emotion score rather than be added to it, and the rule holds with each of the three emotion classifiers we tried. Our training-free instance of the rule, Perceived Affective Edit Fidelity (PAEF), rejects both kinds of failing edit and agrees with human judgments better than every metric we examine from the affective-editing literature, also on a held-out wave of edits that played no part in its design. Multimodal judges agree more closely still, but at many times the cost, and most of those we probed separate content swaps less well, so PAEF suits screening edits in bulk. We will release the benchmark, the ratings and our code upon acceptance.

---


### 235. [Flow-Lag: Sensitivity-Aware Primal-Dual Optimization for Safe Flow Policies](https://arxiv.org/abs/2612.28806)

**<font color=#1a73e8>作者：</font>** Xuefeng Wang, Xinyi Tang, Lei Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Flow-based policies can represent expressive action distributions and have recently shown strong performance in reinforcement learning. However, enforcing safety constraints for flow-based policies remains challenging. Most flow-policy optimization methods optimize surrogate objectives defined over the internal flow process, such as flow-matching or path-space objectives, rather than the deployed endpoint policy directly. This creates a surrogate-endpoint mismatch in which the policy is optimized using surrogate objectives, while safety is ultimately determined by the endpoint actions executed in the environment. We show that this mismatch can substantially weaken safety correction in primal-dual reinforcement learning. Specifically, increasing the Lagrange multiplier can induce substantial changes in the flow policy while yielding only limited reductions in cost. To address this issue, we propose Flow-Lag, a sensitivity-aware primal-dual framework that propagates endpoint cost information through the flow dynamics to measure the safety response of the actual policy update. Flow-Lag uses this response to adapt the multiplier and calibrate the policy update, directly linking primal-dual correction to its endpoint effect. Across Safety-Gymnasium navigation and velocity-constrained Safe MuJoCo benchmarks, Flow-Lag achieves improved reward-safety performance over representative flow-based and conventional safe RL baselines.

---


### 236. [Discovering internal states for multi-scale constitutive modelling of granular materials](https://arxiv.org/abs/2612.28812)

**<font color=#1a73e8>作者：</font>** Yi Zhu, Su Chen, Xiaojun Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Constitutive modelling of soils remains a fundamental challenge in geomechanics, largely owing to the difficulty of linking evolving microstructures to macroscopic observations and identifying the underlying internal state and its evolution laws. To bridge this gap, we propose a new paradigm for data- and physics-driven cross-scale constitutive modelling, termed Granular Contact-Graph Latent Evolution (GraCoLE), integrating graph neural networks, symbolic regression and continuum thermodynamics. GraCoLE learns low-dimensional internal variables from particle contact graphs generated by discrete element simulations and jointly discovers their evolution laws and explicit free-energy functions. By separating constitutive discovery from material calibration, particle-scale structural information is embedded in constitutive equations that can subsequently be calibrated using macroscopic measurements alone. Application to Karlsruhe fine sand reveals that six internal variables suffice to represent the internal-state evolution in each of the investigated drained and undrained models, capturing recoverable and cumulative state changes while exhibiting distinct mechanical roles. The resulting models accurately predict stress responses under diverse loading conditions. Finite-element implementation further demonstrates their effectiveness in homogeneous and nonuniform boundary-value problems, reproducing measured specimen responses and yielding load-settlement behaviour and strain fields comparable to those of SANISAND. GraCoLE extends the role of artificial intelligence from learning macroscopic material responses to discovering their underlying constitutive laws, opening a new avenue for connecting particle-scale structural evolution with engineering-scale mechanical prediction.

---


### 237. [Pushing the Limits of Compression: Sub-1-Bit Conformer via Variable-Rank Binary Decomposition](https://arxiv.org/abs/2612.28813)

**<font color=#1a73e8>作者：</font>** Jinsu Yeo, Banseok Lee, Youngmin Kim  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> While Conformer-Transducers offer state-of-the-art ASR performance, their excessive memory footprints create a bottleneck for on-device deployment. Conventional integer quantization is fundamentally constrained by a discrete grid, imposing a structural lower bound of 1 bit per parameter. To address this challenge, we propose LittleASR, a mixed-precision framework based on variable-rank binary decomposition. Guided by a gradient-aware sensitivity metric, LittleASR identifies and compresses non-critical layers to the sub-1-bit regime, pushing the limits of compression beyond the boundaries of standard quantization while maintaining a favorable trade-off between extreme memory reduction and recognition accuracy.

---


### 238. [Denoising Lévy Scores for Generative Modeling](https://arxiv.org/abs/2612.28815)

**<font color=#1a73e8>作者：</font>** Chengyu Liu, Zheyuan Lai, Yuanfei Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce the Gaussian--Lévy Score Model (GLSM), a framework for Lévy-driven sampling in score-based generative modeling under a fixed function-evaluation budget. Lévy jumps enable long-range transitions between separated regions, offering an alternative to Brownian Langevin relaxation at each noise level. Unlike existing Lévy-based generative models, which introduce jumps through non-Gaussian forward noising, we retain Gaussian perturbations and introduce Lévy Langevin correctors (LLCs) only at sampling step. These correctors depend only on the Lévy score, a nonlocal analogue of the Stein score. We develop denoising Lévy score matching (DLSM) by perturbing the data with different levels of Gaussian noise and jointly estimating the corresponding Lévy scores. On synthetic multimodal and heavy-tailed target distributions, our method achieves up to a $9.4\times$ reduction in $W_1$ error relative to Brownian samplers at matched NFEs. At matched low-NFE budgets, our method achieves lower FID than Brownian samplers on CIFAR-10, CelebA-64, and CIFAR-10-LT; on CIFAR-10-LT, it also reproduces the long-tailed class distribution more accurately.

---


### 239. [ARGO: A Regional-Global Joint Method for Region-Flexible Weather Forecasting](https://arxiv.org/abs/2612.28822)

**<font color=#1a73e8>作者：</font>** Yifei Ding, Jindong Tian, Ronghui Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Regional weather forecasting is crucial for many domains such as transportation, energy and disaster prevention. Existing data-driven methods typically perform global forecasting directly or build weather forecasting systems tailored to specific regions. However these paradigms present two key limitations: (1) generalization across regions with different geographical locations and spatial extents, and (2) filtering relevant global information to guide regional prediction. To address these challenges, we propose ARGO, a regional--global joint method for region-flexible weather forecasting. To support regions with varying locations and spatial extents, ARGO combines Geo-aware Position Encoding (GaPE), random regional sampling, and an auxiliary alignment loss to learn transferable forecasting patterns and compatible geographical representations. To filter global information, a Global Token Router (GTR) selects relevant nearby and remote tokens while retaining broad global context, followed by latent-space cross-attention for regional--global fusion. Experiments at 0.25° resolution show that ARGO outperforms state-of-the-art baselines in regional forecasting and generalizes across different regions without retraining from scratch.

---


### 240. [SkillZip Pro Max: Bridging the Last Gap from Skill Compression to Real Billing Cost Savings for Self-Evolving Agents](https://arxiv.org/abs/2612.28833)

**<font color=#1a73e8>作者：</font>** Xiaofan Bai, Shixin Li, Chao Liu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Self-evolving agents accumulate lessons and exceptions in reusable skills. SkillZip compresses repeated instructions within a skill, and SkillZip Pro extends this approach to progressively loaded file bundles while preserving loading paths and public entries. However, fewer tokens do not always mean less real billing cost. To turn these token reductions into serving cost savings, a compiler must also preserve input that the inference cache can reuse. We introduce SkillZip Pro MAX, which extends SkillZip Pro by accounting for cache reuse when choosing how to compress and organize skill files. For each option that preserves the skill's requirements, it tokenizes complete requests and calculates the total cost of building the files and processing their inputs, charging cached and uncached tokens separately. Instructions shared by private branches are moved to a common prefix, allowing requests that use different branches to reuse cached computation. For continual compression, as skills evolve, updates are applied immediately to the skills. The system recompresses these files only when the expected savings on future requests outweigh the cost of recompression and the extra cost of processing previously cached tokens again.

---


### 241. [Optimal continual learning, revisited: a machine-checked audit of Optimal Continual Learning has Perfect Memory and is NP-hard, and what it means in practice](https://arxiv.org/abs/2612.28835)

**<font color=#1a73e8>作者：</font>** Jeremias Knoblauch, Tom Diethe  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We formalised the definitions and results of our ICML 2020 paper in Lean 4 with Mathlib and checked every proof. Under the paper's Definition 5, an optimal continual learning (CL) algorithm exists if and only if the tasks' solution sets have the finite intersection property. As a result, the hardness results (Lemma 2, Theorem 1, Corollary 1, Example 1) are vacuous or trivial. Independently, the memory results (Theorem 2, Corollary 2) are false: we give a counterexample in which an optimal algorithm exists. Under a natural repair, weak optimality, we prove that both claims of the title hold for an expressive task class (Boolean clauses): every weakly optimal algorithm decides SAT, and every one needs 2n-O(n) bits of state. Both claims fail for structured classes such as intervals. The practical message is that the computational hardness of optimal CL is inherited from the offline multi-task problem, while the real price of learning sequentially is memory. How much memory is needed depends on the structure of the family of feasible sets, not on the number of tasks.

---


### 242. [Checkpoint accuracy is insufficient for deployable AI virtual sensing](https://arxiv.org/abs/2612.28839)

**<font color=#1a73e8>作者：</font>** Jason Yoo, William Howes, Subhankar Sarkar 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural-operator virtual sensors reconstruct fields where instrumentation is sparse or inaccessible, but predictive accuracy is reported at checkpoint level whereas deployment is realized through an execution path. Holding learned weights fixed, we vary precision, backend and runtime configuration across four operator families on an NVIDIA Jetson Orin Nano and a heat-exchanger virtual sensor. At a Darcy workload, the lowest-power path consumes four times the energy per field of a faster path. Half precision reduces cost for some paths, blocks others, and can return partly non-finite fields without an exception. Only one family completes the unmodified ONNX-to-TensorRT route. One allocator setting moves the heat-exchanger sensor from 61 to 286-408 ms. An exact real-valued Fourier reformulation preserves the learned mapping, opens a previously inaccessible compiled path and runs 1.23x faster than TorchScript. Deployability must therefore be established for the runtime path, not inferred from checkpoint accuracy alone.

---


### 243. [Decoupled in Time, Aligned in Space: Geometric Alignment for Temporally Heterogeneous Federated Continual Learning](https://arxiv.org/abs/2612.28849)

**<font color=#1a73e8>作者：</font>** Haoyuan Li, Zheng Wang, Mathias Funk 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated Continual Learning (FCL) extends federated learning to evolving local data streams, but existing methods largely assume comparable task progression across clients. In realistic edge environments, heterogeneous task workloads cause clients to advance through continual learning at different rates, producing persistent temporal misalignment across learning states. This misalignment biases global aggregation and progressively distorts previously accumulated knowledge. We formalize this problem as temporal heterogeneity and propose TARDIS (Temporal-Anchored Representation Alignment for Drift-Inhibiting Stabilization). TARDIS progressively constructs a global Equiangular Tight Frame (ETF) as continual knowledge expands, providing shared geometric anchors that maintain representational consistency across heterogeneous client states. Extensive experiments on four continual-learning benchmarks show that TARDIS consistently outperforms representative FCL baselines under both Task-IL and Class-IL settings, with particularly strong gains in global-class prediction and knowledge retention.

---


### 244. [TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents](https://arxiv.org/abs/2612.28863)

**<font color=#1a73e8>作者：</font>** Hengjie Zhu, Yongxin Wang, Dayan Wu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Modern software and terminal agents are post-trained and evaluated inside uniform "greenhouse" containers with permissive defaults, creating a structural train-inference environment mismatch that hides whether models can genuinely adapt to heterogeneous hosts. We introduce TwinEnv-Bench, a counterfactual benchmark of 93 scripting, systems, and data-engineering tasks paired across baseline and single-variable shifted Linux sandboxes under identical explicit-contract prompts, workspaces, and host-isolated verifiers, contrasting error-surfacing interactive-exposed shifts against sample-silent yet host-discoverable deployment-latent shifts. Across nine frontier models and 5,022 paired trajectories, 99.0% baseline competence collapses to 48.3% End-to-End Target Pass@1 and 33.6% strict three-run reliability with zero reverse transitions, as failing latent runs exit prematurely at baseline effort while 57.0% of probed failures still fail to translate observed host constraints into boundary-safe code. Crucially, while task-agnostic pre-flight system prompts lift latent accuracy by up to 29.5 percentage points across all nine models, our causal controls and external-scaffold evaluations show that harness-level prompting is a brittle workaround rather than a solution: it imposes +62% to +149% blanket token overhead, degrades strong models on exposed shifts by -11.7 points, breaks under scaffold-induced probe suppression in external harnesses, and still leaves a wide post-saturation capability gap at 72.8% full-suite mean with 47 of 93 tasks below 80% even at 100% probing. These results establish unprompted evaluation as the canonical yardstick and show that proactive environment exploration and boundary-safe synthesis must be internalized into agent policies--such as through OS-level domain randomization during post-training--rather than outsourced to static harness prompts.

---


### 245. [Approximation Theory for Transformers](https://arxiv.org/abs/2612.28866)

**<font color=#1a73e8>作者：</font>** Filippo de Feo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We establish the first comprehensive approximation theory for positional transformers that parallels classical approximation theory for neural networks (NNs). (i) We prove universal approximation uniformly on compact sets; in $L_\mu^p$; uniformly on compact sets together with derivatives up to order $k$; in weighted Sobolev norms. (ii) We establish $L^p$, Sobolev, $C^k$, and Barron approximation rates. (iii) The $L^p$ rate is optimal under continuous parameter selection. The dimension-dependent rates also account for local and sparse token dependence. All these results follow from an exact realization theorem, showing that a positional transformer with masked attention, acting on $n$ tokens, realizes families of NNs with shared weights and affine positional biases. This yields a transfer principle by which transformers inherit NN universality results and approximation rates.

---


### 246. [Aligning and Folding: What Networks Do Before They Learn](https://arxiv.org/abs/2612.28867)

**<font color=#1a73e8>作者：</font>** Jingchuan Xiao, Xinyi Sui, Cihan Ruan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Architectures are usually organized by name, which hides an elementary question: what are the reusable pieces from which they are assembled? We answer that a network is an alternation of two processes. An align exposes patterns on arbitrary supports in comparable coordinates; a fold combines responses and may identify distinctions. Convolutional networks, transformers, and state-space mixers are sub-families of this single class: residual blocks, a pre-norm transformer block, and the mixer of Mamba-130M agree with their translated programs to the order of $10^{-10}$ in forward values and per-parameter gradients. The class is built to answer two questions before training: whether an architecture can realize a task within a declared budget, and which architecture in a predeclared family should be chosen. Two empirical principles make this precise. Information is pattern: a task is generated by finitely many admissible patterns of a label-independent grammar. Failure is cost: once an architecture can jointly expose those patterns, an exact realization is reachable from some admissible initialization whenever the declared budgets suffice. Each has a stated falsifier. For diagnosis, cross-label collisions are irreversible downstream, which gives a certified impossibility and a targeted repair on controlled tasks. For selection, we define a capacity that counts, as a formal upper bound, the ways an architecture can transform the basis of the patterns it jointly exposes, computed without training candidates. On ViT-Lite, with the threshold read from the published ViT-Lite-6/4, the cheapest admissible member is that model itself; on residual blocks, every admitted block scores above every excluded block of equal cost; among inherited-weight subnets of AutoFormer's ImageNet search space, the framework finds one with 2% fewer parameters matching the reported accuracy of AutoFormer-T.

---


### 247. [Learning Self-Explainable Edge Representations via Compositional Geometry](https://arxiv.org/abs/2612.28869)

**<font color=#1a73e8>作者：</font>** Christian Vestergaard Djurhuus, Konstantinos Tsirkas, Sune Lehmann 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Representation learning is central to graph machine learning, with link prediction as a central task. However, most graph models represent edges through opaque similarity functions, offering limited insight into how the latent memberships of two nodes combine to produce, or inhibit, a particular interaction. Many networks naturally admit a compositional view, where nodes express soft membership over multiple latent archetypes and edges may arise through different combinations of these memberships. Motivated by this structure, we propose a compositional graph model that learns self-explainable edge representations. Nodes are represented as simplex-valued compositions over learned archetypes, with each archetype defining an edge channel that combines the shared membership of a node pair in that archetype with their Aitchison agreement over the remaining archetypes. The resulting channel values jointly determine the edge probability and, after normalization, form a compositional representation of the edge itself. This yields explanations by construction: the same quantities used for prediction describe how an interaction is allocated across latent archetypes. We establish that these channels retain relational information lost by global membership overlap and full compositional distance, respond predictably to membership perturbations, and support exact counterfactual reasoning through channel restriction. Across link-prediction benchmarks, the model achieves competitive performance against strong graph-learning baselines while enabling new analyses of how latent memberships shape individual interactions. In particular, its compositional structure supports semantic membership interventions and counterfactual studies that probe which latent channels carry individual edge predictions.

---


### 248. [PhyState: From RGB to Physics-Grounded 4D Latent World Models](https://arxiv.org/abs/2612.28870)

**<font color=#1a73e8>作者：</font>** Yuqun Wu, Vikram Voleti, Mallikarjun Byrasandra Ramalinga Reddy 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present PhyState, a world model that forecasts the physics-grounded 4D future from RGB. Instead of predicting pixels, PhyState predicts where things will be in 3D, how fast they move, and when they collide. Our key idea is to construct a compact latent space from a pretrained visual encoder for 4D perception and roll it forward to generate diverse futures. From the predicted latents, we decode future 3D point tracks, velocities, and collisions with a 4D perception model. A good latent must both perceive and forecast well. We test five pretrained encoders, frozen and finetuned, on synthetic and real robot data. We find that good perception does not imply good forecasting, and that 4D supervision, not RGB reconstruction, makes a better latent. From a single RGB frame, PhyState matches PointWorld-L, which takes 3D points as input, on 3D point prediction. It also beats a video generation baseline on real-world rope manipulation with model-predictive control. Project page: this https URL.

---


### 249. [AdMuse Video: A Video Agent for End-to-End Advertising Video Production](https://arxiv.org/abs/2612.28881)

**<font color=#1a73e8>作者：</font>** Yuang Zhang, Haoran Wang, Junqi Cheng 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present AdMuse Video, an agentic system for automated advertising video production. Given multimodal information about the promoted product, the system aims to generate a comprehensive creative narrative and a set of marketing assets, then compose them into an engaging advertising video. While existing video agents primarily focus on general-purpose video creation, we propose to learn from the collection of real-world advertisements and develop effective advertising practices as a library of marketing skills and creative examples, thus maximizing campaign performance via domain-specific knowledge. Equipped with this knowledge, the agent can effectively translate a creative concept into an executable and reusable project through a declarative canvas with multimedia components. Moreover, the agent can also draw inspiration from high-performing samples and adapt their creative skeleton to a target product, achieved through a novel reference-guided replication framework. To broadly evaluate the quality of the generated advertising videos, we construct a challenging benchmark named AdMuse-Replica, spanning 10 different creative categories across 14 marketing industries. Extensive experiments show that AdMuse Video outperforms general-purpose video creation baselines, receiving 62.3% of the votes in a head-to-head human preference, and achieves a 2.6$\times$ speedup over general agentic frameworks.

---


### 250. [MoM: Metric World Mapping on Maps](https://arxiv.org/abs/2612.28885)

**<font color=#1a73e8>作者：</font>** Hengyi Wang, Leonard Bruns, Axel Barroso-Laguna 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large-scale localization and mapping with monocular SLAM inherently suffers from accumulated drift and scale ambiguity without loop closures, while localization against pre-built 3D maps is prohibitively expensive to scale. In this paper, we introduce MoM, a framework that leverages standard-definition 2D street maps as a universal geometric and metric prior to ground 3D reconstruction. At its core, it is a multi-view transformer that jointly predicts gravity-aligned metric 3D geometry and 3-DoF map localization volumes from images and 2D map tiles. To train our model at scale, we develop a pseudo ground-truth pipeline that fuses neural map matching with SfM poses to correct GPS noise. For large-scale online mapping, we formulate a submap-based pose graph optimization with a max-mixture model to dynamically resolve perceptual ambiguities in map localization. Experiments demonstrate that MoM achieves state-of-the-art large-scale metric tracking and reconstruction, eliminating horizontal drift without loop closures.

---


> [!TIP]
> 当前位于：**201-250**（第 5/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-333](./part-07.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
