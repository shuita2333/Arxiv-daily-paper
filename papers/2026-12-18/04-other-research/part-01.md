# 📦 其他研究 | 2026年12月18日

> 本类共 **261** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-261](./part-06.md)

---

### 1. [Deep Monkey Studio: An AI-Native Platform for Programmable 3D Worlds](https://arxiv.org/abs/2612.25151)

**<font color=#1a73e8>作者：</font>** Wenpeng Zhang  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI-assisted 3D creation requires addressable objects with data, behavior, and runtime state, together with feedback from execution. We present Deep Monkey Studio, an AI-native platform combining a modular engine, programmable scenes, and tool-driven agents. The platform connects engineering and 3D models, live data, 2D/3D editing, scripts, plugins, domain computation, physical simulation, and cross-platform delivery, making a 3D world an environment that can be constructed and operated over time. Deep Engine provides WebGPU rendering, programmable materials, render-graph scheduling, a shared resource budget, and browser/native execution interfaces. Asset, scene, and execution contracts connect these capabilities to editors and agents; agents operate through a tool gateway, revision checks, receipts, and persistent checkpoints. We articulate the design motivation from Vibe Coding to Vibe World and use industrial scenes to explain the integrated workflow. Recorded results from 86 targeted tests and engine comparisons characterize selected software behaviors and operating costs. A 1,000-object fixture records seven draw calls while exposing startup and dynamic-update costs. We discuss the environment interfaces this architecture can provide for AI for Science and world-model research, distinguishing available mechanisms from research capabilities still to be evaluated.

---


### 2. [How Do We Know It Is Better? Truth, Validity, and Evaluation in Behavioral Simulation of Virtual Humans](https://arxiv.org/abs/2612.25197)

**<font color=#1a73e8>作者：</font>** Soraia raupp Musse  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Claims of improvement in computer vision and machine learning are commonly supported by comparisons against reference annotations or ground truth. Behavioral simulation poses a different epistemic problem. Crowd behavior, virtual human motion, navigation, gaze, social interaction, and decision-making are intrinsically variable: under apparently equivalent conditions, several outcomes may be behaviorally plausible. A real-world observation therefore establishes what happened, but not necessarily everything that could have happened. Indeed, even the same population exposed to apparently equivalent conditions on another occasion may behave differently, with both outcomes remaining equally valid manifestations of real-world behavior. This paper examines the consequences of this discussion for evaluating crowd and virtual human simulation. Drawing on research in behavioral simulation and philosophy of scientific modeling, we discuss truth, empirical agreement, validity, reliability, and usefulness. We argue that ``better'' should not be equated with proximity to a unique observed outcome. Instead, claims of improvement should be grounded in multiple complementary dimensions, including empirical fidelity, coherence, plausibility, behavioral diversity, generalization, robustness, explanatory validity, and application validity.

---


### 3. [A Self-Improving Rubric-Generation Agent for Machine Learning Paper Reproduction](https://arxiv.org/abs/2612.25198)

**<font color=#1a73e8>作者：</font>** Zheng Zhang, Dewei Feng, Kefei Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Evaluating agents on long-horizon scientific workflows requires detailed, task-specific criteria that credit meaningful intermediate progress. PaperBench provides such criteria for machine learning paper reproduction through expert-written hierarchical rubrics, but creating them is expensive and difficult to scale. A rubric-generation agent could automate this process, yet its quality would ordinarily depend on a manually designed prompt and workflow. We ask whether such an agent can instead improve itself from experience. Starting from a minimal single-pass generator, an editor proposes revisions to its shared generation policy while keeping model weights fixed. A validation gate accepts only candidates that improve an objective combining Code Development projected score calibration, full rubric paper-derived requirement coverage, and Code Development matched-leaf agreement. The selected agent is frozen before evaluation on papers held out from optimization. On a fixed split of 20 PaperBench papers, optimization accepts four updates within 30 rounds. We additionally compare against a substantially more detailed author-designed policy, created with AI assistance but without access to development metrics, optimization outcomes, or held-out results. Across 330 held-out submissions, the final agent reduces MAE from $0.1276$ to $0.0943$, raises Spearman correlation from $0.8269$ to $0.8950$, and raises hierarchical coverage from $0.6868$ to $0.7627$. These results show that validation-gated self-improvement can improve a reusable rubric-generation policy that transfers to papers held out from optimization.

---


### 4. [Touching the Virtual, Seeing the Physical: Hybrid Simulation for Cultural Heritage in Multi-User VR](https://arxiv.org/abs/2612.25203)

**<font color=#1a73e8>作者：</font>** Wilhelm Kerle-Malcharek, Niklas Gröne, Karsten Klein 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Immersive technologies are continuously evolving, and virtual archaeology is a research area profiting from these developments. This paper presents a novel approach to simulating light conditions within archaeological monument reconstructions using a collaborative virtual reality system. By integrating physical 3D-printed objects as tangible light sources, the system bridges the gap between the physical and digital worlds. The system uses HTC-Vive trackers, a server-client model, and standalone headsets to provide a low-cost , wireless environment. We demonstrate our approach using the Maxentius mausoleum and oil lamps as examples, and discuss how this tangible interaction model enhances archaeological hypothesis testing.

---


### 5. [AeroMaps: Selective Transfer of Consumer-Map Interaction to Pilot-Facing Electronic Flight Bags](https://arxiv.org/abs/2612.25216)

**<font color=#1a73e8>作者：</font>** Yukta Chikate  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Electronic Flight Bags (EFBs) already provide map-centric navigation, weather, traffic, and flight-planning functions, so map-centricity alone is not a research contribution. AeroMaps studies a narrower question: which consumer-map interaction patterns can be selectively transferred to pilot-facing software without obscuring aviation-specific state, provenance, or operational boundaries? The iOS prototype, implemented in SwiftUI and MapKit, integrates airport search, direct waypoint construction, weight-and-balance planning, fuel/reserve summaries, weather-briefing structures, ADS-B traffic integration, GPS route progress, deterministic risk-oriented planning, and an inspectable decision trace. The paper contributes an explicit selective-transfer rule, a native provenance view for planning stages, and an evidence-boundary model that separates implemented, simulated, and proposed components. A ten-task structural audit characterizes functional locality, while a counterbalanced pilot-study protocol defines task time, errors, backtracking, NASA-TLX, SUS, situation-awareness probes, and trace comprehension as outcome measures. Unlike a claim that a familiar map automatically improves safety, the proposed evaluation treats speed, correctness, awareness, and inspectability as joint criteria.

---


### 6. [PDF Looker Pro: an open-source annotating PDF reader and document editor](https://arxiv.org/abs/2612.25222)

**<font color=#1a73e8>作者：</font>** Chengxi Zhang  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Portable Document Format (PDF) readers are abundant, but open-source readers that write into a PDF rather than beside it are not: most either render the page and keep annotations in a sidecar, or depend on a large commercial-grade engine. This paper describes PDF Looker Pro, a desktop PDF reader, annotator and page editor whose PDF layer is written from scratch in TypeScript and whose only runtime dependency is the this http URL rendering engine. We report the engineering rather than a new algorithm, because the interesting failures in this kind of system are invariants that are easy to state and easy to violate. Three are examined in detail: an incremental annotation writer must rebuild a page's /Annots from ``existing minus replaced, plus new'' or it will duplicate every annotation on every save and resurrect every deleted one; a whole-document rewrite must materialise attributes a page previously inherited, or flattening the page tree silently resizes and reorients it; and merging two documents must renumber every reference in the incoming object graph while copying stream bytes verbatim. The annotation model keeps two representations of each mark, a standard subtype for interoperability and a private dictionary for lossless round-tripping, and the paper is explicit about the cost of that duality. The system is verified by 789 behavioural assertions over 31 suites --- 734 against the browser build and 55 against the packaged application --- and we report the defects that methodology caught, including one the authors introduced into the harness itself, together with the case in which it gave a false sense of coverage. The application is 17{,}323 lines of source over 47 files, MIT licensed, and publicly available.

---


### 7. [TimeFolder: An Adaptive Compression Framework for Time-Oriented Data Visualization](https://arxiv.org/abs/2612.25249)

**<font color=#1a73e8>作者：</font>** Ut Gong, Tan Tang, Weichen Sun 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Visualizing ultra-long time-oriented data presents challenges such as overplotting and obscured patterns, while traditional compression techniques often fail to preserve critical visual details. To address these challenges, we introduce TimeFolder, a general-purpose data compression framework grounded in the Minimum Description Length (MDL) principle. TimeFolder treats compression as a visual communication task, minimizing visual information loss while adapting to different visualization contexts. To demonstrate its general applicability, we define four Visual Information (VI) functions, each tailored to a specific visualization goal, showing how TimeFolder customizes compression based on analytical needs. We evaluate the framework through two real-world case studies, airport scheduling and temperature trend analysis, comparing its performance against standard techniques such as PAA and RNNA. Quantitative and qualitative results demonstrate that TimeFolder consistently preserves essential visual patterns while improving interpretability and maintaining compression efficiency. This work advances visualization-aware compression as an approach to making complex temporal data more accessible and meaningful across diverse domains.

---


### 8. [RoVeRSI: Rolling-Verified Recursive Self-Improvement from Noisy Feedback in Batched Data Streams](https://arxiv.org/abs/2612.25282)

**<font color=#1a73e8>作者：</font>** Hui Liu, Ziwei Wu, Ziwei Dong 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recursive self-improvement (RSI) enables AI agents to revise their own configurations using feedback on their behavior, offering a path to automated improvement with less manual engineering. In industrial systems, this improvement must continue as user needs and operating conditions change. Providing high-quality feedback for such ongoing evolution can require costly human review or specialized evaluation infrastructure. A more natural choice is to leverage feedback that is generated through everyday user and system interactions and can reflect the evolving needs and conditions of the deployment environment. Yet these readily available signals are often noisy, e.g., incomplete, inconsistent, or incorrect. Although many RSI methods have demonstrated gains by repeatedly optimizing agents against reliable feedback on fixed task sets, applying the same process to noisy feedback can reward a modification for reproducing an error in the feedback that motivated it, even when it does not help on subsequent tasks. To tackle the challenge of continual improvement from noisy feedback, we introduce RoVeRSI in this work, a ROlling-VErified workflow for Recursive Self-Improvement. RoVeRSI proposes changes from incoming feedback and evaluates their effects on subsequent tasks that did not inform their generation or selection. Evidence accumulated across these tasks guides merging, while continued verification of merged changes supports their retention, revision, or removal. Both learning and verification use the same noisy feedback stream, without requiring a separate source of clean supervision. Experiments on an internal industrial dataset and a public continual-learning benchmark show that \roversi can evolve incrementally as new batches of noisy feedback arrive, achieving higher held-out performance than the evaluated RSI baselines while preserving most of its clean-feedback gains.

---


### 9. [Toposes as Bridges for Verifying Semantic Interoperability Across Lifecycle Bill-of-Materials Views](https://arxiv.org/abs/2612.25357)

**<font color=#1a73e8>作者：</font>** Thomas Paviot, Virginie Fortineau, Samir Lamouri  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This paper introduces a symbolic AI workflow that combines knowledge representation (geometric theories, bridge morphisms) with automated reasoning (SMT solving) to verify semantic correspondences between heterogeneous data models and to diagnose why they fail. It targets interoperability between engineering, manufacturing and service Bill-of-Materials views in product lifecycle management, where data exchanged between platforms may be structurally correct yet semantically wrong. Schema-matching, ontology-alignment and model-transformation approaches help build correspondences, but rarely give formal evidence that a transferred fragment keeps its meaning. The method encodes schemas as geometric theories and correspondences as bridge morphisms, following Caramello's "Toposes as Bridges" program, and uses SMT solving to decide whether a fragment preserves meaning under stated applicability conditions or, if not, to localize the obstruction. Three layers are evaluated: a pedagogical Part-Material example; a curated aerospace-style eBOM/mBOM/sBOM case with 16 entity sorts, 77 function symbols and 33 axioms; and a public NIST benchmark used as a reproducible coverage study. Over 31 solver-backed checks, median runtimes range from 2.8 ms to 204.9 ms, all below 1 s. On the NIST data, the method supports exact manufacturing-to-inspection correspondence for 56 of 60 runs (93.3%) and traces the four unmatched runs to identifier-level obstructions. Symbolic AI can thus deliver verifiable semantic-assurance evidence on bounded lifecycle-integration corridors.

---


### 10. [Neural Posterior Inference by Bayesian-Informed Losses](https://arxiv.org/abs/2612.25367)

**<font color=#1a73e8>作者：</font>** Adrian Schlosser, Maximilian Lewald, Adrian P. Schirra 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Bayesian inverse problems provide principled image reconstruction together with posterior uncertainty estimates, but accurate inference often requires computationally expensive iterative solvers. We introduce a deterministic deeplearning framework that uses Bayesian-Informed losses during training and does not require precomputed reconstruction targets (ground truth). In the linear-Gaussian setting, our models learn both the Wiener posterior mean and posterior covariance vector actions. We further extend this principle beyond linear-Gaussian inference to MAP estimation for generic nonlinear inverse problems. Experiments on masking, convolutional responses, and lognormal signals show close agreement with conventional state-of-the-art reference solutions, achieving reconstruction peak signal-to-noise ratios (PSNRs) of approximately 60 dB, strong Fourier-domain agreement, and over 95% agreement for covariance-vector products. At 1024 x 1024 resolution, the learned inference operators provide speedups of up to 1000 compared with iterative reference inference. These results demonstrate that objective-driven neural networks can provide fast approximations of both Bayesian reconstruction and uncertainty while retaining the structure of the underlying inference problem.

---


### 11. [Predicting Next-Year Wildfire Burn Probability Across Canada from Real-world Observations](https://arxiv.org/abs/2612.25373)

**<font color=#1a73e8>作者：</font>** Francisco Emiliano Lopez, Toluwaleke Olutayo, Gaétan Marceau Caron 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Canadian wildfires pose a growing threat to ecosystems, communities, and infrastructure, highlighting the need for reliable spatial predictions of wildfire risk. While process-based simulators (such as BurnP3/BurnP3+) are widely used for long-term hazard assessment, they are not designed to forecast interannual variations in observed fire activity. In this work, we develop a national-scale, 100~m resolution data-driven AI model, trained on observed burned areas rather than simulator outputs, that predicts next-year wildfire burn probability from forest structure, fire history, human influence, and pre-season weather. We evaluate the model against process-based simulators in two out-of-sample settings: spatial holdout testing on the 2023 and 2025 fire seasons against the national BurnP3 map, and a retrospective forecast on the 2026 fire season against the latest BurnP3+ map. In both, the data-driven model concentrates more of the observed burned area in its highest-ranked pixels than the simulator, achieving a mean AUC-PR lift (over a random baseline) of 2.07 versus 1.44 in geographically held-out regions for 2023 and 2025, and 5.2 versus 3.4 across $544$ million pixels nationally for 2026. However, predictive skill drops in held-out regions relative to training regions and varies substantially across provinces. Moreover, both approaches underestimate total burned area in 2026. These findings demonstrate the potential of training data-driven models for annual wildfire risk prediction while highlighting their complementary role alongside process-based simulators for long-term hazard assessment.

---


### 12. [Complementary Internal Responses for Input-Level Backdoor Detection in Text-to-Image Diffusion Models](https://arxiv.org/abs/2612.25377)

**<font color=#1a73e8>作者：</font>** Tianxin Chen, Wenbo Jiang, Junru Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Text-to-image (T2I) diffusion models are widely used to generate high-quality images but remain vulnerable to backdoor attacks. Attackers can inject backdoors into the text encoder, the denoising network, or both to control generated content. Existing input-level defenses use generated images or internal signals from the denoising network. However, these defenses use signals obtained after text encoding, leaving internal encoder responses unused. We observe that full-prompt embedding interpolation reveals MLP response trends across encoder layers and regional self-attention changes in the denoising network that help distinguish backdoor prompts from clean prompts. In this work, we propose Complementary Internal Responses for Input-Level Backdoor Detection (CoReDet), which interpolates full-prompt embeddings toward those of an empty prompt. CoReDet analyzes the trend of MLP activation responses across text encoder layers and measures changes in cross-attention and self-attention outputs in the denoising network at the first denoising step. We compare CoReDet with six state-of-the-art input-level defenses across nine representative backdoor attacks in T2I diffusion models. Extensive experiments show that CoReDet achieves the highest average AUROC, backdoor detection rate, and accuracy of 96.54%, 97.74%, and 88.11%, respectively. The text encoder detector also strengthens denoising-based defenses against text encoder attacks.

---


### 13. [Magnitude-preserving Discriminators Enable Efficient GANs](https://arxiv.org/abs/2612.25388)

**<font color=#1a73e8>作者：</font>** Nick Yiwen Huang, Jackson Woodleigh, Aaron Gokaslan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> GANs are appealing because they generate sharp images with a single forward execution. Recent works have stabilized GAN training, but FID may still plateau on diverse datasets like ImageNet-256 even as training remains stable. We identify severe growth of discriminator activation magnitudes as a hidden pathology accompanying this plateau. Our analysis shows that adversarial training permits the discriminator to increase empirical real-fake separation by amplifying already-discriminative responses, without necessarily improving the underlying representation. Motivated by this observation, we redesign R3GAN's network components to preserve activation magnitudes statistically. Across a roadmap of configurations, we perform diagnostic ablations showing that the gains depend primarily on the discriminator redesign. We train all generators and discriminators from scratch, without pretrained discriminator features. The resulting R3GAN2 models reach FIDs of 2.12 with 17M parameters, 1.60 with 61M, and 1.52 with 131M on class-conditional ImageNet-256. At 1 NFE, this is substantially more efficient than competing diffusion and autoregressive methods, and than prior GAN baselines too (e.g., 10x fewer parameters than StyleGAN-XL for similar FID). We also train directly in pixel space, achieving FIDs of 1.65 on CIFAR-10 and 2.19 on FFHQ 256x256, where our generator achieves comparable FID to StyleGAN-XL with fewer than half as many parameters. In sum, identifying and removing this discriminator magnitude pathology yields a new SOTA in FID/parameter efficiency for GANs. Code: this https URL

---


### 14. [Wearable haptic feedback for medical and combat medic training: a critical review of sensing, actuation and validation](https://arxiv.org/abs/2612.25393)

**<font color=#1a73e8>作者：</font>** Ramisa Anan, Rohan Devikoppa Shreedhara, James Maas 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Wearable haptic interfaces offer a potential means of supplementing visual medical simulation with task-relevant touch cues, yet advances in flexible sensors and actuators do not establish that these systems reproduce clinically meaningful sensations or improve procedural skill transfer. This critical narrative review integrates selected literature on tactile and force sensing, wearable actuation, virtual reality training and physiological signal characterization. We distinguish component demonstrations from integrated interfaces and educational validation, and compare candidate technologies against requirements for palpation, pulse recognition, tissue discrimination and simulated puncture. The synthesis identifies trade-offs among spatial localization, sustained force, dynamic stimulation, conformability, calibration and portability. We propose a task-to-cue framework that links reference measurements to rendering targets and independent validation endpoints. Evidence for portable, fingertip-level systems in combat medic training remains insufficient to establish clinical equivalence or training effectiveness. Future work should prioritize reproducible calibration, multimodal integration, controlled task-level evaluation and assessment of retention and transfer. This framework provides engineering priorities without assuming that any reviewed device has been validated for field deployment.

---


### 15. [SegFactuals: Formalising and Generating Counterfactual Explanations for Semantic Segmentation](https://arxiv.org/abs/2612.25396)

**<font color=#1a73e8>作者：</font>** Nikolai Röhrich, Bastian Weißmüller, Andreas Wiedholz 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Counterfactual explanations, i.e., visualisations of the closest possible world in which a model would have decided differently, are intuitive and actionable. Yet, counterfactual explanations for 2D segmentation are under-specified, as it is unclear which pixel-level predictions a counterfactual should change. Segmenters make safety-critical decisions, e.g., in driving or healthcare, and when they mislabel an object, users need an explanation for that object, not for the whole image. Thus, we formalise Segmentation Counterfactual Explanations (SCEs) at the object level: with the rest of the scene fixed, what small and plausible change to this object (e.g., a car) makes the segmenter label it differently (e.g., a truck)? We introduce SegFactuals, to our knowledge the first method targeting SCEs. It is model-agnostic and training-free: an off-the-shelf inpainter repaints only the queried object, steered by the segmenter's gradients. We further translate established properties of counterfactuals into evaluation metrics for SCEs, and adapt existing methods to SCEs as baselines. On Cityscapes, COCO and ISIC, SegFactuals flip 7.4, 12.9 and 19.5 percentage points more pixels than the best generative baseline and change the object semantically rather than adversarially. Code: this https URL

---


### 16. [The Name Is Not the Tool: Measuring Stale Authority in the Model Context Protocol](https://arxiv.org/abs/2612.25397)

**<font color=#1a73e8>作者：</font>** Xuechun Luo, Ray Zhang, Haoyu Zhou 等 18 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agents call tools through the Model Context Protocol, and many hosts remember a user's approval under the tool's name. A server can later change what the tool accepts but keep the name, so the approval covers an interface the user never saw. No one has measured how often real servers widen what a stored approval covers, or how defenses fare on such changes. We replay a public log of tool-list changes against the approval a name-keyed host would store, and search each change for an argument the stored definition rejects and the new one accepts. We find one in more than a quarter of the changes, and real hosts we tested, with remembered approval enabled, send such arguments without asking again. Among the shipped defenses we replayed, those that hold a changed tool for the user flag most changes; those that flag fewer let widened calls through, miss description changes, or refuse tools without asking. We contribute this measurement, host and label evidence that the gap can matter, and a replay of existing defenses.

---


### 17. [A Closed-Form Per-Frequency Variance Term for the Ancestral Sampler of Blurring Diffusion](https://arxiv.org/abs/2612.25401)

**<font color=#1a73e8>作者：</font>** Mario Pascual-González, Saúl De los Reyes-Pérez-Cejuela, Ariadna Jiménez-Partinen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The ancestral sampler of a diffusion model draws each reverse step from the posterior of the forward process, with the network's estimate in the place of the clean image. Even with the exact denoiser, this step has the right mean and too little variance. By the law of total variance it drops the uncertainty that remains about the clean image, and the loss adds up when the steps are few. Existing corrections obtain that uncertainty from the network with extra training or extra evaluations. They do not cover blurring diffusion, whose forward process treats each frequency differently. We show that for blurring diffusion the dropped variance has a closed form per frequency when the data are modelled as independent Gaussian frequencies with the measured spectrum. Adding this term makes every step draw from the exact reverse transition of that model with the exact denoiser. A chain that starts from the forward marginal then keeps it for any number of steps and any time grid. The term costs no extra network evaluation, no training and no tuned parameter. For any data, the term is an upper bound of the average dropped variance of each frequency.

---


### 18. [MoMo: Incremental Motion Modeling for Efficient Monocular 4D Gaussian Reconstruction](https://arxiv.org/abs/2612.25425)

**<font color=#1a73e8>作者：</font>** Yunze Wei, Lily Goli, Alec Jacobson  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 4D reconstruction from a single casual video is highly underconstrained. One of the competitive directions for solving monocular dynamic reconstruction remains the low-rank motion model, popularized by Shape of Motion (SoM). In SoM, the movement of every Gaussian is modelled as a blend of a small set of shared rigid motion bases, which regularizes the reconstruction and keeps it compact. We analyze the behaviour of the motion bases over two monocular reconstruction benchmarks and find that SoM's basis optimization leads to overfitting the training views after a mere three to five bases, and that additional bases do not accurately reflect the rigid body motion in the scenes. To solve these problems, we propose MoMo, a progressive bases optimization scheme that starts with only one prominent motion per scene and adds a basis only where the remaining track residual is high, optimizing the number of bases for each scene individually. MoMo matches SoM's novel-view quality on the DyCheck and NVIDIA datasets with fewer bases, 8.1 and 6.0 on average instead of 10, and fewer motion parameters, and it assigns its bases to the moving parts of the scene.

---


### 19. [Capturing High-Frequency Features Using HF-Boost Based Spectrally Adaptive Physics-Informed Neural Networks](https://arxiv.org/abs/2612.25426)

**<font color=#1a73e8>作者：</font>** Ridham Patel  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural networks are known to exhibit spectral bias, often learning low-frequency components faster than high-frequency components. This limitation is especially important in scientific machine learning, where sharp gradients, boundary layers, shocks, and oscillatory solutions may carry substantial high-frequency content. We propose HF-Boost, a spectrally adaptive physics-informed neural network (PINN) training strategy that monitors the PDE residual in Fourier bands and increases the PDE-loss weight when high-frequency residual energy is prominent. On Burgers' equation and additional benchmark PDEs, the method improves high-frequency-region accuracy relative to fixed-weight PINN baselines.

---


### 20. [A Laboratory Model for Studying a Simplified Transformer](https://arxiv.org/abs/2612.25429)

**<font color=#1a73e8>作者：</font>** Natan Kruglyak  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A Transformer used in practice is a complex model with many interacting components. This makes it difficult to understand what each component does and how the model learns to solve a task. To study these questions, we propose a laboratory model: a simplified Transformer applied to a test problem that is simple enough to examine in detail. The simplified Transformer used here has neither softmax in the attention mechanism nor normalization layers. The problem is to find a prescribed motif in a cyclic binary text and mark all positions at which it occurs. In this setting, we construct an explicit solution and show how positional attention and a feed-forward network work together. We also study conditions on the positional coefficients, extend the construction to several motifs, and examine what can happen during learning.
The extension of this construction to texts over a finite alphabet with more than two letters will be presented in a subsequent paper.

---


### 21. [Agent Identity Fabric (AIF): A Distributed Trust Architecture for Agentic AI](https://arxiv.org/abs/2612.25435)

**<font color=#1a73e8>作者：</font>** Vipin Rathi, Rudraksh Rawal, Jishan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI agents increasingly interact with critical systems through tool calls, yet existing authorization mechanisms often rely on transferable bearer tokens, operation-level permissions, and centralized identity management. These mechanisms provide limited protection against token replay, unauthorized arguments, and delayed revocation of delegated authority. We present the Agent Identity Fabric (AIF), a distributed trust architecture for enforcing verifiable identity, delegation, revocation, and fine-grained authorization in agentic AI systems. AIF introduces a fail-closed gateway that mediates every tool call through five sequential security checks: mutual TLS (mTLS) authentication, Demonstrating Proof of Possession (DPoP), live token introspection, ledger-backed verification of agent registration, delegation chains and revocation status, and argument-level policy enforcement. A permissioned Hyperledger Fabric ledger maintained across three organizations distributes control over identity and authorization state through majority endorsement policies. AIF employs bounded caching to balance authorization latency and revocation responsiveness. We evaluate AIF using UNMS, a 5G network management system where seven AI agents interact with an O-RAN stack through 75 tools. On a single-server testbed, mediated tool calls achieved median latencies of 7.2 to 8.0 ms across seven benchmark runs, with cached ledger lookups below 0.1 ms. Direct ledger reads increased median latency to 20.8 ms. Following revocation, the median time to the first rejected call was 25.05 s with a 25 s cache lifetime and 4.10 s without caching. These results demonstrate the feasibility of distributed, ledger-backed authorization for AI agents and quantify the trade-off between enforcement latency and revocation responsiveness.

---


### 22. [LaDrive: End-to-End Driving Can Be Simpler Than You Think with World-Action Models](https://arxiv.org/abs/2612.25437)

**<font color=#1a73e8>作者：</font>** Efstathios Karypidis, Eloi Zablocki, Alexandre Boulch 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Planning a safe trajectory requires anticipating how the driving scene will evolve. World-action models (WAMs) predict the future scene together with the ego actions, so that the future itself supervises planning. A central choice is the space in which the future is predicted, since it determines what the model learns to anticipate and, in turn, what the plan can rely on. Many recent WAMs predict in the latent space of a video generator, learned to reconstruct pixels. Vision Foundation Model (VFM) features provide a more semantic representation, but are likewise learned without planning in mind. We therefore propose LaDrive, which learns a compact prediction space on top of frozen, general-purpose VFM features, shaped jointly by forecasting and planning. A tokenizer and a single transformer are trained end-to-end to predict future scene latents and ego actions, while a reconstruction loss preserves information from the VFM features. LaDrive learns from driving demonstrations alone, using a single front camera. Experiments show that the learned latent space is key to strong planning, outperforming raw VFM features and representations learned for reconstruction or forecasting alone. Despite its simplicity, LaDrive achieves strong performance on NAVSIM, generalizes zero-shot to HUGSIM, and drives well in closed loop on Odyssey and AlpaSim, often outperforming substantially more complex models. We provide the implementation code and model weights at this https URL.

---


### 23. [Auditing Recall of Named Entity Recognition Systems via Representative Sentence Sampling](https://arxiv.org/abs/2612.25443)

**<font color=#1a73e8>作者：</font>** Nischal Subedi, Cencheng Shen, Peng Zhao  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A deployed named entity recognition (NER) system's misses leave no trace in its output, so its recall on a new, unlabeled corpus cannot be measured from predictions alone. We run several heterogeneous NER systems on one corpus and treat their disagreement as capture-recapture data. We show that classical capture-recapture estimators fail in deployment through two errors of opposite sign. False-positive singleton spans inflate the estimate by a closed-form amount, and mentions missed by every system cause an underestimate that we prove no output-only method can correct. Labeling predicted spans removes the first error but not the second, because the second lies in the sampling frame rather than the estimator. We therefore change the frame. Representative sentence auditing annotates a uniform sample of sentences and corrects a system-derived proxy, giving a design-unbiased mention total and a design-consistent pooled recall, both with intervals. Proxy quality affects only interval width, and a 50-sentence pilot decides when output-only estimates suffice. Across 17 settings on eight corpora, 200 audited sentences estimate the mention total within 0.9-5.3%, where 1,000 labeled clusters err by up to 23.6%, and recall within 2.9 points with 91-97% interval coverage.

---


### 24. [ISACMoE: Modality-Specific Expert Adaptation with CSI-Anchored Selective Fusion for Multimodal Wireless Inference](https://arxiv.org/abs/2612.25446)

**<font color=#1a73e8>作者：</font>** Md Raihan Uddin, Alireza Mohammadhosseini, Alireza Ebrahimi Dorcheh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reliable connectivity for connected vehicles and autonomous robots depends on understanding how surrounding geometry and motion affect wireless propagation. Radar and LiDAR provide complementary observations of these conditions, yet incorporating their information into wireless inference remains challenging: independently pretrained communication and sensing encoders produce representations with different physical meanings, spatial structures, and feature statistics. We propose ISACMoE, a multimodal architecture that integrates these heterogeneous pretrained models through a compact trainable interface while keeping their backbones frozen. The central contribution is to separate modality-specific adaptation from communication- directed fusion. Dedicated residual experts adapt each modality before interaction, while channel state information (CSI) serves as the reference for selectively retrieving and incorporating sensing evidence. This design preserves modality-specific processing and produces a common communication representation for channel estimation, direction-sector prediction, and angular inference. We evaluate ISACMoE on Multimodal-Wireless, which couples synchronized sensing observations with ray-traced wireless channels in simulated vehicular environments. Using CSI, temporal Radar observations, and LiDAR point clouds, the proposed interface improves in-distribution channel and direction-sector inference over shared adaptation, with the clearest benefits in LiDAR- containing configurations. Frozen-representation probes further demonstrate its utility for angular estimation. Our experimental results establish a practical foundation for reusing pretrained sensing and wireless models in communication-aware perception, opening a path toward environment-assisted beam management and channel inference for connected vehicles, autonomous robots, and industrial wireless networks.

---


### 25. [Multi-Shift Consensus Distillation for Single-Model Inference](https://arxiv.org/abs/2612.25458)

**<font color=#1a73e8>作者：</font>** Weichuang Shao, Iman Yi Liao, Tomas Henrique Bode Maul 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Test-time adaptation (TTA) for DHAuDS typically adapts models independently to individual corruption categories, requiring multiple models for multi-category deployment. We propose Multi-Shift Consensus Distillation (MSCD), which exploits correspondence among differently corrupted versions of the same test samples. MSCD uses category-specific teachers, weighted teacher consensus, and knowledge distillation to produce a single student model for inference across all corruption categories. Across 24 settings involving three audio models and four DHAuDS benchmarks, MSCD improves over 'CoNMix-based TTA' in 22 settings, achieving a mean performance improvement of 4.03 percentage points.

---


### 26. [When Do Attribution Graphs Recover Model Interactions? A Held-Out Audit for Feature Modules](https://arxiv.org/abs/2612.25463)

**<font color=#1a73e8>作者：</font>** Ehsan Moradi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When do feature attributions reveal which inputs a predictor uses together? Under a common product distribution for background and evaluation, the connected components of the positive covariance graph of exact marginal Shapley values identify the finest additive partition. Yet two predictors can have the same joint distribution of predictions and attributions observed without the corresponding inputs while their material interaction rates differ. We measure how often a four-prediction contrast exceeds a chosen magnitude among admissible queries. At a 2\% prevalence cutoff, rates of 2.25\% and 1.6875\% give the two predictors different feature groups. Simultaneous intervals establish which features belong together or apart across prevalence cutoffs. If an analyst needs to confirm just one proposed partition, we use independent queries to test its spanning trees and all pairs crossing its groups. In a controlled experiment, moving one weak edge to create a second route between groups raised exact recovery from 56.39\% to 80.23\% at fixed cost. With one route, 2,048 draws per pair and 0.5\% background prevalence, the one-sided audit recovered the partition with probability 99.994\%. The single-partition test confirmed it with probability 96.27\%, whereas simultaneous all-pairs intervals established it with probability 2.35\%. At 1\% background prevalence, both confirmation probabilities fell below $10^{-14}$. The value of testing one partition depends on how far the crossing rates lie below the cutoff.

---


### 27. [Geometry-Conditioned Post-Training: Teaching Diffusion Priors to Use Exact Measurement Geometry in Inverse Problems](https://arxiv.org/abs/2612.25473)

**<font color=#1a73e8>作者：</font>** Xin Zhao, Nico Scherf, Robert Trampel 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pretrained diffusion models provide powerful image priors for inverse problems, but training-free methods often require expensive sampling for each new observation. Exact Posterior Score (EPS) offers an alternative: it reformulates linear inverse problems with Gaussian measurement noise as a denoising task with an exact training target, enabling a pretrained diffusion model to be post-trained and reused across operators. However, an exact learning objective alone does not guarantee efficient adaptation. A pretrained denoiser must still learn to exploit the constraints imposed by each operator, particularly under limited post-training and sampling budgets. We propose geometry-conditioned post-training, which uses known measurement geometry to guide both network computation and the allocation of prediction and supervision. A lightweight residual branch applies the full normalized EPS covariance to backbone features, while a dedicated head learns to recover image content along selected modes under direct supervision. An orthogonal output decomposition assigns the selected modes to the head and preserves the backbone prediction elsewhere. The resulting restoration model serves 5 operator families without operator-specific fine-tuning. On FFHQ and ImageNet, our 5-step model achieves higher PSNR than matched-exposure EPS fine-tuning and 6 training-free solvers at their evaluated inference budgets, with lower online latency than the latter. After seeing only 1 million training images, its 5-step PSNR already exceeds that of EPS fine-tuning trained for 3 million images and evaluated at 20 steps on both datasets. Code and trained models are available at this https URL.

---


### 28. [Improving Counterfactual Action Faithfulness for Surgical World Models](https://arxiv.org/abs/2612.25474)

**<font color=#1a73e8>作者：</font>** Ziyan Wu, Zhongpai Gao, Benjamin Planche 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> SAFE (Surgical Action-Faithfulness Evaluation) benchmarks command response in surgical video world models and consequence accuracy where exact outcomes are known. Across five datasets, it combines same-frame command edits, tool/tissue tracks, and clinical judgments. Open models retain $50-98\%$ of logged motion under stop commands. We propose SurgVerse, a method combining chunk-relative commands, replay pairs, and real failures. It improves stopping on all five datasets while leaving residual motion. Matched ablations show that failure data improves grasp/release responses, while replay pairs improve stopping, reach, and return. Thirty-nine blinded clinicians rate command following $1.57$ points higher than the fine-tuned baseline (1--5 scale). On appearance-transferred LapGym, replay pairs lower false success from $15.0\%$ to $1.7\%$ on five always-failing policies across two training seeds. In SurRoL, they improve tool tracking but predict success in $18/24$ fast grasps that all fail in execution. We believe SAVE and SurgVerse will help researchers build and evaluate surgical world models that follow commands faithfully and predict their consequences reliably.

---


### 29. [Cross-Dataset Transfer in Open-Set Writer Identification: From Hand-Drawn Circles to Handwritten Pages](https://arxiv.org/abs/2612.25488)

**<font color=#1a73e8>作者：</font>** Md Raihan, Thomas Gorges, Lukas Hüttner 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-set writer identification requires assigning samples from known writers to their identities while rejecting samples from unseen writers. Most writer-identification benchmarks use full handwritten pages with rich textual context. The ICDAR 2026 CircleID competition instead asks the model to identify writers from a single hand-drawn circle, making writer-specific cues sparse and out-of-distribution rejection the primary objective. We propose a competitive CircleID pipeline based on DINOv2, LoRA, NetVLAD, and multi-prototype ArcFace with cluster-level open-set rejection. In a post-competition evaluation, it reaches 65.166% top-1 accuracy on the private leaderboard, surpassing the published winning score of 64.801%. Rather than proposing a new architecture, we analyze which components of this pipeline transfer from isolated circles to full handwritten pages. We reconstruct CircleID-style open-set protocols for CVL and Historical-WI using Known, Pseudo-unknown, and Unknown writer pools, distinct from prior closed-set retrieval protocols. Our experiments show that the representation-learning components transfer more reliably than the CircleID-specific rejection rule. While the DINOv2 + LoRA + NetVLAD + ArcFace backbone remains effective on page-level data, the cluster-based OOD rule drops by 11.4 percentage points on CVL and 5.2 percentage points on Historical-WI relative to the best rejection rule on each dataset because page-level protocols provide only one test sample per known writer. A joint train-and-test clustering rule achieves 74.67% open-set top-1 accuracy on CVL with a three-seed ensemble, while multi-prototype Mahalanobis rejection performs best on Historical-WI at 54.13%. These results show that representation learning transfers robustly across datasets, whereas effective open-set rejection depends strongly on per-writer test-sample density.

---


### 30. [LockStep: Detecting Low-Rate Backdoor Poisoning in Code Models from Training Dynamics](https://arxiv.org/abs/2612.25530)

**<font color=#1a73e8>作者：</font>** Xiang Lan, Bowen Xu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Recent evidence suggests that backdoors can be implanted with surprisingly few poisoned samples. This creates an asymmetry: while implanting a backdoor may require only a handful of poisoned samples, identifying those samples hidden among a massive training corpus becomes increasingly difficult. For neural code models, this challenge is particularly acute because existing defenses are typically designed and evaluated at poisoning rates of 1% or higher, where poisoned samples are much easier to distinguish from clean data. In this paper, we propose LockStep, a backdoor defense technique for neural code models that detects poisoned training samples from their training dynamics. Our key insight is that, although a successful backdoor requires the model to eventually learn poisoned samples extremely well, the artificially introduced trigger-target association causes them to be learned differently from clean samples. Across 90 training runs, we uncover a distinctive learning curve: poisoned samples rise sharply in probability during the first two epochs and consistently saturate near one by the fourth epoch. LockStep exploits this learning signature to distinguish poisoned from clean samples. We evaluate LockStep across three code-generation tasks and three trigger types at a 0.09% poisoning rate. LockStep detects 64.8-90.0% of poisoned samples and substantially outperforms two pre-training defenses, including the state-of-the-art KillBadCode. Retraining on the cleaned data reduces the average attack success rate (ASR) to below 2% in 8 of 9 settings on CodeT5+, without noticeable loss in clean performance. The same cleaned data also significantly reduces the ASR of StarCoderBase-1B in all 9 settings, suggesting that LockStep captures properties of poisoned data that transfer across model architectures.

---


### 31. [Stable Sample Compression and Recursive Teaching at Finite Littlestone Dimension](https://arxiv.org/abs/2612.25536)

**<font color=#1a73e8>作者：</font>** Jianghong Zhou, Hao Rong, Chen Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> For a binary class of VC dimension $d\ge 1$ and finite Littlestone dimension $\ell$, we prove a common upper bound of $O(d\log^3(2+\ell/d))$ on stable labeled sample compression and, for finite classes, recursive teaching on every projection. The encoder sends an unordered subset without side information. Deleting unselected examples preserves the subset itself. A quadratic lower bound for either task requires a domain of size at least $2^{2^{\Omega(d^{1/3})}}$. The proof builds a query tree whose stored answers determine the next question. Halving the stored samples keeps every path close to realizable, while a count of mistake patterns bounds the depth. We also separate stability from two ordering requirements. On an eleven-row class, proper stable compression needs two points, whereas ordering either the messages or the hypotheses requires three. The additive gap grows without bound under products.

---


### 32. [Sixteen electrodes approximate full-vest electrocardiographic imaging in real-world clinical recordings](https://arxiv.org/abs/2612.25537)

**<font color=#1a73e8>作者：</font>** Fuping Wu, Hong Shen Wong, Keenan Saleh 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electrocardiographic imaging (ECGi) maps cardiac activation noninvasively. Accurate maps have required a single-use vest of around 250 electrodes, whose cost, application time and channel loss limit ECGi to specialised centres. Here, we show that 16 electrodes can approximate the vest for activation mapping. A position-queried masked autoencoder (PosQ-MAE) completes the body-surface potentials from a few electrodes at known torso positions before a standard inverse solution. We use 1,392 clinical vest recordings from 266 patients, including a held-out cohort for testing, and emulate the 16-electrode condition by masking the other vest channels. The error of the 16-electrode activation maps against the commercial reference is within 2ms of that of the full-vest maps. For clinical measures of conduction delay and dyssynchrony, the mean difference from the full vest is within pre-specified equivalence margins (intraclass correlation 0.72-0.98). The completion is more accurate in activation time than interpolation and three other learned methods. It remains accurate at electrode positions not used in training and is no more sensitive to channel loss than the full vest.

---


### 33. [Motor Imagery EEG Signal Classification Using Machine Learning for Brain-Computer Interfaces: A Comparative Analysis](https://arxiv.org/abs/2612.25547)

**<font color=#1a73e8>作者：</font>** Subrato Bharati  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This paper focuses on the classification of motor imagery for EEG-based brain-computer interface (BCI) applications using machine learning. This technology will assist patients with motor disabilities, support rehabilitation and diagnosis, and open the path to future human-computer interactions. This paper presents a comprehensive comparative analysis of six different models with the combination of deep learning and traditional machine learning models within a unified processing framework, covering CNN, LSTM, EEGNet, hybrid CNN-LSTM, Random Forest, and SVM models. Extensive experiments on motor-imagery EEG data demonstrate that the hybrid CNN-LSTM achieves superior performance, outperforming all other models in terms of all evaluation metrics. A detailed quantitative and qualitative analysis is performed based on confusion matrices, class-wise error rates, misclassification trends, calibration curves, feature-importance analysis, and model interpretability, providing a robust understanding of model behavior and reliability. This paper also demonstrates a rigorous evaluation pipeline and interpretability-driven insights. Finally, we deploy a FastAPI pipeline to observe reproducibility and compare the testing results of the API with those obtained without the API for all six models used.

---


### 34. [Interpretable Models for Reinforcement Learning in Constrained Control](https://arxiv.org/abs/2612.25553)

**<font color=#1a73e8>作者：</font>** Ning Ning  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model-based reinforcement learning for constrained control requires interpretable models of how actions and physical mechanisms determine state evolution. We study model-based reinforcement learning for systems with known convex state constraints, nonsmooth dissipative interactions, and actions held between observations. We make structural interpretability a primary modeling requirement: the dynamics distinguish applied forcing, stochastic disturbances, interior resistance, and boundary reactions. We introduce differential-form stochastic variational inequalities (SVIs) with nonsmooth interior interactions and convex state constraints as an interpretable dynamics framework for model-based reinforcement learning. A feedback policy selects the actions. We develop joint proximal SVI (Joint) and splitting SVI (Split) planners that turn this structure into held-action transition models and accumulated costs for feedback policy construction at prescribed observation times. A fixed-clock dynamic programming principle establishes policy construction in arbitrary finite dimension, and a conditional error bound relates model approximation to policy loss. A remapping identity identifies artificial covariance introduced by interpolation. Numerical experiments assess the computational usefulness of this interpretable model: in a strong-noise benchmark, Joint and Split construct policies 3.82 and 3.28 times faster than finite-volume dynamic programming while meeting a $\pm1\%$ mean-cost equivalence criterion at two rollout resolutions. Simulated control using an electromechanical positioning model calibrated from real data gives 2.38-2.97-fold speedups. The contribution is a physically interpretable transition model with practical planning methods.

---


### 35. [A Benchmark of Knowing Unknown Things in Multi-Modal Sensor Streams](https://arxiv.org/abs/2612.25570)

**<font color=#1a73e8>作者：</font>** Natalie Grabowsky, Anja Delić, Robin Chan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable autonomous driving requires perception systems to recognize and consistently reason about situations that fall outside their training distribution. Such out-of-distribution (OoD) events are rare by nature, yet can be safety-critical and particularly challenging when objects are partially occluded, dynamically interacting with the scene, or observed differently across sensing modalities. Evaluation therefore requires benchmarks that extend beyond independent, single-modality frames. We introduce Knowing Unknown Things (KnUT), a multi-modal, sequence-based benchmark for evaluating OoD perception and tracking in dynamic driving scenes recorded with a cargo-bike sensor setup. KnUT provides synchronized camera and LiDAR recordings with OoD instances that are consistently identifiable across modalities and over time. The benchmark covers three complementary tasks: pixel-wise OoD detection in camera images, point-wise OoD detection in LiDAR point clouds, and temporal tracking of OoD instances. The data are recorded in live traffic such that OoD objects are routinely occluded by other road users and observed in the far distance. We release an annotated validation set and the complete evaluation code, while keeping the test annotations private for benchmark evaluation. In addition, we benchmark existing OoD methods to provide reproducible reference results. Overall, KnUT provides a unified benchmark for evaluating OoD perception across different perception modalities in both, static frames and aligned sequences.

---


### 36. [When Does Surrounding Traffic Help Vehicle Re-Identification?](https://arxiv.org/abs/2612.25573)

**<font color=#1a73e8>作者：</font>** Seungjin Kim, Roger Figueroa Quintero, Vinit Katariya  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Can the traffic around a vehicle help to identify it across cameras? Vehicle re-identification finds the same vehicle in different cameras, mostly by how it looks, and this often fails when many vehicles look alike. The vehicles that travel next to it, its neighbors, can help: two sightings that have the same neighbors, in similar positions, likely show the same vehicle. We introduce PEAT, which adds two cues to an existing appearance encoder: the transit time between two cameras, and the neighbors. PEAT finds which neighbors in the two cameras are the same vehicle, lets some remain unmatched, and scores how much each match supports or weakens the candidate, using how the neighbors look and how they move relative to the vehicle. Standard benchmarks keep each vehicle and not the vehicles around it, so we build evaluations from multi-camera traffic video that keep them. PEAT improves all twelve appearance encoders that we test, on all four evaluation sets. The gains are large where vehicles keep the same neighbors across cameras and small where they rarely do. Neighbors help most when a vehicle has look-alikes, and the gain grows with the number of neighbors seen in both cameras.

---


### 37. [Towards Representative TinyML Benchmarks Through a Systematic Mapping of the Literature](https://arxiv.org/abs/2612.25585)

**<font color=#1a73e8>作者：</font>** Camily Alves Eschiabel, Gabriel Luca Nazar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tiny Machine Learning (TinyML) runs machine learning models on microcontrollers, and its benchmarks steer what hardware and software are optimized for. A systematic mapping of 266 highly cited studies from 2021 to 2026, 191 eligible, characterizes the applications and models the field studies. Image and audio classification remain central, but sensor time series are nearly as frequent, and models extend beyond convolutional networks. The established benchmarking suite for TinyML covers classical tasks and models, but not newer research directions, which appear in multiple studies. Candidate workloads for future benchmark revisions are derived, with data and scripts released.

---


### 38. [Beyond Gaussian and Dirichlet $β$-VAEs: Critical Thresholds for the Local Stability of Posterior Collapse](https://arxiv.org/abs/2612.25602)

**<font color=#1a73e8>作者：</font>** Delphine Doutsas, Bruno Figliuzzi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Posterior collapse hinders the ability of variational autoencoders (VAEs) to learn informative latent representations. Although previous works have established its link to the regularization strength $\beta$, existing characterizations remain largely confined to Gaussian models, with a recent extension to Dirichlet latents. We derive a general critical threshold $\beta_c$ separating saddle-point and local-minimum regimes of jointly stationary collapsed configurations in VAEs with affine decoders. Its spectral expression separates the contributions of the latent distribution, likelihood, and data distribution, allowing the threshold to be computed before training and recovering previously established thresholds. We further show that replacing the KL regularizer with a sufficiently regular $f$-divergence with $f''(1)>0$ rescales the threshold without eliminating the local-minimum regime. Experiments on existing VAEs demonstrate the predictive power of this threshold under standard training conditions, while revealing its sensitivity to influential observations and its limitations with alternative regularizers. Our findings provide a theoretically grounded reference scale for choosing $\beta$ across VAE models and datasets.

---


### 39. [In search of a definition of importance: Do attributions capture it?](https://arxiv.org/abs/2612.25620)

**<font color=#1a73e8>作者：</font>** Antonia Marcu, Jonathon Hare, Annika Catulli 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Attribution methods are extensively used to identify which parts of the input are important for a model's decision. However, despite recent efforts there is still no consensus on what exactly they capture and how to evaluate them. We start addressing this problem by explicitly modelling the implicit assumptions that sit at the foundation of attribution methods. We define two types of importance contributions an input region can have. We then create a framework that decouples the process of verifiably establishing contributions from that of evaluating attributions. This shows that current attribution methods struggle to reliably capture input contributions. Further investigation shows a stark difference in attribution performance between model behaviours, exposing a previously overlooked aspect in the attribution literature. Our work calls for clear, quantifiable statements about what attribution methods aim to capture, along with rigorous evaluation frameworks.

---


### 40. [Realigning Generative Priors for Mismatched Inverse Problems](https://arxiv.org/abs/2612.25626)

**<font color=#1a73e8>作者：</font>** Timofey Efimov, Aswin C. Sankaranarayanan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative models have achieved remarkable success in image reconstruction, serving as strong priors for solving ill-posed inverse problems. However, most algorithms assume that the distribution captured by the generative prior is the same as the distribution of the images that we try to reconstruct. This assumption often fails in real-world applications, including scientific and medical imaging, where clean data from the target distribution are limited and training a specialized prior for each domain can be computationally prohibitive. In this work, we propose Realignment of Mismatched Priors (RAMP), an efficient algorithm that aligns an existing mismatched generative prior using only a limited number of measurements from the target distribution. RAMP realigns the prior offline through a measurement-space alignment objective, producing a better prior for downstream inverse problems on the target distribution. We show that fitting the measurements avoids reinforcing the bias of the mismatched prior, and that the shared adapter partially recovers the content that the forward model does not observe. The aligned prior is reused at no test-time cost and transfers to forward models that were not used for alignment. We validate RAMP across several models and datasets, showing consistent gains on a range of inverse problems, including compressed sensing, phase retrieval, computed tomography, and magnetic resonance imaging.

---


### 41. [Learning a Hidden Index Beyond Input-Aware Feature Spans](https://arxiv.org/abs/2612.25634)

**<font color=#1a73e8>作者：</font>** Rui Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Unlabeled covariate geometry can provide an informative initialization while leaving part of the supervised target unidentified. We study single-index models with rank-one spiked Gaussian covariates and a hidden target component orthogonal to the spike. For normalized degree-$k$ Hermite targets and general $L^2$ links $g = \sum_{m \geq 0} c_m h_m$, we compute the exact finite-dimensional target-covariance spectrum, including radial and lower-harmonic modes. It gives sharp population approximation bounds for label-independent function spans of rank $M$, including kernel ridge regression and pooled multi-kernel selectors with exact input-distribution knowledge. We analyze a PCA-initialized supervised moment learner with empirical or structured rank-one covariance correction and block-medoid or plain-mean aggregation. The finite-sample guarantees include polylogarithmic confidence dependence for the plain mean under Gaussian noise and a $\kappa$-independent structured-covariance bound. Exact proportional risk formulas cover $n_u < d$, and a minimax $\Theta(d/\epsilon)$ label bound gives a non-asymptotic $O(d)$-versus-$\Omega(d^k)$ separation. Higher Hermite modes contribute zero to the moment for unknown general links. Stein's lemma relates the moment to one preconditioned ReLU gradient step. Synthetic GPU experiments test the risk formulas and feature learners through $d = 512$.

---


### 42. [FormalTraffic: Formalizing the Fundamentals of Traffic Flow Theory](https://arxiv.org/abs/2612.25641)

**<font color=#1a73e8>作者：</font>** Wissam Kontar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Traffic flow theory is a cumulative effort of scientific discovery, in which past theory is the fundamental building block of what follows it. Scientific discovery as a whole is moving from open-ended reasoning to formal mathematical reasoning, with proofs checked by machines. A theory-driven science can take part in this change, and expand with it, only if its scientific blocks are stated in a form that a machine can check. It is thus the intention of this work to transform the fundamentals of traffic flow theory into such a form. FormalTraffic is a library written in the Lean~4 proof assistant. Each concept is defined as the literature defines it, with the conditions it must satisfy. The paper introduces the framework at large, describes the library, and shows in an example how it can be leveraged for knowledge discovery assisted by AI agents.

---


### 43. [A Theory of the Effect of Overparameterization on the Loss of Plasticity in Continual Learning](https://arxiv.org/abs/2612.25645)

**<font color=#1a73e8>作者：</font>** Hyeong Tae Kim, Mahsa Ghasemi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The paradigm of continual learning has garnered significant attention due to its inherent characteristics that mirror real-world learning processes. Given the promising performance of deep neural networks in tackling complex tasks, several works have studied them when facing a sequence of tasks. These studies provided empirical evidence suggesting that neural networks lose their ability to learn new tasks as the sequence of tasks or the number of parameter updates increases. This phenomenon is called \textit{Loss of Plasticity}. Motivated by the surprising effects of overparameterization in training and generalization, we aim to identify the impact of overparameterized models on the loss of plasticity in continual learning settings. We start by establishing a theoretical understanding of loss of plasticity for both overparameterized linear and non-linear models in continual regression tasks, verifying that overparameterization benefits the model in sustaining its plasticity. Founded on this theoretical understanding, we empirically analyze the effect of overparameterization in a broader class of problems, from rich continual supervised learning to continual reinforcement learning. The extensive results corroborate our theoretical findings, demonstrating improved plasticity of models.

---


### 44. [Detect and Mask: A Model-Agnostic Pipeline for Artifact Robustness in H&E Whole-Slide Images](https://arxiv.org/abs/2612.25650)

**<font color=#1a73e8>作者：</font>** João D. S. Marques, Ana Beatriz Vieira, André Forjaz 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Segmentation models are widely used in digital pathology, but they are usually trained on clean, curated data and can fail silently when whole-slide images (WSIs) contain artifacts such as tissue folds, pen markings, air bubbles or out-of-focus regions. Current practice either discards affected tiles, losing usable tissue, or retrains the downstream model on an- notated artifacts, which requires substantial annotation effort and revalidation of deployed models. We propose Detect and Mask, a model-agnostic pipeline that can be attached to an existing workflow without retraining the downstream model: a classifier flags tiles with artifacts, a segmentation model delineates the artifact regions at pixel level and these regions are masked before the tile reaches the base model. To train the pipeline, we build ArTCGAfact, a dataset of TCGA tiles with manually refined pixel-level artifact masks, and benchmark convolutional and pathology foundation models for artifact detection and segmentation. Although trained only on ArTCGAfact, the pipeline transfers to two unseen datasets. On one, it lowers the fraction of fold pixels that a frozen segmentation model reads as tissue from 82.9% to 25.8%, without degrading the rest of the segmentation. On the other, it reduces the nuclear-density error from 11.9% to 6.8%, close to that on clean images (6.6%). We also show that the choice of the mask fill matters. Code is available at this https URL and the ArTCGAfact dataset is available at this https URL .

---


### 45. [Length-Sensitive Sample Compression for Finite VC Classes](https://arxiv.org/abs/2612.25653)

**<font color=#1a73e8>作者：</font>** Jianghong Zhou, Hao Rong, Chen Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Let $\mathcal H$ be a binary class of VC dimension $d\ge 1$ on a domain of $n$ points. We construct one deterministic sample compression scheme that works for all sample lengths. It sends an unordered subset of the labeled sample with no side information. The reconstructor may predict outside the class. The worst-case size is $O(d\ln(2+\ln(n/d)))$. This bound is subquadratic in $d$ when $\ln\ln(en/d)=o(d)$. For a realizable sample of $m\ge 1$ distinct points, the size is at most $O(\min\{m, d[1+\ln(\ln(en/d)/(1+\max\{0,\ln(m/d)\}))]\})$. In particular, the size is $O_\gamma(d)$ when $m\ge d(n/d)^\gamma$ for fixed $0<\gamma\le 1$. The decoder needs no knowledge of $m$. The proof first counts successful keys of a fixed length using a minimax argument and then chooses a single decoding table for all lengths. We also show how to combine the finite-domain scheme with a second scheme using $k$ labeled points and $b$ auxiliary bits. Adapting Mergen's run pairing and Hall matching, we retain the first scheme's sample-by-sample size guarantee while imposing a cap of $9k+3b+3$ points with no auxiliary bits. We combine this construction with Li's theorem in Lean 4 to impose a simultaneous $O(d^2)$ cap. For $N$ hypotheses on an arbitrary domain we obtain $O(d[1+\max\{0,\ln(\ln(2N)/d)\}])$. A more general bound depends on the prior mass of the consistent hypotheses and the number of sample columns separated under that prior. The linear sample compression conjecture remains open.

---


### 46. [Comet: Growing Full-Body Motion from Egocentric Observations](https://arxiv.org/abs/2612.25656)

**<font color=#1a73e8>作者：</font>** Chaitanya Patel, Mathis Petrovich, Davis Rempe 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering full-body motion from head-mounted sensors is severely underconstrained: the camera trajectory is available, but the wearer's hands and body are observed only intermittently. Image-based detections introduce additional uncertainty, as errors like jitter can propagate into the reconstructed motion. We present Comet, a motion diffusion model that formulates egocentric full-body reconstruction as generative motion inpainting. Our camera-rooted motion representation includes joint ray-depth features, allowing heterogeneous observations to directly overwrite subsets of the motion features during generation. The camera trajectory specifies root motion, 3D wrist observations provide both ray and depth, and 2D body keypoints constrain joint rays while leaving depth unknown. Comet learns to complete the remaining motion through masked conditioning, accommodating varying combinations of sparse and intermittent observations. To handle unreliable detections, we introduce noise-aware conditioning that pairs each observation with a diffusion noise level reflecting its expected error. This allows Comet to follow clean observations closely while refining noisy ones through the learned motion prior. Comet outperforms prior methods in motion accuracy and quality, both on motion-capture benchmarks with simulated clean observations and on real-world benchmarks with noisy detections. We demonstrate its use in augmenting egocentric videos with full-body motion annotations for both human and humanoid robot skeletons.

---


### 47. [HPPK KEM and the Lattice Reconstitution Attack](https://arxiv.org/abs/2612.25659)

**<font color=#1a73e8>作者：</font>** Daniel Johnson, Randy Kuang, Daniel Panario  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The HPPK KEM is a cryptographic primitive intended for the post-quantum era, with benchmarked parameter sets appearing to satisfy common NIST security requirements. However, in this paper we show that its related knapsack struc- ture, while resisting a number of well-known attacks, remains vulnerable to a strong key-recovery algorithm. Our classical cryptanalytic algorithm, called the Lattice Reconstitution Attack (LRA), has low-degree polylogarithmic complexity on input parameters and theoretical success probability above 0.86. Experimen- tally, the LRA even shows deterministic success against parameters well above suggested implementations and in less than 1 second on a common laptop. To recover the security of the HPPK KEM against such attacks, our results suggest double-layered internal encryption as a necessary countermeasure

---


### 48. [MITE: Mutual Information Tracking with Event Cameras](https://arxiv.org/abs/2612.25667)

**<font color=#1a73e8>作者：</font>** David Dirnfeld, Xiangdong Xie, Erik Learned-Miller  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event cameras are neuromorphic vision devices whose popularity and applications are growing rapidly. Important capabilities include high speed response, low data bandwidth, and high dynamic range, making them ideal for many downstream applications like SLAM and robot navigation. We present a new low-level event camera tracking algorithm, MITE, based on the mutual information between events in a short time window and the spatial brightness gradients of a target patch. We further introduce eMITE, an event-only variant that eliminates the need for intensity frames altogether. Our information theoretic analysis of MITE shows that our novel loss function is strictly more informative than the one used in a popular previous method. We set a new state-of-the-art in accuracy that far exceeds all non-deep learning algorithms, and even outperforms recent deep learning competitors. In addition to superior accuracy, it matches the speed of the fastest available methods. Finally, we provide extensive ablations demonstrating the factors that affect performance.

---


### 49. [Closed-Loop Physical Adversarial Attacks Against SAR Target Recognition via Incremental 3-D Coherent Scattering](https://arxiv.org/abs/2612.25684)

**<font color=#1a73e8>作者：</font>** Shuo Wang, Dayong Tian, Xiaoyang Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Passive physical attacks against synthetic aperture radar (SAR) automatic target recognition (ATR) deploy metallic corner reflectors to perturb target signatures without active emissions. Most existing methods, however, optimize two-dimensional (2-D) additive scattering proxies over thousands of queries, omitting three-dimensional (3-D) electromagnetic interactions among reflectors, the vehicle hull, and rough terrain. Evaluating identical trihedral layouts on measured-data-aligned 3-D vehicle scenes shows that neglecting 3-D scene interactions overestimates the conditional attack success rate (ASR) by $47.8$ percentage points ($71.1\%$ under exact free-space coherent superposition versus $23.3\%$ under full-scene 3-D ray tracing), as the vehicle hull occludes $42.2\%$ of reflector apices. To make closed-loop 3-D optimization practical, we develop a two-level incremental coherent shooting and bouncing rays with physical theory of diffraction (SBR-PTD) solver via four-term signed echo deposition, achieving an $11.5\times$ speedup over persistent GPU full-scene retracing within $2.43\%$ single-look complex relative $L_2$ error. Paired with a radar-aligned near-ground polar parameterization, our contextual bandit optimizer (Polar Set-SAC with critic upper-confidence-bound gradient ascent) attains $81.9\%$ ASR from scratch within 120 online 3-D evaluations (about $29\text{ s}$ with vectorized critics on dual GPUs), outperforming Cartesian trust-region Bayesian optimization ($66.7\%$) while withstanding $\pm 15\text{ mm}$ placement jitter and $16^\circ$ depression shift. Concentrated along radar-illuminated near-hull flanks, the learned layouts avoid cell-averaging constant false alarm rate (CA-CFAR) reference-ring contamination; incorporating cross-vehicle offline priors further stabilizes search variance and raises central target CA-CFAR retention above $83\%$.

---


### 50. [ReSurf-Endo: Relightable 2D Gaussian Splatting with Progressive Normal Refinement and Cross-Surfel Coupling for Endoscopy](https://arxiv.org/abs/2612.25685)

**<font color=#1a73e8>作者：</font>** Jiawei Zhang, Xiaogang Du, Tao Lei 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Relightable endoscopic reconstruction supports simulation, augmented-reality-assisted intervention, and post-operative review. Near-field, camera-mounted illumination produces rapidly varying specular highlights on wet tissue, coupling local appearance to surface orientation and target-view visibility and making stable Bidirectional Reflectance Distribution Function (BRDF) shading difficult. To address this issue, we propose a relightable 2D Gaussian Splatting (2DGS) framework with progressive normal Refinement and cross-Surfel coupling for Endoscopy (ReSurf-Endo). First, we employ 2DGS to provide explicit, view-consistent geometric normals and surface-aligned rasterization, establishing a geometric basis for per-surfel BRDF evaluation. Second, we design a Frequency-Progressive Normal Residual Field (FPNRF) that predicts bounded, view-conditioned shading-normal corrections through low- and high-frequency residual branches. FPNRF models coarse shading structure and progressively introduces high-frequency detail as surfel geometry stabilizes. Third, we design SurfelLink, a cross-surfel coupling module that rasterizes per-surfel features into a target-view screen-space map and resamples visible-surface evidence at each surfel to condition diffuse shading. Experiments on C3VD and RotateColon demonstrate that ReSurf-Endo achieves state-of-the-art quality for fixed-light reconstruction and coherent novel-view relighting under decoupled illumination.

---


> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-261](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
