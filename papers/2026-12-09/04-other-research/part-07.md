# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**301-350**（第 7/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

---

### 301. [EAAR: Reliability-Controlled Verification for Visual Autoregressive Speculative Decoding](https://arxiv.org/abs/2612.09566)

**<font color=#1a73e8>作者：</font>** Zhenbang Ren, Jingyu Li, Juntao Liang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Visual autoregressive image generation requires hundreds or thousands of sequential target-model decisions. Although speculative decoding reduces target-side work through draft-then-verify generation, exact verification can often reject plausible visual-token continuations. Conversely, while relaxed verification improves throughput, unsupported inexact acceptance can degrade image fidelity. To address this dilemma, we introduce EAAR, a training-free verifier-side policy whose core reliability mechanism is an entropy-scheduled hard local-support gate. For each verified candidate, target entropy determines the admissible target-embedding neighborhood and its required probability mass; the core gate commits an inexact candidate only when both support conditions are satisfied. For throughput-oriented settings, an optional neighborhood-constrained relaxed-boundary branch probabilistically reconsiders selected hard-gate rejections. Across standard benchmarks including COCO and PartiPrompts, EAAR achieves step compression ranging from 3.69 times to 4.80 times, exposing a controllable quality-throughput frontier without retraining.

---


### 302. [The Role of Weight Decay in Training Data Reconstruction from Feature-Learning Networks](https://arxiv.org/abs/2612.09583)

**<font color=#1a73e8>作者：</font>** Edward Tansley, Coralia Cartis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The weights of a trained neural network can be used to reconstruct its training examples. Reconstruction guarantees in the neural tangent kernel (NTK) regime rely on per-neuron parameter changes vanishing as the width grows. We study what changes when wide networks learn features, in the maximal update parametrisation ($\mu$P). For two-layer networks trained without weight decay, we prove that the stationarity attack has a nonzero residual at the true training data at short times during training, and our experiments show that this mismatch persists at convergence. With weight decay, the outcome depends on the reference relative to which the weights are penalised. For two-layer networks at exact stationary points, the distribution of the trained weights is absolutely continuous with respect to Lebesgue measure if and only if that of the reference is. With anchored weight decay, which penalises the distance to a random or pretrained reference, this identifies the active training points at sufficient width. With standard weight decay, sufficiently few distinct neurons and a rank condition instead allow different datasets to satisfy the same stationarity equations. At global minimisers of the infinite-width mean-field problem, the law of the trained neurons is the image of the reference law under the optimal transport map for the quadratic cost. For fully connected deep networks with anchored weight decay, the row space of the weight change between the first two hidden layers equals the span of the first-layer features of the active training points. Under density, rank and width conditions, these points are the only inputs whose features lie in this span, which gives an algorithm that searches for points separately. Experiments on synthetic data, MNIST and CIFAR-10 distinguish local identifiability from blind search and demonstrate reconstruction from models trained in single precision.

---


### 303. [Worlds at Anchor: Consistent Multi-Agent World Generation with 3D Anchors](https://arxiv.org/abs/2612.09618)

**<font color=#1a73e8>作者：</font>** Woonho Ko, Minjun Kim, Hyun-kyu Ko 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-agent video world models generate future observations for agents moving through a shared environment. A central challenge is maintaining scene consistency across agents, especially when generating regions not visible in their initial frames. Existing approaches share information across agents but leave spatial correspondences between their video tokens largely implicit. We propose a multi-agent video world model with 3D Anchor Attention, which uses shared 3D anchors to guide information exchange across agents according to scene geometry. These anchors gather features from video tokens and share them across agents for consistent scene generation. We sample anchors along target camera rays and refine uncertain anchor depths along each ray during generation, aligning anchors with scene surfaces to connect video tokens corresponding to the same scene locations across agents. We collect two-agent video datasets for static and dynamic scenes and introduce SharedScene-Bench for evaluating cross-agent scene consistency. Experiments show that our model outperforms prior multi-agent video world models in scene consistency across both static and dynamic scenes, while achieving superior visual quality in static scenes.

---


### 304. [TranSMT: Joint Semantic Reasoning for String Transformation Constraints](https://arxiv.org/abs/2612.09621)

**<font color=#1a73e8>作者：</font>** Rui Han, Jiangnan Li, Ziheng Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> SMT string solvers support symbolic execution, security analysis, and program verification, where inputs undergo operations such as replacement, encoding, sanitization, parsing, and splitting. Many resulting formulas relate original inputs, intermediate strings, and final outputs across several string transformations. Existing procedures are effective for supported fragments or isolated operations, yet miss facts that emerge only when relations across multiple transformation paths interact with content or length constraints; no single atom necessarily exposes the contradiction. We present joint semantic reasoning that derives atom-level summaries, composes them along transformation paths, and joins the resulting relations with formula-level side constraints. A guarded semantic contract records each candidate's active premises, semantic result class, and permitted solver action so exact rewrites, consequences, refutations, and witnesses can be used together soundly in DPLL($T$)-based solving. We implement the approach in TranSMT and evaluate it on 2,854 formulas spanning SMT-COMP 2025 and fixed-index split-constraint benchmarks. TranSMT solves 2,455 formulas, 310 more than its Z3-Noodler host without losing any host-solved instance. Of these additional decisions, 254 are on hard Post Correspondence Problem (PCP) benchmarks, 48 are on Transducer+ formulas, and 8 are on constructed split benchmarks. TranSMT also solves 276 formulas missed by all four default baselines.

---


### 305. [A Simulation-Driven Attention U-Net Framework for Spatiotemporal Breast Tumor Growth Prediction Using CBIS-DDSM Dataset](https://arxiv.org/abs/2612.09629)

**<font color=#1a73e8>作者：</font>** Sobia Dastgeer, Askold Vilkha, Povilas Treigys 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Breast cancer (BC) remains one of the leading causes of cancer-related mortality among women. Breast tumors that grow quickly are more likely to metastasize to other organs of the body, highlighting the urgent need for precise tumor growth prediction to enable earlier diagnosis and timely intervention. Predicting tumor growth dynamics can improve the chances of detecting this spread before it progresses. This study investigates breast tumor growth through computational modeling based on the Fisher--KPP reaction diffusion (R-D) equation, parameterized by the tumor cell proliferation rate ($\rho$) and the diffusion coefficient ($D$). We propose a simulation-driven deep learning framework in which the Fisher-KPP reaction diffusion equation is used to generate the breast tumor concentration maps and then these maps are used to train and evaluate a modified Attention U-Net for predicting spatiotemporal breast tumor growth based on specified model parameters and temporal information. We also employed layer class activation mapping (LayerCAM) to visualize the decision making process of the proposed deep learning model, identifying the specific image regions that contributed most to its predictions. A comparative analysis between these LayerCAM derived regions and the ground truth confirmed that the model attends to relevant areas, providing interpretable evidence to support clinical decision making process. The findings indicate that precise modeling of tumor dynamics enhances the prediction of tumor progression and therapeutic response, advancing personalized treatment approaches and improving clinical outcomes.

---


### 306. [Depth Hybrid Attention](https://arxiv.org/abs/2612.09634)

**<font color=#1a73e8>作者：</font>** Ziyao Xu, Yanxi Xie, Yanzipeng Gao 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present Depth Hybrid Attention (DHA), which preserves the efficiency advantages of hybrid attention architectures while outperforming both full attention and standard hybrid baselines. Specifically, DHA introduces cross-layer aggregation along the vertical depth dimension prior to temporal attention. To preserve temporal efficiency and avoid representation mismatch across heterogeneous layers, we isolate layers by attention type into separate depth banks and tailor depth-routing schemes to each mechanism. This design expands the effective context scope across layers while keeping temporal storage and computation compact. Generalizable across diverse hybrid attention architectures, DHA delivers consistent performance gains across short-context and long-context benchmarks.

---


### 307. [DuoRAE: Bridging Semantics and Reconstruction for Image Generation](https://arxiv.org/abs/2612.09643)

**<font color=#1a73e8>作者：</font>** Shawn Chen, Wyhao Gao, Jasper Sham 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Representation autoencoders (RAEs) train generators in the feature space of frozen pretrained encoders, but semantic features may not retain the fine-grained details needed for faithful reconstruction. Most prior methods draw these details from intermediate layers of the same encoder, whose pretraining objective does not involve pixel reconstruction. We introduce DuoRAE, which supplements frozen DINOv3 features with features from a frozen MAE encoder pretrained to reconstruct masked pixels. To address the generation degradation caused by directly fusing MAE features, Residual-Capped Fusion (RCF) retrieves them through cross-attention and bounds the resulting update relative to the DINOv3 features, and Relation Matching (RM) aligns the fused latent with their coarse spatial relations. The fused latent keeps the shape of the DINOv3 features, so the generator architecture is unchanged. On ImageNet-256, DuoRAE reduces rFID from 0.299 to 0.168 relative to RAEv2 and improves guided gFID from 1.060 to 1.012. For text-to-image generation, it improves GenEval, DPG-Bench, and GenAI-Bench over RAEv2 before and after supervised fine-tuning, raising post-fine-tuning GenEval from 84.86 to 88.68.

---


### 308. [FAINT: A Factor-Controlled Video Generator and Dataset for Infrared Small-Target Detection](https://arxiv.org/abs/2612.09646)

**<font color=#1a73e8>作者：</font>** Hrishikesh Singh, Aarti Sharma, Millie Pant  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding why an infrared small-target detector fails requires separating the effects of target contrast, size, motion, background and sensor noise. These conditions vary together in existing benchmarks, and most are absent from their annotations. We introduce FAINT, a configurable generator of infrared small-target video with sub-pixel target states, multiple mask conventions and per-frame records of the generation settings and measured output. It combines pixel-integrated target models with target-cleaned real backgrounds and solves target amplitude for a requested local contrast. The model is calibrated to apparent signatures in the available 8-bit imagery. Across the tested sensor-noise sweeps, median realised contrast remains within 2% of the request. Comparisons with real data assess contrast, peak signal-to-noise ratio and area separately for point and resolved targets. Five reproducible corpora provide 465,474 frames for evaluation and training. Using these data, we find that changing the mask convention alone causes 94.5% of predictions that exactly match one rule to fall below intersection-over-union 0.5 under another. Three-seed DNANet experiments also show that the preferred synthetic training distribution depends on the real test set. Restricting FAINT to bright targets raises mean recall on IRSTD-1k and NUAA-SIRST, while the full range performs better on point-dominated IRDST-real. Pre-training improves low-label NUAA-SIRST scores and reduces IRSTD-1k recall and mIoU. For temporal detection, training the public 40-frame DeepPro-Plus on FAINT improves zero-shot TSIRMT detection probability from 0.655 to 0.832 and reduces false-alarm pixels by 21.9 times relative to NUDT-MIRSDT training. These experiments show how controlled generation can help interpret annotation effects and training-data choices in IRST evaluation.

---


### 309. [Is the creator among the commenters? Selective identification with HDAGR](https://arxiv.org/abs/2612.09667)

**<font color=#1a73e8>作者：</font>** Maksim Irgiznov  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Ranking commenters puts someone first even when no name in the discussion matches the credit for the work. The Heterogeneous Dialogue Author Ranker (HDAGR) ranks local names and separately decides whether to recommend one. It uses comment text, order, names and metadata, but sees neither the work nor its credit. We studied 125,000 online discussions from one private corpus. We trained the rankers from scratch; text vectors, where used, came from a frozen pretrained encoder. For each ensemble, we chose a threshold to admit at most 20% of validation discussions without a matching name and applied it unchanged to test. HDAGR returned the matching name in 6,438 of the 8,301 test discussions that contained one (77.56%), with abstentions included in the denominator. Among discussions without a match, 786 of 4,199 passed the threshold (18.72%). Among the 88 such discussions with at least 101 comments, 47 passed (53.41%). In comparisons designed after the HDAGR test result was known, adding pretrained text vectors and their projection improved identification in a model that pooled comments by name. Retraining HDAGR without four terms that adjust attention for names and positions yielded one fewer correct match on the same test. The test set was enriched for matches and overlapped earlier datasets. It does not independently validate the design or establish performance on previously unseen creators.

---


### 310. [SAKI: A Zero-Reference Scene-Adaptive Auto-Tuning Framework for Image Signal Processing and Photo Retouching](https://arxiv.org/abs/2612.09671)

**<font color=#1a73e8>作者：</font>** Chih-Heng Chang, Yuan-Kang Lee, Kuan-Lin Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image signal processing (ISP) and photo retouching operate on images from diverse cameras and photo collections, making generalization across these domains an important requirement. Yet many existing methods learn from domain-specific target images, limiting their generalization across domains. In this work, we propose SAKI, a zero-reference scene-adaptive auto-tuning framework. By formulating expert adjustment as a per-image optimization problem, SAKI bridges perceptual quality priors with interpretable renderer parameters. This design enables cross-domain tuning via gradient ascent, bypassing the need for dataset-specific target images or paired ground truths. For efficient deployment, we distill this per-image tuning capability into a predictor trained on unlabeled images that infers scene-adaptive settings in a single forward pass. On our cross-domain benchmark spanning DSLR photography, smartphone imaging, and portrait retouching, both modes outperform all baselines in cross-domain averages on all four full-reference and both no-reference metrics. In a three-alternative forced-choice user study against the two strongest baselines, SAKI accounts for 54.2% and 61.6% of user preferences for ISP tuning and photo retouching, respectively. Project page: this https URL

---


### 311. [CLW-HFL: Task-Decomposed Hierarchical Federated Learning for Privacy-Preserving Network Intrusion Detection](https://arxiv.org/abs/2612.09677)

**<font color=#1a73e8>作者：</font>** Sepehr Ahmadi, Mahmood Ahmadi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Accurate cyberattack classification is central to network security, yet centralized machine learning requires transmitting sensitive traffic logs to a single server, creating privacy and bandwidth risks. Federated Learning (FL) trains models locally, but hierarchical deployments introduce Non-IID heterogeneity, communication overhead, and convergence challenges that remain poorly understood. We implement and evaluate CLW-HFL, a four-layer hierarchical FL architecture whose core principle is \emph{task decomposition}: the nine attack categories of the UNSW-NB15 benchmark are split across three specialized federated layers, each trained on a non-overlapping subset, while existing privacy components are added as a complementary stage: Secure Aggregation at the router and gateway layers, and Distributed Differential Privacy, Paillier Partial Homomorphic Encryption, and FedAdam on the gateway layer's updates at the Cloud. We evaluate it with a task-partitioned emulation on UNSW-NB15, not on traffic captured at separate network layers. CLW-HFL achieves 0.76\,$\pm$\,0.017 accuracy with oracle routing (upper bound) and 0.70\,$\pm$\,0.014 with a learned MLP routing classifier (90.1\% routing accuracy), surpassing a flat FedAvg baseline (0.65) and matching a centralized baseline (0.70), while transmitting 23.5\% less model-parameter data per round than flat FedAvg (measured). Minority classes (\emph{Worms}, \emph{Analysis}) remain under-detected (F1\,$<$\,0.15). These results report accuracy and communication efficiency for hierarchical federated intrusion detection, and the Cloud-layer behavior under an existing privacy stack.

---


### 312. [DirMamba: Structure-Guided Directional Mamba with Uncertainty Cues for All-in-One Image Restoration](https://arxiv.org/abs/2612.09680)

**<font color=#1a73e8>作者：</font>** Qifan Li, Binbin Song, Yuchen Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> All-in-one image restoration aims to recover the underlying clean images from inputs affected by different degradation types or their mixtures using a unified model. Existing work focuses on degradation-type modeling and degradation-aware architecture design. However, the importance of preserving the directionality of local textures and recovering global background contours is overlooked. To address these issues, we present DirMamba, a structure-guided directional Mamba framework with uncertainty supervision. First, we use structure tensors to dynamically and explicitly select intra-patch scan directions, encouraging Mamba state propagation along the estimated local texture directions. Second, we adaptively organize inter-patch traversal with a greedy algorithm guided by structural affinity scores, facilitating context aggregation along global background contours. Third, to support reliable structural feature refinement across regions, we introduce an uncertainty-supervised gating mechanism that regularizes feature learning with spatially varying uncertainty in intermediate reconstructions. Extensive experiments demonstrate that DirMamba achieves state-of-the-art performance on multiple all-in-one image restoration benchmarks. The source code is available at: this https URL.

---


### 313. [Adapt to the Light, Not to the Defects: Anchored Threshold Recalibration for Visual Anomaly Detection](https://arxiv.org/abs/2612.09701)

**<font color=#1a73e8>作者：</font>** Jungwon Choi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual anomaly detectors are typically evaluated using threshold-free metrics, yet real-world inspection systems rely on fixed decision thresholds. Changes in illumination or exposure can shift anomaly scores, leading to excessive false alarms. Naively recalibrating thresholds from unlabeled score streams is unsafe, as an increase in defect prevalence can raise the threshold and suppress genuine anomaly detections. We formalize this failure by deriving a detector-independent lower bound on the miss rate of quantile-based recalibration. To address this problem, we propose Compensated Tail Anchoring (CTA), a label-free and detector-agnostic method that adapts decision thresholds using a low quantile of anomaly scores, corrected for estimated defect prevalence. CTA requires only anomaly scores, without retraining or modifying the underlying detector. Experiments on three held-out datasets under synthetic appearance shifts show that CTA reduces the false-positive rate from 21.7% to 3.1%, while limiting the increase in the miss rate to 1.7 percentage points under 60-80% defect prevalence. In contrast, conventional rolling-quantile recalibration misses 91.8% of defects. Under real illumination changes on M2AD, CTA reduces the false-positive rate from 86.6% to 23.2%, although the miss rate increases from 9.3% to 70.0%. Further analysis reveals that changes in score dispersion and detector separability impose fundamental limitations on score-only recalibration. These findings establish both the potential and the limitations of prevalence-robust threshold adaptation for industrial visual anomaly detection.

---


### 314. [Automated Data Collection and Registration System for Politically Exposed Persons: A Solution for Financial Innovation](https://arxiv.org/abs/2612.09706)

**<font color=#1a73e8>作者：</font>** Richard Marko, Ctibor Kovalčík  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Politically exposed person (PEP) screening remains hampered by fragmented, unstructured, and fast-changing public information. Existing solutions are either proprietary and opaque or narrowly scoped scrapers that lack auditability and consistent quality controls. We present an end-to-end, provenance-aware system that automatically acquires, validates, normalizes, and stores PEP profiles from publicly accessible web sources. The system introduces (i) a jurisdiction-agnostic PEP schema that models offices, terms, affiliations, and close-associate relationships with temporal scope and source provenance; (ii) a modular extraction pipeline for heterogeneous websites; and (iii) cross-source verification and entity resolution to reconcile noisy, multilingual signals into a single profile. Beyond basic identity, the pipeline aggregates photographs, biographical details, and contextual metadata and packages an evidence bundle (URLs, timestamps, snapshots) to support audit and explainability. We evaluate coverage, precision, timeliness, and cost at scale against public baselines and official rosters, and we discuss deployment trade-offs, legal/ethical safeguards, and failure modes. The results show a transparent, auditable alternative to black-box lists and demonstrate practical applicability to AML operations.

---


### 315. [QCG: Calibrated Directed Geometry for Planning with Visual World Models](https://arxiv.org/abs/2612.09709)

**<font color=#1a73e8>作者：</font>** Yuanpeng He, Pengqi Wang, Fangjing Li 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Visual world models support goal-image planning by predicting the consequences of candidate actions. A short predicted trajectory may cover only the initial stage of a necessary detour, so endpoint similarity can undervalue a useful route. Evaluating this progress calls for an estimate of the remaining cost to reach the goal. We introduce Quasimetric Cost-to-Go (QCG), which learns a directed estimate of remaining steps from recorded trajectories and predicted states to evaluate this progress. QCG uses step-count targets from training trajectories to learn nonnegative weights for visual distance and continuation cost in action scoring. These weights determine how much visual error to accept for a lower continuation cost and remain fixed across goal and candidate-budget changes. Across five pixel-control tasks and five independent training runs, QCG achieves 93.20 +/- 0.40% mean success and surpasses recent state-of-the-art performance by 7.92 percentage points (9.29% relative). When all controllers use the minimum visual cost along each predicted rollout, QCG retains a 49.44-point fair gain on long-goal TwoRoom.

---


### 316. [Coarse complexity hides long-lived memory in confined non-commutative random walks](https://arxiv.org/abs/2612.09719)

**<font color=#1a73e8>作者：</font>** Yuhao Cai, Zhenzhang Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence agents increasingly carry out multistep tasks that require successive tool calls and feedback. To avoid storing complete interaction histories, agents can summarize progress, for example by the number of completed steps. Yet two executions at the same level of progress may call for continuation or for backtracking, and progress alone cannot distinguish them. Common evaluations of such representations settle once the progress probabilities become stationary, while early experiences can shape later states for much longer. Here we formulate this problem using reversible random walks on finite state spaces. On spherically symmetric trees, node depth represents progress and root branches represent early choices. Starting from a stationary depth marginal with all non-root mass in one branch, the depth distribution stays stationary while the branch bias decays on the timescale of the slowest state contrast. Spectral decomposition identifies this contrast, and a discrete Hardy inequality bounds its relaxation time, which can grow exponentially with tree depth under outward bias. To test whether the phenomenon persists when different operation sequences reach the same state, we compare full random walks on finite Cayley balls of the three- and four-strand braid groups with equilibrium models projected onto geodesic length. In the largest outward-biased balls, full relaxation times are 247.28 and 24.48 times those of the length-projected models. These results provide a computable spectral criterion for testing whether simplified state representations retain the historical information needed for long-term prediction.

---


### 317. [Moving Without Meaning: Benchmarking Semantic Expressiveness in Co-Speech Gesture Generation](https://arxiv.org/abs/2612.09722)

**<font color=#1a73e8>作者：</font>** Viswonathan Manoranjan, Haolan Xu, Jie Zhu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Co-speech 3D gesture generators now animate characters in film, games, and virtual agents. They produce natural motion that follows the rhythm of speech. However, they rarely produce meaningful gestures that show what the speech means. Moreover, current benchmarks measure only rhythm and realism, and none evaluate whether a gesture shows a word's meaning. Additionally, measuring how clearly a gesture shows a word has several challenges. People gesture for the same word in many forms, and some show it more clearly than others. A single ground-truth pose cannot capture this range. We introduce a benchmark that grades how clearly a generated gesture shows a word, compared with how people gesture for it. Our judge is trained on word-level gesture labels from three datasets and scores how well a clip shows a marked word in its sentence. It then compares a generated clip's score with those of people who gesture for the same word. The comparison gives the Semantic Expressiveness Rating (SER), an Elo-style scale where a typical human gesture scores 1500. Our results show that the judge tells which word a held-out human gesture shows, while existing scorers stay near chance. Lastly, we benchmark ten recent generators and find that generating semantically expressive gestures remains challenging. Qualitative results and the leaderboard are on our project page: this https URL

---


### 318. [SurgReasoner: Surgical Reasoning Segmentation with Dynamic Difficulty-Aware Reinforcement Learning](https://arxiv.org/abs/2612.09724)

**<font color=#1a73e8>作者：</font>** Dong Zhang, Cheng Xue  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Surgical reasoning segmentation requires a model to infer the target instrument or anatomical structure from an implicit clinical query and produce a pixel-level mask. This setting is far more challenging than category-level surgical segmentation, as targets are specified by functional role, spatial relation, or anatomical interaction rather than explicit class names. It also exposes a key limitation of existing reinforcement learning-based visual grounding methods: standard reward normalization tends to under-optimize clinically important hard samples, such as small instruments, occluded organs. To address this, we introduce SurgSeg-14K, a surgical reasoning segmentation benchmark with over 14K image-mask pairs across seven surgical scenarios and 30 fine-grained categories. Each sample links an implicit clinical query to a binary mask, spatial annotations, and a reasoning trajectory. We further propose SurgReasoner, which decomposes the task into two stages: clinical query interpretation for spatial prompt generation, and prompt-based mask generation with a frozen segmentation model. To improve reinforcement learning for spatial reasoning, we introduce a dynamic difficulty-aware reweighting strategy that combines intrinsic target difficulty with rollout correctness, enabling training to focus on challenging targets. Experiments on SurgSeg-14K show that SurgReasoner outperforms the strongest grounding baseline by large margins, with consistent gains especially on hard samples, suggesting a practical path toward reasoning-driven surgical visual perception.

---


### 319. [Lord of the Rigs: One Tokenizer to Drive Them All](https://arxiv.org/abs/2612.09726)

**<font color=#1a73e8>作者：</font>** Nicolas Sereyjol-Garros, Nermin Samet, Alexandre Boulch 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-centric autonomous driving models are typically developed for fixed camera configurations, limiting their generalization to vehicles with different camera rigs. Existing geometry-based approaches rely on explicit spatial representations that constrain architectural scalability, while geometry-agnostic models often struggle with camera variations. We introduce LoRD, a scalable transformer-based scene tokenizer that encodes arbitrary camera configurations into a fixed-size set of latent tokens. LoRD operates on canonical virtual cameras to improve robustness to intrinsic variations . We pretrain it by combining geometry-aware pretraining with camera-rig augmentation to learn spatially grounded representations without explicit geometric transformations at inference. Our experiments demonstrate that LoRD significantly improves cross-rig generalization across three distinct downstream tasks: 3D object detection, BEV vehicle segmentation, and end-to-end trajectory planning, on real-world and synthetic datasets. The code is available at this https URL.

---


### 320. [Response-Guided Content Takeover for Multimodal Object Tracking under Abrupt Illumination Degradation](https://arxiv.org/abs/2612.09727)

**<font color=#1a73e8>作者：</font>** Yanze Wang, Jinxu Huo, Jie Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose response-guided content takeover to sustain multimodal object tracking when RGB input abruptly fails. The method dynamically shifts template and search content toward depth and thermal observations and stabilizes this transition through temporal gating, with pretrained tracker parameters frozen. Across 100 RGBDT500 sequences under 12 controlled conditions, event-window intersection over union (IoU) reaches 0.512 under blackout and 0.514 under severe overexposure. These scores exceed the highest baseline scores by 0.110 and 0.091, respectively. On DepthTrack, overall F-score increases from 0.5180 to 0.5312 relative to the same-backbone baseline, with a paired 95% confidence interval above zero. F-score on the dark-scene attribute increases by 9.52 percentage points. RGBT234 and LasHeR show small observed AUC gains, with paired intervals spanning zero. These results establish a tracking benefit under severe controlled exposure degradation and a positive effect on natural DepthTrack sequences. Code for the trimodal controlled experiments is publicly available at this https URL.

---


### 321. [PLASMAFLOW: Data-driven simulation of tokamak plasma diagnostics](https://arxiv.org/abs/2612.09728)

**<font color=#1a73e8>作者：</font>** Milan Tresoor, Mohammadmahdi Mehmanchi, Simon Martinus Koop 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Simulators of fusion reactors can support the search for plasma control strategies. They must be able to predict Edge Localized Modes (ELMs): instability events that come with the planned operating regime, but can damage reactor components. Physics-based simulation of ELMs is computationally demanding, so we develop a data-driven simulator of tokamak diagnostics, trained on experimental data from TCV. ELM timing cannot be reliably predicted from the available conditioning information, and a timing-oracle experiment shows that this, not model capacity, prevents deterministic predictors from producing ELM peaks. We address this with PlasmaFlow, a Flow Matching model on a U-Net backbone that autoregressively samples five diagnostic channels, conditioned on a history window and three actuator covariates. We introduce timing-tolerant ELM metrics and show that PlasmaFlow reproduces the ELM peaks that deterministic baselines average away, and generates rollouts of full discharges of up to 2.4s without collapse. These results are a baseline toward fast learned plasma simulators, and suggest that generative models suit other domains where transients occur at unpredictable times.

---


### 322. [Interactive Evidence Resolution for Multimodal Sentiment Analysis](https://arxiv.org/abs/2612.09731)

**<font color=#1a73e8>作者：</font>** Xiaohua Huang, Bingrui Lei, Xiuyan Shao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal sentiment analysis (MSA) predicts utterance-level sentiment from language, acoustic prosody, and visual behavior. Nonverbal cues are observable but context-dependent, as the same cue can signal agreement, sarcasm, or politeness depending on its temporal unfolding and co-occurring speech. We formulate MSA as an evidence resolution problem that requires deciding when a nonverbal cue becomes sentiment-relevant evidence and how to interpret it in linguistic context. We propose Interactive Evidence Resolution Architecture, namely, IERA, which organizes this resolution into three ordered stages. First, Adaptive Temporal Support Encoding learns acoustic and visual representations across multiple temporal scales. Second, Language-Conditioned Selective Evolution updates nonverbal representations via text-conditioned state evolution, yielding interpreted acoustic-language and visual-language evidence. Finally, Language-anchored routing keeps text as an always-active semantic anchor while routing only complementary nonverbal evidence. Experiments on three MSA benchmarks show IERA outperforms strong fusion, state-space, and expert-routing baselines. Across the three benchmarks, IERA improves Acc-2 and F1 by 0.59 and 0.75 percentage points on average over the strongest reported baselines and reducing MAE by 6.5% on CMU-MOSI and 4.4% on CMU-MOSEI. Ablations confirm each stage's contribution and the benefit of language anchoring with selective nonverbal routing, advancing context-sensitive affective computing by treating nonverbal cues as context-dependent evidence rather than static fusion features.

---


### 323. [Paying Attention to Quality: Perceptual Optimization for Diffusion Sampling](https://arxiv.org/abs/2612.09738)

**<font color=#1a73e8>作者：</font>** Zhicheng Liao, Sijie Mai, Jieyu Zhan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image diffusion models have achieved remarkable progress, yet controlling the perceptual quality of generated images remains challenging. Pretrained image quality assessment (IQA) models offer a natural source of perceptual guidance, but incorporating them into diffusion optimization typically requires either retraining the generator or repeatedly decoding intermediate latents, resulting in higher computational costs and unreliable quality guidance. To address this, we propose a framework that transfers pretrained IQA knowledge into diffusion sampling through intermediate attention. Specifically, we introduce the Attention-to-Assessment Manifold Projector (AAMP), which maps structured attention into the feature space of a pretrained IQA model and reuses its frozen assessment head. By aligning quality scores and local gradient directions, AAMP provides a differentiable quality objective without decoding intermediate images. Building on this objective, we develop IQA-Guided Attention Optimization (IGAO), which integrates quality guidance into two stages of sampling. At initialization, it redistributes spatial noise energy according to quality sensitivity while preserving the initial latent norm. During denoising, it adaptively modulates latent gradients to reduce spatial imbalance in quality updates. Experiments across different diffusion architectures and IQA backbones demonstrate that our framework improves perceptual quality and compositional consistency through inference-time quality optimization without modifying the generative model.

---


### 324. [CryoSHARP: A Unified Gaussian Splatting Framework for Homogeneous and Heterogeneous Cryo-EM Reconstruction](https://arxiv.org/abs/2612.09739)

**<font color=#1a73e8>作者：</font>** Dalal E. Aldossary, Omar Mena, Yousef Rajeh 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Single-particle cryo-EM reconstructs 3D macromolecular structures from noisy 2D projection images. Homogeneous and heterogeneous reconstruction are conventionally treated as separate problems, each addressed by specialized models. We present CryoSHARP, a unified Gaussian-splatting framework for both settings. We represent the specimen with a discrete codebook of independent Gaussian mixtures, each optimized only on the particles assigned to it. Gaussians are allocated according to residual evidence: those whose residual gradients agree across disjoint image subsets are split, and a deferred relocation step repositions Gaussians located in the solvent region. On four real EMPIAR datasets, CryoSHARP improves on CryoSplat at every Gaussian budget, and on the CryoBench heterogeneity benchmarks it ranks first or second on every dataset.

---


### 325. [Tag Entropy: A Structure-Agnostic Curriculum Learning Framework for Graph Neural Networks](https://arxiv.org/abs/2612.09741)

**<font color=#1a73e8>作者：</font>** Dulara Madhusanka, Sanka Mohottala, Asiri Gawesha Lindamulage 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Curriculum Learning (CL) orders training samples from easy to hard, but its application to graphs remains limited: existing methods rely on architecture-specific signals such as training loss, or on hand-crafted structural heuristics that do not transfer across datasets. Standard Graph Neural Network (GNN) training sidesteps this entirely, sampling at random and ignoring substantial informational variation across graphs. While pre-defined, generalizable difficulty scores are well established for text and images, no analogue exists for graphs. We propose Tag Entropy, a static, model-agnostic scoring function that measures graph difficulty as the normalized Shannon entropy of node attribute distributions. The same formulation applies to graphs with single discrete tags and to those with high-dimensional categorical features, with the latter handled through a lossless tuple-to-integer compression that preserves joint atom states. Combined with a root-pacing schedule that gradually introduces higher-entropy graphs, the framework requires no pretraining and no domain expertise. Across PROTEINS, MUTAG, NCI1, and OGBG-MOLHIV with GCN, GAT, and GIN backbones, Tag Entropy is competitive with or exceeds twelve baselines. The largest gains appear on architectures most sensitive to ordering: on PROTEINS, GIN improves from 74.11% to 77.86%, and on MUTAG, GAT improves from 69.47% to 73.68%.

---


### 326. [Linear Contextual Bandits with Quasi-Optimism](https://arxiv.org/abs/2612.09742)

**<font color=#1a73e8>作者：</font>** Min-hwan Oh, Harin Lee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many linear contextual bandit algorithms are built around pointwise optimism: their exploration bonuses are calibrated so that the resulting indices simultaneously upper-bound the expected rewards of all available actions with high probability. We study an alternative principle of quasi-optimism, in which the index is allowed to be smaller than a valid confidence bound. We propose and analyze EQOL, an algorithmic framework that replaces the usual confidence-radius bonus with the capped quadratic bonus $\min\{c_{1,t}\|x\|_{V_t^{-1}}^2, c_{2,t}\|x\|_{V_t^{-1}}\}$. Its quadratic branch can be pointwise smaller than the UCB bonus, so the resulting index need not be optimistic. We prove a general regret bound for arbitrary coefficients $(c_{1,t}, c_{2,t})$, separating the exploration cost from the quasi-optimistic residual. With a single gap-agnostic coefficient schedule, EQOL recovers the high-probability minimax $\tilde{O}(d\sqrt{T})$ regret bound and a uniform gap-dependent $\tilde{O}(d^2/\Delta_{\min,T})$ bound, which are optimal up to logarithmic factors. We also provide a geometric interpretation of EQOL through action-dependent ellipsoids, clarifying how quasi-optimism differs from simply shrinking a UCB bonus. Experiments show that EQOL consistently outperforms the evaluated baselines.

---


### 327. [Generalizable Physics Simulation through Compositional Energy Minimization](https://arxiv.org/abs/2612.09746)

**<font color=#1a73e8>作者：</font>** Alexandru Oarga, Yilun Du  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning the dynamics of interacting physical systems is a central challenge in machine learning for the physical sciences. Prevailing architectures such as Graph Neural Networks (GNNs) and feedforward models often fail to explicitly capture the compositional nature of physical laws. Instead of modeling the forces that govern a system, these networks learn to approximate aggregate state transitions. As a result, they lack a causal understanding of the underlying physical interactions, leading to poor generalization in out-of-distribution systems with varying numbers of entities or novel configurations. In this work, we introduce Compositional Potential Minimization (CPM), a framework that casts simulation as an energy minimization procedure over a composition of learned force potentials. Each force component is represented as a separate, interpretable energy landscape, and interaction dynamics emerge from their addition. Inference in CPM is framed as a global energy minimization problem over an arbitrary number of composed functions. Because CPM learns to disentangle separate forces during training, it enables seamless generalization at test time to larger-scale systems and unseen configurations through straightforward compositions of the learned energy components. Our experiments show that CPM significantly outperforms previous state-of-the-art GNN-based solutions in 2D, 3D, and particle-based simulations. Project website can be found at: this https URL

---


### 328. [ViPFixer: View-Aware Video Diffusion with Anchored Photographic Memory for Repairing 3D Gaussian Splatting Renders](https://arxiv.org/abs/2612.09748)

**<font color=#1a73e8>作者：</font>** Minh-Quan Viet Bui, Pablo Garrido, Juan Luis Gonzalez 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video diffusion models are a leading tool for fixing 3D scene renderings, thus turning a damaged render into a clean, temporally coherent video along a camera path. We show that the very temporal prior that ensures these fixers' coherence also renders them unreliable as 3D generators. At an abrupt viewpoint change (a view shift), (i) the video VAE compresses pre- and post-transition frames into a single shared latent and (ii) the 3D RoPE associates the previous latent frame with the closest reference, biasing the model toward image replication. To address these issues, we introduce ViPFixer. Equipped with view-adaptive VAE coding and View-Shift-RoPE (VSRoPE), ViPFixer encodes every camera group on its own and learns a view-dependent temporal positional encoding for camera-aware self-attention. Furthermore, our design choices allow ViPFixer to inject reference photos directly into its self-attention as Anchored Photographic Memory (APM). By keeping the photographic evidence anchored in the cache, APM also stabilizes causal generation over long horizons. Unlike fixer methods that rely on smoothness bias, ViPFixer avoids image replication of the previous view in rendered regions and boosts PSNR by 0.90dB along with markedly sharper perceived quality for transition frames on our view-shift benchmark. At a lower inference cost, ViPFixer yields state-of-the-art results on standard Nerfbusters and DL3DV datasets. ViPFixer paves the way for reliable video-based 3DGS repair across discontinuous trajectories and long camera rollouts.

---


### 329. [Sparse Scene Encoding with Foveated View Set Transformers](https://arxiv.org/abs/2612.09752)

**<font color=#1a73e8>作者：</font>** Emmanuel Daucé, Laurent U Perrinet  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Standard self-supervised visual encoders produce global feature vectors that are rich in semantics but largely devoid of spatial content: shifted views of the same scene are trained to yield near-identical representations, erasing the very information needed to recover their relative position. This paper studies self-supervised representations learned from foveated visual inputs, where high resolution is restricted to the center of each view. We show that combining a forward model, predicting the representation of a target view from the current view and a motor command, with an inverse model, recovering that command from a pair of representations, is enough to force latent representations to re-integrate spatial content. The resulting description is equivariant rather than invariant, without requiring any explicit geometric constraint on the embedding space. Crucially, this spatial content can be inserted into a pretrained encoder through fine-tuning alone, while label information is largely preserved throughout the procedure. This spatial content supports powerful predictive mechanisms: a target feature vector, or ``query'', can be used to direct attention toward specific regions of a scene, effectively building a predictive, content-addressable map from a single view. We further propose representing a scene not as a dense grid of descriptors, but as a sparse set of view vectors: the [CLS] tokens of the views visited by successive saccades. This view set is cheap to store, requiring only a handful of vectors per scene, which makes it a natural candidate both for embedded systems operating under tight memory constraints and for the compressed encoding of past saccades presumably maintained by biological visual systems.

---


### 330. [OAK-Forge: Measuring and Mitigating Verdict Errors in AI-Infrastructure Agents](https://arxiv.org/abs/2612.09760)

**<font color=#1a73e8>作者：</font>** Zhenming Liu, Mingyang Guo, Shuqi Yuan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI-infrastructure agents that tune GPU kernels or quantize models rely on automated verdicts to promote and deliver candidates, yet hardware noise, adaptive search, and runtime tampering routinely corrupt them. We decompose measured-minus-target score error into three intervention points along the measurement pipeline---noise and selection (N), adaptive reuse (A), and in-process tampering (T)---and present OAK-Forge, a dependency-free, contract-frozen harness decoupling observation from judgment via same-job interleaved pairing, paired accuracy gates with budgeted held-out final evaluation, hardened in-process timing, and exact offline replay. Across controlled H20 kernel benchmarks (E1), counterfactual replay of 644 quantization decisions plus resampling (E2), four-round adversarial tamper suites (E3), and 312 live agent runs, we quantify each error channel against ground truth. Cross-job timing carries an ~4% idle offset and falsely promotes 11--14% of no-gain kernels under load (26--28% switching); same-job interleaved pairing cuts this to 2.1% (0.0% after dropping threshold-straddling instances; 0/960 loaded nulls). On an independent third test split, selection-split reporting overstates quantization accuracy by 0.50 percentage points and passes 9/161 invalid submissions; combining held-out data with a non-inferiority bound lowers the gap to 0.03 points and accepts 0/161. Hash-pinned evaluators still accept 20/20 timer-patching and caching kernels without runtime hardening, while across short single-stage live studies no measurable delivery degradation was observed once early harness friction was resolved.

---


### 331. [Learning to Select Nodes in Branch-and-Bound via Tree-Aware Contrastive Learning](https://arxiv.org/abs/2612.09777)

**<font color=#1a73e8>作者：</font>** Tengfei Liu, Jinrun Liu, Bai Yan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Branch-and-bound (BnB) search is inherently hierarchical, yet learning to select its next node remains largely based on node preferences or tree-wide state representations. The central challenge is to turn this hierarchy into decision-relevant supervision. We introduce TreeCL, a contrastive framework that derives node-selection preferences from optimal-path consistency: if a reference optimum remains feasible at a node, it remains feasible at every ancestor. For competing nodes, their lowest common ancestor identifies the shared search context and anchors a contrast between branches that retain or exclude the reference optimum. This converts a structural property of BnB into an ancestor-conditioned selection rule, without requiring the reference solution at inference. Label-preserving branching-sequence augmentation further expands supervision from limited oracle trajectories. Experiments across five families of mixed-integer linear programming problems show significant gains in search efficiency over the evaluated learning-based baselines, transfer to larger instances, and fewer explored nodes on real-world instances.

---


### 332. [High-Memory Masked Convolutional Codes with Directed-Graph Decryption: A new Framework for Niederreiter-Type Post-Quantum Cryptography](https://arxiv.org/abs/2612.09780)

**<font color=#1a73e8>作者：</font>** Meir Ariel  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> This paper develops a new approach to Niederreiter-type post-quantum public-key cryptography by combining high-memory convolutional coding, structural obfuscation, and directed-graph decoding. At the core of the proposed architecture is a scalar parity-check representation of a high-memory masked convolutional code, whose underlying structure is concealed through dense stochastic perturbations and nonsingular matrix transformations. These operations produce a public-key matrix with characteristics resembling those of an unstructured random code, substantially complicating attempts to recover its hidden algebraic properties. While the resulting cryptosystem is designed to withstand known structural attacks, its security against generic code-based decryption methods is evaluated using established information-set decoding complexity estimates. Computational attack costs exceed those of McEliece and Niederreiter constructions by factors greater than 2^200. A distinguishing feature of the framework is its graph-based decryption methodology, in which multiple syndrome-dependent trellises are assembled dynamically from predefined decoding components. This architecture enables authorized users to recover encrypted information efficiently despite the complexity introduced by the masking process and provides a natural foundation for parallel processing in both hardware and software. Furthermore, the convolutional structure permits arbitrary message lengths and, message-independent computational complexity per information bit, with decryption effort growing linearly with message length. By integrating cryptographic obfuscation with computationally efficient directed-graph decoding, the proposed framework offers an alternative foundation for scalable, high-security post-quantum encryption.

---


### 333. [Past the Plateau: Offline Optimization of Already-Strong Prompts](https://arxiv.org/abs/2612.09781)

**<font color=#1a73e8>作者：</font>** Pan Du, Yuyang Liu, Omar Bari  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A recurring situation in production NLP is a prompt that is already strong, written by domain experts and hardened through search-based optimizers until further manual effort stops paying off. We present an empirical study of late-stage prompt optimization, asking whether a lightweight, offline-trained model can extract additional gains from an already-strong prompt cheaply enough to be practical. We study this on two public benchmarks (GSM8K, IFBench), using public data, task-standard metrics, and a specified train/validation/test protocol, and validate it on a proprietary legal citation-verification task derived from a deployed product workflow and an expert-refined prompt, for which we report relative gains only. We find that (i) measurable gains remain past the plateau, including on top of a strong search optimizer it composes with; (ii) the gains come from systematic, bidirectional calibration rather than blunt strictness, and require a learned preference model, since naively sampling and selecting variants does not suffice in the near-ceiling regime; and (iii) how much it helps depends on how much headroom remains, an empirical pattern that can help indicate when to apply it. The method is inexpensive to apply within a task/prompt family: after a one-time offline data-construction and training cost, it produces a candidate static prompt in a single reformulator pass, with no live search loop. This makes it feasible for the late-stage problem rather than cheaper than search at the same task.

---


### 334. [Longitudinal Structural MRI in Alzheimer's Disease: Bridging Measurement, Progression Modeling, and Prediction](https://arxiv.org/abs/2612.09783)

**<font color=#1a73e8>作者：</font>** Md Kawsar Mahmud Khan Zunayed, Abdullah Al Shafi, Sumaiya Rahim Suma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Alzheimer's disease (AD) evolves over years before overt dementia, making longitudinal structural magnetic resonance imaging (MRI) valuable for measuring anatomical change and modeling patient trajectories. This review critically synthesizes three partly disconnected methodological traditions: morphometric quantification of atrophy, disease progression modeling, and prediction of clinical transition or future outcomes. We show how the field moved from pairwise change measures toward latent disease time and subtype-aware models, and we examine how incompletely these concepts have transferred to contemporary deep learning. In the studies we examined, the principal barrier to clinical translation is evidence quality rather than model complexity. Heterogeneous cohorts, endpoints, and evaluation designs limit comparison; external-cohort evaluation is reported in some studies but varies in design; calibration and uncertainty reporting are uncommon; and we identified no prospective evaluation in routine care. We further distinguish T1-weighted atrophy measurement from the MRI sequences used for amyloid-related imaging-abnormality surveillance, and discuss why treatment-related volume changes complicate interpretation of atrophy as an efficacy marker. We conclude with a prioritized agenda for harmonization, subtype-aware prediction, longitudinal pretraining, calibrated time-to-event forecasting, and prospective multisite clinical evaluation.

---


### 335. [ROI-First Progressive Packetization and Transmission for Learned Image Codecs over Erasure Channels](https://arxiv.org/abs/2612.09786)

**<font color=#1a73e8>作者：</font>** Haodong Duan, Jian Chen, Jie Jia  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Bitstreams produced by learned image codecs are fragile when transmitted over lossy narrowband communication links, as packet losses may disrupt the autoregressive entropy decoding process. To address this challenge, we propose a method named Packet-Aligned Semantic Grouping (PASG). This method facilitates the transmission of region-of-interest-first (ROI-first) packet-progressive streams using a frozen image codec, without the need for retraining. We first organize the latent symbols of the frozen codec into independently entropy-coded packet groups according to their saliency. To make this saliency-driven delivery compatible with the codec's autoregressive dependencies, we propose a deterministic replay mechanism that keeps the entropy-coding process synchronized between the encoding and decoding sides. We prove that this mechanism enables bit-exact recovery of all symbols in every completely received prefix that satisfies the replay conditions. Over packet-erasure channels, we further invoke unequal error protection to prioritize critical groups, enabling salient image regions to be recovered first and the complete image to be progressively restored as more groups are received. We validate the proposed PASG on a real LoRa communication system, where ROI-first delivery yields 2.7dB higher high-saliency-region PSNR (hi-ROI PSNR) than uniform delivery at half of the transmission airtime under matched protection. In simulations on three datasets, PASG improves hi-ROI BD-PSNR by 6.1-7.1dB over uniform delivery on the same frozen codec, and under matched-airtime packet erasures it also outperforms the trained progressive codecs DPICT and CTC by 2.4-5.1dB.

---


### 336. [Reliability-aware model-dependent uncertainty placement under data asymmetry for probabilistic load forecasting](https://arxiv.org/abs/2612.09799)

**<font color=#1a73e8>作者：</font>** Gülcihan Özdemir, Sarah Al-Shareeda  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reliable probabilistic load forecasting supports safe day-ahead grid operation, yet forecasters trained on rich data often face degraded inputs at deployment. How this train-deployment mismatch affects uncertainty estimates is underexplored. We propose a unified framework that separates preprocessing, the predictive model, and the uncertainty operator, making the placement of uncertainty a controllable design variable. Any model can be paired with a modular placement, which appends residual quantiles to a deterministic forecast, or an integrated placement, which learns the quantiles inside the model. A paired protocol tests both placements on the same days with degraded and with complete inputs, separating placement effects from degradation effects. The framework thus addresses the mismatch by identifying, for each model, the placement whose intervals stay reliable when inputs degrade. Across seven forecasters from five families, the preferred placement depends on the architecture: the modular placement is more reliable for most models, whereas the integrated placement yields sharp but under-calibrated intervals or recovers coverage by widening them. The mismatch widens intervals in 71.4% of the model-placement configurations and degrades reliability in 57.1%, and the placement gap persists without it. For day-ahead operation, placement shifts scheduling mismatch by 18.2% and reserve-band width by 84.3% on average. Integrated SARIMAX almost halves the daily cost, from 5.94 to 3.14 USD, only by shrinking the reserve band, which raises its coverage error from 0.258 to 0.717. Modular XGBoost gives the best cost-reliability balance: a coverage error of 0.154 at 1.67 USD/day. Uncertainty placement is therefore a system-level design choice.

---


### 337. [Beyond Easy-to-Hard: Investigating Tag-Entropy-Based Training Order in Graph Neural Networks](https://arxiv.org/abs/2612.09803)

**<font color=#1a73e8>作者：</font>** Dulara Madhusanka, Sanka Mohottala, Asiri Gawesha Lindamulage 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph neural networks are conventionally trained using randomly sampled data, despite substantial differences in the informational complexity of individual graphs. Curriculum learning provides a structured alternative by controlling the order in which training samples are introduced. However, existing graph curricula often depend on model-derived signals or dataset-specific structural measures, limiting their efficiency and transferability. We introduce Tag Entropy, an architecture- and structure-agnostic graph difficulty measure derived from the normalized Shannon entropy of node attributes. It supports discrete node tags and high-dimensional categorical features through a lossless encoding that preserves joint attribute states. We evaluate easy-to-hard Tag Entropy CL against random training on MUTAG, PROTEINS, NCI1, and OGBG-MOLHIV, and conduct an additional hard-to-easy Anti-CL analysis on the three TU datasets. Easy-to-hard ordering improves GIN accuracy on PROTEINS from 74.11% to 77.86% and GAT accuracy on MUTAG from 69.47% to 73.68%. Conversely, hard-to-easy ordering achieves the best GCN result on MUTAG, reaching 76.84% compared with 73.68% under random training. These findings demonstrate the value of graph difficulty-based ordering while showing that easy-to-hard progression is not universally optimal.

---


### 338. [Freeze the Claim, Adapt the Evidence Workflow: Fine-Grained Fact Verification with Multi-Agent Systems](https://arxiv.org/abs/2612.09804)

**<font color=#1a73e8>作者：</font>** Chen Han, Shuangyue Qian, Yijia Ma 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Fact-verification systems use adaptive workflows to decompose claims and acquire evidence through retrieval, tools, and multi-agent reasoning. These workflows can improve verification but may alter the claim by dropping qualifiers such as time, quantity, attribution, or comparison scope. We call this failure verification-target drift. Existing methods improve decomposition or retrieval independently but do not explicitly prevent downstream execution from changing an accepted verification target. We present DyVerif, a target-stable fact-verification framework that separates target representation from evidence execution. Heterogeneous decomposers and constrained consensus construct scope-preserving atomic targets, which are frozen before execution. A guarded planner then adaptively composes evidence operators for retrieval, conflict resolution, and synthesis, while deterministic guards prevent target modification. We evaluate DyVerif on Snopes, LIAR-Plus, and AVeriTeC. A target-fidelity audit shows that mutable workflows alter 9.6-14.8% of accepted verification targets, whereas freezing eliminates downstream target mutation by construction. In end-to-end evaluation, DyVerif-Strong consistently outperforms baselines across accuracy, macro-F1, and evidence-aware metrics. Ablations show that target representation, aggregation, adaptive routing, and evidence operators make complementary contributions, with the tested ablations reducing accuracy by up to 4.28 points and JVE by up to 8.14 points. When all settings are held fixed, freezing improves accuracy by 1.6-3.2 points and evidence-aware scores by 2.0-4.4 points under both single and consensus decomposition across all three datasets. Together, these results show that fixing what is verified while adapting how it is verified enables more faithful, accurate, and evidence-grounded fact verification.

---


### 339. [Near-Optimal Cosine Similarity Matrix Calibration](https://arxiv.org/abs/2612.09837)

**<font color=#1a73e8>作者：</font>** Runsheng Yu, Changyi Ma  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study cosine similarity matrix calibration from incomplete features, with each object normalized by its observed norm. Under independent object masks, pairwise independent feature indicators, and retention probability \(q\ge q_0>0\) with known lower bound \(q_0\), we prove minimax mean squared error per entry \(\Theta_{q_0}(B(1-q))\), where \(B\) bounds the energy fraction in any coordinate. Our method estimates \(q\) from the observed masks, rescales the scores, and projects onto the correlation matrices. It attains this rate without knowing \(q\) or \(B\). The matching lower bound holds even with access to masks and retained features. The raw cosine matrix has risk \(O(1-q)\), while calibration attains order \((1-q)/d\) for flat objects. The same estimator also attains the minimax rates \(\Theta(1-q)\) under arbitrary within-object dependence and \(\Theta(\min\{1,(sB)^2\})\) for at most \(s\) adversarial erasures per object. Random-model risks are conditional on positive observed norms.

---


### 340. [Grounding Foundation Priors: Trustworthy Low-Label Brain Tumour Segmentation via Target-Support Regularization](https://arxiv.org/abs/2612.09842)

**<font color=#1a73e8>作者：</font>** Manisha Saha, Soupik Chowdhury, Kalpita Dutta  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large Vision Foundation Models (VFMs) such as the Segment Anything Model (SAM) offer remarkable zero-shot representations, yet deploying them directly for clinical magnetic resonance imaging (MRI) poses fundamental challenges: zero-shot predictions are prone to structural hallucinations, boundary leakage, and lack adaptation to task-specific annotation budgets. Existing adaptation frameworks rely on compute-intensive adapter fine-tuning or interactive multi-prompt distillation, undermining accessibility in resource-constrained clinical settings. We investigate the zero-adaptation overhead regime: leveraging an out-of-the-box, strictly frozen SAM as an offline auxiliary supervision prior to train a lightweight, task-adaptive student model. To prevent the student from inheriting off-target hallucinations and false-positive segmentations, we introduce TS-DiceCE (Target-Support Dice and Cross-Entropy), a differentiable objective that balances overlap across target connected components while penalizing predicted probability mass outside target support regions. Evaluated under strict patient-wise partitions on the LGG brain MRI benchmark to eliminate slice-level data leakage, our framework achieves a mean Dice of 0.898 and an HD95 of 12.4mm with only 20 labeled slices, outperforming supervised baselines and semi-supervised methods. A 2 x 2 factorial decomposition reveals that frozen foundation pseudo-supervision yields a major leap under extreme label scarcity (+0.221 Dice at 1 slice), while target-support regularization prevents error propagation and refines boundary accuracy across all budgets. Cross-dataset validation on MSD Task 01 confirms consistent relative gains (+4.1% Dice) without hyperparameter retuning, establishing a reproducible, compute-efficient paradigm for annotation-scarce biomedical imaging.

---


### 341. [EPOC: Exact Parallel Online Clustering](https://arxiv.org/abs/2612.09859)

**<font color=#1a73e8>作者：</font>** Samir Moustafa  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Clustering with an unknown number of clusters often assigns points sequentially so that each update affects later assignments. This ordered processing defines a specific clustering trajectory, but it also forces points in a batch to wait for their predecessors, so assignments cannot be computed independently in parallel. We study how to accelerate that labeling step while preserving the sequential reference trajectory. Given fixed labels, centroid updates reduce to order-invariant sufficient statistics, so the principal order-dependent bottleneck is the labeling phase. We resolve it with Exact Parallel Online Clustering (EPOC). EPOC first assigns all points in parallel against a frozen snapshot, then reconstructs the prefix states those labels would induce. It verifies each assignment against its reconstructed state and repairs the earliest mismatch. A harmonic drift analysis shows that each centroid's movement decays with its assignment count, licensing a per-point margin certificate that prunes verification to points near decision boundaries and reduces per-batch work to a single parallel distance pass. EPOC carries a prescribed-trajectory guarantee. Its replay-exact variant reproduces the sequential reference bit for bit under a fixed floating-point configuration, and a general matrix-matrix multiplication (GEMM) variant (GEMM-EPOC) is the throughput-oriented alternative with verified-label semantics under explicit floating-point bounds. Across nine benchmark datasets, EPOC exactly matches the sequential reference's clustering quality. On synthetic moderate-to-high dimensional workloads, EPOC and GEMM-EPOC average $3.7\times$ and $3.4\times$ speedup over the sequential reference. At low dimensions, fixed overheads dominate. Among single-pass methods, EPOC matches or exceeds the mini-batch baseline on seven of nine datasets and the multi-pass baselines on three of nine.

---


### 342. [Adaptive Residual Transport for Counterfactual World Models](https://arxiv.org/abs/2612.09871)

**<font color=#1a73e8>作者：</font>** Ning Ning  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Counterfactual World Models (CWMs) extend world models from predicting outcomes under chosen actions to inferring what would have happened under an alternative action in the same observed event, holding the underlying disturbance realization fixed. When actions change the magnitude or orientation of that disturbance's effect, accurate counterfactual prediction requires adapting the observed factual residual to the alternative action. We introduce Adaptive Residual Transport (ART), which separates covariance scale and shape to select constant, gain, rotation, or combined disturbance geometry from factual data, then calibrates the residual correction. ART transports the physical disturbance while accounting separately for shared prediction error and readout noise, aligning the correction with action-dependent dynamics and weighting the observed residual by its reliability. Under explicit shared-error assumptions, we derive the population-optimal linear residual correction, which motivates ART. In the mechanism study, using a supervised two-dimensional endpoint readout, thirty independently generated datasets span four disturbance mechanisms. Relative to matched after-readout CWM correction, ART reduces pooled physical normalized mean squared error by 56.9% under anisotropic rotation and 34.2% under positive gain, with improvements in all ten rotation fits and all five gain fits. An appearance study with forty fits in ten paired seed blocks confirms reductions of 60.0% for rotation and 50.8% for combined gain/rotation with persistent appearance. Descriptive planning success increases by 13.5 and 12.1 percentage points in these two settings. Exploratory component ablations support the roles of learned geometry and residual calibration in the observed gains.

---


### 343. [FAIR-SAR-2M: A Measured-Generated Full-Aspect SAR Dataset for Automatic Target Recognition](https://arxiv.org/abs/2612.09873)

**<font color=#1a73e8>作者：</font>** Yingyan Hou, Yuhong Huang, Zhenghao Lu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automatic target recognition (ATR) from synthetic aperture radar (SAR) is challenged by aspect-dependent scattering and incomplete angular coverage in measured datasets. Existing generative models can supplement missing observations, but semantic and angular conditions alone provide limited target-specific scattering information. We construct FAIR-SAR-2M, a measured-generated SAR target dataset with more than two million images from 23 unique target categories and full 360-degree integer-angle coverage. We further propose SAR Physical Diffusion Transformer (SPhy-DiT), which integrates structured semantic and observation conditions with measured SAR evidence. Its Adaptive Weighted Angle Encoder (AWAE) provides scattering-informed angular modulation, Physical Constraint Module (PCM) regularizes local scattering statistics, and Source-Disjoint Adaptive Exemplar Conditioning (SDAEC) introduces source-controlled measured evidence. Across five evaluation domains, SPhy-DiT reduces FID by 56.85% on average relative to the second-best method. Generated-data augmentation improves all 72 classification configurations, while full-aspect augmentation increases the six-detector mean mAP@50 by approximately 45.2% over narrow-angle measured-only training. These results demonstrate the value of scattering-conditioned generation and dense angular coverage for SAR ATR. The dataset is publicly available at this https URL.

---


### 344. [3D Consistency Tokens: Explicit Geometric Anchors for Feedforward 3D Gaussian Splatting](https://arxiv.org/abs/2612.09874)

**<font color=#1a73e8>作者：</font>** Seungtae Nam, Jungwoo Kim, Gyeongjin Kang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feedforward generalizable Gaussian models offer an efficient alternative to optimization-based methods but still lag in rendering quality. One potential factor is their use of geometry. Unlike optimization-based methods, which typically use explicit scene point clouds, feedforward models primarily rely on image features to infer scene geometry. In this work, we present 3D consistency tokens, a compact set of 3D anchors that provide a shared reference for establishing cross-view correspondences. Through bidirectional cross-attention, image tokens observing the same 3D region interact with the consistency token anchored to that region, thereby establishing implicit cross-view correspondences. Since the Gaussians are still predicted from the image tokens, their spatial coverage is not constrained by the density or completeness of the input point cloud. This allows a single architecture to leverage point clouds from diverse sources, from sparse COLMAP reconstructions to dense predictions from geometry foundation models. On DL3DV, our method achieves the best performance among feedforward baselines with both types of point clouds. With COLMAP point clouds, it also achieves quality competitive with optimization-based methods, including in zero-shot evaluations on Mip-NeRF 360 and Tanks & Temples. Furthermore, a variant without multi-view attention still produces view-consistent reconstructions even from sparse and incomplete point clouds, which demonstrates that the consistency tokens can establish implicit correspondences between image tokens observing the same 3D regions.

---


### 345. [SCULPT: Spatially Constrained Updates via Learned Perceptual Trajectories for Safe Image Generation](https://arxiv.org/abs/2612.09894)

**<font color=#1a73e8>作者：</font>** Nasrin Imanpour, Jayin Khanna, Renjith Prasad Kaippilly Mana 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image diffusion models trained on web-scale data can produce unsafe images, including sexually explicit content. Existing inference-time and fine-tuning interventions reduce harmful content but also alter benign subjects, composition, and background. We introduce SCULPT, which corrects an image only where correction is required, leaving the rest of the generation intact. Its spatially weighted visual corrections leave the pretrained generator weights unchanged, so the corrective field trains in under 8 minutes. Predicted masks shown during denoising reveal where the intervention acts, making the correction interpretable. SCULPT learns from paired unsafe--safe images with spatial annotations: a region predictor learns where to intervene, and a corrective field learns what change moves the image toward its safe counterpart. During sampling, both act on intermediate clean-image estimates, with the mask restricting the correction to the predicted region. On SDXL nudity suppression, standalone SCULPT achieves approximately 9% lower LPIPS and 4% higher DINOv2 patch similarity than SAFREE at nearby NudeNet-flagged rates, relative to unmodified generations. On UnlearnDiffAtk, it records the lowest observed flagged rate among the evaluated methods, 48-80% below the compared safety baselines, with the highest observed CLIPScore among the evaluated safety interventions. Adding SCULPT to text filtering roughly halves the flagged rate on P4D.

---


### 346. [M2auth: A multimodal behavioral biometric authentication using feature-level fusion](https://arxiv.org/abs/2612.09901)

**<font color=#1a73e8>作者：</font>** Ahmed Mahfouz, Hebatollah Mostafa, Tarek M. Mahmoud 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Conventional authentication methods, such as passwords and PINs, are vulnerable to multiple threats, from sophisticated hacking attempts to the inherent weaknesses of human memory. This highlights a critical need for a more secure, convenient, and user-friendly approach to authentication. This paper introduces M2auth, a novel multimodal behavioral biometric authentication framework for smartphones. M2auth leverages a combination of multiple authentication modalities, including touch gestures, keystrokes, and accelerometer data, with a focus on capturing high-quality, intervention-free data. To validate the efficacy of M2auth, we conducted a large-scale field study involving 52 participants over two months, collecting data from touch gestures, keystrokes, and smartphone sensors. The resulting dataset, comprising over 5.5 million action points, serves as a valuable resource for behavioral biometric research. Our evaluation involved two fusion scenarios, feature-level fusion and decision-level fusion, that play a pivotal role in elevating authentication performance. These fusion approaches effectively mitigate challenges associated with noise and variability in behavioral data, enhancing the robustness of the system. We found that the decision-level fusion outperforms the feature level, reaching a 99.98% authentication success rate and an EER reduced to 0.84%, highlighting the robustness of M2auth in real-world scenarios.

---


### 347. [BTFA: Behavioral Two Factor Authentication For IAM Systems](https://arxiv.org/abs/2612.09911)

**<font color=#1a73e8>作者：</font>** Ahmed Mahfouz, Kamal ALMouh, Khouloud Samrouth 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Traditional user authentication methods, based solely on passwords, are increasingly vulnerable to credential theft, creating a critical need for user-friendly and secure alternatives in Identity and Access Management (IAM) systems. In this paper, we propose Behavioral Two-Factor Authentication (BTFA), a novel user authentication model that enhances the traditional login process by integrating behavioral biometrics as a second layer of verification. By analyzing unique user-interaction patterns such as touch gestures, BTFA authenticates users without imposing any additional burdens. We utilize a Long Short-Term Memory (LSTM) network to analyze touch gestures and sensor data, serving as a dynamic second layer for user authentication during login. A field study was conducted using a custom-developed mobile app with registration and login interfaces, collecting 38542 behavioral samples for model training and validation. The model performance trained using sensor data achieved 97.28% AUC (EER = 6.84%), outperforming touch gestures 78.67% AUC (EER=28.48%) mainly due to stable motion patterns. BTFA sensor-driven approach offers a phishing-resistant, user-friendly two-factor authentication layer, reducing user dependency on the MFA solution during login, particularly in IAM applications where critical and confidential information is accessed and shared, ensuring security and user convenience.

---


### 348. [Towards Zero-Trust Security in the Network Slicing for 6G Autonomous Vehicular Systems](https://arxiv.org/abs/2612.09923)

**<font color=#1a73e8>作者：</font>** Hisham Kholidy, Yusuf Elazzazi, Sherif Abdelwahed 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The 6G networks will enable fully autonomous vehicles (AVs) by providing hyperconnectivity. ultra-low-latency communication, and massive data processing, allowing for enhanced sensor fusion, real-time V2X (vehicle-to-everything) communication, and improved safety and efficiency. This work introduces a novel zero-trust framework that aims to safeguard 6G autonomous vehicles from malicious actors through continuous authentication and authorization, supplemented by localization, positioning, and planning information from the vehicle. The main contributions of this paper include (1) introducing a proof-of-concept of an innovative ZT model tailored to protect 6G autonomous vehicles from intentionally misleading information, thereby enhancing security and reliability. (2) Introducing our recently developed hardware-in-the-loop 5G vehicle testbed.

---


### 349. [Calibration-Guided Abstention for Aerial-Ground Person Re-Identification](https://arxiv.org/abs/2612.09928)

**<font color=#1a73e8>作者：</font>** Mohammad Sabbir Hossain, Md Rashidunnabi, Meer Shariful Haque 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Aerial-ground person re-identification produces identity rankings despite substantial differences in viewpoint and image quality. We evaluate post-hoc abstention in a closed-set setting, where each query identity is present in the gallery. On AG-ReID, a ResNet-50 is trained on 139 identity strings; two disjoint groups of 30 training strings are reserved for confidence fitting and threshold selection. Full-coverage Rank-1 accuracy is 0.681 for aerial-to-ground retrieval and 0.675 in the reverse direction. The margin between the two highest identity scores achieves the lowest pooled area under the risk-coverage curve, 0.106. At a 5% empirical calibration target, it accepts 22.6% of test queries with three errors. A seven-feature logistic score accepts 40.7% with 5.6% error, comprising 4.4% and 6.7% in the two directions. Crop measurements provide little additional ranking benefit. A separately trained AG-ReID.v2 model also favors the margin over the seven-feature score by area under the risk-coverage curve. Dependent queries, data-dependent thresholds, and differences between calibration and test galleries prevent interpreting the reported binomial bounds as risk guarantees. The results support empirical abstention with direction-specific evaluation; they do not establish certified risk control. Source code and fixed identity splits are publicly available at this https URL.

---


### 350. [Beyond One-Sided Likelihoods: Multimodal Conditional Typicality Flows for Causal One-Class Audio-Visual Forensics](https://arxiv.org/abs/2612.09929)

**<font color=#1a73e8>作者：</font>** Chao Chen, Yiqi Tong, Fuzhen Zhuang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> One-class audio-visual forensics authenticates media by testing conformity to the conditional law of natural recordings without synthetic supervision. Yet existing detectors rely on one-sided density or synchronization scores that invert across the guidance spectrum: weak classifier-free guidance contracts conditional variance deep inside the authentic high-density core, while joint audio-visual attention enforces tighter cross-modal coupling than natural speech. Live monitoring further requires strictly causal representations and finite-sample false-alarm control over heterogeneous framing contexts. We introduce Multimodal Conditional Typicality Flows (M-CTF) to test prefix conditional typicality on authentic data alone. M-CTF pairs a temporal innovation flow that captures step-to-step drift under variance contraction with a cross-modal Schur residual flow equipped with two-sided and dead-zone typicality shells. Calibrating these scores via motion-free 2-D framing localization and trajectory-excess order statistics unifies offline authentication and live $t=0$ streaming detection, recovering one-sided likelihoods, static synchronization, 1-D scale localization, and unadjusted sequential rules as special cases. In controlled guidance sweeps and held-out benchmarks, M-CTF restores sensitivity in variance-contracted and joint audio-visual regimes while maintaining calibrated real-time false-alarm control.

---


> [!TIP]
> 当前位于：**301-350**（第 7/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
