# 📦 其他研究 | 2026年12月17日

> 本类共 **288** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-288](./part-06.md)

---

### 51. [NLS: Native Local Search for Asymmetric Routing via Learned Guidance](https://arxiv.org/abs/2612.23542)

**<font color=#1a73e8>作者：</font>** Lejun Zhou, Yi Ju, Scott Moura  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Many real-world routing settings are inherently asymmetric because travel cost depends on direction. However, high-quality local search solvers, most notably the Lin-Kernighan-Helsgaun (LKH) family, typically handle asymmetry through the Jonker-Volgenant transformation, which expands an $n$-node asymmetric instance into a $2n$-node symmetric one. The absence of a native asymmetric search framework has consequently limited most learning-guided local search research to symmetric Euclidean routing problems. We close this gap on the solver side by developing a native local search for constrained asymmetric routing that operates directly on the original $n$-node directed representation. Beyond the solver itself, we introduce a learning framework tailored to the information consumed by local search. First, row-column cross-entropy trains the model to rank expert tour edges highly among incoming and outgoing candidates, aligning the learning objective with the decisions made during the search. Second, a constraint-informative supervision pretest supports training set filtering by identifying candidate training sets whose expert tours provide meaningful supervision for learning constraint-aware guidance. To our knowledge, our method is among the first to integrate learned incoming and outgoing edge rankings into native $n$-node local search for constrained asymmetric routing. Across synthetic benchmarks and real-world instances, our learning-guided local search achieves consistent improvements over LKH's $\alpha$-nearness candidate guidance on asymmetric routing problems.

---


### 52. [Ambiguity-Aware AI Auditing: A Risk-Based Governance Framework for Psychiatric Decision Support](https://arxiv.org/abs/2612.23553)

**<font color=#1a73e8>作者：</font>** Guanghua Wang, Hongmin William Du, Zimeng Lyu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence is increasingly used to support organizational decision making, creating new challenges for governance, accountability, and oversight. Existing evaluation approaches emphasize predictive accuracy but provide limited insight into ambiguity, uncertainty, and audit risk. This study proposes an ambiguity-aware AI auditing framework that integrates multiple evidence perspectives, overlap-aware audit severity, and risk assessment mechanisms. Using psychiatric diagnosis validation as an empirical context, the results show that decision ambiguity is a major driver of audit unreliability and that risk-based auditing can effectively prioritize human review. The findings contribute to AI governance by linking ambiguity, audit risk, and oversight decisions.

---


### 53. [DELVE: Learning Model-Tool Arbitration for Medical Reasoning Localization](https://arxiv.org/abs/2612.23555)

**<font color=#1a73e8>作者：</font>** Xinyi Zeng, Cheng Tang, Pinxian Zeng 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical reasoning localization requires identifying visual evidence for implicit clinical queries. Existing multimodal agents often struggle to resolve disagreements between model predictions and specialist vision tools. We propose **DELVE** (Deliberative Evidence Localization, Verification, and Enactment), a model-tool arbitration framework that selects among **Keep**, **Refine**, **Override**, and **Abstain** based on spatial, quality, and consistency signals. We construct **DELVE-Traj** to supervise arbitration and train DELVE through Unified Deliberation Distillation and Arbitration-Aware Reinforcement Learning. We further introduce **MedArbLoc-Bench** to evaluate model-tool agreement, disagreement, tool failure, and evidence absence. DELVE improves Localization IoU from 0.430 to 0.572 over the strongest agentic segmentation baseline, achieves 0.930 Absence Accuracy on constructed evidence-absent cases, and reduces tool calls.

---


### 54. [Bridge-Duplex: Bridging Semantic and Generative Streams for Full-Duplex Speech-to-Speech Dialogue](https://arxiv.org/abs/2612.23558)

**<font color=#1a73e8>作者：</font>** Deok-Hyeon Cho, Hyung-Seok Oh, Jun-Hak Yun 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Full-duplex speech-to-speech (S2S) dialogue requires dialogue-level semantic processing to remain coordinated with continuous frame-wise generation as conversational evidence evolves. Existing systems increasingly make semantic computation explicit, but how semantic state should persist, inform ongoing generation, and be updated throughout dialogue remains underexplored. We propose Bridge-Duplex, a persistent semantic-generative dual-stream framework for full-duplex S2S dialogue. Bridge attention connects the two streams on a shared causal timeline, exposing persistent semantic memory to ongoing generation. Dialogue next-latent prediction further regularizes semantic state evolution by predicting each subsequent semantic state from the current user-system state pair and next-token evidence during training. Bridge-Duplex improves multi-turn dialogue quality and context consistency over the underlying full-duplex models. Selective bridge attention preserves most of the multi-turn semantic performance of dense bridge attention while improving inference efficiency through selective semantic memory access. Audio samples are available at this https URL

---


### 55. [Training PINNs to Model the Neutron Flux during a Reactor Transient over a 1-d Slab](https://arxiv.org/abs/2612.23560)

**<font color=#1a73e8>作者：</font>** Jacob Whitehill, Xinyan Wang, Stephen Lam  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We investigate how to apply physics informed neural networks (PINNs) to model the neutron flux over a 1-d slab during a reactor transient. In an idealized reactor scenario in which the true neutron flux $\phi$ and one-family delayed precursor $C$ can be derived analytically via a manufactured solution , we show that (1) standard PINN training, along with many variants (such as dynamically reweighted loss terms, different model sizes and designs, and gradient surgery), fails due to the neural network collapsing to a near-constant solution, even with L-BFGS post-training. Here, successful PINN training is achieved with (2) a multiplicative ansatz for $\phi$ that enforces the initial and boundary conditions by definition along with (3) decoupling the training of $\phi$ and $C$ by estimating the pre-cursor via Gaussian quadrature. Using the proposed method, the neutron flux $\phi$ was estimated with a relative error of less than $2.5\times 10^{-3}$ w.r.t.~ground-truth values. Finally, (4) we show a proof-of-concept of training a single PINN to estimate the flux over an entire family of possible flux transients and then illustrate how the inverse problem can be solved, using a small set of flux sensors to recover the specific transient and the full spatiotemporal flux field.

---


### 56. [Beyond Plausible Motion: Interaction-Feedback Optimization for Scene-Aware Human Motion Generation](https://arxiv.org/abs/2612.23561)

**<font color=#1a73e8>作者：</font>** Haohan Zhang, Xingyu Dai, Chenghao Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human-scene interaction (HSI) synthesis aims to generate natural human motion that accomplishes intended actions while respecting scene geometry. However, motions that resemble reference trajectories may still miss target surfaces, intersect surrounding objects, or accumulate errors during long-term generation. We propose SceneIFO, a scene-aware continuous motion generation framework that learns from the interaction outcomes of its own trajectories. SceneIFO combines a masked autoregressive motion prior with conditional diffusion and residual scene control to relate general motion dynamics to local geometry and interaction goals. At its core, Interaction-feedback Optimization (IFO) evaluates complete rollouts using complementary feedback on task completion, target contact, penetration, and temporal consistency. Group-relative advantages guide continuous denoising updates, while reference-policy regularization and supervised replay constrain drift from the learned motion prior. Feedback optimization is confined to training, retaining the learned sampling procedure at inference. We evaluate navigation, sitting, lying, and long-term multi-action generation across synthetic and reconstructed scenes, examining interaction quality, motion semantics, diversity, and efficiency. More visualizations are available on our project page: this https URL

---


### 57. [UniMS: Unified Bidirectional Modeling of Molecules and Mass Spectra](https://arxiv.org/abs/2612.23572)

**<font color=#1a73e8>作者：</font>** Yanting Li, Lei Wang, Wen-Cai Ye 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Identifying unknown small molecules from tandem mass spectra and predicting spectra from molecular structures are complementary tasks with conflicting representation requirements: identification benefits from robustness to changing experimental conditions, whereas simulation must capture how collision energy and ionization chemistry alter fragmentation. Existing approaches typically train separate specialist models--often chaining external formula predictors, fingerprint encoders, forward simulators, and generators--limiting information transfer between forward and inverse modeling. We introduce UniMS, a unified bidirectional model that addresses this tension via shared peak-set and molecular-graph Transformers paired with task-specific low-rank adapters. Within one checkpoint and with zero external learned predictors at inference, UniMS performs mass retrieval, formula retrieval, exact-mass forward simulation, and database-free de novo generation both with and without a known chemical formula. Its internal forward simulator closes the loop between forward and inverse modeling: the same simulator generates synthetic exact-mass training spectra for 8.9 million unlabeled molecules and verifies candidate structures at inference alongside peak-atom alignment and an embedded Set-Transformer ranker. On MassSpecGym, UniMS reaches 20.35% Top-10 known-formula and 12.90% Top-10 unknown-formula de novo accuracy, 57.44% full-test mass retrieval Hit@1, and 0.5447 Jensen-Shannon similarity on the simulation challenge, advancing retrieval, leading distribution agreement, and setting new state of the art for database-free structure elucidation. Code is available at this https URL.

---


### 58. [PivotSplat: Geometrically Accurate Feed-Forward Gaussian Splatting from Dense Views](https://arxiv.org/abs/2612.23577)

**<font color=#1a73e8>作者：</font>** Yibin Zhao, Yihan Pan, Wenli Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) has shown potential for 3D reconstruction and novel view synthesis. Feed-forward 3DGS methods avoid costly per-scene optimization. However, obtaining accurate 3DGS in a single forward pass remains challenging when facing dense unposed images. In this paper, we present \textbf{PivotSplat}, a geometrically accurate feed-forward 3DGS method designed for dense-view images. PivotSplat uses a frozen visual foundation model (VFM) as the backbone to predict per-view camera parameters, depth maps, and patch tokens, which are then unprojected into 3D tokens. A training-free, similarity-based 3D token merging strategy then aggregates redundant tokens across dense views, so that the number of Gaussian primitives scales adaptively with scene content. Merged tokens are decoded by a geometry-appearance decoupled Gaussian decoder, which injects geometry tokens into appearance decoding. With shared weights and layer-index embeddings, the decoder further supports flexible adjustment of the number of attention layers at inference time. During training, stochastic solid volume rendering enables accurate depth rendering and thus provides stronger geometric supervision. PivotSplat introduces only 112.6M trainable parameters on top of the frozen VFM and requires 60 GPU-hours for additional training. Extensive experiments on Replica, TUM, and DL3DV show that PivotSplat significantly outperforms state-of-the-art methods in RGB-D view synthesis across various numbers of inputs, while effectively controlling the number of Gaussian primitives and GPU memory consumption.

---


### 59. [AI as Additional Intelligence: A Measurable Standard for Human Augmentation](https://arxiv.org/abs/2612.23579)

**<font color=#1a73e8>作者：</font>** BM Anisuzzaman  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence can extend human intelligence, but observed performance gains need not reveal the mechanisms that produce them. We propose reading AI as Additional Intelligence and define it as a signed, human-relative quantity: the expected improvement of human-AI performance over human performance. Additional Intelligence is distinct from strict complementarity, which requires exceeding the better standalone comparator, and from feasible structural complementarity, one mechanism that can produce it. A binary requirement-assignment model separates competence, coordination feasibility and execution. We derive sharp identification bounds from paired outcomes and show how independently justified restrictions on execution reliability and standalone-failure ambiguity narrow them; without such restrictions, outcome data alone cannot establish the structural mechanism. A secondary analysis of 3,000 chess trials from 100 participants finds 16.00 percentage points of Additional Intelligence over pre-advice decisions (participant-stratified bootstrap interval: 14.13-17.93), comprising 20.63 points of corrections and 4.63 points of lost correct decisions. Final accuracy falls well below high-quality advice, but point estimates exceed both comparators when advice quality is low (one of two intervals excludes zero), so the sign of strict complementarity depends on the advice schedule. These observations illustrate the measurement distinctions rather than validate the latent model or establish causal effects. Because Additional Intelligence can be negative, the framework treats it as a standard that AI must meet rather than a property it possesses, assessed alongside risk, agency and subsequent unaided capability.

---


### 60. [Agency of Expression: Labeling of Human and AI Speakers in Online Environments](https://arxiv.org/abs/2612.23580)

**<font color=#1a73e8>作者：</font>** Gowri S. Swamy, D. Alex Hughes, Coye Cheshire  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI-mediated communication is reshaping how people interact with information online. Because perceptions of an author influence trust, belief, and information sharing, we examine how author identity affects attitudes toward misinformation text and its governance. In a preregistered survey experiment of 450 U.S. respondents, participants viewed pretested AI-generated misinformative text that was attributed either to a human or an AI author. Participants were significantly less likely to attribute agency of expression to AI authors, an effect that did not vary by age or partisanship. Regardless of author attribution, respondents generally favored free expression while also wanting author identity disclosed. However, author attribution substantially affected moderation preferences: participants were most likely to support content removal when text was labeled AI-generated and most likely to support no moderation when it was labeled human-generated. These findings highlight how perceptions of AI authors shape judgments of expression, moderation, and governance in increasingly AI-mediated information environments.

---


### 61. [RSI-Index: Large-Scale Evaluation Infrastructure for Recursive Self-Improvement](https://arxiv.org/abs/2612.23623)

**<font color=#1a73e8>作者：</font>** Kaizhi Xu, Xiaohan Wang, Yuliang Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Foundation-model agents are increasingly evaluated on long-horizon research and engineering tasks in which they must build, measure, and revise candidate solutions over hours of execution, a core ingredient of recursive self-improvement (RSI). Existing benchmarks each cover only one part of this capability and differ in software environments, hardware, budgets, and metrics, preventing direct comparison across models. We introduce RSI-Index, a living, versioned evaluation index powered by Novix-Infra, the execution infrastructure of our autonomous research platform Novix. Novix-Infra runs heterogeneous CPU and GPU task packages concurrently via composable runtime overlays and grades frozen submissions in isolated containers separate from the research workspace. Its inaugural release, RSI-Index v1.0.0, aggregates 104 long-horizon tasks from 13 benchmarks across five categories onto a difficulty-weighted 0-100 scale. Across 728 runs evaluating seven frontier models, we find that: (1) Opus 5.5 (60.89) and Sonnet 5.5 (60.75) lead a weighting-stable ranking that still masks 30-50 point divergences across individual benchmarks; (2) larger time and reasoning-effort budgets bring limited mean gains yet alter which model leads; and (3) isolated verification eliminates observed reference-answer leakage while research trajectories reveal methodological differences hidden behind tied final scores. Together, RSI-Index and Novix-Infra provide an open, continuously maintained benchmark and execution backbone for measuring frontier RSI capabilities as models and tasks evolve.

---


### 62. [Finding scientific opportunities for artificial intelligence](https://arxiv.org/abs/2612.23625)

**<font color=#1a73e8>作者：</font>** Zhongxiang Sun, Jiahao Zhao, Haolang Lu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence (AI) has advanced science largely by addressing predefined tasks, yet identifying where AI could further advance scientific knowledge remains challenging. We developed AI Science Navigator to identify research opportunities in the scientific literature. Across 24,349 question records in 24 fields, most research plans prioritized establishing conditions for learning and validation. Among 5,261 records that met our AI readiness criteria and showed limited AI progress, 47.2% showed substantial progress when all scientific methods were considered. Most literature-supported proposals for AI addressed specific scientific subgoals. Task-specific evidence assembled by AI Science Navigator improved ratings of model-generated research plans. Studies of four questions selected from its candidate list yielded measurable performance gains. Our approach makes scientific target selection a systematic, evidence-informed step in AI-driven discovery.

---


### 63. [DuET-MD: Training-Free Rare-Event Steering for Frozen Molecular Dynamics Surrogates](https://arxiv.org/abs/2612.23629)

**<font color=#1a73e8>作者：</font>** Sejin Na, Wooyeol Lee, Kyungsu Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Protein dynamics is central to understanding biological function, while atomistic molecular dynamics simulation is too costly to observe rare transitions across high free-energy barriers. Recent MD surrogates accelerate trajectory generation by learning ps-to-ns finite-lag transitions, but faster propagation alone does not solve rare-event sampling: their default rollouts remain dominated by common transitions, making rare conformational transitions difficult to observe. We introduce DuET-MD, a training-free inference-time framework for steering frozen iterative MD surrogates. DuET-MD couples two particle processes along distinct inference axes: the internal decoder steps of next-frame generation and the physical-time steps of trajectory evolution. Within each next-frame generation, inner particles use guidance and intermediate resampling to discover promising transitions before frame completion. Across physical time, an outer particle process uses the selected frame together with an estimated local normalizer to properly weight and resample competing trajectory prefixes. This enables path conditioning without retraining the surrogate. Across protein-folding and cryptic-pocket-opening tasks, DuET-MD increases the recovery of rare-transition candidates over default surrogate rollouts under matched decoder-sampling budgets. We further evaluate geometric validity and mechanistic ordering not encoded in the steering objective. DuET-MD thus extends accelerated MD surrogates from fast rollout to training-free rare-transition sampling.

---


### 64. [TerraZoom-RAE: Arbitrary-Scale Super-Resolution of Sentinel-2 Imagery with Representation Autoencoders](https://arxiv.org/abs/2612.23633)

**<font color=#1a73e8>作者：</font>** Pranav Asthana, Elizabeth Mary Hou, Matthias Zwicker  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-resolution remote-sensing imagery is essential for large-scale Earth monitoring, yet it remains scarce and costly to acquire. A natural alternative is to super-resolve widely available low-resolution imagery; however, existing methods typically operate at small, fixed upsampling ratios. Consequently, they offer limited scale flexibility and do not yield sharp images that align with human preferences. We present TerraZoom-RAE, a generative framework for high-fidelity super-resolution (SR) of Sentinel-2 imagery with continuous scale control. Given a low-resolution Sentinel-2 RGB image, our method generates high-resolution imagery at smoothly variable SR factors up to 29.5$\times$. Our approach trains a flow-matching model in the representation space of DINOv2, leveraging its strong pre-trained visual prior for large-factor image SR. We condition our model on physical ground scale and train with augmented data for continuous scale control. We evaluate on functional map of the world (fMoW-Sentinel), WorldStrat and GeoSR-Bench; at large and moderate factor SR, we outperform prior approaches on perceptual, semantic and distributional quality metrics, with FID 10.7 on 25-29.5$\times$ SR, compared to 35.4 for the next best method.

---


### 65. [End-to-End Condition Monitoring of a VFD-Driven Induction Motor Using Commercial IO-Link Vibration Sensors and a 1D Convolutional Neural Network](https://arxiv.org/abs/2612.23637)

**<font color=#1a73e8>作者：</font>** Marisol Gil, Fernando A Suarez, Ramiro Valenzuela 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated monitoring of variable-frequency-drive (VFD) induction motors requires moving beyond static alarm thresholds and offline benchmarks. We build and stress-test an operating-regime monitoring pipeline on commercial hardware: an unloaded Baldor-Reliance IDNM3538 three-phase motor with two IO-Link triaxial vibration sensors (Balluff BCM R15E/R16E) and a Balluff Condition Monitoring Toolkit (CMTK) gateway streaming 1 Hz triaxial RMS acceleration over REST and MQTT. Using chronologically held-out test segments across 15 speeds (V1--V15, 5--50 Hz), a supervised 1D-CNN (12,591 parameters) trained on 4-sample sliding windows reaches 95.3% test accuracy (weighted F1 = 0.951) and 95.3% plus-minus 0.9% (population SD) across 5-fold cross-validation on training windows. Replayed at 1 Hz on a Raspberry Pi 5, inference averages 6.61 ms (11.73 ms max), and a 3 s setpoint-disagreement persistence rule suppresses isolated errors, leaving 5 steady-state false alerts (three from the 49/50 Hz overlap). In live MQTT tests on a host laptop, same-day runs achieve 91.25% accuracy on a two-band 8-speed subset (with within-band errors, including V15 predicted as V13) and 80.8% across 3 closely spaced low speeds. However, cross-day random-order validation across all 16 states (V0--V15) drops from 90.3% offline to 53.0% steady-state online (macro F1 = 0.475), exhibiting upward class shifts across V4--V8 and collapse onto V13 across V9--V15 alongside a >30% cross-day X-axis RMS shift on both sensors. These results show real-time edge feasibility for 1 Hz IO-Link telemetry while demonstrating that single-session splits overestimate cross-day stability, motivating multi-day data collection, rigid mounting, and seeded-fault validation.

---


### 66. [GAMES: Hierarchical Graph-Guided Agentic Modeling for Editable Scenes from Multi-View RGB Images](https://arxiv.org/abs/2612.23639)

**<font color=#1a73e8>作者：</font>** Li Lv, Shijie Wang, Bofeng Wu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing interactive, editable scenes from multi-view RGB images requires accurate object geometry, appearance, and spatial relationships, together with individually manipulable objects. Existing methods often struggle to faithfully recover object shapes and layouts. We present GAMES, an agentic framework that turns spatial dependencies into an explicit reconstruction schedule. Specifically, GAMES combines predicted geometry with multi-view instance evidence to construct a hierarchical scene graph encoding support and attachment relations. We combine procedural modeling with image-to-3D generation to initialize the scene, accommodating both interactive structures and complex geometry. Guided by the hierarchy, the agent refines object geometry and layout against the original observations in parent-to-child order, with subsequent corrections informed by the updated scene context. Geometric corrections take the form of part-parameter edits for procedural assets and control-lattice deformations for generated meshes. The framework further recovers missed objects as independent assets, corrects contact gaps and interpenetration, and alternates material and lighting refinement. The resulting scenes closely match the observed geometry, layout, and appearance. On ScanNet++ and Replica, GAMES achieves lower Chamfer distance and higher F@5cm than all evaluated baselines, and leads on PSNR, SSIM, and LPIPS on held-out views.

---


### 67. [DraftForge: Dimensioned Engineering Drawings to CadQuery](https://arxiv.org/abs/2612.23643)

**<font color=#1a73e8>作者：</font>** Siddhartha Datta  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mechanical parts are still often specified by 2D engineering drawings, and turning a drawing back into a CAD model is slow, skilled work. Learning this task needs drawings paired with the models they define, and such pairs are scarce. We present DraftForge, a synthetic dataset of 24,457 multi-view engineering drawings (22,171 clean, 2,186 restyled, and 100 bonus `extra` drawings) covering 18,476 parts across 20 mechanical part families (plates, stepped discs, shafts, fasteners, pins, clevises, keys, bearing housings, levers, linkages, connecting rods, master rods, and knobs), each paired with an executable CadQuery script. The drawings are complete sheets: orthographic views in first or third angle projection, sections, details and broken views where needed, dimensions, hole, thread and spline callouts, and usually a border and title block. The main design choice is that each script is written *from its drawing*: every value in the script is a number printed on the sheet, or an expression over printed numbers. The same part can be dimensioned in many correct ways, and its scripts differ accordingly, so a model must read the drawing rather than memorize one dimensioning pattern. A `dirty` subset of 2,186 restyled drawings (colors, fonts, blueprint styles, paper grime, scan-like shifts and tilts) tests robustness to real-world appearance. We describe the data, the checks that tie each drawing to its script, and the benchmark setup.

---


### 68. [Synthesizing Congenital Heart Anatomies by Structure-Wise Shape Interpolation](https://arxiv.org/abs/2612.23652)

**<font color=#1a73e8>作者：</font>** Carmen Giaccotto, Basudha Pal, Roberto Basla 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate whole-heart segmentation in three-dimensional Cardiovascular Magnetic Resonance (CMR) remains challenging in Congenital Heart Disease (CHD), where anatomical variability is high and labeled data are scarce. HVSMR-2.0, the first public CMR dataset with whole-heart annotations for CHD, contains only 60 volumes. Synthetic data could expand this limited training set, but plausible congenital anatomies must keep the shape features of their defects and the correct contacts between cardiac structures. This study proposes a method for generating synthetic ground-truth whole-heart label maps (GTs) paired with CMR volumes. GTs are represented as meshes of eight heart structures, each extracted from its smoothed signed distance field. New GTs are generated by interpolating pairs of heart structures between patients with similar clinical labels, aligning and rescaling the target structure to the source and matching their shapes with functional maps. To reassemble a coherent heart, a contact-guided recomposition step restores source anatomical contacts, prevents implausible intersections between non-contacting structures, and regularizes structure positions using an anatomical atlas. The source CMR volume and GT are then warped by a single invertible deformation field derived from these anatomical changes. Evaluated on HVSMR-2.0, the method generates hearts whose shape descriptors are mostly consistent with those of real patients. Adding synthetic pairs to real training volumes improves nnU-Net segmentation of mild and moderate cases and of the great vessels, while synthetic pairs alone approach real-data performance without fully replicating it. These results indicate that structure-wise shape interpolation generates plausible congenital heart anatomies and is a valid form of data augmentation.

---


### 69. [CrossDICE: Cross-Domain Offline Reinforcement Learning via Stationary Distribution Correction Estimation](https://arxiv.org/abs/2612.23656)

**<font color=#1a73e8>作者：</font>** Quang Anh Pham, Tien Anh Mai, Akshat Kumar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Cross-domain offline reinforcement learning (RL) improves policy learning in a data-limited target domain by leveraging offline data from a source domain with different transition dynamics. However, directly combining data from the two domains can introduce biased Bellman updates and lead to negative transfer. Existing methods typically address this through reward modification, and source-data filtering, but these correction mechanisms are often designed separately from the underlying offline RL objective. In contrast, we propose CrossDICE, a principled formulation that derives reward, data corrections directly from the target-domain offline RL objective. We first formulate CrossDICE as an optimization over stateaction visitation distributions under Bellman flow constraints, then derive an equivalent dual formulation. This reformulation has several benefits (a) it allows in-sample value-learning objective over source and target datasets; (b) it introduces closed-form reward corrections for source-target visitation mismatch, and transition-density-ratio weights that correct source-domain Bellman backups toward their target-domain counterpart. Thus, CrossDICE derives soft corrections directly aligned with the target-domain objective, rather than decoupled penalties or hard filtering. Extensive experiments across a broad range of cross-domain benchmarks demonstrate that CrossDICE outperforms state-of-the-art methods.

---


### 70. [Construct3R: Constructivist Perception for Long-Sequence 3D Reconstruction](https://arxiv.org/abs/2612.23658)

**<font color=#1a73e8>作者：</font>** Jing Gao, Wei Wang, Yao Zhao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human perception extends beyond immediate visual observations, enabling us to actively reconstruct a coherent spatial world by integrating current observations with accumulated experiences. Inspired by this constructivist perception theory, we introduce Construct3R for long-sequence 3D reconstruction. Our method reconstructs scenes by progressively building and leveraging an understanding of their spatial structure. Construct3R progressively builds a structured memory atlas by accumulating recognizable spatial memories from local observations. By associating incoming observations with accumulated memories, our method establishes reliable spatial associations across adjacent and revisited subsequences. These associations guide the refinement of global scene geometry and camera poses, while the refined reconstruction continuously updates the memory atlas. Extensive experiments on camera pose estimation, point-cloud reconstruction, and downstream spatial reasoning demonstrate that our system achieves comparable performance to existing baselines, highlighting the effectiveness of constructivist-inspired spatial memory for long-sequence 3D reconstruction and broader spatial understanding tasks.

---


### 71. [STAR-EEG: Sparse-to-Dense Topology-Aware Residual Learning for EEG Reconstruction](https://arxiv.org/abs/2612.23663)

**<font color=#1a73e8>作者：</font>** Hongyu Lin, Juncong Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse electroencephalography (EEG) montages reduce acquisition burden in affective analysis of responses to multimedia content, but make dense scalp-signal reconstruction underdetermined. We present Sparse-to-Dense Topology-Aware Residual Learning for EEG (STAR-EEG), a topology-guided prior-residual framework that combines an explicit coarse estimate with graph-temporal residual refinement while preserving observed channels exactly. The coarse estimate exploits electrode geometry at moderate sparsity and training-derived channel statistics at higher missing rates, allowing the nonlinear network to focus on residual structure across multiple spatial ranges and temporal scales. Evaluation on SEED-IV includes a five-seed fixed-partition benchmark and five subject-disjoint folds covering 15 participants. When reconstructing 62 channels from eight observed electrodes, STAR-EEG achieves a mean full-montage normalized mean-square error of 0.2542, compared with 0.4461 for graph-Laplacian interpolation. Under subject-disjoint evaluation, residual refinement reduces missing-channel error relative to the matched ridge prior for all 15 subjects at fourfold upsampling and 14 of 15 at eightfold upsampling. Spectral, scalp-topographic, and frozen-decoder analyses further assess information retention, while batch-one inference requires 4.91-7.81 ms on an RTX 4090. Together, these results support explicit coarse priors with topology-aware residual refinement as an effective and computationally efficient framework for fixed-montage EEG reconstruction with evaluation of emotion-information retention.

---


### 72. [InDIM: Compact Encoders for Indian Languages](https://arxiv.org/abs/2612.23664)

**<font color=#1a73e8>作者：</font>** Sudalai Rajkumar, Sairaam Varadarajan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Indian-language text arrives in native scripts, in Latin-script romanization and mixed with English, yet most Indic encoders are trained mainly on native-script text and spend most of their parameters on large vocabularies. We present InDIM-small, a 32M-parameter encoder for 12 Indian languages and English. It pairs a 128K-piece Unigram tokenizer, built for native, romanized and code-mixed text, with a factorized 128-dimensional embedding that keeps the large vocabulary cheap. We initialise it from mmBERT-small and continue training on Indian-language text. Along the way we find that an activation outlier inherited from the initial model grows during continued training until it overflows fp16 and damages int8 inference; weight decay, a residual cap and a penalty on MLP inputs during the learning-rate decay remove the problem at no cost in loss. Fine-tuned on 15 benchmarks under one protocol, InDIM-small is never clearly worse than its 140M-parameter parent, is clearly better on intent, slot filling and one PII benchmark, and runs 2.7x faster on CPU. It is clearly ahead of the same-size IndicBERT v1 on seven of the 12 benchmarks with three seeds and level on the other five. It is competitive with 278-307M-parameter encoders on PII detection, hate detection and named entities, slightly behind IndicBERT v2 on intent and slot filling, and clearly behind on sentiment. Unlike the 278M IndicBERT v2, it stays accurate under int8 quantisation. We release the model, its tokenizer, ONNX exports and four fine-tuned task models under Apache-2.0.

---


### 73. [How Context Shapes Linguistic Judgment by Humans and Models](https://arxiv.org/abs/2612.23666)

**<font color=#1a73e8>作者：</font>** Hyewon Jang, Nikolai Ilinykh, Shalom Lappin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We examine the influence of context on sentence relatedness judgment by manipulating two conditions (modality X relevance). We find that context raises sentence relatedness judgment by humans overall. Textual contexts raise relatedness judgments more than visual contexts, supporting a multi-channel model of working memory, described in the literature. Relevant contexts raise relatedness judgments for all sorts of sentence pairs, while irrelevant contexts only raise them for related pairs, supporting a discourse coherence effect, as identified in prior work. We find that proprietary models behave quite similarly to humans when integrating previous contexts, while open-source models do not, with irrelevant textual contexts being the strongest confusion case for them.

---


### 74. [Rigid Positional Encoding for Multi-View Transformers](https://arxiv.org/abs/2612.23668)

**<font color=#1a73e8>作者：</font>** Shengbin Guo, Xunzhi Xiang, Zhengxuan Wei 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-view tasks typically require encoding 3D relationships between image patches. However, existing methods often define positions as image-plane coordinates or restrict geometric transforms to homogeneous matrices, limiting the expressivity of positional encoding. We introduce Rigid Positional Encoding (RigidPE), which treats each token as a rigid body with an $\mathrm{SE}(3)$ pose and encodes feature channels using general matrix representations. Camera geometry and patch rays determine token poses. Independent token transforms yield exact relative geometry in attention scores and value aggregation, with invariance to the global frame and linear encoding overhead. To enable richer geometric interactions, we characterize a class of faithful, indecomposable representations with linear translation dependence and confirm the benefits of general encodings over homogeneous matrices. Experiments on several tasks demonstrate that RigidPE improves performance across architectures, with better runtime and memory scaling than query-view projection methods. Our code is available at this https URL.

---


### 75. [Unsupervised LSTM-Autoencoder for Credit Card Fraud Screening under a Fixed Review Budget](https://arxiv.org/abs/2612.23676)

**<font color=#1a73e8>作者：</font>** Hong Nhung Nguyen, Le Thi Thanh An  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Card issuers can review only a small fraction of transactions manually, while fraud is rare and confirmed late. We ask how much fraud an unsupervised detector can place within such a review budget. An LSTM autoencoder is trained on normal transactions only and flags those it reconstructs poorly; input features are pre-selected with training labels, but no labels are needed at scoring time. On a public card dataset, with the most recent period held out for testing and the alarm threshold fixed on earlier validation data, reviewing about 1\% of transactions catches nearly four in five frauds, and a flagged transaction is roughly 80 times more likely to be fraudulent than one picked at random. Tighter budgets concentrate fraud further: at about one transaction in a thousand, roughly two-thirds of frauds are caught and more than half of the alerts are genuine. Isolation Forest, a One-Class Support Vector Machine and a dense autoencoder catch a similar share of frauds; the dense autoencoder, about ten times smaller, ranks frauds as well as the LSTM model, and adding preceding transactions as context makes ranking worse. Reconstruction error is thus a practical triage signal, but recurrence adds no measurable value on this benchmark.

---


### 76. [MOSAICache: Heterogeneous Memory for Long-Video Generation](https://arxiv.org/abs/2612.23678)

**<font color=#1a73e8>作者：</font>** Suyang Hou, Rui Zhao, Binyan Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autoregressive video generation relies on past frames to keep a scene coherent as the video grows. Under a fixed memory budget, however, retaining full-resolution history leaves room for only a few moments, while compressing every frame loses visual detail. We observe that historical frames differ in how much their spatial detail affects future generation. This motivates MOSAICache, a training-free cache policy that combines broad, low-cost historical context with sparse, full-resolution keyframes. By maintaining stable temporal coverage while reserving full spatial detail for selected keyframes, MOSAICache preserves both long-term context and fine visual structure within a fixed budget. VBench evaluations across multiple autoregressive generators show that MOSAICache better balances visual coherence and active motion than baseline cache policies, without retraining.

---


### 77. [BLIP-Live-MoD: Learning to See Modalities on Demand for Proactive Streaming Video Understanding](https://arxiv.org/abs/2612.23680)

**<font color=#1a73e8>作者：</font>** Dominick Reilly, Kanchana Ranasinghe, Shelby Heinecke 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Proactive video understanding models typically operate on fixed visual inputs, overlooking potentially useful information from modalities such as depth and gaze. However, continuously observing all available modalities incurs substantial sensing and computational costs, and can even degrade performance. We propose BLIP-Live-MoD, which enables proactive models to dynamically select which modalities to observe throughout a video stream. BLIP-Live-MoD uses learnable, proactive probes to extract information from intermediate visual encoder features and incorporates these representations into the streaming history. A proactive modality control mechanism jointly predicts whether to respond and which modalities to observe next. We further introduce a two-stage training strategy with Confidence-aware Modality Labeling, which derives modality-selection supervision from ground-truth answer likelihoods without requiring explicit selection annotations. We evaluate BLIP-Live-MoD across five benchmarks spanning egocentric and exocentric viewpoints, and introduce Multimodal Proactive Benchmark (MM-ProBench), an egocentric benchmark of 1,002 human-verified gaze and depth-triggered proactive events. BLIP-Live-MoD achieves 37.0 mean F1 on MM-ProBench, outperforming always-on multimodal perception by 8.8%, and 46.3 PAUC on ProactiveVideoQA-EGO, matching the performance of always-on multimodal perception while observing half as many frames per timestep and consuming an estimated 2.1x less power.

---


### 78. [PaRD-Act: Persona-as-Rationale Distillation for Activity-Chain Generation](https://arxiv.org/abs/2612.23686)

**<font color=#1a73e8>作者：</font>** Guoliang Feng, Chaewon Yoon, Soomin Woo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Activity chains describe the sequence of individuals' daily activities and trips, including activity types, locations, durations, and transportation modes. They provide essential information for travel behavior analysis and transportation planning. Existing methods commonly use demographic attributes to generate activity chains beyond the limited samples of household travel surveys (HTS), but generally lack editable personas that explicitly represent the behavioral context associated with activity chains. This study proposes persona-as-rationale distillation for activity-chain generation (PaRD-Act), a teacher-student framework that transfers survey-based behavioral representations to a compact activity-chain generator. The teacher uses abductive inference to construct plausible personas and behavioral rationales from respondents' information on demographics and observed activity chains. The compact open-weight student then learns the reverse generative relationship through conditional maximum-likelihood training on these explanations and observed activity chains, so that it can generate these components sequentially from demographic attributes alone. The framework further calibrates the individual outputs to agree with the population-level distribution of observed activity. The proposed framework is evaluated against six activity-chain generation baselines using four HTS from Minneapolis-Saint Paul in the US, England in the UK, the Netherlands, and Melbourne, Australia. PaRD-Act outperforms all baseline methods across four regions under the same candidate selection and school-activity repair, with realism scores 7-13\% lower than those of the strongest aligned baseline.

---


### 79. [AnoCalib: Unified Anomaly-aware Feature Calibration for Zero-shot Industrial Anomaly Detection](https://arxiv.org/abs/2612.23687)

**<font color=#1a73e8>作者：</font>** Tianyi Ma, Feng Xue, Dayou Huang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Zero-shot industrial anomaly detection (ZSAD) aims to localize industrial defects without requiring training data from target domains. Its performance hinges on powerful vision foundation models (VFMs), coupled with scoring mechanisms that measure either cross-image region discrepancy (e.g., MuSc) or image-text similarity (e.g., WinCLIP). These scoring strategies ultimately depend on the extent to which VFM features can discriminate anomalies from normal ones. However, VFMs are primarily optimized for semantic recognition of common object categories, and they lack the inherent capability to perceive and represent the wide variety of visual anomalies existing in industrial scenarios. To address this issue, we propose Anomaly-aware Feature Calibration, short for AnoCalib, a plug-and-play and test-time learnable method for boosting ZSAD via enhanced normal-abnormal discrimination. It integrates three key parts: (i) a test-time trainable adapter that injects anomaly awareness into VFMs; (ii) a calibration loss with three objectives, namely, aligning features with prompts, distinguishing different anomalies, and enhancing hard-sample discriminability; (iii) a label-free cold-start strategy that automatically selects pseudo-normal images and synthesizes pseudo-anomalies for test-time training. Extensive experiments show AnoCalib consistently improves multiple ZSAD frameworks, raising F1 and AUPRO by 22.9% and 11.0% for AnomalyCLIP, and by 4.4% and 1.4% for MuSc. Code will be released on Github. Code is available at this https URL.

---


### 80. [SECI: Benchmarking Social Event Fidelity in Brain-Conditioned Video Understanding and Reconstruction](https://arxiv.org/abs/2612.23690)

**<font color=#1a73e8>作者：</font>** Shuai Huang, Haodong Jing, Jiaqi Zhang 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Visual similarity alone cannot establish whether brain-conditioned video reconstruction preserves who attends to, communicates with, or interacts with whom. We introduce \seciEmph{Social, Emotional, and Cognitive Interactions (SECI)}, a benchmark linking machine-generated event graphs for 8,100 CineBrain clips to 32,400 participant--clip observations. The graphs encode speech, affect, and directed interactions across five temporal bins. Independent annotations of 156 representative clips yielded attention F1 scores of 0.322 for same-bin agreement and 0.179 when actor identity and direction also had to match. A blinded audit of 202 jointly annotated clips confirmed gaze in 13 of 14 jointly marked cases and shared direction in three of six. We develop NeuroSECI and benchmark five decoders using electroencephalography (EEG), functional magnetic resonance imaging (fMRI), or both. All five joint decoders surpassed the training prior in actor-presence timing, but none in directed-relation macro F1. Recording exchanges changed 0.1\% to 13.8\% of direction decisions without a clear accuracy advantage for matched recordings. Human review of 200 held-out clips raised the original NeuroSECI's matched F1 from \seciEmph{0.1724~to~0.5235} on 37 attention queries, whereas recording exchange changed human-scored F1 by only \seciEmph{0.0011}. Further review of 99 clips found agreement with human direction on 16 of 27 eligible queries under either recording assignment. Two blinded readers confirmed original actors and gaze direction in \seciResult{9~of~21} reconstructions using visually selected inputs, but \seciResult{none} using brain-selected inputs. SECI establishes a framework for evaluating stimulus-specific social event fidelity beyond visual similarity. We release the \mbox{\href{\DataURL}{\seciHFmark SECI annotations}} and \mbox{\href{\CodeURL}{\seciGHmark SECI benchmark code}}.

---


### 81. [HF-Font: Few-Shot Font Generation via High-Frequency Style Enhancement and Fusion](https://arxiv.org/abs/2612.23702)

**<font color=#1a73e8>作者：</font>** Weiran Chen, Guiqian Zhu, Ying Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-shot font generation aims to create new fonts with a limited number of glyph references. It can be used to greatly reduce the workload of manual font design. However, although existing methods have achieved satisfactory performance, they still struggle to capture delicate glyph details, thus resulting in stroke errors, artifacts, and blurriness. To address these problems, we propose HF-Font, a novel framework that generates fonts with higher structural fidelity. Specifically, inspired by the observation that high-frequency information of character images often contains distinct style patterns (\textit{e.g.}, glyph topology and stroke variation), we develop a novel style-enhanced module to improve the style extraction by incorporating high-frequency features from reference images using a high-pass filter. Then, for guiding the generation process, we design a Style-Content Fusion Module (SCFM), which integrates the style features with a component-wise codebook that encodes content semantics. Moreover, we also introduce a style contrastive loss to better transfer high-frequency features. Extensive experiments show that our HF-Font outperforms the state-of-the-art methods in both qualitative and quantitative evaluations, demonstrating its effectiveness across diverse font styles and characters. Our source code can be found at \textcolor{blue}{\href{this https URL}{this https URL}}.

---


### 82. [GraphWrite-RL: Writable Graph Control with Source-Admissible Reinforcement Learning](https://arxiv.org/abs/2612.23703)

**<font color=#1a73e8>作者：</font>** Guoliang Xu, James E. Corter  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In multi-hop question answering, a relation in one passage can help a retrieval agent find the next. GraphWrite-RL trains a policy to build a temporary graph for each question. The graph starts empty. As the policy reads passages, it chooses which candidate relations to add. An edge added at one step can guide the next search. To prevent the policy from earning credit by citing its own graph, an Evidence Ledger restricts answer evidence to original passages read before answering. Positive reward requires token overlap with a reference answer and a passing support check on the cited passages. Across 2WikiMultiHopQA, HotpotQA and MuSiQue, the 7B policy averages 45.33 exact match and 54.13 F1, outperforming GraphRAG-R1, Search-R1 and prompt-driven KGEIR. On single-hop PopQA, it trails Search-R1 by 1.58 F1 points. Matched ablations show that exposing candidate relations together with validation feedback improves F1. With candidate exposure, validation and write feedback held fixed, making accepted relations available for later retrieval improves F1 by 10.43 points. A blinded evaluator judged 35.83% of answers fully supported by their cited passages under source-admissible training, compared with 23.17% under an F1-only reward. With the Ledger checks enabled, none of the 36 trap trajectories in our stress suite earned positive reward.

---


### 83. [Oral3R: Feed-Forward 3D Dental Surface Reconstruction From Five Intra-Oral Photos](https://arxiv.org/abs/2612.23706)

**<font color=#1a73e8>作者：</font>** Weizhen Wang, Zhentao Liu, Chenfan Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Routine five-view intra-oral photographs document dental anatomy during orthodontic treatment but lack 3D surface geometry for assessing spatial relationships and morphological changes. Recovering 3D surfaces of both dental arches and adjacent gingiva remains challenging due to sparse and uncalibrated views, weak enamel texture, and specular reflections. Existing methods either rely on predefined shape statistics that may constrain patient-specific geometric detail, or generative priors that would introduce anatomically unfaithful geometry. We present Oral3R, the first feed-forward framework for joint reconstruction of both dental arches and adjacent gingiva from five intra-oral photographs without camera parameters or test-time geometric optimization. To recover both coherent arch geometry and fine crown morphology, its hierarchical architecture combines multi-view point-map global prediction with local occlusal enhancement. We train our model on both synthetic renderings from intra-oral scans (IOS) and real clinical photographs paired with IOS. Progressive dual-domain geometry learning sequentially trains the global prediction and local enhancement networks, advancing each from pixel-aligned synthetic supervision to mixed-domain adaptation. On real data, Oral3R achieves Chamfer distances of 0.350 mm for tooth surfaces and 0.618 mm for complete dental surfaces, outperforming competing methods.

---


### 84. [EA-IID: Exposure-Aware Intrinsic Image Decomposition for Exposure Correction](https://arxiv.org/abs/2612.23714)

**<font color=#1a73e8>作者：</font>** Hyunjun Koh, Hyunseo Koh, Heewon Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Exposure correction aims to recover well-exposed images from under- or over-exposed inputs. Most existing methods directly learn an RGB-to-RGB mapping without explicitly separating exposure-invariant scene properties from exposure-dependent appearance. We revisit exposure correction from the perspective of intrinsic image decomposition and propose Exposure-Aware Intrinsic Image Decomposition (EA-IID), which explicitly separates exposure-invariant albedo from exposure-dependent shading. EA-IID enforces consistent albedo across different exposures of the same scene and calibrates the corresponding shading to reconstruct a canonical exposure. Since ground-truth albedo is unavailable for real scenes, we use pseudo-albedo estimates from a pretrained intrinsic decomposition model with uncertainty-aware supervision, together with cross-exposure consistency regularization. Experiments on intrinsic decomposition and exposure-correction benchmarks show that EA-IID produces more consistent albedo across exposure levels while achieving state-of-the-art exposure-correction performance. The project page is available at this https URL.

---


### 85. [DeCaF: Decoder-Calibrated Flow Matching Preserves Stimulus Information in Synthetic Visual EEG](https://arxiv.org/abs/2612.23737)

**<font color=#1a73e8>作者：</font>** Moritz Nicolas Andres, Marisa Ripoll, Abbas Sohrabpour 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative models of neural activity can now synthesize EEG responses to natural images that closely match recorded trials in their waveforms and spectra. Whether these synthetic responses also carry the information about the image that evoked them, however, has not been tested directly. We address this question with EEG-to-image decoding, measuring how well images are retrieved from synthetic EEG and how well decoders trained on synthetic EEG transfer to real recordings. Under this evaluation, several existing generators lose most of the image-specific information despite matching the signal statistics of real EEG. We introduce Decoder-Calibrated Flow (DeCaF), an image-conditioned flow-matching model that is calibrated during training by a frozen EEG decoder that rewards recoverable stimulus information. On THINGS-EEG2, DeCaF achieves the highest retrieval among the tested generators, its synthetic trials train the decoders that transfer best to real EEG, and it has the lowest spectral distance to recorded single trials. Adding DeCaF trials to the recordings raises top-5 retrieval on averaged real EEG from 71.8% to 82.6%, almost three times the gain of the strongest baseline, and gives the largest gain for single trials as well. These results show that synthetic EEG can complement recorded data, letting neuroscience experiments and visual brain-computer interfaces learn from image collections beyond the recordings that can be collected. Our code is open source and available on this https URL.

---


### 86. [Controlling False Discoveries via Auditing Scientific Agents](https://arxiv.org/abs/2612.23740)

**<font color=#1a73e8>作者：</font>** Ziang Liu, Ryan Ye, Yuan Sui 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scientific discovery agents can test hundreds of hypotheses on a single dataset, but the same agent typically decides what to report. We evaluate five agent systems in synthetic and semi-synthetic environments with known ground truth. Although the agents find many true candidates, 18-66% of their reported claims are false. To control false discoveries, we introduce Audited Discovery, an agent-agnostic protocol that separates exploration from reporting. The agent explores one portion of the data and registers candidate claims for an audit. The audit tests these candidates on data withheld from exploration and selects claims to report under false discovery rate (FDR) control. Across all five agents, auditing reduces observed FDR to at most 1.3%. Auditing also improves the reliability-yield frontier. At a matched observed FDR, it reports more true discoveries than correction on the exploration data or the agents' own reporting, partly by recovering true claims the agents omitted. Compared with the agents' own reports without FDR control, the audit reports 63% more true discoveries for one agent but 5.5-35% fewer for the other four. On real neuroscience data, blinded experts judge claims selected by the audit more credible than claims passing only an individual holdout test. Together, these results support audited discovery as a way to scale exploration while keeping reported discoveries reliable.

---


### 87. [Payoff-Lifted Physics-Informed Deep Operator Networks for Option Pricing under Jump-Diffusion and Stochastic-Volatility Models](https://arxiv.org/abs/2612.23744)

**<font color=#1a73e8>作者：</font>** Alok Kumar, Biswanath Barman, Rajendra K. Ray  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can a unified physics-informed learning framework resolve payoff irregularities, capture nonlocal jump dynamics, and accurately price options across diverse market conditions? We propose a payoff-lifted physics-informed DeepONet (PI-DeepONet) that embeds analytical payoff structure into a parameter-conditioned solution operator. Rather than learning the entire pricing solution, it learns only the remaining correction from governing equations, without labelled solution data. The framework combines GELU activations, time-sliced trapezoidal quadrature, mixed-precision Adam, and on-device float64 L-BFGS optimization. Across six non-smooth benchmarks involving Merton, Kou, local-volatility, and nonlinear-volatility models, it achieves maximum errors of $1.8\times10^{-9}$--$1.2\times10^{-8}$, compared with $1.7\times10^{-7}$ for a smooth benchmark. Greek mean squared errors remain below $10^{-12}$ on the non-smooth benchmarks and below $10^{-9}$ overall. Against a reproduced physics-informed neural network (PINN)~\cite{bansal2026application} on identical GPU hardware, PI-DeepONet achieves up to $2.1\times$ speedup with less than half the GPU memory consumption. For homogeneous pricing equations, a Black--Scholes lift reduces errors by factors of $8$--$31$, while parameter-conditioned operators enable millisecond-scale inference for unseen market regimes. Extending the framework to American puts under the Heston model using a European price lift and complementarity-based loss reduces pricing errors approximately sevenfold relative to a recent coupled-PINN approach. These results establish payoff-aware physics-informed operator learning as a promising framework for accurate, efficient, and reusable option pricing. Code and data: \pideeprepo{}.

---


### 88. [Fractional Score Probability Flows for Lévy Bridge Generative Models](https://arxiv.org/abs/2612.23747)

**<font color=#1a73e8>作者：</font>** Tianfu Qi, Jun Wang, Jun Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion models and diffusion bridge models utilize Brownian motion as the forward dynamic process, which corresponds to the local score function as the additional drift for inverse sampling. In recent years, the non-Gaussian dynamics have demonstrated improved performance in generation and translation tasks. In this paper, we focus on the bridge model driven by the Lévy process and develop the corresponding reverse sampler. Specifically, we find that both the conventional score function and fractional score are insufficient to construct the Lévy bridge models. Instead, we introduce the ordered bridge fractional score. To address the difficulty of reverse jump sampling, we derive a deterministic ordinary differential equation (ODE) with the same time marginals and derive the velocity field that needs to be learned by the neural networks. It is shown that the denoising score matching (DSM) framework is still applicable for Lévy bridge models. As a complementary analysis, the theoretical behaviors and properties of the Lévy bridge models and sampling algorithm are analyzed. Experimental validations are conducted on several datasets, e.g., CIFAR-10, CelebA-64 and AFHQ-64. Our approach achieves the best performance on the considered tasks, including image denoising and inpainting, with different metrics.

---


### 89. [RealTimeTurn: An Inspectable Real-Time System for Multiparty Turn-Taking via Causal Floor Awareness and Action Selection](https://arxiv.org/abs/2612.23750)

**<font color=#1a73e8>作者：</font>** Rutherford A. Patamia, Tianyuan Liu, Ye Zhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In multiparty conversations, a voice agent must determine whether to remain silent, acknowledge a speaker, or take the floor based on the audio context. Previous research has primarily focused on turn-taking predictions in two-party dialogues; however, accurate speech forecasts alone do not dictate appropriate agent actions. We introduce RealTimeTurn, an inspectable real-time system for causal multiparty floor awareness and action selection. Every 100 ms, a future-activity predictor estimates participants' speech activity up to 2 s ahead (AUPRC: 0.823 on AMI English and 0.855 on AliMeeting Mandarin), while an action policy selects WAIT, BACKCHANNEL (BC), or SPEAK for silent participants. Across 44 held-out meetings, a support-aligned policy (SA Policy) improves macro-F1 over a gradient-boosted policy (GB Policy) under plausibility-filtered evaluation (0.369 vs. 0.329; paired difference 0.040, 95% CI [0.018, 0.061]), reducing cut-ins and false starts by 71% and 76%, respectively. However, the legacy corpus-event evaluation reverses this ranking. A blind bilingual study of 120 clips found no reliable overall difference in perceived appropriateness (SA minus GB: -0.29, 95% CI [-0.80, 0.21]), motivating retention of the GB Policy for the demonstration. Through replay, live microphone, and hybrid modes, RealTimeTurn exposes predictions, uncertainty, actions, and latency, making the gap between predictive accuracy and action quality inspectable.

---


### 90. [Beyond Local Reconstruction: Transition Reconstruction for Quantizing Diffusion Models](https://arxiv.org/abs/2612.23758)

**<font color=#1a73e8>作者：</font>** Zhouyi Qian, Dazhi Zhang, Junqi Gao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Post-training quantization (PTQ) of diffusion models typically reconstructs individual layers or blocks using intermediate features as local reconstruction targets. At inference, all quantized operators participate in every reverse step, so local quantization errors propagate through subsequent computation and may be amplified across quantization sites. To address this limitation, we propose Transition Reconstruction for Quantizing Diffusion Models (TRecQ-DM), a PTQ framework that directly reconstructs the model-native reverse transition. TRecQ-DM comprises Denoising Transition Reconstruction (DTR) and Transition-Guided Quantization Solver (TQS). DTR aligns full-precision and quantized next states under identical current states, conditions, timesteps, and sampling innovations. Under this objective, TQS initializes equivalent channel scales and jointly optimizes them with per-weight rounding, weight scales, and timestep-conditioned activation grids. We evaluate TRecQ-DM on six U-Net and DiT backbones across natural-image and remote-sensing super-resolution benchmarks. Under 4-bit weight and activation quantization, TRecQ-DM achieves the best PSNR, SSIM, and LPIPS among compared baselines on all six backbones. In calibration efficiency comparisons, it achieves both the shortest calibration time, up to 3.75$\times$ faster than the fastest baseline, and the lowest peak memory. Under native INT4 deployment, TRecQ-DM provides 2.91-4.55$\times$ denoiser speedup and 6.19-6.48$\times$ denoiser storage compression. Furthermore, we demonstrate its generalization to text-to-image generation on Stable Diffusion v1.4.

---


### 91. [Invers3R: Streaming Scene-scale Inverse Rendering](https://arxiv.org/abs/2612.23760)

**<font color=#1a73e8>作者：</font>** Jinnyeong Kim, Yonghee Oh, Hoon-Gyu Chung 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Inverse rendering recovers scene geometry and spatially varying reflectance from images. Conventional inverse rendering pipelines first capture all images and then process the collected data to reconstruct geometry and reflectance. This separation makes the results available only after the acquisition session. We address this limitation by proposing Invers3R, the first scene-scale streaming inverse rendering method, which updates reconstruction results as new observations arrive. This allows intermediate results to be inspected during acquisition and enables online applications. Invers3R takes unposed image streams as input and estimates an updated pointcloud with each incoming image, assigning albedo, surface normal, metallicity, and roughness to each 3D point. Invers3R extends a multi-layer 3D memory with appearance features. To train and evaluate Invers3R, we built and released a large-scale, realistic synthetic dataset and collected a real-world evaluation dataset. We found that Invers3R not only estimates accurate reflectance parameters but also improves 3D reconstruction accuracy. Using Invers3R, we demonstrate new applications in future-view relighting and material-aware robotic reasoning.

---


### 92. [Last-iterate convergence of non-convex online SGD with dependent data](https://arxiv.org/abs/2612.23764)

**<font color=#1a73e8>作者：</font>** Jing An, Xirui Liao, Zihao Ma  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Stochastic gradient descent (SGD) is usually analyzed under the assumption that data samples are independent and identically distributed. In practice, however, samples collected over time are often correlated, which can bias stochastic gradients and slow down the training process. We study online SGD for non-convex optimization problems when the data follow a temporally dependent $\phi$-mixing process. Our analysis explains how the sampling strategy, the rate at which data correlations decay, and the optimization dynamics together determine last-iterate convergence. In particular, we investigate how subsampling and mini-batch sampling methods mitigate the effects of data dependence and how their effectiveness depends on the mixing rate.

---


### 93. [3D Feature Interaction: How Local Cross-View Exchange Supports Voxel Reconstruction](https://arxiv.org/abs/2612.23774)

**<font color=#1a73e8>作者：</font>** Qiang Yang, Fangyuan Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce 3D Feature Interaction (3DFI), a modular fusion stage that brings cross-view interaction into the object volume. Shared 3D queries organize image evidence on a canonical grid, where features retain their view identities and exchange information within local 3D neighborhoods before fusion. The module connects a standard image-token interface to a spatial decoder, so it can be integrated into existing reconstruction pipelines. With a general-purpose image encoder, the 3DFI variants lead the compared methods at every evaluated view count on ShapeNet. With four views, 3DFI achieves 80.37% IoU, exceeding the strongest 20-view baseline (80.26%). With 20 views, 3DFI+ reaches 83.21% IoU. The same interaction also improves an existing multi-view stereo system on DTU.
Code will be released at this https URL...

---


### 94. [Reinforced Neural Processes: Learning Memory Policies for Efficient Sequential Prediction](https://arxiv.org/abs/2612.23780)

**<font color=#1a73e8>作者：</font>** Nibraas Khan, Gordon Wichern, Christopher Laughman  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural Processes (NPs) provide a lightweight framework for uncertainty-aware regression by conditioning predictions on a compact context set of observed input-output examples in settings such as meta-regression, Bayesian optimization, and spatiotemporal prediction. In continuous learning settings, however, context selection becomes an online memory problem: as new observations arrive, which examples should be retained? Since retaining every observation is intractable, bounded-memory implementations rely on fixed heuristics such as sliding windows, reservoir sampling, or surprise thresholds, each encoding a static memory prior. We introduce Reinforced Neural Processes (RNP), a backbone-agnostic memory framework that pairs a tiered context buffer with a gated two-branch encoder and learns an insertion/eviction policy from the model's own predictive signal: the downstream log-likelihood induced by each memory action relative to its counterfactual alternative. We instantiate RNP on attention (R-ANP) and convolutional (R-ConvCNP) backbones and evaluate on four streaming benchmarks (delay-differential systems, regime-switching streams, abrupt-MNIST, and a wearable energy-expenditure dataset) across varying memory budgets. The best RNP variant attains the highest likelihood in 27 of 32 settings.

---


### 95. [Enhanced Spatial and Temporal Disruption for Universal Adversarial Attack on SAM2](https://arxiv.org/abs/2612.23786)

**<font color=#1a73e8>作者：</font>** Kexin Bao, Zhongqi Wang, Jie Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Universal adversarial attacks against Segment Anything Model 2 (SAM2) aim to induce segmentation failures across video frames using an input-agnostic perturbation. However, our analysis reveals that existing methods achieve limited attack effectiveness due to two limitations. First, existing attacks do not sufficiently disperse cross-attention away from the target object in the mask decoder, leaving spatial localization functional. Second, they do not fully corrupt the target information stored in the object pointers that SAM2 uses for temporal propagation. Based on these observations, we propose an Enhanced Spatial and Temporal Disruption for Universal Adversarial Attack on SAM2, namely ESTD. It decorrelates cross-attention maps to weaken prompt-guided localization and deviates object pointers to disrupt cross-frame propagation. Experiments show that ESTD achieves state-of-the-art attack performance. It attains the lowest average mIoU of 34.15%, much lower than the 50.85% achieved by the strongest baseline. It also improves cross-dataset and cross-model transferability. Our code will be publicly available soon.

---


### 96. [Uncertainty-Aware Reward Modeling for Partial Label Disambiguation](https://arxiv.org/abs/2612.23790)

**<font color=#1a73e8>作者：</font>** Jinfu Fan, Xiaowen Yan, Jiangnan Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Partial Label Learning (PLL) addresses the challenging scenario where each training instance is associated with a set of candidate labels, among which only one is correct. Existing methods typically rely on heuristic disambiguation strategies or iterative label refinement, which are prone to error accumulation and often lack reliable uncertainty estimation. To address these limitations, we propose a novel uncertainty-aware reward modeling for partial label disambiguation (UA-PLL), which formulates label selection as a single-step decision-making problem under uncertainty. Specifically, we model the classifier as a Dirichlet-based policy network, enabling principled uncertainty quantification via evidential deep learning. Instead of performing deterministic label disambiguation, our method leverages an Actor-Critic architecture to adaptively select candidate labels for high-uncertainty instances through stochastic policies, thereby mitigating error propagation. To further guide the learning process, we design a unified reward mechanism that combines belief evolution, capturing information gains during prediction updates, and preference-aware evidence, which enforces consistency with partial label constraints while penalizing conflicting predictions. Furthermore, we introduce a KNN-based label refinement module that maximizes mutual information to exploit semantic correlations among instances, enhancing local structural consistency and improving robustness to noisy candidate labels. Finally, we provide theoretical analysis on convergence and bias reduction, and extensive experiments demonstrate the effectiveness and robustness of UA-PLL across diverse PLL scenarios.

---


### 97. [SAFER: Saturation-Aware Supervision Allocation for Feedback-Conditioned Self-Distillation](https://arxiv.org/abs/2612.23791)

**<font color=#1a73e8>作者：</font>** Yixin Bu, Runze Xia, Renzhi Wang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Self-distillation policy optimization turns a sparse verifier outcome into dense token-level supervision by re-scoring a policy's own rollout under a feedback-conditioned self-teacher. Its dense loss is a token-mean, assigning every supervised position the same coefficient. We show it degrades over training because dense self-distillation saturates its own supervision: as the policy sharpens and solves more rollout groups, the budget drifts onto positions where the teacher has collapsed onto the token the policy already chose. These positions dominate the supervised support, yet a forced-continuation probe shows that following the teacher there yields negligible change in verified task outcomes. Crucially, this lack of continuation gain is not a property of certainty alone: in the small fraction where an equally collapsed teacher overrules the policy, the same intervention produces substantially larger outcome gains. Motivated by this contrast, SAFER reallocates the dense budget via a response-level evidence factor and a token-level factor attenuating only the conjunction of teacher certainty and teacher support for the emitted token, mean-normalized to preserve total coefficient mass exactly. Across science domains, transfer tasks, and model scales, SAFER consistently improves peak and final-checkpoint performance over strong baselines--a margin unreproducible by rescaling the dense weight and largely erased by shuffling its allocation within the support.

---


### 98. [PaiMonitor: An End-to-End IoT and Deep-Learning Platform for Species-Level Insect Counting and Density Monitoring on Sticky Traps in Tomato Fields](https://arxiv.org/abs/2612.23794)

**<font color=#1a73e8>作者：</font>** Dr Gaurav Bhardwaj  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sticky traps are the cheapest, most widely used tool for monitoring flying insect pests, but manual counting and identification is slow, error-prone and too infrequent to catch outbreaks early, weakening Integrated Pest Management (IPM) in Indian farms. We present PaiMonitor, a low-cost, end-to-end smart trap. A solar-charged device in a rugged ABS/3D-printed housing photographs a yellow or blue pheromone sticky trap every hour with a Raspberry Pi camera, logs environmental sensor data, and uses a servo actuator to replace the trap sheet every 48\,h. Images are uploaded to AWS S3, analysed by a deep-learning detector for five tomato pests (whitefly, thrips, aphid, jassid/leafhopper and moth), and shown on a role-based web dashboard for farmers and administrators. The detector is a YOLO11n network (2.6M parameters) run on overlapping $640\times640$ tiles at ${\approx}10$\,px/mm, essential for 1--2\,mm insects. Lacking labelled field images, we train on a procedurally generated, domain-randomised sticky-trap dataset with explicit insect morphology, non-target distractors and camera artefacts. On held-out synthetic data it reaches mAP@50 of 0.976 and 98.5\% per-species count accuracy on full-size trap images, up from 13.5\% (whole image at 640\,px) and 83.8\% (1280\,px) without tiling. Because traps accumulate insects, a segmentation-and-monotone-smoothing method converts noisy cumulative hourly counts into daily new catches and automatically detects unannounced sheet replacements. In a simulation of three devices over six days (219 images), it cuts daily per-species absolute error to 0.33 insects, versus 0.46 for naive differencing. The pipeline processes an image in 1.37\,s on two CPU cores. The key remaining step before field deployment is validation on real labelled PaiMonitor images.

---


### 99. [Understanding and Enhancing the Phase-Dependent Acceleration of SAM](https://arxiv.org/abs/2612.23798)

**<font color=#1a73e8>作者：</font>** Shunki Arata  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sharpness-Aware Minimization (SAM) has achieved remarkable empirical success across machine learning applications, largely attributed to its bias toward flatter minima among the set of global minimizers. However, we show that $\ell_2$-regularization, routinely used alongside SAM, can make the minimizer of the regularized objective unique, indicating that flat-minima selection cannot fully explain SAM's benefits. Instead, under a structural condition on the objective, we demonstrate that SAM accelerates the reduction of the expected objective upper bound under twice the number of gradient evaluations relative to Stochastic Gradient Descent (SGD) during the middle phase of optimization, where the optimality gap is moderately small yet non-negligible. To the best of our knowledge, this work provides the first theoretical perspective highlighting SAM's pure optimization acceleration rather than its sharpness-based generalization effects. Leveraging this insight, we propose Unnormalized and Normalized Stochastic Gradient Descent (UN-SGD), which retains this acceleration under milder theoretical assumptions while requiring only one gradient evaluation per iteration. Numerical experiments across convex and nonconvex settings confirm that UN-SGD achieves faster objective reduction than both SGD and SAM.

---


### 100. [Certified Wrong: How Knowledge Representation Shapes Cost and Silent Failure Under Drift](https://arxiv.org/abs/2612.23811)

**<font color=#1a73e8>作者：</font>** Shivraj S. Bhatti, Harshal Nahane  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Modern agent stacks compile organizational rules into symbolic verifiers, semantic layers, or ontology gates. On volatile operational rules, keeping those compiled artifacts synchronized with moving upstream systems is hard, and the gap introduces two under-studied behavioral failure modes: verifier complacency and alarm rubber-stamping. Holding one supplier's rules strictly identical across prose, Python, answer-set programming (ASP), and RDF/SHACL, we measure accuracy, upkeep cost, and silent failure under policy drift. Across 864 question-answering runs, content drives accuracy (+11.5 points regardless of form) while representation drives cost: Python cuts input tokens by 34% and precomputed tables by 50%, whereas RDF/SHACL requires 1.9 times the update tokens and 6.0 times the answer time of Python across six revisions. Under an unannounced weight-limit change, every value-losing run had just cleared its own stale checker, and forbidden parts entered the plan only with formal verifiers (ASP and graph, never Python). In a six-arm guard pilot, agents re-signed a passive staleness gate without fixing a silent unit switch, whereas a live invariant-checking gate forced repair in both repeats yet still missed an untested threshold exemption in one repeat. Adding formal verifiers to make agents fault-tolerant introduces a new behavioral failure surface unless they are paired with live checks matched to the drift.

---


> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-288](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
