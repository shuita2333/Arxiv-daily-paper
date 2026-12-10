# 📦 其他研究 | 2026年12月11日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-287](./part-06.md)

---

### 151. [Not All Source Data Transfer Equally: In-Run Target-Conditioned Source Data Valuation and Reweighting for UDA Person Re-Identification](https://arxiv.org/abs/2612.14609)

**<font color=#1a73e8>作者：</font>** Yujia Zhang, Yongfei Zhang, Changxiao Ma 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unsupervised domain adaptive person re-identification (UDA ReID) is commonly framed as target pseudo-label refinement. Yet target clusters are initialized and repeatedly reshaped by labeled source supervision. We argue that source utility is neither intrinsic nor static: a source unit can be discriminative in its home domain while inducing misleading cross-camera neighborhoods or unstable associations in the target domain, and its effect may change as adaptation progresses. Existing methods nevertheless treat source data as a fixed and uniformly beneficial resource, overlooking both target-conditioned and temporal mismatches. We propose Dual-Utility Source Valuation (DUSV), an in-run framework that advances source data optimization along three dimensions: from source-only to joint source-target utility, from identity-level to camera-aware identity-camera units, and from static scoring to checkpoint-local estimation. DUSV formulates Source Discriminative Energy (SDE) and Target Structural Energy (TSE) to characterize source reliability and evolving target structure, respectively. In-Run Structural Response Estimation (ISRE) estimates these effects along one valuation trajectory. Promote-Retain-Suppress (PRS) converts recent responses into source replay weights. A fresh adaptation run applies these weights and routes them to target pseudo-clusters. Across UDA ReID hosts, gains over the corresponding host reach 4.0 mAP and 5.7 Rank-1 points. On Market-1501$\rightarrow$MSMT17 with TransReID, DUSV gains 0.66 mAP and 0.99 Rank-1 points over KAIROS.

---


### 152. [DNOF: Diverse Neural Oblique Forest for High Dimensional, Low Sample Size Tabular Learning](https://arxiv.org/abs/2612.14618)

**<font color=#1a73e8>作者：</font>** Zhikai Lin, Zhaohong Huang, Yong Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep tabular models often struggle in high-dimensional, low-sample-size (HDLSS) settings, where a proliferation of features and limited samples induce unstable learning and poor generalization. Existing neural trees rely on random subspace assignment for inter-tree diversity, and deep tabular learning methods are ineffective at harnessing high-dimensional information. Critically, neither paradigm produces diversity among base learners that depends on the input. To address these challenges, we propose the Diverse Neural Oblique Forest (DNOF). It equips each tree with an independent feature gating network, producing tree-specific diverse feature subspaces that enable effective learning in high-dimensional spaces. A Unified Oblique Decision Network is then employed to build an ensemble of oblique trees with shared parameters, allowing expressive non-axis-aligned decision boundaries to be learned. The final prediction is obtained through adaptive aggregation of tree outputs. We provide a generalization error bound that reveals how gating controls model capacity. Extensive experiments on multiple HDLSS datasets demonstrate that DNOF achieves superior predictive performance compared to state-of-the-art methods, while also being memory-efficient and providing insight into feature utilization.

---


### 153. [Patch-Sheaf Residual Matching for Local-to-Global Coherence in Latent Diffusion Models](https://arxiv.org/abs/2612.14621)

**<font color=#1a73e8>作者：</font>** Tahereh Dehdarirad, Michael Felsberg, Bao-Long Tran 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Latent diffusion models produce locally plausible contents while distorting structures that extend across spatial regions, e.g. roads, lanes, and object boundaries. We formulate this as a local-to-global incompatibility problem over the patch states of the predicted clean-latent. Meanwhile, at these structural boundaries or transitions, the target clean-latent exhibits meaningful non-zero relation residuals that can serve as learning targets for addressing the incompatibility problem. To this end, we first construct cellular sheaves with three relations: neighbouring-edge, parent-region, and square-cell; of which residuals quantify the incompatibility between local patch states. We match the relation energies, i.e. the squared norms of residuals, of the predicted to the target clean-latent, while calibrating per-patch incident-energy distributions and weakly preserving their spatial organization, as auxiliary losses for training the diffusion model. The generative loss remains active at all diffusion steps, while the auxiliary losses only operate within an signal-to-noise ratio window; followed by a timestep-conditioned tail calibration. The experiments are conducted on the DeepGlobe Roads, LSUN-Church, and BDD100K datasets, using a diffusion transformer backbone DiT-XL/2. Compared to no-sheaf configurations under same training protocols, our method significantly reduces the mean FID score by 11.8%, 12.9%, and 21.4%, respectively on the three datasets, while consistently improving other metrics such as KID, CMMD, recall, and coverage.

---


### 154. [Conditioning on Control: A Latent World Model for Cross-Plant Anomaly Detection](https://arxiv.org/abs/2612.14630)

**<font color=#1a73e8>作者：</font>** Luyao Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A change in water level or flow can be a routine response to a controller action. Its significance for monitoring depends on what the plant was doing and how it should have responded. This paper proposes a latent world model for transferring such expectations between industrial plants that share a measurable process loop. The model learns multi-step sensor predictions conditioned on recorded actuation. It uses medoids of normal operating histories to identify regimes, matches source and target regimes through their observed sensor responses, and uses the matched source dynamics as a prior for fitting target dynamics. A calibrated forecast-surprise score converts discrepancies into alarms. In a scalar transition model, we derive when a transferred prior reduces estimation error and when it causes negative transfer. We specify a bidirectional evaluation on the Secure Water Treatment and Water Distribution testbeds to distinguish the contributions of action conditioning, multi-step prediction, and regime matching. The protocol uses normal data for fitting and calibration and reserves event annotations for evaluation.

---


### 155. [Latent Motion Alignment for Video Diffusion](https://arxiv.org/abs/2612.14631)

**<font color=#1a73e8>作者：</font>** Nick Stracke, Kolja Bauer, Björn Ommer  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video diffusion models often fail in precisely the dimension that distinguishes videos from images: motion. Standard reconstruction and flow-matching objectives in pixel or VAE-latent space are dominated by appearance, so visually similar clips can be treated as close even when their underlying dynamics differ. We propose Latent Motion Alignment, a training-time objective that compares predicted and ground-truth videos in a learned motion space. This space is learned by training a compact encoder to describe how one latent frame changes into the next, while a decoder ensures that the resulting token captures information needed to model the transition. Once learned, the encoder is frozen and used as an auxiliary loss for fine-tuning video diffusion models. The motion module is used only during training and adds no inference-time cost. We validate that the learned space separates motion rather than appearance shortcuts, improves motion-sensitive generation metrics, and enables fine-grained Olympic diving generation where jump type and score depend on subtle temporal structure.

---


### 156. [Class-Aware Fuzzy Prototype-Based EEG Workload Classification with Cross-Subject and Cross-Session Generalization](https://arxiv.org/abs/2612.14632)

**<font color=#1a73e8>作者：</font>** Ma Lei, Shi Zhengyang, Li Ting  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> EEG-based mental workload recognition is increasingly expected to operate outside controlled laboratory settings, where reliability is limited by signal stochasticity, physiological variability across subjects and sessions, and semantic ambiguity between neighboring cognitive states. Under this triple uncertainty, samples sharing the same workload label may occupy multiple latent neural sub-modes, whereas most existing deep EEG methods mainly pursue stronger feature extraction or global domain alignment. To address this structural gap, we propose a classaware fuzzy multi-prototype framework for deployment-oriented workload decoding. Each workload class is represented by multiple learnable prototypes, and each sample is integrated through distance-based fuzzy memberships, reformulating classification as class-conditioned fuzzy evidence aggregation rather than direct single-head discrimination. This uncertainty-aware evidence mechanism is designed to preserve class-relevant multimodality under subject/session shift while exposing prototype-membership evidence for model-intrinsic interpretability. Experiments across four representative workload paradigms under within-subject, cross-subject, and cross-session settings show consistent advantages over benchmark-aligned baselines, especially in the more challenging target-free cross-subject and cross-session evaluations. Prototype-support and topographic analyses further provide preliminary evidence for reliability-aware interpretation and neurophysiological compatibility.

---


### 157. [RADNet: Retinex-based adaptive spatial diffusion network for thermal-guided low-light UAV image enhancement](https://arxiv.org/abs/2612.14633)

**<font color=#1a73e8>作者：</font>** Yu Wang, Zhicheng Zhao, Jiangong Xu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Low-Light UAV imagery often suffers from severe underexposure and spatially nonuniform illumination, which obscure visible structures and degrade downstream perception. Thermal imagery can provide complementary structural cues under such conditions. However, modality-specific thermal responses and residual cross-modal misalignment may introduce boundaries that are unreliable for visible-image restoration. Although recent studies have explored adaptive thermal feature fusion and multimodal Retinex modeling, the spatial suitability of thermal structures for visible restoration and their subsequent use in illumination propagation remain insufficiently explored. To address this issue, we propose RADNet, a Retinex-based adaptive spatial diffusion network for thermal-guided low-light UAV image enhancement. Its Adaptive Guidance Extraction Module (AGEM) jointly assesses local visible structural-restoration demand, thermal spatial reliability, and cross-modal structural agreement, integrating these cues into a consensus guidance map through sparse feature selection, long-range context modeling, and reliability-aware gating. This map regulates thermal structural compensation and weights thermal boundary cues. The Retinex-Based Spatial Diffusion Module (RSDM) integrates spatially adaptive diffusion coefficients and consensus-weighted thermal boundary responses into deterministic illumination propagation to regulate illumination transitions across structural boundaries. The propagated illumination further guides RGB reconstruction through shared luminance adjustment across color channels, helping preserve inter-channel color consistency. Extensive experiments on DroneVehicle, KUST4K, and UWOT demonstrate the effectiveness of RADNet for low-light image enhancement, while additional downstream evaluations further validate the perceptual benefits of the enhanced images.

---


### 158. [Orchestrated Chaos: Transforming Stochastic Race Conditions into Deterministic Exploits](https://arxiv.org/abs/2612.14634)

**<font color=#1a73e8>作者：</font>** Efstratios Chatzoglou, Vyron Kampourakis, Georgios Kambourakis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Race conditions are traditionally viewed as unreliable, stochastic vulnerabilities limited by network jitter and protocol state. In this paper, we demonstrate how race conditions in HTTP/3 and extensible priorities in RFC 9218 can become near-deterministic server-side vulnerabilities. To that end, we introduce two novel attack classes: Temporal Hijacking (TH) and Server-Side Race Orchestration (SSRO), comprising a total of nine variants that achieve timing control via the protocol's internal state, reducing dependence on network synchronization. A remote attacker, without any permissions and using standard client-side protocols, can weaponize Time-of-Check to Time-of-Use (TOCTOU) vulnerabilities to violate critical business logic. This includes altering the protocol's FIFO state to enable the concurrent execution of mutually exclusive ``Purchase-and-Cancel'' actions. Our approach exposes a critical architectural composition flaw: where Single-Packet Attacks (SPA) fail, our methods consistently trigger over 16x the permitted transactions in typical N-tier, real-world deployments. Leveraging payload-induced latency (JSON padding) further increased success rates by 20x. Moreover, evaluating different backend databases revealed a 67\% variance in resilience. A large-scale analysis of 10,000 domains shows that 87\% of top-ranking web infrastructure is susceptible to priority-based orchestration attacks. Our findings have been reported to CERT via a coordinated disclosure process, and our open-source identification tool, TimeOrch, is publicly available at this https URL.

---


### 159. [SAFE: A Shared-Anchored Framework with Reliable Residual Correction for Incomplete Multimodal Learning](https://arxiv.org/abs/2612.14638)

**<font color=#1a73e8>作者：</font>** Jiange Wang, Xueqing Yu, Zihan Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Incomplete multimodal learning aims to maintain robust prediction under arbitrary patterns of missing modalities. Existing imputation-based methods may reconstruct plausible yet sample-inconsistent modality-specific evidence, while imputation-free methods often face a trade-off between representation robustness and the preservation of complementary information. To address this challenge, we propose SAFE, a Shared-Anchored Framework that disentangles each modality into shared and specific representations with asymmetric predictive roles. Shared representations are aggregated into a stable prediction anchor, whereas specific representations serve as complementary residual corrections. When a modality is missing, SAFE estimates only its transferable shared representation from the observed modalities and omits the unavailable specific component. Residual corrections derived from observed specific representations are selectively incorporated through a shared-guided reliable fusion mechanism with a correction reliability constraint. This design preserves a stable prediction pathway across missing patterns while retaining reliable complementary evidence. Extensive experiments on multimodal classification and segmentation benchmarks demonstrate consistent improvements across both complete and incomplete settings.

---


### 160. [PIGS: Sparse-View Urban Asset Mining with Pretrained Geometry and Promptable Segmentation](https://arxiv.org/abs/2612.14645)

**<font color=#1a73e8>作者：</font>** Zuan Gu, Boyang Li, Tianhan Gao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Mining structured urban assets (windows, doors, roof surfaces, facades) from a handful of aerial photographs is a foundational data-mining task for automated digital-twin construction, yet existing pipelines either solve geometry without semantics (sparse-view reconstruction systems) or require per-scene semantic optimisation on dense captures (open-vocabulary Gaussian-splatting systems). We introduce PIGS, a zero-shot semantic mining pipeline that handles both constraints simultaneously by combining a pretrained visual-geometry transformer, a promptable instance segmentor, and a 2D Gaussian-Splatting substrate, with no semantic parameters trained. A depth-tested footprint lift attributes per-image instance masks to per-disk semantic entries, and a spatial-semantic octree exposes the resulting attributes through four mining operators (retrieval, counting, clustering, anomaly detection) on a single shared substrate. On a 40-view urban aerial scene anchored against CityGML LoD3 ground truth, PIGS delivers a +13.83 dB PSNR improvement over the strongest sparse-view geometry baseline in the strict 12-view input regime, and retrieves 15-28x more ground-truth structured disks than the strongest semantic-Gaussian baselines across four out of five evaluated prompts. End-to-end inference on an unseen scene completes in under one hour on a single NVIDIA RTX 4090.

---


### 161. [CrowdSPH: A Learnable Weakly Compressible SPH Model for Dense Crowd Simulation](https://arxiv.org/abs/2612.14653)

**<font color=#1a73e8>作者：</font>** Tengfeng Lin, Chuanbo Hua, Lurong Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Crowd simulation is crucial for evacuation planning and public safety management. Existing learned methods built on the social force model assume that crowd motion is generated by individual-level responses to neighbors. However, as density rises, pedestrian motion becomes increasingly governed by collective mechanics, which breaks this assumption, especially in dense evacuation scenarios. Yet existing crowd models based on smoothed particle hydrodynamics (SPH) keep density estimation and the equation of state hand-crafted. We propose CrowdSPH, a learned crowd simulation model built on weakly compressible SPH, leveraging its stability at high densities. CrowdSPH is the first learnable weakly compressible SPH model for dense crowd simulation. It retains the weakly compressible SPH force structure while learning density and the equation of state from real per-agent trajectories. Experiments on the Juelich dense crowd evacuation datasets demonstrate that CrowdSPH achieves state-of-the-art trajectory accuracy and net-flow validity. Zero-shot experiments show its robust transferability across previously unseen corridor widths. Ablations identify weakly compressible SPH as the most effective scaffold among the architectures evaluated. Together, these findings suggest that collective crowd mechanics need not remain fully hand-crafted: density and the equation of state can be learned from real per-agent trajectories within a physical scaffold.

---


### 162. [AI That Belongs to Us: Finding Common Ground in a Swiss Public Dialogue](https://arxiv.org/abs/2612.14658)

**<font color=#1a73e8>作者：</font>** Oscar Duys, Joseph Low, Jennifer Victoria Scurrell 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI systems increasingly shape how people access information and make decisions. This has motivated growing efforts to give the public a greater voice in how these systems behave and are governed. Yet public input is not self-interpreting: apparent majorities may reflect shared views, depend on who participates, or mask systematic differences across groups. We examine these tensions through the Swiss National AI Dialogue (SNAD), an open, multilingual consultation developed alongside Apertus to explore how public preferences can inform a sovereign, publicly funded foundation model. The dialogue was available in four national languages plus English and included 1,314 participants. Respondents converged on several priorities, including Swiss control over AI, local control of user data, and human authority in consequential decisions; these conclusions were stable to reweighting for age and region. Most disagreement occurred within rather than between participant subgroups. Where systematic differences emerged, AI-use experience was the clearest recurring divide, with less-frequent users preferring more cautious limits on AI. Respondents often shared governance goals but differed over implementation. SNAD illustrates how public engagement around sovereign AI can distinguish shared priorities that may inform common defaults, group-specific preferences that may warrant personalization, and unresolved choices that require continued public deliberation.

---


### 163. [Enhancing Multimodal Emotion Recognition with Swin Transformers and Dynamic Weighted Gating for Federated Learning on Edge Devices](https://arxiv.org/abs/2612.14667)

**<font color=#1a73e8>作者：</font>** Xuan-Phuc Phan-Nguyen, Khoi Tran-Minh, Nga Ly-Tu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this paper, we present a deep learning pipeline for multimodal emotion recognition that utilizes Swin Transformers and Dynamic Weighted Gating (SWIN-DWG), where the encoder's mechanism is designed sequentially to alternate between cross-attention and self-attention, thereby enhancing the ability to learn multimodal features from the EEG-AudioVideo (EAV) dataset and achieving a mean accuracy of 79.24%, which represents an 8.38% improvement over a recent pipeline. Next, we propose a non-independent and identically distributed (non-IID) multimodal data partitioning criteria, specifically for the EAV dataset. In addition, with our FedSAP framework of three methods, including FedAvg, FedBN, and FedPer, we illustrate metric improvements compared to the traditional federated learning framework in terms of multimodal learning through two simulation scenarios. Finally, another two deployment cases were conducted on four different NVIDIA edge devices to test the learning capabilities with both personalization and missing modality.

---


### 164. [Replacing QKV with a Comparison Operator](https://arxiv.org/abs/2612.14672)

**<font color=#1a73e8>作者：</font>** Lei Zhang, Zhaoen Qu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Query-key-value (QKV) attention is the default primitive for modeling interacting entities. We replace the entire QKV machinery with a single antisymmetric comparison operator, evaluated by one shared network on both orderings of each pair. Antisymmetric interactions, relative geometric features, and bias-free aggregation provide exact discrete conservation, translation invariance, and layer-wise momentum conservation in the interaction channel, independent of training. The operator unifies antisymmetric attention scores, Bradley-Terry comparison, Plackett-Luce ranking, and Saaty's reciprocal AHP judgments. An odd-even decomposition separates pairwise interactions from shared environmental information while preserving the conservation guarantees. Experiments on N-body dynamics, QM9, and MD17 ethanol demonstrate translation invariance to floating-point precision and a conservation residual 5 million times smaller than attention baselines. The rotation-invariant variant achieves zero rotation gap at initialization for a 180-degree rotation and an MAE of 2.11 on QM9, compared with 15.62 for an identically configured Transformer. On MD17, gradient balancing reduces the energy MAE to 2.30 versus 2.45 for the Transformer in a single-seed experiment, while force prediction still favors the baseline. Symmetric padding masks preserve structural guarantees across variable-size systems. The resulting Comparison Machine establishes a QKV-free interaction architecture for physically grounded neural world models.

---


### 165. [Attention and Saliency in AI Weather Forecasts for Multi-Regional Energy System Modeling](https://arxiv.org/abs/2612.14689)

**<font color=#1a73e8>作者：</font>** Keunwoo Lim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pretrained weather models such as WeatherNext 2 can be understood as generative graph transformers that sample ensembles for thousands of locations. We use these samples in a multi-regional energy system model that sets one operating reserve per region by stochastic optimization. For regionalization, we use attention rollout, a common summary of attention across layers, as a similarity graph between locations and partition it by spectral clustering. We then use decision-focused saliency, a gradient-based attribution, to show which parts of the weather model's internal state drove each region's reserve. We score regions by decision regret, which is approximately the weighted spread of each location's own optimal reserve within its region when costs are smooth. On a U.S. winter after the weather model's training period, attention-rollout regions had 8 to 9% lower regret than states and census divisions of equal number on high-stress days. At the first forecast step, nearly half of the positive saliency was outside the contiguous United States on average, while rollout fields were very similar across regions.

---


### 166. [PROVE: Parsing Cross-View Steps, Relating Correspondence and Correctness, and Order-Aware Verification for Ego-to-Exo Imitation Error Detection](https://arxiv.org/abs/2612.14691)

**<font color=#1a73e8>作者：</font>** Xiang Li, Heqian Qiu, Zhaofeng Shi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Imitation error detection asks whether an egocentric execution correctly reproduces a standard exocentric demonstration. Existing fusion-based methods directly classify ego steps from aligned cross-view features, leaving the supporting reference relation implicit, while a single similarity score cannot distinguish step correspondence from execution correctness. We introduce PROVE, a structured Parse--Relate--Verify framework. Parse produces localized ego and exo step queries using view-specific encoders, progressive exo-to-ego reference injection, and a shared decoder. Relate separately predicts correspondence and correctness for every retained ego--exo pair, allowing an incorrectly executed step to remain associated with its intended reference. Verify performs order-aware soft reference assignment with a learnable null option and aggregates pairwise correctness into query-level predictions. This factorization exposes localized steps, reference assignments, pairwise execution quality, and null uncertainty, making the decision process inspectable and modular. On EgoMe under the SAVA-X protocol, PROVE achieves a new state of the art with 21.01 test mean error AUPRC and 58.34 tIoU, outperforming SAVA-X by 2.51 AUPRC points (13.6% relative) while preserving temporal localization. Results against a controlled cosine baseline further show that reference-conditioned assessment requires structured correspondence and verification rather than semantic similarity alone.

---


### 167. [Measuring Visitor Attention through Kiosk Interaction Logs](https://arxiv.org/abs/2612.14695)

**<font color=#1a73e8>作者：</font>** Mark Bugeja, Matthew Kenely, Matthew Mangion 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Measuring where visitors direct their attention on a work of art usually means eye-tracking or camera-based analytics, approaches that are costly, require recruited participants or biometric capture, and sit uneasily with data-protection expectations in cultural spaces. We ask how much of that insight can instead be recovered from anonymous touch-interaction logs, with no cameras, gaze hardware, or personal data. We deployed an instrumented touch kiosk devoted to a single canvas, Caravaggio's Saint Jerome Writing (1607) at St John's Co-Cathedral, Valletta, across two displays over two days (approximately 67000 visitor interactions across 1139 sessions). Every zoom and pan records the point of the canvas a visitor chose to enlarge. We aggregate these into an elected-attention map and compare it against curator-selected highlight regions and against computational references of where a viewer would look. Elected attention concentrates on the chiaroscuro-lit torso and the writing hand, largely outside the curated highlights. It tracks a simple bottom-up luminance-contrast reference moderately (CC = 0.46, NSS = 1.09, AUC = 0.81) but a learned gaze model, DeepGaze, only weakly (CC = 0.18, NSS = 0.44, AUC = 0.82). Visitors elect to enlarge the dramatic illuminated body rather than the face the gaze model predicts. A crime-narrative panel drawn from the painting's real 1984 theft is the strongest elective attractor, opened by 60% of sessions and prompting 54% to browse the original press clippings, yet that content is sampled rather than read. We frame anonymous interaction logging as a low-cost, non-biometric method for studying elected attention and content engagement in single-object interpretation and its fit with a tightening European regulatory context.

---


### 168. [Performance Analysis and Optimization for a Multi-tasking Federated Learning Framework](https://arxiv.org/abs/2612.14697)

**<font color=#1a73e8>作者：</font>** Xuan-Phuc Phan-Nguyen, Phu-QuocPham, Thao Nguyen-Thi-Thanh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated learning (FL) has been growing rapidly in recent years, thanks to its advantages in enhancing privacy and security while maintaining high accuracy. However, challenges such as overfitting, adaptive optimization, client heterogeneity, and communication efficiency impact real-world performance. Hence, optimizations for both the server and its clients play an important role in federated learning. This paper suggests FedSAP, a federated learning framework for training multiple models at once. To improve generalization and model convergence, we leverage enhancements such as warm-up rounds, pseudo-gradient, class weighting, and adaptive learning rates with dual cosine decay. Specifically, we conducted one simulated and two distributed experiments covering 7 optimizers, namely FedAvg, FedProx, SCAFFOLD, FedAvgM, FedOpt, FedAdam, and FjORD over 3 different datasets, including our RSSITag, VGG-Face2, and FERPlus, on various edge devices, from highcomputing-power devices like RTX 3090 Ti, 4060 and 4070 to resourceconstrained devices such as Jetson Orin Nano and Jetson Nano. Then, we present general criteria for non-IID data partitioning. Finally, our simulated results on the CIFAR-10 dataset achieve a 1.55% to 7.54%improvement in accuracy compared to the traditional FL framework.

---


### 169. [FARRMAC: Fast Approximate Runtime Robustness Metric with Adversarial Calibration](https://arxiv.org/abs/2612.14699)

**<font color=#1a73e8>作者：</font>** Moritz Zink, Daniel Autenrieth, Martin Schön 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Runtime monitors for deep perception classifiers, like in autonomous vehicles, typically read the output distribution and report a confidence, energy, or out-of-distribution score. These scores are functions of the logits at the current frame. Two frames can therefore carry similar logits, and so similar scores, while one of them sits far closer to a class change than the other, and neither score names a unit in which that distance could be stated. Degradation moves the input, so the distance of interest lives in the input space. We introduce FARRMAC, a runtime monitor that measures it there. For every frame it divides the logit margin by the local margin-gradient norm, at the cost of one additional backward pass, and obtains a first-order estimate of the $L_2$ distance from the current input to the nearest decision boundary. Split conformal prediction calibrates this estimate against an offline nearest-$L_2$ attack on held-out clean data and yields a distribution-free finite-sample guarantee: with probability at least $1-\alpha$, $t^{*}(x)/s$ does not exceed the radius that the reference attack measures on a fresh input. Because the attack-measured radius upper-bounds the true boundary distance, the guarantee is relative to the reference rather than to the exact radius, and we quantify how far the reference lies from a minimum-norm attack. Across nine synthetic corruptions and five classifiers on GTSRB and CIFAR-100, the metric predicts from the clean frame alone which inputs fail first, leading all six label-free baselines on every CIFAR-100 corruption type by $0.17$ to $0.29$ Spearman, and tracks correctness under structured and weather corruptions within a 30 FPS (33 ms) budget. The calibrated factor is narrow and architecture-stable on GTSRB, between $1.52$ and $1.65$, but reaches $24$ on CIFAR-100 and varies with architecture, so it must be re-established per deployment setting.

---


### 170. [The EU Cyber Resilience Act and OEM-Based Smart Devices - Why Top-Level SBOMs Are Not Enough](https://arxiv.org/abs/2612.14705)

**<font color=#1a73e8>作者：</font>** Peter Mandl, Andreas Knauer  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> European companies often buy smart devices from original equipment manufacturers (OEMs) outside the EU and sell them under their own brand. Under the Cyber Resilience Act (CRA), such a company is the manufacturer, even if the OEM develops and maintains the product. This creates a particular challenge because the manufacturer depends on technical information from its suppliers to fulfil its cybersecurity obligations. A software bill of materials (SBOM) provides an important basis for this purpose, but its legally required minimum coverage may not be sufficient for reliable vulnerability assessment. This paper examines the resulting information gap by combining a regulatory analysis with selected empirical studies on SBOM generation, firmware composition and vulnerability detection. Based on these findings, we derive two complementary conceptual frameworks that describe SBOM quality in three dimensions and product-specific vulnerability assessment in four dimensions. The results highlight the need for versioned component inventories, vulnerability statements backed by evidence and additional technical checks where supplier information is insufficient.

---


### 171. [Rethinking Mapping Conflicts in Joint Low-Light Image Enhancement and Deblurring](https://arxiv.org/abs/2612.14707)

**<font color=#1a73e8>作者：</font>** Ruxue Li, Hansen Feng, Lizhi Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Joint low-light image enhancement and deblurring remains challenging in dynamic scenes due to an inherent exposure trade-off: longer exposures improve the signal-to-noise ratio but introduce motion blur, whereas shorter exposures reduce blur but leave significant noise. These degradations place competing demands on joint restoration. Yet existing methods rarely consider potential conflicts in their learned restoration mappings. We rethink this task from the perspective of mapping conflicts: inter-task conflicts between noise suppression and structural reconstruction, and intra-task conflicts arising from multiple plausible luminance targets without explicit conditioning. To alleviate these conflicts, we propose the Dual-Prior Guided Network (DPG-Net), which incorporates structural and illumination priors. Specifically, the Structure Guidance Module (SGM) extracts and refines illumination-robust multi-scale structural priors to guide structural reconstruction via cross-attention, thereby alleviating inter-task conflicts. The Illumination Guidance Module (IGM) constructs a spatially varying illumination prior from the target luminance and input luminance map, explicitly conditioning restoration to enable controllable brightness adjustment while alleviating intra-task conflicts. Experiments on synthetic benchmarks and real-world low-light scenes demonstrate competitive quantitative and perceptual performance.

---


### 172. [Olympus: A Modular Framework for Training Deployment-Ready Reinforcement Learning-Based Congestion Control](https://arxiv.org/abs/2612.14711)

**<font color=#1a73e8>作者：</font>** Mihai Mazilu, James Knowles, George Parisis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning-based congestion control has attracted sustained attention as a promising approach to adapting sending behaviour to diverse and changing network conditions. However, existing schemes are often embedded in bespoke training and deployment pipelines, making them difficult to extend and their experimental evaluations difficult to reproduce or compare. We present Olympus, a modular framework that separates the environment, state representation, action space, reward function, and learner into interchangeable components. Olympus supports single-agent and multi-agent training, parallel experience collection, simulated and real transport stacks, including controlled emulation, under a common orchestration model. It also decouples policy execution from the traffic generator used during training, allowing learnt schemes to operate with unchanged client and server applications. Using Olympus, we implemented and successfully reproduced the behaviour of single-agent (Orca) and multi-agent (Astraea) schemes. To demonstrate Olympus' extendability, we also implemented a model based DreamerV3-based scheme, further demonstrating Olympus' flexibility and fidelity using heterogeneous experience mixing, continuous simulation-to-emulation refinement, continual adaptation after deployment, and evaluation with off-the-shelf video-streaming and file-transfer applications.

---


### 173. [Unleashing SNNs for Object Detection with Time-Modulated Neuron and Dual-Stream Spiking Attention](https://arxiv.org/abs/2612.14713)

**<font color=#1a73e8>作者：</font>** Jianshu Zhang, Yuji Ren, Wei Huang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Brain-inspired Spiking Neural Networks (SNNs) offer remarkable energy efficiency but still lag behind Artificial Neural Networks (ANNs) in fundamental tasks like object detection, primarily due to the precision bottleneck and limited spatial modeling. To narrow this gap, we propose SpikeDet, a fully spiking object detector that redefines both the microscopic neuron model and macroscopic attention mechanism. At its core, the bio-inspired TM-LIF neuron, with time-modulated membrane dynamics, enhances representational precision and achieves finer input pattern recognition, while maintaining computational efficiency. Building upon this, the proposed Dual-Stream Spiking Attention employs a QV-only design that integrates GlobalMixer and LocalAmplifier modules, facilitating effective spatial semantic modeling with linear complexity. Together, these innovations empower SpikeDet to achieve the state-of-the-art performance across multiple object detection benchmarks with minimal energy consumption. On the widely used COCO dataset, SpikeDet achieves 68.3% mAP@50 and 51.9% mAP@50:95, setting a new milestone in SNN-based detection and even surpassing several popular ANN models. Extensive ablation studies and evaluations across additional vision tasks further validate the effectiveness and generality of our approach.

---


### 174. [Topology-Aware Skein Transformers for Branching Connectivity Inference and Occluded Tree Reconstruction from 3D Point Clouds](https://arxiv.org/abs/2612.14716)

**<font color=#1a73e8>作者：</font>** Rytis Maskeliunas, Arianit Kurti, Robertas Damasevicius  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recovering woody architecture from incomplete three-dimensional point clouds requires resolving ambiguous branch connectivity rather than merely reconstructing missing geometry. This paper introduces SKTOPOFORMER, a topology-aware skein transformer that represents competing local branching configurations as weighted boundary-labelled diagrams and composes them into globally admissible rooted arborescences through connectivity-aware contraction. The framework integrates boundary-conditioned attention, skein recoupling regularization, topology-conditioned continuous geometric decoding, and visibility-aware recurrent verification. An evaluation framework encompassing BioDiv-3DTrees, BRANCH3D, and Barro Colorado Island (BCI) addresses controlled structural occlusion, natural foliage occlusion, cross-sensor reconstruction, and cross-ecosystem generalization. SKTOPOFORMER achieves an occluded branch connectivity F1 (OBC-F1) of 57.48% at 30% hidden centerline length, exceeding the matched graph transformer by 2.32 percentage points, with a candidate recall of 86.73% and a structurally admissible output rate of 98.37%. The contrast between anchored bridge completion (79.8% OBC-F1) and unanchored subtree reconstruction (35.9%) highlights the fundamental importance of topological identifiability. Domain adaptation on BRANCH3D increases OBC-F1 from 48.71% to 63.47%, while the external BCI scenario yields 50.86% OBC-F1 and 73.91% parent-assignment accuracy.

---


### 175. [Graph Neural Networks versus Gated Recurrent Units Only for approximate bayesian MU-MIMO detectors](https://arxiv.org/abs/2612.14718)

**<font color=#1a73e8>作者：</font>** Arthur Michon, Charly Poulliat, Antonio Maria Cipriano  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-User Multiple-Input Multiple-Output (MU-MIMO) communications is one of the technological cornerstones of cellular systems, starting from 4G, up to 5G and beyond. Representation of this kind of transmission via a factor graph has been proven to be an effective way to define message-passing algorithms for detection. These algorithms may be classified into two main categories. The first class relies on vector message passing algorithms such as Vector Expectation Propagation (VEP), Vector Approximate Message Passing (VAMP) for example. This approach offers great performance at the cost of high computational complexity. The second class is composed of scalar message-passing algorithms on the graph that aim to reduce the complexity at the cost of performance degradation. Both of these approaches use some approximations during inference to estimate the posterior symbol distribution. Machine learning has received growing attention to cope with these approximations. In this work, we investigate the hybrid use of Graph Neural Networks (GNN), which can exploit the bipartite graph structure of the transmission, and Gated Recurrent Units (GRU), which can exploit the long-term dependency throughout the iterative process. We show that, contrarily to AMP, for VEP the GNN aggregation step has only a limited contribution to the overall performance and can be skipped to substantially reduce the algorithm complexity.

---


### 176. [Rethinking Capacity in Lightweight 3D Medical Image Segmentation](https://arxiv.org/abs/2612.14732)

**<font color=#1a73e8>作者：</font>** Xinyu Tong, Meihua Zhou, Haitao Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Lightweight 3D medical image segmentation has largely advanced through architectural compression. We explore a complementary dimension of capacity: where reusable structural knowledge is maintained and how it is utilized. We propose MemoryPSI, a Memory-guided Prior-State Integration framework that rethinks capacity through parameter--knowledge decoupling. A compact network extracts patient-specific evidence, while a fixed-size persistent structural state accumulates reusable representations through reliability-aware, non-gradient consolidation during training and remains frozen at inference. Evidence-conditioned retrieval constructs patient-adaptive structural priors, and structure-guided bounded correction regulates their influence on current semantic features. Across four 3D medical segmentation benchmarks, MemoryPSI achieves state-of-the-art accuracy among lightweight models with substantial savings in computation, GPU memory, and inference latency. On BraTS2023, MemoryPSI reaches 91.32\% average Dice with only 2.54M parameters and approximately 1/60 of the FLOPs of SegMamba. Smaller MemoryPSI models also outperform wider evidence-only backbones at lower computational cost. Controlled three-arm comparisons across four model scales further reveal that fixed-state interaction yields non-monotonic gains, whereas the incremental benefit of training-time consolidation increases with model capacity. These findings challenge the view that persistent information merely compensates for limited parametric capacity, establishing information allocation as a complementary design dimension alongside architectural compression.

---


### 177. [From Correspondence to Pose: Semantic Canonical Fields for Category-Level Object Pose Estimation](https://arxiv.org/abs/2612.14750)

**<font color=#1a73e8>作者：</font>** Yihan Chen, Huan Ren, Wenfei Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Category-level 6D object pose estimation commonly predicts camera--NOCS correspondences and recovers pose from them. Under intra-category variation, however, recurring visual patterns support nearby canonical regions rather than a unique coordinate. Moreover, low pointwise NOCS error does not guarantee that the resulting correspondences are geometrically useful for pose recovery. We present Field2Pose, a framework that carries training-derived canonical evidence from correspondence prediction into pose recovery. Its Semantic Canonical Field (SCF) organizes visual descriptor prototypes and training support reliability at fixed NOCS sites. Each observed point softly queries SCF, and an observation-conditioned predictor combines the retrieved regional evidence with point features to predict an instance-specific NOCS coordinate. To preserve the evidence supporting each correspondence, a shared projection jointly aggregates camera geometry, predicted NOCS, and field evidence into pair--evidence triplets. Field-guided continuous calibration then weights these pairs using local compatibility, aligned field reliability, and global set context for differentiable $\operatorname{Sim}(3)$ recovery. Experiments show that SCF improves dense NOCS prediction, while fixed-NOCS interventions demonstrate that pointwise coordinate quality does not fully determine the pose utility of a correspondence set. On HouseCat6D, Field2Pose achieves the best IoU75 and all four rotation--translation criteria among compared methods. The code is available at this http URL.

---


### 178. [Topology-Aware Hidden-Branch Beliefs and Counterfactual Active Perception for Risk-Constrained UAV Navigation in Dense Forests](https://arxiv.org/abs/2612.14752)

**<font color=#1a73e8>作者：</font>** Rytis Maskeliunas, Arianit Kurti, Robertas Damaševicius  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Flying a UAV autonomously under a forest canopy is hard: GNSS is unreliable, branches are thin and often hidden behind others, and localization error builds up over time. We present THICKET, a belief-space framework that reasons about hidden vegetation in terms of what matters for the next decision, instead of trying to reconstruct every obstacle exactly. It combines stochastic 3D branch-graph completion, counterfactual active perception, trunk-anchored localization, chance-constrained neural model predictive control, and an independent safety supervisor. We also derive a finite-sample bound on the Monte Carlo error in accepting a trajectory. On real NIBIO and WildScenes forest data, structural inference improves navigation relevant perception much more than it improves segmentation accuracy (mIoU: 0.849 to 0.867; thin-branch recall: 0.782 to 0.843; critical false negatives: -32.9%). In the navigation scenario, mission success rises from 85.0% to 93.0% and collision exposure drops by 66.7%, and active perception adds further safety at moderate cost (p95 latency: 94.8 ms). Ablations show that accounting for unknown space, enforcing branch connectivity, and keeping several posterior hypotheses all matter, while moving vegetation remains the hardest case for risk calibration. The broader point is that a robot should resolve the uncertainties that affect its actions, not the ones that most reduce reconstruction error.

---


### 179. [Bridging Representation and Optimization in Physics-Informed Neural Networks via Spectrum-Aware Feasible Manifold Learning](https://arxiv.org/abs/2612.14753)

**<font color=#1a73e8>作者：</font>** Xinyi Zhang, Yuange Liu, Lincen Yang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physics-Informed Neural Networks (PINNs) have achieved remarkable progress in solving partial differential equations (PDEs). However, their performance on challenging problems such as reaction-diffusion and wave-dominated equations remains limited due to the complex multiscale oscillatory structures of their solutions. Existing approaches mainly improve spectral representation by enhancing the network's ability to capture multiscale frequency components. Nevertheless, under soft-constraint training, stronger representational capacity does not necessarily translate into higher prediction accuracy and may even degrade performance. We attribute this drawback to a representation-optimization mismatch, arising from 1) limited spectral information integration and 2) severe optimization conflicts. To address these challenges, we propose a novel plug-and-play Spectrum-Aware Feasible Manifold Learning (SFML) framework, which integrates a Backbone-Decoupled Spectral Router (BSR) with Feasible Manifold Reparameterization (FMR). BSR introduces an independent gated routing pathway that learns task-adaptive multiscale spectral signals without modifying the native solver, enabling more flexible and effective spectral information integration. FMR embeds the BSR-enhanced prediction into a learnable feasible manifold that enforces prescribed conditions by construction through reparameterization. Together, these two components enhance spectral expressivity while mitigating optimization conflicts, bridge representation and optimization, and hence consistently improve prediction accuracy. Extensive experiments on eight representative PDE benchmarks demonstrate the broad applicability of SFML across diverse equation types. On the 1D Wave benchmark, SFML reduces the rMAE of KAN from $0.0437$ to $0.0026$, achieving a $94.1\%$ error reduction.

---


### 180. [Pressured to Accept: Decision Friction & Deceptive Patterns in Ride-Sharing Interfaces](https://arxiv.org/abs/2612.14754)

**<font color=#1a73e8>作者：</font>** Samin Ahsan, Mehzabin Sadat Aothoi, Jannatun Noor  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Drivers on ride-share applications need to evaluate each trip from an offer screen, usually within seconds and often while driving. We conducted a qualitative study to examine how these offer presentations shape decisions of drivers across ride-hailing apps: Uber, Pathao, and inDrive, on motorbikes, cars, and CNG auto-rickshaws in Dhaka, Bangladesh. We interviewed 20 drivers, collected adapted Raw NASA-TLX (RTLX) workload ratings, and discussed offer screen designs from the three apps. Drivers rated effort as the heaviest part of assessing offers, followed by mental and temporal demand. Our findings show that 14 of 19 drivers could not see whether a discount was applied to a trip, and 10 had problems on discounted trips, often receiving less cash than expected at the end. Drivers also reported that locations often appeared only as a postcode or large area, leading them to accept trips into areas they wanted to avoid. Moreover, some participants mentioned that the apps we examined made declining harder than accepting trips, to different degrees. Our findings reveal that offer screens impose workload onto drivers at the moment of decision through time limits, incomplete information, and unequal choices. We conclude by discussing offer screen design changes for more supportive and transparent ride-share platforms for drivers, especially in cash-based economies like Bangladesh.

---


### 181. [Data-Driven Diagnosis Model Learning through Discretization and Dependency Extraction](https://arxiv.org/abs/2612.14756)

**<font color=#1a73e8>作者：</font>** Lukas Moddemann, Alexander Diedrich, Ingo Pill 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model-based diagnosis identifies the underlying causes of abnormal system behavior and requires operational observations and an expressive system representation. However, these representations are typically constructed by domain experts, making their construction and maintenance resource-intensive. Meanwhile, cyber-physical systems continuously generate time-series data that remain largely underutilized for diagnosis model learning. Automatically deriving diagnosis models from these data therefore remains an open challenge.
To address this gap, we introduce DeepAutoDiag, an integrated methodology combining sequential discretization, anomaly detection, and component dependency extraction. Building on previous work, DeepAutoDiag introduces topology-oriented sequential state representations and replaces heuristic component mappings with dependencies learned directly from discretization models. Explainability methods, such as TimeSHAP, identify input signals relevant to each learned symbolic state. The relevance scores are combined with state-conditioned deviations from nominal signal behavior to select diagnostically relevant components. The resulting symbolic modes, anomaly symptoms, and component dependencies are encoded in predicate logic and used for root-cause reasoning within a satisfiability solver.
We evaluate our methodology on two cyber-physical system benchmarks and a real-world application using data from the International Space Station. The results demonstrate that DeepAutoDiag can derive diagnostically useful system descriptions from time-series data without requiring manually specified diagnosis models, while preserving the interpretability of consistency-based diagnosis.

---


### 182. [Collaborative Degradation Removal and Anatomical Preservation for Fundus Image Restoration](https://arxiv.org/abs/2612.14768)

**<font color=#1a73e8>作者：</font>** Fan Wu, Qingshan Hou, Min Xue 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fundus images are essential for clinical screening of major ocular diseases and assessment of retinal vascular health. Restoring low-quality fundus images requires removing complex degradations while preserving fine anatomical structures. The spatial overlap between degradation and tissue makes these objectives difficult to balance. We propose CoDAR-Net, a collaborative degradation- and anatomy-aware restoration network for fundus images. To provide coarse spatial priors for degraded regions and key structures, the Anatomy-Degradation Prior Generation (ADPG) module constructs a Structure and Degradation Map (SDM) through clustering and geometric analysis. Building on these priors, the Multi-level Visual Feature Encoder (MVFE) adapts boundary representations from a pretrained foundation model to facilitate restoration. Finally, the Decoupled Synergistic Restoration Module (DSRM) is designed to jointly restore global luminance, local details, and color, thereby mitigating the risk of local overexposure and structural distortion. On EyeQ, DeepDRiD, and ODIR, CoDAR-Net achieves the highest PSNR and lowest NIQE among the compared methods. Downstream evaluations further indicate that it improves image quality while helping preserve fine vessel branches and topological continuity, thus facilitating more reliable automated screening and ultimately conserving medical resources.

---


### 183. [Object Anchor:Scaling Instance-Centric Generative Video Rendering](https://arxiv.org/abs/2612.14777)

**<font color=#1a73e8>作者：</font>** Liujia Ma, Yiming Hao, Jiewen Xiao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative rendering transforms coarse 3D renderings into photorealistic videos, combining the precise spatial and motion control of 3D graphics with the realism of video generation model. However, geometric conditioning controls where objects appear but does not explicitly establish correspondence across views and time, leading to inconsistent object appearances under motion and scene revisits. We argue that each object should have a persistent spatial anchor, providing a shared reference for relating its observations. Based on this insight, we introduce Object Anchor, an instance-centric framework for generative rendering. At its core, InstRoPE extends conventional rotary position embeddings with instance identity and the 6-DoF camera-to-anchor transform. By defining a fixed anchor for each object in world coordinates, InstRoPE enables attention to reason about observations in consistent object-centric reference coordinates. To support training and evaluation for generative rendering, we construct HyperScene, a dataset of real artist-modeled indoor scenes with complete instance-level meshes and annotations. It includes short (5--15 s) and long (1--2 min) rendered videos featuring static and dynamic objects, with physically simulated object motion. We verify our design on MiniMax-H3 and Wan2.1-I2V-14B. Object Anchor achieves state-of-the-art object consistency and camera following among open-source models on PROWBench. Project page: this https URL

---


### 184. [Trust-Region Guided Selective Representation Transfer for Prompt-Based Continual Learning](https://arxiv.org/abs/2612.14792)

**<font color=#1a73e8>作者：</font>** Yiwen Wang, Weihao Tang, Diana Benavides-Prado 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Prompt-based continual learning (CL) has shown strong potential for adapting large pre-trained models to sequential tasks while mitigating catastrophic forgetting in a parameter-efficient manner. Existing methods typically rely on prompt isolation or heuristic prompt reuse to reduce task interference. However, such strategies rarely model task transferability in the representation space, which may suppress positive transfer across related tasks or introduce negative transfer from unrelated ones. This makes historical knowledge reuse unreliable and suboptimal. To address this issue, we propose the Trust-Region Guided Selective Representation Transfer (TRUST) framework for prompt-based CL. The key idea is to replace heuristic prompt reuse with transferability-aware source selection in the representation space. TRUST estimates task transferability from prompt-induced representation shifts, constructs layer-wise trust regions to identify reliable historical sources, and fuses their knowledge directly at the representation level. The fused representation is further distilled into the current prompt, enabling selective knowledge transfer without modifying previously learned prompts. Extensive experiments demonstrate that TRUST achieves state-of-the-art performance over existing prompt-based CL methods across diverse benchmarks and task granularities.

---


### 185. [Leviosa: Familiar Symbols as an Embodiment-Agnostic Language for Robot Tasking in XR](https://arxiv.org/abs/2612.14808)

**<font color=#1a73e8>作者：</font>** Yichen Yu, Qiao Jin  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> People already have a compact way to say what should happen to things. On a floor plan they circle items, draw arrows to where things belong, cross out what should go, and put a question mark beside what needs checking. We propose that these familiar symbols can serve as a language for tasking robots that does not depend on the robot's body: a symbol states what should happen and where, and the robot that receives it decides how. We present Leviosa, an extended reality (XR) system on Apple Vision Pro in which an operator draws such symbols with a spatial pen (Logitech Muse) on a world-in-miniature of a 30 x 30 m factory hall. A handful of symbols expresses eleven object tasks, because the scene completes their meaning. The same line carries an object to the floor, onto a box, or to the operator, depending on where it ends. An arrow pushes when drawn along the map, but lifts when the pen moves up through the air. Every mark is checked against the selected robot as it is drawn, and refused with a reason when that robot cannot carry it out. The same symbols drive a simulated humanoid (Unitree G1), a drone with a winch claw, and four fixed industrial arms. We evaluate the system without users. A demonstration shows every mark read and carried out by all three robots. A benchmark of 84,000 synthetic marks shows that the reader recognises all but one of 12,000 clean marks and 98.2% of marks under 1 mm of simulated tremor. A census of 1,494 tasks, covering every movable object, six tasks and three robots, shows how differently the robots answer: of 240 tasks on objects a person could carry, 40 can be done by all three robots and 83 by only one. We discuss what a shared vocabulary hides about different robots, and the studies with people that should follow.

---


### 186. [Policy Learning under Distribution Shift with Infinite-Dimensional Policy Classes: An Application to Consumer Credit Allocation](https://arxiv.org/abs/2612.14820)

**<font color=#1a73e8>作者：</font>** Cheuk Hang Leung, Yiyan Huang, Yijun Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> BigTech platforms increasingly use consumer credit as an operational lever, assigning individualized credit limits to stimulate spending while controlling default risk. However, policies learned from historical data are vulnerable to distribution shifts driven by changes in consumer characteristics and market conditions. Such shifts complicate policy-complexity selection by potentially magnifying the consequences of policy approximation, while richer classes introduce additional estimation and selection uncertainty. We develop a penalized distributionally robust procedure (PDRP) for offline policy learning over a potentially infinite-dimensional policy class. We formulate a worst-case objective using a Kullback-Leibler ambiguity set and its tractable dual representation, approximating the target class through nested finite-complexity sieves with penalized holdout selection. We characterize how adversarial reweighting can magnify the consequences of policy disagreement and how richer sieves can mitigate this effect. We further establish a finite-sample oracle inequality and derive conditions for policy-value consistency. Simulations demonstrate the benefits of penalized complexity selection and stronger protection against covariate shift and concept drift. In consumer credit-limit allocation, PDRP achieves higher estimated out-of-sample policy values than competing methods, even under quarterly policy updates, demonstrating its potential to help platforms balance growth and risk in dynamic environments.

---


### 187. [Agentic Design of Architectural Brick Models](https://arxiv.org/abs/2612.14831)

**<font color=#1a73e8>作者：</font>** Florian Rist, Jonathan Klein, Joël Jurg 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Architectural brick models require selective abstraction: characteristic features must remain recognizable through discrete, connected parts. Curved roofs, colonnades and Gothic tracery call for different construction techniques. We present an agentic design approach that connects reference features, representation scale, and explicit construction knowledge. A curated resource links techniques to shape principles, part families and verification conditions. Agents interpret references, select construction patterns and produce editable assemblies. Designers can guide them through textual feedback or brick-style concept images. The Brick Abstraction Score (BAS) combines silhouette, proportions, weighted architectural features, and perceptual similarity into a traceable diagnosis for revision. A curated collection of 100 subject families demonstrates the approach across individual buildings, structural landmarks, terraced cities, skylines, and landscape settings, using LEGO-compatible digital parts. A retrospective technique audit and component analysis quantify vocabulary reuse and diagnostic complementarity; matched revision examples illustrate how component feedback directs local edits. Resource accounting, digital construction review, and a physically assembled demonstrator contextualize the results.

---


### 188. [Mask-Guided Weighted Pooling: Neutralizing Background Shortcuts via External Vision Priors](https://arxiv.org/abs/2612.14837)

**<font color=#1a73e8>作者：</font>** Mohammedkaif Mohammedrafiq Kalagond, Niramay M. Patel, Rajeev Ranjan Dwivedi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep image classifiers exploit spurious correlations between objects and their surroundings, reaching high average accuracy while failing on subgroups where the background no longer matches training. We present Mask-Guided Attention (MGA), a training-time intervention that injects an object-centric inductive bias into a CNN without changing its inference path. Given a coarse foreground mask obtained offline from an external pretrained vision prior, using either SAM or Grad-CAM from a fixed ImageNet-pretrained classifier, MGA replaces global average pooling with a mask-weighted variant governed by hyperparameter $\gamma$. Gradient factorization shows that this weighting concentrates pooled evidence on foreground pixels in the forward pass and gates convolutional updates toward object regions in the backward pass, so the mask shapes what is learned, not merely what is read out. Masks are used only during training: at inference, no mask is generated or provided to the classifier, and MGA reverts to standard global average pooling, requiring no mask-generation model and introducing no additional inference-time computation. On three bias benchmarks, MGA raises average accuracy over a ResNet-50 baseline by 22.7 points on BAR, 6.4 on Waterbirds, and 9.5 on UTKFace, outperforming ten debiasing methods on average accuracy and closing most of the worst-group gap to minority-focused methods. We also analyze the trade-off between class-agnostic (SAM) and class-aware (Grad-CAM) priors, multi-depth guidance, and sensitivity to $\gamma$. Code is available at this https URL.

---


### 189. [Adaptive Hyper-parameter Transfer for Adaptive Step Sizes](https://arxiv.org/abs/2612.14838)

**<font color=#1a73e8>作者：</font>** Davide Pucci, Leonardo Galli, Matteo Lapucci 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> To cope with the costs of tuning hyper-parameters to train increasingly large neural networks, \textit{hyper-parameter transfer} suggests to perform the exhaustive search on a smaller, surrogate network and applying the best-performing hyper-parameters to train the large, target model. While the existing literature has been focusing on achieving zero-shot hyper-parameter transfer for a learning rate that is constant throughout training, in this paper we focus on the ambitious goal of transferring a whole sequence of adaptive step sizes from the training of the small network to that of the target one. We tackle this challenge by first studying the behavior of the step sizes yielded by monotone and nonmonotone line searches when training neural networks with different widths/depths. In general, we find out that there does not exist a fixed transfer parameter that allows to re-align their dynamics, least of all the value 1 (i.e., the zero-shot transfer parameter). We thus develop an adaptive transfer method that performs a line search on the small network, scales the resulting step size by an adaptive transfer parameter, and employs this value directly as an adaptive learning rate on the target network. By introducing an adaptive transfer parameter defined as the ratio of the gradient norms of the two loss functions, we establish the same convergence guarantees as classical gradient descent on smooth nonconvex functions without performing a line search on the target model. We test the proposed adaptive transfer algorithm against state-of-the-art stochastic line searches applied directly on the target model and show that the former is very competitive with the latter, especially in terms of per-epoch runtime.

---


### 190. [DUO: Detailing Unknown Objects via Active Mapping on Online Semantic Gaussian Splatting](https://arxiv.org/abs/2612.14840)

**<font color=#1a73e8>作者：</font>** Valerio Spagnoli, Lorenzo De Rebotti, Emanuele Giacomini 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Active mapping decides how a camera should move to reconstruct an unknown environment with a limited number of views. Existing methods value all the surfaces of the environment in the same way and end the flight regardless of how well the details of the scene and its objects have been observed. A flight can thus end with the environment covered and its objects still coarse or under-reconstructed. We propose DUO, an object-centric active mapping framework that maps the objects in detail without sacrificing the quality of the environment. DUO plans on a semantic 3D Gaussian Splatting map optimized online from the RGB-D frames. The object classes stored in this map guide the choice of the next best view. Unlike the surface coverage gain, which values a surface only until it is first observed, we value what a view still adds to each object, so the camera keeps seeking closer views and new directions until the object is complete. The quality reached on each class also decides when the flight ends. Since existing protocols evaluate unknown environments only as a whole, we also propose an object-level protocol with dedicated test views around each object. On Replica and Matterport3D, DUO reconstructs scenes and objects better than state-of-the-art active semantic mapping systems, with a fraction of their views. Project page: this https URL

---


### 191. [Multi-Reference Steering of Frozen Image Generators via Learned Feedback and Spatial Composition](https://arxiv.org/abs/2612.14843)

**<font color=#1a73e8>作者：</font>** Mahdi Safari, Mostafa Shamsi, Zahed Rahmati  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reference photos let a user say exactly which objects should appear in a generated image, yet generators given several photos often drop an object or replace it with a generic look-alike. We steer a frozen flow-matching generator with the differences between its own predictions with and without each photo, and build two methods on this idea. Learned feedback uses a recurrent graph to strengthen often-missed photos early and respond to individual previews. Without layout instructions, a blind reviewer found all four training photos matched on 13/20 new seeds versus 2/20 without steering. The controller raises the mean match score of the worst-reproduced photo from 0.51 to 0.74. Across 29 requests, restarting low-scoring runs at step 20 raised human-rated successes from 19 to 27; early stopping would add 23% to the controller's backbone calls. Single-photo composition needs no training: no query sees multiple photos, subtracting two predictions with the same text isolates each photo's effect, and spatial masks place each effect in one scene. In a blind human evaluation it succeeds in seven of eight cases, against none for a published layout-aware composition method; on sixteen new photos it matches the unmodified model and always keeps the requested scene. With a short layout instruction, the unmodified model scores 0.931 and both methods 0.935, so learned feedback helps most without a layout. Our analysis writes the velocity of learned feedback exactly as the photos' separate effects plus a joint remainder and bounds how each correction spreads.

---


### 192. [DACE: Dynamic and Adaptive Concept Erasure for Text-to-Image Diffusion Models](https://arxiv.org/abs/2612.14849)

**<font color=#1a73e8>作者：</font>** Renyang Liu, Shenyang Wei, Yongliang Wu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image diffusion models may reproduce copyrighted, sensitive, or harmful concepts, motivating concept-erasure methods that suppress target concepts while limiting degradation to non-target generation. Existing approaches often apply fixed editing scopes across concepts or rely on limited target representations, overlooking concept-dependent module responses and the multifaceted structure of target semantics. To address both limitations, we propose DACE (Dynamic and Adaptive Concept Erasure), a three-stage framework that adapts both the editable module set and the semantic editing directions to each target concept. First, DACE localizes concept-relevant U-Net modules by standardizing gradient-derived responses against a reference prompt distribution. Second, it removes benign-aligned components from target embeddings, constructs a low-dimensional target-specific semantic subspace, and uses it to construct a closed-form subspace editing initialization. Third, it refines only the localized modules using suppression and retention objectives. Experiments on explicit-content, object, and style erasure demonstrate consistent improvements in target-concept suppression. Relative to the best competing result on each primary erasure metric, DACE improves performance by 48.7%, 7.2%, and 32.8% on the three tasks, respectively, while retaining competitive generation quality and non-target performance.

---


### 193. [FAWN: Future-Aligned World-Model Navigation](https://arxiv.org/abs/2612.14854)

**<font color=#1a73e8>作者：</font>** Shunmei Dong, Kristjan Jurij Tarantelli, Simone Ferrari 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image-goal visual navigation requires predicting navigation trajectories toward visually specified targets while generalizing across diverse environments. Existing navigation world models often rely on future visual generation and candidate trajectory evaluation, introducing substantial computational overhead. In this paper, we propose FAWN (Future-Aligned World-Model Navigation) to directly predict navigation waypoints from future latent visual states. Given a goal image and a history of visual observations, a goal-conditioned transition model and an autoregressive forward model predict future latent representations without explicit action inputs or RGB reconstruction. A future-aligned decoder then maps each future latent state to its corresponding waypoint, directly connecting visual dynamics prediction with navigation trajectory generation. The framework is jointly trained using waypoint supervision and latent future prediction objectives. FAWN achieves competitive or superior performance across diverse benchmarks, generalizing effectively to the unseen EgoWalk dataset. In zero-shot closed-loop navigation on Habitat MP3D, it raises success rates at the 1 m and 0.2 m thresholds by about 11 and 30 percentage points over the strongest world-model baseline, RAE-NWM, while running $\sim$8,300$\times$ faster.

---


### 194. [Lattice operations and negations on dual hesitant fuzzy sets and intuitionistic hesitant fuzzy sets](https://arxiv.org/abs/2612.14855)

**<font color=#1a73e8>作者：</font>** Luis Merino, Gabriel Navarro, Carlos Salvatierra 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Dual hesitant fuzzy sets provide a natural model to represent uncertainty by allowing several possible values for both membership and non-membership degrees. However, the usual operations defined on these sets do not generate a lattice structure, which limits their algebraic treatment and may lead to undesirable behaviour in practical applications. In this paper, we address this problem by embedding dual hesitant fuzzy sets into a larger lattice, namely intuitionistic hesitant fuzzy sets. This approach allows us to define operations on dual hesitant fuzzy sets by restriction from the extended structure, ensuring that the resulting operations are well defined and compatible with their defining constraints. The construction is carried out over an arbitrary bounded lattice and is related to the lattice of intervals of the underlying structure. When restricted to the hesitant case, it provides a natural setting in which different fuzzy models can be compared and handled simultaneously within a single framework. This also allows negations on the unit interval to be extended to intuitionistic hesitant fuzzy sets and subsequently restricted to dual hesitant fuzzy sets.

---


### 195. [$π^2$: A Simple Framework for 2D-to-3D Registration](https://arxiv.org/abs/2612.14862)

**<font color=#1a73e8>作者：</font>** Hao Deng, Xiangtai Yang, Guangmingzi Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In this paper, we present \mymodel, a simple, efficient, and accurate image-to-point-cloud (I2P) registration framework. Instead of relying on intermediate targets such as 2D--3D correspondences, matching confidence, visibility masks, overlap regions, or pose-related proxies, we reformulate I2P registration as point-wise camera-centered coordinate regression. Given a target image and an unaligned LiDAR point cloud, \mymodel directly predicts where each sampled 3D point should lie in the target camera frame. The predicted camera-centered point set is then aligned with the original point set through closed-form SVD-based rigid alignment, yielding the final relative pose without iterative pose optimization or a learned pose-regression head. To improve robustness under large viewpoint changes and sparse outdoor observations, we further introduce a lightweight camera-ray-based regularization objective that provides visibility-aware supervision during training, without requiring an additional visibility or overlap detection network. Experiments on KITTI and nuScenes show that \mymodel outperforms the previous SoTA method ICL by 2.47 and 6.72 percentage points in registration success rate, respectively, while running in real time at about 25 FPS, corresponding to an up to 6$\times$ speedup over ICL. Project page: this https URL

---


### 196. [Beyond the Cookie Theft: Topic Modelling for Stimulus-Agnostic CIU Derivation in Picture Description Tasks](https://arxiv.org/abs/2612.14867)

**<font color=#1a73e8>作者：</font>** Fritz Peters, Madhurananda Pahar, Dorota Braun 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Early detection of dementia is constrained by limited healthcare resources. Speech analysis from picture description tasks offers a non-invasive, scalable tool for detecting cognitive decline. However, the widely used Cookie Theft stimulus is limited by cultural bias and its reliance on manually curated Content Information Units (CIUs), which are labour-intensive to compile for new pictures. We therefore propose a stimulus-agnostic approach that derives candidate CIUs from a large corpus of normative data using topic modelling. The resulting models are used to extract CIU sequences and construct graphs representing the spatio-semantic structure of participants' descriptions. We show that the resulting graph features reproduce the diagnostic group differences obtained with an established CIU list for the Cookie Theft picture, and generalise to an alternative, more complex stimulus. These results support a stimulus-agnostic method for analysing picture description tasks, facilitating the use of more inclusive stimuli.

---


### 197. [From Trajectories to Skills: Temporal Skill Reuse for Efficient Exploration in Cooperative MARL](https://arxiv.org/abs/2612.14873)

**<font color=#1a73e8>作者：</font>** Kangze He, Yuanjun Li, Zhihao Chen 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Effective coordination in cooperative multi-agent reinforcement learning (MARL) often depends on temporally extended behaviors, yet conventional exploration operates at single-step joint actions and fails to explicitly reuse valuable multi-step sequences. In this paper, we propose Temporal Skill Reuse (TSR), a training-time framework that dynamically extracts high-value joint-action fragments from online trajectories and reuses them as temporal skills to guide exploration. Unlike hierarchical methods, TSR introduces no separate high-level policy and preserves decentralized execution. Specifically, TSR trains an auxiliary multi-particle state-value network with a maximum mean discrepancy (MMD) objective to evaluate candidate fragments via a position-aware optimistic scoring heuristic, retaining the top-scoring fragments in a compact skill library. During training, stored skills are retrieved through relative state-feature similarity and fragment quality, and initiated according to an interest-weighted reuse probability that gradually anneals over training. TSR therefore provides temporary exploration guidance while leaving the backbone learner and evaluation policy unchanged. Experiments on multiple MARL scenarios show that TSR-enhanced algorithms improve sample efficiency and achieve competitive or superior performance against strong baselines.

---


### 198. [ACES: Adaptive Cooperative Coevolution via Search Decomposition for Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.14874)

**<font color=#1a73e8>作者：</font>** Haoxu Wang, Ming-Chu Yang, Feng-Feng Wei 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Integrating multi-agent reinforcement learning (MARL) with evolutionary algorithms (EAs) offers a promising approach to cooperative policy optimization. However, existing methods maintain a fixed full-team search scope throughout training, failing to leverage the value estimates from MARL to organize evolutionary search and overlooking nonuniform coupling among agent policies. This fixed setup entangles weakly coupled policies in redundant joint optimization, exacerbating evolutionary search inefficiency in the high-dimensional joint policy space. Meanwhile, coupling-unaware evolutionary updates under such a paradigm can disrupt established coordination among strongly coupled policies, hindering EAs from generating high-quality policies for MARL training. To address these issues, we propose Adaptive Cooperative Coevolution via Search Decomposition (ACES). By estimating dynamic search coupling among agent policies from the centralized critic, ACES adaptively decomposes full-team evolutionary search into coupling-aligned group-level subproblems, enabling more effective search in the high-dimensional joint policy space. Building on this decomposition, ACES casts each resulting group as the unit of cooperative coevolution, jointly evolving strongly coupled policies as coordinated units to support the preservation and refinement of their coordination and generate higher-quality policies for MARL training. Experiments on challenging continuous and discrete tasks demonstrate that ACES consistently improves multiple MARL backbones and outperforms state-of-the-art MARL and hybrid MARL-EA baselines.

---


### 199. [DAGR-WAM: Delayed Action-Gradient Release for World Action Models](https://arxiv.org/abs/2612.14879)

**<font color=#1a73e8>作者：</font>** Enrique Sanchez, Brais Martinez, Isma Hadji 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World Action Models (WAMs) build on strong video generators or image editing backbones to condition an action policy network, in a joint training with two different objectives. The visual backbone aims to reconstruct the future video frames, whereas the action policy aims to regress the actions that occur between the current and the next observations. While the action policy network gets updated through the action loss alone, the backbone receives gradient updates from both the visual and action losses.
In this paper, we argue that conflating these two signals to update the backbone early in training causes a considerable damage to it; which persistently affects the training of the network. To alleviate this issue, we propose a training recipe based on Delayed Action-Gradient Release (DAGR), consisting of blocking the gradient of the action loss to reach the backbone for a sufficiently large number of training iterations, followed by a full release to continue the training. This approach allows the action policy to be trained using the visual features, and the visual backbone to first adapt to the environment before adapting to the action policy needs. Through extensive ablation studies, we show that a) backbone adaptation is the main reason behind the sub-par performance, and b) alternatives based on freeze-then-tune, gradient scaling, or linear ramp do not address the specific challenge of the joint training of WAMs.
We show how our approach improves robustness and zero-shot generalization across a variety of backbones and variants: on LIBERO-Plus, using our reproduced ImageWAM, we go from 81.8 to 87.8 using FLUX.2-4B, and from 84.8 to 88.3 using FLUX.2-9B, using exactly the same training configurations.

---


### 200. [Federated Learning with Locally Learned Spiking Neural Networks](https://arxiv.org/abs/2612.14881)

**<font color=#1a73e8>作者：</font>** Mohammadnavid Ghader, Saeed Reza Kheradpisheh, Bahar Farahani 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Federated learning (FL) enables collaborative model training across distributed clients while keeping local data decentralized, making it attractive for privacy-sensitive and resource-constrained applications. However, conventional FL approaches predominantly rely on backpropagation-based artificial neural networks, which can impose substantial computational requirements on edge devices. Spiking Neural Networks (SNNs) offer an energy-efficient alternative by processing information through sparse, event-driven neuronal activity. However, the use of non-backpropagation-based SNN learning algorithms does not typically result in models with high accuracy. On the other hand, employing SNNs trained using global backpropagation algorithms can incur substantial computational and operational costs. This paper presents a federated learning framework with layer-wise locally learned spiking neural networks, in which client-side model training is performed using local learning mechanisms without requiring conventional end-to-end backpropagation. Each participating client independently updates its local SNN using information available at the corresponding layers or neurons and periodically communicates the resulting model parameters or updates to a central server for aggregation. This approach combines the decentralized learning paradigm of FL with the event-driven and potentially energy-efficient computation of SNNs, while reducing the dependence on global gradient propagation. The proposed framework is evaluated on spiking benchmark datasets and the experimental results demonstrate the effectiveness of integrating local-learning-based SNNs into federated learning frameworks and underscore their potential for enabling computationally efficient decentralized learning on resource-constrained edge devices.

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
