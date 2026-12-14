# 📦 其他研究 | 2026年12月15日

> 本类共 **286** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-286](./part-06.md)

---

### 51. [EgoREACH: A Real-World Egocentric Dataset of Actions, Camera Trajectories, and 3D Hand Poses at Work](https://arxiv.org/abs/2612.17667)

**<font color=#1a73e8>作者：</font>** Jikai Wang, Tianrui Wang, Justin Yue 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Capturing diverse human manipulation skills in real-world environments is essential for advancing visual understanding and robot learning, yet obtaining accurate 3D motion annotations at scale remains challenging. We introduce EgoREACH, a large-scale egocentric dataset capturing workers performing their everyday jobs, combining diverse real-world manipulation activities with spatially consistent camera trajectories, 3D hand poses, and time-aligned atomic-action descriptions. To generate these annotations at scale, we develop StereoREACH, an automatic pipeline that integrates stereo geometry, camera tracking, and inertial measurements to reconstruct camera and hand motion in a shared, gravity-aligned metric coordinate frame. We validate annotation accuracy against an independent multi-camera reference and demonstrate the use of EgoREACH for downstream learning. Downstream experiments show that EgoREACH improves egocentric hand pose estimation and makes pretrained robot policies more robust to unseen distractors in simulation. EgoREACH contains 433 hours of calibrated stereo video spanning 49,967 episodes, 37 workplace types, and 8 domains. To support research on human activity understanding, robot learning, and world modeling, we release EgoREACH and StereoREACH at this https URL.

---


### 52. [Putting Out-of-Distribution Detection into Clinical Practice: Safeguarding ADFICE_IT Fall Risk Predictions for Underrepresented Patients](https://arxiv.org/abs/2612.17669)

**<font color=#1a73e8>作者：</font>** Mohammad Azizmalayeri, Bob van de Loo, Dietrich Rothenbacher 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Purpose: To demonstrate how out-of-distribution (OOD) detection can be used in clinical practice to identify patients who differ from those represented in the development of the ADFICE_IT fall prediction model and for whom the model may provide unreliable predictions, supporting safer clinical decision-making.
Methods: The ADFICE_IT model was originally developed using data from community-dwelling older adults and implemented in a clinical decision support system being evaluated in an ongoing clinical trial. We applied an autoencoder-based OOD detection approach to a prospectively collected external dataset of geriatric outpatients to identify patients whose characteristics differed from those of the model's development population. We then compared model discrimination, calibration, and prediction error between patients identified as underrepresented and the remaining patients. We also examined the patient characteristics associated with underrepresentation.
Results: The model's ability to distinguish between patients who did and did not experience a fall was lower among underrepresented patients (AUC 0.55, 95% CI 0.51-0.58) than among the remaining patients (AUC 0.64, 95% CI 0.62-0.66), with poorer calibration. Prediction error increased as patients differed more from the model's development population, with the Brier score increasing from 0.18 (95% CI 0.15-0.22) to 0.26 (95% CI 0.23-0.30). Underrepresentation was associated with several patient characteristics, including incontinence medication and antiepileptic drug use, highlighting the diversity of these patients.
Conclusion: This clinical application demonstrates how OOD detection can help identify patients who differ substantially from the development population and for whom predictions may be less reliable. By identifying these patients, OOD detection could provide an additional safeguard in clinical practice.

---


### 53. [Benchmarking Neural Architectures and Conditioning Strategies for Virtual Analog Modeling of Guitar Overdrive Pedals](https://arxiv.org/abs/2612.17671)

**<font color=#1a73e8>作者：</font>** Francesco Ardan Dal Rí, Oliviero Massi, Riccardo Giampiccolo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Virtual Analog (VA) modeling aims to digitally reproduce the behavior of analog audio devices. Among these, an interesting use case is provided by guitar pedals, in particular overdrive pedals. They represent a particularly challenging application because of the strong nonlinear dynamics and user-adjustable controls that characterize them. While neural networks have demonstrated promising results for black-box VA modeling, the growing number of proposed architectures and conditioning strategies has made fair comparison increasingly difficult due to the lack of homogeneous datasets, experimental protocols, and evaluation metrics. This article presents a comprehensive benchmark of neural architectures and Feature-wise Linear Modulation (FiLM) conditioning mechanisms for the parametric modeling of guitar overdrive pedals using the Parametric OverDrive Dataset (pOD-set), the largest publicly available dataset specifically designed for this task. We evaluate five representative neural architectures in combination with three conditioning methods over all devices in the dataset, for a total of 405 models trained and evaluated under a unified protocol, enabling a systematic comparison in terms of parametric modeling accuracy, parameter count, and estimated computational cost. Results show that time-varying FiLM improves convolutional models, achieving the best waveform-domain reconstruction when combined with a gated convolutional architecture, while a state-space model with standard FiLM yields the lowest spectral errors. The proposed benchmark establishes a reproducible reference for conditioned neural VA modeling and provides practical insights into the trade-offs between architectural design, conditioning strategy, reconstruction accuracy, and computational complexity, paving the way toward the development of increasingly effective neural VA models.

---


### 54. [From Patient Journeys to Medical Evidence Graphs - Optimizing Clinical Question Answering with Structured Memory](https://arxiv.org/abs/2612.17673)

**<font color=#1a73e8>作者：</font>** Bhargav Shandilya, Ashkan Jeddi, Mariyam Amir 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Medical research often requires reconstructing a patient's journey from unstructured clinical notes. The evidence is scattered across many notes, and it must be connected across diagnoses, treatments, and outcomes. Previous work like TRU-PULSE (arXiv:2611.36310) answers such questions with an agentic system made of two agents. A Search agent finds candidate patients, and a Research agent reads their notes and writes an answer with citations. However, the system starts from scratch for every question. We add a structured memory to this system. The system first answers a set of related warm-up questions. During these, the Research agent runs in a new scribe mode and records what it found. It writes four kinds of memory: notes, patients, cohorts, and past investigations. Each memory is linked to the clinical notes it came from. When a new question arrives, the system reads memory first. It searches the original notes only for evidence that memory lacks. On population questions with verified patient lists from the Patient Journey Insight Benchmark, memory raised patient-level F1 from 0.489 to 0.585. It also cut median answer time by 61% and token use by 63%. Memory also reduced answer time and token use on a synthetic dataset of 321 patients and the LongHealth clinical QA benchmark compared to the original Search-Research system, all while maintaining the overall accuracy of the synthesized answer.

---


### 55. [From Performance to Decision: Evaluation, Not Architecture, Drives Virtual-Screening Conclusions](https://arxiv.org/abs/2612.17675)

**<font color=#1a73e8>作者：</font>** Marvellous O. Ajala  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine-learning virtual screening is routinely judged by accuracy and ROC-AUC on randomly split data, producing two recurring narratives: that deep learning outperforms simple baselines, and that severe class imbalance makes screening models useless. We investigate both narratives rigorously for antimalarial activity prediction on the ChEMBL dataset under a strict structural split. We compare seven classical classifiers over two molecular representations with a pretrained chemical transformer (ChemBERTa-2) and three graph neural networks (GCN, GAT, MPNN), using multi-seed repeats, bootstrap confidence intervals, class-weighted training, enrichment metrics (EF, BEDROC, recall@k), simulated screening campaigns, imbalance sweeps, learning curves, and a random-vs-structural split comparison. Three findings emerge. First, by ROC-AUC neither simple nor deep-learning models dominate: descriptor-based Random Forest, MLP, and XGBoost (AUC $\approx 0.68$) and the pretrained transformer ChemBERTa (0.683) form a statistically indistinguishable top cluster. This AUC-level tie, however, does not extend to the screening metrics (EF@1\%, BEDROC and top-1k purity). Second, class weighting raises recall $1.2$--$60\times$ among models with non-zero unweighted recall with $|\Delta \mathrm{ROC\text{-} AUC}|$ $\le 0.02$ loss in every model family, showing that the apparent ``catastrophic recall'' reflects default-threshold, unweighted evaluation rather than model failure. Third, ranking translates into usable screening value: top-1\% enrichment reaches $5.5\times$, and a simulated screen recovers 5\% of all actives by testing $\sim$1,000 compounds at $\sim$96\% top-1k purity. Accuracy is uninformative (all models sit at the 0.827 majority floor) and random-split over-optimism is modest up to +0.054 AUC (and slightly negative, $\text{-}0.014$ for XGB-desc). The failure mode is the evaluation, not the models.

---


### 56. [EMMA: Energy Matching on Manifolds through Ambient Perturbations](https://arxiv.org/abs/2612.17680)

**<font color=#1a73e8>作者：</font>** Lukas Glaszner, Andreas Habring, Thomas Pock  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Contemporary learned priors for inverse imaging problems are typically defined implicitly through denoisers or score networks. In this work we propose a more explicit approach coined \textbf{E}nergy \textbf{M}atching on \textbf{M}anifolds through \textbf{A}mbient perturbations (EMMA); a simple method for learning an explicit energy-based prior $p(x) \propto \exp(-\mathcal{E}_\theta(x))$ with $\mathcal{E}_\theta: \mathbb{R}^d \to \mathbb{R}$. The energy is trained to admit small values on the training data and to grow governed by a convex target profile when moving away from the data. The resulting objective resembles gradient-free score matching. We show that the training problem admits a closed-form solution, which converges to score matching in a certain limit for fully supported data as well as data living on a lower dimensional submanifold. Because $\mathcal{E}_\theta$ is an explicit energy, it can be used directly in variational reconstruction or sampling based inference and, in particular, allows for Metropolis Hastings correction contrary to methods learning only a score. We provide numerical experiments on toy examples as well as high-dimensional imaging problems (denoising, accelerated MRI).

---


### 57. [GHOST: Geometric Human Out-of-sync Spatio-Temporal Reconstruction](https://arxiv.org/abs/2612.17681)

**<font color=#1a73e8>作者：</font>** Tommaso Nanni, Sunghwan Hong, Marc Pollefeys  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Virtually every multi-view human reconstruction method assumes its input videos are already synchronized --- true in a genlocked studio, but not in the casual multi-view setting. We introduce GHOST, a method for multi-view human reconstruction from unsynchronized videos. GHOST estimates every body independently per view, so the input frames need not correspond to the same instant, and the temporal offsets can be recovered afterwards from the estimated poses themselves, through a geodesic distance between per-person body poses across views, with a mean error below one frame and without any hardware assumption. Only then does fusion happen, through a geodesic median, with scene geometry estimated separately and used to place the result in a shared, metric world. Every component is either a frozen off-the-shelf model or a deterministic geometric step, so GHOST generalizes across datasets without task-specific training or per-scene optimization of cameras and bodies. Aggregating in this way across views matches or exceeds heavier alternatives, including optimization-based methods, reducing PA-MPJPE on RICH from 35.0 to 25.4 mm compared to DuoMo and outperforming CHROMM on RICH world placement metrics. On Ego-Exo4D and EgoHumans, GHOST exceeds HSfM's fully optimized output on every metric and improves over CHROMM on pose accuracy, at closely comparable single-frame world placement.

---


### 58. [Local Beats Global: Exploiting Low-Fidelity Structure in High-Dimensional Multi-Fidelity Bayesian Optimisation](https://arxiv.org/abs/2612.17688)

**<font color=#1a73e8>作者：</font>** Md Masud Ahmad, Yu Zhang, Marco Discacciati 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-fidelity Bayesian optimisation (MFBO) reduces the cost of expensive black-box optimisation by exploiting inexpensive lower-fidelity evaluations. Existing methods primarily use these evaluations to improve global surrogate refinement models, yet under sparse evaluation budgets in high-dimensional spaces, this strategy often becomes ineffective, causing canonical MFBO methods to underperform their single-fidelity counterparts. This raises a fundamental question: where does the value of lower-fidelity evaluations lie under sparse high-dimensional budgets? We hypothesise that their value lies in guiding local optimisation structure through reliable search directions rather than in improving global surrogate refinement models. To test this hypothesis, we propose Structure-Aware Multi-Fidelity Bayesian Optimisation (SA-MFBO), which integrates adaptive low-fidelity directional search with target-fidelity Bayesian optimisation. Our analysis is consistent with this hypothesis, showing that local directional rounds remain productive while the adaptive portfolio retains target-fidelity search. SA-MFBO achieves lower median error in 75% of 92 comparisons across 12 benchmarks spanning from 1 to 180 dimensions, 2 fidelity regimes, and 4 baselines, attaining the best mean rank in both fidelity regimes and ranking best on the d >= 50 benchmark group in both. Together, these findings are consistent with the hypothesis that, under sparse high-dimensional budgets, the value of lower-fidelity evaluations lies in their local exploitation through optimisation structure.

---


### 59. [DIET-PATE: PATE without Public In-Distribution Data for Centralized and Distributed Private Learning](https://arxiv.org/abs/2612.17707)

**<font color=#1a73e8>作者：</font>** Michel Meintz, Adam Dziedzic, Franziska Boenisch  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> PATE (Private Aggregation of Teacher Ensembles) is a canonical framework for differentially private learning, but it depends on unlabeled public data from the same distribution as the private training data. This requirement is often unrealistic in sensitive domains and limits the applicability of PATE in distributed collaborative learning. To solve the problem, we introduce the DIET-PATE framework that removes this assumption on public in-distribution data. Therefore, it jointly leverages (1) programmatically generated synthetic data to pretrain teachers and student without consuming privacy budget, and (2) data-free knowledge distillation to mitigate the covariate shift when transferring knowledge using out-of-distribution synthetic queries. Furthermore, we show that our approach seamlessly extends to CaPC (Confidential and Private Collaborative) learning, where only PATE can be used to provide privacy guarantees since teacher models are trained by different entities and exchange knowledge only via labels. Therefore, we propose DIET-CaPC, which replaces CaPC's encrypted private queries with non-private synthetic queries and trains a single shared student model from privately aggregated labels. This removes the main computational bottleneck of private inference in CaPC while preserving PATE-style differential privacy guarantees. Together, DIET-PATE and DIET-CaPC make PATE-based private learning practical without public in-distribution data.

---


### 60. [TeachSim: Simulating Teachable Moments for Teacher Education with Decision-Centered Video Generation](https://arxiv.org/abs/2612.17713)

**<font color=#1a73e8>作者：</font>** Jinhui Ouyang, Yun Huang  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> In special education, video of real practice is a significant way of learning: by pausing and replaying a recorded moment, teacher candidates can learn to notice what a child does, interpret what it means, and decide how to respond. Yet the classroom and clinical recordings that capture such moments are too sensitive to share across programs, because they reveal a participant's face, voice, and diagnosis. Generative video could replace them with fictional cases, but existing video models and benchmarks emphasize visual quality and prompt alignment. For teaching, a generated film must instead preserve the evidence on which a candidate's reasoning depends: who acted, who could perceive the cue, and what happened next. We present TeachSim, a system that carries teaching decisions from a reviewed or fictional task, through a generated film, and into a practice room where candidates pause at the decision point, mark the cue, propose a response, and replay the exchange. Rather than prompting a video model directly, TeachSim grounds each task in research findings, observations of public video, and sensitive evidence; then stages timed actions around the cue before the scene is rendered. Holding the renderer fixed, we compared TeachSim with six alternative workflows on ten classroom tasks and ten social-reasoning tasks. On the classroom scenario tasks, TeachSim increased interaction evidence over the Plain Prompt baseline on all ten tasks (mean 41.7 to 85.0 out of 100; sign test p=.002). TeachSim achieved the highest score on both tracks. These results suggest that staging actions around a teaching decision before rendering preserves more of the evidence compared with prompting a video model directly.

---


### 61. [Disentanglement from Nonlinear Task Sparsity](https://arxiv.org/abs/2612.17731)

**<font color=#1a73e8>作者：</font>** Kwanyoung Park, Kevin Frans, Pieter Abbeel  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this work, we study representation learning through \emph{sparsity} of the task: each task depends on only small subset of the factors in the representation. Prior work has theoretically shown that such representations can be recovered through sparsity-aware multi-task learning. However, practical realizations have been limited to linear task heads, limiting their scalability. Extending task sparsity to nonlinear predictors is challenging because sparsity is inherently discrete and therefore difficult to optimize with gradient-based methods. To address this challenge, we propose \textbf{Disentanglement from Task Sparsity (DTS)}, a general sparsity-aware representation learning framework for recovering disentangled representations from nonlinear multi-task datasets. DTS formulates task sparsity as a task-conditioned binary masking problem, imposing sparsity only through the masking operation and allowing nonlinear task heads to learn from the masked features. Empirically, we evaluate DTS on a multi-task dataset generated following the CLEVR protocol~\citep{johnson2017clevr}. We show that DTS recovers the underlying disentangled factors from nonlinear tasks and the learned representation enables strong OOD generalization through sparse downstream task learning. Finally, our analysis shows that both the masking architecture and the sparsity objective are crucial for learning disentangled representations from nonlinear tasks.

---


### 62. [ReWARD: Cross-Domain Reward Estimation with Aligned Representation Directions for Level Generation via Reinforcement Learning](https://arxiv.org/abs/2612.17732)

**<font color=#1a73e8>作者：</font>** In-Chang Baek, Geumhwan Hwang, Zehua Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent research in Procedural Content Generation via Reinforcement Learning (PCGRL) has increasingly adopted natural-language instructions as a flexible and scalable conditioning modality for controllable game content generation. A key step toward more generalizable PCGRL is to develop policies that reuse transferable design principles while adapting them to domain-specific conventions. However, cross-domain generalization remains challenging because condition semantics are domain-dependent, while target-domain supervision is often sparse. We propose ReWARD, which aligns semantic representation directions across domains while preserving domain-specific condition meanings and predicts rewards for unannotated target-domain instructions. In a five-fold domain-wise evaluation, our approach improves average unseen-domain controllability by 12.1% relative to the strongest prior baseline, demonstrating effective adaptation under limited supervision across all five target domains.

---


### 63. [Left Is Not Right: Training Flips Decide the Side Cue, and Test-Time Flips Must Match It](https://arxiv.org/abs/2612.17735)

**<font color=#1a73e8>作者：</font>** Yufeng Wang, Yimeng He, Yifan Gao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Segmenting left-right paired structures requires the model to break mirror symmetry, but standard pipelines apply training and test-time flipping augmentations blindly without understanding how networks tell left from right. We show that different flipping strategies produce different types of learners. Keeping the original labels produces a context learner that focuses on neighboring anatomy, while flipping the labels produces a position learner that focuses on side and orientation. On 4 datasets covering 3 modalities (CT, MRI, CBCT) and 2 model families (CNN, Transformer), context learners succeed when neighboring structures differ (95-99% side-correct) and position learners succeed when side and orientation are preserved (~99%), but both may fail under a mismatched setup (e.g., 64-82% on symmetric anatomy). At inference time, the augmentation should also match the learner type, otherwise causing up to 0.83 per-side Dice degradation. Since Dice alone cannot distinguish the two learners, we propose the Mirror Probe, a label-free check that reveals the learner type with one mirrored forward pass. It selects the correct TTA across all 32 configurations and uncovers a hidden left-right flip caused by combining 180-degree rotation with a front-back flip. Code is available at this https URL.

---


### 64. [EmbroiderAnything: Machine-Ready Embroidery Patterns from Images in the Wild](https://arxiv.org/abs/2612.17744)

**<font color=#1a73e8>作者：</font>** Rafael Bischof, Liu Zhenyuan, Nicola Spirig 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> To sew an embroidery, a machine needs a stitch file, the list of needle positions, color changes, and thread cuts that it follows. Despite recent progress, turning an image into such a file, called digitizing, still requires drawing the stitch directions and segmenting the image into color regions by hand. We introduce EmbroiderAnything, which automatically generates embroidery patterns from images by deriving stitch directions and color regions from a combination of dense DINOv3 and color features. Guided by the premise that neither stitches nor segment boundaries should cross a salient edge, we compute the structure tensor of the DINOv3 features, whose magnitude induces a topography with ridges along salient edges. The iso-lines of this topography define the stitch directions, and a watershed seeded at the topography's local minima produces the segmentation. With a single parameter configuration selected in a user study, our method generates complete patterns for all 988 test images of the UHRSD dataset. Computing the segmentations and direction fields with standard baselines, including Segment Anything masks, raises LPIPS by 31 to 54%, and replacing the DINOv3 features with CIELAB colors raises it by 4%. Finally, we demonstrate physical feasibility by fabricating seven patterns of diverse subjects on a home embroidery machine.

---


### 65. [Diagnosing and Mitigating Uneven Response-Space Recovery in Yeast Gene-Deletion Phenotype Prediction](https://arxiv.org/abs/2612.17759)

**<font color=#1a73e8>作者：</font>** Zheng Zheng, Yuwei Miao, Jingquan Yan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predicting the condition-specific phenotypic effects of gene deletions in yeast is a central task in functional genomics for characterizing gene function and prioritizing unmeasured perturbations. However, these prediction tasks are commonly formulated as regression problems and optimized and evaluated using sample-averaged objectives and metrics. Such averaging can place greater emphasis on densely populated response regions while obscuring systematic prediction failures in sparsely observed but potentially informative portions of the response range. We study this problem across ten yeast phenotype datasets, multiple sequence-derived gene representations, and several predictive architectures, and find that favorable aggregate performance consistently coexists with substantially poorer recovery in few-shot response regions. We introduce Response-Space Error-Adaptive Reweighting (RSER), which allocates baseline optimization effort according to numerical response-space coverage and dynamically adapts regional weights using a smoothed response-conditioned residual profile. Across the evaluated datasets, predictive backbones, and sequence-derived representations, RSER consistently improves prediction in under-recovered few-shot response regions. We further show that these improvements extend to biologically meaningful sparse responses. Code is available at this https URL

---


### 66. [The Semantic Structure of Frame-Based Embedding Spaces](https://arxiv.org/abs/2612.17773)

**<font color=#1a73e8>作者：</font>** Bach Phan-Tat  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Distributional semantic models typically represent lexical meaning through co-occurrence with other lexical items. In this study, we explore an alternative definition of distributional context based on semantic frames, constructing lexical representations solely from word-frame co-occurrences. Using both count-based and predictive representations, we investigate the linguistic and geometric properties of the resulting semantic spaces. Evaluation on WordSim-353 reveals stronger alignment with similarity than relatedness judgements, with count-based representations outperforming SGNS across all evaluated benchmarks. Further analyses reveal two levels of global organisation: lexical items sharing dominant frames exhibit significant co- hesion, while hierarchical clustering reveals broader conceptual groupings. Local organisation within individual frame groups, in contrast, appears to reflect finer-grained functional similarities. These findings demonstrate the potential of semantic frames as distributional contexts and highlight how the definition of context shapes the semantic structure of lexical representations

---


### 67. [Locate, Then Orient: Factorized Supervision for Situated Pose Retrieval in 3D Scenes](https://arxiv.org/abs/2612.17775)

**<font color=#1a73e8>作者：</font>** Cheoloh Park, Jongmin Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Egocentric descriptions in 3D scenes are meaningful only relative to the position and orientation of the described agent. Yet situated reasoning systems typically estimate this situation as an auxiliary byproduct of question answering and supervise a single pose prediction. This formulation obscures a fundamental dependency: the orientation implied by a description depends on where the agent stands, and multiple poses may remain plausible. We introduce VantagePoint, a standalone situated pose retrieval method that scores candidate positions over a bounded lattice of the scene, with an orientation density at each. VantagePoint factorizes the pose distribution into a position marginal and an orientation conditional. The position marginal is supervised across the scene, whereas the orientation conditional is supervised only near the annotated standpoint, a separation that a joint target over poses cannot express. A circular-harmonic compatibility field represents multimodal orientation distributions, and marginal decoding first retrieves distinct position candidates before assigning orientation alternatives and reranking the resulting poses. We evaluate situation estimation by joint accuracy, requiring position and orientation to be correct simultaneously. In a controlled comparison on SQA3D using the same frozen scene representation, VantagePoint doubles the tight joint accuracy of a re-implemented situated reasoning baseline under its published recipe, from $7.8$ to $15.7$, with $9\times$ fewer trainable parameters. Orientation accuracy at $15^{\circ}$ improves by $10.2$ points at comparable position accuracy. The same formulation transfers to MSQA-ScanNet both zero-shot and after retraining.

---


### 68. [Localizing Post-Quantum TLS Authentication Overhead in TLS 1.3: An Empirical Study for Migration Readiness](https://arxiv.org/abs/2612.17780)

**<font color=#1a73e8>作者：</font>** Md Tareq Hasan, Asif Alif, Khondokar Fida Hasan  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Over the past few years, post-quantum cryptography has moved from a research agenda into a standardization reality, and the discussion has shifted from whether migration is necessary to how deployed systems will absorb it. Because the replacement signatures are larger by orders of magnitude, migrating TLS authentication is widely assumed to be expensive. But where does that expense actually fall, on cryptographic computation, on baseline network latency, or on carrying the enlarged material across a constrained link? To answer this, this paper presents a measurement study spanning seven signature schemes across a 557-fold single-signature size range, from 64 B for ECDSA P-256 to 35,664 B for SLH-DSA-192f, over 802.11ac Wi-Fi and Classic Bluetooth BR/EDR, with 30 repetitions per configuration and per-handshake packet capture. Client and server CPU stay within 10 ms per handshake except for SLH-DSA-192f (48 ms); over Bluetooth, handshake duration rises from 0.12 s to 1.25 s and the non-client-CPU residual grows from 71% to 95% of the total. Baseline round-trip time cannot account for this, being a fixed property of a path. Instead, the time spent waiting inside the handshake grows by 7.65 ms per kilobyte carried ($R^2 = 0.999$ over all 48 signature-KEM pairings, SLH-DSA-192f included), matching the link's measured 0.75 Mb/s capacity rather than its 2.1 Mb/s nominal rate: the path is limited by serializing the enlarged material. On this testbed, a device can therefore pass a CPU-only readiness benchmark while substantial overhead still appears on its constrained path.

---


### 69. [On Action-Component Subset Ratios in PPO for Factored Action Spaces](https://arxiv.org/abs/2612.17781)

**<font color=#1a73e8>作者：</font>** Mathis Le Bail, Clément Elliker, Alexi Canesse 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning policies over factored action spaces select joint decisions through multiple interdependent action components. In such spaces, Proximal Policy Optimization (PPO) may form its importance ratios over the full joint action or individual factors. Far from a benign implementation detail, this choice determines both which policy the surrogate actually optimizes and how importance-ratio variance scales with the number of action components. Joint-ratio PPO remains faithful to the deployed policy but can become unstable as the number of components grows. Single-component ratios are lower-dimensional but optimize a different target. We show that component-subset-ratio objectives are exact importance-sampling surrogates for mixtures of valid hybrid policies, each using the updated policy on one subset of action components and the behavior policy on the remaining components. This interpretation recovers single-component-ratio PPO and generalizes it to arbitrary partitions and mixture weights. Our analysis exposes a two-step improvement path from the behavior policy to the hybrid mixture and then to the deployed policy, revealing a distinct mixture-to-deployed transfer divergence. To study the practical relevance of this divergence, we use a simple transfer reweighting of subset contributions, termed Mixture-Transfer Weighting (MTW). On Lifelong Multi-Agent Path Finding with up to 50 action components, joint ratios perform best with few components, whereas single-component ratios achieve the best final performance on the larger instances. Observed improvements from the addition of MTW provide empirical evidence that accounting for mixture-to-deployed transfer can benefit subset-ratio objectives.

---


### 70. [Do Dead Units Stay Dead? A Unit-Level Study of Loss of Plasticity](https://arxiv.org/abs/2612.17786)

**<font color=#1a73e8>作者：</font>** Yating Fang, Hao Wang, Ahmed Aziz Ezzat  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Networks trained on a long sequence of tasks lose plasticity, the ability to learn new ones. A common hypothesis, behind remedies that reset units, is that units die and stay dead. We test it on continual ImageNet, the benchmark of Dohare et al. (2024), by following every unit of the last hidden layer through every task. Surprisingly, we find that under the benchmark's own optimizer, stochastic gradient descent (SGD) with momentum, units that go silent do not stay silent: after 98% of switch-offs, the unit is active again within ten tasks. Past the end of Dohare et al.'s published curve, the network nevertheless collapses, its accuracy suddenly falling to chance level with that layer emptied. However, for most of the run, the network loses plasticity gradually even though its units keep coming back, and the switch-offs themselves do not control the time of the collapse. More specifically, an intervention that halves their number does not delay it. Instead, the timing of the collapse depends on how the output head is reset at each task, and with the head never reset, the network falls to chance more than ten times sooner. Beyond SGD, under Adam, a return still follows most switch-offs, while most of the layer goes silent. We conclude that, under the benchmark's own optimizer, dead units come and go, and the dead-unit hypothesis describes how a run ends rather than the gradual loss of plasticity that precedes it. By contrast, how the head is reset has a large and, to our knowledge, unreported influence on when the network collapses. Dead units should therefore be followed individually rather than summarized by a count, and the reset of the head varied and reported.

---


### 71. [Recovering Variable-Level Sensitivities in Controlled Koopman Models](https://arxiv.org/abs/2612.17788)

**<font color=#1a73e8>作者：</font>** Amirhossein Ravari, Yuchen Hou, Mohsen Imani 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Data-driven Koopman models of controlled dynamical systems are usually evaluated by forecasting accuracy. Process monitoring raises a structural question as well: which measured variables and which actuators influence a given output, with what signs, and with what delays. We construct a bilinear Koopman predictor that provides a closed-form answer to this question. Each measured variable, at each time lag, is lifted through its own block of random features, and every later stage is linear, so the sensitivity of an output to any past variable, its direct sensitivity to any actuator, and the mixed term through which an actuator reshapes the state sensitivity are explicit functions of the trained weights. These readouts need no backpropagation or finite differencing, do not depend on the latent coordinates, and are stable across redraws of the features. Treated as estimation targets, they are not equally recoverable: we prove that a variable's deletion cost is estimable at the prediction rate, that the structured-ridge sup-norm bound for its signed sensitivity has a strictly smaller rate exponent than the $L^2$ prediction bound, and that on block-additive Hölder classes no estimator recovers the derivative at the prediction rate. Empirically, in ten repeated runs of the structured-ridge estimator on a designed system, deletion-cost error decays faster than sensitivity error in every run, and on a reactor with analytic Jacobians and on the Tennessee Eastman process, the trained model's closed-form actuator sensitivities have lower error than those of an EDMDc baseline in every repeated run.

---


### 72. [RivetAR: Continuous Dynamic Anchoring for Mobile Augmented Reality](https://arxiv.org/abs/2612.17794)

**<font color=#1a73e8>作者：</font>** Zhanhong Huang, Yiqin Zhao, Tian Guo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Mobile augmented reality needs accurate, timely object poses to keep virtual content attached to moving objects. For depth-assisted tracking, generating depth for every frame can exceed mobile compute budgets, while waiting for offloaded inferences delays pose updates. We present RivetAR, a client-edge system for continuous dynamic anchoring through prior-free object tracking. The RivetAR client reuses 3D points reconstructed from earlier depth to estimate current poses, while the edge renews reference geometry and corrects pose estimates. We further design tracking-guided cropping and task coordination to reduce the cost and delay of reference updates. Qualitative results from two recorded sequences show that RivetAR keeps virtual content aligned with a LEGO vehicle during rotation and translation. In controlled simulations of 30 synthetic sequences with depth generation included, RivetAR reduces mean pose latency by 85.4% and query-time translation RMSE by 61.0% compared with FoundationPose, which uses a CAD model as a prior.

---


### 73. [IIT Patna at "ICMI 2026 Grand Challenge on Cross-Cultural Misogynistic Meme Detection (CC-MMD)"](https://arxiv.org/abs/2612.17797)

**<font color=#1a73e8>作者：</font>** Venkata Bhuvan Kosuru, Vishnu Vardhini Allam, Kavya Jalumuru 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Misogynistic memes convey harm through the interplay of image and text, and whether a meme is perceived as misogynistic depends on the cultural background of the viewer. The ICMI 2026 CC-MMD Grand Challenge evaluates this setting on Tamil, Malayalam, Chinese, and English memes annotated from Indian, Chinese, and Irish cultural perspectives. Task A evaluates single-culture prediction from one selected perspective, while Task B evaluates cross-cultural prediction of all available perspectives; both are ranked by Macro-F1. The challenge had 70 participating teams, of which 29 submitted 60 valid runs. IITP_CV ranked 1st on the Chinese-perspective Task A leaderboards for Tamil, Malayalam, and English, 4th of 6 on Chinese (original culture) with 0.886 Macro-F1, and its Task B entry IITP_CV11 ranked 8th of 17 on English with 0.717 Macro-F1. iitpcvgrp17 ranked 1st on the Chinese partition from the Indian perspective in Task A. This paper presents the methods of IITP_CV and iitpcvgrp17. IITP_CV11 and iitpcvgrp17 pair a CLIP image encoder with XLM-RoBERTa and fuse the two modalities with bidirectional cross-modal attention conditioned on a learned culture embedding, while the IITP_CV Task A model combines EfficientNet-B2 and XLM-RoBERTa through cross-attention and gated fusion. IITP_CV11 predicts all perspectives with three jointly trained heads, while iitpcvgrp17 adds R-Drop, weight averaging, and a cross-lingual proxy training set for the Chinese partition. The results show that culture-conditioned multimodal models with multilingual text encoders are effective for culture-aware misogyny detection.

---


### 74. [How Humans Search the Scientific Landscape: Exploration, Impact, and Lessons for Autonomous AI Scientists](https://arxiv.org/abs/2612.17801)

**<font color=#1a73e8>作者：</font>** Qinwen Ge, Tina Memarnishvili, Tyler Derr  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As AI systems progress from solving researcher-specified problems toward autonomous scientific inquiry, a fundamental challenge emerges: what should an AI scientist choose to work on? More autonomous systems must decide not only how to pursue problems, but which to pursue, what prior knowledge to build on, and how to allocate effort across established and underexplored directions. We study human science as an empirical starting point. Using large-scale publication data, we construct semantic and topological representations of the scientific knowledge landscape from text embeddings and citation networks. We examine where the community concentrates or expands its effort, how researchers navigate this landscape over their careers, and how work in different regions is received and influences future science. We find a systematic tension between conventional attention and disruptive influence. Research entering less-developed semantic regions tends to receive fewer citations while exhibiting slightly greater disruption. Likewise, work drawing on less-connected parts of prior knowledge receives less citation attention but greater disruption. The work receiving the most recognition is thus not necessarily that which most alters subsequent research. For autonomous AI scientists, short-term signals of value may favor established directions, risking convergence on well-developed areas rather than sustaining the exploration that has characterized human scientific progress. Together, we characterize how human science allocates attention, explores knowledge, and reshapes the landscape inherited by future researchers. We argue that these patterns provide an empirical foundation for increasingly open-ended AI scientists deciding what to investigate and what scientific context to draw upon, while establishing a framework for comparing human, hybrid human-AI, and autonomous AI scientific search.

---


### 75. [Learning Gaussian mixtures with deep networks: a near optimal classification accuracy](https://arxiv.org/abs/2612.17802)

**<font color=#1a73e8>作者：</font>** Konstantin Tikhomirov  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This is an exposition of an AI-generated mathematical argument. Consider a neural network with leaky ReLU activations, and with any fixed number $L\ge2$ of hidden layers, each of width $m$. Assume that $\log n+\log(2/\varepsilon)\ll m =O(n)$, where $n$ is the input dimension and $\varepsilon$ is a target upper bound for misclassification probability. This work studies the problem of binary classification, where the input is a balanced Gaussian mixture $X=aYu+G$, with $G\sim N(0,\Sigma)$, $Y\sim {\rm Unif}\{-1,1\}$, $u$ an unknown unit vector, and $\Lambda^{-1}I_n\preceq\Sigma\preceq \Lambda\,I_n$ for fixed $\Lambda\ge1$. All hidden layers are trained jointly by minibatch stochastic gradient descent on logistic loss, starting with Gaussian initialization. It is shown that, under the assumption $a\geq C_{L,\Lambda}\sqrt{\log(2/\varepsilon)}$, and after polynomially many steps of gradient descent, the network classifies fresh input correctly with probability at least $1-\varepsilon$. Compared to existing results in literature for the considered width and depth, the generalization guarantees obtained here achieve dimension-free and near optimal interdependence between the separation parameter $a$ and the target classification accuracy $1-\varepsilon$.

---


### 76. [Planeswalkers: Grassmannian Learning for Parameter-Efficient Fine-Tuning](https://arxiv.org/abs/2612.17813)

**<font color=#1a73e8>作者：</font>** Pawel Olszowiec, Michal Byra, Grzegorz Gruszczynski 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Each task occupies its own region of weight space. A low-rank adapter searches for that region within a subspace of updates. A subspace fixed before training or a frozen output side can miss the region, while a freely learned output subspace (LoRA-FA) costs $nr$ numbers per layer. We formalize the question between these alternatives as a \emph{subspace reachability problem}: given a frozen output subspace, represented by a point on the Grassmannian, and a frozen input window, which updates can inexpensive perturbations of the fixed subspace reach and at what cost?
We solve this problem for \emph{Grassmannian Gain-Core Adapters} (GGCA), $\Delta W=\diag(d)BMA$, obtained by perturbing a frozen factor with a diagonal-plus-low-rank operator. The $n$ gains move $\im(B)$ along an orbit of the Grassmannian that has dimension $n-1$ in generic position, while a core $M$ chooses the map into the moved subspace. We characterize the reachable output factors, degrees of freedom, rank-one updates and the error outside the window that neither gains nor the core can remove. Our family of adapters contains VeRA and yields GGCA V1-V4 and Full GGCA. The parameter budget can be spent on a wide frozen window or on coupling within it. Across vision, language understanding, reasoning with models of up to 14B parameters and editing we investigate various trade-offs between different adapters. Those which move their output subspace and read a wide window are competitive with LoRA, while adapters with a narrow frozen window or a frozen output subspace perform worse.

---


### 77. [Artificial Intelligence and Machine Learning in Emergency Evacuation Systems: State-of-Art, Challenges and Opportunities](https://arxiv.org/abs/2612.17814)

**<font color=#1a73e8>作者：</font>** Fahmina Binte Ibrahim, Tanzim Hayat, Sadia Islam Ritu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Emergency evacuations are increasingly difficult to manage due to dynamic hazards, dense urban transportation networks, and complex human behavior, which limit the effectiveness of traditional static evacuation plans. Rapid changes in road conditions, congestion, and population movement require evacuation strategies that can adapt in real time. This review examines recent research on artificial intelligence and machine learning for emergency evacuation and transportation management, with a focus on data-driven approaches that support dynamic routing, congestion mitigation, and operational decision this http URL paper synthesizes work across building, urban, and regional evacuation contexts, highlighting how intelligent systems combine transportation networks, sensor data, and human mobility information to improve evacuation efficiency and safety. The review also discusses key challenges that affect real-world deployment, including limited operational validation, data availability and privacy concerns, interoperability across transportation and emergency systems, and issues related to human trust and compliance. By consolidating current knowledge and identifying critical gaps, this work provides practical insights for advancing intelligent transportation systems that support safer, more responsive, and more reliable evacuation planning and operations.

---


### 78. [FourKoopNet: Learning Reusable Representations of Weather Dynamics with Koopman Evolution](https://arxiv.org/abs/2612.17825)

**<font color=#1a73e8>作者：</font>** Liu Zai, Iraklis Klampanos  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning weather models are usually trained to forecast at one fixed lead time, while the real atmosphere changes continuously. The learned weather trend also remains in their weights, with no mechanisms to encode it in latent space, making it hard to reuse both at other lead times and for other weather-related tasks. We present FourKoopNet, a model that can forecast any moment within the next $48\,\text{hours}$. We extend an existing model, FourCastNet, with a layer based on Koopman theory, according to which a nonlinear system evolves linearly in a space of suitable features of its state. For each area, the encoder stores the local weather trend in a latent vector, the Koopman evolution layer moves this latent forward in time, and the decoder turns it into forecasts. We train the model on weather data $6\,\text{hours}$ apart, and test it at the hours in between. We then retrain only the decoder to forecast up to $44$ days ahead, and separately add knowledge of climate classes to the latent. At the hours in between, FourKoopNet loses less skill than linear interpolation for quickly changing variables, such as geopotential and wind. For unrolling into subseasonal-to-seasonal leads, it has a small advantage over FourCastNet from day $2$--$5$ to day $15$. For the other task, knowledge of climate classes can be transferred to the latent, with a change in anomaly correlation coefficient (ACC) of at most $0.001$. In exchange, at short leads its ACC is $0.3\%$ to $2.1\%$ lower than that of FourCastNet. These results suggest that a latent that holds the weather trend can be reused both at other lead times and for other tasks.

---


### 79. [Enabling VGGT for Pose-Free Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.17828)

**<font color=#1a73e8>作者：</font>** Mahmoud Chick Zaouali, Todd Charter, Homayoun Najjaran  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pose-free novel view synthesis from sparse views requires both accurate camera estimation and a well-initialized scene representation, yet Structure-from-Motion (SfM) is fragile under limited correspondences. Besides, 3D Gaussian Splatting (3DGS) is highly sensitive to its initialization. Recent feed-forward models such as the Visual Geometry Grounded Transformer (VGGT) jointly predict cameras and dense geometry from unposed images in a single forward pass, making them attractive priors for sparse-view 3DGS initialization. However, directly using VGGT is not straightforward and yields noticeable degraded rendering quality in the sparse-view regime. We present a pipeline that unlocks VGGT for this setting through two complementary contributions. First, we identify a scale-invariance limitation in the 3DGS rasterizer whose fixed near-plane culling is incompatible with VGGT's non-metric predictions, and propose a scale-adaptive near-plane that restores scale-equivariance of near-plane culling. Second, we adopt the Geometry-Grounded Point Transformer (GGPT) with RoMa-v2 matches to address VGGT's residual multi-view inconsistencies, recalibrating it to prioritize rendering quality over point-cloud accuracy. We evaluate on Tanks & Temples (T&T), MVImgNet, and LLFF at 3, 6, and 12 input views, and compare rendering quality and pose accuracy against prior pose-free sparse-view baselines.

---


### 80. [Dual-Stream Text-Guided Generation for Paired Radiographs and Segmentation Masks in Low-Data Settings](https://arxiv.org/abs/2612.17833)

**<font color=#1a73e8>作者：</font>** Xingyue Fu, Euijoon Ahn, Michael Fulham 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal learning has advanced medical image segmentation by leveraging textual descriptions to provide semantic context beyond image appearance. Vision-language segmentation models typically require aligned text-image-mask triplets with costly pixel-level annotations, creating an opportunity for text-guided paired generation from limited data. Existing text-guided generative models synthesize aligned text-image pairs but not aligned pixel-level masks, while text-to-image generators remain difficult to adapt when aligned triplets are scarce. Moreover, existing approaches are not designed to directly construct such triplets for vision-language segmentation. Hence, we propose mmVAR, a multimodal visual autoregressive framework that generates aligned radiograph-mask pairs from text prompts in low-data settings. mmVAR introduces bidirectional dual-stream cross-attention (BDCA), enabling information exchange between image and mask streams during coarse-to-fine autoregressive decoding, promoting consistency between radiographic appearance and mask geometry. mmVAR also employs domain-adaptive continued pretraining (DACP) on large-scale text-image pairs followed by task-adaptive paired fine-tuning (TAFT) on limited triplets. We used MIMIC-CXR for DACP to build radiographic text-to-image priors, followed by TAFT on QaTa-COV19 and the Tufts Dental Database for chest X-ray (CXR) and dental panoramic X-ray (PX) paired generation. We evaluated downstream utility for CXR infection segmentation and foundation model adaptation for PX abnormality segmentation. mmVAR improved generation fidelity, text-image alignment, and downstream segmentation utility over state-of-the-art baselines. These findings establish text-guided paired generation as an effective framework for constructing aligned text-image-mask supervision and advancing vision-language segmentation under limited annotation.

---


### 81. [Robust Multi-Exposure HDR Reconstruction via Hierarchical Bracket Synthesis and Feature Adaptation](https://arxiv.org/abs/2612.17838)

**<font color=#1a73e8>作者：</font>** Xiyuan Yuan, Wanjie Sun  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-exposure high dynamic range (HDR) reconstruction aims to recover scene radiance from differently exposed low dynamic range (LDR) images. Existing methods primarily focus on improving alignment and fusion, yet are typically trained on paired datasets acquired or constructed under constrained conditions with limited bracket-formation variability. To address this limitation, we introduce complementary designs at the data and model levels that share a hierarchical organization. First, we propose Hierarchical Bracket Synthesis (HBS), an imaging-inspired data synthesis pipeline that models capture variations hierarchically at the bracket, frame, and spatial levels while preserving their conditional dependencies and supervision consistency to generate diverse yet coherent exposure stacks. Second, we introduce a Hierarchical Feature Adaptation Network (HFANet). A spatially varying representation with a brightness prior, a frame-relative representation, and a bracket-shared context jointly guide feature adaptation, enabling the network to accommodate complex bracket-formation conditions without explicit camera metadata. We further employ an alignment-free fusion backbone that combines shifted-window attention with efficient linear attention for complementary local and global modeling. Experiments on multiple HDR benchmarks show that HBS consistently improves representative reconstruction methods, while HFANet achieves superior performance with relatively low parameter and computational cost and further benefits from HBS.

---


### 82. [Policy-Governed Progressive Autonomy for Vision Agents](https://arxiv.org/abs/2612.17843)

**<font color=#1a73e8>作者：</font>** Edward C. Cheng, Shem Cheng  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A vision model's confidence does not establish whether its proposed actions should execute without human review. We study a governance lifecycle that qualifies an action class using prospective human-validated evidence, gates authority on explicit approval, checks each proposal at runtime, and revokes authority when human-reviewed probes indicate deteriorating reliability. Our 5% false-certification bound holds per threshold-sequence evaluation of a single action class without stream-wide multiple-testing correction. Across three preregistered experiments using an untuned PatchCore model on MVTec LOCO AD with an idealized reviewer, two formative experiments evaluated stage-based qualification and motivated our per-action design (with Experiment 2's matched-coverage comparison proving inconclusive). Under a controlled reliability shift in Experiment 3, revocation reduced erroneous autonomous releases by 38% (from 206 to 128) versus a static twin, with zero revocations across ten eligible stationary runs. However, post-shift autonomous error remained approximately 22.8% under both policies (exceeding the 10% budget), quantifying both the exposure revocation averts and the residual risk during detection.

---


### 83. [ET$^5$: Efficient Initialization for Linearizing Vision Transformers with Test-Time Training](https://arxiv.org/abs/2612.17844)

**<font color=#1a73e8>作者：</font>** Guangfu Guo, Xiaoqian Lu, Linsey Pang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Converting pretrained Vision Transformers to Test-Time Training (TTT) models allows the pretrained weights to be reused, but the randomly initialized TTT parameters require substantial fine-tuning. The initialization of a TTT layer determines how its inner model adapts to each input sequence, and we show that certain initializations of a Swish-gated linear unit (SwiGLU) inner model restrict this adaptation. We introduce ET$^5$, which matches the post-update output of each TTT layer to the pretrained softmax attention. ET$^5$ differentiates through the inner update and fits layers independently on cached teacher activations. Without end-to-end fine-tuning, converted DeiT models with neighborhood attention stay within one percentage point of their teachers on ImageNet-1K. On Stable Diffusion 3.5, ET$^5$ recovers the teacher's DPG-Bench score in 2.3 H100 GPU-hours, and with 800 low-rank adaptation (LoRA) steps it surpasses the fully fine-tuned T$^5$ conversion using 8.7 instead of 24.6 GPU-hours. ET$^5$ also recovers the architecture choices of T$^5$ at about 0.5% of the training cost per candidate.

---


### 84. [Interpretable Bangla Fake News Classification Using BERT and Traditional Machine Learning Approaches](https://arxiv.org/abs/2612.17852)

**<font color=#1a73e8>作者：</font>** Ramisa Anan, Elizabeth Antora Modhu, Arjun Suter 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fake news is a type of content that is inaccurate or misleading and it is usually published with the intention of damaging a person or organization's reputation. It has recently grown significantly in the online forum and on social media platforms like Facebook, Reddit, Twitter etc. Because of its falsified statements, people are often persuaded by false news, which has serious consequences in the real world. As a result, there is a growing interest in the field of fake news identification. Even though the majority of fake news identification studies are for English language, just few of them are for Bangla language. In our study, we propose a BERT-based system that uses stratified K-fold cross validation that can achieve 98.45% test accuracy, whereas only the Random Forest can achieve 86.83% accuracy among all the traditional machine learning models. Furthermore, we used Local Interpretable Model-Agnostic Explanations to provide explainability to our system. In this research, we have used the existing BanFakeNews dataset to identify Bangla Fake News. The primary focus of this paper is to develop a model that can recognize fake news in Natural Language Processing so that the developed model can decrease the time it takes to extract fake news from social media.

---


### 85. [CaliDoc: Calibrated Field-Level Risk and Annotation Auditing for Document Information Extraction](https://arxiv.org/abs/2612.17853)

**<font color=#1a73e8>作者：</font>** Mohammed Hamdan, Mohamed Cheriet  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Conformal prediction for document information extraction is typically evaluated at the token or representative-token level. We show that such proxy-level guarantees can hide failures at the level of complete fields consumed by downstream applications: on SROIE, a LayoutLMv3-Large tagger achieves nominal token coverage at a 90% target, yet not a single complete field span is fully covered, because marginal calibration is dominated by the majority background class. We introduce CaliDoc, a calibration-and-audit framework that makes the complete field--not the token--the unit of reliability. Treating documents as exchangeable units, CaliDoc applies conformal risk control to max-token span scores at the complete-field level, bounding the expected fraction of missed fields per document. Without retraining the extractor, it improves full-span coverage and reduces span-level CovGap, at a prediction-set cost that varies across datasets. The same calibration doubles as an annotation audit: a boundary-escape test--with a conditional-randomization null, Holm familywise-error control, and document-blocked bootstrap corroboration--asks whether field escapes concentrate near boundaries, localizes annotation defects, and confirms their repair through independent re-alignment. Controlled corruption experiments characterize its detection behavior and its blind spot on short fields.

---


### 86. [Group-wise Geometric Guidance for RFdiffusion](https://arxiv.org/abs/2612.17854)

**<font color=#1a73e8>作者：</font>** Xingyuan Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A binder designed for one receptor can clash with a close homolog. We introduce group-wise geometric guidance, an inference-time method that lets several receptors steer a single RFdiffusion trajectory without retraining. One parent receptor conditions the network, and a smooth maximum over aligned receptors directs backbone updates toward the least compatible surfaces. Adding a receptor requires no additional denoiser call. In a shifted-target control, the smooth maximum lowered auxiliary loss in all four matched seeds, compared with one of four for averaging. In a matched run with BIN1, BIN2 and BIN3, worst auxiliary loss fell by 26.1% while parent loss rose by 0.18621. We then evaluated one shared sequence in each of nine groups of BAR-domain homologs. AlphaFold3 predictions met all three confidence criteria for 34 of 37 target states (91.9%). In seven groups, a single sequence met the criteria across every homolog tested.

---


### 87. [Clinical Prompt-Guided Region-Adaptive Low-quality Fundus Image Enhancement with Uncertainty-Aware Fusion](https://arxiv.org/abs/2612.17867)

**<font color=#1a73e8>作者：</font>** Qingshan Hou, Yangyang Liu, Fan Wu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fundus image enhancement plays a fundamental role in reliable computer-aided ophthalmic diagnosis, yet existing methods typically apply a uniform enhancement strategy to the entire image, overlooking the distinct restoration requirements of retinal structure, pathological lesions, and degraded background regions. We propose \emph{CLinically Aware Region-adaptive Enhancement (CLARE)}, a unified framework that explicitly models these complementary clinical priors through triple dedicated prompts describing retinal structures, pathological lesions, and image degradation. To bridge general vision-language knowledge with fundus-specific semantics, CLARE introduces a Clinical Prompt Adapter (CPA) that adapts a pretrained vision-language encoder to learn clinically discriminative prompt representations. These prompt representations are integrated with visual features through cross-modal attention and translated into region-specific enhancement via prompt-conditioned spatial modulation, producing complementary enhancement maps under different clinical priors. To effectively combine these branch predictions while reducing fusion artifacts, CLARE further incorporates enhancement map consistency regularization and uncertainty-aware hard-region supervision to generate the final enhanced image. Extensive experiments on two public fundus benchmarks demonstrate that CLARE consistently achieves state-of-the-art performance in both image enhancement quality and downstream diabetic retinopathy grading, highlighting the effectiveness of explicitly modeling complementary clinical priors for clinically faithful fundus image enhancement.

---


### 88. [COLORS: Continual Learning with Consolidated Orthogonal LoRA Subspaces](https://arxiv.org/abs/2612.17876)

**<font color=#1a73e8>作者：</font>** Debabrata Mandal, Zhihan Peng, Praneeth Chakravarthula  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce Consolidated Orthogonal LoRA Subspaces (COLORS), a continual learning framework that enables foundational models to learn an expanding set of tasks while consolidating shared skills, with minimal parameter growth and without forgetting previously learned tasks. COLORS makes no assumptions about task ordering and provably preserves previously learned tasks exactly. Under a cheaply verifiable incoherence condition between tasks, we further show that each new task can be learned to near-oracle quality. Our approach addresses a growing challenge created by the widespread use of low-rank adapters (LoRAs): while LoRAs make it easy to adapt foundation models to individual tasks, they provide no principled mechanism for organizing or consolidating knowledge across tasks. Existing continual learning methods either repeatedly update a shared subspace, causing \textit{task drift}, or add new parameters for each new task, which increases model size and training costs as more tasks are learned. COLORS combines orthogonal residual learning with append-only consolidation. Orthogonality separates reusable shared directions from task-specific residuals, while consolidation promotes shared structure without changing previously learned adapters, resulting in 3.5$\times$ less storage than separate adapters. Across challenging image-to-image transformation task sets, including image restoration, we demonstrate that COLORS continually adapts multiple foundational-model backbones while often outperforming state-of-the-art continual learning methods in reconstruction quality.

---


### 89. [From Pretext Tasks to Clinical Scores: Investigating Self-Supervised Representation Transfer for Fazekas Score Prediction](https://arxiv.org/abs/2612.17881)

**<font color=#1a73e8>作者：</font>** Tasneem Nasser, Roberto Souza, Naser El-Sheimy  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-supervised learning (SSL) reduces reliance on labeled medical imaging data. We investigate domain-specific and general-purpose SSL pretraining for periventricular white matter hyperintensity Fazekas score prediction. Using SwinUNETR adapted to image-level prediction through multi-scale encoder feature aggregation, we compare voxel-level brain age prediction, image inpainting, and their multitask combination against training from scratch under an identical downstream architecture and fine-tuning protocol. Across nine training-set sizes ranging from 15 to 182 subjects, with five independent runs per configuration, multitask pretraining consistently outperforms training from scratch in balanced accuracy, macro-F1, and quadratic weighted kappa, achieving average absolute improvements of 8.30 percentage points, 10.54 percentage points, and 0.182, respectively. It also outperforms single-task image inpainting in balanced accuracy and macro-F1 across seven of the nine training-set sizes and single-task voxel-level brain age prediction across all nine training-set sizes in all three metrics. These findings highlight the benefits of combining domain-specific and general-purpose pretext tasks for downstream prediction, particularly when labeled data are limited. Our code is available on GitHub.

---


### 90. [Demographic-Guided Representation Learning with Diagnostic Consistency for Multi-Label Fundus Classification](https://arxiv.org/abs/2612.17882)

**<font color=#1a73e8>作者：</font>** Qingshan Hou, Fan Wu, Min Xue 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Color fundus photography provides a non-invasive means of screening and monitoring ocular diseases. Although deep learning has advanced automated fundus image analysis, jointly recognizing multiple coexisting conditions remains challenging because of imbalanced label distributions, partially overlapping disease labels, and inconsistent predictions. We propose $C^2Net$, a unified cross-task contrastive learning network for multi-label disease classification from fundus images. $C^2Net$ integrates demographic supervision, label-aware representation learning, and diagnostic consistency regularization within a shared learning framework. First, a multi-task architecture jointly optimizes disease classification, gender prediction, and age estimation, allowing demographic supervision to inform the shared visual representation. Second, a multi-label contrastive objective weights positive image pairs according to the overlap between their label sets, while a label-specific focal loss addresses class imbalance and emphasizes difficult examples. Third, a diagnostic consistency mechanism combines default classification and conflict suppression to discourage empty predictions and simultaneous normal--abnormal outputs. Evaluations on ODIR-5K and MuReD yield macro-F1 scores of 0.710 and 0.792, respectively, exceeding the strongest compared baselines by 2.2 and 6.2 percentage points. Ablation studies further examine the contributions of auxiliary demographic tasks, label-aware learning objectives, and consistency regularization. These results support $C^2Net$ as a unified approach to multi-label fundus image classification.

---


### 91. [HiPA: History-Aware Policy Adaptation for the NeurIPS 2026 RoboSynChallenge](https://arxiv.org/abs/2612.17883)

**<font color=#1a73e8>作者：</font>** Yucheng Zhou, Wenbo Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We describe a task-specific policy suite for the ten manipulation tasks of RoboSynChallenge. The suite combines a common data preparation and evaluation workflow with six ACT policies, three LiLa-WAM policies, and one SmolVLA policy. Our adaptations include regenerated demonstrations with wider randomization, task-specific trajectory processing, and history-frame feature gating for item assembly. Local simulation evaluations report 98\% success for a mixer policy trained from scratch on an expanded synthetic corpus, 98\% for a table-rearrangement policy obtained by staged finetuning, and 87\% for the history-gated assembly policy, each over 100 episodes. Exploratory experiments show that the effects of additional data and finetuning depend on the task and implementation. Real-data mixing experiments include normalization and representation issues and do not isolate the intrinsic value of real demonstrations. We report simulation results only and distinguish local measurements from the available official preliminary score.

---


### 92. [Benchmarking Chinese Database Question Answering from Source Discovery to Final Answers](https://arxiv.org/abs/2612.17886)

**<font color=#1a73e8>作者：</font>** Bo Li, Mingda Wang, Shikun Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Database question answering lets users analyze structured data in natural language. A system must find the relevant data, perform the analysis, and report what the evidence supports. We introduce the Chinese Database Question Answering Workflow (CDBFlow) benchmark. Given a Chinese question, systems select databases and tables from the full catalog. CDBFlow organizes about 7.89 million rows of public data into 152 tables in 14 SQLite databases. It contains 40,000 training examples and 1,000 test questions on held-out reference tables. The questions cover single-table, within-database multi-table, and cross-database analyses, as well as unanswerable requests. The ground-truth annotations identify the source tables and analysis steps. They include executable reference SQL, intermediate query results, and a Chinese reference answer. Across nine systems, the highest mean final-answer score is 55.21 out of 100. CDBFlow's step-level annotations make it possible to examine the evidence behind these scores. On some cross-database questions, replaying the reference SQL confirms that an alternative table can produce the same intermediate result. The recorded results also reveal cases where systems identify the right entities and then retrieve incorrect or incomplete values. For unanswerable questions, the annotations distinguish missing data from cases where available records cannot be linked as the question requires.

---


### 93. [EdiTok: Learning to Edit 3D Scenes in Token Space](https://arxiv.org/abs/2612.17889)

**<font color=#1a73e8>作者：</font>** Maria Parelli, Mohammad Asim, Michael Niemeyer 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite significant progress in 3D scene synthesis, flexibly updating 3D representations from new or edited observations remains an open challenge. We introduce EdiTok: a novel approach that moves beyond per-instance optimization or 2D frame-level editing by learning to update a compact, token-based scene representation. We train a Diffusion Transformer to learn a generative transformation of the source scene tokens conditioned on a single edited view. We achieve this through a scalable pipeline for constructing 3D source-edit scene pairs from real-world panoramas, resulting in a dataset with 10K paired editing samples. We show that this enables our model to learn diverse scene updates and generalize beyond edit types seen in training. Our method outperforms previous 3D editing approaches in edit fidelity and consistency, while its compact formulation naturally enables efficient updates across many applications, including multi-turn editing, modeling evolving real-world environments, and turning 3D layouts into realistic scenes.

---


### 94. [RigSplat: Joint Scene and Rig Refinement for Multi-Sensor Driving Simulation](https://arxiv.org/abs/2612.17894)

**<font color=#1a73e8>作者：</font>** Tung Phan-Minh, Yunhao Ba, Hongyu Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-fidelity sensor simulation for autonomous driving relies on accurate vehicle poses to align asynchronous camera, lidar, and radar observations. Errors in the poses recorded in public driving datasets degrade reconstruction quality. We find that prior pose refinement methods recover only part of the lost quality. Motivated by this finding, we propose RigSplat, a dynamic Gaussian simulator that addresses pose errors at the rig level. RigSplat jointly refines the scene, the rig motion shared by all sensors, and the camera and lidar mountings. Across PandaSet, Argoverse 2, and nuScenes, RigSplat achieves state-of-the-art held-out camera reconstruction with competitive lidar fidelity. Our rig refinement also generalizes beyond RigSplat, improving held-out PSNR on all three datasets when integrated into SplatAD. For downstream perception, pretrained detectors that use lidar score 2.2-9.3 points higher in nuScenes detection score on RigSplat renders than on SplatAD renders, without fine-tuning. To unify camera, lidar, and radar simulation in a single reconstructed scene, we learn a radar model with the camera-lidar reconstruction and rig held fixed. The resulting radar detections achieve F1 comparable to NeuRadar on a challenging subset of nuScenes. To our knowledge, RigSplat is the first Gaussian splatting driving simulator to render camera, lidar, and radar, covering the main sensor modalities. We will release our nuScenes poses and evaluation protocol.

---


### 95. [Demographic-Preserving Face Obfuscation via Constrained Latent Editing](https://arxiv.org/abs/2612.17895)

**<font color=#1a73e8>作者：</font>** Seyyed Mohammad Sadegh Moosavi Khorzooghi, Shirin Nilizadeh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Face obfuscation aims to reduce biometric re-identification risk while retaining utility for downstream use. Existing methods typically treat demographic attributes as soft utility goals rather than explicit constraints, allowing attributes such as race or gender to drift. We present Demographic-Preserving Face Obfuscation, a constrained latent-editing framework. After inverting a face into the latent space of a pretrained generator, we project candidate identity-changing edits into the nullspace of learned linear attribute directions. Strictly projected updates preserve specified linear latent scores; demographic prediction agreement in generated images is evaluated empirically. An optional vertical push is not nullspace-constrained and is reported separately. We evaluate a balanced RFW-derived development set and an identity-overlap-screened external BFW set using ArcFace, Face++, and Amazon Rekognition, and compare with DeepPrivacy2, CIAGAN, and unconstrained StyleGAN layer inheritance. A representative configuration selected on the development set transfers closely in paired race, gender, and joint preservation. C3 reduces repeated-release linkability across different photographs of the same identity on both datasets, and high rejection persists against a held-out linear verifier adapted over frozen ArcFace embeddings; neither test establishes anonymity. Baselines exhibit different privacy-preservation trade-offs. Stronger C3 editing can narrow subgroup obfuscation-success-rate (OSR) gaps while widening race- and joint-preservation disparities. Relative to recognizer-only TPR/TNR baselines, subgroup OSR orderings show mostly weak or negative rank agreement for Face++ and mixed agreement for ArcFace. These findings motivate reporting verification resistance, demographic stability, coverage, fairness, and residual linkability together.

---


### 96. [SPIFFY-MCMC: Speed-Partitioned InFerence with Fidelity laYers for MCMC](https://arxiv.org/abs/2612.17898)

**<font color=#1a73e8>作者：</font>** Haoyu Sang, Harini Venkatesan, Christian R. Shelton 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Markov chain Monte Carlo (MCMC) methods are widely used to draw samples from complex probability distributions when direct analytical solutions are infeasible. Multi-fidelity MCMC methods accelerate inference by exploiting cheap, low fidelity approximations to more quickly explore the sample space. Fast-slow methods accelerate inference by partitioning variables into slow and fast sets, exploiting the fact that updates to the fast parameters are computationally faster. Treating both fidelity levels and fast-slow parameters as exploitable resources, we introduce SPIFFY-MCMC, which gets the best of both worlds: It inherits the mixing gains of multi-fidelity approximation while also exploiting the low marginal cost of forward-model-free nuisance parameters. Experimental results show that SPIFFY-MCMC outperforms both of these approaches across Gaussian process regression and two different scientific domains: cosmology and seismology. We also prove rigorous theoretical guarantees including convergence rates and a cost-optimal oversampling schedule that motivates the power-law used in practice.

---


### 97. [FABLoc: Forward Alarm Triggering and Backward Error Localization for Online Auditing of Multi-Agent Systems](https://arxiv.org/abs/2612.17924)

**<font color=#1a73e8>作者：</font>** Taiyu Zhu, Yifan Wu, Weilin Jin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-agent systems solve complex tasks through sustained interaction, yet local errors can propagate through execution and ultimately cause task failure. Most prior work relies on post-hoc failure attribution using complete trajectories, thereby preventing failures from being detected during execution. Recent studies have begun to audit trajectories online during execution. With only a growing prefix available, evidence revealing a decisive error may not emerge until later steps. Existing online approaches to general task failures either identify the alarmed step as the error or return alarm and localization in a single prediction, leaving their temporal gap implicit. To address this gap, we propose FABLoc, a coupled two-stage framework that decomposes online auditing into forward alarm triggering and backward error localization. Based on step representations from a frozen text encoder, the forward stage compares each observed state with its normal prediction and models the first alarm from the increase in evidence over its preceding maximum. The backward stage matches observed deviations to candidate states in the prefix and selectively aggregates their support to localize the decisive error. Selective gradient coupling allows localization supervision to refine the representations used for alarm triggering. On AFTraj-2K, FABLoc improves Exact-F1 by 7.89 points and reduces ASS by about 51% over AgentForesight-7B, while achieving an auditing latency of 0.0147 s/step. It also achieves the best performance on Who&When.

---


### 98. [Training-Free Exact-Budget Haar-Guided Allocation with Graph Conditioning for Two-Stage Image Compressive Sensing](https://arxiv.org/abs/2612.17928)

**<font color=#1a73e8>作者：</font>** Jin Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Two-stage adaptive block compressive sensing first acquires a uniform prefix and then allocates the remaining measurements across blocks. We introduce Haar-guided rate-distortion allocation (Haar-RD), a training-free allocator for frozen all-rate neural hosts. From the prefix reconstruction alone, Haar-RD maps multiscale activity to a bounded power-law distortion surrogate and deterministically computes integer row counts. The solver handles zero-activity and capacity-saturation cases, preserves the image-level budget exactly, and reuses the host's nested sensing prefixes. Graph-conditioned rate-distortion allocation (GCRD) discounts Haar difficulty by median-normalized inter-block similarity. Setting its graph exponent to zero recovers Haar-RD exactly, yielding a controlled test of graph conditioning. On four center-cropped held-out benchmarks with one frozen CASNet checkpoint, Haar-RD improves PSNR over learned saliency, a three-seed learned marginal-gain control, and matched MB-RACS-CR and SOE-ACS adaptations by 1.559, 0.575, 0.213, and 1.081 dB, respectively. With one rate-independent graph tuple $(T, \eta)$ selected only on Kodak24, GCRD adds 0.097 dB over Haar-RD (paired image-cluster 95% CI [0.084, 0.111]). The mean gain remains positive for all three CASNet checkpoints, all 12 host-dataset pairs across three hosts, and a padding-free test on previously unused Manga109. A prefix non-identifiability result precludes universal identification of withheld responses from any deterministic prefix statistic. A constructed stress test realizes this boundary: repetition changes allocation without a reliable reconstruction gain, while unique periodic content also loses rows. Haar-RD is therefore the primary method; GCRD is a consistent but distribution-dependent extension on the tested hosts.

---


### 99. [Fast Cross-Domain Image Composition via One-Step Inversion](https://arxiv.org/abs/2612.17929)

**<font color=#1a73e8>作者：</font>** Sunghyun Kim, Sangbeom Han, Minsik Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cross-domain image composition inserts an object into a background image of a different visual domain to form a composite image, requiring the object to adapt to the style of the background while preserving its identity and the original background content. In this area, diffusion-based methods have been proposed to leverage the remarkable generative capabilities of diffusion models. However, these approaches incur high inference costs due to iterative inversion or multi-step generation. To address these issues, we propose fASt cross-domAin comPosition via one-step inversion (ASAP), a framework in which a one-step inversion model maps the composite image to a task-specific initial latent, enabling a frozen few-step generator to produce a harmonized result. The inversion network takes a foreground mask as an additional input and incorporates DINOv2 foreground features through a spatially masked cross-attention branch. To train this model, we construct synthetic pairs using differently stylized variants of the same scene as references. We supervise the network with reconstruction and foreground feature losses, along with Gaussian moment regularization. At inference, we apply blended sampling and training-free attention injection of background into the generator to effectively handle substantial domain discrepancies. Experiments demonstrate the effectiveness and efficiency of ASAP, achieving state-of-the-art or competitive performance with at least an 8.4$\times$ speedup over existing image composition methods and an inference time of 0.98s.

---


### 100. [HiBranch: Hierarchical Implicit Representations for Anatomical Tree Modeling](https://arxiv.org/abs/2612.17931)

**<font color=#1a73e8>作者：</font>** Ruochong Lin, Ruizhi Liu, Yihao Qiu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Compact representations of anatomical trees must preserve thin branches and luminal detail while keeping their structural variables accessible for generation and control. We introduce HiBranch, a hierarchical implicit neural representation that aligns topology, geometric curves, and continuous surface codes through a common branch index. A shared geometry-supported decoder expands short branch codes into local implicit fields and blends them into a continuous surface. This branch alignment gives each surface code an explicit anatomical association, allowing specified or observed branches to define conditions for modeling the remaining structure. The same state supports encoding from observations and anatomy-class-conditioned sampling. Retaining specified variables enables hierarchical and attribute control; observed branches and known truncation interfaces condition subtree completion. We evaluate HiBranch on 6,558 segmented structure records from 14 data sources spanning seven anatomy types. On 1,349 Test structures, HiBranch achieves 93.13% DSC and 98.98% clDice, capturing luminal surfaces while preserving thin branching structures. Further experiments show broad reference-shape coverage in generation, controllable anatomical variation, and improved missing-branch recovery over nearest-neighbor retrieval. These results support branch alignment as a common interface for compact reconstruction and conditional modeling of tubular anatomy.

---


> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-286](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
