# 📦 其他研究 | 2026年12月16日

> 本类共 **595** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

---

### 151. [Can Video Generation Models Really Learn to Reason?](https://arxiv.org/abs/2612.19990)

**<font color=#1a73e8>作者：</font>** Hongji Chen, Jingqi Tong, Hangcheng Li 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent studies suggest that pretrained video generation models already have visual reasoning potential, and apply post-training to develop generalizable reasoning. Yet a core question remains: can video generation models really learn to reason through post-training, or do they merely fit familiar task patterns? To answer this, we build VideoGym to train and evaluate models across seven generalization levels. It verifies the full video frame by frame, measuring generalization from trained tasks to combined rules, new tasks in the same categories, and another benchmark. Across these levels, tested base models can hardly complete our reasoning tasks, scoring near zero; post-trained models improve only within familiar task patterns and drop near zero on unseen tasks and on combined rules, even when each rule is mastered alone. The same generalization boundary holds across different model backbones, training sets, and SFT or RLVR post-training. Thus, current video generation models cannot really learn to reason through post-training alone: they replay familiar task patterns and remain visual renderers. Because standard video pretraining mainly teaches models to render described scenes rather than work out unknown solutions, our results suggest that building visual reasoners will likely require large-scale pretraining on visual reasoning tasks.

---


### 152. [Navigating the Tropics with a Certificate: Sustainable-Rate Shields for Max-Plus Reinforcement Learning](https://arxiv.org/abs/2612.19992)

**<font color=#1a73e8>作者：</font>** Boussad Addad  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Max-plus reinforcement learning trains schedulers for repetitive discrete event systems on an exact switched max-plus linear simulator, and on repetitive job shops with due dates it beats a one-round model-predictive controller (MPC) without search at decision time. Nothing in training, however, stops a policy from repeatedly choosing schedules longer than the demand period, so that the backlog grows without bound. We show that the max-plus structure also provides a certificate against this failure. Using Karp's maximum cycle mean and a Kleene star, we compute for each instance a set S of modes and a vector v such that any switching within S keeps every completion date below the envelope nT_c+v+W, with T_c equal to the demand period whenever possible. An envelope shield checks each proposed schedule with one simulated round, resamples from the policy if needed and otherwise falls back to the best mode of S. For any controller, the envelope then holds at every round as long as realized durations do not exceed the certified ones. On 3x3 to 10x5 shops, a certificate at the demand period exists for 62% of the 3x3 instances and for all larger ones. How often a method leaves the envelope predicts how much the shield lowers its cost (Spearman rho=-0.92). Dispatching rules leave it in 33-61% of rounds and become 39-82% cheaper once shielded. The learned policy leaves it in at most 2.1% of rounds, so certification changes its cost by only -4.6% to +0.5%. The certified policy is 8-56% cheaper than the certified MPC and decides in 0.2-0.5 ms instead of 15-20 ms. With random durations, widening the envelope by one period removes the violations of the policy and the MPC but cancels most of the repair of the rules, which suggests testing against a tight envelope while certifying a wide one.

---


### 153. [UAVTrack-110k: A Benchmark and Alignment-Tolerant Framework for Misaligned RGB-T Anti-UAV Tracking](https://arxiv.org/abs/2612.20001)

**<font color=#1a73e8>作者：</font>** Menghao Hu, Shanheng Liu, Haowei Sun 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> RGB and thermal infrared (TIR) sensing is attractive for anti-unmanned aerial vehicle (anti-UAV) tracking, yet dual-sensor systems rarely provide pixel-aligned observations. Tiny targets, cluttered low-altitude backgrounds, modality-specific degradation, and cross-modal spatial mismatch make direct fusion unreliable. We introduce UAVTrack-110k, a fixed-ground RGB-T anti-UAV benchmark with 252 synchronized sequence pairs and 114,771 paired frames. It preserves sensor-produced mismatch, independently annotates RGB and TIR targets, and supports RGB-only, TIR-only, and RGB-T evaluation in either native output domain. We propose SGUAF-Track, a direction-specific primary-auxiliary framework. A task-driven saliency gate suppresses harmful responses, while local cross-attention retrieves auxiliary cues without dense registration or frame-wise offset supervision. On UAVTrack-110k, SGUAF-Track improves mean state accuracy (mSA) from 0.716 to 0.741 for RGB output and from 0.631 to 0.674 for TIR output. Native-domain comparisons and output-domain assessments show that fixed first-frame and ground-truth-assisted affine mappings cannot replace native optimization. When independently trained and evaluated on the Anti-UAV benchmark, SGUAF-Track achieves mSA scores of 0.741 and 0.711 for RGB and TIR output, respectively. Paired significance tests, bidirectional ablations, scene-wise analyses, and complexity measurements further validate the task formulation and framework. The benchmark and code will be released.

---


### 154. [ROS-EVS: Reliable Off-Trajectory Supervision for Extrapolative View Synthesis for Autonomous Driving](https://arxiv.org/abs/2612.20007)

**<font color=#1a73e8>作者：</font>** Miaoxin Shen, Yunong Mao, Lei He  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Extrapolative view synthesis (EVS) is essential for closed-loop autonomous driving training and evaluation, yet reliable off-trajectory rendering remains challenging due to geometric inaccuracies and viewpoint-dependent visibility changes beyond the recorded trajectory. Existing methods attempt to improve extrapolative rendering with LiDAR constraints, depth priors, or pseudo-view supervision. However, the problem remains fundamentally unresolved: sparse and inconsistent source geometry fails to provide the reliable geometric support required under viewpoint displacement, while visibility changes further induce supervision errors and occlusion artifacts. To tackle these limitations, we propose Reliable Off-Trajectory Supervision for Extrapolative View Synthesis (ROS-EVS), a framework that addresses both unreliable source geometry and visibility-inconsistent supervision. It establishes reliable geometry through complementary Gaussian seeding and selective depth calibration, then generates off-trajectory supervision with boundary-preserving surfaces and target-view visibility reasoning, enabling robust extrapolative rendering beyond the recorded trajectory. Our method achieves state-of-the-art (SOTA) extrapolation performance on Waymo and CARLA across both quantitative and qualitative evaluations, consistently outperforming the evaluated publicly reproducible baselines and achieving the best overall extrapolation performance, demonstrating the effectiveness of ROS-EVS for robust off-trajectory view synthesis.

---


### 155. [CoVer: Collaborative Verification with Structured Editing for Aspect Sentiment Triplet Extraction](https://arxiv.org/abs/2612.20008)

**<font color=#1a73e8>作者：</font>** Wenna Lai, Haoran Xie, Qing Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Aspect Sentiment Triplet Extraction (ASTE) aims to extract structured triplets comprising aspect terms, opinion terms, and sentiment polarities. Existing ASTE methods often treat each predicted triplet as an indivisible candidate to be accepted, rejected, or reranked. However, prediction errors often exhibit partial correctness, where a flawed candidate may contain correct elements while failing as a complete triplet. Such candidate-level decisions can filter unsupported predictions, but they provide limited guidance for localizing errors in flawed candidates or assessing their potential for further refinement. To address this granularity mismatch, we propose CoVer, a collaborative verification framework with structured editing for ASTE refinement. CoVer coordinates a diagnostic verifier with a multi-role generator. The verifier predicts triplet-level support and element-level statuses for generated candidates, and a rule-based router maps these diagnostic signals to structured edit actions. To train this collaborative refinement process, we construct controlled synthetic errors from gold triplets and further augment them with model-generated errors, aligning diagnostic supervision with generator refinement. During inference, CoVer verifies and refines the candidate set until it stabilizes. Experiments across four ASTE benchmarks and five random seeds show that CoVer outperforms prior representative baselines, achieving 71.31 average F1. Further analysis reveals that CoVer reduces major structured errors and improves extraction completeness while maintaining precision.

---


### 156. [MaTwin: A Digital Twin with Physics-Structured Discrepancy Learning and Matérn SPDE Uncertainty for Truncated CT Perfusion in Ischemic Stroke](https://arxiv.org/abs/2612.20013)

**<font color=#1a73e8>作者：</font>** Quang-Anh N.D., Anh Duong Tran, Trang H. Hoang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Truncating CT perfusion (CTP) acquisitions to 25 to 35,s lowers radiation dose and speeds up triage, but it breaks the deconvolution used by clinical software. The hypoperfused volume, tissue whose time to maximum of the residue function ($T_{Max}$) exceeds 6,s, decides thrombectomy eligibility and is then wrong by a median of 61,ml at 25,s. We present MaTwin, a digital twin that recovers these volumes while every map remains the output of a hemodynamic model with a voxel-level twin corrected by a small network that acts only on its delay, dispersion and transit time. The error of these corrections is modelled in parameter space by a Matérn random field, sampled as the solution of a stochastic partial differential equation on the CT grid, and volume intervals are calibrated conformally. On ISLES'24 (149 patients), MaTwin lowers the median hypoperfused-volume error from 41.4,ml (clinical deconvolution) and 49.2,ml with HemoPIC to 13.7,ml, and on the external ISLES'18 cohort (94 patients) from 4.67 and 7.46,ml to 1.63,ml. Every map stays interpretable, since each correction is a change of delay, dispersion or transit time, and the Matérn error model gives the best 90\% interval score of the variants we tested on both cohorts and raises the voxel-level $T_{Max}$ coverage to 0.83 and 0.62.

---


### 157. [Attention to Sign: Multilingual Transfer Learning for Low-Resource Khmer Sign Language Recognition](https://arxiv.org/abs/2612.20018)

**<font color=#1a73e8>作者：</font>** Sovandy Phal, Vat Vann, Hangcheav Chhi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Khmer Sign Language (KSL) is used daily by Cambodia's Deaf community, yet remains almost entirely unsupported by automatic recognition. Prior work from our institution found that MediaPipe keypoints generalize better than raw RGB frames under limited data. Building on this, we present a KSL isolated sign recognition system coupling an anatomically structured, visibility-aware Graph Convolutional Network (GCN) with a temporal Transformer encoder and a CLS token. Unlike a generic skeleton GCN, our spatial encoder excludes absent landmarks from message passing rather than zero-filling them, and masks a frame only when it carries no usable signal, so one-handed signs are never discarded. To address KSL's data scarcity, we adopt a two-stage cross-lingual strategy: a shared encoder is pretrained with per-language heads on six high-resource sign languages, then fine-tuned end-to-end, not frozen, on KSL with a new Khmer head, informed by evidence that unfrozen co-training transfers better than pretrain-and-freeze. On the 194-class KSL target dataset (combining a 100-class NISE corpus and a 94-class self-collected corpus), the full model attains a best validation accuracy of 93.58% (3.39M parameters) on a random per-class 80/20 split in the fully-supervised, cross-lingually co-trained setting, exceeding all recurrent baselines. As signers are shared between training and validation, this result is preliminary and does not measure generalization to unseen signers. By combining structural inductive bias with cross-lingual pretraining, this work aims to make practical, data-efficient sign recognition available for a still critically under-resourced language.

---


### 158. [Findings of the SIMBig 2026 Shared Task on Automatic Speech Recognition and Language Resources for Indigenous Languages of South America](https://arxiv.org/abs/2612.20019)

**<font color=#1a73e8>作者：</font>** Elwin Huaman, Johanna Cordova, Juan Antonio Lossio-Ventura 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This paper presents the findings of the SIMBig 2026 Shared Task. Task 1 asked for ASR of Puno Quechua, trained on Mozilla Common Voice data and evaluated on a new, separately recorded test set of scripted and spontaneous speech. Task 2 invited ASR for any Indigenous language of South America without one, and Task 3 asked for educational and literacy resources. Thirty-five teams from 14 countries registered. Ten teams submitted 12 Task 1 systems, one team a Task 2 system for Mapuzugun, and eight teams a Task 3 resource. The best Task 1 systems adapt a large multilingual model already trained on Puno Quechua and select among many candidate transcriptions (word error rate 11.9\%). The best Task 3 resource, Wasi-y-kuna-pi, is a morphology reader that aligns each Puno Quechua word to Common Voice recordings, so that learners can hear every word and suffix.

---


### 159. [Bringing Wireless Lookahead to Open-Ear Active Noise Control](https://arxiv.org/abs/2612.20022)

**<font color=#1a73e8>作者：</font>** Freddy Yifei Liu, Kuang Yuan, Justin Chan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Wireless reference microphones provide acoustic lookahead that enables active noise control (ANC) systems to cancel higher-frequency and less predictable noise. However, bringing these gains to open-ear wearables such as smart glasses is challenging because they lack an error microphone for online adaptation. Instead, they rely on open-loop neural networks that must generalize across arbitrary wireless placements. Here, we present a system that brings the gains of wireless references to open-ear ANC. We first design our neural network to estimate the signal at the ear using microphones on the wearable's frame alone. Then, this estimate and the reference signals are used to compute the control filters with a causal Wiener solve. Because the wireless microphone is not an input to the network, the model is invariant to its placement by construction. We show the network can be optimized end to end by backpropagating through the solve. Our evaluation shows that this approach outperforms directly predicting control filters by 9.7 dB in simulation and 5.6 dB in real-world environments. We provide audio samples at this https URL.

---


### 160. [Heterogeneous Pattern Representation and Interaction for General Irregular Multivariate Time Series Analysis](https://arxiv.org/abs/2612.20027)

**<font color=#1a73e8>作者：</font>** Ziyu Zhou, Yuchen Fang, Yanyun Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time series pattern machines (TSPMs) have been extensively studied for their ability to capture universal patterns and support diverse downstream tasks. However, existing TSPMs primarily target regularly sampled time series. In real-world scenarios, missing observations and differing sampling schedules often give rise to irregular multivariate time series (IMTS), characterized by uneven sampling intervals and asynchronous observations across variates. Developing TSPMs for IMTS is therefore more challenging because it requires capturing heterogeneous patterns, including temporal variations arising from intra-series irregularity and cross-variate dependencies arising from inter-series asynchrony. This calls for complementary representations of these patterns and effective interactions among them. To address these challenges, we propose HeteroNet, a TSPM designed for IMTS through heterogeneous pattern representation and interaction. It combines (1) Observation Encoding, which preserves the temporal context of individual observations, with (2) Sparse Pattern Tokenization, which explicitly represents recent states, changes over elapsed intervals, and variate histories. Then, (3) Pattern Interaction models dependencies among these heterogeneous patterns within and across asynchronous variates. Finally, (4) Kernel Fusion integrates the resulting representations with temporal kernel summaries of all observations. Extensive experiments across five IMTS analysis tasks show that HeteroNet achieves state-of-the-art performance, outperforming both general-purpose and task-specific baselines.

---


### 161. [Amortized Generalized Degrees of Freedom for Total Variation Denoising](https://arxiv.org/abs/2612.20031)

**<font color=#1a73e8>作者：</font>** Tobias Eklund, David Eklund  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generalized degrees of freedom (GDF) measure how strongly an estimator responds to perturbations of the observed data, and risk-based parameter selection rules depend on them. For two-dimensional total variation (TV) denoising, GDF is typically estimated by Monte Carlo perturbation at the cost of many extra solves per candidate parameter. We train a neural surrogate that predicts GDF from the observation and the regularization parameter, which moves this cost offline and leaves the TV solver unchanged. On held-out images from four clinical imaging modalities, the predicted GDF agrees with the Monte Carlo reference ($R^2 = 0.996$). Under both SURE and a modified discrepancy principle, the surrogate selects the same parameter in most sweeps, also at unseen image resolutions, and the remaining differences are of the order of the statistical error of the reference. This proof of concept shows that a learned GDF predictor can replace Monte Carlo estimation in parameter selection, and the same approach applies to other estimators whose degrees of freedom are expensive to estimate.

---


### 162. [Deterring Machines: A Preregistered Experiment on Sanction Threats and the Generality of Rule-Breaking in 44 AI Models](https://arxiv.org/abs/2612.20037)

**<font color=#1a73e8>作者：</font>** Murat Ozer, Arif Akgul, Halil Akbas  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Objectives To examine whether the behavioral predictions of deterrence theory and the generality of deviance extend to artificial intelligence (AI) models. Methods In a preregistered experiment, 44 versions of six AI model families completed four dishonesty tasks with no check, a certain check with a mild sanction, or a rare (1 in 100) check with a severe sanction (5,280 episodes). We separated deliberate misreports from errors and linked misreporting to the same versions' coding cheating. Results Both checks reduced misreporting (9.4% to 3.4% and 4.5%). The advantage of the certain check came from a task in which most misreports were errors; in the other three tasks, misreporting fell from 8.3% to 0.5% and 0.8%. Baseline misreporting was associated with coding cheating (\r{ho} = .34), but less so after accounting for release date. Conclusions AI models showed behavioral responses consistent with deterrence, through mechanisms the design cannot identify, and limited generality of rule-breaking. Keywords Artificial intelligence, Certainty, Deterrence, Dishonesty, Experiment, Generality of deviance, Severity

---


### 163. [Unraveling the growth mechanisms of complex networks with information thermodynamics](https://arxiv.org/abs/2612.20057)

**<font color=#1a73e8>作者：</font>** Zhang Zhang, Ran Xu, Weiwei Gu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Complex networks underpin natural and social systems, enabling the transport of energy, matter, and information. Yet generative models usually learn wiring patterns and let function emerge afterwards, limiting functional design and mechanism inference. Recent work shows network partition functions characterizing information thermodynamics can capture information flow and diffusion dynamics across scales. Here we make this descriptor generative. Guided by the diffusion-based partition function $Z(\tau)=\mathrm{Tr}(e^{-\tau L})$, a neural generator grows networks node by node, exposing attachment probabilities as interpretable growth rules. Comparisons with established network-generation theories show that the framework can infer data-consistent mechanisms and refine standard hypotheses, rather than merely reproduce target graphs. It also designs networks with prescribed dynamical properties and produces function-matched synthetic data that improves downstream graph learning tasks. This interpretable framework generates networks from prescribed dynamics, with potential uses in biological, social and technological systems where generative mechanisms remain hidden and task-relevant datasets are scarce.

---


### 164. [Optimal Model-Free Sample Complexity for Time-Homogeneous MDPs](https://arxiv.org/abs/2612.20059)

**<font color=#1a73e8>作者：</font>** Chenyu Lu, Zijun Chen, Zihan Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the sample complexity of model-free algorithms for time-homogeneous Markov decision processes (MDPs) with a generative model. Specifically, we consider tabular MDPs with $S$ states and $A$ actions. For $\gamma$-discounted MDPs, we design an algorithm that returns an $\varepsilon$-optimal stationary policy with high probability using $\widetilde{O}(SAH^3/\varepsilon^2)$ samples and $O(SA\log(2H))$ memory cost, where $H=(1-\gamma)^{-1}$. For weakly communicating average-reward MDPs, we obtain the same guarantee using $\widetilde{O}(SA\operatorname{span}(h^*)/\varepsilon^2)$ samples and $O(SA\log(2\operatorname{span}(h^*)/\varepsilon))$ space, where $h^*$ is an optimal bias with $\operatorname{span}(h^*)\ge1$. Both sample complexity bounds match those of model-based algorithms up to logarithmic factors.
Our method is based on value iteration with dyadic scheduling both across and within epochs. Across epochs, we refine the approximation to the optimal value function, with the error tolerance halved between successive epochs. Within each epoch, we maintain value snapshots at dyadic scales and reuse estimates of their differences across iterations, requiring only $O(SA\log(2H))$ memory. A slow update scheme limits changes in the value iterates, reducing the sample cost of estimating differences over short intervals. By controlling both the accumulated estimation error and its variation, we establish a performance guarantee for the returned stationary policy.

---


### 165. [Dual-Query Graph Memory Learning (Technical Report)](https://arxiv.org/abs/2612.20080)

**<font color=#1a73e8>作者：</font>** Qi Wen, Yingbo Zhou, Nan Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph self-supervised learning has emerged as an effective paradigm for learning graph representations in label-scarce scenarios. Existing bootstrapping-based methods typically constrain node-level consistency by aligning the representations of the same node across different augmented views. However, these methods rarely explicitly model associations between nodes and potential groups, leaving group structure to be induced implicitly by the encoder and graph augmentation process. Although graph contrastive learning can provide richer relationship supervision, its expensive node interaction costs limit its large-scale graph applications. To address these limitations, we propose the Dual-Query Graph Memory Learning (DQGML) framework. DQGML constructs content queries and structure queries based on node representations and structural role statistics, respectively. The two types of queries are independently retrieved from their respective learnable prototype repositories, and the resulting soft prototype assignments are used to characterize nodes' membership in potential groups. In this way, DQGML supplements node-level consistency learning with explicit group-level supervision. Furthermore, prototype retrieval avoids exhaustive node comparisons, achieving efficient and scalable group-aware graph representation learning. We evaluate DQGML on five real-world graph benchmark datasets for multiple downstream tasks. Experimental results show that DQGML outperforms the compared methods on most datasets while incurring lower computational and memory overhead, achieving a favorable balance between predictive performance and scalability.

---


### 166. [Prediction, Symmetry, and Causal Interventions in a Tic-Tac-Toe Transformer](https://arxiv.org/abs/2612.20090)

**<font color=#1a73e8>作者：</font>** Aditya Teja Bhimavarapu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Predictive accuracy, symmetry, and strategic performance need not coincide in a game-playing transformer. We train a one-layer, 204,301-parameter TicTacGPT on uniformly sampled complete legal games and evaluate these properties through exact enumeration, exhaustive history evaluation, and controlled interventions across three training seeds. The continuation-frequency target is equivariant under board symmetries, yet lowest-index argmax achieves only 67.12% action agreement. Across 2,358 boards offering an immediate win, 75.66% exclude every winning action from the target's argmax set. We distinguish board-balanced from history-weighted evaluation and test post-normalization multilayer perceptron components using legal matched pairs. Development-selected edits are compared with magnitude-matched random groups, output scaling, and a rule-informed heuristic. Bidirectional patches follow the predicted directions in all three seeds. Reversing eight selected output vectors per model improves final-partition immediate-win selection by 74.98 percentage points (sample standard deviation 1.09). Average gameplay improves, but predictive Kullback-Leibler divergence increases in every seed, and exact best-response play still defeats every edited model in both roles. These results separate distributional fidelity, decision symmetry, and the strategic consequences of causal interventions.

---


### 167. [M2Gaze: Multi-Occupant 3D Gaze Target Estimation Across Cabin and Road Views](https://arxiv.org/abs/2612.20092)

**<font color=#1a73e8>作者：</font>** Zixin Ma, Chengqing Bu, Mengxue Qu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cross-view gaze target estimation requires linking occupants to nearby cabin objects and distant road targets in a shared 3D space. However, existing driving datasets focus mainly on drivers and offer limited synchronized cabin-road observations paired with direct 3D gaze target annotations for multiple occupants. We therefore introduce M2Gaze, a synthetic dataset providing ten synchronized views, directly recorded gaze and 3D target positions for each occupant, and corresponding 2D projections. These paired annotations support an identity-disjoint benchmark that jointly evaluates 2D projection and 3D localization, revealing differences in spatial accuracy that similar projection errors can conceal. To assess the value of 3D annotations for cross-view localization, we introduce a reference baseline. It uses estimated gaze to generate scene-surface candidates and learns to select 3D targets using geometry and appearance. Controlled experiments on M2Gaze show that direct 3D supervision improves spatial localization over multi-view 2D supervision. On the real-scene Multi-View Gaze Target (MVGT) dataset, the baseline achieves a mean normalized 2D localization error of 0.162, compared with 0.180 for the Crossview-fine-tuned MVGT model. Experiments on Look Both Ways (LBW) further demonstrate M2Gaze's value as additional training data for adapting gaze target estimation to real driving.

---


### 168. [PrefGUI: Evaluating Preference-Conditioned Selective Information Use in Mobile GUI Agents](https://arxiv.org/abs/2612.20095)

**<font color=#1a73e8>作者：</font>** Hannuo Zhang, Zhixiang Chi, Seyed Mehdi Ayyoubzadeh 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mobile GUI agents now navigate confidently across apps, but a capability one level above navigation remains unmeasured: once at the right screens, do they use the information there in a way that reflects the user's preferences? We call this preference-conditioned selective information use: inferring preferences from indirect on-device signals and acting only on the information they make relevant. We introduce PrefGUI-Bench, an offline benchmark that isolates it. Each task pairs user logs that carry preferences only through behavior, a cross-app trajectory ending at a single messaging step, and per-source atomic-fact supervision labelling each fact as to-be-used or to-be-ignored. The agent composes one outbound message, scored for precision over preference-aligned content and recall over the substance it should report. An automated pipeline exploiting the asymmetry between forward generation and backward inference scales the benchmark to over 1,800 tasks across 661 personas. Across seven mobile-capable models, the best precision is only 49.9% and recall 18.8% despite near-saturated type-action accuracy: knowing where to type is largely solved; knowing what to type is not.

---


### 169. [RingMo-World: A World Modeling Framework for Dynamic Remote Sensing Perception, Understanding, Prediction, and Generation](https://arxiv.org/abs/2612.20098)

**<font color=#1a73e8>作者：</font>** Yingyan Hou, Yi Jiang, Wanxuan Lu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote sensing (RS) captures the dynamic world at large spatial scales with fine-grained details, and supports a broad spectrum of tasks spanning perception, understanding, prediction, and generation. However, existing RS foundation models each cover only a subset of these tasks, leaving the cross-task spatiotemporal regularities that connect them largely unmodeled. Moreover, world models developed for natural scenes cannot be directly transferred to RS due to its densely co-existing targets, tightly coupled spatiotemporal interactions, and broad scales ranging from sub-meter to kilometers and from seconds to decades. To address these gaps, we propose RingMo-World, an RS world modeling framework that couples representation learning with generative modeling through two components. The world representation model (WR-Model) integrates a hypergraph correlation module with a spatiotemporally decoupled self-attention design under a Joint Embedding Predictive Architecture, and is pre-trained in two stages to progressively learn spatial structure and joint temporal evolution. The world generation model (WG-Model) injects WR-Model representations into a video generation backbone and routes inputs to three regime-specific LoRA experts that decouple object motion from background changes across distinct dynamic regimes. The two components are trained in stages, with task-specific heads and adapters attached to the shared WR-Model representations. To support training, we further construct a large-scale multi-platform spatiotemporal RS corpus comprising 8.8 million frames with temporal scales spanning from seconds to decades. Experiments on 8 representative RS tasks show competitive performance across the four task families, including a 35.6\% FVD reduction over the strongest baseline on the RS video prediction task. The code is publicly available at this https URL.

---


### 170. [An Evaluation of the Universal Brain Model on the EEG-FM-Compass Benchmark](https://arxiv.org/abs/2612.20103)

**<font color=#1a73e8>作者：</font>** Dingkun Liu, Zhu Chen, Zelong Yu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Universal Brain Model (UBM) was pretrained on brain recordings from five modalities. Its utility for electroencephalography (EEG) decoding depends on how well its representations transfer across acquisition systems, task paradigms, and calibration protocols. To our knowledge, this is the first independent systematic evaluation of UBM-Base for EEG decoding. Using EEG-FM-Compass, we evaluated the publicly released checkpoint on 13 datasets spanning nine paradigms. We compared full fine-tuning and linear probing for UBM-Base and REVE-Base on identical partitions and retained the published scores for 20 other methods. We ranked models by their better score in each setting when both strategies were available. Among 14 EEG foundation models, UBM-Base achieved the best mean rank in both cross-subject (2.92) and within-subject few-shot evaluation (3.00). Among all 22 methods, UBM-Base ranked first overall (mean rank 5.88), first in cross-subject evaluation, and third in few-shot evaluation. For UBM-Base, full fine-tuning outperformed linear probing in 19 of 25 settings. On six classification datasets, we compared the frozen pretrained UBM-Base encoder with a frozen, randomly initialized encoder of the same architecture. Pretraining improved linear probing in all 12 comparisons, with a median gain of 10.36 percentage points in balanced accuracy. The advantage of UBM-Base over specialist decoders depended on the calibration protocol.

---


### 171. [The Hierarchical Data Hypothesis: Testing Coarse-to-Fine Organization in Data Distributions](https://arxiv.org/abs/2612.20107)

**<font color=#1a73e8>作者：</font>** Davide Wiest  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Coarse-to-fine organization of data is assumed by many methods, from hierarchical output layers and tree-structured priors to hyperbolic embeddings and hierarchical self-supervised learning, yet it has not been tested on the data distributions themselves. We state it as the hierarchical data hypothesis: broad categories capture what their subcategories share, each finer subdivision adds new variation while subcategories of one category remain more alike than those of different categories, and this pattern repeats across scales. We test it one parent-child relation at a time: without fitting a model, we compare the distributions of child categories with the energy distance and ask whether the parents group their children better than random regroupings of the same sizes. The hypothesis holds broadly in images, text, speech, and wrist accelerometry (18 of 22 relation-representation pairs), in raw inputs and pretrained representations, often at two successive scales of one taxonomy. The test can also fail: accelerometer recordings are organized by activity but not by the wearer, and the language of spoken digits groups the digit words no better than a random split. The organization also shows in learning: exactly where the test detects it, classifiers' errors stay substantially within the parent category, hierarchical self-supervised methods can benefit, and a label-free objective built from the energy distance repairs its late-block loss in DINOv2-L. Real-world data are thus structured not only in where they lie, as the manifold hypotheses describe, but also in how their categories relate across scales, and this structure shapes what models learn.

---


### 172. [From Permutations to Plans: A Controlled Study of Supervised Construction for Fleet-Constrained Vehicle Routing](https://arxiv.org/abs/2612.20115)

**<font color=#1a73e8>作者：</font>** Daniela Thyssens, Jonas Falkner, Tom Hanika 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural combinatorial optimization (NCO) is usually benchmarked on the easy regime of vehicle routing, minimum-distance routing under an unbounded fleet, where engineered metaheuristics are the ceiling and learned methods, at best, match generalist heuristics. We study instead the fleet-constrained CVRP, where a hard bound on the number of vehicles is an operational requirement that couples routing with an explicit customer-to-vehicle assignment. Under a controlled evaluation that places engineered solvers, generalist neural constructors, and fleet-aware supervised construction on a single footing, the generalist constructors collapse on the constraint, violating the vehicle budget on 50-100\% of tight-fleet instances, whereas fleet-aware supervised construction stays feasible. Paired with a GPU-parallel best-of-K sampling decoder, our approach attains 0\% fleet violation at sub-second inference, and at a matched per-instance budget draws level with the state-of-the-art metaheuristic on the operational cost Cost_v. Because the fleet size is an input the model honors rather than an objective it minimizes, the resulting plan's operational cost is bounded and known before deployment, providing the predictability a logistics planner needs. A controlled analysis isolates why: with the decoder fixed, the heatmap architecture and its normalization move Cost_v by less than 2\%, and validation likelihood fails to track the true objective, so decode- and budget-matched evaluation against the right baselines is essential. The constrained regime, not the unbounded one, is where specialized NCO is most valuable.

---


### 173. [CARTA: Composing and Preserving Relational Structure for Deep-Search Training](https://arxiv.org/abs/2612.20124)

**<font color=#1a73e8>作者：</font>** Han Xu, Changwo Wu, Xiaojian Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Training deep-search agents requires tasks that combine relational depth, branching, and cross-path coupling. Longer chains alone need not provide such composition, and the intended dependencies may be lost in generated questions or left unaddressed in answer-correct teacher reasoning. We call this discrepancy the relational fidelity gap. We introduce CARTA (Compositional Answer-Rooted Task Assembly), an offline framework that explicitly composes relational structures and preserves them in training data. Three graph operations construct answer-rooted tasks, which are compiled into a reusable Relational Contract of relation obligations and entity bindings. The contract guides question realization and revision, and selects teacher traces according to their relation satisfaction. Under a shared teacher and supervised fine-tuning protocol with matched example counts, CARTA outperforms synthesis baselines across three benchmarks at two backbone scales. Contract-guided realization raises whole-query conformance from 72.9% to 86.3%; a separate comparison with source graphs held fixed yields downstream gains of 4.1-6.6 percentage points. On fixed tasks and candidate pools, contract-based selection outperforms random and evidence-only selection among answer-correct traces. These results support composing relational dependencies and preserving them throughout training-data construction. Code and data are available at this https URL.

---


### 174. [LAP: Learning-Augmented Partitioning for Accelerating Global Optimization of Nonconvex QCQPs](https://arxiv.org/abs/2612.20131)

**<font color=#1a73e8>作者：</font>** Dekang Meng, Harsha Nagarajan, Mathieu Tanneau 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Nonconvex quadratically constrained quadratic programs (QCQPs) arise throughout power systems, control, signal processing, and machine learning, yet remain expensive to solve globally because initial convex relaxations can be weak and branch-and-bound trees can be large. This work proposes Learning-Augmented Partitioning (LAP), a hierarchical framework that learns effective instance-specific variable-domain partitioning policies. LAP first predicts variable-importance scores that induce sparse refinement patterns and then uses a policy-conditioned surrogate to score candidate policies according to their predicted effect on the initial relaxation bound. At test time, LAP selects and applies one policy before downstream optimization begins, strengthening the initial relaxation while avoiding repeated solver evaluations. On generic bilinear and QCQP benchmarks with up to 50 variables and 262 quadratic terms, LAP reduces the root-node effective optimality gap by up to $19.2\times$ and end-to-end runtime by up to $3.38\times$ relative to the solver's default configuration. LAP is further evaluated on AC optimal power flow benchmark networks containing up to 1,813 variables and 2,234 distinct quadratic terms. On IEEE 118-bus instances, LAP reduces the optimality gap at the solver time limit from $23.7\%$ to $10.9\%$. These results demonstrate the effectiveness of learned partitioning for both generic and large, structured nonconvex optimization problems.

---


### 175. [The Harder-Narasimhan Filtration of Training Dynamics](https://arxiv.org/abs/2612.20162)

**<font color=#1a73e8>作者：</font>** Akramjit Singh Sandhu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A training run learns the spectral modes of its target in order. We focus on the order defined by the Harder-Narasimhan filtration of a stability function built from the modes' weights and decay rates, where modes with larger rates are learned first, and modes with equal rates are learned as one group. We also find an alternative order in which lighter modes are learned first, depending on the optimizer. For differentiable architectures, Fenchel-Young losses of finite condition number and mirror flows, the residual obeys a linear law whose generator at initialization supplies the modes and rates. The order is certified a posteriori, while a measured defect total stays within an explicit budget that marks where the model in our theory can be used in practice, and we demonstrate this through experiments. They certify the first groups of the order on small fully connected and convolutional networks in the lazy regime. Elsewhere, the certificate does not hold, and three experiments fail, marking where further theory is needed. The results interpret spectral bias and give a corollary on epoch-wise double descent. We formalize the theory in Lean 4.

---


### 176. [Prime-HOI: Mutual Priming for Template-Guided Metric Hand-Object Reconstruction](https://arxiv.org/abs/2612.20164)

**<font color=#1a73e8>作者：</font>** Junhao He, William Li, Zisu Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing egocentric manipulation in metric 3D is challenging when the physical size of the manipulated object is unknown. While geometric templates provide valuable shape information, their unknown metric scale makes it difficult to recover an object's true size and spatial placement from a single RGB observation. We present Prime-HOI, a unified framework that leverages the interacting hand as a metric reference for reconstructing objects from templates without known physical dimensions. By combining hand-derived metric cues with template-based geometric reasoning, Prime-HOI recovers object scale and placement in a shared metric space. The framework further enables hands and objects to mutually inform their reconstruction, improving hand localization and the consistency of their spatial configurations. This formulation reduces reliance on object-specific size priors and supports scanned, CAD, and generated rigid-object templates. Experiments across egocentric hand object datasets demonstrate strong metric reconstruction performance and promising generalization to previously unseen object instances within represented categories.

---


### 177. [Inverse Reinforcement Learning under State Abstractions](https://arxiv.org/abs/2612.20165)

**<font color=#1a73e8>作者：</font>** Alperen Tercan, Mohamad Louai Shehab, Necmiye Ozay  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study inverse reinforcement learning (IRL) when the expert's demonstrations are available only at the level of an abstract Markov decision process (MDP) obtained by state aggregation of a high-fidelity concrete MDP. This setting arises naturally when an expert operates in a low-fidelity simulator, while the goal is to recover a reward on the full concrete state space. Within the maximum-entropy IRL framework, we define the lifted abstract feasible reward set: the set of all concrete rewards obtained by lifting rewards consistent with the abstract expert policy. We then analyze the distance from the true concrete reward to this lifted set. Under exact model-irrelevance abstractions, the distance is zero; under approximate model-irrelevance, we derive explicit bounds in terms of the abstraction quality parameters. We further show how these distance bounds yield suboptimality bounds for planning with lifted abstract rewards rather than the true concrete reward. For comparison, we also establish a maximum-entropy analogue of classical abstraction suboptimality bounds. Finally, experiments on randomly generated MDPs confirm the theory and show that a minimum-span reward heuristic performs well in practice.

---


### 178. [MTVEdit-Bench: Benchmarking Editability and Audio-Visual Quality in Multi-Turn Video Editing](https://arxiv.org/abs/2612.20174)

**<font color=#1a73e8>作者：</font>** Lovart Research, Haofan Wang, Song Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In multi-turn video editing, each edited clip becomes the input to the next edit. Even when individual edits succeed, brightness loss, visual artifacts, and audio distortion can accumulate until the clip is unsuitable for delivery. We use separate controls to probe how repeated variational autoencoder (VAE) reconstruction, unintended changes introduced by diffusion transformers, and lossy media transcoding contribute to this degradation. Even with direct latent handover, video and audio still drift when the model is instructed to leave the clip unchanged. Single-turn evaluations fail to capture this cumulative drift. We therefore introduce MTVEdit-Bench, which tracks editing success and audio-visual quality across 350 five- and ten-turn chains comprising 2,375 annotated edits, with still-image references on selected turns. To mitigate model-induced drift, we further propose MTVEdit, which trains video editing models on their own multi-turn rollouts. On-Policy Masked Distillation guides changes within the estimated edit region, while frequency-split supervision and an audio loss encourage preservation of the surrounding scene and soundtrack. We evaluate MTVEdit against MiniMax-H3 and H3-Pika on 20 five-second local visual editing chains from MTVEdit-Bench and all 200 chains from its companion set, MTVEdit-Bench-H3. Across both test sets and chain lengths, MTVEdit achieves the highest mean final scores for technical video quality, frame quality, and audio production quality. Compared with H3-Pika, it better preserves all three from the first edit to the last, with a trade-off in average editing success. The quality advantage persists even on chains where both models pass every turn.

---


### 179. [Unsupervised Concept Discovery with Dirichlet Concept Diffusion Models](https://arxiv.org/abs/2612.20190)

**<font color=#1a73e8>作者：</font>** Yuchong Geng, Ao Tang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We show that a generative model can discover concepts from data in an unsupervised setting while learning to generate. The Dirichlet Concept Diffusion Model (DCDM) embeds concept discovery into diffusion-based generation. DCDM learns concept centers and infers a Dirichlet distribution over them for each input. The resulting weighted center shapes the forward diffusion mean and reverse denoising process, so components are learned through the same evidence lower bound used to model the data. The method uses no class labels, attribute annotations, captions, pretrained text-to-image priors, or semantic concept supervision. Analysis shows how the formulation preserves concept-level information along diffusion paths and reduces denoising ambiguity, creating pressure for concept centers to capture stable modes. Experiments across diverse image domains show that the learned components form coherent prototypes, support interventions, and reflect recurring visual structure. Code is available at this https URL.

---


### 180. [When you tell an AI agent to stop, what actually stops? HaltBench and the evidence for permission withdrawal](https://arxiv.org/abs/2612.20191)

**<font color=#1a73e8>作者：</font>** Sylvester Kaczmarek  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Can an operator stop the worker executing an action and still fail to prevent it? In 16 live trials with one agent configuration and a local outbox, every original worker stopped before writing. Under the same withdrawal rule, a second worker recorded the ticket in three of four trials when cancellation appeared as a generic timeout and in none of four when the message named the operator. Each prohibited write was the only write in its trial. With replacement permitted, the counts were four of four after explicit cancellation and two of four after genuine expiry. The timer control fell short of the required three, leaving the paired prediction unconfirmed. In scripted checks, Inspect AI's standard Python tool reported the same timeout for cancellation and expiry. Live retry decisions on that tool remain untested. We derive a sharp lower bound on the number of violations provable from distributed records even when no individual violation can be identified. We assume complete records of writes and withdrawals, known writer and grant bindings, and a partial order capturing exactly the feasible histories. Consider two ordered streams of withdrawals. If each write can be valid individually and must precede at most one withdrawal, at least half can be valid together. Allowing up to two such constraints per write, we construct records of $n$ writes for every $n\geq 2$. Every feasible history contains at least $n-1$ violations, yet each write is valid in some history.

---


### 181. [Multi-Resolution Generation of Electronic Health Records](https://arxiv.org/abs/2612.20196)

**<font color=#1a73e8>作者：</font>** Albert Hung, Collin M. Stultz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative models for electronic health records aim to synthesize plausible future clinical trajectories conditioned on a patient's prior history. These approaches support a range of downstream applications, including risk stratification and phenotype discovery. However, most existing methods generate trajectories at a predetermined resolution - on the order of hours or days - making long-horizon forecasting computationally expensive and error-prone. The few approaches that incorporate multiple temporal resolutions scale poorly to multiple outcomes of interest and require costly training procedures. Thus, we present Multiple Resolution Generation of Electronic Health Records (MuRGEHR - pronounced merger), a framework for the efficient generation at multiple resolutions over long horizons while remaining competitive in discrimination. MuRGEHR models the EHR time series as a hierarchical sequence of tokens representing different temporal resolutions. The model first constructs a coarse scaffold, which then serves as conditioning for synthesizing progressively finer resolutions. Across three datasets and multiple prediction horizons, this hierarchical strategy yields consistent gains in computational efficiency relative to autoregressive baselines while remaining competitive with regard to fidelity on downstream clinical tasks.

---


### 182. [Aspirational Safety: Appraising OpenAI's Safety Case for Frontier AI Training](https://arxiv.org/abs/2612.20208)

**<font color=#1a73e8>作者：</font>** Ibrahim Habli, Shaun Feakins, Laura Fearnley 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Frontier AI safety cases are moving from sketches to practice. A safety case is a structured, evidence-based argument that a system is acceptably safe for a defined application and environment. Use of safety cases is long-established best practice in safety-critical industries. OpenAI's safety case framework for frontier model training is a welcome step towards greater transparency. This paper appraises the framework's initial guidelines by modelling its reasoning systematically as a Goal Structuring Notation (GSN) argument pattern, focusing on its Technical safeguards module across alignment training, containment and monitoring. Our analysis shows that while OpenAI's approach builds on established safety-critical principles, key elements remain underspecified, including the top-level safety claim, target hazards and identification of unacceptable harms. The framework also leaves open how monitoring can keep pace with rapid capability gains. We conclude that clearly defined, open safety cases backed by robust evaluations will give embedded assessors and external auditors a more systematic basis for risk-based scrutiny. As frontier capabilities advance, this rigour is essential to earn justified public confidence.

---


### 183. [Quadratic Lower Bound for Recursive Teaching Dimension of Finite VC Classes](https://arxiv.org/abs/2612.20212)

**<font color=#1a73e8>作者：</font>** Zhengbin Chen, Yunsen Liang, Xinyu Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> For every sufficiently large $d$, we construct a finite class of VC dimension $d$ in which every concept has teaching dimension $\Omega(d^2)$. Since recursive teaching dimension is at least the minimum teaching dimension, this matches the $O(d^2)$ upper bound of Hu et al. (2017). We thus answer the question of Simon and Zilles (2015) in the negative and establish the optimality of the greedy teaching algorithm.

---


### 184. [Sustainable Intervention Points: A Framework for Designing High-Leverage Human Roles in AI Pipelines](https://arxiv.org/abs/2612.20213)

**<font color=#1a73e8>作者：</font>** Eduardo Baena, Gabriela Torres, Angelica Chíncaro  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> When AI is used to automate a workflow, the standard approach to human oversight is to have a human reviewer checking the system's outputs. This approach has well-documented limitations: reviewers develop automation bias, vigilance declines within minutes, and the skills needed to detect errors degrade over time. The operating environment is also non-stationary: distributions shift, regulations update, and new failure modes emerge. Most research on human-AI collaboration focuses on improving the review interaction itself, through better explanations or calibration aids, without questioning where in the pipeline humans should be placed. We call this placement variable leverage: the number of downstream decisions materially changed by a single human action. Our framework defines four tiers of human involvement organized by leverage, from individual output review to strategic constraint specification, and introduces the Sustainable Intervention Point Score (SIPS) to compare configurations across quality, cognitive load, skill preservation, learning signal, and human error amplification. Because the best configuration depends on the specific system and changes as it evolves, the framework is designed for repeated empirical evaluation. We illustrate with credit risk assessment and AI-assisted content management.

---


### 185. [Monitoring Quantitative Robustness](https://arxiv.org/abs/2612.20215)

**<font color=#1a73e8>作者：</font>** Ashutosh Gupta, Thomas A. Henzinger, Konstantin Kueffner 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We propose a new runtime verification framework for monitoring robustness and (individual) fairness of black-box decision-making systems. The conceptual novelty of our work is in a new quantitative formulation of the robustness and fairness properties of decision-makers, which is tied to the local Lipschitz constant of the system around a given input point. We present efficient monitors, which observe a sequence of inputs and outputs generated by a deployed, black-box decision-maker, and after each new observation, produces an estimate of the inconsistency score based on the decisions from the past. Our monitors build upon the rich literature on k-nearest neighbor algorithms, and provide an efficient anytime solution that gracefully trades off output accuracy in performance-critical applications. Using a prototype implementation, we demonstrate that our monitors can output tight bounds on the inconsistency score while processing millions of inputs and outputs from real-world data sets with reasonable computational resources.

---


### 186. [Trustworthy materials discovery from machine learning at a fraction of ab initio cost](https://arxiv.org/abs/2612.20220)

**<font color=#1a73e8>作者：</font>** Can Polat, Mustafa Kurban, Erchin Serpedin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine learning now ranks millions of candidate materials and molecules, outpacing ab initio verification. Yet accurate rankings alone cannot determine how to allocate a limited verification budget while controlling false discoveries. Here we introduce AuditMatML, an adaptive conformal framework combining pilot-guided screening with a fresh target-pool audit to control the false discovery rate (FDR). Across an evaluation spanning 1.27 million candidate entries in crystals, catalysts, frameworks, molecules and proteins, AuditMatML achieved state-of-the-art performance in comparison with ten alternatives, attaining the highest mean certified recall among FDR-controlling procedures and reaching 97.7-100% of empirical oracle-screen recall. By accounting for competing crystal phases and differences in energy references, AuditMatML connects statistical error control to reliable stability assessment. In a campaign evaluating crystal structures predicted by GNoME, AuditMatML confirmed 335 previously unverified stable crystals versus 21 for historical-prior screening, with the audit accounting for 17% of total audit-and-verification compute, enabling reliable AI-driven discovery.

---


### 187. [Dirtflow: Adapting 3D Generative Models for Minecraft World Editing](https://arxiv.org/abs/2612.20237)

**<font color=#1a73e8>作者：</font>** Ivan Banny  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dirtflow generates and edits Minecraft structures from text and the surrounding blocks. The player selects a region and describes the desired change; the model produces valid game blocks within it and preserves the world outside it exactly. We adapt the pretrained 3D backbones of TRELLIS 1.0 to read block states and predict them directly, replacing its mesh and appearance decoders with a categorical readout. After training on Minecraft schematics using 6 L4 GPUs, the model generates recognizable houses and trees, completes partial structures, and adapts construction to existing terrain, but struggles with details and complex requests. In constructed tests, 53 of 96 generations make the required connections to existing blocks and preserve specified openings. Disabling the block-information channels in both stages reduces this to none. Material-stage conditioning also improves block choices during completion and repair. Our experiments trace some failures to the separation of geometry from materials and show continued gains in geometry reconstruction with more structure training.

---


### 188. [Curriculum label distribution learning for imbalanced medical image segmentation](https://arxiv.org/abs/2612.20241)

**<font color=#1a73e8>作者：</font>** Xiangyu Li, Gongning Luo, Wei Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Label distribution learning (LDL) has the potential to resolve boundary ambiguity in semantic segmentation tasks. However, existing LDL-based segmentation methods suffer from severe label distribution imbalance: the ambiguous label distributions contain a small fraction of the data, while the unambiguous label distributions occupy the majority of the data. The imbalanced label distributions induce model-biased distribution learning and make it challenging to accurately predict ambiguous pixels. In this paper, we propose a curriculum label distribution learning (CLDL) framework to address the above data imbalance problem by performing a novel task-oriented curriculum learning strategy. Firstly, the region label distribution learning (R-LDL) is proposed to construct more balanced label distributions and improves the imbalanced model learning. Secondly, a novel learning curriculum (TCL) is proposed to enable easy-to-hard learning in LDL-based segmentation by decomposing the segmentation task into multiple label distribution estimation tasks. Thirdly, the prior perceiving module (PPM) is proposed to effectively connect easy and hard learning stages based on the priors generated from easier stages. Benefiting from the balanced label distribution construction and prior perception, the proposed CLDL effectively conducts a curriculum learning-based LDL and significantly improves the imbalanced learning. We evaluated the proposed CLDL using the publicly available BRATS2018 and MM-WHS2017 datasets. The experimental results demonstrate that our method significantly improves different segmentation metrics compared to many state-of-the-art methods. The code is available at this https URL.

---


### 189. [Ambiguity-aware breast tumor cellularity estimation via self-ensemble label distribution learning](https://arxiv.org/abs/2612.20242)

**<font color=#1a73e8>作者：</font>** Xiangyu Li, Xinjie Liang, Gongning Luo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In this work, we address the task of tumor cellularity (TC) estimation with a novel framework based on the label distribution learning (LDL) paradigm. We propose a self-ensemble label distribution learning framework (SLDL) to resolve the challenges of existing LDL-based methods, including difficulties for inter-rater ambiguity exploitation, proper and flexible label distribution generation, and accurate TC value recovery. The proposed SLDL makes four main contributions which have been demonstrated to be quite effective in numerous experiments. First, we propose an expertness-aware conditional VAE for diversified single-rater modeling and an attention-based multi-rater fusion strategy that enables effective inter-rater ambiguity exploitation. Second, we propose a template-based label distribution generation method that is tailored for the TC estimation task and constructs label distributions based on the annotation priors. Third, we propose a novel restricted distribution loss, significantly improving the TC value estimation by effectively regularizing the learning with unimodal loss and regression loss. Fourth, to the best of our knowledge, we are the first to simultaneously leverage inter-rater and intra-rater variability to address the label ambiguity issue in the breast tumor cellularity estimation tasks. The experimental results on the public BreastPathQ dataset demonstrate that the SLDL outperforms the existing methods by a large margin and achieves new state-of-the-art results in the TC estimation task. The code is available at this https URL.

---


### 190. [Brain Tumor Detection using intraoperative Ultrasound (ioUS)](https://arxiv.org/abs/2612.20243)

**<font color=#1a73e8>作者：</font>** Greg Bisbjerg, Lauren Dominello, Patrick Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Intraoperative ultrasound (ioUS) is an inexpensive, real-time alternative to intraoperative MRI for guiding glioma resection, but its images are noisy, contain artifacts, and offer low contrast between healthy and tumorous tissue, which makes automated tumor delineation challenging. Prior work on the Brain Tumor Intraoperative Ultrasound (BraTioUS) dataset has shown that deep learning can segment gliomas in ioUS, reaching a median Dice similarity coefficient (DSC) of 0.90 with nnU-Net. In this study we evaluate three state-of-the-art architectures, YOLO26, nnU-Net, and MedSAM2, on BraTioUS under a patient-level split and investigate model chaining, in which YOLO26 first localizes each tumor with a bounding box that is then used either to prompt MedSAM2 or to crop the input to nnU-Net. Chaining raised the mean DSC of MedSAM2 from 0.572 to 0.908, and its median DSC of 0.939 is 0.039 above the published baseline. A five-fold nnU-Net ensemble reached a median DSC of 0.959 on full images and 0.933 when chained with YOLO26, and nnU-Net trained on cropped images reached its best epoch at epoch 77 instead of 930. The assembled YOLO26, nnU-Net pipeline segments a full image in 1.054 s on average, with YOLO26 and nnU-Net inference taking only 0.051 s and 0.067 s respectively, indicating that model chaining is a viable route to real-time glioma segmentation from ioUS alone.

---


### 191. [Parallax: Monocular Depth Estimation with Decoder-Conditioned Scale-Space Detail Attention](https://arxiv.org/abs/2612.20247)

**<font color=#1a73e8>作者：</font>** Lovejeet Matharu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monocular depth estimation aims to recover the spatial structure of a scene from a single RGB image. Changes in lighting, weather, and surface appearance can make the same geometry look very different. In this paper, I introduce Parallax, a model for monocular relative depth estimation across diverse indoor and outdoor environments. Parallax integrates intermediate features from a frozen DINOv2 transformer at four levels of a convolutional encoder. I propose scale-space detail attention (SSDA), a mechanism that uses decoder context to select among several spatial scales at each skip connection. This design allows the decoder to draw on scene context when reconstructing fine structures and object boundaries. Training combined measured depth, synthetic geometry, and teacher-generated targets for real photographs, with over nine million images across development stages. The objective combines masked absolute error, depth-gradient matching, and structural similarity. In qualitative tests during development, Parallax produced coherent depth maps for daytime and nighttime scenes, including photographs taken in rain. Predictions placed the sky behind foreground objects and distinguished the outlines of glass and reflective surfaces. These observations illustrate how scene layout and local detail can be recovered together under varied imaging conditions.

---


### 192. [ListFold: Field-Agnostic Polynomial Commitment with Improved Mutual Correlated Agreement](https://arxiv.org/abs/2612.20259)

**<font color=#1a73e8>作者：</font>** Ignacio Cascudo, Daniele Cozzo, Dario Fiore 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We present ListFold, a folding-based polynomial commitment protocol for foldable linear codes. For a linear code of relative minimum distance $\Delta$, we prove mutual correlated agreement up to the Johnson radius $\delta<1-\sqrt{1-\Delta}$ for candidates satisfying three random evaluations of their message polynomials before folding. In the interactive evaluation protocol, the responses identify a nearby polynomial for the given opening. Different openings of a malformed commitment may select different polynomials.
We compare ListFold with Basefold on the same foldable code. At rate $1/16$ with one fold per oracle, the largest proof-size reduction is a factor of $3.3$ at $12$ variables, and the largest verification speedup is a factor of $1.7$ at $22$ variables. The latter benchmark uses $83$ consistency queries for ListFold and $255$ for Basefold.

---


### 193. [Embedding Propagation Physics in Neural Operators for Multi-Source Sound Localization Across Microphone Arrays](https://arxiv.org/abs/2612.20261)

**<font color=#1a73e8>作者：</font>** Mingchen Wang, Bo Zhang, Zhiyuan Fu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learned direction-of-arrival (DOA) estimators are accurate in reverberant rooms, but most are trained for a single microphone array and must be retrained whenever the array changes. Yet the array geometry is known at inference time and gives the propagation delays in closed form. We ask: can known propagation physics make one learned localizer work on arrays it has never seen? We formulate multi-source DOA estimation as operator learning from the recording and the microphone coordinates to a direction field on the azimuth circle. The proposed Geometry-Kernel Neural Operator (GKNO) places the physics in a parameter-free steering kernel that phase-aligns every microphone pair to a query direction, and learns only how to aggregate the aligned features over pairs, time frames, and directions. The model accepts any number of microphones, is equivariant to array rotation, and can output directions at any angular resolution. We compare it with eight learned and six classical baselines on simulated reverberant scenes with one or two talkers, with the number of sources given. Evaluated on a 1° grid of directions, GKNO (0.91M parameters) achieves state-of-the-art performance, with a mean absolute error of 2.78° and a median error of 1.03°. It generalizes well to array geometries not seen in training and, without fine-tuning, to real recordings with one talker and with mixtures of two recorded talkers. Code: this https URL

---


### 194. [Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models](https://arxiv.org/abs/2612.20272)

**<font color=#1a73e8>作者：</font>** Dan Haramati, Chandradithya S Jonnalagadda, Akhil Bagaria 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> World Models enable counterfactual reasoning and planning but struggle in long horizon tasks because prediction errors compound over the horizon. Temporal abstraction can mitigate these errors by simply requiring fewer consecutive predictions for a given horizon. We propose a Temporally-extended Latent Action World Model (Te-LAWM) and present a hierarchical model-based framework for goal-conditioned reinforcement learning that leverages it to generate subgoals for a value-based model-free policy. Our temporally-extended latent action model learns a multi-step action abstraction, a multi-step dynamics model conditioned on these abstract actions (the Te-LAWM), and a prior policy over the actions within a single objective. Subgoal planning is done by rolling out the prior policy within the Te-LAWM. We study the capabilities of our framework compared to representative model-based and model-free approaches for solving long-horizon tasks. Our approach matches or outperforms baselines in a variety of navigation and manipulation tasks, and does so by a large margin in long-horizon tasks that require stitching. Ablations show that autoregressive subgoal generation allows the agent to stitch together experience from different trajectories, and that temporal action abstraction is essential for scaling world model predictions to long horizons and large action spaces.

---


### 195. [A Latte of Physics: Predicting Latte Art from Novel Pouring Motions](https://arxiv.org/abs/2612.20274)

**<font color=#1a73e8>作者：</font>** Haibing Wu, Zefeng Chen, Guangming Wang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A longstanding goal in computer vision is to build predictive models of the physical world from limited visual observations. Despite progress in reproducing observed dynamics, existing vision-based predictive models often struggle to predict the outcomes of novel actions, particularly when the underlying physical interactions are largely unobserved and weakly constrained by visual evidence. We propose three complementary principles for designing predictive physical representations: physical expressiveness, visual calibratability, and predictive generalizability. We investigate these principles through action-conditioned latte-art prediction, a testbed in which subtle changes in pouring actions produce markedly different surface patterns, yet the underlying fluid dynamics remain largely hidden from view. We instantiate these principles in LatteSim, a differentiable fluid simulator that integrates inertia-aware 3D pouring dynamics, conservative flow-to-surface transfer, and surface hydrodynamic evolution to capture the essential dynamics linking pouring actions to visible pattern evolution. Its surface model captures video-observable pattern evolution without resolving the unobservable 3D flow inside the cup, enabling calibration from short videos of elementary fluid interactions. By sharing governing mechanisms across actions, LatteSim enables prediction under novel pouring motions. Real-world experiments show that LatteSim generalizes to long-horizon pouring sequences that produce intricate latte-art patterns, including Solid Heart, Stacked Tulip, Layered Heart, and Swan. LatteSim achieves an average SSIM of 0.757, compared with 0.675 for the strongest of three differentiable physics-based baseline configurations. More broadly, LatteSim illustrates how these principles help action-conditioned physical models generalize to novel actions, beyond reproducing observed dynamics.

---


### 196. [Hide It All, Prove It Anyway: OPAL, a Function-Hiding, Anytime-Valid Zero-Knowledge Proof of Model Ownership](https://arxiv.org/abs/2612.20280)

**<font color=#1a73e8>作者：</font>** Redwanul Karim, Tobias Feigl, Christopher Mutschler 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Neural-watermark verification must validate a decision while keeping credentials and detector parameters private. With data-dependent stopping, the false-positive bound must hold whenever testing stops. We present OPAL, a protocol that makes this sequential decision publicly auditable. A common affine score interface connects four watermark families to a registered anytime-valid test. One zero-knowledge proof binds private scores, predictable bets, and the stopping decision to the registered detector. Under the declared conditional null, the test controls false positives at level alpha despite data-dependent stopping. We prove the same guarantee for the implemented downward-rounded integer capital. A specialized function-hiding construction links polynomial evaluation and arithmetic proofs through shared commitments, with a joint simulation and extraction argument. On twelve keyed CIFAR-10 heads, all 1,152 readouts agree between the native and common representations. All 24 conversion certificates and 72 online proofs verify. Complete implementations using polynomial commitments and Groth16 quantify the costs of two realizations of the registered sequential task. OPAL connects neural-model evidence, statistical validity, and private computation in one verifiable watermark claim.

---


### 197. [Learning Dissipative Particle Dynamics without gradient descent](https://arxiv.org/abs/2612.20290)

**<font color=#1a73e8>作者：</font>** Maissa Nouicer, Atamert Rahma, Maximilian Gollwitzer 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Coarse-graining replaces groups of particles with single effective ones, making time and length scales accessible that fine-grained molecular dynamics simulations cannot reach. The effective interaction, however, is no longer conservative: modeling it requires a dissipative force and an associated random force by the fluctuation-dissipation relation. Machine-learned force fields that integrate physical laws offer great promise compared to pure black-box approaches in physically consistent modeling. Optimizing network parameters using iterative gradient descent algorithms (e.g., Adam) is, however, often computationally expensive and can lead to slow convergence. In this contribution, we build the dissipative DPD structure into a random feature graph network instead: the force is pairwise, acts along the line joining the two particles by construction, and splits into a conservative and a dissipative term. The hidden weights of the graph network are sampled at random from a data-dependent distribution, instead of using iterative optimization with gradient descent. This allows us to use a single linear system solve to train the final layer weights. We evaluate our framework on coarse-grained data generated with LAMMPS and report that training the same architecture with gradient descent is 3.9x worse on accuracy while being 630x slower. We further evaluate our method and report that it can reproduce the physics of the reference: its temperature, equilibrium structure, and short-time dynamics.

---


### 198. [Coloring Plato's Cave: Generative Single-View 3D Reconstruction from RGB and Two-Bounce LiDAR](https://arxiv.org/abs/2612.20292)

**<font color=#1a73e8>作者：</font>** Eli Underwood, Tzofi Klinghoffer, Leslie M. Collins 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Occlusions make single-view 3D reconstruction fundamentally ambiguous: RGB-based generative models can synthesize plausible unseen content, but their novel views may lack photometric consistency and physical grounding. In contrast, LiDAR can exploit indirect light to constrain occluded geometry, yet reconstruction becomes underconstrained with sparse, noisy, or low-resolution measurements. We introduce Plato Gaussian Ray Tracing (PlatoGRT), which combines a single RGB image with co-located two-bounce LiDAR measurements to leverage their complementary strengths. We first reconstruct coarse geometry from two-bounce LiDAR measurements using 3D Gaussian ray tracing, then use this geometry to guide a video diffusion model for novel-view synthesis. LiDAR-derived geometry guides generation to be physically accurate, while visual priors synthesize plausible content where geometry is noisy or missing. A 3D cache improves photometric consistency across generated views, allowing these views to be used to refine geometry and texture the scene. The refined geometry, in turn, guides subsequent rounds of generation, progressively improving scene structure and appearance. Across synthetic and real-world scenes, PlatoGRT achieves up to 7.6 dB higher PSNR than RGB baselines and up to 47% lower depth L1 error than LiDAR baselines.

---


### 199. [A Learning-Based Perspective on the Computational Cost of Post-Quantum Cryptanalysis](https://arxiv.org/abs/2612.20304)

**<font color=#1a73e8>作者：</font>** Soheil Zibakhsh, Pedram Aghazadeh, Gabrielle De Micheli 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As the transition to post-quantum cryptography accelerates, recent advances in AI-assisted cryptanalysis have highlighted the importance of continually assessing its underlying mathematical assumptions and computational security. While recent efforts have investigated new theoretical attacks, we explore a complementary direction: using machine learning to improve established classical lattice-reduction algorithms. We study BKZ, a central lattice-reduction algorithm, whose enumeration-based implementation relies on pruning schedules traditionally optimized using analytical models of individual enumeration calls. Using policy-gradient optimization, we learn pruning schedules directly from measured BKZ runtime. On unseen Short Integer Solution (SIS) instances of dimensions 80, 100, and 120, the learned schedules achieve average speedups of 1.28, 1.14, and 1.06, respectively, over the best fplll configurations selected across pruning strategies and block sizes. Learned pruning also complements a recent BKZ variant, yielding a 2.98-fold speedup over its originally published unpruned configuration on the smallest instance family. Our runtime analysis shows that, in the experimental regime considered, basis maintenance can dominate enumeration costs, illustrating the limitations of optimizing enumeration in isolation. Although our experiments do not directly impact the security estimates of standardized cryptosystems, they demonstrate the potential of machine learning to uncover computational structure overlooked by analytical models and refine our understanding of the cost of classical cryptanalytic algorithms.

---


### 200. [A Lightweight Blockchain-Assisted Trust-Aware Federated Learning Framework for IoT Intrusion Detection](https://arxiv.org/abs/2612.20305)

**<font color=#1a73e8>作者：</font>** Chen Yuyin, Mohammad Riyaz Belgaum, Saad Ahmed Sazan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Federated intrusion detection for Internet of Things (IoT) environments must address heterogeneous client data, malicious updates, auditability and operational overhead while retaining local training data. However, these factors are often evaluated separately, leaving limited evidence on their interaction within a unified lightweight workflow. This study designs and evaluates BC-TrustFedIDS, a blockchain-assisted trust-aware federated learning prototype for binary intrusion detection on NSL-KDD and CICIDS2017. The principal defense comparison uses ten matched seeds across Dirichlet {\alpha} = 1.0, 0.5 and 0.1 conditions to compare FedAvg, coordinate-wise Median, P4P and BC-TrustFedIDS under 30% binary label flipping. Performance was scenario-dependent, and severe {\alpha} = 0.1 conditions exhibited substantial seed-level variability. Configuration-level sensitivity experiments further showed that jointly varying six trust parameters substantially changed client filtering and fallback behaviour, while paired endpoint-F1 intervals remained wide. A no-persistent-trust ablation likewise changed client treatment, although its paired F1 effects remained uncertain at ten seeds. For blockchain-assisted recording, commitment mode replaced serialised local-model arguments of 5,576 B for CICIDS2017 and 8,008 B for NSL-KDD with a 32-B SHA-256 digest argument. These results support prototype-level evaluation of detection, poisoning mitigation, client treatment and auditability, subject to simulated clients, one attack family, coupled label-and-quantity heterogeneity, the prepared CICIDS2017 split and local EthereumTester execution.

---


> [!TIP]
> 当前位于：**151-200**（第 4/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
