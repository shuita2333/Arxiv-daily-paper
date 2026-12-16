# 📦 其他研究 | 2026年12月17日

> 本类共 **288** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-288](./part-06.md)

---

### 151. [Learning to Understand Specified 3D Coordinate Systems for Spatial Reasoning and Action](https://arxiv.org/abs/2612.24106)

**<font color=#1a73e8>作者：</font>** Xueying Jiang, Wenhao Li, Quanhao Qian 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding 3D scenes and manipulating objects require specified coordinate systems to express spatial relations and movements. The same physical relations and movements can have different representations across coordinate systems. Our empirical studies show that correct natural-language descriptions do not ensure correct coordinate-based directions, and the same physical manipulation task can succeed or fail under different coordinate systems. Broader evaluations reveal a substantial gap between open-source models and proprietary models, where tasks like numerical prediction and Push-T manipulation remain challenging to both. To evaluate and improve coordinate comprehension, we introduce 3DCoordBench, covering multiple-choice spatial questions, numerical prediction of translation and rotation, and robotic manipulation on the Push-T task. 3DCoordBench covers different coordinate conventions and perturbed variants, encouraging models to follow the specified coordinates when generating geometric answers and manipulation actions. Moreover, we design a training pipeline combining supervised fine-tuning and reinforcement learning with our designed rewards to improve models' robustness across specified coordinate systems. Experiments show that our benchmark improves spatial relation recognition, translation and rotation estimation, and goal-directed object manipulation under specified coordinate systems. Code and data will be released.

---


### 152. [Redescription of Spatial Representations for Reinforcement Learning](https://arxiv.org/abs/2612.24115)

**<font color=#1a73e8>作者：</font>** Oriane Demandolx, Augustin Chartouny, Beno{î}t Girard  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In discrete reinforcement learning with continuous state spaces, coarse representations can hide important local differences, while fine representations increase learning and planning costs. This article studies adaptive state-space redescription for discrete model-based reinforcement learning in continuous, spatially structured tasks. The agent maintains a multiscale quadtree and uses reward-rate evidence to split cells where more detail is useful and merge them where it is not. When the partition changes, uniform transfer redistributes learned nonterminal transition counts over the new states. We compare the adaptive agent with fixed grids from coarse to fine under fixed and relocated rewards, using the same total traveled distance. In the main experiments, the adaptive agent collects more reward than each fixed grid in all 20 matched runs per reward condition. Separate controlled measurements show a lower median episode compute time per meter than the two finest fixed grids. The agent uses fewer active states than the finest grid, and refinement shifts toward the new goal after reward relocation. A supplementary inverse-temperature sweep examines the balance between reward, computation and partition stability. These findings support local adaptation of spatial resolution in the tested navigation task.

---


### 153. [Magnifier3R: A Feed-Forward 3R Framework for Ultra High-Resolution Aerial Imagery](https://arxiv.org/abs/2612.24119)

**<font color=#1a73e8>作者：</font>** Liyuan Lou, Zhe Shen, Yifei Yu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 3D reconstruction (3R) has recently garnered significant attention for its ability to infer 3D scene geometry and camera poses in a single forward pass. However, applying such models to ultra high-resolution (UHR) imagery (e.g., 14K-20K aerial captures) typically necessitates tailored adaptation by substantial downsampling resize, ignoring fine-scale visual cues such as sharp boundaries and thin structures. We introduce Magnifier3R, a tile-wise feed-forward 3R framework for efficient and robust UHR 3D reconstruction. Specifically, each UHR image is adaptively partitioned into local tiles paired with a downsampled global context view, whose tokens are processed through tile-wise alternating attention (TWAA), enabling fine-grained structural refinement while maintaining cross-view geometric coherence. With LoRA attention adaptation and targeted camera head fine-tuning over a frozen encoder and dense head, Magnifier3R merges tile predictions into native-resolution geometry. Evaluation on four UHR aerial benchmarks (Toronto, Vaihingen, Dortmund, and Austria) confirms that our Magnifier3R achieves state-of-the-art performance. Notably, Magnifier3R reduces depth AbsRel by 22.9% on Austria, lowers point map completeness error by 21.1% on Toronto, and boosts pose AUC@$1^\circ$ from 30.00% to 50.00% on Vaihingen. Project page: this https URL

---


### 154. [NavHumans: Safety-Critical Pedestrian Scenarios for Post-Training and Closed-Loop Evaluation](https://arxiv.org/abs/2612.24126)

**<font color=#1a73e8>作者：</font>** Mariia Gladkova, Jens Petersen, Shashanka Venkataramanan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> End-to-end driving planners are trained and evaluated on real-world logs recorded under safe, everyday driving, which rarely contain safety-critical scenarios such as a pedestrian stepping out from behind a parked vehicle or crossing outside a marked crosswalk. In NAVSIM v1, only 3.5% of training sequences contain a pedestrian crossing event, and a much smaller percentage happen outside of designated locations such as crosswalks---too few to provide a reliable training signal for high-risk contexts. We introduce NavHumans, a benchmark and data generator for pedestrian-ego conflicts in photorealistic closed-loop simulation. The benchmark contains 277 scenes, scored with a closed-loop protocol on general driving (PDMS) and pedestrian collision avoidance. The data generator procedurally inserts pedestrians into 3D Gaussian Splatting reconstructions of real driving scenes in a way that ensures a collision along the recorded trajectory while leaving sufficient response time to prevent it. This approach produces safety-critical training scenarios at scale for both RL and supervised fine-tuning. Training on generated scenes reduces pedestrian-collision rates from 28.9% to 7.2% for VADv2 and from 47.3% to 20.1% for DriveVLA-W0, while improving driving scores and maintaining performance on the original scenes without inserted pedestrians.

---


### 155. [SAS: Swift and Secure First-Order Masked Dot Product for Deep Neural Networks](https://arxiv.org/abs/2612.24133)

**<font color=#1a73e8>作者：</font>** Lorenzo Casalino, Yves Sidi, Rubén Salvador  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Recent work has studied the application of masking, a formally proven countermeasure, to protect deep neural networks (DNNs) from side-channel weight extraction. However, state-of-the-art software masking for DNNs does not account for potential security degradation caused by microarchitecture-induced leakage. In this paper, we show how the core of DNN inference, the dot product between inputs and weights, is potentially exposed to such a problem, and provide a methodology for developing optimised, leakage-free first-order masked dot product gadgets. Taking an Arm Cortex-M4-powered STM32F303RDT6 integrated on the ChipWhisperer CW308T-STM32F3 as a case study, we first show how the state-of-the-art gadget fails to preserve the expected security guarantees, due to both compiler optimisations and microarchitecture-induced leakage. Second, we characterise for the first time the side-channel behaviour of the Arm MLA instruction, which accelerates multiply-and-accumulate operations of the dot product. Third, we propose a methodology that builds on this characterisation to design an efficient, side-channel-secure first-order dot-product gadget. We assess the information leakage of our gadget using a ChipWhisperer Husky, demonstrating no evidence of leakage up to 3 million power traces while achieving a 33.10% speed-up compared to the reference, microarchitecture-unaware dot product gadget. Our gadget provides significant side-channel security improvements when integrated into convolution layers, while incurring a 4.01% slowdown for a CNN compared to the state-of-the-art reference. Our work provides a systematic approach to designing efficient, side-channel-secure inference on edge devices.

---


### 156. [Weakly Supervised Detection of Motor Tics in Whole-Body Video Using Clip-Level Labels](https://arxiv.org/abs/2612.24135)

**<font color=#1a73e8>作者：</font>** Rica Schulze, Lena Harkämper, Nele Brügge 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automated motor tic detection from video could support scalable detection of motor tics in Gilles de la Tourette syndrome (GTS). However, existing approaches often rely on temporally detailed expert annotations. To overcome this drawback, this work therefore investigates weakly supervised motor tic detection in whole-body videos using 10-second clip-level labels, with training clips annotated by a non-expert and test clips annotated by a clinical expert. We evaluated five classification models using handcrafted motion features: random forest (RF), long short-term memory (LSTM), attention-based multiple instance learning (ABMIL), smoothness-enhanced ABMIL (SmABMIL), and transformer-based ABMIL (TransABMIL). For ABMIL and LSTM, RGB input and a combined RGB-handcrafted representation were additionally investigated. Handcrafted motion features yielded strong performance on the independent test set, which exclusively comprised clips from patients with GTS, with accuracy reaching 0.843 and F1 score reaching 0.868. Weak tics and tic-like non-tic movements remained particularly difficult to distinguish. RGB-only models performed weakly and inconsistently, and adding RGB to handcrafted features provided no consistent benefit. Exploratory instance-level analyses suggested that ABMIL captured greater temporal variation in potentially tic-related instances, whereas the instance-level scores of RF and LSTM showed less temporal differentiation. Overall, the results demonstrate the feasibility of weakly supervised whole-body motor tic detection, while highlighting subtle movement discrimination, visual representation learning, and validated temporal localization as important directions for further study.

---


### 157. [Refusal Displacement: Open Questions in Measuring Cross-System AI Harm While Protecting Children's Privacy](https://arxiv.org/abs/2612.24138)

**<font color=#1a73e8>作者：</font>** G. Jake Chanenson  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI safety evaluations and child-safety regulations generally assess individual AI systems or providers. Yet harm could accumulate across a child's interactions with multiple AI systems without being apparent in any single provider's records. We use refusal displacement to describe a child responding to an AI system's safety refusal by continuing the same request or conversation with another AI system. If refusal displacement occurs, the first provider may record a successful refusal without knowing that the child continued the request elsewhere. A provider's safety metrics could improve while harm across the ecosystem rises. Persistent cross-provider linkage could make children's trajectories visible, but it would also create durable records of their sensitive interactions. We argue that population-level child-safety measurement should exclude persistent cross-provider linkage. We compare six measurement designs by the evidence each could provide and its main privacy or validity constraint, and pose seven open questions about measuring cumulative cross-system harm while protecting children's privacy.

---


### 158. [Collisions in Context: Detecting HashDoS Risks in C++ Software](https://arxiv.org/abs/2612.24145)

**<font color=#1a73e8>作者：</font>** Shuangxiang Kan, Penghao Jiang, Yuelin Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Hash-collision denial of service (HashDoS) exploits the worst-case behavior of hash tables by using colliding keys to increase computational costs and degrade service availability. Existing approaches identify weak hash algorithms or search for inputs that increase execution cost. However, a weak hash does not establish that an attacker controls the table's keys, and a costly execution does not establish that hash collisions caused the slowdown. Detecting this risk requires both identifying tables that can accumulate attacker-controlled collision keys and verifying that these collisions cause substantial performance degradation. We present HASHTRACE, an automated tool that addresses these challenges in C++ software through source analysis and targeted collision testing. To identify exposed tables, HASHTRACE relates attacker control over keys to hash behavior and the application constraints that govern key accumulation. To validate collision costs, it constructs collision workloads tailored to supported candidates and compares them with ordinary workloads, measuring the overhead attributable to collisions under the tested conditions. On 15 real-world open-source C++ projects, HASHTRACE identifies risks in 42 hash tables, of which 36 have been fixed or confirmed by maintainers. We also construct FLOODBENCH, a benchmark of 50 labeled C++ programs with 33 exploitable and 17 safe cases. Compared with Harm-DoS, SlowFuzz, PerfFuzz, and Singularity, HASHTRACE achieves broader coverage across the real-world projects and higher recall and F1 on FLOODBENCH. An ablation study shows how candidate analysis improves detection and targeted collision construction strengthens performance validation.

---


### 159. [On Data-Regularized Entropic Optimal Transport and Exponentially-Tilted Joint Diffusion Models](https://arxiv.org/abs/2612.24153)

**<font color=#1a73e8>作者：</font>** Marco Bertolini, Tuan Le, Djork-Arné Clevert  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We show that any exponentially-tilted diffusion model trained on a joint distribution solves an entropy-regularized optimal transport (OT) problem with the data coupling as reference, which we denote ``data-regularized'' entropic OT problem. We show that our proposed solution is optimal with respect to shifted marginals and we derive its exact relation to the classical entropic OT plan through a mutual information identity. Thanks to the flexibility in choosing data couplings and cost functions, our framework readily applies across diverse domains in chemistry and biology that typically require computationally intensive OT or Schrödinger Bridge algorithms. Crucially, by training a single joint diffusion model with standard score matching, our approach avoids complex iterative training schemes while achieving near state-of-the-art performance on several challenging tasks: molecular detoxification (mapping toxic molecules to inactive counterparts), single-cell perturbation response prediction, and transition path sampling in molecular dynamics.

---


### 160. [From Offline Trajectories to Online Adaptation: A Multimodal JEPA Pretraining Study on Pokemon Red](https://arxiv.org/abs/2612.24160)

**<font color=#1a73e8>作者：</font>** Stefano Campese, Alessandro Moschitti  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study self-supervised pretraining for reinforcement learning in a long-horizon, partially-observable environment (Pokemon Red). A multimodal JEPA encoder fusing pixels and game RAM is pretrained on offline trajectories and used as a frozen feature extractor for downstream PPO. On 48 held-out starting states never seen during training, frozen JEPA outperforms generic vision pretraining (DINOv3), random initialization, and full-encoder fine-tuning by 2--8$\times$ in cumulative reward. Initializing JEPA from DINOv3 weights yields OOD performance comparable in mean to end-to-end DreamerV3 ($4.48 \pm 0.15$ vs $4.19 \pm 0.80$), with $\sim 5\times$ lower cross-seed standard deviation, indicating substantially higher reproducibility under a simpler two-stage pipeline. Linear probes show fine-tuning catastrophically degrades the pretrained representation: event-progression MSE rises $3.7\times$ while map and party-HP probes lose 5--68\%. A data ablation reveals that data diversity matters more than data expertise: trajectories collected by a biased-random policy from diverse starting states yield strictly better pretraining data than trajectories from a trained expert policy on the same start distribution.

---


### 161. [Complete Conflict-Based Search for Multi-Agent Path Finding](https://arxiv.org/abs/2612.24166)

**<font color=#1a73e8>作者：</font>** Roi Yehoshua, Ariel Felner, Roni Stern  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Conflict-Based Search (CBS) is a widely used optimal algorithm for the multi-agent pathfinding problem (MAPF), with numerous variants and extensions. However, CBS is not complete: on unsolvable instances, it may indefinitely postpone the same underlying conflict without detecting infeasibility. We introduce CBS*, an extension of CBS that can detect unsolvable MAPF instances by identifying persistent interactions between agents, selectively merging them into meta-agents, and planning their paths jointly using a complete low-level solver. We prove that CBS* preserves the optimality of CBS while also guaranteeing termination on all instances. Our experiments demonstrate the effectiveness of CBS* in proving unsolvability, detecting all 960 unsolvable instances within the time limit and achieving the lowest mean runtime among the evaluated state-of-the-art complete and optimal solvers, including LaCAM*, EPEA*, and ODrM*. On standard solvable benchmarks, CBS* achieves a substantially higher completion rate and lower mean capped runtime than all other complete and optimal solvers, and even obtains optimal solutions faster than LaCAM obtains feasible solutions on nearly 20% of the instances.

---


### 162. [Expert Modulated Safety Shields](https://arxiv.org/abs/2612.24183)

**<font color=#1a73e8>作者：</font>** Filip Cano, Thomas Henzinger, Konstantin Kueffner  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Runtime safety shields enforce formal constraints by blocking potentially unsafe actions. This approach does not differentiate between the remaining admissible actions and may promote unpleasantly hard interventions, motivating the need for softer forms of safety enforcement. We introduce expert modulated safety shields (EMS shields), which reframe shielding as a product of experts. EMS shields are a product-of-experts formulation that separates hard safety from soft behavioural guidance. A safety expert restricts the support of the deployed policy by assigning zero probability to unsafe actions, while a modulating expert re-weights the remaining actions toward preferred behaviour. We show that EMS shields generalise classical safety shields and enable a novel approach for quantifying interference, based on the expected discrepancy between the original and shielded policies. We formulate the problem of synthesizing the least interfering modulator that minimizes interference for a given or learned agent. We present two methods for solving this optimization problem: exact model-based synthesis using value iteration, and a data-driven variant for learning the modulating expert from interaction, with a reinforcement learning setup, for larger problems. In all cases, the shield ensures safety while modulation optimises behaviour within the safe limits. In our empirical evaluation, EMS shields are shown to significantly reduce overall interference in traces using diverse HighwayEnv environments.

---


### 163. [What Validation Misses: Evaluating Low-Rank Adaptation of DINOv2 for Aerial Semantic Segmentation](https://arxiv.org/abs/2612.24184)

**<font color=#1a73e8>作者：</font>** Amirmohammad Montazeri, L. Minh Dang, Hyeonjoon Moon  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Foundation models such as DINOv2 are adapted to aerial image segmentation by full or parameter-efficient fine-tuning, such as low-rank adaptation (LoRA). Choices between them are usually made, and often reported, on validation, because benchmarks such as LoveDA withhold test labels. We test whether validation conclusions hold on held-out test areas by adapting a frozen DINOv2 with LoRA, varying rank, backbone size, labeled fraction and decoder head, against full fine-tuning. Configurations are trained three times, and all 103 LoveDA runs are scored on the official test server, none chosen on test. On LoveDA test, validation conclusions about small differences fail: each rank doubling adds 0.41 points of mean intersection over union on validation but 0.06 on test, full fine-tuning, below LoRA on validation, is 0.98 points above it on test, and LoRA's gain over the frozen model no longer grows with model size. Validation and test scores correlate at 0.80 across all runs but 0.05 within the rank sweep: validation separates large differences, not the small ones that decide adaptation choices; these should be selected on validation and confirmed with repeated test runs. On test, adapting at all, a larger backbone rather than a larger adapter, and more labels still help. On iSAID, with many small objects and validation labels only, adaptation adds 7.4 to 13.0 points; resolution limits small objects, context large ones. Stronger decoder heads help frozen features far more than adapted ones. We also measure six evaluation pitfalls. Code and run records are available at this https URL.

---


### 164. [UniBody: One Decoder Is Enough for Label-Free Acceleration of SAM 3D Body](https://arxiv.org/abs/2612.24195)

**<font color=#1a73e8>作者：</font>** Dara Varam, Taraneh Aminosharieh Najafi, David Atienza  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Whole-body 3D human mesh recovery pipelines such as SAM~3D~Body have set a strong standard for accurate 3D reconstruction from a single image. Their accelerated successors have aimed at speeding up this reconstruction without sacrificing accuracy. However, they remain architecturally bottlenecked: by decoupling body and hand estimation, these methods encode two high-resolution hand crops per person, decode them separately, and then combine their outputs through heuristic functions. This per-person branching limits not only the throughput, but also the scaling to multi-person scenes. We present UniBody, a unified, single-decoder design that discards the separate hand decoder and heuristic fusion, feeding tokens from one body crop and two low-resolution hand crops directly into the body decoder. UniBody is distilled from Fast SAM~3D~Body on unlabeled images and reads around a third of the vision tokens, while outperforming or matching its teacher within a small pre-defined margin on all metrics and benchmarks. We demonstrate that single-decoder unification enables aggressive token reductions: UniBody runs $1.8\times$ faster than Fast SAM~3D~Body for one person and $3.1\times$ for 16 ($8.9\times$ and $7.5\times$ faster than SAM~3D~Body). It also needs $2.3\times$ less GPU energy per frame than its teacher for one person and $3.3\times$ for 16, exceeding the corresponding speedups, and it processes four people for about the energy that its teacher spends on one. No baseline we evaluate is both more energy-efficient and more accurate.

---


### 165. [Velocity-Profile Rescheduling of Pretrained Flow-Matching Image Generators at Small Step Budgets](https://arxiv.org/abs/2612.24199)

**<font color=#1a73e8>作者：</font>** Vitalii Bondar, Vira Babenko  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Flow-matching image generators sample by integrating an ordinary differential equation, and every integration step costs one network function evaluation (NFE). The study evaluates velocity-profile rescheduling of pretrained models at small step budgets and determines how the best profile depends on the model and the budget. Unlike nonuniform grids designed for diffusion models, the grid of a pretrained flow-matching text-to-image model is set here by a polynomial velocity profile composed with the model's native time shift; this allowed nonlinear profiles to be used with Stable Diffusion 3.5 without retraining. Six profiles were tested on Stable Diffusion 3.5 Medium with the Parti and DrawBench prompts at 2-100 NFE and on a pretrained CIFAR-10 model. With 4 NFE, the ease-in-out profile raised CLIPScore on Parti and DrawBench by 1.52 and 0.94 points over the linear profile and by 3.95 and 2.87 points over the native schedule; with 6 NFE it matched the native schedule run with 8. At 16-24 NFE its images were visibly more complete and detailed, and it matched the linear profile's peak signal-to-noise ratio to the 100-NFE image with about half the steps. Braking profiles were the worst choice for Stable Diffusion 3.5 up to 24 NFE, although on CIFAR-10 a braking profile gave the best Fréchet Inception Distance from 24 NFE on. The practical significance is a saving of network evaluations at no training cost.

---


### 166. [FATE-GCD: Auditing How Re-Clustering Changes Method Comparisons in Generalized Category Discovery](https://arxiv.org/abs/2612.24202)

**<font color=#1a73e8>作者：</font>** Mingfu Yan, Jiancheng Huang, Jiaqi Lin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Re-clustering is often treated as a neutral scoring step in generalized category discovery (GCD). However, even with the clustering algorithm held fixed, fitting it on different views can yield different assignment rules and alter the reported performance gap between methods. In a prespecified comparison on PASCAL VOC, changing only the view used to fit the evaluator shifts the DINO--CLIP gap by 5.89 adjusted Rand index (ARI) percentage points and reverses the observed lead on the same target representations. We introduce FATE-GCD, a Four-Cell Audit of Transported Evaluators for GCD, which fits an evaluator on each view and applies both evaluators to both views within each method. We separate the effect of changing the scored view from that of refitting the evaluator and quantify their interaction. Under Lloyd $K$-means and ARI, refitting narrows the DINO--CLIP gap on COCO and changes the observed lead on VOC. It widens the SimGCD--SelEx gap on Aircraft but narrows it on Cars by less than the prespecified threshold of 2 percentage points. On COCO the same assignments yield a wider gap under normalized mutual information and clustering accuracy. On all five benchmarks for learned models, Lloyd and semi-supervised $K$-means agree on the sign of the mean ARI gap change. A subsequent four-cell analysis shows that the scored view can change which method refitting favors. GCD method comparisons can therefore depend on both the fitting view and the scoring metric.

---


### 167. [DRUM: Dense Reliability Utilization Module for Robust Autonomous Driving Perception](https://arxiv.org/abs/2612.24207)

**<font color=#1a73e8>作者：</font>** Junhyung Kim, Mingu Kang, YunSeok Choi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robust autonomous driving perception requires effective LiDAR-camera fusion to understand complex driving scenes. However, existing Bird's-Eye View (BEV) fusion methods often combine modalities without considering the region-dependent reliability of each sensor. This design limits robustness against camera and LiDAR degradation caused by occlusion, visual corruption, adverse weather, and long-range sparsity. To overcome this limitation, we propose DRUM (Dense Reliability Utilization Module), a reliability-aware BEV fusion framework that modulates each modality according to how informative it is in different parts of a scene. Rather than using a fixed fusion rule, DRUM learns a spatially varying gating signal from camera and LiDAR features that responds to local sensor degradation, strengthening informative regions and suppressing degraded observations. This enables the fused representation to adapt to local sensor quality. DRUM achieves state-of-the-art performance on aiMotive across diverse scenarios, controlled corner cases, and long-range detection, and further generalizes to nuScenes with competitive accuracy while maintaining efficient fusion-module overhead. Controlled degradation experiments further show that the learned gates respond selectively to the degraded modality. (Project page: this https URL)

---


### 168. [SPOT: Spotting Product incOnsistencies Through Multimodal Representation Learning](https://arxiv.org/abs/2612.24215)

**<font color=#1a73e8>作者：</font>** Federico Cocchi, Virginia Negri, Brayan Impata  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Grounded multimodal systems presuppose that the evidence they consume is mutually supporting--that visual and textual elements describing the same entity agree. Verifying that this holds is a fundamental challenge in any domain where structured metadata accompanies visual content, from e-commerce product pages and digital publishing to medical imaging catalogs. We study the problem in e-commerce, where product images, titles, bullet points, and descriptions must remain mutually consistent at scale, and where downstream decisions are only as reliable as the evidence supporting them. We introduce MIRROR dataset, a benchmark of 14,000 training and 2,000 test samples with dual-format representations and controlled inconsistencies across product fields, designed to evaluate grounding and evidence localization jointly. Along with it, we present SPOT (Spotting Product incOnsistencies Through Multimodal Representation Learning). Our central insight is that detecting an inconsistency and localizing the evidence responsible for it need not be separate objectives: by attaching an InfoNCE contrastive loss to a single specialized token alongside standard cross-entropy generation, we obtain a representation that is simultaneously discriminative enough to classify and expressive enough to localize. This yields one modality-agnostic model grounded over both structured metadata and rendered screenshots, at a fraction of the generated tokens required by comparable approaches. Extensive experiments demonstrate that SPOT achieves a 9.1 percentage point improvement in global detection precision over strong baselines fine-tuned on MIRROR dataset. The proposed 4B model matches or exceeds specialised single-modality models while demonstrating significant computational efficiency through reduced token generation.

---


### 169. [Bee: Budget-Constrained Execution for Multimodal Agents](https://arxiv.org/abs/2612.24218)

**<font color=#1a73e8>作者：</font>** Zhucun Xue, Guangming Yao, Yi Yuan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal agent workflows can use different models, tools, and configurations to execute the same operations. A choice at one step affects both the evidence available downstream and the budget left for execution. We present Bee, a budget-aware framework that separates planned operations and dependencies from execution choices, allowing those choices to change as intermediate outputs and actual charges become available. Capability Cells (C-Cells) organize compatible implementations and configurations under common input-output contracts. The Economical Decision Engine (EDE) scores these options using task requirements and stored quality, cost, and reliability estimates. It selects the highest-utility affordable option for one unfinished step and uses dynamic programming to allocate options across multiple steps under a shared budget for capability calls, using estimated charges. Meanwhile execution memory retains strategy experience for planning and observations for updating candidate estimates. We evaluate Bee on BeeBench, covering both capability selection and end-to-end multimodal workflows. The results demonstrate that Bee achieves a favorable balance between task performance and cost through adaptive execution selection. Comparisons with existing systems and component ablations further support the effectiveness of joint model and configuration selection and the use of execution experience.

---


### 170. [DeCo: Training-Free Basis Maps for Depth Correction](https://arxiv.org/abs/2612.24222)

**<font color=#1a73e8>作者：</font>** Ludvig Dillén, Sebastian Cavada, Mårten Wadenbäck 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward models can now predict dense depth directly from images, either from a single image (monodepth) or multiple views (feed-forward reconstruction). While robust, the predicted depth maps are not always multi-view consistent. The common approach of correcting them with an affine transform per image is often insufficient as depth errors depend nonlinearly on depth and vary across image regions. Alternatives either refine the depth densely, with millions of parameters per image, or train a dedicated network to predict a low-dimensional depth basis. We show that such a basis can instead be extracted from off-the-shelf depth networks without any training. Since these networks typically predict log depth as a linear combination of the features entering their last layer, dimensionality reduction on these features yields a compact, spatially varying depth parameterization, which we call DeCo. We evaluate DeCo on depth completion using several monodepth models and integrate it into EPO, MP-SfM, and BLASt3R, improving depth accuracy with only a few parameters per image.

---


### 171. [AISS: An Ontology for Aircraft Turnaround Operations and Event Confirmation](https://arxiv.org/abs/2612.24231)

**<font color=#1a73e8>作者：</font>** Aiman Al Masoud, Marco Arazzi, Davide Gabrielli 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> During aircraft turnaround, airport partners need to know which operations can proceed, which resources they require, and what evidence confirms that their prerequisites have been met. We present the Airport Information Semantic Scheme (AISS), an OWL ontology that represents ground operations, their dependencies and resource requirements, and the sources that report events. Five competency queries returned the expected answers for a synthetic turnaround scenario. A separate comparison across ten synthetic cases showed how source qualification and sensor independence affected readiness decisions. Accepting a report from a qualified operator or corroboration from two independent sensors yielded one false readiness decision, compared with five when any positive report was accepted. A resource allocation simulation illustrates how two planners can use the same event and resource descriptions. The evaluation establishes these capabilities for the modelled scenarios. Future work will investigate whether AISS can improve information retrieval and support access control in a shared airport information system.

---


### 172. [Harf: Bridging the Rendering Gap for Arabic Text in Text-to-Image Diffusion Models](https://arxiv.org/abs/2612.24234)

**<font color=#1a73e8>作者：</font>** Youssef Mohamed, Mohamed Elhoseiny, Abdelrahman Eldesokey  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text rendering in text-to-image diffusion models has advanced substantially. However, existing open-source models struggle with under-represented scripts such as Arabic, even when their text encoders support Arabic, highlighting a gap between language understanding and visual rendering. We introduce HARF, a two-stage training framework that enables pretrained diffusion models to natively render realistic Arabic text using only synthetic data. In the first stage, we teach the model Arabic letter-forms through glyph-conditioned fine-tuning. To preserve stylistic diversity and existing English capabilities, we draw inspiration from cross-lingual transfer in text and mix the Arabic training data with styled English text images generated by the base model itself. In the second stage, we distill the glyph-conditioned model into a student conditioned solely on the textual prompt, eliminating the need for glyphs at inference time. To systematically evaluate text rendering, we introduce HARFBENCH, a language-agnostic evaluation protocol covering 12 axes of textual correctness, spatial and contextual integration, and visual appearance. It incorporates pseudo-word controls to assess rendering independently of semantic understanding, and text-free controls to measure unsolicited text generation. Experiments show that HARF achieves 51.2% exact-match accuracy, outperforming direct fine-tuning on synthetic data (26.4%) while using only one-third as many training samples as direct fine-tuning. Moreover, HARF largely preserves the base model's visual quality, achieving a score of 0.808 for scene integration and stylistic diversity, close to the base model's 0.848 and substantially higher than direct fine-tuning (0.494). We release our code, models, training data, and benchmark to facilitate research on Arabic text rendering and its extension to other languages.

---


### 173. [Temporal Context for Robust Echocardiographic Key-Frame Segmentation](https://arxiv.org/abs/2612.24249)

**<font color=#1a73e8>作者：</font>** Abhinav Dhere  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate left ventricular segmentation at end-diastole and end-systole is required for echocardiographic chamber quantification. Robustness to missing details at test time due to acquisition limitations is critical to clinical adoption of automatic segmentation of heart anatomy. In this work we investigate whether temporal context supports key-frame segmentation when target-frame visual information is weakened at inference. Using EchoNet-Dynamic dataset, we train target-only and temporal segmentation models on clean videos with three seeds. At test time, we apply centered 32x32 and 56x56 blackouts only to the annotated target frame while preserving neighboring frames. We compare temporal direction, context quantity, sampling stride, and temporal reasoning architectures. Target-only 2D U-Net and eight-context-frame bidirectional 2.5D U-Nets achieve similar Dice scores of 0.9155 and 0.9166, respectively on clean frames. However, under the high-occlusion condition, their Dice scores drop to 0.2606 and 0.8689 respectively. At a fixed eight-frame budget, bidirectional context exceeds past-only and future-only context by 0.1971 and 0.1015 Dice, respectively. Increasing bidirectional context to sixteen frames yields 0.8949 Dice, while dense adjacent sampling outperforms sparse longer-span sampling. The channel-stacked 2.5D U-Net also retains higher Dice under high occlusion than ConvLSTM U-Net with greater throughput. These controlled experiments characterize temporal context as a source of redundant evidence for recovering weakened echocardiographic key frames and present a comparison of the ability of temporal context models to support segmentation when target frames are occluded.

---


### 174. [Boundary and Fixture Guided Floorplan Refinement for 3D Indoor Reconstruction](https://arxiv.org/abs/2612.24253)

**<font color=#1a73e8>作者：</font>** Seunghan Paek, Sung Rok Kwon, Juyong Jeong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing compact and editable 3D indoor models from multi-view RGB images remains challenging because noisy and incomplete scene geometry often leads to missing rooms and incorrectly merged regions. This paper presents a floorplan-mediated reconstruction framework that refines an initial vectorized layout using architectural openings and interior fixtures as complementary structural evidence. Fixture-guided room proposal uses the spatial extents of furnishings outside the predicted layout to recover omitted rooms, while opening-guided region partitioning introduces wall separators to divide incorrectly merged regions. The resulting floorplan explicitly represents architectural structures and fixtures, enabling direct conversion into a compact and editable 3D model. Experiments on the HouseLayout3D benchmark demonstrate improved 3D structural accuracy over representative baselines using only RGB observations. Further evaluation shows that the refinement mitigates the degradation caused by RGB-derived geometry. Component-wise ablations confirm that both refinement stages independently improve floorplan accuracy, with their combination achieving the highest F1 scores.

---


### 175. [Bayesian Inference on Taste Expression](https://arxiv.org/abs/2612.24262)

**<font color=#1a73e8>作者：</font>** Alessio Benavoli, Dario Azzimonti  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modelling individual choice behaviour is fundamental in human-machine interaction, as effective collaboration relies on understanding how individuals evaluate and select among a finite set of alternatives. In this work, we develop a model to learn the choice functions of individuals from forced-choice data, that is, cases in which individuals are required to select one option from each presented choice set. We argue that this setting naturally leads to a Stochastic Choice Function (SCF), which can violate (stochastic) transitivity. Using a random-utility representation of SCFs, we derive a Bayesian model based on Gaussian processes to learn such SCFs from choice data. We demonstrate that our model is general and outperforms alternative models proposed in the literature, including neural-network-based approaches.

---


### 176. [A Lightweight Standalone VR Environment for Procedural Lunar Gateway Training: Design, Implementation and Preliminary Evaluation](https://arxiv.org/abs/2612.24266)

**<font color=#1a73e8>作者：</font>** Azamat Maraimbekov, Maciej Grzeszczuk, Kinga Skorupska  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Space exploration missions require astronauts to perform standardized operational procedures under demanding environmental conditions, and VR has therefore become an important component of astronaut training. Many existing solutions, however, rely on high-end hardware and instructor-intensive workflows. This paper presents a lightweight, modular proof-of-concept training environment designed specifically for standalone VR headsets. The system recreates selected Lunar Gateway operational scenarios, including zero-gravity locomotion, emergency response and EVA procedures, with contextual just-in-time instructional support. An initial user study (n=10) with participants without prior spaceflight experience examined user experience, task execution and immediate knowledge recall. Although the~study is exploratory and limited by its sample size, it demonstrates the feasibility of delivering a modular VR environment on resource-constrained standalone hardware and lays the groundwork for future adaptive training environments incorporating continuous human-performance assessment.

---


### 177. [Dream Exploitation in World-Model Controllers: A Controlled Study of Recurrent and Continuous-Time Memories on CarRacing](https://arxiv.org/abs/2612.24269)

**<font color=#1a73e8>作者：</font>** Arpit Khandelwal  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A controller trained entirely inside a learned world model (a "dream") can exploit the model's errors and then fail in the real environment. We measure this on CarRacing, where we are not aware of a published baseline for dream-only controller training: the original World Models work trained its CarRacing controller in the real environment and used dream training only for VizDoom. We build a reproducible pipeline (a convolutional VAE, an LSTM mixture-density memory, a calibrated tile-reward head and a CMA-ES controller trained fully in the dream) and evaluate every controller in the real environment with paired seeds. Our findings are as follows. First, controllers trained only in the dream clearly beat constant and random policies at every sampling temperature we tried. Second, on matched start states the dream over-predicts tile pickups by a factor of 1.3 to 2.3, and the inflation is smallest at the highest temperature. Third, among the 12 controllers trained without any penalty, the virtual (dream) score showed no detectable rank correlation with real return. Fourth, disagreement among three LSTM ensemble members tracks the true latent error (Spearman 0.27 to 0.36 overall) and rises more along dreams of optimized controllers than along recorded actions, but using it as a penalty did not reliably improve real return in any of six settings we tried (three were significantly worse). Fifth, at matched parameter budgets an ODE-RNN and a Neural CDE memory did not improve on the LSTM, and the CDE's solver effort tracked latent step size, not events. Most comparisons use two or three seeds and one environment, so we present the results as a careful small-scale study, including its negative findings.

---


### 178. [StepGauss: Reconstructing Evolving 3D Scenes from Egocentric Videos](https://arxiv.org/abs/2612.24275)

**<font color=#1a73e8>作者：</font>** Zitong Huang, Ziwei Chen, Jinbao Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing evolving 3D scenes from egocentric videos remains challenging, as frequent human-object interactions under rapid camera motion not only introduce transient dynamics, but also continuously alter the surrounding environment. Foreground-background decomposition methods tackle unannotated monocular videos by decoupling transient motion into a deformable foreground and assigning persistent geometry to a 3D background, enabling both distractor-free scene reconstruction and coherent dynamic modeling. However, existing decomposition methods assume a single time-invariant background shared across the entire video, overlooking how the 3D scene evolves as objects are rearranged. Because a time-invariant background cannot reconcile conflicting states of an evolving scene across different timestamps, geometry from distinct moments simultaneously lingers in the background, compromising accurate scene reconstruction and foreground-background motion separation. To this end, we propose StepGauss, which reconstructs evolving 3D scenes within a unified foreground-background decomposition framework by modeling a temporally fine-grained 3D background. Building on the observation that human interactions transition an evolving environment between discrete static states, StepGauss pairs a camera-frame deformable foreground with a temporally fine-grained background that captures each static state. Each background Gaussian retains time-independent geometry and color to maintain multi-view consistency, modulating only its opacity across globally shared adaptive step boundaries. Extensive experiments on egocentric videos from HOI4D and EPIC-KITCHENS demonstrate that StepGauss outperforms state-of-the-art methods in held-out scene reconstruction, temporally fine-grained background fidelity, and foreground-background decomposition.

---


### 179. [Action as anchor: Constructing global structure through closed loops from the inside-out](https://arxiv.org/abs/2612.24276)

**<font color=#1a73e8>作者：</font>** Siyi Lyu, Feng Yan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Without an external reference frame, an individual receives only local sensations and its own movements, yet has to form a consistent account of the world while bringing internal modules into agreement. Rather than inferring preset external variables from sensory features, we propose an inside-out paradigm that anchors sensation onto self-generated action. When sensory change conforms to the composition law of action, action can explain sensation, and meeting this condition rests on loop matching: a recurring sensation forms a sensory loop; if the accumulated actions also return to their origin, the sensory and action loops correspond one-to-one to form a unified explanation, whereas if the sensation recurs before the actions return, this discrepancy indicates symmetries in body--environment interaction. Formalizing this principle yields an action-group code in which any starting point serves equally well as reference, a local energy that measures disagreement across transitions, and online relaxation dynamics that bring neighboring estimates into mutual agreement while automatically merging states indistinguishable under interaction. Compared experimentally with outside-in world models, action anchoring composes untraveled routes and aligns modules through group structure, adapts rapidly by re-anchoring new sensations onto unchanged action laws, and represents objects through interaction symmetries to prune futile moves in search.

---


### 180. [Real-time Procedural Generation of Coherent Infinite Multi-biome 2D Landscapes](https://arxiv.org/abs/2612.24281)

**<font color=#1a73e8>作者：</font>** José Martins, Francisco Cardoso, Cedric Hartz 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present a procedural generation framework for an infinite, real-time 2D top-down world that achieves environmental coherence through physically inspired simulations. Unlike traditional forward simulations, our approach, based on a novel Reverse Characteristic Tracing algorithm, reproduces physically plausible phenomena such as orographic rain shadows, snow-capped peaks, and river-fed oases while maintaining strict locality. To ensure consistency without global context, we use a deterministic chunk-based pipeline supported by spatial hashing and probabilistic Whittaker-based biome blending, yielding smooth ecological transitions. A multi-resolution optimization of the moisture simulation provides an approximately 140$\times$ speedup, enabling real-time execution. We validate the framework in an interactive demo with layer-wise visualization of the generation process, showing complex, consistent ecological patterns across infinite boundaries.

---


### 181. [Stochastic Boolean Satisfiability with Signed Weights](https://arxiv.org/abs/2612.24284)

**<font color=#1a73e8>作者：</font>** Che Cheng, Jung-Cheng Lin, Jie-Hong Roland Jiang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce a generalization of stochastic Boolean satisfiability (SSAT) that allows randomized quantifiers to carry negative values, enabling reasoning under non-standard, conflicting, and antagonistic probabilistic assumptions. This extension allows SSAT to natively model systems with adversarial behavior, contradictory evidence, or unconventional uncertainty measures. We formally define the semantics of SSAT with signed weights, analyze its theoretical properties, and develop sound solving techniques that handle signed weights while preserving correctness. Empirical results demonstrate the applicability and effectiveness of our approach in new problem domains that are hard to express under traditional SSAT frameworks.

---


### 182. [Frozen FjORD: Faster Federated Learning via Staged Frozen Ordered Dropout](https://arxiv.org/abs/2612.24288)

**<font color=#1a73e8>作者：</font>** Daniil Kazantsev, Nils Lukas, Mohsen Guizani 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern distributed systems include clients with varying computational resources, making it harder to train a shared global model when some clients lack sufficient resources. To address this problem, Ordered Dropout (OD) and its federated instantiation, FjORD, were proposed. The method restricts each client to the nested subnetworks of a shared model that fit its computational budget. However, its straightforward use can slow convergence because gradients from different subnetworks may conflict. We study Frozen Ordered Dropout (Frozen OD), which samples widths throughout training and updates only the parameters added at the selected width. We call this set of parameters a ring. Its staged form, Staged Frozen OD, trains widths in order and keeps completed rings frozen. Their federated forms, Frozen FjORD and Staged Frozen FjORD, send only ring updates to the server. Each ring can use its own learning rate. We also propose and compare stationarity-complexity bounds for OD and Staged Frozen OD under different assumptions. In experiments on synthetic, federated image and text tasks, we show improved optimization and predictive performance under a matched communication budget.

---


### 183. [Pro3D-Editor++: Proactive View Grounding for 3D Editing by Reframing Video Priors](https://arxiv.org/abs/2612.24289)

**<font color=#1a73e8>作者：</font>** Mengqi Huang, Zhendong Mao, Yang Zheng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-guided 3D editing aims to modify a 3D object according to a user instruction while preserving editing-unrelated content and maintaining cross-view consistency. However, existing methods often apply editing guidance to pre-defined views without accounting for their relevance to the editing intent. This mismatch can lead to over propagation of editing semantics to irrelevant views or under-propagation when the views inadequately expose target regions. To address this, we introduce Pro3D-Editor++, a proactive view-grounding framework that establishes the correspondence between editing intent and viewpoints, enabling intent dependent view conditioning and consistent cross-view semantic propagation. Conceptually, our idea is to reframe 3D editing as orbital video editing, where the temporal dimension corresponds to the viewpoint dimension, enabling us to harness pretrained video priors to model editing-view correspondences. Pro3D-Editor++ introduces a Proactive View Grounding architecture, comprising a View Grounding Router and View Grounding Attention, to establish editing-view correspondences and adaptive semantic conditioning in the video latent space. To learn this grounding capability, we develop a Curriculum Grounding Learning strategy, which combines paired orbital-video supervision with a training curriculum that transitions from pre-defined view priors to learned editing-view correspondences. Rubric-Guided Policy Alignment aligns the video editing policy with 3D editing objectives through fine-grained rewards. Extensive experiments demonstrate our superiority across editing scenarios, e.g., addition, deletion, part replacement, and style replacement. We improve editing controllability, unedited preservation, and editing quality, with relative improvements of 3.7%, 25.1%, and 15.9% in CLIP-T, LPIPS, and FID, respectively, outperforming state-of-the-art methods across all metrics.

---


### 184. [Embodied-AD: Industrial Anomaly Detection through Robotic View Acquisition](https://arxiv.org/abs/2612.24290)

**<font color=#1a73e8>作者：</font>** Xi Jiang, Zesheng Yang, Bingzhang Hu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Industrial anomaly detection is an important component of industrial automation because it can identify defects after learning only from defect-free products. Most existing methods are nevertheless designed for fixed viewpoints or isolated object scans, which do not reflect how a robot observes products from reachable viewpoints in a cluttered factory scene. We introduce RoboIAD-40, a 40-category simulated benchmark in which a 7-DoF manipulator with a controllable wrist-mounted camera observes industrial objects with subtle defects in a conveyor environment. We further introduce Embodied-AD, a unified framework for passive and active robotic inspection that conditions a 2D feature-reconstruction detector on pose-aligned normal references rendered from 3D Gaussian templates, combining 3D viewpoint consistency with the sensitivity of 2D features to subtle appearance defects. Its passive mode aggregates anomaly evidence across acquired views, while its active mode reuses the same perception stack and additionally selects reachable views through coverage-aware control, pose-conditioned score calibration, and evidence-guided refinement. The passive mode achieves the strongest average performance on four established multi-view benchmarks and leads all evaluated metrics on RoboIAD-40, including 0.899 object AUROC and 0.530 pixel AP, while the active mode reaches 0.919 object AUROC using roughly one third as many views.

---


### 185. [Disentangling What and Where: Distributional Hyperbolic Alignment for Language-Guided Medical Image Segmentation](https://arxiv.org/abs/2612.24295)

**<font color=#1a73e8>作者：</font>** Jian Shi, Biren Xiao, Xiaopeng Dong 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Language-Guided Medical Image Segmentation (LMIS) aims to delineate specific lesions or anatomical structures guided by clinical reports. Existing methods generally encode reports as holistic representations, failing to exploit their inherent anatomical hierarchies. Clinical reports specify \textit{where} a lesion occurs and \textit{what} abnormality is present, offering explicit location--abnormality containment priors for precise segmentation. In this work, we propose the Distributional Hyperbolic Alignment Network (DHA-Net), a framework that models cross-modal anatomical hierarchies in hyperbolic space via three modules: (1) the Structured Text Decomposition (STD) module, which disentangles holistic reports into distinct location and abnormality descriptions; (2) the Hyperbolic Hierarchical Alignment (HHA) module, comprising the Relative Hyperbolic Gaussian Aggregation (RHGA) mechanism to formulate decoupled entities as location-anchored hyperbolic pseudo-Gaussian distributions, and the Bures--Wasserstein-inspired Dual Optimal-Transport Alignment Loss (DOTA-Loss) to encourage intra-modal containment and cross-modal semantic alignment; and (3) the Memory-Aware Feature Aggregation (MFA) module, which leverages holistic context to adaptively retrieve the aligned hierarchical semantics and incorporate them into dense predictions. Experiments on the MosMedData+ and QaTa-COV19 datasets demonstrate that DHA-Net achieves state-of-the-art performance. Code is available at this https URL

---


### 186. [CountRnG: Make Every Training Sample Count in Unified 3D Reconstruction](https://arxiv.org/abs/2612.24299)

**<font color=#1a73e8>作者：</font>** Zhelun Shen, Junpeng Jing, Shangchen Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified feed-forward 3D models recover complete 3D objects from sparse images by jointly predicting geometry and appearance, yet training them is expensive and 3D data are limited. To use data and compute efficiently, we present CountRnG to make every training sample count in two ways. First, rather than learning appearance from scratch with a dense head, we predict novel views in a pretrained image latent space to incorporate 2D priors. This design lets the network focus on cross-view mapping so each sample contributes more. Second, existing 3D scaling work counts only total training samples at a fixed batch size, whereas we find that not all processed samples contribute equally during training. Based on this finding, we propose the Equivalent-Sample Law to convert batch size and steps into equivalent samples, showing that this single count governs pose, depth, and rendering accuracy. The law predicts final accuracy within 2.6% error up to 3x the fitted budget and transfers to a new resolution or dataset from one short run. Experimentally, CountRnG outperforms leading unified and specialized methods, improving pose accuracy over the second best method by 9%, lowering source- and novel-view depth error by 28% and 25%, reducing LPIPS by 24%, and decreasing 3D reconstruction error by 15%. Project page: this https URL

---


### 187. [SphereShift-JEPA: Difficulty-Guided Spherical Mask Shifting for Panoramic Representation Learning](https://arxiv.org/abs/2612.24306)

**<font color=#1a73e8>作者：</font>** Zhangyang Lu, Deyi Ji, Qi Zhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Joint-Embedding Predictive Architectures (JEPAs) learn transferable visual representations through self-supervised prediction in latent space. However, conventional planar masking overlooks the spherical geometry and spatially varying prediction difficulty of 360-degree panoramas. We find that, unlike the content-dependent difficulty patterns observed in ordinary images, panoramas with diverse scene contents and layouts exhibit a shared position-dependent difficulty structure. This structure persists when scene content is relocated through spherical rotations, yet evolves as training progresses, motivating adaptive rather than random target selection. To capture this evolving structure, we aggregate historical latent prediction discrepancies across panoramas to construct a continuously updated spherical difficulty field. Based on this field, we propose SphereShift-JEPA, a geometry-aware self-supervised post-training framework that constructs spherical masks and uses local spherical gradients to guide mask shifting toward increasingly challenging regions. Extensive experiments demonstrate substantial improvements over equally post-trained I-JEPA, reducing depth RMSE by 25.2% and surface normal MAE by 32.4%. Our method also achieves improved seam continuity and high-latitude geometric robustness, with consistent gains on the unseen Stanford2D3D dataset.

---


### 188. [From Prediction to Discovery: Learning Climate Teleconnections with Graph-Guided State Space Models](https://arxiv.org/abs/2612.24319)

**<font color=#1a73e8>作者：</font>** Kexuan Zhang, Feini Huang, Paolo Frazzetto 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Climate teleconnections play a fundamental role even in shaping regional climate variability, yet identifying physically meaningful interactions between geographically distant regions remains a longstanding challenge. Conventional correlation-based approaches often overlook nonlinear and directional climate dependencies, whereas deep learning models provide a powerful alternative for learning complex spatiotemporal interactions from data. We propose ClimFlow, a graph-guided state-space framework that reformulates complementary physical graphs of geographic proximity and atmospheric moisture transport as topology-aware ordering policies for selective state-space models. Building upon a trained forecasting model, we further develop a directional counterfactual intervention framework to quantify directed regional influences and identify model-implied directional teleconnections. Experiments on 46 IPCC AR6 land regions demonstrate that ClimFlow consistently outperforms representative GNN- and Transformer-based forecasting baselines. Beyond forecasting, the proposed model-based counterfactual analysis recovers established teleconnection pathways linking the Amazon, Southern Africa, the Middle East, and the South Asia-Tibetan Plateau region, while revealing shared patterns of remote land-atmosphere feedback and potential cascading climate interactions. These findings highlight the potential of ClimFlow as a physically informed hypothesis-generation framework for exploring global climate interactions, bridging predictive modeling and scientific discovery.

---


### 189. [SODA: Learning from Annotation Disagreement for Reliable Automated Assistance in Sperm Morphology Assessment](https://arxiv.org/abs/2612.24339)

**<font color=#1a73e8>作者：</font>** Jeehyo Jeon, Sangho Lee, Yerim Kim 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Semen analysis serves as the primary diagnostic tool for male infertility, yet the core task of sperm morphology assessment remains a significant clinical bottleneck. Current practices rely on labor-intensive manual screening based on the qualitative WHO strict morphology criteria, which is inherently prone to observer variability and inefficient for large-scale analysis. Existing automated methods fall short of clinical deployment, primarily because they rely on oversimplified, pre-cropped, and single-labeled datasets that do not reflect the complexity and inter-observer disagreement of raw clinical images. They overlook the ambiguity of sperm head morphology under severe class imbalance, a key challenge for reliably supporting the clinical workflow. To bridge this gap, we introduce SODA, a disagreement-aware framework for sperm morphology classification directly from full microscopy images. Leveraging a high-fidelity clinical dataset curated by five embryologists, our pipeline integrates sperm localization with head alignment and Beta-Binomial modeling to capture annotator disagreement under severe class imbalance. Experimental results show strong performance with AUC of 0.913 and NLL of 0.716 for normality classification and vote distribution modeling, respectively. SODA prioritizes 80.3\% of contested cases within the highest-disagreement tier. We further demonstrate its practical application through a clinical interface designed for disagreement-guided expert review.

---


### 190. [An Ecient Image Digital Fingerprinting Scheme](https://arxiv.org/abs/2612.24340)

**<font color=#1a73e8>作者：</font>** Kanza Abdul Sattara, Ghulam Murtazab, Takreem Haiderc 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Ensuring the security of multimedia data, particularly visual content, has become increasingly crucial in the digital age. Digital fingerprinting serves as a robust mechanism for verifying data integrity, identifying unique content, confirming authenticity, and detecting similarities to prevent unauthorized access, manipulation, and misuse of digital content. However, digital fingerprint schemes often struggle to balance cryptographic strength with computational efficiency. To address this, we propose a novel digital fingerprinting scheme that effectively balances security and computational efficiency by integrating NIST-approved elliptic curves with particle swarm optimization (PSO). This integration constructs an optimized pseudorandom number generator (PRNG), which, when combined with an improved Sattolo algorithm, generates a digital fingerprint code capable of confirming authorship, detecting tampering, and identifying approximate matches. The proposed fingerprinting scheme was rigorously evaluated using established metrics, including the NIST SP 800-22 randomness tests, entropy analysis, the number of pixels change rate (NPCR), and the unified average changing intensity (UACI). The generated fingerprint codes achieved entropy values ranging from 7.9972 to 7.9999, NPCR values between 99.5777% and 99.6262%, and UACI values from 33.3817% to 33.6187%, all nearing theoretical optima. These results underscore the robustness of the proposed fingerprint generation method, which demonstrates high randomness and computational efficiency without compromising security, surpassing conventional methods.

---


### 191. [AdaHSS: Learning What to Measure for Hyperspectral Segmentation](https://arxiv.org/abs/2612.24348)

**<font color=#1a73e8>作者：</font>** Ziqing Zhao, Ming-Fei Li, Ling-An Wu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hyperspectral imaging (HSI) records material differences that RGB cameras miss and improves downstream tasks such as camouflaged and salient object segmentation. However, this benefit comes with a high time cost due to HSI acquisition. We ask how much of this improvement can be harvested with a few scene-selected spectral measurements. To address this question, we introduce AdaHSS, an adaptive hyperspectral segmentation method that learns to actively select the next band to acquire for a given scene, starting from an RGB preview. It reduces the acquisition cost while retaining most of the segmentation gain of dense HSI input. AdaHSS consists of a predictor and a policy. The former encodes each spectral image together with its residual from a per-scene RGB fit and injects the resulting spectral evidence into a frozen RGB segmentation model. The latter reads the RGB image, the acquired images and the current prediction, and then selects the next measurement action. The predictor raises intersection over union (IoU) from 60.56% with RGB to 68.75% with all bands and retains 93.5% of the full-spectrum gain with 16 random bands. Over budgets from 0 to 16 captures, the policy improves Structure-measure (S-measure) area and IoU-area by 0.65 and 0.76 points over uniform sampling and by 0.32 and 0.47 points over the best scene-independent band order. With 61 simulated Gaussian filters modeled on liquid-crystal tunable filters, the policy improves IoU by 2.59 points over uniform settings at two captures. These results show that task-directed spectral acquisition obtains much of the segmentation benefit of dense hyperspectral input from sparse measurements.

---


### 192. [From Wasserstein Distances to Wasserstein Barycenters: Prediction-Space Ensembling in Set-Valued Knowledge Distillation](https://arxiv.org/abs/2612.24351)

**<font color=#1a73e8>作者：</font>** Pengcheng Xu, Wenbo Zhang, Jing Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Distilling a model that predicts entire cell populations requires a student to reproduce a set of gene expression profiles. A common strategy is to refine the loss, on the premise that it compares the two sets too coarsely. Yet the primary score on our perturbation benchmark measures only the correlation of mean changes in expression. Variation across training runs accounts for an estimated quarter of the gap to perfect correlation. We therefore propose Distill, Then Average, which pools the predictions of students trained with the same moment matching loss and different random seeds. The pool shares its mean with the Wasserstein barycenter of the students' predictions, so both receive the same score. At matched cell count, pooling five students improves correlation by 0.0179 over one member, with gains on all 70 evaluation perturbations. Calibrating a shared offset improves the pool further, while none of ten loss changes gives a reliable gain on this cell line. On CIFAR-100, averaging improves accuracy by 2.42 percentage points, and the pool is also a better teacher for a new student than the original network. Code: this https URL

---


### 193. [Flow-ReID: Cross-View Spherical Flow Matching for Aerial-Ground Person Re-Identification](https://arxiv.org/abs/2612.24355)

**<font color=#1a73e8>作者：</font>** Pingping Zhang, Yakun Huo, Shuai Hao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Aerial-Ground Person Re-Identification (AGPReID) aims to retrieve the specific person captured by heterogeneous aerial and ground cameras views. Existing methods typically bridge the cross-view gap through a one-step alignment in Euclidean space. However, such a suboptimal alignment paradigm overlooks the progressive evolution of identity semantics under drastic viewpoint changes. To address these issues, we propose Flow-ReID, a novel cross-view spherical flow matching framework for AGPReID. Our proposed framework first uses slot attention to purify discriminative features by separating identity cues from view-related information and background distractions, and then progressively aligns identity representations through a continuous cross-view feature transport. Technically, we introduce Decoupled Feature Purification (DFP) to decompose entangled patch tokens into identity, background, and view semantics through a competitive slot assignment. In addition, we propose Cross-view Flow Matching (CFM) to learn a continuous spherical transformation path between aerial and ground representations. It learns a view-conditioned tangent velocity field that progressively moves the source feature toward its cross-view identity prototype along spherical paths. Extensive experiments on four public AGPReID benchmarks validate the effectiveness of our proposed methods.

---


### 194. [ShadowNet: Streaming Differentially Private Temporal Network Generation](https://arxiv.org/abs/2612.24356)

**<font color=#1a73e8>作者：</font>** Lutz Oettershagen  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Temporal interaction networks in domains like online communication and financial transactions often arrive as unbounded streams of time-stamped events. While real-time access is critical for analytics, releasing raw streams raises privacy concerns. A common workaround is to use data-driven temporal network generators to produce synthetic streams as surrogates. However, existing temporal network generators typically require offline training and offer no formal privacy guarantees for continual release. In this work, we present ShadowNet, a streaming framework for differentially private temporal network generation. ShadowNet decouples privacy from synthesis: a private learner maintains fading-memory statistics, while a public generator produces synthetic streams via post-processing. Joint accounting for decayed activity, event volume, and first appearances yields a horizon-independent event-level differential privacy guarantee: every finite release prefix satisfies the same bound with a fixed noise scale, which also implies privacy of the full countably infinite transcript. Evaluation on networks with up to 646M interactions shows ShadowNet preserves first-order structural and temporal properties with high throughput under strict privacy guarantees, where several baselines fail to scale.

---


### 195. [Differentially Private Learning with Correlated-Noise Mechanisms and Dynamic Clipping](https://arxiv.org/abs/2612.24363)

**<font color=#1a73e8>作者：</font>** Mohammed Ayalew Belay, Brian Estadimas Arfeto, Hsuan-Yin Lin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Differentially private model training faces utility degradation due to gradient clipping and noise injection. Two complementary remedies have largely been studied in isolation. The first uses temporally correlated noise, typically through matrix-factorization mechanisms, so that noise can partially cancel across training steps. The second employs dynamic clipping, adapting the clipping threshold over the course of training. However, matrix-factorization mechanisms generally assume fixed sensitivity, whereas dynamic-clipping methods typically rely on independent noise at each step. In this paper, we introduce Dynamic-Clipping Matrix Factorization (DCMF), a novel framework that unifies these two methods. Our key observation is that, once per-example gradients are normalized to unit sensitivity, any public clipping schedule acts as a diagonal transformation of the optimization workload; a fixed correlated-noise mechanism can therefore be combined with a time-varying schedule at no additional privacy cost. DCMF recovers DP-SGD, matrix-factorization mechanisms, and dynamic-clipping DP-SGD as special cases. We provide convex and nonconvex convergence guarantees and an empirical evaluation using five benchmark datasets. DCMF methods consistently outperform DP-SGD and related baselines in the high-privacy regime ($\epsilon = 2$), while remaining competitive at lower privacy levels ($\epsilon = 12$).

---


### 196. [Accumulating Local Pruning Constraints for Exact Max-SAT](https://arxiv.org/abs/2612.24367)

**<font color=#1a73e8>作者：</font>** Konstantin Kutzkov  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce \emph{pruning constraints} as a general technique for accelerating exact branching algorithms for Maximum Satisfiability (Max-SAT). Comparing the two truth values of a variable on the clauses containing it yields hard constraints over its neighboring variables. We prove that enforcing these constraints for all variables at once preserves an optimal solution, and that on sparse formulas they cut the number of candidate assignments exponentially in the size of an independent set of the interaction graph. Experiments with a simple DPLL algorithm confirm sharp search-tree reductions on sparse formulas. Extending the technique to partial and weighted Max-SAT, we design \solver{MaxACDC}, a new exact solver built on \solver{MaxCDCL}. \solver{MaxACDC} maintains constraints lazily outside the clause database and uses them both to improve feasible solutions and to learn conflict clauses during backtracking. Evaluated on the MaxSAT Evaluation 2026 Exact benchmarks, \solver{MaxACDC} achieves consistent improvements over \solver{MaxCDCL}---for example, solving nine additional unweighted instances with a $4.27\%$ PAR-2 reduction, cutting CPU time by $37.4\%$ across commonly solved weighted instances where the constraints are active, and solving up to $29$ additional weighted instances under $1$--$5$~minute time limits.

---


### 197. [Jailbreak Vaccine: A Semantically Preserving Internal Defense Against Harmful Content Generated by Diffusion Models](https://arxiv.org/abs/2612.24374)

**<font color=#1a73e8>作者：</font>** Hanchi Sun, Jun Jia, Xincheng Wang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In recent years, advances in diffusion-based generative models have introduced significant content safety risks. However, existing defense approaches consistently sacrifice at least one of three critical dimensions: defensive effectiveness, benign semantic fidelity, and practical deployability. To mitigate this problem, this paper proposes Jailbreak Vaccine, a lightweight, plug-and-play defense solution for diffusion models that effectively mitigates harmful generation while preserving semantic fidelity for benign prompt segments and ensuring practical deployability. Specifically, we propose an unsupervised training framework for LoRA-based model vaccines, featuring two synergistic objectives: (1) suppressing not-safe-for-work (NSFW) content generation via monitoring performed by Vision Calibrator; and (2) preserving semantic consistency between generated outputs and those produced under original-prompt guidance. The former ensures the safety of generated content, whereas the latter removes harmful concepts embedded in the original prompt to yield semantically benign outputs. Unlike prior internal defense solutions that modulate intermediate outputs, our approach confers permanent, antibody-inspired protection to off-the-shelf diffusion models during inference. Cross-dimensional experimental results demonstrate that our method achieves outstanding performance in aforementioned three critical dimensions: defense effectiveness, benign semantic fidelity, and practical deployability, establishing it as the most comprehensive content security defense solution currently available for diffusion models.

---


### 198. [Steppy: Multi-scale, multi-species wildlife movement forecasting](https://arxiv.org/abs/2612.24379)

**<font color=#1a73e8>作者：</font>** Justin Kay, Scott W. Forrest, Sara Beery  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reliable forecasts of wildlife movement would enable numerous advances in ecology and conservation, but forecasting wildlife movement is a challenging predictive task, requiring models to represent complex, heterogeneous, and multi-scale movement across species and individual animals. Recent empirical studies indicate that even state-of-the-art wildlife movement forecasting methods only modestly outperform simple statistical approaches, even when leveraging complex environmental predictors. Further, existing methods are typically specialized for individual species and for specific predefined forecasting horizons, though research in ecology indicates that movement patterns may be shared across taxa and across different scales of movement. We propose a new movement forecasting model, Steppy, that produces movement forecasts for any species and any time horizon dynamically at prediction time, leveraging ecologically-inspired architectural designs that enable it to learn useful and shared patterns across species and spatiotemporal scales. Steppy outperforms existing state-of-the-art forecasting methods significantly, improving probabilistic forecasting by 18% on future trajectories from individuals who appear in the training data and 20% on trajectories for held-out individuals, even without incorporating any explicit environmental predictors. We will make our code, models, and data public upon publication.

---


### 199. [Two Roads, One Ruler: A Fisher-Information Perspective on Statistical and Learning-Based Approaches to Image Recognition](https://arxiv.org/abs/2612.24395)

**<font color=#1a73e8>作者：</font>** Zeyu Tao, Jinxin Huang, Jianting Feng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Conventional statistical signal processing and modern deep learning are usually taught as two separate subjects, and the success of learned classifiers is often read as a refutation of the classical theory. We argue instead that they are two ways of choosing a probability model, and that the Fisher information is the single ruler by which both are measured. Read as an estimation statement it gives the Cramér--Rao inequality; read as a decision statement it gives the matched-filter separation $d'$ and the error $Q(d'/2)$; the two readings are the same quadratic form. The first road assumes the probability model: with Gaussian class-conditional densities the optimal detector is a fixed template, and the entire classifier is ten mean images and one covariance matrix. The second road learns the representation: cross-entropy training provably recovers the posterior, a single neuron recovers the matched filter, and the network reshapes the data until the same ruler reads a larger separation. We measure both roads with the same instrument on handwritten digits. The matched filter separates the $45$ class pairs by $d'=3.95$ on average and delivers $4.05\%$ pairwise error against a predicted $3.97\%$; a small convolutional network separates them by $d'=6.48$ and delivers $0.28\%$ against a predicted $0.13\%$---the same formula, read on a larger separation. The learned road succeeds by reshaping the representation; the classical road's ceiling is set by its assumed manifold. Finally we show how the ruler can be read inside a network, layer by layer: after training, the linear Fisher information reaching the output rises from $0.8\%$ to $96.6\%$ of the input value, and the estimator comes within $1.9\%$ of the Bayes risk.

---


### 200. [Concept-based Measures of Disentanglement for Interpretable Data Descriptions](https://arxiv.org/abs/2612.24402)

**<font color=#1a73e8>作者：</font>** Andrea Pollastro, Andrea Apicella, Francesco Isgrò 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In a disentangled latent representation, each dimension captures a single factor of variation, yet verifying whether a model has actually learned such a representation remains difficult. Most existing metrics require every observation to be annotated with the values of its factors, an assumption that holds for synthetic benchmarks but rarely for real-world data. We propose Concept-based Analysis of Disentanglement for Interpretable Descriptions (CANDID), a framework that overcomes this limitation by replacing instance-level annotations with a vocabulary of natural language concepts, specified once for the whole dataset. Observations and concepts are mapped into a common space, each observation is characterized by the concepts it expresses, and the dependence between latent dimensions and concepts is measured, so that established disentanglement metrics can be computed at the level of both concepts and factors. Focusing on the image domain, we show that on 3DShapes, dSprites, and MPI3D-Real the resulting scores correlate positively with label-based ones and largely recover the ordering of models by disentanglement quality, without accessing any annotation. On CelebA, without using its annotations, CANDID yields scores largely consistent with the expected ordering of models and interprets the latent space in terms of natural language concepts, describing both its dimensions and individual observations. By defining the factors of interest in natural language, CANDID makes disentanglement measurable without annotations and allows the same latent representation to be assessed and interpreted under different vocabularies, according to the characteristics relevant to the application at hand.

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-288](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
