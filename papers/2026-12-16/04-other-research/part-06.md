# 📦 其他研究 | 2026年12月16日

> 本类共 **595** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-300**（第 6/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

---

### 251. [ArtiLogic: Manual-Grounded Generation of 3D Appliances with Physically Executable Logic](https://arxiv.org/abs/2612.20635)

**<font color=#1a73e8>作者：</font>** Jinze Wu, Yurun Chen, Minchao Jiang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing 3D generation methods model geometry, articulation, and physical properties to provide interactive assets for training and evaluating embodied agents in simulation. However, correctly executing device functions also requires control logic that specifies operating modes and dependencies on assembly states. Such logic is typically programmed manually for each device, making functional assets costly to generate at scale. To address this problem, we present ArtiLogic, which automatically generates 3D appliance assets with executable control logic from user manuals and product images. Each asset includes movable parts, detachable accessories, and a control program written in the Behavior Description Language (BDL). BDL reads part states and issues actuator commands, while the physics simulator computes the resulting part motion. ArtiLogic uses a multi-agent construction process in which agents collaborate on requirement extraction, asset construction, and verification feedback. We generate a dataset of 200 assets covering 33 types of household devices, with a substantially higher executable function rate than the baseline methods. Using these assets, we also construct TINKER, an embodied benchmark that evaluates agents' ability to predict device behavior and execute tasks. This evaluation demonstrates the value of generated assets for analyzing the gap between prediction and execution in embodied agents.

---


### 252. [Named Entity Recognition for Saraiki with Multilingual Transformers](https://arxiv.org/abs/2612.20648)

**<font color=#1a73e8>作者：</font>** Muhammad Amin Nadim, Usman Nawaz, Raffaele di Fuccio 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Saraiki is a low-resource Indo-Aryan language with limited computational resources, and named entity recognition (NER) for Saraiki remains largely underexplored. We add manual BIO entity annotations to an existing Saraiki POS corpus while retaining its tokenization and dataset splits. We benchmark XLM-RoBERTa-base, multilingual BERT-base cased, and multilingual DistilBERT. Each model is fine-tuned with subword-aware label alignment and evaluated using entity-level precision, recall, and F1-score. Across five random seeds, XLM-RoBERTa-base achieves the highest mean test F1 of $72.67 \pm 2.25$\%, compared with $71.22 \pm 1.89$\% for multilingual BERT-base cased and $68.12 \pm 0.99$\% for multilingual DistilBERT. Entity-level analysis shows that XLM-RoBERTa-base achieves mean F1 scores of 80.85\% and 82.39\% for person and location entities, respectively. However, organization recognition remains challenging because of severe class imbalance. Our results introduce an initial benchmark for Saraiki NER and demonstrate the effectiveness of multilingual pretrained Transformers for low-resource sequence labeling.

---


### 253. [Safety Verification of Additive Tree Ensemble Policies via Symbolic Search](https://arxiv.org/abs/2612.20649)

**<font color=#1a73e8>作者：</font>** Marcel Schubert, Marcel Steinmetz, Daniel Höller  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Decision-tree ensembles are a powerful alternative to neural networks for learning policies in non-deterministic planning. Compared to neural policies, they are more amenable to formal safety verification, but scalability remains a major bottleneck. We present a novel tree-ensemble policy verification algorithm based on a compact BDD-based symbolic representation of the policy-reachable states. Our key insight is that this representation can be computed efficiently by constructing BDD representations of the policy's decision regions, which can then be married with established symbolic search techniques. Experiments on standard benchmarks show that interleaving symbolic search with an incremental policy-region construction constrained by the search frontier yields a tree-ensemble policy verification approach that outperforms the current state of the art on discrete planning tasks.

---


### 254. [Mitigating Min-Backup Bias in Bellman-Learned Heuristics via Double and Topology-Aware Backup](https://arxiv.org/abs/2612.20651)

**<font color=#1a73e8>作者：</font>** Bar Siman Tov, Gal Hadar, Forest Agostinelli 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Integrating reinforcement learning (RL) into heuristic search has produced state-of-the-art combinatorial solvers. These solvers learn a heuristic (an estimate of the minimum cost-to-go) via Bellman-based approximate dynamic programming. We show that, under unbiased successor estimates, the min backup has a non-positive expected selection bias, and that the bias is strictly downward exactly when a differential estimation error can overcome a true successor-cost gap. This is the cost-minimization mirror of the well-known overestimation induced by the max operator in RL. RL policies act through argmax, while deterministic search algorithms such as A* depend on the absolute magnitude of the heuristic because they expand every node whose f-value falls below the (weighted) solution cost. Downward bias, which vanishes at the goal and grows with distance from it, weakens pruning and broadens expansion. We characterize this bias and its effect on search theoretically and empirically, and introduce two search-native backup operators that mitigate it: Double Bellman (DoBell), which decouples successor selection from evaluation, and Minimum-Adjusted Mean Estimation (MAME), which exploits graph reversibility to bound expected underestimation by a topological constant--at most twice the edge cost, independent of error variance and sibling correlation--while provably preserving convergence to the optimal cost-to-go. On the Rubik's Cube, the Sliding Tile Puzzle, and Lights Out, both operators reduce measured underestimation, by 40% (DoBell) and 69% (MAME) on the Cube where exact costs are available, and converge faster: they reach a full solve rate with 20% of the training budget, versus 80% for standard Bellman, and generate 2.3X and 3.5X fewer nodes at equal solution quality. A sweep over search batch sizes and suboptimality weights confirms that Cube advantage holds at every operating point tested.

---


### 255. [ProSwiftSNNI: Memory-Aware Scheduling for Distributed Secure Neural Network Inference under Network Constraints](https://arxiv.org/abs/2612.20654)

**<font color=#1a73e8>作者：</font>** Kanwal Batool, Saleem Anwar, Francesco Regazzoni 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Secure Neural Network Inference (SNNI) allows a Client and a Server to run a neural network on the Client's private input without revealing the Client's private input to the Server or the model weights to the Client. Function Secret Sharing (FSS)-based SNNI frameworks use single-use cryptographic assets that a trusted Dealer generates during an offline preprocessing phase. Each request consumes one cryptographic asset during the online inference phase. In distributed SNNI, the Dealer and the Server run on separate nodes. Each request therefore requires cross-node staging. The Dealer generates a cryptographic asset and delivers the corresponding cryptographic keys to the Server and the Client. Generating cryptographic assets ahead of demand reduces staging delays but requires sufficient storage capacity. Existing schedulers, such as SwiftSNNI, assume that the Dealer and the Server are co-located on a single machine. They do not account for cross-node delivery time and storage constraints.
We present ProSwiftSNNI, the first memory-aware scheduler for concurrent SNNI in distributed settings that treats cross-node staging of cryptographic assets as a serving-scheduling problem. It runs the underlying SNNI protocol without modification. ProSwiftSNNI serves requests using a reserve of pre-generated cryptographic assets to avoid on-demand generation on reserve-hits. It also coordinates cryptographic asset generation, its cross-node delivery, and online inference phase under storage and memory constraints.
We evaluate ProSwiftSNNI on a multi-node testbed across LAN, WiFi, 5G, and WAN. Compared with the MS-SHARK baseline, ProSwiftSNNI reduces average turnaround time by up to $10.5\times$ and increases throughput by up to $2.6\times$. It achieves a reserve-hit rate of 45-67% and reduces peak memory usage by up to 28.5%.

---


### 256. [Sharpness-Regularized Gradient Descent: A Framework that Explicitly Promotes Flatness --- at No Additional Cost](https://arxiv.org/abs/2612.20657)

**<font color=#1a73e8>作者：</font>** Nadav Eisen, Yuval Dagan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We develop a framework for non-convex optimization that biases the training algorithm to converge to wide local minima: minima that are stable to small perturbations of the network parameters. Sharpness (and its opposite notion, wideness) is one of the most studied geometric properties of local minima in non-convex optimization, and has been linked to generalization, robustness to parameter noise, quantization and compression, weight averaging and stability under finetuning. Our algorithm regularizes the training with a term that promotes lower curvature. Interestingly, this term can be viewed as a heavy-ball momentum on the differences of consecutive gradients---that is a first-order proxy to a second-order derivative. Compared to the method of Sharpness Aware Minimization (SAM), which popularized sharpness-aware training and its variants that followed, this paper proposes a different algorithmic approach. It has the following advantages: (1) Our algorithm is provably locally stable only at wide minima, even with a small step size. In comparison, SAM will only escape sharp minima with a large step size, in an unstable way, the same way as SGD does. (2) Our algorithm essentially incurs no computational overhead, whereas most SAM-based approaches either introduce inefficiency or instability. (3) Our algorithm is a discretization of a new continuous optimization process which avoids sharp minima, the first of its kind to do so. (4) We provide an improvement with respect to the baseline SGD in CIFAR10/100 on different model architectures.

---


### 257. [Uncovering Incentives in Large Populations: Statistical Foundations of Inverse Mean-Field Games](https://arxiv.org/abs/2612.20665)

**<font color=#1a73e8>作者：</font>** Junyi Liao, Ethan X. Fang, Zhuoran Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study offline inverse reinforcement learning (IRL) in entropy-regularized mean-field games (MFGs), where the objective is to recover unknown reward functions from equilibrium demonstrations. For stationary and non-stationary MFGs with linearly parameterized rewards, we establish an exact linear characterization of the identified reward set and derive rank conditions for unique identification. Building on this characterization, we develop a unified estimation framework that accommodates both point and partial identification with unknown transition dynamics. We then establish non-asymptotic error bounds for point estimation and construct confidence sets with simultaneous coverage and Hausdorff convergence guarantees under partial identification. Under suitable regularity conditions, our estimators achieve $\widetilde{\mathcal O}(N^{-1/2})$ convergence rates in the sample size $N$, with complementary minimax lower bounds establishing the optimality of the sample-size exponent. Numerical experiments further support our theoretical findings and demonstrate the effectiveness of the proposed framework. Together, these results provide a statistical foundation for reward inference from equilibrium behavior in large-population games.

---


### 258. [Where Pashto ASR errors come from: read versus unscripted speech, variety, orthography and script](https://arxiv.org/abs/2612.20675)

**<font color=#1a73e8>作者：</font>** Hanif Rahman  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Published Pashto speech recognition results come from read speech or broadcast news, and a single word error rate (WER) mixes several error sources. We evaluate eleven systems (four multilingual models, seven Pashto fine-tunes) on FLEURS read speech and on 9.3 hours of unscripted Pashto from 31 speakers of three varieties in the Omnilingual ASR Corpus, unseen in training by all but OmniASR. Headline results exclude 46 clips whose transcripts the author's audit found not to record the speech; the main rankings hold with them kept. We separate errors by source, with speaker-level intervals and Holm-corrected tests. Read-speech rankings do not hold. SeamlessM4T is 8.7 to 9.0 points behind the best fine-tuned systems on FLEURS but 5.5 to 6.2 points ahead of them on unscripted speech, and a third-party Whisper fine-tune shows the same reversal. OmniASR, trained on this corpus, does not beat them on held-out speakers. For the strongest systems, 18 to 33% of substitutions differ from the reference only in one of Pashto's five yeh letters. A blind, author-led native-speaker audit of 300 such substitutions finds 62% are real errors on grammatical endings and 34% lie in the references, whose spelling is non-standard far more often in Southern (39%) than Central (5%) transcripts. Variety explains at most 26% of per-speaker WER variance. Whisper large-v3 scores near-perfect script fidelity yet writes almost no Pashto-specific letters, so a script check alone passes non-Pashto output. One runaway output adds 3.2 points to a system's WER. We release all hypotheses, annotations and code.

---


### 259. [Can a Driving World Model Take Both Exits? Shortcut Certificates, Interaction Thresholds, and Observer Error](https://arxiv.org/abs/2612.20678)

**<font color=#1a73e8>作者：</font>** Tianyi Yang, Jiazhe Wang, Jianyun Xu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> If a driving model takes either exit on request, did it need to see the road? A camera-blind rule solves all 60 paired histories at every travel distance from 29.67 to 82.49 metres. We test which inputs a task requires, which interactions its scores imply, and how motion is measured. The same limit applies at both ends. Identical detections with opposite targets defeat every deterministic box-only predictor on all 70 public sites. At two night sites the fitted motion record is identical for a drive and its stationary replay, defeating every deterministic reader of that record. Between these limits we derive sharp thresholds for ruling out additive explanations and for passing all four decisions when either branch can be blocked. Editing Vista films after generation exposes a trade-off. A temporal median reduces binary changes from 46 to 17 of 280, yet falsely rules out a monotone response to a sum at 20 sites versus 17. It eliminates 44 false crossings on 70 frozen cameras while misses on real drives rise from 3 to 9. Together, these bounds define a three-stage counterfactual identifiability audit separating channel sufficiency, decision interaction, and observer reliability.

---


### 260. [PinBeat: Optimizing AI Kernel Performance with Power-Centric Execution Planning](https://arxiv.org/abs/2612.20682)

**<font color=#1a73e8>作者：</font>** Ruofan Wu, Shangdao Li, Jae-Won Chung 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern AI workloads often hit GPU power limits before reaching peak compute throughput or memory bandwidth, forcing the GPU to throttle its clock frequency. In this regime, a kernel with fewer cycles is not necessarily faster; performance depends on both cycle count and operating frequency. Existing deep learning compilers and kernel libraries, however, take a cycle-centric view and optimize for cycle count alone. While cycle count is set by the slowest hardware compute and memory pipeline, power draw, which determines frequency, aggregates activity across all pipelines. As a result, cycle-centric approaches cannot reason about both and often pick kernels that are faster on paper but slower in practice.
We present PinBeat, a power-centric kernel optimization and execution system. Its cycle-power cost model accounts for cycle count alongside average and transient power draw, letting an analytical planner optimize for actual execution time without costly on-device autotuning. PinBeat decouples kernel scheduling from operator computation and hardware details, enabling the planner to generalize across operators and GPU generations. After planning, a dynamic in-kernel scheduler executes the chosen plan while adapting at runtime to each GPU instance's physical SM layout. Compared to state-of-the-art libraries and compilers on NVIDIA GB200 and Rubin GPUs, PinBeat improves operator performance by 1.28x on average (up to 5.55x) and reduces end-to-end prefill latency by 1.17x on average (up to 1.42x).

---


### 261. [HALO: Holistic Amodal Layered Vectorization for Editable SVGs](https://arxiv.org/abs/2612.20683)

**<font color=#1a73e8>作者：</font>** Jianhuang He, Min Lu, Yuanfeng He 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image vectorization converts raster images into scalable vector graphics, yet reproducing an image's appearance by itself does not ensure meaningful editing. Most methods vectorize only visible regions, leaving objects fragmented by occlusion: moving or deleting one exposes holes and broken shapes. Recent layer-peeling approaches recover hidden content by progressively removing foreground layers. We instead take a holistic view and introduce holistic amodal layered vectorization, which reconstructs the entire scene as a coherent set of complete, semantic objects with consistent stacking, and present HALO, a framework that realizes it. HALO decomposes the image into semantic objects and their internal parts, and organizes them in a scene-level occlusion graph inferred from depth and semantic cues. Guided by this graph, we cast amodal completion as in-context visual prompting: each object is completed independently by a generative model conditioned on the scene, its direct occluders, and its visible extent, so that the reconstruction of one object does not depend on that of others. The completed objects are then assembled in a globally consistent drawing order and converted into compact vector paths. Our experiments show that HALO outperforms state-of-the-art layered vectorization methods in amodal completion accuracy, and layer-ordering correctness, with the largest gains on scenes with many overlapping objects, and enables objects to be freely removed.

---


### 262. [A hybrid approach for expressive numeric and temporal planning with control parameters](https://arxiv.org/abs/2612.20700)

**<font color=#1a73e8>作者：</font>** Oscar Sapena, Eva Onaindia, Eliseo Marzal  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Since the release of PDDL 2.1, many planners accepted the challenge of addressing more complicated domains and problems, including both temporal and numeric features for scheduling and resources management. However, very few planners can handle a significant subset of the features that the language allows for modeling. To handle a level of expressiveness sufficient to work with more realistic problems, we have designed NextFLAP (Numeric EXpressions in TFLAP). The planner follows a hybrid approach, which combines a forward partial-order planner with a numeric constraint solver/optimizer. Additionally, we include a new feature, the control parameters, which are relevant for direct modeling numerical quantities and physical properties of objects in the actions, such as 'partially charging of a battery' or 'obtaining a certain amount of resources'. This feature overcomes a limitation of the PDDL language, which is that the parameters of the actions must be objects (finite domain values) and, in no case, numeric variables. In this paper we illustrate the advantages of using these temporal and numeric modeling features and then describe our planning system, NextFLAP, that can handle these domains. We show that NextFLAP is competitive with other state-of-the-art planners and that it generates good-quality plans.

---


### 263. [TAPe for Video Scene Segmentation: A Controlled Comparison with Classical Encodings and Pretrained Vision Models under a Fixed HDBSCAN Protocol](https://arxiv.org/abs/2612.20703)

**<font color=#1a73e8>作者：</font>** Sergey Kurinov, Alexey Upatov  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Detecting scene boundaries in video is a long-standing problem in video coding and video indexing. We study how the choice of frame representation affects unsupervised scene segmentation when everything else is held fixed. We encode the same film fragment (an episode of Interstellar) with TAPe (Theory of Active Perception) indices, seven classical encodings (histograms, Sobel, Canny, optical flow, HOG, structural similarity, FFT) and 13 families of pretrained image models (33 variants, including ViT and DINOv2), and cluster every encoding with the same HDBSCAN configuration. TAPe is computed on a single CPU core; all other methods use up to 16 cores. The TAPe index is built in 10-11 s, occupies under 1 MB, and is clustered in about 1.25 s. The closest pretrained competitor, DINOv2 ViT-B/14, needs 5,220 s on 16 cores to build its index (about 83,500 core-seconds), 10.1 MB of storage and 21.5 s to cluster, and produces noisy clusters on low-detail scenes. Classical encodings range from 6.5 MB to 51 GB and from 13 s to more than 10,000 s of clustering time. Scene quality was assessed by visual inspection of the resulting segmentations; on this criterion TAPe gave the most stable partition with the least noise. This paper complements our report on TAPe+ML v3.5 (arXiv:2609.20869) by documenting the video experiment in full.

---


### 264. [Self-supervised deep learning methods for medical image analysis](https://arxiv.org/abs/2612.20710)

**<font color=#1a73e8>作者：</font>** Aiham Taleb  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep learning has been widely applied across many domains, mainly for its ability to learn representations from raw data. However, its success has largely depended on the availability of large annotated datasets, a requirement that is difficult to fulfil in domains such as medical imaging. Expert annotation of multimodal patient data at scale is expensive, time-consuming, and non-trivial, which limits the extension of deep learning to clinically relevant use cases. Self-supervised representation learning offers a pertinent solution: it leverages unlabeled data to acquire generic features, enabling downstream tasks to be solved with fewer annotations.
Nevertheless, medical images present unique challenges for existing self-supervised approaches, which this thesis addresses: (i) they are multimodal, with modalities such as MRI and CT that are heterogeneous in nature and imbalanced in quantity; (ii) they are often 3D rather than 2D; (iii) disease patterns are numerous and follow a long-tail distribution, so fusing knowledge from other modalities, such as genomics or clinical data, is often essential to capture disease traits comprehensively; and (iv) they usually exhibit more uniform color density distributions than natural images, e.g. dental X-rays. Our proposed self-supervised methods meet these challenges while significantly reducing annotation requirements.
We evaluate our methods on a wide array of medical imaging applications and tasks. The results demonstrate gains in both annotation efficiency and performance, with our methods outperforming many approaches from the literature. When fused with genetic modalities, they also enable cross-modal interpretability. This thesis shows not only that self-supervised learning can mitigate manual annotation costs, but also how to better utilize it in medical imaging, helping extend deep learning to clinical scenarios.

---


### 265. [SC-ViT: Semantic Contrast Vision Transformer for Scene Recognition](https://arxiv.org/abs/2612.20714)

**<font color=#1a73e8>作者：</font>** Jiahui Niu, Xin Ma, Rui Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scene recognition remains a challenging task in image recognition. Despite the remarkable advances made by deep learning, especially with the emergence of Convolutional Neural Networks (CNNs), scene recognition continues to face unresolved issues. Due to high complexity of scene images, merely identifying several objects in the image is insufficient for obtaining accurate results. Furthermore, the wide range of scene categories makes single-modality learning susceptible to confusion. To address these challenges, we propose an end-to-end multimodal network, SC-ViT, based on the Vision Transformer (ViT). Leveraging the powerful self-attention mechanism, our model captures visual and contextual cues from both RGB images and semantic information. The semantic information is derived through semantic segmentation, encompassing object category information and spatial layout within the scene. Combining semantic information with RGB images results in a comprehensive representation of the scene. Specifically, we utilize two branches, each equipped with self-attention mechanisms but with different structures, to extract features from RGB images and semantic information. Through a contrastive learning framework, SC-ViT aligns the feature representations of RGB and semantic modalities, enhancing their consistency and discriminative power to express the scene. Experimental evaluations on the MIT Indoor67 and SUN397 datasets demonstrate that SC-ViT outperforms state-of-the-art methods, achieving significant improvements in scene recognition.

---


### 266. [Confidence-Guided Candidate Elimination and Cross-Stage Dense Routing for Convolutional Differentiable Logic Networks](https://arxiv.org/abs/2612.20729)

**<font color=#1a73e8>作者：</font>** Pei Pan, Jianhang Zhou, Xiupeng Shi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Differentiable logic gate networks (DLGNs) directly learn Boolean circuits, making them attractive for resource-constrained edge inference. However, the residual initialization used to train deep convolutional DLGNs can strongly dominate the resulting architecture. We observe that 82.67% of the discretized gates remain the initialized identity operation after training, revealing insufficient architectural adaptation. To address this issue, we propose CLEAR (Confidence-guided Logic candidate Elimination And Retraining), together with CSDLR (Cross-Stage Dense Logic Routing). CLEAR improves the exploration and competition of Boolean candidates, while CSDLR enhances information and gradient propagation across logic stages. These two stages respectively improve gradient propagation and gate exploration, and can be jointly incorporated into convolutional DLGNs. Experimental analysis shows that the proposed framework reduces the proportion of identity gates to 28.49%, resulting in a less initialization-dominated gate distribution. On CIFAR-10, the small and large models achieve 78.13% accuracy with 3.14M gates and 87.61% accuracy with 60.34M gates, respectively. At a comparable gate budget, the large model surpasses LogicTreeNet-G by 1.32%. On CIFAR-100, the proposed framework improves accuracy from 39.53% to 50.05% at the same 11.84M deployed-gate count. These results demonstrate that CLEAR and CSDLR effectively alleviate initialization dominance and improve the accuracy-gate-count trade-off while retaining efficient, deterministic Boolean-circuit inference.

---


### 267. [Trust-Region Residual Alignment: Dynamic Meta-Alignment for Embodied Agents](https://arxiv.org/abs/2612.20734)

**<font color=#1a73e8>作者：</font>** Saptarshi Pani, Jotiraditya Banerjee, Rajdeep Pal  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Many ways of aligning an embodied agent with human input, including behavior cloning, inverse reinforcement learning, preference fine-tuning, and fixed-blend shared autonomy, reduce the question of how much to trust a person to a single global weight. A human teacher is not uniformly reliable. Guidance can be clear in one state and ambiguous or unsafe to extrapolate in another, and across several users genuine preferences conflict. We present Trust-Region Residual Alignment (TRRA), a meta-alignment architecture that picks an alignment strategy per state. A conformal calibration over human input certifies a reliable region, where the agent imitates under a trust-region constraint, and a frontier, where it falls back to an independent safety layer and to human oversight. We are careful about what the certificate means. It gives distribution-free marginal coverage for an input-consistency score and not a guarantee of intent, action safety, or per-state reliability. A spectral consensus step with an explicit sign test separates preferences shared across users from individual ones and feeds both into the objective. We give the conditions under which training reaches an approximate stationary point, state the assumptions the safety layer needs, and treat the manipulation boundary as a design principle backed by an audit. Across five simulated benchmarks with a shared safety layer, two multi-operator corpora, and a counterbalanced study with 22 analyzed participants, TRRA raises task success by 5.1% over the strongest safety-matched baseline and lifts worst-user satisfaction from 0.49 to 0.74 at no cost to the mean.

---


### 268. [EvolveWM: Sustaining Continuous World State Evolution in World Models](https://arxiv.org/abs/2612.20739)

**<font color=#1a73e8>作者：</font>** Junjie Yang, Yixuan Ding, Ruijie Quan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative world models should sustain continuous world state evolution even when the world is unobserved. However, existing video world models often produce stalled or inconsistent states after observation interruptions. We propose EvolveWM, a world model that separates explicit world state evolution from visual appearance generation to address this problem. EvolveWM identifies relevant entities, state variables, and evolution rules from the initial scene and task conditions, then implements them as an executable world program that advances states with world time independently of visibility. A state-to-appearance bridge converts evolved states into proxy conditions for a frozen video generator. A dual-level verifier checks state progression in program execution and generated observations, providing feedback to refine the program and caption. Experiments demonstrate EvolveWM's improved state evolution during observation interruptions and consistent gains across multiple frozen video backbones without architectural modifications.

---


### 269. [Plan commitment: Replanning versus plan repair](https://arxiv.org/abs/2612.20759)

**<font color=#1a73e8>作者：</font>** Mohannad Babli, Oscar Sapena, Eva Onaindia  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> While executing its plan in a dynamic environment where multiple agents are operating, an autonomous agent may suffer a failure due to discrepancies between the expected and actual context and thus must replace its obsolete plan. In its endeavour to fix the failure and reach its original goals, the agent may unknowingly disrupt other agents executing their plans in the same environment. We present a property for plan repair called plan commitment to ensure a responsible repair policy among agents that aims to minimise the negative impact on others. We present arguments to support the claim that plan commitment is a valuable property when an agent may have made bookings and commitments to others. We then propose C-TFLAP, an implementation of a plan repair heuristic that allows adapting a failed plan to the new context while committing as much as possible to the original plan. We demonstrate empirically that: (1) our plan repair achieves more committed plans than plan-stability repair when an agent has made bookings and commitments to others, and (2) compared to typical replanning and plan-stability repair, it can reduce the revisions among agents when failures are avoidable and can decrease the time-loss otherwise. In addition, to demonstrate extensibility, we integrate context-aware knowledge extension with committed repairing to increase the agent's chances of repairing.

---


### 270. [DriftNC: Controlling New-Family Discovery for Long-Term Malware Adaptation](https://arxiv.org/abs/2612.20775)

**<font color=#1a73e8>作者：</font>** Jie Cai, Yurong Hao, Jian Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Learning-based malware detectors face concept drift as benign and malicious software evolve, causing known malware families to evolve and new families to emerge. Active learning mitigates this problem by selecting a limited number of incoming samples for annotation and model updates. Timely new-family discovery is important because it may expose emerging threat patterns absent from known malware families. However, under a fixed annotation budget, emphasizing discovery may not improve long-term adaptation, because selected malware samples may also consolidate discovered families and adapt to evolving known families. Thus, discovery capability does not necessarily imply long-term adaptation value. To study and control this trade-off, we introduce DriftNC, a selection-only plug-in that constructs a family-aware discovery score by appending a neural collapse (NC)-inspired projection to the detector's native embedding. DriftNC-Q assigns a fixed budget quota to the discovery-oriented ranking and uses the base ranking for the remainder, whereas DriftNC-F fuses the discovery and base scores into a joint ranking. We evaluate DriftNC through held-out experiments on Drebin and monthly adaptation on APIGraph with four learners. DriftNC-F increases mean AUC from 91.8% to 92.9% and mean Acc@100 from 80.2% to 88.6% in the held-out setting. In monthly adaptation, modest discovery allocation increases the number of discovered families and can shorten recovery delay, while pure discovery reduces long-term detection performance. Our results show that new-family discovery should be controlled rather than maximized, preserving selections for consolidation and known-family adaptation.

---


### 271. [EraseAnything: A Unified Video Eraser for Objects and Overlays](https://arxiv.org/abs/2612.20776)

**<font color=#1a73e8>作者：</font>** Deshui Miao, Yun Pei, Xingsen Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Removing a selected object can also require removing its shadow or reflection outside the mask, whereas an instruction to erase an overlay may leave its location entirely unspecified. We present EraseAnything, which conditions full-frame reconstruction on spatial or semantic selection and learns complete edits from incomplete cues using paired clean videos. Source--clean differences strengthen supervision for associated changes beyond the selected object, while a training-only occupancy head teaches generator features to localize targets without spatial input. Separate source, selection, and reconstruction token streams interact through asymmetric attention, allowing reconstruction to read scene evidence while keeping conditioning features independent of the noisy state. Both tasks share one set of weights trained through the four Euler updates used at inference. Because these updates remain connected, the final reconstruction loss reaches earlier predictions through later states, while intermediate clean estimates and latent-frame differences supervise appearance and motion. We further construct EraseKeep-Bench, comprising 1,200 paired variants of 200 backgrounds across six tasks and nine languages, with exact overlay supports and identity controls to measure erasure and preservation separately. EraseAnything achieves the highest PSNR on ROSE and VOR-Eval and leads mixed-overlay erasure and preservation on EraseKeep-Bench.

---


### 272. [SVI-Bench: Evaluating Human-Perceived Interaction Trajectories in Streaming Video Systems](https://arxiv.org/abs/2612.20777)

**<font color=#1a73e8>作者：</font>** Jianan Lin, Yidan Huang, Xiaoyi Qiao 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Users do not experience a streaming vision-language assistant as a collection of isolated responses. They experience a continuous interaction trajectory in which the assistant watches a changing scene, decides when to speak or stay silent, reacts with some delay, and remembers information over time. The quality of this interaction therefore depends not only on what the assistant says, but also on how its behavior is aligned with the evolving visual context. To better evaluate these interaction demands, we introduce SVI-Bench, a trajectory-centric benchmark for streaming vision-language interaction. SVI-Bench evaluates five user-observable aspects: proactive triggering, silence correctness, latency, response correctness, and delegation with long-horizon memory. It contains 75 expert-authored items across nine realistic interaction categories, with 272 anchored dimension-level criteria. Central to SVI-Bench is InteractFlow, a trace-based evaluation framework that synchronizes model outputs with the visual states visible when they occur. This turns temporal interaction from abstract metadata into directly inspectable multimodal evidence and allows responses to be judged in the visual context in which they actually occurred. It also preserves each system's streaming behavior and supports traceable rescoring. Across five deployed configurations, JoyAI-VL-Interaction achieves the highest Overall score. The results also show that current systems are much better at staying silent than at speaking when needed. SVI-Bench therefore shifts streaming evaluation from scoring individual responses to evaluating the complete interaction experienced by the user. All videos, item-specific scoring criteria, recordings, and InteractFlow will be released.

---


### 273. [PocketTAKE: Directing Whole-Body Motion in the Palm of Your Hand](https://arxiv.org/abs/2612.20783)

**<font color=#1a73e8>作者：</font>** Peidong He, Tianjiao Gai, Hongliu Yu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce PocketTAKE (Text-to-motion with Anchors and Keyframes at the Edge), a system for directing a motion with a Mandarin or English caption, timed poses, or both. Two poses can specify where an action starts and ends without saying what happens in between. Holding the endpoint poses and noise fixed, adding a caption changed whether the character raised its hands: all three stretch trials did so with text, none without. The generator predicts the pelvis explicitly and articulation in four-frame tokens; a separate model completes the fingers. On twelve English directions with eight seeds each, the primary generator satisfies 73 of 96 principal-cue checks, versus 64 for ARDY-Core40 and 68 for Kimodo. It delivers a five-second body clip in 335 ms on an RTX 3060 at 16 denoising steps with cached text. A separate mobile export of the same architecture delivers five seconds of body and finger motion on a OnePlus 10 Pro in 2.421 s from fresh Mandarin, or 0.498 s with a cached cue (eight body steps, warm medians). Only the hand network uses Hexagon. These timings end at the completed clip, not the first playable frame.

---


### 274. [Whatever We Are: Queering Human-AI Relationships](https://arxiv.org/abs/2612.20786)

**<font color=#1a73e8>作者：</font>** Mingjie Bao  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> What are we? A person using conversational AI may never have to answer this question: the product can assign the AI a role before the two have even spoken. Drawing on relationship anarchy and queer theories of orientation and futurity, I examine how software gives effect to expectations about what people and AI are to one another and what their relationships ought to become. These expectations can arise from past conversations as well as from the purposes for which a system is designed. Through the lens of queer joy, I consider what people already find to do with AI without necessarily having a particular relationship or its future in mind. This paper questions whether designing the technologies through which people relate needs to entail designing their relationships, and considers what this means for the evaluation of conversational AI and the purposes of HCI research.

---


### 275. [Normal Is Relative: Time-Series Anomaly Detection as In-Context Comparison](https://arxiv.org/abs/2612.20787)

**<font color=#1a73e8>作者：</font>** Quy-Anh Dang, Chris Ngo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Whether a stretch of a time series is anomalous depends on what is normal for the system that produced it. Detectors either fit to a system's normal data, which must be repeated for every system, or are pretrained and score a series with nothing marked as normal. We pose detection as a comparison instead. ICAD (In-Context Anomaly Detector) is a 2.7M-parameter transformer that reads a window next to a reference window of normal data from the same series and returns, for each point, the probability that it would be labelled anomalous. It is trained once, in 0.37 GPU-hours, on synthetic series from a prior that models both anomalies and how benchmarks label them. With one configuration frozen before evaluation, ICAD has the highest mean VUS-PR on four of five tracks of three public benchmarks (0.718 against 0.571 on TAB-U, 0.508 against 0.423 on mTSBench). On the fifth, where the normal data come from a separate recording and the tests are short, detectors trained per series are ahead. We trace this to the pipeline's assumption that the normal data and the test are one continuous recording, and derive two rules that need no retraining; on PATH, a dataset we had not used, they remove the same drop (0.463 to 0.632).

---


### 276. [DBOD: Drift-Budgeted Source-Free Few-Shot Object Detection](https://arxiv.org/abs/2612.20793)

**<font color=#1a73e8>作者：</font>** Duc Thanh Nguyen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper studies source-free few-shot object detection: extending a pre-trained object detector to new object classes from a handful of examples, while its pre-training data can no longer be accessed. Fine-tuning on the few new examples can erode what the detector has learnt about the old classes, and this loss cannot be measured directly from the new data. We establish a theoretical framework that makes the trade-off between forgetting the old classes and learning the new ones explicit and controllable. We show that, with sigmoid classifiers, the increase in the old-class risk is bounded by the drift of the old-class outputs on the new images, which can be measured without the old data, plus a source--target discrepancy term. We then propose DBOD, which learns the new classes under a user-chosen budget on this drift. DBOD starts from the released detector as it is, with no change to its pre-training. It uses a contrastive guidance loss, built on a frozen self-supervised encoder, to shape the features of the new classes. Experiments with two widely used detectors, YOLO11 and Deformable DETR, on PASCAL VOC and COCO show that, compared at equal base-class average precision, DBOD matches or improves on Learning without Forgetting (LwF), a standard baseline, and is competitive with Incremental-DETR, a method designed for DETR. The code and pre-trained models can be found at: this https URL.

---


### 277. [Strategic Imitation of Public Votes in a Hidden-Role Game](https://arxiv.org/abs/2612.20800)

**<font color=#1a73e8>作者：</font>** Jialiang Yao  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> In the hidden-role game Mafia, an innocent player may vote against a false accuser. A mafia member can cast the same vote to discredit a genuine police officer. Does it help to check whether the voter also publicly nominated the accuser? We varied nominations and ballots independently in a 16-player simulation with scripted agents. In 8,192 paired openings where the mafia chose its night victim by speaking order, checking both actions raised the town's win rate by 2.45 percentage points over checking ballots alone when the mafia imitated only the ballot. When the mafia imitated only the nomination, checking both gained 2.42 points over checking nominations alone. Both advantages persisted in 8,192 fresh openings with uniform night targeting. Under joint imitation, all three rules produced identical winners within each sample. Most additional losses occurred when a second challenge left both rival claimants under suspicion and civilians reverted to their baseline rule. The value of consistency depends on which actions an opponent can coordinate and which claimants survive to face another vote.

---


### 278. [Minimax H3 Restyle: Taming 33B Video Generation Models for Content-Preserving Style Transfer](https://arxiv.org/abs/2612.20806)

**<font color=#1a73e8>作者：</font>** Shiwen Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Minimax H3 is the state-of-the-art video generation model. Meanwhile, it could also be used as an image generation model with some simple training-free modifications, which is not the same with recently released Minimax H3 Image model. Yet we found that H3 video models could not conduct style transfer tasks ideally, neither on video style transfer nor image style transfer. In this report, we demonstrate how to train a content-preserving image style transfer model based on the 33B Minimax H3 Video FL2VA model. This restyle model could also be used for multi-subject-driven image generation. The model was open-sourced a few months ago, thus this report serves as a brief introduction for the training method. We utilize the Anti-CFG-Distillation loss and distinguish content reference, style reference, target image via frame indices on temporal dimension. This is the first content-preserving style transfer model trained on H3 Video models.

---


### 279. [Quantifying Layered Security Overhead in Explainable Machine Learning Fraud Detection Systems](https://arxiv.org/abs/2612.20808)

**<font color=#1a73e8>作者：</font>** Moulay Ali El Idrissi, Richard I. Otuka, Augustine O. Nwajana  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Financial trading platforms must detect fraud in real time, yet every security mechanism on the request path consumes latency budget. Individual overheads for TLS, encrypted database reads, audit-log hashing, and password verification are well characterised; their cumulative cost on a system that also runs an in-line ML detector is not. The benchmark is a web-based trading simulator with four toggleable cryptographic mechanisms and an in-line ML inference stage. For each configuration we report p95 latency, throughput, and resource use under ten concurrent users on commodity hardware and compare three unsupervised detectors on an injected-anomaly benchmark. The fully secured system sustains a p95 of 12ms, 33 to 46 percent above plain HTTP; the authentication layer carries the entire resolved overhead, while TLS, database encryption, audit hashing, and ML scoring each sit below the 1.44ms measurement floor. Isolation Forest reaches F1 of 0.72 and AUC minus ROC of 0.87; the system returned zero failed requests across 18 runs. Measurements, model metrics, labelled dataset, and result figures are captured.

---


### 280. [Replication-Free Risk-Averse Bayesian Optimization via Disentangled Uncertainty Learning](https://arxiv.org/abs/2612.20809)

**<font color=#1a73e8>作者：</font>** Jiaxiang Yi, Guofeng Song, Ji Cheng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Risk-averse Bayesian optimization under heteroscedastic noise seeks designs with high expected performance and low input-dependent variability. Existing risk-averse methods often estimate local noise by repeated evaluations, reducing the number of distinct designs explored under a fixed experimental budget. We propose VeRA-BO, a framework that avoids mandatory replication by learning the mean and noise-variance functions from single-realization observations. We leverage Variance estimation Bayesian Neural Networks that disentangle aleatoric uncertainty with a heteroscedastic variance network from epistemic uncertainty. The acquisition function rewards epistemic uncertainty to promote exploration and penalizes predicted aleatoric risk. We provide a surrogate-agnostic analysis showing that squared prequential residuals identify the noise variance up to a bias quadratic in the mean-estimation error, and that a confidence-calibrated sequential variant satisfies RAHBO-type regret bounds. Under comprehensive comparison with matched raw-evaluation budgets on different problems, VeRA-BO obtains the lowest mean final mean--variance regret across the tested tasks. Replication-count ablations further reveal a trade-off between design space coverage and variance estimation accuracy. The results suggest that uncertainty disentanglement is an efficient alternative to explicit replication. The implementation is available at this https URL.

---


### 281. [Improving Autoencoder Performance on Sparse Binary Data through Sparsity-Aware Loss Functions](https://arxiv.org/abs/2612.20814)

**<font color=#1a73e8>作者：</font>** Daniyal Selani, Rahcel Knevel, Erik B. van den Akker 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Autoencoders are commonly trained with reconstruction losses such as mean squared error (MSE) or binary cross-entropy (BCE). In real-world applications featuring sparse binary data, such as recommender systems, clinical symptom checkers, and metadata processing, these objectives can be dominated by the many zero entries. This allows models to obtain low reconstruction loss while insufficiently recovering the rare non-zero entries that often carry the most informative signal. In this work, we investigate reconstruction loss design as a simple but underexplored mechanism for improving sparse binary autoencoder learning in applied settings. We adapt imbalance-aware objectives, including weighted MSE, weighted BCE, focal loss, and Dice loss, to the autoencoder reconstruction setting and compare them with standard MSE and BCE. Across multiple real-world sparse binary datasets spanning healthcare, entertainment, and e-commerce domains, we evaluate per-entry reconstruction quality, preservation of feature dependencies, embedding structure, and downstream predictive performance. Our results show that while MSE and BCE can perform strongly on conventional element-wise reconstruction metrics, sparsity-aware losses more consistently preserve complex relational structures and produce latent embeddings that yield substantially higher accuracy in downstream predictive tasks. These findings indicate that for machine learning practitioners, the reconstruction loss acts as a critical inductive bias in sparse binary autoencoders and should be treated as a central, application-specific design choice rather than a default implementation detail.

---


### 282. [PATRONUS: Decoupling RISC-V Confidential VMs from the Hypervisor via Secure Domain Resource Management](https://arxiv.org/abs/2612.20815)

**<font color=#1a73e8>作者：</font>** Kun Lu, Fengwei Zhang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The Confidential Virtual Machine (CVM) provides an isolation framework that enables cloud tenants to securely access cloud services, even when the hypervisor is untrusted or potentially compromised. However, the hypervisor can introduce attack primitives, such as interrupt injection or the abuse of address-space identifiers (ASIDs), since runtime resources remain under its control.
In this paper, we present PATRONUS, a RISC-V CVM framework that relocates runtime resource management into CVM domains through hardware-software co-design. Specifically, each CVM is encapsulated within a secure domain with isolated resources and paired with a dedicated domain-visor, which manages the CVM's resources and handles vmexit events. This approach enables fully independent runtime resource management, eliminating reliance on the hypervisor. We also design a CVM-aware interrupt controller to ensure that interrupts are isolated and directed to the appropriate CVM, preventing any cross-domain interference. To support secure domain management, we introduce a Domain Switch Table that separates an isolation layer from a runtime layer to defend against malicious exploitation of the security monitor. We implement the PATRONUS prototype on an open-source RISC-V processor, and our evaluation shows only approximately 8% overhead compared to KVM, while mitigating ten known attack primitives.

---


### 283. [Budgeted Guidance Refresh Control: A Paired Throughput--Call Study in Lifelong Multi-Agent Path Finding](https://arxiv.org/abs/2612.20816)

**<font color=#1a73e8>作者：</font>** Xiaoxiao Ma, Quan Fang, Xiankun Jiang  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Lifelong multi-agent path finding (LMAPF) requires robot fleets to serve a continuous stream of goals while maintaining high throughput under changing traffic conditions. Learned global guidance can improve coordination, but existing systems commonly refresh guidance at fixed intervals: frequent refresh wastes generator calls when demand is stable, whereas infrequent refresh can leave guidance stale after workload shifts. We formulate refresh timing as an independent lifecycle-control problem, operationalizing resource use as the number of logical guidance-generator calls, and instantiate it with Context-Aware Refresh and Recall (CARR). Using only online signals -- demand change, context similarity, guidance age, and route adoption -- CARR chooses among retaining the active guidance, recalling a cached guidance version, and generating a new one. It wraps a frozen CNN guidance generator and a frozen GPIBT planner without retraining either component, isolating the effect of refresh control. We evaluate eight refresh policies on stationary and non-stationary warehouse workloads using paired, policy-independent task streams and 3,840 runs organized into 40 independent root clusters. The 26-call periodic reference (Exact-B25) retains a small mean-throughput advantage over CARR (CARR effect: -0.80%; 95% CI: [-1.19%, -0.40%]), so the prespecified 1% non-inferiority objective is not established. Nevertheless, CARR uses approximately 79% fewer calls, forms a non-dominated sample-mean throughput-call operating point, and significantly outperforms all five evaluated low-call comparators; historical recall primarily substitutes for fresh generations rather than improving throughput. These results identify guidance refresh timing as a distinct systems-design dimension and provide a reproducible basis for selecting refresh policies within a fixed LMAPF guidance backbone under call constraints.

---


### 284. [Convolution-Based Aggregation of Heat Predictions for Speedway Match Forecasting](https://arxiv.org/abs/2612.20819)

**<font color=#1a73e8>作者：</font>** Łukasz Jeleń, Alicja Jeleń, Rafał Gurgurewicz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A speedway match consists of 15 four-rider heats with five main outcomes, and the final score is the sum of heat results. We propose a convolution-based forecasting method that combines calibrated heat-level distributions into a final margin distribution updated after each heat. Heat results are predicted from Elo-based rider ratings, starting gates and heat number with multinomial logistic regression or gradient-boosted trees, and calibrated by temperature scaling. The calibrated heat distributions are convolved into the distribution of the final match margin, from which win, draw and loss probabilities follow. The proposed method was evaluated on 587 matches in the PGE Ekstraliga from 2017 to 2025 in a rolling-origin design, together with a frozen hold-out test on the 2024 and 2025 seasons. The method matches a team rating before the match and lowers the log-loss by 0.024 once the last two heats are nominated, while each in-play update takes less than a millisecond. We also propose a latent match effect with a closed-form Bayesian update that corrects the under-dispersion caused by assuming independent heats, raising the coverage of the nominal 80% prediction interval from 73% to 82%. The approach applies to any outcome that is a sum of predictable discrete subevents.

---


### 285. [SPL: Secure Passive Localization from Timed Ranging Exchanges](https://arxiv.org/abs/2612.20823)

**<font color=#1a73e8>作者：</font>** Jason Veara, Maryam Motallebighomi, Aanjhan Ranganathan  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Broadcast positioning like Global Navigation Satellite Systems (GNSS) lets an unbounded number of receivers localize passively, but its signals are unauthenticated and trivially spoofed. Secure time-of-flight-based two-way ranging restores integrity at the cost of forcing every user to transmit, breaking both scalability and covertness, and no existing approach resolves this tension without fixed infrastructure. In this paper, we show that this tension is an artifact of who participates, not of ranging itself, and present SPL (Secure Passive Localization), a protocol in which security comes from authenticated two-way ranging yet the receivers never transmit, recovering GNSS-style passivity without giving up the spoofing and relay resistance of the underlying ranging. Concretely, a small set of authenticated active anchors run a Mutual Multi-Party Group Distance Bounding (MMP-GDB) exchange, and an unbounded population of passive observers recover their own position via time-difference-of-arrival on the overheard messages of that exchange. Cryptographic assurance and hardware trust are concentrated in the anchors; observers localize themselves passively and require no system-wide time synchronization. We analyze the protocol against spoofing, replay, and relay adversaries, as well as an anchor that has been fully compromised. Furthermore, we evaluate in simulation how well the observer's consistency check detects attacker-induced delays: under 1.2 ns timing noise, a 10 ns delay on a single message is detected with probability 0.99 at a false-alarm rate below 1%. We implement SPL end-to-end on Qorvo DWM3000 UWB hardware and show that, in benign line-of-sight operation, passive observers self-localize to a mean error of 0.070-0.826 m within the anchor formation.

---


### 286. [Neural Inverse Design of Acoustic Reliefs](https://arxiv.org/abs/2612.20825)

**<font color=#1a73e8>作者：</font>** Rafael Bischof, Matiss Abolins, Chia-Wei Lee 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Flat walls reflect sound specularly and produce echoes that degrade music, reduce speech clarity, and make conversation tiring. Acoustic diffusers suppress these echoes with uneven surfaces that scatter sound in all directions. Because effective treatment covers large areas, diffusers must also be visually appealing. Differentiable methods have recently made the co-optimization of appearance and acoustics easier by providing gradient-based updates to the reliefs. However, they take five to six hours to optimize a single panel. Our contribution to artificial intelligence is to replace their acoustic solver with neural surrogates, which are fast and differentiable by construction, for the engineering application of designing acoustic diffusers whose appearance follows a target image or a text prompt. Trained on 50,000 reliefs from photographs and parametric shapes, an ensemble of a vision transformer, a Fourier neural operator, and a residual network predicts the diffusion of unseen reliefs with a coefficient of determination of 0.975. Backpropagating through this ensemble, combined with a neural reparameterization of the relief, nearly doubles the solver-validated diffusion of 200 held-out reliefs, from 0.31 to 0.57, in 2.5 minutes per relief on a single graphics processing unit. This speed lets us explore what would be too costly with the solver in the loop: we compare extensions from the literature, warm-start the solver from surrogate designs, and develop tiling for larger panels and design from text prompts. Finally, we 3D-print a 1 x 1 m panel designed from a text prompt.

---


### 287. [Grounding-TTA: Test-Time Adaptation for Visual Grounding with Adaptive Bi-Contextual Self-Consistency Learning](https://arxiv.org/abs/2612.20839)

**<font color=#1a73e8>作者：</font>** Xianbin Yang, Yifan Xu, Linhui Xiao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual grounding (VG) localizes objects from natural-language queries through context-dependent localization rather than simple recognition, yet it typically suffers substantial performance degradation under distribution shifts that alter not only appearance but also scene context and inter-object relations, where standard test-time adaptation (TTA) methods perform poorly. In this work, we formalize this issue as a new setting, Test-time Adapted Grounding, where a pre-trained VG model adapts using only unlabeled test inputs, and we propose a new method, Grounding-TTA, to explicitly adapt context-dependent localization beyond appearance-level statistics. Grounding-TTA performs symmetric bi-contextual self-consistency via two complementary adaptation directions: Context-to-Instance (C2I), which infers the target instance from the surrounding context, and Instance-to-Context (I2C), which preserves target evidence under potentially shifted contextual cues. We adapt these two directions using a Hierarchical Intra-token Masking strategy to enforce multi-level semantic consistency. Furthermore, to address the absence of classification confidence in regression-based grounding, we introduce an Internal-state-driven Adaptive Weighting mechanism that quantifies sample uncertainty from localization representation divergence across stochastic passes and softly modulates the two synergistic branches per sample. Across ten cross-dataset benchmarks, seven corruption types, and three grounding backbones, Grounding-TTA consistently improves robustness over strong TTA baselines. These results indicate that effective VG adaptation should target context-dependent localization rather than mere appearance shifts.

---


### 288. [DIFF-AE: Filling the Detail Gap in Visual Tokenizers with Diffusion Decoding](https://arxiv.org/abs/2612.20848)

**<font color=#1a73e8>作者：</font>** Xikang Guan, Zheng Gu, Jing Huo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A visual tokenizer plays a critical role in modern generative pipelines, as its reconstruction quality effectively determines the upper bound of overall generation performance. However, widely used KL-VAEs still suffer from reconstruction artifacts, which our spectral analysis attributes to a pronounced mid-high-frequency reconstruction gap. To address this, we propose DIFF-AE, which replaces the KL-VAE decoder with a diffusion model. Our theoretical and empirical analyses show that, for KL-VAEs, the effective sensitivity to different frequency components scales roughly linearly with their spectral energy, favoring high-energy low-frequency components and underemphasizing low-energy mid-high-frequency ones. In contrast, diffusion decoding is roughly logarithmic, saturating within high-energy low-frequency components while preserving sensitivity in low-energy mid-high-frequency components, thereby effectively balancing spectral emphasis and bridging the mid-high-frequency reconstruction gap. To exploit the full potential of stepwise diffusion decoding, we propose a diffusion-step-aware LPIPS loss (t-LPIPS) that emphasizes global perceptual coherence in early denoising steps and suppresses LPIPS-induced high-frequency perturbations in later steps. We further structure the latent space via a diffusion-step-aware Vision Foundation alignment loss (t-VF), optimizing the latent structure while avoiding over-regularization of fine details. On 256x256 ImageNet, DIFF-AE achieves superior reconstruction fidelity while maintaining comparable downstream generation performance, and demonstrates greater potential for fine-grained downstream visual manipulation tasks. The project page is this https URL

---


### 289. [Evaluating the Stability of Feature Attributions Beyond F1 Scores in Dry Bean Variety Classification](https://arxiv.org/abs/2612.20858)

**<font color=#1a73e8>作者：</font>** Shahriar Khan, Tobias Deußer, Lorenz Sparrenberg 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine learning systems that identify seed varieties from morphological measurements are increasingly used to support seed certification and grain sorting, and post-hoc explanation methods such as SHAP and LIME are the usual way to make their decisions inspectable. An explanation is only useful to an inspector or breeder, however, if it does not change when nothing relevant has changed. We study how stable SHAP and LIME explanations are on the Dry Bean dataset, a seven-variety benchmark of 13,543 beans described by 16 shape features. Four model families (logistic regression, decision tree, random forest, and a multi-layer perceptron) are each trained with ten seeds on a fixed split, and 3,200 local explanations of 40 test beans are compared along five axes of variation: training seed, nearby inputs, sample group, explanation method, and model family. All models reach a Macro-F1 between 0.912 and 0.934, yet their explanations are far less consistent than their accuracy. Retraining the same model changes on average one of the five most important features. Two model families explaining the same bean share fewer top-5 features (0.475) than one model explaining two unrelated beans (0.521), and grouping highly correlated size features does not remove this gap. The most accurate model, the MLP, has the least stable explanations, and explanations are least stable precisely for the Sira and Dermason beans, which account for 43-45% of all misclassifications. We conclude that explanation stability must be evaluated separately from accuracy, against explicit baselines, before explanations are used in agricultural decision support.

---


### 290. [EgoHOIR: A Benchmark for Hand-Object Interaction Recovery from Egocentric Video](https://arxiv.org/abs/2612.20864)

**<font color=#1a73e8>作者：</font>** Junzhe Wu, Mingrui Yu, Tiao Tan 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Egocentric human videos offer a scalable source of demonstrations for dexterous robot learning. Turning these videos into 3D interaction data, however, requires recovering hands, objects, and how they move relative to each other. Although multi-stage recovery pipelines are increasingly used, existing benchmarks mainly test individual components or assume that object annotations are provided. It remains unclear whether complete pipelines work reliably across diverse videos. We introduce EgoHOIR, a system-level benchmark for complete hand-object interaction recovery from egocentric RGB video. Given only video and an object name, EgoHOIR evaluates hand pose, object geometry and motion, their spatial relationships, and the availability of valid outputs across multiple datasets. We evaluate five hand estimators, two complete pipelines, and exploratory agentic methods. The results reveal substantial limitations: even the higher-coverage end-to-end pipeline passes geometric validity checks on only 53% of clips, while large interaction errors in accepted reconstructions make it difficult to reliably recover fine-grained hand-object interactions and contact relationships. Current recovery pipelines are also too slow to support large-scale video processing. EgoHOIR establishes a unified foundation for evaluating and advancing complete HOI recovery. Our findings further motivate more reliable and efficient recovery pipelines and HOI-specific foundation models that jointly capture hands, objects, and their interactions.

---


### 291. [RestoreAnyone: Reference-Guided Face Video Restoration with Zero-Shot Identity Adaptation](https://arxiv.org/abs/2612.20866)

**<font color=#1a73e8>作者：</font>** Ziyan Chen, Liangbin Xie, Yihao Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite rapid progress in video restoration, general-purpose restoration models still fail disproportionately on faces, manifesting as structural distortions and identity drift that render the outputs practically unusable. To address this bottleneck, we propose a scalable Reference-guided Face Video Restoration (Ref-FVR) framework, namely RestoreAnyone, that leverages reference images to restore high-quality and identity-preserving faces in videos. Specifically, we introduce two key components: weight-shared temporal concatenation to propagate reference priors across frames, and uncertainty-aware attention gating for adaptive reference modulation. To establish a benchmark for the newly formulated Ref-FVR task, we introduce a large-scale benchmark, namely MovieID. Its training set consists of 32k face clips spanning 2.5k identity groups with diverse reference-clip pairs. Extensive experiments demonstrate consistent improvements over state-of-the-art methods, with up to 49.5% relative gain in identity temporal consistency. Importantly, RestoreAnyone shows its zero-shot identity adaptation capability, serving as a plug-and-play face restoration module for general video restoration pipelines, converting face-degraded outputs into deployment-ready results. Project is available at this https URL.

---


### 292. [What Makes a Good Activation Function for Continual Learning?](https://arxiv.org/abs/2612.20868)

**<font color=#1a73e8>作者：</font>** Etienne Künzel, Achref Jaziri, Visvanathan Ramesh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continual learning requires neural networks to learn new tasks without catastrophically forgetting previously acquired knowledge. Recent studies show that activation functions (AFs) can help preserve plasticity; however, plasticity alone does not prevent previously acquired knowledge from being overwritten. In this work, we show that AFs can intrinsically regulate both stability and plasticity to some extent. We discuss three desirable properties of activation functions and examine how they shape the stability-plasticity trade-off. Building on these findings, we propose SZA, a novel activation function that combines symmetry, zero encoding, and value annealing to help mitigate this trade-off. We evaluate SZA on three incremental learning benchmarks and find that it consistently improves knowledge retention without slowing adaptation, achieving better relative stability than standard and state-of-the-art AFs. Further analyses of representational dynamics and training costs show that our proposed activation design provides stable preactivations with low computational overhead compared with more adaptive AFs. More broadly, our results establish AF design as a promising direction for addressing the stability-plasticity dilemma.

---


### 293. [Topology-Guided Soft Assignment to Perturbed ETF Reference Vectors for Multi-View Clustering](https://arxiv.org/abs/2612.20872)

**<font color=#1a73e8>作者：</font>** Yu Ouyang, Jingxuan Li, Guoqing Chao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent studies have introduced equiangular tight frame (ETF) geometry into multi-view representation learning to enhance the separability among different clusters. However, without label supervision, the correspondence between samples and ETF directions cannot be obtained directly, limiting the direct application of ETF geometry to multi-view clustering. To address this issue, we propose Topology-Guided Soft Assignment for Multi-View Clustering (TSA-MVC). First, the topology-guided soft assignment component combines individual and neighborhood assignment distributions and exploits local structural consistency to estimate more reliable soft assignments of samples to perturbed ETF reference vectors. Second, the guarded collaborative collapse component employs capacity reweighting to limit the concentration of samples on a small subset of reference vectors, while reliability weighting and a warm-up stage reduce the interference of uncertain assignments with representation learning. Experiments on six multi-view benchmark datasets show that TSA-MVC improves ACC, NMI, and ARI by an average of 1.55%, 2.64%, and 2.36% over state-ofthe-art baseline methods. Ablation studies also show that each component is effective. Our code is publicly available at this https URL.

---


### 294. [Fast World Models Without Losing Sight of Objects](https://arxiv.org/abs/2612.20875)

**<font color=#1a73e8>作者：</font>** Xingdong Li, Junyu Chen, Jiaxiang Zhou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Latent world models built on Joint-Embedding Predictive Architectures (JEPAs) let embodied agents plan directly in a learned feature space, but current designs trade planning speed against object-level detail. Object-centric models keep objects separate, but plan slowly and blur boundaries on coarse patch grids; holistic models plan quickly, but lose objects under occlusion. We show that this trade-off is not inherent, because the two limits arise at separate stages that require different inductive biases. Perception on continuous images needs local spatial precision and multi-scale detail to separate objects from occluders, whereas dynamics and planning over unordered objects benefit from relational attention over compact states. We introduce StreamST-WM, an object-centric world model built around this separation. A feature-pyramid tokenizer follows each object as a pixel-aligned tube and summarizes it into a compact appearance-and-geometry token; a factorized predictor forecasts the whole planning horizon in one pass and matches slots directly on the GPU. Trained offline with simulator masks or prompt-free SAM 2 pseudo-masks, the model runs from raw RGB video alone at test time. Across occluded 2D manipulation, 3D multi-object rollouts, and complex video discovery on a consumer GPU, StreamST-WM plans roughly 30 times faster than a slot-based JEPA baseline and improves closed-loop occluded control over mask-free and same-supervision baselines. Single-factor controls confirm that compact tokens and single-pass prediction drive the speed, while the pyramid tokenizer cuts occluded pose error sixfold and makes the model nine times smaller than a matched ViT control.

---


### 295. [Beyond Task Success: Benchmarking and Improving Manipulation Safety in Cluttered Scenes](https://arxiv.org/abs/2612.20880)

**<font color=#1a73e8>作者：</font>** Zhiyu Li, Pengfei Chen, Kaiwen Duan 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing robotic manipulation benchmarks primarily focus on simple, single-target tasks in sparse scenes, offering limited coverage of real-world occlusion, restricted clearance, and collision risks. Moreover, existing evaluations often emphasize task success, failing to adequately capture execution safety: a robot may complete its task despite knocking over surrounding objects, yet such high-risk behavior is undesirable in practice. To address this gap, we build a cluttered manipulation evaluation suite, named RoboClutter, on LIBERO comprising 24 tasks and 432 layouts with obstacles that introduce collision risks and visual occlusion. Its evaluation protocol combines task success, hazard disturbance, and low-disturbance success with phase-local outcomes and exposure-normalized contact frequency. Benchmark evaluations show that dense object arrangements and occlusion during execution substantially reduce both task success and execution safety. To tackle these challenges, we propose OCC-WAM, which jointly predicts future complete occupancy, video, and actions conditioned on a history of observable surface geometry and video available up to the current timestep. In closed-loop evaluation, OCC-WAM improves task success and low-disturbance success by 5.21 and 6.90 percentage points over fine-tuned DreamZero, while reducing hazard disturbance across all six clutter conditions (4.91 percentage points overall and up to 9.72 points in dense clutter with additional obstacles). Within-backbone diagnostics show reduced contact frequency and stage disturbance during task interaction and disengagement/re-approach. Project page: this https URL.

---


### 296. [When Controls Collide: Conflict-Aware Timestep Scheduling for Multi-Condition Text-to-Image Generation](https://arxiv.org/abs/2612.20884)

**<font color=#1a73e8>作者：</font>** Xingru Lai, Jingchao Wang, Sidan Pu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-condition text-to-image generation commonly combines multiple pretrained control branches by summing their outputs with fixed scales throughout denoising. This composition implicitly treats branch effects as independently additive, although all branches perturb the same evolving latent trajectory. Consequently, controls that are individually effective may interfere when combined, with the severity of this interference varying across denoising timesteps. We study this phenomenon by formulating multi-branch denoising as a controlled dynamical system and show that branch effects are additive only to first order, while deviations from additive composition arise from higher-order cross-branch interactions. Building on this insight, we propose ComSched, a trainingfree framework for conflict-aware scheduling of multi-branch composition across denoising timesteps. ComSched utilizes a normalized Lie-bracket-inspired diagnostic to profile pairwise branch interactions and then optimizes timestep-dependent branch scales to suppress potentially harmful co-activation at high-conflict steps. The optimization keeps the total control scale of each branch unchanged from fixed-weight composition, ensuring a controlled comparison. Each schedule is calibrated once for a given combination of condition types and can be reused for new inputs without retraining or additional test-time model evaluations. Experiments with depth, pose, segmentation, and edge controls show that ComSched improves both joint structural fidelity and generation quality. Code is available at this https URL.

---


### 297. [SynHMR: Synergistic Joint-Mesh Modeling for LiDAR-based Human Mesh Reconstruction](https://arxiv.org/abs/2612.20893)

**<font color=#1a73e8>作者：</font>** Rui Shi, Xiaoqi An, Lin Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> LiDAR-based Human Mesh Reconstruction (HMR) is crucial for understanding human activities in real-world environments. However, the inherent sparsity of LiDAR point clouds often causes severe loss of anatomical details, limiting reconstruction accuracy. Although recent methods have made promising progress, most still follow a decoupled pipeline that first estimates skeletal joints and then reconstructs the mesh, leading to error propagation under sparse observations. To address this issue and fully exploit both the topological guidance of the skeleton on the mesh and the spatial constraints of the surface mesh on the skeleton, we propose SynHMR, a Synergistic Joint-Mesh Modeling framework for robust LiDAR-based HMR. Specifically, we first initialize both the skeletal joints and the mesh vertices as queries equipped with positional information for co-optimization. We then design a Geometry-Aware Transformer that leverages point cloud features to apply the attention mechanism between joint and vertex queries, enabling their iterative refinement through mutual information exchange. Furthermore, we introduce a Noise-Augmented Learning strategy that injects perturbed joint queries during training. This reduces the impact of noise while encouraging bidirectional association between joints and mesh. Extensive experiments on LiDARHuman26M, SLOPER4D, and Human-M3 demonstrate that SynHMR achieves state-of-the-art performance among LiDAR-based HMR approaches. The project page is available at this https URL.

---


### 298. [Utility-Aware Adaptive Expert Routing for Multimodal Sentiment Analysis](https://arxiv.org/abs/2612.20910)

**<font color=#1a73e8>作者：</font>** Haiyang He, Jianwei Zhang, Junfeng Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal Sentiment Analysis (MSA) aims to understand human emotions by integrating complementary yet heterogeneous modalities. Existing adaptive methods mitigate this heterogeneity by estimating the reliability or uncertainty of each modality to directly guide multimodal fusion, thereby conflating three distinct concepts: predictive uncertainty, relative utility, and fusion weights. To leverage their distinct roles in the decision-making process, we present Utility-aware Adaptive Expert Routing (UAER), a hierarchical framework that models these quantities separately with three corresponding components: Modality-Group Probabilistic Experts (MPE), Utility-Aware Router (UAR), and Preference-to-Fusion Calibration (PFC). More specifically, aleatoric and epistemic uncertainties are quantified by MPE, serving as auxiliary inputs to UAR rather than direct learning objectives. As an alternative supervisory signal for UAR routing, we introduce relative utility estimated via out-of-fold (OOF) cross-fitting to alleviate optimistic bias. As routing alone cannot guarantee prediction performance, the final fusion weights are calibrated by PFC while preserving the ordering of preference scores obtained by UAR. Comprehensive experiments on CMU-MOSI, CMU-MOSEI, and CH-SIMS demonstrate that UAER achieves state-of-the-art MAE scores of 0.6817, 0.5079, and 0.3503, respectively, while delivering transparent, sample-wise attribution of routing behavior. Code is available at this https URL.

---


### 299. [GeoReact: Learning and Evaluating Geometry-Conditioned Physical Video Continuation](https://arxiv.org/abs/2612.20925)

**<font color=#1a73e8>作者：</font>** Ya Gao, Conghan Yue, Yifei Song 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Physical video continuation requires predicting how observed motion evolves under the constraints imposed by scene geometry. Recent studies have examined how geometric variations affect generated events and trajectories, but mainly in image-to-video (I2V) settings conditioned on a single initial frame, which depicts scene geometry without providing a temporal record of incoming object motion. Consequently, how models continue observed motion under different geometric conditions remains underexplored. We present GeoReact, a framework for learning and evaluating geometry-conditioned physical video continuation. We construct GeoReact-Train, a simulation dataset of approximately 6.3K videos organized into 1.5K groups of controlled geometric variations. We further establish GeoReact-Bench, comprising 123 videos and 95 registered pairs across 28 groups and 11 rigid-body interaction mechanisms, to evaluate trajectory accuracy, motion responses to geometric changes, motion preservation, and paired physical compatibility. To improve geometry awareness in future prediction, we introduce Geometry-Read, a training-time spatial attention objective that guides future-object queries toward geometry-changed context regions. Experiments across four video backbones show that GeoReact lowers trajectory error, reduces paired response error by 16.7%-54.2%, and increases the paired physical compatibility pass rate by 2.1-26.3 percentage points relative to their respective baselines. Evaluating Cosmos-Nano with GeoReact on CRONOS and Physics-IQ Verified further demonstrates gains beyond our benchmark.

---


### 300. [Beyond Payment Verification: A Lifecycle Relational Security Analysis of Agentic Payment Protocols](https://arxiv.org/abs/2612.20927)

**<font color=#1a73e8>作者：</font>** Yihang Huang, Shengchen Ling, Yajin Zhou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agentic payment protocols let software agents purchase resources and services on users' behalf. Because authorization, payment verification, accounting, and service delivery are often split across separate components, a payment credential can pass local verification while the overall workflow still fails to protect either the user's authorization or the merchant's assets. We present \textsc{RelPay}, a relational security analysis framework for uncovering and diagnosing such failures across the payment lifecycle. \textsc{RelPay} organizes security requirements around authority, consumption, and recovery as 18 security invariants, and specifies which component must enforce each check against which authoritative state. Using relational probes, it verifies whether these guarantees hold when the same payment or entitlement is reused across changing calling contexts, enforcing SDKs, or execution schedules. Applying \textsc{RelPay} across seven agentic payment protocol families (x402, MPP, AP2, ACP, UCP, TAP, and Solana Pay) through specification review, source analysis, and targeted experiments, we uncover 22 security and interoperability findings. Representative cases include a verifier accepting unsigned delegation-reuse claims without checking the current claimant's authority, two SDKs sharing a backing store yet admitting the same transfer twice, and a funded channel collecting nothing for delivered service after the payer closes the channel and falls silent. Together, these findings show that securing agentic payments requires not only validating individual payment artifacts, but also enforcing relational guarantees at the right lifecycle boundaries.

---


> [!TIP]
> 当前位于：**251-300**（第 6/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
