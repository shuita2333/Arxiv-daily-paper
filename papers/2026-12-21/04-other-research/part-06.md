# 📦 其他研究 | 2026年12月21日

> 本类共 **333** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-300**（第 6/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-333](./part-07.md)

---

### 251. [An Empirical Case Study of Human-AI Workflow in Mathematics Lecture Preparation](https://arxiv.org/abs/2612.28889)

**<font color=#1a73e8>作者：</font>** Dimitrios Chiotis, Matina Trachana  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generative artificial intelligence (GenAI) offers opportunities to support educators in developing digital teaching materials, but converting handwritten mathematical notes into lecture presentations requires human review. This paper investigates a human-AI workflow for producing LaTeX Beamer presentations across six lectures comprising 18 hours of teaching material. A retrospective case study examines differences between initial and final source files, supported by preserved lecturer-GenAI conversations. Recorded interventions are classified into mathematical, pedagogical, visual and technical categories. The analysis identified 174 unique interventions receiving 220 overlapping category assignments. Pedagogical, visual and mathematical interventions occurred at comparable frequencies, with fewer technical adjustments. Of 46 interventions assigned two categories, 45 combined mathematical and pedagogical purposes. The conversations illustrate iterative prompting and lecturer review. The study contributes a four-category taxonomy for classifying revisions and a proposed framework for lecturer review of GenAI-generated presentations. The findings describe the lecturer's role in adapting content for teaching while retaining responsibility for the final material.

---


### 252. [The Idealization Spiral: How Moving the Goalposts for AI 'Intelligence' Inflates Our Picture of the Human Mind](https://arxiv.org/abs/2612.28891)

**<font color=#1a73e8>作者：</font>** Mario De Caro, Giuseppe Sartori  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> TThe so-called 'Tesler's Theorem' (the barbed witticism that 'intelligence is whatever hasn't been done yet by a machine') states the well-known shifting criterion of intelligence recognition: as soon as an artificial system does something that used to be seen as a sign of mental ability, it is then described as ordinary, automated, computational. In this paper, we propose a similar barbed 'Corollary to Tesler's Theorem': as the criteria are raised for machines, human mental processing is idealized by many, as a system that is more integrated, general, consistent and autonomous than the evidence shows it to be. Using psychological and neurological data, we argue that using this idealized model of human mental processing to judge the true abilities of artificial systems distorts the comparison. We ask which model of human mental processing is implicit in this comparison (single factor or multifactorial) and propose that a short-term memory effect may account for the bias. We end with a proposal for a multifactorial model of intelligence.

---


### 253. [Overcoming Replay in Online Continual Self-Supervised Learning via Multi-Patch Representations](https://arxiv.org/abs/2612.28898)

**<font color=#1a73e8>作者：</font>** Giacomo Cignoni, Andrea Cossu, Alexandra Gomez-Villa 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Online Continual Learning methods train a model on a non-stationary data stream in a single pass, with access to only a few examples at each step. To mitigate catastrophic forgetting in this setting, most approaches rely on replay strategies. However, in applications with strict privacy regulations the usage of replay is forbidden. To address this limitation, we propose Continual MultiPatches (CMP), an effective plug-in for existing Self-Supervised Learning (SSL) strategies that avoids the use of replay samples. CMP generates multiple patches from a single example and projects them into a shared feature space, where patches coming from the same example are pushed together without collapsing into a single point. Enforcing multi-patch relationships improves convergence and creates a robust latent space, compared to conventional SSL losses. Through extensive evaluation on Online Continual Learning benchmarks, CMP surpasses replay and other SSL-based strategies, with the same restricted budget across methods. These results challenge the role of replay as a go-to solution for Online Continual Learning.

---


### 254. [Chao Phraya ASR: Open Thai and Isan Speech Recognition from Public Data](https://arxiv.org/abs/2612.28904)

**<font color=#1a73e8>作者：</font>** Phurinat Polasa, Thanapon Thanadunpremdet, Pattarapol Vanitchayakitpaiboon 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We describe Chao Phraya ASR, a 618M-parameter speech recogniser for Thai. It is obtained by fine-tuning Pathumma ASR RNNT 0.6B, an open Thai transducer, on 15,074 hours of public speech, most of which comes without a human transcript. Web and machine labels are kept when they agree with a teacher model or replaced when two teachers agree, and the spelling of a few frequent colloquial words is unified. The released weights interpolate between the starting and the fine-tuned model, with the interpolation weight chosen on development data. With greedy decoding the model reaches a weighted character error rate (CER) of 12.80% on six public Thai test sets, against 14.55% for the starting model and 13.47% for VISAI OpenSpeech with beam search under the same scoring. Most of the improvement is on meeting speech and Isan dialect. On Isan, whose test speakers also appear in the training split we use, the CER falls from 7.44% to 4.83%; our Isan training labels use standard Thai spelling, and scored against that spelling the CER would be 2.33%. Human-labelled recordings alone (2,354 hours, 885 of them Thai) already bring the weighted CER down to 13.03%; the machine-labelled ones help mainly on online video, and unifying the spelling has no measurable effect on the weighted CER. A second run of the full recipe gives 12.82%. Fine-tuning took 16 GPU-hours on H200 GPUs, whereas an earlier model that we trained from a multilingual checkpoint without Thai used about 130 GPU-hours and reached 13.93%. The Thai ASR Leaderboard has since evaluated the model, including its private lecture set, and ranks it 11th of 62 systems and third among the open ones. Far-field meetings remain difficult at 44.11% CER. A 110M-parameter version for CPUs reaches 14.77%. We also document our search for test-set overlap and the test results that were known to us during development.

---


### 255. [Phy-Judger: Learned Physics Rewards for Joint Prompt and Video RL](https://arxiv.org/abs/2612.28916)

**<font color=#1a73e8>作者：</font>** Hui Li, Jun Dan, Chaojie Mao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While modern video generators synthesize visually compelling clips, they frequently violate basic physical laws. Many reinforcement learning (RL) methods for video generation rely on hand-crafted verifiers that use object tracks, 3D estimates, or simulation states to check individual physical properties. These measurements can be unreliable in open-world scenes, and violations outside each verifier's scope go unpenalized. We learn a reward that localizes physical violations in space and time and use it to jointly train a prompt rewriter and a video generator through online RL. We curate 10,114 video preference pairs spanning 25 sub-scenes in five physical categories. We assign preferences by construction, pairing real and synthetic videos, outputs of stronger and weaker generators, or videos generated from original and perturbed prompts. Annotators identify the visible evidence for each label, and we filter the resulting rationales for consistency. We train Phy-Judger, a vision-language reward model, to identify violations with time intervals and bounding boxes before predicting preferences and scores across six physical dimensions. Both policies learn from the same generated videos using advantages normalized separately for each dimension. When prompts omit physical details, the rewriter specifies material, contact, and support conditions while preserving the requested event. Joint RL raises VBench-2.0 Physics from 75.80% to 78.83% on MiniMax-H3 and from 59.76% to 64.14% on Wan2.1-1.3B. On MiniMax-H3, it also raises PhyWorldBench physical commonsense from 0.155 to 0.203 and yields a 16.0-percentage-point win--loss margin in blinded human evaluations.

---


### 256. [SC-KAN: Selective Conditional Injection for Pansharpening with Kolmogorov-Arnold Networks](https://arxiv.org/abs/2612.28920)

**<font color=#1a73e8>作者：</font>** Yuxiang Shen, Xueheng Li, Xuanhua He 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pansharpening fuses spectral information from low-resolution multispectral (LRMS) images with spatial details from panchromatic (PAN) images to reconstruct high-resolution multispectral imagery. Kolmogorov-Arnold networks (KANs) introduce learnable univariate splines on network edges, providing flexible nonlinear representation for modeling cross-modal injection that varies with local spatial structure and spectral bands. However, directly applying KANs to pansharpening faces two key challenges: role mismatch, where replacing dense convolutional projections with KANs weakens local spatial bias and adds heavy cost with minimal accuracy gain; and scale mismatch, where deploying conditional KAN modules at high resolutions is vulnerable to high-frequency pixel fluctuations, leading to noticeable performance degradation. To address both issues, we propose the Selective Conditional Injection Network (SC-KAN), which keeps gated convolutional backbones for dense feature extraction and focuses KANs on compact channel calibration and low-resolution cross-modal interaction. Specifically, dual branches first extract PAN and upsampled LRMS features and calibrate them with a KAN Channel Attention Block (KAN-CAB). Next, a five-level U-shaped KAN Multiscale Conditional Injection (KMCI) module selectively deploys KAN Conditional Modulation (KCM) at low-resolution encoder stages and KAN Local Aggregation (KLA) at corresponding decoder stages, while finer scales retain convolutional conditioning. Finally, residual fusion combines the refined features to reconstruct the output. Experiments on WorldView-II, WorldView-III, and GaoFen-2 demonstrate state-of-the-art reconstruction quality. Ablation, scale, and cost analyses further confirm SC-KAN's dual advantage in accuracy and efficiency over direct projection replacement and full-scale KAN deployment.

---


### 257. [Structure as State, Not Skip: Bridging Semantic Representation and Structural Detail for 3D Medical Image Segmentation](https://arxiv.org/abs/2612.28922)

**<font color=#1a73e8>作者：</font>** Peibo Song, Xiaotian Xue, Jinshuo Zhang 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Transformer-based architectures have become widespread in 3D medical image segmentation, yet their gains over strong convolutional baselines remain limited. We trace this mismatch to a representation-structure dilemma: skip connections preserve structure but let information bypass the Transformer; removing them makes the Transformer indispensable but weakens structural detail. The dilemma stems from conflating a task requirement with a U-Net design choice: structure must be preserved, but it need not pass through skip connections. Decoupling the two reveals a third possibility: structure as state, not skip. We realize this principle with Flumina, a multi-stream network that maintains multi-scale persistent states within a shared Vision Transformer backbone. Each sublayer combines these states, applies a shared transformation, and produces token-level updates for each state, while identity residual mappings maintain them across depth. Flumina thus keeps the Transformer responsible for representation learning while preserving structural detail. Experiments across multiple benchmarks and random seeds demonstrate its effectiveness. Code is available at this https URL.

---


### 258. [Hierarchical Structural Uncertainty: A General Framework for Representing Uncertainty in Predictive Models](https://arxiv.org/abs/2612.28936)

**<font color=#1a73e8>作者：</font>** Gabriela Czanner, Martina Billichova, Dmytro Furman 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Predictive models increasingly support decision-making across artificial intelligence, machine learning, statistics, and the sciences. Although substantial progress has been made in estimating, calibrating, and decomposing predictive uncertainty, existing approaches typically represent uncertainty only after marginalisation into a predictive distribution. This aggregation collapses structurally distinct sources of uncertainty into a single predictive summary, limiting the interpretability of predictive uncertainty and its relevance for downstream decision-making.
We introduce Hierarchical Structural Uncertainty (HSU), a general framework for representing uncertainty in predictive models prior to marginalisation. Rather than proposing another uncertainty metric, HSU preserves the hierarchical structure of uncertainty throughout the prediction process, explicitly representing uncertainty arising from limited knowledge (epistemic uncertainty) and variability inherent to the data-generating process (aleatoric uncertainty). The framework is model-agnostic and applicable across both statistical and machine-learning models.
Building on this representation, we introduce the Window of Possibilities (WOP), a decision-aware representation that characterises the stability of threshold-based decisions by jointly considering predictive uncertainty and threshold proximity. We establish theoretical properties of the proposed framework, including a notion of dominance under which decisions remain stable whenever the predictive interval lies entirely on one side of a decision threshold. Through theory, simulations, and biomedical applications, we show that structural uncertainty reveals distinctions obscured by conventional marginal summaries.

---


### 259. [Complementary Retrieval Geometries for Enhancing Multivariate Time Series Forecasting](https://arxiv.org/abs/2612.28937)

**<font color=#1a73e8>作者：</font>** Kaipeng Xu, Xiang Liu, Yan Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented forecasting provides multivariate time-series forecasters with additional evidence by reusing trajectories that follow similar historical states; its effectiveness depends on how predictive historical similarity is defined. Existing methods typically organize retrieval around one principal criterion, causing a target variable's temporal shape and its dynamic role in a multivariate system to share the same similarity definition. We propose CoReG, a complementary retrieval framework for multivariate time-series forecasting. CoReG constructs two semantically distinct retrieval geometries: TimeGeo matches the target variable's multiscale temporal shape, while RoleGeo matches its system role using stable cross-variate relations and time-aligned role responses. The two paths independently retrieve the target variable's own historical future segments, form separate views relative to the same frozen backbone forecast, and produce the final prediction through symmetric merging. Across ten datasets and seven forecasting Backbones, CoReG reduces MSE in 68 of 70 dataset-Backbone pairs and MAE in all 70 pairs, with mean relative reductions of 14.06% and 10.12%, respectively.

---


### 260. [LotusTea-Bench: Benchmarking Interaction-Induced State Memory in Video World Models](https://arxiv.org/abs/2612.28941)

**<font color=#1a73e8>作者：</font>** Meihao Fan, Yuanlong Larry Di, Hongyang Cheng 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models (VWMs) must remember how past interactions changed the world to simulate its subsequent evolution. We study interaction-induced state memory: retaining the latest valid object states and recovering them upon subsequent revelation. Extended histories, multiple memory targets, distracting events, similar objects, and repeated state updates challenge this capability. Existing benchmarks primarily assess scene consistency or state evolution, leaving interaction-induced state recovery under these conditions underexplored. We introduce LotusTea-Bench, a benchmark for this capability in action-conditioned VWMs across action interfaces and embodiments. We construct controlled tests along memory duration and four interference factors to characterize how state recovery varies with memory demands. A two-stage evaluation framework checks target observability and interaction physics, then assesses the inventory, appearance, and spatial relations of revealed objects. This separates target-revelation failures from historical state-recovery errors. We collect real-world human interactions and reconstruct them in simulation, yielding 1,947 evaluation instances across 53 task categories supporting Text Control, Direct Action, and Visual Signals. Evaluation across 15 VWM settings reveals failures in both interaction execution and state recovery, with the highest Memory Score below 55 points.

---


### 261. [FedHVLN: Bridging Heterogeneous Models for Federated Vision-Language Navigation](https://arxiv.org/abs/2612.28974)

**<font color=#1a73e8>作者：</font>** Tengteng Zhu, Can Liu, Feng Liang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Federated vision-language navigation (VLN) trains agents from private environments, but averaging native models requires matching parameter shapes. We introduce FedHVLN, which shares compatible language-side modules while retaining each client's navigator. Four stages train a human-instruction encoder and transformation, a federated Speaker that turns local route context into pseudo-instructions, a feature generator aligned with human features, and pseudo-instruction navigation. Clients upload only the shared modules designated at each stage; inference uses the human-instruction path. On the Room-to-Room (R2R) validation split (1,021 held-out instructions from 56 previously seen environments), the mixed federation reaches a 64.45% success rate (SR) and a 61.69% success weighted by path length (SPL). At the end of the matched training runs, cross-width sharing outperforms within-width sharing by 3.134 percentage points in pooled SR and 3.225 points in pooled SPL. Both evaluated subsets have positive point differences on all five navigation metrics, although exploratory scene-resampling intervals for the compact-model subset include zero. Across 2,349 human instructions in 11 previously unseen environments, the mixed federation also achieved higher SR and SPL than both FedVLN baselines, before and after pre-exploration on local routes.

---


### 262. [Near-optimal PAC Learning for Low-rank MDPs](https://arxiv.org/abs/2612.28975)

**<font color=#1a73e8>作者：</font>** Ruiquan Huang, Jiawen Cheng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Low-rank Markov decision processes (MDPs) provide a general framework for reinforcement learning in large or continuous state spaces with unknown representations. However, whether near-optimal sample complexity can be achieved using only a maximum-likelihood estimation (MLE) oracle and polynomial additional computation remains unclear. In this work, we resolve this question for probably approximately correct (PAC) learning with known per-step rewards in $[0,1]$. We propose an uncertainty marking algorithm for both time-homogeneous and time-inhomogeneous MDPs. Its exploration bonus controls the model error over a whole trajectory using the probability of at least one uncertainty mark. The algorithm uses MLE as its only optimization oracle, with bonus estimation and optimistic planning implemented in polynomial time using fitted-model evaluations and samples. We show that, with probability at least $1-\delta$, our algorithm returns an $\varepsilon$-optimal policy using $\widetilde O(H^3dA\log|\Theta|/\varepsilon^2)$ episodes in the homogeneous setting and $\widetilde O(H^4dA\log|\Theta|/\varepsilon^2)$ episodes in the inhomogeneous setting, where $H$ is the horizon, $d$ is the rank, $A$ is the number of actions, and $\Theta$ is the common finite realizable kernel class with $|\Theta|\ge2$. Moreover, we establish lower bounds that match these rates up to logarithmic factors, showing that our algorithm achieves near-optimal PAC sample complexity in both settings. Finally, we evaluate a neural implementation on a synthetic continuous-state block MDP and on CartPole-v1.

---


### 263. [DeFT: Learning Dynamic Deviations with Template Guidance for Traffic Forecasting](https://arxiv.org/abs/2612.28976)

**<font color=#1a73e8>作者：</font>** Qi Feng, Zidong Wang, Yujie Cui 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Traffic forecasting is a core task in intelligent transportation systems. From a temporal perspective, traffic flow exhibits stable periodic patterns and dynamic this http URL decomposition-based approaches commonly model these two components separately. However, the evolution of traffic deviations is often closely related to the underlying periodic patterns. Consequently, these patterns can provide valuable guidance for forecasting future deviations. Motivated by this, we propose Deviation Forecasting with Template Guidance (DeFT), which explicitly leverages fixed daily cycle templates to guide the prediction of dynamic deviations. Specifically, a deviation encoder jointly encodes historical deviations and the corresponding template segment to characterize the current traffic state. A template encoder incorporates this state at the forecast boundary and recurrently processes the future template to capture the evolution of deviations. A single layer spatial temporal Transformer further models dependencies across time steps and sensors. The predicted deviations are added to the corresponding template values to obtain the final forecasts. Extensive experiments on eight real-world traffic datasets demonstrate that DeFT achieves state-of-the-art performance.

---


### 264. [SGNet: A Scan-then-Gaze Network for Efficient Moving Object Detection in Satellite Videos](https://arxiv.org/abs/2612.28988)

**<font color=#1a73e8>作者：</font>** Hongge Li, Qiang Ling, Yihang Luo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Moving object detection (MOD) in satellite videos is a challenging task due to small target sizes, large-scale scenes, and complex background clutter. Motion cues in videos can often provide more distinct features for MOD. However, existing methods typically process the entire video densely, overlooking the spatial sparsity of moving targets in satellite videos, which wastes substantial computational resources on extensive backgrounds. To address this issue, we propose a scan-then-gaze network (SGNet), which is inspired by the human visual system (HVS) to achieve efficient dense-to-sparse spatio-temporal modeling. Specifically, in step 1, mimicking the peripheral vision of retinal rod cells, SGNet performs a coarse "scanning" to rapidly localize potential target regions. This step transforms dense features into sparse features, thereby discarding vast background regions. In step 2, mimicking the foveal vision of retinal cone cells, SGNet performs fine-grained "gazing" over the sparse features to refine the features efficiently. In this step, we design a trajectory aggregation attention (TAA) module that aggregates features along short-term trajectories from adjacent frames, thereby improving the separability between targets and background clutter, as well as among different targets. Extensive experiments on the VISO and SDM-Car datasets demonstrate the superiority of the proposed SGNet in both detection accuracy and inference efficiency compared to existing methods.

---


### 265. [SURVEYOR: Training-Free Decomposition for Long-Range Latent World-Model Planning](https://arxiv.org/abs/2612.28989)

**<font color=#1a73e8>作者：</font>** Hasaan Ahmad, Gaojie Jin, Zeyu Fu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Latent world-model planners succeed at short goal distances but fail at long ones, and hierarchical variants repair this failure by decomposing a distant goal into a sequence of latent subgoals. However, existing hierarchical planners make two decisions by fixed schedule rather than by evidence: they regenerate the subgoal sequence at every replanning step, even when the previous draft remains consistent with execution, and they decompose every goal, even when the executor could reach it directly. We introduce SURVEYOR, a training-free, plug-and-play decomposition layer that sits between an executor and a frozen world model and makes both decisions from the world model's own latents and predictions. A \emph{drafter} proposes latent subgoals a fixed number of steps ahead; an \emph{accept rule} reuses the remaining draft while the achieved latent state agrees with the subgoal just pursued; and an \emph{arbiter} bypasses or retires drafting once the goal is predicted to be within the executor's reach. Both decisions use a tolerance calibrated offline from observation pairs that the benchmark's success criterion treats as equivalent. Extensive experiments over five executors, spanning sampling-based, gradient-based and amortized planners, and four environments show that SURVEYOR raises success at the longest PushT goal distance from below $10\%$ to above $92\%$ for every search-based executor while issuing up to two fifths fewer drafter calls than every-step drafting, and improves both the average and the worst-case success of all five executors over the seventeen combinations of environment and goal distance. Code is available at this https URL

---


### 266. [Multi-Part Triplane-based Gaussian Splatting for Efficient Articulable Object Modeling](https://arxiv.org/abs/2612.29009)

**<font color=#1a73e8>作者：</font>** Pingping Cai, Guan-Ming Su  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Articulable object modeling is fundamental for interactive digital twins in VR/AR, robotics, and simulation. While 3D Gaussian Splatting enables high-fidelity novel-view rendering, existing methods are largely designed for static scenes and struggle to provide controllable, part-level articulation with compact model size. This gap is especially critical for real-world objects, where multi-part structures, cross-state occlusion, and mixed joint types make joint learning and geometry reconstruction difficult. In this work, we present Multi-Part Triplane-based Gaussian Splatting (MP-TVGS), a unified framework for efficient and controllable articulated-object modeling from multi-state, multi-view images. Our key idea is to leverage a triplane-based representation for efficiency while decoupling the canonical representation from motion. Specifically, we learn anchors and triplane features in a canonical space and apply explicit part-wise forward kinematics to generate articulated states. This design mitigates feature inconsistency during motion and supports stable optimization for both revolute and prismatic joints. To further improve stability and performance, we introduce regularization losses that encourage meaningful joint position and geometric consistency. The proposed framework jointly optimizes appearance, geometry, and motion parameters in an end-to-end manner, producing compact representations that remain structurally interpretable and articulation-ready.

---


### 267. [MultiProjHD: Projection-Aligned Unsupervised HDC Ensembles for Efficient Edge Inference](https://arxiv.org/abs/2612.29011)

**<font color=#1a73e8>作者：</font>** Siddharth Sharma, Anya Wang, Tajana Rosing 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Embedded systems often need to learn from unlabeled data under tight resource constraints. Hyperdimensional computing (HDC) is attractive for this setting, but unsupervised HDC still suffers from limited clustering accuracy. Ensemble learning can improve robustness, yet unsupervised HDC ensembles are difficult to combine because independently trained clusters lack label-based correspondence and may reside in different projected hyperspaces. We propose MultiProjHD, which combines bootstrap sampling and learner-specific random projections with projection alignment into a common HDC space, followed by intra- and inter-learner centroid consolidation. Across five datasets, MultiProjHD improves clustering accuracy by up to 8% over existing unsupervised HDC baselines while reducing the retained ensemble centroids by up to 7.7x. The resulting model preserves single-model inference without retaining the complete ensemble during deployment.

---


### 268. [TETHER: Causal Plug-and-Play Refinement for Frozen Surgical Stereo Estimators](https://arxiv.org/abs/2612.29012)

**<font color=#1a73e8>作者：</font>** Leonardo Pampaloni, Andreas Møgelmose  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most stereo estimators used in robot-assisted endoscopic surgery process each frame independently, and their predictions can fluctuate under specularities, weak texture, tissue deformation, tool occlusion, and camera motion. Existing video-stereo methods address this instability by coupling temporal reasoning to a specific estimator. We ask whether a single causal refiner can instead be trained once and transferred unchanged across heterogeneous frozen estimators. We present TETHER, a 154,874-parameter causal plug-and-play refiner that uses only a frozen estimator's disparity and shared motion evidence to predict a per-pixel mixing weight that bounds the refined output between the current estimate and motion-aligned memory. It accesses neither internal features nor future frames, enabling streaming refinement within robotic perception loops. Trained on predictions from three estimators, the same TETHER model improves mean EPE for all five evaluated stereo estimators across development, held-out, and out-of-domain data: all 15 estimator $\times$ evaluation-regime combinations improve, including two estimators never used for training or model selection. On DRENDS, used only for evaluation, TETHER improves disparity EPE, cache-grid Bad3, and metric-depth MAE and RMSE in all 25 recording $\times$ estimator combinations. With motion alignment and evaluation support held fixed, TETHER reduces mean EPE by 3.69%, compared with 0.59% for the best constant-weight blend, while creating fewer new bad pixels. These controlled comparisons show that the advantage is not explained by temporal averaging alone.

---


### 269. [Form, Shape, Alignment: What Should 3D Face Distances Preserve?](https://arxiv.org/abs/2612.29015)

**<font color=#1a73e8>作者：</font>** Leonardo Pampaloni, Claudio Ferrari, Federico Nocentini 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Comparing face meshes is essential for studying facial variation, retrieving similar faces and recognizing individuals. As differences in mesh topology make direct comparison difficult, existing methods typically align surfaces before comparing them. Yet, alignment can conceal meaningful differences in size and shape. We investigate this problem and define two geometric references without pairwise registration: form, which preserves physical size, and shape, which removes it. We show that standard alignment choices dictate whether a distance measures form or shape: on unseen real subjects, removing size lowers agreement with the form reference. Retaining size can improve identity verification, whereas human resemblance judgments rely primarily on shape. Building on Kendall's size-and-shape decomposition, we propose a recipe that combines a size estimate per face with a shape distance per pair into a form distance in millimeters, improving rigid Iterative Closest Point (ICP) and morphable-model fits across 14 of 15 settings. Furthermore, we introduce FORMA, a learned encoder that distills this formulation into a single forward pass per mesh. Its fastest variant computes all pairwise distances across 10,000 meshes in about a minute, with an error similar to that of morphable-model fits, which take at least ten times longer, while rigid ICP takes days.

---


### 270. [What Does Logit Distillation Preserve in Pre-Trained Class-Incremental Learning?](https://arxiv.org/abs/2612.29026)

**<font color=#1a73e8>作者：</font>** Chaofan Pan, Yonghao Li, Xin Yang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Stored-logit replay mitigates forgetting in class-incremental learning by caching earlier outputs of the model and regressing to them during later training. With a fixed classification head, however, every saved example also carries outputs for classes that had no positive training examples at the time of storage. Discarding those coordinates and distilling only over classes already observed appears to be a harmless simplification. We investigate what these omitted constraints preserve and show that the simplification is not harmless. Removing them consistently eases the acquisition of new classes, yet its net effect on final accuracy reverses across training settings. Amplifying the masked distillation gradient to match the full-gradient magnitude at the same model state does not recover full-distillation accuracy, and the remaining loss concentrates in discrimination between tasks rather than classification within a task. Local gradient probes and partial-restoration experiments explain why. Many omitted coordinates correspond to classes learned after the example was stored, so constraining them restricts updates that later tasks rely on. Restoring only these later-learned coordinates reproduces most of the masking effect whether masking lowers or raises accuracy, whereas restoring coordinates for classes that remain unseen has a much smaller impact. For classifiers evaluated without post-hoc bias correction, the gap between within-task and all-class accuracy also widens under temperature-scaled KL distillation, seen-class-only cross-entropy simulating an expanding head, and slow-learner fine-tuning. Stored-logit constraints therefore shape cross-task discrimination in a way that scalar strength alone does not explain, and their value depends on which updates they restrict rather than on how strongly they constrain.

---


### 271. [HyperBeam: Codebook-based beamforming for NextG networks](https://arxiv.org/abs/2612.29033)

**<font color=#1a73e8>作者：</font>** Drake Lovelady, Zaid Aljerme, Benjamin Scott 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Beamforming is a key control function in NextG terrestrial and non-terrestrial networks, but existing neural beam management methods can be costly for edge and on-board platforms due to their latency, memory traffic, and inference-energy demands. This paper presents HyperBeam, a Hyperdimensional Computing (HDC) framework for digital codebook-based beamforming. HyperBeam encodes radar, channel, or communication features into high-dimensional vectors using Fourier feature encoding, learns beam-class prototypes, and performs beam selection through associative search over the learned codebook representations. We evaluate HyperBeam on terrestrial 6G and satellite beamforming datasets and compare it against MLP, CNN, LSTM, and transformer-based baselines. Experimental results on three datasets show that HyperBeam achieves an average top-1 accuracy within 2% of the strongest deep-learning baseline while improving average top-5 accuracy by more than 1%, requiring only 132 KB and improving CPU/GPU beam-decision latency by 28-2,465x. Despite occasional beam-index errors, HyperBeam incurs only 0.097 b/s/Hz average rate loss, in line with the strongest neural baselines. We further demonstrate the accelerator compatibility of HyperBeam by mapping its complete inference graph to the Qualcomm Snapdragon X Elite Hexagon NPU through ONNX/QNN, achieving 53 us inference latency without CPU fallback. These results demonstrate that the regular vector operations underlying HDC are well suited to commercial inference-oriented accelerators for real-time edge beamforming.

---


### 272. [daVinci-Searcher: Eliciting Deep Research Capabilities Data Efficiently](https://arxiv.org/abs/2612.29038)

**<font color=#1a73e8>作者：</font>** Yikun Wang, Zhen Huang, Xuefeng Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Deep research agents are increasingly important for solving complex, information-intensive tasks that require sustained search and evidence integration, and training on synthetic trajectories has enabled open-source agents to achieve performance competitive with proprietary systems. We ask: Can a small set of high-quality trajectories elicit strong deep research capabilities data efficiently through supervised fine-tuning alone? We introduce daVinci-Searcher, which combines scalable task synthesis with trajectory selection. Our Wikidata-based pipeline constructs challenging, verifiable multi-entity questions, using obfuscated entities and cross-entity constraints to control difficulty and encourage sustained search. We further identify looping reasoning in teacher trajectories, where excessively long assistant turns revisit the same hypotheses without progress. Supported by external judge evaluations, our loop-aware trajectory filtering uses maximum per-turn reasoning length as a proxy for looping and improves performance without requiring correct final answers. We find a practical sweet spot at 2,000 training trajectories across 4B and 35B students, with no consistent gains from further scaling. Our 35B agent achieves 66.4% on BrowseComp, 60.8% on BrowseComp-zh, and a 62.8% macro average across six research benchmarks, outperforming the same backbone fine-tuned on the substantially larger S1-DR and Red-Searcher datasets.

---


### 273. [SceneRoll: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing](https://arxiv.org/abs/2612.29054)

**<font color=#1a73e8>作者：</font>** Leo Keber, Matthias Nießner, Yu Chi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose SceneRoll, a Diffusion Forcing model for unbounded indoor 3D Gaussian scene generation. Existing methods for large-scale 3D scene generation generate scenes by conditioning each new window on previously generated content that remains fixed. Errors in earlier windows therefore cannot be corrected and propagate to later ones. To generate scenes of arbitrary size, we apply Diffusion Forcing to a dense latent canvas of 3D scenes, assigning an individual noise level to every token. This allows overlapping regions to remain partially noisy, such that existing content can still be refined while new windows are generated. To this end, we introduce a wavefront sampler that traverses the scene at a constant cost per window, together with Wavefront Forcing, a training scheme that matches the noise levels seen during training to those of the sampler. As a result, a single model supports unconditional generation, scene completion, and scene extension. Through extensive experiments, we demonstrate that SceneRoll significantly improves visual quality over prior work, with substantially reduced drift over the evaluated distances from the initial window.

---


### 274. [JUMEAU: Joint Diffusion for Map-Ego Alignment in Urban Scene Generation](https://arxiv.org/abs/2612.29057)

**<font color=#1a73e8>作者：</font>** Thang-Anh-Quan Nguyen, Fusang Wang, Nathan Piasco 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion models have emerged as powerful tools for generating diverse urban driving videos. However, existing approaches typically rely on predefined map layouts to guide generation, limiting their ability to synthesize novel scenes. We present JUMEAU, a unified framework for the joint generation of map layouts and perspective driving videos. We first introduce a novel map representation that encodes road geometry, scene layout, and dynamic agent attributes. Represented in bird's-eye view, the map provides a spatially comprehensive and occlusion-free description of the scene, complementing the visual appearance captured by perspective videos. Building on this, we propose a multimodal spatiotemporal diffusion transformer that denoises map and image latents together, enabling the simultaneous generation of visually realistic videos and structurally consistent scene annotations. Extensive experiments demonstrate that JUMEAU achieves high-quality generation while maintaining strong structural and visual alignment between the generated maps and videos. Beyond joint generation, JUMEAU supports map-conditioned image generation, enabling precise control over ego-vehicle behavior, surrounding agents, and scene appearance, as well as image-to-map generation for structured perception and scene understanding.

---


### 275. [The User Is Gone, the System Remains: Post-User Security and Digital Governance After Death](https://arxiv.org/abs/2612.29059)

**<font color=#1a73e8>作者：</font>** Supriya Khadka, Dhiman Goswami, Sanchari Das  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Digital systems continue to govern accounts, devices, data, and recovery channels after the account holder dies, even though security and privacy mechanisms are usually designed around a user who can authenticate, consent, recover access, object, or clarify intent. We introduce post-user security to describe the security and privacy problems that emerge when digital systems continue operating after the user can no longer act. To examine these problems in practice, we conducted an empirical content analysis of 800 Reddit posts about post-mortem digital privacy and security. We coded posts across eight dimensions: digital asset, actor requesting access, desired action, privacy tension, access barrier, policy gap, emotional context, and risk type, and analyzed relationships using descriptive statistics and bias-corrected Cramer's $V$. Our findings show that post-mortem digital privacy extends beyond social media memorialization and digital inheritance: phones and devices were the most common digital asset category (29.9%), socially connected actors made most claims (70.6%), and data loss was the dominant risk (49.1%). Reported governance gaps also spanned multiple institutional layers, including device access, absent legacy planning, unclear platform processes, fraud response, and legal uncertainty. Based on these findings, we derive a Post-Mortem Digital Governance Framework and apply it to policy design, showing how post-mortem governance can move toward purpose-limited, asset-specific, actor-sensitive, and context-aware mechanisms.

---


### 276. [CryptoBench-SC: A Benchmark for Verifiable Evaluation of Agents in Symmetric Cryptanalysis](https://arxiv.org/abs/2612.29063)

**<font color=#1a73e8>作者：</font>** Pengyuan Wang, Xutong Mu, Xiao Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agents offer a new route to automating symmetric cryptanalysis, but evaluating their capabilities requires verifying final answers and checking whether analytical conclusions are supported by reliable evidence. Existing benchmarks lack systematic coverage of research-level tasks in symmetric cryptanalysis and struggle to verify whether modelling, solving and verification artifacts jointly support a conclusion. We present CryptoBench-SC, a verifiable execution-based benchmark for evaluating agents in symmetric cryptanalysis. We extract analysis problems from public papers, supplementary materials and authors' source code. Through constrained instantiation and self-contained reformulation, we construct 170 tasks with explicit boundaries and establish reference conclusions and task-specific verifiers through recomputation, independent tool replay and expert cross-review. We introduce Trajectory-to-Evidence (T2E) to evaluate diverse solution routes and heterogeneous outputs. T2E extracts traceable evidence from messages, commands, tool results, solver logs and file artifacts, then checks whether the evidence and its relationships satisfy the conditions required to establish each conclusion. It evaluates final answers and process evidence separately without requiring agents to reproduce a fixed solution route.
We evaluate 24 combinations of six mainstream models and four mainstream agent frameworks. Even the best-performing combination achieves verifiable completion on only 37.1% of tasks, leaving a clear gap to reliable autonomous cryptanalysis. Performance on bound derivation and proof tasks is also limited, with an average completion rate of only 29.3%. These findings indicate that progressing from executing searches and computations to reaching well-supported analytical conclusions remains a key challenge for agents in cryptanalysis research.

---


### 277. [Stability of deep test-time-training memories: divergence and silent collapse](https://arxiv.org/abs/2612.29065)

**<font color=#1a73e8>作者：</font>** Joseph Léger, Amaury Planquart, Lai Xing Ng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Test-time-training memories, popularised by Titans and ATLAS, store the past in the weights of a small neural network. This network keeps learning while the model reads the input sequence: each new token triggers a gradient step on the network's prediction error. The memory thus updates at a fixed cost, regardless of the context length. The mechanism is fragile. The memory is a network continuously rewritten by the data it must retain, and several works report instabilities. Yet no stability condition has been established for a memory that is itself a deep network. We study this stability on two independent implementations, ours and the most widely used open implementation. We find two ways in which these memories fail. The first is divergence. The error on which the memory learns, its inner loss, has a curvature that depends on the memory's weights themselves. When the weights grow, the curvature grows, the next gradient step makes them grow further, and they tend to infinity within a single forward pass. A simple design rule prevents it: bound the size of each write and keep a positive forgetting rate. Orthogonalising the write without bounding its size is not enough. The second is collapse. The memory stays finite but loses its diversity: almost all its writes end up pointing in the same direction, and the state uses only a small part of its dimensions. This collapse is learned during training, and the model's prediction loss barely moves while it happens. Collapse has a cost: after a long stream, a collapsed memory stores fewer key-value pairs than a healthy memory. The prediction loss signals neither divergence nor collapse. The rank of the memory state does signal collapse, at the cost of one singular value decomposition.

---


### 278. [Robuster SAM: Robustifying Segment Anything through Attack-Conditioned Low-Rank Capacity Allocation](https://arxiv.org/abs/2612.29075)

**<font color=#1a73e8>作者：</font>** Qi Song, Yingjie Lu, Ziyuan Luo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The Segment Anything Model (SAM) has demonstrated strong zero-shot promptable segmentation, but remains vulnerable to white-box adversarial perturbations. Full-model adversarial training is computationally expensive and may degrade the general representation that makes SAM broadly useful. Low-rank adaptation offers a parameter-efficient alternative, yet conventional LoRA assigns the same rank to every adapted layer and ignores the non-uniform vulnerability of SAM's image encoder. We propose \textbf{Robuster SAM}, a parameter-efficient defense that allocates LoRA capacity according to the adversarial sensitivity of different encoder pathways. Given adversarial examples, we estimate each pathway's contribution to the segmentation loss through the interaction between its activation and loss gradient. Pathways with higher contribution receive larger LoRA ranks, while the remaining pathways use smaller ranks. The original SAM is kept frozen, and only the resulting mixed-rank adapters are optimized through adversarial training. Experiments across three segmentation datasets and multiple adaptive attacks show that Robuster SAM improves white-box robustness while maintaining a favorable trainable-parameter budget. Evaluation on 14 clean zero-shot benchmarks {indicates competitive clean box-prompt segmentation performance}. Comparisons with uniform-rank LoRA and controlled pathway ablations validate that the identified vulnerability hierarchy provides an effective basis for allocating robust adaptation capacity. The code is available on this https URL.

---


### 279. [Transfer Learning of a Neural Ship Hydrodynamics Surrogate across Vessel Families](https://arxiv.org/abs/2612.29083)

**<font color=#1a73e8>作者：</font>** Kirsten Odendaal, George Drakoulas  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural surrogates predict the hydrodynamics of a ship hull in a fraction of a second. Extending a surrogate to a new vessel type still requires a new set of costly simulations. Transfer learning can reduce this cost, but for ships it is unclear whether hull pressure and the free-surface wave field transfer equally well. This study extends the ShipNet surrogate to predict the wetted region, the hull pressure coefficient and the wave elevation from the dry hull geometry, the Froude number and the draft. We transfer the model in both directions between yachts and dredgers, using 840 nonlinear potential-flow simulations of 280 hulls. Full fine-tuning, head adaptation on a frozen encoder and low-rank adaptation (LoRA) are compared with training from scratch, at 5 to 100% of the target training hulls and with three seeds. The best strategy depends on the predicted quantity. For hull pressure, LoRA gives the lowest mean error in 8 of 10 settings of transfer direction and data fraction. It matches a model trained from scratch on all target hulls with 5% of the dredger training hulls and 50% of the yacht training hulls. For the wave field, head adaptation gives the highest mean $R^2$ in 8 of 10 settings. With 5% of the yacht training hulls, it reaches a wave $R^2$ of 0.93, against 0.44 from scratch. LoRA is less accurate on dredger waves. Adapters on every decoder stage close 48 to 78% of this gap to head adaptation, while a higher adapter rank adds little. The target training data needed to extend a ship surrogate to a new vessel family thus depends on the adaptation strategy and on the predicted quantity.

---


### 280. [Mosaic: Improving Out-of-Distribution Detection in Vision Transformers with Patch Representations](https://arxiv.org/abs/2612.29092)

**<font color=#1a73e8>作者：</font>** Md Tawheedul Islam Bhuian, Md Farhan Sadiq, Rahim Hossain 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Out-of-distribution (OOD) detection is critical for reliable deployment of vision models in safety-sensitive applications. Existing post-hoc OOD detectors primarily rely on global representations from the penultimate layer, potentially missing distributional information retained in patch tokens. We first examine this gap using class-conditional Mahalanobis distances and find that global and patch representations detect partly different OOD samples at matched in-distribution acceptance. Motivated by this, we introduce Mosaic, a post-hoc OOD detector that aggregates patch-token representations into an image descriptor, models its class-conditional geometry separately, and combines Mahalanobis distances computed in global and patch feature spaces, without modifying the pretrained backbone. Extensive experiments across vision transformer architectures and pretraining objectives show that Mosaic consistently improves OOD detection, reducing average FPR95 by 4.84-4.86 percentage points over the global-feature baseline under class-balanced and long-tailed calibration, respectively.

---


### 281. [Playing with Fire: A Systematic Study of Infrastructure-as-Code Security and its Ecosystem](https://arxiv.org/abs/2612.29095)

**<font color=#1a73e8>作者：</font>** Mojtaba Moazen, David Spielmann, Luca Di Grazia 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Infrastructure as Code has become the standard for managing cloud infrastructure, yet its security implications have received limited systematic attention. We present the first systematic security analysis of the Terraform ecosystem, grounded in its architecture, execution lifecycle, and trust boundaries. We identify five threat classes spanning supply chain, input and control plane, runtime execution, core artifact, and state/backend compromise, and validate their feasibility through proof-of-concept exploits. Our analysis shows that security depends critically on how attacker-controlled inputs propagate to security-sensitive operations across Terraform modules.
We therefore design and implement TFlow, a configurable inter-module static analyzer for source-to-sink reachability. We evaluate TFlow on 75 selected repositories maintained by Amazon, Google, and Microsoft. TFlow identifies 162 candidate paths in 49 repositories, of which manual validation confirms 144 vulnerable flows in 47 repositories, yielding 88.9% precision. Separately, at the time of writing, we have submitted 11 upstream vulnerability reports from TFlow and complementary analysis, collectively covering 14 unique repositories, all of which were confirmed by maintainers. Applying TFlow to 394,004 Terraform programs from 82,749 repositories identifies thousands of candidate security flows across the analyzed threat subclasses. Finally, 12 detection policies find Terraform-native defense mechanisms in only 69k of 1.5M files (4.55%), showing that explicit hardening is sparsely visible in real-world Terraform code.

---


### 282. [Count the constraints, not the tests: verifier diversity in reinforcement learning from execution feedback](https://arxiv.org/abs/2612.29096)

**<font color=#1a73e8>作者：</font>** Vicente Barros, Luis Carlos Casanova Afonso, Jorge Miguel Ferreira da Silva 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning from verifiable rewards (RLVR) trains a code policy against a test suite, so what it can learn is bounded by the distinctions that suite draws. Practice summarises a suite by the number of tests it holds. If no sampled program separates two tests, they state the same constraint, and a reward computed from twenty of them still takes only two values. We measure the distinctions instead, grouping a suite's tests by the pass and fail column they produce over twenty programs from a fixed checkpoint, and counting the distinct columns, the effective constraint count. The gap is wide in practice: among generations that pass at least one test of a five test suite, three quarters pass all five, a share that barely moves across three different models. We then hold the tasks, the prompt and the test count fixed and vary only which three tests the reward reads, over 9,535 tasks with 1,907 held out, five selection rules and three seeds each. From the same checkpoint, pass@1 rises from 9.5% when the three tests come from one cluster to 11.0% when they come from three while pass@20 moves by 0.4 points, so the gain is in single-attempt reliability. Every diverse seed stands above every seed of the redundant arm, of a redundant arm matched on pass rate and of a random draw. The result is for three tests per task on one benchmark of generated suites, where a generator rule sets the expected value of 46.5% of the held out tests.

---


### 283. [Quantifying Modality Contribution in Continuous User Memory](https://arxiv.org/abs/2612.29118)

**<font color=#1a73e8>作者：</font>** Yurii Laba, Kyrylo Yemets, Viktor Zozulia 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Personalized desktop agents must transform continuous, multimodal traces of user activity into a memory that contains enough useful information for retrieval while remaining compact over time. However, it remains unclear which observation modalities capture the most useful user knowledge, how complementary those modalities are, and how repeated observations should be consolidated without losing meaningful updates or recurring behavior. Our work quantifies how different modalities contribute to persistent memory representations and proposes methods for consolidating complementary modality-specific information into a compact and compute-efficient combination of modalities. We evaluate four desktop modalities: screen pixels, OCR text, accessibility trees, and interaction metadata, individually and in combinations. We additionally compare four proposition-merging strategies that reduce redundancy, incorporate temporal information, and control memory growth. Because repeated observations may restate existing knowledge, reflect updates, or capture recurring patterns, effective consolidation must distinguish redundant from novel, updated, and cyclic information. Our results show that Screen and OCR are the most accurate and stable individual modalities, with further gains from all pairwise combinations. At the same time, accessibility trees combined with interaction metadata offer the best overall trade-off between performance and computational efficiency. These findings highlight the complementary roles of modality selection and memory consolidation: modalities determine what user knowledge is captured, while consolidation determines what persists over time. Quantifying modality contribution together with proposition consolidation provides a principled basis for building compact, informative user representations for personalized and agentic information retrieval systems.

---


### 284. [When the target is still in the input: how added corruptions change what masked pretraining learns in medical imaging](https://arxiv.org/abs/2612.29120)

**<font color=#1a73e8>作者：</font>** Tirthajit Baruah, Punit Rathore  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-supervised pretraining for medical images often restores patches damaged by multiple corruptions simultaneously, such as masking, noise, and rotation, on the assumption that each corruption teaches something useful. In our initial experiments, which varied corruption strengths, how corruptions are combined, and auxiliary objectives, no combination reliably improved on its best component. To understand why, we study the simplest composite case in a controlled setup rather than propose a method. A small vision transformer learns to restore corrupted patches of CT and MRI images; we add noise, rotation, or an unchanged copy of the patch to masking under one loss and compare what the encoder learns with masking alone, using a control that separates seeing masking less often from the added corruption's own objective. In our experiments, on tasks defined by anatomy (organ classification in CT and prostate segmentation in MRI), adding a corruption never improved the frozen features and often weakened them, mainly through its own objective; the copy, whose target is its own input, hurt most. On segmentation of COVID-19 lesions in chest CT, adding noise improved them. These differences were largest for frozen encoders with few labels and mostly vanished with fine-tuning. A simple formal analysis offers an explanation consistent with these results: masking's loss is computed only at hidden patches, so it leaves free how the encoder describes the patches it can see, and an added corruption whose target stays in the input fills that freedom at little cost to masking and without opposing its gradient. In these experiments, whether this helped or hurt depended on whether the task needed anatomy or local appearance. We condense the results into four practices for designing single and composite patch corruptions. Code: this https URL

---


### 285. [EndoChrono: Time-Anchored Gaussians for Sequential 4D Reconstruction From Endoscopic Video](https://arxiv.org/abs/2612.29123)

**<font color=#1a73e8>作者：</font>** Taoyu Wu, Yiyi Miao, Jiaxin Guo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Intraoperative navigation, augmented reality, and postoperative analysis call for deformable tissue states and endoscope trajectories reconstructed from endoscopic video. As the endoscope moves, respiration and tissue manipulation deform the scene, while instruments can temporarily occlude it. Reconstruction therefore requires both a scene representation that preserves earlier tissue states while capturing transient local changes, and reliable camera pose estimation despite nonrigid motion. Most pose-free deformable methods, however, overwrite earlier tissue states and force transient motion and illumination changes into shared deformation and static colors. During frame alignment, they can also attribute tissue and instrument motion to the camera. To address these challenges, we present EndoChrono, a pose-free sequential four-dimensional reconstruction method for color and depth endoscopic video. Its key idea is time anchoring: each Gaussian keeps its creation time as a fixed anchor time. First, time-anchored surface Gaussians measure the shared deformation field and visibility from their anchor times, so earlier tissue states are preserved as newer frames arrive. Second, local motion and radiance residuals vanishing at these anchor times absorb transient motion and illumination changes, with the radiance residuals fitted in a lightweight fixed-pose final refinement. Third, deformation-aware camera pose estimation supplies the poses for time anchoring, using rigid reprojection flow and down-weighting nonrigid motion measured in each incoming frame. Against eight pose-free methods on StereoMIS, EndoNeRF, and SurgTAP-3D, EndoChrono achieves state-of-the-art rendering quality and camera trajectory accuracy.

---


### 286. [Beyond the Edited Patches: Cross-Token Recovery after Gradient-Selected Edits in Two Vision Transformers](https://arxiv.org/abs/2612.29129)

**<font color=#1a73e8>作者：</font>** Zirui Hu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> How much of the classification margin lost to local edits can the class token recover from unedited patches? I deleted mid-layer neuron contributions at 16 patches in a supervised ViT-B/16 and a zero-shot CLIP ViT-B/16. Selection used clean gradients that credit indirect paths through other patches. In an exploratory analysis of 200 ImageNet images, these edits reduced the mean classification margin by 0.47 and 0.88 logits, respectively. Holding class-token attention at its post-deletion weights in the last five blocks, I restored clean values from the 180 unedited patches alone. This recovered 49.9% of the loss in ViT and 28.4% in CLIP. Nearly all of this recovery persisted when patches received clean class-token feedback. Patches with large attention-weighted value changes tended to lie near the edited sites. Equating update lengths reduced the advantage of edited sites over attention-matched controls. For updates from edited positions, the final multilayer perceptron made a positive first-order correction to the classifier's readout on 194 of 200 images in ViT and 107 in CLIP. Thus, both models recovered margin away from the edits, but the last step raised the predicted margin more consistently in the supervised model.

---


### 287. [StereoGraft: Training-Free Text-To-Stereo Video Generation Via Stereo Branching](https://arxiv.org/abs/2612.29130)

**<font color=#1a73e8>作者：</font>** Israel Ben David, Noam Issachar, Matan Levy 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Stereoscopic video generation requires two views that agree on shared surfaces while coherently synthesizing regions visible to only one eye. We present StereoGraft, a training-free method that turns frozen text-to-video models into controllable stereo video generators. Our key observation is that depth estimated from intermediate video predictions stabilizes early in sampling, before fine appearance details emerge. This enables us to branch a right view from the left view's ongoing sampling trajectory through depth-guided latent warping, leaving most sampling steps available to synthesize newly visible regions. To maintain agreement as both views develop, we introduce a donor chain: periodic refreshes align shared surfaces with the evolving left view while preserving the right branch's own predictions in disoccluded regions. This mechanism supports concurrent sampling without modifying the generator's weights or architecture. The same approach converts existing videos to stereo through inversion, with direct control over stereo separation in both tasks. Experiments on Wan 2.1 and LTX-2.3 demonstrate the method's applicability across video backbones. On Wan 2.1, StereoGraft achieves the best stereo-quality and right-view image-quality scores among the evaluated methods at all four tested disparity settings in both tasks. Compared with the closest training-free baseline, it reduces multi-view inconsistency by 18-22% in real-video conversion, and generates stereo videos from text in less than half the time.

---


### 288. [Recurva: Explicit Recursive Self-Improvement via Nested Loops](https://arxiv.org/abs/2612.29132)

**<font color=#1a73e8>作者：</font>** Yilong Xu, Zilin Wang, Hangyu Ran 等 18 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recursive self-improvement (RSI) promises AI systems that strengthen not only their task performance, but also the mechanism that produces subsequent improvements. In practice, however, this recursive effect is rarely explicit: task gains alone cannot distinguish a better system from a better improver, gains are hard to attribute when system states, tasks, and budgets vary, and feedback consumed during optimization can mask poor generalization. We introduce Recurva, an infrastructure for designing, executing, debugging, and auditing RSI algorithms. At its core is an algorithm-independent nested-loops protocol: each layer encapsulates a self-contained self-improvement loop, while an outer layer optimizes the improvement mechanism beneath it and evaluates each candidate by executing that inner loop. Recurva realizes this protocol through modular loop layers that separate method-visible feedback (X) from sealed held-out evaluation (Y), paired with cross-layer nesting policies, hierarchical resource accounting, immutable snapshots, and persistent event logs. As a case study, we instantiate Harness$^2$, a two-layer harness-improvement algorithm, on Recurva: it raises the reproduction rate on CyberGym from 28.47% to 42.87%, yet yields no significant gain on Harvey LAB, where objective online feedback is absent and baseline headroom is scarce. A/B testing a held-out retention rule reveals that the filtering threshold falls within measurement noise and inner-loop updates overfit visible feedback without generalizing to held-out tasks, illustrating how Recurva turns RSI from an implicit aspiration into an explicit, diagnosable experiment. Recurva will be open-sourced to support systematic and transparent RSI research.

---


### 289. [Iditarod: What Makes a Good Distributed Trace Representation?](https://arxiv.org/abs/2612.29133)

**<font color=#1a73e8>作者：</font>** Hugo Miccinilli, Ben Cohen, Ameet Talwalkar 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Distributed traces (graph-based records of individual request executions) are critical for understanding and operating production software systems across industries, supporting security, performance optimization, and debugging. However, they have received comparatively little attention in machine learning, despite rapid progress in both AI-driven software engineering and graph representation learning. We address this gap with Iditarod, the first multitask benchmark for distributed trace representation learning on real-world data. Iditarod combines a new corpus of 3.18 million traces from Datadog's internal systems with a subset of the Uber trace corpus. Its four tasks evaluate two complementary aspects of representation quality: (a) preserving key properties of individual traces through two intrinsic tasks and (b) providing efficient and performant embeddings for downstream applications through the Trace Retrieval task and the multimodal Faulty Deployment detection task over traces and time series. Our evaluation of twenty different trace embedding methods on Iditarod includes models that process traces as either serialized text, call-path collections, or graphs. We find that to match or outperform language encoders on the intrinsic tasks and Trace Retrieval, graph neural networks often need to exploit the directed acyclic structure of traces. On Faulty Deployment, meanwhile, we find that no encoder produces trace embeddings that improve upon using time series alone, while a handcrafted feature extractor does, revealing a gap in current graph representation capabilities. Iditarod's data and evaluation code are available under the Apache 2.0 License.

---


### 290. [Zero-Budget Denoising for Optimizing Differentially Private Synthetic Data Generation](https://arxiv.org/abs/2612.29134)

**<font color=#1a73e8>作者：</font>** Weizhao Jin, Tancrede Lepoint  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Private Evolution (PE) is an API-only framework for differentially private (DP) synthetic text (Lin et al., 2024). Each PE iteration spends privacy budget on a noisy nearest-neighbor vote histogram used to select synthetic candidates. We show that this histogram is under-utilized and can be denoised without additional privacy loss under the PE framework: the denoiser is DP post-processing of the noisy histogram, the synthetic candidate graph, and the public vote sum constraints. Our estimator, GRE, solves one convex program that combines the sum-to-N simplex constraint with Laplacian smoothness on the candidate kNN graph. These are complementary: the simplex constraint preserves the known total but ignores geometry, while the graph penalty uses geometry but does not enforce the histogram constraints. Empirically, histogram error minimization, one-shot ranking accuracy maximization, and closed-loop PE generation quality are not strictly connected. We therefore set the smoothing strength by a degrees-of-freedom rule aimed at closed-loop generation quality. In end-to-end runs with top-$N$ selection, GRE improves MAUVE over AugPE on AG News at all four privacy budgets and lowers it on DBpedia; the benefit is dataset-dependent and we report both outcomes.

---


### 291. [MirageBench: When Does Lagged Causal Discovery Survive Latent Confounding?](https://arxiv.org/abs/2612.29138)

**<font color=#1a73e8>作者：</font>** Yutong Xia, See-Kiong Ng, Roger Zimmermann  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Latent confounding occurs when an unobserved common cause influences multiple observed variables, inducing dependence that can be mistaken for a direct causal relation. Yet the reliability of causal discovery under increasing confounding remains difficult to assess. In this work, we study this problem in observational multivariate time series generated by a stationary linear-Gaussian vector autoregression, where direct lagged relations provide an explicit structural target. We introduce MirageBench, which preserves lagged-edge ground truth across confounding strengths and also varies the number of observed variables, record length, and the number of latent drivers. To compare heterogeneous method outputs, we introduce POLE, an output-aware protocol that separately evaluates Pair ranking, Operating points, Lag localization, and Error control. Controlled experiments reveal three findings. First, under latent confounding, methods exhibit heterogeneous responses across evaluation layers, and near-perfect pair ranking can coexist with substantial false discoveries. Second, under strong confounding, several selectors show lower false-discovery proportions at wider observed cross-sections, sometimes at a cost in edge power, whereas longer records at a fixed cross-section do not yield comparable error reduction. Third, recovery depends on the selector, the number of latent drivers under the benchmark parameterization, and observational resources. Together, these results show that reliability under latent confounding depends on what is evaluated, which selector is used, and what observational resources are available. Our code and benchmark are available at this https URL.

---


### 292. [EMCoP: Efficient Multi-Task Cooperative Perception](https://arxiv.org/abs/2612.29142)

**<font color=#1a73e8>作者：</font>** Advait Gupta, Hasin Us Sami, Basak Guler 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cooperative perception helps connected agents understand their surroundings by exchanging information from different viewpoints. Existing cooperative perception methods often optimize sharing for individual perception tasks. However, agents need to run multiple tasks simultaneously to support safety-critical decisions such as path planning and obstacle avoidance. For instance, combining a surrounding object's position, its expected movement and road layout helps an agent plan a feasible path. A naive extension of state-of-the-art frameworks would be to exchange information for all tasks independently, imposing heavy strain on shared bandwidth. However, tasks can provide overlapping information: e.g., detection and segmentation can both indicate that a region is occupied. If either provides enough information to plan around it, sharing additional features from both may improve their separate predictions without improving the path. Motivated by this insight, we introduce EMCoP, an $\textbf{E}$fficient $\textbf{M}$ulti-task $\textbf{Co}$operative $\textbf{P}$erception framework that trains a single reinforcement-learning policy to consider all tasks together when deciding how much information each task should share in the current scene. By evaluating the decision space through its effect on the agent's planned path, the policy learns which combinations keep path errors and collisions low while minimizing communication. EMCoP further reduces communication by identifying recurring situations where recently received information remains sufficient. We evaluate EMCoP in cooperative driving on V2X-Sim. Extensive experiments demonstrate that EMCoP is able to reduce communication volume by up to 73% relative to full sharing, where every agent broadcasts all task information without selection.

---


### 293. [Matrica: Contribution Provenance in AI-Assisted Literature Reviews](https://arxiv.org/abs/2612.29143)

**<font color=#1a73e8>作者：</font>** Jingxian Su, Wenli Yang, Byeong Ho Kang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence increasingly supports literature searching, screening, evidence extraction, and synthesis. However, task level evaluations provide limited insight into how researchers exercise judgment across a review. When AI outputs move between search, chat, spreadsheet, and writing tools, the connections among source evidence, model suggestions, and researcher decisions can become difficult to reconstruct. This paper distinguishes evidence provenance, process provenance, and contribution provenance, defining the latter as records of how researchers evaluate, change, or use evidence and AI assistance in producing research outputs. Guided by Design Science Research Methodology, we derive seven design requirements and implement them in Matrica, an open source literature review workflow organised into seven revisable stages connected by shared project state and evidence matrices. Matrica distinguishes AI suggestions from human decisions, supports source inspection and cell verification, and records selected corrections, choices, and justifications in a decision journal. Project snapshots and version checkpoints support recovery, while a separate process review workspace allows recorded artifacts and decisions to be examined and commented on. The contribution is a conceptual distinction and implemented architecture for making consequential human judgment inspectable within AI assisted literature review workflows.

---


### 294. [Predictive Cues Versus Used Cues in Growth-Ring Age Estimation](https://arxiv.org/abs/2612.29147)

**<font color=#1a73e8>作者：</font>** Jiuyi Zheng, Zhiguang Liu, Yi Shang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep learning models achieve high accuracy in estimating fish and tree ages from growth-ring images, but conventional benchmarks cannot determine whether these models actually use growth rings or rely on alternative visual cues, such as object size and shape. Because these correlations may vary across populations and imaging conditions, high prediction accuracy does not necessarily indicate reliable growth-ring recognition or generalization. To address this limitation, we develop a systematic evaluation framework that distinguishes predictive information available in an image from visual cues actually used by a trained model. Our framework combines ring-free baselines, controlled image interventions validated with positive and negative controls, and robustness and statistical analyses of model comparisons. Experiments across five public growth-ring benchmarks and multiple neural architectures show that silhouette-only models recover 49-89% of the full-image models' improvement over a median baseline on four benchmarks. Controlled interventions reveal different cue dependencies across datasets and demonstrate that plain ring removal can elicit counter-like responses from a model trained without per-image ring counts. Furthermore, rescaling the object can reverse model rankings, while accounting for independent collection sources substantially reduces statistically significant performance differences on Baltic cod. Our findings demonstrate the limitations of accuracy-only evaluation and provide a reproducible protocol for more reliable assessment of growth-ring age-estimation models.

---


### 295. [Growing in the Right Coordinates: Schur-Gated Function-Preserving Network Expansion](https://arxiv.org/abs/2612.29153)

**<font color=#1a73e8>作者：</font>** Nazanin Ahmadi Daryakenari, George Em Karniadakis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Expanding a trained network without changing its current predictions is useful when additional capacity is needed but restarting training is undesirable. In this setting, however, adding new parameters is not enough: the added directions should complement the inherited model, and they should be parameterized in coordinates that the optimizer can use effectively. Existing growth and conditioning methods typically address these two issues separately. We introduce Sketch-Schur-OST, a function-preserving network expansion method that treats representation and optimization geometry jointly. The key idea is to use a single conditional Schur metric to determine which candidate directions add information beyond the inherited tangent space, how they should be transported relative to the existing parameters, and how the resulting coordinates should be conditioned through a full SPD architectural gate. We show that the construction preserves the inherited function at insertion, separates support creation from conditioning, and yields an exact factorization of the corresponding damped calibration metric. We further develop a shared-sketch formulation and a row-space dual that make the method practical without materializing the full joint Jacobian-candidate design, while making explicit the conditions under which the sketch guarantees apply. Across controlled growth experiments, the unified construction consistently improves finite-budget optimization relative to matched ungated and sequential alternatives, with gains that persist across coordinate budgets, longer training horizons, adaptive optimization, heterogeneous candidate banks, and larger inherited models. The results also clarify the limits of the approach: aggressive undersketching can fall outside the certified regime, and stronger architectures may remain preferable when retraining from scratch is allowed.

---


### 296. [ESPA: An Efficient and Secure Personal Assistant Powered by Trillion-Parameter Models on Consumer Devices](https://arxiv.org/abs/2612.29160)

**<font color=#1a73e8>作者：</font>** Zhixuan Liu, Ziyue Xu, Yixing Zhang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Personal AI assistants boost productivity, but cloud inference raises privacy concerns. Running frontier models locally on consumer laptops and phones remains challenging. Our key insight is that the effective inference capacity of local devices can be substantially enhanced by chunking input tokens and distributing model weights across the entire memory hierarchy, rather than relying solely on memory resources conventionally allocated for large-model inference. With systematic co-optimization of computation and memory access, inference throughput can be further improved by overlapping data movement with computation and proactively predicting cache reuse patterns. Building on this insight, we introduce ESPA, an efficient and secure on-device personal assistant that minimizes redundant data movement across the entire agent stack while enforcing user-authorized access to sensitive personal data through sandboxed execution. ESPA integrates three complementary innovations: LUMI, a hierarchical expert caching engine that enables bit-exact inference for models exceeding native device memory capacity; Log-Structured Context, which eliminates redundant context processing through incremental cache reuse; and FusedSearch, which consolidates multi-round information retrieval into a single bounded operation, reducing both context overhead and data movement. Notably, ESPA runs a 1.6T-parameter model on a laptop with a 24 GB GPU and a 748B-parameter model on a phone with 12 GB of memory, supporting models 2.1$\times$ and 16$\times$ larger than prior local systems, respectively. It achieves up to 15$\times$ faster decoding than oMLX, reduces follow-up time-to-first-token from 3 s to below 0.1 s, and reduces the volume of retrieved text returned to the model by 6.3$\times$. These results show that large-scale personal AI can run locally while users retain control of their data.

---


### 297. [WalawAya: A Resource-Constrained End-to-End ASR Framework for On-Device Detection of Quranic Recitation and Tajweed Errors](https://arxiv.org/abs/2612.29162)

**<font color=#1a73e8>作者：</font>** Eyad Nasr, Muhammad Zaid Dar, Furqan Sajjad 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Accurate recitation of the Quran in accordance with the rules of correct Quranic recitation (Tajweed) is a fundamental practice for Muslims worldwide. Yet, many learners lack access to qualified instructors, and existing digital tools often struggle to detect subtle pronunciation and Tajweed-related errors. We present WALAWAYA, a free offline mobile application for on-device recitation assessment that detects and reports recitation errors in near-real-time. WALAWAYA uses a novel end-to-end speaker-independent framework comprising two models: (1) a base model for accurate transcription, trained on 477.68 hours of recitations, and (2) a Tajweed model built on the base model to identify and annotate Tajweed rules, trained on 24.4 hours of annotated recitations covering the final Quranic volume. Both models are fine-tuned from a pretrained Whisper-tiny checkpoint using recordings from 25 professional reciters. The base model achieves a CER of 0.294%, a WER of 1.389%, and a Tajweed F1 score of 98.7% on validation data. To evaluate WALAWAYA in realistic settings, we conducted an IRB-approved user study with 21 participants from the general Muslim population. In real-world settings, the Tajweed model achieves a CER of 3.35% and a Tajweed F1 score of 86.37%, demonstrating robust performance under practical usage conditions. We deploy WALAWAYA on Android using Flutter supporting continuous recitation and near-real-time feedback. The models require 75 MiB of storage and 273MB of RAM during inference, with a 1.03-second average response time in the best-performing configuration. WALAWAYA eliminates server costs, preserves user privacy, and enables near-real-time recitation assessment through fully on-device processing.

---


### 298. [RoPlay: Scaling Imitation Learning Creates Human-Like Agents in Multiplayer 3D Environments](https://arxiv.org/abs/2612.29176)

**<font color=#1a73e8>作者：</font>** David Durst, Yuguang Yue, Alex Ustimenko 等 26 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The progress of artificial intelligence is commonly measured by the ability to match or surpass human performance. However, in multiplayer games, an agent must play competently and in a manner that resembles human play. Despite recent advances in generalist game-playing agents, their evaluation has focused almost exclusively on competency. In this paper, we investigate a question that remains open: how do competency and human likeness scale with training data? We present RoPlay, a behavior model that observes the state of the game engine rather than pixels. We train it on 1M hours of human gameplay across 16 Roblox games, about $13.3\times$ as much data as the largest previous scaling study in games. Increasing the amount of training data from 16k to 1M hours raises the mean competency score across nine games from -0.96 to +1.23. Human likeness, the rate at which annotators pick the agent rather than a human player as the human, rises from 15% with 16k hours of training data to 28% with 250k hours. Our model outperforms previous state-of-the-art agents by a substantial margin on both measures. To our knowledge, this is the first study to quantify how human likeness scales with training data. To accommodate latency and frame drops in real-time play, we propose a novel inference protocol that pipelines prediction with gameplay and schedules each subaction by its timestamp. At 100 ms end-to-end latency, our protocol preserves the baseline win rate within measurement noise. Without the protocol, the same model wins at most 12% of its 1v1 matches in Rivals against a copy of itself running the protocol without added stress.

---


### 299. [When Should Drones Detect Objects Onboard? The Impact of Link Degradation](https://arxiv.org/abs/2612.29190)

**<font color=#1a73e8>作者：</font>** Goran Muric, Matthew Michelson, Adrien Bibal 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unmanned aerial vehicles (UAVs) can detect objects onboard or send their images to a ground station that runs a larger model. Limited bandwidth can require heavy image compression, while interference or jamming in contested environments can interrupt delivery. We wanted to find the point at which a drone should rely on its onboard model instead of sending images to the ground. Using aerial imagery and simulated radio links, we estimated how large a transmitted image must be for ground detection to match onboard accuracy and how much packet loss can erase the ground model's advantage. Running both models on the same received images allowed us to distinguish the effects of transmission from the benefit of using a larger model. We found that even modest packet loss can erase the accuracy advantage of a larger ground-based model. These findings can help researchers and practitioners develop more autonomous UAVs that recognize when to rely on onboard detection, well before communication with the ground station breaks down.

---


### 300. [EpiSTAGE-Net: An Epidemic Spatial-Temporal Age-Aware Graph Network for Direct Multi-Horizon Forecasting](https://arxiv.org/abs/2612.29196)

**<font color=#1a73e8>作者：</font>** Samra Sana  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reliable short-term epidemic forecasting requires models that capture temporal disease dynamics while accounting for heterogeneity across population groups and geographical settings. We propose EpiSTAGE-Net, an Epidemic Spatial-Temporal Age-aware Graph Network for direct multi-horizon forecasting of age-specific COVID-19 notification rates across European countries. EpiSTAGE-Net represents six epidemiological age groups as graph nodes and employs graph-based message passing to learn dependencies among their epidemic trajectories. Temporal representations are learned from the preceding 12 weeks of surveillance data, while country and temporal embeddings provide contextual information for heterogeneous national epidemic patterns. The model jointly predicts notification rates for all six age groups over the subsequent four weeks using a direct multi-horizon strategy, avoiding recursive propagation of prediction errors. The framework was evaluated using a chronological split of weekly age-stratified surveillance data from 22 European countries, with the complete 2023 period held out for testing. EpiSTAGE-Net was compared with persistence, recurrent GRU and LSTM baselines. On the held-out test set, EpiSTAGE-Net achieved an MAE of 24.158, an RMSE of 49.366, and an R2 of 0.690, outperforming the evaluated baselines. Stratified analyses revealed substantial heterogeneity across countries and age groups, while forecast-horizon analysis showed that EpiSTAGE-Net retained predictive skill as the forecasting interval increased and provided a clearer advantage over persistence at longer horizons. These findings demonstrate the potential of combining temporal learning with age-structured graph representations for multi-country, age-specific epidemic forecasting.

---


> [!TIP]
> 当前位于：**251-300**（第 6/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-333](./part-07.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
