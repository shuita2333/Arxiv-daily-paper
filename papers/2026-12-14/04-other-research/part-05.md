# 📦 其他研究 | 2026年12月14日

> 本类共 **262** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-262](./part-06.md)

---

### 201. [Investigating the Usage of Auxiliary Information for Video Frame Reconstruction with Diffusion Models](https://arxiv.org/abs/2612.16924)

**<font color=#1a73e8>作者：</font>** Stelio Bompai, Stavros Bouras, Konstantinos Tserpes  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monitoring video may lose consecutive frames, while the positions of the observed objects remain available from sources independent of the camera, such as GPS tags or the Automatic Identification System (AIS). This work investigates whether such auxiliary positions can guide the reconstruction of missing frames from the last observed frame alone. Per-frame object positions, represented here by the centres of dataset box annotations, condition the pretrained trajectory-controlled image-to-video model Wan-Move without training. On aerial footage of giraffes (MMLA) and shore-camera footage of vessels (SMD), with settings selected on MMLA and transferred unchanged, the 80 reconstructed frames place moving objects $5.6 \pm 1.0$ px and $9.0 \pm 1.8$ px from their true positions, compared with 14.2 px and 10.3 px for FILM interpolation, which also observes the frame after the gap. FILM remains superior in appearance, and in exploratory chained generation beyond 80 frames the advantage in placement is lost.

---


### 202. [Training Mask Design Influences Generalization More Than Training Accuracy in Neuron Segmentation](https://arxiv.org/abs/2612.16931)

**<font color=#1a73e8>作者：</font>** Gerard Villarroya-Piqué, Víctor M. González, Esther Serrano-Pertierra 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Expert annotations are commonly treated as the optimal ground truth for training deep learning (DL) models. How they influence model robustness and cross-domain generalization is not well understood. In this work, we investigate how the geometric characteristics of segmentation labels affect the ability of DL models to generalize. Several YOLOv11-based instance segmentation models were trained and evaluated under progressively more challenging conditions, including cross-validation on differently annotated datasets, time-lapse microscopy images, and synthetic neuron-like images.
Results show that models trained on algorithmically-generated labels achieve superior cross-domain robustness across all evaluation conditions, including validation across different neuronal cultures, time-lapse microscopy, and synthetic neuron-like images, despite lower in-distribution performance. Automatic label generation further provides a scalable alternative to manual annotation, with data-augmented models showing consistent generalization improvements as training set size increases. A controlled ablation of annotation geometry reveals that neither perfectly regular nor excessively noisy contours are sufficient for robust generalization, suggesting that the advantage of algorithmically-generated labels arises from a balance between geometric consistency and natural morphological variability.

---


### 203. [Budgeted Memory Updates and Selective High-Resolution Refinement for Few-Shot Industrial Anomaly Detection](https://arxiv.org/abs/2612.16943)

**<font color=#1a73e8>作者：</font>** Zicong Chen, Siyuan Yu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-shot industrial inspection must rank an image for rejection and localize defects using only a few normal references. We compare nearest-template difference, official AnomalyDINO, and a resolution-routed variant on six VisA categories. All three methods share the same support filenames at 1, 2, 4, and 8 shots for three seeds. Our variant scores every image at 448 pixels, screens low-score candidates at 224 before updating the 448 memory bank, and replaces maps at 896 only for images flagged by the final 448 score. In the one-shot setting, mean image AUROC is 62.66 for template difference, 94.66 for official AnomalyDINO, and 95.35 for the variant. The variant raises pixel AUROC from 97.67 to 98.46. We compare the 448 scores before and after candidate admission and rescoring. At the fixed one-shot threshold, updates lower the false-positive rate from 48.07% to 26.46% and reduce recall from 94.22% to 90.17%. Five observed errors show which defects the 448 alarm misses and where normal items still trigger 896 maps. Code and experiment details are in our this https URL.

---


### 204. [MoG: Exploring Efficient 3D Gaussian Splatting with Mixture of Gaussians via Dynamic Routing](https://arxiv.org/abs/2612.16948)

**<font color=#1a73e8>作者：</font>** Bainian Liu, Haomin Li, Fangxin Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) enables real-time novel view synthesis with high visual quality, but its large number of Gaussians leads to substantial GPU memory consumption and rendering cost. Existing pruning methods typically produce a static set of Gaussians, despite the fact that a Gaussian's contribution can vary significantly across views. In this paper, we propose MoG, a view-adaptive routing framework that dynamically selects Gaussians during rendering. MoG augments each Gaussian with a lightweight 16-byte routing attribute and uses a straight-through estimator to update routing parameters even for suppressed Gaussians, allowing their selection to be revised during training. Experiments show that MoG reduces the average active Gaussians per view by 63% while preserving or even slightly improving rendering quality. Coupled with a memory-efficient runtime design, MoG reduces peak GPU memory usage by 60% compared to vanilla 3DGS, enabling high-quality real-time rendering on resource-constrained hardware.

---


### 205. [HIAC: Historical Innovation-Aware Correction for Grid-to-Station Weather Forecasting](https://arxiv.org/abs/2612.16952)

**<font color=#1a73e8>作者：</font>** Wuyang Zhang, Jiahui Hang, Shuaiqi Niu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate station-level weather forecasting supports renewable energy power forecasting and weather-related disaster warnings. Weather foundation models provide regional gridded forecasts, but station adaptation faces two mismatches: fixed station neighborhoods inadequately capture weather-dependent nonlocal relationships, creating dynamic spatial-relation mismatch, while finite grid resolution limits local detail, creating station-grid scale mismatch. We propose HIAC, an explicit background-correction framework integrating regional encoding with historical innovation-driven residual correction. A low-rank Fourier neural operator captures nonlocal relationships, while directional neighborhood differencing and unconstrained convolutions encode local variations. Weather context and the relative strengths and differences of these features guide their adaptive fusion into station background estimates. Historical observations reveal local variations that regional forecasts may miss; observation-estimate differences define innovations. Future background states guide their selective retrieval and aggregation into lead-time-dependent residual corrections. Across four regions, HIAC reduces wind-component MAE and RMSE by averages of 8.14% and 8.64% relative to a state-of-the-art station forecasting model. Against the same reference, three-region mean wind-speed MAE decreases by over 20% at both extreme-wind thresholds. In Jiangxi, China, HIAC meteorological inputs improve wind and solar power forecasting $R^2$ by up to 15.13% and 2.66%, respectively, compared with Pangu forecasts.

---


### 206. [PhysDuo: Learning Self and Pairwise Contact Dynamics for Compositional Multi-Object Simulation](https://arxiv.org/abs/2612.16958)

**<font color=#1a73e8>作者：</font>** Zhuoman Liu, Shufan Sun, Chen Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Neural rigid-body simulation offers the flexibility and efficiency of learned dynamics, but often falls short of classical physics simulation in compositionality and fine-grained collision modeling. To bridge this gap, we introduce PhysDuo, a compositional neural point-cloud simulator that combines the strengths of both paradigms by learning reusable self-dynamics and pairwise contact dynamics from single-object and two-object trajectories, respectively. The timestep-conditioned self-dynamics model autoregressively predicts each object's motion under gravity and floor contact. With this model frozen, the pairwise contact model learns coupled motion responses, constrained by linear momentum and controlled by learned contact gating. During pairwise training and rollout, collision detection identifies contact along the self-predicted motion, and learned pairwise responses revise the predicted positions and angular velocities for autoregressive propagation. During multi-object inference, these responses sequentially update the states of interacting objects, allowing subsequent pair evaluations to account for earlier responses. PhysDuo enables generalization to unseen numbers of objects, while timestep conditioning supports simulation across different time-step sizes. Experiments on MOVi benchmarks demonstrate improved multi-object simulation accuracy and physical plausibility compared with existing neural simulators. We further demonstrate zero-shot generalization to complex scenes containing up to 1,219 objects without additional training.

---


### 207. [Think Like Doctor Strange: Marginalizing over Imagined Futures in Latent World-Action Models](https://arxiv.org/abs/2612.16972)

**<font color=#1a73e8>作者：</font>** Jiayi Zhou, Zuntao Liu, Xiuying Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World-action models (WAMs), which predict futures to guide robot control, mostly rely on extensive action supervision and condition action prediction on a single sampled future that is vulnerable to errors. We introduce MIRAI, a latent WAM that marginalizes over multiple latent futures for action prediction and is pretrained in a self-supervised way on about 1,400 hours of video without using action labels. Specifically, MIRAI consists of a latent action model and a video world model, which are jointly trained for future reconstruction in the latent VAE space. Moreover, we propose a test-time future marginalization scheme based on the Minimum Bayes Risk decoding for estimating the marginal latent action distribution. MIRAI achieves an average success rate of 98.8% on LIBERO, outperforming leading baselines such as $\pi_{0.5}$ and LingBot-VA, and attains success rates of 79.3% on LIBERO-Plus and 85.0% in real-world manipulation. On CALVIN ABC-D, future marginalization increases the average number of completed consecutive tasks from 3.73 to 4.34.

---


### 208. [Reinforcement Learning for Memory-Aware Equivalence Checking of Quantum Circuits](https://arxiv.org/abs/2612.16973)

**<font color=#1a73e8>作者：</font>** Suhaib Al-Rousan, Christian Schilling, Max Tschaikowski 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Equivalence checking is a critical component of quantum computing toolchains, ensuring that compilation and optimization transformations preserve the functionality of quantum circuits. Although such transformations may substantially modify the circuit structure, the implemented unitary operation must remain unchanged. A state-of-the-art approach to equivalence checking propagates gates from two circuits toward a central identity representation using decision diagrams. While benefiting from potentially compact intermediate representations, the performance is highly dependent on the selection of the gates during the propagation. That approach selects the gates based on simple greedy heuristics, which may be suboptimal and eventually lead to representation blow-up. Moreover, to avoid combinatorial explosion, the choice is limited to the selection between only two gates at a time.
In this work, we propose a general gate-selection framework that replaces the greedy heuristics with a reinforcement-learned policy and allows to select from more than two gates. The agent learns a policy that minimizes the growth of intermediate representations, thereby mitigating the representation blow-up that commonly limits scalability. Furthermore, we introduce a preprocessing technique that eliminates locally equivalent circuit regions in simple cases prior to invoking our more expensive global approach. Experimental results on a diverse set of quantum circuit benchmarks demonstrate that the proposed method allows to overcome memory bottlenecks.

---


### 209. [UMT-DD: Reliability-Guided Heterogeneous Teacher Distillation for Nighttime Monocular Depth Estimation](https://arxiv.org/abs/2612.16974)

**<font color=#1a73e8>作者：</font>** Mohan Zhang, Xuetai Wang, Jiayan Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Purpose: Nighttime monocular depth estimation is affected by weak texture, glare, reflections, and errors in teacher-generated supervision. Methods: We present UMT-DD, a framework that combines heterogeneous teacher distillation, early-feature illumination adaptation, and training-time reference-frame constraints. Teacher confidence proxies, prediction validity, and disagreement select among fused inverse depth, local ordinal supervision, anchor- teacher supervision, and reduced supervision. A Relative Illumination Geometry Adapter (RIGA) incorporates illumination differencing and neighborhood affin- ity into the early stages of a compact student. Reference-frame geometry and a daytime depth-distribution prior provide additional training constraints, while the deployed predictor retains a single-frame architecture. Results: On nuScenes-Night, UMT-DD achieves an AbsRel of 0.1884, com- pared with 0.1921 for md4all, with 14.431M active parameters. The quantitative comparison also includes 2026 baselines evaluated under the same settings. Single-frame FP32 inference takes 9.56 ms on a Tesla V100, compared with 5.45 ms for md4all. On Oxford RobotCar nighttime scenes, the model obtains 0.0854 AbsRel, 2.4128 RMSE, and 0.9027 {\delta}1. A controlled embedded experiment with road-reference scale alignment yields a mean absolute trigger-distance error of 0.032 m over 40 trials at a 0.5-m threshold. Conclusion: These results characterize the accuracy and runtime of the complete framework and its use in a calibrated local distance-triggering task.

---


### 210. [PersistentMem: Continual 3D Memory for Long-Horizon Video World Models](https://arxiv.org/abs/2612.16990)

**<font color=#1a73e8>作者：</font>** Jiaxing Yu, Dongyang Ren, Yishuo Xu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models predict future states through video generation conditioned on scene history and interactive this http URL spatial consistency remains challenging over long-horizons, particularly when revisiting previously established scenes. Recent advances in memory mechanisms have improved generation consistency, yet their effectiveness degrades as generation extends. We present PersistentMem, a continual 3D memory mechanism for long-horizon video world models. Our method maintains a persistent RGB-D memory through geometric alignment and constructs 3D geometry for subsequent video generation. We further introduce a training strategy to effectively integrate this memory into long-term video generation. Extensive experiments demonstrate that PersistentMem maintains more stable spatial consistency than existing methods over extended rollouts.

---


### 211. [Goal-Conditioned Successor-Measure Estimation via Absorbing-Atom Factorization](https://arxiv.org/abs/2612.16991)

**<font color=#1a73e8>作者：</font>** JeHwan Ryu, Minsu Lee, Byoung-Tak Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Goal-conditioned successor measures represent discounted future visitation for long-horizon goal-reaching. Under goal absorption, they decompose into an atomic component at the goal and a pre-absorption component. A single generative estimator, however, does not fully reflect this structure, since one model must jointly represent the goal-atom mass and the pre-absorption distribution. We propose Absorbing-Atom Factorization (AAF), which separately estimates the scalar goal-atom mass and learns the normalized pre-absorption measure with a survival-corrected target. This correction can attenuate long-range bootstrap error propagation when the goal carries appreciable discounted mass while exactly preserving the requested successor measure. Controlled diagnostics identify inaccurate implicit goal-atom mass estimation as a major source of high-discount error and show that AAF also improves the pre-absorption component. Evaluations under learned policies show lower goal-atom and pre-absorption errors across multiple tasks. Downstream evaluations show improved goal selection and lower error in subgoal composition over longer goal distances.

---


### 212. [I've Seen Noise You People Wouldn't Believe: A Training-Free Quadtree-based Approach for Detecting AI-Generated Images](https://arxiv.org/abs/2612.16992)

**<font color=#1a73e8>作者：</font>** Erik Nielsen, Carlotta Giacchetta, Marcus Vukojevic 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Advances in generative models have made synthetic images increasingly difficult to recognise by their appearance alone. Detecting generated images reliably entails keeping pace with evolving generators, which can require frequent detector updates. In this regard, training-free methods offer a promising alternative, but often depend on large pretrained networks. We argue that detection can instead rely directly on the image's noise residual, without requiring a neural encoder. To this end, we propose ESPER (Exact Scale and Phase Evidence from Residuals), a hypothesis test that checks whether an image's noise residual is consistent with that of camera photographs. The test statistic combines two sources of evidence to make a decision. The former, Scale Evidence, is how the variance of the noise residual is distributed across the levels of a quadtree. The latter, Phase Evidence, measures periodic patterns in the residual. We also show that the same quadtree used for the statistic defines a Gaussian model that supports exact queries. These queries let us inspect noise structure across scales and regions and compare it with a reference built from camera photographs. Among training-free detectors, ESPER has the best detection performance over thirteen benchmarks. It is also the fastest method at inference, $8\times$ faster than the next fastest training-free detector.

---


### 213. [Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999)

**<font color=#1a73e8>作者：</font>** Ahmed Bourouis, Savas Ozkan, Alaa Eddine Mazouz 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video diffusion transformers (DiTs), trained on large-scale video data, have been shown to encode rich 3D spatial priors. We show that this latent understanding can be made explicit for novel view synthesis through two lightweight interventions: (1) parallel camera attention adapters that inject relative camera geometry directly into attention through camera-aware positional encoding. (2) a sparse correspondence loss that uses sparse SIFT correspondences verified by known-camera epipolar geometry to directly supervise adapter query-key projections with an InfoNCE objective. Adding only 2.7% trainable parameters to a frozen 1.3B-parameter video DiT, our method generates a variable number of geometrically consistent novel views (up to 20) at arbitrary camera angles from one or more input images in a single end-to-end pass. On the SeVA benchmark, we outperform all prior methods on two of three evaluation splits, achieving up to 28.1 dB PSNR, while being significantly more parameter-efficient than dedicated NVS models. We further show that generated views are geometrically coherent enough for downstream 3D Gaussian Splatting reconstruction, producing 3D scene representations from a single photograph.

---


### 214. [Planning with Horn Inclusions under Coherence Update Semantics in DL-Lite (Extended Version)](https://arxiv.org/abs/2612.17000)

**<font color=#1a73e8>作者：</font>** Stefan Borgwardt, Duy Nhu, Gabriele Röger  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Combining automated planning with Description Logic (DL) ontologies facilitates the modelling of real-world domains, but raises the problem of updating an ontology during action application. Coherent explicit-input knowledge and action bases (ceKABs) address this by pairing epistemic action conditions with the coherence update semantics (CUS), ensuring that implicit consequences of an update are handled automatically. However, this approach is restricted to DL-Lite ontologies and cannot accommodate conjunctions on the left-hand side of axioms. In this paper, we introduce the prioritized coherence update semantics (PCUS) for Horn DL-Lite ontologies. To resolve the ambiguity that arises from deleting facts entailed via conjunctions, we introduce a priority ranking over conjuncts, guiding the deletion process toward the preferred choice while preserving the properties of uniqueness, minimal change, and syntax independence. Building on this, we define prioritized ceKABs (pceKABs) and provide a polynomial-time compilation of pceKAB planning tasks into PDDL. We evaluate the practical feasibility of this compilation on existing planning systems, and compare our formalism to the existing eKAB and ceKAB semantics.

---


### 215. [How Far May the Assistant Go? Reading Delegation Limits and Testing Conditional Instructions with Their Authors](https://arxiv.org/abs/2612.17008)

**<font color=#1a73e8>作者：</font>** Madhav Sunil  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> A request to a phone assistant often states how far the assistant may go: only look, prepare and stop, act only if a condition holds, or do it all. Seventeen people wrote 255 such requests and labelled the limit they meant. Frozen code rules matched 181 labels and a prompted 1.7B on-device model 54, but the rules matched only 17 of the 55 requests that reserved a final step or imposed a condition, and 37 of their 99 readings of "do it all" went beyond what the writer allowed. We treat clarifying a conditional request as identifying one reading in a finite family by whether it acts on concrete scenarios, and require every nonconstant reading to be shown both acting and not acting. For independent conditions, each with an unrestricted reading and a non-empty strictest one, the readings multiply while the minimum fixed suite grows by a sum: it is one more than the sum of the per-condition separation costs, and the extra case is one on which the strictest reading acts. On 20 parsed conditions, enlarging the families from 67 to 81 readings left the fixed suites at 63 cases. In a held-out run fixed in advance, an earlier compiler covered two of four clean conditions and both writers confirmed its scenarios; no one has yet answered the stronger suites. Yes answers to price scenarios cannot establish that a limit should be removed when any finite cap is possible, so we propose that a reading wider than the strictest take effect only after explicit confirmation. In tablet trials with stand-in apps, re-evaluating the limit inside the app's write let no over-limit write through (0 of 15) and refused no permitted one (0 of 16), while the version counters covering the decision refused every permitted write, 22 after a smaller cut and 21 after an unrelated edit. Completion of people's own tasks remains to be tested.

---


### 216. [CoAct: Contact-Grounded Human-Scene Interaction Synthesis with Agent Guidance](https://arxiv.org/abs/2612.17010)

**<font color=#1a73e8>作者：</font>** Xinyi Zhang, Lei Li, Angela Dai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human-scene interaction synthesis involves both higher-level semantic action planning while also coordinating finer-grained body motion within the 3D scene. We present CoAct, an agent-guided approach that couples high-level interaction planning with geometric motion refinement through explicit, revisable 3D contact plans. An agent uses action semantics and scene context to propose initial 3D contact plans, which translate interaction strategy into spatio-temporal constraints between relevant body parts and target scene locations. To realize these plans with more realistic motion, we use a video model prior to provide natural motion from which we can revise the contact plan. The revised contact plan then guides the optimization of the human motion, improving geometric consistency with the 3D scene while preserving the generated movements. Experiments across diverse real-world 3D scenes demonstrate that our approach significantly outperforms existing baselines in semantic alignment and motion naturalness, supporting complex, multi-stage interactions beyond predefined action categories. In our user study, CoAct receives over 94% of pairwise preferences across text following, physical plausibility, and overall motion quality.

---


### 217. [SAFE-TTA: Selective Agreement-Aware Fusion for Enhanced Test-Time Augmentation](https://arxiv.org/abs/2612.17013)

**<font color=#1a73e8>作者：</font>** Parsa Razmara, Seyedarmin Azizi, Erfan Baghaei Potraghloo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Test-time augmentation (TTA) runs a classifier on several views of a test image, such as flips and crops, and averages the predictions. This average assumes that every view still shows the labeled object, but some views do not. A view can be damaged by blur, noise or compression, and the damage shows in the view itself. A view can also show the wrong object: a crop that misses the object can look undistorted, and only the other views can reveal the mistake. We present SAFE-TTA, which lets the views of an image check one another inside a frozen backbone. Small mixers after the backbone stages, trained once on labeled images, first find a robust consensus of the views, built to give a minority of harmful views little weight. A per-view correction then reduces the effect of damage, and a consensus message tells each view how far it is from the others, so a wrong-object view stands out. A learned readout weights the views. SAFE-TTA beats standard TTA with damaged views, with a minority of wrong-object views (ResNet-50, three of eight: 82.7% to 93.4%) and on ImageNet-scale shifts. On most test sets it also beats standard TTA with a classifier head fine-tuned on the same labeled images. SAFE-TTA is meant for views without a trusted clean image, such as video frames: on real video it beats standard TTA and every training-free rule on every backbone (ResNet-50: 64.1% to 71.0%).

---


### 218. [RSIGames-PlayBench: Versioned Real-Time Game Evaluation Data, Score Recalculation, and Evidence Boundaries](https://arxiv.org/abs/2612.17023)

**<font color=#1a73e8>作者：</font>** Lin Wang, YiJun Jiang, JunYe Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Benchmarks for game-playing agents increasingly ask whether a model can learn from its own play. Answering it requires data in which every number can be traced to an episode, a version, and a role. We present RSIGames-PlayBench, an open data release for real-time game agents, and use one fully public batch to examine how far such data support claims about self-learning. In its Learner-as-Coach protocol on three Super Mario Bros. stages, nine learner models play a baseline, coach a shared executor by revising rules, and freeze those rules for a retest by the executor at the same starts. We recompute all 324 episode scores exactly, verify a 120-episode historical batch and a 531-attempt short-task archive, and match three SHA-256 commitments. Frozen retests beat the baseline at 63 of 81 matched starts, and the mean harmonic score rises from 9.88 to 13.81 (+39.8%). With learners as the unit, however, the 95% interval is [0.68, 7.12] and the sign-flip test gives p=0.0625. An exact decomposition splits the gain into a rule effect and an executor swap. A post-hoc executor-only control attributes +3.08 of the +3.94 to the executor and +0.86 to the rules (95% CI [-2.11, 4.29]). Three rule packs credibly beat no rules, and one credibly hurts. Frozen scores are unrelated to each learner's own play (r=-0.01), so we recommend ranking by frozen H instead of by the gain. On the short tasks, a reflective harness and independent retries tie at an equal three-attempt budget (77 of 100 passes each). We release a data card, a model-free verification path, and a checklist of the controls needed for a causal claim about self-learning.

---


### 219. [CAST: Composable Attack Scenarios with Traceable Labels](https://arxiv.org/abs/2612.17030)

**<font color=#1a73e8>作者：</font>** Abdullah Aldaihan, Shubh Sinhal, Fahad Alotaibi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Intrusion detection research depends on datasets whose environments, activities, telemetry, and labels are costly to revise once released: flawed designs cannot be regenerated under corrected conditions, alternative benign and attacker behaviours cannot be explored, and ground truth derived from incomplete attack reports diverges across studies. We advocate providing dataset users with experiment control: the ability to revise how a dataset is generated and examine how its ground truth is derived. In particular, we present CAST, a dataset generation framework that provides experiment control. CAST assembles machines, networks, and monitors into scenarios which coordinate a broad range of realistic benign and malicious behaviors. Each behavior yields a time-bounded input/output record from which explicit labeling strategies derive labels that can be inspected, reproduced, and revised without re-running the experiment. We contribute two novel labeled datasets and the scenarios used to generate them, one for Linux and one for Windows. Both scenarios use the same benign workload design and implement four attacks including a noisy automated campaign, a stealthy intrusion, and a mimicry-based evasive attack. We use these datasets to benchmark four recent Provenance-based Intrusion Detection Systems (PIDSs) across the eight attacks. Results show that although the ROC-AUC of these systems is generally above 90%, they suffer from low PR-AUC 0%-50% and an average ADP of 25%. As a consequence, detecting some of these attacks would leave analysts with many false alarms to investigate. The use of CAST to build differentiated attacks against the same benign baseline made it possible to reveal these blind spots in model generalization.

---


### 220. [Quality-Aware Multiscale Solar Filament Instance Segmentation: Candidate Selection, Selective Refinement, and Panoptic-Quality Analysis](https://arxiv.org/abs/2612.17050)

**<font color=#1a73e8>作者：</font>** Prithivraj Selvakumar, Lighittha PR  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable solar filament delineation in 2048$\times$2048 Global Oscillation Network Group (GONG) H$\alpha$ observations requires both accurate boundaries and one-to-one filament identity. A quality-aware pipeline is examined that combines complementary whole-disk and native-window YOLO11m-seg detectors, non-overlapping candidate arbitration, an engineered 69-feature quality ensemble, and selective prompt-guided mask refinement. A preserved 1,093-instance competition submission received an author-confirmed rounded public Panoptic Quality (PQ) of 0.39. Separately, fixed-checkpoint comparisons on 51 historically reused labeled observations spanning 46 acquisition days yield local PQ 0.45888 (SQ 0.67991, RQ 0.67492). Removing learned selection decreases local PQ by 0.00990, and removing mask refinement decreases it by 0.01199; these changes are system-policy contrasts, not independent-test generalization estimates. A formal identity for PQ gives an exact marginal criterion for accepting an additional instance, explaining the cost of spurious and duplicate predictions without assuming calibrated detector scores. Three-seed quality-estimator refits identify cross-detector support and H$\alpha$ appearance as useful representations, whereas tiny filaments remain difficult (recall 0.568 below 1,000 pixels). A transparent accounting of unsuccessful candidate-recovery alternatives and evaluation limits delineates the strengths and boundaries of the method.

---


### 221. [Motion-Dependent Uncertainty for Asynchronous Stereo Human Pose Reconstruction: A Controlled Reliability Study](https://arxiv.org/abs/2612.17057)

**<font color=#1a73e8>作者：</font>** Jigyashman Hazarika, Prince Kumar, Karthik Vasu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Conventional multi-view triangulation assumes simultaneous cross-camera detections. In consumer asynchronous stereo systems operating under unequal frame rates, residual clock offsets, fast athletic motion, and multi-person crossings, this assumption fails and leaves velocity-dependent timing errors. We present AST-Cov, an analytical, training-free reliability framework propagating first-order image-plane velocity uncertainty alongside spatial detector and calibration covariances through Huber-whitened triangulation, observability-aware abstention, and association-gated interpolation (maximum 85 ms gap). Under a matched-coordinate isolation protocol sharing identical 3D coordinates with spatial isotropic baselines across 152 synthetic trajectories spanning 19 regimes and eight seed clusters, AST-Cov reduces Area Under the Risk-Coverage Curve by 16.84% (-6.394 mm, 95% confidence interval [-10.050, -2.963] mm) on primary asynchronous regimes, 13.82% overall, and 7.22% on unseen chirps. All eight clusters favor AST-Cov (unadjusted $p = 0.00391$), whereas 18-test Holm-Bonferroni correction gives $p_{\mathrm{Holm}} = 0.07031$, so multiplicity-corrected significance at $\alpha = 0.05$ is not claimed. Rank-one directionality adds 3.90% on primary curved trajectories but narrows to 0.73% ($p = 0.17188$) on unseen chirps, covariance-weighted optimization yields no accuracy gain (0.45%), and nominal 95% ellipsoids remain uncalibrated (53.06%--100.00% coverage). On four collegiate tennis stereo intervals without 3D ground truth, association gating eliminates bridged identity switches and curbs multi-person bone-length variation from 37.03% (107.64% un-gated) to 7.81% at 46.85% coverage, with 1.27--1.86 ms/frame CPU overhead.

---


### 222. [CurlScore: Non-Conservative Geometry for OOD Detection in Diffusion Models](https://arxiv.org/abs/2612.17065)

**<font color=#1a73e8>作者：</font>** Chi Zhang, Wei Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Out-of-distribution (OOD) detection with the pre-trained diffusion model is attractive since it requires neither data labels nor OOD data. However, how to extract a reliable OOD signal from such models remains an open question. Existing methods construct OOD scores from likelihoods, reconstruction errors, or the spectrum of the score Jacobian, reading the learned log-density through its value, gradient, or curvature. However, all of them treat the score as a gradient field, an unenforced property that the diffusion model inherits only where the ID data provides sufficient coverage. Motivated by this intuition, we propose \texttt{CurlScore}, a training-free OOD score given by the largest singular value of the skew-symmetric part of the score Jacobian and estimated with a matrix-free power iteration. Extensive experiments demonstrate that our method achieves \emph{state-of-the-art} performance on various OOD benchmarks. Moreover, we provide comprehensive ablation studies and theoretical analyses to elucidate the underlying mechanism of our method.

---


### 223. [Accurate Battery Health Estimation with Uncertainty Awareness](https://arxiv.org/abs/2612.17076)

**<font color=#1a73e8>作者：</font>** Amira Bellali, Mamadou Keita, Abdessamad AitElCadi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Lithium-ion batteries are central to the electrification of transportation, making reliable State-of-Health (SOH) monitoring an economic and safety imperative for electric-vehicle Battery Management Systems (BMS). However, SOH estimation remains challenging due to limited validation on heterogeneous data, difficulty capturing both local patterns and long-term degradation dependencies, and the lack of reliable uncertainty estimates. We propose BEM-SOH, a bidirectional evidential Mamba network that combines multi-scale convolutions, a bidirectional Mamba encoder, attention pooling, and an evidential regression head to estimate SOH together with aleatoric and epistemic uncertainty. Post-hoc isotonic calibration improves the reliability of the resulting prediction intervals. On the MIT- Stanford dataset, BEM-SOH achieves 0.0917% MAE and an R-squared of 0.9986, while calibration reduces interval width by 77% at 0.9109 PICP. With 1.12M parameters and millisecond batched inference, BEM-SOH provides an accurate, efficient, and uncertainty-aware solution for cloud-side and BMS-gateway applications.

---


### 224. [INSIGHTS: a High-Density, Multi-Metropolitan-Scale Aerial LiDAR Dataset for Transportation Digital Twins](https://arxiv.org/abs/2612.17098)

**<font color=#1a73e8>作者：</font>** Jeffrey Liu, James Kuczynski, Richard Gervin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-density airborne LiDAR can support transportation digital twins by providing detailed three-dimensional measurements of road networks, pedestrian infrastructure, bridges, rail corridors, roadside assets, terrain, vegetation, and the surrounding built environment. We present $\textbf{INSIGHTS}$, the $\textbf{In}$frastructure $\textbf{S}$ystems $\textbf{I}$nsights through $\textbf{G}$eospatial-sensing for $\textbf{H}$olistic $\textbf{T}$ransportation $\textbf{S}$olutions dataset, a high-density airborne LiDAR resource developed by MIT Lincoln Laboratory and sponsored by the U.S. Department of Transportation Advanced Research Projects Agency - Infrastructure (ARPA-I). INSIGHTS covers approximately $1.6 \times 10^3~\text{km}^2$ across the Salt Lake City and Denver metropolitan regions and surrounding transportation corridors, with more than 140 billion points across 82,429 tiles. The release includes three complementary products: processed LiDAR point clouds with SpatioTemporal Asset Catalog (STAC) and GeoParquet indexes, GIS-derived surface labels for mapped transportation surfaces, and a 1.08$\text{km}^2$ manually annotated semantic segmentation subset with transportation-oriented surface and roadside infrastructure classes. These products support geospatial analysis, weakly supervised learning, semantic segmentation, and transportation digital twin workflows. The LiDAR corpus is research-grade: local geometry is millimetric, but documented georegistration, inter-sortie consistency and noise limitations require user-side assessment.

---


### 225. [Predictive Dual Ascent for Safe Reinforcement Learning](https://arxiv.org/abs/2612.17100)

**<font color=#1a73e8>作者：</font>** Ayoub Belouadah, Sylvain Kubler, Yves Le Traon  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Primal-dual methods are widely used for safe reinforcement learning (RL), but their reactive multiplier updates respond to constraint violations only after they occur, producing oscillatory dynamics and poor safety-reward trade-offs. In this paper, we revisit primal-dual safe RL through the lens of Variational Inequalities (VI) and trace this behavior to a structural degeneracy, where the symmetric part of the primal-dual operator's Jacobian has a vanishing multiplier block, so the dual direction receives no direct curvature. To address this, we propose Predictive Dual Ascent (PDA), a lower-triangular preconditioning that injects curvature into the multiplier direction while provably preserving the solution set of the constrained problem and, under local conditions, yielding a locally stable update. Its coefficient is set by the primal step size rather than tuned, and it admits a predictive interpretation in which the multiplier ascends on a first-order estimate of the post-update constraint value, anticipating the policy step's effect on future feasibility rather than reacting only to current violations. Experiments on 8 Safety Gymnasium benchmarks show that PDA achieves the highest feasible return on 6 tasks, reduces cumulative cost regret by 34.3% on average relative to the Lagrangian baselines, and lowers average next constraint value prediction error by 13.4%.

---


### 226. [Simulation-Free Schrödinger Bridges on Riemannian Manifolds](https://arxiv.org/abs/2612.17103)

**<font color=#1a73e8>作者：</font>** Jianzhe Li, Yuhao Sun, Zhenyi Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Schrödinger bridges provide a principled framework for stochastic transport between distributions. Extending simulation-free Schrödinger bridge learning to Riemannian manifolds is challenging because neither Brownian transition kernels nor conditional bridge distributions are generally available in closed form. We introduce SSR-FM, a simulation-free framework for approximating Schrödinger bridges on Riemannian manifolds through flow and score matching. Using a small-noise heat-kernel expansion, SSR-FM constructs a geometry-aware approximation to the endpoint transport cost and obtains the corresponding entropic coupling by Sinkhorn. We then construct Gaussian conditional probability paths around minimizing geodesics, yielding tractable flow and score targets without simulating diffusion paths during training. Under regularity assumptions, we show that the reconstructed SDE reproduces the marginal distributions of the constructed probability path. Across benchmarks with analytically specified and data-estimated geometries, SSR-FM preserves manifold structure while achieving competitive hidden-time distribution matching among the existing methods.

---


### 227. [Is it Explanation or Control? An Experimental Study of Counterfactual Explanations and User Control in News Recommender Systems](https://arxiv.org/abs/2612.17106)

**<font color=#1a73e8>作者：</font>** Fehmican Aydemir, Jasmin Kareem, Martijn C. Willemsen  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Personalized news recommender systems shape what information users encounter online, yet they often operate according to criteria that users cannot easily understand or control. Prior work has studied transparency and control mechanisms in recommender systems, but it remains unclear which of the two drives better user outcomes, and whether counterfactual explanations in particular support user agency. We investigate this through NewsFlow, a custom news recommender interface supporting counterfactual explanations and reading-history control. In a $2 \times 2$ between-subjects design, we vary explanation and control features to evaluate their individual and joint effects on user satisfaction and engagement. We report a pilot study (N=70) that informed our design, followed by a main study (N=258) on Prolific. Combining self-report measures with behavioral interaction data, we model the relationships between perceived transparency, agency, personalization, trust, and satisfaction. Across both studies, we find converging evidence for the role of counterfactual explanations and control in shaping trust and transparency. Explanations increased users' sense of agency, which in turn drove perceived transparency, and transparency positively predicted both trust and satisfaction. Control showed the opposite pattern, reducing rather than enhancing transparency. Combining explanations with control further reduced satisfaction in the main study, but not in the pilot, possibly due to recommendation quality. These results suggest that explanations, more than control, should be prioritized to build trust in news recommender systems, and motivate future work on the role of recommendation quality and longer-term user behavior in explanation and control mechanisms.

---


### 228. [Boosting Driving World Models with LiDAR Supervision](https://arxiv.org/abs/2612.17126)

**<font color=#1a73e8>作者：</font>** Stéphane Eilles-Chan Way, Nicolas Sereyjol-Garros, Renaud Marlet 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Driving world models have made significant progress in generating realistic future frames conditioned on ego vehicle actions. Effective approaches rely on image-derived geometric supervision, however, overlook accurate $360^\circ$ LiDAR measurements available in many autonomous driving settings. We introduce JoLI, to the best of our knowledge, the first open driving world model that jointly generates RGB videos and LiDAR range images. Our dual-stream architecture uses ray-based cross-modal attention to leverage LiDAR measurements for improved video generation, without requiring LiDAR observations at inference. We further propose trajectory-aligned AdaLN with raxel-based conditioning for spatially explicit motion guidance and a ray-local coordinate system for cross-modal geometric alignment. Extensive experiments show state-of-the-art video quality and trajectory adherence on nuScenes, achieving an FVD of 59 and reducing mean ADE by 43% compared with the strongest competing baseline. Our method also demonstrates strong zero-shot generalization across driving datasets, and competitive LiDAR generation. Code is available at this https URL.

---


### 229. [Unbiased Permanent Estimation via Wavefront Belief Propagation](https://arxiv.org/abs/2612.17129)

**<font color=#1a73e8>作者：</font>** Zehao Chen, Guojun Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Inference over one-to-one correspondences requires computing matrix permanents and joint matching probabilities. Sequential importance sampling (SIS) provides unbiased permanent estimates, but proposal errors compound across sequential decisions. Belief propagation (BP) captures multi-hop matching constraints, yet repeatedly solving BP after each deletion is computationally expensive. We introduce Wavefront SIS, which reuses cavity messages across decisions and locally repairs them around deleted vertices. To stabilize inference on heterogeneous graph structures, we develop a Bregman-centered fractional Bethe objective with edge-local reweighting and establish its convexity and fixed-point characterization. Defensive importance weighting preserves unbiasedness independently of BP convergence. Wavefront SIS reduces the projected cost of reaching 1% relative standard error by $3.9\times$ over AWF on 25 SuiteSparse active cores and $11\times$ on 32 mixed held-out matrices. On a real-world matching task at $n=28$, Wavefront SIS achieves a $16.8\times$ speedup over exact subset dynamic programming with a log-evidence MAE of 0.0104 nat, and scales to $n=40$, where exact subset dynamic programming becomes impractical.

---


### 230. [Generalizing Across Networks: Evaluating Model Transferability for Intrusion Detection](https://arxiv.org/abs/2612.17143)

**<font color=#1a73e8>作者：</font>** Miguel Silva, João Vitorino, Daniela Pinto 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As cyber threats continue to evolve, attackers improve their techniques to optimize the effectiveness of their malicious activities. In response, there has been a significant increase in the implementation of Machine Learning (ML) and Deep Learning (DL) in Network Intrusion Detection Systems (NIDS). Choosing high-quality, representative datasets is a critical step in improving detection accuracy; however, many datasets have been available for a long time, some for over two decades, raising questions about the ability of ML and DL models to generalize across different and possibly outdated network scenarios. This study evaluates the generalization capability of models such as LGBM, RF, XGB, and LSTM, particularly in identifying previously unseen attacks. A significant challenge addressed is the inconsistency introduced by different flow exporters, which compute features differently, affecting model reliability. To mitigate this, HERA is used to rebuild datasets directly from original PCAP files. Additionally, we investigated the impact of feature selection on generalization and examined how performance changes when combining different datasets. When evaluated on alternative datasets, however, their behavior diverges, and in some cases, similar traffic patterns allow for reasonable generalization, while in others, the uniqueness of the dataset leads to significant performance drops.

---


### 231. [Learning to Prune: Lifted DFAs for Automated Temporal Planning](https://arxiv.org/abs/2612.17144)

**<font color=#1a73e8>作者：</font>** Kush Grover, Alessandro La Farciola, Mattia Guiotto 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated planning is a foundational area of AI whose goal is domain-independent problem solving. This generality comes at a cost: scalability is a long-standing issue. A recent trend addresses it by using machine learning to automatically specialize planners for a given domain, typically by learning search guidance such as heuristics or ranking functions.
In this paper, we propose a framework that instead learns pruning rules, expressed as collections of Deterministic Finite Automata (DFA), from a dataset of plans and ``bad'' traces. We introduce two object-abstractions that let us learn and monitor a set of DFAs at the lifted level, generalizing to an arbitrary number of objects. Our approach is defined for temporal numeric planning and builds on standard automata-learning techniques. Experiments demonstrate its effectiveness across a variety of benchmarks.

---


### 232. [IsoCal-TTA: Label-Free Online Calibration for Test-Time Adaptation (Student Abstract)](https://arxiv.org/abs/2612.17154)

**<font color=#1a73e8>作者：</font>** Vineet Yadav, Nisarg Trivedi, Vishnu Prasad V 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Test-time adaptation (TTA) can recover accuracy under distribution shift, but entropy minimization can alter the confidence-correctness relationship, making fixed post-hoc calibration ineffective under confidence drift. We propose IsoCal-TTA, a strictly causal, label-free calibration method that uses an instance-level correctness proxy from prediction consistency under style- and content-perturbed feature variants to supervise an isotonic mapping refit after each batch using preceding unlabeled samples. On CIFAR-10-C (ResNet-18, 15 corruptions, 5 severities, 3 seeds), IsoCal-TTA reduces TENT's ECE from 7.26-14.12% to 2.72-4.73% (61.8-66.5% relative reduction) while changing accuracy by at most 0.05 percentage points. It also reduces ECE by 1.10-4.60 points over labeled temperature scaling and 4.17-10.19 points over EATA and SAR. The correctness proxy achieves mean AU-ROC 0.820 for distinguishing correct from incorrect predictions across 75 corruption-severity conditions. On a dynamic non-stationary stream without model resets, IsoCal-TTA reduces ECE by 64.8% (19.65% to 6.92%) relative to TENT. An ablation shows that isotonic calibration further reduces ECE by 1.90-2.51 points beyond the instance-level signal, demonstrating separate contributions from signal quality and population-level calibration.

---


### 233. [Dwell3R: Streaming 4D Human-Scene Reconstruction with Persistent Spatiotemporal Memory](https://arxiv.org/abs/2612.17158)

**<font color=#1a73e8>作者：</font>** Pradyumna YM, Yuxuan Xue, Xianghui Xie 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Humans constantly interact with the scene, and their bodies occlude the surfaces they touch. Reconstructing human-scene interaction from monocular video therefore requires scene geometry that is often invisible in the current frame, such as the chair under a seated human. Current video methods carry temporal context in latent states but do not reason explicitly about the geometry between body and scene, so their bodies float above or penetrate the surfaces. Frame-based methods resolve each body against explicit scene geometry, but ignore what earlier frames have shown about both the scene and the human, so they must guess occluded surfaces and produce temporally inconsistent motion. We present Dwell3R, a streaming method that reconstructs humans, scene, camera and contact from a monocular RGB stream with two complementary memories. A scene memory accumulates scene observations over the stream and returns, for any 3D query, the closest scene surface point and its normal, including on surfaces the human currently occludes. A human memory for each tracked human carries pose and contact evidence across frames. At every frame, Dwell3R queries the scene memory at body points to extract exactly what matters for interaction, namely contact and distance to the surface, and combines this with the human memory to correct the pose. We also introduce HSI-Hard, a benchmark of videos with exact geometry and contact annotations, controlled occlusion, truncation, and camera motion. Dwell3R achieves contact F1 scores of 0.417 on HSI-Hard and 0.605 on RICH, 1.8x and 1.9x those of the strongest video baseline, respectively, with better pose and smoother motion. A single RGB stream through Dwell3R gives better pseudo-labels for the EmbodMocap videos than the dataset's own two-camera RGB-D optimisation.

---


### 234. [DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162)

**<font color=#1a73e8>作者：</font>** Guian Fang, Dongyue Lu, Shengju Qian 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multiplayer world models must synthesize consistent views of a shared environment while preserving the consequences of each player's actions. Existing approaches either leave physical state implicit in visual features or separate its evolution from video generation through an external state model. We present DONK, a multiplayer world model that jointly generates multi-view video and explicit entity states. Shared-state diffusion represents each entity as a token in a shared state row and denoises these tokens together with the video in one network. This formulation couples physical dynamics with visual synthesis, grounds all views in a common world state, and enables state readout and editing throughout a rollout. Shared-state distillation combines flow-map learning with on-policy distribution matching to produce video and state in a single step, and aligns every view with the generated state. On four-player Rocket League, our method achieves state-of-the-art performance, and its one-step model runs in real time while surpassing every compared method in visual quality, control, and cross-view consistency and giving the best one-minute rollouts. Edits of the generated state carry over to all four views, and experiments on Counter-Strike 2 show that the same design transfers to a second multiplayer game.

---


### 235. [An Audit Framework for Forecast Influence, Latent Localization, and Channel Coupling in Multivariate Forecasting](https://arxiv.org/abs/2612.17169)

**<font color=#1a73e8>作者：</font>** Muyan Anna Li, Manikandan Ravikiran, Aditi Gautam  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Auditing a multivariate forecaster requires distinguishing target-specific forecast influence, latent localization, and latent coupling. We present a post-hoc framework that separates these questions. Forecast Jacobian and forecast Shapley rank auxiliary channels at each forecast horizon while keeping the target observed. Channel-level embedding-transition scores form a scale-conditioned cumulative-depth--channel tensor for latent localization. Vector-valued Harsanyi second differences quantify latent coupling. Each diagnostic has a matched test: forecast deletion and donor replacement, leave-one-channel-out latent intervention, or cross-channel-pathway bypass. Across four forecasting interfaces on matched datasets, forecast Shapley outperforms random rankings on every interface but does not consistently beat the strongest baseline. Forecast Jacobian achieves higher average deletion scores than Integrated Gradients on every interface at substantially lower computational cost. Both forecast rankings remain better than random under donor replacement, although their magnitudes change, demonstrating intervention dependence. For latent localization, Jacobian-flow scores agree with leave-one-channel-out effects (rho = 0.776; 1.85-fold top-decile enrichment), but a normalized residual of 1.859 shows that they do not accurately reconstruct the full latent transition. The coupling statistic drops approximately four orders of magnitude when an exposed cross-channel mixing pathway is bypassed. These results support distinct, empirically bounded diagnostics rather than a single universally valid importance score.

---


### 236. [MM-SkillBench & MM-SkillRouter: Benchmarking and Routing Multimodal Skills for Agents](https://arxiv.org/abs/2612.17174)

**<font color=#1a73e8>作者：</font>** Siqi Wan, Jingwen Chen, Yehao Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Agent performance increasingly depends on the ability to understand, select and reuse external skills. Recent skill routing methods begin to equip agents with suitable skills by encoding each skill into textual representations, and then retrieving the most relevant skill for a given user request. However, text-only skills may be insufficient enough to capture the full information required for agent execution. Particularly, for multimodal tasks, this text-only format weakens retrieval signals and limits the ability of multimodal agents to select skills grounded in visual context. Despite recent progress in skill routing, learning to retrieve multimodal skills for agents remains largely unexplored. To address this gap, we introduce MM-SkillBench, a large-scale multimodal skill benchmark. MM-SkillBench contains 34,421 training samples of multimodal skill and 500 evaluation queries across 13 diverse categories. To support multimodal skill retrieval, we first equip each skill with visual skill card, textual skill summary and schema, structuring its intent, inputs, outputs, constraints, execution flow, and visual semantics in a retrieval-friendly form. we then identify skill samples that require multimodal queries, such as requests involving screenshots, visual examples, or image-grounded observations, and synthesize corresponding queries with visual inputs for these samples. Building on this benchmark, we propose MM-SkillRouter, the first skill router for multimodal agents. MM-SkillRouter first retrieves candidate skills leveraging multimodal skill representations and then reranks them for fine-grained query-skill matching. Experiments show that multimodal skill formulation provide additional stronger skill representations and offer a practical path toward more accurate skill routing for multimodal agents. Project page: this https URL.

---


### 237. [Enhanced Scalable, Generalizable, and Transferrable Cross-Domain Invariant Network Analysis and Intrusion Detection System Using Deep Learning](https://arxiv.org/abs/2612.17175)

**<font color=#1a73e8>作者：</font>** Georg Thamer Francis, Selim Akyokus  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Network domain specific Intrusion Detection Systems(IDS) have diversified to target specific domains or specific attacks per domain, creating a large number of them. Different features, protocols and data scales are the major contributing factors towards this direction. In This study, we propose a cross domain Scalable, generalizable, and transferrable framework we call SGT-CD-IDS-FI_V2 for detecting attacks on three network domains (general, MQTT protocol, and Industrial IoT) for the purpose of centralizing these IDS systems and detecting invariant features across the network types using deep learning (DL). We carefully selected 3 datasets from different domains( CICIDS_2017, MQTT_IDS_2020, and Wustl_IIoT_2021) involving 15 individual scenarios containing 13 attacks within their binary classification data for generalizability, alongside 3 merged scenarios for scalability test and as 6 pairs for train-on- source test on target transferability test. A Neural network architecture with the Adam solver is used for the generalizability and scalability scenarios(15 + 3), followed by a Domain Adversarial NN(DANN) for Transfer Learning(TL) cross-domain transferability test (3 datasets, 6 source-target pairs) in which we conducted 3 experiments in with a total of 18 executions. The NN-Adam achieved high performance in 12 performance metrics across the generalizability and scalability tests, and DANN_3 meaningfully transferred in two source-target pairs.

---


### 238. [Cauchy-Riemann Regularization for Extrapolation and Structured Representations](https://arxiv.org/abs/2612.17177)

**<font color=#1a73e8>作者：</font>** Marina Barannikov  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Out-of-support extrapolation and controllable representation learning are usually treated as separate problems. Both require models to capture the constraints underlying the training distribution rather than only fit its observed support. Existing methods use smoothness, sparsity, orthogonality, or distribution-specific penalties, but their connection to the geometry of the distribution and the learned function class is often indirect. We ask whether classical complex analysis can provide design principles for distribution-agnostic geometric regularization. For maps $f:\mathbb{C}^k\to\mathbb{C}^m$, the Cauchy-Riemann (CR) equations are equivalent to the vanishing of the Wirtinger conjugate derivative, $\partial_{\bar{z}}f=0$. This constraint has two consequences. (1) In the holomorphic regime, analytic continuation restricts predictions outside the training support. (2) Locally, complex-linearity couples paired real-imaginary directions through orthogonality and matched scaling. We turn this condition into a differentiable regularizer for split-real neural networks. The same regularizer can therefore guide continuation and impose structure on learned representations. In particular, it promotes conformality by encouraging angle preservation and a common local scale within each coordinate pair, and it supports equivariance to transformations represented by complex multiplication. In sparse-landmark image registration, this geometric bias reduces held-out coordinate error and improves rendered-image PSNR for a conformal warp, while a non-conformal warp control reverses the bias benefit.

---


### 239. [Calibrated on Average, Biased for the Class: Peer-Informed Recalibration of Knowledge-Tracing Forecasts](https://arxiv.org/abs/2612.17188)

**<font color=#1a73e8>作者：</font>** Diaoxuan, Enqi Dai, Zeyu Lei  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Knowledge-tracing models are called calibrated when their forecasts match outcomes over all responses pooled. We show that this hides errors that classmates share. For six model families on two platforms, forecasts that are calibrated in the pool are too high for some classes and too low for others: for a class working on one assignment in ASSISTments 2012-13, the forecast and the observed percent correct differ by 8.0-12.5 points where chance explains 6.5-7.2. We introduce peer-informed recalibration (PIR), a layer with seven coefficients on top of a frozen model. It corrects each forecast with the running forecast errors of the student, of the classmates, and of all students who met the same content. With the method and 97 directional predictions fixed in advance, PIR lowered the Brier score of every model on 2,803 untouched students and removed 63-91% of the error covariance among classmates; all predictions held, and the gap per class and assignment fell to 6.7-7.5 points. Giving a class the evidence of another class of the same teacher erased the class gain, a flexible learner did not beat the seven coefficients, and models retrained with the peer statistics as inputs gained less than the layer. In a replication on Eedi, all 76 predictions fixed in advance held. Calibration should be reported for classes as well as for pooled responses, and it can be repaired after training at almost no cost.

---


### 240. [Interpretable Informal Settlement Detection via 2D/3D Building Morphology and Unsupervised Machine Learning](https://arxiv.org/abs/2612.17192)

**<font color=#1a73e8>作者：</font>** Srivatsa Kulkarni, Abhijit Sen, Kamlesh Kumar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose a generalizable, interpretable and unsupervised framework for informal settlement detection and boundary delineation using 2D and 3D building morphology that is transferable across developing cities worldwide. We introduce a Grid Score based on building count and median footprint area, extend it into an Entropic Grid Score (EGS) incorporating Shannon entropy, and further extend the framework into the third dimension through quantile-aligned fusion of building morphology and height-adjusted density. The framework is inherently interpretable, as each mathematical component corresponds to a measurable physical characteristic of settlement morphology, rather than relying on implicitly learned feature representations typical of deep learning models. Departing from conventional fixed-threshold detection, we introduce a percentile-driven ranking strategy that identifies informal settlements through relative morphological extremes, allowing score thresholds to adapt naturally to the urban fabric of each city. Selecting the top $20\%$ of ranked eligible grid cells and validating against the Mumbai Slum Rehabilitation Authority (SRA) reference boundaries, the baseline Grid Score achieves Intersection over Union (IoU) values of 0.496, 0.568, and 0.617 at 50 m, 100 m, and 200 m resolutions, respectively. The Entropic Grid Score yields corresponding IoUs of 0.527, 0.580, and 0.615, while 3D morphology fusion further elevates them to 0.555, 0.606, and 0.636, with recall reaching $72.9\%$. These IoU values exceed previously reported Sentinel-2 benchmarks for spectral thresholding (0.4389) and supervised learning (0.5445), although evaluation resolutions differ. Furthermore, combining DBSCAN with the Grid Score enables irregular settlement boundary delineation and identifies candidate settlements absent from historical SRA records.

---


### 241. [RealHDR: AIGC-Synthesized Realistic Degradations and Radical-Aware DiTs for Color Historical Document Restoration](https://arxiv.org/abs/2612.17201)

**<font color=#1a73e8>作者：</font>** Huiguo He, Ruixiang Ji, Jiantao Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Color historical document restoration aims to recover legible content while preserving the original appearance of aged manuscripts. Progress faces two obstacles. On the data side, paired clean and degraded images do not exist, and rule-based synthesis cannot reproduce the diverse color degradations of real documents. On the model side, existing methods fail to exploit the radical-level structure of complex Chinese characters, so their restorations often lack fidelity. To this end, we present RealHDR, a framework that uses AIGC models to synthesize realistic degradations for color historical document restoration. On the data side, AIGC-based Realistic Degradation Synthesis (AIGC-RDS) adds diverse degradations, removes unreliable edits by quality screening, and restores intact-region consistency by damage-preserving color correction, yielding RealDeg-11K with 11,046 training pairs and a 1,000-pair synthetic test set. For the model side, a Radical-Aware Diffusion Transformer (RA-DiT) jointly models degraded-document context, target content, and character structure as in-context visual conditions. Since radical features are character-level and position-agnostic, a Spatially Aligned Radical Encoder (SARE) anchors each IDS-supervised feature to its target-character center, grounding it in the restoration region. We further curate RealHDR-Bench, a real-world benchmark of 340 genuinely damaged crops whose target characters are verified through historical literature. AIGC-RDS reduces FID by 47.7% over rule-based synthesis, and experiments on synthetic and real-world data show that RealHDR sets a new state of the art. Code and dataset resources are available at this https URL.

---


### 242. [Iterative Value-Guided Tilting for Fine-Tuning Discrete Diffusion Models](https://arxiv.org/abs/2612.17203)

**<font color=#1a73e8>作者：</font>** Jawad Chemaou, Le-Tuyet-Nhi Pham, Giovanni Conforti 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Discrete diffusion models have demonstrated considerable success across generative tasks ranging from natural language to biological sequences. However, fine-tuning these models on fine-grained black-box rewards, such as binding affinity or molecular property scores, remains challenging. We propose a novel algorithm for discrete diffusion models that requires only black-box reward evaluations and iteratively alternates between learning a soft-value function from samples of the current model and updating the generative model using the resulting value estimates. This iterative procedure progressively steers the model toward higher-reward distributions without requiring reward gradients or a pre-collected reward-labeled dataset. We validate our method on DNA sequence design, protein inverse folding, and sentiment-controlled text generation, where it achieves competitive results using only black-box reward evaluations. Using a simple two-dimensional example, we further illustrate the benefit of successive rounds of value estimation and model optimization over a single optimization round.

---


### 243. [Algebraic Velocity Fields: Structured Neural Parameterizations for Flow Matching](https://arxiv.org/abs/2612.17207)

**<font color=#1a73e8>作者：</font>** Adhiraj Banerjee  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce \emph{Algebraic Velocity Fields} (AVF), structured neural predictors that replace direct velocity prediction with explicit additive and multiplicative interactions in flow matching. We develop learned and gated affine residuals (LearnedAffine, GatedAffine), observation- and state-mediated affine predictors (ObsAffine, StateAffine, DualAffine), and an endpoint-safe path-derived predictor (PathAffine). AVF retains the probability path and aggregate regression objective while exposing velocity allocation and numerical integration. We derive sharp conditional-risk and transport bounds, learning-geometry identities and allocation-dependent solver guarantees. The mathematical results underlying all eight principal claims are machine-checked in Lean~4, with 323 audited theorem declarations and no nonstandard axioms. Analytical screening and 798 trained configurations, with three seeds per recipe, establish their utility in generative transport, nine controlled corruption mechanisms, natural-image restoration and speech denoising. LearnedAffine reduces field MSE by 21.8--33.6\% across four generative laws and improves image PSNR in all 54 matched four-NFE comparisons. DualAffine improves conditional field accuracy in 25/27 comparisons. In a Gaussian witness, geometry-aligned AVF achieves lower field MSE than both unrestricted and contrast-certified direct predictors. In speech denoising, DualAffine and O-terminal improve SI-SDR, PESQ, STOI, DNSMOS OVRL and WER over the matched direct predictor in all six dataset--seed comparisons at four Euler NFE. PathAffine improves exponential integration in controlled restoration. These results motivate structured velocity prediction as a design principle for flow matching.

---


### 244. [Encoding Best-First Search for Temporal Planning into Reinforcement Learning (Extended Version)](https://arxiv.org/abs/2612.17213)

**<font color=#1a73e8>作者：</font>** Irene Brugnara, Andrea Micheli  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent works tackled the problem of learning domain-specific heuristics for automated temporal planning using reinforcement learning. The core idea is to learn a value function on an MDP defined on a set of training instances, and then convert the value function into a planning heuristic for instances drawn from the same distribution of problems.
In this paper, we formulate a novel MDP on the training instances to closely capture, at learning time, the behavior of a queue-based search approach. An MDP state is the search frontier, that is an arbitrary-sized set of states possibly at different depths, and we learn a policy, i.e. a probability distribution over the frontier, instead of a value function. We prove that the optimal policy of this MDP expands states in the order induced by the optimal distance heuristic, and we parametrize the policy so that a ranking function can be then directly extracted and used in a standard GBFS schema. We experimented on a selection of temporally expressive planning domains, showing that our approach learns a better guidance in less time in absence of symbolic heuristics.

---


### 245. [A Judge Is All You Need: Adding Control to Editing Models without Paired Data](https://arxiv.org/abs/2612.17229)

**<font color=#1a73e8>作者：</font>** Chen Liu, Michael Fischer, Iliyan Georgiev 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern image-editing models produce high-quality results from source images and text prompts, but text alone provides limited control over properties like lighting or pose. Adding such controls typically means training on paired source and edited images, which may not exist or may require expensive, task-specific pipelines. We propose a general framework for adding new control modalities to pre-trained image editing models without paired data. Our key insight is to replace supervision from ground-truth edits with two complementary objectives: a judge that measures whether a generated edit satisfies the target condition, and a distribution-matching regularizer that preserves the pre-trained model's realism. We build our judges on off-the-shelf models (e.g., a pose estimator) and use their predictions to provide differentiable feedback for fine-tuning the editing model. We demonstrate this framework across four distinct control modalities: mask-localized editing, lighting, human pose, and camera viewpoint. On in-the-wild images, our method outperforms task-specific models trained with paired data; applied zero-shot, it performs on par on specialized datasets. A user study confirms that our edits are on par with or preferred over those of task-specific and general-purpose editing baselines.

---


### 246. [Weight Space Misfolding](https://arxiv.org/abs/2612.17230)

**<font color=#1a73e8>作者：</font>** Chris von Csefalvay, Pranav Doma, Achyuthan Unni Krishnan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Weight space editing changes a neural network's knowledge, behaviour and alignment through direct modification of its weights. Model-mediated weight space manipulation, also known as weight space programming or intra-weight injection, has emerged as a capability of advanced frontier models. While it offers benefits for gradient-free adaptation, it also creates an opportunity for one model to induce unauthorised behaviour in another. We call this weight space misfolding, by analogy with protein misfolding in prion disease, and consider both direct interference and hypothetical onward propagation. The asymmetry between an attacker seeking a harmful intervention, who merely needs to generate the payload attack once, and a defender who needs to find that needle in the haystack of weights, creates an impossible choice for the latter: they can either prohibit weight editing altogether, forfeiting its benefits, or be bound to cover the burden and cost. We develop a threat model and a non-exhaustive taxonomy covering factual substitution, capability denial and selective omission, including offensive uses of selective unlearning, then illustrate it on the basis of three selected case studies using the IWIBench interface. We find that while targeted disruption is possible, the limitations in reliability and functional preservation are significant. While the cases explored in this paper do not demonstrate self-propagation or actual offensive capabilities, it is abundantly clear that the building blocks are present and identifiable in frontier models. While these cases by no means directly establish self-propagation, they show why imperfect editing capabilities can still pose a security risk. We examine defensive approaches, including control of the path from authorised editing to deployment, acceptance and recovery requirements and the implications for physical AI.

---


### 247. [Finite Characterizability of $\mathcal{E\mkern-2mu L}$ and $\mathcal{E\mkern-2mu LI}$ Ontologies](https://arxiv.org/abs/2612.17234)

**<font color=#1a73e8>作者：</font>** Maurice Funk, Simon Hosemann, Carsten Lutz  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study finite characterizations of ontologies formulated in the description logics $\mathcal{E\mkern-2mu L}$ and $\mathcal{E\mkern-2mu LI}$ in terms of positive and negative examples. We consider examples in the form of finite interpretations and finite pointed interpretations, the latter exhibiting greater expressive power. We show that every non-tautological $\mathcal{E\mkern-2mu LI}$ concept inclusion or equivalence can be characterized by a finite set of pointed examples, while $\mathcal{E\mkern-2mu L}$ inclusions and acyclic $\mathcal{E\mkern-2mu L}$ equivalences can even be characterized by a finite set of non-pointed examples. By contrast, finite characterizations of ontologies need not exist, even in $\mathcal{E\mkern-2mu L}$ and for pointed examples. This leads us to consider the class of left-atomic ontologies, in which only concept names may appear on the left side of concept inclusions and equivalences. For $\mathcal{E\mkern-2mu L}$ ontologies of this form, finite characterizations by pointed examples are recovered. This is not true for $\mathcal{E\mkern-2mu LI}$, unless concept equivalences are disallowed. In the cases that admit finite characterizations, we also establish bounds on their size and analyze the shape of the required examples.

---


### 248. [UpMimic: Unified Physical Grounding of Heterogeneous Motion and Diverse Shapes in Human-Object Interaction](https://arxiv.org/abs/2612.17239)

**<font color=#1a73e8>作者：</font>** Junyu Zhang, Sirui Xu, Margaret Kostyrko 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human-object interaction references from motion capture, video reconstruction, and generative models often contain inaccurate contacts and missing finger articulation. Reusing them on different body shapes introduces further mismatches in reach and contact. We present UpMimic, a unified physics-based framework that learns a single shape-conditioned policy to execute heterogeneous interaction references while repairing these errors during simulation. UpMimic adapts a pretrained body controller through interaction features and bounded reference corrections, while object-relative grasp targets guide hand motion independently of demonstrated finger articulation. A jointly learned preparation phase, pretrack, establishes initial contacts before tracking and receives learning signals from subsequent execution. The framework requires neither subject-specific physical teachers nor separate full-body trajectory optimization for each target shape. Trained directly on diverse, noisy datasets, UpMimic turns unseen text-generated motions and video reconstructions, including interactions with entirely novel objects, into physically plausible interactions complete with functional finger articulation. We show that one policy achieves success rates of 90.1% on held-out captured interactions, with strong zero-shot generalization at 89.7% on novel text-generated motions, and 70.0% on video-reconstructed interactions with unseen objects. To demonstrate applicability beyond the human body, we train the framework for the Unitree G1 humanoid with dexterous hands. These results support unified physical execution and interaction adaptation across motion sources and body shapes.

---


### 249. [PRIMA: Plausible Human-Object-Scene Reconstruction with Interaction-Guided Multi-modal Agents](https://arxiv.org/abs/2612.17240)

**<font color=#1a73e8>作者：</font>** Yuxuan Xue, Pradyumna YM, Margaret Kostyrko 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing human activity from a single photograph requires understanding of both scene geometry and the interactions between people and their surroundings. Due to monocular ambiguity, a reconstruction can agree with the source image while leaving a person floating above a seat or reaching past an object in depth. We introduce PRIMA, a system that reconstructs editable holistic 3D scenes with separate objects and articulated people, organized around an interaction scene graph. A multi-modal agent infers person--object relations, each identifying a target entity and regions of the human body surface. These relations provide a shared specification for geometric optimization, agentic editing, and candidate assessment. A contact solver proposes bounded body updates, while an editing agent addresses unresolved checks by revising people, objects, and scene appearance. Candidate scenes are assessed against fixed criteria using geometric contact measurements and system-rendered multi-view evidence. On PROX and HOI-M3, PRIMA achieves contact F1 scores of 0.44 and 0.66, representing relative improvement by 22% and 50% over strongest baselines. Comparisons from a shared initialization show complementary benefits from relation-driven contact optimization and agentic refinement. The resulting scenes support reposing, relighting, material editing, and composition across reconstructions, enabling diverse downstream applications.

---


### 250. [Hierarchically Gated Spiking Neural Networks for Interpretable Arrhythmia Detection](https://arxiv.org/abs/2612.17247)

**<font color=#1a73e8>作者：</font>** Rahul Pemmaraju, Anshul Voleti, Aaron D Milstein  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While deep learning algorithms have achieved impressive performance for automatic arrhythmia detection, they typically require significant computational resources, making them infeasible for continuous on-device monitoring. In this work we introduce a neuromorphic architecture, a hierarchically-gated recurrent spiking neural network (HG-RSNN), whose learnable gates allow information to flow selectively between layers, enabling the extraction of multi-timescale features. Visualization of gate activity across time highlights important regions of ECG waveforms, providing a method for interpreting model activity. On a binary arrhythmia detection task using the MIT-BIH Arrhythmia Database, our model achieves an average area under the receiver-operator curve of 0.914, an improvement of +0.036 over a standard recurrent SNN, while requiring approximately $6\times$ less energy. HG-RSNN performs comparably to non-spiking baselines while using $2$-$4\times$ fewer parameters and $40$-$240\times$ less estimated energy. We further show that HG-RSNN can be trained using a variant of eligibility propagation, a biologically plausible and memory-efficient approximation of backpropagation through time, with marginal loss in performance while requiring $13.5\times$ less memory, indicating its potential for on-device learning.

---


> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-262](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
