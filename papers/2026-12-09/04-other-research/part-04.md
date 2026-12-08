# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

---

### 151. [ADAPT: Adaptive Discrepancy Alignment for Pretraining-Free Test-Time Low-Dose CT Restoration](https://arxiv.org/abs/2612.08723)

**<font color=#1a73e8>作者：</font>** Jaehyun Cho, Hyensoo Jang, YoungJoon Yoo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Adjacent low-dose CT slices contain much of the same anatomy, but a structure visible on one slice may have no counterpart on the next. ADAPT restores a target slice from its noisy observation and at least one noisy neighbor, without pretraining. It estimates a sparse residual after alignment. The residual corrects the registration error; its magnitude determines how much the denoiser learns from the neighbor at each pixel. On AAPM-Mayo and Piglet, transferring the fitted networks to successive targets gave the highest mean PSNR among the evaluated methods that used no clean training targets. On LIDC-IDRI, ADAPT fitted from scratch to each target gave higher mean PSNR than the competing clean-target-free methods at all three photon counts. After an initial fit at the center of an AAPM-Mayo scan, 32 updates per subsequent target took 0.47 seconds, $21.0\times$ faster than the fastest measured slice-wise test-time optimization baseline. Code will be released at this https URL.

---


### 152. [A Machine Learning Approach for GHI Bias Correction: Validation of Random Forest Performance Across Sub-Saharan Africa](https://arxiv.org/abs/2612.08729)

**<font color=#1a73e8>作者：</font>** Rogers Mukiibi, Jan Mikelson  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Sub-Saharan Africa (SSA) offers high potential for solar energy, but the scarcity of ground measurements of Global Horizontal Irradiance (GHI) results in an over-reliance on satellite-based GHI estimates. Such estimates have been shown to contain substantial bias, which significantly compromises PV project bankability. To address this challenge, we introduce a machine learning framework for GHI bias correction. The method uses a Random Forest model trained on ground measurements from 21 African sites. By integrating multi-scale satellite GHI estimates (NASA CERES, CAMS) alongside atmospheric and topographical variables (MERRA-2) as input features, the model directly predicts local GHI, effectively overriding the systematic biases of the raw satellite data. Validated on an independent network of 53 Ugandan stations, the bias-corrected GHI substantially outperforms uncorrected products. The model achieved an RMSE of $0.582\ \mathrm{kWh\,m^{-2}\,d^{-1}}$, compared with $0.713\ \mathrm{kWh\,m^{-2}\,d^{-1}}$ (NASA CERES), representing an 18.4\% error reduction. These results confirm that machine learning correction strengthens the reliability of satellite-based solar resource assessments in data-scarce regions.

---


### 153. [What Should We Generate for UAV Detection?](https://arxiv.org/abs/2612.08738)

**<font color=#1a73e8>作者：</font>** Mengzhe Shi, Yuran Wang, Wenxuan Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative augmentation expands the environmental coverage for small unmanned aerial vehicle (UAV) detection, but semantically distinct conditions can produce similar changes in detector features. We propose a detector-guided framework for selecting which adverse conditions to combine for training. A two-stage decoupled generation pipeline separates background editing from source-UAV integration, enabling annotation reuse and providing a shared target reference across conditions. A frozen detector trained on clean images measures paired changes in context features. Their similarities guide backward greedy selection through a coverage-redundancy objective. Experiments with five candidate conditions and two detector architectures show that selected two- to four-condition sets achieve higher external mean AP than on clean images and all condition sets, while exceeding the expected AP of uniform random selection at the same subset size. For selected three-condition sets, paired comparisons over 13 training seeds show significant gains over Full generation of 1.29 AP points for RT-DETRv2-S and 0.74 points for YOLO11m. The RT-DETRv2-S gain also remains significant against Full generation with a matched clean/generated sampling ratio.

---


### 154. [SDFleap: Neural SDF Just Needs a Good Start](https://arxiv.org/abs/2612.08739)

**<font color=#1a73e8>作者：</font>** Ilia Chelak, Yoichi Sato, Yasuyuki Matsushita  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sharp neural surface reconstruction need not require hours of optimization. We present SDFleap, which reconstructs detailed surfaces in minutes by separating coarse shape acquisition from photometric refinement. Rather than learning global shape from a generic initialization, we initialize a neural signed distance field (SDF) from coarse geometry predicted by a feedforward geometry model. However, directly fitting an SDF to depth-derived points can leave spurious surfaces and floaters. We instead fuse the predicted depths and carve observed free space to construct a watertight mesh, which provides a consistent inside-outside structure for SDF pretraining. On ten Skoltech3D objects with sharp surface detail, our method achieves a mean F1-score of 74.4%, outperforming Gaussian Wrapping and PGSR by 10.1 and 14.0 points, respectively.

---


### 155. [When Better Models Play Worse: Investigating Model Accuracy, Placement, and Search Effort in Competitive Pokémon Search Agents](https://arxiv.org/abs/2612.08749)

**<font color=#1a73e8>作者：</font>** S M Abdulla Al Mamun, Mohd. Ruhul Ameen, Akif Islam  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Search agents for timed games are often built by choosing components that look better in isolation: a model with higher held-out accuracy, a faster simulator that completes more iterations, or a solver that returns a tighter equilibrium. We test whether these proxies predict playing strength in a search agent for competitive Pokémon, a stochastic game with simultaneous moves and hidden team configurations. The agent maintains a belief over the opponent's hidden sets, searches a tree over public histories under a fixed time per move, and uses learned models as root prior, in-tree player model and leaf evaluator. Its per-tier versions reached the top 500 of seven Generation 9 singles ladders and sustained that level in three. Across 34 recorded model interventions and 8,458 completed controlled games, the clearest determinant of strength was where a model was used, not how accurate it was. The same behaviour model added 9.8 percentage points (pp) [+5.4, +14.1] as a root prior at unchanged search size and 3.8 pp [-0.6, +8.1] inside the tree. No same-role replacement selected by offline metrics produced a detectable gain; the largest such replacement lost 28.0 pp on replication, and a replay audit showed that most of its offline advantage came from information unavailable at decision time. A pre-specified budget experiment spanning 751 to 60,767 median iterations estimated +0.59 pp per doubling [-0.16, +1.34]. In doubles team preview, an exactly solved payoff matrix assigned identical values to different reserve choices. The evidence comes from one agent family and mostly one opponent family; it supports evaluating learned components in their deployed role, at the deployed budget, with decision-time information.

---


### 156. [Preconditioning and Momentum Are All You Need for High-dimensional Linear Regression](https://arxiv.org/abs/2612.08755)

**<font color=#1a73e8>作者：</font>** Haiyuan Wan, Cong Fang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> High-dimensional linear regression is a canonical model for studying streaming gradient-based algorithms and has attracted wide attention in recent years. Under the assumption that both the covariates and the target function admit standard power-law decays in the spectrum, it is known that Stochastic Gradient Descent (SGD) can achieve generalization under a wide range of settings even without an explicit regularizer. However, it remains largely open whether such gradient-based algorithms can achieve optimal generalization under all regimes. In this paper, we consider memory-constrained gradient-based algorithms. For an algorithm that requires storing $\mathcal{O}(m+1)$ vectors, we show that preconditioned momentum SGD achieves a convergence rate of $\widetilde{\mathcal{O}}(N^{-(b-1)/b}+N^{-(2a-1)(b-1)/a^2}(m+1)^{-(a-1)^2(b-1)/a^2})$, and when $m+1 \gtrsim N^{[(a^2/b-(2a-1))/(a-1)^2]_+}$, attains statistically optimal rates up to logarithmic factors, with $a>1$ and $b>1$ being the decay rates of the covariates and the target function, respectively. Our results provide a strong theoretical justification for the preconditioning technique commonly used in machine learning.

---


### 157. [Voxel Entropy for Efficient Individual Tree Stem Detection](https://arxiv.org/abs/2612.08757)

**<font color=#1a73e8>作者：</font>** Kasparas Karlauskas, Povilas Treigys  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Voxel Entropy measures how evenly points are distributed within discrete cubic volumes of 3D point clouds and, when applied to forest scans, provides a coarse-scale feature for distinguishing stem and crown regions. Its linear time complexity supports efficient processing of large point clouds. This study evaluates three applications of Voxel Entropy in Individual Tree Detection (ITD): pre-filtering crown points to reduce the computational load of neighbourhood-based methods; automatically identifying regions of interest for methods using narrow height bands; and stand-alone ITD using Voxel Entropy as the sole filtering feature before clustering. The proposed algorithm, VEstems-det, achieved F1-scores of 0.95--0.98 in the two ForestSemantic plots with moderate understorey vegetation (Plots 1 and 3) and on the benchmark dataset of Wan et al. (2021), decreasing to 0.81 in the more challenging ForestSemantic Plot 5. It remains competitive on dense, noisy Personal Laser Scanning (PLS) data from LAUTx and shows potential for applications in the sparse UAV-borne Laser Scanning (ULS) domain, based on a subset of FOR-instance with well-exposed stems. Performance is substantially lower in leaf-off conditions and where stems are obscured by branches or have multiple thick offshoots. VEstems-det also supports raw point clouds without ground classification or height normalization. Across 10 TLS plots, the median F1-score difference (normalized minus raw) was 0.02, ranging from -0.04 to 0.24.

---


### 158. [A Probabilistic Framework for Multimodal Open-Set Test-Time Adaptation](https://arxiv.org/abs/2612.08759)

**<font color=#1a73e8>作者：</font>** Dhanajit Brahma, Hongye Liu, Ricardo Henao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal open-set test-time adaptation must adapt to distribution shifts while detecting unknown classes. We propose PANDA (Probabilistic multimodAl opeN-set test-time aDaptAtion), a generalized-Bayes method that constrains adaptation through an approximation to the source posterior. PANDA estimates a diagonal Laplace approximation during a source-side warm-up phase and retains its coordinate-wise precision at the source-data scale. We assume that these statistics are available alongside the pretrained model, enabling source-free test-time adaptation (TTA). The resulting source-posterior anchor complements the multimodal adaptation objective and extends to other test-time adaptation methods. When source precision estimates are unavailable, an isotropic variant enables adaptation with a source anchor using only the pretrained checkpoint. Experiments on multimodal action recognition show that the source posterior is particularly useful over extended adaptation. Across four modality configurations on the Human-Animal-Cartoon (HAC) benchmark, PANDA improves the round-ten H-score over the matched unanchored control in three and performs comparably in the fourth. With video+flow, its mean is 51.88, compared with 50.23 without anchoring and 49.09 for the isotropic variant, with rankings that vary across seeds. On Kinetics-100-C, adding the source-posterior anchor to Tent improves the round-ten H-score from 11.52 to 14.24, while isotropic anchoring gives 5.57. Comparisons with established TTA methods and analyses of the posterior approximation show improvements over several long-term and continual streams, with rankings that depend on the objective and adaptation horizon.

---


### 159. [Computationally Efficient Reinforcement Learning under Linear Bellman Completeness](https://arxiv.org/abs/2612.08768)

**<font color=#1a73e8>作者：</font>** Chenglin Fan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Linear Bellman completeness ensures that reinforcement learning is statistically tractable, but computational efficiency under stochastic transitions and unrestricted finite action sets has remained an open problem. We give an online learning algorithm under a boundedness assumption on the linear representation. With high probability, the algorithm finds a near-optimal policy using a number of episodes polynomial in the horizon, feature dimension, coefficient bound, and inverse accuracy. The sample complexity is independent of the number of actions and is quadratic in inverse accuracy up to logarithmic factors. The arithmetic running time is polynomial in all relevant parameters, including the number of actions. Our approach constructs linear exploration rewards through approximate policy search and compensates for estimation errors without exponential growth across the horizon. The algorithm requires neither a generative model nor an optimal planning oracle.

---


### 160. [ConfAuto: Securing GUI Agent Interaction on Untrusted Mobile Hosts](https://arxiv.org/abs/2612.08779)

**<font color=#1a73e8>作者：</font>** Bo Yang, Jingzhou Zhu, Yuheng Jin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Mobile GUI agents automate existing applications, but a compromised host can silently inspect or manipulate the interaction on which GUI automation depends. We present ConfAuto, a system that protects full mobile GUI interaction with unmodified applications while enabling users to review and correct execution throughout automation. ConfAuto enforces a protection boundary built on Arm CCA Realms and derived from application dependencies and direct user interaction, covering the complete Android GUI environment and its exclusively assigned devices. The assigned GPU drives the display and accelerates protected on-device AI inference while applications remain visible and interactive during automation. However, assigning devices exclusively is not sufficient on a shared PCIe hierarchy, where configuration updates can still violate isolation across devices. We preserve this isolation in trusted firmware by validating how each update affects other devices and atomically committing accepted updates. Complex device management remains in the untrusted host, keeping the trusted computing base for this enforcement small. Our security analysis establishes the confidentiality and integrity of application state and GUI interaction against a compromised host and malicious Realms. We implement a QEMU prototype for security validation and a Raspberry Pi 5 prototype to evaluate end-to-end functionality and performance. Experiments show that ConfAuto enforces device isolation, preserves compatibility with unmodified applications, and incurs modest runtime overhead. Through enterprise workflow case studies, we demonstrate that ConfAuto enables end-to-end GUI automation using existing graphical interfaces and backends.

---


### 161. [TASC: Trajectory-Aware Spatiotemporally Coherent Scene Evolution in Plan-Conditioned Driving World Models](https://arxiv.org/abs/2612.08782)

**<font color=#1a73e8>作者：</font>** Tao An, Shuaiyan Liu, Wensheng Jin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unlike existing controllable video generation for autonomous driving, plan-conditioned driving world models must not only follow intended ego motion but also preserve the geometry and semantics of evolving scenes during generation. We revisit this problem in mainstream latent video diffusion frameworks and identify two limitations: sparse trajectory conditions are usually injected only as global controls, making it difficult to impose fine-grained motion constraints aligned with future frames; as future frames move farther from the initial observation during rollout, scene content is prone to deformation and drift under insufficient persistent appearance-structure constraints. To address this, we propose Time-Aligned Trajectory Conditioning, which encodes sparse future waypoints into dense per-frame motion tokens and injects them into temporal attention to strengthen frame-wise control of future scene evolution by the planned trajectory. We further propose Salient Scene Memory Evolution, which extracts compact memory slots for salient semantic-spatial patterns from conditioning-frame representations and evolves them recurrently under the same trajectory signal to improve scene-level temporal coherence. Experiments show that our method improves both video generation quality and adherence to planned ego trajectories. The TASC code is available at this https URL.

---


### 162. [PhotoKoopman-ODE: Photometrically Calibrated Dual-Scale 3D Gaussian World Models for Causal Future Forecasting](https://arxiv.org/abs/2612.08790)

**<font color=#1a73e8>作者：</font>** Ke Luo, Wei Zhai, Yang Cao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> To plan safely or manipulate moving objects, robots and embodied agents must anticipate how a 3D scene will evolve over the next few moments---predicting both where objects move and how they look from new viewpoints before those moments occur. Yet most dynamic 3D Gaussian Splatting (3DGS) models only interpolate between known frames; once forced to forecast unseen future motion without future images, existing predictors fail in opposite ways. Local neural ODEs amplify handheld camera jitter until objects tear apart, while linear extrapolators smooth away sharp limb turns or blow up under shiny reflections. We propose PhotoKoopman-ODE, which pairs a rendering-calibrated, eigenvalue-capped global Koopman branch (ModalPhotoCalib, with blur rollback and $|\lambda| \le \rho_{\max} < 1$) with a stabilized local neural ODE and a past-only adaptive gate (CausalPhotoGate). Across 22 scenes from four causal forecasting benchmarks ($t < 0.8 \to t \ge 0.8$), analytical 3D ground truth, and causal pose audits, PhotoKoopman-ODE leads D-NeRF (28.13 dB / 0.0322 LPIPS, +1.06 dB over ODE-GS, 22.3% lower Oracle-ref. 3D error) and HyperNeRF-VRIG (18.38 dB), prevents ODE-GS collapse on NeRF-DS (+2.20 dB) and HyperNeRF-Interp (+2.28 dB, best 0.296 LPIPS), and accelerates online inference by 4.12x (6.10x on broom2) by running the local ODE on only the top 10% active Gaussians.

---


### 163. [Beyond Missing Modalities: A Dynamic Target-Evidence Degradation Benchmark and Observability-Tempered State Innovation Diffusion for RGB-T Tracking](https://arxiv.org/abs/2612.08791)

**<font color=#1a73e8>作者：</font>** Shenghui Huang, Juanfeng Yang, Yuqi Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> RGB-thermal tracking benefits from complementary cross-modal cues, whereas recent modality-missing methods primarily address complete modality absence. In practice, however, modality availability does not guarantee usable target evidence, which may be degraded, stale, misleading, or effectively absent. We term this failure mode dynamic target-evidence degradation and introduce RGBT-TED, a benchmark that systematically varies affected modalities, degradation severity, and temporal lifecycle while preserving the original target trajectories and annotations. We cast tracking as partially observable state estimation and propose Observability-Tempered State Innovation Diffusion (OTSID). OTSID estimates token-wise observability from modality availability, repetition-based temporal validity, target relevance, and relative response reliability. It then selects the highest-observability tokens across modalities to derive an evidence representation and a scalar observation strength. Rather than diffusing the absolute state, OTSID diffuses the innovation relative to a temporal prediction and uses the estimated strength to temper the observation-conditioned correction. Experiments across Standard, graded degradation, hard modality missingness, and degradation lifecycles validate the proposed benchmark and framework.

---


### 164. [RAIL-GAD: Relation-Aware Inconsistency Learning for Cross-Domain Zero-Shot Node Anomaly Detection on Multiplex Graphs](https://arxiv.org/abs/2612.08801)

**<font color=#1a73e8>作者：</font>** Chundong Liang, Yongqi Huang, Dongxiao He 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multiplex graphs represent real-world systems in which nodes interact through multiple types of relations. Multiplex graph anomaly detection (MGAD) aims to identify nodes that exhibit anomalous behavior within individual relations or inconsistent behavior across relations, with important applications in financial fraud detection, cybersecurity, and other risk-sensitive domains. However, existing MGAD methods typically require retraining on each target graph, limiting their generalization to unseen domains. We argue that a generalizable MGAD model should learn a transferable criterion of relational consistency, both within individual relations and across relations. Based on this insight, we propose RAIL-GAD, a Relation-Aware Inconsistency Learning framework for cross-domain zero-shot node Anomaly Detection on multiplex Graphs. RAIL-GAD employs a complementary dual-expert architecture. The relation expert captures inconsistencies across relations for each node, while the neighborhood expert captures discrepancies between nodes and their neighborhoods within each relation. Moreover, a collaborative objective encourages the experts to specialize in different anomaly patterns, and their scores are combined for direct inference on unseen graphs without target-domain adaptation. Experiments on four multiplex graphs demonstrate that RAIL-GAD consistently outperforms existing baselines in zero-shot cross-domain settings. Further analyses validate the effectiveness of its inconsistency modeling and adaptive dual-expert integration.

---


### 165. [Fault Limits of Key-Bound Masked Publication for ML-DSA-44: Cross-ISA Counterexamples, Key Recovery, and a Hardened Release Decision](https://arxiv.org/abs/2612.08803)

**<font color=#1a73e8>作者：</font>** Georgios Feretzakis, Alexandros Papaspyridis  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> ML-DSA-44 implementations can write a candidate signature to a caller-visible buffer before local verification finishes. We compare direct publication, private staging and key-bound masked publication on emulated RV32IMC and Cortex-M3 binaries. A signature can pass public verification while its response is inconsistent with the signer's mask. Under predictable-seed faults in hedged signing, full recovery of the secret vector $s_1$ occurred in 800/800 trials across direct publication and private staging, and in 0/400 trials with key-bound masking. Separate tests nevertheless exposed complete candidates on all four tested binaries. We then evaluated two release decisions using private staging, a signer-side mask check and two fixed faulty candidates. With a single release comparison, 524,485 enumerated post-sign trials yielded 154 complete disclosures of the publicly valid, mask-inconsistent candidate and 10 of the invalid candidate. With a hardened release decision, none of 528,861 enumerated trials exposed a complete candidate, met the partial-exposure threshold or returned success. The hardening added 0.04-0.07 percentage points of guest-instruction overhead. Other buffer writes, corrupted lengths and halts still occurred. Lean 4 proofs cover stated arithmetic properties and a hand-transcribed model of the release decision. The experimental findings apply to the tested binaries under emulation.

---


### 166. [Effective Participation under Local Privacy in Federated Offline Reinforcement Learning](https://arxiv.org/abs/2612.08804)

**<font color=#1a73e8>作者：</font>** Haowen Lan, Nan Yang, Yanli Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Imagine several hospitals learning a treatment policy from their past patient cases. Although many hospitals may participate, only a few may have encountered the patient conditions and treatment choices that matter for the best policy. A federation can therefore appear large while providing little useful information. We show that this mismatch is a fundamental limit within the local-release model we study, rather than a weakness of a particular estimator: the nominal number of clients can substantially overstate the benefit of collaboration. We study this phenomenon in federated offline linear Markov decision processes under client-level local differential privacy. For client-level Gaussian releases of local sufficient statistics, we identify $M_{\rm eff}$, an occupancy-weighted notion of effective participation that captures how target-relevant coverage competes with accumulated local privacy noise, and that accommodates heterogeneous sample sizes and sensitivity radii. On aligned, sensitivity-matched rank-one instances it reduces to the participation proxy $M_U^\star$. More generally, a client contributes only through its coverage of directions that matter to the target policy. We establish privacy at the client level and a performance bound for finite samples under explicit conditions on coverage, spectrum, and sample size. On balanced two-feature instances with rank-one optimal occupancy, matching upper and lower bounds show that the limitation arises from the release model itself, rather than from a particular estimator. Further constructions clarify the roles of directional coverage and subspace dimension. Overall, under local privacy, useful participation is determined by where clients provide information, not simply by how many clients participate.

---


### 167. [Transforming Touchscreens into Blood Flow Cameras](https://arxiv.org/abs/2612.08807)

**<font color=#1a73e8>作者：</font>** Siqi Zhang, Anika Sharma, Mayank Goel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> HemoMap uniquely transforms commodity tablet touchscreens into blood flow cameras that image blood flow across the hand. It consists of two complementary sensing subsystems: (1) the capacitive touchscreen, which produces a spatiotemporal map of blood flow and pulse waveforms; and (2) the tablet's internal temperature sensors beneath the display, which reconstructs a regional thermal map of hand temperature reflecting slower changes in blood flow. Central to our thermal sensing approach is a thermal transfer function that analytically models how heat from the hand propagates through the display to the internal sensors, accounting for hand contact area and the tablet's initial temperature, which reflects ambient conditions and heat from running apps. Across 22 participants, our system detects reduced blood flow across fingers with an accuracy of 97%, and captures physiologically expected changes in response to arterial occlusion and temperature perturbation. Our reconstructed thermal maps achieve an area-weighted mean absolute error of 0.85C. Finally, our system estimates heart rate at a mean absolute error of 0.73 bpm, and reconstructs pulse morphology with a cross-user correlation of 0.9.

---


### 168. [PanoPact: Grounding Video World Models with Panoramic Memory](https://arxiv.org/abs/2612.08809)

**<font color=#1a73e8>作者：</font>** Victor Tipkemper, Nedko Savov, Luc Van Gool 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models generate realistic walkthrough videos of diverse scenes, given input images or videos. Where the new camera looks at space the input never observed, models invent content, and a model that invents it independently for every video shows a different scene each time. Memories such as point-cloud caches or retrieved frames address this by carrying generated content from one video to the next, but they hold only what earlier videos happened to pass. We instead propose PanoPact, which generates unobserved content once, before any new video, and stores it as panoramas. In a first stage, a video model turns one input video of an indoor scene into 360-degree panoramas along its camera path, which reproduce what the video observed and fill in the rest. In a second stage, a video model generates videos along new camera paths conditioned on these panoramas. On held-out houses, two videos that pass through the same unobserved space agree at 32.9 dB PSNR, against 19.4 dB for the most consistent existing method, and remain the most consistent when the trajectories are shifted by up to 50 cm (LPIPS 0.29 against 0.48). PanoPact thus acts as a persistent scene memory and allows the video world model to show the same scene along different trajectories, even in space the input video never observed. Project page: this https URL

---


### 169. [Structural Priors Enhance Gait Recognition with Large Vision Models](https://arxiv.org/abs/2612.08814)

**<font color=#1a73e8>作者：</font>** Shuaijun Jiang, Dingqiang Ye, Zirui Zhou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Gait recognition aims to identify individuals by their walking patterns and is particularly valuable in many long-range and low-resolution surveillance scenarios. Existing approaches generally fall into two paradigms. The first relies on explicit structural priors such as silhouettes, parsing maps, or skeletons, but requires external preprocessing networks to estimate these modalities, increasing inference complexity and propagating upstream errors. The second leverages large-scale pretrained vision models to directly learn gait representations from RGB videos; although efficient, these methods often lack gait-specific supervision, leading to appearance-dominated features and limited cross-domain generalization. To bridge this gap, we propose SupGait, a unified framework that injects structural gait priors into gait feature learning with large vision models. SupGait uses silhouette- and parsing-based supervision to steer representation learning toward gait-relevant structure while preserving appearance cues, yielding a single embedding that captures motion, shape, and semantics. At inference, SupGait requires only RGB inputs, without silhouette or parsing preprocessing. Extensive evaluations on CCPG, CCGR\_MINI, CASIA-B*, and SUSTech1K demonstrate that SupGait generally outperforms state-of-the-art methods in both in-domain and cross-domain settings, establishing a new benchmark for robust gait recognition in the era of large vision models. The Code is available at this https URL.

---


### 170. [Motion Streaming Needs Less History: A Future-Driven Model for Real-Time Responsive Human Motion and Interaction Generation](https://arxiv.org/abs/2612.08816)

**<font color=#1a73e8>作者：</font>** Yingzhao Jian, Yize Gu, Hehe Fan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Motion streaming enables arbitrary-length synthesis by repeatedly extending motion history or refining future predictions. Despite this flexibility, existing methods often struggle to balance responsiveness and generation quality. Longer generation windows delay responses to changing conditions, whereas shorter windows can destabilize streaming, leading to jerky motion and stagnation. We identify overreliance on motion history as the root cause of this instability. Our key insight is that streaming needs less history but more future. To this end, we propose FMS (Future-driven Motion Streaming), which explicitly models history and future guidance strengths, and modulates them through diffusion noise levels. Based on this design, we develop a future-driven test-time optimization strategy to optimize unexecuted future predictions for precise control. We further represent motion in absolute coordinates to enhance spatial interaction modeling. Together, these designs support high-fidelity, controllable motion across diverse interaction tasks. FMS reduces FID by 36.0% and sparse-keyframe control error by 73.0%, while remaining real-time responsive to changing conditions. FMS also reduces position error by 80.5% in human-scene interaction and improves text alignment by 10.4% in human-human interaction, respectively.

---


### 171. [Interpretable Multi-Modal 3D CAD Retrieval with Symmetric Chamfer Contour Reranking](https://arxiv.org/abs/2612.08818)

**<font color=#1a73e8>作者：</font>** Yongfeng Li, Haotian Zhu, Nuoqi Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Boundary representations (B-Reps) are the standard data structure in industrial CAD systems, yet retrieving similar STEP (.stp/.step) parts in manufacturing workflows remains difficult when black-box neural embeddings obscure geometric reasoning or rely on proprietary geometry kernels. We present a two-stage, open-source retrieval system built on Open CASCADE and FAISS. In Stage 1 (V0.1), each CAD solid is decomposed into three interpretable modalities: a 72-dimensional rotation- and scale-invariant shape distribution vector (D2, D1, A3, and PCA eigenvalues), a 32-dimensional B-Rep machining and topology vector (analytic face counts/areas, fillet tori, and inner cylindrical holes), and a dual-mode oriented bounding box (OBB) size comparator supporting both scale-invariant proportion matching and strict physical tolerances. In Stage 2 (V0.2), a contour reranker samples 128 surface points from the STL mesh of the top-N candidates, aligns pose via right-handed PCA, and refines scores using symmetric Chamfer distance. Across 50 benchmark queries under coarse category-proxy labels, expanding the library from 300 to 2,000 parts raises V0.1 Top-1 proxy accuracy from 0.82 to 0.98 and Top-5 from 0.98 to 1.00 with 9.11 ms mean latency. On the 561-part reproducibility artifact, balanced modality weighting raises Top-1 proxy accuracy to 0.86 (MRR@10 = 0.9045), strict +/-20% OBB filtering preserves 94% query coverage while cutting V0.2 latency by 40%, and B-Rep machining consistency reranking raises Top-5 proxy accuracy to 0.98 while cutting Top-5 inner-hole MAE by 62% without GPU inference. We further document an 8-query blind-annotation calibration protocol (L3-L0) for future human-judged nDCG@10 evaluation, providing a reproducible, commercial-friendly baseline for industrial CAD reuse.

---


### 172. [FinAl: Fine-grained Alignment for Detail-Preserving Medical Vision-Language Pretraining](https://arxiv.org/abs/2612.08819)

**<font color=#1a73e8>作者：</font>** Jongsu Youn, Dongyoung Lee, JaeHyeong Bae 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present FinAl, a medical vision-language pretraining (VLP) framework for preserving fine-grained clinical information such as disease severity. Hard one-hot image-report supervision does not explicitly encode graded relationships among clinically related non-paired samples. FinAl converts within-batch similarity rankings of structured radiology reports into soft targets for global image-text alignment, assigning graded target probabilities to non-paired samples without requiring severity annotations during pretraining. We combine this objective with local alignment and adapt the global prediction temperature according to disagreement between image-image and report-report similarity rankings. In zero-shot severity grading on EdemaSeverity and three CAD-Chest subsets, FinAl achieves the lowest mean absolute error and highest quadratic weighted kappa among the compared models. FinAl also shows gains in severity-aware retrieval and frozen-encoder linear probing while remaining competitive on category-level retrieval.

---


### 173. [Recovering Body-Specific Motion in Visual World Models of Cartoon Characters](https://arxiv.org/abs/2612.08822)

**<font color=#1a73e8>作者：</font>** Amarnath R  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Latent video world models predict future frames of animated characters. Two characters that look identical can still move differently, because their bodies have different dynamics profiles. For example, a stiff blob and its bouncy twin reach different heights under the same jump command. However, to our knowledge, the stage at which a world model loses such differences between twins has not been traced. A difference can be lost in the encoder, the predictor or the decoder, and silhouette IoU does not show which, because one shared prediction can overlap both twins. We investigated this by decoding true and predicted latents with the same decoder, which was trained only on true latents. We used ToonTwins, a benchmark of cartoon twins that differ only in their dynamics profiles, and animated animals from DeformingThings4D. On both datasets, decoded predicted latents recovered much less of the measured motion than decoded true latents. On ToonTwins, the twin differences were already smaller in the predicted latents before decoding. To reduce this loss, we added a profile-rank loss, which trains the model to rank each character from stiff to bouncy using a short summary of its body. It raised the recovered jump-height difference on ToonTwins from 27% to 51% of the true difference, without a reduction in silhouette IoU.

---


### 174. [TC-GEM: A Temperature-Concentration Conditioned Generative Model for Electrolyte Formulation Design](https://arxiv.org/abs/2612.08840)

**<font color=#1a73e8>作者：</font>** Boxuan Zhang, Shuwen Qi, Jiahui Shi 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Electrolytes critically determine ionic transport, electrochemical performance, and battery safety, making their rational design a key challenge for next-generation batteries. Although recent AI approaches have enabled inverse electrolyte design, existing liquid-electrolyte generators typically fix temperature and salt concentration or generate them as part of the output, rather than accepting them as continuous query conditions. This limits their applicability when target properties must be satisfied at unseen combinations within a continuous operating domain. To address this limitation, we present TC-GEM, a Temperature-Concentration Conditioned Generative Electrolyte Model for inverse electrolyte formulation design. Given a queried temperature and salt concentration together with five target properties, TC-GEM generates solvent-salt formulations tailored to the specified condition. TC-GEM combines Flow Matching with a condition-modulated residual velocity network, mixed timestep sampling, and endpoint property alignment. Experiments demonstrate that TC-GEM consistently outperforms generative baselines, reducing inverse-design error relative to the strongest baseline for each metric by 4.1-10.6% under densely supported conditions and 19.3-26.6% under held-out temperature-concentration conditions. Molecular dynamics simulations further show lower five-property target-matching errors than generative baselines, cross-condition reuse, and library retrieval. These results demonstrate that TC-GEM provides an accurate and extensible framework for electrolyte design across diverse operating conditions.

---


### 175. [TIDE: Trajectory-Informed Distillation with Hierarchical Multi-Scale Alignment for Electrolyte Property Prediction](https://arxiv.org/abs/2612.08844)

**<font color=#1a73e8>作者：</font>** Shuwen Qi, Boxuan Zhang, Jiahui Shi 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Accurate and efficient prediction of electrolyte properties is critical for accelerating electrolyte design, where candidate formulations must be screened across vast compositional spaces. Although existing learning-based methods have achieved promising results for several electrolyte properties, they remain less effective for transport-related properties, including viscosity, diffusion coefficient, and ionic conductivity. This limitation arises in part because most existing approaches rely predominantly on static formulation information and do not explicitly incorporate the microscopic dynamical processes underlying molecular and ionic transport. We propose TIDE, a trajectory-informed distillation framework that uses molecular dynamics trajectories as privileged supervision during training while requiring only static formulation inputs at inference time. This design transfers dynamic information into deployable property predictors without incurring simulation cost for new candidates. We further introduce TIDE-HMS, a hierarchical multi-scale framework that aligns atom, functional-group, molecule, and formulation-level trajectory targets with latent representations of matching granularity, reducing interference among heterogeneous dynamic signals. Through extensive experimental validation, TIDE consistently improves multiple static encoders across density, dielectric constant, viscosity, diffusion coefficient, and conductivity. TIDE-HMS achieves state-of-the-art performance, attaining a mean $R^2$ of 0.9923 and a mean MAPE of 3.12%, with an average $R^2$ improvement of 15.9% and a MAPE reduction of 43.6% over the best-performing baseline. Ablations further demonstrate the generality of trajectory-informed pretraining and the complementary benefits of multi-scale supervision, while continuous temperature-concentration evaluations reveal physically consistent transport trends.

---


### 176. [Information Bottleneck Encoded Bidirectional Latent World Model for Predictive Control](https://arxiv.org/abs/2612.08855)

**<font color=#1a73e8>作者：</font>** Xuemin Hu, Yinkui Liu, Lejun Xia 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model-based reinforcement learning (MBRL) leverages learned environment models to improve sample efficiency and control reliability, among which world models (WMs) have shown strong potential for complex continuous control. However, most existing WM-based methods rely on unidirectional future prediction, which suffers from error accumulation in long-horizon rollouts, and often encode redundant task-irrelevant information, leading to a degraded ability to resist input noise. In this paper, we propose an Information Bottleneck encoded Bidirectional Latent World Model (IBBL-WM), a unified latent world model framework that jointly couples value-guided representation compression and bidirectional latent regularization for predictive control. In this framework, We first design a value-guided information bottleneck learning method named information bottleneck encoder (IBE) for WMs, which retains the decision-relevant information of the input state while minimizing irrelevant information, thus improving noise robustness. To reduce prediction errors and improve control accuracy, we then construct a bidirectional latent world model (BLWM) and jointly optimize forward and backward prediction networks. Extensive experiments on the DMControl and CARLA benchmarks demonstrate that the proposed method consistently outperforms state-of-the-art MBRL approaches in terms of episode reward, success rate, safety-related metrics, etc., indicating more accurate and effective control.

---


### 177. [First-to-Repeat Sampling (F2R): Adaptive Majority Voting at a Fraction of the Cost](https://arxiv.org/abs/2612.08857)

**<font color=#1a73e8>作者：</font>** Bar Alon, Din Alon, Lior Wolf  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Majority voting, or self-consistency, samples N rollouts per question and returns the most frequent answer. The budget N is fixed in advance and paid in full on every question, including the many questions where the model returns the same answer again and again. We study first-to-repeat sampling (F2R): draw rollouts one at a time and stop the moment some answer appears twice, then return that answer. F2R needs no threshold, no confidence estimate and no training, and the question distribution sets the budget. Across 15 benchmarks spanning math competitions, knowledge, medicine, reasoning and vision, and 8 models from 4B to 120B parameters spanning four model families and three architectures, F2R stops after 2.64 rollouts and recovers 79.5% of majority voting's improvement over pass@1, at 4% of its cost. Majority voting given three rollouts, slightly more compute, captures only 48%, because F2R spends two rollouts on questions the model has already settled and three or more on questions it has not. We also analyse the rule exactly, which identifies when stopping this early is safe and when it is not, and extends to the family that stops at the m-th repeat: parity with 64-vote majority voting is reached at m=5, using 11% of its rollouts.

---


### 178. [PAIG-Net: A Physics-Audited Interpretable Graph Neural Network for Spatiotemporal Thermomechanical Field Prediction in LPBF-Related Laser Scanning](https://arxiv.org/abs/2612.08859)

**<font color=#1a73e8>作者：</font>** Chang Sun, Hou Yi Chia, Daijun Hu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence for smart manufacturing requires accurate and efficient process prediction, yet predictive accuracy alone does not establish which physical information is represented and used within neural surrogates. For laser scanning associated with laser powder bed fusion (LPBF), coordinated spatiotemporal thermomechanical field prediction and interpretation of learned physical representations remain challenging. In this work, a Physics-Audited Interpretable Graph Neural Network (PAIG-Net) is proposed to integrate physics-structured multi-field prediction with physically grounded interpretation of internal computation. By combining multiscale graph processing, time-dependent conditioning, thermal-mechanical coupling and deterministic constitutive closure, PAIG-Net predicts temperature rise, strain and stress fields at arbitrary query times without autoregressive rollout. Evaluation against finite-element simulations of multi-track laser scanning on bare 304 stainless steel substrates demonstrates high predictive accuracy across different process and geometric configurations, including when the model is queried directly at intermediate times not used for training supervision. Beyond predictive performance, a hierarchical physics-audit strategy combines input attribution, physical-state readouts, controlled internal interventions and representation exchanges to examine the organization and functional roles of physical information within the network. The audit distinguishes the accessibility of physical information from its functional use and reveals how the physical structure of predicted quantities is reflected in internal response transmission. These findings show that the roles of learned physical representations depend on their organization within the network and vary across predicted responses and process stages.

---


### 179. [Neural Null Spaces: From Local Jacobian Kernels to Classification](https://arxiv.org/abs/2612.08862)

**<font color=#1a73e8>作者：</font>** Shokorov Viacheslav, Egor Shvetsov, Aleksei Shestov 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This paper proposes a geometric formalism for analyzing how deep neural networks solve classification tasks through the structure of their null spaces. Using existing notions from nonlinear geometry and linearization, we make the null-space intuition precise by describing global invariance through the full preimage of a fixed output representation and its local structure through the kernel of the Jacobian matrix. On this basis, we formulate the hypothesis that a well-trained network not only separates classes but also transfers intra-class variations into its null spaces, thereby making the output invariant to inessential input changes. For ReLU networks, we show that within each activation cell the null space is affine and is determined by the kernel of the local linear operator. We also introduce the $\varepsilon$-tube as an approximate null space - a tool for analyzing and visualizing invariance zones in trained models. Finally, we discuss how depth, width, and architectural constraints influence null spaces and how these spaces connect to the geometry of the data manifold.

---


### 180. [CertDefect: Sharing Normal Images for Reliable Industrial Inspection](https://arxiv.org/abs/2612.08863)

**<font color=#1a73e8>作者：</font>** Jiahao Zhang, Xinling Wen, Yu Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A defect detector can learn a product's normal appearance from a few images. Deploying it across a factory still requires enough normal examples to set reliable alarm thresholds for every product. Dividing this collection into separate product references wastes most of the available images at each inspection and limits how many defects the system can detect. We introduce CertDefect, which lets every product use the entire normal collection. It samples products in the proportions specified by the production schedule and ranks each new part against the shared reference. We establish a finite-sample guarantee for the number of false alarms in a shift, including the confidence needed to reuse a reference across shifts. Our analysis proves that sharing can detect more defects than any way of dividing the same images into independent product references. It also determines how many images a factory needs to collect. Evaluations across published visual detectors show large recall gains with fewer calibration images. CertDefect turns the production schedule into a practical way to make existing defect detectors substantially more effective.

---


### 181. [LoopTransX: Lossless Acceleration of Looped Transformer Decoding on Mobile NPUs](https://arxiv.org/abs/2612.08874)

**<font color=#1a73e8>作者：</font>** Taehwan Park, Joonha Park, Jaeyun Shim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Looped Transformers reduce the memory required for model weights by repeatedly applying the same Transformer blocks, at the cost of increased decoding latency on mobile devices. Existing methods reduce this latency by drafting tokens for parallel verification, but sequential dependencies between draft tokens limit the parallel processing capacity of mobile neural processing units (NPUs). Moreover, executing these computations at different loop depths in a single NPU call incurs additional key-value (KV) cache access costs. To address this, we present LoopTransX, a system that losslessly accelerates Looped Transformer decoding on mobile NPUs by increasing parallelism while accounting for loop-specific execution costs. LoopTransX retrieves previously generated tokens and intermediate-loop predictions to draft multiple tokens without successive model predictions. It adaptively defers the remaining loops of confident tokens and computes them later at the same loop depth. We evaluate LoopTransX using three models across four benchmarks on two commodity smartphones. LoopTransX achieves overall speedups of 3.30-5.72x over vanilla autoregressive decoding and 2.22-3.88x over the strongest self-speculative decoding baselines while producing identical token sequences.

---


### 182. [Statistical Limits and Adaptive Estimation of pass@$N$](https://arxiv.org/abs/2612.08876)

**<font color=#1a73e8>作者：</font>** Jiahao Zhang, Xinling Wen, Yu Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Estimating pass@$N$, the chance of success within $N$ attempts, from shorter runs requires learning rare success from limited observations. We study success counts from repeated binary measurements on units with unknown success probabilities. Over unrestricted distributions of these probabilities, we characterize the smallest worst-case expected error jointly in horizon, depth, and unit count. Consistent estimation is possible exactly when the horizon grows more slowly than both squared depth and depth times the logarithm of the unit count. The first scale governs what the count distribution reveals; the second governs recovery from finitely many sampled counts. A polynomial count-score estimator attains this condition and matches population risk lower bounds in exponential order. The same consistency condition holds for fixed collections and adaptive sampling under unit and depth caps. For revisitable benchmarks, we give intervals valid throughout adaptive sampling and stopping and compare taskwise inference with direct scalar scoring. Known-parameter experiments examine the resource constraints and bias--variance tradeoff; model evaluations illustrate precision across task distributions.

---


### 183. [Event-driven state-adaptive spiking GNNs for sparse temporal graph forecasting](https://arxiv.org/abs/2612.08878)

**<font color=#1a73e8>作者：</font>** Zhizhong Tan, Haoran Luo, Ningning Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Empirical studies in asset pricing indicate that the impact of market events on asset prices propagates along the correlation structure in a discontinuous, pulse-like decaying manner, information intensity diminishes exponentially with graph distance, and the propagation speed shifts dynamically with market regimes. However, existing graph neural networks model information as continuous, smooth diffusion over graphs, which not only contradicts the above empirical regularities but also introduces redundant per-time-step updates during event-sparse intervals. This paper proposes the Event-driven Spiking Heterogeneous Graph Neural Network (ESHGNN), a framework for temporal graph modeling tasks involving multiple relation types and sparse event inputs, with asset pricing as the primary validation scenario. Specifically, the multiple inter-asset correlations are decomposed into three orthogonal dimensions, fundamentals, tail risk, and attention, whose dominance is adaptively modulated by macro-state-driven coordination weights. Node dynamics are constructed using leaky integrate-and-fire (LIF) neurons, where both the time constant and the firing threshold are sensitive to market volatility and exhibit an antagonistic synergy that maintains a bounded signal-to-noise ratio in high-volatility regimes. A state-adaptive graph convolution reweights node structural centrality via spike activation levels, enabling event-driven influence redistribution. Theoretical analysis establishes the model's permutation equivariance, bounded membrane potential, and exponential decay of information diffusion. In empirical evaluations covering complete bull-bear cycles of the CSI-300 and S&P-500, the proposed method achieves predictive accuracy and portfolio returns superior to baselines, with effective update steps accounting for only 18.7%.

---


### 184. [SMCF: Brain-Inspired Spiking Multi-Compartment Fusion for Multimodal Sentiment Analysis](https://arxiv.org/abs/2612.08880)

**<font color=#1a73e8>作者：</font>** JinHe Lai, Huamin Wang, Hangchi Shen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal Sentiment Analysis (MSA) demands sensitive discernment of subtle emotional expressions across linguistic, acoustic, and visual cues. While dense Artificial Neural Networks (ANNs) dominate MSA benchmarks, their steep computational overhead impedes deployment on energy-constrained edge devices. Spiking Neural Networks (SNNs) offer an event-driven paradigm, yet their affective computing applications remain largely confined to coarse discrete emotion classification. Porting SNNs to sentence-level continuous MSA regression exposes a severe bottleneck: Quantization-Amplified Modality Collapse. Under conventional single-path spiking fusion, dominant lexical representations rapidly saturate shared membrane potentials, quenching subtle acoustic and visual affective cues beneath discontinuous firing thresholds. To address this, we propose SMCF, a brain-inspired Spiking Multi-Compartment Fusion architecture within a hybrid spiking-dense framework. Drawing inductive bias from neocortical pyramidal neurons, SMCF physically routes linguistic, acoustic, and visual streams into segregated apical, basal, and somatic compartments for independent sub-threshold dendritic integration prior to joint somatic spike generation. We pair compartmental fusion with Temporal-Aware Alignment (TA-Align) to synchronize heterogeneous sequences onto unified spike steps and a lightweight continuous GRU state to mitigate temporal attenuation. Experiments on CMU-MOSI, CMU-MOSEI, and CH-SIMS show that SMCF achieves state-of-the-art fine-grained classification accuracy (50.45% Acc-7 on CMU-MOSI and 49.55% Acc-5 on CH-SIMS, with 5-seed averages of 49.48% and 47.48%) alongside competitive continuous regression performance, while requiring only 0.39 mJ in prediction-backend theoretical compute energy (1.15 mJ including memory access).

---


### 185. [Identity Leakage in EEG-BCI Command Streams and Causal On-Device Equalization](https://arxiv.org/abs/2612.08884)

**<font color=#1a73e8>作者：</font>** Dinanath Padhya  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Wearable electroencephalography (EEG) brain-computer interfaces (BCIs) that stream raw signals or learned features expose the wearer's biometric identity. When an actuator requires only discrete commands, on-device decoding can restrict transmission to a finite command or abstention symbol. This paper quantifies the identity leakage remaining in such command streams and introduces causal on-device rules to reduce it. Across three held-out motor-imagery datasets, command-only release preserves decoding accuracy while sharply reducing single-trial user identification (from 38.27% to 5.21% on 103 unseen subjects), and composes monotonically with any feature-level privacy defense. Across repeated trials, however, command streams accumulate identity: on a 62-subject dataset, 64 commands still identify 56.12% of wearers (8.1% chance), whereas true-cue streams remain at chance, isolating subject-specific decoder error as the source. Adding confidence-based abstention improves actuator safety, but a global threshold leaks identity through user-specific abstention rates, which we isolate via an exact Kullback-Leibler decomposition. We introduce two causal on-device rules requiring no labels, retraining, or side information: Abstention-Rate Equalization (ARE), which adapts one threshold per device, and Message-Distribution Equalization (MDE), which adapts one threshold per command to reach the closest feasible release distribution to a public target. In a pre-specified evaluation on the unseen 62-subject dataset, MDE lowers 64-command identification relative to ARE from 55.48% to 43.60% within the same session and from 30.65% to 23.78% across sessions separated by a median of 71 days, while further reducing false activations at the cost of higher abstention.

---


### 186. [A Sample Complexity Bound for Deep Neural Networks with Frobenius and Operator Norm Constraints](https://arxiv.org/abs/2612.08890)

**<font color=#1a73e8>作者：</font>** Ohad Shamir  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We prove a new size-independent Rademacher complexity bound (which implies sample complexity bounds) on the class of feedforward neural networks with Lipschitz activations, and weight matrices with bounded operator and Frobenius norms. For fixed operator norms, its dependence on the Frobenius norms scales as $\sum_{j}(b_jb_{j+1})^2$, where $b_j$ is a bound on the Frobenius norm of the matrix at layer $j$. Unlike existing bounds, it is simultaneously independent of the network width, has Frobenius-norm dependence that scales gracefully with the network depth, and applies to general Lipschitz coordinate-wise activations.

---


### 187. [A Cost-Neutral Bias--Variance Score for Certified Video Restoration](https://arxiv.org/abs/2612.08891)

**<font color=#1a73e8>作者：</font>** Yuhao Wang, Dongpo Yu, Tianjian Jiang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Flow-matching video restorers synthesize plausible frames, yet localized hallucinations require per-pixel reliability certificates. While multi-sample variance scores hit a structural ceiling---explaining only $14.7\%$ of squared null-space error on REDS $4\times$ and $37.3\%$ on synthetic data---extending finite-sample guarantees to generative video also demands multi-scale calibration under spatio-temporal dependence. We pair a two-split conformal prediction and conditionally-calibrated CRC framework over joint video--latent--probe tuples with $U_{\mathrm{BV}}$, a cost-neutral ($1\times$) bias--variance score that reuses the same $K=8$ flow draws and fits a non-negative ridge regressor exclusively on held-out validation data over seven ensemble and null-space-projected mean features, including a $7\times 7$ gradient envelope, to predict full-space pixel error. Across real-world degradations, $U_{\mathrm{BV}}$ outperforms score-free constant intervals at $\alpha=0.10$ across every spatial granularity, raises REDS $4\times$ mean per-tuple AUROC from $0.742$ to $0.804$, and lifts $2\%$ CRC acceptance from $0\%$ to $37.15\%$ on REDS $4\times$ and from $64.39\%$ to $71.75\%$ under blur. $U_{\mathrm{BV}}$-masked hybrid fusion certifies $91.4\%$ of pixels at a $5\%$ budget and improves LPIPS over JVP masking at matched acceptance, while temporal motion remains an open boundary ($0.494$ AUROC vs.\ $0.995$ on texture).

---


### 188. [Pair2Scene: Training-Free Composition of Diffusion Priors for Multi-Person Motion Synthesis](https://arxiv.org/abs/2612.08901)

**<font color=#1a73e8>作者：</font>** Hyunsoo Lee, Jonghyun Choi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating coordinated multi-person motion is challenging since data are scarce and each person may interact with several partners. A pretrained two-person motion diffusion model provides a strong coupled prior, but applying it independently across interaction pairs yields incompatible motions for shared people. We introduce Pair2Scene, a training-free framework for multi-person motion synthesis from pairwise interaction descriptions. Our method combines each person's motion predictions across interacting pairs and then re-evaluates each pair with the same model using the combined motions and the pair's interaction description. We also apply capsule-based collision avoidance and user-specified group layout control to limit body-part overlap and encourage cohesion within groups and separation between groups. Experiments on the InterHuman test set demonstrate strong performance in two-person motion generation using multiple pretrained models. Evaluations on 3- to 5-person interaction graphs demonstrate strong performance in terms of physical metrics and human evaluations, with low computational cost.

---


### 189. [What Matters in sEMG-to-Pose Decoding? An empirical Study via a Human-governed Recursive Self-Improvement Harness](https://arxiv.org/abs/2612.08903)

**<font color=#1a73e8>作者：</font>** Zhaorong Wang, Yifeng Zhang, Xiaoyu Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Decoding 3D hand pose from wrist surface electromyography (sEMG) complements vision- and glove-based tracking in unconstrained environments for dexterous robotics and mixed reality, yet stateless regression over independent 5-second windows without initial pose anchors remains challenging across unseen users and gestures. To map this design space, we ran 2278 controlled experiments ($\approx 6038$ GPU-hours) on Track 4 of the NeurIPS 2026 EEG/EMG Foundation Challenge using a human-governed recursive self-improvement (RSI) harness. We identify five accuracy drivers: (1) prioritizing unique user breadth, multi-source diversity, and small ($\pm 1$) circular electrode rolls over window repetition; (2) pretraining on discrete local spectral prototypes over continuous envelopes or cross-modal foundation models; (3) scaling backbone width proportionally while integrating circular electrode topology and spatial covariance as active main-path or post-projection features ($>5\%$ RMS); (4) combining user-excluded out-of-fold distillation for single-model generalization with ground-truth-only diversity for ensembles; and (5) aggregating heterogeneous models via per-coordinate trimmed averaging under pooled, per-user, and per-stage guardrails. Combining these recipes yields ENS12, a 12-network, 732.12M-parameter ensemble reaching $9.098^\circ$ pooled Val-User$^*$ MAE and $14.42^\circ$ subject-averaged MAE (30/162) on the private Sealed test set. Orthogonal error decomposition shows window-level pose offsets account for 65.01% of MSE, while a 14/15 user overlap in Val-User$^*$ explains the $+5.32^\circ$ local-to-sealed gap---pointing to two priorities for future sEMG decoding: overcoming the stateless offset ceiling via lightweight calibration or stateful context, and enforcing strictly user- and stage-disjoint holdouts under automated exploration.

---


### 190. [SAMTeacher: Student-Conditioned Online Pseudo-Label Regeneration for Weakly Supervised Camouflaged Object Detection](https://arxiv.org/abs/2612.08905)

**<font color=#1a73e8>作者：</font>** Xinglin Han, Qing Zhang, Luyang Tian 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Weakly supervised camouflaged object detection (WSCOD) reduces reliance on dense masks, but point, box, and scribble annotations do not provide both complete object extents and precise boundaries. The Segment Anything Model (SAM) can convert prompts derived from these annotations into dense masks, yet the domain gap with camouflage scenes may make masks generated solely from annotation-derived prompts unreliable. Offline SAM-assisted WSCOD methods generate pseudo-labels before detector training and keep them fixed, leaving the evolving detector's COD-specific spatial evidence unused. Although this evidence could help condition subsequent pseudo-label generation, the student predictions encoding it may contain segmentation errors and are therefore unreliable as direct training targets. We therefore propose SAMTeacher, an online framework centered on Student-Conditioned Online Pseudo-Label Regeneration (SCPR). After a warm-up using only annotation-derived prompts, each iteration first obtains the student logits. A detached copy of these logits is then passed to the frozen SAM as a mask prompt, together with the annotation-derived prompt. The resulting pseudo-label supervises the original logits from the same forward pass, so the student prediction conditions supervision without serving directly as its own target. PEG distills SAM's image embedding into student features, AFE refines uncertainty-aware decoding, and ADVL regularizes the shared student through a PEG-bypassed auxiliary view. SAM and the auxiliary view are removed at inference. Experiments on three WSCOD benchmarks demonstrate strong performance under point, box, and scribble supervision.

---


### 191. [MaskTag: A Self-Referenced Passive Interface for Respiratory Humidity Tracking on Face-Mask Valves under Dynamic Wear](https://arxiv.org/abs/2612.08917)

**<font color=#1a73e8>作者：</font>** Yongzhi Huang, Jiayi Zhao, Wenyu Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Passive respiratory humidity sensing on a moving face is difficult because body loading, pose, polarization mismatch, and multipath can change the wireless link more than humidity does. We present MaskTag, a compact passive tag that integrates sensing and communication within a face-mask valve and tracks respiratory relative humidity (RH) at meter scale. MaskTag encodes RH in the spectral spacing between an exposed sensing resonance and a sealed reference, separating humidity from common link drift. A laser-patterned, stabilized PEDOT:PSS film supports breath-scale response and recovery. A non-contact capacitance-resistance-capacitance coupling path converts the film's resistance changes into shifts of the sensing resonance. A wide-angle ring-slot aperture helps preserve readability during motion, while MirrorSplit wearer identity encoding separates concurrent wearers in the same bandwidth. MaskTag exhibits a near-linear RH response (R-squared = 0.98). Using a software-defined radio reader in the 5 GHz Wi-Fi band, MaskTag tracked respiratory humidity in 15 participants during three-hour continuous-wear sessions. The median participant-level mean absolute error was 0.67 percentage points RH and the median Pearson correlation was 0.994. Nearly nine-hour cyclic-humidity tests at three checkpoints over 15 days yielded a pooled mean absolute error of 1.03 percentage points RH without special storage handling. The results establish a passive sensing and communication interface for respiratory humidity tracking during dynamic wear.

---


### 192. [SovereignSteps: Provider-Updatable Business Processes in Mobile Identity Wallets](https://arxiv.org/abs/2612.08920)

**<font color=#1a73e8>作者：</font>** Patrick Herbke, Wolf Rieder, Sid Lamichhane 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Mobile identity wallets let users present credentials, make payments, and receive access keys. Service providers change the order and conditions of these operations as requirements evolve. Embedding process logic in wallet software couples changes to wallet releases. Downloaded logic must not bypass wallet policy or holder authorization. We present SovereignSteps, which compiles restricted process models into signed packages executed in the end user's wallet. At admission, the wallet authenticates each package, permits only operations granted to its publisher, and checks control flow, expiry, and version. We evaluated hotel check-in and checkout. The validator rejected 22 targeted mutations testing authentication, permissions, structure, and lifecycle checks. The compiler rejected 19 unsupported models. Processing a scripted outcome, including revalidation and storage, took a median of 0.5 ms on an iPhone 13 Pro. Moving remote credential presentation ahead of the local reservation check meant the wallet could no longer deny check-in offline. Under the existing grant, the wallet admitted 13 of 15 updates across seven of eight change classes. SovereignSteps let the hotel change credential requirements and reorder permitted operations while keeping the same wallet version.

---


### 193. [When Models Fail Together: Measuring Cross-Model Failure Universality in Image Classification](https://arxiv.org/abs/2612.08927)

**<font color=#1a73e8>作者：</font>** Sarthak Chauhan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image classifiers with similar accuracy can make the same mistakes or different ones, and an accuracy table cannot tell which. We study failure universality: the fraction of images that every model in a suite misclassifies. Across twelve ImageNet classifiers, 6.91% of validation images (3,456) are misclassified by all twelve. Even after conditioning on each class's difficulty, this is about 270x more than independence predicts (the enrichment grows with suite size, from 2.4x for pairs), and the excess persists across 45 ImageNet-C conditions on a matched seven-model suite. The tail is not recovered by ensembling (1 of 3,456 at top-1), and a blind two-annotator audit with a control sample finds label-space ambiguity in 56.7% of universal failures versus 34.0% of ordinary errors.

---


### 194. [VisNet: Projective Geometry-View Fusion for Point Cloud Visibility](https://arxiv.org/abs/2612.08944)

**<font color=#1a73e8>作者：</font>** Leiheng Qin, Wanqiu Lei, Adrian Garcia 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Per-point visibility prediction from raw point clouds requires reasoning about both 3D geometry and view-dependent occlusion. Existing learning-based approaches primarily infer visibility from geometric representations conditioned on viewing direction, without explicitly modeling occlusion interactions between points that become locally coupled after projection into the view plane. We introduce projective geometry-view fusion, which combines 3D geometric context with explicit occlusion reasoning over projected point neighborhoods. VisNet implements this idea by constructing a view-dependent graph over projected neighborhoods and reasoning about possible occlusion through local message passing. The resulting view-specific representations are then fused with 3D geometric features through cross-cue interactions and neighborhood-level information exchange on the same projected graph. VisNet achieves state-of-the-art performance on sparse, noisy, and out-of-distribution point clouds, improving accuracy by 1.4-3.4% and mIoU by 3.0-6.9% over prior methods across 1k-32k inputs.

---


### 195. [SplatStamp: Multi-View Visible Watermarking for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.08949)

**<font color=#1a73e8>作者：</font>** Jiamin Yao, Yang Chen, Yi Yu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Adding a source watermark as an image overlay is straightforward, but the overlay is not automatically carried over when the underlying 3D asset is shared and rendered outside original pipelines. This motivates incorporating the watermarking process into the 3D representation itself, yet keeping it legible across views while preserving the surrounding scene appearance remains challenging. When introduced through sparse reconstruction inputs, its visual form may become distorted or indistinct in novel views, while enhancing its visibility can introduce artifacts into the surrounding scene. We introduce SplatStamp, a test-time framework that embeds source watermarks as letter-based stamps in Gaussian representations produced by frozen feed-forward 3D Gaussian Splatting (3DGS) models. Our method optimizes bounded perturbations to sparse input images without updating the reconstruction model. We construct supervision targets by compositing the desired stamp onto original renderings and develop a region-aware marking objective to balance stamp reproduction and scene fidelity. Joint optimization across views encourages the stamp to remain recognizable while limiting changes to the surrounding scene. Experimental results on RealEstate10K and ACID datasets show readable stamps across various views and marking locations, with preserved appearance.

---


### 196. [GlanceAttn: Glance-Compensated Sparse Attention for Fast and Accurate Video Diffusion](https://arxiv.org/abs/2612.08952)

**<font color=#1a73e8>作者：</font>** Enhuai Liu, Yunke Wang, Chuyang Zhou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Full 3D self-attention over tens of thousands of tokens consumes more than half of inference time in Video Diffusion Transformers (DiTs). Training-free sparse attention computes exact attention only on important token pairs, but existing methods trade quality for speed. Fixed-size blocks run fast on GPUs yet drop skipped blocks or summarize them by unweighted means, while online clustering approximates skipped tokens accurately at a runtime cost that erodes the speedup. We observe that mean compensation is a first-order expansion of each skipped block's log-partition function around the zero query, where every token in the block receives equal weight, so accuracy hinges on how close the expansion point is to the queries it serves. GlanceAttn (Glance-Compensated Sparse Attention) keeps fixed-size blocks but expands around a nearby query instead. Adjacent query blocks share one group query that glances at each skipped block through a single exact softmax at under 0.3% of dense FLOPs, pooling it into a Virtual KV whose log-weight is exact at the group query and adapts linearly to each query in the group. Virtual KVs join the selected blocks in one online softmax pass, and an offline solver fixes the density of every denoising step, layer, and head so that each sparse layer runs as a static CUDA Graph. Across six video DiTs spanning diverse backbones, model scales, and step counts, GlanceAttn delivers up to $2.51\times$ speedup, improves PSNR by 3.6-8.4 dB over fixed-block baselines, and runs 19%-56% faster than the clustering-based SVG-EAR at higher PSNR.

---


### 197. [Distortion-Aware Inversion for Training-Free High-Resolution Editing](https://arxiv.org/abs/2612.08955)

**<font color=#1a73e8>作者：</font>** Xin Zhang, Yujiao Yang, Linghao Shen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing image editors struggle to scale to high resolutions due to training-resolution constraints and computational costs. A natural solution is to perform semantic editing at low resolution (LR) and subsequently reconstruct the details at high resolution (HR). However, LR editing not only loses fine-grained details through downsampling, but also introduces editor-induced distortions that alter the source appearance. We observe that these distortions can be approximated by applying a no-op instruction with the same editor. Based on this insight, we propose an inversion-based, training-free framework for high-resolution image editing. We first perform distortion-aware inversion of the HR source using the distorted LR, obtaining a starting state that captures source details under the editor-induced distortion. We further refine the inversion state through line-search-based tuning, as better HR reference reconstruction leads to improved HR editing quality. The optimized state is then combined with the LR editing result by PiD to produce the final HR edit. Our framework requires neither parameter updates nor editor-specific high-resolution training and improves HR reconstruction fidelity.

---


### 198. [METIS: What Isolates IoT Heartbeats Does Not Classify User Events](https://arxiv.org/abs/2612.08957)

**<font color=#1a73e8>作者：</font>** Nazmus Sakib Akash, Ioanis Nikolaidis, Israat Haque  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Internet-of-Things (IoT) devices are now common, yet extremely heterogeneous. Despite their heterogeneity, similarities are expected in their traffic patterns given the limited resources of IoT platforms, their simplicity, and the similar user experience they provide. Given, the well--known potential of using traffic fingerprinting to infer user activity from traffic features, the question is warranted as to which features are important for which devices and whether there are commonalities among devices of the same type. We introduce a methodical explainability-based analysis of traffic features to determine features important for downstream classification tasks that use traffic fingerprints. We address both the coarse classification (that separates the continuous ``background''/periodic traffic from user-event based traffic), as well as the more fine-grained separation of specific user activity events. Among our findings, notable is the demonstration that features that provide the best coarse (periodic vs. events) classification are oftentimes different from those that provide the best downstream fine-grained event classification. Additionally, timing-related features did not appear to be important overall.

---


### 199. [Prompt, Prove, Patch: The Neuro-Symbolic Loop for General Policy Synthesis](https://arxiv.org/abs/2612.08961)

**<font color=#1a73e8>作者：</font>** Dominik Drexler, Markus Fritzsche, Farid Musayev 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generalized planning seeks a general policy that solves every solvable task in a problem class. Existing learning methods typically assume a fixed set of training tasks. Constructing this set by hand can be time-consuming because it must expose the range of situations relevant to a general policy. We present a counterexample-guided method that adaptively constructs the training set using a generator agent and an adversarial agent. For each domain, a parameterized task generator defines the space of tasks considered. The generator agent proposes task-independent policies expressed as rules over description-logic features, while the adversarial agent searches generator parameters and random seeds for solvable tasks on which the current policy fails. Symbolic planning and verification tools confirm solvability and policy failure before adding a task to the training set. Policy evaluation uses an execution check followed by exhaustive exploration of the policy-induced state space. Failures are returned as unhandled states or non-goal cycles and used to revise the policy. Synthesis terminates when bounded counterexample search finds no additional solvable task on which the policy fails, providing an explicit stopping condition but not a proof over the full problem class. Across fifteen classical planning domains, the learned policies use relational features beyond the reach of practical bounded feature enumeration. Exhaustive verification proves that the policy solves every training task for which verification terminates; the remaining cases are reported as resource-limited. The policies execute successfully on all 1,500 larger held-out tasks.

---


### 200. [Mathematically Guaranteed Multi-Property Inverse Molecular Design via Shared Representation and Mixed-Integer Linear Programming](https://arxiv.org/abs/2612.08984)

**<font color=#1a73e8>作者：</font>** Raveena Rai, Naveed Ahmed Azam, Jianshen Zhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Computational molecular design often requires candidate compounds to satisfy multiple molecular properties simultaneously, making multi-property inverse design an important but still under-explored problem. The few existing multi-property approaches are largely heuristic or generative and therefore do not provide mathematical guarantees of the optimality and exactness of the inferred compounds under the prescribed constraints and the learned model. In this work, we propose a framework for simultaneous multi-property inverse molecular design that exploits the shared structural information of multiple molecular properties. The framework represents the target properties through a compact set of shared graph-theoretic descriptors and uses a single multi-output artificial neural network (ANN) for joint property prediction. The trained predictor is then embedded into a single mixed-integer linear programming (MILP) formulation to infer molecular graphs satisfying multiple target-property constraints with guaranteed optimality and exactness under the learned model. On 10,000 QM9 molecules spanning 17 properties and 157 property combinations of size up to 15, the approach yields compact shared representations of 15--50 descriptors and multi-output ANNs with an average coefficient of determination of 0.9172, close to 0.9404 obtained by independently trained single-property models. The MILP inverse-design formulation inferred molecular graphs satisfying the prescribed constraints for up to 15 target properties, with stable formulation size and practical computation times. These findings show that compact shared representations enable mathematically guaranteed inverse molecular design with multiple properties under the learned model, offering a practical route toward constraint-driven multi-property molecular design.

---


> [!TIP]
> 当前位于：**151-200**（第 4/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
