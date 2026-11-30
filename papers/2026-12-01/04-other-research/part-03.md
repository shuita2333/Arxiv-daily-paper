# 📦 其他研究 | 2026年12月01日

> 本类共 **485** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

---

### 101. [A New Generalised Three-Dimensional Failure Criterion for In-Situ Stress Conditions](https://arxiv.org/abs/2611.35576)

**<font color=#1a73e8>作者：</font>** Riu Riu Baglary, Jwngsar Brahma  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Three dimensional failure criteria are important for predicting rock failure under in-situ stresses, particularly in wellbore stability and sand-production applications. This study proposes a generalized threedimensional failure criterion that expresses the major principal stress at failure as a linear function of the intermediate and minor principal stresses. Unlike formulations that incorporate the intermediate principal stress through a weighted mean stress or mean average while assigning equal weights to the major and minor stresses, the proposed criterion introduces its contribution into the effective normal stress through unequal weighting coefficients. Derived from the Mohr Coulomb criterion, the formulation reduces to the conventional Mohr Coulomb criterion when the intermediate stress weighting parameter is zero. Triaxial compression data for eleven rock types are used to calibrate and evaluate the model. The calibrated weighting parameter K ranges from 0.03 to 0.38, indicating variations in the contribution of the intermediate principal stress. The criterion is assessed in Haigh Westergaard coordinates and compared with the New Extended Mohr Coulomb, Mogi Coulomb, and Drucker Prager criteria using the root mean square error (RMSE)and coefficient of determination (DC). The proposed criterion produces RMSE values of 5.13 to 36.62 MPa and DC values of 0.88 to this http URL yields lower RMSE values than the New Extended Mohr Coulomb and Drucker Prager criteria for all eleven rock types, while showing comparable or improved performance relative to the Mogi Coulomb criterion, depending on the rock type. For the illustrative parametersexamined, its deviatoric plane failure envelope is smaller, indicating a more conservative strength prediction. The proposed criterion provides a framework for representing three dimensional rock failure and hasapplication in wellborestability assessment.

---


### 102. [Large Learning Rates Impair Length Generalization](https://arxiv.org/abs/2611.35584)

**<font color=#1a73e8>作者：</font>** Anil Kamber, Rahul Parhi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Length generalization is the ability of sequence models to effectively process sequences longer than those seen during training. While the quadratic cost of attention prohibits transformers from processing arbitrarily long sequences, their most promising subquadratic alternatives, such as linear recurrent models, often fail beyond the training horizon. Despite its significance, our general understanding of length generalization remains limited. In this paper, we investigate how the learning rate determines which global minimum gradient descent converges to when these minima differ in their ability to generalize to arbitrarily long sequences. To this end, we study a single-layer linear recurrent neural network whose hidden dimension is large enough to realize any sequence of Markov parameters over a fixed training horizon. Our experiments show that sufficiently large learning rates induce edge-of-stability dynamics, and the resulting global minima exhibit worse length generalization than those reached at smaller learning rates, for which the dynamics remain outside this regime. Among runs that enter the edge-of-stability regime, larger learning rates further degrade length generalization, in contrast to the common view that large learning rates improve generalization. We observe that, among these runs, larger learning rates favor global minima whose recurrent weight matrices have a larger spectral radius restricted to the controllable and observable modes. To understand this phenomenon, we derive a closed-form expression for the maximum Hessian eigenvalue of the training loss at any global minimum.

---


### 103. [AtoMix: Fostering Structured Visual Ideation for Remote Groups through Atomic Composition and Cross-Pollination](https://arxiv.org/abs/2611.35588)

**<font color=#1a73e8>作者：</font>** Heeji Jolie Kim, Anam Ahmad Khan, SeungHui Huh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> 6-3-5 brainwriting is a structured, silent ideation method where 6 participants each generate 3 ideas in 5 minutes across 6 rounds, yielding up to 108 ideas and enabling equal participation, rapid ideation and cumulative development. Many ideas are fundamentally visual, making generative image models especially useful for accelerating visual exploration and making abstract ideas quickly tangible, but existing tools cannot fully support visual composition, where ideas are built from atomic elements and iteratively remixed. A formative study (N=18) showed that even with GenAI embedded in a 6-3-5 structure, participants invested effort in crafting monolithic prompts yet struggled to obtain intended results, build on others' ideas, or work modularly, leading to redundancy and limited divergence. To address these issues, we present AtoMix, a collaborative visual interface for remote 6-3-5 brainwriting that supports granularity and cross-pollination through atomic prompting, canvas composition, and reuse of image fragments. In a comparative study (N=24), AtoMix afforded more fine-grained interaction than the baseline and better supported collaborative visual ideation.

---


### 104. [GeoScope: What to Mask and What to Merge in Remote Sensing Reasoning Segmentation](https://arxiv.org/abs/2611.35590)

**<font color=#1a73e8>作者：</font>** Yichang Luo, Shixiong Liu, Kan Wei 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote sensing reasoning segmentation requires models to infer requested regions, delineate their spatial extent, and organize masks into specified output groups. Visually similar instances often induce duplicate localization, and accurate foreground coverage can still accompany incorrect grouping. Existing benchmarks evaluate queries in isolation, offering limited insight into whether predictions track changes in target selection and grouping on the same scene. Thus, we construct GeoScope-Bench with 851 same-image instruction pairs annotated with reference masks and output groups across five controlled transitions: identity, extent, membership, partition, and paraphrasing. We further propose GeoScope to explicitly decouple atomic target localization from topological group assembly via a structured plan. To prevent similarly described targets from collapsing onto one instance, Joint Mask-Token Readout concatenates target segments in a single causal sequence, conditioning later mask-token states on earlier target context for implicit feature-space de-duplication. Experiments show that GeoScope substantially leads on GeoScope-Bench and achieves the highest mean scores on EarthReason and three zero-shot referring benchmarks. The benchmark and code will be publicly released at this https URL.

---


### 105. [Don't Handcraft, Learn: Generalizable Monitor Functions for Adaptive Mesh Movement via Variational Information Bottleneck](https://arxiv.org/abs/2611.35607)

**<font color=#1a73e8>作者：</font>** Zhixiang Wang, Can Yang, Yunru Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many natural phenomena are governed by partial differential equations (PDEs). Learning-based mesh movement aims to use machine learning to redistribute mesh nodes within the spatial domain, concentrating resolution in critical regions to improve PDE solution accuracy. Despite their efficiency, they rely on handcrafted monitor functions to specify where the mesh should be refined or coarsened. Consequently, the mesh mover can only follow a fixed pattern or bias, failing to adapt to the characteristics of the specific PDE. In this work, we introduce PhyIB-Mesh, an information-bottleneck-based framework that learns node-wise importance scores to serve as monitor function values for adaptive mesh movement. Specifically, a graph encoder jointly encodes physical-field information and mesh geometry, producing discriminative node representations that couple the field with the mesh. An information-bottleneck module assigns node-wise importance scores, assigning larger values to nodes whose representations are most relevant for mesh adaptation. These importance values serve directly as monitor function values and can be seamlessly integrated into mesh movement methods that rely on monitor functions. Experiments across seven two- and three-dimensional benchmarks show competitive numerical accuracy and generalization.

---


### 106. [IndoorMem: Floorplan as Spatial Scaffold for Consistent Indoor Video Worlds](https://arxiv.org/abs/2611.35610)

**<font color=#1a73e8>作者：</font>** Jia Li, Yihang Chen, Han Yan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating immersive indoor worlds from a single image has become feasible with recent video generation models. However, maintaining scene consistency during long-horizon exploration remains challenging, especially when revisiting previously observed rooms from different viewpoints. Existing memory mechanisms either rely on potentially inaccurate 3D reconstruction or lack explicit awareness of indoor layouts and occlusions, limiting reliable spatial memory retrieval. Moreover, these methods provide limited structural guidance for unseen regions, potentially leading to structural collapse and inaccurate camera navigation. In this paper, we present IndoorMem, a unified framework that uses a coarse floorplan as a spatial scaffold for consistent indoor video generation. Our key insight is that this floorplan can serve as both a spatial index for recalling the past and a structural blueprint for guiding the future. Building upon this scaffold, we introduce Tile-indexed Memory for efficient, room-level occlusion-aware history retrieval, and Layout-aware Guidance to provide coarse geometric and semantic cues for camera control and architectural consistency. Furthermore, we propose Spatially Masked Memory Attention to suppress interference from spatially irrelevant historical content during generation. Extensive experiments demonstrate that IndoorMem achieves superior multi-view consistency and camera control accuracy while maintaining high video generation quality, enabling consistent long-horizon indoor exploration without dense 3D reconstruction. Project page: this https URL

---


### 107. [Calibration Beats Robust Training for Worst-Group Coverage](https://arxiv.org/abs/2611.35620)

**<font color=#1a73e8>作者：</font>** One Octadion, Novanto Yudistira, Yuta Nakashima  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Group-robust training is evaluated almost entirely by worst-group accuracy, and it is natural to assume that a model made accurate on its worst group will also give that group reliable prediction sets: sets that contain the true label at the stated rate. Across two spurious-correlation benchmarks and four backbones, we find instead that worst-group coverage depends far more on how the scores are turned into sets than on how the model was trained. With one threshold shared by all groups, an ordinary model covers 89% of all test images but only 51% of its worst group, and per-group thresholds close most of that gap under every training method we tried, without changing the model or its scores. Fine-tuning the representation end-to-end does not change this. Training tends to reduce the worst group's set size, but only once calibration is group-conditional. If the worst group has to be reliable, the calibration rule is the place to start.

---


### 108. [Do Visualization Literacy Assessment Tests Account for High-Level Visualization Comprehension?](https://arxiv.org/abs/2611.35624)

**<font color=#1a73e8>作者：</font>** Tapendra Pandey, Aaryani Chowdary Ambati, Arran Zeyu Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Visualization literacy assessment tests such as VLAT and Mini-VLAT measure people's ability to perform isolated, low-level visual analytics tasks, such as estimating statistical quantities. However, it remains unclear whether these assessments also account for the overall understanding viewers intuitively gain about the data without explicit cuing or guidance, often referred to as high-level comprehension. In this work, we examine whether Mini-VLAT scores predict high-level comprehension, characterized as alignment between viewers' uncued interpretations and designer intent. We conducted a study with 80 participants, in which each participant completed the Mini-VLAT test and interpreted 16 charts selected from a set of 40 real-world visualizations. Our qualitative and quantitative analyses show no significant relationship between participants' Mini-VLAT scores and high-level comprehension. Our findings suggest that while visualization literacy tests like Mini-VLAT capture viewers' ability to perform directed, low-level tasks, they do not assess high-level comprehension in natural, uncued settings. Future work should develop VLAT that accounts for high-level comprehension beyond estimating prespecified statistical quantities.

---


### 109. [Which Comparisons Can a Clinical Offline RL Benchmark Support? Interval Reporting for Unsupported Actions](https://arxiv.org/abs/2611.35627)

**<font color=#1a73e8>作者：</font>** Md. Ashraful Kabir Alif, Ashfiqun Mustari, Sadia Afrin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Offline reinforcement learning benchmarks built from clinical records cannot estimate what happens after treatments that were rarely given, so they must invent those dynamics. ICU-Sepsis, a widely used example, averages the transitions of well-logged actions (the mean rule); its package also offers sending the patient to death (the terminate rule). The choice changes conclusions: a uniformly random policy is worth 0.78 under the mean rule and 0.01 under termination. We show that the two rules bracket the truth. Termination gives a lower bound on a policy's value under every way of completing the missing dynamics, and the mean rule gives an upper bound when rarely logged actions carry no hidden benefit. One policy is then certified to beat another when its lower bound exceeds the other's upper bound, and a one-parameter sensitivity analysis says how much hidden benefit would overturn the claim. On a sepsis simulator with exactly known dynamics and exact logged rows, none of the 152,237 certified comparisons was wrong; with estimated rows, most remaining mistakes come from estimating the logged rows. On ICU-Sepsis, only 6.6% of comparisons that involve rarely logged actions are certified without the no-hidden-benefit assumption. Benchmarks of this kind should report an interval for each policy.

---


### 110. [Deconfounded Bellman Planning for Budgeted Active Feature Acquisition](https://arxiv.org/abs/2611.35636)

**<font color=#1a73e8>作者：</font>** Yifan Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Active feature acquisition (AFA) selects feature groups sequentially or selectively per instance under resource budgets. Existing selectors often face a trade-off between myopic greedy rules that stall on multi-step interactions and rollout-based lookahead methods that are too slow for real-time triage. In addition, retrospective missing-not-at-random (MNAR) logs can reward the act of ordering rather than the measurement itself, while end-to-end neural selectors rarely transfer directly to frozen gradient-boosted trees (GBDTs) or shifted hospitals without target labels. We present LIBRA (Lagrangian Influence Bellman Resource Acquisition), an amortized Bellman planning framework for budgeted AFA. LIBRA avoids propensity-ratio division under MNAR by projecting updates orthogonally via a generalized Bregman Pythagoras identity onto a within-available counterfactual centroid p_g(x_O). It computes step utilities in closed form using a quadrature-free Hajek-Bregman potential and trains an EMA Double-Q policy with parameter-free trapezoidal weights targeting finite-horizon acquisition AUC, paired with Lagrangian cohort allocation. Across 70 blind runs on seven public datasets, LIBRA ranks first in sequential AUC (0.7670; Holm P <= 0.0023) and 50%-quota allocation (0.6597; Holm P <= 2.91 x 10^-18) at 32.5 ms per 1,000 samples (6.0x-364.3x faster than lookahead baselines). Under controlled MNAR interventions, it keeps decoy capture at 0.00% (vs. 9.1-58.7% for baselines) and avoids observational-to-interventional sign reversal. Across 75,482 ICU stays from 77 hospitals, LIBRA cuts diagnostic blood volume by 57.4-88.9% at matched or higher discrimination, routes directly into frozen LightGBM and XGBoost models, keeps 90%-sensitivity safety in 34.3-43.2% zero-draw windows, and transfers zero-shot across hospitals via unlabeled recalibration.

---


### 111. [Tone Generation in an Unsupported Language: Evaluating English-to-Limbum Translation with NLLB-200](https://arxiv.org/abs/2611.35646)

**<font color=#1a73e8>作者：</font>** Samuel Babalola, Oche David Ankeli, Samiratu Ntohsi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Many African languages write tone with diacritics, so a single wrong mark can change a word's meaning while the sentence still reads fluently. We ask whether a pretrained translation model can learn to write tone in a language it never saw during pretraining, by fine-tuning NLLB-200 on about 7,000 English-Limbum sentence pairs (Limbum is a Grassfields Bantu language of Cameroon). We first find that most of the corpus is stored in a legacy font encoding that disguises vowel letters and tone marks as French accented characters; we convert and verify it. In the converted text, 41% of words carry a tone mark and 35% of running words are contested: the same word appears with different tone marks depending on context. When the model translates a word correctly, it marks tone correctly 98.5% of the time for words with a fixed tone pattern, but only 88.1% of the time for contested words. Overall translation quality is modest (chrF++ 44.3), so tone can be scored on only about half of the reference words, those the model translates correctly. Removing every tone mark changes chrF++ by just 1.9 points, so standard metrics barely register these errors. Neither encoding tone marks as separate tokens nor restoring tone after toneless translation improves on direct fine-tuning, and restoration is significantly worse for tone. A native speaker confirmed that most real tone errors change the meaning, but only about one in five automatic tone mismatches is a genuine error. The legacy encoding barely affects the model but would have invalidated every tone analysis. We release the converted corpus, code and model outputs.

---


### 112. [Learning Text Targets for Generative Multimodal Dataset Distillation](https://arxiv.org/abs/2611.35659)

**<font color=#1a73e8>作者：</font>** Chongle Ren, Guang Li, Wenbo Huang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal dataset distillation (MDD) aims to reduce the cost of vision-language training by synthesizing a small set of image-text pairs. Generative MDD methods synthesize the images with pretrained generative models and generalize better to unseen architectures than trajectory-matching methods, but they pair each image with a heuristic text embedding. Since the text encoder is frozen, this embedding is the target with which the student learns to align the image, and an embedding that describes the image well is not necessarily a good training target. We propose Text Embedding Distillation (TED), a post-distillation module that learns the text targets of the generated images. To make each text embedding a good training target, TED optimizes it by back-propagating through the entire training of a surrogate student and minimizing the student's loss on real data. Since the surrogate differs from the students used in evaluation, we further introduce an anchor loss that keeps each embedding close to its original, so that the learned targets transfer to unseen architectures. Extensive experiments on the Flickr30K and MS-COCO datasets demonstrate that TED consistently improves PDS and EDGE, achieving gains of up to 4.9 points in mean recall.

---


### 113. [Two-Axis Event Dataset Distillation with Maturity-Decoupled Supervision](https://arxiv.org/abs/2611.35662)

**<font color=#1a73e8>作者：</font>** Mingzhuo Li, Guang Li, Linfeng Ye 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event cameras record asynchronous brightness changes as streams of events, enabling efficient visual recognition at high temporal resolution. However, event streams often contain large numbers of redundant events, increasing unnecessary storage and computational costs. Dataset distillation (DD) addresses this redundancy by synthesizing a compact dataset that retains the downstream utility of the original dataset. DD has been widely studied on image, text, and point cloud datasets, but relatively little work has explored event datasets. In this paper, we propose MaDeS, an event DD framework that distills raw event data by reducing both the number of samples per class and the number of events per sample. MaDeS decouples model maturity across two objectives. It uses randomly initialized encoders to match the feature distributions of real and synthetic events, and classifiers at different levels of maturity to strengthen class discrimination in the distilled samples. These complementary signals help retain training utility under aggressive compression along both axes. Extensive experiments on various datasets and distillation budgets demonstrate that MaDeS generally outperforms representative selection and distillation baselines and that the distilled data transfer well to unseen architectures.

---


### 114. [DeltaStyle: Residual Reuse for Efficient Streaming Video Stylization](https://arxiv.org/abs/2611.35664)

**<font color=#1a73e8>作者：</font>** Naoto Nishida  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Per-frame diffusion stylization is the quality reference for video stylization, but at about 222 ms per frame it is too slow for streaming use. A cheaper alternative reuses a keyframe's stylization residual -- the teacher output minus the source frame -- warping it to the following frames with optical flow and skipping the teacher between keyframes. We present a pre-registered empirical measurement of residual reuse across frequency band, transport vehicle, and operating point on held-out clip sets. A natural frequency-split hypothesis (chain the smooth low band, anchor the detail-carrying high band) finds no statistically supported gain over anchoring the whole residual; the factorial attributes the gain over chained reuse mainly to anchoring the high band. An energy-matched control attributes about half of that gain on ukiyo-e and most of it on van Gogh to amplitude preservation alone. Anchor sampling keeps about half of the teacher's style gain at an amortized 51 ms/frame, a quarter of the teacher's cost. The anchor-over-chain ordering replicates under a second, content-preserving teacher and on full-length sequences up to 91 frames. A lookahead feather blending each interval's last frames toward the next keyframe cuts the boundary jump by about half; on fresh clips the reduction confirms, at some content fidelity cost and no extra teacher calls.

---


### 115. [Lightweight Restraints for Powerful Agents: AI Control Monitors That Decide in One Forward Pass](https://arxiv.org/abs/2611.35673)

**<font color=#1a73e8>作者：</font>** Jeremias Ferrao, Abhinav Rajeev Kumar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Monitors that review the actions of AI agents add cost and latency to every action they check, and the strongest monitors reason at length before they answer. We present Gleipnir, small open-weight monitors that learn the decision of a frontier teacher directly and score an agent trajectory in a single forward pass, together with a serving stack optimized for this workload. On a suite of six held-out AI control benchmarks, Gleipnir 27B matches the strongest reasoning monitor (0.951 against 0.942 mean pAUROC@20) at 229 times lower cost, and on a GPU rented at a long-term discount it scores 0.055 above the strongest decision model of the same cost. On attacks built to evade monitors and on reward hacking by other agents, Gleipnir, like other low-cost monitors, misses many harmful runs, so it suits a first line of defense rather than a sole safeguard. We release the code, teacher probabilities, weights and serving image under the MIT license at this https URL.

---


### 116. [On Applications of Natural Language Processing and Artificial Intelligence in Intelligent Tutoring Systems](https://arxiv.org/abs/2611.35679)

**<font color=#1a73e8>作者：</font>** Kia Karbasi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Intelligent tutoring systems adapt instruction by estimating what a student understands, selecting what the student should encounter next, and delivering interventions that support learning. Natural language processing and artificial intelligence offer new ways to improve this loop because tutoring systems are built around linguistic and educational artifacts: questions, hints, explanations, standards, knowledge components, and student histories. This dissertation studies where those techniques help, where they fail, and how they should be connected to specific tutoring functions. The dissertation examines five research directions across intervention generation and student modeling. First, it shows that structured multi-agent collaboration can improve the pedagogical quality of automatically generated mathematics questions. Second, it analyzes Deep Knowledge Tracing and argues that the relations learned by the model are better interpreted as prerequisite-like dependencies than as generic exercise associations. Third, it tests whether pretrained semantic representations can improve knowledge tracing by initializing knowledge-component inputs, finding that semantic similarity alone does not reliably improve performance. Fourth, it shows that text embeddings can be more useful when they reorganize the knowledge-component space itself, improving downstream knowledge tracing under the right data conditions. Finally, it introduces ReasonKT as a preliminary framework for reasoning-based knowledge tracing and evaluates a prompt-only instantiation that produces above-chance ranking signal and inspectable reasoning traces. Language is not uniformly beneficial as an added feature; it becomes useful when it helps model student knowledge, interpret educational structure, generate instructional interventions, or connect these components into a more coherent adaptive system.

---


### 117. [Neural strategy of cognitive map representation informs position encoding in visual transformer](https://arxiv.org/abs/2611.35686)

**<font color=#1a73e8>作者：</font>** Tianhao Chu, Sichao He, Yuling Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Background. Band cells and grid cells coexist in the cognitive map of both biological navigation circuits and optimization-based artificial intelligence (AI) models, yet their distinct computational functions and division of labour in spatial cognition remain unclear. Methods. We combine numerical circuit simulations, theoretical analysis and neural network optimization to dissect this division of labour and to carry the resulting spatial metric into transformer position encoding. Results. Band cells perform neuron-efficient path integration, whereas grid cells form an isotropic metric representation of two-dimensional Euclidean space. Projecting two-dimensional velocity onto one-dimensional band attractors avoids the quadratic neuronal cost of tiling a two-dimensional manifold, whereas preserving isotropic Euclidean (L2) rather than axis-aligned Manhattan (L1) distances between locations requires the hexagonal symmetry of grid cells. Viewed from this cognitive-map perspective, standard positional encodings in visual transformers adopt a band-cell-like axial factorization that distorts Euclidean distances. Introducing grid-cell Euclidean metric representation into positional encoding reduces directional anisotropy more than eightfold and consistently improves recognition across five visual tasks. Conclusions. These results distill a general neural encoding principle for spatial cognition that directly advances AI vision models.

---


### 118. [RotGuard: Identity Protection in Personalized Diffusion Models via Rotation-Guided Geometry Disruption](https://arxiv.org/abs/2611.35689)

**<font color=#1a73e8>作者：</font>** Lizhi Xiong, Yang Li, Jun Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Personalized diffusion models enable identity-preserving image generation but raise privacy concerns due to unauthorized identity replication. Existing proactive defenses perturb feature representations or denoising processes, yet their effectiveness and transferability remain limited. We investigate the role of feature geometry in identity preservation and find that disrupting the relative angular relationships among cross-attention Query (Q) features substantially weakens identity preservation, whereas modifying feature magnitudes or global orientations has limited effects. Further analysis shows that existing defenses largely preserve these geometric relationships. Motivated by these findings, we propose \textbf{RotGuard}, a geometry-guided framework for transferable identity protection. RotGuard integrates two complementary rotation-based components: \textbf{Query Structure Disruption (QSD)}, which disrupts Q-feature geometry to interfere with identity feature fusion, and \textbf{Conditional Denoising Shift (CDS)}, which alters identity-guidance geometry to redirect denoising trajectories. An auxiliary \textbf{Identity Feature Space Repulsion (IFSR)} component further weakens identity feature extraction. Jointly optimized on a surrogate model, RotGuard generates protected reference images transferable across personalization architectures. Extensive experiments on U-Net- and DiT-based models demonstrate its effectiveness, cross-architecture transferability, and robustness against post-processing and purification attacks.

---


### 119. [VGR-Searcher: Enhancing Visually Grounded Reasoning for Multimodal Search Agents](https://arxiv.org/abs/2611.35691)

**<font color=#1a73e8>作者：</font>** Zixian Guo, Feng Zhu, Rongzhi Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> With recent advances in training data synthesis, multimodal deep search agents can integrate interleaved textual and visual evidence to guide subsequent searches and answer complex questions. Yet many questions in existing training datasets require little further visual reasoning once the agent identifies the entity depicted in the image. To encourage visual evidence gathering and multimodal reasoning, we introduce a novel data synthesis pipeline for questions that require agents to continuously resolve visual clues across successive searches. Specifically, we compare semantically related images to construct visual clues that distinguish the target image from plausible alternatives. To follow the clue, the agent must conduct close visual inspection and identify further search and reasoning directions. To increase the complexity of the reasoning paths, we further construct questions with complementary reasoning chains so that each chain alone leaves several plausible answers, while their combination uniquely determines the answer. Together, these mechanisms encourage close visual inspection and evidence integration across multiple searches. We use these questions to train a 9B multimodal search agent, VGR-Searcher, through supervised fine-tuning on teacher demonstrations followed by reinforcement learning. VGR-Searcher outperforms prior specialized search agents on all ten visual search benchmarks, with a substantial lead of 14.7 percentage points on BrowseComp-V$^3$. We will release the full stack of data construction and model training to support reproducible research on multimodal agentic search.

---


### 120. [ScatSPADE: Scattering-Aware Spatially-Adaptive Normalization for Optical-to-SAR Image Translation](https://arxiv.org/abs/2611.35692)

**<font color=#1a73e8>作者：</font>** Zhenghao Zhang, Xinjie Wang, Binwei Hui 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We address unpaired optical-to-SAR image translation, which augments the scarce labeled SAR data used for target recognition and scene understanding by synthesizing SAR-like images from abundant optical data. Existing methods typically treat this translation as a generic style-transfer problem and ignore the electromagnetic scattering mechanisms that distinguish SAR from optical imagery, leaving region-specific scattering structure unmodeled. We propose ScatSPADE, a framework that injects a self-supervised scattering prior into the generator through two complementary, scattering-conditioned modulation modules. The key to our approach is a per-pixel scattering map predicted from generator bottleneck features, which drives both a Scattering-Aware Spatially-Adaptive Normalization (SPADE) that replaces uniform decoder normalization and a ScatteringAware Attention (SAA) module that re-weights bottleneck features toward scattering-critical regions. On the QXS-SAROPT dataset, ScatSPADE reduces FID to 22.62, a 57% reduction over a U-GAT-IT base architecture and below the paired pix2pix upper bound (62.92), while producing properly grayscale SAR with LPIPS among the lowest of the unpaired methods. Notably, replacing the scattering map with a generic spatial prior raises FID, showing that scattering-aware conditioning yields a specific gain beyond spatially-adaptive normalization alone

---


### 121. [EngressionTS: Turning Deep Time Series Models into Probabilistic Forecasters](https://arxiv.org/abs/2611.35695)

**<font color=#1a73e8>作者：</font>** Anusha Tomar, Rajdeep Pathak, Tanujit Chakraborty  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning has substantially advanced time series (TS) forecasting, yet many state-of-the-art deep TS models do not naturally quantify predictive uncertainty. Existing probabilistic forecasting approaches typically address this limitation through parametric likelihoods, quantile-based objectives, or post-hoc conformal calibration. However, parametric methods rely on distributional assumptions that may be misspecified, quantile regression requires explicitly estimating selected conditional quantiles, and conformal approaches often introduce an additional calibration stage. We introduce EngressionTS, a general framework that integrates engression (a distributional learning method) with deep TS architectures. By formulating engression as a model-intrinsic yet architecture-agnostic framework, EngressionTS enables standard deep learning models to directly output probabilistic intervals. We empirically evaluate the engression-augmented models against established probabilistic techniques across three standard multivariate benchmarks. Our Python package, EngressionTS, facilitates seamless, plug-and-play training and inference and outputs reliable probabilistic forecasts.

---


### 122. [One2multi Learning](https://arxiv.org/abs/2611.35696)

**<font color=#1a73e8>作者：</font>** Heng Tian, Dequan Gong, Tingyi Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training models to perform visual tasks typically requires task-specific annotations, which become increasingly costly to collect as scene complexity grows. Inspired by humans' ability to acquire visual knowledge from a few single-object examples, we introduce \textbf{one2multi learning}: learning from single-object images with category labels to perform multiple visual tasks in multi-object scenes. To evaluate this capability, we establish a related benchmark comprising an unlabeled single-object base dataset, a few-shot training set of synthetic single-object images with category labels, and multi-object validation and test sets with task-specific annotations. The benchmark covers multi-label image classification, object detection, semantic segmentation, and instance segmentation. To provide a reference for this benchmark, we propose a unified baseline that decouples class-agnostic localization from category recognition. The localization component identifies class-agnostic object regions, while the classification component assigns categories using knowledge acquired from labeled single-object examples. This modular design accommodates new categories by updating category knowledge without retraining the model or modifying the localization component. Together, the benchmark and baseline provide a foundation for future research on one2multi learning. Code and data are available at this https URL.

---


### 123. [RawMoment: Recovering the Sharp Moment via Generative RAW-to-RGB Deblurring](https://arxiv.org/abs/2611.35700)

**<font color=#1a73e8>作者：</font>** Sicheng Yang, Song Fei, Tian Ye 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Jointly performing motion deblurring and image signal processing on RAW measurements is challenging. Progress is limited by insufficient scene, motion, and camera diversity in paired datasets, while existing methods have yet to fully exploit pretrained generative priors for this joint task. We present RawMoment, which brings together motion supervision from real videos and the visual knowledge of a pretrained text-to-image model. Our data construction separates natural motion collection from sensor simulation. Carefully screened video segments provide reliable sharp references and varied motion, while temporal integration and calibrated RAW rendering produce paired supervision under controllable acquisition conditions. This process also establishes RawMoment-Bench for evaluation on unseen source videos. To make the pretrained image prior usable for RAW restoration, we learn a sensor representation compatible with its RGB latent space and guide generation with spatial observations and physical acquisition parameters. Trained entirely on synthetic pairs, RawMoment generalizes to external real captures across cameras without camera-specific fine-tuning. Across RawMoment-Bench, RealBlur, and Magic8-Pro, it achieves superior perceptual quality, with an average relative MUSIQ improvement of 33.2% over the strongest competing method on each dataset. Code and dataset: this https URL.

---


### 124. [Looped Transformers: When Does Recurrence Pay Off?](https://arxiv.org/abs/2611.35712)

**<font color=#1a73e8>作者：</font>** Minh Le, Truong Giang Doan, Bao-Ngoc Dao 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Looped Transformers repeatedly apply shared layers or blocks to evolving hidden representations, enabling deeper computation without a proportional increase in model size and, in some architectures, flexible inference depths. Despite growing interest in looped Transformers, understanding when recurrent computation improves model quality or computational efficiency remains challenging due to the diversity of design choices and evaluation settings. In this paper, we present a unified analysis of looped Transformers for language modeling and NLP along three complementary design axes: architecture, training, and inference. Beyond organizing existing approaches, we synthesize theoretical and empirical evidence to identify common patterns, characterize trade-offs, and examine the conditions under which recurrent computation is beneficial. Our analysis highlights that the benefits of parameter sharing depend on resource constraints and evaluation metrics, while reductions in recurrent computation do not necessarily translate into practical efficiency gains. Building on these findings, we propose a framework for selecting and evaluating looped Transformers under application-specific constraints and illustrate its use through two deployment scenarios. We further identify open challenges and future research directions.

---


### 125. [PERSTAT: Training-Free Statistical Denoising for Vehicle Cameras with the Smallest Worst-Case Gap across Noise Types](https://arxiv.org/abs/2611.35713)

**<font color=#1a73e8>作者：</font>** Hiroki Hasegawa, Hasuka Katanox  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep denoisers achieve high accuracy under the noise they were trained on. However, on a vehicle camera, the noise changes in type and level during a drive. These denoisers can degrade outside their training noise, so covering more conditions requires more data or retraining. We propose PERSTAT, a training-free statistical optimization method that achieves stable, competitive accuracy across noise conditions rather than the best accuracy under one condition. PERSTAT stacks the latest frames into a tensor and measures the noise of the current frame against the past reference, the noise-free frames just before it. It then repairs impulse-corrupted color channels from the intact channels of each pixel, shrinks in closed form the noise along the least-variance color direction of the past frames, and applies total variation bounded by the measured noise. Across 15 noise conditions on Boreas, PERSTAT achieves the smallest worst-case PSNR gap to the best method (8.18 dB), whereas the other 16 methods have gaps of at least 10.54 dB. Experiments on KITTI show that, in front of frozen driving and detection models, PERSTAT preserves the most decisions and detections averaged over Gaussian and impulse noise. Under Gaussian noise alone, however, it detects fewer objects than most learned methods.

---


### 126. [HICA: Hierarchical Temporal Clustering with Scene-Dynamic Compatibility for Consistent Video Anomaly Detection](https://arxiv.org/abs/2611.35716)

**<font color=#1a73e8>作者：</font>** Jiye Won, Jinhyeong Park, Soon Ki Jung  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Weakly supervised video anomaly detection requires frame-level precision without frame-level annotations, yet existing methods struggle to produce consistent predictions across anomaly classes. This is because current approaches process video segments through attention mechanisms that operate either locally within fixed frame grids or globally across all segments without content-specific grouping. As a result, anomaly signals become fragmented and diluted by surrounding normal frames, leading to suboptimal frame-level predictions. To address this, we propose a Hierarchical Content-Adaptive Temporal Module and a Static-Dynamic Compatibility Module for content-adaptive temporal grouping and scene-action compatibility modeling. Experiments demonstrate that our method consistently improves binary anomaly detection over the baseline, while also achieving lower inter-class variance, confirming that the proposed modules provide complementary benefits for more robust and consistent video anomaly detection.

---


### 127. [CRMSurv: Learning Compact and Risk-discriminative Representations for Multimodal Cancer Survival Analysis](https://arxiv.org/abs/2611.35717)

**<font color=#1a73e8>作者：</font>** Huayi Wang, Yutao Sun, Wenjie Deng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal survival analysis has substantially advanced prognosis prediction by integrating heterogeneous data such as pathology, genomics, and textual reports. While existing studies primarily focus on cross-modal fusion, effective analysis also depends on the quality of the modality-specific representations learned prior to fusion. Two challenges remain. First, massive whole slide image (WSI) patches with high-frequency redundancies impose a severe computational burden, making compression essential. However, existing methods often achieve representation compactness at the cost of discarding locally informative evidence. Second, small-scale cohort datasets are insufficient to support the training of high-dimensional multimodal representations, leaving models prone to overfitting prognosis-irrelevant noise. To address these issues, we propose CRMSurv, a novel framework that learns Compact and Risk-discriminative representations for Multimodal cancer Survival analysis. Specifically, we develop Reconstructability-aware Patch (RP) Compression. By combining compact prototypes and high-reconstruction-error patches, it optimally balance primary morphology and complementary local details with fewer tokens. Furthermore, we introduce patient-level Risk-discriminative Learning (RL) with a dynamic risk prototype bank to explicitly supervise representation learning, which mitigates overfitting by anchoring representations to stable prognostic patterns. Finally, we adopt multi-branch Q-Formers and cross-attention to align these refined representations for multimodal fusion. On six cancer datasets, CRMSurv achieves a state-of-the-art average C-index of 0.728 while retaining just 25% of WSI patches.

---


### 128. [Diagnosing the Transfer Gap of a Physics Prior Planner for HVAC Control](https://arxiv.org/abs/2611.35718)

**<font color=#1a73e8>作者：</font>** Hironmoy Roy Rudra, Md. Moshiur Rahman, Anik Fouzder 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> HVAC controllers are usually tuned building by building, which is costly at scale. The Smart Buildings Challenge asks for one policy that runs unchanged on unseen buildings and climates, with no forecast or building identifier. We fit per zone thermal models on generated buildings, freeze their median as a prior and plan over it. On held out buildings the planner beats the official baseline and tuned rules. Its unpaired public score of 0.0182 was more than twice its held out score and a third above its shipped scenario score. On a harsher stress grid it degrades most in large rooms, where the prior overstates the effect of airflow. Four refinements, three selected on that grid, lower its grid score to 0.0142 but its public score only to 0.0160. Public scores instead track the grid's small rooms. A reimplemented public one step inversion scores over a third lower there. On eight scenarios it beats the planner given an approximate perfect model, so a better model alone does not close this gap. We report two simulator inconsistencies and two reward omissions.

---


### 129. [One-Bit Estimators via the Balanced Fast Johnson-Lindenstrauss Transform](https://arxiv.org/abs/2611.35730)

**<font color=#1a73e8>作者：</font>** Alexander J Smola  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Vector databases and near-duplicate detectors compress high-dimensional vectors for rapid query comparison. One-bit sketches retain only the signs of random projections, estimating inner products either by correlating a sign code against a full-precision query (the asymmetric estimator) or by comparing two sign codes directly (SimHash). Existing guarantees rely on dense Gaussian projections, whose cost dominates encoding in high dimensions. The fast Johnson-Lindenstrauss transform (FJLT) offers a fast alternative: after a randomized Hadamard transform spreads coordinate energy, a sparse Gaussian matrix with roughly $r$ nonzeros per row replaces the dense projection. Signing an FJLT output is the natural fast one-bit sketch, yet has lacked theoretical guarantees. We prove nonasymptotic bounds for both the classical FJLT and a balanced variant with exactly $r$ nonzeros per row, equalizing workloads, simplifying vectorization, and reducing variance in captured energy.
Conditioned on its support, a sparse Gaussian row remains an exact Gaussian projection, viewing data through a randomly distorted metric. Taking signs turns this distortion into a systematic bias that adding rows cannot average away. We bound this bias by an explicit constant times $w/r$, where the cap $w$ measures peak coordinate energy after preconditioning. Thus, $O(\varepsilon^{-2}\log(N/\delta))$ rows with $O(\varepsilon^{-1}\log(nN/\delta))$ nonzeros per row estimate $N$ cosine similarities in $\mathbb{R}^n$ to accuracy $\varepsilon$ with probability $1-\delta$: one-bit quantization increases row density rather than sketch length. Matching lower bounds show the $\varepsilon^{-1}$ sparsity factor is unavoidable for the asymmetric estimator at small $\varepsilon$, while at full precision we recover the optimal sparsity of the linear FJLT with explicit constants.

---


### 130. [HARU: Selective Image Protection Against Text-Guided Image-to-Video Generation](https://arxiv.org/abs/2611.35731)

**<font color=#1a73e8>作者：</font>** Haruki Yajima, Ching-Chun Chang, Futa Waseda 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in image-to-video generation have enabled increasingly realistic and expressive videos, but malicious users can exploit these models to create harmful videos from personal images without consent. Some defenses aim to prevent such misuse by modifying model weights or intervening at inference time, but malicious users can easily bypass them by choosing models and pipelines without these defenses. Existing proactive image protection methods instead add optimized perturbations to images before sharing to degrade generated videos regardless of prompt intent, but this limits benign uses that image owners may wish to allow. We propose Harm-Aware Risk-Utility Optimization (HARU), a proactive image protection method that adds an optimized perturbation to a source image before sharing to selectively suppress harmful video generation while preserving benign utility. HARU optimizes the perturbation to suppress target-phrase residual energy associated with predefined harmful concepts, with the aim of preserving benign prompt semantics. Across two I2V models, HARU reduces the harmful video generation rate by 30.0 pp while maintaining benign instruction following with only a 2.8 pp decline relative to unprotected images, effectively balancing harmful-content suppression and benign utility. Warning: This paper contains model outputs which may be offensive in nature.

---


### 131. [FiatLux: Video Relighting with Lightgrams and Reciprocal Illumination Learning](https://arxiv.org/abs/2611.35735)

**<font color=#1a73e8>作者：</font>** Zhiyang Guo, Yanni Zhang, Hanlei Guo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video relighting enables creators to reshape the mood and visual emphasis of captured footage. However, existing methods lack real-time visual feedback, limit editing flexibility, and struggle with precise spatiotemporal control, while scarce real-world pairs hinder realistic generation. To address these challenges, we present FiatLux, an interactive video relighting system built around Lightgram---a pixel-aligned video of approximate direct-lighting responses rendered with a standardized material on a screen-space proxy. By driving both real-time shader previews and generative conditioning, lightgrams enable rapid iteration across diverse light types and 3D trajectories. Leveraging this aligned representation, we formulate relighting as in-context video generation and introduce interleaved RoPE alignment to enforce spatiotemporal consistency across input and target streams. To train under limited real-world supervision, we propose reciprocal illumination learning, which jointly optimizes a unified model on relighting, lightgram extraction, and incremental light addition and subtraction. Its three-stage curriculum first establishes illumination grounding on synthetic pairs, then introduces incremental editing before adapting to real-world videos using the model's own lightgram estimates. Extensive experiments show that our method outperforms evaluated baselines while producing realistic, temporally coherent results across diverse real-world scenes.

---


### 132. [Multi-Party Private Set Intersection from Intersection-Gated Oblivious Pseudorandom Function](https://arxiv.org/abs/2611.35749)

**<font color=#1a73e8>作者：</font>** Guowei Ling, Peng Tang, Jingwei Hu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Multi-party private set intersection (MPSI) enables multiple parties to compute the intersection of their private sets without revealing any information beyond the intersection. We introduce the intersection-gated oblivious pseudorandom function (IGOPRF), which allows the receiver to obtain a sender-consistent pseudorandom label only for elements belonging to the intersection of all parties' sets. This functionality enables the construction of MPSI protocols in both the semi-honest and malicious settings. We further extend IGOPRF to an intersection-gated oblivious programmable pseudorandom function to support MPSI cardinality, threshold MPSI, and MPSI-sum. Our constructions are secure under the designated sender-receiver non-collusion assumption. In the malicious setting, our protocol tolerates all corruption patterns admissible under this assumption. Online measurements show that our maliciously secure protocol achieves speedups of up to $23.0\times$ in LAN and $6.4\times$ in WAN over the state-of-the-art maliciously secure MPSI protocol, while reducing communication by up to $3.9\times$. In the semi-honest setting, our protocol achieves a speedup of up to $22.0\times$ in LAN over a state-of-the-art semi-honest MPSI protocol in settings with large inputs or high corruption tolerance. Overall, our constructions combine practical efficiency, straightforward extensibility to richer functionalities, and broader malicious-security coverage.

---


### 133. [Transformer-Based Multi-Step Bilateral Knee Angle Prediction and Gait Phase Recognition Using Wearable IMU Sensors](https://arxiv.org/abs/2611.35755)

**<font color=#1a73e8>作者：</font>** Anitha R, Vismaya S, Vinoth S 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Anticipating future knee joint movements is important for rehabilitation, wearable robotics, gait analysis, and assistive systems, where motion prediction can help compensate for sensing and control delays. This study presents a Transformer-based multi-step sequence-to-sequence framework for predicting bilateral knee flexion--extension angles using wearable IMU data acquired from the Xsens MVN Awinda system. Motion data from 25 healthy participants performing level-ground walking, inclined and declined walking, stair ascent, and stair descent were used for evaluation. The model processes 128 historical time steps to predict 60 future knee-angle samples. A rule-based pseudo-labeling method is applied to the predicted knee-angle trajectories to provide gait-phase interpretation without manually annotated gait labels. The original experimental evaluation yielded a mean absolute error (MAE) of 1.95 and a root mean square error (RMSE) of 2.65. A separate five-fold subject-level cross-validation evaluation yielded an MAE of 17.54 and an RMSE of 21.79 respectively. The gait-phase interpretation achieved pseudo-label agreement accuracies of 84.41% and 83.22% for the right and left knees, respectively. The results demonstrate the feasibility of combining multi-step bilateral knee-angle prediction with rule-based gait-phase interpretation. The framework provides a basis for further investigation of predictive gait analysis and wearable assistive systems.

---


### 134. [Understanding Oral Presentations Through Audience Gaze: An Explainable Learning Analytics Approach](https://arxiv.org/abs/2611.35758)

**<font color=#1a73e8>作者：</font>** Pablo Villegas, Alvaro Becerra, Ruth Cobos 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Oral presentation assessment is typically based on human rubrics, which provide structured evaluation but limited evidence about how a presentation is received by the audience. This study investigates whether eye-tracking data from an observer can provide interpretable information related to teacher-based assessment of face-to-face oral presentations. The dataset comprises 71 presentations from two undergraduate engineering cohorts. Observer gaze was mapped to Areas of Interest, and visual-attention descriptors were transformed into stable and temporal session-level representations. Regression and high-vs-low classification models were evaluated for an attention-related composite score (Attention Core) and the overall Teacher Rubric Mean. Under leave-one-out validation, regression achieved $R^2=0.330$ for Attention Core and $R^2=0.383$ for Teacher Rubric Mean, while high-vs-low Attention Core classification reached a balanced accuracy of 0.802 and ROC AUC of 0.909. Explainability analysis highlighted presenter-directed attention, speaker-screen balance, gaze revisits, transition dynamics, and presentation-specific temporal segments. These findings suggest that observer eye tracking can complement human assessment with interpretable evidence about how oral presentations are visually received, supporting future feedback-oriented applications.

---


### 135. [Field-Time Transformers: Universal Model Architecture for Imperfect-Information Games by Structured Attention](https://arxiv.org/abs/2611.35759)

**<font color=#1a73e8>作者：</font>** Zhiyuan Fan, Gabriele Farina  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Self-play reinforcement learning in imperfect-information games is an active research area. While most of the recent progress focuses on the learning algorithm side, there is surprisingly little focus on the model architecture. Most agents rely on recurrent methods such as LSTM to encode the history information, which tends to compress the entire game into one state. However, this is different from how people play unfamiliar games in the real world: a useful reasoning strategy is to track the individual components of the game and analyze their self-interaction or cross-interaction over time. For example, a player can inspect the card colors or ranks in Hanabi independently rather than mixing everything.
In this work, we propose the Field-Time Transformer (FTT) inspired by this thinking pattern. FTT takes the history of different components, or fields, as inputs, and alternately uses field attention among the fields at the same timestep and temporal attention along each field's history. As almost all games admit such a decomposable structure, this design provides a general architecture for imperfect-information games.
FTT presents strong empirical performance on a variety of games. For cooperative games where an absolute score is available, we show that the FTT agent is more sample efficient compared to the previous LSTM baselines. It reaches the state-of-the-art scores of 24.78, 24.96, 24.95, and 24.86, with perfect rates of 84.75%, 97.12%, 95.84%, and 88.80% in two- to five-player Hanabi, respectively. In more competitive game environments, Dou Dizhu, Guan Dan, and Dark Chess, the FTT agents also achieve stronger performance compared to the released agents in a variety of games, including those with test-time improvement.

---


### 136. [Fast Neural Combinatorial Optimization via Parallel Oracles](https://arxiv.org/abs/2611.35767)

**<font color=#1a73e8>作者：</font>** Ashkan Soleymani, Yifei Xu, Nikolaos Karalias 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Self-supervised learning for combinatorial optimization offers a promising way to train neural solvers without requiring optimal solutions as supervision. This requires informative gradients while respecting discrete feasibility. Recent geometric approaches use Carathéodory decompositions to decompose a neural network output into a distribution over feasible solutions, but the resulting decomposition procedures can be sequential and computationally expensive. We propose a parallel alternative based on linear optimization oracles. A neural network generates multiple query directions, whose samples are passed independently through the oracle to produce feasible solutions in parallel. We then obtain a probability distribution over these feasible solutions through a regularized simplex-constrained quadratic program and use its KKT conditions to derive the gradients of the designed loss, without differentiating through the discrete oracle. The resulting method relies mainly on parallel oracle calls and GPU-friendly linear algebra. Experiments across constrained combinatorial optimization problems show that it produces high-quality feasible solutions while substantially reducing the computational cost of decomposition-based self-supervised learning.

---


### 137. [Fine-MFA: Towards Fine-grained Failure Attribution for Multimodal Agents](https://arxiv.org/abs/2611.35768)

**<font color=#1a73e8>作者：</font>** Weixiang Zhao, Yuhang Gu, Xingyu Sui 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Understanding why multimodal agents fail is essential for improving their reliability in complex interactive environments. However, existing failure attribution studies largely focus on locating and classifying errors, overlooking the multimodal evidence underlying failures and how errors propagate through subsequent interactions. This limits the verifiability of failure diagnoses and leaves their utility for downstream recovery unclear. To bridge these gaps, we introduce Fine-MFA, a unified evaluation framework for fine-grained multimodal failure attribution. Fine-MFA extends conventional error diagnoses with multimodal evidence grounding and cross-modal error propagation reasoning, supported by annotated real-world failure trajectories from GUI and embodied environments. Through systematic evaluations, we reveal that current agents struggle with fine-grained attribution, particularly in reconstructing error propagation, despite their ability to generate plausible, evidence-supported explanations. We further demonstrate the importance of visual evidence in accurately diagnosing cross-modal failures. Beyond attribution accuracy, we investigate whether fine-grained diagnoses facilitate downstream recovery. Our results reveal greater recovery benefits for cross-modal failures, with multimodal evidence providing particularly valuable guidance. Further analysis shows that these benefits depend on how agents utilize different diagnostic components, highlighting the need for adaptive attribution utilization. Together, our findings establish a comprehensive perspective on multimodal failure attribution, connecting diagnostic accuracy with practical recovery utility.

---


### 138. [GeomSat: Learning Geometric-Aware Representations for Very High Resolution Satellite Imagery](https://arxiv.org/abs/2611.35769)

**<font color=#1a73e8>作者：</font>** Xavier Bou, Gabriele Facciolo, Thibaud Ehret  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Very-high-resolution (VHR) satellite imagery enables applications such as disaster management or environmental monitoring. Using these observations effectively requires recovering the geometry of the scene despite variations in viewpoint, illumination, and atmospheric conditions. Existing satellite reconstruction methods typically require multiple images and per-scene optimization, while general-purpose geometric models developed for natural images transfer poorly to satellite data. We introduce GeomSat, an automated, scalable pipeline for geometric learning in this domain, consisting of data generation, self-supervised pre-training, and fine-tuning on two geometric tasks: monocular height estimation and dense correspondence. Our model enables digital surface model reconstruction by combining height predictions across views. Experiments show strong pre-trained geometric representations and improvements over state-of-the-art baselines in both fine-tuned tasks.

---


### 139. [SURE-VM: Secure Over-the-Air Continuous Deployment of Tiny Wasm Virtual Machines Embedded in Rust on Microcontrollers](https://arxiv.org/abs/2611.35772)

**<font color=#1a73e8>作者：</font>** Antoine Lavandier, Max Daubmann, Jakob Hirschler 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> With the emergence of smaller runtimes, WebAssembly virtual machines (Wasm VMs) have become an option for embedded software deployed on microcontroller-based hardware. In this paper, we design SURE-VM, a secure continuous deployment (CD) framework for Wasm virtual machines hosted on an embedded Rust software platform (Ariel OS) applicable on heterogeneous microcontrollers. While prior work offered only communication channel security as guarantee for integrity and authenticity of the VM updates, SURE-VM adds on top object security and mechanisms mitigating rollback and mismatch attacks, following the SUIT standard architecture for IoT software update security. SURE-VM also adds a priviledge-based mechanism to enable varying VM access rights to different subsets of systems calls available on the device. We implemented SURE-VM and published the source code, based on which we carried out experiments on popular boards using different 32-bit microcontrollers (ARM Cortex-M, Xtensa, RISC-V). Our results show that compared to prior work, SURE-VM provides its additional security guarantees with 5% on-board RAM overhead and negligible network load overhead. All in all, SURE-VM thus provides an interesting framework advancing state of the art in this domain.

---


### 140. [$\text{PartConcepts}$: A Unified Mechanism for Fine-Grained Part Localization and Generation](https://arxiv.org/abs/2611.35775)

**<font color=#1a73e8>作者：</font>** Vaibhav Agrawal, Varghese Kuruvilla, Harsh Rangwani 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While text-to-image (T2I) diffusion models exhibit strong semantic disentanglement at the object level, they struggle to localize fine-grained object parts. Although the latent visual features in these models are sufficiently fine-grained, the text-image interaction (cross-attention) fails to effectively exploit this information. This results in coarse and ambiguous localization, particularly for spatially distinct components such as 'left' and 'right' limbs. To address this limitation, we introduce PartConcepts, a mechanism that encodes textual part descriptions into learnable PartConcept tokens. These tokens are trained to selectively attend to their corresponding part regions in the image. To evaluate the part-level understanding of PartConcept tokens, we first probe its effectiveness for part segmentation. We then evaluate whether the improved localisation enables fine-grained instruction following in T2I generation. On standard Open-Vocabulary Part Segmentation (OVPS) benchmark, our method outperforms dedicated segmentation baselines, establishing a new state-of-the-art. We further evaluate our method on the more complex Pascal-Part benchmark for part instance segmentation which contains fine-grained spatial annotations (e.g. 'left lower arm'), outperforming all baselines significantly (+15 mIoU). Finally, our qualitative and quantitative results show that this strong localization of PartConcept tokens directly enables fine-grained instruction following in T2I generation: the textual attributes (e.g., color) inherently bind well to corresponding PartConcept tokens, without explicit attribute control mechanisms. This indicates that PartConcept tokens compose seamlessly with other text tokens, highlighting their applicability for fine-grained text-based generative control. Code and data are available on our project page at this https URL.

---


### 141. [MaLiang: Painting Playable Game Worlds from Numbers](https://arxiv.org/abs/2611.35782)

**<font color=#1a73e8>作者：</font>** Zhiyang Deng, Shushan Xu, Yeying Jin  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent playable video generation systems use a simulator to update the game state and a video model to render it. These systems typically condition the video model on proxy footage, such as low-poly or color-coded frames, that must first be rendered in a game engine. We present MaLiang, which conditions a video diffusion transformer directly on a per-pixel integer map representing the scene, characters, body parts, and attack effects. Our Native Numerical Conditioning method encodes this map with a 9.4-million-parameter class-pooling encoder, eliminating the need to render proxy footage or encode it with a video autoencoder. The map serves as a Numerical Canvas that game rules can edit and the model renders into video. With the backbone and training data held fixed, integer conditioning matches color-coded conditioning in image quality and layout fidelity while providing more precise control over characters and effects, even against a color encoder of equal cost. A distilled causal student streams at 22 frames per second on a single GPU, reflects game-state edits in the next generation step, and renders previously unseen procedurally generated worlds. On held-out recordings, MaLiang achieves a lower Frechet Video Distance (154 vs. 391) than the strongest off-the-shelf renderer evaluated, a 33-billion-parameter model, with no statistically significant difference in semantic accuracy. Project page: this https URL, Code: this https URL

---


### 142. [EmbeddingProstate: A Unified Model Integrating Diagnostic, Spatial, and Semantic Representations for Prostate MRI](https://arxiv.org/abs/2611.35785)

**<font color=#1a73e8>作者：</font>** Zhonghao Liu, Hanxue Gu, Yu-Dong Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training examples for prostate MRI are scattered across institutions, tasks, and training objectives. A segmentation model is trained on the exams with lesion masks, a classification model on the exams labeled for clinically significant prostate cancer (csPCa), and an image-report model on the exams with reports, which leaves several specialist models, each optimized on its own data, and a radiologist needs all of them to read one exam. Hence, we investigate whether the same training examples can instead produce one model that matches or even beats each specialist. We present EmbeddingProstate, a unified model for prostate MRI distilled from three specialists, which performs csPCa classification, lesion segmentation, and image-report retrieval with a single encoder. In addition, we introduce Teacher-Residual Supervision, which reduces the uneven overfitting across tasks that occurs when ground-truth labels are added to distillation. Extensive experiments on prostate MRI from three hospitals and two public datasets (PI-CAI and PROMIS) show that EmbeddingProstate matches the specialists in csPCa classification and lesion segmentation, with average gains of 2.5% in AUROC and 3.4% in Dice, and improves image-to-report R@10 by 27.4%. As a foundation model, its frozen encoder also outperforms five public encoders on three external datasets, with an average gain of 18.4% in linear-probe csPCa AUROC over the best of them. To our knowledge, EmbeddingProstate is both the first foundation model for prostate MRI and the first model specifically developed for image-report alignment in prostate MRI. We will publicly release the code and pretrained weights upon acceptance.

---


### 143. [Latent Prior GANs: Adversarial Learning for Targeted Generation-Time Decoder Finetuning](https://arxiv.org/abs/2611.35787)

**<font color=#1a73e8>作者：</font>** Wenjie Shu, Xianghong Fang, Dehan Kong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern latent generative models learn strong generative structure through stable, non-adversarial training objectives in their latent generators. Their success changes a key premise of adversarial generation: this structure need no longer be learned from scratch through adversarial optimization, but can instead be inherited from a pretrained model. We refer to this inherited generative structure, comprising the learned generation-time latent distribution and pretrained latent-to-image decoding knowledge, as the latent prior. We introduce Latent Prior GANs (LP-GANs), which repurpose adversarial learning from discovering generative structure to targeted generation-time decoder finetuning. LP-GANs freezes the pretrained latent generator and adversarially optimizes its decoder on generation-time latents, directly correcting the decoder train-generation mismatch: conventional decoders are optimized on reconstruction latents but deployed on generated latents. The reconstruction and perceptual losses require paired images, which generated latents do not provide, so we construct intermediate latents that still correspond to a real image. We show that across four latent generators of varying size, five epochs of adversarial adaptation are enough to improve generation quality over the pretrained model. We hope this makes adversarial training cheaper when strong pretrained models are already available.

---


### 144. [EvoKIE: A Co-Evolutionary Framework for Document Key Information Extraction](https://arxiv.org/abs/2611.35795)

**<font color=#1a73e8>作者：</font>** Shuyi Liu, Qi Yao, Jun Ma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Document key information extraction (KIE) at enterprise scale demands accurate and scalable processing across diverse layouts. Many existing methods group documents by layout and reuse group-specific extraction programs to accommodate this diversity while enabling efficient extraction. However, predefined grouping criteria may not support both reliable routing and program reuse, limiting extraction accuracy. We propose EvoKIE, a co-evolutionary KIE framework that jointly refines document grouping, the router, and extraction programs. First, the framework uses routing and extraction failures to refine group boundaries, allowing document grouping to adapt to the performance of the router and extraction programs. Second, an agentic module optimization mechanism refines the router and synthesizes group-specific extraction programs as document grouping evolves. This co-evolution aligns document grouping with the router and extraction programs to improve extraction accuracy. Experiments on three diverse document datasets demonstrate consistent improvements in field-level F1 and substantial gains in document-level accuracy, with improvements of up to 27.67 percentage points over the strongest baselines.

---


### 145. [Self-Calibrating Gaussian Splatting for Sparse-View Cone-Beam CT under Geometric Misalignment](https://arxiv.org/abs/2611.35796)

**<font color=#1a73e8>作者：</font>** Genyuan Zhang, Xin Lin, Wenqi Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sparse-view cone-beam computed tomography (SV-CBCT) reconstruction is highly sensitive to acquisition geometry, yet real-world acquisitions often exhibit systematic geometric misalignment. Importantly, we observe that the effect of geometric misalignment in Gaussian-splatting (GS) reconstruction can be largely absorbed by deforming the reconstructed volume, yielding a low projection error but an inaccurate geometry and distorted structures. We therefore propose \textbf{CalibGS}, a self-calibrating GS framework that jointly reconstructs the volume and estimates the shared physical scanner geometry. Specifically, CalibGS constructs an identifiability-aware geometric model: residual geometry coordinates reduce coupling between geometric parameters, while object-shift compensation removes the ambiguity between geometry and Gaussian representation. Reconstruction-independent epipolar consistency is further combined with GS projection matching to provide complementary geometric constraints, and a dedicated update strategy handles the weakly identifiable geometric misalignment. Under large systematic misalignment, CalibGS outperforms the strongest baseline model by more than 8 dB on simulation datasets. Experiments on industrial micro-CT and laboratory CBCT systems confirm its effectiveness, and the recovered scanner-level geometry can be reused directly for full-view analytical reconstruction.

---


### 146. [Climbing the SkyLadder: A Certified Lower Bound of 25 for Kochen-Specker Sets in $\mathbb{R}^3$](https://arxiv.org/abs/2611.35799)

**<font color=#1a73e8>作者：</font>** Zhengyu Li, Vijay Ganesh  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Can an AI agent find new techniques for a search problem that experts already optimised? Can we trust a "no" answer that the agent's own code produced? We introduce SkyLadder, a protocol for agent-driven research on exact search problems. The agent climbs the problem one size at a time. It develops techniques motivated by measured bottlenecks and records both improvements and dead ends. Certification requires complete coverage by certificate checkers that Lean 4 proves sound. We apply SkyLadder to the minimum Kochen-Specker (KS) problem in $\mathbb{R}^3$, a question from the foundations of quantum mechanics. The best lower bound was 24 vectors. It came from two independent SAT-based searches of about 12,000 CPU-hours each. On one 8-core laptop, the agent's pipeline reproduces every published order from 17 to 23 and matches the published candidate counts exactly. At order 23 it is $2.5\times10^{4}$ times faster than the state of the art. Most of the gain comes from one reformulation: the search runs over basis structures instead of vector graphs. The pipeline resolves the next open case: every KS set in $\mathbb{R}^3$ has at least 25 vectors. The certificate checks establish that the enumeration is complete. They cover 2.2 million final basis structures across orders 1-24 and validate 1,027 real-algebraic non-embeddability certificates. The retained verification records account for all 1,748,733 required order-24 structures, including supplementary and cube-split checks. Lean proves that the checkers are sound. The trusted base also includes the mathematical specification, Lean and Mathlib, compiled checker execution, certificate-file handling, and assembly of per-process logs. Under this explicit trusted base, the result does not depend on the correctness of the search tools. An ablation and a prior-art audit separate the new techniques from those that the agent rediscovered.

---


### 147. [A 360 Vision Dataset for Two-Wheeler-Centric Autonomous Driving in Mixed Traffic](https://arxiv.org/abs/2611.35802)

**<font color=#1a73e8>作者：</font>** Aditya Akhouri, Monalisa Ray, Kumar J. Jyothish 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A scooter observes traffic from a low viewpoint that tilts through turns, with nearby road users visible beside and behind the rider. We introduce Indi2Go, a dataset of Indian mixed traffic collected from an electric scooter equipped with six calibrated external RGB cameras covering the front, sides, and rear. From approximately nine hours of raw recordings, we curate 1,080 scenes from 69 independent recordings, comprising 59,657 timestamped six-camera keyframes and 1.43 million images including intermediate sweeps. The dataset pairs these observations with camera calibration, timestamped ego poses estimated from GPS, IMU, and visual--inertial odometry, and recording-disjoint training, validation, and test splits. On 1,736 test windows from 14 held-out recordings, a multilayer perceptron using two seconds of offline ego-pose history reduces three-second average displacement error from 3.684m for constant velocity to 3.327m. A pose-history classifier attains 0.643 macro-F1 for lateral-motion anticipation, compared with 0.394 for the constant-turn-rate velocity baseline. We benchmark 2D object detection on 200 scenes with human-verified bounding boxes across 38 classes. We also evaluate monocular depth consistency against a road-plane reference and zero-shot transfer of car-trained detection and planning models.

---


### 148. [Frequency-Aware Text-to-Motion Generation](https://arxiv.org/abs/2611.35805)

**<font color=#1a73e8>作者：</font>** Dang Dinh Nguyen, Decky Aspandi Latif, Titus Zaharia  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion-based generative models have achieved significant progress in 3D human motion generation, enabling the synthesis of increasingly realistic and semantically coherent motions from natural language descriptions. Human motion exhibits rich frequency characteristics: low-frequency components capture slowly varying global motion structures, while higher-frequency components encode rapid and fine-grained motion variations. However, existing approaches primarily operate on spatio-temporal representations, leaving these characteristics largely implicit, which may limit their ability to capture the dynamics and expressive variations of human motions. In this work, we introduce frequency information into a skeleton-structured latent diffusion framework at two stages. First, a DCT-based frequency enhancement module refines the frequency components of the skeletal-representation through learnable, body-part specific gains, shaping the latent space in which motion generation takes place. Second, a frequency attention mechanism enables the denoiser to relate temporal frequency components directly while generating in this latent space. Experiments on HumanML3D and KIT-ML demonstrate that our approach consistently improves generated motion quality over the baseline and achieves the best text-motion alignment results on HumanML3D among the other compared methods. Qualitative results further show that the proposed method better captures specific movement characteristics described by text, including rapid, pronounced motions and periodic transitions between poses. These findings highlight the potential of refining temporal frequency components to shape the latent space and exploiting them during diffusion denoising process for text-driven human motion generation.

---


### 149. [Changing Environments, Grounded Decisions: SADrive, A Real-World Driving Dataset for Scene-Action Association Learning](https://arxiv.org/abs/2611.35809)

**<font color=#1a73e8>作者：</font>** Peiwei Chen, Yuanpeng Chen, Hui Song 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Driving models must adjust their actions as driving conditions change or different environments. Common trajectory error only provides limited insight into these scene-action relationships. We introduce SADrive, a unified data and evaluation foundation for studying scene-action association learning. Unlike existing datasets, SADrive is built from 237 hours of real-world driving and contains 2,942 clips covering rural roads, urban roads, closed campuses, and gate transitions. We further propose two metrics: Conditional Response Difference Error(CRDE)and Cross-Environment Conditional Accuracy(CECA). CRDE measures the error between the predicted response differences and the recorded response differences under changed driving conditions within the same environment. CECA measures agreement with recorded actions under matched driving conditions across environments. The dataset also provides 282,952 SAT(Scene-Action association Token) annotations that explicitly express the links between scene factors and driving actions, enabling the study of scene-action association for learning to plan.

---


### 150. [Allies of Atargatis: A VR Game for Healing the Eastern Mediterranean Sea and the Self](https://arxiv.org/abs/2611.35823)

**<font color=#1a73e8>作者：</font>** Casondra Sobieralski, Hector Fan  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> "Allies of Atargatis" is a meditative, posthumanist Virtual Reality game about working collaboratively across borders to heal the Eastern Mediterranean Sea from the effects of adverse environmental impacts. The game suggests a relationship between self care and healing the sea. The breath-driven interface design, soothing environment, and game mechanics facilitate deep relaxation, a sense of safety, and mind-body awareness. This game is for anyone interested in marine ecology or mind-body wellness, but the main audiences motivating this project are: pre-teens in the Eastern Mediterranean region suffering from anxiety born of war, terrorism, and refugee displacement; youth visitors to Eastern Mediterranean aquariums; and--in consultation with a pediatric trauma surgeon at University of Pittsburgh Medical Center--youth who need soothing before and after surgery. The game concept is inspired by the work of the Arava Institute for Environmental Studies, which brings Palestinian, Israeli, and Jordanian students together to solve environmental problems.

---


> [!TIP]
> 当前位于：**101-150**（第 3/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-485](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
