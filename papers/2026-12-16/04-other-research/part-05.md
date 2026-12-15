# 📦 其他研究 | 2026年12月16日

> 本类共 **595** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

---

### 201. [PPE: Pragmatic proofs of execution integrity](https://arxiv.org/abs/2612.20312)

**<font color=#1a73e8>作者：</font>** Yuxia Zhan, Zachary DeStefano, Michael Walfish  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Imagine that you want to prove that you used cloud infrastructure to run a particular intensive computation, on some input, which produced some output. Ideally you could produce a short certificate that anyone could check, without re-executing your computation. Although cryptographers and systems security researchers have considered related questions, we argue that there is no solution that works with today's clouds, supports computations that are large enough to require the resources of a whole machine, and makes proving convenient. We attempt to fill that void, with the design, implementation, and experimental evaluation of PPE. PPE assumes that a cloud provider is trusted because prior approaches often assume that too, despite rhetoric to the contrary. PPE composes vTPMs and existing OS security into a novel synthesis. Evaluation results demonstrate that PPE is compatible with today's cloud infrastructure, creates proofs orders of magnitude more cheaply than cryptographic alternatives, and requires less trust and imposes less overhead than solutions built on TEE hardware.

---


### 202. [Auditing Membership-Inference Claims for Geometry-Shaped Encoders](https://arxiv.org/abs/2612.20319)

**<font color=#1a73e8>作者：</font>** Shilin Zhang, Kangning Wang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Two training pipelines can release identical classifiers and still receive different membership-inference scores, measured as the area under the receiver operating characteristic curve (AUC). In a DermaMNIST pilot, bitwise-identical releases received white-box AUCs of 0.512 and 0.489 after separate shadow calibration, and most of the gap came from a reversal of score orientation. A defense is commonly evaluated by fitting a separate scorer to models trained with it, so a reported difference can reflect changes in both the release and the evaluator. We audit class-conditional geometry shaping by crossing the released models with both scorers and repeating the comparison at the selected checkpoint, a fixed epoch, and matched validation accuracy. Across five paired seeds on SVHN, the matched comparison gives an AUC decrease of about 0.026 under either fixed scorer and under separate scoring. On PathMNIST the decrease is smaller, and the paired interval includes zero when each arm uses its own scorer. At matched target false-positive rates the true-positive rates of both arms are near zero, so the AUC difference is not an operational low-false-positive improvement.

---


### 203. [Too Safe to Learn: Preference Identification through Strategic Interaction](https://arxiv.org/abs/2612.20325)

**<font color=#1a73e8>作者：</font>** Zhengye Han  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An agent can learn what a partner wants by committing to a course of action, a \emph{probe}, and observing the response. The response also carries the risk: probes that tell partners apart can be unsafe with some of them, so demanding safety with every possible partner can make learning slow or impossible. We allow a small expected number of unsafe probes, whoever the partner is, and ask how fast the agent can then learn. Suppose its model is exact, every partner may give any of finitely many responses, and safe probes alone could identify the partner. Then the asymptotically fastest strategy keeps each risky probe locked until there is enough evidence against every partner with whom it is unsafe: evidence both identifies the partner and unlocks more informative probes. With a wrong model, however, evidence can point to the wrong partner. Its direction, not its amount, then determines whether every way of choosing probes succeeds, every way fails, or the choice decides. The remedy is to carry the uncertainty about the model into both the safety check and the inference: if the candidate models include the true one, the agent stays safe and controls its error, at a price in speed. In games and simulated highway merging, seeking the most informative probes under a wrong model failed where the theory predicts, and the remedy removed most of these errors wherever some probe was safe under every candidate. On human negotiation data and with a driver that no candidate model described, its guarantees failed.

---


### 204. [Efficient Exact-Product Grocery Retrieval with Catalog-Preserving Query Adaptation](https://arxiv.org/abs/2612.20326)

**<font color=#1a73e8>作者：</font>** Snehal Singh Tomar, Ali Maleky, Pradeep Karuturi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> During online grocery fulfillment, in-store shoppers often need to identify the exact product requested by a customer, even when barcodes are unavailable or inconvenient to scan. Image-to-image retrieval offers a visual alternative by encoding shopper photographs and catalog images into a shared feature space, typically using large-scale pretrained vision encoders. Grocery retrieval, however, is naturally asymmetric. Catalog images are standardized, while shopper photographs vary in viewpoint, lighting, clutter, and occlusion. Jointly updating both encoders can also require regenerating a large catalog index. Frequent changes in inventories and visual models make such maintenance particularly relevant to retail systems. We therefore first select a strong pretrained visual encoder and then adapt the shopper-query pathway while preserving the catalog representation. Query-to-catalog contrastive learning and catalog-space hard negatives improve fine-grained matching without changing stored catalog vectors. On 6,172 unseen-product shopper queries against 138,188 catalog entries, our image-only retriever achieves 85.64% top-one recall (R@1) on a reported 29.94-millisecond (ms) retrieval path. A native 1024-dimensional trainable-catalog control yields 85.64% R@1, compared with 85.50% for a retrained frozen-catalog replica on the same recovered gallery. The difference is not statistically significant (p = 0.75). Catalog preservation consequently avoids a full embedding refresh when only the query model changes. Optional vision-language semantic refinement increases R@1 to 90.5%, at approximately 2.68 seconds per query in network-served measurements.

---


### 205. [VRef-STG: Precise Spatio-Temporal Grounding with Visual Reference](https://arxiv.org/abs/2612.20330)

**<font color=#1a73e8>作者：</font>** Zeqing Wang, Xinyu Wei, Xuyang Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing video grounding methods mostly rely on textual descriptions to specify target entities. However, human subjects usually separate identity from intent: using an image to refer to the entity while using language to specify the intent. Thus, we introduce Visual Reference-based Spatio-Temporal Grounding ({\textbf{VRef-STG}}), a task in which a reference image indicates the target entity and a textual query specifies the event of interest. Given a video and the image-text inputs, the model needs to determine whether the referenced entity participates in the queried event and predict its temporal interval and spatial locations at the interval endpoints. To enable learning and evaluation, we construct \textbf{VRef-STG-55K}, a training corpus featuring identity-preserving, pixel-disjoint reference images, and VRef-STG-Bench, a human-curated benchmark comprising 325 challenging positive cases with independently collected reference images, each paired with a negative case. We then develop VRef-STG-9B, a 9B vision-language baseline model through supervised cold-start training followed by reinforcement learning with verifiable rewards (RLVR), complemented by systematic empirical analyses of reference modalities, sources, and transfer for VRef-STG. On VRef-STG-Bench, VRef-STG-9B achieves the highest Joint Grounding Score (JGS), a newly proposed metric coupling temporal IoU with box IoU, yielding an 8.95\% relative improvement over the strongest proprietary model. On OmniCompass, a recent benchmark including visual-reference-based STG, it surpasses all reported open-source models in TG mIoU (35.04) and SG mIoU (38.14) using up to 448 frames.

---


### 206. [PowerCAR: Power Diagrams for Convex Approximate Reconstruction](https://arxiv.org/abs/2612.20341)

**<font color=#1a73e8>作者：</font>** Aditya Vora, Maksim, Vernikovskiy 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce PowerCAR, a learning-based method for convex approximate reconstruction (CAR) that represents 3D shapes as sets of non-overlapping convex pieces. Whereas approximate convex decomposition favors coverage but permits overlap, PowerCAR guarantees non-overlap through the convex cells of a power diagram. We train a feedforward network without ground-truth decompositions, balancing reconstruction accuracy and compactness through two self-supervised losses. A reconstruction loss fits the shape, while a partition loss merges pieces to reduce their number. The number of pieces adapts to each shape rather than being fixed in advance. When coverage takes priority, the same prediction yields PowerACD, covering every input vertex without retraining. Across three benchmarks, PowerCAR achieves lower concavity than optimization-based ACD, learned ACD, and convex reconstruction baselines at fixed granularity, with lower reconstruction error on two. PowerCAR computes convex pieces one to two orders of magnitude faster than optimization-based ACD and learned ACD, while PowerACD is faster than all ACD baselines.

---


### 207. [UniDriveDreamer2: Geometry-Guided Dual-Stream Diffusion for Joint Driving Video and LiDAR Generation](https://arxiv.org/abs/2612.20349)

**<font color=#1a73e8>作者：</font>** Ziang Cui, ZhangZichuan, Jiagang Zhu 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in multimodal driving generation enable controllable synthesis of RGB videos and LiDAR sequences. However, maintaining cross-modal geometric agreement while preserving fine LiDAR structure remains challenging. In this paper, we propose UniDriveDreamer2, a geometry-guided dual-stream diffusion framework that jointly generates multi-view RGB videos and LiDAR sequences from a first-frame RGB-LiDAR reference, layout conditions, and ego motion. The framework comprises separate RGB and LiDAR diffusion transformers linked by bidirectional bridges. The RGB branch combines history conditioning with cross-view attention for temporal and surround-view consistency. The LiDAR branch couples metric BEV voxels with a ray-aware temporal VAE and surface-ray decoding to recover sub-voxel geometry and scan structure, while semantic and height-aware layouts provide precise object control. Calibrated projection, depth-guided feature selection, and shared geometric supervision align the two streams during denoising. Furthermore, we conduct extensive experiments on nuScenes and Waymo. Specifically, on nuScenes, UniDriveDreamer2 reduces FID, FVD, JSD, and MMD by 6.41%, 9.88%, 28.21%, and 33.33%, respectively, relative to UniDriveDreamer, while maintaining strong RGB-LiDAR consistency. Our jointly generated data further improve downstream mAP and NDS by 0.31 and 0.16 percentage points, respectively.

---


### 208. [Amortized Two-Level Implicit Neural Representations for Terrain Storage and Analysis](https://arxiv.org/abs/2612.20351)

**<font color=#1a73e8>作者：</font>** Haoan Feng, Xin Xu, Leila De Floriani  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Gridded digital elevation models (DEMs) are distributed as tiles, which are stored and transmitted as files and analyzed, for instance for slope and critical points, on a surface smoothed to a coarser scale. Implicit neural representations (INRs) represent a tile by a continuous surface with analytic derivatives, and amortized INRs obtain this surface for a new tile from a shared network, in a single forward pass or a few gradient steps, instead of fitting a network to each tile. As we show in this paper, however, the best amortized INRs are not consistently more accurate than a raster codec once their latents are written into entropy-coded files. Their files also lack a separately decodable part, so that even an analysis at a coarse scale must read and decode the whole file and then smooth the result. We propose an amortized two-level INR, in which a feed-forward pass of a shared model converts a tile into a smoothed shape field with analytic derivatives and a geometry field that restores the remaining detail, more than two orders of magnitude faster than fitting a network to the tile to the same accuracy. Both fields are entropy-coded into one file whose first part can be decoded separately into the shape field. On a DEM dataset curated from 13 public sources of various ground sampling distances, our files are more accurate than those of the raster codecs SZ3 and LERC and of prior amortized INRs of the same size, from 2.8 to 6.5 KB per tile, with a peak signal-to-noise ratio 3.5-6.0 dB above that of SZ3. A topological terrain analysis shows that the shape field decoded from the first part alone recovers the significant critical points of the smoothed tile with an F1 score of 0.96, and the shape fields of adjoining tiles can be decoded jointly into one surface that is continuous across tile boundaries.

---


### 209. [From Surface to Interior: Articulated Fine-Grained Body Modeling with Decoupled Skin and Skeleton](https://arxiv.org/abs/2612.20355)

**<font color=#1a73e8>作者：</font>** Duojie Chen, Junhan Liu, Wentao Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Parametric human body models accurately capture outer body shape, but they lack the internal anatomical detail needed for biomechanics, medical imaging, and robotics. Existing methods either estimate simplified skeletons without individual vertebrae from surface scans, or learn static bone and skin shapes from small medical datasets, failing to represent person-specific spinal variations at the per-vertebra level. To achieve this, we use thousands of paired 3D skin and skeleton meshes from clinical CT scans to train a new, decoupled, 3D model of the human body, SKEL-X, that combines the expressive outer skin of MHR with a fully articulated, per-vertebra skeleton. By learning factorized skeletal spaces with explicit 3D position and orientation controls for each vertebra, SKEL-X enables both fine-grained spinal control and direct supervision for decoupled skin-and-skeleton learning. To obtain large-scale paired 3D skin-and-bone data for training SKEL-X, we propose a new anatomically anchored registration pipeline that reliably fits both the MHR skin and the articulated skeleton to raw CT scans, overcoming practical data issues such as surface sliding along the torso, table-contact flattening when lying down, and incomplete views. Using this pipeline, we build and release AnaForge, a massive public dataset of 4,729 CT-registered skin--skeleton pairs. Trained on AnaForge, SKEL-X reduces vertebral-center error from 5.4 to 3.5 mm over SKEL on 100 held-out scans, removes 11.47 mm of surface sliding, and allows independent editing of outer skin and internal bones for clinical analysis and robotic interaction. As training data, AnaForge also improves robotic ultrasound kidney targeting. The code and model will be made publicly available at this https URL.

---


### 210. [Overlap Matching: Learning to Measure Information from Grouped Observations](https://arxiv.org/abs/2612.20361)

**<font color=#1a73e8>作者：</font>** Ludvig Bergenstråhle, Serena Yeung-Levy, Emma Lundberg  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How much do measurements reveal about the object that produced them? Bayesian experimental design uses the expected KL divergence of the posterior from the prior to select measurements, typically given a likelihood or simulator. We ask when the information in each set of measurements can be learned from grouping alone, knowing only which measurements come from the same object. Overlap matching fits posterior overlaps to the density ratio of same-object to independent measurement pairs and combines conditionally independent observations by multiplying learned evidence factors. Bounded groups expose only low-order moments of the population of observation laws. Distinct populations can agree on these moments yet assign different information to the same measurements, a phenomenon we call moment aliasing. When the moments identify the population, exact fit recovers the posterior over observation laws and information at every group size. Under regularity conditions, information error at each fixed size vanishes with training regret. Even without identification, exact fit on training packets of up to $b$ observations gives vanishing error as $b$ grows for packets of size at most $cb$, for any fixed $0<c<2$. On fixed finite alphabets, this range grows nearly quadratically. We demonstrate information recovery far beyond the training size in controlled populations and use learned information to guide sequencing allocation in simulated single-cell RNA sequencing.

---


### 211. [FaithfulEdit: Faithful, Fast, and Training-free Source-to-Target Image Editing via Schrödinger Bridge Transition](https://arxiv.org/abs/2612.20373)

**<font color=#1a73e8>作者：</font>** Shaoliang Xu, Zehua Chen, Andong Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Faithful image editing requires precise modification of instruction-relevant content while preserving instruction-irrelevant source information, including global image characteristics. Balancing these competing objectives remains challenging for fast training-free methods, often resulting in suboptimal editing performance. We present FaithEdit, which boosts editing performance by inherently strengthening the alignment between the generative process and image editing task, at both the framework and dynamics levels. At the generative framework level, FaithEdit models editing as an instruction-conditioned Schrödinger bridge from the source image to the target, with the source defining the boundary prior and the instruction guiding the transition. At the generative dynamics level, our designed Ornstein--Uhlenbeck reference dynamics jointly steers instruction-relevant content toward the target and regularizes instruction-irrelevant content to remain consistent with the source. To further improve sample-level fidelity, FaithEdit introduces a guided, shallow diffusion reverse process that refines the first-stage bridge result with a high-quality edit mask derived from its accumulated edit field at no additional computational cost. Unlike recent refinement strategies that treat the result independently of the source image, this mask anchors unedited regions to the source trajectory while allowing edited regions to gain detail and plausibility. Experiments on PIE-Bench show state-of-the-art performance in few-step editing, with substantial gains over ChordEdit in the fast setting. Our advantage can be extended to multi-step editing across pretrained models against strong baselines like FlowEdit and FlowAlign.

---


### 212. [GeoBanana: Unified Generative Learning for Remote Sensing Perception](https://arxiv.org/abs/2612.20380)

**<font color=#1a73e8>作者：</font>** Ruizhe Ou, Yong Li, Jiapeng Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote sensing perception spans individual objects, extended land-cover regions, continuous geometry, and spatial localization. Unifying these predictions offers an opportunity for annotations at different spatial granularities to jointly train a common predictor and for feedback on its outputs to guide further learning. Realizing this requires a shared representation that preserves task-relevant spatial information and connects supervision with output-level evaluation. We introduce GeoBanana, a unified generative learning framework that brings these elements together through text and image generation. We construct the GeoBanana Corpus, converting annotations from 16 public sources into 195,968 instruction-response requests across nine tasks while preserving spatial detail, referring context, and instance identity. Joint supervised fine-tuning (SFT) adapts a pretrained generator to these tasks. To extend this shared learning process to output-level feedback, we apply category-level reinforcement learning to generated semantic maps. The resulting model achieves 69.96% mIoU on UAVid and 77.62% on VDD, exceeding its SFT initialization by 2.01 and 6.77 percentage points, respectively. Improvements across all four semantic segmentation datasets demonstrate an effective feedback-driven learning path within the unified framework. The supervised model also performs well on referring segmentation, relative depth estimation, and visual grounding.

---


### 213. [Part-Conditioned Point Cloud Completion: From Whole-Shape Recovery to Controllable Part Reconstruction](https://arxiv.org/abs/2612.20387)

**<font color=#1a73e8>作者：</font>** Wenba Li, Xianrong Yao, Xiuheng Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing point cloud completion methods reconstruct whole objects and cannot control which semantic parts are generated. We introduce part-conditioned point cloud completion, which reconstructs specified parts from a partial point cloud and target part IDs. We construct the Part-conditioned Point Cloud Completion (PPCC) dataset by combining ShapeNetPart annotations with the PCN sampling protocol, covering single-part and multi-part targets. We adapt mainstream completion methods using a Transformer-based condition encoder, gated feature fusion, and top-k point-count selection. Alongside Chamfer Distance, we propose point-count prediction accuracy and part reconstruction accuracy. Experiments on several representative methods demonstrate the general applicability of the adaptation framework while revealing substantial performance differences across these methods.

---


### 214. [NDGCNet: A Unified Deep Framework for Cross-Type ncRNA-Drug Resistance Association Prediction](https://arxiv.org/abs/2612.20389)

**<font color=#1a73e8>作者：</font>** Hang Wei, Guangsheng Huang, Yali Peng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predicting ncRNA-drug resistance associations helps to understand drug response mechanisms at the molecular level and to promote precision cancer treatment. Despite recent progress, most existing computational methods remain fragmented: they are either tailored to a single ncRNA type or employ separate models trained on type-specific datasets, thereby precluding unified cross-type learning and the joint exploitation of shared resistance patterns. To address this limitation, we propose NDGCNet, a unified framework that integrates multiple ncRNA types into a single learning paradigm for cross-type ncRNA-drug resistance association prediction. Specifically, NDGCNet consists of three key components: (i) a CNN-based multi-modal feature extractor that learns ncRNAs and drug attributes, with contrastive learning to enhance ncRNA type-aware discrimination; (ii) a cross-attention fusion predictor that captures shared resistance patterns across different ncRNA types by modeling interactions between ncRNA and drug representations; and (iii) a graph-constrained space mapping module that preserves neighborhood structures from ncRNA and drug similarity networks. Extensive experiments on miRNA-drug and lncRNA-drug resistance association prediction tasks demonstrate that joint training enables NDGCNet to outperform separately trained variants and state-of-the-art single-type methods, validating its model design for unified cross-type learning and generalization.

---


### 215. [How Does It Know Me? Interpreting and Negotiating Longitudinal Personalization](https://arxiv.org/abs/2612.20390)

**<font color=#1a73e8>作者：</font>** Zhigang Ni, Season Ji, Weinan Shi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Longitudinal assistants accumulate context and representations of their users, yet people may struggle to understand why an expected result does not appear or how to reshape an interpretation. We examine these experiences through a twelve-day deployment of Octopus, which uses everyday recordings and goals elicited through profile-building dialogue to generate short personalized suggestion cards. Twelve exit interviews and targeted record checks show three difficulties. Participants struggled to explain absent results and decide what to try next. They recognized concerns in representations while contesting scope, emphasis, or rationale. In one retained case, accepting a card changed a profile priority without specifying what was endorsed. Participants also found value in recording review and dialogue before a card appeared. We argue that longitudinal personalization becomes an interaction object in its own right: people negotiate how the system interprets them and how it interprets their responses.

---


### 216. [ATRNet-SOS: A new dataset around the world in 1,800 pairs of high-resolution, large-size, near-synchronous, semantic-enriched optical-SAR images](https://arxiv.org/abs/2612.20400)

**<font color=#1a73e8>作者：</font>** Xiaodong Chen, Weijie Li, Yongxiang Liu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce ATRNet-SOS, a large-scale dataset that addresses the inherent spatio-temporal misalignment and semantic fragmentation in existing multimodal SAR resources. It comprises 1,800 globally distributed, large-size optical-SAR image pairs with sub-meter resolution and near-synchronous acquisition within 24 hours, effectively mitigating cross-modal discrepancies induced by temporal changes. To bridge the semantic gap, we curate over 122K registered patch pairs and provide multilevel captions that simultaneously support scene-level understanding and instance-level reasoning. These properties establish ATRNet-SOS as a comprehensive resource for SAR-language learning. Building upon it, we propose ATRCLIP, which utilizes optical privileged supervision to enhance SAR visual representation and vision-language understanding. Extensive experiments on visual representation learning and downstream tasks consistently demonstrate the value of both ATRNet-SOS and ATRCLIP, providing a solid foundation for future multimodal SAR research.

---


### 217. [MemoFlow: Memory-Anchored Flow Matching for Coupled Trajectory Imputation and Forecasting](https://arxiv.org/abs/2612.20403)

**<font color=#1a73e8>作者：</font>** Jiayang Wu, Yonghao Wu, Jiahao Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Real-world trajectory forecasting rarely receives pristine observations: occlusions, detector dropouts, tracking switches, and packet loss interrupt historical motion sequences, hiding changes in velocity, heading, and intention. Crucially, missing-history and future-motion uncertainties are structurally coupled: distinct plausible past completions imply different kinematic states and future distributions. Existing paradigms break this coupling. Two-stage impute-then-forecast pipelines and mask-conditioned predictors collapse historical ambiguity into a single recovered trajectory or latent context, while standard generative flows transport unstructured Gaussian noise across ambiguous gaps and memory-based predictors suffer from boundary mismatches or neighbor blurring. We propose MemoFlow, a memory-anchored conditional flow matching framework unifying historical imputation and future forecasting in one mode-preserving transport process. MemoFlow replaces Gaussian priors with a structured multimodal source distribution via two coupled stages: Trajectory Memory Retrieval (TMR) retrieves distinct, smoothly observation-aligned motion modes using mask-aware kinematic keys and relevance-aware endpoint coverage, while Conditional Flow Adaptation (CFA) performs within-mode variational residual refinement and observation-preserving flow transport to produce matched completion-forecast pairs. Across Argoverse 2 and all five ETH/UCY scenes, MemoFlow achieves consistent state-of-the-art accuracy over general, incomplete-history, and generative baselines across missing patterns, ratios, and agent types. Under 50% mixed missingness on Argoverse 2, it lowers future minADE by 30.1%, minFDE by 28.4%, and history reconstruction error by 32.1% over MoFlow, at 1.13 ms per query (885 Hz) with 35.2% fewer parameters than Trajectron++.

---


### 218. [Mars-ENS: a lightweight ensemble model for probabilistic weather and dust forecasts on Mars](https://arxiv.org/abs/2612.20405)

**<font color=#1a73e8>作者：</font>** Minjong Cheon  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Weather forecasts are needed for the entry, descent, landing and surface operations of Mars missions, and airborne dust is the leading hazard. However, machine-learning emulators trained on Mars reanalyses have so far been deterministic, and their dust forecasts have not been shown to improve on persistence. Here we develop Mars-ENS, a lightweight ensemble model with 20 million parameters, which is trained on the OpenMARS reanalysis to predict winds and temperature on 35 levels, surface pressure, surface temperature, CO2 ice and the column dust optical depth up to 10 sols ahead. In two Mars years that were not used during development (1,062 forecasts of 50 members), the ensemble mean of Mars-ENS has a lower root-mean-square error than persistence and climatology baselines in 95% of all combinations of variable and lead time; the surface pressure error is 3.1 Pa at 1 sol and 8.5 Pa at 10 sols. Against a spherical Fourier neural operator and a U-Net trained on the same data, the error is lower in 96% and 99.9% of the combinations. Its probabilistic forecasts of dust growth reach areas under the ROC curve of 0.74-0.85. Prescribed-dust and leave-one-storm-out experiments on global dust storms show that Mars-ENS reproduces the atmospheric response to the 2018 storm once the dust is given, with errors 18-33% lower in the free atmosphere, and that the growth of a global storm is forecast only for storms contained in the training years. A sparse autoencoder traces this forecast growth to ten of 2,048 internal features of the network, some of which are active only in the year of a training storm. Mars-ENS thus provides a probabilistic reference for weather prediction on Mars that can be trained in less than eight hours on one graphics processing unit (GPU).

---


### 219. [Multi-Granular Information Flow Tracking for Mitigating Runtime Malicious Data Flows in RISC-V-Based SoCs](https://arxiv.org/abs/2612.20406)

**<font color=#1a73e8>作者：</font>** Dhruvakumar Aklekar, Naseeruddin Lodge, Chaitanya Bhure 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A RISC-V System-on-Chip (SoC) may combine untrusted parts: firmware with memory-safety errors and third-party crypto and interface blocks. Multi-Granular Information Flow Tracking (MG-IFT) gives each part the check that suits its cost. Explicit byte tags, kept in two planes by a RoCC accelerator, protect firmware data at the instruction level. Frozen structural rules flag the AES engine's outputs for review at design time, where gate-level IFT (GLIFT) hardware would add 304% area. Precise GLIFT hardware in the SPI controller, fed each byte's instruction-level tag, checks chip-select and clock timing at run time for 63.5% of the controller's area. Because a flow does not prove a leak, we report what each check shows and misses. Triage flags both AES Trojans we inserted but not the SPI Trojan, which run-time GLIFT flags three transfers before its trigger. In a workload with both policies, all 221 attacks succeed without tags; with them, in simulation and on an FPGA, no attack reply is sent and no benign request raises an instruction-level alarm. Bulk software tags are faster on the board (median 2.1% against 3.8% of a request), so the hardware offers isolation and a trap, not speed.

---


### 220. [When Does Self-Consuming Training Match the Clean PAC Rate?](https://arxiv.org/abs/2612.20411)

**<font color=#1a73e8>作者：</font>** Shihao Wang, Xueru Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In self-consuming training, a classifier labels some of its successor's data. We study realizable binary classification on fresh inputs with hidden label sources. For known, varying mixing and flip probabilities, we characterize the value of each observation in clean examples at error $\epsilon$. Up to constants, the effective sample size for one release suffices for all later releases. Exact copies preserve the clean PAC rate. At fixed confidence and genuine share in $(0,1)$, a fixed positive flip rate costs a factor of order $\log(1/\epsilon)$. It also changes the consistency criterion for known shares $\rho_i$ from $\sum_i\rho_i=\infty$ to $\sum_i\rho_i^2=\infty$. No rule with hidden shares works on all decreasing schedules meeting this last condition.

---


### 221. [Focal Shift: Depth from Differential Parallax and Defocus](https://arxiv.org/abs/2612.20413)

**<font color=#1a73e8>作者：</font>** Hitoshi Nagata, Junjie Luo, Wei Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce Focal Shift, a camera with concurrent lateral and axial lens translations for efficient depth and optical flow estimation. It solves depth and, assuming subpixel scene motion, optical flow, in closed form from the combination of differential parallax and defocus. We show that this leads to higher depth accuracy than using either of the differential cues alone. On synthetic benchmarks with uniform optical specifications, Focal Shift achieves the longest working range among the previous, rule-based methods for both depth-only and joint depth-flow estimation at low computational cost. We present a prototype camera with a 12 mm total track length and a 0.6 mm baseline demonstrating joint depth and flow estimation over 0.4-1.2 m.

---


### 222. [The Statistical Value of Lyapunov Stability in Reinforcement Learning](https://arxiv.org/abs/2612.20418)

**<font color=#1a73e8>作者：</font>** Chenbei Lu, Zaiwei Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning for long-running tasks, such as robotic and queueing control, must achieve high reward while maintaining stability. Tracking errors and queue lengths can grow without bound, so finite data can cover only part of the state space. We show how a global stability constraint makes learning in countably infinite MDPs effectively finite: negative Lyapunov drift concentrates long-run occupancy near a finite region, the Lyapunov core. We propose a model-based algorithm, LyCore, which samples drift uniformly in the core, estimates rewards and transitions more precisely near its center, and uses a known stabilizing policy outside it. We show that, with high probability the resulting policy is globally stable and near-optimal among stable policies sharing a fixed reference action. With the other parameters fixed, the polynomial dependence on reward accuracy $\varepsilon$ is $\varepsilon^{-\max\{2,\nu\}}$ for performance learning and $\varepsilon^{-\nu}$ for stability learning, where $\nu$ describes how the core grows with its radius. We prove the matching upper and lower bounds for stable near-optimal policy learning up to logarithmic factors in a broad parameter regime. A multi-shell experiment tests these accuracy exponents, and nonlinear voltage control on the IEEE 33-bus feeder illustrates the performance.

---


### 223. [Conditional Benefits of Pretraining for Seismic Monitoring: A Systematic Evaluation](https://arxiv.org/abs/2612.20419)

**<font color=#1a73e8>作者：</font>** Wang Xinghao, S. Mostafa Mousavi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pretrained foundation models (PFMs) have outperformed conventional deep learning methods in many scientific fields owing to their generality across tasks and data, and the seismology community has begun to apply them to seismic monitoring. However, the contribution of pretraining itself has not yet been evaluated systematically and rigorously. Here we compare each pretrained model with its randomly initialized counterpart of the same architecture and with a no-backbone baseline, on the single-station tasks of phase picking, origin time estimation and epicentral distance estimation. The evaluation covers five adaptation methods, four data levels, and models pretrained on text, speech, time series and seismic waveforms. We find that the value of pretraining is conditional: it helps when downstream labels are scarce, the backbone is frozen, or the test data are out of distribution. With abundant in-distribution labels and a trainable backbone, a randomly initialized model can reach the same performance after adequate training. The same pattern holds across these pretraining modalities, and neither a larger model nor more pretraining leads to better downstream performance. Moreover, an unsuitable macro-architecture affects downstream performance far more than pretraining does, as in origin time estimation, which depends on bidirectional attention. We also find that the common practice of using one learning rate for all models and training them for a fixed step budget distorts the measured pretraining gain. For instance, in more than one third of the settings, the conclusion drawn at an early fixed step differs from the one at convergence. Our results indicate that future seismic foundation models should target low-label transfer and out-of-distribution generalization, adopt an architecture suited to the monitoring tasks, and be validated through strictly controlled comparisons.

---


### 224. [A Multimodal Approach to Detect Driver Drowsiness](https://arxiv.org/abs/2612.20440)

**<font color=#1a73e8>作者：</font>** Mayur S. Gowda, Viswanath Talasila, S A Raafay Umar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Driver fatigue, manifesting as drowsiness and loss of concentration, poses a significant risk to road safety. We present a novel real-time approach for detecting driver fatigue by combining feature recognition, head pose estimation, and eye gaze tracking. Utilizing 3D landmarks from the MediaPipe framework, our method provides a comprehensive assessment of driver alertness in both real-world and controlled environments. Our system leverages the YOLOv5 algorithm for feature recognition to extract crucial driver cues and employs advanced 3D facial landmarks from MediaPipe for precise head and eye position estimation. This multimodal approach effectively evaluates driver concentration and alertness, focusing on critical fatigue indicators such as drowsiness and yawning. The face mesh, with 468 facial landmarks, calculates head position, eye position, and blink patterns to accurately identify signs of sleepiness. A total of 17 subjects participated in the data collection, driving the car under various lighting conditions and 13 subjects for in lab data collection under different lighting conditions. This diverse dataset was instrumental in training and testing the model, ensuring its robustness and adaptability to real-world scenarios. By integrating these techniques, our approach offers robust detection of driver fatigue and concentration levels, enhancing road safety.

---


### 225. [Arc-Length Neural Swipe and Tap Decoding Across Alphabetic and Brahmic Keyboards](https://arxiv.org/abs/2612.20442)

**<font color=#1a73e8>作者：</font>** Mike Sun  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Neural swipe decoders trained on time-resampled touch streams perform well when touch callbacks arrive evenly, yet mobile event delivery can stall during host-app UI work, bunching samples together. Scaling a single keyboard binary across dozens of scripts also strains compact 1-byte tries once Indic abugidas exceed 64 non-ASCII symbols. We describe a zero-copy mmap C++ keyboard engine supporting tap and swipe input across 91 alphabetic and abugida languages (96 language packs, 180 layouts) within 320 KiB of dirty heap. Building on FUTO Swipe's 2D cosine-basis CTC spatial head, we discard touch timestamps and parameterize trajectories by equispaced arc-length differential geometry in a 1.49 MiB FP16 convolutional encoder. In matched-capacity comparisons, temporal resampling retains a 1.25 percentage-point advantage on low-jitter traces with language context, but an injected 80 ms UI stall lowers its Top-1 accuracy by 1.73 percentage points (3.23 percentage points context-free), whereas arc-length features remain unchanged and reach 93.03% Top-1 across 46,204 public English test swipes. Separately, reclaiming 90 UTF-8-disjoint byte codes under a 96-symbol per-pack ceiling preserves 1-byte trie transitions across all packs. On retargeted swipe trajectories for a 48-key Hindi Devanagari layout, the shared encoder achieves 96.01% in-vocabulary Top-3 recall without language-specific retraining.

---


### 226. [SSN++: Layerwise Subspace Networks for Low-Bandwidth Pipeline Training](https://arxiv.org/abs/2612.20447)

**<font color=#1a73e8>作者：</font>** Evan Markou, Thalaiyasingam Ajanthan, Sameera Ramasinghe 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Subspace networks (SSNs) make pipeline-parallel training communication-efficient by constraining every layer to write into one shared low-dimensional subspace. This ensures lossless compression of activations and gradients at pipeline boundaries. This shared subspace, however, limits the expressivity of the model, and with it the loss an SSN can reach relative to an uncompressed transformer. We propose SSN++, which removes this constraint without additional communication. We let each layer, attention and the MLP within it, and each group of their hidden features write into a subspace of its own. Together, these exceed the rank of the shared subspace at equal parameters. We add learned gates that choose what each layer passes on, and we introduce a norm-preserving orthogonal transform that losslessly transports each compressed activation from one layer's subspace into the next. Because the compressed activations of preceding tokens have already crossed the boundary, we also decode each layer's input from them with a learned causal filter, raising its rank beyond one subspace. We also show that the random subspaces of SSNs and SSN++ spread activations like rotation-based quantisers, which makes their communication amenable to quantisation, and we spend the saved bits on a higher rank. Our approximation theory and measurements during training, on models from 229M to 2B parameters, support each choice. Across all sizes, SSN++ outperforms a parameter-matched SSN in loss and eval accuracy at equal communication. Relative to the uncompressed transformer, we close 58 to 78% of the matched SSN's loss gap with quantised communication, while training 12 to 26 times faster per update over 200 Mb/s links. Most of the loss that compression costs can thus be recovered without extra communication, making training over internet-grade links a more viable alternative to a single data centre.

---


### 227. [Breaking the Training Wall in Neural Cryptanalysis: $L^2(Q)$ Rao-Blackwell Privileged Bridging](https://arxiv.org/abs/2612.20452)

**<font color=#1a73e8>作者：</font>** Xin Chen, Xiutao Feng  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Neural differential distinguishers implicitly aggregate complex differential hulls, yet consistently stall well below the information-theoretic round limit. We show this ceiling is primarily an optimization wall: in deep rounds, binary real-versus-random labels retain unit variance, burying stochastic gradients in mini-batch noise, while black-box neural scores lack a composition rule across cipher splits.
We introduce $L^2(Q)$ Rao-Blackwell Privileged Bridging, a framework exploiting white-box intermediate states offline during training while remaining strictly black-box online. Over a balanced joint trajectory distribution $Q$, it establishes an exact, assumption-free $L^2(Q)$ advantage decomposition for any bijective iterated cipher. Under the standard independent round-key assumption, regressing onto the intermediate posterior is Bayes-equivalent to binary-label regression while eliminating early-round label variance. In practice, regressing onto $d$-channel ZCA-whitened bridge features recovers the projected online posterior and amplifies parameter gradient signal-to-noise ratio by $\Omega(1/\sigma_1)$ ($>10^2\times$ in deep rounds).
Under strict black-box testing (up to $2^{26}$ ciphertext pairs), our method extends single-key neural distinguishing by two full rounds ($>5\sigma$ confidence) where end-to-end training collapses to random guessing: advancing PRESENT-64 from 8 to 10 key-protected rounds and GIFT-64-128 from 7 to 9 rounds (cutting 8-round data complexity by $44.8\times$). On SPECK32/64, it removes manual curricula at 7-8 rounds. Across all three ciphers, it substantially outperforms classical differential and prior end-to-end baselines. As an architecture-agnostic training wrapper, it also unlocks unmodified DBitNet on 9 standard rounds of PRESENT-64 and 9-round GIFT-64-128 where end-to-end training fails.

---


### 228. [DuplexFlow: Projection-Guided Dual-Frame Flow Matching for RNA 3D Structure Generation](https://arxiv.org/abs/2612.20455)

**<font color=#1a73e8>作者：</font>** Yujing Bian, Kaixiong Zhou  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> RNA 3D structure generation must capture both global backbone organization and local backbone-nucleobase geometry. Existing frame-based generators use a single backbone frame per nucleotide and reconstruct nucleobases from templates. We introduce DuplexFlow, a sequence-free flow-matching model with an absolute backbone frame and a nucleobase frame defined relative to it, explicitly generating nucleobase positions and orientations. A dual-stream SE(3)-equivariant denoiser maintains specialized backbone and nucleobase states coupled through local geometric message passing. During denoising, a fixed geometric operator corrects selected bond lengths and angles at adjacent nucleotide linkages. The resulting coordinate changes feed back into subsequent message passing, providing local physical guidance without an auxiliary projection loss. For unconditional generation of 40-150-nucleotide RNAs under a matched backbone-level protocol, DuplexFlow increases scTM validity from 0.358 to 0.454 (26.8% relative improvement) and reduces mean MolProbity clashscore from 29.28 to 17.49 (40.3%) relative to RNA-FrameFlow. Expanding the neighborhood raises validity to 0.533 at the cost of diversity and novelty. For full-atom evaluation, RNA-FrameFlow uses backbone-conditioned template reconstruction, while DuplexFlow uses generated nucleobase positions and orientations. Under these respective pipelines, DuplexFlow reduces mean full-atom clashscore from 169.52 to 106.99 (36.9%) and gRNAde perplexity from 1.627 to 1.551 (4.7%). These trends persist across 50-100 integration steps. Ablations show that projection feedback improves designability and steric quality beyond postprocessing alone.

---


### 229. [Q-Spec-Phase: Multimodal Spectral Reconstruction with Phase Encoding and Shared Low-rank Quadratic Readout](https://arxiv.org/abs/2612.20466)

**<font color=#1a73e8>作者：</font>** Yuhan Jiang, Matthew Otten, Qunying Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> High-dimensional spectra are often generated by a small number of underlying sources, suggesting that reconstruction should exploit structure shared across spectral channels. We introduce Q-Spec-Phase, a compact architecture for reconstructing spectra from partial or complementary observations. The model learns how the observations activate a small set of shared spectral components. It uses learned phase interactions to form the latent representation and a shared low-rank quadratic readout to produce non-negative source activations. We evaluate Q-Spec-Phase on simulated X-ray fluorescence reconstruction from transmission and partial fluorescence measurements. Component ablations show that both the nonlinear phase representation and the structured quadratic readout improve reconstruction at comparable model sizes. Q-Spec-Phase most accurately preserves spectral shape at every tested training size from 60 to 700 samples, while its learned spectral components consistently align with the ten elemental sources in the withheld energy range. At full training size, Q-Spec-Phase achieves X-ray reconstruction accuracy comparable to that of the strongest baseline, using 38% as many parameters. The same architecture, with 8,710 parameters, also achieves the highest PSNR on two of three RGB-to-hyperspectral benchmarks.

---


### 230. [Decoding Sparse LPN at Constant Noise](https://arxiv.org/abs/2612.20475)

**<font color=#1a73e8>作者：</font>** Tianpei Lu, Cong Wang, Bingsheng Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We map the phase diagram of sparse LPN (exact weight $k$ without replacement, constant $\eta\in(0,1/2)$) near logarithmic $k$, separating unconditional bounds from OpenAI's Boolean tensor contraction bound (Theorem~D.1). Let $W=n/\sqrt{\log n}$. Unconditionally: (1) Below capacity ($m=\lceil Dn\rceil$), exact ML identifies the secret (up to complement at even $k$) for $\min(k,n-k)\gg\log n$; for $\log n\ll k\le(\log n)^{O(1)}$, steepest single-bit descent cleans any word below the volume threshold in $O(nk)$ operations. (2) With $M=\lceil n^{1+\varepsilon}\rceil$, anchored overlapping blocks with symmetrized batched ML run in poly space and extend support restriction to constant noise, giving time $2^{O(n2^{-\Omega_\varepsilon((\log n)^{1-s})})}$ for $k=\lceil(\log n)^s\rceil$ ($0<s<1$), $2^{O(W)}$ up to $(2\varepsilon-\delta)\log n/\log\log n$ (improving space and constant over reported $n^{O(\ell)}$ SoS/SDP bounds), and $2^{o(n)}$ for $1\ll k=o(\log n)$. (3) Past the support-restriction wall at $k=\lceil(\log n)^2\rceil$, we pin down the shortest pair-check length uniformly over all $\binom{n}{2}$ pairs as $\ell_{ij}=n/(\varepsilon\log n+\log\log n+\log(\mathrm{e}\varepsilon)+o(1))$, give a length--time tradeoff on a reused reservoir via history-only prefix smoothing, and reduce $2^{O(W)}$ recovery to critical-density $r$-list XOR ($N=2^{d'/r}$, uniform in $r$), equivalent to a one-bit distinguisher. Assuming Theorem~D.1, we compute the distance profile of any $m\times n$ binary matrix ($m=O(n)$, $E$ ones) in poly space and deterministic time $2^{O(n\min\{1,\log(2+E/n)/\sqrt{\log n}\})}\operatorname{poly}(n)$, staying $2^{o(n)}$ up to $E/n=2^{o(\sqrt{\log n})}$ and lifting the $2^{O(W)}$ poly-sample threshold to $k\le c_\varepsilon\log n/\log\log\log n$. Closing the $\log\log n$ gap at $k=\lceil(\log n)^2\rceil$ remains open.

---


### 231. [One Concept, Three Vectors: How the Contrast Format Shapes Activation Steering](https://arxiv.org/abs/2612.20485)

**<font color=#1a73e8>作者：</font>** Shuhe Wang, Yulia Otmakhova, Jey Han Lau 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A steering vector is as good as the contrastive prompts it is constructed from, but how those prompts are designed is rarely treated as a choice in its own right. We compare three contrast formats on the same source-target concept pairs: multiple-choice questions (MCQ), which varies a committed answer label; the Hangman format, which varies a list of related words; and Winograd-style contrasts, which we introduce, where the two prompts differ only in one event-structural variable such as the agent or the order of two compared entities. Across three lexical steering tasks (causal attribution, comparative magnitude and negation), we find that Winograd vectors generally perform the best in both steering success and minimal damage to unrelated contexts. To understand their nature, we experiment with sparse-autoencoders and a counterfactual completion metric, and find that all three vectors encode the core concept but each adds a component of its own: relational for Winograd, lexical for Hangman and an answer-label format for MCQ. Given these results, we suggest treating the contrast formats as a deliberate design choice, as they encode different signals that will be passed on to the steering vectors. The dataset and code can be found at this https URL

---


### 232. [S-SURE: Recovering Multiple Forgotten Samples from Noisy Machine Unlearning](https://arxiv.org/abs/2612.20490)

**<font color=#1a73e8>作者：</font>** Hoang-Trung Le-Pham, Kim-Hung Le  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine unlearning supports the right to be forgotten by removing the influence of sensitive training data from a deployed model upon request. However, adversaries can exploit unlearning artifacts, including checkpoint updates in approximate unlearning and aggregated gradient-derived signals in an exact-oracle setting, to reconstruct forgotten data. Existing unlearning inversion attacks struggle with batched deletions because per-sample contributions are aggregated, while approximation error and representation drift further degrade recovery. We propose S-SURE, an unlearning inversion attack that formulates multi-sample recovery as a noisy Blind Source Separation problem. S-SURE applies ICA to separate per-sample feature contributions and uses a Frobenius regularizer on the effective unmixing operator to empirically stabilize optimization, as reflected in more consistent downstream reconstruction in both the evaluated approximate-checkpoint and exact-oracle regimes. Across the CIFAR10, CIFAR100, and STL10 benchmark datasets, with FC, ConvNet, and ResNet18 architectures, S-SURE enables source-wise recovery for deletion batch sizes up to 32, although pixel fidelity is limited for ConvNet and ResNet18. It achieves average relative PSNR improvements over the strongest baseline of 77.6%, 33.3%, and 14.7% for FC, ConvNet, and ResNet18 under the exact-oracle regime, and 75.3%, 23.5%, and 10.0%, respectively, under approximate unlearning. Frobenius regularization yields an absolute PSNR gain of up to 6.72 dB in our experiments.

---


### 233. [Periodic Refresh of Direct Feedback in Dense Neural Networks](https://arxiv.org/abs/2612.20498)

**<font color=#1a73e8>作者：</font>** Xingcheng Fu, Xianjun Chen, Zhihao Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How often should a dense network recompute the map from its output error to each hidden layer? DenseLocalNetwork periodically constructs these maps from the current weights and the mean activation derivatives of a minibatch. Between refreshes, every hidden layer projects the same output residual through its cached map. We separate the errors due to sharing a map across examples, reusing it over time, and normalizing it. For one hidden layer, refreshing an unnormalized map at every step exactly recovers the backpropagation direction for the same loss. A comparison with the Local Pheromone Network separates feedback accuracy from synapse selection. We give an example in which exact feedback still disrupts a previously learned prediction. Across six small single-threaded CPU benchmarks, momentum SGD took 1.10 to 1.62 times as long per step as direct feedback with a 16-step refresh interval. Five configurations had identical leading matrix operation counts for both methods. At approximately equal training time, mean accuracy over three seeds was 95.76% on downsampled MNIST versus 94.81% for the best recorded backpropagation variant. The corresponding gap on CIFAR-100 with fixed features was +0.03 percentage points with one hidden layer and -0.35 with three. These results identify a practical trade-off between update frequency and accuracy in small dense models.

---


### 234. [Prototype Quantisation for On-Device Open-Vocabulary Recognition: Protocols, Pitfalls, and Catalogue Capacity](https://arxiv.org/abs/2612.20510)

**<font color=#1a73e8>作者：</font>** Bibin Wilson, Ajith Jacob  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Edge vision programmes increasingly need to recognise a catalogue that changes after the device ships - new SKUs in retail, new part numbers on a manufacturing line, new asset classes in logistics. With a conventionally supervised classifier every such change triggers data collection, retraining, revalidation and a fleet-wide firmware reflash, a recurring cost that weighs heavily on total cost of ownership. Open-vocabulary models remove that cycle: they store one embedding vector, a prototype, per recognisable class, so adding a class means writing a vector rather than retraining a network. On microcontroller-class hardware the binding constraint then moves from the network to that table - the prototype table, not the model, decides how large a catalogue a device can serve. This paper presents a systematic study of how that table should be stored for a sub-1,MB open-vocabulary model. We show that the storage protocol in common use leaves substantial capacity unclaimed, and that a change in quantisation granularity - one scale per embedding coordinate rather than one per class - makes 4-bit prototypes statistically indistinguishable from full precision and 2-bit prototypes viable at approximately one accuracy point. For a representative 512KB prototype budget this raises the deployable catalogue from 2048 to 8192 classes on unchanged hardware. Because the change concerns how the table is written rather than how the model is trained, it requires no retraining, no revalidation and no new hardware, and can be adopted by devices already in the field. We trace the effect to a single high-energy coordinate of the CLIP text embedding interacting with Matryoshka prefix truncation, confirm the mechanism across three teacher encoders, and validate all headline results against three independently pretrained models.

---


### 235. [AI Reliance and Critical Thinking: A Taxonomy of Definitions and Measures](https://arxiv.org/abs/2612.20512)

**<font color=#1a73e8>作者：</font>** Sahar Babaei, Saeed Nosratabadi, Parisa Omidmand  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Relying on generative artificial intelligence (AI) may weaken critical thinking, but studies name, define and measure reliance differently. This systematic review compares these approaches and maps which links between the two have been tested. Searches with no start date, up to August 2026, yielded 69 empirical studies. AI dependence and AI reliance were the most common terms. More than half of the studies gave no definition, and the same terms were defined either as excessive or harmful use or as a neutral extent of reliance. Most studies used self-report; only 15 of 43 questionnaire studies reported their items. The link from AI reliance to critical thinking was tested often but almost always cross-sectionally, while its reverse direction, change over time and proposed explanations were rarely or never tested. The review offers a taxonomy of terms, definitions and measures, an item-level questionnaire inventory and a map of tested and assumed links.

---


### 236. [Generalized Graph Structure Learning](https://arxiv.org/abs/2612.20523)

**<font color=#1a73e8>作者：</font>** Jiayang Su, Mengmeng Zhan, Tao Tong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Self-supervised graph structure learning has gained significant attention due to its ability to uncover latent relationships among the nodes in the graph structures. However, most of them ignore the generalization ability for graph representation learning, and thus producing representations to fit the training objective well but to unseen data bad. Besides, existing graph fusion strategies usually ignore the node diversity by treating different graph structures as equally important for all nodes. In this paper, we propose a new self-supervised multi-graph structure learning method to address the above issues. To do this, we improve the generalization ability of representation learning through two sequential modules. First, we randomly mask elements in the original feature matrix to generate multiple feature matrices. We then conduct multiple graph structure learning to recover the masked elements, aiming at learning the randomness among nodes. We further prove our method achieves the generalization ability. Given multiple representations for every node, we investigate a fusion generalization module to fuse them for achieving the generalization ability again as well as to consider the node diversity. Finally, we investigate a graph contrastive learning to improve the effectiveness of representation learning. Experimental results on benchmark datasets demonstrate the effectiveness of our proposed method, compared to SOTA methods. The code is released at: this https URL

---


### 237. [Beyond Unimodality: Length-Minimizing Ordinal Conformal Prediction Sets with Controlled Fragmentation](https://arxiv.org/abs/2612.20524)

**<font color=#1a73e8>作者：</font>** Zijian Zhang, Zichuo Wang, Yuanjie Shi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Conformal prediction (CP) provides finite-sample marginal coverage for ordinal classification, but existing methods return either a single interval or an unrestricted subset that may be fragmented. These two extremes create a trade-off: a single interval may span low-probability valleys under multimodal uncertainty, whereas a fragmented subset may be difficult to interpret and use in downstream decisions. To flexibly control how fragmented prediction sets can be, we augment the coverage-efficiency objective with a hard per-sample budget of at most $M$ contiguous intervals. The formulation recovers the single-interval family of ordinal CP at $M=1$ and the unrestricted family when the interval budget is removed ($M=\infty$). We instantiate the few-interval case with a new algorithm, length-minimizing ordinal conformal prediction sets (LMO-CPS), which finds, for each input and probability-mass target, the shortest region satisfying this budget. Since these pointwise-optimal regions need not be nested across mass levels, they cannot be calibrated directly as a conformal family. We therefore score each label by the smallest mass at which it enters an optimal region, producing the nested family required for split-CP calibration. Filling the shortest gaps then enforces the budget without reducing coverage. We prove exact per-sample length optimality of candidate regions before calibration, finite-sample marginal coverage for the final sets under exchangeability and minimality of gap filling. Across six benchmarks, held-out selection uses multiple intervals on the three datasets with substantial multimodality, reducing set size by 6.7%-25.2% relative to minimum-length conformal prediction sets at comparable coverage, and returns to one interval in most trials elsewhere. Compared with unrestricted ordinal prediction sets, LMO-CPS remains close in set size while enforcing the interval budget.

---


### 238. [VoxWeave: Watertight Mesh Reconstruction via Differentiable Parametric Surfaces](https://arxiv.org/abs/2612.20533)

**<font color=#1a73e8>作者：</font>** Dongdong Bai, Tiantian Liu, Junyu Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing watertight meshes from multi-view images is essential for downstream tasks such as physical simulation, 3D printing, and industrial design. Despite substantial recent advances in 3D reconstruction, the reliable recovery of watertight meshes remains challenging. Most existing methods optimize learnable scene representations by minimizing differentiable losses. However, watertightness is inherently a discrete topological property that cannot be rigorously enforced by gradient-based data-driven optimization alone. To address this limitation, we present VoxWeave, a novel approach for modeling and reconstructing watertight meshes from multi-view images. VoxWeave uses a hybrid scene representation that combines the grid-aligned connectivity of occupied voxels with the local geometric expressiveness of Bézier patches. It outputs high-quality watertight meshes through a two-stage training pipeline, in which a rule-based conversion module bridges the two stages. We demonstrate that our method produces watertight meshes for all test objects, whereas no baseline method achieves. Our method also trains substantially faster and achieves reconstruction quality competitive with or superior to that of the baselines. The resulting meshes can be used directly in downstream simulation and fabrication workflows.

---


### 239. [One Surface, Two Modalities: Surface-RealizableCross-Modal Adversarial Camouflage](https://arxiv.org/abs/2612.20541)

**<font color=#1a73e8>作者：</font>** Zhixiang Huang, Xinbo Nie, Huang Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Adversarial vehicle camouflage against visible (VIS) and long-wave infrared (IR) detection must remain effective across both modalities while satisfying shared geometric and material constraints. Perturbations optimized independently in image space offer substantial freedom but need not satisfy shared geometric and material constraints. We are the first to formulate this challenge as a surface-realizability problem, where vehicle geometry and material attributes jointly constrain the attainable cross-modal adversarial responses. To address this problem, we propose a geometry-guided, rendering-aware framework. Specifically, we construct candidate layouts that conform to vehicle geometry and optimize shared color, emissivity, roughness, and metallicity for each fixed layout through differentiable VIS-IR rendering and joint detector feedback. Independent joint validation selects the layout-attribute configuration that minimizes the average worst-modality detection score. We further investigate temperature-field replay as an optional extension to improve generalization under unseen thermal conditions. Experiments on four detector architectures demonstrate improved joint attack success, with ablations confirming the complementary effects of geometry and material attributes.

---


### 240. [WorkMem: Evolving Workspace Memory for Long-Horizon Agents](https://arxiv.org/abs/2612.20547)

**<font color=#1a73e8>作者：</font>** Zirui Tang, Ruoyu Chen, Le Zhou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-horizon agents must carry work across sessions while goals, decisions, and constraints evolve. Since new user instructions rarely restates this history, agents must (1) recover requirements established in earlier messages, meetings, and documents; and (2) determine which decisions still apply and what they imply for the current task. Drawing on real-world workflows in Lark and Doubao Work, we formulate Evolving Workspace Memory as the maintenance of evidence-grounded task requirements across an evolving workspace. It separates the evidence of what happened (Workspace Context) from a revisable account of what that evidence implies for subsequent work (Workspace Memory). When a team decision changes the acceptance criteria for the next deliverable, memory must reflect the change while preserving earlier records and carrying forward requirements that still apply. To help agents carry these revisions across tasks, we propose WorkMem, a user-centric memory system that organizes workspace records into a temporal graph and uses hierarchical replay to reconstruct work episodes across timescales and distill them into source-linked memory. Agents consult this memory and its supporting records to determine which requirements apply, while new outcomes and feedback inform subsequent revisions. We evaluate this approach on three public memory benchmarks and on ProjectBench, a benchmark we build to test whether agents can recover current requirements from evolving work histories. Its 41 questions draw on 12 months of authorized workspace records from two participants in Lark and require connecting evidence across sources and over time. WorkMem scores highest among the evaluated methods on all four benchmarks, exceeding the strongest ProjectBench baseline by 16.16 percentage points in weighted score.

---


### 241. [Unlocking the Potential of Weighting Methods in Federated Learning Through Communication Compression](https://arxiv.org/abs/2612.20567)

**<font color=#1a73e8>作者：</font>** Valery Parfenov, Nail Bashirov, Daniil Medyakov 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern machine learning problems are frequently formulated in federated learning domain and incorporate inherently heterogeneous data. Weighting methods operate efficiently in terms of iteration complexity and represent a common direction in this setting. At the same time, they do not address directly one of the main obstacle in federated and distributed learning - communication bottleneck. We tackle this issue by incorporating compression into the weighting scheme. We establish the convergence considering both exact and stochastic oracles. Finally, we evaluate the practical performance of the proposed method on classification problems.

---


### 242. [Higher-order Graph Neural Networks for Maximum Constraint Satisfaction](https://arxiv.org/abs/2612.20570)

**<font color=#1a73e8>作者：</font>** Yingzhi Tao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Constraint satisfaction problems (CSPs) provide a general framework for problems in which assignments must satisfy a set of constraints, while MAX-CSP seeks to satisfy as many constraints as possible. Graph neural networks such as RUN-CSP offer a learning-based approach to these problems, but standard message-passing GNNs have expressive limitations associated with the one-dimensional Weisfeiler-Leman test and store information mainly at individual variables. Inspired by set-based k-GNNs, this study proposes TwoSet-RUN-CSP, which extends RUN-CSP with a recurrent state for every unordered pair of variables while retaining its original variable messages, unsupervised objective, and variable-level output. Experiments on MaxIS, Max-2SAT, and regular MaxCut show that the proposed model improves size generalisation on MaxIS, with the improvement becoming more pronounced as graph size increases and reaching 4.81% at n=1600, while showing a small performance decrease on Max-2SAT and a clearer decrease on Regular MaxCut. A local-only ablation further shows that removing sampled global pair connections has little effect on MaxIS and Max-2SAT, but causes a much larger performance decrease on Regular MaxCut. These results suggest that pair-level recurrent representations can be useful when they match the structure of the task, but do not provide a general advantage across binary MAX-CSPs.

---


### 243. [AU-MambaFER: Anatomically Grounded Prototypes with Mamba Temporal Modeling for Imbalanced Dynamic Facial Expression Recognition](https://arxiv.org/abs/2612.20571)

**<font color=#1a73e8>作者：</font>** Theophilus Ezra Nugroho Pandin, Yi-Zeng Hsieh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic facial expression recognition (DFER) in the wild faces two problems. Most models learn class representations from labels alone and ignore how facial muscles produce expressions. In addition, minority classes such as Disgust and Fear are rare in training data and are often missed. In this paper, we propose AU-MambaFER, a DFER framework that anchors emotion prototypes in the Action Units (AUs) of the Facial Action Coding System (FACS) and models temporal dynamics with Mamba state space models. Specifically, we build class prototypes from a FACS AU knowledge matrix. A geometry-preservation loss keeps the cosine similarity of these prototypes close to the AU Jaccard similarity of their classes. We then model the frame sequence with stacked Mamba blocks and sum the logits of a linear head and the AU anchor head. In a three-seed ablation on one DFEW fold, Mamba raises the Weighted Average Recall (WAR) in every seed but not the Unweighted Average Recall (UAR). Additionally, we reduce class imbalance at three levels: weighted sampling of the data, prototype diversity in the features, and per-class temperatures at the decision boundary. On DFEW, AU-MambaFER reaches a 5-fold mean UAR of 68.43%, the highest among the compared visual-only methods. On FERV39K, a variant with learnable anchors instead of the AU prior reaches 46.39%. On MAFW, the 5-fold mean UAR is 44.32%. On DFEW, Fear recall reaches 51.66%. The code is available at this https URL.

---


### 244. [On Communication-Efficient Training of Ensembles in Federated Learning](https://arxiv.org/abs/2612.20578)

**<font color=#1a73e8>作者：</font>** Valery Parfenov, Mikhail Aleksandrov, Daniil Medyakov 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In recent years, ensemble ideas have found parallels in federated learning (FL). Specific ensemble learning formulations under the federated setup involve information exchange between clients during the training process, making the classic FL communication bottleneck a critical issue. Importantly, the resulting communication patterns differ from those studied in traditional communication-efficient FL methods, placing ensembling outside their analytical scope. In this work, we close this gap by extending classic communication-efficient techniques to the ensembling setting and introducing a new mechanism specifically tailored to it. We instantiate these ideas in four algorithms and provide convergence guarantees for each under the smooth non-convex setup. We further support our theoretical findings with experimental results on image classification tasks.

---


### 245. [PACT: Pre-Action Conditioned with Team Attention for Open Ad Hoc Teamwork](https://arxiv.org/abs/2612.20584)

**<font color=#1a73e8>作者：</font>** QingSong Shi, Qinglin Wang, Shenghua Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Open ad hoc teamwork requires an autonomous agent to cooperate with unfamiliar teammates without prior joint training. Under partial observability, the agent must infer team information from local observations while the active team changes in size or type. Existing methods improve team-state inference, but how effectively the inferred information is converted into coordination remains unclear. Our analysis of representative existing methods reveals a counterintuitive empirical phenomenon: improved team-state inference can coincide with lower test return across observation scopes. This evidence motivates a shift from what is inferred to how inferred information is organized. We therefore propose a new coordination model: Pre-Action Conditioned Team Attention for Coordination (PACT). Many existing methods use one representation to jointly encode the inferred state and the information required to evaluate all actions. PACT instead conditions attention on each action over the inferred state, producing an action-conditioned coordination representation for each action. This design provides greater representational capacity for each action. Experiments across three environments, two open-team settings, and multiple observation scopes show that PACT outperforms baselines in most tested settings. Ablations and representation analyses support its design, while cross-method experiments show that PACT benefits diverse coordination methods across multiple settings.

---


### 246. [Learning Multi-View Structured Prediction via Graph Proxy Networks](https://arxiv.org/abs/2612.20590)

**<font color=#1a73e8>作者：</font>** Yongquan Shi, Yueyang Pi, Weijun Huang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-view learning aims to derive comprehensive instance representations by exploiting complementarity and consistency across views or modalities. However, the inherent heterogeneity of multi-view data often makes it highly challenging for models to learn coherent patterns, thereby undermining prediction reliability. Existing methods typically impose conditional independence assumptions when modeling both sample- and view-level marginal distributions, which can yield predictions that are locally plausible yet globally inconsistent. In this work, we make an attempt to formulate multi-view learning as a structured prediction problem, building upon pairwise conditional random fields. Our formulation jointly models intra- and inter-view output dependencies, ensuring globally consistent predictions in the multi-view space. Learning such a model is nontrivial, however, as it involves optimizing a maximin game with high-cost inference. Inspired by the intrinsic connection between joint and marginal distributions in Markov networks, we propose to learn a proxy problem that approximates the optimization objective, enabling efficient derivation of a near-optimal solution by directly learning networks on graphs. Extensive evaluations across diverse real-world multi-view scenarios demonstrate that our method outperforms the baselines by a large margin.

---


### 247. [PolicyKF: Learning to Control a Kalman Filter](https://arxiv.org/abs/2612.20605)

**<font color=#1a73e8>作者：</font>** Taihong Yang, Junmiao Hu, Long Zhuang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Kalman noted estimation-control duality; learned policies have since reshaped control by mapping sensory evidence to actions. Filtering has not followed: model-driven filters still infer noise under an assumed model family before updating, so reliability hinges on that family and mismatch often forces reselection or retuning. Inspired by legged locomotion, PolicyKF is an interpretable filter-control framework: a small recurrent policy uses dimensionless innovation statistics as sensors, bounded actions on an analytic Kalman filter as actuators, and filter error dynamics as the plant. Backpropagation through the filter uses only reference states in the main loss, without reinforcement learning, amortizing inference into training; runtime needs only nominal noise covariances, without noise-family models or online inference. On a common four-state robust-filtering benchmark, three sizes (widths 16/32/64) use fixed 5213, 13901, and 45101 multiply-accumulates per step, cheaper than 14, 4, and 0 of 20 default variational Bayes recursions; one parameter set beats the retrospective per-family best of 54 baseline configurations on 14 of 15 training families. Both larger sizes beat their per-scenario best on most of eight published benchmarks; beyond training families, PolicyKF beats the per-condition best on most within-trajectory mechanism combinations. For measurement outliers, learned single-step weights are closer to the Bayes reference than classical robust weights; under ambiguity, trade-offs follow the training distribution. Overall, PolicyKF covers more scenarios at similar cost, beats the best retrospective baseline on most composite-noise conditions with one parameter set, and is explainable and predictable via single-step weights and training distributions. Code: this https URL (public after journal submission).

---


### 248. [Narrowing the Sequential Calibration Gap from Both Sides](https://arxiv.org/abs/2612.20611)

**<font color=#1a73e8>作者：</font>** Ethan Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In sequential calibration a forecaster announces a probability for each bit of an adversarial binary sequence, and its $\ell_1$ calibration error after $T$ rounds should be small. The optimal expected error has been known to lie between $\Omega(T^{0.54389})$ and $O(T^{0.66295})$, with both bounds proved through the sign preservation game with reuse, whose value on $n$ cells with $m$ requests we write $S(n,m)$. We narrow this gap from both sides, to $\Omega(T^{0.5548})$ and $O(T^{0.65574})$, and we find a barrier to closing it. For the upper bound, a new reduction lets the forecaster track observed rather than expected residuals; the noise then costs one logarithmic allowance per counter, where earlier reductions paid a global square-root term. Any game bound $S(n,m)\le C(nm)^{d/2}$ for $m\le n$, with $d<1$, then yields error $O(T^{2/(4-d)}\log^2T)$, where the best previous reduction gave $T^{(3-d)/(5-2d)}$ from the diagonal case of the same bound. With the game bound of Dai and Fishelson this gives $O(T^{0.65914})$, and a labeler that extends theirs improves their exponent from $d\approx0.9657$ to $d=0.95$. For the lower bound, our pointers insure the signs of a block before they commit to them, and an oblivious pointer plays each block in a mode hidden from the labeler. A frontier principle and a variant of the potential argument of Dagan et al. turn these pointers into $\Omega(T^{0.5548})$ against oblivious adversaries, and hence against adaptive ones. As a second main result, we show that whatever the value of the game, the exponents that our upper-bound reduction and the lower-bound reduction of Dagan et al. extract from it differ by at least $5.8\cdot10^{-4}$, so computing the game exactly cannot settle the calibration exponent through these reductions. We also find the exact request count of the zigzag pointer, and show $S(n,n)\ge c n^{0.5699}$.

---


### 249. [Sharing Random Ranks for Label-efficient Evaluation of Neural Networks](https://arxiv.org/abs/2612.20624)

**<font color=#1a73e8>作者：</font>** Haifeng Sun, Guojun Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Two classifiers can place the same image in different confidence bins. If each bin requires a uniform sample of a prescribed size, how many labels can the evaluations share? We prove that assigning a common random rank to records that never compete in a bin cannot increase any record's probability of requiring a label. For two partitions with equally sized bins, bipartite matching minimizes expected label cost for arbitrary quotas. We quantify the cost of requiring independent bins. For crossing partitions with equal bin sizes and a common non-census quota, every design achieving full reuse increases aggregate error variance for some label assignments. Across 270 neural evaluation configurations, matching reduced expected label cost by 10.48% on average relative to a shared random ordering. Requiring independent bins for one model rules out at least 71.83% of the available savings on average. On 10,000 Fashion-MNIST images, savings ranged from 2.29% to 14.30% for confidence bins and from 0.48% to 1.37% for predicted classes. These results separate the benefits for bin reporting from the precision of overall model comparisons.

---


### 250. [Synthesizability-Guided Discrete Diffusion Model for Molecular Generation](https://arxiv.org/abs/2612.20626)

**<font color=#1a73e8>作者：</font>** Haokun Zhao, Sharvaree Vadgama, Kunhuan Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Molecular generative models can propose candidates with favorable predicted properties, but are not guaranteed to generate synthesizable molecules. Candidates that are hard to synthesize cannot readily enter wet-lab experiments. Computer-aided synthesis planning (CASP) tools provide route-specific evidence towards synthesizability, but are too slow to integrate into generation. In this paper, we introduce SynGuide, a planner-supervised guidance method for masked discrete diffusion that distills CASP outcomes into a noise-conditioned guidance signal. We define a fixed-budget retrosynthetic-accessibility (RA) label indicating whether a CASP tool finds a route to purchasable building blocks within a fixed search budget. We then train a noise-conditioned predictor of the RA-label, and combine its gradient with a docking objective under a normalized multi-objective rule to guide the generation. Under RA-label guidance, the measured planner solve rate increases by 22.4% relative to the unguided backbone. Across three protein targets, combining the two objectives raises the hit rate by 145-152% relative to unguided sampling, while either objective alone is worse than the combination. This work provides a practical way to incorporate planner-derived synthesizability objectives into molecular generation without placing expensive retrosynthesis searches in the sampling loop.

---


> [!TIP]
> 当前位于：**201-250**（第 5/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
