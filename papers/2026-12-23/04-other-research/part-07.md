# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**301-350**（第 7/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

---

### 301. [Federated Optimization over Asymmetric Links via Bandwidth-Aware Randomized Direction Assignment](https://arxiv.org/abs/2612.33048)

**<font color=#1a73e8>作者：</font>** Yifan Ji, Yuxuan Zhang, Xiaolu Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Synchronous federated learning (FL) over asymmetric links incurs both the cost of broadcasting high-dimensional models and the delay of collecting updates over heterogeneous uplinks. We propose Federated Learning via Randomized Direction Assignment (FedRaDA), which addresses these challenges by jointly designing local optimization and communication around one shared low-dimensional update. Specifically, each client performs multiple local steps only on its assigned block of a common $r$-dimensional random subspace. Quota-controlled randomized assignment matches upload loads to bandwidth-based targets, while importance weighting corrects unequal assignment probabilities at the common round-start point. The server assembles the complementary blocks, and seeded reconstruction limits the shared broadcast and aggregation upload to $r$ scalars, apart from initialization and seed overhead. We derive a lower bound on the combined downlink--uplink transmission-time speedup over full-update synchronous FL that holds for every assignment realization. It shows that reusing the assignment across local steps couples the importance weights with the gradient-evaluation points. We address this coupling using a frozen common-point estimator and bounds on trajectory drift and martingale noise. Without assuming independent direction assignments, we establish an $\mathcal{O}(\sqrt{d/(rT)})$ stationarity rate for smooth nonconvex objectives under non-IID data, where $d$ is the model dimension and $T$ is the number of rounds. Experiments on OPT-1.3B fine-tuning show that FedRaDA reaches target accuracy on SST-2 and BoolQ with substantially less simulated transmission time than the evaluated baselines.

---


### 302. [Differential Radiation Observations Enable Decoupling of Absorption and Scattering in Water](https://arxiv.org/abs/2612.33055)

**<font color=#1a73e8>作者：</font>** Yifeng Zhou, Huchuan Ma, Qingquan Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Absorption and scattering parameters characterize underwater light propagation,but coupled optical effects make parameter estimates nonunique and this http URL energy attenuation and accumulation of scattered light along the imaging path arise from distinct mechanisms and respond differently across propagation scales,providing a physical basis for distinguishing their this http URL,we propose a synchronous observation method based on multi-camera reference this http URL establishing incremental degradation relationships and luminance residual constraints at different imaging distances,with utilizing the different responses to distance,improves the identifiability of coupled this http URL experiments and controlled tank experiments validated the method's this http URL natural waters,restoration reduced color difference from 26.93 to 9.17 and error of 3D reconstruction decreased from 3.48 to 1.56 this http URL results show that complementary constraints based on distinct radiative transfer responses improve water optical parameter identifiability and provide a new observational strategy for quantitative optical sensing in complex underwater environments.

---


### 303. [CABM: Efficient Concept Augmentation for Interpretable Deep Models](https://arxiv.org/abs/2612.33061)

**<font color=#1a73e8>作者：</font>** Hongbin Lin, Xinyue Xu, Juangui Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Concept Bottleneck Models (CBMs) express predictions through human-understandable concepts, but their concept vocabulary is usually fixed after training. We present \textbf{Concept Augmentation in Bottleneck Models (CABM)}, a procedure for adding supplied concepts without iterative end-to-end retraining. CABM freezes the encoder and existing concept predictors, initializes the new predictors from concept-conditional feature statistics, and applies one EK-FAC-based curvature correction with an explicit update radius. The label head connects the added concepts to the existing task. We bound the local error relative to reoptimizing the appended concept block on the same frozen features and distinguish preserved old concept scores from changes in downstream intervention effects. Across five benchmarks, CABM achieves predictive performance close to full retraining with $10.8$--$61.5\times$ lower update time and a $1.21$--$1.53\times$ speedup over a matched converged frozen-feature probe in the original dataset averages. Larger CUB expansions, cross-concept statistics, and representation diagnostics further identify where the update saves computation, where structured curvature helps, and when additional optimization or feature adaptation is useful. Our code is available at this https URL

---


### 304. [VERDICT: Unleashing Cross-Method Complementarity for Spatio-Temporal Video Grounding through Debate](https://arxiv.org/abs/2612.33068)

**<font color=#1a73e8>作者：</font>** Tao Shen, Minghang Zheng, Junyang Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatio-temporal video grounding (STVG) aims to localize the spatio-temporal tube in a video according to a given natural language query. Existing research has primarily focused on improving individual STVG models. However, different methods often exhibit complementary strengths and weaknesses due to distinct modeling paradigms. Fixed rules such as majority voting and score averaging ignore how predictor reliability varies across videos and scenes. Structured debate offers a sample-adaptive alternative, but generic timestamp-level debate is poorly suited to STVG: its decision space is restricted to candidate endpoints, free-form evidence is often unverifiable and dominated by explicit action cues, and holistic judges struggle to assess both visual faithfulness and decision relevance. To overcome these challenges, we propose Verified Evidential Reasoning over Disputed Intervals for Collaborative Spatio-Temporal Video Grounding (VERDICT), a training-free debate framework for adaptively aggregating heterogeneous STVG predictions. Given multiple temporal predictions, Consensus-Aware Region Decomposition (CARD) partitions the video into consensus, disputed, and irrelevant regions and divides disputed regions into short clips for local include-or-exclude decisions. For each clip, Multi-Perspective Evidential Debate (MED) uses visual prompts to elicit evidence for and against inclusion from three core perspectives (Entity, Action, and Continuity). Finally, R$^2$ Scoring evaluates each argument in terms of Reliability and Relevance, suppresses unsupported or irrelevant evidence, and aggregates verified arguments to refine temporal boundaries and produce the final spatio-temporal tube. Experiments on HC-STVG and VidSTG demonstrate that VERDICT outperforms both the constituent methods and conventional ensemble strategies across diverse method combinations, validating its robustness and generality.

---


### 305. [EvUBody: Resolving Kinematic Ambiguity in Event-Assisted Joint Upper-Body and Hand Reconstruction](https://arxiv.org/abs/2612.33069)

**<font color=#1a73e8>作者：</font>** Xiaopeng Lin, Aobotao Dai, Ruoqi Yang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Extracting precise human manipulation trajectories from video is critical for scaling embodied robot learning. While sparse RGB frames frequently miss high-frequency kinematics and suffer from motion blur, event streams have emerged as a powerful modality to capture asynchronous dynamic changes. However, existing event-based paradigms are overwhelmingly restricted to isolated hand motion, failing to account for the macro upper-body movements that induce complex, ambiguous event patterns across the hand during real-world manipulation. A joint upper-body and hand representation is therefore important for capturing coordinated manipulation motion, yet it has been severely bottlenecked by a fundamental data collection conflict: obtaining precise, continuous 3D joint annotations typically requires invasive wearable sensors or dense optical markers, which destroy the natural visual appearance of the human and suffer from severe occlusion during hand-object interaction. Furthermore, merging separated body and hand tracking systems introduces persistent spatial discontinuities at the wrist. To solve this, we introduce EvUBody, the first comprehensive dataset and benchmark that successfully balances natural RGB-Event visual observation with high-fidelity, spatially aligned 3D kinematic references for the coupled arm-and-hand system. Comprising both simulated and real-world subsets, EvUBody enables our proposed causal reconstruction framework, which fuses sparse RGB spatial anchors with continuous event streams via joint spatio-temporal modeling. Experiments demonstrate the effectiveness of our framework for joint upper-body and hand reconstruction. Under the sparse-RGB protocol, incorporating events reduces overall reconstruction error relative to an RGB-only baseline on both the simulated and real-world subsets. Project details and videos are demonstrated in this https URL.

---


### 306. [TrustCut: Heterophily-Aware Trusted NCut for Attributed Graph Clustering (Full Paper)](https://arxiv.org/abs/2612.33070)

**<font color=#1a73e8>作者：</font>** Longlong Lin, Xuanwei He, Zeli Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Attributed graph clustering aims to partition nodes by jointly exploiting graph topology and node attributes without label supervision. However, its effectiveness can deteriorate on heterophilic graphs, where an observed edge represents relational support but does not necessarily indicate that its endpoints belong to the same cluster. Existing methods either directly propagate over such edges or modify the observed topology to enhance homophily, mixing cross-cluster signals, discarding useful relations, or introducing unsupported ones. Moreover, learned transition reliability is typically used only for graph refinement or representation learning, without being directly incorporated into the clustering objective. To address these limitations, we propose TrustCut, a heterophily-aware attributed graph clustering framework based on the proposed Trusted NCut. Specifically, TrustCut first derives two representations from attribute and graph-filtering branches, and calibrates observed-edge transition strengths via their fused semantic agreement, yielding a reliability-calibrated transition graph without introducing unsupported edges. Then, it performs Personalized PageRank-based trust diffusion over the calibrated transition graph to derive a higher-order trusted affinity where proximity supported by consistently reliable paths receives greater weight. Finally, the resulting affinity graph is directly integrated into the proposed Trusted NCut objective to guide the learning of soft cluster assignments, while Trusted Proximity Alignment and Attribute Distribution Consistency further regularize the learned representations from structural and attribute perspectives. Extensive experiments on ten graphs show that TrustCut achieves superior performance compared with eleven baselines across both homophilic and heterophilic settings.

---


### 307. [All-amplitude modulation in a joint Fourier-Spatial optical convolutional neural network for multi-task classification](https://arxiv.org/abs/2612.33076)

**<font color=#1a73e8>作者：</font>** Shengzhi Qiang, Kaifan Yang, Junsheng Xu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Optical convolutional neural networks (OCNNs) have attracted considerable attention due to their advantages in parallel image feature extraction and optical information processing. However, existing optical convolutional architectures primarily focus on single-task operations, limiting the reuse of optical modulation layers across different classification tasks. Here, we propose a joint Fourier-Spatial optical convolutional neural network (FS-OCNN) for multi-task classification by integrating Fourier-domain convolution. The proposed architecture incorporates three cascaded 4f convolutional layers and two intermediate spatial modulation layers, all of which employ passive amplitude masks. By jointly optimizing four shared modulation masks and a task-specific Fourier-plane mask, the network enables task switching by replacing only the final mask without modifying the shared optical structure. As a demonstration, the proposed FS-OCNN is evaluated on MNIST, Fashion-MNIST, and Kuzushiji-MNIST, further validating the feasibility of multi-task classification using the shared architecture. These results verify a resource-efficient approach to flexible multi-task optical computing.

---


### 308. [Information compartmentalization and decision-process modeling in a multi-agent organizational simulation](https://arxiv.org/abs/2612.33081)

**<font color=#1a73e8>作者：</font>** Mehdi Bozzo-Rey, Samprit Ghosh, Tymofii Kargin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> We simulate a team deciding which business opportunities to pursue. With full information the five roles use either uniform weights (A) or role-specific weights (B). In C, specialists receive noisy estimates of hidden attributes and may request information. Our correction lowers mean gross margin at positive competition levels and reverses its slope. With capped linear scoring at the default cutoff, A earns the most net revenue and pursues more deals. Who may request information at a tie can reverse the B and C ranking. After initial mismatches a source-informed simulator reproduces nine original and composite means at the available precision. Its factorial analysis shows that the margin change alone lowers revenue while both composite revisions raise it. In one revision no pairwise difference meets the adjusted threshold. In the other the largest detected gap is about 0.11% of mean revenue. With twenty attributes, C has the highest mean discounted net profit under both margin laws. Under decreasing margins, the 95% confidence interval for C's mean profit includes zero. Several rules change together. These results do not establish a general advantage for restricting access.

---


### 309. [DiagMIL: Uncertainty-Gated Coarse-to-Fine Multi-Resolution MIL for WSI Diagnosis](https://arxiv.org/abs/2612.33087)

**<font color=#1a73e8>作者：</font>** Jiwon Jeong, Sungrae Hong, Donghee Han 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most advances in whole-slide image (WSI) classification have followed the multiple instance learning (MIL), with multi-resolution (MR) approaches gaining attention under the assumption that higher magnification provides richer evidence. However, high-resolution is not always beneficial: when low magnification already provides sufficient signal, high-magnification details can introduce noise and additional computational cost. This is also inconsistent with clinical practice, where high magnification is typically consulted when the low-magnification overview is inconclusive. Motivated by the coarse-to-fine diagnostic workflow of pathologists, we propose DiagMIL, which reframes MR-WSI analysis for multi-class diagnosis as deciding when to consult high-resolution information. DiagMIL performs low-resolution coarse screening with independent class-wise sigmoid evidence first, and our novel differentiable uncertainty-aware gate selectively activates a high-resolution softmax stage only when coarse evidence is uncertain. To support this decision making, DiagMIL leverages structure-aware graph representations with cross-resolution links and structure-level distillation. Extensive experiments show that DiagMIL consistently outperforms strong baselines. Comprehensive analyses validate our perspective on high-resolution integration, showing that selectively invoking fine-grained evidence is more effective and substantially reduces computational cost. Code is available at this https URL.

---


### 310. [Breaking the High-Frequency Transmission Bottleneck of SAM3 for Complex Scene Segmentation](https://arxiv.org/abs/2612.33088)

**<font color=#1a73e8>作者：</font>** Boyang Hou, Yubin Gu, Wenting Luo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite its strong generalization, SAM3 struggles with fine-grained boundaries in complex scenes, particularly for camouflaged and transparent objects. Yet, the factors underlying these difficulties remain underexplored. To fill this gap, we conduct a frequency-domain analysis of SAM3's feature propagation. Our analysis reveals that boundary-related high-frequency cues remain present in the pretrained encoder but are unevenly transmitted across SimpleFPN branches -- a phenomenon we term the high-frequency transmission bottleneck. We further observe anomalous background responses associated with high-norm tokens in pretrained Vision Transformers, suggesting that direct frequency compensation may amplify irrelevant activations. Guided by these findings, we propose Semantic-guided High-frequency Transmission Restoration, a parameter-efficient framework with complementary internal and external paths. The internal path extracts structural cues from shallow encoder features and injects semantically filtered responses into deep features before FPN projection. The external path leverages image-domain high-frequency priors to refine high-resolution FPN features. Both paths share a semantic-guided purification mechanism designed to preserve target-relevant structures while mitigating background textures, noise, and anomalous responses. Extensive experiments on camouflaged, glass, and transparent object segmentation datasets demonstrate that our method substantially improves SAM3's fine-grained segmentation and outperforms competitive baselines. The code is available at this https URL.

---


### 311. [DNPMorph: Direct Noise-Path Optimization for Smooth and Consistent Diffusion Morphing](https://arxiv.org/abs/2612.33102)

**<font color=#1a73e8>作者：</font>** Harel Mendelman, Or Ronai, Ronen Talmon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image diffusion models possess vast knowledge of our visual world, however unlocking this prior for the task of image morphing remains a significant challenge. Here, we introduce DNPMorph, a diffusion-based morphing method that utilizes a pretrained diffusion model and, unlike existing methods, directly optimizes the noise latents of a morph path so as to minimize smoothness objectives on the corresponding diffusion-generated frames. To make path-level optimization practical, we use a type of zero-order optimization strategy which does not require differentiating through the diffusion sampling process, essentially treating it as a black box. The path is initialized by spherical linear interpolation between the initial noises corresponding to the user-provided endpoint images, and is then refined in a coarse-to-fine manner. We provide a theoretical conditional descent analysis for our method, and empirically compare it to existing diffusion-based morphing methods on four benchmarks. DNPMorph outperforms competing methods on all datasets in terms of path-smoothness metrics and on three of four in terms of FID, establishing a new state-of-the-art for diffusion-based image morphing, albeit at a higher test-time compute budget.

---


### 312. [Linguistic Continual Learning for Video Anomaly Detection](https://arxiv.org/abs/2612.33103)

**<font color=#1a73e8>作者：</font>** Zhanjie Wu, Mingpi Tan, Miaoqing Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing video anomaly detection (VAD) methods are predominantly developed under static data distributions, limiting their ability to continually adapt to evolving scenes and anomaly patterns in real-world environments. Motivated by the potential of linguistic learning to explicitly extract transferable anomaly experiences, we introduce a Linguistic Continual Video Anomaly Detection (LCVAD) framework, which explores continual adaptation through the evolution of external linguistic knowledge without parameter updates or historical video replay. Specifically, our framework is based on discriminative principle induction and selective reflection. First, we develop a Discriminative Principle Induction Chain (DPIC) to derive transferable principles by identifying essential discriminative conditions, generalizing them with model priors, and assessing necessary applicability boundaries. Second, we introduce Discriminative Principle Reflection (DPR) to assess the sufficiency of discriminative conditions and the appropriateness of applicability boundaries, enabling targeted repair of deficient principles. We systematically evaluate LCVAD on four VAD datasets under two task orders to assess its continual adaptation and knowledge retention capabilities.

---


### 313. [Stochastic Constraint Sampling for Energy-Based Constraint Satisfaction Problems: A Two-Stage Analysis](https://arxiv.org/abs/2612.33108)

**<font color=#1a73e8>作者：</font>** Nicolas Schuler, Vincenzo Scotti, Raffaela Mirandola  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Constraint Satisfaction Problems (CSPs) can be formulated as discrete Energy-Based Models whose energy equals the number of violated constraints. Under this view, Markov Chain Monte Carlo methods such as single-site Gibbs sampling explore assignments with progressively fewer violations. Exact updates check every incident constraint across all candidate values. We introduce Stochastic Constraint Sampling (SCS), a plug-in strategy that estimates local violation counts from a minibatch of incident constraints via a Horvitz--Thompson estimator. Substituting this estimate into the Gibbs softmax biases the transition kernel, which we analyze in two stages. First, Bernstein concentration and softmax stability yield an explicit one-step conditional distortion bound. Second, we lift this local control to a stationary Wasserstein bias certificate under a computable Dobrushin-type contractivity proxy and derive an explicit sample-size scaling law in inverse temperature. We evaluate SCS in a controlled study against exact Gibbs sampling and six schedule ablations across four CSP benchmarks (phase-transition 3-Boolean Satisfiability, planted 3-coloring, Sudoku, and a pairwise non-attack $n$-Queens testbed) plus five-instance robustness checks. Shifting exact updates to late, high-$\beta$ sweeps reduces constraint checks by $6\%$-$79\%$ while maintaining quality parity with exact Gibbs, whereas constant-minibatch and front-loaded schedules degrade sharply.

---


### 314. [AwSAM: One-Shot Vocabulary-Free Segmentation of Anything with SAM-3](https://arxiv.org/abs/2612.33114)

**<font color=#1a73e8>作者：</font>** Deepank Kumar Singh, Anurag Nihal, Vedhus Hoskere  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Promptable vision foundation models (VFMs) such as SAM-3 can segment targets from text or geometric prompts, but each input creates distinct limitations for domain-specific applications. Text prompts fail for concepts outside the model's learned semantic space, while geometric prompts incorporating points and boxes require specifying the target in every query image. Few-shot semantic segmentation (FSS) addresses this challenge by specifying a novel category at inference from a small set of annotated support examples. Existing FSS methods follow one of two routes: (i) converting support examples into geometric prompts by matching support and query patch features in a frozen VFM, which improves generalization but underperforms on fine-grained targets due to coarse patch features; or (ii) learning an explicit concept representation through meta-learning on base classes, tens of labeled images, or learned text-token conditioning, which improves performance but limits cross-domain generalization. We therefore ask whether a single annotated example can define a transferable concept directly, without meta-learning, additional annotated data, or a class name. We show that a frozen SAM-3 can hold such a concept in its prompt space, a shared token sequence into which its text, geometric, and visual-exemplar encoders write. Fitting concept tokens in this space bypasses the text encoder entirely, and thus the language prior that limits generalization. We introduce AwSAM, a vocabulary-free FSS framework that fits a set of concept tokens from a single annotated example by test-time optimization. We further study external localization cues by pairing the fitted tokens with point prompts from a simple closed-form discriminant on VFM features. AwSAM sets a new state-of-the-art in one-shot vocabulary-free FSS across 12 diverse benchmarks, outperforming the strongest prior method by 11.3 mIoU.

---


### 315. [StreamEmo: A Benchmark for Multimodal Streaming Emotion Understanding](https://arxiv.org/abs/2612.33139)

**<font color=#1a73e8>作者：</font>** Haoteng Gu, Zhaoyan Pan, Xiangdong Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding human emotions requires leveraging historical context and continuously updating emotional interpretations as new observations arrive. However, existing multimodal emotion benchmarks predominantly focus on short video clips and typically adopt offline settings, where complete video segments are available before inference. These settings do not adequately assess models' ability to leverage historical context and track emotional changes as multimodal information progressively unfolds. To address these gaps, we introduce: (1) StreamEmo dataset, the largest multimodal streaming emotion understanding dataset to date, built upon six existing datasets and comprising 131,830 question-answer pairs; (2) StreamEmo benchmark, which encompasses five task categories (emotion recognition, emotion transition, emotion trajectory, cause explanation, and future response prediction), extending emotion evaluation from the recognition of local emotional states to continuous understanding, dynamic tracking, and anticipation of subsequent developments in streaming scenarios; (3) MSEmo, a multimodal streaming emotion understanding model comprising two core modules: AU-ViT, which compresses visual inputs using temporal information from facial action units; and the Speaker-State Memory Adapter (SSMA), which models speaker states and retrieves historical information to support streaming emotion understanding and prediction. Experiments show that streaming emotion understanding remains challenging for existing models, while MSEmo achieves state-of-the-art overall performance on StreamEmo.

---


### 316. [ReFT: Recursive Reconstruction of Parametric Feature Trees from B-Rep Models](https://arxiv.org/abs/2612.33158)

**<font color=#1a73e8>作者：</font>** Jiahao Li, Qingwang Zhang, Yusheng Luo 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering construction history from Boundary Representation (B-Rep) models is essential for downstream tasks such as parametric editing and simulation. Existing approaches typically recover either Constructive Solid Geometry (CSG) decompositions over simple primitives, which provide Boolean structure but are not readily editable as parametric features, or sequence representations, which often require extensive supervision, lack interpretability, and express feature relations only in a linear form. We propose ReFT, a recursive framework that reconstructs executable parametric feature trees from B-Rep models. ReFT represents construction history as a recursively defined feature tree, where each node explains the current portion of the shape and propagates the remaining residual geometry to child subproblems whose additive or subtractive roles are determined by the tree topology. At each node, a B-Rep feature proposal network first groups boundary faces into candidate operations. For each proposed group, ReFT recovers an executable sketch-based operation by treating extrusion and revolution uniformly as planar profiles swept over a motion family; the sweep frame is inferred from analytic surface types in the face group, and the profile is reconstructed from trimmed boundary evidence by projecting out the sweep direction. Experiments show that ReFT achieves an IoU of 99.44% on a challenging benchmark and generalizes well across multiple additional datasets, significantly surpassing existing state-of-the-art learning-based and geometry-based methods. Beyond geometric fidelity, ReFT recovers plausible feature decompositions with explicit Boolean relationships, producing interpretable and executable CAD programs that support feature-level editing.

---


### 317. [Image Moments for Digital Pathology: Evaluating Tchebichef Moments as Robust Features for Breast Cancer Histopathology](https://arxiv.org/abs/2612.33166)

**<font color=#1a73e8>作者：</font>** Keun Woo Kim, Barmak Honarvar Shakibaei Asli  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Background and Objective: Image moments remain relevant in medical image analysis; however, their applicability to whole-slide histopathology images is underexplored. Whole-slide images are gigapixel-scale and highly heterogeneous, which poses significant challenges for efficient, robust, and scalable feature extraction. This study aims to investigate the suitability of Tchebichef moments as a compact and computationally efficient feature representation for breast cancer histopathological image analysis. Methods: A multiple instance learning framework was employed to perform breast cancer classification using haematoxylin and eosin-stained microscopy images. Features were extracted using Tchebichef moments and quaternion Tchebichef moments and compared with deep features derived from convolutional neural networks. Classification was performed using support vector machine, random forest, and k-nearest neighbour classifiers. Robustness was evaluated under image degradations, including noise, blur, and compression artefacts. Results: The combination of low- and high-order Tchebichef moments achieved an exploratory maximum test-set classification accuracy of 80% using a support vector machine, comparable to deep learning-based features while requiring substantially fewer features. Tchebichef moment-based features demonstrated favourable retention of classification accuracy under increasing levels of noise and artefact corruption, particularly when combined with a support vector machine. Feature extraction times remained in the sub-millisecond range, indicating high computational efficiency. Conclusions: Tchebichef moments provide a robust and efficient feature representation for breast cancer histopathological image analysis. Their competitive performance, strong robustness to image degradation, and low computational cost motivate further evaluation in computational pathology pipelines.

---


### 318. [From Digits to Operands: The Granularity of Information Routing in Transformer Arithmetic](https://arxiv.org/abs/2612.33168)

**<font color=#1a73e8>作者：</font>** Jiamu Kang, Jieying Tang, Yangdong Deng  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When an attention head reads a number, which digits influence the answer? We test digit and operand transfer on 1,024 arithmetic problems shared by three transformers. After an early query change in Ouro-2.6B, one head appears to favor tens even when injected vectors have equal length. Moving the intervention by one token changes this conclusion. We select 512 new problems where changing the units digit of the first operand to either donor's leaves the answer's first digit unchanged. With that digit fixed, injecting the same units vector at the prompt end yields one hit in 1,024 trials, versus 440 when predicting the second digit. With the head's own attention weights, reading a complete donor at both steps yields 540 whole-operand matches in free generation, versus zero at either step alone. Digit-by-digit answer editing could also produce these matches. On multiplication, only 36 of 1,584 trials (2.27%) with distinct predictions match recomputation, versus one for a fixed offset. The numerical effect of a read depends on when the model can use it.

---


### 319. [PostTrainBench-Pro: How Well Can AI Agents Post-Train Domain-Level Capabilities under Controlled Compute?](https://arxiv.org/abs/2612.33171)

**<font color=#1a73e8>作者：</font>** Zhengxiang Cheng, Ruixuan Jia, Yuanning Feng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents are increasingly used to post-train models, yet existing benchmarks optimize one benchmark per run, measure compute in wall-clock time, and detect contamination only after training. We introduce PostTrainBench-Pro, which evaluates whether agents can improve a model's capabilities in a domain under controlled compute. PostTrainBench-Pro covers three domains, Math, Code, and Tool-use, each evaluated on a benchmark suite, plus a joint track in which a single checkpoint is evaluated on all three suites. Compute is measured in held GPU-hours, which include only the time during which GPUs are allocated to a job, and the training infrastructure rejects data that overlap evaluation items and accepts only checkpoints produced by its own training jobs. We find that optimizing a single benchmark often lowers performance on the other benchmarks in the same domain. Across seven agent backends and three base models, the strongest agents match a human baseline within single domains, but trail it by an observed 5.5 points on the joint track, and 68% of domain runs attempted to train on evaluation items. Current agents can match our human reference recipe on one domain, but not yet when one model must cover several. Our code is released at this https URL.

---


### 320. [An Efficient One-Shot Federated Medical Imaging via Variational Inference Parametric Feature Transfer](https://arxiv.org/abs/2612.33179)

**<font color=#1a73e8>作者：</font>** Omid Orang, Pedro H. Barros, Giulia Zanon de Castro 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This study introduces a one-shot federated technique for medical imaging called FBPFT-VI, a Variational Inference parametric feature-transfer approach. Each client freezes an Attention-MobileNetV2 encoder to extract features, then fits a variational posterior over its class-conditional feature statistics and transmits only the posterior parameters. The server samples synthetic features from these posteriors and trains a cosine classifier head, using Variational Inference to combine client contributions in a single aggregation round. Across multiple medical imaging benchmarks under IID and heterogeneous settings, FBPFT-VI improves the communication-accuracy trade-off.

---


### 321. [Learning to Measure: Differentiable Feature Networks for Physical Signals](https://arxiv.org/abs/2612.33187)

**<font color=#1a73e8>作者：</font>** Beining Pan, Chongwen Sun, Yixiao Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In physical experiments, analyzing observational signals amounts to mapping raw measurements to underlying physical properties. Two paradigms currently dominate this task. End-to-end neural networks learn the mapping directly from data with strong predictive accuracy, yet their internal representations rarely admit clear physical interpretation. Handcrafted feature engineering uses a fixed physics-grounded pipeline to extract physically explicit intermediate features for a compact classifier; while interpretable, its optimal parameters cannot generally be determined a priori. To combine both strengths, we introduce differentiable feature networks. Guided by physical analysis, the researcher specifies the operations for extracting high-value physical features, assembles them into a Differentiable Physical Front-end (DPF), and couples it to a low-capacity downstream classifier. Trained end-to-end on the predictive objective alone, front-end parameters and classifier weights are jointly optimized via gradient descent without a priori tuning or exhaustive ablation search. Across two physical measurement tasks, DPF generalizes effectively across unseen experimental conditions: on steel-plate thickness identification, front-end adaptation outperforms both fixed-feature and end-to-end baselines; on rotating-prism side-count identification, it achieves high accuracy without tachometer input, comparable to a matched-budget convolutional network while yielding order-domain rules that transfer directly into classical signal-processing pipelines. Post-training verification confirms that the learned parameters and intermediate features align with physical expectations, deepening our understanding of the underlying physical mechanisms.

---


### 322. [A Multi-Signal Dataset for Evaluating Real-World Photographs: Human Preferences, Automatic Metrics, and Platform Interactions](https://arxiv.org/abs/2612.33193)

**<font color=#1a73e8>作者：</font>** Liyun Wang, Bo Jiang, Lijun Mei  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image evaluation draws on multiple signals that capture different aspects of visual content. This paper presents a dataset construction study linking human judgments, automatic metrics, and platform interactions for real photographs from the Unsplash Full Dataset. Starting from a randomly sampled pool of 4,573 images, we develop 19 content categories through image- and description-assisted discovery, model-assisted aggregation, and manual review. Category-based sampling yields an annotation pool of 1,096 images. Three annotators independently evaluate 9,240 category-specific image pairs along clarity, aesthetics, and image--text matching, recording ties and confidence. Majority aggregation, targeted fourth-person adjudication, and validity checks yield 20,898 accepted pair--dimension records for regularized Bradley--Terry scoring. A complete-case subset contains 1,029 images with human scores, ten automatic metrics, and platform views and downloads. Correlation analysis characterizes relationships among the three signal families and shows that the automatic metrics differ in their associations with the human dimensions. The dataset supports the study of agreements and differences among human judgments, automatic assessment, and observed platform behavior.

---


### 323. [MapMT: Boosting Label Efficiency of Vectorized HD Map Construction via Semi-Supervised Learning](https://arxiv.org/abs/2612.33195)

**<font color=#1a73e8>作者：</font>** Jonas Merkert, Jan-Hendrik Pauls, Nils Alexander Rack 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online HD map construction predicts vectorized map elements from onboard camera images, but supervised training requires costly map annotations. Recent semi-supervised methods exploit unlabeled driving data through task-specific components such as scene reconstruction, temporal refinement, or repeated traversals of the same location. We show that generic semi-supervised learning principles achieve stronger results once they are adapted to vectorized maps. We present MapMT, a mean-teacher framework that combines consistency between clean teacher and strongly augmented student views, masking in image and BEV space, BEV feature consistency, and pseudo-label filtering with a Chamfer-distance NMS, together with a training schedule tailored to the EMA teacher. MapMT requires no architectural changes and applies to the single-shot MapTRv2 and MapQR as well as the temporal StreamMapNet. On Argoverse 2, it consistently improves all three models across all fractions of labeled data, by up to 8.6, 6.4, and 8.7 mAP points, respectively, and increases label efficiency by up to 2.5x. On nuScenes, MapTRv2 with MapMT matches the fully supervised baseline using half the labels and outperforms PseudoMapTrainer, which leverages additional datasets, sensors and models, across the majority of evaluation bins.

---


### 324. [SpecGround: Agentic Visual Grounding via Dual-Graph Reasoning and Spectral Candidate Modeling](https://arxiv.org/abs/2612.33199)

**<font color=#1a73e8>作者：</font>** Chujie Wang, Can Ran, Ruiqi Liu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Referring expression comprehension is a core task in visual grounding. Most existing methods map an image-expression pair to a bounding box in a single pass. They rely on extensive task-specific training to encode compositional constraints into model parameters. This design provides little control over intermediate reasoning and offers no explicit mechanism for error recovery. We present SpecGround, a training-free framework that turns visual grounding into a multi-step reasoning process with persistent candidate states. SpecGround builds a directed scene graph to represent object relations and a candidate affinity graph to capture the structure of competing candidates. Its spectral candidate model analyzes the normalized graph Laplacian to measure candidate separation and ambiguity. These spectral signals guide verification, additional perception, and recovery. Explicit reasoning operators then filter and select the final target. SpecGround can work with different open-vocabulary detectors without updating their parameters. Experiments on RefCOCO, RefCOCO+, and RefCOCOg show consistent performance gains across multiple detectors. SpecGround also exposes its candidate states and decision steps, making the grounding process transparent and easy to inspect.

---


### 325. [Learning Fine-Grained Class-Aware Background Modeling for Point-Supervised Temporal Action Localization](https://arxiv.org/abs/2612.33208)

**<font color=#1a73e8>作者：</font>** Yunchuan Ma, Laiyun Qing, Guorong Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Point-supervised temporal action localization (PTAL) aims to localize action instances in untrimmed videos using only one annotated timestamp per instance, providing an efficient alternative to fully supervised approaches. Despite recent advances, existing PTAL methods primarily focus on action modeling while typically treating all background snippets as a unified, class-agnostic category. This strategy captures generic background patterns but overlooks category-specific background cues, potentially assigning high background scores to actual action snippets and failing to distinguish confusing background regions. To address this limitation, we propose Class-Aware Background Modeling (CABM), which incorporates category-specific information into background modeling at both the supervision and representation levels. Specifically, we generate class-aware pseudo-background labels to supervise a class-aware background classifier, enabling fine-grained discrimination of background snippets associated with different action categories. Furthermore, we construct class-aware background prototypes to capture category-specific background patterns and enhance snippet representations. The resulting class-aware background predictions are then combined with conventional class-agnostic background predictions to exploit their complementary information. Extensive experiments on four benchmarks, including THUMOS14, GTEA, BEOID, and ActivityNet-1.3, demonstrate the effectiveness of the proposed method and its competitive performance against state-of-the-art approaches.

---


### 326. [VDGS: Improving Fidelity in Fast 3D Gaussian Splatting Training via Virtual Densification](https://arxiv.org/abs/2612.33250)

**<font color=#1a73e8>作者：</font>** Xiaobin Deng, Changyu Diao, Min Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fast 3D Gaussian Splatting training must improve fidelity with limited densification. Existing candidate criteria often aggregate gradients or errors at the parent level. Averages over visible views hide how often a Gaussian is seen, and pooling responses over the parent obscures differences between the two sides of a proposed split. We propose VDGS, based on Virtual Densification (VD), to rank candidate splits before creating children. Parent gradient statistics first nominate candidates; the prescribed split geometry then partitions their pixelwise backward signals into two virtual child domains. VDGS combines the activity on both sides with the difference in their net gradient directions. It accumulates these scores across views to decide which parents to split. It reuses the regular backward pass without temporary children or trial training. We compare methods under matched growth budgets on nine Mip-NeRF 360 scenes, averaging runs within each scene. Full VDGS gains 0.45 dB in mean PSNR over direct AbsGS, with higher SSIM and lower LPIPS.
Project page: this https URL

---


### 327. [The Heavy Tail Behavior of Adam: Sharp Rates and a Phase Transition at $p=6/5$](https://arxiv.org/abs/2612.33258)

**<font color=#1a73e8>作者：</font>** Ruinan Jin, Hao Zhou, Xuefeng Bai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Gradient noise in deep learning produces more extremes than light-tailed models predict; finite $p$-moment models permit infinite variance for $1<p<2$. We characterize the expected average squared gradient norm of unmodified coordinatewise Adam under a classical finite-horizon parameter setting. For smooth objectives bounded below and adapted, conditionally centered noise with a bounded conditional full-vector $p$-moment, chord cancellation controls normalization bias through realized second-moment increments. An exact auxiliary-iterate identity and conditional control of stepsize variation handle arbitrary fixed momentum. For unit smoothness, unit initial gap, and a fixed positive noise budget, we obtain matching upper and lower bounds over all constant base stepsizes: the minimax rate is $\Theta(1)$ for $1<p\le 6/5$, $\Theta(T^{3/p-5/2})$ for $6/5<p<4/3$, $\Theta(\sqrt{\log(eT)}\,T^{1/p-1})$ for $4/3\le p<2$, and $\Theta(T^{-1/2})$ at $p=2$. These orders hold in every fixed dimension, including one, with all model parameters fixed. Scalar hard instances combine persistent normalization memory with uphill motion; a smooth staircase proves that the square-root logarithm is necessary. Thus $p=6/5$ exactly separates uniform stationarity decay from nonvanishing minimax risk for this parameter family.

---


### 328. [AIDA automates multi-part CAD assembly geometric design from open-ended functional intent](https://arxiv.org/abs/2612.33261)

**<font color=#1a73e8>作者：</font>** Lingjia Zhang, Tianze Huang, Haoyang Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automating early-embodiment design of multi-part computer-aided design (CAD) assemblies from functional intent remains challenging because existing generative design approaches struggle to resolve geometric interdependencies among components without predefined design specifications. Here we propose AIDA (Autonomous Intent-driven Design of Assemblies), a generative multi-part CAD assembly design framework that can maintain geometric consistency through the intent-anchored staged design commitment representation. It can also progressively establishes interdependent design decisions and adaptively revises them with the centralized supervisor-specialist multi-agent architecture. We quantitatively assess conceptual planning, assembly realization, CAD delivery and geometric quality, as well as human-rated design quality. Experiments show that staged design representation facilitates conceptual problem resolution and precise geometric realization. Across 27 open-ended design tasks, AIDA achieves 100% complete CAD delivery with zero measured solid overlap. AIDA also has higher human-rated requirement satisfaction and novelty with less direct supervisory involvement than baseline workflows. Taken together, AIDA advances autonomous geometric assembly design by connecting open-ended reasoning with verifiable geometry.

---


### 329. [ConvSeqBoost: A CNN-LSTM-AdaBoost Framework for Binary Respiratory Diagnosis-Label Prediction and Shortcut Auditing on ICBHI 2017](https://arxiv.org/abs/2612.33288)

**<font color=#1a73e8>作者：</font>** Jatin Gupta, Santosh Kumar, Ali Imam Abidi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> High performance on respiratory sound benchmarks may reflect demographic and recording-device patterns rather than clinically useful acoustic discrimination. We present and retrospectively audit Convolutional Sequential Boosting (ConvSeqBoost), a two-stage framework for binary diagnosis-label prediction on ICBHI 2017. A compact CNN-LSTM processes log-Mel spectrograms, and an AdaBoost meta-classifier combines its unhealthy-class probability with patient and recording metadata. We compare this framework with acoustic-only and metadata-only models and simple demographic rules. The evaluation includes 6,898 respiratory cycles from 126 patients, with 78 training and 48 test patients in a modified patient-disjoint partition. Whole-dataset preprocessing choices limit interpretation as a fully isolated assessment of generalization. The full model, metadata-only model and age rule each achieve 96.92% pooled-cycle binary balanced accuracy; the full-model patient-clustered 95% confidence interval is 93.8-99.1%. Patient-level balanced accuracy is 89.71%, with 27 of 34 diseased patients and all 14 healthy patients classified correctly. All seven diseased children younger than five with upper respiratory tract infection or bronchiolitis are missed. In a single-device pediatric subset of 21 patients, the CNN-LSTM acoustic probability yields an AUC of 0.531 across cycles and 0.469 after patient-level aggregation. Held-out-device sensitivity is 46.9-50.6%, with no healthy cases available to estimate specificity. These findings show how high pooled-cycle performance can coexist with subgroup failures. The evaluated acoustic fusion does not improve the reported balanced accuracy over metadata alone, supporting the use of simple-rule baselines and patient-level reporting when interpreting this diagnosis-label task.

---


### 330. [Witnessing AI Execution: Location Assurance for Datacentre Workloads](https://arxiv.org/abs/2612.33292)

**<font color=#1a73e8>作者：</font>** Eduardo Brito, Noa Zilberman  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As AI systems become more capable, oversight of the physical infrastructure on which they depend offers an important means of managing the risks they pose. Verifying where advanced accelerators are deployed can help detect diversion and support compliance with restrictions on access to computing capacity. However, an operator could retain approved hardware at an inspected facility while performing the computation elsewhere. Oversight of AI model deployment therefore also requires evidence of which processors performed a particular computation and where they remained throughout execution.
We present a protocol that binds attested execution records to independently verifiable physical observations. We derive conditions under which discrete measurements establish continuous processor residence within an approved region and investigate their practical implications through a preliminary experimental evaluation. By establishing evidence requirements in advance, this approach could enable operators to continuously demonstrate compliance with agreed location restrictions and allow independent assessors to verify those claims during or after execution. More broadly, interoperable and cryptographically verifiable location credentials could support verifiable histories of physical assets and computational activities, providing a foundation for digital trust across operators and jurisdictions.

---


### 331. [Beyond Single-Agent Tricks: Harnessing Multi-Agent Synergy for Self-Supervised Collaborative 3D Object Detection](https://arxiv.org/abs/2612.33297)

**<font color=#1a73e8>作者：</font>** Junhao Xu, Yanan Zhang, Zhi Cai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-agent collaborative perception significantly enhances autonomous driving safety, yet its deployment is hindered by the exorbitant cost of annotating synchronized multi-agent 3D data in the real world. Existing label-efficient approaches typically directly adapt single-agent techniques, failing to fully exploit the inherent synergy across agents. To bridge this gap, we propose BSAT, a novel self-supervised collaborative 3D detection framework that sufficiently activates the synergistic potential of multi-agents using only unlabeled data. Our core insight is to combine multiple collaboration paradigms for Progressive Pseudo-Label Generation (PPLG) and Robust Model Training (RMT). Specifically, in the PPLG stage, we first utilize late collaboration to maximize pseudo-label recall by merging multi-agent predictions, followed by an early collaboration module that refines localization and suppresses false positives under high information density. For RMT, a teacher-student paradigm is introduced to train an intermediate collaboration model, incorporating Agent-level and Point-level Dropout to enforce robust representation learning in redundant feature spaces. Extensive experiments on simulation (OPV2V, V2XSim) and real-world (V2V4Real) datasets demonstrate that BSAT significantly outperforms existing self-supervised methods, while even rivaling sparse-supervised and fully-supervised methods on some key metrics. The code will be released at this https URL.

---


### 332. [Spatiotemporal Responses Guide Diffusion Transformer Editing](https://arxiv.org/abs/2612.33299)

**<font color=#1a73e8>作者：</font>** Muyang Zhang, Yifan Zhang, Fanfan Ji 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion transformers index their hidden tokens by space and video time, and correspondence methods can locate a subject inside them. Locating a subject, however, does not tell an editor how strongly, in which direction, or with what spatial spread a hidden write will change the generated video. This gap is measurable: a direct-head observer predicts the direction of a write with cosine 0.993 yet misses its magnitude with relative error 0.81, pooled observations cancel signed regional effects, and responses cached at one denoising state fail at another. We introduce ST-Lens, which measures the signed, coordinate-resolved downstream response of candidate writes through the frozen network, and response-coupled residual editing (RCRE), which fits a requested change under a hidden-state budget and verifies each finite write before sampling continues. On 768 held-out image-DiT writes, ST-Lens reduces response-prediction error by 37.15% relative to frozen-path observation. Through complete Wan rollouts, measured responses reduce motion-target error from 0.264 to 0.024 px/s. On the full DAVIS editing benchmark, ST-Lens reaches 81.12% joint position-motion accuracy and leads all six reported metrics. A seven-scene extension reaches 93.36% joint accuracy and 0.7513 foreground SSIM. Ablations show that coordinate preservation, current-state measurement, feature-derived supports, and the measured hidden writes each contribute to these gains.

---


### 333. [A Checkpoint Study, Beyond the Reward: How RLVR Drives Extreme Ratings and Longer Reasoning in Olmo 3](https://arxiv.org/abs/2612.33300)

**<font color=#1a73e8>作者：</font>** Shagun Chadha  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards (RLVR) improves accuracy on checkable tasks like maths and code, yet its side effects on open-ended prompts remain unclear. Because safety and personality evaluations often use 1 to 5 rating scales, we test whether a single RL stage (combining verifiable rewards with an LM-judge reward) changes how Olmo 3 7B Think answers such prompts relative to its DPO parent. On 48 self-report items, RLVR picks the scale endpoints (1 or 5) nearly twice as often as DPO (40% vs. 22%, +0.18 [+0.13, +0.23]), while average scores barely move (-0.14). This shift replicates on IPIP-NEO-120, appears on third-person rating items (+0.16), and grows late in RL training, showing a change in rating response style rather than self-concept. RLVR also reasons 600 to 800 tokens longer on questions with no fixed answer; prefix swaps show the continuing model, not the text, sets this length. Extremity builds up during reasoning, yet ablating a backtracking direction cuts two-thirds of the reasoning without removing the shift. At full budget, RLVR gains strongly on instruction following (+11 and +16 points) but little on maths. Olmo 3 7B Instruct gains far more capability with neither side effect.

---


### 334. [GateMark: Protection-Aware Hierarchical Verification for Open-World Face-Swap Detection](https://arxiv.org/abs/2612.33307)

**<font color=#1a73e8>作者：</font>** Ziyuan He, Zhiqing Guo, Qiang Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In open-world settings, face images may have unknown protection status and may have been manipulated by unseen face-swapping models. These conditions cause two main problems for existing watermark-based forensic methods: they may misinterpret a missing watermark in unprotected images as malicious removal (yielding false positives), or they may misinterpret an intact watermark in swapped face images as a sign of authenticity (yielding false negatives). In this paper, we propose GateMark, a protection-aware hierarchical framework that checks for valid protection evidence before assessing manipulation. GateMark embeds two interrelated watermarks, which carry provenance information and authentication information bound to the facial identity, respectively. Using only the input image, the framework first verifies whether it is protected and labels images that fail this check as "unverifiable" rather than forged. For images that pass protection verification, GateMark combines message consistency checks between the two watermarks with their cross-region spatial complementarity to determine whether the watermark evidence is damaged and provide interpretable spatial evidence. In addition, GateMark checks identity consistency after the input image passes the watermark integrity check. Even if the watermark in a face-swapped image remains intact, GateMark can detect the forgery from a mismatch between the two identities. Experiments demonstrate that GateMark reliably identifies images that it has watermarked. In tests with 11 unseen face-swapping methods, GateMark achieves an overall detection AUC above 99.3% on both CelebA-HQ and FFHQ.

---


### 335. [Uniformly Optimal Nonparametric Adjustment: A Complete Graphical Characterization](https://arxiv.org/abs/2612.33308)

**<font color=#1a73e8>作者：</font>** Jungsoo Kim, Yeo Dong Youn, Sunghyun Yoo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In causal inference with observational data, covariate adjustment is a standard method for estimating how interventions affect outcomes. Different valid adjustment sets of covariates identify the same effect but can yield different asymptotic variances. A valid set is uniformly optimal if it minimizes asymptotic variance among valid sets for every intervention and at every distribution compatible with the causal graph. In fully observed graphs that admit adjustment, the classical O-set is known to be uniformly optimal for least squares in linear causal models and for nonparametric adjustment. Once hidden variables enter the graph, a uniformly optimal set may no longer exist. We show that two graphical conditions developed for an information criterion completely characterize when one exists for joint interventions on multiple finite-valued treatments, with the same uniformly optimal sets under both criteria. When one exists, the adjustment set built from collider paths is the smallest, and the others add to it only variables separated from the treatments given that set. Deciding whether a uniformly optimal adjustment set exists is coNP-complete, even with a single treatment. Nevertheless, we give an algorithm that answers this question in time polynomial in the size of the graph and exponential only in the number of hidden variables.

---


### 336. [ROAR: Random-Order Autoregressive Time Series Forecasting from a Visual Perspective](https://arxiv.org/abs/2612.33311)

**<font color=#1a73e8>作者：</font>** Jiong Cao, Tian Huang, Gengyu Lyu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Autoregressive (AR) models have been increasingly applied to time series forecasting, owing to their favorable scalability and ability to accommodate prediction tasks of different horizons. However, most existing AR time series models are constrained by rigid AR modeling paradigms and struggle with error accumulation. More general and flexible AR models and training methods for time series remain underexplored. To bridge this gap, we introduce ROAR, a novel deep AR framework for time series forecasting. For AR modeling, motivated by the additional spatial structure introduced by the visual representation of time series, we reformulate forecasting as a random-order AR generation task on the time series image. For AR training, we devise a dual-branch training pipline, which jointly supervises the entire backbone with signals from both teacher-forcing and free-running. These compact designs not only enable ROAR to learn richer contextual dependencies, but also narrow the training-inference mismatch, thereby alleviating the error accumulation incurred by the exposure bias. Comprehensive experiments conducted on 10 real-world benchmarks demonstrate that ROAR consistently achieves state-of-the-art performance while exhibiting superior robustness and generalization across multiple domains.

---


### 337. [Pre-Bottleneck Speaker Features with Face-Supervised LoRA for Face-Voice Association](https://arxiv.org/abs/2612.33316)

**<font color=#1a73e8>作者：</font>** Syouya Tobita  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The final bottleneck of speaker-verification (SV) encoders is trained only to separate speakers and may discard voice cues that a face can predict. On a 157k-speaker w2v-BERT 2.0 SV encoder, its frozen pre-bottleneck statistics plus a LoRA adapter trained with face supervision lower the English cross-validation EER of our face-voice pair head by 1.06 points on top of the bottleneck embeddings, most on gender-matched trials. In the evaluation of the Face-voice Association across LAnguages and Gender (FLAG) 2027 Challenge, this change alone lowered the mean EER from 18.67% to 17.80%, mainly on unheard Bengali, although we exclude speech flagged as Bengali from all our training.

---


### 338. [CoverSVR: Coverage-Aware Slice-to-Volume Reconstruction for Adaptive Fetal MRI Acquisition](https://arxiv.org/abs/2612.33324)

**<font color=#1a73e8>作者：</font>** Aaron Olender, Dafna Ben Bashat, Leo Joskowicz  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fetal brain magnetic resonance imaging is used to evaluate suspected central nervous system abnormalities when prenatal ultrasound is inconclusive. Clinical protocols acquire rapid two-dimensional slices with high in-plane resolution and greater slice thickness to limit motion artifacts. Slice-to-volume reconstruction (SVR) combines motion-corrected slices into a high-resolution isotropic volume, but unobserved anatomy may require additional acquisition. Existing methods typically run after scanning and do not estimate coverage to guide follow-up acquisition. We present CoverSVR, a feed-forward multi-stack SVR framework for coverage-guided acquisition. CoverSVR estimates motion from partial or complete stacks, splats the acquired slices into a shared three-dimensional reference frame, and estimates the brain extent. Comparing the splatted slices with the estimated brain extent identifies uncovered regions and guides follow-up slice placement. In simulation, calibrated coverage estimates tracked ground truth with a correlation of 0.97. By targeting the predicted gaps, follow-up acquisition exceeded the coverage of a complete 64-slice orthogonal stack using 25% fewer follow-up slices. After a simulated interruption, CoverSVR achieved coverage similar to that of an uninterrupted stack, using 42% fewer additional slices than a full repeat. Compared with the strongest baseline in each setting, it reduced three-stack endpoint error from 3.66 to 2.77 mm and more than halved the error for partial acquisitions containing only 20% of a stack's foreground slices. With optimized motion inference taking 48 ms on a single H100 graphics processing unit, CoverSVR offers a path from fixed acquisition protocols toward coverage-guided slice prescription during scanning.

---


### 339. [Towards Bounded Continuous Concept Erasure in Text-to-Image Diffusion Models](https://arxiv.org/abs/2612.33333)

**<font color=#1a73e8>作者：</font>** Tengyue Wang, Hongji Li, Tingxu Han 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image (T2I) diffusion models excel at generating high-fidelity images, yet they raise significant concerns regarding copyright infringement and unsafe content. Concept erasure mitigates these risks by removing specific semantics from a pretrained model. In real-world deployments, however, erasure requests often arrive sequentially instead of being known in advance. This continuous concept erasure setting requires a model to suppress each new target, retain all previous erasures, and preserve its generation ability on non-target concepts. Existing methods primarily designed for isolated edits struggle with the accumulated drift and historical erasure degradation caused by repeated updates. To address these challenges, we propose Lyapunov-constrained Continuous Concept Erasure (LCCE). LCCE formulates continuous erasure as an online control problem, using a dynamic virtual queue to accumulate preservation-budget violations and adaptively regulate subsequent edits. A historical retention loss further maintains the erased states established for previous targets. To provide the queue with a consistent preservation signal, LCCE identifies a semantic neighborhood for each target and incrementally consolidates these neighborhoods into a cumulative preservation bank. The resulting per-stage objective admits a closed-form solution, enabling efficient sequential editing without iterative fine-tuning. Comprehensive experiments demonstrate that LCCE outperforms state-of-the-art baselines. Even after sequentially erasing 100 artist concepts, LCCE reliably suppresses the target styles while maintaining high generative fidelity on non-target concepts. Our code is available at this https URL.

---


### 340. [SD-JWCom: Efficient JSON Web Commitment for Selective Disclosure with Proof Non-Transferability](https://arxiv.org/abs/2612.33342)

**<font color=#1a73e8>作者：</font>** Lun Chai, Dong Mei, Kaixuan Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The IETF JOSE framework provides the classical security properties, Confidentiality, Authenticity and Non-repudiation for JSON-formatted data. However, it does not guarantee one arising and critical security requirement in practice, i.e., Selective Disclosure. This paper formalizes a cryptographic primitive, JSON Web Commitment (JWC), with the goal of protecting Selective Disclosure and Proof Non-transferability of JSON-formatted data, for extending the JOSE framework. We revisit existing related solutions including SD-JWT and BBS+ signatures, and highlight potential gaps from two aspects: the privacy of the JSON structural metadata, i.e., the nesting structure, attribute semantics, and the actual number of elements at each level) is not fully guaranteed; and the proof non-transferability is not satisfied. Thus, we devise a concrete JWC scheme SD-JWCom that simultaneously achieves the following properties: (1) semantic integrity preservation for disclosed claims; (2) privacy preservation for both the structural metadata and the value of undisclosed fields; and (3) proof non-transferability. Moreover, we have conducted experiments of SD-JWCom and verified its computational efficiency and communication overhead, which demonstrates it is well suited for practical applications such as EUDI and A2A scenarios.

---


### 341. [Beyond Isolated Models: Conflict-Aware Knowledge Reuse for Multimodal Depression Recognition](https://arxiv.org/abs/2612.33346)

**<font color=#1a73e8>作者：</font>** Jiuyi Chen, Mingkui Tan, Hongyang Yu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Depression recognition models are often developed independently across heterogeneous scenarios due to privacy and data-use restrictions, leaving potentially complementary expertise isolated within individual models. We investigate a reciprocal model collaboration setting, where each participant contributes a specialized model and, in return, gains access to collective expertise to enhance its existing capabilities and support additional modalities, without revisiting source data or requiring further source-side training. However, directly merging heterogeneous experts can introduce destructive parameter interference, undermining the mutual benefits of collaboration. To address this challenge, we propose CASA (Conflict-Aware Sharing and Adaptation), a target-oriented framework that balances collective knowledge sharing with individual expertise preservation. CASA regulates the strength and scope of knowledge sharing through factor-specific conflict calibration and selective rank-channel fusion, reuses modality-specific projectors, and adapts the merged model using unlabeled target inputs. Experiments on AVEC 2014, EATD, and D-Vlog show that CASA improves or preserves performance across all 12 native-modality configurations, increasing mean Macro-F1 from 59.75% to 63.19%, while five representative merging baselines degrade average performance. Across 18 modality-expansion configurations, CASA achieves 67.17% mean Macro-F1, approaching that of dedicated supervised models (68.36%) without additional target-side supervision. These results highlight the potential of reciprocal model collaboration to turn isolated expertise into shared capabilities while preserving individual strengths.

---


### 342. [Monitor More, Supervise Less: Cross-Modal Safety Monitoring for Omni-Models](https://arxiv.org/abs/2612.33351)

**<font color=#1a73e8>作者：</font>** Yupeng Chen, Sike Xiang, Jialin Yu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Omni-models can receive harmful requests through different modalities and their combinations. Yet safety monitors that detect such requests from internal representations often generalize poorly beyond the modalities on which they are trained. With $n$ modalities, a request can appear in up to $2^n-1$ nonempty modality configurations, making exhaustive safety supervision and continual updating costly. This raises a central question: Can we achieve effective cross-modal safety monitoring in a data-efficient way? We study this question by formulating three supervision regimes, which compare monitors trained with safety data from one individual modality ($O(1)$), every individual modality ($O(n)$), and every nonempty modality configuration ($O(2^n)$). Instantiating with text, image, and audio modalities, we evaluate all three regimes on two datasets across five omni-models. The performance differences between successive regimes define the modality gap and the combination gap. Empirically, the modality gap is generally larger, while much of the combination gap can be recovered with a simple strategy that retains $O(n)$ safety supervision. To reduce the modality gap, we learn a modality-shared, safety-informed subspace while keeping $O(1)$ safety supervision. Our method improves mean AUC by $3.2$ and $3.9$ points on the two datasets, closing 57.1% and 68.4% of the modality gap, respectively. Initialized only once, the learned subspace can be reused across new safety datasets, with strong performance in cross-dataset generalization and continual monitor updating.

---


### 343. [AG-SDM: Aquascape generation based on stable diffusion model with low-rank adaptation](https://arxiv.org/abs/2612.33374)

**<font color=#1a73e8>作者：</font>** Muyang Zhang, Jinming Yang, Yuewei Xian 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> As an amalgamation of landscape design and ichthyology, aquascape endeavors to create visually captivating aquatic environments imbued with artistic allure. Traditional methodologies in aquascape, governed by rigid principles such as composition and color coordination, may inadvertently curtail the aesthetic potential of the landscapes. In this paper, we propose Aquascape Generation based on Stable Diffusion Models (AG-SDM), prioritizing aesthetic principles and color coordination to offer guiding principles for real artists in Aquascape creation. We meticulously curated and annotated three aquascape datasets with varying aspect ratios to accommodate diverse landscape design requirements regarding dimensions and proportions. Leveraging the Fréchet Inception Distance (FID) metric, we trained AGFID for quality assessment. Extensive experiments validate that our AG-SDM excels in generating hyper-realistic underwater landscape images, closely resembling real flora, and achieves state-of-the-art performance in aquascape image generation.

---


### 344. [On the Impact of Quantum-Safe Authentication for Safety-Critical V2X Communications](https://arxiv.org/abs/2612.33376)

**<font color=#1a73e8>作者：</font>** Muzamil Raheman Shaik, Muhammad Baqer Mollah, Yunpeng Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As connected and autonomous vehicles increasingly rely on 5G New Radio Vehicle-to-Everything (5G NR-V2X) direct sidelink communications for safety applications, transitioning to Post-Quantum Cryptography (PQC) is important to protect vehicular networks against potential future threats posed by quantum computers. However, PQC-based quantum-safe digital signatures introduce additional message payload overhead that may adversely affect communication reliability and timeliness, particularly in high-density vehicular scenarios. To this end, in this paper, we evaluate the impact of quantum-safe digital signature overhead on Basic Safety Messages (BSMs) dissemination in a highway scenario with varying vehicle densities. Specifically, we evaluate classical ECDSA P-256 with two lattice-based schemes, namely FN-DSA-512 (Falcon-512), selected by NIST for standardization, and ML-DSA-44 (CRYSTALS-Dilithium2), standardized under NIST FIPS 204. And, for this evaluation, we focus on three key performance metrics, including Packet Reception Ratio (PRR), Packet Inter-Reception (PIR) time, and Radio Link Control (RLC) latency, to present how different signature payload sizes affect message delivery reliability and timeliness under varying traffic densities. Finally, the results provide a comparative assessment of classical and post-quantum signature schemes that highlights the trade-offs between quantum-safe authentication and communication performance to offer practical insights into the integration and selection of PQC digital signatures for future connected and autonomous vehicles.

---


### 345. [Does Code-Mixed Training Data Help? A Size-Matched Study of Hausa Sentiment Classification](https://arxiv.org/abs/2612.33377)

**<font color=#1a73e8>作者：</font>** Amina Abubakar Imam, Abdulhamid Abubakar, Abubakar Auwal Khalid 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hausa social-media text often mixes Hausa with English, yet it is unclear whether sentiment classifiers benefit from code-mixed training data once the amount of data is held constant. We study this question on AfriSenti-Hausa with three XLM-R-family encoders. We first show that a common dictionary-based code-mix heuristic is invalid on this data: it labels 76% of training tweets as code-mixed, mostly because of the \texttt{@user} placeholder and Hausa words that are spelled like English words, and it agrees with two independent token-level language-identification methods at chance level ($\kappa{=}0.59$). With a validated labeler (about 8% code-mixed; 0.95 precision against human annotation) and train/dev preprocessing matched to the official test set, we compare monolingual, code-mixed and combined training sets of equal size and class balance. Composition has little overall effect at matched volume ($|\Delta|\le1.3$ F1 with our labeler, up to 1.7 with an independent one). For XLM-R-base, the encoder without African-language adaptation, code-mixed training raises F1 on code-mixed test tweets by 10.6 points at 756 training tweets. This gain survives Holm correction, replicates with an independent GlotLID-based labeler (+8.1) and against a strictly monolingual pool (+11.0), and is not explained by class balance, tweet length, English-dominant tweets or near-duplicates of training tweets. For the African- and Hausa-adapted encoders the gain is about 3 to 5 points and not robust. At full training size a smaller gain remains for XLM-R-base (+4.1, borderline) and none for the adapted models. Volume dominates composition: using the full training set adds 8 to 15 F1 points.

---


### 346. [ActView: Policy-Controlled Evidence Exposure for Knowledge Graph Agents](https://arxiv.org/abs/2612.33402)

**<font color=#1a73e8>作者：</font>** Yifeng Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Knowledge-graph agents often retrieve more relations or entities than can fit in the model prompt. Most systems expose only a fixed subset of the retrieved information and discard the rest. This can hide evidence needed for the next reasoning step and can produce incorrect computations when a displayed preview is treated as the complete result. We call this mismatch between what the model sees and what the backend stores the observation-execution gap. ActView addresses this gap by separating evidence exploration from graph execution. The model progressively explores a structured view of the available relations, while the backend always applies selected operations to complete intermediate results. We also transform benchmark programs into training interactions that include the required exploration steps and verify that these interactions can be executed correctly on the knowledge graph. Across fixed 1,000-question evaluations, ActView achieves exact-match scores of 87.5 on CWQ, 92.2 on WebQSP, 91.3 on GrailQA, and 90.0 on KQA Pro. Compared with matched fixed-view baselines, ActView improves by 13.1 points on CWQ and 17.5 points on KQA Pro. Across all four benchmarks, it converts 99.8% of source programs into valid training interactions. Its advantage grows as backend results become larger, while total token usage decreases.

---


### 347. [Interpretable Function Approximation with Gaussian Processes in Value-Based Model-Free Reinforcement Learning](https://arxiv.org/abs/2612.33438)

**<font color=#1a73e8>作者：</font>** Matthijs van der Lende, Matthia Sabatelli, Juan Cardenas-Cartagena  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Estimating value functions in Reinforcement Learning (RL) for continuous spaces is challenging. While traditional function approximators, such as linear models, offer interpretability, they are limited in their representation capabilities. In contrast, Deep Neural Networks (DNN) can model more complex functions but are less interpretable. Gaussian Process (GP) models bridge this gap by offering interpretable uncertainty estimates while modelling complex nonlinear functions. This work introduces a Bayesian nonparametric framework using GPs, including Sparse Variational (SVGP) and Deep GPs (DGP), for off-policy and on-policy learning. Results on popular classic control environments show that SVGPs/DGPs outperform linear models but converge slower than their DNN counterparts. Nevertheless, they do provide valuable insights when it comes to uncertainty estimation and interpretability for RL.

---


### 348. [A Formative Evaluation of Techniques for Transparency and Trust in Computational Agents in Air Traffic Control](https://arxiv.org/abs/2612.33443)

**<font color=#1a73e8>作者：</font>** Rob Procter, Mark Rouncefield, George De Ath 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> While transparency is now widely acknowledged as being essential if users are to be able the assess the trustworthiness of AI systems, less is known about how transparency affords trust and how this transparency-trust relationship is influenced by context. In this article, we report in detail findings from a formative, qualitative evaluation of human-centred transparency techniques applied to computational agents that are being developed to team with Air Traffic Control Officers (ATCOs) in live operations. ATCOs observed two different types of agent in simulated air traffic control (ATC) exercises. Analysis of their comments revealed the ATCOs found the transparency techniques were valuable in as much as they provided resources to make agent conduct observable and intelligible in ways that aligned with their own ways of working. The findings demonstrate that a member-centred rather than a model-centred approach to transparency was sufficient for ATCOs to engage in the process of calibrating agent trustworthiness against what ATCOs would judge to be timely and professionally adequate. They also reveal that important factors for the design of member-centred transparency techniques in a live ATC context include the effort required to make sense of them. We conclude by considering whether these findings generalise to other contexts in which ATCOs would encounter agents, such as when being trained to team with them.

---


### 349. [GeneralMark: Residual-Guided Temporal Representation Learning for Generalized Audio Watermark Attribution](https://arxiv.org/abs/2612.33448)

**<font color=#1a73e8>作者：</font>** Zi Qian Yong, Hwa Hui Tew, Shu-Min Leong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Audio watermarking has emerged as an important approach for content provenance, yet existing audio watermarking methods typically rely on method-specific detectors and therefore assume that the watermarking algorithm is known in advance. Identifying the watermarking method itself when this information is unavailable remains largely unexplored. In this work, we propose GeneralMark, a generalized framework for audio watermark recognition and attribution. GeneralMark jointly exploits waveform representations and watermark-sensitive spectral residuals, together with residual-guided layer selection and gated fusion, to capture discriminative watermark characteristics. Experiments demonstrate strong cross-dataset generalization, achieving 98.41\% accuracy on the unseen LJSpeech dataset, with the full model outperforming all ablated configurations. Furthermore, we extend GeneralMark with continual learning to accommodate newly introduced watermarking methods and evaluate knowledge retention. These results demonstrate the effectiveness and extensibility of GeneralMark for generalized audio watermark attribution.

---


### 350. [A Contextual Updating Explanation for Entanglement and Bose-Einstein Statistics in Language](https://arxiv.org/abs/2612.33463)

**<font color=#1a73e8>作者：</font>** Sandro Sozzo  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Entanglement and Bose-Einstein statistics, traditionally regarded as peculiar features of micro-physical systems, have also been identified in conceptual and linguistic domains. In this article, we bring together empirical and theoretical results on these two phenomena and propose a unified explanation of their emergence in language based on the mechanism of contextual updating. We first review empirical studies of conceptual combinations using Italian linguistic corpora, where violations of Bell-type inequalities reveal non-classical correlations between the component concepts. We then present a quantum-theoretic framework in Hilbert space that accounts for these correlations through entangled states and measurements. Next, we study the distribution of word frequencies in a selected Italian literary text, comparing the Bose-Einstein and Maxwell-Boltzmann models and the effect of word randomization on the observed pattern. We subsequently present a quantum model of these distributions in terms of a bosonic Fock space. Finally, we argue that both entanglement and Bose-Einstein behaviour can be understood as manifestations of a common process of contextual updating, through which the meanings of conceptual entities are continuously specified and transformed by their interactions within a larger semantic whole. This perspective suggests that quantum structures in language may reflect fundamental properties of the dynamics of meaning.

---


> [!TIP]
> 当前位于：**301-350**（第 7/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
