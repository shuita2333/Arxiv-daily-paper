# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**351-400**（第 8/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

---

### 351. [EquiCert: Certifying Rank Reversals After Grading Revisions via Equality Archives](https://arxiv.org/abs/2612.33486)

**<font color=#1a73e8>作者：</font>** Zhihao Wang, Ke Wang, Jianbo Liu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Benchmark revisions can reverse pairwise rankings on fixed model outputs. We study custodian-held audits where a maintainer retains raw responses, discloses which models produced identical canonical parsed answers, and pays to regrade reviewed items. EquiCert archives anonymous equivalence partitions per ambiguous old-score group; under a shared deterministic grader, equalities tighten worst-case integer bounds on revised differences, including under item withdrawal. We prove a zero-false-positive one-bit normal form and fixed-subgroup unanimity optimality under mixture-i.i.d. priors (0.30-0.50 bits/item), while lossless packets encode full partitions in 311-1,564 B/suite (1,287 B MMLU-Redux; 1,564 B PlatinumBench, 28,479x below its 44.5 MB raw responses). At half budget ($\lceil 0.5n \rceil$ rows/task), frozen pack_width certifies 82/94 reversals on MMLU-Redux and 43/104 on PlatinumBench vs. 72.7/29.0 for 26 external baselines, matched by zero-tuning EquiCert-Simple (80.0/94, 43.2/104, 10 seeds). On PlatinumBench, even an omniscient Scores-only auditor choosing a separate half-budget list per pair certifies at most 28/104 ($B^*=26$ shared); reaching 43 saves 23.2% rows vs. Scores online (>=8.4% allocated quota vs. oracle) and cuts judge calls by 88.9-92.4% via deduplication (+13.0-14.3 leads at equal unique calls). Across six archival positive panels (526 reversals) and pre-registered 49-model relation extraction (TACREV/Re-TACRED; 19 strict reversals, 13.5% withdrawals), pack_width and Simple reach 13W/18T/0L and 12W/19T/0L vs. QBC entropy at 50% across 31 positive tasks/panels (winning 6.0-7.0 vs. 0.0-0.3 at 25% on Re-TACRED-dev, where Scores-only's oracle stays 0/19 through 75%), while WANLI, logic, open-generation, and multi-rater audits map scope boundaries. Code and anonymized boards are available at this https URL.

---


### 352. [FFusion-ASNet: A Fourier-Fusion Dual-Branch Network With Architecture Search for Seismic Interpolation Across Large Contiguous Gaps](https://arxiv.org/abs/2612.33494)

**<font color=#1a73e8>作者：</font>** Anxiang Di, Jiangshe Zhang, Baisong Jiang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Seismic trace interpolation helps preserve reflection continuity for stacking and imaging. Across a large contiguous gap, a reconstruction can match the waveforms at both edges yet fail to follow the trajectory of a reflection through the gap. We propose FFusion-ASNet, a dual-branch network that combines local waveform features and global Fourier features in different proportions across its two branches. Because masking consecutive traces spreads spectral energy across neighboring wavenumbers, we use spectral convolutions to aggregate nearby coefficients. Differentiable architecture search selects the kernel size in each module and the connections between branches. We also introduce a bilateral coherence-weighted loss that assigns greater weight to magnitude and phase errors in spectral components with strong, coherent energy on both sides of the gap. We evaluate the method on synthetic SEG C3 data and field data from Mobil AVO Line 12 and the Netherlands F3 survey. In full-section tests with gaps spanning 30\% and 50\% of the input window, FFusion-ASNet achieves the highest pooled signal-to-noise ratio among six methods on all three datasets. It also yields the lowest mean squared error in the gap interior in all six settings. In patch tests on SEG C3 and Mobil AVO, it ranks first in signal-to-noise ratio in seven of eight settings.

---


### 353. [A short-context count model predicts the entropy estimate of a small transformer on BWT-blocked text](https://arxiv.org/abs/2612.33499)

**<font color=#1a73e8>作者：</font>** Alessio Langiu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reversible transforms of a text leave its entropy unchanged but change what an estimator can exploit. We read the cross-entropy reached by a small byte-level transformer as an entropy estimate of text block-sorted with the Burrows-Wheeler transform (BWT), and we show that it can be predicted from a count-based estimate of the same stream. For block sizes from 64 KiB to 16 MiB on enwik8, at 0.86M and 3.3M parameters, the transformer estimate after 80k training steps equals, within 0.02 bits per original byte, an order-3 PPM estimate plus an offset fixed by a single trained block size. With order and offset frozen before the test, we predicted four new block sizes with mean absolute error 0.0075 bits per original byte at 3.3M parameters, and four block sizes of a second corpus (PG-19) with 0.0065, against 0.11 and 0.10 for a constant predictor. The offset moves with model size (-0.376, -0.394 and -0.414 bits per original byte at 0.86M, 3.3M and 12.9M parameters), and so does its dependence on the block size; at 12.9M parameters the frozen prediction misses the 64 KiB block by 0.042.

---


### 354. [ContAff: Measuring Interaction Responsiveness in Contact-Aligned 3D Affordance Grounding](https://arxiv.org/abs/2612.33503)

**<font color=#1a73e8>作者：</font>** Tianming Xu, Ziyi Wang, Xinshun Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> An interaction image reveals not only what an object affords, but where that affordance is realized through contact. Yet current benchmarks score interactions independently, so a model can perform well while producing nearly the same plausible heatmap for different contacts on the same object. Such a model follows an object prior, not the depicted interaction. We call this missing ability interaction responsiveness. To measure it, we formulate contact-aligned 3D affordance grounding and introduce ContAff, a benchmark with frame-specific 3D targets and 3.31 million unique unordered same-object pairs. We introduce two evaluation settings: Setting 1 measures single-interaction localization; Setting 2 evaluates interaction responsiveness through a controlled response-recovery protocol. Each Setting 1 predictor is frozen, and the same capacity-controlled pair adapter measures whether its representation supports recovering contact change while preserving stable regions. Our reference model, ContAff-Bind, preserves the spatial support of local contact evidence by binding dense image patches to multi-scale 3D surface anchors. Experiments on seen and unseen objects show that localization scores can mask response failures. On both splits, ContAff-Bind ranks first in Setting 1 aIoU and in all four response metrics under the controlled Setting 2 protocol. ContAff makes image conditioning a testable behavior rather than a property assumed from the input.

---


### 355. [Hearing the Crowd Before It Speaks: Open-Ended Social Response Generation from Videos](https://arxiv.org/abs/2612.33521)

**<font color=#1a73e8>作者：</font>** Ruiqi Yang, Qinhong Zhou, Fnu Mayank 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We study open-ended social response generation: given an unpublished video, synthesizing a comment section that reflects its audience's reactions. The central challenge is perspective discovery. Viewers do not merely take different stances on a shared question, but often interpret the same video as different questions. Depending on which details they attend to, how they appraise underlying intentions, and which evaluative principles they invoke, viewers form distinct social interpretations before expressing specific judgments. However, directly generating reactions from video content leaves these diverse perspectives implicit, making it difficult to ensure that they are adequately represented. To address this, we propose Kaleido, a training-free framework that makes these perspectives explicit through a video-grounded perspective map before generating individual comments. From the video alone, an agent drafts what viewers may focus on, then iteratively expands this list with key points of independently sampled base-model comments, forming a perspective map. This map then guides comment generation and ranking, with writing conditioned on real comments retrieved from other videos to capture authentic audience language. We also construct OpenSocial-Bench, 1,000 videos from TikTok, Instagram, and YouTube paired with 179K real comments, and evaluate a simulated comment section against real comments in semantic similarity, coverage of real points, style, and grounding in the video. Kaleido lets an open 12B model generate the most faithful comment sections, ahead of frontier closed-source models and existing audience-agent systems.

---


### 356. [Change Impact Analysis for Machine Learning Models at Scale](https://arxiv.org/abs/2612.33523)

**<font color=#1a73e8>作者：</font>** Amr S. Abdelfattah, Indu Mohanan, Chinnappa Pattada 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A change to a machine learning model is often assessed by measuring the model before and after the change and treating the difference as its impact. However, the measured difference can also depend on how the evaluation is configured, making it unclear which factors should be controlled or considered when assessing change impact. This creates a fundamental attribution problem: a measured difference may reflect the model change, the measurement configuration, or both. We present a framework for change impact analysis that identifies the factors affecting an assessment, how they interact, and which must be controlled to attribute an observed change to the model. We instantiate it and study two complementary dimensions of impact: the accuracy of a packaged model and the throughput it sustains, using large-scale serving-evaluation and load-test data. Our results show that evaluation configuration can have effects comparable to or larger than model changes themselves. They also show that accuracy and throughput capture distinct dimensions of impact and cannot serve as proxies for one another, so evaluating only one can miss real effects of a change. These findings establish change impact analysis as a measurement problem requiring explicit consideration of evaluation factors, controlled comparisons, and complementary impact dimensions.

---


### 357. [Assurance-Driven Decomposition of ML-Enabled Systems: A Collaborative Framework for Verifiable Intermediate Outputs in High-Stakes Human-in-the-Loop Domains](https://arxiv.org/abs/2612.33526)

**<font color=#1a73e8>作者：</font>** Dmitry Ryabtsev, Boris Vasilyev, Sergey Shershakov  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Machine-learning (ML) components are increasingly embedded in software systems whose outputs are reviewed by an accountable human expert before any action is taken. An end-to-end model that maps raw input to a single conclusion gives that expert nothing to check except the conclusion itself, so the correctness of the system cannot be argued or verified at any finer grain than "the model is usually right." This paper proposes an assurance-driven framework in which domain experts and software engineers jointly decompose an ML-enabled system so that each module produces an intermediate representation the expert can verify against an established domain reporting standard. The framework has two parts: four design principles (controlled scope, workflow structuring, narrow perception field, and intermediate representations), expressed as elements of a structured assurance argument, and a five-phase collaborative process covering requirements, architecture, module-level validation, integration, and monitoring. We instantiate the framework in a case study on ophthalmoscopic image analysis, in which fundus examination is decomposed into localization, segmentation, and classification modules aligned with the components of a clinical fundus report, and we give a goal-structured assurance argument for one module. An architectural analysis shows how the decomposition changes what a verifier can inspect and to what a failure can be attributed. A preliminary ablation on 216 expert-annotated images shows that restricting each module's input to the anatomical region named in its report component does not reduce task performance: optic-nerve-head shape classification accuracy rises from 56.7% for a whole-image model to 80.1% when the classifier receives only the localized region and its segmentation mask. We also describe the study of verification effort that the framework is designed to enable.

---


### 358. [CalmAR: Principles for Calm and Intelligent Everyday AR Experiences](https://arxiv.org/abs/2612.33539)

**<font color=#1a73e8>作者：</font>** Francielly Rodrigues, Meaghan Dee, Todd Ogle 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> As augmented reality (AR) systems grow increasingly intelligent, context-aware, and pervasive, there is a critical need for careful design that ensures these technologies enhance users' lives without becoming intrusive, overwhelming, or dangerous. In this work, we explore the design space of CalmAR interfaces, which aim to promote mental well-being and a balanced life by remaining unobtrusive, non-distracting, non-overwhelming, and safe, while still supporting utility, productivity, and effectiveness. Drawing on prior literature on calm technology and context-aware AR, we contribute a preliminary set of design principles for CalmAR interfaces, illustrated through a series of 360-degree video prototypes.

---


### 359. [CineDirector: Grounding Narrative Progression in Observation for Multi-Shot Video Generation](https://arxiv.org/abs/2612.33548)

**<font color=#1a73e8>作者：</font>** Anqi Li, Junhao Du, Xinyuan Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-shot video generation increasingly aims to tell a story across shots like a film scene. Recent generators keep characters and environments recognizable across cuts, but a consistent narrative also requires events to occur in order and their resulting states to persist across shots. Existing systems follow the plan, so a partially rendered action counts as completed and a state a later shot breaks goes unnoticed. We present CineDirector, an agentic framework that, like a director reviewing each take, grounds narrative progression in observation: an event is completed only when the footage shows it. Only what a reviewer verifies in each clip enters a Narrative Memory, from which the rest of the scene is planned and its references drawn. Because a clip may show only part of an event, events, shots, and generation units are planned as separate layers, so a later unit finishes it. We build CineBench from film scenes cut mid-action, with shot-specified and narrative-driven tasks scored on event fidelity and state consistency. CineDirector surpasses the strongest baselines on both, raising state transition accuracy from 0.517 to 0.658 with a given shot list and event completion from 0.703 to 0.938 with self-designed shots, without sacrificing visual quality. Our results show the footage, not the plan, should drive the story.

---


### 360. [Locating the Root Apex and Root-Filling End on Periapical Radiographs:Heatmap Regression Vs YOLO Baseline](https://arxiv.org/abs/2612.33550)

**<font color=#1a73e8>作者：</font>** Muhammad Mustafa Shaha, Safia Baloch, Hussain Ahmed  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The distance from the end of a root canal filling to the radiographic apex is the main radiographic criterion of endodontic technical quality, yet published deep-learning tools mostly output a quality class rather than the two endpoints. We treat this as multi-instance landmark localisation (root apex and filling end for every root in a periapical radiograph) and ask whether heatmap regression or a YOLO detector is the better representation, as a methods comparison without clinical validation. On 261 public radiographs of undocumented origin we compare a bottom-up heatmap network with nine pseudo-box YOLO configurations and a keypoint-pose model, using 5x5-fold cross-validation grouped by tooth, validation-selected operating points and bootstrap confidence intervals. The median apex-to-filling distance is 21.6 px, so only strict matching radii bear on measurement. At those radii a heatmap advantage over the best detector, YOLOv8n, is not established: F1 66.9% vs. 64.5% at 8 px (difference 2.4, 95% CI 0.5 to 4.3; p = 0.19 after adjustment for 18 tests) and 49.1% vs. 48.7% at 4 px. At the loose, pre-specified 20 px radius the heatmap network leads (81.4% vs. 76.9%; difference 4.5, CI 2.8 to 6.3), in all five repeats and when each source set is held out. Pose regression is clearly worse at strict radii; a learned pairing head and a larger encoder do not help. The filling end is located far more reliably than the apex (mean error 2.7 vs. 7.0 px), which cannot simply be inferred from it (F1 42-46%); root recovery falls from 75% of pairs below 10 px to 38% at 40 px or more. On 1233 external radiographs (RCT-PEARL), F1 at 20 px fell to 73.7% (heatmap) and 70.6% (YOLOv8n), and under-filling screening reached only 20-30% sensitivity. No clinical utility is established: the data lack documented provenance, pixel spacing, a second annotator and patient identifiers.

---


### 361. [ZIPP: Fast and Pixel-Precise Refinement of 3D Reconstructions](https://arxiv.org/abs/2612.33552)

**<font color=#1a73e8>作者：</font>** Tianhan Xu, Tatsuya Harada  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward models reconstruct 3D scenes from hundreds of images in a single pass, but the resulting geometry often lacks precision. To improve accuracy, recent methods adopt bundle adjustment from classical structure from motion, jointly refining camera parameters and 3D points. However, establishing the required correspondences typically involves searching over large image regions or performing expensive multi-view reasoning. This step can take longer than the initial reconstruction. Our key observation is that the initial reconstruction, while imperfect, already tells us where to look for correspondences. When projected into other views, the predicted 3D points often fall within a few pixels of their true correspondences. Building on this observation, we introduce ZIPP, which refines 3D reconstructions by reducing correspondence estimation to local alignment. We show that a small CNN applied independently to each image suffices for accurate alignment. ZIPP reuses each image's feature pyramid across all overlapping image pairs to refine the projected locations of sampled points from coarse to fine, yielding precise correspondences for self-calibrating bundle adjustment. On ETH3D, ZIPP raises pose AUC at 1° from 23.3 to 87.1, achieving nearly identical accuracy to dense two-view matching while estimating correspondences over 300x faster at comparable resolutions. The gains span a wide range of scenes and scales, from individual objects captured in a handful of images to large indoor and outdoor environments reconstructed from thousands of views, and refinement consistently takes less time than the initial reconstruction. Trained in just 74 minutes on a single GPU, the same network improves camera accuracy across all eight feed-forward models we evaluate. Without retraining, ZIPP also improves COLMAP reconstructions, even for cameras with a 195° fisheye field of view.

---


### 362. [Remembering Who to Trust: A Human-in-the-Loop File Access Approval System with an Adaptive Trust Model for Linux](https://arxiv.org/abs/2612.33557)

**<font color=#1a73e8>作者：</font>** Sanchana Arun, Rushikesh K. Joshi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Most modern approaches towards Linux file access security try to take the human out of the loop. They load a policy and then never think about it again. This kind of static policy mechanism is efficient but also has its own weaknesses. In this paper, we ask what happens if, for a set of highly sensitive files, access requires approval from the administrator. The idea that we develop in this paper is that repeated human approval progressively build trust, whereas repeated human disapproval lowers it, requiring subsequent manual approvals to rebuild trust. In our model, an open() request on a protected file passes through a role based pre-filter, after which the calling process waits until an administrator either approves or denies it. Further, the model incorporates a learning mode, wherein, repeated manual approvals earn a window of automatic approval and repeated manual denials earn a window of automatic denial. These windows grow with continued trust or distrust up to defined upper bounds. The paper presents a systematic formulation and a prototype implementation of this model in the Linux 6.1 LTS kernel. The performance of the base model is compared against that of the learning model to show how approval fatigue drops as trust develops over time, and the prototype is evaluated to validate the formulation, bounds, and runtime overhead.

---


### 363. [Localized Deep Neural Actor-Critic for Decentralized Multi-Agent Reinforcement Learning: Finite-Time Global Convergence Guarantees](https://arxiv.org/abs/2612.33575)

**<font color=#1a73e8>作者：</font>** Wenbin Wang, Zhiyao Zhang, Jingjuan Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning on decentralized multi-agent systems is limited by a global state-action space that grows exponentially with the number of agents. Even a local action-value can depend on the whole of it, but local dynamics and a localized policy limit how fast that dependence spreads outward. Over such a policy class, the influence of a distant agent on a local action-value diminishes exponentially with graph distance, so value components and policy-gradient directions admit finite-hop approximations. Existing finite-time analyses exploit this structure with tabular, aggregated, or spectral critics, whereas deep critics have so far been analyzed with global inputs. In this paper, we propose a localized deep neural actor-critic method in which each agent trains a private finite-hop critic and exchanges scalar value estimates within its neighborhood. Because the finite-hop observation process is in general not Markovian, we use a conditional Bellman operator under the discounted occupancy distribution, whose fixed point is learnable by local temporal-difference updates and stays close to the value that the policy gradient requires. We establish a finite-sample bound for the projected neural critic in terms of its linearization and tangent-approximation errors, and propagate it into an $\mathcal{O}(1/\sqrt{T})$ rate for the projected gradient mapping and, under a gradient-domination condition on the localized class, for the policy gap above an explicit error floor, with each agent's critic input dimension and message count scaling with its $\kappa$-hop neighborhood rather than with the network. Experiments on ring and wireless random-access networks corroborate our theoretical findings.

---


### 364. [Learning to Decompose and Act: Landmark-Based Manager--Worker Policies for Generalized Planning at Scale](https://arxiv.org/abs/2612.33585)

**<font color=#1a73e8>作者：</font>** Michael Aichmüller, Hector Geffner  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Learning policies on small tasks that generalize zero-shot to orders-of-magnitude larger instances remains a core challenge in sequential decision-making. Generalized planning over symbolic PDDL domains isolates this combinatorial scaling problem from perceptual confounders, yet remains computationally hard: as object counts grow, both plan horizons and applicable actions explode---reaching tens of millions of actions per state---stalling primitive action policies and classical search planners alike. We introduce \method, a two-level relational hierarchy that decomposes tasks into single-atom subproblems drawn from automatically extracted necessary intermediate facts, called \emph{landmarks}: a manager selects the next landmark, and a worker generates primitive actions to achieve it. Both policies are Relational Graph Neural Networks that generate decisions autoregressively---predicate or schema, followed by object arguments---re-encoding each partial choice into the graph to avoid complete candidate enumeration while also breaking object symmetries. Crucially, both levels train \emph{independently} via polynomial, intentionally incomplete width-based search: the manager trains by RL against a planning-width based search whose structural capability limit forces scale-invariant decomposition, while the worker imitates plans from said search and replaces it at deployment. On the IPC 2023 learning track (training on $\le 40$ objects, testing up to $1461$), \method solves 91\% of test instances through greedy policy execution without backtracking, surpassing every learned policy or heuristic ($\leq\mkern-5mu 74\%$), and classical search planners including Fast Downward Stone Soup (70\%) and LAMA (65\%), reviving landmarks in their original role as subgoals.

---


### 365. [Plan Length Is Not Difficulty: Matched Planning Tasks and Weisfeiler-Leman Limits for Learned Heuristics](https://arxiv.org/abs/2612.33608)

**<font color=#1a73e8>作者：</font>** Vedant Khandelwal, Amit Sheth  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Planners are compared by coverage, but a drop in coverage does not show whether tasks have longer plans, need more search, or exceed what a learned heuristic's input can distinguish. We present Trident, a generator of classical planning tasks that separates these causes. Its matched groups pair a hard task with two controls that share its objects, ground action names, initial state, goal and optimal plan length. The tasks of a group differ only in which goal conditions each choice achieves. Trident certifies this length without search, by matching a replayed planted plan with a lower bound from disjoint action landmarks. Within 10 seconds, Fast Downward's LAMA-first and Lazy FF (lazy greedy search with FF) solve all 96 compatible controls, in which every combination of choices reaches the goal, but only 22 and 23 of the 96 hard tasks. A 300-second budget adds no hard task for LAMA-first and three for Lazy FF. The gap recurs on 96 new groups, under reordered and renamed task files, and for the SAT planner Madagascar, which solves all compatible controls and half the hard tasks. The hard tasks have many dead ends that delete-relaxation heuristics cannot recognize. Only A* with LM-cut and stubborn sets solves clearly more tasks in controls where these dead ends are recognizable. For learned heuristics, we show that for every k >= 2 one fixed STRIPS domain has an instance with two reachable states whose optimal plan lengths differ by one. Under two published graph encodings, the folklore k-dimensional Weisfeiler-Leman test does not separate these states, and dimension k+1 does. On generated sets with exact optimal costs, plan length tracks search effort within two of the generators and within each pair of source domains, but much less when the two pairs of the matched groups, or the three tasks of each group, are pooled. Sample tasks, their certificates and all run records are public.

---


### 366. [Whose Dream Are We Drawing? Creative Performance, Homogeneity, and Conformity to AI Ideas in Visual Creative Tasks](https://arxiv.org/abs/2612.33616)

**<font color=#1a73e8>作者：</font>** Fumeng Yang, Dhanya Krishnan, Simran Gawri 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> GenAI is entering creative work amid concerns that it may undermine human creativity. We examine how seeing pre-generated, curated AI ideas (i.e., images) affects creative performance, homogeneity across people, and conformity to AI ideas during exposure and one week later. In a preregistered online experiment, 209 participants completed shape-completion and metaphor-drawing tasks in Week 1 with no AI, a small set of common AI ideas, the same set with divergence instructions, or a larger, broader set. One week later, 154 returned to repeat both tasks without AI images. None of the AI conditions clearly improves creative performance. In Week 1 shape completion, the small set increases homogeneity for circles and conformity for both shapes; compared with no AI, the broader set increases conformity without clearly changing homogeneity; with divergence instructions, neither measure differs clearly from no AI. Conformity may thus show how AI ideas shape what people draw, beyond homogeneity.

---


### 367. [Videopus: Parallel Multimodal Evidence Seeking for Long-Horizon Video Understanding](https://arxiv.org/abs/2612.33620)

**<font color=#1a73e8>作者：</font>** Chengyu Fang, Chunguang Qie, Zhihan Yin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-horizon video understanding requires models to locate sparse evidence across extended timelines while preserving the visual detail needed for accurate reasoning. Existing agentic systems often inspect candidate intervals sequentially, repeatedly processing an interaction history. Moreover, local observations are usually summarized in text, making it difficult for the global reasoner to verify fine-grained visual details or connect evidence across intervals. We introduce Videopus, a multi-agent framework in which an Orchestrator coordinates interval-specific Executors. It has two components. Parallel Task Spawn groups inspections derived from the same evidence state into a concurrently executable batch. Multimodal Evidence Aggregation returns structured local findings with a compact set of supporting visuals selected from each Executor's input. The Orchestrator uses this evidence to resolve ambiguous descriptions and compare objects or event stages across the video. Local perception remains interval-specific, while global reasoning operates over a compact, visually inspectable evidence state. Videopus alternates parallel inspection with evidence-guided refinement. Across six video benchmarks, Videopus consistently outperforms the state-of-the-art methods while reducing token use and sequential rounds and increasing persistent-context reuse across reasoning turns.

---


### 368. [Designing Pooled Models for Families of Small Regression Tasks](https://arxiv.org/abs/2612.33623)

**<font color=#1a73e8>作者：</font>** Sarah Grewe, Jörg Frochte  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> For related regression tasks with few experiments each, one can train one single-task model per task or one pooled model that receives a description of the task as input. We argue that the gain of the pooled model is determined by its design. We derive two conditions: the inputs must have the same meaning in every task, and the order that the task encoding carries must be meaningful, as measured descriptors can provide. A counting argument shows that K tasks with d descriptors in general position cannot test even an affine dependence of the response level on the descriptors as long as K <= d+1. Splitting the response into shape and level gives expectations for a target task with full, few and no data. We test them on abrasive waterjet milling experiments with four materials, evaluated per task with nested model selection. With full data, pooling costs no significant accuracy. With ten experiments on a titanium alloy, it halves the median error from 19.3 to 9.8 %. The encoding decides this: with a reference-coded identifier, which is harmless in linear regression, the gain is lost. For a new metal, the response shape transfers, and five experiments suffice to correct its level.

---


### 369. [Joint Global Camera Calibration and Gravity Refinement from Learned Priors](https://arxiv.org/abs/2612.33626)

**<font color=#1a73e8>作者：</font>** Daniil Sinitsyn, Sergei Solonets, Daniel Cremers  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Global structure-from-motion relies on accurate camera calibration and orientation priors, yet these are often unavailable or unreliable for legacy imagery, wide-angle sequences, and multi-camera captures. This is especially damaging for global pipelines: they average many pairwise motions at once, so a shared calibration bias can affect every edge incident to the same camera group. In these collections single-image predictions need not be consistent across overlapping views. We address this gap with a structure-free front-end that enforces consistency among calibration, gravity, and relative pose before an SfM mapper builds tracks or triangulates points. The key ambiguity is that focal length and radial distortion can explain similar image-radius changes. Separating projective radial shape from Euclidean focal scale improves conditioning, while gravity reduces metric relative rotation to yaw and provides an uncertainty-weighted prior rather than a hard constraint. Scene scale, rig extrinsics, and absolute camera positions remain downstream reconstruction tasks. Across six datasets covering perspective, fisheye, and multi-camera imagery, it reduces GeoCalib's gravity inconsistency by 46-77%, attains the lowest full-model calibration error on five datasets, and improves incremental, global, and gravity-aligned SfM.

---


### 370. [LCD$^3$: Layout-Conditioned Diffusion for Dataset Distillation in Object Detection](https://arxiv.org/abs/2612.33631)

**<font color=#1a73e8>作者：</font>** Yue Cao, Mohsen Zardadi, Yu Hu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Object detection data contains a structural asymmetry that is easy to overlook in dataset distillation (DD). Each detection image couples a spatial layout with a visual realization. Layouts define detection targets through object categories and bounding boxes, while pixels instantiate these targets with particular object appearances and backgrounds. Although both forms can be redundant across a dataset, they play different roles. Layouts define the task distribution, so synthesizing them freely risks altering the detection problem. Visual realizations, on the other hand, are conditional samples attached to layouts. This motivates a separation principle: preserve and recombine layouts from the original data, then use generative priors to diversify their visual realizations. Based on this principle, we propose LCD$^3$, a layout-conditioned diffusion framework for object detection DD. LCD$^3$ constructs composite layouts from diverse groups based on scene-level embeddings. A layout-conditioned diffusion model then generates new images from these layouts, enriching object appearance and scene realization without discarding the spatial structure needed for detection. The generation process is grounded with semantically verified object crops to retain the original visual style. Experiments show that this separation between layout and realization produces more effective distilled detection datasets. LCD$^3$ consistently outperforms the previous state-of-the-art, OD$^3$, across the MS COCO and PASCAL VOC benchmarks using fewer objects per distilled image, e.g., a 12.5% mAP50 improvement at a 0.5% compression ratio on PASCAL VOC.

---


### 371. [Deformable Fabric State Estimation for Composite Forming via Physics-Informed Data Assimilation](https://arxiv.org/abs/2612.33648)

**<font color=#1a73e8>作者：</font>** Joel Janek Dabrowski, Harry Bowman, Reena Kapoor 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate state estimation of deformable materials remains challenging due to model uncertainty, contact interactions, and limited observational data. We apply a physics-informed neural network for state estimation in fabric-forming processes. Carbon-fibre fabric is modelled as a mesh of damped springs with frictional contact against a rigid tool over continuous-time. The approach is experimentally validated on a hemispherical tool and a fabric with a 15-by-15 grid of tracked markers by 3D vision. Sparse marker observations are assimilated during training, and performance is evaluated on held-out marker locations. In a ten-fold cross validation, the approach reduces prediction errors at unseen locations by 81.6% compared to the physics baseline. Furthermore, we show how accuracy increases with increasing assimilation data and how severe sparsity is handled. Our results demonstrate that physics-informed learning with data assimilation can reconstruct full-field deformable-system states from limited observations, providing a pathway toward digital twins and decision-making for composite manufacturing processes.

---


### 372. [VIPER: Scalable Volume Tracking for Economic Safety and Accountability](https://arxiv.org/abs/2612.33652)

**<font color=#1a73e8>作者：</font>** Zeta Avarikioti, Clemens Blum, Daniel Mader 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Proof-of-Stake blockchains secure hundreds of billions of dollars. To protect these funds, they deter forks by slashing validators that sign conflicting blocks, yet each colluding validator risks only its own stake. Since a fork can double-spend far more, recent protocols cap the value that can be safely finalized within an attack window, measured as the gross sum of all transfers. However, the gross sum overestimates the value at risk: a swap of equal value exposes nothing, and a chain of payments is at risk only once. As a result, these caps delay finality unnecessarily.
In this work, we present \sys, a protocol that finalizes the maximum volume that keeps double-spending unprofitable. To this end, we define the \emph{maximum double-spend value} (MDV) of a ledger and show that it equals the sum of the positive net positions of its clients. When honest clients release goods or services of equal value for the transfers they receive, the MDV bounds the gain of any coalition, up to bounded price fluctuations. \sys runs on top of consensus and finalizes a block only if every revertible part of the attack window has an MDV within the cap. We prove that a block finalized by \sys stays final and that no rule with this guarantee finalizes more.
On six months of Ethereum data, the MDV is $7\times$ to $20\times$ smaller than the gross sum for windows of 1 to 1{,}024 blocks. A protocol can thus finalize correspondingly more volume with the same stake. \sys applies to any protocol with a signed finality phase and can replace the gross sum in existing volume-bounded protocols

---


### 373. [Deep Graph Coarsening: Learning to Contract Edges](https://arxiv.org/abs/2612.33658)

**<font color=#1a73e8>作者：</font>** Moritz Marsch, Andreas Bergmeister, Stefanie Jegelka  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph coarsening reduces the number of nodes in a graph while preserving the structural properties that downstream tasks rely on. Classical coarsening methods are fixed algorithms designed heuristically to preserve a particular property of the graph, such as the low end of the Laplacian spectrum. They do not adapt to the graph domain at hand, and targeting a different property requires designing a new heuristic. We propose to learn the coarsening operator instead, directly from the objective it should optimize. We demonstrate that this is possible. Our general framework lets a graph neural network assign scores to the edges of a graph, and then contract a maximum-weight forest with a given number of edges. To address that the coarsening operation is discrete and non-differentiable, we use a straight-through estimator and smoothen the objective with noise. We evaluate our method using a Laplacian spectrum-preserving objective. Across nine graph datasets and three reduction ratios, deterministic inference outperforms the best classical baseline in 18 of 27 settings. Selecting the best of several coarsenings under the objective improves this to 23 of 27 settings and all nine datasets at the highest reduction ratio (75%). Notably, these include methods explicitly designed for this objective, whereas our method is general.

---


### 374. [The Quadratic Price of Coverage in Forward KL Contextual Bandits](https://arxiv.org/abs/2612.33664)

**<font color=#1a73e8>作者：</font>** Melihcan Erol, Chenghao Guo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In their recent work, Zhao et al. established fast rates for offline contextual bandits with forward KL regularization, but left open whether the quadratic dependence on single-policy coverage in their tabular upper bound is unavoidable. We answer this question affirmatively and identify the geometry behind this cost. For $S$ contexts, $A\ge3$ actions, inverse regularization strength $\eta$, and coverage budget $C$, we show that the minimax expected regularized suboptimality is $\Theta(\eta SAC^2/n)$ when $\eta,C\ge4$ and $n\ge\eta^2S\lfloor(A-1)/2\rfloor C^3$, with the logging policy and coverage budget known to the learner. The proof rests on a common Bregman viewpoint. Under bounded density ratios, forward KL is strongly convex in a norm weighted by the logging policy; this converts reward estimation error into a matching upper bound. Conversely, we construct rarely observed pairs of actions whose optimal ordering is statistically difficult to distinguish. These pairs expose weakly regularized directions in which estimation uncertainty forces the same quadratic dependence, even with Bernoulli rewards.

---


### 375. [IZ-TSP100: An Offline Dataset for Traffic Signal Control with Bus Priority at 100 IntersectionZoo Intersections](https://arxiv.org/abs/2612.33673)

**<font color=#1a73e8>作者：</font>** Philip-Roman Adam, Alexander Horn, Manas Gowda 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Learning traffic signal control from logged decisions often requires researchers to use the observations and rewards chosen during data collection. We introduce IZ-TSP100, an offline dataset that lets researchers reconstruct observations and rewards from vehicle records and study how bus priority affects other traffic. At 100 IntersectionZoo intersections with two to six signal phases, we evaluated 15 reinforcement learning policy configurations and 14 classical controller configurations on the same 20 demand realizations per intersection. The 58,000 two-hour episodes contain 104.4 million decisions with feasible-action masks, 6.26 billion vehicle observations within 250 m of the stop line on incoming lanes, and 194 million crossing records.
We also audited the IntersectionZoo demand generator across all 25,977 intersection scenarios in the release. We corrected four errors in how the generator assigns traffic counts to approaches, orders exits and identifies through movements. These changes determine which traffic movements a controller must serve. We also provide an optional capacity conditioning that reduces the demand where it exceeds what the signal can serve and re-times the signal for the reduced demand. Across the 25,760 scenarios with demand, it lowers the median share of scheduled vehicles that never enter the network from 20.1% with the corrected generator to 5.4%, while 41% of the scenarios still lose more than a tenth. We release simulation results for each scenario so researchers can select conditions suited to their experiments. In replay tests, 999 of 1,000 episodes reproduced every archived table exactly. In the remaining episode, all 1,800 control actions matched.

---


### 376. [What Makes a Humanoid Robot a Coach? Understanding Novices' Experiences and Expectations in Resistance Training](https://arxiv.org/abs/2612.33674)

**<font color=#1a73e8>作者：</font>** Jiyao Wang, Haozhe Li, Haoyu Ruan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> For novices lifting weights, coaching involves both learning how to move and judging whether to continue. Humanoid robots could use their hands to show how far to move and physiological signals to inform advice, yet how novices interpret and use this guidance as exercise demands change remains unclear. In a 2x2 Wizard-of-Oz study, a certified trainer teleoperated a humanoid coach for 48 novices, with contact and access to heart-rate (HR) information varied between participants. Participants completed four exercises across two phases; 44 were interviewed. Neither manipulation produced overall differences in ratings or expert-rated movement quality. With contact, trust in the robot's judgement varied across exercises and was highest for the seated shoulder press. Helpfulness declined less across phases with HR-informed than visual guidance. Interviews showed that hand targets clarified movement endpoints, while touches on the body could leave the intended adjustment or target muscle unclear. These findings inform how humanoid coaches communicate physical corrections and support novices as exercise demands change.

---


### 377. [MPGS-SLAM: Robust Metric Gaussian Splatting SLAM from a Single Plenoptic Camera](https://arxiv.org/abs/2612.33696)

**<font color=#1a73e8>作者：</font>** Qing Cheng, Binyu Fang, Clemens Heckmann 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Metric scale is what monocular SLAM lacks, and the usual remedy requires a second device. A focused plenoptic camera delivers images and decoded metric depth maps, yet the systems built on it stop at sparse odometry, and Gaussian splatting SLAM, which delivers dense and renderable maps, has no metric scale from a single camera. We present MPGS-SLAM, the first online metric Gaussian splatting SLAM for a single focused plenoptic camera. The plenoptic depth enters a metric bundle adjustment, a learned dense bundle adjustment with the depth as metric anchors, so poses and map are metric in every stage, and one scale per keyframe stops the depth's errors from bending the trajectory. This holds only if the depth's error is treated by its structure rather than as noise, so we model it hierarchically: a systematic bias calibrated once per camera, a per-frame scale error removed online by metric scale alignment while the prior's absolute scale is kept, and per-pixel noise entered as a weight. Guarded bundle-adjustment steps keep tracking stable on fast and low-texture stretches, where the image offers little to match and the depth few anchors. On LiFMCR, MPGS-SLAM lowers the metric trajectory error against the plenoptic odometry PRISM-VO from 84.86 to 7.06 mm, and from 413.97 to 11.55 mm on hard sequences, and it carries over to the SSPVO dataset. We also introduce LiFLab, to our knowledge the first dataset on which the depth of a plenoptic SLAM map can be evaluated against a reference depth sensor. On its four recordings MPGS-SLAM has the lowest trajectory error and the lowest depth error without scaling.

---


### 378. [The Direction of Feedback Can Determine Online Learnability](https://arxiv.org/abs/2612.33697)

**<font color=#1a73e8>作者：</font>** Shaoang Li, Jian Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study prediction with expert advice under temporal feedback graphs, in which each decision may use the gains of a prescribed set of other rounds. We show that reversing every observation, while preserving the same pairs of linked rounds, can change whether no-regret learning is possible. We construct acyclic graphs on $n$ rounds with two experts for which one direction forces regret at least $n/24$, while the reverse admits $o(n)$ regret. This separation exposes a limitation of the order-based approach of Gatmiry and Schneider (2024). Their upper bound can exceed the minimax regret by an unbounded factor, and their algorithm can incur linear regret on learnable acyclic graphs. We further show that on triangle-free graphs of maximum degree at most $\Delta$, the largest ratio between the regrets of the two directions is $\Theta(\Delta^{1/4})$, even at arbitrarily large prescribed girth. Our proofs characterize regret as the error of simulating a hidden comparator and use a construction that hides a single bit in one direction, while in the other each round can average the gains of rounds that resemble it.

---


### 379. [Insuring Agentic AI: Delegated Authority, Commercial Liability and Residual Financial Risk](https://arxiv.org/abs/2612.33699)

**<font color=#1a73e8>作者：</font>** Mohammad Saleh Torkestani, Taha Mansouri  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A manufacturer whose purchasing agent exceeds its authority may have to pay the supplier in full. Even if the parties agree that the software malfunctioned, what loss has the manufacturer suffered, and which part has it insured. This article argues that the appropriate unit of analysis is each head of loss arising from a delegated act. Drawing on English commercial law, selected European and North American comparisons and public insurance documents, it traces the consequences of an automated decision from the counterparty's entitlement through to the allocation of any recovery. Two otherwise identical orders illustrate the stakes. Under one trading agreement an internal approval failure leaves the buyer bound, while under another the supplier must await a second signature. Under a hypothetical endorsement the difference in indemnity is GBP 264,000, although the records of execution are identical. Further examples in recruitment and customer service show how a change in the timing of human intervention or in a customer's pre-existing rights alters the analysis. For firms negotiating cover, the practical question is whether the proposed wording responds to the obligation the firm is about to assume. A comparison of claims files under different trading agreements offers a way of testing how often this distinction matters in practice.

---


### 380. [Severity Resolution through Adaptive Metric Acquisition](https://arxiv.org/abs/2612.33719)

**<font color=#1a73e8>作者：</font>** Bipin Chhetri, Sandesh Poudel, Dipendra Karki 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Predicting CVSS metrics from a vulnerability description does not identify which additional facts are needed to establish its severity category. We present a severity-resolution framework that represents each vulnerability as a set of candidate CVSS v3.1 vectors, selects one metric question at a time, and reports a category when all remaining vectors agree. We evaluate eight supervised prediction-model families and fixed, greedy, and finite-horizon question-selection policies on 152,975 NVD-scored CVEs using chronological splits. When questions are answered using recorded NVD values, SecureBERT correctly resolves 88.1% of test CVEs within four questions, with 3.4% falsely resolved. DistilBERT achieves the highest two-question correct-resolution fraction of 50.9%. Two-step planning improves correct resolution over greedy category-entropy selection by at most 3.8 percentage points across the reported comparisons and performs worse in several larger-budget settings. When recorded CNA values supply the answers under hard filtering, false-resolution fractions range from 13.5% to 15.6% across three evaluated models at four questions. These disagreements are measured against NVD assessments rather than independently adjudicated truth. The results show that metric-prediction accuracy alone does not establish resolution reliability and support evaluating candidate-set inclusion, answer availability, and false resolution alongside correct resolution.

---


### 381. [HANS: Hierarchy-Aware Neuro-Symbolic Framework for Mixed Abstraction Labels](https://arxiv.org/abs/2612.33722)

**<font color=#1a73e8>作者：</font>** Bipin Chhetri, Deepika Giri, Avishek Kadel 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hierarchical taxonomies assign labels at different levels of abstraction, mixing broad categories that have class imbalance and parent-child dependency. This paper presents HANS, a Hierarchy-Aware Neuro-Symbolic framework that combines a transformer text encoder with a parent-abstraction prior and a differentiable hierarchy-consistency constraint. HANS supports interchangeable classification, Linear, Kolmogorov-Arnold Network (KAN), Neural ODE, and Hamiltonian heads. We evaluate HANS on the Common Weakness Enumeration (CWE) descriptions across five abstraction levels. Adding the hierarchy-aware parent prior to the linear classification head improves weighted F1 from 0.719 to 0.762 and macro F1 from 0.412 to 0.638. KAN plus logic achieves an accuracy of 0.786 with SecureBERT and 0.796 with RoBERTa. In a representative fixed-test analysis, the learned models produce hierarchy-consistent predictions without a decoding-time constraint. On an ontology-derived abstraction-rank axis, many errors are structurally close to the correct level, yielding 0.924 adjacent-tolerant accuracy against exact accuracy of 0.750--0.792. These results indicate that a low-cost structural prior can be more effective than added encoder or classification-head capacity for small, imbalanced text-classification problems with hierarchical, mixed-granularity supervision.

---


### 382. [UniCross: Unified Understanding and Generation across Satellite and Street Views](https://arxiv.org/abs/2612.33724)

**<font color=#1a73e8>作者：</font>** Zhexiao Xiong, Helen Lei, Tianyi Gao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A model can relate a satellite image to a street-level panorama of the same place in two ways: it can reason about how the two views correspond, or it can generate one view from the other. Existing methods address the two abilities separately, and the unified multimodal model we build on answers cross-view orientation questions close to chance level. We observe that both abilities rest on one correspondence that the known camera position and heading determine in closed form. Cross-view questions supervise this correspondence at single points, and cross-view generation supervises it in every direction. We therefore present UniCross, a single model trained jointly on a family of cross-view understanding tasks and on cross-view generation. For understanding, UniCross answers cross-view questions on orientation, camera localization, image retrieval, object matching and object attribute recognition. For generation, it completes the full 360-degree panorama from the satellite image, a quarter of the panorama and a text description. On UrBench, at locations excluded from our training questions, UniCross raises the accuracy on the five corresponding tasks from 38.5% for its base model to 64.4%, and on orientation from 25.5% to 90.6%. On CVG-Text, the LPIPS of its generated region is 0.46, below the 0.56 of the best general image generator given the same inputs. Compared with single-task training on the same number of samples, joint training raises orientation accuracy by 7.6 points and brings the generated panoramas closer to the real ones in DINOv2 similarity. Our code will be publicly available.

---


### 383. [Executed Feedback, Verified Fidelity, and Retained Lessons: Evaluating Agentic Translation of GEOS Dynamical-Core Routines from Fortran to JAX with ATOM-Translate](https://arxiv.org/abs/2612.33732)

**<font color=#1a73e8>作者：</font>** Jordan A. Caraballo-Vega, Mark L. Carroll, Jennifer Sleeman 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Modernizing Earth system model software requires numerical verification, measured performance gains, and reusable knowledge. We present the first part of a multi-part study of ATOM-Translate, a framework in NASA's Agentic Translation and Orchestration of Models (ATOM) project. (1) Across 28 trials on five GEOS FV3 dynamical-core tasks, a single agent using numerical repair matched the specialist team's seven-of-seven acceptance with 9 rather than 32 inference calls, motivating task-dependent selection of agent responsibilities. (2) In a profile-guided case, performance and acceleration agents used measured profiles to identify optimizations and generate revised JAX translations of the piecewise parabolic method routines xppm and yppm. The implementation passed 1,368 held-out comparisons against compiled Fortran and achieved a minimum $1.526\times$ speedup on the tested larger CPU tiles, while remaining slower on smaller diagnostic tiles. (3) An agent-generated setup lesson halved inference calls for executing another routine, from two to one in each of three guided runs; a neutral reminder produced no reduction, and numerical acceptance remained unchanged. The translated code was fixed, isolating the benefit to execution setup. Separately, a lesson-review and qualification pathway captured a precision recommendation for future evaluation. Independently executed evidence and provenance link implementations, evaluations, and proposed lessons. These findings establish an initial foundation for agentic scientific software modernization, combining translation repair, measured optimization, and reusable guidance with the verification and traceability needed to build trust.

---


### 384. [FlowFloor: Flow Matching with Informed Initial Distribution and Curriculum Learning for VLSI Floorplanning](https://arxiv.org/abs/2612.33737)

**<font color=#1a73e8>作者：</font>** Miquel Alberti-Binimelis, Pablo Agustin Martin-Torres, Yilihamujiang Yimamu 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce FlowFloor, a flow matching framework for constrained VLSI floorplanning that jointly generates block positions and shapes. By constructing an instance-informed source distribution that directly encodes design constraints and connectivity, FlowFloor learns straighter transport trajectories and requires fewer integration steps than uninformative priors. Crucially, since this straightness persists during training, single-step estimates of the final layout remain reliable, enabling a staged curriculum that directly optimizes differentiable physical-design objectives. Ablations confirm that this informed prior substantially outperforms Gaussian and uniform baselines. Pairing the rapid candidate generation of flow models with the accuracy of an optimization-based legalizer, FlowFloor closely matches Intel's reference solutions on FloorSet-Lite, with average increases of only 0.81% in total HPWL and 0.08% in area while eliminating all hard constraint violations. Finally, we introduce a topological diversity metric to quantify structural variation and diversity retention across generated candidate pools spanning HPWL-area Pareto fronts. Code and model weights are publicly available.

---


### 385. [SPADE: Sparse Attention for Video Diffusion Transformers Without the Knee](https://arxiv.org/abs/2612.33740)

**<font color=#1a73e8>作者：</font>** Debopam Sanyal, Pranav Maneriker, Divya Kothandaraman 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video diffusion transformers spend a large share of their inference compute on self-attention. Training-free block-sparse attention cuts this cost by computing only a few key blocks for each block of queries (a row). We show that the methods that reach high sparsity share a knee, that is, an abrupt failure mode. The fidelity of generated videos degrades slowly up to about 94% sparsity and then deteriorates sharply. We trace the knee to two causes: rows that are left with almost no exactly computed key blocks, and blocks that are skipped and dropped instead of being approximated. We find that while calibrated and adaptive budgets do not fix this knee, a uniform per-row budget with approximated skipped blocks removes the knee. With this motivation, we introduce SPADE, which approximates each skipped block with a query-anchored summary. The summaries also improve other block selections that give every row a minimum budget. As the sparsity at which a video breaks varies from prompt to prompt, SPADE also optionally certifies each attention call from exact attention on a few sampled queries and raises the budget of calls that fail the check. On VBench prompts and at 12 sparsity levels from 80% to 99%, SPADE lowers LPIPS by up to 71% relative to the baselines and by up to 19% relative to the uniform budget. At 97% sparsity, SPADE breaks no video, while 69-79% of the baseline videos are broken (LPIPS above 0.5). Further, we provide a CUDA kernel that computes a SPADE attention call up to 27x faster than dense attention and up to 2.1x faster than a baseline's reference kernel at equal sparsity.

---


### 386. [WalkHazard: A Benchmark for Sidewalk Hazard Reconstruction from Consumer Phone Captures](https://arxiv.org/abs/2612.33755)

**<font color=#1a73e8>作者：</font>** Nandi Yang, Zhizheng Liu, Liu Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world sidewalks are full of hazards, such as lifted slabs, wide cracks, and broken pavement, which significantly affect the safety and comfort of walking pedestrians as well as micromobility vehicles including delivery robots and powered wheelchairs. Reconstructing and measuring these hazards is crucial for urban infrastructure inspection, accessibility compliance, and stress testing sidewalk robots in simulation. Survey-grade laser scanning can provide accurate reconstruction, but it is slow to deploy and process. Consumer phone captures offer a more accessible alternative, yet existing 3D reconstruction benchmarks average error over the whole scene without scoring the hazards. We introduce WalkHazard, a benchmark for sidewalk hazard reconstruction, consisting of twelve Los Angeles sites with 17 hazard spots, each scanned with a multi-station terrestrial laser scanner to provide ground truth. We capture the same spots using an iPhone and evaluate twelve reconstruction methods. We further propose a Hazard Index that scores whether a reconstruction recovers the hazards without false alarms, and a Traversal Success Rate that measures how a delivery robot fares on each reconstruction in simulation. Our findings show that current models lack consistent metric scale and accurate camera poses on sidewalks; with the phone's LiDAR scale and ARKit poses, the best multi-view models match the phone's LiDAR with fewer false alarms. However, even the best methods still find only about half of the laser-measured hazards, and geometry scores do not predict the robot's outcome at a given spot. Code and data will be released for future research.

---


### 387. [Quality-Blind Detection of Settling in Agentic AI Loops](https://arxiv.org/abs/2612.33758)

**<font color=#1a73e8>作者：</font>** Shiqiang Wang, Herbert Woisetschläger  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In an agentic AI loop, a generator proposes a change, an evaluator accepts or rejects it, the accepted change is applied, and the cycle repeats. The loop usually cannot see the true quality of what it produces, so practitioners often give it a fixed budget of rounds. With this practice, the loop may continue running even after it has stopped improving, which wastes compute and may also end up with a worse quality than stopping earlier. In this paper, we propose a stopping algorithm that detects whether a loop has settled based on a quality-blind detector, which sees only the artifact and the evaluator's accept or reject decision. We first show that no quality-blind detector can tell whether the quality is increasing or decreasing. It can at most tell how much the quality could still change. To measure that change, we hash any artifact into a sketch whose update is a round's edit. On the path of sketches, a coherence metric measures the share of the recent updates' magnitude that carries a net edit distance in the artifact. Once a loop has settled, its successive edits no longer change the artifact in a common direction. We approximate the value that the coherence takes at that point by a closed-form function. Our algorithm, named LoopStop, scores each change by its coherence relative to that value and accumulates the scores over the rounds that changed the artifact. A rejected round enters the sum as a change of magnitude zero, so that a loop whose evaluator has stopped accepting is covered by the same accumulation. Across multiple families of loops, we find that on average LoopStop achieves higher quality at fewer rounds than adaptive baselines and running to the budget.

---


### 388. [Design-Space Analysis of Plug-and-Play Diffusion for PDE-Constrained Inverse Problems](https://arxiv.org/abs/2612.33764)

**<font color=#1a73e8>作者：</font>** Seungjun Lee, Namhoon Kim, Shinjae Yoo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Plug-and-play (PnP) diffusion has emerged as a powerful paradigm for solving inverse problems, with recent successes extending beyond general imaging tasks to scientific domains. However, its practical deployment in PDE-constrained inverse problems remains underexplored, with the associated design choices not yet systematically studied. We study three inference-time controls: the number of inner updates, the correction start time, and the PDE penalty strength. Through extensive experiments on full-waveform inversion, data assimilation, and topology optimization, we map the resulting accuracy-efficiency trade-offs across these controls. We also provide a Jensen-gap analysis showing that the inference-time correction bias scales jointly with the diffusion noise level and the curvature of the objective, explaining why corrections are most effective in later stages and why stronger PDE penalties shrink the reliable correction window. Across all tasks, the best configurations, constant inner updates in a selective later interval, fall in the regime indicated by the analysis and form the Pareto frontier between quality and cost within this design space.

---


### 389. [Minimax Regret in Extensive-Form Games with Unknown Trees](https://arxiv.org/abs/2612.33765)

**<font color=#1a73e8>作者：</font>** Yuheng Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study regret minimization in extensive-form games with perfect recall and trajectory feedback. The player learns its information sets and available actions only as it encounters them. For games with $H$ stages, $d$ information set and action pairs, and losses in $[0,1]$ at each stage, we develop an algorithm for $T$ episodes of play that achieves $\widetilde{\mathcal{O}}(\sqrt{HdT})$ regret against adaptive opponents with high probability. This improves the regret bound of Adaptive FTRL by a factor of $\sqrt{H}$ and matches the minimax lower bound for general action sets up to logarithmic factors. The algorithm requires no prior knowledge of the tree or its size and updates only the nodes on the sampled trajectory. Our main idea is to use empirical action frequencies to regularize the policy as the tree is revealed. Averaging these frequencies over time allows us to control the regularization cost along an entire path even when the weights at different nodes increase in different episodes.

---


### 390. [Adaptive Distillation via Online Drift Projection for Exemplar-Free Class-Incremental Learning](https://arxiv.org/abs/2612.33767)

**<font color=#1a73e8>作者：</font>** Hongye Xu, Bartosz Krawczyk  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Exemplar-free class-incremental learning requires a model to recognize old classes without storing their images. As the encoder evolves, cached class prototypes become stale at different rates. How can we identify the classes that need more protection during training? We propose Online Drift Projection (ODP), which estimates class-wise drift by projecting stored prototypes into the evolving feature space. We learn the projection on current-task images using bidirectional alignment and cycle consistency. The displacement of each projected prototype determines how strongly we weight its class in knowledge distillation. On CIFAR-100, TinyImageNet, and ImageNet-100, ODP improves over AdaGauss and DPCR. Results on pretrained CUB-200 are mixed. In matched single-seed comparisons on CIFAR-100, TinyImageNet, and pretrained CUB-200, drift weighting improves final accuracy by 0.87-1.03 percentage points over uniform distillation. Diagnostic analyses show that the estimated displacements track oracle displacements and that classes with larger oracle displacements tend to suffer more forgetting.

---


### 391. [BiSF-Net: A bidirectional skip fusion network with multi-kernel attention decoding for IoMT-integrated thyroid nodule segmentation](https://arxiv.org/abs/2612.33770)

**<font color=#1a73e8>作者：</font>** Mehreen Kanwal, Seungun Park, Yunsik Son  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A teleultrasound service that receives thyroid scans from several clinics must delineate nodules in images acquired under different conditions. We investigate how a change in image source affects segmentation and whether a small set of local annotations can improve transfer. We propose BiSF-Net for the image analysis stage of an Internet of Medical Things workflow in which a remote service returns a nodule mask for clinical review. Two rounds of bidirectional feature exchange combine fine boundary detail with information about surrounding tissue. At each decoder stage, an attention-guided block fuses the responses of three kernel sizes with a learned Choquet integral, and a second learned Choquet integral combines the auxiliary training losses. We evaluated BiSF-Net offline against 13 alternatives on two public thyroid ultrasound datasets. With 4.98 million trainable parameters, BiSF-Net achieved the highest mean Dice score in both comparisons, reaching 0.8659 on the TN3K test set and 0.8368 in five-fold cross-validation on DDTI. The corresponding intersection over union scores were 0.7847 and 0.7423. In a separate transfer experiment, the TN3K-trained model achieved a Dice score of 0.6595 on DDTI. Adaptation using labels from 20% of the DDTI development set raised Dice to 0.7978, and the median average symmetric surface distance fell from 8.42 to 3.76 pixels on the 224x224 evaluation grid. The improvement in both overlap and boundary accuracy supports evaluating a shared model on local scans and assessing the benefit of adaptation before introducing it at a new site.

---


### 392. [Whether to Distill Across Modalities: An Exact Gain Identity and a Decision Rule](https://arxiv.org/abs/2612.33771)

**<font color=#1a73e8>作者：</font>** Dae Ung Jo, Daeho Um  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Cross-modal knowledge distillation trains a student in one modality using a teacher in another, but teacher accuracy alone does not determine whether distillation helps. Although mixing teacher outputs with labels can reduce the effect of noise in the training labels, teacher outputs may also introduce variation unexplained by the student's input and alter the student's bias. To characterize this trade-off, we derive an exact gain identity for students with a fixed linear solution map under squared loss. The gain over supervised training on labels alone is quadratic in the mixing weight, and we identify conditions under which six scalars determine the gain curve and optimal weight. We further prove that criteria which ignore the student's labels do not determine whether distillation is beneficial. We therefore develop a gain estimator that reuses the student's existing labeled data together with unlabeled pairs to decide whether and how much to distill, without additional labels or a validation sweep. Experiments on six real-world multi-modal datasets show that existing distillation methods can degrade student performance, whereas our gain-based rule reduces that degradation and, in our main policy comparison, improves on supervised training on average. Our code is available at this https URL.

---


### 393. [MARGENT: Measuring the Marginal Value of Delegation in Agentic Systems](https://arxiv.org/abs/2612.33775)

**<font color=#1a73e8>作者：</font>** Yuning Yang, Jingxuan Li, Yizhou Zhao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic systems increasingly rely on specialized agents to improve reasoning, but each additional interaction consumes computation and may leave an answer unchanged or even corrupt a correct one. Existing systems often follow fixed interaction patterns or select calls using query features and model confidence. These signals do not directly establish whether another agent can improve the candidate answer already under consideration. This raises a fundamental question: When is additional intelligence worth it? We introduce MARGENT, a trainable framework for a manager that must either commit to its current answer or delegate to a sub-agent. By comparing commitment and delegation from the same manager-generated state, MARGENT measures the marginal value of a call and distills shortest successful branches into supervision for useful delegation and timely stopping. Re-collecting these branches after manager updates extends the same principle to recursive self-improvement. Across four reasoning benchmarks, the best single-call oracle captures 91.7% of the measured multi-call oracle gain on average. Trained managers improve their own pre-delegation accuracy by 17.1 percentage points with 0.53 sub-agent calls per question. On development data, roughly one selected call matches three forced calls on MMLU-Pro and outperforms them on AQuA-RAT. Iterative experiments further examine how refreshing supervision adapts delegation to a changing manager. These results support allocating additional computation according to its marginal value at the current reasoning state, with both useful calls and timely commitment learned from measured outcomes.

---


### 394. [MedDriftWM: One-Step Medical World Models via Multi-Positive Drifting for Treatment Planning](https://arxiv.org/abs/2612.33778)

**<font color=#1a73e8>作者：</font>** Md Rifat Ur Rahman, Md Abtahi Majeed Chowdhury  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Choosing a cancer treatment means comparing how a tumor would evolve under each option, yet a retrospective cohort records only one treatment and one follow-up scan per patient. Medical world models tackle this by generating treatment-conditioned follow-up images and scoring them for outcome, but current models rely on multi-step diffusion, so each simulated follow-up costs tens to hundreds of network evaluations, limiting how many treatments a planner can try. We present MedDriftWM, an action-conditioned 3D medical world model trained with generative modeling via drifting, which simulates a follow-up scan in one forward pass. Drifting estimates its training field from many data samples per condition, but in a world model each condition is observed once, so prior drifting world models use a single positive. We show this gives sample spread that carries no information about the true response spread, which makes risk-aware planning ill-posed. We therefore borrow, for the tumor-change feature of each sample, the responses of comparable patients who received the same treatment, weighted by a kernel on their histories; its equilibrium is a Nadaraya-Watson estimate of the conditional response law, with an explicit bias-variance trade-off. We characterize the bias of null-sample accentuation at the correct answer and give a planning regret bound in which one-step generation shrinks the Monte Carlo term by $\sqrt{T}$ at equal compute, where $T$ is the number of diffusion steps. On HCC-TACE-Seg and MU-Glioma-Post, MedDriftWM gives the lowest tumor error at the cost of a deterministic network (15-47x faster than latent diffusion), the most stable multi-visit rollouts, the best energy score of the response distribution, and the expected lipiodol difference between TACE regimens; on a semi-synthetic benchmark with known counterfactuals, it has the lowest counterfactual error and planning regret.

---


### 395. [Online Search-Augmented Reinforcement Post-Training for All-Atom Protein Design](https://arxiv.org/abs/2612.33788)

**<font color=#1a73e8>作者：</font>** Yanjing Li, Shayaan Uddin, Kieran Didi 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Improving pretrained all-atom protein generators toward downstream biophysical objectives remains challenging. Reinforcement-based post-training can adapt the generator but is expensive for long denoising trajectories, while inference-time search improves candidate quality without updating the model. We introduce Search-Augmented Reinforcement Post-Training (SARP), which combines trajectory-free endpoint-based reinforcement with temporary supervision on high-reward endpoints discovered through reward-guided search. Across small-molecule binder, enzyme-design, and DNA-binder design tasks, SARP improves design quality under standard sampling. In small-molecule binder design, SARP decreases binding energy by up to 14.6 REU and RF3 min-iPAE by up to 2.2 Å relative to the pretrained model in the standard benchmark and also generalizes to five more held-out ligand targets. Across five enzyme targets, SARP produces 42.2 unique successes per 100 designs, compared with 11.2 for the pretrained model and 35.6 for DGPO. On three held-out DNA-binding targets, SARP achieves the best average min-iPAE, DNA-aligned backbone RMSD threshold pass rate, and ipTM, increasing the unique pass rate to 8.33%, compared with 3.33% for the pretrained model and 6% for DGPO. Independent AlphaFold3 cross-evaluation supports the original design-task improvements. Gradient analysis reveals increasing conflict between search supervision and reinforcement, motivating adaptive supervision schedules. Overall, SARP provides an effective post-training framework for all-atom protein generation without additional inference-time search.

---


### 396. [Auditing Causal Teleconnections: An Identification-First Framework for Regional SST and Extreme Precipitation in ERA5](https://arxiv.org/abs/2612.33790)

**<font color=#1a73e8>作者：</font>** Pradyumna Sripada, Tiffany Soerianto, Nate Sheibley 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Observational studies routinely link sea-surface temperature (SST) variability to extreme precipitation in the western United States, but a correlation is not a causal estimand, and causal-discovery algorithms applied to coupled ocean-atmosphere data rest on assumptions (acyclicity, no hidden confounding) that such systems often violate. We propose an identification-first workflow in which causal discovery is advisory: discovery output is projected onto an explicit graph, the adjustment set is derived from that graph with Pearl's backdoor criterion, and the resulting estimate must survive a fixed battery of falsification, holdout, and sensitivity checks before it is reported. We demonstrate the workflow on ERA5 monthly reanalysis (1979-2023) for two western-US regions. The target estimand is the risk difference in 90th-percentile precipitation extremes caused by warm regional SST anomalies during the October-March (ONDJFM) cool season in the Pacific Northwest. Inverse-probability weighting (IPW) estimates 0.146 (95% CI 0.026, 0.237) and a doubly robust (DR) estimator 0.160 (95% CI 0.040, 0.245). The effect remains positive in a 2000-2023 temporal holdout with nuisance models fit on 1979-1999 (IPW 0.180; DR 0.066), is null in California, and does not survive broad, non-graph-based covariate adjustment. These boundaries are reported as results, not omissions: the contribution is a transparent template for stating what a climate-ML causal claim does and does not support.

---


### 397. [Thermal Infrared and Visible Image Registration via Structural Evidence-Guided Residual Field Reconstruction](https://arxiv.org/abs/2612.33794)

**<font color=#1a73e8>作者：</font>** Ligen Shi, Chang Liu, Yufei Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Differences in imaging mechanisms and spatial sampling complicate correspondence estimation between thermal infrared and visible images. Moreover, viewpoint differences and scene depth variations can introduce spatially varying misalignment. A registration method based on structural evidence-guided residual field reconstruction (SE-RFR) is proposed. The geometric mapping is represented as the sum of a global similarity transformation and a continuous residual field. Phase structure and contour geometry are fused through adaptive compatibility estimation and bidirectional reliability assessment. Thin-plate splines guide local correspondence refinement at native resolution, while Gaussian radial basis functions reconstruct the residual field. The compensation magnitude is adaptively determined by observation noise and geometric constraints. Experiments were conducted on four datasets, including two public datasets and two self-collected datasets acquired using different dual-spectrum imaging systems. SE-RFR achieved an overall registration success rate of 97.65\% at a threshold of 20 visible-image pixels. On three of the four datasets, the normalized median error was reduced by 21.5\%--58.5\% relative to the best baseline on each dataset.

---


### 398. [HoSAFC: Adaptive Structure-Attribute Fusion with Cut-Guided Learning for Attributed Bipartite Graph Clustering](https://arxiv.org/abs/2612.33810)

**<font color=#1a73e8>作者：</font>** Xiaoya Kuang, Longlong Lin, Ruikun Luo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Attributed bipartite graph clustering aims to partition target-side nodes into disjoint clusters by jointly exploiting cross-type interactions and node attributes. Although learning-based methods achieve success, they still either separate representation learning from clustering or transform the bipartite graph into a unipartite target graph, which may obscure bipartite-specific interaction patterns and have sub-optimal empirical performance. To overcome these limitations, we propose HoSAFC, a cut-guided attributed bipartite graph clustering framework with adaptive structure-attribute fusion. Instead of directly collapsing the bipartite graph into a dense unipartite graph, HoSAFC induces complementary topology-aware and attribute-aware higher-order target-side relations from the original bipartite interactions and target-side attributes. Then, it adopts two dedicated branches to encode structural and attribute information separately, followed by a node-wise adaptive fusion mechanism that combines the two views according to node-specific evidence. Finally, HoSAFC introduces a reliability-weighted higher-order cut objective to promote compact intra-cluster association and clear inter-cluster separation over induced target-side relations, thereby providing explicit guidance for cluster formation during optimization. Extensive experiments on five real-world attributed bipartite graphs show that HoSAFC consistently outperforms thirteen representative competitors.

---


### 399. [Progressive 4D Gaussian Splatting for Dynamic Scene Rendering](https://arxiv.org/abs/2612.33815)

**<font color=#1a73e8>作者：</font>** Jiacong Chen, Xipeng Fan, Qingyu Mao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 4D Gaussian Splatting (4DGS) has achieved high photorealistic representation and impressive rendering speed for dynamic scene reconstruction. However, existing 4DGS-based methods are designed for fixed-rate representations, which prevents transmission for on-demand applications unless multiple rate-specific models are generated. In this paper, we propose Prog4DGS, a post-hoc framework that converts pretrained 4DGS representations into a single progressive representation, enabling flexible rate-quality control across multiple operating points. Prog4DGS achieves this by decomposing Gaussians into a compact base layer and successive enhancement layers, enabling progressive transmission of the representation. To construct effective progressive layers, we first introduce spatio-temporal importance-guided layering, which jointly considers spatial and temporal Gaussian contributions to organize primitives into ordered layers. Based on these ordered layers, we propose a stochastic level distillation strategy to refine the reconstructed quality of early levels by aligning them with the complete Gaussian model. Additionally, to facilitate progressive transmission, the refined layers are further compacted by progressive Gaussian layer compression while preserving reconstruction quality across progressive levels. Extensive experiments on multiple datasets and 4DGS baselines demonstrate that Prog4DGS delivers high-fidelity rendering across progressive levels, while substantially reducing storage cost compared with existing 4DGS-based methods.

---


### 400. [M(IS)USE: Measuring Unrequested Data Access and Actions by Proactive AI Assistants](https://arxiv.org/abs/2612.33818)

**<font color=#1a73e8>作者：</font>** Wanda Guo, Mengxiao Wang, Nitesh Saxena  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Proactive AI agents like Muse AI and Grok Bot often rely on standing permissions to carry out narrowly defined tasks. These permissions leave open whose records a search should return, what a recipient should learn, and when the assistant may contact the user. In this paper, we study five Android assistants and propose the MISUSE framework which combines static analysis with controlled offline replay to measure how access checks and filtering decisions shape the records and fields that client routines return. For Muse, we also examine runtime permission records, two controlled scheduling trials and four cases from everyday use.
Permissions and match counts can obscure how much data a client processes. In one replay, Muse reported one match but returned eleven message bodies. Muse withheld private event details in both scheduling emails yet broke five of six promises to pause weekend updates in a single portfolio task. Researchers can apply the same framework to other agents by comparing each task's requirements with the data the client returns, the information recipients receive, and the timing of the agent's communications.

---


> [!TIP]
> 当前位于：**351-400**（第 8/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
