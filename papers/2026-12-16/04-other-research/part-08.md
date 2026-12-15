# 📦 其他研究 | 2026年12月16日

> 本类共 **595** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**351-400**（第 8/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

---

### 351. [Implied Volatility Surface Forecasting Under Earnings-Driven Distribution Shift: Transfer from Ordinary Trading Days](https://arxiv.org/abs/2612.21344)

**<font color=#1a73e8>作者：</font>** Hyunoh Yeo, Jaehoon Lee, Seunghan Lee 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Forecasting models work when test days look like training days. For the implied-volatility surface this usually holds, since the surface changes little from one day to the next. The exception arrives on a schedule. An earnings announcement is known in advance, yet the surface response to it is a discontinuous change in the joint distribution over strikes and maturities. We measure that shift, forecast the shifted surface, and judge the forecast where options trade, against the quoted bid and ask. On 1,395 earnings transitions across 63 names drawn from a 319-underlying option corpus, models that are strong on ordinary days degrade $6.0$ to $7.9\times$ against matched non-event days of the same symbol and month. The model with the lowest ordinary-day error is the worst hit. Event-LoRA, a rank-8 adapter on a surface-sequence Transformer that is pretrained on pre-2022 market transitions and then frozen, comes in 22% under a linear regression fit on past earnings events, significant under two-way clustered tests and in each held-out year. It also beats a transfer-pretrained VAE+LSTM, the strongest deep comparator, with a margin that grows from 7% to 37% as event labels are cut tenfold. Tolerance to scarce labels comes from transfer, while the adapter matches full fine-tuning of the same backbone with $42\times$ fewer trainable weights. Repricing 155,206 held-out contracts at the realized spot, Event-LoRA prices closer to the market than the benchmark in units of the quoted spread, and no model places more prices inside the spread. Under a controlled counterfactual with fills at the quoted bid and ask, it lowers the break-even directional hit rate of a stated policy by 0.42 percentage points.

---


### 352. [Spatially Balanced Supervision via Quality-Aware Positive Selection for Visual Tracking](https://arxiv.org/abs/2612.21353)

**<font color=#1a73e8>作者：</font>** Guotian Zeng, Yuqing Huang, Xin Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent visual object trackers achieve high accuracy across diverse scenarios, but they usually require tens of millions of template-search pairs over long training phases. Most trackers evaluate the box-regression loss at a single location per search frame, even though the prediction head decodes a box at every location. Consequently, the regression gradient is dominated by this single location and can become noisy under occlusion or background clutter. While dense supervision mitigates this by assigning multiple positives per frame, including low-quality candidates misleads optimization and undermines this advantage. To address this challenge, we propose Spatially Balanced Supervision (SBS), a training strategy that balances spatial coverage and localization quality by reformulating box-regression supervision from a fixed positive location to a dynamically constructed, quality-aware positive set. SBS consists of three mechanisms: diversified spatial supervision (DSS) generates spatially diverse predictions; adaptive quality gating (AQG) constructs a quality-aware positive set using decoded-box IoU and a threshold dynamically calibrated by candidate statistics and training progress; and hard region reweighting (HRR) emphasizes the most challenging instances for regression. We build SBSTrack by incorporating SBS into SUTrack and evaluate three model scales on eight benchmarks covering RGB, language, thermal, and event tracking. Trained on 6M template-search pairs, one-third the schedule of state-of-the-art methods like OSTrack, SBSTrack-L achieves 75.1 AUC on LaSOT and 70.2 AUC on TNL2K while reducing wall-clock training time by up to 66%. We also integrate SBS into OSTrack and SUTrack, with larger improvements under short schedules. Code is available at this https URL.

---


### 353. [How Many Bits Do Activation Crossings Reveal in ReLU Training?](https://arxiv.org/abs/2612.21363)

**<font color=#1a73e8>作者：</font>** Jiaxuan Guo, Youran Sun, Jingxin Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Kernel models of fine-tuning summarize a network by its initial function and neural tangent kernel (NTK). The two determine how training responds to labels in the infinite-width, continuous-time kernel limit, but not necessarily in finite-width ReLU networks under mean-field scaling. We ask how many bits about the initial weights a predictor needs beyond the initial function and NTK. A sender who knows the initial weights of a width-$m$ two-layer ReLU network sends one message, from which a receiver must predict training on a fixed training set after every allowed sequence of two given tasks. Each task is one gradient step of size $hm$ on its labels, for fixed $h>0$. The sender may first move each weight by at most $\zeta$, and the receiver predicts the moved network. The number of bits depends on crossing units: units that become active or inactive at a training input during training. Fix the input dimension and the number of training inputs, and let $1+W/\zeta\le m^{O(1)}$ for a bound $W$ on the weights. If each network can be moved to weights on the grid $\zeta\mathbb Z$ whose training has at most $k$ crossing units, $O((1+k)\log m)$ bits suffice to predict that training exactly. Take one training input with labels $\pm1$ and $h\le1/16$. For every $2\le k\le m$, some networks share the initial function and NTK, differ only on $k$ crossing units, and need order $k\log m$ bits at error up to a small multiple of $k/m$. If the training inputs lie on a line through the origin, networks without crossing units that share the initial function and NTK on these inputs predict identically there throughout training, so zero bits suffice. For every other finite input set in the unit ball, some tasks and networks without crossing units need order $\log m$ bits after one step at error up to a small multiple of $1/m$. Both lower bounds hold after moving each weight by up to a small multiple of $1/m$.

---


### 354. [Asymmetric Perturbation for Long-Tailed Out-of-Distribution Detection](https://arxiv.org/abs/2612.21365)

**<font color=#1a73e8>作者：</font>** Yunfan Zhang, Yiu-ming Cheung, Yufei Peng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-tailed out-of-distribution (OOD) detection requires identifying OOD samples while preserving the long-tailed in-distribution (ID) recognition. Since head classes contain many more training samples than tail classes, the model tends to assign unseen OOD inputs to dominant head classes. Conversely, the scarce training samples of tail classes cover only a limited portion of the underlying tail distributions, causing unobserved tail variations to receive low ID confidence and be incorrectly detected as OOD. These coupled misclassifications expose complementary gaps between head, tail, and auxiliary OOD samples. Therefore, we propose AsymOOD, a plug-in framework that alleviates the two generalization gaps, i.e., the gap from auxiliary to real OOD data, and the gap between empirical and real tail data, through asymmetric feature perturbations. Specifically, Exposing Head-Near Outliers (EHNO) creates harder auxiliary OOD examples associated with head classes to reduce OOD-to-head misclassification, while Expanding Distributional Features for Tail (EDFT) promotes robustness around scarce tail samples to reduce their false detection. Our analysis provides a conditional risk bound for the separate OOD and tail perturbation neighborhoods. Experiments across multiple vanilla methods and datasets show that AsymOOD generally improves OOD detection while maintaining competitive ID classification.

---


### 355. [When Predictive Loss Misranks Models: Model Selection and the Geometry of Decision Regret in Contextual Optimization](https://arxiv.org/abs/2612.21366)

**<font color=#1a73e8>作者：</font>** Gal Neria  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In contextual optimization, trained predictors are often selected by validation mean squared error (MSE), although equal prediction errors can have very different decision costs. We study when MSE ranks a fixed pool of candidates as decision regret does, and which information improves the choice under covariate shift. Within one evaluation distribution and under constant curvature, MSE orders every pool by the local quadratic approximation of regret if and only if the decision is isotropic. On synthetic covering tasks, historical validation MSE selects with almost no loss even though target-period MSE ranks the same candidates largely in reverse of their regret. On a covering MILP under covariate shift, selection by historical validation MSE incurs higher mean regret than uniform random selection. Scoring by historical regret closes about a quarter of the gap between the validation-MSE pick and the best candidate in hindsight. Forecast averaging, importance weighting and pseudo-label scoring each close roughly 90%, with no detectable paired differences. On energy dispatch, forecast averaging improves on validation MSE, whereas no rule that selects a single candidate reliably does.

---


### 356. [TracePAVE: Product Attribute Value Extraction from Batch-Wise Multi-Agent Traces](https://arxiv.org/abs/2612.21369)

**<font color=#1a73e8>作者：</font>** Zian Zhai, Feng Gao, Xiaotao Li 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Product attribute extraction in e-commerce is bottlenecked by the difficulty of revealing useful product information from free-form text reliably at scale. To this end, we present TracePAVE, a batch-wise multi-agent framework for product attribute extraction and continuous schema enrichment. The extractor identifies claims in product text and maps each claim to an existing or newly proposed attribute. The verifier first screens proposed attributes for validity and redundancy, then verifies the extracted values against the source text and flags discrepancies for the extractor to review. The judger reviews each candidate's revision history, accepts the most recent version supported by the evidence, and refers unresolved cases for human review. Experiments on a real-world large-scale product dataset demonstrate that TracePAVE can reliably automate attribute-value extraction and update the product schema with limited human review. Online A/B tests further show that the extracted attributes enrich product features and significantly improve downstream semantic retrieval.

---


### 357. [LapTop: Reviving Laplacian Regularized Kernel Models for Large-Scale Graph Learning](https://arxiv.org/abs/2612.21379)

**<font color=#1a73e8>作者：</font>** Junhong Zhang, Zhihui Lai, Richard Yi Da Xu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph-based semi-supervised learning (SSL) leverages the relational structure among samples to exploit both labeled and unlabeled data. Existing approaches differ in where the graph enters the learning problem. Among them, Laplacian Regularized Kernel Methods (LapKMs), which inject the graph as a regularizer on the predictor, are renowned for rigorous theory, yet have been overlooked for a long time due to the scalability bottleneck. This paper argues that the long-standing stagnation of LapKMs arises from an optimization gap rather than a model deficiency: the coupling of the kernel matrix and the graph Laplacian induces prohibitive computation and numerical instability. We propose LapTop, a Tractable optimization scheme for large-scale LapKM, which reformulates LapKM via a tailored Alternating Direction Method of Multipliers (ADMM) and decouples it into two well-structured subproblems, i.e., graph Laplacian label smoothing and kernel ridge regression. Together with a memory-efficient block coordinate descent solver, LapTop trains exact kernel models on million-node graphs using a single consumer-grade GPU, and supports more diverse loss functions than the existing LapKMs. Across six large-scale benchmarks, LapTop substantially outperforms existing LapKM solvers and ranks among the top three methods on every dataset when evaluated against graph neural networks, graph Transformers, and two-stage smoothing. On Products, it uses only 10.1 GB of memory, which is below the 12.3 GB used by tuned GraphSAGE and less than half the 22.1 GB required by Polynormer. Our results call for a re-examination of LapKMs as a principled complement to deep graph learning.

---


### 358. [Semantic Feature Transferability for Federated Intrusion Detection in Heterogeneous IoMT Environments](https://arxiv.org/abs/2612.21385)

**<font color=#1a73e8>作者：</font>** Ngoc-Anh Phung, Huy-Trung Nguyen, Nguyen Duc Minh Quang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Federated learning enables collaborative intrusion detection across Internet of Medical Things (IoMT) deployments without centralizing sensitive patient data. In practice, institutions deploy heterogeneous sensing modalities that produce incompatible feature schemas and institution-specific attack taxonomies with non-overlapping label spaces. A federated model may therefore transfer well for some feature types and attack classes while failing silently for others, with no mechanism to identify which features remain semantically meaningful before deployment. To close this gap, this paper presents a semantic feature transferability framework that organizes heterogeneous IoMT telemetry into canonical semantic categories and evaluates the cross-domain stability of each category using a dual node-edge criterion, which combines the consistency of SHAP-based feature importance rankings with the similarity of feature correlation graphs across domains. Evaluated on three public IoMT datasets using leave-one-domain-out federated training with linear probing, the framework reveals substantial cross-domain degradation, with minority attack classes collapsing while majority classes are preserved. Restricting federated training to stable feature categories improves cross-domain F1 by 0.044 points on CICIoMT2024 and 0.043 points on MedSec-25, validating the criterion as a practical pre-deployment selection tool.

---


### 359. [Forget-Set-Free Offline Reinforcement Unlearning via Reducing Reward-Conditional Correlation](https://arxiv.org/abs/2612.21388)

**<font color=#1a73e8>作者：</font>** Fangwei Ye, Huanghui Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Offline reinforcement unlearning (RU) aims to eliminate the influence of specified data from a trained model. A standard approach of reinforcement unlearning is to train an unlearned model that approximates the behavior of a retrained-from-scratch model by using only retained data. Existing unlearning methods typically require access to the data to be forgotten, which may not be available to the unlearning method. As such, we propose the Reward-Conditional Correlation-Reduction Unlearning (RCCRU) method, a forget-set-free offline RU method that only accesses retained data during unlearning. RCCRU first reduces correlations between the predictions of the unlearning and original models to weaken the knowledge inherited from full-data training. The correlation reduction is conditioning on immediate rewards to focus on long-term return evaluations. It then finetunes on retained data to reinforce retain-set knowledge, thereby indirectly mitigating forget-set influence. Experiments across multiple benchmarks demonstrate that RCCRU reduces the privacy auditing gap by 16.9\% and policy distance by 15.0\% over the forget-set-free baseline, while surprisingly outperforming existing offline RU methods requiring forget-set access across multiple tasks. RCCRU is 12 $\times$ faster in wall-clock time compared to the retraining from scratch when achieving the target performance metric.

---


### 360. [Selective, Movement-Specific Karate Feedback: A Small-Data Machine-Learning Case Study](https://arxiv.org/abs/2612.21394)

**<font color=#1a73e8>作者：</font>** Alibek Kaliyev  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> I investigate movement-specific karate feedback by separating when to assess, whether a fault is present and how to display a correction. On six development participants, each excluded from their own model's training, wrist height carries most of the observed punch-quality signal. Using a shared pool of 52 training labels, a simple cutoff reaches 92.2% accuracy on assessed punch units, compared with 78.4% for pose logistic regression and 88.2% for a small 2D/3D model. The 2D/3D model produces fewer false-warning frames, although its unit-level differences from the other two models are not statistically established by paired tests. Adding 3D to two image-plane wrist coordinates leaves gated unit decisions unchanged and removes five false-warning frames from two acceptable sequences. The best of seven hikite models detects 12/13 low hands with one false warning among 57 acceptable hands, but its faults come from just two takes. Stance-depth detection fails and is disabled. An earlier prototype combines punch and hikite feedback on video, while correction targets have only example-specific validation.

---


### 361. [Better Starts, Better Splats: Rethinking Initialization during 3D Gaussian Densification](https://arxiv.org/abs/2612.21400)

**<font color=#1a73e8>作者：</font>** Yusong Qin, Lizheng Zu, Ruo Qi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) adds Gaussians to regions that are difficult to reconstruct, yet the added Gaussians may struggle to fit local details. When their centers coincide, the same pixels can dominate the initial position gradients of a new Gaussian and its reference. Even as their centers separate, pixels on the same structure can continue to drive both updates, leaving nearby details with little influence on the new Gaussian. We call this optimization redundancy. To address this issue, we coordinate spatial initialization with subsequent position updates. We propose a Gaussian Navigator that uses the distribution of neighboring centers to estimate a locally less occupied direction and places the reference and new Gaussians apart while preserving their centroid, so that nearby details can influence their position updates. We also propose an Update Calibrator that uses each new or recycled Gaussian's position-update count since its latest initialization for Adam's bias correction. This correction reduces early position updates so each Gaussian responds to image gradients with steps matched to its optimization history. The full method achieves the highest mean PSNR among the evaluated methods on Mip-NeRF 360, Tanks & Temples, and Deep Blending. Across 13 scenes, it reduces RGB MSE on pixels with high ground-truth luminance gradients by an average of 5.65% over 3DGS-MCMC and 13.63% over 3DGS. Code is available at this https URL.

---


### 362. [Constraint-Guided Training Control: Hierarchical Constraints and Feedback Cooling for Stabilizing Multi-Objective Co-Learning](https://arxiv.org/abs/2612.21404)

**<font color=#1a73e8>作者：</font>** Yao Zeng, Zhuo Li, Mengfei Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Integrating physical laws into deep learning offers a powerful paradigm for scientifically consistent modeling; however, in supervised settings, enforcing these constraints via physical residuals often introduces stiff gradients that destabilize optimization and drive predictions toward trivial low-magnitude solutions on complex geometries. Existing multi-objective strategies generally perform passive balancing -- mitigating local gradient conflicts without constraining the cumulative, long-horizon influence of auxiliary objectives. To address this limitation, we propose Constraint-Guided Training Control (CGTC), a lightweight training-time controller for robust physics-regularized learning. CGTC combines a supervision-centered safe-cone guard with log-domain feedback and event-triggered corrective actions to regulate both step-level auxiliary influence and long-horizon residual pressure. Extensive experiments on the public Aneumo benchmark against eleven representative PINN optimization and multi-objective learning baselines demonstrate that CGTC effectively prevents flow-field collapse while substantially improving tail-sensitive physical consistency. Across different point-cloud architectures and evaluation settings, CGTC further preserves predictive fidelity and maintains a stable, cost-effective physics-accuracy trade-off. We release our code at this https URL

---


### 363. [Q-HOP: Query-Conditioned 3D Hand-Object Pose Estimation in Multi-Object Egocentric Scenes](https://arxiv.org/abs/2612.21414)

**<font color=#1a73e8>作者：</font>** Siddhant Bansal, Jiahe Zhao, Dima Damen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Estimating 3D poses of hands and objects in egocentric scenes is crucial for embodied agents. Egocentric views capture two hands and multiple objects: a few held, and others resting on surfaces until they are used. However, existing hand-object methods estimate the hands and only one manipulated object (even if multiple objects are held). We propose Q-HOP, a Query-conditioned Hand-Object Pose estimator that, given an egocentric image and a query that selects an object, estimates the 3D pose of both hands and of the queried object, whether it is held or not-held. Q-HOP is a transformer encoder-decoder architecture that conditions the image tokens on the hand and query tokens through cross-attention. During training, we use multi-object scene losses that encourage contact for held objects and penalise contact otherwise. On HOT3D, Q-HOP achieves 55.9% object SR@0.05 and reduces contact error from 20.4 to 9.9 mm compared with the strongest combined hand-object and object-pose baseline. On OakInk2, it reduces contact error from 23.9 to 7.7 mm. Code and checkpoints are available from this https URL

---


### 364. [Offline Reinforcement Unlearning via Relative Advantage Function](https://arxiv.org/abs/2612.21416)

**<font color=#1a73e8>作者：</font>** Huanghui Zhang, Fangwei Ye, Qiao Xue  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement unlearning aims to eliminate the influence of specific trajectories from a trained agent. We study the problem in the offline reinforcement learning (RL) setting, where an agent trained on a pre-collected dataset removes the influence of target trajectories without environmental interactions. We leverage the relative advantage function as a metric to depict shifts in a target model's Q values with respect to the original model's V values, which traces evaluation discrepancies across forget trajectories and retained trajectories. Building on such discrepancies, we propose the Shape-Aware Relative Advantage Variance Inflation (SARAVI) method. SARAVI amplifies the variance of the relative advantage distribution over the forget trajectories under a relative scale penalty, while using shape-aware regularization to match the shapes of the normalized relative advantages distributions over forget and retained trajectories. We conduct experiments across diverse offline RL scenarios to demonstrate the effectiveness of SARAVI. For example, in environment-level unlearning task, SARAVI improves the alignment and auditing performance by over 8%, and reduces the cumulative return gap by over 7% compared with the SOTA approach.

---


### 365. [Multimodal Ophthalmic Diagnosis from Unimodal Foundation Priors with Limited Paired Data](https://arxiv.org/abs/2612.21419)

**<font color=#1a73e8>作者：</font>** Xinrong Zeng, Jianan Wei, Jiaxing Shi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal ophthalmic diagnosis depends on complementary evidence, yet paired multimodal data are limited and available examinations vary across patients. Modality-specific ophthalmic foundation models provide strong priors, but directly fusing their heterogeneous representations can obscure modality-specific cues and amplify modality dominance. To address these gaps, we propose FOCUS, a Framework for Ophthalmic Cross-modal Unification with Supervision under limited paired data. First, FOCUS performs Evidence Decomposition to decompose foundation priors into modality-shared General Evidence and modality-specific Specialized Evidence, which are regularized by alignment and orthogonality constraints, promoting cross-modal semantic consistency and reducing redundancy. Second, we train a lightweight task-specific multimodal branch and use its output as a Synergy Anchor, against which the fused representation of the decomposed evidence is aligned to explicitly guide collaborative diagnosis. Third, we employ Tripartite Diagnostic Logit Routing to route and aggregate the diagnostic logits derived from General Evidence, Specialized Evidence, and Synergy Anchor. Evaluation on an in-house cohort and two public benchmark suites shows that FOCUS outperforms supervised multimodal networks and foundation-feature fusion baselines. Ablations and further analyses validate the contributions of its components and robustness under reduced paired supervision and diverse modality compositions.

---


### 366. [What Transfers to an Unseen Benchmark? Lessons in Predicting AI Correctness at PAIEC 2026](https://arxiv.org/abs/2612.21422)

**<font color=#1a73e8>作者：</font>** Yuki Odahara, Daisuke Takahashi, Take Yo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We describe our participation in the AIMS Predictive AI Evaluation Competition 2026, which asks how likely a subject is to answer an item correctly on benchmarks never seen in training. Rather than advocating a single method, we report what we tried, what worked and what did not, and we compare how much each kind of information would be worth with how much of it we could recover. The clearest lessons concern the benchmark's overall difficulty, which training data cannot predict but other subjects' labels can supply once they arrive, and the subjects and items themselves, whose strength and difficulty carry over to new benchmarks only as far as they can be estimated, which is not yet far. Our selected submission relies on revealed labels alone and clearly improves on the organizer baseline.

---


### 367. [Fast4DGS: Optimizing 4D Gaussian Splatting in Minutes](https://arxiv.org/abs/2612.21437)

**<font color=#1a73e8>作者：</font>** Yunqi Gao, Zhanfeng Liao, Jiajun Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 4D Gaussian Splatting (4DGS) enables high-quality dynamic novel-view synthesis with real-time rendering, yet reconstruction remains slow due to large-scale spatiotemporal optimization. Existing 4DGS methods largely rely on iteration-intensive first-order optimizers such as Adam. Although recent work has explored second-order optimization to accelerate static 3DGS, extending them to 4DGS is non-trivial: global solvers are prohibitively expensive, whereas attribute-wise local solvers ignore structured couplings induced by motion and temporal visibility. To this end, we present Fast4DGS, a structure-aware second-order optimization framework for efficient 4DGS reconstruction. Our observation is that the local Hessian of each dynamic Gaussian exhibits a clear block structure, with dominant second-order interactions concentrated within a few parameter groups and weaker interactions across groups. We therefore partition each Gaussian parameters into compact blocks and solve the resulting local Newton systems in parallel across Gaussians, preserving dominant couplings without forming the global Hessian. To stabilize stochastic local updates across views and time, we introduce spatiotemporal selected-tile supervision, which traces the Gaussians contributing to high-error tiles and leverages their projections in neighboring observations to provide complementary constraints. Finally, we reuse these error-weighted contribution statistics for contribution-aware density control, focusing densification on persistently under-reconstructed regions and pruning ineffective Gaussians. Experiments on multiple benchmarks demonstrate that Fast4DGS achieves a 5x optimization speedup over prior arts while maintaining competitive rendering quality.

---


### 368. [Class-Structured Optimal Transport Flow Matching for Joint Classification of Hyperspectral and LiDAR Data](https://arxiv.org/abs/2612.21439)

**<font color=#1a73e8>作者：</font>** Zhao Yuechen, Zhang Quan, Zhu Weilong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hyperspectral imagery (HSI) and Light Detection and Ranging (LiDAR) data provide complementary spectral and structural information, naturally synergizing to boost multimodal joint classification performance. Existing methods primarily rely on discriminative decision boundaries, making it difficult to characterize class-specific distributions and accurately represent mixed pixels in boundary regions. To address this issue, we propose Class-Structured Optimal Transport Flow Matching (CSOT-FM) for joint HSI-LiDAR classification, reformulating the task as a continuous distribution transport problem. Specifically, we employ class-level optimal transport to establish correspondences between unimodal HSI and LiDAR samples and their fused features from the same class, and use a velocity network to learn class-level continuous transport processes. Furthermore, we select candidate neighboring classes for boundary pixels and explicitly construct continuous transition regions between these pixels and neighboring class distributions to enhance boundary-sample representations. Experiments on four datasets demonstrate that precise class-level modeling effectively improves model performance. Code: this https URL

---


### 369. [Shield-Jev 1.0: A Calibrated Enterprise Risk Decision Model](https://arxiv.org/abs/2612.21442)

**<font color=#1a73e8>作者：</font>** Kangzhi Zhang, Suyang Zhong, Jingzhe Zhu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Enterprise governance, risk management, and compliance (GRC) require fast, evidence-based decisions at scale. Decision models fit this setting well by scoring all candidate answers in one pass and returning probabilities directly. However, existing models usually focus on one area and assume every question has a single right answer in a fixed list. In practice, enterprise risk reviews cover many specialized domains, often require selecting multiple obligations at once, and need the model to abstain when no listed option applies or key evidence is missing. We introduce Shield-Jev 1.0, along with the Shield-Jev-Data corpus and the GRC-Decision-Index benchmark. To support all of these capabilities in one model, we propose Calibrated Multi-Task Decision Adaptation (CMDA), which keeps the base model fixed and trains lightweight adapters to produce calibrated probabilities while supporting single-pass multi-select scoring and reliable abstention. On GRC-Decision-Index, Shield-Jev-1.0-9B achieves 82.15% macro accuracy and 0.0652 expected calibration error (ECE), outperforming all evaluated 9B and 27B open baselines on both metrics. Its ECE is 36.4% lower than that of elephant-1. Shield-Jev-1.0-27B reaches 84.26% macro accuracy and 0.0598 ECE. At both scales, single-pass multi-select scoring reduces the number of forward passes by a factor of 5.84 relative to per-option scoring. Both models more than halve the forced guessing rate when the correct option is absent and also reduce it when evidence is insufficient. Accuracy on the internal general suite and Public Skill on the Jev Decision Index stay within 0.15 points of the respective base model scores.

---


### 370. [PointLUT: Point-Conditioned Flow Matching for 3D LUT-Based Photorealistic Style Transfer](https://arxiv.org/abs/2612.21456)

**<font color=#1a73e8>作者：</font>** Yifan Wang, Zhixiang Hao, Yu Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Photorealistic Style Transfer inherently struggles with the trade-off between aggressive color stylization and strict structural preservation. While 3D Lookup Tables (LUTs) offer real-time efficiency, existing LUT generation methods rely on spatial encoders that entangle structural semantics with pure color statistics, and often distort authentic color distributions during image resizing. To overcome these limitations, we propose PointLUT, a novel generative framework that reformulates condition extraction and LUT prediction. First, we conceptualize images as unordered color point clouds via random pixel sampling. This position-agnostic architecture explicitly decouples color from spatial priors, utilizing a learnable latent-query mechanism to extract macroscopic global stats and fine-grained sequence tokens. Second, we introduce a Dual-Conditioned 3D Diffusion Transformer (DiT) driven by Flow Matching. By treating the LUT as a native volumetric structure, our model seamlessly integrates these dual-level conditions to predict the LUT residual as a velocity field, enabling high-fidelity, single-step inference with interpretable, cluster-aware color control. Extensive experiments demonstrate that PointLUT significantly outperforms state-of-the-art approaches, successfully resolving the stylization-structure trade-off to deliver robust, real-time, and artifact-free high-resolution stylization.

---


### 371. [Correcting Errors, Correctly: Certified Robustness for Error-Correcting Output Codes](https://arxiv.org/abs/2612.21457)

**<font color=#1a73e8>作者：</font>** Shijie Liu, Tansu Alpcan, Christopher Leckie 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Error-Correcting Output Codes (ECOC) provide a general foundation for robust structured output encoding, leveraging coding-theoretic redundancy to map class labels into structured codewords rather than fragile one-hot encodings. While this robust encoding paradigm enhances empirical defense in deep learning, it remains a heuristic defense susceptible to adaptive adversaries, and to date no formal certification guarantee exists. We bridge this gap by presenting the first certified robustness framework for ECOC-based models. Leveraging per-bit certification and decoding-aware analysis, we derive closed-form robustness bounds for both hard and soft decoding schemes, enabling efficient and scalable certification for structured multi-class outputs. Extensive experiments show that our approach consistently certifies larger radii and higher certifiable coverage than standard certification of the same model, while significantly increasing resistance to adaptive adversarial attacks. These results establish robust structured output encoding as a principled, verifiable foundation for certified multi-class prediction.

---


### 372. [MARL-CD: Cooperative Multi-Agent Reinforcement Learning for Causal Discovery](https://arxiv.org/abs/2612.21466)

**<font color=#1a73e8>作者：</font>** Yuan Le  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Score-based causal discovery from observational data seeks a directed acyclic graph (DAG) minimizing a regularized goodness-of-fit score over a super-exponential search space. Existing single-agent reinforcement learning (RL) methods face sharp trade-offs: one-shot graph decoders (RL-BIC) suffer from $O(d^2)$ credit assignment and wasted cyclic evaluations; ordering-based policies (CORL) incur $O(d^3)$ autoregressive decoding over complete super-DAGs; and stateless continuous policy gradients (ALIAS) sacrifice data conditioning, node-level credit assignment, and matched-budget efficiency. We introduce MARL-CD, a cooperative multi-agent RL framework casting DAG discovery as a variable-level Markov game on the strict DAG manifold $\mathbb{D}_d$. Assigning one parameter-shared agent per variable with complete 1-step operators (Add, Delete, Reverse, No-Op), MARL-CD guarantees 100% acyclicity at every step via Two-Phase Conflict-Resolved DAG Coordination, replaces soft matrix-exponential penalties with exact reachability masking, and enables node-level credit assignment via exact/counterfactual BIC decomposition and potential-inspired shaping. A permutation-equivariant, shared-graph CTDE architecture combining observational priors, a Transformer encoder, and BidirectionalDynamicGCN is trained with MAPPO, Boltzmann elite warm-starts, topological macro-relocation (OrdElite), and GMM-rectified distillation. Across nine linear ($d=12,30$), nonlinear (QR/GPR), and Sachs benchmarks over 50 seeds against 13 baselines from six paradigms, MARL-CD cuts SHD by 4x-14x over RL-BIC (3.6x-9.2x in full-budget audits at ~20x fewer evals), matches or outperforms CORL-2 on 8/9 benchmarks (up to 7.2x fewer evals), beats 2026 foundation models on 8/9 benchmarks ($p<10^{-7}$) with 100% valid DAGs, and outperforms ALIAS on 6/6 10-12 node and Sachs tasks under matched budgets.

---


### 373. [Rethinking Diffusion for VI-ReIDa: From Pixels to Priors](https://arxiv.org/abs/2612.21470)

**<font color=#1a73e8>作者：</font>** Qing Li, Jiesheng Xiao, Junzhou Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visible-infrared person re-identification (VI-ReID) faces a persistent data-hunger bottleneck: assembling identity-consistent cross-modal pairs at scale is prohibitively hard. We argue that importing diffusion priors-identity-preserving, modality-robust cues encoded by pretrained diffusion models-offers a viable route forward beyond ever-tighter discriminative objectives. We operationalize this idea via two complementary channels aimed at efficient prior utilization. First, pose-guided conditioning expands pose diversity while preserving identity across RGB/IR, providing controllable, identity-consistent supervision where real pairs are scarce. Second, we align the ReID network to multi-scale intermediate features of a pretrained diffusion model, transferring identity-invariant and modality-robust cues at the feature level. With the pixel-to-prior information from diffusion models, we find that more challenging pose queries can be distinguished, and there is a consistent increase in inter-ID dispersion and intra-ID compactness. We refer to this two-channel framework as Pixels-to-Priors for VI-ReID (P2P-ReID). Experiments across standard protocols on SYSU-MM01 and LLCM consistently show gains over the baseline DiVE on multiple backbones, with ablations confirming the complementary value of controllable synthesis and feature-level transfer

---


### 374. [Weight Footprints: Comparing Vision Networks Without Data](https://arxiv.org/abs/2612.21473)

**<font color=#1a73e8>作者：</font>** Fizza Rubab, Ekaterina Rapinchuk, Arun Ross  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Comparing different vision-based deep neural networks usually requires shared images, which may be unavailable when data are private or checkpoints are released without them. For tasks with spatially registered inputs such as aligned faces and medical images, we propose weight footprints, data-free descriptions of how a network responds to changes of its input image. We build a footprint as a quadratic map that best predicts the output of a network under a Gaussian model of natural-image spectra. The coefficients of this map are the average Jacobian and curvature of the network, which we estimate in a single deterministic pass by propagating a second-order expansion through the layers, without sampling input images. The footprints of all networks of a task are expressed along the same image changes and are therefore comparable across arbitrary architectures. On faces, traffic signs, microscopy images, clothing and digits, footprint similarity closely follows similarity on real test images in most collections and, unlike weight-only baselines, also ranks pairs of networks within a family correctly. Footprints also show which image changes affect each network. We demonstrate the use of weight footprints for network interpretation, training-data provenance across multiple architectures and backdoor localization. None of these analyses requires images or forward passes through the network.

---


### 375. [AutoHuman: Automatic MetaHuman Creation from a Smartphone Video](https://arxiv.org/abs/2612.21482)

**<font color=#1a73e8>作者：</font>** Yuxuan Han, Feng Xu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Creating a personalized MetaHuman from a smartphone video typically requires substantial manual work and carefully controlled lighting during capture. We present AutoHuman, a fully automatic pipeline that reconstructs personalized geometry and material maps from a single smartphone video captured in the wild. By integrating illumination removal, reconstruction, and MetaHuman creation into a unified workflow, AutoHuman reduces manual effort and relaxes lighting requirements, making personalized digital human creation more accessible and scalable. Our code is available at this https URL.

---


### 376. [Causal Bayesian Optimization with Mechanism-Adaptive Kernel Ensembles](https://arxiv.org/abs/2612.21483)

**<font color=#1a73e8>作者：</font>** Heng Zhang, Qin Lu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many applications in science and engineering involve optimizing a black-box function with decision variables interacting through a given causal graph. Under a limited evaluation budget, causal Bayesian optimization (CBO) exploits the graph to select interventions, while model-based CBO (MCBO) learns individual structural mechanisms and propagates their posterior uncertainty through the graph. However, existing approaches typically rely on Gaussian process (GP) surrogates with a single pre-selected kernel for all mechanisms, although appropriate kernels may differ across nodes and are generally unknown in advance. To address this issue, we build on MCBO and propose Mechanism-Adaptive Kernel Ensembles (MAKE). Specifically, MAKE models each mechanism with a finite ensemble of GPs, yielding a GP mixture posterior with weights adapted to observed data. Thompson sampling (TS) selects interventions by propagating the sampled structural model through the causal graph. For the single-objective soft-intervention setting, we establish a sublinear cumulative Bayesian regret bound under a well-specified finite kernel dictionary. A key analytical step controls cross-kernel posterior disagreement through the predictive information that observations provide about the latent kernel index. We further extend MAKE to multiple conflicting objectives using TS-based expected hypervolume improvement over possibly optimal intervention sets. Across six single-objective and four multi-objective causal and function-network benchmarks, MAKE achieves competitive performance relative to state-of-the-art alternatives.

---


### 377. [AVXMIKE: Accelerating MIKE with AVX-512 on x86 Processors](https://arxiv.org/abs/2612.21485)

**<font color=#1a73e8>作者：</font>** Yunqi Wen, Zhi Hu, Xuzhe Liu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Module Isogeny Key Exchange (MIKE) is an emerging post-quantum non-interactive key exchange proposal based on a Hermitian module action on supersingular elliptic curves. It combines compact public keys and efficient key agreement with a concise reference implementation, making it a promising candidate for practical use. AVX-512 has accelerated related cryptographic software on x86 by exploiting parallelism in multiprecision arithmetic. To exploit this parallelism in MIKE, we present AVXMIKE, a low-latency implementation designed for constant-time execution. It covers all six FastMIKE and RigorousMIKE parameter sets. We tailor field arithmetic to x86 processors using AVX-512 integer fused multiply-add instructions and apply a Montgomery bias to remove a conditional subtraction in extension-field multiplication. We simplify projective inversion in theta coordinates and reorganize multiplications in elliptic-curve and theta arithmetic to expose independent operations. Moreover, we use measured SIMD costs to select strategies for the elliptic-curve and four-dimensional theta isogeny chains by dynamic programming. Compared with the original C implementation using optimized 64-bit field assembly on the same processor, AVXMIKE accelerates complete Keygen and Exchange by $2.17$--$2.93\times$ and $2.38$--$3.20\times$ on the Intel Core i7-11800H, and by $2.14$--$2.84\times$ and $2.92$--$3.97\times$ on the AMD Ryzen~7~9700X, respectively.

---


### 378. [Training Health Agents for Proactive User Understanding](https://arxiv.org/abs/2612.21495)

**<font color=#1a73e8>作者：</font>** Leena Mathur, Konstantina Christakopoulou, Taedong Yun 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Interactive AI agents that support human well-being must accurately and efficiently build an understanding of each user's health context, including their goals, needs, and concerns. While current agents excel at being perceived as empathetic, they often fail to proactively gather information to understand users' health contexts. This paper introduces ProPHA, a reinforcement learning method for training health agents to proactively understand users during multi-turn dialogue interactions, with rewards that balance information gathering about users with adherence to best practices for clinical communication. We ground our experiments in the domain of sleep health, with a health agent attempting to understand users' sleep concerns. Small open-source models trained with ProPHA can exhibit improvements in information gathering ability by up to 16.6 percentage points, while maintaining strong conversational abilities. We use ProPHA to contribute insights for training health agents to support human well-being.

---


### 379. [Towards Automated Algebraic Side-Channel Analysis of Sequential Circuits](https://arxiv.org/abs/2612.21510)

**<font color=#1a73e8>作者：</font>** Shakil Ahmed, Kaveh Shamsi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Algebraic side-channel analysis leverages formal methods such as SAT or SMT to recover secret key bits from side-channel information. For generic combinational circuits, recent pseudo-Boolean SAT-based procedures (PowerSAT attacks used in circuit deobfuscation) automate this process by iteratively generating and performing informative power queries and incrementally constraining the key space to keys consistent with the power side-channel observations until a consistent key assignment is found or the current power model is proven insufficient to determine a functionally unambiguous key. However, existing PowerSAT variants are combinational. We present a SAT-based framework for sequential side-channel analysis that operates over sequential transition-power models using incremental bounded model checking (BMC) techniques. While the base procedure is sufficient for theoretical security analysis of sequential circuits against error-free toggle-count-observing attackers, for live attacks, we use small machine learning (ML) models to map real traces to the Boolean/integer information that the algebraic side needs. We explore predicting toggle counts of subsets of wires using ML from traces, which works in practice because real traces leak more than aggregate toggle counts. We pair this with error handling and modeling on the SAT side. We evaluate our procedures using ideal and FPGA traces against small generic sequential circuits and against full-unknown-state Trivium. Our ML-algebraic hybrid framework was able to recover the 288-bit state of Trivium in its post-initialization phase in less than a minute with little circuit-specific manual work by simply feeding its sequential circuit description to the procedure.

---


### 380. [The Cost of Selective Reporting under Limited Verification](https://arxiv.org/abs/2612.21522)

**<font color=#1a73e8>作者：</font>** Yian Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A search service can show a verifier one genuine match and leave a better one unreported. How often must the verifier consult a human if it can inspect only a few entries? We minimize consultations under a specified reporting rule and bound the error in each class under every reporting strategy. For independent, identically distributed items on finite alphabets, we characterize the least communication needed to attain the minimum consultation rate. A report can serve several records if the same verification rule is cheapest on each of them and the other reports remain safe to offer. This gives a linear program with set entropies as costs. For records with several matches we show how to test whether an arbitrarily weak signal about human and machine errors raises the required rate. Two search problems with the same entry frequencies, record entropy and cost without communication have limiting rates of 0.777 and 1.267 bits per item. We also quantify the reduction in communication when a small increase in consultations is allowed.

---


### 381. [PyroSTEF: Spatiotemporal Fusion of Multispectral Satellite Observations and Environmental Context for Wildfire Progression Forecasting](https://arxiv.org/abs/2612.21543)

**<font color=#1a73e8>作者：</font>** Md Abdullah Al Mazid, Malek Adjouadi, Naphtali Rishe  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Accurate forecasting of wildfire progression is critical for proactive disaster management, effective resource allocation, and mitigating the adverse impacts of wildfires on human communities and ecosystems. Forecasting wildfire progression from satellite image time series requires distinguishing predictive evidence from historical observations that may no longer reflect the evolving fire front. Increasing the observation history alone does not guarantee improved forecasting. We introduce PyroSTEF, a spatiotemporal fusion framework that jointly represents multispectral Visible Infrared Imaging Radiometer Suite (VIIRS) observations, burned-area (BA) history, and environmental context. Its spatial encoder-decoder combines residual feature learning, channel recalibration, and multiscale context extraction while preserving observation-specific features. A globally learned temporal fusion mechanism integrates these representations before pixel-level prediction. On the public TS-SatFire benchmark, uniform aggregation yields mean micro-averaged F1 scores of 0.404 and 0.235 for two and six observations, respectively, while our proposed PyroSTEF achieves 0.612 $\pm$ 0.023 (five-seed mean $\pm$ sample SD) with six observations. The initialization-paired comparison at fixed history length yields a micro-F1 gain of 0.386. Five retrained TS-SatFire configurations achieve 0.371 to 0.398 under the common evaluation protocol. The learned fusion assigns greater weight to recent observations, with a mean coefficient of 0.616 for the latest observation. Removing environmental covariates reduces micro-F1 to 0.541, demonstrating their complementary predictive contribution within the framework. These findings highlight the importance of temporal evidence integration and environmental context for forecasting benchmark-defined changes in observed burned area.

---


### 382. [From mechanistic simulation to agentic operational intelligence for adaptive and sustainable wastewater treatment](https://arxiv.org/abs/2612.21545)

**<font color=#1a73e8>作者：</font>** Senyuan Gu, Ruihong Qiu, Mudi Zhai 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Wastewater treatment plants face increasing pressure to meet stringent effluent standards while reducing energy consumption and greenhouse gas (GHG) emissions. Although mechanistic process models provide a rigorous basis for evaluating treatment performance and emissions, their practical application remains limited by the lack of scalable decision frameworks that translate model outputs, operational data, and engineering knowledge into actionable strategies under nonlinear dynamics, disturbances, and competing objectives. Here, we develop a multi-agent hybrid intelligence framework that, for the first time, enables automated, knowledge-informed simulation, diagnosis, and control strategy optimisation through the automatic generation of wastewater treatment digital twins. The framework integrates mechanistic modelling with a retrieval-augmented engineering knowledge base to support digital twin generation and domain-consistent reasoning. Equipped with specialised domain skills and tools, coordinated agents orchestrate simulations, interpret outputs, and evaluate operational adjustments under human oversight. We demonstrate the framework through digital twin generation, process anomaly diagnosis and corrective control under an influent disturbance, and multi-objective control optimisation. The results demonstrate its ability to diagnose process anomalies and identify operational strategies that maintain effluent compliance while reducing energy consumption and GHG emissions. By enabling transparent, knowledge-informed reasoning over mechanistic simulations, this framework transforms wastewater process modelling beyond conventional scenario analysis towards more efficient, resilient, and low-carbon operations.

---


### 383. [CanoST: Learning Canonical Generative States for Continuous Space-Time Video Super-Resolution](https://arxiv.org/abs/2612.21557)

**<font color=#1a73e8>作者：</font>** Geunhyuk Youk, Jeonghyeok Do, Munchurl Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continuous space-time video super-resolution (C-STVSR) reconstructs a low-resolution, low-frame-rate video at any target spatial resolution and frame rate, a pair we refer to as an output request. Existing generative C-STVSR methods repeat generation from the same input video at each target resolution and frame rate, increasing cost and allowing restored details to vary across requests. We propose CanoST, which runs a video diffusion model once per input video to produce a request-independent canonical generative state. The state combines the input frames restored with a fixed spatial upscaling factor and their multiscale VAE decoder features. A continuous renderer reconstructs outputs at arbitrary spatial resolutions and timestamps from this state. We further introduce canonical-state adaptation, which trains the generator through rendered outputs at intermediate timestamps and larger spatial upscaling factors, shaping the state to support these outputs even though it remains defined only at input timestamps. Experiments on five benchmarks demonstrate state-of-the-art perceptual quality, with LPIPS reductions of 11.9%-24.9% relative to the best competing result in each GoPro setting. Compared with the evaluated generative C-STVSR methods, CanoST improves temporal consistency and consistency across output requests while achieving a 1.8-4.5$\times$ speedup over the fastest of these methods.

---


### 384. [Enhancing Zero-Shot Intention Decoding by Focusing on the Speech Planning Phase](https://arxiv.org/abs/2612.21563)

**<font color=#1a73e8>作者：</font>** Ha-Na Jo, Eunyeong Ko, Jung-Sun Lee  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Zero-shot intention decoding is important for speech brain-computer interfaces (BCIs), where neural activity at inference may differ from controlled conditions used for model training. This challenge becomes pronounced in noisy speech, where target-related planning activity coexists with concurrent articulation and other interfering processes. We investigate whether focusing on speech-planning-related activity provides a more transferable representation for zero-shot decoding. We jointly train electroencephalogram (EEG) decoders using overt and imagined speech to emphasize shared planning-related activity, then restrict training and inference to an early post-cue interval of 0.1--0.5 s. Experiments with five EEG decoding architectures show that joint imagined--overt training consistently improves zero-shot decoding over imagined-only training, while planning-phase-focused learning achieves further gains across all models. Temporal ablation shows that performance peaks in the early planning window and decreases in later windows. These results suggest that focusing on the speech planning phase supports robust zero-shot intention decoding under noisy speech conditions.

---


### 385. [LoopDelta: Internal Bit Allocation for Cross-Loop Residual KV Codecs](https://arxiv.org/abs/2612.21564)

**<font color=#1a73e8>作者：</font>** Yihan Xia, Deen Ma, Yuekun Tang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped transformers reuse the same layers but cache separate keys and values for each loop. One way to compress these caches is to store a shared reference, or anchor, and encode each remaining loop as a residual relative to that anchor. At fixed storage, lowering anchor precision frees bits for a residual but changes the residuals of every loop that uses the anchor. We introduce LoopDelta to choose where to spend these bits without rerunning the model for every candidate. We perturb each loop to measure how sensitive the output distribution is to cache errors, then weight each candidate's relative reconstruction error by that sensitivity. Across two Ouro models and five budgets each, LoopDelta matches all ten choices made by exhaustive evaluation on calibration text. Seven choices also minimize Kullback-Leibler (KL) divergence from the uncompressed model on held-out text among the candidates tested. On Ouro-1.4B, transferring one bit of precision from the anchor to the first loop reduces KL by a third, whereas either other transfer increases it. These results support using calibration to select for output fidelity and checking reasoning accuracy separately, as equal-storage KL gains do not consistently improve accuracy.

---


### 386. [Recovering Intention from Distorted Speech in Patients Using EEG](https://arxiv.org/abs/2612.21568)

**<font color=#1a73e8>作者：</font>** Ha-Na Jo, Eunyeong Ko, Jung-Sun Lee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Speech-production variability in patients with speech impairments can cause the produced utterance to deviate from the speaker's intended message. For electroencephalogram (EEG)-based intention decoding, such variability may introduce articulation-dependent patterns into learned representations, leading to inconsistent performance between correctly articulated and misarticulated speech. To address this problem, we recorded EEG data from speech-impaired patients during a speech task containing both articulation conditions and developed a learning framework that combines multitask learning, dual attention, and distribution alignment to reduce articulation-related bias. The proposed method reduced the correct--misarticulated performance gap from 7.05 to 1.99 percentage points while maintaining competitive overall decoding performance. Frequency-specific analysis further showed significant reductions in articulation-related spectral bias across frequency bands. These findings suggest that reducing articulation-dependent variability can stabilize EEG-based intention decoding when speech production does not reliably reflect the intended message, providing preliminary evidence toward more reliable assistive communication.

---


### 387. [Semantic Representations Across Imagery Conditions in EEG Decoding](https://arxiv.org/abs/2612.21583)

**<font color=#1a73e8>作者：</font>** Eunyeong Ko, Ha-Na Jo, Jung-Sun Lee  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Semantic decoding from electroencephalogram often assumes a fixed internal expression for each target, although the same communicative intent arises under different imagery conditions. We propose a multi-imagery paradigm in which identical semantic targets are expressed through word, sentence, and visual imagery alongside a rest state in 20 healthy participants. Signal analysis shows spectral and spatial variability specific to each participant and a weak positive correspondence of semantic target contrasts across imagery conditions. The imagery condition explains more signal variance than the semantic target. We further propose a decoder that combines fixed filter banks with a dual dilated block and evaluate cross-imagery decoding, in which the test imagery condition is unseen during training. After Holm correction, the proposed decoder exceeds chance level in all six directed imagery pairs, and seven baseline architectures also exceed chance level in most directions. Cross-imagery accuracy remains below the accuracy within the same imagery condition, which indicates partial transfer. In multi-imagery decoding, which pools all imagery conditions, the proposed decoder achieves the highest accuracy among the compared models. These findings suggest that information related to semantic targets partly carries over to imagery conditions unseen during training.

---


### 388. [JVC: Joint Vision Cross-Attention for Fine-Grained Badminton Stroke Recognition](https://arxiv.org/abs/2612.21588)

**<font color=#1a73e8>作者：</font>** Navneeth Dhamotharan, Bin Han  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Badminton is one of the fastest racket sports, making fine-grained stroke recognition challenging due to rapid motion, brief contact events, and subtle differences between visually similar strokes. Existing RGB-pose methods often combine appearance and skeleton features only after substantial spatial or temporal aggregation, limiting pose-guided access to local visual evidence. We propose JVC, a Joint Vision Cross-Attention model in which joint-aligned skeleton tokens query spatial visual tokens frame by frame, allowing body-structured motion cues to guide visual feature selection. The fused representations are further refined through divided joint-time attention and aggregated using motion-aware temporal weighting. On FineBadminton-20K, JVC achieves 79.00\% eight-class stroke-recognition accuracy, outperforming the strongest RGB-pose fusion baseline by 1.76 percentage points and the strongest badminton-specific baseline by 3.14 points. These results demonstrate the effectiveness of joint-conditioned visual fusion for badminton stroke recognition.

---


### 389. [Toward Robust EEG-Based Speech Detection Using Vowel-Specific Temporal and Spectral Features](https://arxiv.org/abs/2612.21590)

**<font color=#1a73e8>作者：</font>** Seung-Han Kim, Seo-Hyun Lee  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Conventional automatic speech recognition systems suffer substantial performance degradation in noisy environments or under impaired speech conditions and are inapplicable to individuals unable to vocalize. Electroencephalogram (EEG)-based speech decoding offers a promising alternative; however, in phoneme-level tasks, difficulty in localizing phoneme onset and variability in phoneme duration destabilize signal alignment, making time-axis-sensitive representations vulnerable. We compared temporal-domain EEG representations with spectral representations based on mel-frequency cepstral coefficients for detecting the presence of vowels during whispered speech tasks and assessed their stability under practical low-channel settings with limited spatial information. Spectral-domain features generally outperformed temporal-domain features for most vowels and maintained stable vowel detection performance as the number of EEG channels decreased. These findings suggest that spectral representations are practical for EEG-based vowel detection and support their potential for robust and accessible neural communication for individuals who have lost, or are progressively losing, the ability to speak.

---


### 390. [PatchMend: Backbone-Preserving Representation Adaptation for PatchTST under Block Missingness](https://arxiv.org/abs/2612.21592)

**<font color=#1a73e8>作者：</font>** Peiguang Zhang, Heping Fang, Peng Yang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Contiguous block missingness degrades the accuracy of pre-trained multivariate time series forecasters such as PatchTST. Existing approaches reconstruct missing histories, replace the forecaster with a missing-aware model, fine-tune its weights, or revise its output. However, fine-tuning can change complete-input predictions, requiring an additional model copy or prediction head when the original behavior must be retained. Standalone imputation introduces auxiliary model parameters to reconstruct raw histories. Model replacement likewise discards the existing predictor, while output revision operates after its internal patch representations have been mapped to forecasts. These trade-offs motivate a compact adaptation module that exploits internal patch features while preserving the original predictor. To address these limitations, we propose PatchMend, a missing-aware representation adaptation framework that keeps the PatchTST encoder and prediction head frozen. PatchMend combines patch-aligned mask summaries with corrupted encoder features through Feature-wise Linear Modulation (FiLM) and a shared expansion-projection MLP. The resulting representation adjustment passes through the original readout, with exact zero adjustment enforced on complete inputs. Across six multivariate benchmarks under synthetic block missingness, unified comparisons with interpolation, learned imputation, output revision, missing-aware forecasting, and fine-tuning evaluate its accuracy-parameter-storage trade-offs. With 5,387 or 142,587 trainable adaptation parameters, task-supervised PatchMend (P-MSE) reduces MSE by 21.22% to 67.45% relative to mean filling at a missing rate of 0.5. On ECL, it achieves 6.95% lower MSE than a same-information output-residual control with a comparable parameter budget, supporting the utility of adapting representations through the existing readout.

---


### 391. [Few-Shot Cross-Subject Intracortical Speech Decoding Using the Shared Response Model](https://arxiv.org/abs/2612.21595)

**<font color=#1a73e8>作者：</font>** Ji-Hoon Heo, Jun-Young Kim, Seo-Hyun Lee  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent advances in invasive speech brain-computer interfaces (BCIs) have demonstrated promising speech decoding performance. However, most existing approaches remain subject-dependent, requiring substantial amounts of neural data from each new user. In this study, we propose a shared response model (SRM)-based few-shot cross-subject adaptation framework that extracts shared neural representations from attempted and inner speech without requiring precise temporal correspondence across subjects. Using intracortical recordings from four participants performing attempted and inner speech tasks involving the same seven words, we construct a shared latent space from three source subjects and align neural responses from a held-out subject using limited target calibration data. A subject-specific decoder is then trained on the aligned neural features under a leave-one-subject-out evaluation setting. Experimental results show that SRM achieved the highest mean accuracy of 41.05% with target-only calibration, compared with 39.46% for the second-best method, principal component analysis (PCA). When source data were incorporated, SRM achieved the highest mean accuracy of 42.51%, compared with 35.60% for the second-best method, PCA followed by hyperalignment. These findings suggest that SRM-based alignment may improve word decoding performance with limited target calibration data, although the benefits of incorporating source-subject data remain modest and require further validation.

---


### 392. [Scalable Binary Attribution via Dual-Shell Optimization and Trajectory Readout](https://arxiv.org/abs/2612.21602)

**<font color=#1a73e8>作者：</font>** Zihan Gu, Jiangcan Jia, Junchi Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Circuit discovery and targeted model editing both rely on attribution to identify which components to retain, replace, or remove. These interventions are binary, yet many attribution methods optimize continuous masks whose performance can degrade after thresholding. Searching directly over binary masks avoids this mismatch, but a single scalar reward provides little guidance on how to assign credit across millions of components. We introduce \textbf{Antipode}, a scalable attribution framework that evaluates strictly binary interventions while using dense, per-component gradients to learn a ranking. At each step, our dual-shell approach perturbs the ranking scores in opposite directions to construct a sparse mask and a dense mask. The dense mask can reveal interactions that the sparse mask misses when cooperating components are inactive. Antipode uses gradients evaluated at both masks to update the shared ranking scores. A streaming trajectory readout tracks scores and gradients in linear space and uses validation data to select a single ranking for all test sparsities. From circuits of $156$ components to attribution problems involving $2.75$ million units, Antipode ranks first on ten of twelve benchmarks, achieving $98.5\%$ of the best score on average. These results show that large-scale attribution can exploit dense gradient information while remaining strictly binary throughout evaluation.

---


### 393. [Beyond Marginal Calibration in Gaussian Inverse Problems for Slice-Wise Reconstruction](https://arxiv.org/abs/2612.21616)

**<font color=#1a73e8>作者：</font>** Rohan Sharma, Arjun Mehta, Dev Kapoor 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Slice-wise generative reconstruction can produce plausible individual images while misrepresenting uncertainty in measurements computed across slices. This study isolates the effect of cross-slice covariance using a linear Gaussian inverse problem with an analytically available posterior. Five covariance constructions share the exact posterior mean and marginal variances: independent residuals, fixed autoregressive correlation, prior autoregressive correlation, a shared residual, and the exact conditional covariance. Six acquisition and prior configurations are evaluated with 6,000 synthetic realizations each. Under prior correlation 0.9 and sampling every fourth slice, nominal 90% intervals for the axial mean cover 56.20% of targets with independent residuals and 96.33% with fixed correlation 0.8; coverage for adjacent differences is 99.46\% and 80.63\%, respectively. The exact covariance gives 89.80% and 90.02%. Empirical coverage agrees with the analytic Gaussian prediction within 1.52 percentage points across the complete design. These results distinguish marginal calibration, inter-slice smoothness and uncertainty in derived measurements. The benchmark is a controlled statistical model, not an evaluation of a trained diffusion network or patient images.

---


### 394. [RSI-ICD: Recursive Self-Improvement of Multi-Agent Workflows for Clinical Coding](https://arxiv.org/abs/2612.21618)

**<font color=#1a73e8>作者：</font>** Aonan Su, Zhonghui Xie, Lizhang Yu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Background and Objectives. Clinical coding workflows can repeatedly omit procedures or lose diagnostic evidence. RSI-ICD traces these errors and automatically revises the multi-agent program that assigns International Classification of Diseases (ICD) codes. Methods. A review agent checks disputed codes against the clinical record and ICD catalog. A teacher revises prompts and program logic. A verifier compares each frozen revision with its parent on the same records and logs when to reuse an edit. Model weights remain fixed. We evaluated RSI-ICD on MIMIC-IV ICD-9 and ICD-10 cohorts and Chinese inpatient records. We tested input compaction and transfer across models and departments. Results. On 200 test records per MIMIC-IV cohort, RSI-ICD increased the mean of diagnosis and procedure micro-F1 over the initial workflow by 6.53 percentage points for ICD-9 and 9.90 points for ICD-10. Three independent ICD-10 optimization runs each improved mean F1 on the same test cohort. The selected ICD-10 program processed diagnosis and procedure evidence separately. With matched version selection and output recovery, its mean F1 was 1.55 points higher than that of the prompt-only workflow (95% CI -0.55 to 3.76). In 20 of 24 cases sampled by coding outcome, the workflows first diverged during evidence extraction or handling. Execution traces supported 21 of the 24 explanations. Conclusions. RSI-ICD improved diagnosis and procedure coding over the initial workflow in both ICD systems. Its revision history links recurring coding errors to program changes and their measured effects on subsequent executions.

---


### 395. [ARStereo: Rethinking Monocular Geometry Priors for Zero-Shot Non-Lambertian Stereo Matching](https://arxiv.org/abs/2612.21621)

**<font color=#1a73e8>作者：</font>** Zhiyue Zhang, Muxin Liu, Xiaoyang Lyu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent stereo foundation models, enabled by large-scale training data and pretrained visual representations, have demonstrated strong zero-shot generalization across diverse scenes. Nevertheless, they remain unreliable on non-Lambertian surfaces, such as reflective and transparent objects, where view-dependent appearance makes binocular correspondence inherently ambiguous. Although targeted training data can improve performance in these challenging regions, excessive specialization may compromise the general matching capability of stereo foundation models. To address this challenge, we propose ARStereo, a framework that combines complementary model-level and data-level designs. At the model level, we introduce a Monocular-to-Stereo Adapter (M2SA), which transforms intermediate representations from a frozen monocular depth foundation model into multi-scale, matching-aware structural features before cost-volume construction. We further incorporate surface-consistency guidance into recurrent refinement, leveraging local geometric discrepancies between monocular and stereo estimates to guide disparity updates. At the data level, we construct the Ambiguous Regions Stereo (ARS) dataset, comprising 25K synthetic stereo pairs with diverse objects, non-Lambertian materials, and illumination conditions. By balancing ARS with general stereo training data, ARStereo improves matching in challenging regions while preserving broad zero-shot generalization. Experiments show that ARStereo achieves state-of-the-art performance on Booster and substantial improvements on reflective and transparent regions, while maintaining leading or competitive zero-shot accuracy on KITTI and Middlebury. Qualitative results further demonstrate robust generalization to in-the-wild non-Lambertian scenes. Code is available at this https URL.

---


### 396. [How Complete Should a Reference Be? A Benchmark Audit for Fluorescence Spot Detection](https://arxiv.org/abs/2612.21625)

**<font color=#1a73e8>作者：</font>** Jiyeong Kong, Pan-Gyun Jeong, Kyung-Tae Kang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fluorescence spot-detection benchmarks in biology and medicine often rely on reference annotations that are incomplete, ambiguous, or inconsistently defined. In such settings, detector performance is not determined solely by model predictions; it can also depend on which faint or ambiguous signals are counted as reference positives. We formulate this issue as a reference-audit problem: instead of treating the evaluation reference as fixed ground truth, we test whether benchmark outcomes remain stable under plausible changes in reference definition and annotation completeness. Using the public FISH_spots dataset, a benchmark for fluorescence in situ hybridization (FISH) spot detection, we construct Raw, Lenient, and Strict audit references and evaluate diverse classical and learning-based detectors under a unified point-matching protocol. We further apply annotation-retention stress tests that simulate random and structured missing-label mechanisms. Across these audits, changing only the evaluation reference can alter measured F1 scores and model rankings, including the selected top-1 detector, even when aggregate rank correlation remains high. These findings suggest that model selection in fluorescence spot-detection benchmarks should be tested across plausible reference definitions, rather than based on a single reference annotation set.

---


### 397. [RCGOcc: Scale-Adaptive Gaussian Splatting for Radar-Camera 3D Occupancy Prediction](https://arxiv.org/abs/2612.21626)

**<font color=#1a73e8>作者：</font>** Geunju Baek, Geonho Bang, Dongyoung Lee 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable 3D semantic occupancy prediction is essential for autonomous driving. Despite recent advances in camera-based methods, depth ambiguity and adverse imaging conditions remain challenging, motivating radar-camera fusion to exploit radar's direct range measurements and environmental robustness. However, existing radar-camera occupancy methods primarily focus on multimodal fusion, leaving spatial representations and temporal fusion insufficiently tailored to occupancy prediction. Consequently, representational capacity is allocated according to occupied volume rather than the geometric detail required by scene elements, while temporal fusion either fails to align moving objects or retains only part of the scene. We propose RCGOcc, a Gaussian-based radar-camera framework with Scale-aware Gaussian Splitting (SGS), Multi-Scale Splatting (MSS), and Group-wise Temporal Merging (GTM). SGS and MSS construct a scale-adaptive representation: SGS allocates different numbers of primitives according to object scale, while MSS iteratively applies SGS at progressively finer voxel resolutions and fuses the resulting features across voxel scales. GTM aligns past Gaussians using ego motion and predicted velocities, then merges redundant Gaussians within each scale group into a compact set. RCGOcc achieves state-of-the-art performance on OmniHD-Scenes, outperforming the previous best radar-camera method by +4.4 SC IoU and +4.0 mIoU, and further demonstrates its applicability to conventional radar on Occ3D-nuScenes.

---


### 398. [A Reduced-Order Lagrangian Neural Operator with Physics-Attention for Learning Geometric PDE-Driven Surface Evolution](https://arxiv.org/abs/2612.21632)

**<font color=#1a73e8>作者：</font>** Shengjun Liu, Zhenyu Wang, Hanchao Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In geometric PDE-driven surface evolution, each update changes the geometry that governs subsequent motion. Moving-mesh solvers repeatedly update geometry-dependent operators on the evolving mesh, and learned full-mesh time-steppers advance every vertex. In both cases, a finer mesh increases the work required throughout the rollout. We introduce MS-RPA-LNO, a reduced-order Lagrangian neural operator that separates temporal evolution from full-mesh reconstruction. Its time-stepper combines multi-scale neighborhood features with Physics-Attention to predict a block of frame-averaged velocities on sparsely sampled surface points in a single evaluation. Integrating these velocities produces a reduced trajectory from which a geometry-aware lifting operator reconstructs the evolving surface at different mesh resolutions. We evaluate second-order mean curvature flow and fourth-order Willmore flow on the same partition of initial geometries using flow-specific numerical references. The longest rollouts reach 10 and 25 times the duration of the respective training trajectories, corresponding to 400 and 1,000 frame intervals. At the final reported horizon for each dataset and flow, MS-RPA-LNO reduces the full-mesh vertex-position mean squared error relative to the best baseline by 70.1% to 99.7% for mean curvature flow and 46.3% to 74.6% for Willmore flow. On the Bob mesh, complete rollouts are 274 and 377 times as fast as the respective Runge-Kutta and finite-element reference solvers. These results show that sparse Lagrangian evolution supports accurate long-horizon prediction on full-resolution surface meshes at lower computational cost.

---


### 399. [The A4-Park Neural Operator with Geometry as an Input](https://arxiv.org/abs/2612.21635)

**<font color=#1a73e8>作者：</font>** Wenpu Du, Wenzheng Xu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural operators learn reusable field-to-field maps for PDEs, but most still learn geometry, material symmetry, and wave physics from data. Changing the equation or material requires retraining, model parameters grow with problem size, and extrapolation is limited by data coverage. A central question is how to encode physical symmetry into the operator so that a single readout can be reused. This paper proposes the A4-Park neural operator, which combines a four-axis tetrahedral encoding, four A4 generators spanning linear equivariant kernels, a Park frame with an operator co-rotation transform (OCRT), and task geometry as an input. A unified slot readout is fitted for each task in closed form. A4 equivariance compresses a 36-dimensional kernel to four dimensions; deviatoric channels form a tight frame; and common rotations are equivariant to machine precision. At the same parameter budget, its iterative branch outperforms FNO and DeepONet on cubic elasticity, loading history, and 1D/2D waves. Using published elastic constants, it predicts plane-strain waves in W, Al, Si, Ni, and Cu crystals. Per-crystal readout fitting achieves lower one-step and long-time errors than random and dense kernels. Exchanging the W and Cu propagation operators increases the error by more than ten orders of magnitude after refitting. The framework distills Clarke projection, Fortescue decomposition, and the Park transform from three-phase electrical engineering into a transferable algebra, with applications ranging from electric machines to multiphase systems and material waves. A4-Park demonstrates that symmetry can be encoded as kernel algebra rather than learned from data, pointing toward next-generation interpretable, low-parameter, physics-symmetric neural operators.

---


### 400. [Rethinking Depth in Looped Transformers: Mechanisms, Capabilities, and Computational Trade-offs](https://arxiv.org/abs/2612.21644)

**<font color=#1a73e8>作者：</font>** Yulin Li  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The amount of computation needed to make a prediction can vary considerably across inputs, yet a conventional Transformer processes every token through the same number of layers. A looped Transformer can vary its computational depth by repeatedly applying a shared block of layers to an evolving representation. This paper traces the development of looped Transformers from early work on weight sharing and adaptive computation in machine translation to recent efforts to improve reasoning by increasing depth at inference time. Under what conditions can a model solve harder problems by running the same block more times than it did during training? We approach this question by examining how architecture and training shape the model's ability to retain and reuse intermediate results. Across language, vision, multimodal reasoning, and embodied control, we compare how models use these results to retrieve related facts, refine spatial predictions, and guide actions. The stability of a prediction can be a misleading stopping criterion because later decisions may depend on information acquired in subsequent passes. Drawing on published results, we assess the benefits of choosing a depth for each input under a fixed computational budget and examine when fewer passes translate into lower latency. For models that interact with their environment, an open question is how to weigh the benefit of refining a prediction against the cost of delaying an action.

---


> [!TIP]
> 当前位于：**351-400**（第 8/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
