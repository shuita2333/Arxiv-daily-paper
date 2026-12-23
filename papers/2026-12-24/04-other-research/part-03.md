# 📦 其他研究 | 2026年12月24日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

---

### 101. [REDDI: Exploring the Everyday Uses and Roles of a Conversational Agent in Residential Care](https://arxiv.org/abs/2612.36299)

**<font color=#1a73e8>作者：</font>** Yuxuan Ma, Qianyuan Zou, Zezheng Guan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Conversational agents offer opportunities for companionship in residential care, yet how residents incorporate them into daily life and negotiate their roles remains underexplored. We present REDDI, a conversational AI speaker adapted through workshops with nine professional caregivers and deployed with 27 residents for two weeks. Drawing on 683 interaction sessions totaling 7,524.4 minutes, field observations, and 54 interviews, we examined everyday use and residents' interpretations of the agent. Music and casual conversation predominated, with engagement shaped by care routines, personal interests, and the availability of human interaction. Residents understood REDDI through overlapping roles, including a media device, helper, ambient presence, and companion. Familiarity developed through recurring activities, while conversational responsiveness and breakdowns shaped relational interpretations. Residents also adapted their speech and actively interrupted or redirected interactions. These findings inform the design of conversational agents that support flexible roles, accessible interaction, resident control, and clear capability boundaries within existing social relationships.

---


### 102. [Graph Neural Networks for Capturing System Structure in Surrogate Simulation Models](https://arxiv.org/abs/2612.36302)

**<font color=#1a73e8>作者：</font>** Wang Cen, Peter J. Haas  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> For large, complex simulation models, metamodeling enables rapid operational prediction and simulation-based optimization over many alternative designs. Existing metamodeling methods, including stochastic kriging and standard neural networks, are limited to fixed-length numerical input vectors and scalar outputs, and cannot handle settings where a simulation model's structure (e.g., a queueing network topology or stochastic activity network layout) varies across designs. We introduce a new simulation metamodeling framework that addresses this gap in two complementary ways. First, we employ graph neural networks (GrNNs) to encode variable graph structure alongside real-valued and integer-ordered parameters, yielding "graph metamodels" (GMMs). Second, we combine GrNNs with generative neural networks (conditional variational autoencoders and LSTMs) so a single fitted metamodel can produce summary statistics like E[Y], i.i.d. samples from the output distribution, or stochastic process trajectories mimicking simulation dynamics, enabling estimation of arbitrary output statistics. Our metamodels can serve as surrogates in operational or large-scale system-design settings. Furthermore, we introduce HiLo, a novel metamodel-training method leveraging common random numbers and difference learning to substantially reduce simulation expenditure without sacrificing accuracy. An infinite-width neural network analysis of HiLo provides, to our knowledge, the first formal link between neural-network and classical Gaussian-process (stochastic kriging) metamodels, yielding closed-form asymptotic expressions that illuminate when and why HiLo outperforms direct training. Empirically, GMMs accurately model diverse simulation models, and HiLo outperforms generic active-learning methods, reducing required training simulation replications by up to approximately 80%.

---


### 103. [Where Precision Matters: Selection-Regret Learning for Quantized SAM 2](https://arxiv.org/abs/2612.36310)

**<font color=#1a73e8>作者：</font>** Jaein Lee, YoungJoon Yoo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Segment Anything Model 2 (SAM 2) generates multiple mask candidates for each prompt and selects one using its predicted-IoU head, but existing quantization objectives evaluate candidates independently and do not protect this selection process. We propose a mixed-precision quantization method that jointly learns the weights and a bit width for every layer, together with a teacher-relative selection-regret objective that penalizes only the additional mask quality forfeited by the quantized selector beyond its full-precision teacher. A controlled precision sweep over video propagation units shows that hard selection accuracy degrades significantly already at eight bits, even when candidate quality remains within half a percent of full precision, and that the damage increases with propagation depth. Precision learned using only the segmentation loss concentrates around the same predicted-IoU interface, which two independent routes single out. At an average precision of 4.79 bits, our method achieves 71.1 SA-V J&F and 0.743 COCO mIoU on SAM 2.1 Base+, whereas two mixed-precision baselines at the same budget preserve COCO accuracy but fall below 2.4 on video. At a matched budget, the regret objective raises candidate-set and selected-mask quality, each with a paired interval excluding zero.

---


### 104. [Auditable Metric-Blind 3D Program Repair: Evaluator Leakage and Abstention Fragility under Group-Relative RL](https://arxiv.org/abs/2612.36324)

**<font color=#1a73e8>作者：</font>** Zezheng Qin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In an archived oracle harness, all 254 supervised and reinforcement-learning artifacts exposed reference metric fields in tool observations. An Auditable Metric-Blind protocol limits a 4.5B vision-language policy to target/candidate renders, GeoFunc code, and self-contained diagnostics; hidden geometry and reference metrics remain offline. A counterfactual metric-swap contract test replays a fixed four-action trace on one synthetic task under two hidden-audit fixtures. It verifies byte-identical model-visible tool histories and matching environment-status records, while confirming that post-termination reference audits differ as intended. Tool-use supervised fine-tuning repairs 89/100 held-out defects and leaves 20/20 clean inputs unchanged. In one clean-last zero-KL run, defect repair reaches 90/100, yet explicit no-change exhibits Early Negative-Advantage Update (three defect-task occurrences at step 1 receive negative advantages), Action Sampling Disappearance (absent in steps 2-80 and all 80 clean-phase rollouts), and Zero-Advantage Recovery Lockout (18/20 clean steps yield zero advantage and no update). Joint 4:1 interleaving with dual-adapter KL is associated with 20/20 held-out and 29/30 external clean no-change at 85/100 defect repair. All fine-tuned policies repair 0/62 external Natural-Fail; clean retention alone hides unnecessary edit attempts; the clean-last policy selects edit actions on all 20 held-out clean tasks, records zero accepted no-change, and still passes 20/20, with only four patches actually changing code and all four worsening Chamfer; this establishes evaluator isolation and action-level abstention as distinct audit targets.

---


### 105. [hierPSI: Privacy-Preserving Threat Intelligence Sharing via Hierarchical Private Set Intersection](https://arxiv.org/abs/2612.36328)

**<font color=#1a73e8>作者：</font>** Muhamad Felemban  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Coordinated cyber-attack campaigns routinely reuse network infrastructure across victims in multiple sectors, making the cross-organizational comparison of IP blacklists a powerful mechanism for collective defense. However, direct disclosure of blacklists is inhibited by privacy, competitive, and regulatory constraints, as each list encodes sensitive information about an organization's monitoring topology and incident history. We formalize the \emph{collaborative detection problem} as a multi-party intersection over private blacklists $\mathcal{I} = \bigcap_{i=1}^{m} \mathcal{B}_i$ and introduce \hierPSI{}, a hierarchical Private Set Intersection (PSI) framework that exploits the two-level structure of IPv4 addresses under CIDR. \hierPSI{} operates in two phases: a subnet-level PSI over /24 network prefixes identifies the set $S^{*}$ of commonly observed subnets, followed by a host-level PSI executed only within each $s^{*}\!\in S^{*}$ to recover exact intersecting addresses. The resulting communication complexity is $O\!\bigl(\frac{n}{\rho}\cdot\kappa + |S^{*}|\cdot\rho\cdot\kappa\bigr)$, where $\rho$ is the average hosts-per-subnet ratio, and $\kappa$ the cryptographic element size, yielding reductions of up to $97\%$ relative to flat PSI when malicious activity is concentrated in a small fraction of the address space. We prove simulation-based security against semi-honest adversaries in the $\PSI$-hybrid model, characterize the leakage profile of the hierarchical decomposition, and present a detailed worked example involving three cooperating Security Operations Centers.

---


### 106. [Programmable quantum alternating minimization circuits for multiple learning objectives](https://arxiv.org/abs/2612.36330)

**<font color=#1a73e8>作者：</font>** Jiaye Li, Hang Xu, Jinjing Shi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Optimization algorithms underpin the efficiency and scalability of machine learning by translating learning objectives into parameter updates. However, quantum optimization across objectives requires programmable selection, reusable updates and coherent training. Here we introduce programmable dual-block quantum alternating minimization, using an objective register to select losses and regularizers and numerical descriptors to drive shared conditional updates across compatible objectives. Reversible finite-precision updates and uncomputation enable coherent prediction without intermediate measurements or classical feedback. Circuit simulations show that adding a ninth rating loss within fixed descriptor slots requires 36 additional native logical gates for both one and four update rounds. For eight losses and four rounds on an $8 \times 8$ matrix, circuit sharing reduces gate counts by 83.7% relative to independent objective branches. Simulated interference confirms correct phase marking and workspace cleanup. For the considered rational penalty family, nine binary fractional bits suffice to preserve exact conditional updates, while circuit simulations characterize resource requirements across numerical precisions and objective capacities.

---


### 107. [One Score for All: Robust OOD Detection across Pretrained Classifiers](https://arxiv.org/abs/2612.36340)

**<font color=#1a73e8>作者：</font>** Jin Mo Yang, Wooseok Lee, Hyung-Sin Kim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Post-hoc out-of-distribution (OOD) detection should remain useful across pretrained classifiers and calibration budgets. In practice, however, changes in the pretrained model can reverse the in-distribution (ID)/OOD ordering of feature statistics, while class-relative references can become unreliable when estimated from few samples. We propose ONE, a common scoring and fitting procedure that uses pretrained class information both to combine detection evidence and to estimate its reference. Raw logits and Gaussian-form fit in normalized feature space are combined within corresponding classes before pooling. The resulting score retains each branch's overall evidence together with their soft class overlap, rather than discarding class correspondence through scalar fusion. We estimate the feature reference by shrinking empirical class centers toward classifier-derived priors according to sample counts and estimated mismatch, while regularizing covariance according to sample availability. The reference and separate evidence scales are fitted using labeled ID data, with the network frozen. We evaluate each score by its regret, the AUROC gap to the best of the 25 evaluated scores on each setting or checkpoint. On nine benchmark settings and 30 public ImageNet checkpoints, ONE has the smallest maximum regret (4.4 and 6.7 points) and the smallest mean regret, and its mean AUROC is also the highest (86.9 and 85.6). Its mean regret is the smallest at every balanced calibration budget, from one labeled ID sample per class to full calibration. Code is available at this https URL.

---


### 108. [How Much of Agent-Benchmark Progress Is Certifiable?](https://arxiv.org/abs/2612.36344)

**<font color=#1a73e8>作者：</font>** Ayan Chatterjee  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent benchmarks are used both to build systems and to report them, so a reported gain is a gain after selection. We charge selection in bits and ask which claims survive. A benchmark score can support two claims: that a system does better on new tasks from the benchmark's own environments, and that it does better in new environments. For the second claim, selection costs far more. With $n$ environments and $b$ bits of selection, the smallest gain that can be certified when every environment shows it is exactly $c(2^{(b+\log_2(1/\delta))/n}-1)$, where $c$ is the largest loss an environment may suffer. A product e-value attains this limit, and every valid certifier pays the same $b/n$ term on some instance. On SWE-bench Verified the best score rose by 74.8 points. For new tasks the rise is certified: its sign survives 369 bits of selection with no assumption on task difficulty, 61.9 points survive the 15.0 bits that pay for any comparison among the public submissions, and 35.3 survive 100 bits. Adjacent records are not separated at 15.0 bits. For new repositories, Verified's 12 repositories pay for at most 7.7 bits of selection unless one bounds how much a repository can lose. More environments remove the obstacle. On SWE-bench Multilingual (41 repositories) every model gain of 25 points or more is certified for new repositories (11 of 91 pairs, all against the weakest model). In a pre-registered study on 72 ALFWorld scenes, configurations that gained 22 to 32 points were certified in all six runs and held on sealed scenes. Gains near 10 points were not certified, so the registered target of 7 of 9 runs was missed. In an exploratory analysis, spreading the same 72 tasks over more scenes raises the certified fraction from 0 to about 70%. We release the accounting tool, code and data at this https URL.

---


### 109. [Sound Follows Contact: Streaming Audio-Visual Generation with Contact-Aware State Grounding](https://arxiv.org/abs/2612.36346)

**<font color=#1a73e8>作者：</font>** Zhenghao Zhang, Litao Li, Tianyi Zeng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Streaming audio-visual generation requires sound events to align with their corresponding visual causes. In rigid-body scenes, sound timing is strictly governed by physical contact, making it highly sensitive to subtle motion errors. Under autoregressive chunk-wise rollout, these errors accumulate across transitions and manifest as delayed, missing, or spurious audio events. We formalize this failure mode as contact-phase drift, which compounds over long horizons where contact timing degrades substantially faster than perceptual quality. To address this challenge, we present Tora-live, a state-grounded framework for streaming audio-visual generation in contact-dominated rigid-body scenes. Tora-live augments a few-step chunk-causal generator with a compact contact-aware hybrid state that combines dominant-object kinematics with explicit contact-phase variables. This state is maintained online through lightweight state propagation, contact-phase construction, and closed-loop correction from generated video, conditioning both modalities simultaneously through current-state modulation and short-term state-history attention. We further introduce a contact-focused rollout optimization objective that encourages generated audio onsets to align with scheduled contacts while suppressing missed and spurious responses. To evaluate this setting, we build ContactBench, a benchmark for contact-dominated audio-visual generation with contact-centric alignment metrics. Experiments show that Tora-live improves contact timing, audio-visual alignment, and long-horizon robustness over strong streaming baselines while maintaining competitive perceptual quality, with gains that increase consistently with rollout length.

---


### 110. [ThinkVoice-Santral: A Turkish Call Center ASR Evaluation Set](https://arxiv.org/abs/2612.36347)

**<font color=#1a73e8>作者：</font>** Bilal Emir Uçar, Mert Sefa Yavuz, Nur Hazal Çufalcı 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As voice agents and call center analytics become widespread, it is increasingly important to assess how automatic speech recognition (ASR) systems perform on customer calls. Widely used benchmarks are of limited value for this purpose: a system that achieves a low error rate on clean recordings may perform considerably worse on telephone calls, which are noisy and spontaneous. For Turkish, this gap is difficult to measure, as open conversational telephone data is scarce. We introduce \textbf{ThinkVoice-Santral}, an evaluation set for Turkish call center speech recognition. It comprises 2.45 hours of manually verified customer speech in 1,759 segments from 104 role-played calls to voice agents over a telephone line, made by 10 speakers and covering eight customer service scenarios in four domains. The calls were recorded under a standard and a challenging condition, the latter including colloquial speech, background noise, spelling and e-mail dictation, and each segment is tagged according to whether it contains a number, a spelled word or an e-mail address. An evaluation of seven commercial ASR systems and Whisper large-v3 shows that error rates are 2.7 to 4.6 times higher in the challenging condition and that the most accurate system differs between the two conditions. The dataset and the evaluation code are publicly available at this https URL.

---


### 111. [Elastic Rank Allocation for Fine-Grained Quality-Latency Control in Diffusion Transformers](https://arxiv.org/abs/2612.36351)

**<font color=#1a73e8>作者：</font>** Sihyeon Ha, Yo-Seb Jeon  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Advances in flow matching and distillation have enabled modern diffusion models to generate high-quality outputs with fewer sampling steps. With fewer steps, however, changing the step count by one alters a larger fraction of per-request computation, making step-count-based quality-latency control increasingly coarse. We propose ElasticRank, which enables fine-grained quality-latency control by adapting ranks across modules and sampling steps. ElasticRank employs activation-whitened singular value decomposition to construct nested low-rank approximations, allowing rank configurations to be switched across requests or within a sampling trajectory without additional factor transfers. Under a measured-latency budget, ElasticRank jointly allocates ranks across modules and sampling steps to minimize a proxy for trajectory error. We further establish a bound on the optimality gap of the resulting rank allocation with respect to this proxy. Experiments on FLUX.1-dev demonstrate that ElasticRank achieves a superior quality-latency trade-off compared with step-count-only control.

---


### 112. [KU-GAD: Rethinking Semi-Supervised Graph Anomaly Detection with Known-Unlabeled Discrimination](https://arxiv.org/abs/2612.36355)

**<font color=#1a73e8>作者：</font>** Ziyao Lin, Gaichao Li, Jinsong Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Semi-supervised graph anomaly detection (GAD) typically has access to only a small set of verified normal nodes, while anomaly labels remain unavailable. Existing methods infer anomaly information indirectly through normality modeling or surrogate signals, leaving unclear whether the observed unlabeled population can provide direct supervision for anomaly ranking. In this work, we revisit this setting from a population perspective and show that, under a fixed representation and representative normal sampling, the optimal known-unlabeled discrimination score preserves the anomaly-to-normal likelihood-ratio ordering. Based on this insight, we propose KU-GAD, a theory-guided framework for estimating anomaly ranking scores from multi-scale graph representations. Since anomalies may arise from different structural contexts, KU-GAD constructs normal-calibrated multi-hop graph responses to capture anomaly evidence across propagation scales. A hop-sequence Transformer is then employed to adaptively aggregate these responses and produce anomaly scores optimized by the known-unlabeled objective. Extensive experiments on seven graph anomaly detection benchmarks demonstrate the effectiveness of KU-GAD, with further analyses validating the importance of graph context, calibration, and normal-reference quality.

---


### 113. [How Cut Layers and Protocols Shape the Generalization of Split Learning](https://arxiv.org/abs/2612.36372)

**<font color=#1a73e8>作者：</font>** Yifei Liang, Yan Sun, Peng Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We express each layer's update in split learning as a function of the cut. With matched initialization, stepsizes and randomness, we prove that exact updates preserve every iterate across cuts in Sequential Split Learning and Split Federated Learning V1 (SFL-V1). SFL-V2 averages only client parameters, so trajectories can differ even with identical client data. Layer derivatives separate gradient energy from perturbation transfer. Our on-average $L_2$ stability analysis accounts for repeated sampling and gives convex and finite-horizon nonconvex generalization bounds without uniformly bounded gradients. In convex SFL-V2 with $M$ clients and weak feedback, client gradient energy carries weight $M^{-2}$ in the squared stability bound but $M^{-1}$ in the leading optimization residual. Server energy retains full weight. A Polyak-Lojasiewicz inequality in expectation at the randomized output yields a nonconvex excess-risk bound. For fixed-design quadratics with $N$ samples per client, the expected population risk difference between two SFL-V2 cuts is affine in $1/N$. In our example, the output rule determines when the risk ranking reverses, while the generalization gaps retain their ordering. At a fixed budget on AG News, a deeper cut lowers test perplexity with 4,096 records but raises it with 65,536. Validation loss captures this reversal, which training loss misses.

---


### 114. [TRACE: Adaptive Multi-Track Verification for Zero-Tuning Open-Vocabulary Remote Sensing Change Detection](https://arxiv.org/abs/2612.36376)

**<font color=#1a73e8>作者：</font>** Zongyu Yang, Haitao Li, Li Yan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote sensing change detection is essential for monitoring dynamic changes in the Earth's surface. Advances in vision foundation models have enabled training-free open-vocabulary change detection (OVCD) using bi-temporal imagery and text prompts. However, existing methods often require dataset-specific parameter adjustment and apply fixed verification strategies across heterogeneous scenes. Variations in viewing geometry, object density, and land-cover morphology challenge the reliability of instance representations and can introduce spatial discrepancies between semantic and visual evidence. To address these challenges, we propose TRACE (Tri-track Regime-Adaptive Cross-temporal Evidence), a zero-tuning OVCD framework built on a single frozen Segment Anything Model 3 (SAM 3) backbone. A vocabulary-free Automatic Prior Selector (APS) characterizes the visual and geometric properties of model responses from unlabeled image pairs to jointly select a confidence threshold and a verification track for each query. TRACE adaptively verifies changes over footprint residuals for isolated objects, object regions for crowded or oblique structures, and land-cover patches for continuous targets. The latter two tracks share a regional evidence fusion mechanism that separately aggregates semantic gain and visual divergence, allowing spatially displaced cues to support the same change. For joint queries, cross-category semantic transition coupling further links spatially coincident gains and losses without additional image encoding. TRACE achieves state-of-the-art results across all five benchmarks without dataset-specific tuning and records the lowest peak GPU memory usage among the methods profiled.

---


### 115. [A Geometric Theory of Class Subsetting in Neural Collapse with Applications to Machine Unlearning](https://arxiv.org/abs/2612.36393)

**<font color=#1a73e8>作者：</font>** Weidong Zheng, Fen Lian, Kongyang Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep neural networks exhibit neural collapse (NC) during the terminal phase of training, where last-layer features and classifiers converge to a highly symmetric simplex equiangular tight frame (simplex ETF). Existing NC theory primarily characterizes the geometry of the complete class set, leaving its evolution under class-set changes largely unexplored. This limitation is particularly relevant to class-level machine unlearning, where conventional metrics struggle to detect residual knowledge at the representation level. To address this gap, we introduce Class Center Feature Reversal (CCFR) as a diagnostic method and extend NC theory to varying class sets. First, we establish the subset closure property of simplex ETFs, proving that the recentered class means of any class subset form a simplex ETF. Consequently, the original and retrained models exhibit identical centered cosine similarities among retained classes under ideal NC conditions. Second, we characterize the geometric perturbations induced by global centering, deriving the zero-sum property, a closed-form ratio of pairwise inner products to products of norms, and associated distance relations. Third, we demonstrate that introducing unknown classes induces a structured perturbation, constraining the mean inner product between training-class and unknown-class means to a negative value determined by translation energy. Building on these theoretical results, we propose the retained-class equiangularity error to quantify deviations from the ideal retained-class geometry. This metric provides a representation-level criterion for assessing unlearning effectiveness beyond conventional output-level metrics and helps distinguish genuine knowledge deletion from superficial knowledge suppression.

---


### 116. [Firefly: Multiplier-Free Spiking State-Space Models for Bit-Exact Parallel On-Device Deployment](https://arxiv.org/abs/2612.36394)

**<font color=#1a73e8>作者：</font>** Si Yong Lee, Hawon Park, Ryangjin Lee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spiking neural networks promise multiplier-free inference, but in practice their recurrences and projections still perform real multiplies, and the claimed efficiency is simulated rather than measured on hardware. We present Firefly, a spike-driven state-space model that we deploy as a fully multiplier-free integer pipeline, bit-exact on a real neuromorphic system-on-chip (SoC). Every heavy weight layer consumes binary spikes and the inter-block residual is itself a spike stream, so the backbone is accumulate-only; two-term additive powers of two then remove the last scalar multiplies, leaving no multiplier anywhere in the spike core, without retraining and within +0.42/+0.13/-0.11 pp of multiply-using int8 accuracy. Two design choices make this deployment exact and parallel: a gated soft-reset core written as a fixed-point iterate, so the parallel scan used in training and the sequential sweep used at inference evaluate the same recurrence (zero label-level train-deploy gap, bit-exact in integer arithmetic); and an input-projected gate, decoupled from the recurrent state, whose integer logit reduces consistently across channel-partitioned cores. Across PTB, ADFTD, and PTB-XL, trained FP32 Firefly matches the strongest transformer baselines at 11-110x fewer parameters and 1-3 orders of magnitude lower estimated energy by op count (while outperforming a prior spike-based SSM by +6.8 pp on PTB), and we verify the hardware claims directly: the on-device integer firmware is bit-exact against the integer reference on every full test set (PTB, ADFTD, PTB-XL) and stays within 0.2-0.9 pp of FP32 accuracy on each (on PTB, 87.18% FP32; 86.99% multiply-using int8, 87.41% multiplier-free); the channel-parallel mapping that the input-projected gate makes possible runs at 0.44 s/sample, an 8.38x end-to-end speedup over the scalar layer-partitioned baseline (2.40-2.66x from parallel mapping alone).

---


### 117. [CR-PFN: In-Context Prediction of Cumulative Incidence under Competing Risks](https://arxiv.org/abs/2612.36398)

**<font color=#1a73e8>作者：</font>** Jiayi Cheng, Chenqian Le, Yunshu Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When a subject can fail from one of several mutually exclusive causes, the quantity of interest is the cumulative incidence function (CIF) of each cause, but current competing-risk models are fitted to every dataset separately and are unreliable on small cohorts. We present CR-PFN, a prior-data fitted network that is trained on synthetic tasks only, reads the censored training rows of a new dataset as context, and returns coherent CIFs of two to six causes in one forward pass. It combines a synthetic prior that draws all cause-specific hazards of a task from one formula with shared structure between causes, an output that places time and cause on one probability simplex, and exact closed-form training targets. On 12 held-out datasets, CR-PFN lowers the integrated Brier score of cause-specific Cox regression by 3.2\% (better on 10 of 12), and it is better than the single-event SurvivalPFN applied once per cause on all six metrics; the gain over Cox is concentrated on datasets with fewer than 1{,}600 training rows. On single-event survival, the task of SurvivalPFN and SurvPFN, CR-PFN has a lower integrated Brier score than these models on 39 and 38 of 44 datasets, and a 4.4M-parameter version, the size of SurvPFN, keeps this advantage.

---


### 118. [DualLog: Dual View Log Envelope Features for Multimodal EEG-EMG Classification](https://arxiv.org/abs/2612.36401)

**<font color=#1a73e8>作者：</font>** Jun-Young Kim, Ji-Hoon Heo, Byung-Kwan Ko  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Electroencephalogram (EEG) and electromyogram (EMG) recordings capture different aspects of motor activity during handwriting. Their combined use requires preprocessing that preserves informative patterns from both signals. In addition to spatial and spectral relationships, changes in activity strength over time may provide complementary information for character recognition. We therefore propose DualLog, which describes these changes in amplitude over time through two views based on elapsed time and activity progression. We collected synchronized EEG and EMG recordings from 21 participants performing self paced handwriting of 26 letters. We evaluated recognition using EEG alone and combined EEG-EMG inputs under a common participant specific classification protocol, comparing a pair envelope bank, adapted multivariate power frequency (MPF) features, DualLog, and MPF+DualLog. DualLog gives the highest mean accuracy using EEG alone, while its EEG-EMG performance is close to MPF. Combining MPF and DualLog features within each modality achieves the highest EEG-EMG mean accuracy of 69.93 %. These results support combining temporal, amplitude, spatial, and spectral information for multimodal handwriting recognition.

---


### 119. [Material-Informed Agentic Framework for Unified STEM Image Restoration](https://arxiv.org/abs/2612.36403)

**<font color=#1a73e8>作者：</font>** Haoming Tong, Jin Xie, Ronghua Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Atomic-resolution scanning transmission electron microscopy (STEM) images often suffer from coupled degradations, including electron counting fluctuations, detector anomalies, and scan distortions. STEM image restoration requires suppressing these degradations while preserving atomic-column positions and intensities. Although specialized restoration models can address different degradation types, their effects may overlap, and each restoration step changes the image state, making fixed tool execution sequences difficult to adapt to complex mixed-degradation conditions. To address this challenge, we propose STEM-AIR, an adaptive STEM image restoration framework that dynamically coordinates specialized tools through domain-specific degradation perception and execution feedback. Specifically, we construct a paired benchmark dataset covering seven degradation types and four practical mixed-degradation scenarios to train a library of scenario-specific restoration tools. We adapt a vision-language quality assessment model to assess restoration needs in STEM images through domain-specific instruction fine-tuning and incorporate no-reference metrics for complementary feedback. Guided by real-time observations and prior tool skills, STEM-AIR dynamically adjusts tool invocation sequences and termination decisions through rolling planning, candidate result selection, reflection, and rollback. Experiments show that STEM-AIR outperforms existing restoration methods on most evaluated metrics across four degradation scenarios and improves overall Top-1 accuracy in downstream crystal-structure template retrieval by 2.48\% compared with an existing STEM-to-structure pipeline.

---


### 120. [Swivel: Learning Rotation-Aware Video Motion Control from Real-World Videos](https://arxiv.org/abs/2612.36404)

**<font color=#1a73e8>作者：</font>** Ziyu Chen, Yuancheng Xu, Haoyue Xiao 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Motion control for video generation prescribes the translation and the rotation of the content of a clip. Training a model to follow an explicit rotation requires per-frame six-degree-of-freedom supervision that real footage does not provide. Prior work therefore relies on simulation or robotics data, but this introduces a domain shift for general motion editing. We present Swivel, a framework that learns 6-DoF video motion control from real-world video alone. It builds on an observation about 3D foundation models: from their outputs alone, the rigid parts of a clip can be proposed automatically and the 6-DoF motion of each part can be measured without any human marking, which turns ordinary footage into a large corpus of clips paired with 6-DoF trajectories. We then train a video diffusion model on this corpus for sparse but precise 6-DoF control, with rotating cubes in screen space as the condition signal, and the model supports both image-to-video generation and inpainting-based video editing. Results show that Swivel follows the 6-DoF motion signals more closely than prior motion controls and generates higher-quality videos at 720p than the baselines, and human evaluation shows a large preference for Swivel over the baselines. Code and video results are available on our project page: this https URL.

---


### 121. [Fuse-Assess-Refine: Recurrent Source-Referenced Self-Feedback for Infrared-Visible Image Fusion](https://arxiv.org/abs/2612.36409)

**<font color=#1a73e8>作者：</font>** Yuan Ruan, Yiming Sun, Jianyu Miao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Infrared and visible image fusion (IVIF) aims to combine visible appearance and structure with infrared thermal information. Existing methods generally prescribe fusion behavior through predefined objectives, task-specific supervision,or external conditions. However, they generally lack a feed back mechanism that jointly uses source-referenced pixel-and semantic-level supervision to assess and refine the evolving fusion result. To address this, we propose Fuse-Assess-Refine (FAR),a recurrent IVIF framework that implements such feedback through an assess-refine-reassess loop without requiring fused ground truth, task annotations, or external prompts. At each step, the Source-Referenced Pixel Assessor derives evidence and correction directions for visible structure, thermal saliency, and illumination by comparing the current result with reliable source responses. The Semantic Context Encoder learns annotation free semantic context through DINOv2 distillation weighted by cross-modal agreement, and the Evidence-Gated Feature Refiner integrates these signals into multiscale feature updates. The updated result is reassessed to generate guidance for subsequent refinement, forming a recurrent feedback loop. Extensive com parative, downstream, and ablation experiments demonstrate the fusion performance of FAR and validate its source-referenced pixel-and semantic-level self-supervised feedback and recurrent refinement.

---


### 122. [EvolveSPI: A Self-Recursive Multi-Agent Framework for Social Proactive Intelligence in Embodied Agents](https://arxiv.org/abs/2612.36417)

**<font color=#1a73e8>作者：</font>** Kuofei Fang, Xinyi Che, Zheng Lian  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Social Proactive Intelligence (SPI) is the capacity of embodied agents to transcend mere task completion, enabling them to perceive nuanced social contexts and act in accordance with social conventions. However, most existing embodied agents fall short of truly understanding or proactively applying the social norms demanded by SPI. Drawing on Social Learning Theory, which posits that humans refine social competence through repeated trial-and-error and cumulative feedback, this iterative, experience-driven refinement makes Recursive Self-Improvement (RSI) a natural paradigm for SPI. To this end, we propose EvolveSPI, the first multi-agent RSI framework for SPI. In this framework, a cohort of agents incrementally accumulates social experience over successive rounds, revisiting prior decisions to refine their judgments. A dedicated RSI harness modulates how social norms are formulated and retrieved, steering agents away from recurring errors. We evaluate EvolveSPI on standard SPI benchmarks. Experimental results demonstrate consistent performance gains across diverse backbones. These results confirm that EvolveSPI enables agents to progressively acquire a human-like sense of social tact through iterative calibration, shifting from mere task execution to social responses. Our code is included in the supplementary material and will be publicly released.

---


### 123. [Foveal Re-Encoding for Frozen Backbones](https://arxiv.org/abs/2612.36428)

**<font color=#1a73e8>作者：</font>** Junghwan Park  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human vision is foveated, resolving detail only around the point of gaze and moving it wherever the task needs acuity, whereas a vision foundation model encodes one global view into a low-resolution grid and can look closer only by pushing a crop through the backbone again. Feature upsamplers do not change this, since they are trained to reproduce the backbone's encoding of the same field of view sampled more finely, which leaves the scale of analysis where the single global pass put it. We give a frozen DINOv3 a fovea. Conditioned on a point query, foveal re-encoding (FoRE) runs a lightweight modulator on the coarse map and the queried box of that same global view, predicting the features the backbone would produce by re-encoding the box at native resolution, in 2.8 milliseconds per query and almost six times more cheaply. It reads no pixel outside the view an image-guided upsampler receives, and what it learns is a remapping of that view's encoding rather than a reconstruction from pixels, so it differs from an upsampler in what it predicts rather than in what it reads. Distillation against the backbone's own re-encodings needs no labels or backbone updates. Across 25 datasets, more than fifteen readouts, and three domains, the predicted features are the strongest source apart from the teacher almost everywhere and lead every upsampling baseline by wide margins under in-context matching, with the largest gains where one wide-field encoding collapses most structure. On per-patch readouts they surpass even the re-encoding they were distilled from, an effect we trace to variance reduction and summarize in an averaging law for when it appears and reverses.

---


### 124. [Make Room for the Text: Self-Evolving Agentic Text-Scene Co-Design for Informative Video Generation](https://arxiv.org/abs/2612.36434)

**<font color=#1a73e8>作者：</font>** Zhenbang Du, Yang Jiao, Manan Biyani 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Informative videos, such as tutorials, advertisements, and public-service videos, combine visual content and on-screen text to deliver specific messages. Generating such videos requires exact text to appear at the requested times and locations without obscuring the main subject. However, current methods often produce incorrect or poorly placed text and fail to coordinate it with the generated scene. To systematically study this problem, we introduce IVBench, a benchmark across five domains that jointly evaluates on-screen text, scene content and layout, and text-scene coordination. To improve text-scene coordination, we propose ACT, an agentic framework for text-scene co-design that plans text and scene together but renders them separately. ACT uses a shared layout contract to reserve space for text and guide subject placement before scene generation. It then adapts text placement to the generated scene, renders the required strings, and uses verification feedback for targeted repair. To reduce recurring errors and enable persistent system improvement, we further make ACT self-evolving through verifier-guided dual evolution, which uses shared execution feedback to update both the harness and the video generator. Experiments on IVBench show that ACT consistently improves text control and text-scene coordination over strong commercial and open-weight baselines, with further gains from dual evolution. Compared with the best competing methods, ACT raises timing from 0.831 to 0.933 and text-subject separation from 0.805 to 0.918. Our project page is at this https URL.

---


### 125. [State-Readout Decoupling for Latent World Models](https://arxiv.org/abs/2612.36436)

**<font color=#1a73e8>作者：</font>** Xianxin Lai, Ziyi Ding, Weiyu Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reconstruction-free latent world models commonly construct multi-step trajectories by recursively feeding each predicted latent into a one-step transition model. Because the same latent serves as both a predictor readout and the input to the next transition, prediction errors are directly returned to later dynamics. We propose State-Readout Decoupling (SRD), which reformulates rollout around a planning-horizon sequence of recurrent hidden states and reads out future latents from this sequence without reusing them as inputs to subsequent transitions. SRD therefore changes the native prediction object from a recursively constructed chain of latent predictions to a horizon-level hidden state trajectory. We realize this formulation with a matched hidden state rollout predictor: a GRU advances the hidden state sequence over the full action horizon, while a shared readout maps every hidden state to a planner-facing latent prediction under horizon-aligned supervision. Across LeWM and PLDM on four visual goal-reaching tasks, SRD achieves higher mean success in seven of eight backbone-task settings while using 53-58% fewer predictor parameters and 44% less evaluation time on average. In the long-horizon stress test, SRD's success advantage over autoregressive rollout widens from 8 to 32 percentage points; at the longest horizon, it reduces open-loop error by 17.2% and evaluation time by 86.8%.

---


### 126. [UAMCoord: Spatiotemporal Reinforcement Learning for On-Demand Network-Level eVTOL Service Scheduling](https://arxiv.org/abs/2612.36439)

**<font color=#1a73e8>作者：</font>** Aoyu Pang, Maonan Wang, Chung Shue Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> On-demand urban air mobility requires the coordination of a limited fleet of electric vertical takeoff and landing (eVTOL) aircraft across competing origin-destination (OD) services under stochastic demand. Each dispatch serves current passengers while determining when and where the aircraft becomes available after route-dependent flight, turnaround, and charging operations, thus coupling immediate service with future network capacity. We formulate network-level eVTOL dispatching as a constrained intertemporal service-scheduling problem and propose UAMCoord, a structure-aware spatiotemporal reinforcement learning framework. UAMCoord constructs OD-aligned representations of heterogeneous demand, vertiport, and fleet states, uses selective state-space modeling to capture demand dynamics and delayed aircraft recovery, and converts learned service priorities into feasible dispatch decisions through action masking. Experiments on three- and five-vertiport networks under diverse spatiotemporal demand patterns show that UAMCoord achieves full service coverage and consistently reduces passenger delays compared with representative rule-based and learning-based methods. The results demonstrate that explicitly modeling the spatiotemporal effects of service activation enables effective network-level eVTOL coordination. The source code is available at this https URL

---


### 127. [Anticipating When and Where Gaze Will Shift](https://arxiv.org/abs/2612.36444)

**<font color=#1a73e8>作者：</font>** Dinithi Dissanayake, Jaliya Kodithuwakku, Chitralekha Gupta 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Anticipating when and where a user's attention will shift can help wearable systems provide proactive assistance, infer user intent, and allocate sensing resources efficiently. Gaze is a rich behavioral signal for understanding visual attention. However, existing egocentric gaze forecasters tend to predict locations near the current fixation, often missing substantial shifts in attention. To address this, we establish a benchmark across three egocentric datasets. We define attention shifts using world-referenced gaze, validate them against human annotations, and evaluate forecasting on held-out sessions. We introduce LookAhead, a modular model inspired by mechanisms of human attention. It uses eye-head dynamics and spatial attention competition to predict when gaze will shift. To predict where it will land, LookAhead combines motion, a world-anchored memory of past fixations, and visual context using a gaze-centred spherical representation. LookAhead predicts shift onset with 0.70-0.80 AUROC and reduces landing error by 7.4-8.0 degrees over the strongest gaze forecasters retrained on the task. End to end, it anticipates 24-30% of shifts 0.3-0.8s ahead at five false alarms per minute, 1.8-2.5 times the rate of random alarms. We release shift annotations and code to establish a foundation for attention-shift forecasting.

---


### 128. [FreeDIA: Search-Free Pretraining for DIA De Novo Peptide Sequencing](https://arxiv.org/abs/2612.36468)

**<font color=#1a73e8>作者：</font>** Seungheun Baek, Eunha Lee, Yan Ting Chok 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> De novo peptide sequencing reconstructs peptide sequences directly from tandem mass spectra without relying on a reference database search. However, sequencing from data-independent acquisition (DIA) spectra is challenging because peaks from multiple co-isolated precursors and background signals are mixed within the same spectrum. Existing DIA de novo methods often use search-dependent supervision based on database-identified peptides, limiting the use of unidentified DIA data for representation learning. We introduce FreeDIA, a search-free pretraining framework that learns precursor-fragment attribution from sequence-independent chromatographic supervision. Instead of using rule-based assignments as hard filters, FreeDIA uses them as supervision while retaining the complete observed spectrum, jointly learning denoising and deconvolution and transferring precursor-specific fragment evidence to peptide decoding. Across two datasets, FreeDIA achieves strong performance under both unseen-peptide and sample-holdout evaluations, with state-of-the-art generalization to unseen peptide sequences. Further analyses show that the learned attribution captures precursor-specific and graded spectral evidence beyond binary assignments, while ablation studies confirm the complementary roles of pretraining and reranking. These results highlight search-free spectral pretraining as an effective way to exploit DIA data without requiring peptide identifications during pretraining. Our code is available at this https URL .

---


### 129. [VoxelMem: video generation with 4D voxel control and memory](https://arxiv.org/abs/2612.36479)

**<font color=#1a73e8>作者：</font>** Zhiyuan Zhang, Jingbo Zhang, Zhitong Huang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long video generation remains limited by weak controllability, spatial drift, and memory loss when objects leave and re-enter the view. We propose \emph{VoxelMem}, a framework that uses 4D voxels as both controllable primitives and memory carriers. Each voxel stores time-dependent geometry, visibility, segmentation identity, and local appearance, enabling multi-granularity control from object-level layout to part-level motion. To maintain long-term consistency, VoxelMem combines local appearance propagated with voxel motion and global history frames retrieved by future voxel coverage, providing both fine-grained spatial correspondence and holistic scene references. We further extend VoxelMem to streaming generation by distilling the bidirectional model into a causal generator. Finally, we construct 4D video--voxel training data from synthetic rendered scenes and real-world videos to support multi-granularity control and memory learning.

---


### 130. [Counterfactual Sparse Matching for Shift-Robust Retrieval in Camera Networks](https://arxiv.org/abs/2612.36485)

**<font color=#1a73e8>作者：</font>** Guangyuan Dong, Jiaxin Zhang, Zihao Li 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual sensing in the Internet of Things runs through retrieval: a frozen vision-language embedding recalls candidate camera frames for a text query or an automatic alert, and a reranker orders them. The reranker confuses images that share a scene and differ in one relation, and mistakes a change of illumination, camera, or sensor for a change of event, because a dense similarity sums evidence over every embedding coordinate and the environment occupies more of them than the event. We propose CoMPASS, a reranker trained with paired interventions: environment twins, from synchronized cameras and validated image edits, hold the event fixed and change the environment; event twins do the reverse. Two twin objectives supply the robustness to environment shift, prototype-routed sparse supports make the scorer cacheable and enlarge that robustness, and an interventional margin with deferral turns the score into an alert decision solved as a constrained programme. Across traffic and multiview camera networks with held-out colour and thermal cameras, other sites, real adverse weather, and million-frame galleries, CoMPASS gains most where the environment shifts: at thresholds fixed on validation it lowers the false-alert rate on shifted cameras from 22.3% to 13.5%, at 46 ms per query from an 8 KB cache on a Jetson Orin NX. Applied unchanged to cervical cytology, where stain and optics stand in for weather and sensor, the recipe transfers across datasets.

---


### 131. [Does Everyone Smile the Same? Measuring Speaker-Emotion Interactions in Talking Face Generation](https://arxiv.org/abs/2612.36501)

**<font color=#1a73e8>作者：</font>** Hao Yang, Wei Zheng, Kailei Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A talking face generator can reproduce the distribution of smiles while assigning the broadest smiles to the wrong people. We introduce Speaker-Emotion Profile Alignment (SEPA), a slope measuring how strongly a speaker's characteristic deviations in facial movement across emotions recur in new utterances. We decompose the slope into relative magnitude and directional correspondence. Across seven model families and 4,416 benchmark videos, all six configurations tested on both MEAD and CREMA-D fall below held-out recordings on both datasets. In a controlled comparison with 40 CREMA-D speakers, assigning PC-Talk expression strengths to their intended speakers improves SEPA by 0.028 over permuting the same strengths (95% paired interval 0.004-0.058). Raising strength uniformly also improves SEPA over the default. The two interventions yield similar directional estimates despite different amounts of repeatable variation. Distinguishing these effects requires controlling who receives each command.

---


### 132. [FlowMoG: Fine-Scale Likelihood Calibration of Normalizing Flows for Unified Industrial Anomaly Detection](https://arxiv.org/abs/2612.36502)

**<font color=#1a73e8>作者：</font>** Morteza Mahvelatishamsabadi, Alireza Mahvelati Shamsabadi, Sudong Lee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Unified industrial anomaly detection requires one model to distinguish defects from normal variation across multiple product categories. Small defects are particularly challenging because they may occupy only a few feature-map locations. We introduce FlowMoG, a normalizing-flow detector that combines hierarchical mixture-of-Gaussians modeling with fine-scale calibration of likelihood-derived anomaly scores. Building on HGAD, FlowMoG uses a compact residual coupling network, an image-reduced likelihood penalty, and product-conditioned rank calibration of local negative log-likelihoods. At inference, the model estimates the product identity and integrates calibrated evidence across feature resolutions. On BTAD, FlowMoG achieves 96.73 +/- 0.21% image AUROC, 97.73 +/- 0.06% pixel AUROC, and 88.45 +/- 0.14% area under the per-region overlap curve (AUPRO) over five seeds, with 65% fewer trainable flow and prior parameters than HGAD. Relative to HGAD selected using synthetic defects on validation images (HGAD-Syn), macro image AUROC increases by 2.10 percentage points (paired 95% confidence interval: 1.14-3.06). The largest gain occurs on product 02, where image AUROC increases from 85.31% to 91.94% and AUPRO from 65.20% to 77.69%. Exchanging scoring rules without retraining reverses the relative performance of the two models: FlowMoG leads HGAD-Syn by 3.62 percentage points under calibrated scoring but trails it by 2.81 points under likelihood-entropy scoring, a 6.43-point interaction contrast. Reducing input resolution from 1024 to 256 pixels lowers AUPRO by 19.78 points, whereas the tested changes in coupling capacity have comparatively small effects on image AUROC. A modified FlowMoG configuration on VisA does not improve on HGAD-Syn. These results identify scoring-rule choice and spatial sampling as consequential factors in the evaluated BTAD setting.

---


### 133. [Behavior-Aligned Causal Transformer for Real-Time Neural Population Decoding](https://arxiv.org/abs/2612.36515)

**<font color=#1a73e8>作者：</font>** Xianheng Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Behavior-aligned latent dynamical models have demonstrated promising performance and interpretability in neural population decoding. However, their commonly used recurrent architectures may limit the modeling of long-range temporal dependencies. Although recent Transformer-based models facilitate temporal modeling through self-attention, they generally lack explicit preparatory initial-state encoding. In this paper, we introduce the Behavior-Aligned Causal Transformer (BACT), which integrates a causal Transformer with explicit preparatory initial-state encoding. This design facilitates long-range temporal modeling while retaining the benefits of preparatory modeling. To improve hand velocity decoding, we further incorporate a causal first-order velocity difference penalty into the joint training objective to align predicted and ground-truth velocity changes. Experimental results demonstrate that BACT outperforms representative neural population decoding models in most settings across three Neural Latents Benchmark datasets (i.e., MC_Maze, MC_RTT, and Area2_Bump). Notably, on MC_Maze, which includes an explicit preparatory phase, BACT achieves the best decoding performance, with velocity $R^2$ values of 91.06% and 92.11% and root mean square errors (RMSEs) of 101.95 and 94.70 at 5-ms and 20-ms temporal resolutions, respectively. Beyond decoding performance, causal attention, preparation-only decoding, and latent manifold analyses provide insights into the temporal modeling mechanisms and learned representations of BACT. Complementary ablation studies demonstrate the effectiveness of its key components. Finally, inference latency measurements support the computational feasibility of BACT for real-time brain-computer interface applications.

---


### 134. [When Cognitive Behavioural Therapy Becomes Interaction: A Scoping Review of CBT-based interactive systems](https://arxiv.org/abs/2612.36533)

**<font color=#1a73e8>作者：</font>** Dongyijie Primo Pan, Mandi Yang, Rui Yu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Cognitive behavioural therapy (CBT) helps patients adjust potentially distorted thinking and learn coping skills to reduce symptoms and support physical and mental recovery. We conducted a scoping review of 234 reports across human-computer interaction, psychology, and clinical research, identified through six databases searched in July 2026. We identified most commonly used CBT practices and contribute five interaction configurations to describe how systems support CBT practices through: guided progression, dialogic reflection, embodied rehearsal, human-mediated bridges, and situated practice. We translate CBT practices into a language of user actions, system responses, and human responsibilities and provide examples to show how evaluations of a whole programme can leave the contribution of individual interactions unresolved. Finally we provide discussion to guide HCI researchers in future design and evaluation of CBT interactive systems.

---


### 135. [Ambiguity Is Not Difficulty: Benchmarking Ambiguous Natural-Language-to-LTL Translation](https://arxiv.org/abs/2612.36541)

**<font color=#1a73e8>作者：</font>** Lawrence Liu, Zhiyu Ni  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A verifier can check a system against a formal specification, but it cannot check that the specification says what its author meant. We study this gap in natural-language-to-LTL translation, where one English requirement often admits several valid formulas and a model silently picks one. The usual remedy, sampling several translations and flagging disagreement, does not work, because outputs also disagree when a requirement is clear but hard to translate. In 9,150 sampled translations from five models, self-consistency flags 42.9% of difficult clear requirements, nearly as many as difficult ambiguous ones (48.1%), and misses 74.7% of easy ambiguous ones. We introduce a benchmark of 97 ambiguous requirements with 294 judge-voted readings, each paired with a Spot-verified unambiguous rewrite, so that recognizing ambiguity is scored separately from translating. Six models translate the clear rewrites well (85.8%-98.6%), yet none lists every reading of an ambiguous requirement more than 30.3% of the time, and four of them recognize a run on which the readings disagree less than 35% of the time. Fine-tuning three open model families on domain-disjoint data raises this recognition rate from under 3% to 88.3%-89.3%. We also describe a clarification loop that settles the intended reading by asking the user about concrete runs instead of formulas. The dataset is available at this https URL and the code at this https URL

---


### 136. [Overview of the FinReason Cup 2026 Task 1: Verifiable Financial Chain Reasoning](https://arxiv.org/abs/2612.36543)

**<font color=#1a73e8>作者：</font>** Zhuohan Xie, Yan Wang, Yuechen Jiang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> FinReason Cup 2026 Task 1 evaluates whether systems can answer financial questions and compute the intermediate quantities needed for their answers. Each question supplies the financial facts and specifies the results to submit. We use FinChain problems covering 58 topics in 12 domains and compute the expected results with their template programs. We release 2,900 training questions and 290 development questions with answers and use another 580 for the development leaderboard. Of the 928 test questions, the public group contains 580 with new inputs for templates covered in public labeled training. The hidden group contains 348 from template families absent from that training. Across 27 participant entries, the median combined scores are 99.23% for final answers and 98.87% for reasoning steps, with 24 entries scoring at least 95% on both. Scoring each step separately reveals errors even when the final answer is correct. The Standard baseline, for example, answers 347 of the 348 hidden questions correctly and misses at least one intermediate result on 12 of those questions. For the hidden group, 15 entries score lower on final answers and 12 score higher than they do for the public group. In 22 working notes, the participating teams describe testing formulas against financial rules, comparing independent implementations, and varying inputs to see where formulas that agree on labeled examples give different results.

---


### 137. [Unifying Latent Denoiser with Decoder Makes Robust Image Generation](https://arxiv.org/abs/2612.36551)

**<font color=#1a73e8>作者：</font>** Lu Wang, Tianren Ma, Mu Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite the substantial progress of latent diffusion models, the gap between generated latents and those encoded from real data remains, posing a fundamental tension between reconstruction fidelity and generative modeling. In this study, we explore a simple-yet-effective approach that jointly learns denoising and image reconstruction from encoded image latents, termed the Denoise-decode Joint Transformer (DJT). During training, the denoising and reconstruction objectives shape the shared backbone together, while each task-specific head specializes in its corresponding task. At inference time, the model acts like a recursive transformer: it first operates as a denoiser to iteratively produce a final latent sample and then as a decoder to map the latent into an image. Experiments on ImageNet show that DJT-XL achieves gFID=0.97, with 30% less parameters than the counterpart pipeline. Representation analysis further shows that the joint training strategy strengthens the alignment between denoising and decoding representations and improves their functional compatibility. The code and models are publicly available at this https URL.

---


### 138. [Not All Rollouts Teach: Contrast and Consensus in Online RL for Video World Models](https://arxiv.org/abs/2612.36557)

**<font color=#1a73e8>作者：</font>** Ziyi Zhou, Jiayi Wu, Zilei Yang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models should predict how a scene evolves in response to a specified physical event, yet online post-training using self-generated rollouts often yields limited gains. We identify two missing ingredients: rollouts must provide informative alternatives for comparison, and the learning objectives must agree on the resulting update. We call these requirements contrast and consensus. We introduce COSMIC (COntrastive Sampling and Multi-objectIve Consensus), an online reinforcement learning framework that operationalizes both principles. We first construct PhysRL, a dataset comprising 1,371 target-free image-instruction conditions that pair a visible initial state with a specified physical event. For each condition, COSMIC generates structured alternative futures using antithetic initial-noise pairs, evaluates transition correctness and visual fidelity separately, and applies Sign Conflict-Aware NFT Optimization (SCAN) to suppress samples with conflicting reward-specific advantages. At the behavior-policy anchor, we show that each retained SCAN contribution is locally compatible with both reward objectives, whereas a sign-conflicting sample admits no nonzero compatible update along its NFT direction. With only 1.35K training conditions, COSMIC raises Cosmos-Predict2.5-2B from 81.0 to 82.0 in Overall Score and from 83.9 to 86.0 in Domain Score on PAI-Bench-G. It improves performance across all six domains while maintaining comparable visual quality, and outperforms the official 14B post-trained model by 1.0 Domain points. Our results show that self-generated futures provide effective supervision when they are organized to provide both contrast among rollouts and consensus among objectives.

---


### 139. [End-to-End Polynomial-Time Deep Neural Network Construction via Cascaded Layer-Wise Extremum Alignment](https://arxiv.org/abs/2612.36560)

**<font color=#1a73e8>作者：</font>** Shengjian Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Constructing deep neural networks without gradient-based iterative backpropagation remains a foundational challenge in machine learning. While the Homogeneous Extremum Solver (HES) achieves deterministic polynomial-time weight construction at the output stage by aligning first-order spatial gradients ($\nabla_x h = 0$) within a null-space linear program, extending exact extremum alignment to intermediate hidden layers ($u < n$) previously required non-convex heuristic backtracking due to coupled downstream derivatives. In this paper, we resolve this open bottleneck by introducing Cascaded Layer-Wise HES, an end-to-end polynomial-time algorithm that constructs multi-layer networks sequentially without backtracking. By partitioning manifold anchors into hierarchical curriculum stages, freezing solved prefix layers, isolating an unconstrained slope reservoir ($l_u > N$), and enforcing $2|\mathcal{D}_{\mathrm{prev}}|$ linear logit and spatial Laplacian inequalities, our method guarantees exact zero-gradient inheritance ($\|\nabla_x h^{[n]}\|_2 < 10^{-12}$ on Two-Moons and $\le 2.10\times 10^{-15}$ on 10-class UCI Digits) and $100\%$ trace-mean curvature sign preservation across arbitrary network depths. Furthermore, we unify variable hidden-width regimes ($l_u > N$, $l_u = N$, and narrow bottlenecks $l_u < N$ via super-class grouping and residual skip paths), derive closed-form layer-width feasibility schedules, and analyze per-stage complexity reductions over monolithic single-layer solvers. Experiments across synthetic manifolds and UCI Digits validate $100\%$ deterministic convergence, up to $4.70\times$ solve speedup over heuristic backtracking, and $55\%$ peak layer width reduction.

---


### 140. [Certified Private Task Adaptation for Trustworthy AI: A Model-Agnostic Framework](https://arxiv.org/abs/2612.36569)

**<font color=#1a73e8>作者：</font>** Mohit Kumar, Somayeh Kargaran  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A practical question in trustworthy AI is whether further training can reduce an existing predictor's expected squared prediction error (risk) by a specified amount. Before accessing the protected records reserved for further training, we bound the largest reduction attainable within a specified family. For bounded scalar regression, we fix a public encoder and a finite public partition tree independently of protected records. We use only the encoder's outputs. A dynamic program uses differentially private statistics to prune the tree, assign an index to each retained leaf, and select a decoder from a finite public catalog. The joint release of statistics, predictors, risk bounds, and training decisions satisfies pure central differential privacy for training and assessment records. For each new input, we randomize its assigned index under pure local differential privacy and decode the result. Using an independent assessment sample, we obtain an upper confidence bound on the existing predictor's risk and a lower confidence bound on the minimum risk in the family. For binary targets on a fixed finite pool, we use a single release of differentially private assessment counts to fit a predictor and obtain simultaneous confidence bounds on all pairwise risk differences in the finite family. In our study on the Covertype dataset, we demonstrate that the assessment can provide sufficient statistical evidence to justify retaining the existing predictor without further training on protected records. Using only the released statistics and public information, an independent analyst can recompute the upper confidence bound on the largest attainable risk reduction and verify that it falls below the requested reduction.

---


### 141. [DAGL: Direction-Aware Global-Local Modeling for Atmospheric Temporal Super-Resolution](https://arxiv.org/abs/2612.36570)

**<font color=#1a73e8>作者：</font>** Siyuan Zhang, Kenghong Lin, Baoquan Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Atmospheric temporal super-resolution aims to recover intermediate states from low-temporal-resolution endpoint atmospheric fields, enabling finer-grained characterization of weather evolution. We observe that intermediate atmospheric states follow the global evolution of the atmospheric field while their local structures vary across regions in the direction of structural change and morphology. Intermediate-state reconstruction can therefore benefit from joint global-local modeling and local interactions conditioned jointly on center-neighbor state relationships and relative directions. However, the local interaction mechanisms of existing atmospheric temporal super-resolution methods typically do not explicitly integrate local state information and relative directions when modeling center-neighbor interactions, which may limit their ability to capture directional variations in local evolution. Accordingly, we propose DAGL, a direction-aware global-local modeling method for atmospheric temporal super-resolution. DAGL models overall evolution through global spectral mixing, adaptively aggregates neighborhood information from different directions through state-conditioned direction-aware local interactions, and reuses the learned directional weights to guide global-local correction, thereby reconstructing intermediate atmospheric fields. In 6-hour endpoint-constrained reconstruction experiments on ERA5, DAGL achieves the best performance among all compared methods, reducing the normalized variable-averaged latitude-weighted RMSE by 10.5% compared with ModAFNO.

---


### 142. [BandRank: Interval-Anchored ListMLE for Threshold-Transferable Pointwise Reranking](https://arxiv.org/abs/2612.36574)

**<font color=#1a73e8>作者：</font>** Yixin Qin, Shi-Zhe Chen, Zhiqi Yu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Pointwise neural rerankers are widely deployed for their O(N) inference efficiency, yet learning them effectively involves balancing within-query discrimination against cross-query score consistency. Hard pointwise targets discard distinctions between relevance grades, whereas listwise ranking objectives are shift-invariant and lack an absolute anchor, leading to cross-query scale drift that degrades global thresholding. We propose BandRank, an interval-anchored ListMLE training framework. BandRank couples ListMLE with a smooth two-sided softplus penalty defined over query-shared score bands, encouraging predictions to remain within grade-specific intervals while ListMLE governs the relative ordering. To evaluate cross-query score reliability, we examine threshold transfer using transferred balanced accuracy (this http URL) under frozen validation cuts. On the MultiVENT 2.0 video benchmark, BandRank improves on the previous state of the art by 7.6 points in nDCG@5 and 5.1 points in Recall@5, while improving lower-boundary tr.,BA over a controlled pointwise BCE baseline by 2.1 points on verified judged negatives (70.4% vs. 68.3%) and by 6.1 points in full-pool candidate filtering under an unjudged-as-negative proxy (85.6% vs. 79.5%). Furthermore, BandRank transfers thresholds stably even under calibration-data scarcity, and the same objective and band layout carry over to visual document (MMDocIR) and text passage (TREC DL) reranking. Code is available at this https URL

---


### 143. [The emergence of curiosity: a dynamical consequence of learning](https://arxiv.org/abs/2612.36587)

**<font color=#1a73e8>作者：</font>** Veronica Sanz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can a preference for knowledge emerge in an agent trained only to maximise external reward? We study a synthetic environment in which an agent can purchase measurements of exactly known instrumental value. Although no reward is given for knowledge, the agent learns to pay a premium for accurate measurements that cannot help it perform its task. The preference develops as the agent learns to value useful information, and its accumulated magnitude grows with the fraction of useful offers. A gradient-flow model, exactly equivalent to two coupled overdamped mechanical degrees of freedom, explains how a shared representation of accuracy can create this preference and why rare irrelevant offers slow its correction. The measured trajectories separate two kinds of experience: early learning is better aligned by exposure to relevant information, and later correction by exposure to irrelevant information. The non-monotonic response is reminiscent of the Kovacs effect in non-equilibrium physics. We characterise it by its peak, accumulated value and effective duration, and find that the neural-network preference is stronger than the reduced linear models predict. Separating the networks for the two relevance contexts strongly suppresses the premium, without impairing task competence. The effect also occurs when the policy that uses the acquired information is learned. These results establish a mechanism by which a behavioural form of curiosity can emerge from ordinary reward learning: the learned value of accuracy generalises beyond the context in which accuracy is useful.

---


### 144. [EmoWeave: Unified Affective Image Manipulation via Emotion-Aware Understanding and Generation](https://arxiv.org/abs/2612.36588)

**<font color=#1a73e8>作者：</font>** Wen Yin, Zhan Lu, Jiajun Tang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Affective Image Manipulation (AIM) edits images to evoke intended emotions, yet existing methods typically assume a user-specified target emotion and do not explicitly require semantic and appearance edits to be coordinated. We introduce Unified Affective Image Manipulation (U-AIM), which follows a user-specified target emotion or recommends one, coordinates semantic and appearance edits toward it, and explicitly models emotion enhancement and migration. As general-purpose models tend to over-rely on existing visual cues when planning, we construct dedicated supervision for coordinated planning and execution. We propose Heterogeneous Coordinated Retrieval Augmentation (HCRA), which integrates emotion knowledge from affective image data with real editing experience from retouching data, retrieving evidence conditioned on the textual source state and emotional intent to jointly construct semantic and appearance instructions. With HCRA, we build UAIM-14K for training and UAIMBench for evaluating planning and end-to-end editing under inferred and user-specified emotional intents. We further develop EmoWeave, a unified multimodal model trained in two decoupled stages for planning and execution. Experiments on UAIMBench show that EmoWeave outperforms the evaluated unified multimodal baselines and applicable AIM methods in planning quality and end-to-end editing. Code and data will be released.

---


### 145. [A Modular Law of Robustness: Heterogeneous Mixtures, Vector-Valued Predictors, and Dependent Data](https://arxiv.org/abs/2612.36590)

**<font color=#1a73e8>作者：</font>** Tobias J. Peter  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Bubeck and Sellke's law of robustness says that fitting $n$ noisy samples $\varepsilon$ below the conditional-noise level with a $p$-parameter class forces Lipschitz scale $\varepsilon\sqrt{nd/Q}$, where $Q$ is the logarithmic parameter complexity. We retain this rate while relaxing, in turn, a common isoperimetric constant for all mixture components, scalar output, and sample independence. Heterogeneous mixtures depend on the weighted average of their component constants, subject to composition typicality. Vector predictors have a $K$-free Frobenius bound and a Euclidean $K^{-1/2}$ bound, with no loss under covariate-independent noise. For stationary Markov covariates, the threshold remains i.i.d.-like and the pseudo-spectral gap enters only the sample conditions; Berbee coupling extends this to stationary $\beta$-mixing sequences, with a block length in place of the gap. All six laws are instances of the master theorem of a companion paper on exponentially concentrated and log-concave covariates, in which a noise-fluctuation tail bound must dominate the metric entropy of the parameter class plus a confidence term. The constants in the master theorem and the six principal laws are explicit.

---


### 146. [MCFI: A Multi-Session Colored Fundus Image Dataset](https://arxiv.org/abs/2612.36594)

**<font color=#1a73e8>作者：</font>** Sangeeta Biswas, Md. Iqbal Aziz Khan, Zakia Zinat Choudhury 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The Multi-session Colored Fundus Image (MCFI) dataset was developed to support research mainly in retinal biometrics, biomedical image analysis, cross-session image registration, and evaluation of temporal stability and cross-session generalizability. It contains 442 high-resolution (3072 x 3072 pixels) RGB fundus images acquired from 37 unique participants between September 2022 and April 2026 at the Department of Computer Science and Engineering, University of Rajshahi, Bangladesh. This dataset includes images of both the right and left eyes of each participant, captured over 2-7 imaging sessions. It also contains participant-provided demographic and health information, such as details about eye-related symptoms, treatment history, and medical conditions, i.e., diabetes, hypertension, and heart disease. It is publicly available in Mendeley Data: this https URL.

---


### 147. [ProMA: Measurement-Space Optimization for 3D Body Circumference Estimation From a Single Clothed Image and Biometric Prompts](https://arxiv.org/abs/2612.36599)

**<font color=#1a73e8>作者：</font>** Rui Hu, Shunbo Hu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Estimating chest, waist, and hip circumferences from a single clothed photograph paired with self-reported height and weight is an ill-posed inverse problem: purely visual regressors suffer from perspective scale drift and garment inflation, image-free biometric models discard visible torso and pelvic cues, and multi-second keypoint fitting lacks safeguards against gross weight-entry errors. We present Promptable Measurement-Space Anthropometry, or ProMA, a feed-forward geometric optimization framework built on neutral SMPL-X atop a frozen vision transformer backbone. Rather than regressing unconstrained scalars or single-pass shape offsets, ProMA reconciles uncertain numeric biometric prompts, prompt-decoupled visual proportion priors, and dimorphic population statistics through a four-step damped Gauss-Newton layer over an analytical Cauchy convex-hull measurement operator trained via approximate implicit differentiation. Projected 3D measurement cross-sections guide anatomical spatial queries without external keypoint detectors, while a low-cost fail-safe counterfactual gate scales solver precisions only under high-confidence discrepancies and post-gate split-conformal intervals flag domain and protocol shifts. Across six public clothed benchmarks totaling 576 test subjects, ProMA achieves 29.61 mm macro-average and 26.98 mm subject-weighted circumference error on SMPLest-X-H in 140.9 ms per image, running 12.0 times faster than keypoint fitting while cutting 20 kg weight under-reporting error by 27.53 mm at 0.016 mm clean cost, and transfers to SMPLer-X-H32 at 29.71 mm.

---


### 148. [Accelerating R3GANs](https://arxiv.org/abs/2612.36603)

**<font color=#1a73e8>作者：</font>** Mohamed Elashmouney, Maurizio Filippone  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative adversarial networks (GANs) are attractive generative models because, once trained, they require just a single forward pass to produce samples. Training GANs is notoriously challenging due to the adversarial objective, but a recent breakthrough in the regularization of GANs with a relativistic objective, so-called R3GANs, allows them to be trained stably and compete with diffusion models. However, the zero-centered gradient penalties behind this stability make each discriminator update expensive, and training still needs many updates to converge. In this work, we propose strategies to accelerate R3GANs training without replacing their generator or discriminator backbone. First, we evaluate the gradient penalties lazily and on a subset of each batch, which lowers the cost of each update while largely preserving the direction of the discriminator gradient. Second, we initialize the discriminator's input layer with patch whitening and align its intermediate features with a frozen DINOv2 encoder, which speeds up FID convergence. Our method achieves significant accelerations across several datasets. On FFHQ-64, it reaches the vanilla R3GAN baseline's final FID 3.6x faster in wall-clock time, and it reaches an FID of 1.64 after 20 Mimg compared with 1.95 reported for R3GAN after 100 Mimg.

---


### 149. [Neuro4D: Neuromorphic Event-Guided Feed-Forward Dense 4D Reconstruction from RGB Videos](https://arxiv.org/abs/2612.36604)

**<font color=#1a73e8>作者：</font>** Dulanga Weerakoon, Kaichen Zhou, Darshana Rathnayake 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing dynamic 3D scenes over time (4D reconstruction) from a single moving camera is important for robotics and AR/VR. However, existing RGB-only feed-forward methods are vulnerable to motion blur and temporal aliasing under rapid camera or object motion. Event cameras asynchronously capture per-pixel brightness changes at microsecond resolution, providing complementary temporal information between RGB frames. We introduce Neuro4D, the first single-stage feed-forward 4D reconstruction pipeline that fuses events and RGB images. Neuro4D pairs event voxels at fine-grained reconstruction time steps with the most recently captured RGB frame and fuses their features through a learned RGB-staleness conditioning. Using five benchmark datasets, we evaluate Neuro4D under three challenging conditions for RGB-based 4D reconstruction: fast object motion, low illumination, and temporal aliasing. Neuro4D improves threshold accuracy over the state-of-the-art by 10.11% on fastmotion sequences, 23.27% under temporal aliasing with eightfold RGB subsampling, and 1.53-4.66% across low-light sequences.

---


### 150. [What Do Named Embedding Scores Measure? A Framework for Validating Their Interpretation in Psychological Measurement](https://arxiv.org/abs/2612.36608)

**<font color=#1a73e8>作者：</font>** Jinsong Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Psychometrics measures people from their responses but usually describes the materials they respond to by experts' codes or word counts. Named scores derived from text embeddings describe each text on many named coordinates, yet the usual evidence, accurate prediction of item difficulty, reproducibility and correspondence with learners' responses, would remain unchanged if the names were reassigned. This study proposes a framework of three perspectives, Foundation, Interpretation and Application, linked by one principle: evidence unchanged when two interpretations are exchanged cannot distinguish them. It was applied to contextual scores, which score an item's embedding on 3,253 keywords estimated from external texts, for 337 calibrated mathematics items answered by 6,148 students. The scores kept most of the embedding's prediction of difficulty (*R*^2^ = .550 against .584), as did the keyword bank turned at random (.554). The 42 scores named by the platform's subjects distinguished their items (area under the curve = .800, against .553 for reassigned names) and tracked residual response associations more strongly than 99 matched keyword sets, whereas their prediction of difficulty was ordinary among those sets. Searching the bank by name placed 5.02 target items among the first ten, against 1.31 for reassigned names and 3.29 for word counts, and at least one of an item's three highest of 42 declared names matched its recorded subjects for .816 of items, against .568 for word counts, whereas a raw embedding classified items by content better. The item bank informed model choices, and performance on another bank remains untested.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
