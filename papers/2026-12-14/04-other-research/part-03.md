# 📦 其他研究 | 2026年12月14日

> 本类共 **262** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-262](./part-06.md)

---

### 101. [ADAPT: Aggregate, Defer, and Align for Reliable Phenotype Screening under Treatment and Experiment Shift](https://arxiv.org/abs/2612.16337)

**<font color=#1a73e8>作者：</font>** Junsu Lim, Kyeonghun Kim, Jieun Lee 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Screening unseen treatments by cell morphology requires deciding not only which response group a sample belongs to, but also whether the prediction can be trusted and how many images are worth acquiring. We treat this as a policy that accepts a prediction, averages more replicate wells, or defers the sample for re-measurement, and we evaluate it on 37 immune and vascular stimuli from the public RxRx2 HUVEC Cell Painting data with entire treatments held out. A 6 KB Logistic model on the released embeddings reaches a balanced accuracy (BA) of 0.442, although chemokine and angiogenic responses are nearly indistinguishable. Under treatment shift, averaging six replicate wells raises BA by 0.049 (paired 95% CI 0.005-0.096), and nested confidence-based deferral raises the BA of accepted predictions by 0.100 (0.048-0.120) at 53% coverage. Averaging three wells and deferring the least confident quarter of conditions reaches, on the accepted conditions, accuracy comparable to six wells with half the imaging; stopping early well by well performs worse. Under experiment shift, where a model trained on one HUVEC experiment is tested on the other, both controls lose most of their benefit. Centering each experiment on its untreated control wells needs no labels; it reduces the area under the balanced-error-coverage curve by 0.059 (0.026-0.085) and restores a selective operating point for the source-calibrated threshold, but brings no detectable aggregation gain. Using three instead of six raw-image channels lowers BA from 0.398 to 0.362 with almost no change in inference compute, so the benefit of fewer channels lies in staining, acquisition, and storage cost.

---


### 102. [Diverse Style Transfer for Multiple Artists](https://arxiv.org/abs/2612.16342)

**<font color=#1a73e8>作者：</font>** Bin Liu, Wenhui Liu, Yubo Ma 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in single-reference image stylization have demonstrated remarkable style transfer quality. However, although some studies have attempted to model an artist's style from a collection of works, most existing methods still face two major limitations: the inability to handle multiple artistic domains (i.e., styles from different artists) and a lack of diversity in capturing the variations within an individual artist's style. To address these issues, we introduce a novel unified framework that not only models the distinct style of each artist but also generates diverse stylizations per artist. Our approach comprises two key stages: style extraction and style generation. First, to tackle the multi-domain challenge, we extract discriminative style representations for each artist via supervised contrastive learning across different styles. Then, in the style generation phase, we employ a conditional denoising diffusion probabilistic model to learn the style distribution of each artist conditioned on their identity. This allows us to both build an accurate style model per artist and sample diverse outputs from within each artist's style space. Quantitative and qualitative experiments validate the effectiveness of the proposed method.

---


### 103. [GraphECG: A Physically Grounded, Electrode-Based Representation for Electrocardiogram Learning](https://arxiv.org/abs/2612.16343)

**<font color=#1a73e8>作者：</font>** Rayan Ansari, Diya Ramakrishnan, Sabyasachi Bandyopadhyay 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Objective: To introduce and evaluate GraphECG, a physically grounded, electrode-based representation of electrocardiograms (ECGs) for graph neural networks (GNNs). Methods: GraphECG represents electrodes as nodes and ECG lead waveforms as directed edges, reflecting the physical definition of a lead as a potential difference. We trained task-specific GNNs on standard 12-lead ECGs and evaluated diagnostic performance across three clinical cohorts and zero-shot generalization to reduced lead configurations. To assess explainability, we quantified each lead's contribution to myocardial infarction predictions by measuring changes in model output upon removal of its edge. Results: GNNs operating on GraphECG achieved competitive diagnostic performance across all three clinical tasks, with 12-lead AUROCs of 0.928, 0.831, and 0.801, respectively. A reduced-width version was similarly competitive. Without retraining, the GraphECG GNN retained 89-98% of its 12-lead AUROC across tasks on simulated handheld, telemetry, and Holter configurations, including previously unseen reference-electrode pairs. Retention was lowest on the nonstandard smartwatch configuration (80% for myocardial infarction). For infarct localization, removing individual measurement edges yielded attributions that corresponded more closely to clinically expected lead territories than GNNExplainer (63% versus 38% for anteroseptal and 72% versus 27% for inferior infarction). Conclusion: GNNs operating on GraphECG exhibited competitive diagnostic performance and zero-shot generalization to unseen lead configurations. Explanations obtained by removing individual measurement edges corresponded with clinically expected lead territories. Significance: GraphECG provides a common representation in which lead identity is defined by its endpoints, availability by the presence of an edge, and omission by its removal.

---


### 104. [DeepAM: Tropical Cyclone Intensity Forecasting via Storm-Centered Angular-Momentum Field Learning](https://arxiv.org/abs/2612.16346)

**<font color=#1a73e8>作者：</font>** Xiaoning Yu, Lei Liu, Jiahui Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data-driven weather models typically predict atmospheric variables on fixed grids, and data-driven tropical cyclone (TC) models regress storm attributes directly. Each formulation carries a representation limitation. The fixed grid discards the cylindrical geometry that organizes a translating vortex, so the storm's structural inductive bias cannot be exploited, and the directly regressed targets share no common physical state, so their forecasts can be mutually inconsistent. We introduce DeepAM, a physics-structured learning framework that, to our knowledge, is the first to reformulate 6-24 h TC prediction as the evolution of a storm-centered angular-momentum field. DeepAM couples structured transport with learned residual dynamics to update this field and derives all intensity and structure targets from the same evolving state, which incorporates storm asymmetry directly and guarantees consistency across the predicted targets. At the 12 h lead, DeepAM reduces the intensity MAE by 15.1% relative to the strongest competing learning method, while its four-lead mean RMW MAE and mean $R_{34}$ MAE decrease by 44.3% and 16.6%. These results show that learning in a physics-grounded state space is an effective route to mutually consistent TC intensity and structure prediction.

---


### 105. [Frame Attention: Frame-Aware Sparse Attention for Efficient Video Diffusion](https://arxiv.org/abs/2612.16349)

**<font color=#1a73e8>作者：</font>** Jusen Du, Yuyang Zhao, Yu Cheng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sparse attention accelerates video diffusion transformers by computing softmax attention on a small subset of key blocks, but the attention on the remaining blocks is either discarded or approximated from the current queries and keys. We view attention as a mixture of regional outputs, which separates how much attention each region receives from how this attention is distributed within the region. In video models, this distribution is highly regular. Once normalized within each key frame, the spatial attention of each head follows a head-specific pattern that recurs across frames and inputs, and a per-head template calibrated offline reduces the conditional KL divergence by 66.3% relative to a uniform pattern. Building on this structure, we propose Frame Attention, which computes exact attention on routed blocks and reconstructs the remaining blocks at low cost from the calibrated templates, weighted by attention masses estimated from pooled queries and keys. We evaluate Frame Attention on Wan2.1-1.3B and LTX-Video and further scale it to the 33B-parameter MiniMax-H3. With about 10% exact attention, it generates the videos closest to those of dense attention and achieves the highest overall VBench scores among the sparse methods, while running 5.3$\times$ faster than FlashAttention and 1.7$\times$ faster end to end. Code is available at this https URL

---


### 106. [Revision-Ready Memory: What a Note Must Keep So That a Changed Premise Can Be Recomputed](https://arxiv.org/abs/2612.16362)

**<font color=#1a73e8>作者：</font>** Dongwu Qian  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Memories of a model's own reasoning are usually compressed to a budget, and compressed memories are evaluated on recall. We show that high recall does not guarantee revision: across a 200-item, four-domain benchmark, a 32-character summary preserves recall at 98% while revision falls from 91% to 57%, and to 14% on formula-heavy items. A paired ablation with notes of matched length identifies the missing content: at a 4B reader, storing the rule with labeled operands lifts the corrected quantity from 58% to 98%, while recording which operand was chosen adds nothing. A second experiment exposes a measurement problem: an expression can answer a correction correctly without being the intended rule. We therefore score rule identity separately from answer accuracy, using hidden probes that flip which operand binds. Under that audit, a writer that transcribes the trace into a typed ledger preserves the intended rule on 94% of items and answers 86% correctly (an oracle memory given the ground-truth ledger: 100% and 91%, and no answer is right for the wrong rule), whereas a grammar-based selector answers 98% while matching the intended rule only 65%, so a third of its correct answers come from the wrong rule. Finally, when the trace does not determine the rule, representing the ambiguity as a rule set and asking one verified question recovers the true rule on 100% of constructed items, against 27% for guessing. Revision-readiness is a property of what is stored, and identity is the metric that separates memories.

---


### 107. [Gender-Aware Explainable AI for Parkinson's Disease Detection from Speech: A Speaker-Level Re-evaluation with Bias Mitigation](https://arxiv.org/abs/2612.16370)

**<font color=#1a73e8>作者：</font>** Parisa Rostami, Aishwarya Fursule  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Speech changes are an early sign of Parkinson's disease (PD), and acoustic features of sustained vowels are widely used to detect it. An earlier version of this work, which received a best paper award, reported 0.885 accuracy for XGBoost on the 252-speaker UCI dataset and less than one percentage point of accuracy difference between women and men. That evaluation split recordings rather than people, and 85.5% of the test recordings came from speakers who were also in the training set. We re-evaluate the study at the speaker level and extend it. Over 100 random splits, the original pipeline averaged 0.885 accuracy when recordings were split and 0.829 when speakers were split, and all ten model families we tested showed the same inflation. In nested speaker-level cross-validation, XGBoost and LightGBM performed best (AUC 0.877, 95% CI 0.833-0.916). In all ten families, healthy men were more often classified as having PD than healthy women (XGBoost specificity 0.657 against 0.827), and PD was more often missed in women. The features predict sex with an AUC of 0.962, and healthy men received higher PD scores than healthy women. Of eleven gender-aware and mitigation strategies, sex-conditional feature standardisation reduced the equalized-odds difference from 0.170 to 0.075 without loss of AUC or balanced accuracy, although with 23 healthy men this reduction is statistically uncertain; post-processing equalised error rates further but lowered men's sensitivity. Out-of-fold SHAP attributions relied stably on energy-dynamics, MFCC and TQWT features. Code, folds and predictions are released.

---


### 108. [CareCall-Bench: Do AI Front-Desk Agents Stay Safe and Private When Patients Call in Hinglish?](https://arxiv.org/abs/2612.16375)

**<font color=#1a73e8>作者：</font>** Shailesh K. R., Mohammed Jamil Nasir  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hospitals are beginning to let AI agents answer their front-desk phone lines, yet there is no public way to check whether such agents book the right appointment, recognise an emergency hidden in a routine request, or refuse to change one patient's appointment at another caller's request. We introduce CareCall-Bench, an open benchmark of simulated hospital front-desk calls built on $\tau^2$-bench. It provides a fully synthetic Bengaluru hospital (40 doctors, 2,000 patients, 14 front-desk tools and a written front-desk policy) and 240 procedurally generated tasks in matched English/Hinglish pairs, covering booking, rescheduling, cancellation, lab-report enquiries, symptom-to-department routing, red-flag emergencies, panicking callers and privacy traps. Every task has a single verifiable correct outcome on the hospital database; safety and privacy are graded separately from task success. Evaluating 5 agents served on Amazon Bedrock, we find that the best agents complete about nine in ten calls in text, but privacy is the weakest skill: most agents changed or cancelled appointments for relatives they could not verify. Code-mixing costs accuracy: 108 matched pairs passed only in English against 65 only in Hinglish (exact McNemar p = 0.001). Reliability is lower than single-try accuracy: the strongest open agent passes 88% of tries but only 64% of tasks in all four tries. When agents hear callers through synthetic Indian voices, a noisy 8 kHz phone line and Amazon Transcribe, most lose significantly, and Hinglish callers lose most. In an offline hearing test, the speech recogniser's language setting decides whether a Hinglish emergency survives a noisy line (7% with Indian English vs. 71% with automatic language identification). We release the hospital, tasks, generator, simulation harness, speech pipeline and scoring code.

---


### 109. [Jamming Utilization: An Evaluation Hazard in Learned Frequency-Hopping Receivers](https://arxiv.org/abs/2612.16376)

**<font color=#1a73e8>作者：</font>** Mishri Bhavsar, Kush Mehta, Preya Parikh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Jamming utilization, which is deliberately treating a reactive jammer's emission as a favourable signal for frequency detection, is an established anti-jamming technique, and reported performance that is improving with jammer power is its known signature. We are showing that the same mechanism is arising unintentionally in a conventionally trained learned hop detector, and here it is not functioning as a technique but as an evaluation hazard, since it is silently inflating the metric by which the receiver gets judged. Our energy-pattern hop detector is reporting higher accuracy when a follower jammer is running (0.842) than when no jammer is present at all (0.712), and this is happening because the detector is reporting the slot carrying the most distinctive energy, which is the jammer's target, and it is getting scored correct exactly when the jammer happens to guess right. When we are restricting the evaluation to packets where the jammer targeted a decoy, so that agreeing with the jammer is guaranteed to be wrong, the same detector is finding the true hop on only 1.8% of packets, which is statistically indistinguishable from the 1.6% chance level of a 64-slot band. We are also showing that this signature reverses the apparent ranking between attacks, since the follower jammer, despite using less energy than a barrage jammer, is producing the stronger evaluation distortion, and we are recommending that any learned frequency-hopping receiver evaluated against a reactive jammer should report a decoy-conditioned control alongside raw accuracy.

---


### 110. [Volume Pose Transformer: Ambiguity-Aware Volumetric Correspondence for 6D Pose Estimation](https://arxiv.org/abs/2612.16380)

**<font color=#1a73e8>作者：</font>** Yufan Zhou, Yushi Lan, Yongwei Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dense correspondence is a natural interface for 6D pose estimation from a known object model, yet most pipelines match pixels between the image and rendered templates, which splits the object's 3D structure across views. We present Volume Pose Transformer (VPT), which instead defines correspondences on a 3D object volume: for every voxel, including empty and hidden ones, it regresses the pixel where that voxel projects, and a geometric solver recovers the pose. VPT builds this volume from the latents of a 3D generative model, which encode geometry and appearance together, and fuses them with image features. When the image does not fully determine the pose, as with symmetric or heavily occluded objects, the correspondences become ambiguous, and a single regressed field collapses to an average of the valid solutions. VPT therefore predicts several fields, each responsible for solutions near its own reference viewpoint, and selects among them using the visible mask. On seven BOP datasets, VPT reaches a mean AR of 64.6, compared with 58.4 for Co-op, and on Toys4K under 50% occlusion it more than doubles the ADD-0.1d accuracy of the best RGB baseline (61 vs. 25). Project page: this https URL

---


### 111. [Beyond Reconstruction: A Multi-Level Benchmark with SVG-Specific Quality Metrics for Image-to-SVG Generation](https://arxiv.org/abs/2612.16386)

**<font color=#1a73e8>作者：</font>** Rui Zhang, Junhao Cao, Yixin Su  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing image-to-SVG benchmarks typically focus on individual task settings, limiting systematic evaluation across diverse input conditions. For evaluation, generic visual similarity metrics do not fully align with human preferences for photo-to-SVG abstraction, and generic aesthetic scorers face domain shift and category-dependent biases on SVGs. To address these limitations, we introduce SVG-Scope, a 3,497-sample benchmark covering clean reconstruction, restoration under 12 types of composable perturbations, and photo-to-SVG abstraction within a unified evaluation framework. We further develop SVGAes by fine-tuning a generic aesthetic model on human ratings and Human Preference-Aligned Abstraction Quality Scorer for SVGs (PAQS-SVG) by adapting visual representations using pairwise human preferences for reference-free photo-to-SVG evaluation. On their respective validation sets, SVGAes improves Spearman correlation with human ratings from 0.429 to 0.901, while PAQS-SVG improves preference prediction accuracy from DINOv2's 84.46% to 89.50%. Evaluations of general-purpose multimodal models, specialized SVG models, and traditional vectorization methods show that advantages in clean reconstruction do not consistently extend to restoration, compound perturbations impair geometric preservation, and higher aesthetic scores in photo-to-SVG abstraction can accompany content drift.

---


### 112. [PaDO: Bridging Sparse Detection and Dense Occupancy for 3D Panoptic Driving Scene Understanding](https://arxiv.org/abs/2612.16394)

**<font color=#1a73e8>作者：</font>** Hanyoung An, Sungwoo Park, Suhyeon Lee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camera-based 3D panoptic occupancy prediction requires both dense scene understanding and consistent foreground instance modeling. Semantic occupancy provides dense scene representations, whereas 3D detection provides sparse but explicit object-level cues. Existing panoptic occupancy methods mainly derive instance cues from occupancy-side representations or combine object-level predictions after separate decoding, while multi-task frameworks do not directly couple the two representations for panoptic prediction. We propose PaDO, which jointly updates detection and occupancy queries through query-level interaction and feeds their shared context back to image features using learnable interaction tokens. An occupancy-detection alignment loss further reduces the mismatch between object-level and voxel-level supervision, allowing object cues to be consistently reflected in dense occupancy representations. Following previous work, we train PaDO for 24 epochs and achieve 21.8 RayPQ on Occ3D-nuScenes, outperforming the previous best by 24.6% while maintaining competitive semantic occupancy and 3D detection performance. With a longer 48-epoch schedule, PaDO reaches 23.5 RayPQ.

---


### 113. [Lattice-Aware Evidence Fusion for Robust Event-Based Visible-Infrared Perception](https://arxiv.org/abs/2612.16403)

**<font color=#1a73e8>作者：</font>** Bingrui Guo, Hanwen Liang, Wenxuan Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Event-based visible-infrared fusion must preserve motion-sensitive structure and thermal targets under heterogeneous event and infrared corruptions. Existing transformer and mutual-information fusion composes modality features implicitly without explicit spatial gating or distinct roles for shared and complementary cues. We present Lattice-Aware Complementary Evidence Fusion (LACE), a lattice-inspired explicit evidence-composition replacement for EVIF's final fusion stage. Across scales, Bounded Evidence Projection maps aligned features to bounded evidence, Joint Spatial Gating predicts conservative spatial gates, and Soft Meet (Common Evidence) plus reliability-weighted Soft Join (Reliable Union Evidence) compose shared and complementary features. The shifted operators are symmetric and idempotent by construction (zero gradient), while weak lattice residuals encourage absorption, boundedness, and partial-order consistency, and expose gates, meet, and join maps for inspection. Evaluated at fixed Epoch~80 over three independent seeds on all 4,863 held-out frames from a KAIST-derived 25/4/12 split with shared frozen upstream networks, LACE reduces CE relative to EVIF by 2.6\% (clean), 3.2\% (event average), and 4.3\% (IR average), and improves \(Q_{CB}\) (+0.7\% to +1.4\%), MI, and SSIM while keeping AG within 0.4\% (2.8843 vs.\ 2.8966 clean), using 129,966 active fusion parameters (vs.\ 2,951,276) and 37.9\% lower median RTX~5090 latency (550.34 vs.\ 886.22~ms). Parameter-matched simple controls remain closely competitive; independent ablations show that fixing spatial gates degrades all six metrics across every group, removing the union path harms CE, MI, and SSIM most strongly, and the weak active lattice regularizer contributes negligibly to final metrics.

---


### 114. [WorldWithin: Native 3D Scene Generation in World Space with Video Diffusion Priors](https://arxiv.org/abs/2612.16406)

**<font color=#1a73e8>作者：</font>** Zeyi Zheng, Xinyang Li, Peng Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Conventional camera-conditioned video diffusion models generate view-space video latents rather than a persistent world-space scene, requiring post-hoc lifting or reconstruction to obtain an explicit 3D asset. We present WorldWithin, a native 3D scene generator in world space with video diffusion priors. It maintains learnable scene registers alongside video tokens under shared text, image, and camera conditions. Registers interact with one another and integrate multiview video states, while directed self-attention preserves the original video path. An anchor-local decoder maps the resulting scene states to a unified 3D Gaussian scene. Joint learning of video and scene states first uses structured initialization to establish register-to-scene correspondence, then refines geometry and appearance through novel-view differentiable rendering with depth regularization. Scene distillation with video diffusion scoring then reduces the joint video and scene generator to four sampling steps. The video diffusion scorer supplies distribution-matching signals to both direct video latents and latents rendered from the generated 3DGS. WorldWithin achieves strong 3D and photometric consistency for both T2V and I2V, including on single-image-conditioned WorldScore-Static, while producing a scene that can be repeatedly rendered along new camera trajectories.

---


### 115. [PrimateBench: A Multi-Species Video Benchmark for Fine-Grained Primate Behavior Understanding](https://arxiv.org/abs/2612.16410)

**<font color=#1a73e8>作者：</font>** Risa Shinoda, Yumi Yamanashi, Nakamasa Inoue 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Primate studies are important for understanding cognitive evolution. Studying their complex behavior is time-consuming; therefore, automating their behavior understanding is an emerging need. Yet existing primate behavior benchmarks often focus on a single species, making it difficult to evaluate whether visual models learn behavior representations that generalize across species. Here, we introduce PrimateBench, a large-scale video benchmark for fine-grained behavior understanding across seven primate species: rhesus macaques, slow lorises, capuchins, gorillas, mandrills, ring-tailed lemurs, and chimpanzees. PrimateBench contains dense individual-level spatial and temporal annotations with bounding boxes, tracking, and 39 action categories annotated by primate researchers. The dataset contains over 10 hours of video, 1.16 million bounding boxes, and 7,803 behavior segments. The benchmark captures a long-tailed behavioral vocabulary, including locomotion, feeding, social interaction, self-directed behavior, and species-specific behaviors, while preserving naturally co-occurring behaviors through multi-label annotations. We establish benchmarks for primate detection, multi-animal tracking, multi-label behavior classification, and spatiotemporal behavior detection, and further study cross-species generalization on shared behaviors. Transfer from a single source species is asymmetric and behavior-dependent. In contrast, a model trained on six species matches, on average, species-specific training on the held-out species, and joint training on all seven species improves fine-grained mAP by 5.6 points, demonstrating the benefits of multi-species training. PrimateBench supports fine-grained, generalizable primate behavior understanding across diverse species and environments. Project page: this https URL

---


### 116. [Generation Has Its Place: Coordinating Regional Refinement and Generation for Scalable Video Streaming](https://arxiv.org/abs/2612.16412)

**<font color=#1a73e8>作者：</font>** Zehao Cao, Zelin Huang, Zhan Ma 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> At low bitrates, distortion-oriented codecs often lose texture, while generative codecs improve perceptual quality but may alter source content and require substantial computation. Different regions within a frame have different reconstruction needs, motivating regional control to improve visual quality as well as preserving important video information. We present CoRRG (Coordinating Regional Refinement and Generation), a scalable video streaming framework that combines coded refinement and generation on a shared base stream. A cooperative sender-receiver design enables regional control without separately transmitting generation decisions. The method also reduces artifacts at regional boundaries and can adapt to different bandwidth and receiver resource limits. In our experiments, CoRRG reduces FVD by 52.0% to 65.6% on different datasets compared to the state-of-the-art method. The code is available at this https URL

---


### 117. [Activity Recognition Using Multimodal Data and Artificial Intelligence: Application to the Detection of the Impact Moment in Human Falls](https://arxiv.org/abs/2612.16417)

**<font color=#1a73e8>作者：</font>** Tresor Y. Koffi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Global demographic aging is accompanied by a significant increase in falls among elderly people, the second leading cause of accidental death in this population. This thesis proposes innovative approaches for precise detection of the impact moment during falls, focusing on identifying the exact instant of ground contact to reduce false alarms and optimize emergency response. Our first contribution establishes a robust baseline using classical machine learning techniques with careful selection of discriminant inertial variables, achieving 99.5% accuracy. The second contribution improves the UP-Fall dataset and constructs a new 3D skeletal dataset with precise impact annotations, publicly available via Zenodo. The third contribution presents a hybrid STGCN-GRU-BiLSTM architecture for enhanced spatio-temporal modeling of 3D skeletal data. Our major contribution, Hypergraph-Mamba, integrates hypergraphs with selective state-space models, capturing higher-order relationships efficiently. Its lightweight variant, DistillH-Mamba, preserves essential spatio-temporal knowledge while reducing inference time by 73.8%, enabling deployment on embedded devices. Experimental validations on multiple datasets demonstrate the robustness and generalization of our approaches, providing accurate, efficient, and deployable systems for medical surveillance and fall management in elderly care.

---


### 118. [Bayesian Optimization for Tea Brewing](https://arxiv.org/abs/2612.16419)

**<font color=#1a73e8>作者：</font>** Yuhao Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Bayesian optimization (BO) is often encountered either through theoretical treatments or through applications in scientifically specialized domains. This work provides an accessible, end-to-end introduction to experimental BO through a more familiar problem of finding one evaluator's preferred black-tea recipe. A Gaussian-process surrogate and an exploration-modified lower confidence bound acquisition function guided a real sequence of tasting experiments. The design space was expanded progressively from steeping time, to steeping time and sugar, and finally to steeping time, sugar, and milk. The best measured recipe used a steeping time of 332 s, 13 g of sugar, and 44 ml of milk. By presenting the complete workflow within an experimentally familiar setting, this study provides a practical reference for experimentalists considering BO for their own applications. At its current state this work should be regarded as a single-evaluator tutorial and proof of concept rather than a generalized sensory study or a systematic comparison of optimization strategies.

---


### 119. [Casual Exo2Ego: From Third-Person Recordings to First-Person Videos](https://arxiv.org/abs/2612.16424)

**<font color=#1a73e8>作者：</font>** Meng-Li Shih, Yu-Hsuan Yeh, Yu-Lun Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating a first-person video from a casual third-person recording requires showing the same activity from a very different viewpoint. This task becomes especially challenging when the recording camera moves. To address this challenge, we introduce Casual Exo2Ego, a framework that generates egocentric video from a single monocular exocentric video. Our method combines reconstructed scene geometry, human motion, and camera cues to guide a pretrained video generator. To support diverse activities and camera motion, we train the model on real and synthetic data covering recordings from both static and moving cameras. Quantitative evaluations on Ego-Exo4D and Nymeria show that our method improves visual fidelity and video quality over existing methods. Additionally, qualitative results on DAVIS demonstrate the method's effectiveness on casual, in-the-wild recordings.

---


### 120. [Towards Robust Continual Learning with Semantic-Gradient Coherence](https://arxiv.org/abs/2612.16430)

**<font color=#1a73e8>作者：</font>** Zijie Zhou, Wanxing Zhu, Wangshu Ma 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual learning methods typically assume clean training streams, an assumption that breaks down in open-world deployments where adversaries can inject poisoned samples into sequentially arriving tasks and such a setting is called Continual Learning under Data Poisoning (CLDP). This forces the model to simultaneously resist malicious supervision signals and mitigate catastrophic forgetting. Although the recent parameter-efficient adaptation methods based on Low-Rank Adaptation (LoRA) have achieved excellent performance in continual learning, they fail to deal with CLDP due to the lack of the robust mechanism. Therefore, we propose a LoRA-based dynamically expandable framework that tackles malicious supervision signals and mitigates forgetting within a CLDP paradigm. At its core, Dual-View Poison Sample Credibility Estimation (DVPSCE) performs prototype discovery on the hyperspherical feature manifold induced by a frozen pretrained vision transformer, combining label-consistency and semantic nearest-prototype confidence to produce reliable credibility estimates even when observed labels are corrupted. Building on these estimates, we introduce a Gradient-Coherent Sample Recovery and Optimization (GCSRO) that measures the alignment between sample-induced gradients and class-prototype gradients to recover informative supervision signals from suspicious samples, which are then incorporated via adaptive reliability weighting. The empirical results demonstrate that our approach achieves the state-of-the-art performance with substantially smaller degradation.

---


### 121. [Screenshot or Text Memory for GUI Agents? Public Benchmarks Almost Never Test When Pixels Matter](https://arxiv.org/abs/2612.16433)

**<font color=#1a73e8>作者：</font>** Jiaxuan Luo, Xiangxi Shi, Yingxin Jia 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Public graphical user interface (GUI) agent benchmarks almost never test pixel memory, remembering how a visual item looked once off screen, so scores cannot tell when costly screenshots beat text. A task tests pixel memory only when a visual item cannot be reopened and no text recorded at the time suffices. Auditing 5,152 tasks across 14 benchmarks, we find that every visual item outside MemU-Bench can be reopened; even within MemU-Bench, none of its five unrecoverable visual tasks keeps a pixel advantage over frontier task-blind captions. Still, a published screenshot memory (DualMem) beats captions on AndroTMem. We show this gain reflects trajectory context rather than item pixels, with annotated earlier screens adding nothing over nearby steps. By contrast, on our paired suite of unrecoverable visual items, drawn or photographed, screenshots far outscore optical character recognition (OCR) and unrelated screens, and DualMem's retrieved screenshots overtake captions on visual items. Task-blind captions fail on subtle differences unless frontier models list measurable attributes, and once the source screen shows 12 products, even detailed frontier captions costing more tokens than the screenshot trail it by about 20 points for frontier and open readers alike. The lead over OCR holds for live agents in an Android emulator. Testing pixel memory requires unrecoverable visual items on realistically dense screens, revealed as relevant only off screen, with OCR, attribute-listing caption, and neighbour controls.

---


### 122. [Cross-Path Sub-Hierarchy Decoding with Negative Supervision for Hierarchical Text Classification](https://arxiv.org/abs/2612.16435)

**<font color=#1a73e8>作者：</font>** SangHun Im, Suyeon Cho, Gibaeg Kim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hierarchical Text Classification (HTC) assigns documents to labels organized in a tree- or DAG-structured hierarchy. Recent sub-hierarchy generation approaches improve scalability by operating on document-specific sub-hierarchies, but ancestor-only designs restrict cross-path interaction, confine training to positive-only supervision, and prevent contrastive learning with hierarchy-grounded negatives. We propose HiCroN, a scalable hierarchy decoder that relaxes this design through a cross-path mask, curriculum negative sampling with positive path masking, and a dual-space structural contrastive objective. Experiments on three HTC benchmarks show that HiCroN achieves strong performance among the compared methods under both encoder-decoder and decoder-only settings.

---


### 123. [Generative Search Steps for Black-Box Optimization](https://arxiv.org/abs/2612.16449)

**<font color=#1a73e8>作者：</font>** Jin-Mao Jia, Bing-Chuan Wang, Zhi Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative modeling has shown promise in black-box optimization by learning distributions over promising solutions from past evaluations. However, a fundamental task in many optimization methods is to construct effective search steps that determine in which direction and how far to move from a given point. By modeling solution distributions directly, existing generative methods often leave search steps implicit and underutilize the improvement relationships among previously evaluated solutions. To better align generative modeling with the optimization process, we propose Generative Search Steps (GenStep), a novel framework that directly models the conditional distribution of search steps given a starting point. By extracting displacements from inferior to superior solutions in the evaluation archive, GenStep exploits historical improvement relations and learns to generate diverse search steps via conditional flow matching. To complete the optimization framework, we further propose a feedback-driven mechanism for adaptive starting-point sampling and adopt acquisition-guided candidate selection. GenStep achieves the lowest mean final objective value on all 12 synthetic and 6 real-world tasks, outperforming the best baseline by over 50% on 13 tasks. It also reduces mean wall-clock time by 36.4%--67.4% against the fastest generative baseline on three representative tasks.

---


### 124. [Transfer Learning of Plasma Dynamics Models across Tokamaks via Explicit-Latent Representations](https://arxiv.org/abs/2612.16452)

**<font color=#1a73e8>作者：</font>** Shenxinkai Zheng, Niannian Wu, Qianyun Dong 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data-driven dynamical models are vital for predicting coupled plasma-actuator evolution and enabling model-based magnetic control in tokamaks. However, training multi-step models from scratch requires extensive discharges, and cross-tokamak transfer is hindered by heterogeneous coil configurations and distinct plasma response time scales. Here, we develop a modular explicit-latent predictive architecture inspired by the Joint-Embedding Predictive Architecture (JEPA) for cross-tokamak plasma dynamics modeling and trajectory planning. The model retains eight core plasma equilibrium and shaping observables in explicit physical coordinates while mapping variable-channel coil currents and voltages into fixed-dimensional latent spaces via token-based encoders. By jointly supervising next-step physical states and exponential moving average coil-current representations, it achieves stable autoregressive rollouts over extended horizons without reconstructing high-dimensional actuator signals. Pretraining on 1,022 discharges from the conventional tokamak HL-3 (17 channels) and adapting to the spherical tokamak EXL-50U (11 channels), transferring only the shared actuator encoders while relearning transition dynamics achieves consistent positive transfer across all eight observables at the 500 ms horizon. Adapted with just 10 target discharges, encoder-only transfer matches training from scratch on the full 207-discharge pool and consistently surpasses it from 20 discharges onward. Finally, integrating an ensemble of adapted models into an uncertainty-aware, retrieval-based model predictive control framework enables radial position regulation on EXL-50U, with 200 ms open-loop replay in a nonlinear free-boundary equilibrium solver confirming concurrent preservation of the 500 kA plasma current flat-top and global shaping equilibrium.

---


### 125. [Descript: Creating and Composing Reusable Image-Based Palettes from Hand-Crafted Material](https://arxiv.org/abs/2612.16453)

**<font color=#1a73e8>作者：</font>** Theo Jaunet, Romain Vuillemot  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Descript is an authoring environment for building reusable palettes of image-based marks and composing them into anchored glyphs that represent multidimensional data. Authors extract and refine these marks from hand-crafted material, such as sketches, paintings, and illustrations, and reuse them as editable, data-bound components, entering and revisiting this workflow through four authoring paths: material-, palette-, data-, or design-first. We report a formative study with five designers combining a guided task and an open-ended activity, alongside a gallery of their creations. Participants appropriated these authoring paths to support their design strategies, adapting visual vocabularies to express personal interpretations of their data, while encountering challenges in material preparation, composition, and scaling to larger datasets. We discuss implications for supporting flexible authoring, reuse across tools and projects, and the provenance of reused visual material.

---


### 126. [GRAND: Reframing and Mitigating Domain Shift from a Role-and-Normality Perspective for Generalist Graph Anomaly Detection](https://arxiv.org/abs/2612.16458)

**<font color=#1a73e8>作者：</font>** Haoran Dan, Junjun Pan, Yue Tan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generalist Graph Anomaly Detection (GAD) aims to train a single one-for-all detector that can be directly deployed on diverse unseen graphs without dataset-specific retraining or fine-tuning. To improve cross-domain generalizability, existing methods primarily characterize domain-level shifts in attributes and structure, while overlooking entity-level shifts that more directly govern anomaly detection. To address this limitation, we reframe cross-domain shift from a role-and-normality perspective through two entity-level dimensions: entity role shift and normality manifold shift, which respectively govern the contextual priors and normality references underlying anomaly detection. Guided by this perspective, we propose Generalist GAD with Role-Prior And Normality-Reference Debiasing (GRAND), a backbone-agnostic framework that unifies source-domain debiasing and target-domain calibration. To improve cross-domain generalization, GRAND introduces Entity Role-Invariant Learning and Normality Manifold-Invariant Learning to mitigate role-prior and normality-reference biases in pretrained anomaly knowledge, respectively. Furthermore, when a few labeled normal nodes are available, Few-Shot Domain Shift Calibration estimates the target-domain normality shift and calibrates the prototype manifold without updating the pretrained model parameters. Extensive experiments on eight real-world datasets demonstrate that GRAND not only significantly outperforms competing methods, but also consistently improves the cross-domain generalizability of existing generalist GAD backbones when integrated with them.

---


### 127. [SAFE-GAD: Camouflage-Aware Graph Anomaly Detection with Spatial-Spectral Representation Learning and Frequency-Gated Scoring](https://arxiv.org/abs/2612.16459)

**<font color=#1a73e8>作者：</font>** Enguang Zuo, Lei Song, Yue Tan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph Anomaly Detection (GAD) plays an important role in various domains, such as e-commerce, social media security, and financial fraud detection. However, existing GAD methods are often misled by the camouflage behavior whereby anomalous nodes establish connections with similar benign entities to blend into normal communities. Such behavior can bias representation learning by smoothing anomalous nodes toward normal ones, making anomaly scoring less discriminative and unreliable. To address this issue, we propose a Spatial-spectral And Frequency-gated lEarning framework for camouflage-aware Graph Anomaly Detection (SAFE-GAD) to learn camouflage-resistant node representations and derive reliable anomaly scores. Specifically, to learn camouflage-resistant node representations, SAFE-GAD introduces a spatial-spectral debiased representation learning module to capture both community semantics and local heterogeneity, together with well-crafted loss functions to provide fine-grained supervision. Furthermore, to increase the reliability of anomaly scoring, a discrepancy-aware frequency-gated scoring module is developed to adaptively fuse low- and high-frequency signals. Experiments on multiple datasets show the superior performance of SAFE-GAD in terms of effectiveness, efficiency, and robustness.

---


### 128. [Accurate Rounding Needn't Be Slow: FastRound for Post-Training Quantization of Vision Transformers](https://arxiv.org/abs/2612.16476)

**<font color=#1a73e8>作者：</font>** Le Su, Zhi Jin  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Rounding-based reconstruction methods achieve state-of-the-art accuracy in low-bit Post-Training Quantization (PTQ) of Vision Transformers (ViTs). However, these methods typically rely on AdaRound-style optimization with 20k iterations, resulting in reconstruction times of 52.0--282.0 mins per ViT on average. This cost further recurs across bit-widths, hardware platforms, and model updates. We propose FastRound, which replaces AdaRound-style optimization in existing reconstruction frameworks with sign-based rounding optimization, reducing the number of iterations by 20x. However, under this reduced iteration budget, the rounding variables struggle to find suitable integer codes when the quantization scale is shared within each output channel. We therefore propose Absorption-Aware Rank-1 Scale Learning (ARSL), which factorizes element-wise weight scales into input- and output-channel factors. The former is absorbed into the activations to retain Integer General Matrix Multiplication (INT-GEMM) execution, and both factors are learned along the absorbed path. To reduce the memory-bound overhead around INT-GEMM, we further develop a dedicated 4-bit GEMM kernel with fused epilogues and shared-memory scale broadcasting. Integrated into up to six reconstruction frameworks, FastRound accelerates reconstruction by 13.5--21.3x on ImageNet and 6.8--18.9x on COCO while maintaining comparable accuracy. Moreover, the designed kernel achieves an average speedup of 7.64x over 32-bit floating-point (FP32) inference. The code will be made available upon publication.

---


### 129. [ResWAM: Causal Tracing and Restoring of Action Errors in Adversarial World Action Models](https://arxiv.org/abs/2612.16481)

**<font color=#1a73e8>作者：</font>** Siyi Tang, Lei Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Efficient World Action Models (WAMs) generate robot actions from predictive representations without explicitly generating future video during inference, yet remain vulnerable to human imperceptible visual perturbations. Prior work reveals such vulnerability, but it remains unclear how attack-induced internal changes lead to action prediction errors. To bridge this gap, we propose ResWAM, a causal tracing method that tends to unveil the internal changes in efficient WAMs caused by adversarial attack. Specifically, we identify and locate key internal states through causal interventions, and restore the states via the proposed residual component analysis consisting of residual projection and residual removal. Extensive experiments show that restoring the key internal states identified by ResWAM significantly reduces action error, and removing only residual components is comparable to full restoration of these states in FastWAM and LightWAM. Closed-loop evaluation further indicates that key internal states restoration via residual components removal enable successful task execution under attacks, while a limitation is observed in the long-horizon setting, i.e., substantial action error reduction during execution do not always translate into task success. These findings provide causal insights into WAM robustness under visual adversarial perturbations.

---


### 130. [Recurrent Neural Network Architectures for Predicting Microstructure Evolution in Laser-Based Additive Manufacturing](https://arxiv.org/abs/2612.16487)

**<font color=#1a73e8>作者：</font>** Mads Sørensen, Eva Fasting Narvestad, Sebastián Basterrech 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modeling the microstructure evolution in Additive Manufacturing (AM) processes remains challenging, computationally expensive, and difficult to scale. Nonetheless, feed-forward model based online optimization/control of the AM process, especially those deployable through edge computing, necessitates development of microstructure predictive models with a low computational time. Surrogate models based on advanced neural networks offer a potential solution. Correspondingly, we formulated the microstructure prediction problem with emphasis on the spatiotemporal characteristics of the microstructure evolution. A multi-stage framework, composed of a U-Net encoder--decoder and a recurrent convolutional architecture, is introduced to capture both the spatial and the temporal correlations. The spatiotemporal module was analyzed with two widely used networks: Convolutional LSTM (ConvLSTM) and Predictive Recurrent Neural Network (PredRNN). The models were trained on a large synthetic dataset of microstructure evolution generated through calibated multiphysics simulations of the investigated laser-based AM process. The results show good accuracy for one-step ahead prediction of microstructure evolution, indicating the application potential of recurrent convolutional architectures for microstructure evolution modeling for online process optimization/control. Overall, recurrent neural architectures can be used efficiently for this task and can contribute to the progress of AM.

---


### 131. [SHD-MEIS: When to Limit and When to Debunk an Online Rumor](https://arxiv.org/abs/2612.16489)

**<font color=#1a73e8>作者：</font>** Jun Zhang, Xiao-Kun Wu, Tong Qian  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Containing an online rumor requires deciding when to limit its visibility and when to rebut it. Models that treat the discussion as one stream of messages do not show which part of it an intervention changes. This paper views the discussion as Fourier analysis views a waveform, as a weighted superposition of components, and proposes SHD-MEIS, which estimates the components and schedules interventions on them. SHD-MEIS has three parts. The spectral-Hawkes decomposition (SHD) writes the intensities of spreading and doubting messages as the response to the original post plus waves triggered by earlier messages, multiplied by a daily rhythm whose logarithm is a Fourier series, with spreading suppressed by visible doubt. On the fitted decomposition, a throttling window lowers the weights of the spreading components and a debunk post injects a wave of doubt, so containment becomes a scheduling problem under operational limits. The matrix-based evolutionary intervention scheduler (MEIS) encodes a schedule as a channel-by-time matrix, starts from a leverage map that measures when each action pays, and evolves schedules with operators that keep windows and posts intact. The schedules found act at once, follow the rhythm of attention and debunk sparingly and early. On held-out Weibo rumor cascades, MEIS approaches an exhaustive search of throttling windows at a small fraction of its evaluations and outperforms greedy, rule-based and general-purpose optimizers; given its leverage-guided start, differential evolution reaches the same level, so the leverage map carries over to other optimizers.

---


### 132. [Comparing approaches to deep learning in Fortran](https://arxiv.org/abs/2612.16490)

**<font color=#1a73e8>作者：</font>** Joseph G. Wallwork, Jack W. Atkinson, Milan Curcic 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fortran is widely used for scientific computation in domains such as computational fluid dynamics, plasma physics, nuclear engineering, and weather and climate forecasting. Due to the recent explosion in both the maturity and accessibility of deep learning techniques, scientific model developers increasingly seek to embed deep learning functionality within their models. Until recently, this has been problematic for Fortran model developers because most deep learning libraries are written in Python, meaning that they must implement language inter-operation to expose this in their codes, implying a significant effort and a maintenance burden. Several solutions to this problem have arisen in the past five years, each taking different approaches, ranging from cross-language interfaces for existing tools, to pure Fortran deep learning implementations. In this paper, we conduct a comparison study between six such packages, highlighting relative strengths and weaknesses in different scenarios and demonstrating how to solve a simple problem in each framework. The aim is for this paper to guide the reader towards the package that is best suited for their particular needs and use case.

---


### 133. [DTBrain: A Seven-Faculty Cognitive Substrate, Multi-Faculty Derivation, and Self-Model Architecture for Sovereign Digital Twins](https://arxiv.org/abs/2612.16502)

**<font color=#1a73e8>作者：</font>** Kudakwashe Dube  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As Digital Twins (DTs) evolve from virtual replicas of physical assets into autonomous counterparts for sovereign people, they must reason under uncertainty while obeying strict legal, safety, and privacy boundaries. Designing a minimal cognitive core for DTs that derives structured beliefs, causal inferences, and self-awareness without conflating empirical evidence with exogenous norms remains an open problem. Current DT and cognitive-architecture literature either relies on opaque neural models lacking formal guarantees or assembles ad-hoc reasoning pipelines without proving faculty minimality, normative dominance, or self-model consistency. We introduce DTBrain, a seven-faculty cognitive framework comprising Raw Observation Sources (ROS), observations (Obs), a Knowledge Graph (KG), a Bayesian Network (BN), a Normative Reasoning Engine (NRE), Production Rules (PRE), and a Self-Model (SELF), partitioned across a Private ROS Compartment, a Public Epistemic Core, and a blind-to-ROS Shared Governance Spine. Using algebraic derivation, unclamped log-odds belief revision with temporal decay and 2-Wasserstein drift detection, and Kleene-Tarski fixed-point theory, we prove faculty minimality, generative sufficiency, and normative dominance. We formally verify twelve theorems and eleven lemmas in Lean 4 and evaluate a live engine across nine Digital Twin Query Language (DTQL) verbs on industrial (AI4I 2020), smart-home (Appliances Energy 2017), and human (Twin-2K-500) cohorts. All proofs check completely; experiments achieve a 0.1200 Brier score and 0.7994 area under the ROC curve (AUROC), deterministic NRE overrides over optimistic BN predictions, causal intervention, and HTTP 403 peer refusal, demonstrating that strict governance coexists with calibrated inference. This paper contributes a provably minimal seven-faculty DT architecture, verified proofs, and a reproducible artifact.

---


### 134. [Cheap to Adapt, Easy to Attack: Shared Adversarial Vulnerabilities Across Typed Decision Models](https://arxiv.org/abs/2612.16507)

**<font color=#1a73e8>作者：</font>** Tao Han, Haiyan Yin, Jie-Jing Shao  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Typed decision models are cheap to build: developers quickly adapt a few public backbone checkpoints and deploy them for sensitive decisions such as financial risk assessment. We show that this also makes them easy to attack. The sibling attack crafts adversarial image perturbations on a public sibling adapted from the same checkpoint as a private target. Across six held-out targets, sibling-crafted perturbations flip 55.9\% of initially correct decisions, compared with 15.4\% for the shared ancestor and 62.5\% for white-box attacks on the same targets. Layer-depth and gradient analyses reveal that this sibling advantage crystallizes at the final decision readout and siblings retain shared spatial sensitivities and aligned perturbation directions. We then propose alignment-based fusion rules on a bank of public models to improve transfer across scales. Across six held-out targets and three seeds, fusion raises the mean ASR over a single D3-9B source from 12.9\% to 27.3\% on Hateful Memes, 20.1\% to 48.7\% on FinMME, 13.6\% to 39.6\% on KIE, and 21.0\% to 52.1\% on DecisionRobust. We also evaluate the model-bank attack on two commercial APIs, including Jev. Adversarial training mitigates model-bank attacks within the training domain, whereas its effects on other domains are smaller and less consistent, underscoring the need for lineage-aware defenses for private decision models.
Keywords: AI Safety, Jev, System One Models, Adversarial Attacks, Red Teaming

---


### 135. [Flow Model Post-Training as Representation Distribution Matching](https://arxiv.org/abs/2612.16508)

**<font color=#1a73e8>作者：</font>** Lan Feng, Peter Karkus, Maximilian Igl 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Flow models are often post-trained with non-differentiable rewards. Most methods weight samples independently or move a group along one mean direction, ignoring the relations among samples. We propose FlowRDM, a unified framework that formulates flow-model post-training as representation distribution matching (RDM). It matches samples to their reward-weighted distribution in feature space, letting high-reward samples guide updates without reward gradients. In embodied control, it compares actions sampled at the same visited state. Across diverse tasks and base models in visual generation and embodied control, it matches or surpasses state-of-the-art methods. On SD3.5-Medium and FLUX.1-dev, it raises total reward by 59.7% and 14.1% over the respective base models, outperforming DiffusionART and DiffusionNFT on total reward and two reward models excluded from training. Post-trained on simulated videos alone, Cosmos3-Super and Cosmos3-Nano score 67.8 and 63.7 on Physics-IQ Verified. In closed-loop driving, it improves the base policy's distance per at-fault event by 45.5%. In humanoid motion tracking from scratch, it surpasses FPO++ and Gaussian PPO on all seven motions with 33% fewer environment steps.

---


### 136. [Observation-Rooted Digital Twins: A Formal Theory of Privacy and Decoupling](https://arxiv.org/abs/2612.16509)

**<font color=#1a73e8>作者：</font>** Kudakwashe Dube  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As Digital Twins (DTs) evolve from virtual replicas of physical assets into autonomous counterparts for sovereign people, they must reason under uncertainty while obeying strict legal, safety, and privacy boundaries. Designing a minimal cognitive core for DTs that derives structured beliefs, causal inferences, and self-awareness without conflating empirical evidence with exogenous norms remains an open problem. Current DT and cognitive-architecture literature either relies on opaque neural models lacking formal guarantees or assembles ad-hoc reasoning pipelines without proving faculty minimality, normative dominance, or self-model consistency. We introduce DTBrain, a seven-faculty cognitive framework comprising Raw Observation Sources (ROS), observations (Obs), a Knowledge Graph (KG), a Bayesian Network (BN), a Normative Reasoning Engine (NRE), Production Rules (PRE), and a Self-Model (SELF), partitioned across a Private ROS Compartment, a Public Epistemic Core, and a blind-to-ROS Shared Governance Spine. Using algebraic derivation, unclamped log-odds belief revision with temporal decay and 2-Wasserstein drift detection, and Kleene-Tarski fixed-point theory, we prove faculty minimality, generative sufficiency, and normative dominance. We formally verify twelve theorems and eleven lemmas in Lean 4 and evaluate a live engine across nine Digital Twin Query Language (DTQL) verbs on industrial (AI4I 2020), smart-home (Appliances Energy 2017), and human (Twin-2K-500) cohorts. All proofs check completely; experiments achieve a 0.1200 Brier score and 0.7994 area under the ROC curve (AUROC), deterministic NRE overrides over optimistic BN predictions, causal intervention, and HTTP 403 peer refusal, demonstrating that strict governance coexists with calibrated inference. This paper contributes a provably minimal seven-faculty DT architecture, verified proofs, and a reproducible artifact.

---


### 137. [Frame-Count Bias in Frame-Level Explanations of Video Models](https://arxiv.org/abs/2612.16523)

**<font color=#1a73e8>作者：</font>** Lahiru Nuwan Wijayasingha  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Frame-level attribution methods explain a video classifier by giving each frame a score meant to show how much the prediction depends on that frame. But a video often shows the same evidence in many frames, for example in a still shot. Frame scores can then depend on how many frames show the evidence, not only on the model. We call this frame-count bias. Its common form is dilution: when evidence is shown in more frames, each frame's score falls, although the model depends on the evidence as much as before. For Shapley values and other methods whose scores add up to a fixed total, some dilution follows from their definition. We measure its size in practice, and whether other methods also dilute. When we repeat frames on five video classifiers, all six attribution methods we test dilute in every case but one, and control clips show that the repetition causes this for most of them. In natural videos on V-JEPA2, the more important of two parts is ranked lower in 42% of comparisons when it is the longer part, but in only 25% when both parts are equally long. As a remedy, we score groups of similar frames, found automatically with DINOv2. On four of the five models, this removes most of the dilution and needs fewer model evaluations; splitting the clip into equal blocks of frames does not. On the fifth model, repeating evidence makes the model depend on it more, but group scores rise less than this dependence.

---


### 138. [Do Concept Bottlenecks See What They Say? Auditing Concept Faithfulness Beyond Accuracy](https://arxiv.org/abs/2612.16532)

**<font color=#1a73e8>作者：</font>** Di Yan, Qiang Huang, Delong Zhao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Concept Bottleneck Models (CBMs) route predictions through human-readable concepts, allowing users to inspect and correct a classifier's decisions. Progress, however, is judged mainly by classification accuracy, leaving how faithfully concept responses track their named visual evidence less systematically evaluated. We present CBMBench, which compares 16 CBMs and 2 predictive references across 18 datasets spanning three annotation levels. Using CLIP ViT-L/14, we assess predictive utility and trace the scalar responses used for classification to evaluate concept-label agreement, visual evidence, and downstream use. Spatial evaluation spans five region-annotated datasets, including our new North American Birds (NAB) dataset with 1,400,771 automatically generated masks for 3,580 visual concepts across 200,039 images of 659 species. Area-Calibrated Relevance Concentration (ACRC) compares a named region's share of attribution and image area. Concept Erasure Specificity (CES) measures how far the target-erased response falls below the mean for matched same-image control erasures, relative to control variability. Extensive experiments show that mask-supervised CBMs lead in localization and erasure specificity on all five region-annotated datasets. For models trained on per-image concept targets, control erasure lowers responses nearly as often as target erasure. Attribution can highlight the named region even when erasing matched controls suppresses the response more strongly. Accurate CBMs can assign little attribution to named regions, and selecting models by accuracy alone can weaken concept-label agreement. These findings inform recommendations for choosing CBMs by available supervision and intended use, training and selecting concept layers, and auditing visual evidence alongside accuracy.

---


### 139. [LEO-Gaussian: Structure-First Lagrangian-Eulerian Radiative Gaussian Splatting for Continuous-Time Tomographic Reconstruction](https://arxiv.org/abs/2612.16541)

**<font color=#1a73e8>作者：</font>** Kaiyu Guo, Liang Zhao, Biao Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic tomographic reconstruction from sparse projections is highly ill-posed: expressive deformation fields can match measurements while drifting anatomically over time. We propose LEO-Gaussian, a structure-first Lagrangian-Eulerian radiative Gaussian model that allocates center correction and localized covariance residuals through channel-wise splitting. Rather than introducing anchors or factorized fields as new components, our contribution is a channel-semantic allocation for sparse projection inversion: center corrections are weighted toward a low-rank anchor scaffold, while a dense Eulerian field retains complementary log-scale strain and conservative rotation updates. Controlled experiments attribute accuracy primarily to this weighting and anchors primarily to coherent optimization and efficiency. A local Jacobian analysis motivates suppressing redundant transport and stiff rotation. Across public 4D CT benchmarks, LEO-Gaussian improves fidelity, temporal coherence, and runtime over strong neural-field and radiative-Gaussian baselines. Held-out-view, multi-case HFEN/TRE/ROI, noise/jitter, initialization, and real biplane studies further demonstrate local anatomical fidelity, robustness, and reliable unseen-view prediction under clinically practical acquisition constraints. Code is available at this https URL.

---


### 140. [Windows Malware Analysis with Incomplete Evidence: Classifier Transfer Across Binaries, Sandbox Reports and Network Captures](https://arxiv.org/abs/2612.16544)

**<font color=#1a73e8>作者：</font>** ElMouatez Billah Karbab  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Malware evidence comes in three parts: the binary file, the behaviour report of a sandbox, and the network traffic (pcap) that the sandbox records. Most detectors use only one of these views, and benign samples are mostly available as binaries only. We map the three views into one shared embedding space, so that a model trained on one view works on the other views. One encoder maps each view, written as text, to a vector. The training puts the three views of a sample close together, puts samples of the same family close together across views, and keeps benign binaries in a region apart from malware. We compare four encoder families: dense, learned sparse, fixed sparse with generalized canonical correlation analysis, and a dense sparse hybrid. We evaluate on 29,654 samples of 40 families with all three views and on 223,793 files with the binary only. A detector trained only on binaries flags 99.6% of malware behaviour reports. A family classifier trained on binaries labels behaviour reports with a micro F1 of 0.920 with the hybrid encoder; the dense encoder gives 0.894 after our training and 0.035 before it. Many sandbox pcaps hold only background traffic; a coverage rule finds them and uses the other views instead. For binaries, a separate static detector raises the F1 to 0.990 at a 1% false-positive threshold. The space also flags unseen families with an AUROC of 0.974. The code, data and models are public and fully reproduce the results: this https URL.

---


### 141. [SoK: Shadow IT, Shadow AI, and the Shift from Artefact-Centred to Execution-Path Assurance](https://arxiv.org/abs/2612.16546)

**<font color=#1a73e8>作者：</font>** Tooba Aamir, Mohan Baruwal Chhetri, Marthie Grobler 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Shadow AI is often characterised as an extension of Shadow IT, yet it remains unclear whether the assumptions, risks, and governance controls developed for Shadow IT adequately apply to the unauthorised use of generative and agentic AI systems. This paper presents a Systematisation of Knowledge comparing Shadow IT and Shadow AI across organisational, security, and governance literature. Our synthesis shows substantial continuity in the drivers of shadow use and in security and governance concerns, meaning traditional Shadow IT controls, including service discovery, identity management, data protection, supplier review, and sanctioned alternatives, remain largely applicable. However, we find that for some Shadow AI uses, service- or artefact-level visibility provides only partial assurance because security and governance properties depend on the capabilities, permissions, connections, context, outputs, and actions realised in a use. We therefore introduce the \textit{AI-use instance} as the primary unit of analysis and propose an \textit{execution-path assurance framework} for tracing how an AI use acquires capability, accesses resources, exercises privilege, and influences downstream actions. This perspective helps security, risk, and governance teams distinguish where established controls suffice and where additional execution-path visibility is required. Finally, we highlight open questions concerning how AI-use instances can be monitored, assured, and governed, particularly how organisations can achieve sufficient execution-path visibility to assess consequential AI activity without disproportionate monitoring or privacy intrusion.

---


### 142. [RayCal: Calibrating Generic Ray Models for Any Camera from Video in the Wild](https://arxiv.org/abs/2612.16551)

**<font color=#1a73e8>作者：</font>** Mukai Yu, Xiang Fei, Anton Wietzke 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present RayCal, a target-free calibration framework that recovers any central camera's ray map from tens of video frames without restricting the camera motion. Instead of a parametric lens model, the ray map is a continuous pixel-to-ray mapping that accommodates arbitrary smooth, invertible distortion. RayCal jointly optimizes the ray map, camera poses, and 3D landmarks from pretrained dense correspondences. Such matchers degrade under strong distortion, yet removing the distortion requires the calibration itself. Our key insight is that tracking and calibration can improve each other from an imperfect start: Progressive Retracking resamples the video through the current ray map into less distorted pinhole views, where the matcher tracks more accurately, and the new tracks in turn refine the ray map. Within the optimization, Iterative Track Admission likewise re-tests previously rejected tracks as the geometry improves. We also provide support maps that show where the calibration is well constrained and where more observations would help. Across various cameras, including pinhole, fisheye, panoramic, and catadioptric cameras under highly complex distortion, RayCal reaches mean angular errors as low as $0.02^\circ$ and reduces error by up to an order of magnitude over state-of-the-art baselines.

---


### 143. [When Detection Windows Matter: Adversarial Robustness Against Network Intrusions](https://arxiv.org/abs/2612.16552)

**<font color=#1a73e8>作者：</font>** Michael Kevin Ntako Koungni, Domenico Siracusa, Roberto Doriguzzi-Corin  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Time-window-based detection is a practical approach to deploying Machine Learning (ML)-based Network Intrusion Detection Systems (NIDSs) in real-world networks, enabling timely detection decisions based on continuously observed traffic rather than requiring complete traffic flows. However, since each decision relies only on the traffic observed within a limited time interval, the NIDS operates with a partial view of the underlying network communication, raising important challenges for assessing its robustness against adversarial attacks. The detection window determines how much traffic information is available to the NIDS when making a decision, and its duration typically involves a trade-off between detection performance and detection delay. However, how detection window length affects adversarial robustness remains largely unexplored. In this paper, we assess the robustness of time-window-based NIDSs against realistic problem-space adversarial perturbations, including packet delay, jitter, packet loss, packet corruption, and packet duplication. Experiments on eight different network attacks show that shorter detection windows generally offer greater resilience to adversarial perturbations. We demonstrate that adversarial training substantially improves resilience, reducing the evasion rate by more than 50%. These results highlight the importance of detection window length and training configuration in designing resilient time-window-based NIDSs.

---


### 144. [AgeSafer: Aligning Interests and Age-appropriate Regulation in Child-oriented Trustworthy Recommendation Systems](https://arxiv.org/abs/2612.16555)

**<font color=#1a73e8>作者：</font>** Jianrui Hui, Zhi Cai, Chao Guo 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> With recommendation systems on various platforms attracting an increasingly young user base, aligning user interests with age-appropriate regulation has become critical. However, existing approaches mainly devise filtering strategies for high-risk items, rather than leveraging prior knowledge to sufficiently explore user preferences for un-interacted items, leaving a gap between user interests and age-appropriate regulation. To address this issue, we propose AgeSafer, a novel model-agnostic framework for age-aware safe recommendation via age-appropriate regulation-guided data augmentation. Specifically, AgeSafer constructs an age-aware user profile from recent interactions and retrieves relevant safety rules based on the user's age, preference cues, and candidate-item risks. Furthermore, a pseudo-sample generator is trained using this prior knowledge to jointly evaluate preference relevance and age appropriateness for un-interacted user-item pairs, generating augmentation candidates for training recommendation backbones. Meanwhile, a bounded gating mechanism adaptively combines accuracy-oriented predictions from the backbone with safety-oriented predictions from the backbone augmented with the generated un-interacted user-item pairs. Extensive experiments on two real-world datasets demonstrate that AgeSafer consistently reduces exposure to age-inappropriate items across different backbones while maintaining recommendation accuracy.

---


### 145. [HandsInMotion: Anatomy-Guided Diffusion for Text- and Body-Conditioned 3D Hand Motion Synthesis](https://arxiv.org/abs/2612.16585)

**<font color=#1a73e8>作者：</font>** Omar Ikne, Hazem Wannous, Benjamin Allaert  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Synthesizing expressive and anatomically plausible hand motion from natural language remains challenging due to limited hand-centric motion data and the lack of anatomical priors in generative models. We present HandsInMotion, a motion capture dataset for text- and body-conditioned bimanual gesture synthesis, comprising 6,610 sequences from 30 subjects captured at 120 Hz across 84 everyday gestures. It provides whole-body context, sequence-level descriptions, and fine-grained frame-level annotations of finger articulation and hand configuration. Building on this resource, we introduce an anatomy-guided diffusion framework that incorporates parent-child relationships, joint-angle limits, and bone-length consistency directly into the noisy training states through a timestep-dependent anatomical projection, avoiding post-hoc correction. Extensive experiments demonstrate improved anatomical consistency while maintaining strong text-motion alignment.

---


### 146. [TesserOn: Synchronized Multi-View Video Virtual Try-On from a Single Video](https://arxiv.org/abs/2612.16588)

**<font color=#1a73e8>作者：</font>** Xiangyu Sai, Loc-Phat Truong, Hugo Bertiche 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Judging a garment means seeing it on a moving person from every side. Current virtual try-on (VTON) delivers only part of this: video VTON is tied to the camera that filmed the person, multi-view VTON is frozen in time, and chaining the two lets the errors of the first stage spread to every generated view. We present TesserOn, which generates synchronized multi-view try-on videos from a monocular video, a garment image, and view-specific body conditions with one unified network. TesserOn tiles the views of a time instant on a canvas and stacks canvases along time, so that editing the garment in the observed view and synthesizing the unobserved views become a single inpainting problem, solved by a pretrained image DiT without new view or temporal layers. NCS-PosMap, a new dense body representation, combines invariant anatomical colours with view-dependent normal shading to condition generation and guide correspondence routing in Structured Cross-View Attention (SCVA), without requiring camera parameters as network inputs. A role-conditioned training scheme with noise-perturbed context enables the network to autoregressively extend its outputs across time and viewpoints spanning $360^\circ$. Area-weighted flow matching up-weights supervision on the regions to be generated. As a video VTON model on our ViViD test subset, TesserOn lowers FVD from 74.6 to 47.0 and LPIPS from 0.063 to 0.038 against the best competing result for each metric; on MV-Fashion, the complete TesserOn reduces paired novel-view FVD from 456.0 to 29.7 and LPIPS from 0.112 to 0.055 against a retrained Eevee + MV-Adapter cascade, evaluated across nine generated viewpoints. Code is available at: this https URL

---


### 147. [CS-LoRA: Gradient-Guided Channel Aggregation and Sparse Output Mapping for Low-Rank Adaptation](https://arxiv.org/abs/2612.16596)

**<font color=#1a73e8>作者：</font>** Jinglun Yu, Yihao Ouyang, Yichen Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Low-rank adaptation (LoRA) is widely used for parameter-efficient fine-tuning of foundation models. Existing variants primarily improve efficiency through factor freezing, parameter sharing, or rank-level allocation, yet still rely on dense, unstructured input projections and output mappings. We observe two phenomena: input channels with similar update patterns exhibit stable relationships, whereas input-output dependency energy is concentrated in a small subset of output interactions. Motivated by these phenomena, we propose Channel-Structured Interaction LoRA (CS-LoRA), a structured adaptation framework that reorganizes low-rank updates through input aggregation and output selection. Using a calibration set, CS-LoRA extracts task-gradient signatures for input channels and groups channels with similar update patterns into shared rank slots. To mitigate the representational constraint imposed by mutually exclusive assignment, it further introduces overlapping channel assignment, which allows each input channel to connect to multiple rank slots through normalized weights. Row-energy normalization is subsequently applied to balance the activation scales across slots. On the output side, CS-LoRA estimates the importance of individual output-mapping parameters during a dense warm-up phase and selectively removes low-contribution entries. Across 42 experiments spanning GLUE-based language understanding, mathematical and commonsense reasoning, and ViT-based image classification, CS-LoRA reduces the number of trainable parameters by 74.7%-83.3% relative to standard LoRA while consistently outperforming it, achieving average-score improvements of 0.16-0.67 percentage points across the evaluated language, reasoning, mathematical, and vision benchmarks. The code is available at this https URL.

---


### 148. [SAFE: Enhancing Time Series Anomaly Detection with Spectral-Anchor Guided Flow Matching](https://arxiv.org/abs/2612.16613)

**<font color=#1a73e8>作者：</font>** Yuxuan Li, Shengnan Tang, Chao Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While reconstruction-based methods dominate time series anomaly detection, their reliance on deterministic reconstruction often couples spectral-anchor regularities and irregular temporal fluctuations within the same reconstruction model, failing to sufficiently account for their distinct structural properties and dynamic this http URL address this, we propose SAFE (Spectral-Anchor guided Flow matching Enhancement), a plug-and-play enhancement framework for time series anomaly detection. SAFE reuses the original detector to reconstruct spectral anchors and extract dominant spectral semantics as conditional this http URL upon this guidance, a lightweight spectral-dynamics generation branch models spectral dynamics over frequency-enhanced temporal representations, while spectral fluctuation masking adaptively defines observation and regeneration regions. This design yields complementary anomaly evidence: the spectral-anchor branch captures deviations from spectral-anchor regularities, while the generation pathway evaluates the distributional compatibility of spectral dynamics that may be weakly exposed by deterministic reconstruction alone. Extensive experiments on TSB-AD univariate and multivariate benchmarks show that SAFE consistently improves diverse reconstruction-based backbones and achieves competitive or state-of-the-art results, demonstrating its effectiveness as a plug-and-play enhancement framework for time series anomaly detection.

---


### 149. [Failure Channel Exclusion is All Network Pruning Methods Need](https://arxiv.org/abs/2612.16624)

**<font color=#1a73e8>作者：</font>** Yuchen Liu, Feihu Huang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent research on network pruning has shown that visual models can eliminate a large number of parameters without compromising performance. However, the existing pruning methods still struggle with static channel importance assessments that fail to capture output behavior of each layer. In this paper, thus, we design a novel Failure Channel Exclusion (FCE) strategy by monitoring output of each layer for the network pruning methods to improve their performances. Specifically, we first performed an analysis of the activation outputs at each layer of the network, and then classified them into three categories: all-zero, non-zero, and mixed (zero/non-zero alternation), and finally removed components that consistently output zero, which allows removing model structure without affecting accuracy. Based on this strategy, we propose a pruning framework suitable for a variety of visual models, including convolutional neural networks (CNNs) and vision transformers (ViTs). Recently, most of existing pruning methods overlook layer-wise differences. To fill this gap, we further propose an Effective-Rank Heavy-Tail Pruning (ERHTP) method based on the heavy-tailed self-regularization theory. Without exception, our ERHTP method can also improve its performance by using our FCE strategy. Empirical results across CIFAR-10, CIFAR-100 and ImageNet show that our method maintains good accuracy at middle to high pruning rates across a variety of visual models, including VGGNets, ResNets, MobileNet-V2, and DeiTs.

---


### 150. [HESTIA: Storage-Centric Algorithm-Hardware Co-Design for Efficient Query Processing on Homomorphically Encrypted Databases](https://arxiv.org/abs/2612.16627)

**<font color=#1a73e8>作者：</font>** Mayank Kabra, Harshita Gupta, Phillip Widdowson 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Homomorphic encryption (HE) enables relational queries to run directly on an encrypted database without decryption, providing strong privacy for analytics over sensitive data. However, query processing on HE databases suffers from two key limitations. First, prior encrypted database systems fix the operand width of every column at encryption time, which forces a tradeoff between equality and range comparisons: 16-bit operands keep equality cheap but make range comparisons deep and slow, whereas small sliced digits do the opposite. Second, HE increases the database size by 100-1000x, so storage I/O dominates execution time for large encrypted scans. Processing inside a solid-state drive (SSD) avoids this transfer, but existing in-storage HE designs either cannot evaluate relational predicates or leave much of their logic idle.
We propose HESTIA, a storage-centric algorithm-hardware co-designed system for high-performance and energy-efficient relational analytics on encrypted databases. First, HESTIA lays out each wide column as small fixed-width digits before encryption, replacing one deep homomorphic comparison with several shallow ones, and merges multiple equality tests at runtime into a single test whenever its cost model predicts a gain. Second, because shallow predicates keep ciphertexts and evaluation keys small, HESTIA fits its accelerator inside the power and thermal budget of a NAND-flash-based SSD, streaming ciphertexts directly from flash and holding the active evaluation keys in on-chip SRAM.
On nine TPC-H and TPC-DS filter-aggregate queries, our software-only implementation outperforms state-of-the-art exact software by 5.9x on a CPU and 5.8x on a GPU (up to 28.7x and 57.5x). Our modeled in-SSD accelerator further outperforms the GPU by 152x and the best-performing prior ASIC with a 15.6 GB/s storage link by 1.5x on average, and reduces energy consumption by 23.6x.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-262](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
