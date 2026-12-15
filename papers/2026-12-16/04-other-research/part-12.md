# 📦 其他研究 | 2026年12月16日

> 本类共 **595** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**551-595**（第 12/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | **551-595**

---

### 551. [ShinySDF: Neural Surface Rendering for Anisotropic Reflectance](https://arxiv.org/abs/2612.22592)

**<font color=#1a73e8>作者：</font>** Albert Barreiro, Roger Marí, Rafael Redondo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing objects with anisotropic reflective materials is challenging because their appearance depends jointly on surface geometry, local tangent-frame orientation, and spatially varying specular properties. Density-based neural rendering can reproduce view-dependent effects, but volumetric geometry often yields fuzzy surfaces and unstable normals, limiting accurate anisotropic reconstruction. We introduce an interpretable anisotropic reflectance representation compatible with both density-based and surface-based neural rendering, instantiated by ShinyNeRF and the proposed ShinySDF. The framework uses an Anisotropic Spherical Gaussian (ASG)-based directional encoding parameterized by tangent orientation, specular concentration, and anisotropy strength. A pretrained ASG2vMF module approximates each ASG lobe as a compact mixture of von Mises-Fisher distributions, enabling efficient directional encoding and direct control of highlight orientation, sharpness, and elongation. ShinySDF couples this shared appearance model to a coarse-to-fine signed distance function (SDF) representation. A coarse SDF provides a smooth geometric anchor, while a residual SDF recovers fine-scale surface detail. Surface normals are derived from the refined SDF and, together with the predicted tangent orientation, define coherent local reflection frames that tie anisotropic appearance to the reconstructed geometry. Experiments on synthetic and real-world anisotropic objects show that ShinySDF achieves the most consistent overall performance across rendering and geometry metrics, including the lowest normal errors on all synthetic benchmarks, while remaining competitive in novel-view synthesis. The recovered material parameters also support coherent post-training editing of anisotropic appearance.

---


### 552. [YoDAN: Non-autoregressive Handwritten Paragraph Recognition with Line-level Queries](https://arxiv.org/abs/2612.22602)

**<font color=#1a73e8>作者：</font>** Denis Coquenet  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The handwritten text recognition task is traditionally handled by a line-level two-stage pipeline, combining a segmentation stage and a recognition stage. A recent trend has focused on end-to-end page-level recognition by relying on autoregressive decoding strategies. While the former approach involves limited context and language modeling, the latter is prone to long inference times. This paper focuses on paragraph text recognition as a compromise. We propose YoDAN (You Decode All-at-once Network) that recognizes the whole text from a paragraph image through a non-autoregressive prediction stage, reaching a favorable trade-off between recognition performance and prediction time than the state-of-the-art approaches. The model associates a set of queries to each text line. The queries of all lines are processed all together in a single transformer decoding stage to drastically reduce the inference time while benefiting from the whole context. The proposed method reaches an average character error rate of 2.43\% across 6 datasets, the best among CTC-based approaches. It trails the most accurate autoregressive approach (DAN, 1.88\%) by 0.55 CER points, while being 172 times faster. Source code and trained models will be released upon acceptance.

---


### 553. [From Posed Toward Spontaneous Facial Expressions: A Ground-Truth Ceiling in Emotion Recognition under HMD Occlusion](https://arxiv.org/abs/2612.22608)

**<font color=#1a73e8>作者：</font>** Karam Tomotaki-Dawoud, Birgit Nierula, Mert Akguel 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Facial emotion recognition (FER) in virtual reality (VR) is challenging because head-mounted displays (HMDs) occlude the upper face, which carries important emotional information. Previous research shows that multimodal fusion of lower-face video and upper-face electromyography (EMG) can overcome this challenge for posed emotional expressions. This paper is a diagnostic study of that evaluation paradigm rather than a systems contribution: holding the model constant, we ask whether the same approach generalises to spontaneous expressions, and whether electrodermal activity (EDA) adds discriminative value. In a within-subject study (N=20), participants re-enacted emotional faces (posed) and reacted to affective scene images (spontaneous). Our central finding is negative but informative: posed-expression recognition (F1 = 0.44) substantially outperformed spontaneous recognition, with cross-domain transfer yielding only marginal absolute improvement (F1 = 0.12 to 0.21) - still near the seven-class chance level. Analysis of participants' self-reports shows that this gap is not solely a model limitation: stimulus-intended labels systematically diverged from subjective experience, with three of seven categories collapsing onto a single undifferentiated aversive response. This ground-truth ambiguity imposes a ceiling on achievable accuracy that is independent of model architecture. Adding EDA provided no discriminative information beyond video and facial EMG. We argue that evaluation paradigms based on posed expressions may systematically overestimate real-world FER capability, and derive concrete recommendations for stimulus selection, labelling, and evaluation of spontaneous FER in VR.

---


### 554. [Robustness and Out-of-Distribution Generalization in Object Detection and Instance Segmentation Models](https://arxiv.org/abs/2612.22626)

**<font color=#1a73e8>作者：</font>** Johannes Theodoridis, Johannes Maucher, Andreas Schilling  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In this work, we contribute a comprehensive and standardized comparison of deep learning methods for object detection and instance segmentation with a focus on model robustness and out-of-distribution (ood) generalization. More specifically, we are interested in the effect of model architecture and detection framework. Although it has become more common to report such metrics for classification models, data is largely lacking for downstream tasks. Another challenge is that the standard hyperparameters for training and evaluation have evolved in parallel with model development over the years. Instead of simply testing pre-trained models, we therefore revisit the literature and retrain many influential computer vision systems on the MS-COCO dataset using an updated and standardized setup. On average, our models improve the bounding box and mask performance of their respective counterparts in the literature by $+1.85$ and $+2.15$ $mAP$. In comparison, the average incremental improvement between consecutive methods in the literature is only $+0.45$ and $+0.65$ $mAP$, highlighting the importance of baseline tuning. In addition, we evaluate all models on the alternative label sets Sama-COCO and COCO-ReM, compute Boundary IoU scores where applicable and report robustness and ood-performance for NAO, COCO-O, COCO-C and Object-Centric Stylized COCO. For many detection methods, this is the first time that performance on these benchmarks is reported. Notably, we find that a well-designed model architecture can potentially offer similar or even greater gains in robustness and ood-performance than specialized data augmentation or simple model scaling. Finally, we contribute a unique longitudinal perspective by reporting all metrics for the entire training process alongside a corresponding TIDE error analysis.
Code, models and wandb runs: this https URL

---


### 555. [DEMO: Deep patch proposal network and multi-factor optimization for event-inertial odometry](https://arxiv.org/abs/2612.22628)

**<font color=#1a73e8>作者：</font>** Fuling Lin, Weipeng Guan, Peiyu Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event cameras offer a promising solution for pose tracking during high-speed motion and high dynamic range situations. Nevertheless, the sparse and motion-dependent nature of event data still poses significant challenges to both conventional and learning-based methods. To address this, we introduce DEMO, an innovative framework that integrates an event-based deep patch proposal network (PPN) with multi-factor optimization. The PPN identifies informative event patches from the feature representation used for data association, improving the consistency between patch proposal and correspondence estimation. Additionally, a cascaded non-maximum suppression (CasNMS) sampling strategy is proposed to select high-confidence patches with broad spatial coverage from the PPN score map. A unified sparse learning-optimization framework is further developed to seamlessly integrate the learning-based frontend with a factor graph optimization backend, decoupling the frontend via a differentiable bundle adjustment layer for flexible multiple constraint incorporation. The design enables tight integration of multi-factor optimization (e.g., IMU) and incorporates camera-proximity associations to enhance long-term consistency. Extensive experiments across diverse event-based real-world benchmarks demonstrate the state-of-the-art performance of the DEMO system. Specifically, we achieve remarkable reductions in pose tracking error, decreasing it by 75% on the UZH-FPV and by 67% on the Stereo-HKU compared to existing event-based benchmarks. Video demos and code are available at: this https URL

---


### 556. [CollaSpace: Consistency-Aware Space Collaboration for Contrastive Semi-Supervised Medical Image Segmentation](https://arxiv.org/abs/2612.22630)

**<font color=#1a73e8>作者：</font>** Qianying Liu, Zhuo He, Nanqing Guo 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in Semi-Supervised Semantic Segmentation (S4) combine ideas from consistency regularization, pseudo-labeling, and contrastive learning, but still struggle in scenarios of extreme data scarcity, e.g., 1% labeled data. This is primarily because existing methods rely on instantaneous quality indicators, such as one-time logit confidence or logit-representation consistency, to select unlabeled samples for training. These indicators are inadequate for assessing the model's dynamic state and often fail to identify reliable samples, especially during the highly noisy early stages of training. It leads to low utilization of unlabeled data and noisy pseudo-label propagation. We propose CollaSpace, an S4 framework that mitigates these issues by fusing information from logits and internal representations to improve the quality-quantity trade-off of pseudo-labels. At its core, a novel indicator called Consistency Count (CC) tracks each pixel's logit-representation consistency over time, providing a robust way to discover useful unlabeled pixels even in noisy conditions. Based on CC and confidence measures, we dynamically partition the unlabeled pixels into easy, ambiguous, and hard subsets. Ambiguous pixels, often discarded by prior methods, are refined using information from both supervision sources. Extensive experiments show state-of-the-art results on three medical benchmarks in low-label regimes, with effective transfer to natural image and remote-sensing benchmarks.

---


### 557. [Text-Bridged Contrastive Pretraining with Privileged CT Information for Chest Radiographs](https://arxiv.org/abs/2612.22637)

**<font color=#1a73e8>作者：</font>** João Renato Ribeiro Manesco, Yasmin Rodrigues Sobrinho, Gabriel Lino Garcia 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Chest radiography is one of the most widely used diagnostic imaging modalities in clinical practice, yet multimodal representation learning from chest X-ray (CXR) images and radiology reports remains fundamentally limited by the projection nature of radiographs. Findings that are subtle or inconclusive in a radiograph may be more clearly resolved in computed tomography (CT), which provides full volumetric information. In this work, we propose a tri-modal contrastive pretraining framework that uses CT as privileged supervision to enrich CXR representations, while requiring only CXR at inference time. Our main idea is to use the radiology report as a semantic bridge between CT and CXR-specific representation spaces, where, by aligning the text embeddings each encoder derives from the same report, volumetric semantics can propagate into the radiograph encoder without requiring direct CT-to-CXR image alignment. We additionally identify a distribution gap introduced by synthetic digitally reconstructed radiographs used during pretraining and show that gradient reversal improves transfer to real clinical radiographs in the zero-shot setting. On the BRAX benchmark, the proposed full model achieves the best zero-shot performance among all evaluated methods, improving mAP from 0.6649 to 0.6744 and AUC from 0.6118 to 0.6416 over BioViL-T, while the bridge-only variant achieves the strongest fine-tuned AUC of 0.7511. These results show that CT-privileged, text-bridged pretraining is an effective and deployment-friendly strategy for learning representations from chest radiographs. Code and pretrained weights are available at this https URL.

---


### 558. [ALiCE: Asymmetric Encoders for Composed Image Retrieval in Locked Spaces](https://arxiv.org/abs/2612.22649)

**<font color=#1a73e8>作者：</font>** Patrick Poirson, Chuong Huynh, Rohan Mahadev 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Composed Image Retrieval (CIR) searches a large image collection using a reference image and a natural-language modification, but practical systems face an asymmetric deployment constraint: documents can be encoded offline, while queries must be served online under tight latency. We propose ALiCE (Asymmetric Locked-image Composed Embeddings), a framework that decouples expensive offline indexing from latency-sensitive online query encoding. ALiCE fixes a strong pretrained vision encoder to define the document embedding space and learns a multimodal query encoder that maps a reference image and modification instruction into this space. Crucially, the query and document vision backbones need not match: the document index can be built once with a large encoder, while online queries are served by a substantially smaller encoder. To preserve fine-grained compositional cues in a single retrieval vector, we introduce Document-informed Attention Sliced Wasserstein Pooling (ASWP+), which combines global and distributional summaries and is initialized from precomputed document embeddings. Against BGE-VL-B/L baselines retrained with the same MegaPairs data, frozen document encoders, and training protocol, ALiCE improves CIRCO mAP@5 by 7.2 points at both scales. More importantly, with the PE-Core-G document index fixed, replacing the Giant query encoder with a Tiny encoder reduces query FLOPs by more than 10x while changing CIRCO mAP@5 by only 0.34 points. The same trend holds on PinPoint, including its explicit hard negatives. These results show that a strong offline document space can retain retrieval quality while the online query path remains lightweight.

---


### 559. [PRE-ACT+: Anticipating Accidents with Continuous Risk Supervision](https://arxiv.org/abs/2612.22654)

**<font color=#1a73e8>作者：</font>** Samet Hicsonmez, Eray Çakar, Nermin Samet 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accident anticipation aims to recognize early signs of an impending crash while avoiding false alarms during normal driving. Most existing approaches use binary supervision, which does not explicitly capture how risk evolves as an accident approaches. Building on our prior model PRE-ACT, we propose PRE-ACT+, which directly predicts continuous accident risk without auxiliary classification or preference-ranking objectives. We supervise the model with a continuous target that increases with temporal proximity to the collision. Experiments on the CAP and DADA subsets of MM-AU, Nexar, and DAD demonstrate improved anticipation performance over PRE-ACT and other baselines. We further show that pretraining on the large-scale CAP dataset improves downstream performance after fine-tuning on target datasets. To assess behavior throughout each sequence, we complement our previously introduced Separation Score with measures of pre-anomaly score variability and Temporal Ordering Accuracy (TOA), which quantifies how consistently predictions remain non-decreasing after anomaly onset. Together, these measures assess premature risk activation, score variability, and temporal ordering beyond conventional anticipation metrics. Code and pretrained models are available at this https URL

---


### 560. [CMO-Bench: Measuring Marketing Judgment of AI Agents Across the Digital Campaign Lifecycle](https://arxiv.org/abs/2612.22656)

**<font color=#1a73e8>作者：</font>** Guanyun Zou, Fei Ye, Tianyi Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Frontier AI agents perform strongly on coding and reasoning benchmarks, yet these advances have not produced reliable decision-making in economically consequential workflows such as digital marketing. We argue that this disconnect reflects a core evaluation gap: existing benchmarks reward closed-form answers or surface file completion rather than professional judgment under coupled budget, channel and compliance constraints. This paper introduces CMO-Bench, a benchmark designed to evaluate AI agents on decision-time marketing judgment across the full digital campaign lifecycle. Developed with senior marketing practitioners and grounded in the IAB Digital Media Buying and Planning Certification, CMO-Bench organizes 160 tasks across six work domains and three campaign stages. Tasks place agents in sanitized offline workspaces with post-hoc outcomes sealed out, while evaluation decouples file-delivery gates from 3,352 evidence-anchored binary criteria that credit valid alternatives. Current results expose a sharp execution-judgment chasm: across 13 frontier systems, agents pass file-delivery gates on 99.4% of attempts, yet mean scores span only 0.1272 to 0.2257 against a 0.9913 expert reference mean. Beyond ranking frontier systems, CMO-Bench provides a diagnostic instrument for closing the gap between fluent deliverable generation and commercially sound decision-making.

---


### 561. [Multi-Agent Differentiable Simulators](https://arxiv.org/abs/2612.22657)

**<font color=#1a73e8>作者：</font>** Matias Urzua, Anisoara Calinescu, Michael Wooldridge  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Differentiable simulators let gradient methods fit dynamical systems to data, yet multi-agent systems have largely stayed outside this development. We define the multi-agent differentiable simulator (MADS) by six characteristics, namely differentiability through discrete decisions, multiple agent types, typed relations, agent-aggregate feedback, a ranked structural prior and confined learning. Known domain facts enter in four certainty tiers, from exact invariants to behavioural closures, and gradients update only what that prior leaves open. We enforce this contract before compilation in mads-jax, a reusable JAX library, and build the Differentiable Agent-Based Simulator (DABS), a macro-micro economic engine evaluated on France (38,219 agents across firms, households and banks) with zero accounting faults and zero gaps. Reverse-mode differentiation computes the eight-forecast Jacobian for 84 parameters in 27.94 milliseconds on one GH200 graphics processor (2.80 forward runs against 85 for finite differences). Across 12 rolling refits from 33 starts (48 origins, 2008Q1 to 2019Q4), training lowers per-origin loss by 0.0545 (90 per cent interval [-0.0804, -0.0287]) and improves output and consumption forecasts. On identical 96-core Xeon silicon, DABS calibrates 84 parameters 520 to 4,159 times faster per start than the seven-parameter benchmark of Wiese et al. (2,741 to 21,924 times on a 700-watt H200). All 33 trained models pass four held-out regularities, conformal calibration lifts 90 per cent out-of-sample coverage from 11.1 to 88.9 per cent, and gradients solve an eight-quarter downturn policy in 5.49 seconds. Lifting accounting confinement during policy design understates true policy loss by 30.4 per cent, under-cuts interest rates by 48.8 basis points and more than triples excess public debt.

---


### 562. [DeltaLoop: Controlling Residual Writes in Looped Transformers](https://arxiv.org/abs/2612.22671)

**<font color=#1a73e8>作者：</font>** Yunkai Chai, Jiasong Han, Tong Zhu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped Transformers increase effective depth without adding parameters by reusing the same layers across multiple passes over a shared residual stream. Recent residual designs allow layers to selectively read earlier representations, yet leave the direction and magnitude of the updates they write unconstrained. Under weight sharing, we find that repeated passes through the same attention layers produce highly aligned updates. When combined with selective residual routing, these updates exhibit severe norm spikes and directional collapse across unrelated inputs. To address this, we introduce DeltaLoop, a looped Transformer that pairs single-stream depth routing with lightweight write control ($<0.1\%$ extra parameters). Before each shared output projection, it normalizes the attention context, softly erases overlap with the previous pass, and applies a bounded gate conditioned on per-head norms. Across IsoFLOPs scaling experiments, DeltaLoop consistently outperforms standard looped and multi-stream residual baselines, matches a $1.5\times$-compute standard looped model, and improves downstream accuracy. Its write control also benefits standard additive loops on its own and extends DeltaLoop reliably to deeper loops and block-level routing.

---


### 563. [Resource-Constrained Sampling for Long-Tailed Multi-Domain RLVR](https://arxiv.org/abs/2612.22677)

**<font color=#1a73e8>作者：</font>** An Li, Xuan-Zheng Lin, Min-Ling Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This paper studies training resource allocation in long-tailed multi-domain reinforcement learning with verifiable rewards (RLVR) for vision-language tasks. To guide allocation between data-rich head domains and data-scarce tail domains, we characterize each domain's response to prompt diversity and continued optimization through controlled single-domain experiments. Some domains achieve most of their gains with few distinct prompts and limited optimization, while others benefit from greater diversity and continued training. Sampling domains in proportion to their size or with equal probability overlooks these differences in learning potential. We introduce Reinforcement Learning with Resource-constrained Sampling (RLRS), a simple but effective approach that allocates training resources according to online estimates of domain learning potential. Within each selected domain, RLRS estimates prompt utility from mean absolute rollout advantages and samples higher-utility prompts more frequently. Because prompt reuse varies across domains, these estimates are based on different numbers of rollout observations. As utility estimates within a domain become more reliable on average, RLRS strengthens prompt prioritization. Experiments on visual question-answering tasks under long-tailed multi-domain training show consistent gains in overall accuracy over strong curriculum baselines.

---


### 564. [SliderField: Fast Dense Sliders via Gaussian Random Fields](https://arxiv.org/abs/2612.22682)

**<font color=#1a73e8>作者：</font>** Yu Duan, Silong Yong, Soo Ye Kim 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dense sliders give a user fine-grained continuous control of the strength of an edit, such as the age of a face or the speed of a motion in a video. Existing slider methods, however, render every strength as a separate generation, which makes a slider many times more expensive than a single edit. We observe that this computation is highly redundant: the frames of a slider differ only in the strength, and the velocity predicted by the network varies smoothly along the strength as well as along the denoising steps. Slider acceleration thus becomes a problem on a strength-by-step grid, in which one has to decide which cells to compute with the network and how to predict the rest. We present SliderField, a training-free method that answers both questions with a Gaussian random field fitted during sampling: the field predicts the velocities of the skipped cells from the computed ones, and its uncertainty determines where the network is run next. We evaluate SliderField on image and video models, on sliders with one and two attributes, and on samplers with 4 to 50 steps. At about four to five times fewer model calls, its result stays 3.5 to 27 times closer to the fully computed slider than that of the best step-caching method at the same cost, and, compared with simple frame interpolation between keyframes, it reduces the double exposures that appear when a slider changes geometry or content. In a human study, participants preferred SliderField over the accelerated baselines overall.

---


### 565. [A file-level catalog of cells and test conditions for leakage-aware machine learning on public battery data](https://arxiv.org/abs/2612.22685)

**<font color=#1a73e8>作者：</font>** Emanuele Nicoletti, Fabrizio Pittorino, Wesley Qi Tong Poh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Battery machine learning models learn from public data in which experiments often test several cells under one condition. Such cells form a condition group, and we call them twins. When twins fall on both sides of a split, the test includes conditions already seen in training. Whether this is leakage depends on the claim. Matching a split to the claim, and measuring how many test cells have a twin in training, needs file-level metadata that most public datasets lack. RedoX Battery Hub is a catalog of public battery datasets that provides it. Of 441 experiments, 434 have a specification of their test conditions. A metadata record describes the system, the cells, the tests and the supported tasks. A parser converts the raw files into one schema. An AI agent wrote these records, scripts checked them against the sources, and an author reviewed the unconfirmed cases. Split tools build splits matched to a claim and report the exposure of any split.

---


### 566. [Inverse Folding with Assignment Flow Matching](https://arxiv.org/abs/2612.22708)

**<font color=#1a73e8>作者：</font>** François Rozet, David Narganes-Carlon, Flaviu Cipcigan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Inverse folding is the task of designing protein sequences compatible with a given backbone and molecular environment. Leading approaches choose residues autoregressively, in a number of steps that grows with sequence length. In this work, we introduce InverseFlow, a message-passing neural network that updates all residues in parallel through continuous flow matching. We propose a simple formulation of assignment flow matching where the flow velocity is a closed-form function of the categorical denoising posterior, learned by cross-entropy. This lets us derive a second-order sampler that is accurate with few network evaluations. We benchmark InverseFlow on 1172 protein complexes from FoldBench. At matched diversity, InverseFlow improves native sequence recovery by 1.6-2.3 percentage points and refolding rate by 1.2-5.3 percentage points over LigandMPNN, while generating designs in a third of the GPU time.

---


### 567. [SOLID: Slot-Oriented Learning with Instance Denoising for Vehicle Routing Problems](https://arxiv.org/abs/2612.22716)

**<font color=#1a73e8>作者：</font>** Loc Nguyen, Nguyen Khanh Long, Nguyen Tran Minh Nhat 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Vehicle Routing Problems (VRPs) arise across many real-world constraint combinations. Recent neural combinatorial optimization approaches perform well on individual variants but often fail to generalize across unseen constraint combinations. We hypothesize that existing neural decoders entangle local feasibility signals (current vehicle state) with global structural signals (spatial organization of the instance), tying learned decisions to the training constraint set. We introduce SOLID (Slot-Oriented Learning with Instance Denoising), which separates these signals through a dual-pointer decoder with capped score-level gating. Node embeddings are compressed into routing-region representations via Slot Attention for global structure, paired with a node pointer for local feasibility. An auxiliary denoising objective regularizes the slots during training and is discarded at inference with no added cost. Across 16 VRP variants, including combinations unseen during training, SOLID consistently outperforms strong baselines, especially out-of-distribution. These results suggest that explicitly separating signals improves the generalization of neural routing models.

---


### 568. [On Persistent Socioeconomic Priors in Text-to-Image Models](https://arxiv.org/abs/2612.22723)

**<font color=#1a73e8>作者：</font>** Mohana Singh, Abhipsa Basu, Maya Raghunathan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The rapid proliferation of text-to-image (T2I) models raises significant concerns about the biases they propagate, particularly across geographic contexts. While prior work has established that these models, when conditioned on country prompts, often produce stereotypical socioeconomic representations, the mechanisms underlying this remains poorly understood. We investigate whether such biases stem from limited representational capacity or emerge during the generation process itself. Notably, we find that these models do not necessarily lack the representational capacity to depict diverse portrayals, yet they default to overwhelmingly imbalanced outputs. We then examine two potential upstream sources of bias, including the training data and text conditioning, and find that although both encode socioeconomic associations, neither sufficiently explains the magnitude of bias observed in default generations. Finally, through controlled editing and attribution analyses, we perform a mechanistic dissection of the diffusion process. Our experiments reveal (i) that socioeconomic bias is distributed across multiple components of the generation pipeline, including text conditioning and learned visual priors, (ii) an asymmetric rigidity that makes affluent portrayals of Global South countries substantially harder to induce than the reverse transition, and (iii) distinct semantic directions associated with different geographic tokens. Together, these findings provide new insights into how socioeconomic bias emerges during diffusion and motivate more principled approaches to debiasing and controllable generation. Code: this https URL

---


### 569. [Unpaired Image-to-Image Translation via Anchored Feature Alignment and Structural Preservation](https://arxiv.org/abs/2612.22726)

**<font color=#1a73e8>作者：</font>** Geonhee Han, Youngseo Kim, Dohyun Kim 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose ANCHORS, a novel framework that reintroduces explicit matching supervision into unpaired image-to-image translation. To overcome the limitations of indirect constraints like cycle-consistency, ANCHORS establishes explicit feature-space correspondences through two synergistic objectives: Anchored Feature Alignment, which dynamically identifies analogous semantic regions for target adaptation, and Structural Preservation, which utilizes higher-order relational affinities to maintain source topology. To ensure backbone-agnostic generalizability, we introduce a latent coupling mechanism that anchors these objectives to generative trajectories, enabling the use of pretrained priors without any architectural modifications. Extensive experiments on natural and medical imaging benchmarks demonstrate that ANCHORS achieves state-of-the-art performance in producing semantically and structurally consistent translations.

---


### 570. [YOLOEZ: A Graphical Interface for Data Labeling, Training, and Inference with YOLO](https://arxiv.org/abs/2612.22727)

**<font color=#1a73e8>作者：</font>** Michael Holm, Guang Lin  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> YOLOEZ is an open-source, cross-platform desktop application that provides a complete, no-code pipeline for developing and deploying YOLO11 (You Only Look Once) computer vision models. The application guides users through three independent workflows, including dataset labeling, model training, and inference. All functionality is exposed through a graphical interface built with PyQt5, eliminating the need for command-line interaction or Python programming. YOLOEZ supports both bounding-box object detection and polygon-based instance segmentation tasks, and is distributed as a standalone executable for Windows and Linux that requires no Python installation.

---


### 571. [HGS-Former: Hodge-Filtered Simplicial Reasoning and 2D Gaussian Splatting for Single-Image Deraining](https://arxiv.org/abs/2612.22742)

**<font color=#1a73e8>作者：</font>** Yuhan Chen, Wenxuan Yu, Kunyang Huang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Single-image deraining aims to remove rain streaks of varying shapes and orientations while preserving scene textures and structural details. However, existing methods rely primarily on implicit feature representations and often struggle to capture both the geometric characteristics of rain streaks and their higher-order spatial dependencies. To address this challenge, we propose HGS-Former, a single-image deraining framework that integrates Hodge-filtered simplicial complex reasoning with two-dimensional (2D) Gaussian splatting. Specifically, multi-scale anisotropic Gaussian primitives explicitly represent the positions, shapes, orientations, opacities, and colors of rain streaks, from which rain-layer priors are generated through differentiable rendering. Outgoing and incoming triangle interactions model higher-order dependencies among these primitives, while Hodge decomposition separates edge flows into exact and coexact components. The resulting topological responses are incorporated into geometry-aware attention. These priors further guide an encoder-decoder network that jointly models spatial- and frequency-domain features. The network combines Gaussian-guided channel attention with multi-scale rain-layer fusion to suppress rain streaks. The rain-free image is then reconstructed by subtracting the fused rain layer and applying a learned residual correction. Experiments on four public benchmark datasets show that HGS-Former achieves the highest PSNR among the compared methods and the best or tied-best SSIM, while maintaining competitive perceptual quality. These results highlight the benefits of combining explicit geometric representations with topological reasoning for single-image deraining.

---


### 572. [ReWAM: A Unified Framework for Representation-Centric Analysis of World-Action Modeling](https://arxiv.org/abs/2612.22746)

**<font color=#1a73e8>作者：</font>** Dongxu Wei, Minqing Huang, Tingguang Zhou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World-action models (WAMs) learn future scene dynamics alongside actions for autonomous driving, yet how world representations affect planning remains unclear. We propose ReWAM, a unified framework for studying how world representations shape planning. Under a common architecture, ReWAM instantiates inverse dynamics model, world model, and world-action model across nine representations spanning VAE latents, visual foundation features, and driving-specific BEV features, while making even implicit foundation latents visually inspectable as videos. We evaluate these models progressively through action recovery, appearance-agnostic world-action consistency, and planning, revealing aligned representation trends and an advantage for visual foundation representations. Within the same framework, we further compare world-action interaction paradigms and introduce a new method that directs world-prediction supervision to action generation during training while retaining action-only inference. ReWAM achieves strong planning performance, reaching 91.6 PDMS on navtest and 39.3 EPDMS on navhard. Its efficient variant retains 91.6 PDMS on navtest at 59 ms, 3.6x faster than inference with future-world generation.

---


### 573. [Explainable Federated Model for Carbon Emission Monitoring and Policy Support](https://arxiv.org/abs/2612.22748)

**<font color=#1a73e8>作者：</font>** Aleakhya Pandetia, Pranav M. Pawar, Mithun Mukherjeea 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Carbon emission is a common by-product of today intensive developments in multiple sectors that utilize natural resources. Undoubtedly, the unchecked emissions from direct and indirect sources significantly contribute to global warming and climate change. Therefore, regular monitoring and assessment of carbon output are crucial for achieving sustainable goals as well as informed policymaking. At the same time, due to the availability of advanced technology, it has become easier to obtain information about emissions and factors that affect them. However, most of these models take centralized data, therefore either raising privacy concerns or failing to provide actionable insights. This paper aims to propose a federated learning framework that enables decentralized training on emission data while ensuring data privacy. We consider an effective neural net model to build local client models, whose knowledge is aggregated for the global model under a federated framework for comparative analysis. Additionally, we incorporate SHapley Additive exPlanations (SHAP) for local and global level interpretability. This enables to generation of a text summary using the Chatbot API for human-understandable policy recommendations. The outcome of this paper is a policy recommendation system that utilizes federated learning and XAI to identify high-impact emission features and suggest targeted strategies to mitigate them. The proposed framework aims to guide policy-makers and environmentalists with data-driven insights for climate actions based on carbon emissions on both local and global scales. It is important to note that the combination of federated learning, explainability, and automated policy recommendation generation makes the framework practical.

---


### 574. [NoSeam: Exposing a Detection Gap in Whole-Frame Person Editing](https://arxiv.org/abs/2612.22751)

**<font color=#1a73e8>作者：</font>** Yanan Wang, Tianyi Wang, Shengcai Liao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Face-forgery evaluation covers identity swaps made by one pipeline: a face or head is generated locally and pasted back into the real frame, leaving a compositing seam. Recent editors such as VACE and UniVideo instead regenerate the whole frame, so no seam exists. Whether detectors validated on paste-back forgeries catch these edits is unknown, because no benchmark edits the same sources by both pipelines. NoSeam fills this gap: paste-back and whole-frame editors edit a common pool of source videos and reference identities, so sources, identities, encoding and real controls are shared across pipelines, and 29 detectors are scored against 10,051 real videos at 1% false-positive rate. Detection transfers poorly. The four strongest paste-back detectors fall from 67.2% recall to 21.9% on whole-frame head swaps. The edits that detectors miss are also hard for viewers to tell from real videos, so human review does not fill the gap. Interventions on fixed outputs identify two cues introduced by pasting: compositing boundaries and head blur. Restoring both raises the hardest whole-frame edits to paste-back-level AUC. Training on NoSeam raises Effort's recall on seven whole-frame editors absent from training from 35.8% to 67.0%, whereas GAN paste-back training alone lowers it. Detector coverage must therefore be tested across editing pipelines, not only across methods. NoSeam, released for research use under a data agreement, makes it measurable.

---


### 575. [Closing the Horizon Gaps in Sample-Efficient Offline Reinforcement Learning with Function Approximation](https://arxiv.org/abs/2612.22753)

**<font color=#1a73e8>作者：</font>** Sarina Xi, Tengyang Xie  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sample-efficient offline reinforcement learning with function approximation has attracted growing interest. However, how its sample complexity depends on the horizon remains unsettled. For a $\gamma$-discounted Markov decision process with effective horizon $H=1/(1-\gamma)$, under assumptions that allow polynomial sample complexity, the known bounds range from $H$ to $H^4$ for an $\varepsilon V_{\max}$-optimal policy, where $V_{\max} := R_{\max} H$. The two benchmark guarantees are $H^2$ for MSBO and $H^4$ for FQI, while the tightest lower bound is linear in $H$, inherited from the tabular setting. These gaps raise the question of what underlies such horizon differences. We show that one factor of $H$ is information-theoretic and is from offline data under function approximation, and two more arise from using the last iterate policy of non-convergent FQI iterates. Concretely, under a realizable and Bellman complete function class, and concentrability: (i) Under function approximation, sample complexity linear in $H$ is sufficient for a learner with generative access. However, a learner with only offline data needs $\Omega(H^2\ln(1/\delta)/\varepsilon^2)$ samples. This holds even for a class with only two candidate functions. The gap arises as sparse offline data can hide the informative states, which generative access reveals through repeated sampling. (ii) FQI with its standard output, the stationary greedy policy of its last iterate, has worst-case sample complexity $\Omega(H^4\ln(1/\delta)/\varepsilon^2)$, thus its known guarantee is tight. Our assumptions rule out typical sources of non-convergence. We show that under exact ERM, sampling noise alone can sustain a non-convergent cycle with large Bellman target drift, leading to the extra $H^2$. A known non-stationary policy built from the same iterates removes this drift and attains the $H^2$ dependence.

---


### 576. [RelScan: Open-Vocabulary Object Relations for 3D Scans with Query-Time Semantic Cracking](https://arxiv.org/abs/2612.22760)

**<font color=#1a73e8>作者：</font>** Soham Pahari, Mohammad Farukh Hashmi, M. Srinivas  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D scans of rooms, buildings, and streets are now collected at scale, and users want to ask them questions such as "which chairs are near a whiteboard". Existing open-vocabulary 3D methods store a feature vector per point or per object and answer a question by its cosine similarity to a text embedding. Such scores are not calibrated, they cannot express relations between objects, and the stored data is never improved by the questions that users ask. We present RelScan, a system that turns a 3D scan into an open-vocabulary object database. A scan is ingested once into an object relation, with one tuple per object that stores its geometry and its open-vocabulary evidence from geometry and, when available, images. Open-vocabulary predicates receive calibrated probabilistic semantics, and an open-vocabulary query language (OVQL) combines them with spatial and boolean operators. When no stored object can answer a query, semantic cracking creates the missing object and admits it only after it is verified. Under the protocol of a recent online mapping system, RelScan is better on all five metrics on Replica, including 24.7 vs. 8.5 strict instance AP. OVQL answers relational queries more accurately than embedding the whole phrase (22.6 vs. 17.7 AP50 on S3DIS), with an expected calibration error of 0.015 to 0.022 on five datasets. A query takes 0.8 ms instead of 8.8 s for re-processing the scan, and spatial joins over 1.2 million objects take 2.6 ms.

---


### 577. [Direct Text-Driven Humanoid Control as Motion Diffusion](https://arxiv.org/abs/2612.22772)

**<font color=#1a73e8>作者：</font>** Zichong Meng, Zeyu Han, Huaizu Jiang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-driven humanoid control either pairs a kinematic motion generator with a separate tracking policy or trains a direct action-space policy via teacher imitation. Both paradigms still rely on a separately trained tracker, incurring heavy compute and semantic degradation when plans cannot be tracked, or imitation errors that guarantee neither physical stability nor text alignment. We eliminate the separate tracking policy with DIRECT, training a direct text-driven humanoid controller in motion space as a motion diffusion model. Combining a denoising Transformer, a closed-loop proprioceptive action head, and a SuperMimic-style differentiable world model into one composite denoiser allows closed-loop actions to be learned implicitly without tracking teachers or action demonstrations. Operating in motion space further unlocks training and post-training in a pretrained motion representation space: frozen text-to-motion retrieval (TMR) perceptual and text-alignment supervision accelerates convergence by 3x in motion quality (FID) and over 5x in text alignment, while extending Representation Distribution Matching (RDM) to the motion domain enables teacher-free post-training for direct one-step generation from text. In practice, DIRECT cuts training compute by over 1,000x relative to two-stage pipelines while supporting both fast generation and zero-shot tracking. On BONES-SEED, one-step DIRECT substantially outperforms UniPhys and surpasses KIMODO + SONIC across train-only (156.6 vs. 205.4 FID; 72.7% vs. 58.5% whole-set R@3) and held-out evaluators (92.0% vs. 88.3% full-data and 87.3% vs. 86.2% test-only R@3). DIRECT also deploys zero-shot on a real Unitree G1 and extends to the physics-based SOMA character, while the zero-noise base model achieves 99.3% zero-shot tracking success with lower local pose error than SONIC (21.0 vs. 28.7 mm MPJPE).

---


### 578. [Recognition Without Refusal: Latent-Gated Safety Repair for Romanized Hindi and Hinglish in Tiny Aya](https://arxiv.org/abs/2612.22788)

**<font color=#1a73e8>作者：</font>** Divyam Gupta  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hindi speakers write in Devanagari, in Roman script, and in Hinglish code-mixing, but safety alignment is trained mostly in English.
We audit Tiny Aya Global on requests that are semantically matched across five forms and score replies with a three-judge panel validated against human labels.
Attack success is 10.7% in English and 21.4% in Devanagari Hindi, but 82.1% in Roman Hindi and 55.4% in Hinglish.
The model is not simply confused by these requests: asked directly, it separates harmful from benign ones well, its activations encode their harmfulness as strongly as in English, and its English refusal direction is shared across forms.
What fails is the activation of refusal.
We use this gap for an inference-time repair, LATENTGATE: a 12k-parameter probe on the model's own activations detects harmful requests in any form, and only flagged requests are re-answered through the model's English safety behaviour, with refusal-direction steering as a fallback.
On held-out request families, LATENTGATE lowers attack success averaged over the three Hindi forms from 50.0% to 12.8% (-37.2 pp, 95% CI [-50.0,-24.4]) and English from 15.4% to 0%, for a 3.8 pp rise in benign failures, with no change on Global-MMLU or IFEval.
It improves on conditional steering and on LoRA fine-tuning, which needs 2,400 times more trainable parameters to reach similar attack success and doubles benign failures.
Frozen and applied to five unseen Indic languages, it lowers pooled attack success from 28.6% to 5.6%.

---


### 579. [When Linguistic Annotations Hurt Downstream MT: Causal Evidence from Interlinear Glossed Bribri](https://arxiv.org/abs/2612.22789)

**<font color=#1a73e8>作者：</font>** Ernesto Garcia-Estrada, Carlos Escolano, José A. R. Fonollosa  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When neural machine translation (MT) models are trained to generate intermediate morphosyntactic glosses before translating extremely low-resource languages, translation quality often fails to improve. Prior work attributes this bottleneck to inaccurate generated analyses, resting on an untested premise: that the model actually conditions on the intermediate gloss rather than producing it post hoc. Using a newly assembled corpus of 13,999 interlinear glossed Bribri items -- a vulnerable Chibchan language -- of which 4,082 are naturally occurring and the remainder rule-generated, we test this premise directly via causal tag perturbations. Standalone gloss supervision teaches a 4B decoder-only model to gloss existing text accurately, with diminishing returns beyond 25% of annotations, but yields no reliable direct translation gain. When trained to generate glosses inline before translating, the model does condition on the gloss in its prefix: single-tag corruptions shift target realizations in 25-43% of decodes (0% for unrelated edits). Crucially, adding standalone gloss supervision more than doubles gloss adherence (66-88% flips) without improving self-generated inline glosses, degrading translation (-1.4 to -2.6 chrF across two seeds). Glossing existing text is annotation, whereas generating an intermediate gloss from the source language is planning; strengthening adherence to an unimproved plan amplifies its errors.

---


### 580. [BEP: Enforcing Energy Budgets for Individual Sessions in Adaptive Video Streaming](https://arxiv.org/abs/2612.22795)

**<font color=#1a73e8>作者：</font>** Yikang Qiao, Desen Zha, Jianye Zeng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Delivering high quality of experience (QoE) within a limited energy budget is challenging for adaptive bitrate (ABR) streaming. However, fixed energy weights cannot directly constrain individual session consumption under varying network conditions. We propose Budget Enforcement via Projection (BEP), which preserves the BOLA bitrate proposal, estimates the energy required for the remaining video, and adaptively allocates surplus energy to constrain each bitrate decision. Experiments on network traces demonstrate that BEP meets a 3.50 Wh budget in 92.9% of sessions, compared with 73.6% for weighted BOLA, while achieving comparable QoE. At a relative budget of 90% of BOLA energy, BEP improves adherence from 96.3% to 96.9% and QoE from 1.556 to 1.584 over uniform allocation with a safety margin of 0.90. Under the same relative budget, It achieves 96.6% adherence on smartphone power model. These results demonstrate the value of adaptive allocation for controlling energy consumption at the session level.

---


### 581. [Strategic Oscillation, Adaptive Memory, and Variable Neighborhood Search: A Framework for AI-Integrated Optimization](https://arxiv.org/abs/2612.22803)

**<font color=#1a73e8>作者：</font>** Fred Glover, Gary Kochenberger, Haibo Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Variable neighborhood search has popularized multi-neighborhood approaches for optimization. Previously, Strategic Oscillation (SO) employed multiple neighborhoods, varied move types, assessment functions, and feasibility checks (along with other search controls). Adaptive Memory Programming (AMP) introduced additional facilities to leverage past search information in decision-making. Rather than considering SO, AMP, and VNS as separate and/or sequential approaches, we show how they are related. VNS provides a specific approach for controlling neighborhood changes, while SO and AMP provide a more general facility for coordinating critical search components (including neighborhoods, assessments, moves, feasibility, intensification, and diversification) and for using past search information to make decisions. Thus, SO and AMP provide general principles for coordinating and learning from searches, while VNS provides a well-defined approach for multi-neighborhood search which highlights its benefits for optimization. Building on our understanding of how these approaches relate, we present an integrated AI-based optimization approach. Within this approach, decisions about neighborhoods, assessment functions, memory, intensification, and diversification are made based on both the current search situation and past search information. Our integrated approach effectively exploits the search terrain to extend the scope of adaptively controlled search beyond what neighborhood switching alone can achieve.

---


### 582. [ConstructionBench: How Does Collaborative Visual Construction Scale?](https://arxiv.org/abs/2612.22831)

**<font color=#1a73e8>作者：</font>** Jasin Cekinmez, Addison J. Wu, Thomas L. Griffiths 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Collaborating in the physical world requires agents to plan their work, keep track of progress, and coordinate their actions. How well do these abilities scale as AI agent teams grow? We introduce ConstructionBench, a benchmark where teams of AI agents work together to assemble jigsaw puzzles and 3D brick structures in a shared environment, where their actions can help or interfere with one another. Across frontier models, we find that larger teams generally build faster, but with diminishing returns. Doubling a jigsaw team from one to two agents yields a median 1.7$\times$ speedup, compared with 1.2$\times$ from 16 to 32 agents. Larger tasks benefit more from additional agents, but oversized teams can perform worse. Tasks requiring agents to move objects together take longer, but benefit more from additional agents than tasks without such constraints. ConstructionBench provides a foundation for studying how AI agents coordinate and build together in shared physical environments.

---


### 583. [AE3-TL: Faster and More Exact Page-Level Table Extraction with a Real-Time Detection Transformer](https://arxiv.org/abs/2612.22892)

**<font color=#1a73e8>作者：</font>** Usman Khan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Page-level table extraction recovers every table on a document page, together with its grid structure, cell text, caption and footer. On PubTables-v2, our re-run of the previous best model's released weights (POTATR) gets 85% of tables exactly right on pages with up to 20 cells, but only 40% on pages with more than 250 (exact match columns of Table 8, Appendix C). We present AE3-TL, which pairs the D-FINE real-time detection transformer with a relation head for captions and footers. Starting from an ImageNet backbone, it is trained on table crops and then on full pages, in about 200 H100-hours. Under the official scorer (v0.2.0), AE3-TL improves on POTATR on all six table metrics (GriTS, exact match and TEDS, each for structure and content), with paired 95% bootstrap intervals above zero. Exact table match rises from 64.5% to 73.7% overall (+9.2 points, 95% CI [8.4, 10.1]), from 85% to 87% on pages with up to 20 cells, and from 40% to 59% on pages with more than 250 cells. Per-page processing, including post-processing, is 3.0x faster on the same GPU. Code is available at this https URL and weights at this https URL.

---


### 584. [SeeNN Visualizer: A Holistic Way to Interpret Convolutional Neural Networks](https://arxiv.org/abs/2612.22894)

**<font color=#1a73e8>作者：</font>** Amina Izbassar, Luis Vitor Zerkowski  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> While numerous interpretability pipelines exist to demystify Convolutional Neural Networks (CNNs), they primarily focus on static, post-hoc explanations or class-specific feature visualizations. Consequently, there remains a critical gap in tools that visually and interactively capture how individual convolutional kernels evolve holistically across training epochs, independent of specific target classes. To address this, we present SeeNN Visualizer, an open-source interactive visualization and interpretability pipeline designed to foster intuitive comprehension of CNN training dynamics. Drawing inspiration from established MLP interpretability frameworks, SeeNN Visualizer bridges traditional CNN interpretability techniques with novel temporal tracking. It integrates classic paradigms, enabling users to author custom inputs, witness real-time filter activations, and observe animated dimensionality-reduced representations of the latent space, with visual tracking of evolving kernels throughout training. By synthesizing these approaches, our system provides a comprehensive, dual-perspective experience of both inference and training, offering deeper insights into what a network learns as it learns.

---


### 585. [DeepPCB: Can AI Models Function as Practical PCB Co-Designers?](https://arxiv.org/abs/2612.22897)

**<font color=#1a73e8>作者：</font>** Loren Ashfield, Daniel Rupawalla  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> DeepPCB is a benchmark of 14 printed circuit board (PCB) layout tasks drawn from 11 open-source hardware designs. Where components are placed and how they are connected affect how signals propagate, how power reaches each component, and how heat dissipates. Our electrical engineers defined 107 criteria for component placement and routing across the 14 tasks. We tested six models, running each task eight times per model. Of the 672 layouts, 652 (97%) were fully connected and passed KiCad's automated design rule check (DRC). Only 206 (31%) met every applicable engineering criterion. In layouts that passed DRC, models placed decoupling capacitors far from the pins they serve, failed to match the lengths of memory traces, and placed thermal vias outside the pads they were meant to cool. Across five of the six models, 99.8% of layouts were fully connected and passed DRC. Yet even the best-performing model met all applicable engineering criteria in only 44% of its attempts. To serve as reliable PCB co-designers, these models must apply the electrical and thermal constraints of each circuit far more consistently when placing components and routing traces.

---


### 586. [Unified Weakly Modular Function Guarantees](https://arxiv.org/abs/2612.22912)

**<font color=#1a73e8>作者：</font>** Rares-Mihail Neagu, Sriram Pemmaraju, Bijaya Adhikari  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Given a pool of unlabeled examples, which ones should we label together to maximize the information gained by a learning model? Given a large training dataset, which examples should we select so that their weighted gradients best approximate the gradient of the full dataset? These questions arise in batch active learning and gradient matching, respectively. Both problems can be formulated as maximizing a monotone set function under a cardinality constraint. A natural approach is batch greedy, which selects in each round the items with the largest individual marginal gains. The performance of batch greedy is characterized by the submodularity and supermodularity ratios $\gamma$ and $\eta$, which capture how the joint gain of a set of items differs from the sum of their individual gains. The standard approximation guarantee of $1-e^{-\gamma\eta}$ never exceeds $1-1/e$ of the optimum, even for modular functions, on which batch greedy is optimal. We bridge this gap by incorporating curvature $\alpha$, the largest fraction of its marginal gain that an item can lose as the selected set grows. We prove that batch greedy attains at least $\frac{1}{\alpha}(1-e^{-\alpha\gamma\eta})$ of the optimum. This guarantee approaches $\gamma\eta$ as $\alpha$ tends to zero and recovers optimality for modular functions. We also derive a complementary guarantee based on inverse curvature, which captures how much marginal gains can increase. A unified recursive argument establishes both guarantees and recovers six known results. In batch active learning with label noise variance of at least $0.3$, our combined guarantee proves that batch greedy achieves greater information gain than a uniformly random set of the same size in expectation on 50 of 60 instances, compared with 33 for the corresponding guarantee without curvature.

---


### 587. [Training-Seed Sensitivity in NeuralBoneReg: A Training- Free Distance-Grid Alternative](https://arxiv.org/abs/2612.22913)

**<font color=#1a73e8>作者：</font>** Hamed Amini, Shohreh Kasaei  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Matching a preoperative human bone model with incomplete and noisy intraoperative points is an important task in computer-assisted orthopedic surgery. However, the similar shapes of long bones can make registration difficult by creating local minima. The NeuralBoneReg method learns an unsigned distance field (UDF) for each bone without using paired data. Yet its results may change depending on the training seed. In this study, the effect of training seeds is measured, and the trained UDF is compared with a training-free precomputed point-cloud distance grid (PDG), combined with caching and plateau-based early stopping to reduce runtime. Six UDF models are trained and PDG is run with 6 optimizer seeds, using 20 perturbations per case. Seventy SpineDepth cases, 15 UltraBonesHip cases, and 28 UltraBones100k cases are evaluated. A run is counted as successful only if the translation error is under 4 mm and the rotation error is under 5 degrees. UDF training runs give different results, with success rate (SR) gaps of 8.9 to 12.4 percentage points (pp). For a fixed UDF, changing the optimizer seed results in a smaller variation of 2.0 to 5.3 pp. On SpineDepth, the SR increases from 88.8% to 97.1% with PDG. On UltraBonesHip, the PDG's SR is 12.9 pp above the average for the 6 UDF models. Caching and early stopping account for most of the speedup, which reaches up to 21 times for the full pipeline (UltraBonesHip). On the other hand, building the grid at 2 mm takes 297 s on average for tibia and fibula, longer than UDF training (about 264 s). For UltraBones100k, the 6 UDF models have an average SR of 88.1%, versus 86.5% for PDG averaged over 6 optimizer seeds. PDG is tested on only a small set of cases, with no clinical evaluation. The evaluation results also influenced the choice of voxel size and other hyperparameters. Registration errors are still observed in some tibia and fibula cases.

---


### 588. [A System Identification Approach to Analyzing T-Wave Amplitude Heart Rate Adaptation: A Case Study in Myocardial Infarction Detection](https://arxiv.org/abs/2612.22916)

**<font color=#1a73e8>作者：</font>** Sajjad Karimi, Zuzana Koscova, Qiao Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Ventricular repolarization, reflected in the electrocardiogram (ECG) T wave, is sensitive to ischemia and arrhythmic risk, making T-wave amplitude (T-amp) and morphology potentially useful markers for risk stratification in ischemic heart disease. However, T-wave morphology changes by heart rate, complicating its interpretation. For the QT interval, delayed adaptation to heart rate is well established as QT-RR hysteresis; T-amp may exhibit similar heart-rate dependence, differing between exercise and recovery at the same rate, while a single average value cannot capture these dynamics. Further research is needed to understand how T-amp dynamic patterns contribute to risk, particularly in ambulatory ECG, where heart-rate trajectories significantly differ across subjects.
We formulate T-amp adaptation to heart rate as a subject-specific system-identification problem. Using ambulatory Holter ECG, we train linear, LSTM, and Mamba sequence-to-sequence (Seq2Seq) models to predict per-beat T-amp from recent RR-interval history. Each trained model is then driven by a standardized stress-test heart rate sequence shared across subjects to extract subject-specific dynamic T-amp responses. These responses serve as subject-level features to classify post-myocardial-infarction (post-MI) patients versus controls. Models are developed on a post-MI/control cohort (282 training, 122 held-out participants), externally tested on a second post-MI/control cohort (388 participants), and compared with non-dynamical T-amp features as a baseline. On the external cohort, all three dynamic models achieved significantly higher AUROC than the baseline model (72.8-76.2% vs. 66.8%, DeLong p < 0.05), with no significant differences among dynamic models.
These findings suggest that T-amp adaptation to heart rate can be used as a biologically interpretable phenotype for prospective evaluation.

---


### 589. [Private Adapters Can Forget Without Changing: Shared Drift and Private Repair in Multi-Task PEFT](https://arxiv.org/abs/2612.22920)

**<font color=#1a73e8>作者：</font>** Wanying Dou, Linkai Peng, Zhixiang Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Freezing a task-specific adapter does not guarantee unchanged predictions when shared parameters remain trainable. In shared-private parameter-efficient fine-tuning, later tasks can change shared LoRA parameters and thereby alter an earlier task's predictive distribution. We call this change shared drift. We study maintenance in systems where all tasks continue to use the same updated shared state. Private Functional Maintenance (PFM) stores target inputs and logits after initial target training. At each scheduled repair, PFM holds the current shared state fixed and retunes only the earlier task's existing private adapter by knowledge distillation (PFM-KD). In a 36-run TweetEval grid, 30 runs meet the acquisition criterion; 28 of these exhibit persistent harm without maintenance. Estimated score gains with PFM are positive in all 28 cases. In a controlled mixed-task stream, periodic PFM reaches 92.51% QNLI accuracy versus 79.74% without maintenance. On held-out examples, PFM brings predictions closer on average to those made just after initial target training. Under hard routing, each private repair leaves non-target outputs unchanged.

---


### 590. [Where Does Forgetting Live in Actor-Critic? Component-Wise Diagnosis and Targeted Protection in Continual Reinforcement Learning](https://arxiv.org/abs/2612.22921)

**<font color=#1a73e8>作者：</font>** Kisung Shin, Chang-Hoon Jeong, Hanwool Sul 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning agents that learn tasks in sequence tend to overwrite what they learned before. Most existing methods prevent this by deciding in advance what to protect, such as every weight equally or only the actor. However, whether such a fixed choice matches how the agent is actually forgetting has rarely been examined. To examine this, we probe the actor, the critic, and the shared encoder of actor-critic agents throughout continual training. We find that forgetting is far from uniform. The critic's value error rises first, the policy's divergence follows, and the shared representation still encodes past-task information after task performance has collapsed. Yet when the same protection budget is placed on one component at a time, protecting the actor preserves past-task performance and protecting the critic preserves the least. Guided by these findings, we introduce COMPASS (Component-wise Protection Assignment). During training, COMPASS measures how far each component has moved from what it learned on past tasks and spends a single function-space protection budget accordingly. Across task sequences with reward, dynamics, and observation shifts, COMPASS preserves past-task performance as well as the best hand-picked protection while learning new tasks about as quickly as an unprotected agent. Moreover, COMPASS outperforms methods that protect only the actor when training steps per task are limited and the next goal conflicts with the protected goals.

---


### 591. [Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://arxiv.org/abs/2612.22924)

**<font color=#1a73e8>作者：</font>** Khiem Vuong, Nikhil Keetha, Johannes Schönberger 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating camera-controllable 360° video from a few perspective images enables immersive exploration of real-world scenes. Existing novel-view synthesis (NVS) methods often combine 3D reconstruction with video diffusion priors, but generate perspective videos with a narrow field of view. Current 360° generative models either perform only panoramic outpainting or require a panorama as input, so they cannot use multiple unordered perspective images. We propose Surround, which generates camera-controllable 360° video from a variable number of unordered perspective images by fine-tuning a pretrained video diffusion model with minimal changes. Like recent perspective methods, Surround conditions on point-cloud renders instead of Plucker rays for more accurate camera control with less post-training. Perspective renders become empty when the camera leaves the input field of view, but 360° renders tend to keep the reconstructed points in view and thus continue to guide Surround. As the renders are sparse and lack appearance detail, Surround also takes the input images as context. We further distill Surround into a few-step autoregressive generator that streams long 360° video at up to 6.8 frames per second. Surround outperforms perspective NVS methods as well as a perspective version of itself, and produces temporally consistent videos, which we attribute to generating the whole scene at once. It also surpasses existing 360° generative methods in video quality and camera control, and its videos yield better 3D Gaussian Splatting reconstructions than those of perspective methods.

---


### 592. [GenMap: Scaling Feed-Forward 3D Reconstruction with Video Generative Priors](https://arxiv.org/abs/2612.22925)

**<font color=#1a73e8>作者：</font>** Qi Wu, Tarasha Khurana, Deva Ramanan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most multi-view feed-forward 3D reconstruction models build on image encoders pretrained through self-distillation (e.g., DINO). We show that video diffusion models offer a stronger foundation for scaling 3D reconstruction, delivering greater gains in geometric accuracy as pretrained model capacity increases. Video generation provides scalable self-supervision for learning relationships across observations, but transferring these priors to multi-view geometric prediction requires an effective architecture. We introduce GenMap, a feed-forward model that combines pretrained video diffusion transformers with direct geometric decoding to jointly predict scene geometry, camera poses, intrinsics, and metric scale from sparse, unposed images in a single forward pass. Using the same training data, geometric supervision, and training schedule, video diffusion backbones ranging from 1.3B to 14B parameters exhibit substantially steeper accuracy improvements than DINO-initialized MapAnything models spanning 0.3B to 6.7B. After further training on the same datasets as MapAnything (Apache), our 14B model achieves the best pointmap accuracy in MapAnything's published benchmark, surpassing VGGT-$\Omega$, Depth Anything 3, and MapAnything in both two- and four-view reconstruction. It reduces average pointmap error by over 30% relative to MapAnything (Apache) while seeing substantially fewer training images. These results establish video generative pretraining as a practical foundation for scaling feed-forward 3D reconstruction. Project page: this https URL

---


### 593. [The minimax regret of convex bandits on an interval](https://arxiv.org/abs/2612.22929)

**<font color=#1a73e8>作者：</font>** Andrew Gao, William Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We determine the cost of allowing a convex loss to change between rounds of a one-dimensional bandit problem. With $T$ rounds and convex losses from $[0,1]$ to $[0,1]$, the minimax expected regret against the best fixed point in hindsight is of order $\sqrt{T\log(2T)}$. Even a deterministic sequence of quadratics fixed before play forces this rate with exact feedback. The upper bound allows losses chosen as functions of past actions and observations, with conditionally centered noise of bounded variance. For a fixed unknown loss with such noise the order is $\sqrt T$. In the lower bound the successive minimizers lie in nested intervals. For the upper bound we track the conditional probabilities that the best point in hindsight lies in each of a family of dyadic intervals.

---


### 594. [Provenance Tracing for World Models: Was This Agent Trained in My World Model?](https://arxiv.org/abs/2612.22953)

**<font color=#1a73e8>作者：</font>** Bihe Zhao, Xun Wang, Franziska Boenisch 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> World models have become foundational environments for agent training, as training in imagination is more efficient than collecting expensive real-world interactions. However, no existing mechanism can verify whether a deployed agent originated from a specific world model. We propose DreamPrint, the first method to trace agents to the world model they were trained in. We watermark the world model by planting key-dependent signals into the policies of agents trained inside it. The watermark can later be recovered by querying the agent alone to determine whether the agent was trained in a given world model. To embed the watermark, the owner of a world model uses a secret key to select certain latent states, referred to as anchor latents, and pairs each anchor latent with an anchor action. The world model is then slightly biased whenever an agent takes the anchor action near an anchor latent. Through ordinary reinforcement learning, the agent absorbs a preference for the anchor actions near those latents. We evaluate our method across five state-of-the-art world models and obtain high detection rates at low false-positive rates, while retaining the task performance of the marked agents.

---


### 595. [Jacobian-Based versus Unscented Nonlinear Recursive Input-Rejection Estimation: Joint Identification of Stiffness, Damping, and Bouc-Wen Hysteresis](https://arxiv.org/abs/2612.22960)

**<font color=#1a73e8>作者：</font>** Ibrahim Engin Taze, Martin Masanes Didyk, Yashar Eftekhar Azam  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Output-only structural state-parameter identification is complicated by unknown excitation. This study develops an unscented realization of the nonlinear recursive input-rejection estimator (NRIRE), replacing first-order Jacobian moment propagation with two unscented transformations while preserving algebraic input rejection. Neither method requires an input evolution model or an explicit input estimate. The gain minimizes the posterior covariance within the retained input-free linear correction subspace under the adopted moment approximation. Numerical verification establishes the affine-limit equivalence and the input-cancellation identities. Two three-story shear-building benchmarks are investigated: a linear mechanical system with unknown stiffness and damping, and a system with first-story Bouc--Wen hysteresis in which the internal state and three shape parameters are additionally estimated. Both algorithms are independently tuned on training records and evaluated on four held-out realizations per damage and noise condition. All 64 held-out runs complete successfully. Stiffness identification is comparable, while the unscented method reduces the mean final joint parameter error from 13.025% to 10.696% in the damaged hysteretic benchmark under elevated noise. The Jacobian method performs better in the healthy hysteretic benchmark under baseline noise. These preliminary results demonstrate feasibility and scenario-dependent trade-offs, rather than universal superiority. The detailed derivation distinguishes exact input cancellation from approximate nonlinear statistical moments.

---


> [!TIP]
> 当前位于：**551-595**（第 12/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | **551-595**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
