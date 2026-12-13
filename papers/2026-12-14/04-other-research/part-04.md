# 📦 其他研究 | 2026年12月14日

> 本类共 **262** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-262](./part-06.md)

---

### 151. [Actions Have Consequences: Policy Causality in MDPs](https://arxiv.org/abs/2612.16628)

**<font color=#1a73e8>作者：</font>** Linus Heck, Kenneth Rogale, Arshia Rafieioskouei 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Markov decision processes (MDPs) are typically solved by computing a complete policy that assigns an action to every state. We introduce policy causes: partial policies that fix actions only where necessary and sufficient to guarantee a specification, such as a reachability probability or expected reward threshold. Policy causes are defined via a variant of Halpern-Pearl actual causality, giving a principled account of which decisions are jointly critical for satisfying a specification and which are not. We show that finding a cardinality-minimal policy cause is NP-complete and provide two algorithms to compute one: a mixed-integer linear program that finds a globally smallest cause, and an anytime algorithm that samples satisfying policies and shrinks them via QuickXPlain, maintaining a running best guess. Our experiments on diverse benchmarks from the literature, including models with millions of states, demonstrate two key messages: (1) policy causes can provide concise explications of key decisions in these MDPs, and (2) policy causes can be efficiently computed using our novel algorithms.

---


### 152. [Media Bias Across (European) Online News: A Large-Scale Automated Analysis](https://arxiv.org/abs/2612.16636)

**<font color=#1a73e8>作者：</font>** Tim Menzner, Jochen L. Leidner  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> How biased is the European online media landscape? Inspired by Ye and Skiena (2019), we assess media bias across news outlets, moving beyond the analysis of individual documents or news portals. We seeded a focused Web crawl with more than 1,600 European news URLs and collected portal snapshots from 64 prominent English- and German- language news outlets over several weeks. After content extraction and quality filtering, we applied a multilingual XLM-RoBERTa model to detect biased sentences, estimate their strength, and classify them into fine-grained news bias types. Bias scores, type profiles, and covered topics varied substantially across outlets. Privately owned tabloids and explicitly political publications were prominent among the highest-scoring outlets, whereas several established public-service outlets appeared among the lowest-scoring ones. At the aggregate level, however, public media did not differ significantly from other outlets in the full-article corpus, while their portal scores were lower. Topics associated with political parties and elections exhibited particularly high bias scores. Word Choice, Unsubstantiated Claims, and Opinionated Bias were among the most frequent fine-grained news bias types. To our knowledge, this is the first large-scale automated study to jointly examine sentence-level bias across European online news articles and the content prominently presented on news portals.

---


### 153. [OT-Steering: Inference-time Scaling and Steering of Diffusion Models Via Optimal Transport](https://arxiv.org/abs/2612.16641)

**<font color=#1a73e8>作者：</font>** Qichao Wang, Shizhuo Cheng, Junyi Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Particle-based inference-time steering improves diffusion generation by reallocating computation according to intermediate rewards, but typically overlooks inter-particle geometry. Reward-driven replacement can therefore discard promising particles whose potential is not yet reflected in their scores. Our insight is to formulate steering as transport from the current particle distribution to a reward-tilted target distribution. Accordingly, we propose OT-steering, which uses optimal transport to approach the reward-tilted distribution while controlling geometric cost. The resulting transport plan provides particle-specific conditional distributions for two steering mechanisms. Discrete Transport Steering (DTS) realizes transport through resampling or greedy selection based on these conditional distributions, jointly accounting for rewards and geometry. Its constrained variant incorporates capacity and coverage constraints, offering a flexible design space for diversity and stability. To extend the framework to flow matching models with deterministic sampling, Barycentric Transport Steering (BTS) constructs barycenters as conditional expectations under the transport plan, enabling directed exploration while retaining the highest-reward particle. Experiments on SDXL, SD3.5, FLUX.1, and FLUX.2 demonstrate further improvements in generation quality, highlighting the value of particle geometry for inference-time scaling.

---


### 154. [Training-Free Agent-Object Interaction Video Generation via Target Grounding and Frequency-Selective Guidance](https://arxiv.org/abs/2612.16660)

**<font color=#1a73e8>作者：</font>** Jaehyun Lee, Nojun Kwak  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in Image-to-Video (I2V) models have expanded their applicability beyond general video generation, including agent-object interactions directly from a single image. Using learned motion priors, these models can infer how an embodied agent approaches and manipulates a target object without predefined trajectories. However, general I2V models struggle to identify a specific target instance from text alone. To address this, recent target-aware methods rely on costly fine-tuning on curated datasets, yet they mainly focus on locating the target and still often fail to complete the prompted actions. To bridge this gap without costly model retraining, we propose a training-free framework that guides a frozen pretrained I2V model at inference time. Specifically, we introduce Attention-Mass Guidance (AMG) to optimize early video latents and locate the intended object, while Blended Low-Pass Guidance (BLG) improves interaction motion through selective frequency blending. Extensive experiments demonstrate that our method outperforms the training-based baseline in sustained contact and manipulation while maintaining strong temporal consistency and visual quality.

---


### 155. [Better at Tasks, Better at Self-Improvement? Controlling Collateral Regressions in Recursive Self-Improvement via Error Books](https://arxiv.org/abs/2612.16674)

**<font color=#1a73e8>作者：</font>** Yizhuo Li, Hongliang Sun, Bolin Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recursive Self-Improvement (RSI) seeks agents that rewrite their own code so that task gains strengthen future self-improvement. Standard evaluations track final task accuracy alone, leaving open whether an improved agent becomes better at improving itself. Auditing HyperAgents (DGM-H) on IMO-GradingBench under same-start controls exposes an asymmetric two-channel failure: the evolved meta-agent raises targeting (93.3% vs. 29.2%) and newly solved items (16.3% vs. 10.5%, p < 0.0001), yet leaves collateral regressions uncontrolled (17.8% vs. 20.1%, above the 13.0% self-noise), causing negative held-out net change. We introduce ErrorBook-RSI, which compiles parent-candidate differences into a two-ledger Error Book separating regressions to fix from gains to keep, runs one surgical repair, and applies a noise-calibrated gate. At the task level (EB-Task), it beats greedy selection on IMO-GradingBench (8 wins, 2 ties, 0 losses; +3.6 pp, p = 0.0039) and cuts regressions by 4.0 pp across three Peer Review generations (p = 0.0039), reaching 64.1% and 77.5% blind accuracy on $M_T$. Applied recursively to evolve domain-agnostic improvers (EB-Meta) solely on Peer Review under a locked budget, it cuts excess loss by nearly 90% vs. $M_0$ on unseen Peer Review parents and transfers zero-shot to IMO-GradingBench (56.7% accuracy, -1.4 pp excess loss). Code is available at this https URL.

---


### 156. [A General Framework for Premise-Centric Evaluation of Argument Strength](https://arxiv.org/abs/2612.16678)

**<font color=#1a73e8>作者：</font>** Leila Amgoud  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Existing semantics for weighted argumentation aggregate premise weights into a single argument weight and translate premise-level attacks into attacks between arguments. Consequently, attack effects are propagated at the argument level, obscuring the role of aggregation operators and potentially producing evaluations that fail to reflect the actual strengths of individual premises.
To overcome these limitations, we introduce \emph{premise-centric argumentation frameworks}, which treat premises as first-class entities and explicitly represent attacks against them. We establish a premise-centric evaluation process in which premises are first evaluated according to the attacks they receive, and argument strengths are then derived by aggregating the strengths of their premises. We identify a set of principles that gradual semantics in this framework should satisfy and develop a general family of semantics that meets them. Finally, we present three representative instances of this family and establish computational complexity result for evaluating both premises and arguments.

---


### 157. [Accurate but Not Always Reliable: Auditing Calibration and Interpretability of Federated Gastrointestinal Endoscopy Classifiers under Client Heterogeneity](https://arxiv.org/abs/2612.16679)

**<font color=#1a73e8>作者：</font>** Muhammad Danial Ahmad Qureshi, Yasir Mahmood, Syed Farooq Ali 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Federated learning lets hospitals train gastrointestinal (GI) endoscopy classifiers without pooling images, and such models are routinely reported as both accurate and well-calibrated. We show that this reassurance is conditional: the standard evaluation, on identically distributed (IID) clients, overstates how reliable these models remain once clients differ, as they do in any real multi-institutional setting. Using a combined Kvasir set of 4,000 images across eight classes, we benchmark ten models under a single Federated Averaging protocol and audit the strongest, a fine-tuned federated ConvNeXt-Tiny, not only for accuracy but for calibration and explanation faithfulness. Under balanced IID clients the framework is trustworthy on every axis: it reaches 94.17% accuracy and a 0.996 macro AUC at an expected calibration error (ECE) of 0.007; a controlled comparison shows federated-IID training is statistically indistinguishable from centralized training (McNemar, not significant); and Grad-CAM, LIME, and SHAP agree that predictions rest on clinically meaningful mucosal and lesion regions. Under a realistic non-IID partition, however, reliability degrades faster than headline accuracy implies: for the same backbone, accuracy falls to 84.0% while ECE rises roughly four-fold (0.014 to 0.063), so the model becomes not merely less accurate but overconfident -- precisely the failure that undermines its intended use as a triage-ready second reader. We argue that calibration and interpretability, measured under heterogeneity rather than assumed from IID splits, should be reporting standards for federated clinical imaging.

---


### 158. [Multi-physics-informed neural networks enable reliable hydrogen-flow prediction in proton exchange membrane water electrolysis](https://arxiv.org/abs/2612.16685)

**<font color=#1a73e8>作者：</font>** Mohammad Abdul Baseer, Alex Alisson Bandeira Santos, Prashant Kumar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Green hydrogen (GH2) production through proton exchange membrane water electrolysis (PEMWE) is important for low-carbon energy systems, yet accurate hydrogen (H2) output prediction remains challenging across diverse operating conditions and cell configurations. Conventional data-driven neural networks learn nonlinear relationships but do not explicitly incorporate the electrochemical principles governing H2 generation. This study develops a multi-physics-informed neural network (Multi-PINN) framework for H2-flow prediction using an experimentally derived PEMWE dataset. Two physics-guided targets are incorporated during training: H2 production estimated using Faraday's law from direct current and from current density and electrode area. The framework employs multilayer perceptron (MLP) and one-dimensional convolutional neural network (1DCNN) architectures. Reliability is evaluated using independent testing, 5-fold cross-validation, residual and error-distribution analysis, non-parametric statistical tests, bootstrap 95% confidence intervals, inference-time assessment and SHapley Additive exPlanations (SHAP). The 1DCNN-Multi-PINN achieves stronger overall regression performance, with an R2 of 0.99751, MSE of 1152.678, NMSE of 0.00248 and Pearson correlation of 0.99876, while the MLP-Multi-PINN achieves a lower MAE of 8.29369. Cross-validation demonstrates stable predictive behaviour across training-validation partitions. Both models retain millisecond-scale single-sample inference. SHAP identifies power, power density, cell voltage, current and current density as dominant predictors, supporting the physical relevance of the learned relationships. These findings demonstrate the potential of multi-physics-informed learning to combine predictive accuracy, statistical robustness, physical interpretability and computational efficiency for renewable-integrated PEMWE applications.

---


### 159. [DirectCrowd: Direct Clean-Target Prediction with Conditional Diffusion for Crowd Density Forecasting](https://arxiv.org/abs/2612.16686)

**<font color=#1a73e8>作者：</font>** Miaogen Ling, Yuchen Ni, Yubao Sun  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Anticipating crowd dynamics from historical density maps is challenging due to imperfect observations and uncertain future evolution. Existing deterministic forecasting methods often suffer from over-smoothed density maps with attenuated local density peaks. To overcome this limitation, we propose DirectCrowd, a conditional diffusion framework that reformulates crowd density forecasting as a generative prediction problem, producing future density maps with sharper spatial details and faithful crowd counts. Specifically, we develop DirectDiT, a patch-level conditional diffusion transformer that performs denoising directly in the original high-dimensional density space while predicting clean density maps instead of intermediate noise-related targets. To provide reliable conditions for diffusion, we develop an Adaptive Spatio-Temporal Transformer to jointly model spatial structures and temporal dynamics from visible tokens, followed by a Condition Construction Layer that transforms the resulting sparse representations into dense conditioning signals. Furthermore, we introduce a patch-wise count-aware loss that explicitly enforces local count consistency during diffusion training, complementing the velocity-space training objective for count-faithful density prediction. Extensive experiments on seven large-scale datasets demonstrate that DirectCrowd consistently achieves state-of-the-art performance, reducing the average Jensen-Shannon divergence by approximately 21% compared with the strongest prior method.

---


### 160. [Lifting 2D Stylizers to 3D: Plug-and-Play Style Transfer for Gaussian Splatting](https://arxiv.org/abs/2612.16687)

**<font color=#1a73e8>作者：</font>** Peiqi Wang, Yanjia Li, Ruizeng Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present StyleLift3D, a plug-and-play feed-forward framework for transferring expressive 2D stylization to existing 3D Gaussian Splatting scenes. Existing methods typically require per-scene optimization or reconstruct a new stylized representation, while independently stylized multi-view images provide inconsistent supervision across viewpoints. StyleLift3D instead lifts such 2D style cues directly into a coherent 3D representation in a single forward pass. Our framework combines three components: Geometry-Aligned Style Lifting aligns multi-view style features with the content scene; Octree-Local Style Fusion establishes fine-grained style-content correspondence through scalable local cross-attention; and Structure-Preserving Gaussian Decoding predicts residual appearance and bounded geometry updates, with optional dynamic splitting for additional capacity. By performing style fusion directly in 3D, StyleLift3D preserves scene structure while maintaining consistent stylization across novel viewpoints. Experiments on diverse scenes, styles, and 2D stylizers demonstrate improved content fidelity, favorable overall user-study preference, efficient single-forward lifting, and plug-and-play compatibility with multiple 2D stylizers, compared with the evaluated optimization-based and feed-forward baselines. The code will be made publicly available upon acceptance.

---


### 161. [Development and internal validation of an XGBoost model for predicting depressive symptom severity using wearable data in RADAR-MDD](https://arxiv.org/abs/2612.16689)

**<font color=#1a73e8>作者：</font>** Niamh Errington, Faith Matcham, Sara Siddi 等 18 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Wearable devices may support monitoring of depression, but their incremental predictive value beyond clinical information is unclear. We aimed to predict fortnightly depressive symptom severity and assess whether Fitbit-derived features improve prediction beyond baseline characteristics and recent symptom scores. Data from 465 participants with recurrent major depressive disorder in RADAR-MDD contributed 7362 eligible fortnightly windows. Depressive symptoms were measured using the 8-item Patient Health Questionnaire (PHQ-8). Fitbit activity, heart rate, step and sleep features were aggregated over 14 days. XGBoost models using different combinations of wearable, baseline and recent PHQ-8 features were evaluated using grouped nested cross-validation. Models that included the latest available PHQ-8 score consistently showed better predictive performance and calibration than models using wearable-derived features alone (e.g., using all passive Fitbit features, RMSE = 7.60, R2 = 0.089 without recent PHQ-8; RMSE = 4.69 and R2 = 0.48 with recent PHQ-8). Models using passive Fitbit features alone showed poor calibration on flexible calibration curves (intercept = 7.03; slope = 0.28), whereas curves indicated closer agreement between predicted and observed PHQ-8 scores in models including recent PHQ-8 (intercept = 2.59 ; slope = 0.73). Recent depressive symptom scores were more informative than Fitbit-derived features for predicting subsequent PHQ-8 scores. Wearable data offered limited incremental value over a fortnightly horizon. Future research should assess personalised models, alternative time windows and clinically meaningful deterioration outcomes.

---


### 162. [Adaptive Fusion of Fuzzy and Crisp Regimes for Renewable-Energy Forecasting: A Neutrosophic Random Forest Framework](https://arxiv.org/abs/2612.16700)

**<font color=#1a73e8>作者：</font>** Shafqat Iqbal, Xiufeng Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Accurate solar and wind power forecasts support reserve allocation, storage scheduling, market participation, and grid operation. We propose an adaptive Dual-Clustering Neutrosophic Random Forest (DCN-RF) for direct multi-horizon forecasting. Fuzzy C-Means memberships and normalized K-Means proximity distributions capture complementary operating regimes. After centroid-based alignment, the model fuses the two representations using inverse reconstruction-error weights estimated from training data. Dominant-regime support, normalized membership entropy, and cross-partition disagreement define the Truth, Indeterminacy, and Falsity descriptors, respectively. A global Random Forest and membership-weighted local models produce forecasts. Confidence gating and shrinkage control the contribution of regime-specific adjustments based on chronological validation. We ran the experiments in R on eight hourly solar and wind generation series from Belgium, France, Germany, and Spain at horizons of 1, 3, 6, 12, and 24 hours. DCN-RF achieved the lowest mean one-hour-ahead RMSE rank (1.375), placing first on six of eight datasets. Across 400 comparisons spanning datasets, horizons, and benchmarks, Holm-adjusted Diebold-Mariano tests yielded 251 significant wins, 134 comparisons with no statistically significant difference, and 15 significant losses. Against the information-matched Random Forest benchmark, DCN-RF recorded 30 significant wins and no significant losses. These results support DCN-RF as a competitive, uncertainty-aware approach to renewable power forecasting.

---


### 163. [The Role of Edge Geometry in Graph Neural Networks](https://arxiv.org/abs/2612.16705)

**<font color=#1a73e8>作者：</font>** Thien Le, Melanie Weber  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph neural networks can exploit edge geometry both to enrich their input features through encodings and to guide message propagation. The former is a model-agnostic data augmentation step; the latter incorporates this structure into the network architecture. We investigate how these mechanisms compare and complement one another. Drawing on the higher-order structures characterized by augmented Forman curvature, we construct edge curvature profiles combining per-edge cycle counts with endpoint degrees to augment graph inputs. We introduce a RicciMP layer to enable theoretical and empirical comparisons of the two mechanisms. On a growing family of connected graphs with fixed degree, we show that weighting edges using triangle counts enables a two-hop filter to reduce within-community noise while preserving the community signal. Any scalar polynomial filter of the unit walk that preserves this signal, however, must leave at least one noise component unchanged. We further characterize the layer through edge-labeled refinement and identify how increasing the cycle cutoff changes expressivity. Empirically, on ZINC, per-edge cycle counts improve GINE and GatedGCN alongside endpoint degrees and random-walk encodings. Cycles also improve GatedGCN on GraphBench Bridges. On two targets from ECHO, a benchmark designed to stress information propagation over many hops, including across structural bottlenecks, static and adaptive RicciMP improve over anti-symmetric deep graph networks (A-DGN) augmented with the same edge curvature profiles at matched maximum propagation reach. On LRGB, a benchmark designed to probe long-range interactions, augmentation effects are mixed, and RicciMP trails the strongest tested baselines without curvature profiles. Together, these results characterize the utility of edge geometry, its role in learned propagation, and the settings in which it improves prediction.

---


### 164. [Marc: Compressing Residuals While Preserving Weighted Residual Energy](https://arxiv.org/abs/2612.16710)

**<font color=#1a73e8>作者：</font>** Kai Hu, Syed Sadaqat Ali Shah, Hua Huang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> AdamW stores full-resolution first and second moments for every parameter, creating a major memory bottleneck at scale. Factorized optimizers shrink this footprint by compressing the entire second moment, but discard fine-grained coordinatewise scale information. Building on the common-decay decomposition of the second moment into squared momentum and accumulated prediction-error variance, retaining dense momentum and factoring only this residual error requires just $mn+m+n$ state entries for an $m\times n$ matrix. We further prove that a weighted residual energy is uniquely determined by row and column means if and only if its weights are additive across axes. This yields Marc (Marginally additive residual correction), which pairs a dense historical direction with a clipped innovation scaled by an additive squared gain whose historical energy budget is provably bounded. Across Pythia-1B continued pretraining, 550M and 225M WSD language pretraining, 8-task downstream benchmarks, and Vision Transformers (ViT-S/16 and ViT-S/4), Marc matches or outperforms AdamW at half the optimizer state while running $2.18\times$--$2.49\times$ faster per optimizer step in single-pass Triton execution, and its mechanism transfers effectively to Adam-mini, Adafactor, and Muon.

---


### 165. [LeanNTBench: A Lean 4 Benchmark of Textbook and Monograph Number Theory](https://arxiv.org/abs/2612.16713)

**<font color=#1a73e8>作者：</font>** Dakai Guo, Ruichen Qiu, Yunfei Li 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Evaluating mathematical reasoning within a single subject requires problems that span different mathematical objects, prerequisites, and proof methods. We introduce \bench{}, a Lean~4 benchmark of 474 source-attributed problems with 707 public proof obligations from 12 textbooks and monographs. The collection covers elementary and analytic number theory, algebraic and local number theory, elliptic curves, Iwasawa theory, and $p$-adic Hodge theory, together with supporting commutative algebra. Every problem includes paired informal and formal statements and reference proofs, supporting statement autoformalization, informal and formal proof generation, and proof autoformalization on the same mathematical content. Our experiments evaluate formal proof generation in a fixed supplied context, with reference proofs withheld and success requiring completion of every public obligation of a problem, including constructions and instances. Four proof-generating systems achieve whole-problem coverage of 54.9--92.4\% under a two-hour per-problem solving budget. All four solve all 46 divisibility, congruence, and residue problems, whereas 33 of the 36 problems left unsolved by all four belong to algebraic number theory or arithmetic geometry. The strongest system solves every problem solved by any of the other three. These results identify differences and remaining gaps in coverage within number theory under the evaluated system configurations and supplied contexts. The accompanying materials provide source attribution, formal targets, reference proofs, and problem-level solver outcomes and checkpoint evidence.

---


### 166. [HiModSHAP: Hierarchical Multimodal SHAP for Exact Cross-Modal Interactions of Any Order](https://arxiv.org/abs/2612.16715)

**<font color=#1a73e8>作者：</font>** Korbinian Randl, Franco Rugolon  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Existing scores that quantify how much a multimodal model relies on cross-modal interactions return a single number, and most stop at pairs of modalities. With three or more modalities, a pairwise score is not the share of any exact decomposition, and one number does not show which modalities interact, at which order, or through which features. We present HiModSHAP (Hierarchical Multimodal SHAP), a model-agnostic framework that decomposes each prediction exactly into own effects and interaction terms of every order, explains any chosen term at feature level with attributions that sum exactly to it, and summarises the terms in interaction shares. To our knowledge, HiModSHAP is the first method to compute modality and feature-level interactions at the same time. We show that InterSHAP, the current state of the art, is a lossy summary of the above decomposition: it is exact only when no interactions among three or more modalities are present. On synthetic data with exact ground truth, HiModSHAP recovers the true interaction share of 1.000 for a pure five-modality interaction, whereas InterSHAP yields only 0.625. Moreover, all of HiModSHAP's feature-level explanations match the ground truth up to numerical precision. On two clinical tasks, intensive care mortality and breast cancer metastasis prediction, models with similar interaction shares differ at the feature level. For half of the breast cancer patients, more than 10% of the interaction involves three or more modalities. This highlights the need for metrics like HiModSHAP that go beyond pairwise interactions.

---


### 167. [GoLoIR: A Global-to-Local Image Restoration Agent with Closed-Loop Mixture-of-Skills Evolution](https://arxiv.org/abs/2612.16716)

**<font color=#1a73e8>作者：</font>** Qiyuan Guan, Xiang Chen, Jinshan Pan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world image restoration often involves multiple degradations with distinct spatial distributions, while restoration operations continuously alter the residual degradation state. Although image restoration agents can orchestrate specialized tools, coordinating restoration across spatial scales and composing reusable skills under evolving restoration states remain challenging. To this end, we propose a Global-to-Local Image Restoration (GoLoIR) agent, which integrates cross-scale restoration with mixture-of-skills evolution. Specifically, GoLoIR first performs global restoration to alleviate widespread degradations, followed by reassessment of the restored image to identify residual degradations and their affected regions for targeted local refinement. For adaptive tool invocation, a mixture-of-skills evolution mechanism distills restoration trajectories into reusable skills, composes relevant skills according to the current restoration state, and updates them through execution feedback. Together, these components establish a closed loop in which evolving restoration states guide tool invocation, while execution feedback drives skill evolution for subsequent tasks. Extensive experiments on public benchmarks and real-world scenarios demonstrate the effectiveness and generalization capability of GoLoIR.

---


### 168. [Scaling Exact Lifted Inference with Boundary Profile Decompositions](https://arxiv.org/abs/2612.16720)

**<font color=#1a73e8>作者：</font>** Fuhai Zheng, Yuanhong Wang, Yuyi Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Exact inference in statistical relational models is challenging because the number of possible worlds grows exponentially with the domain size. Lifted inference mitigates this problem by exploiting symmetries among objects and achieves polynomial-time complexity in the domain size for many theories. However, this theoretical guarantee often hides a large polynomial degree determined by the structure of the input theory, limiting practical scalability. We study this issue in weighted first-order model counting (WFOMC), a general framework for exact inference in statistical relational models. Existing cell-based WFOMC algorithms compile a theory into cells, each representing a possible logical type of a domain object, and compute over the possible distributions of objects among cells. We observe that during such computations, individual cell counts are not always necessary. For a subproblem, the individual counts of cells with identical interactions with the remaining cells can be replaced by a single aggregate count. We introduce boundary profiles and propose Boundary Profile Dynamic Programming (BP-DP), an exact inference algorithm that decomposes the cell interaction structure and retains only the information required across decomposition boundaries. For a given decomposition, BP-DP makes the domain-size exponent depend on the structural width of the decomposition rather than the total number of cells. We further show that finding an optimal decomposition is NP-hard and develop practical search strategies. Experiments on 28 benchmark families demonstrate that BP-DP substantially improves the scalability of exact lifted inference. Compared with FastWFOMC, BP-DP matches or exceeds the largest solved domain size on the tested grids in every benchmark family, exceeds it in 21 of 28, and achieves a $3.71\times$ geometric-mean speedup on the 192 jointly solved instances.

---


### 169. [NeuSOGA2.5D: Multi-View Neuro-Symbolic Implicit Geometric Abstraction](https://arxiv.org/abs/2612.16721)

**<font color=#1a73e8>作者：</font>** Qingde Li, Qingqi Hong, Zihan Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing accurate, watertight 3D geometry from sparse multi-view observations is essential across robotics, autonomous systems, and mixed reality. Conventional pipelines face persistent trade-offs: discrete volumetric grids and extracted meshes introduce spatial aliasing, high memory overhead, and discretization artifacts that perforate thin structures or seal fine openings; neural implicit and learned depth-fusion methods require per-scene optimization or opaque network weights with limited analytical guarantees; and classical rational splines or uniform basis functions can oscillate across sharp depth discontinuities.
We present NeuSOGA2.5D, a training-free, zero-ground-truth neuro-symbolic framework that reconstructs a closed-form, C2-continuous, pure piecewise-polynomial 3D implicit solid from calibrated 2.5D views. Supporting direct 2.5D inputs and multi-view RGB captures lifted into tight canonical Euclidean orthographic frames. Without GT masks, the front-end extracts depth-domain outer contours and nested holes via non-shrinking Taubin fairing, while the symbolic core builds 2D area implicit polygon splines paired with overshoot-free C1 tensor-product Partial Shape-Preserving Spline (PSPS) depth surfaces (harmonic slopes, compatible twist) and depth halfspaces.
NeuSOGA2.5D builds the solid in 0.22s and ray-marches unseen views in 0.31s/view. On all eight NeRF-Synthetic scenes (3 views,zero-GT), it achieves 86.6% Novel Silhouette IoU (+7.4% over TSDF) and 0.0605 Z-MAE; on real-world fox and 3D GT benchmarks, canonical orthographic encoding reaches 93.04% IoU, cutting 3D Chamfer Distance by 26.3% and normal roughness by 14.5% over perspective encoding.

---


### 170. [Mitigating Feature Suppression in JEPA through Temporal Discrimination and Difficulty Prediction](https://arxiv.org/abs/2612.16728)

**<font color=#1a73e8>作者：</font>** Adarsh Kappiyath, Xiatian Zhu, Lu Yin  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Joint Embedding Predictive Architectures (JEPAs) learn representations through latent-space prediction, but can favor easy-to-predict features while suppressing other task-relevant information. Prior approaches to mitigate feature suppression are typically modality-specific and either use supervised signals or rely on pixel-derived signals. In contrast, we present a unified self-supervised framework for images and videos that supplements representation learning with auxiliary classification objectives with supervisory targets derived from temporal proximity and the model's own alignment errors. For video, temporal discrimination (TD) classifies whether two frames from the same sequence are adjacent or distant, encouraging the encoder to retain features that change over time. For images, where temporal structure is unavailable, Corrective Attribute Recovery via Error (CARE) trains an auxiliary classifier to predict whether each token's alignment error is high or low; when weakly encoded features help predict this difficulty, the auxiliary task encourages their retention. On BridgeData V2, adding TD and CARE to LeWM reduces average linear- and MLP-probe NMSE for robot-state decoding by 4\% and 18%, respectively, relative to MotionJEPA, including a 45% reduction in gripper-state NMSE with an MLP probe. On Colored MNIST and Shapes3D, CARE improves DINOv2's mean attribute-wise linear-probe accuracy by 3.16 and 9.16 percentage points, respectively.

---


### 171. [Learning to Backpropagate via Coupled Direct Feedback Dynamics](https://arxiv.org/abs/2612.16729)

**<font color=#1a73e8>作者：</font>** Davide Casnici, Martin Lefebvre, Marco Apolinario 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Direct feedback alignment (DFA) has been proposed as a local-learning alternative to backpropagation (BP), projecting errors directly to each layer via fixed, random feedback connections, overcoming the backward locking imposed by BP's sequential backward pass. However, DFA exhibits limited performance compared to BP, primarily because its feedback connections remain fixed and cannot adapt to the evolving forward connections, reducing credit-assignment accuracy in deeper networks. In this work, we present direct feedback propagation (DFP), which addresses this limitation by introducing local losses on the feedback connections that induce learning dynamics whose time-varying equilibrium coincides with the chain of transposed forward weights. We theoretically and empirically demonstrate that, under a separation of timescales between fast feedback and slower forward dynamics, the feedback connections track this equilibrium throughout training. This yields exact BP gradients in the linear regime and an exactly quantifiable, bounded error in the nonlinear one, substantially improving gradient alignment over DFA. The nonlinear regime's error is bounded by the largest singular value of the forward weights, and controlled through DFP's orthogonality loss on them, also implicitly regularizing the feedback pathway. Furthermore, unlike recent feedback-learning rules, DFP's feedback update is independent of the forward pass and can run in parallel with it. We show that DFP achieves the best performance among direct feedback methods across all evaluated settings, surpassing the best method by margins ranging from 4.9% absolute accuracy on ResNet-20 to more than 9.8% on VGG-9 and VGG-11 networks, while achieving update locality and enabling training speedups compared to BP.

---


### 172. [A New Fuzzy Local Regression Model for Multivariate Electricity Load Forecasting Across Multiple Horizons](https://arxiv.org/abs/2612.16734)

**<font color=#1a73e8>作者：</font>** Shafqat Iqbal  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Hourly electricity-load forecasting requires recent demand, recurring calendar structure, and external information aligned to forecast issuance. This study develops a horizon-specific Takagi-Sugeno fuzzy regression with seven antecedent inputs, including load lags, weekend features, and external predictors (temperature, squared temperature, and lagged wholesale price). Local ridge regressions are fitted independently with squared-membership weights and combined using unsquared memberships. Three expanding-window folds in 2023 select the regularization parameter. A retrospective 2024 evaluation compares the proposed model with 14 benchmarks across Belgium, France, Germany, Norway, and Spain at lead times of 1, 7, and 22 hours. The proposed model has the lowest mean MAE relative to the weekly naive benchmark (0.36036 versus 0.36102 for ridge) and lower one-hour MAE than ridge in every country. Ridge performs best on aggregate MSE, RMSE, and QLIKE. Weekly-block paired intervals include zero for comparisons with both the original and matched ridge models. Conditional errors, predictor-group shifts, and historical-terminal comparisons characterize lead-dependent behaviour. The one-hour-ahead results motivate further evaluation of fuzzy local regression. Future studies should assess whether the one-hour gains persist and whether the method improves forecast accuracy across horizons relative to ridge regression fitted on the same predictors.

---


### 173. [When Good Plans Rank Low: A Geometry-Guided Planner for Visual World Models](https://arxiv.org/abs/2612.16738)

**<font color=#1a73e8>作者：</font>** Dongquan Zheng, Haowen Shi, Tengfei Shao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A visual world-model planner can rank a route that fails to clear an obstacle above one that clears it, even when both outcomes can be read from its predicted endpoints. We identify such cases in TwoRoom, PointMaze, and Wall by replaying the same candidate action sequences in simulation and checking whether a linear position readout distinguishes their outcomes. We introduce a geometry-guided planner that scores direct motion in a position-sensitive subspace of the frozen model's predictions and uses visible openings to guide detours. The controller executes short action segments and replans from new observations. Across 1,152 paired trials in nine task-model combinations, the planner raises the goal-reaching rate from 61.1% to 100.0% and takes 10.7 fewer environment steps on average across the 704 trials that both planners solve.

---


### 174. [QEdgeChainDB: Efficient Post-Quantum Edge Ledgers for Resilient IoT Telemetry Through Signed Batching and Asynchronous Finalization](https://arxiv.org/abs/2612.16739)

**<font color=#1a73e8>作者：</font>** Kabeh Mohsenzadegan, Vahid Tavakkoli, Kyandoghere Kyamakya  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Long-lived Internet of Things (IoT) telemetry requires verifiable retention and recovery despite intermittent connectivity. Post-quantum signatures increase ledger overhead, while synchronous quorum finalization can delay recovery. QEdgeChainDB extends a continuity-aware edge ledger with standardized ML-DSA-65 signatures, SHA-384 commitments, single-device signed record envelopes, authenticated encryption, and decoupled laboratory quorum finalization. On a commodity 16-logical-CPU host, 180 concurrent HTTP trials finalized 187,200 logical records. For 20 devices with encrypted storage, 32-record envelopes increased median paired throughput by 17.37 times relative to individual signing and reduced signature bytes per record by 95.83%. On the same host and screening design as the classical predecessor (180/180 passes), the initial post-quantum Docker campaign passed 179/180 runs; all three targeted repetitions of the timed-out configuration passed after reliability changes. A separate 48-run campaign with verified IPv4 kernel drop rules at configured probabilities up to 10% finalized all 48,000 events. These findings support signature amortization and durable acceptance as complementary mechanisms for resilient post-quantum telemetry. The evaluated quorum authorities are co-located; distributed Byzantine fault tolerance, realized packet-loss rates, and independent security assurance remain outside the established claims.

---


### 175. [Orbit-Averaged Gradients for Neuro-Symbolic Learning under Reward Symmetry](https://arxiv.org/abs/2612.16741)

**<font color=#1a73e8>作者：</font>** Fernando Zhapa-Camacho, Robert Hoehndorf  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study neuro-symbolic learning with a neural perceptor, a fixed symbolic program, and task labels as the only training supervision. Sampled concept assignments approximate label-likelihood gradients when summing over all assignments is intractable. When relabeling concept values leaves the symbolic program's answer unchanged, we can reuse that answer across the relabelings. These relabelings connect concept assignments into an orbit. OrbitA averages their scores, the gradients of their log probabilities, with model-probability weights. Exact averaging is a Rao--Blackwellization: conditioning on the orbit preserves the expected reward-weighted score and removes its within-orbit variance. The average requires no additional program evaluations; we machine-check these exact properties in Lean~4. The practical estimator approximates this average with $M$ sampled relabelings. For a fixed sampled assignment, it can be biased at finite $M$ and is consistent as $M$ grows. On Hamiltonicity, whose reward is decided by an NP-complete solver call, OrbitA reaches $0.88$ and $0.93$ accuracy with $16\times$ and $4\times$ fewer solver calls, respectively, versus $0.80$ for the leave-one-out sampling baseline (RLOO). On ten-vertex connectivity, it escapes (exceeds $0.7$ test accuracy) on $16$ of $16$ seeds using $K=16$ sampled assignments per input and update, versus RLOO's $10$ at $K=256$. On four-hop reachability, it escapes on $15$ of $16$ seeds at $K=64$, while the baselines escape on at most $2$ through $K=256$. Controls show that a large symmetry group alone does not ensure a learning advantage.

---


### 176. [Force-Field-Aligned Equivariant Path Complex Neural Networks for Learning Interatomic Potentials](https://arxiv.org/abs/2612.16752)

**<font color=#1a73e8>作者：</font>** Long Nguyen, Cuong Pham, Kelin Xia 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph neural networks naturally model pairwise interactions but do not explicitly represent the hierarchy of many-body configurations underlying molecular force fields. Topological deep learning provides higher-order computational domains, but molecular path complex models mainly target invariant prediction, while general equivariant frameworks lack force-field-specific path relations. We introduce EPiC, a force-field-aligned E(3)-equivariant path complex architecture for molecular energy, force, and future position prediction. EPiC lifts a molecular configuration into rank-0 atoms, rank-1 local pairs, rank-2 angle paths, and rank-3 torsion paths, and equips them with typed relations that explicitly encode pairwise, angular, proper-torsion, improper-torsion, selected five-body, and cross-rank interactions. Relation-specific invariant geometry is integrated with path complex message passing, while equivariant coordinate updates preserve translation, rotation, and reflection symmetries. The resulting backbone supports invariant energy prediction with conservative forces and direct equivariant position prediction. We establish the permutation and E(3) symmetry properties of EPiC and characterize the primitive interaction orders induced by its typed path relations. Experiments on MD17, rMD17, chemically diverse force field benchmarks, and molecular future position prediction demonstrate competitive performance, highlighting the benefit of making interaction order, atom roles, and geometric context explicit within a unified higher-order representation.

---


### 177. [EU-Fusion: Conflict-Aware Evidential Fusion with Pixel-Wise Uncertainty for Clinical-Prompt-Guided Fundus Image Enhancement](https://arxiv.org/abs/2612.16763)

**<font color=#1a73e8>作者：</font>** Qingshan Hou, Yangyang Liu, Fan Wu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing fundus image enhancement methods generally produce deterministic outputs and cannot indicate where an enhanced image may be unreliable, especially when image evidence conflicts with clinical-prompt information. We propose EU-Fusion, a clinical-prompt-guided framework that jointly enhances fundus images and estimates pixel-wise predictive uncertainty. A visual branch and a prompt-guided branch each predict Normal--Inverse-Gamma parameters over the mean and variance of pixel intensity, yielding an intensity estimate and a decomposition of predictive uncertainty into epistemic and aleatoric components. A cross-modal affinity module establishes spatial correspondence between visual features and clinical prompts, while an uncertainty-aware bidirectional similarity objective reduces the influence of unreliable cross-modal matches. EU-Fusion then combines the two predictive distributions using precision-weighted fusion and increases the fused uncertainty in regions where the branches disagree. Consequently, cross-modal conflict is retained as an explicit reliability signal rather than being concealed in a deterministic output. Experiments on EyeQ and DeepDRiD show that EU-Fusion outperforms the compared enhancement methods in image quality and downstream diabetic retinopathy grading. Its predicted uncertainty correlates with restoration error and increases under image degradation or prompt-image conflict, providing a spatially resolved indication of enhancement reliability.

---


### 178. [An Industry Experience on Exploring Attack Scenario Generation for Automotive Ethernet: Focus on DoIP](https://arxiv.org/abs/2612.16775)

**<font color=#1a73e8>作者：</font>** Deborah Amanor, Kuo-Yun Liang, Mahshid Helali Moghadam 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The growth of connected vehicles creates a pressing need for in-vehicle cybersecurity solutions, particularly intrusion detection (IDS) and response systems, to address the evolving threat landscape. As attack techniques become more sophisticated, adaptive machine learning (ML)-based mechanisms are essential for detecting current and emerging threats. However, safety, cost, and ethical constraints limit the feasibility of testing diverse attack scenarios on real vehicles, which leads to a scarcity of representative attack data. To address this challenge, we present an approach for generating synthetic attack data for Diagnostics over IP (DoIP) in Automotive Ethernet networks. Using a controlled Hardware-in-the-Loop (HiL) setup, we simulate representative on-board attack scenarios and capture both benign and malicious traffic that reflects protocol behavior, payload structures, and adversarial patterns. Beyond data generation, we assess the usefulness of the resulting dataset for IDS development by extracting Indicators of Compromise (IoCs) and evaluating baseline machine-learning classifiers. The results show that the generated traffic contains distinguishable attack characteristics that can support learning-based detection. This work provides a practical foundation for data-driven security research in automotive networks to advance IDS development in connected vehicle environments.

---


### 179. [The Reset Trap in Reinforcement Learning for Predictive Maintenance](https://arxiv.org/abs/2612.16776)

**<font color=#1a73e8>作者：</font>** Karol Lynch, Achille Belly Fokoue-Nkoutche, Anuradha Bhamidipaty 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In many operational problems one action resets a unit. Maintenance renews an asset and a delivery resupplies a cash machine. Acting early is wasteful, while acting late risks a failure. We show that standard deep reinforcement learning falls into a trap here. Exploration resets units before they wear out, so the agent rarely sees a unit near failure, when a reset is beneficial. That benefit, a failure avoided, is rare and delayed, so resets end up badly timed. The trap appears in four domains, three from published datasets, and survives reward shaping, directed exploration and budget-matched tuning. We propose co-optimised action masking. A remaining-life predictor forbids resets while a unit is predicted healthy and forces them when predicted failure is imminent. Both thresholds are tuned on whole-episode cost, and the agent learns timing in between. We prove that the mask bounds the cost of every allowed policy, and that the failure cost enters only through predictor misses, a rate measurable before agent training. On 16-unit fleets the masked agent is cheapest in all four domains, beats tuned PPO's one million-step cost within 25,000 steps, and stays cheaper than unmasked PPO even when the predictor misses 40% of failures.

---


### 180. [Differential Invariant Model Discovery using Gauge Derivatives](https://arxiv.org/abs/2612.16777)

**<font color=#1a73e8>作者：</font>** Remco Spelthan, Gijs Bellaard, Barry Koren 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Differential operator discovery (as a special case of model discovery) focuses on discovering an underlying differential operator from measurements. Differential operators that respect a group of symmetries (such as translations and rotations) are known as differential invariants. We build on scale space theory and its gauge frames to enrich the field of differential invariant discovery. Namely, we generalize gauge frames to Riemannian manifolds equipped with an affine connection, unifying many previous approaches. We subsequently use these gauge frames to create differential invariants by considering derivatives in the directions specified by the gauge frame, called gauge derivatives. With gauge derivatives as our "building blocks" we facilitate the efficient discovery of more complex differential invariants. To demonstrate our approach, we show experimentally that we can (re)discover a classical corner detector on $\mathbb{R}^2$ and vesselness filters on $\mathrm{SE}(2)$.

---


### 181. [Grog3D: 3D Grounded Generation of Complete Scenes from Sparse Views](https://arxiv.org/abs/2612.16782)

**<font color=#1a73e8>作者：</font>** Chinmay Talegaonkar, Roman Shapovalov, Andrea Vedaldi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing a complete 3D scene from images requires recovering what is visible and inferring what is not. Feed-forward reconstructors recover visible parts but leave holes, whereas image-to-3D generators can infer missing geometry but mostly target single objects in single images. We bridge the two with Grog3D, which grounds a 3D generator in the points predicted by a feed-forward reconstructor, turning one or more unposed images into a complete, textured scene mesh. We build on voxel-based generation, introducing a point-to-voxel encoder that aggregates fine geometric details from the points in a voxel, at a cost linear in the number of voxels. We correct the generator's object-centric bias through reconstructor-aligned data preparation while training, eliminating the need for inference-time heuristics, and also improving generalizability. Trained only on synthetic data, Grog3D generalizes to real indoor and outdoor captures, achieving the best F1 on SCRREAM, ScanNet++, and Tanks & Temples in sparse multi-view reconstruction. Project page: this https URL

---


### 182. [QuadGlyph-JEPA: Visual Market Encodings, Matched Pretraining Controls, and an Empirical Test of Target Alignment on Listed Equities](https://arxiv.org/abs/2612.16795)

**<font color=#1a73e8>作者：</font>** Mohan Reddy  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Near a trailing price high, a stock may be absorbing supply ahead of a sustained breakout or forming a thin-liquidity bull trap, and scalar indicators often score the two alike. Joint-embedding predictive architectures (JEPAs) promise to separate such regimes, but whether their context-target alignment adds predictive value in equity markets has not been isolated under controlled conditions. We study QuadGlyph-JEPA, a patch-mixer encoder pretrained to predict the embedding of one quadrant of a deterministic four-quadrant market image from the other three. Six arms share architecture, epoch budget, 25 numerical features, and seeds, and differ only in the pretraining signal: the example's own target, a shuffled target, the minibatch-mean target, variance-covariance regularization alone, supervised training alone, or a numerical-feature model. Each arm drives a self-financing portfolio on 100 listed U.S. equities from September 2024 to December 2026, with an external panel of 30 non-U.S. ADRs. The numerical model earns the highest primary-panel return among the arms (+22.6%, Sharpe 0.88), though equal-weight buy-and-hold earns more (+30.4%). The aligned JEPA earns +3.0%, trails the shuffled control (95% block-bootstrap interval for the difference [-15.9%, -0.3%]), and ranks at the 15th percentile of random entry. Its learned predictor does not beat a constant training-mean target on held-out data. A pre-registered test excludes an alignment gain of 0.020 ROC-AUC on all three panels, while a planted-signal simulation with the same loss weights recovers a +0.036 ROC-AUC alignment benefit that shrinks as numerical features become redundant. On daily listed-equity data, example-level target pairing adds no detectable value.

---


### 183. [Hypersphere-Aware Modality Decomposition in Vision-Language Joint Embedding Space](https://arxiv.org/abs/2612.16796)

**<font color=#1a73e8>作者：</font>** Hyunwoo Oh, Si-Woo Kim, Seunghee Choi 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision--language encoders map images and text onto a unit hypersphere. Yet, their embeddings remain separated by a modality gap that harms cross-modal transfer. Existing calibration methods struggle with two geometric failure modes: Euclidean mean shifts can distort neighborhoods on the sphere, while a single global hyperspherical transform cannot resolve instance-specific misalignment. To this end, we introduce \textbf{Semantic and Modality DeComposer (SMDC)}, a new instance-wise refinement for \emph{frozen} backbones that explicitly factorizes each embedding into a modality-invariant semantic direction and an instance-dependent modality bias vector. Also we propose \textbf{Multi-step Tangent-space Composition (MTC)}, a novel reconstruction operator that accumulates the bias via a sequence of small tangent space updates, thereby tracking hyperspherical curvature and avoiding the projection error of one-step updates. Without updating the backbone, SMDC generally improves cross-modal retrieval, classification, and COCO captioning, outperforming CLIP and prior global baselines, and also transfers to SigLIP2.

---


### 184. [SPOT: Feature Presence Guided Gradient Inversion Attacks on Healthcare Data](https://arxiv.org/abs/2612.16802)

**<font color=#1a73e8>作者：</font>** Yingying Huang, Zirui Gong, Jianting Ning 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Gradient inversion attacks (GIAs) pose a serious privacy threat to federated learning (FL), as they enable an adversary to reconstruct private training data from shared gradients. However, most existing GIAs primarily focus on image data and overlook a critical privacy-sensitive application domain, i.e., clinical records of healthcare data. Unlike images, clinical records are often represented as high-dimensional, sparse, and discrete multi-hot vectors. The unique discrete nature of this data makes existing image-based optimization methods unsuitable for direct application. Existing attacks targeting this data type still suffer from two major limitations. Some methods fail under large batch sizes because the gradients of multiple samples become highly mixed. Others rely on auxiliary data to guide the reconstruction process, making their effectiveness highly dependent on the distributional similarity between the auxiliary data and the victim's private data. These limitations make current methods unsuitable for practical FL scenarios. In this work, we demonstrate that existing studies still underestimate the privacy risks of FL over clinical multi-hot data by proposing a GIA that does not rely on auxiliary datasets and remains effective in large-batch scenarios. To achieve this, we first extract feature-level information from the shared gradients to identify which clinical features are likely to be present in the private batch. We then incorporate this information as structural constraints during optimization, thereby reducing the search space and improving the attack success rate. We conduct extensive experiments on real-world datasets across MLP and Transformer models, demonstrating that our attack achieves an overall improvement of 38.6% over existing methods.

---


### 185. [VIGIL: Variance-Informed Latent Guidance for Private Time Series Generation](https://arxiv.org/abs/2612.16803)

**<font color=#1a73e8>作者：</font>** Antreas Ioannou, Aditya Shankar, Roberto Gheda 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hosting time series diffusion models on third-party servers offers ubiquitous client access. But sharing raw time series with servers raises privacy concerns. Prior art enables clients to work around by sharing latent embeddings instead. But such methods are inapplicable to conditional tasks such as imputation and forecasting, since the constraints are specified in the client's data space, which is inaccessible to the server. We propose VIGIL, a novel framework that enables privacy-preserving time-series diffusion by conditioning entirely in the latent space, with no observable time-series values leaving the client's premises. VIGIL has three phases: (1) latent anchor optimisation finds a plausible latent reference consistent with the observed data; (2) the anchor confidence map identifies the anchor positions corresponding to observed and missing positions in the data space; and (3) latent-guided sampling uses the anchor and the confidence map to steer generation towards the constraints induced by the observed values. Results on five datasets spanning window lengths from 64 to 168 time steps demonstrate that VIGIL matches the performance of approaches that directly operate on raw data. Despite guiding in the latent space, VIGIL even improves on its data-space counterpart's similarity scores by 1.3% on average across 20 evaluation settings. Code available at this https URL.

---


### 186. [QuHash: A Hash-Based Incremental Set Commitment](https://arxiv.org/abs/2612.16808)

**<font color=#1a73e8>作者：</font>** Ori Newman, Michael Sutton, Freshair  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We present QuHash, an incremental set commitment based on a post-quantum collision-resistant hash function. QuHash records insertions and deletions in an authenticated queue. Each deletion discards obsolete entries at the head and rotates surviving entries to the tail, inspecting at most six entries. We prove that the queue holds at most \(2n\) entries for a current set of size \(n\), even under repeated deletion and reinsertion. Each update takes a constant number of hash evaluations in the worst case. We apply the construction to cryptocurrency node synchronization.

---


### 187. [Beating Exhaustive Search for Degree-Bounded Abductive Reasoning](https://arxiv.org/abs/2612.16815)

**<font color=#1a73e8>作者：</font>** Victor Lagerkvist, Mohamed Maizia, Johannes Schmidt  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Explainable AI has become a pressing issue since modern AI systems operate as opaque boxes and may produce answers where it is difficult to justify how the answer was obtained. Generating (consistent) explanations is a non-monotone reasoning task known as abduction and we ideally want to perform it as efficiently as possible. But abduction is hard: it is $\Sigma^P_2$-complete in general, and under standard assumptions cannot be solved much faster than exhaustive $2^n$ search ($n$ is the number of variables in the knowledge base). A recent result of Lagerkvist, Maizia, and Schmidt (IJCAI 2025) broke this barrier for a handful of specific constraint languages. We present a complementary approach that applies to any knowledge base in conjunctive normal form. Rather than restricting the clauses, we restrict structure: we bound the maximum number of times a variable may occur (the degree). We first give a sharp characterization of how a constant degree bound affects the classical complexity and determine the threshold values where the problem jumps from tractable to NP-complete, or to $\Sigma^P_2$-complete. Our main algorithmic result is then an algorithm that, for every constant degree bound, solves abduction in $c^n$ time for some $c < 2$. We improve this for certain specific knowledge bases and e.g. show that if the maximum degree is 2 the resulting abduction problem can be solved in $1.3247^n$ time.

---


### 188. [When Gradient Agreement Misleads: Cross-Domain Transfer for Parameter-Efficient Adaptation of Grounding DINO](https://arxiv.org/abs/2612.16824)

**<font color=#1a73e8>作者：</font>** Iliya Jafarizadeh, Amir Mahdi Sajjadi, Sayeh Mirzaei  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A score can rank matrices well within one module and still misallocate a shared adapter budget across modules. We examine this distinction in Grounding DINO-T using 36 frozen-gradient probes across eight domains and 60 low-rank adaptation (LoRA) runs across four targets. Target Agreement (T-Agree) produced repeatable rankings but allocated only 2.4% of the adapter budget to the visual backbone. Transferred Agreement (Transfer) improved target average precision (AP) by 2.90 points over T-Agree (95% paired-seed interval, 2.40-3.40), while COCO AP retention was 0.50 points lower for Transfer. Retention is the change from the frozen detector's AP on the same COCO subset. The exploratory interval across targets included zero for the target AP gain. With the saved gradients held fixed, replacing the root-mean-square divisor with a Frobenius norm changed the allocation more than removing the low-rank projection. Gradient Norm, a target-only control, averaged 0.14 AP below Transfer on matched runs. In an exploratory follow-up on two targets, isolated adapters from the top score third produced lower held-out detection loss than their bottom-third counterparts in all eight within-module pairs after 100 updates with one seed. These experiments distinguish the short-horizon value of the ranking within modules from its performance as a global budget rule.

---


### 189. [Learning Rider Habits for Automatic Gear Shift Prediction on Smart Bicycles with Environment Sensing](https://arxiv.org/abs/2612.16832)

**<font color=#1a73e8>作者：</font>** Huei-Yung Lin, Cheng-Hsueh Ho, Chuan-Chi Chang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> With the advancement of recent transportation technologies, our lives have become increasingly convenient. However, environmental pollution has also continued to grow more this http URL bicycles for commute or travel is not only environmentally friendly but beneficial to the physical this http URL cycling, gear shifting is an important factor that affects both riding experience and moving this http URL this paper, we integrate the environmental information and physiological data of the cyclist to predict proper gear shifting of the this http URL previous studies on the automatic vehicle transmission, bicycle's gear changes need to consider the human rider as the primary power source, which introduces more complexities to the this http URL this work, real-world cycling data are collected using a smart bicycle platform for model this http URL learning techniques are applied to predict and analyze the gear shifting behavior.A two-stage training framework which incorporates the previous gear status is used to address the issue of frequent gear this http URL, riding discomfort caused by incorrect gear shifting can be mitigated this http URL results demonstrate that the proposed technique can accurately predict bicycle gears, and is feasible for real-world this http URL and datasets are available at this https URL.

---


### 190. [Benchmarking Causal Machine Learning for Heterogeneous Dose-Response in African Smallholder Agriculture](https://arxiv.org/abs/2612.16834)

**<font color=#1a73e8>作者：</font>** Diego Quintero, Ioannis N. Athanasiadis, Vasileios Sitokonstantinou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Optimal fertilizer management is a major bottleneck for smallholder farmer productivity in Africa. Providing personalized recommendations requires understanding the fertilizer response for a given soil, which is fundamentally a heterogeneous dose-response problem. While causal machine learning (ML) can estimate these responses from observational data, its adoption is hindered by the inability to directly evaluate causal effect estimates. Consequently, the field relies on synthetic benchmark datasets to test causal dose-response methods; however, these existing synthetic benchmarks lack the socio-environmental complexity of real agricultural scenarios, thereby preventing realistic method evaluation. To address this gap, we present a domain-grounded semi-synthetic dataset with known individual nitrogen-response curves. Generated from real African on-farm samples using a process-based crop model and a causal generative model, this dataset serves as a realistic benchmark for dose-response estimation. We used this dataset to evaluate state-of-the-art dose-response methods using conventional error metrics and a decision-making metric that captures the economic regret of model recommendations. Coupling a causal generative method with a crop model generated samples that closely match the observed yield and fertilizer management distributions. The dose-response benchmarking revealed that while leading causal ML estimators most frequently minimize curve estimation error and achieve the lowest average economic regret, specialized causal architectures do not universally outperform predictive baselines, and lower curve error does not guarantee better decisions. Moreover, all evaluated models remain sensitive to positivity violations in low-support treatment regions.

---


### 191. [TimeResGS: Temporally Resamplable 4D Gaussian Splatting for Volumetric Video](https://arxiv.org/abs/2612.16838)

**<font color=#1a73e8>作者：</font>** Guoqing Zheng, Zhanfeng Liao, Jiajun Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D reconstruction becomes valuable as a renderable asset by enabling continuous novel-view rendering beyond the captured cameras. For dynamic scenes, this capability should also extend along time, enabling rendering at arbitrary sub-frame moments for high-frame-rate playback, slow motion, and interactive control of volumetric videos. We present TimeResGS, a temporally resamplable 4D Gaussian representation for continuous novel-time and novel-view rendering. Our insight is that reliable temporal resampling requires each Gaussian to persist across multiple neighboring observations and capture complex, continuous motion between them. For motion, instead of representing the entire sequence by deforming a single canonical state or assigning each Gaussian primitive a velocity, we introduce multiple local canonical anchors over time and warp them to query sub-frame times using a time-conditioned motion field, enabling nonlinear motion between frames. For temporal visibility, we introduce a Beta-kernel opacity formulation that adaptively modulates each primitive's contribution within a temporal interval. This flexible profile allows each primitive to maintain sufficient temporal coverage while fading rapidly near the interval boundaries, reducing temporal trailing. Extensive experiments on multiple benchmarks show TimeResGS outperforms prior works, producing plausible sub-frame motion, sharper details, and stronger temporal and multi-view consistency.

---


### 192. [Mask-Aligned Class Activation Maps for Brain Tumor MRI: A Controlled Evaluation of Localization, Annotation Cost, and Reliability](https://arxiv.org/abs/2612.16849)

**<font color=#1a73e8>作者：</font>** Ha Anh Vu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Brain tumor classifiers trained on the Figshare MRI dataset often report near-perfect accuracy, yet few check where the models look or whether patients overlap between training and test sets. Under patient-wise cross-validation, we evaluate Mask-Aligned CAM (MA-CAM), an energy loss that aligns the class activation map with the dilated tumor mask during training. On MobileNetV3-Large, MA-CAM raised the Pointing Game from 42.4% to 80.6% (chance 6.4%, ceiling 95.1%) with non-inferior Macro-F1. Masks for 10% of patients retained 90% of this gain, bounding boxes all of it, and shifted masks reversed it. Behavioral evidence was weaker: deleting tumor cores lowered confidence only 2.4 points more than for the Baseline, and explanation features did not improve abstention. An overlap audit found that 88.9% of the hash-filtered tumor images of a Kaggle set are copies of Figshare slices; on 373 leakage-free images, MA-CAM raised accuracy from 70.3% to 77.2%.

---


### 193. [Planopolis: From a Single Layout to a Realistic 3D Urban World](https://arxiv.org/abs/2612.16851)

**<font color=#1a73e8>作者：</font>** Sangoh Kim, Jinhyeok Choi, Soojong Jeon 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating realistic 3D urban scenes from top-down layouts remains challenging, as existing approaches struggle to produce detailed geometry while faithfully preserving the input layout. Moreover, realistic appearance generation benefits from semantic guidance that is not readily available for newly generated geometry. We introduce Planopolis, a framework that generates detailed semantic urban meshes directly from semantic and height maps. Building upon a pretrained 3D generative model, we propose Cascaded Semantic Conditioning, which progressively integrates semantic conditioning and decoding across generation stages. Height-aware semantic distribution lifting guides sparse structure generation, while predicted voxel semantics guide shape generation and subsequent face semantic decoding. The resulting semantic meshes provide spatially aligned depth and semantic conditions for video diffusion, enabling realistic appearance generation along camera trajectories with flexible text-driven control. Extensive experiments across diverse urban layouts demonstrate that Planopolis achieves state-of-the-art layout adherence and structural coherence while producing realistic and semantically faithful urban appearances.

---


### 194. [Learning Instance-Specific Timestep Schedules for Few-Step Diffusion Inverse Problems](https://arxiv.org/abs/2612.16859)

**<font color=#1a73e8>作者：</font>** Yujia Wu, Lingdan Wu, Sicheng Zhao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While diffusion priors have achieved strong performance in imaging inverse problems, timestep scheduling becomes increasingly consequential under a limited reverse step budget. Existing diffusion inverse solvers generally use a schedule shared across images, either predefined or optimized for a specific setting. To assess whether such a shared schedule is sufficient, we optimize the schedule separately for each instance using ground truth reconstruction quality and find that suitable schedules differ across images and initial noise realizations. However, we find that direct regression from reconstruction features produces nearly identical schedules across images, suggesting that the available features and reconstruction objective provide insufficient pressure for instance-dependent scheduling. Motivated by these findings, we introduce LIST, an instance-specific timestep scheduler for existing diffusion inverse solvers. At the first reverse step, LIST employs the initial reconstruction estimate and its measurement-corrected counterpart to predict the complete schedule. Rather than predicting raw timestep values directly, LIST represents the schedule as a mixture of fixed valid templates. This structured parameterization allows the predictor to model how the limited sampling budget is allocated over the entire trajectory. A diversity regularizer on the mixture weights further discourages collapse to a shared schedule. Without modifying the underlying solver or adding diffusion NFEs, LIST can be shared across multiple degradation operators. Experimental results suggest that instance-specific timestep allocation improves reconstruction quality over shared schedules in few-step diffusion inverse problems.

---


### 195. [Self-Rendered Conditioning: Video Diffusion Models Predict the Depth to Control Their Own Camera](https://arxiv.org/abs/2612.16863)

**<font color=#1a73e8>作者：</font>** Ahmed Bourouis, Savas Ozkan, Sinan Mutlu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camera-controlled image-to-video generation must follow a target camera trajectory while the objects in the scene keep moving. The most accurate methods render the first frame along the trajectory with depth from an external estimator. This depth is not in the units of the trajectory, so its scale has to be estimated for every clip, and it renders moving objects as if they were static. We show that the estimator is not needed: the adapters that steer the camera of a video diffusion transformer (DiT) already encode the geometry of the scene, so the DiT can predict the depth that controls its own camera. In Video Self-Rendered Conditioning (VideoSRC), a lightweight head reads depth through these adapters, the first frame is rendered along the trajectory with this depth, and the rendered frames return to the same DiT through its inpainting input. Camera control and depth share one representation. Compared to a depth head on the frozen DiT, reading depth through the adapters reduces the rotation error by 11% before they receive any depth supervision, and supervising depth through them reduces the depth error by 41%. The known cameras of the training videos fix the unit of depth, so no scale is estimated at inference, and both the camera's distance and the generated frames are closer to the real clip than with an external estimator. Moving objects are masked out of the rendered frames during training and inference, so that the DiT generates their motion. On four benchmarks, VideoSRC reduces the rotation error compared to SCoPE-14B by more than 65%, attains the best visual quality and a higher consistency with the target cameras than every baseline, and holds a static camera while the objects keep moving.

---


### 196. [Preserving Open-Vocabulary Semantics in Binary Head One-Stage Detectors](https://arxiv.org/abs/2612.16873)

**<font color=#1a73e8>作者：</font>** Baichen Fan, Chongxi Meng, Zhipeng Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary object detection (OVOD) recognizes objects beyond a fixed training vocabulary, a capability valuable for embodied agents, mobile robots, and other edge perception systems, where computational resources are often limited. Binary quantization can reduce arithmetic cost. In dense prediction, the head still processes every feature location, and quantization can perturb the region-text rankings needed for novel-category recognition. To address these issues, we propose Dense Alignment with a Single-stage Head (DASH), a binary-head OVOD approach. Specifically, the Lightweight Cross-Interaction Head (LCI-Head) replaces repeated dense convolutional towers with a compact design to reduce head computation. Dense Semantic Alignment (DSA) further aligns frozen crop semantics with proposal-assigned dense locations while retaining pooled-proposal supervision, thereby aligning the distillation process with the detector's location-wise readout. On OV-COCO with ViT-B/16, BiDASH achieves 35.6 novel AP50, compared with 36.5 for full-precision DASH and 32.1 for the matched 1-bit OV-FCOS. BiDASH retains 97.64 percent of the full-precision DASH score. Dense supervision also improves top-five class recall at novel-object centers after head binarization. On OV-LVIS, rare-category box AP drops from 19.9 to 16.6 after head binarization. On an ARM phone, the bit-packed BiDASH head achieves a 3.82x speedup over the full-precision DASH head.

---


### 197. [Toroidal Graph Drawing by Stochastic Gradient Descent](https://arxiv.org/abs/2612.16877)

**<font color=#1a73e8>作者：</font>** Jacob Miller, Timo Brand, Sebastian Damrich 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph and network embedding algorithms generally assume 2D as the drawing space, but other surfaces such as the torus are less well explored. Prior work has indicated that tasks such as cluster identification may benefit from being drawn on the surface of a flat torus, depicted as a wrapped visualization. In this work, we present a framework for multidimensional scaling of graph data to the flat torus. We utilize an efficient closed-form distance computation, parameterize the torus size and shear, and optimize both the layout and torus geometry with a stochastic gradient descent update scheme. Experiments on real and synthetic data demonstrate improvements over prior approaches in quality for graphs with toroidal structure, and a case study demonstrates utility on real-world data.

---


### 198. [Multidimensional Scaling by Stochastic Gradient Descent](https://arxiv.org/abs/2612.16898)

**<font color=#1a73e8>作者：</font>** Daniel Hangan, Stephen Kobourov, Jacob Miller  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Metric multidimensional scaling (MDS) is among the most widely used dimensionality reduction techniques, yet standard implementations still minimize stress using SMACOF, a full-batch majorization algorithm whose per-iteration time and memory costs are quadratic in the number of points. Stochastic gradient descent (SGD) offers a natural alternative that can reduce runtime and help avoid poor local minima, but no widely used MDS implementation takes advantage of it. We first develop SGD stress minimization for metric MDS of vector data and show that it matches or improves on the embedding quality of SMACOF while running substantially faster. Because a full sweep over all pairs remains quadratic, we then introduce a budgeted variant that performs a fixed, linear number of pair updates per epoch, along with a predictor, computed at fit time, of when this budget suffices to keep stress close to that of a full sweep. Spending the budget on all pairs within randomly drawn blocks of points, rather than on uniformly sampled pairs, makes better use of the cache and reaches the same stress in substantially less time. Both methods are released as open-source, scikit-learn-compatible implementations.

---


### 199. [SculptGS: Sculpting Gaussian Scene Edits into Refined Meshes](https://arxiv.org/abs/2612.16913)

**<font color=#1a73e8>作者：</font>** Bingzhi Fan, Wei Jing, Yaoteng Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D scene editing enables users to modify existing 3D content through instructions, providing a convenient way to create 3D assets. Reconstructing edited scenes into refined meshes can further enhance visual realism in game asset creation and shape fidelity in 3D printing. However, existing 2D-prior-guided editing methods fail to translate appearance-level fine details into explicit surface geometry, making it difficult to convert edited Gaussian scenes into refined meshes. To address this limitation, we propose SculptGS, a Gaussian Splatting-based 3D scene editing framework that accurately sculpts local details from the edited appearance into refined meshes. SculptGS first edits the Gaussian scene, leveraging high-fidelity rendering to produce rich visual details, and reconstructs a coarse mesh from the edited scene. Building upon this coarse mesh, we design MegaSculpt to preserve the overall structure while translating local appearance details into vertex displacements, yielding a refined mesh consistent with the edited appearance. We further introduce Gaussian Edit Consensus (GEC) to adaptively modulate Gaussian parameter updates via multi-view supervision reliability, providing more reliable visual guidance for MegaSculpt to sculpt local details. Experimental results demonstrate that SculptGS achieves improvements of 9.3\% and 28.0\% in edited appearance quality and mesh quality, respectively, over the corresponding second-best methods, validating the superiority of our approach. Code: this https URL

---


### 200. [Cross-Lingual Parity in Candidate-Job Matching: Twin-Rank Evaluation of Multilingual Resume Retrieval](https://arxiv.org/abs/2612.16923)

**<font color=#1a73e8>作者：</font>** Sai Yashwant, Shruti Bansal, Anurag Dubey 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When two resumes state the same skills and experience, the language they are written in should not change where the candidate ranks against an English job description. We call this property cross-lingual parity and test it as a retrieval-quality question. Resume language can also act as a stand-in for national origin, so ranking resumes lower because of language may amount to indirect discrimination.
We build a parallel synthetic corpus of 2,500 candidates, each rendered with identical content in English (EN), German (DE), French (FR), and Spanish (ES), plus 100 job descriptions in the same four languages. Our twin-rank protocol replaces one candidate's English resume with its non-English twin inside an otherwise English pool, then recomputes that candidate's rank and cosine similarity against the English job. We keep only pairs whose English cosine similarity is at least 0.5 and report blue-collar and white-collar results separately.
We compare a fine-tuned EmbeddingGemma staffing embedder with a public multilingual MPNet baseline. With English resumes, both models place the best same-role candidate in the top-10 for every job. After the language swap, this holds for only 0-1% of jobs with the fine-tuned model and 0-30% with the public baseline. The public model's German retention comes entirely from white-collar jobs (60%, against 0% for blue-collar).
A second test ranks pools in which every resume shares one language, across all 16 job-language and resume-language pairs. Same-role top-10 retention is 100% for the fine-tuned model and 85-100% for the public model. The failure is therefore specific to mixed-language pools, where one applicant's language differs from the rest. Real applicant pools are mixed, so we recommend twin-rank parity as the release check.

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-262](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
