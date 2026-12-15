# 📦 其他研究 | 2026年12月16日

> 本类共 **595** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**451-500**（第 10/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-500** | [501-550](./part-11.md) | [551-595](./part-12.md)

---

### 451. [Swin-TransKalman: a Kalman-filter decoder for abdominal multi-organ segmentation in CT](https://arxiv.org/abs/2612.21940)

**<font color=#1a73e8>作者：</font>** Sheng-Wei Chan, Hsin-Jui Pan, Chun-Po Shen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> U-shaped segmentation networks merge encoder skip features into the decoder by concatenation, without estimating how reliable each source is. We propose Swin-TransKalman (Swin-TK), which replaces the five concatenation blocks of the SwinUNETR decoder with Kalman-filter fusion blocks. Each block carries a feature state and a per-voxel, per-channel variance from coarse to fine scales. It treats the skip features as a noisy measurement with a learned noise level and fuses them with the state through a Kalman gain, and the final variance gives an uncertainty map. Both models were trained with the same nnU-Net-style settings (Swin-TK also with deep supervision and an uncertainty loss) and compared by five-fold cross-validation on 50 labelled abdominal computed tomography (CT) scans from FLARE22 (13 organs). Swin-TK increased the mean Dice similarity coefficient (DSC) from 0.8649 to 0.8750 (+1.01 percentage points, 95% confidence interval 0.53 to 1.58, Wilcoxon p = 0.0002) and the mean normalized surface Dice from 0.8917 to 0.9043, with 1% more parameters and similar FLOPs. The DSC was higher in 35 of 50 cases and in all five folds, and the gain persisted with final-epoch checkpoints (+1.47 points, folds 1-4) and against SwinUNETR trained with the same deep supervision (+0.60 points). The uncertainty map detected misclassified voxels with an area under the receiver operating characteristic curve of 0.862, lower than softmax entropy (0.894), and mainly highlighted organ boundaries. Kalman-filter decoder fusion is a promising modification of SwinUNETR for abdominal CT segmentation. Other architectures and datasets remain to be tested.

---


### 452. [ELMA: Event-Based Visual Speaker Verification with Physics-Guided Replay Detection](https://arxiv.org/abs/2612.21950)

**<font color=#1a73e8>作者：</font>** Junguang Yao, Peichun Hua, Xiaolong Wu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Lip motion is a behavioral identity cue whose rapid dynamics frame cameras struggle to capture, whereas event cameras sense it at fine temporal resolution and respond to display-induced brightness changes. Despite these advantages, it remains unclear how reliably event-based lip representations support enrollment-based verification under limited enrollment, acquisition changes, and adversarial probes. To address this gap, we propose ELMA, an event-based framework for visual speaker verification. ELMA combines polarity-aware multi-rate temporal encoding, Fast-to-Slow fusion, temporal-slot pooling, and identity-discriminative learning to build speaker embeddings from three enrollment samples. We further introduce EPC-PAD, a training-free, physics-guided presentation attack detection (PAD) method that analyzes ON/OFF phase structure in the original event stream to detect replay, independently of identity matching. Experiments on DVSpeaker evaluate identification and verification across all viewpoint-illumination enrollment-probe combinations, while DVSLip and OuluVS2 assess representation reuse with limited target adaptation. ELMA achieves a mean equal error rate (EER) of 1.11% under matched conditions and 8.33% under mismatched conditions. Security evaluation shows that none of 1,500 deepfake probes is accepted under frozen thresholds calibrated on bona fide comparisons. At the EER operating point, 4 of 500 physical-replay probes are accepted, and EPC-PAD rejects all four. The code is available at this https URL.

---


### 453. [Short-Context Prediction in Continuous-State Dynamical Systems](https://arxiv.org/abs/2612.21956)

**<font color=#1a73e8>作者：</font>** Sungje Park, Stephen Tu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Motivated by computational trade-offs in modern sequence model architectures, we study the cost of restricting prediction context to the most recent $k$ observations, measured by the average KL divergence from the full-history predictor over a fixed evaluation horizon. For hidden Markov models with non-linear continuous-state dynamics, we establish capacity-based bounds scaling as $H/k$ for $H$-step prediction. Our main assumptions are sub-linear capacity growth over time and some degree of non-degeneracy in the process noise; crucially neither condition requires mixing, ergodicity, or stability of the underlying dynamics. For control systems, we derive analogous action-prediction bounds when the context also includes past actions, and construct examples in which omitting past actions incurs constant risk. Finally, for time-varying linear Gaussian systems that are uniformly observable and controllable, we prove that prediction risk decays exponentially with context length $k$, even under unstable dynamics. Experiments demonstrate the sharpness of inverse context length scaling, while also illustrating exponential decay of prediction risk in several non-linear systems. They also show that action conditioning improves action prediction, though these gains translate to improved closed-loop control only in some settings tested. Together, these findings motivate future study extending our time-varying linear systems results based on uniform observability and controllability to non-linear systems, and developing a deeper understanding of the closed-loop benefits of action conditioning.

---


### 454. [Auditing Rank-Based Evaluation with Finite Reference Banks](https://arxiv.org/abs/2612.21959)

**<font color=#1a73e8>作者：</font>** Xiaofeng Shi, Qian Kou, Hua Zhou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When spatial support is sparse, a rank test can lose precisely the cases a calibrated alternative would reject. We audit an earthquake test that fits and scores the same simulated catalogs and drops observed events outside their support. With 10,000 reference catalogs per day in California, the test returned no verdict for 11 of 980 simulated targets. It passed 874 cases and leave-one-out passed 876, with 64 reversals among the 969 valid pairs. On identical draws from a neural point process, refining the grid raised invalidity from 1 to 250 of 3,988 targets. These 250 accounted for 207 of 216 leave-one-out rejections under the null. We derive a condition placing unsupported catalogs in the lowest ranks, a proportional limit and a support diagnostic for exchangeable catalogs. In anomaly detection and posterior inference, we use the same rank symmetry criterion to isolate effects of fitting, query composition and input standardization. We release code and panels for auditing coverage and paired decisions.

---


### 455. [A Hybrid Approach for Mining Causal Dependencies within the ATTICA Cohort Study](https://arxiv.org/abs/2612.21967)

**<font color=#1a73e8>作者：</font>** Faten Miqdat, Maciej Skorski, Martin Theobald  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Cardiovascular diseases (CVDs) remain among the leading causes of morbidity and mortality worldwide, despite decades of research on clinical and lifestyle-related risk factors. Traditional predictive models, such as logistic regression and modern machine-learning approaches, are effective in identifying individuals at high risk, but they primarily answer the associational question, {\em ``Who is at risk?''}, rather than the interventional question, {\em ``What should be changed to reduce risk?''}. Cardiovascular risk assessment commonly includes non-modifiable background characteristics such as age, sex, and family history, which are useful for risk stratification but are not themselves actionable intervention targets. Investigating these aspects within large clinical cohorts for the semi-automated discovery of causal relationships thus calls for combining Causal Artificial Intelligence (Causal AI) with expert domain knowledge.

---


### 456. [Possibilities and Challenges for Artificial Intelligence in Military Applications](https://arxiv.org/abs/2612.21976)

**<font color=#1a73e8>作者：</font>** Peter Svenmarck, Linus Luotsinen, Mattias Nilsson 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent developments in artificial intelligence (AI) have resulted in a breakthrough for many classical AI-applications, such as computer vision, natural language processing, robotics, and data mining. Therefore, there are many efforts to exploit these developments for military applications, such as surveillance, reconnaissance, threat evaluation, underwater mine warfare, cyber security, intelligence analysis, command and control, and education and training. However, despite the possibilities for AI in military applications, there are many challenges to consider. For instance, 1) high risks means that military AI-systems need to be transparent to gain decision maker trust and to facilitate risk analysis; this is a challenge since many AI-techniques are black boxes that lack sufficient transparency, 2) military AI-systems need to be robust and reliable; this is a challenge since it has been shown that AI-techniques may be vulnerable to imperceptible manipulations of input data even without any knowledge about the AI-technique that is used, and 3) many AI-techniques are based on machine learning that requires large amounts of training data; this is challenge since there is often a lack of sufficient data in military applications. This paper present results from ongoing projects to identity possibilities for AI in military applications, as well as how to address these challenges.

---


### 457. [Optimality-Aware Evolutionary Generator for Integer Linear Programming](https://arxiv.org/abs/2612.21979)

**<font color=#1a73e8>作者：</font>** Ning Li, Angi Li, Yan Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning methods have shown promising results in solving integer linear programming (ILP) problems. However, the widespread adoption of these data-driven methods critically depends on the availability of labeled data. Existing approaches for obtaining such data typically rely on a ``generate-then-solve" pipeline, whose computational cost becomes prohibitive as problem size increases. To address this issue, we propose OAEG-ILP, an optimality-aware evolutionary generator that jointly produces ILP instances and high-quality candidate solutions by incorporating solution optimality into the generation process. Specifically, OAEG-ILP first constructs initial instance-label pairs from totally unimodular constraints, and then evolves the instances using two customized mutation operators, namely rotation and translation. The rotation operator tightens the feasible region and enriches the constraint structure, while the translation operator shifts these constraints to adjust instance difficulty. We establish theoretical guarantees for label optimality under strict conditions. Empirical and heuristic strategies further improve generation efficiency by replacing per-instance guarantees with empirically high optimality-preservation rates. Through instantiations for Block-Structured Integer Programming and the Maximum Independent Set problem, OAEG-ILP shows competitive performance across multiple evaluation dimensions, supporting its effectiveness and practical utility. Experiments on MIPLIB instances additionally support its extensibility to general-purpose ILPs. However, OAEG-ILP does not yet support automated operator design for broader problem classes, which will be a focus of future work.

---


### 458. [GPUScope: High-Frequency GPU Side Channels in the Browser via Command Queue Contention](https://arxiv.org/abs/2612.21982)

**<font color=#1a73e8>作者：</font>** Tobias Wienand, Anirban Chakraborty, Flavio Toffalini  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Modern web browsers mitigate side-channel attacks by isolating resources and restricting timing precision on shared components. Prior work has shown that shared GPU resources can nonetheless be leveraged for browser-based side channels. However, existing approaches either suffer from a limited sampling rate or depend on microarchitectural assumptions that constrain their generality. In this work, we present GPUScope, a high-frequency probe built from commonly available JavaScript APIs. By analyzing the browser-to-GPU execution path, we identify browser-specific synchronization behavior that allows sandboxed JavaScript to actively probe the shared GPU queue and observe contention. Across four machines, GPUScope achieves sampling rates of 4.5 kHz to 39.1 kHz, more than two orders of magnitude higher than passive, display-refresh-bound browser probes and 3x-10x higher than prior GPU command-queue contention probe. We demonstrate the practical implications of this channel through two attacks from sandboxed JavaScript: video fingerprinting, achieving 63.3%-94.0% top-1 accuracy on 50 YouTube videos, and website fingerprinting, achieving 89.0%-94.6% top-1 accuracy across 100 websites. We further evaluate the attacks under standard Spectre mitigations and quantify the impact of concurrent website activity on fingerprinting accuracy. We have disclosed our findings to major browser vendors such as Google, Mozilla, and Apple, who acknowledged the risk.

---


### 459. [Quantitative causal inference in terms of information flow through significance test](https://arxiv.org/abs/2612.21991)

**<font color=#1a73e8>作者：</font>** Kewei Huang, X. San Liang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Causality analysis based on information flow (IF) is incomplete without a faithful significance test, as an ideally nil IF in realistic problems is more often than not nonzero by computation, and hence would lead to spurious causal inference. Here, we establish a rigorous significance test for the estimation of subspace-wise IF. The main theorem supplies a large-sample variance formula for independent stationary Gaussian pairs; for IF estimators based on a single trajectory, a practical heteroskedasticityand-autocorrelation consistent extension is constructed for the theorem to apply. The theory has been validated in a variety of systems which are prone to spurious causal inference, and then applied to investigating squall line, one of the most destructive weather hazards which is still beyond the capabilities of weather forecasting systems. Our significance test unambiguously excludes a causal link from the ambient flow to squall line; in other words, this destructive weather system does not store its predictability in its ambient flow. This finding, which would be otherwise impossible to obtain without the significance test, is important in its implication that, in order to forecast squall line, a modeler should focus more on the subgrid process parameterization, rather than, as usual, the refining of the ambient flow simulation.

---


### 460. [Exploring 3D Cardiac Anatomy Reconstruction from Smartphone Inertial Sensing](https://arxiv.org/abs/2612.21996)

**<font color=#1a73e8>作者：</font>** Lei Wang, Guodong Liu, Yuanjing Luo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Accurate assessment of cardiac structure is essential for diagnosing and managing cardiovascular diseases, yet it typically relies on computed tomography (CT), magnetic resonance imaging (MRI), or echocardiography performed in specialized clinical facilities, limiting frequent or timely assessment in home and resource-limited settings. Smartphones provide an accessible sensing platform, but existing studies have largely focused on physiological and temporal cardiac information rather than cardiac anatomy. In this paper, we present InHeart, to our knowledge the first system to reconstruct personalized 3D cardiac anatomy from smartphone inertial signals, extending mobile cardiac sensing from physiological monitoring toward structural assessment. To this end, InHeart first learns compact CT-derived cardiac shape spaces using Hierarchical Implicit Atlas (HIA) models, and then maps dual-position accelerometer and gyroscope signals into these spaces using dual-stream waveform encoders. Evaluated on 160 paired cardiac CT and inertial-signal cases, InHeart achieves a Dice Similarity Coefficient (DSC) above 0.92 in the intra-subject setting and 0.61 in the cross-subject setting, demonstrating the feasibility of 3D cardiac anatomy reconstruction from smartphone inertial sensing.

---


### 461. [A Second Opinion for Memory: Label-Free Error Stratification and Selective Repair for Long-Term Conversational Agents](https://arxiv.org/abs/2612.21999)

**<font color=#1a73e8>作者：</font>** Xiaotang Shang, Hongbo Wang, Yuanhao Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-term conversational agents answer from external memory through a single retrieve-and-generate pass that can fail silently. On LoCoMo, a structured-memory baseline matching full-context accuracy still answers over a quarter of questions incorrectly, while common introspective signals do not distinguish errors from successes. We present DGMA, Decorrelation-Gated Memory Access, a selective repair layer built on a simple criterion: a label-free check is informative only when its outcome differs between right and wrong answers. DGMA reads one frozen store through structured facts, dialogue windows, and whole sessions, representations with different failure modes. Agreement between the two most decorrelated readings stratifies LoCoMo error from 14.5% under agreement to 70.9% under joint failure. DGMA locks agreed answers and applies verified rescue, arbitration, or retry to the rest, without training or memory writes. Without label-informed trigger selection, DGMA raises LoCoMo from 72.6 to 80.3 at 22.6k tokens per question: $+1.8$ from reader stabilization and $+5.9$ from the gated layer. After label-informed pruning, it reaches 80.5 at 15.5k tokens, below the estimated 20k full-context cost, exceeds published results under the same protocol, and transfers unchanged to LongMemEval for a 5.8-point gain. The layer also improves six other memory readers with unchanged constants. In contrast, all tested label-free memory-editing operators lose 3.5-3.9 points at full scale because added content displaces useful retrieved facts. These results locate safe label-free adaptation in how memory is read, not in what it stores.

---


### 462. [Mapping Affective Polarization in YouTube Shorts: A Data-Driven Analysis of Political Communication During the 2023-2024 Israel-Hamas War](https://arxiv.org/abs/2612.22007)

**<font color=#1a73e8>作者：</font>** Daniel Miehling  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This study examines the application of computational models, particularly Aspect-Based Sentiment Analysis (ABSA), to the analysis of political communication in online spaces. The paper provides an in-depth analysis of affective polarization in user-generated content on YouTube Shorts related to the 2023-2024 Israel-Hamas war. By analyzing a dataset comprising more than 3.4 million comments and replies, the study utilizes a fine-tuned DeBERTa-v3-large-absa-v1.1 model to trace subtle, nuance-driven sentiment pathways that reveal ideological inclinations toward geopolitical actors. The findings indicate a persistent negative sentiment toward Israel and Zionists, alongside a consistent positive sentiment toward Palestine and Palestinians. Overall, the study illustrates how affective polarization emerges as a reaction to state-funded media discourse. Beyond its methodological contributions, the paper addresses domain adaptation, demonstrating that language imbued with evaluative and emotional undertones can be analyzed and quantitatively assessed to characterize political discourse within Web 2.0 ecosystems. Furthermore, it connects these dynamics to broader discussions surrounding polarization in digital mainstream environments.

---


### 463. [No Labels, Some Problems: Continual Adaptation in Data Streams with Label Proportions](https://arxiv.org/abs/2612.22028)

**<font color=#1a73e8>作者：</font>** Huw Day, Nan Lu, Telmo de Menezes e Silva Filho  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning from Label Proportions (LLP) trains instance-level classifiers using bags of unlabelled instances annotated only with class proportions. Although suitable to privacy-sensitive and annotation-constrained domains, existing LLP methods assume stationary data distributions, whereas real-world data streams evolve under concept drift. In this work, we establish a loss-agnostic theoretical analysis of drift observability, and introduce principled continual adaptation strategies for continual LLP across virtual, real, and total concept drift. We prove that under standard IID demographic bagging, virtual drift observability is O(1), invariant to bag size N, allowing passive continual adaptation via temporal-knowledge distillation and prior-constrained unlabelled replay, whereas pure real concept drift decays at rate O(1/N) regardless of LLP objective. Conversely, grouping instances into compact Voronoi partitions maximises worst-case real-drift sensitivity to $\Theta(1)$, but induces an irreducible Naive Bayes prior transport bias, pointwise mixture-operator rank degeneracy and a strictly positive excess classification risk floor, establishing a fundamental Observability-Identifiability Trade-Off. To resolve this tension, we decouple detection from learning by using synthetic Voronoi regrouping strictly as an unsupervised drift sensor to direct a minimal active medoid budget while retaining demographic bags for weak supervision. Across vision and real-world tabular streams, continual regularisation recovers up to 98.5% of supervised performance under virtual drift. Under real and total drift, our experiments confirm the impact of the transport noise floor, characterising when broad global-medoid coverage excels under diffuse unregularised drift versus when discrepancy-guided Voronoi querying better preserves backward retention and low-budget adaptation.

---


### 464. [MuFASA - A Domain-Independent Framework for Rapid Prototyping of Multimodal Sensor Fusion Systems](https://arxiv.org/abs/2612.22045)

**<font color=#1a73e8>作者：</font>** Michael Hubner, Kilian Wohlleben, Jan Nausner 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal sensor fusion is essential for situational awareness, yet building a working fusion system still demands deep expertise in both fusion theory and system integration. Established fusion taxonomies describe what a fusion process should accomplish. They do not specify how to build one. This gap leaves practitioners without a direct path from architectural design to a working, executable system.
This paper introduces MuFASA, a domain-independent framework for rapid prototyping of multimodal fusion systems. MuFASA represents fusion systems as Fusion Graphs: directed acyclic graphs bounded by an explicit Input/Output layer, in which type-compatible wiring alone governs composition. A minimal data model and a declarative Python API let practitioners build a working system in a small number of lines of code, then refine it iteratively as domain understanding grows. The same graph runs unchanged from offline prototyping to live operational deployment. The paper demonstrates MuFASA across two real-world showcases, land and maritime border security and railway security, both operating under controlled real-world conditions. MuFASA is released as open-source software, and complements existing estimation-focused frameworks such as Stone Soup.

---


### 465. [A Lifecycle Assurance Framework for Agentic Software with a Formally Analysed Decommissioning Phase](https://arxiv.org/abs/2612.22059)

**<font color=#1a73e8>作者：</font>** Ana Chachua, Mohamed Chahine Ghanem, Ramzi Djemai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> An agentic AI system accumulates credentials, tool bindings, memory, learned policy state and peer trust, any of which can outlive the agent and be reused by an adversary after declared retirement. We study what an operator can demonstrate and an auditor check at specific points in its life. First, we analyse a decommissioning protocol whose Proof-of-Decommissioning (PoD) is issued only when custodian-attested evidence shows every state dimension cleared and residual capability contained by a certified horizon: the latest time any honest relying party could still accept an item, allowing for clock skew, validation caches and revocation propagation. If the horizon is unbounded or exceeds a published policy bound, a logged failure record replaces the PoD. We restate completeness-soundness per dimension, show that a compromised custodian enclave invalidates only its own dimension's evidence, separate prevention from detection of out-of-registry issuance, and add a termination goal. Second, we extend the same construction (aspect model, decidable predicate, log-anchored evidence) to selection, deployment and operation. Third, we state a conditional composition theorem for the evidence chain. Fourth, we analyse the privacy of the logs and evidence created, including tension between append-only logs and erasure. Evidence is graded: core protocol properties were machine-checked previously (TLA+ TLC, Tamarin); new theorems are pen-and-paper, with a bounded TLA+ check of the fence, retry budget and horizon gate. The earlier phases are designed, not built. An auditor can verify a PoD given authentic endorsement roots, transparency-log access, a clock-skew bound and trust anchors T1-T5. The framework supports phase-scoped assurance claims, not a claim that an agent is secure.

---


### 466. [How Local Proposal Policies Affect Block Admission, Throughput, and Replica Agreement in a Simulated Ledger](https://arxiv.org/abs/2612.22078)

**<font color=#1a73e8>作者：</font>** Chen Song, Jing Li, Tao Xie  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> A ledger can append blocks more often and still process fewer transactions per round. We study this trade-off in a simulated ledger where nodes choose actions from local observations, a shared admission procedure appends at most one block per round, and replicas can miss broadcasts of the canonical chain. Across ten matched seeds at each of two population sizes, both learned proposal policies increased block admission relative to a fixed local rule selected from six candidates on separate development seeds. At 20 nodes, independent proximal policy optimization (IPPO) raised the admission rate from 44.60% to 51.24%. Its blocks held 4.42 transaction entries on average, compared with 6.62 under the rule, so throughput fell from 2.950 to 2.267 entries per round. Replica tips differed from the canonical tip in 20.9% of node-rounds under IPPO and 9.3% under the rule. Multi-agent PPO with a centralized critic (MAPPO) showed the same trade-off at 20 nodes. At 5 nodes, MAPPO increased both admission and throughput, although tip disagreement still rose. In a separate 20-node experiment, broadcast reception fell from 0.95 to 0.50 with the mechanism controller disabled. For both learners, continuing training from the pre-change checkpoint yielded no detectable admission gain over freezing the policy in the final five of 15 post-change episodes.

---


### 467. [Scaling Electronic Structure Prediction via Chemistry-Aware Graph Parallelism](https://arxiv.org/abs/2612.22080)

**<font color=#1a73e8>作者：</font>** Chanhui Lee, Jaedeok Kim, Sungwoong Kim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Extending electronic-structure models to broad chemical space and large molecules requires efficient computation and graph parallelism. We propose Chemistry-aware graph Parallelism (ChemP), which enables chemically effective computation via per-atom degree bounds and balances the resulting heterogeneous computation across GPUs. We also extend the training data to 1.07 M molecules up to 350 atoms and spanning 83 elements at the $\omega$B97M-V/def2-TZVPD level of theory. Based on ChemP and the extended data, we train models to predict the density functional theory (DFT) Fock matrix across parameter sizes from 30.7 M to 14.5 B. On twelve chemical domains, including lanthanides, ChemP reduces the training time of a 14.5 B-parameter model by 60.1%, relative to prior edge-balancing parallelism with uniform degree execution. The Fock prediction error decreases monotonically as the model scales, and every model has a lower Fock-matrix mean absolute error than the previous state-of-the-art model, HELM, on its two released test sets. Finally, as a DFT self-consistent field initial guess, the Fock matrix predicted by the 14.5 B model reduces DFT computation wall time by an average 22.0% on molecules of up to 350 atoms, and by 22.7% on molecules of up to 455 atoms beyond the training scale.

---


### 468. [MRFlow: Autoregressive 3D Brain MRI Generation from Radiology Reports](https://arxiv.org/abs/2612.22081)

**<font color=#1a73e8>作者：</font>** Teodora Spasojević, Jiayi Wang, Ömer Faruk Durugöl 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Collecting and sharing annotated brain MRI is costly and restricted by privacy regulations. Generative models can complement real datasets beyond what conventional augmentation offers, provided they faithfully depict the clinical findings of each patient. Radiology reports, routinely produced for every examination, describe this content in detail and therefore constitute a natural conditioning signal for generation. Existing report-to-MRI generators, however, synthesize whole volumes in the latent space of 3D autoencoders that compress the slice axis and lose detail in reconstruction. We present MRFlow, the first slice-wise autoregressive flow-matching model for report-conditioned 3D brain MRI generation. Following the autoregressive paradigm of video generation, MRFlow encodes each slice independently with a 2D autoencoder and generates the series slice by slice. Reports condition the model through token-level cross-attention and a pooled global embedding, while learned class embeddings encode sequence type and acquisition plane. On 1,000 MR-RATE test series, MRFlow reduces FVD$_{16}$ from 138.7 to 101.1 without guidance and to 78.3 with guidance, and FID-2D from 16.15 to 14.12 and 10.55, relative to the best of five report-conditioned baselines. The generated series represent report findings and a pathology classifier trained on real data recognizes them with a macro AUROC of 0.791. As a source of training data, MRFlow improves downstream pathology classification nearly twice as much as conventional augmentation when added to real series, and a classifier trained on generated series alone performs on par with one trained on the matching real series. Code and model weights are available at this https URL.

---


### 469. [Evolving Structural Unfairness Diagnosis in Dynamic Recommendation Graphs via Counterfactual Learning](https://arxiv.org/abs/2612.22090)

**<font color=#1a73e8>作者：</font>** Yicong Li, Daheng Zhu, Cheng Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Dynamic recommendation systems rely on evolving user-item interaction graphs and increasingly shape users' exposure and opportunities over time. Although recent studies have investigated fairness-aware dynamic graph learning, most of them focus on mitigating prediction disparity at individual snapshots, leaving the temporal formation mechanism of unfairness insufficiently explored. This limitation is particularly important in dynamic recommendation, where unfairness is not merely a static outcome but can be gradually amplified through evolving interactions, degree accumulation, and neighborhood dependencies. However, diagnosing such evolving unfairness is challenging because it requires distinguishing the effects of temporal structural changes from ordinary prediction variation, identifying the stages at which disparity emerges, and localizing the structural factors that contribute to its formation. To address this problem, we propose CLiF-DyG, a temporal counterfactual learning framework for diagnosing evolving unfairness in dynamic recommendations. CLiF-DyG constructs factual and counterfactual structural trajectories within a temporal horizon and compares their prediction distributions via energy distance, to capture temporal diagnostic signals and learn local responsibility scores. Experiments on three public datasets show that CLiF-DyG provides explainable unfairness diagnosis and supports targeted structural intervention, achieving disparity reduction while preserving competitive hit-based performance. The code is available in this https URL

---


### 470. [ELG: Lineage-Aware Governance for Intent Fidelity in Multi-Agent Systems](https://arxiv.org/abs/2612.22093)

**<font color=#1a73e8>作者：</font>** Chen Song, Jing Li, Tao Xie  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> A delegated multi-agent workflow can drift from a user's request even when every downstream output appears reasonable in its immediate context. We study this root-conditioned failure and introduce Execution Lineage Governance (ELG), a monitoring framework built around observable execution records. Its Neural-Symbolic Divergence Estimator combines a frozen semantic representation, predicate-status evidence from a non-oracle judge, and two rounds of relation-aware propagation over recorded delegation edges. On ILD-Bench, a controlled four-domain benchmark with source-family-separated partitions, the full deployable model achieves 86.8% average precision, compared with 70.5% for semantic evidence alone and 77.6% for direct-parent context. We further evaluate the unchanged models on 100 independently generated Research and Dialogue workflows with variable delegation depth and human-adjudicated final-output labels. Lineage information retains relative predictive value on this external set, although absolute discrimination weakens substantially under distribution and evaluation-target shift. The results identify delegation history as useful monitoring evidence while also exposing the limits of fixed predicates and controlled training data.

---


### 471. [Self-Supervised Hierarchical Representation Learning for Neurological Outcome Prediction from Single-Timepoint EEG After Cardiac Arrest](https://arxiv.org/abs/2612.22095)

**<font color=#1a73e8>作者：</font>** Nabil Hezil, Ahmed Bouridane, Ahcene Bounceur 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electroencephalography (EEG) is central to multimodal neuroprognostication after cardiac arrest, yet clinical deep learning deployment is constrained by heterogeneous montages, variable recording durations, missing clinical metadata, and the absence of continuous multi-day recordings. We present a three-level hierarchical self-supervised framework to predict poor neurological outcome from single-timepoint post-ROSC EEG recordings combined with routine clinical variables. At Level 1, a ConvNeXt-1D and Transformer window encoder is pretrained without outcome labels on 8 s EEG windows via dual masked patch reconstruction and patient-level supervised contrastive learning. At Level 2, a sequence Transformer with learnable attention pooling aggregates up to $N \le 64$ chronological windows into a patient-level EEG embedding. At Level 3, bidirectional cross-attention fuses the EEG embedding with five clinical variables and explicit missingness indicators. In patient-stratified 5-fold cross-validation across $n=518$ quality-controlled patients from five hospitals in the I-CARE v2.1 cohort, the full multimodal model achieves a pooled out-of-fold ROC AUC of 0.7569 (95% CI [0.7132, 0.7995]), PR AUC of 0.8202, and Brier score of 0.1997. Paired patient-level bootstrap comparisons show that clinical-only logistic regression achieves a ROC AUC of 0.7419 ([0.6988, 0.7841]) and EEG-only modeling achieves 0.7402 ([0.6961, 0.7829]), with paired differences ($\Delta\text{AUC}=+0.0149$, $p=0.58$ vs. clinical-only; $\Delta\text{AUC}=+0.0166$, $p=0.36$ vs. EEG-only) spanning zero. Cross-fold analysis reveals substantial inter-fold variance (AUC 0.6629--0.8180) weakly correlated with site outcome mix ($r=0.110$). We highlight key methodological considerations for single-timepoint EEG prognostication, including leakage control, missingness-aware fusion, and paired statistical benchmarking.

---


### 472. [AerialYield-T2M: A Dual-Modality Greenhouse Tomato Dataset with Six-Stage Ripeness Masks and Fruit Counts](https://arxiv.org/abs/2612.22096)

**<font color=#1a73e8>作者：</font>** Afeefa Azam, Iyyakutti Iyappan Ganapathi, Muhammad Owais 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Ripeness assessment of greenhouse tomatoes is difficult because fruit are occluded, illumination varies, apparent size changes with viewing distance and several maturity stages share one truss. We present AerialYield-T2M, a real-world RGB dataset of 677 frames from a commercial greenhouse: 535 close-range smartphone frames and 142 unmanned aerial vehicle (UAV) frames. The images contain 14,303 manually annotated tomato instances in six ripeness stages (Green, Breakers, Turning, Pink, Light Red and Red), of which 14,190 meet the area criterion used for geometry-dependent products. The release provides polygons, class-specific, semantic and overall-fruit masks, bounding boxes, classification crops, image-level visible-fruit counts and acquisition metadata, so that classification, segmentation, detection and counting can be studied on the same images. A block-grouped training/validation/test split (477/105/95 images), annotation and file-integrity checks and repeated-run reference baselines for all four tasks are included, together with held-out-session and cross-modality tests that show the effect of acquisition shift. The data are openly available on Zenodo under a CC BY 4.0 licence.

---


### 473. [Tail-Matched Structure-Preserving Neural Operators for Lévy-Fokker-Planck Equations](https://arxiv.org/abs/2612.22098)

**<font color=#1a73e8>作者：</font>** Huy Hoang Le, Kim-Anh Nguyen, Guang Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning probability-density operators for Lévy-Fokker-Planck equations presents a fundamental challenge because probability conservation alone cannot ensure accurate tail representation, while conventional nonlocal residual estimators suffer from rapidly increasing relative variance in extreme regions. We develop a tail-matched structure-preserving neural operator framework that jointly addresses these limitations. We establish the asymptotic limitations of truncated and distributionally mismatched representations and construct complementary architectures combining stereographic compactification with analytical tail envelopes in low dimensions and index-matched mixture distributions with localized reversible transformations in higher dimensions. Both architectures preserve positivity, continuous whole-space normalization, and prescribed asymptotic decay. For physics-informed training, we derive a gauge-invariant logarithmic residual and establish spatially uniform relative-variance control for a dual-defensive multiple importance sampling estimator under explicit analytical conditions. Numerical experiments across linear, bistable, asymmetric, and multidimensional stochastic systems demonstrate improved tail fidelity, non-separable distributional accuracy, and generalization across unseen configurations. The learned operators further enable parameter calibration, directional rare-event estimation, and differentiable risk sensitivity analysis without retraining. These findings highlight the complementary roles of asymptotic structure, stable nonlocal estimation, and finite-radius learning in reliable stochastic inference.

---


### 474. [VGGM-Nexus: Unified Visual Geometry-Grounded Model](https://arxiv.org/abs/2612.22103)

**<font color=#1a73e8>作者：</font>** Chen Zhao, Edgar Sucar, Zihang Lai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual geometry-grounded transformers provide a powerful foundation for spatial perception by reconstructing 3D scenes in a feed-forward manner. However, most existing approaches target static scenes and cannot be applied to dynamic reconstruction. Recent extensions include dynamic scenes but remain computationally inefficient for point tracking or dense high-resolution reconstruction. To address these gaps, we introduce VGGM-Nexus, an efficient and unified visual geometry-grounded model. VGGM-Nexus builds upon a new query-based paradigm that predicts a patch of 3D points from a root query at a specified target time. To achieve this, we introduce a sparse-to-dense prediction head that enables efficient prediction through two mechanisms: point-to-patch expansion, which progressively upsamples sparse queries into a dense point field; and target attention, which retrieves time-specific evidence from the selected observation. Using only public datasets, VGGM-Nexus achieves leading accuracy and computational efficiency while remaining competitive with task-specific methods, as demonstrated by extensive experiments on 3D point tracking, camera pose estimation, multi-view reconstruction, and depth estimation.

---


### 475. [SEE-Attn: Simple, Effective, and Efficient Attention for MiniMax-H3 Video Generation](https://arxiv.org/abs/2612.22110)

**<font color=#1a73e8>作者：</font>** Yunfeng Wu, Liwei Xu, Jun Sun 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video diffusion models (VDMs) have achieved remarkable progress in generating high-quality videos, but the quadratic cost of attention over long spatiotemporal sequences limits inference efficiency. Sparse attention methods reduce this cost by skipping less important interactions; yet, their efficient implementations often rely on specialized kernels that require adaptation across hardware backends. To address these challenges, we propose in this paper an attention mechanism termed SEE-Attn. At the core of SEE-Attn lies a dedicated linear and sparse attention mechanism that can be implemented using only regular matrix operations and the standard attention interface. Specifically, we introduce a power-enhanced feature mapping for the linear attention branch, which, according to our theoretical analysis, increases the relative contribution of stronger positive feature interactions to query-key similarity. Moreover, we retain sparse within-window interactions to compute exact attention in important local spatiotemporal regions. Since different attention heads exhibit different spatial and temporal sensitivities based on our observation, we assign them to spatial and temporal groups, each with a tailored window partitioning strategy. To mitigate grid artifacts, we further design a block-wise window shift schedule for the temporal heads that diversifies cross-window interactions while keeping the implementation simple without relying on backend-specific kernel optimization. Experiments demonstrate that SEE-Attn outperforms recent state-of-the-art methods in overall generation quality and achieves the lowest single-block latency on various hardware backends including NVIDIA A100 GPUs and Ascend 910B3 NPUs. Codes will be available.

---


### 476. [Forgetting-Resistant Few-Shot Adaptation in Medical Imaging via Localized Plasticity in Kolmogorov-Arnold Networks](https://arxiv.org/abs/2612.22116)

**<font color=#1a73e8>作者：</font>** Shivam Zample, Abhishek Singh Sambyal, Deepti R Bathula  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Few-shot learning is attractive for medical image classification, where annotations for rare conditions are scarce. Clinical deployment, however, demands stability as well as plasticity: adapting to a new diagnostic task must not silently degrade performance on already-validated ones. We argue that a major source of catastrophic forgetting in gradient-based meta-learning is structural: the globally coupled weights of MLP adaptation layers cause every task update to perturb the entire parameter space. We propose the Kolmogorov-Arnold Meta Learner (KAML), which replaces the linear transformations in the metric learner and task-specific classifier with KAN layers. Because KANs parameterize each connection as locally supported B-splines, coefficient updates have functionally localized influence, giving an architectural bias toward interference-resistant adaptation. On MedMNIST and Messidor-2, KAML improves few-shot accuracy over its MLP counterpart at moderate overhead (5-12% memory, 22-40% adaptation time), and under sequential adaptation it reduces, sometimes reverses, source-task forgetting across narrow-to-moderate domain shifts. It remains competitive with elastic weight consolidation (EWC), which explicitly penalizes changes to parameters deemed important for previous tasks, while incurring lower end-to-end cost. Update heatmaps and spline visualizations on these benchmarks show that KAN coefficient updates are sparse and localized when the required adaptation is small. Under extreme cross-modality shift (fundus to OCT), however, this locality no longer holds: adapting to the target demands large coefficient movements, and KAML forgets the source more than the baselines.

---


### 477. [Measuring Stablecoin Activity Under Hybrid Accounts: Classification, Counting Granularity, and Out-of-Time Stability on Ethereum](https://arxiv.org/abs/2612.22128)

**<font color=#1a73e8>作者：</font>** Zhang Sheng, Benrui Chen, Shengrong Zhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> On-chain analytics routinely use bytecode presence to separate Ethereum wallets from smart contracts. Ethereum's Pectra upgrade (EIP-7702) lets private-key wallets attach delegation bytecode, placing the same address on opposite sides across rules. Yet a measurement gap remains: how classification and counting granularity jointly reshape identical stablecoin transfers--and whether common safeguards (transaction weighting, small-value filtering, volume weighting, or net-total tracking) hold out of time and downstream--has not been systematically tested. To close this gap, we reconstruct event-time states across 598 stratified mainnet blocks (91,859 eligible USDT, USDC, and DAI logs; 91,550 both-endpoint classifiable), run a pre-registered eight-week out-of-time validation, and audit six downstream products. In the 294-block formal sample, changing delegated-wallet attribution flips USDT's contract-side log share from 55.94% to 36.34%, while the share of transactions with at least one contract-side log (tx-any) stays below one-third under both rules. Out of time, no common safeguard holds universally: filtering below 1 USDT leaves a 9.51 percentage-point (pp) log-level gap that widens to 11.22 pp under within-transaction equal weighting; reclassified logs represent 34.67% of classifiable USDC volume; and +80 net wallet-to-contract logs mask 2,072 entries or exits. Downstream exposure varies by field and denominator: one monthly query selects identical records, whereas removing two delegated addresses over fixed hourly PYUSD query logs cuts recomputed gross inflow by 62.74% and net outflow magnitude by nearly 90%. These findings delineate when hybrid-account ambiguity alters versus preserves stablecoin metrics, yielding a four-dimensional audit framework--observation timepoint, delegation attribution, counting granularity, and denominator and value tail--for auditable measurement.

---


### 478. [GaLaDrive: An Efficient World-Action Model in Semantic Gaussian Latent Space](https://arxiv.org/abs/2612.22137)

**<font color=#1a73e8>作者：</font>** Sibing Yang, Haoang Lu, Zhenye Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World-action models (WAMs) support predictive planning for autonomous driving by jointly learning future world states and driving actions. Most existing WAMs build on video generation models, which must capture both scene dynamics and visual appearance. These methods typically rely on large pretrained video generation models, resulting in high parameter counts and inference costs. We therefore ask whether a compact 3D semantic scene representation can provide more direct information about world dynamics for planning, without making visual appearance the prediction target. We propose GaLaDrive, an efficient WAM that models world dynamics in semantic Gaussian latent space. GaLaDrive first fuses multi-view camera observations into a unified 3D semantic Gaussian scene. An autoencoder then compresses this scene into a compact latent representation. A Mixture-of-Transformers architecture connects world and action experts through world-to-action attention. With 421M online parameters, GaLaDrive achieves 90.0 and 36.7 EPDMS on NAVSIM v2 Navtest and Navhard, respectively. These results show that compact semantic Gaussian latents can provide useful predictive information for driving, offering a lightweight and efficient alternative to video-based world-action modeling.

---


### 479. [Enhancement of Physical Models with Rashomon-Set-Controlled Deep Learning for Robust Inference and Extrapolation](https://arxiv.org/abs/2612.22138)

**<font color=#1a73e8>作者：</font>** Kai-Hendrik Cohrs, Gherardo Varando, Christian Reimers 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physical models offer interpretability and principled extrapolation but are often incomplete. Hybrid models augment a physical component with a flexible data-driven one, yet suffer from equifinality: many distinct decompositions fit the data near-optimally, leading to unstable parameter inference and unreliable extrapolation. We formalize this through the geometry of Rashomon sets over physical parameters and, viewing regularization as a restriction of the auxiliary hypothesis class, prove that the induced Rashomon sets vary upper semi-continuously with the strength of that restriction. This stability justifies seeking the weakest regularization that achieves a prescribed resolution in parameter space, which we realize with a minimal continuation algorithm that requires no tuning against predictive loss. To study equifinality systematically, we introduce a benchmark of 54 semi-parametric problems with scalar physical parameters, spanning additive and multiplicative composition and evaluated across noise levels and sample sizes (486 configurations), with matched extrapolation splits and paired, significance-tested baselines. Across it, hybrid modeling improves physical-parameter recovery and out-of-distribution prediction but not in-distribution accuracy: the operative benefit is robustness and extrapolation, not predictive fit.

---


### 480. [GPU-Accelerated Differentiable Wake Modeling and Reinforcement Learning-Guided Multi-Objective Layout Optimization for Floating Offshore Wind Farms](https://arxiv.org/abs/2612.22140)

**<font color=#1a73e8>作者：</font>** Guodan Dong, Jianhua Qin, Chang Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Planning floating offshore wind farms requires jointly optimizing annual energy production, balance of system (BoS) cost, and damage equivalent load (DEL) under mooring and site constraints. However, existing wake solvers are CPU-bound without differentiable floating coupling, discrete cable routing blocks gradients, and evolutionary algorithms converge slowly in high dimensions. This study develops a GPU-accelerated differentiable floating wake library (\texttt{WakeX}) and a reinforcement learning-guided hybrid multi-objective optimizer (RL-WakeX). \texttt{WakeX} unifies steady analytical and dynamic wake models with quasi-static surge, sway, and pitch equilibrium across 5, 15, and 22~MW turbines. RL-WakeX adaptively coordinates evolutionary search, clearance repair, and projected Adam refinement using exact GPU minimum spanning tree routing, a smooth cable model, and a monotonic Palmgren--Miner DEL model. \texttt{WakeX} matches FLORIS and PyWake at a $95.7\times$ CPU speedup over FLORIS, delivers $35.1\times$ forward and $33.9\times$ gradient GPU speedup at 100 turbines (RTX~5090D), and outperforms IEA Wind Task~37 baselines. Across 16 to 100 IEA~15~MW turbines (0.24 to 1.5~GW) and a nonconvex 36-direction site, RL-WakeX raises 3D hypervolume by $23.4\%$ to $40.9\%$ over NSGA-II (100 turbines in $67.8~\mathrm{s}$) and yields $2.5\times$ to $5.4\times$ denser, $50\%$ to $74\%$ more uniform fronts than Multi-Start Adam. Upscaling from 15 to 22~MW cuts BoS cost by $28.5\%$ and DEL by $4.0\%$ at comparable levelized cost of energy. This framework enables minute-scale deep-water siting, wake-model uncertainty screening, and future layout and control co-design.

---


### 481. [LoCUS: Causally Localizing Concepts in the Weights of Vision Encoders](https://arxiv.org/abs/2612.22145)

**<font color=#1a73e8>作者：</font>** Francesco Gentile, Francesco Tonini, Massimiliano Mancini 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Concept localization aims to identify where a vision encoder implements a target concept, enabling mechanistic understanding and targeted interventions. Existing methods attribute the concept to predefined units, such as neurons or attention heads, but under superposition these units contribute to multiple concepts, so editing them entirely risks interfering with unrelated computations. To overcome this, we propose LoCUS (Locating Concepts Under Superposition), which lets the concept itself guide localization within the weights of a frozen encoder. From unpaired images with and without the concept, LoCUS learns a concept component: a sparse set of low-rank slices of existing weight matrices whose removal suppresses the target concept while preserving unrelated representations. Crucially, the component captures existing computation rather than introducing a new signal to suppress the concept. On toy models, LoCUS recovers ground-truth concept components with median cosine similarity above 0.96, while on a ViT with a LoRA-injected concept, it selects only injected matrices among more than 500 candidates. In CLIP, SigLIP, and DINOv2, removing the localized components improves worst-group accuracy on Waterbirds by up to 34.9 points and more than doubles unsafe-to-safe retrieval on ViSU, outperforming prior localization methods.

---


### 482. [Living Beneath the Cloud: Community Accountability and Political Transitions Around a State-Owned Data Center in Bangladesh](https://arxiv.org/abs/2612.22196)

**<font color=#1a73e8>作者：</font>** ATM Mizanur Rahman, Syed Ishtiaque Ahmed, Sharifa Sultana  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Governments promote data centers as a means of national development, yet their construction and operation can reshape the livelihoods and environments of local communities. Understanding such development requires examining whether its promises translate into improvements in residents' lives and who remains accountable to these communities when governments change. To examine this, we conducted a four-month ethnographic study of the state-owned National Data Center in Kaliakoir, Bangladesh. We found that promises of jobs and better living conditions encouraged residents to give up their land. As development progressed, residents described lost livelihoods, temporary employment, rising living costs, loss of green spaces, and difficulties accessing water and electricity. Although two political transitions changed development narratives and priorities, residents' concerns remained unresolved. Drawing on these findings and the Local-Impact Audit Framework, we propose a Community-Accountable Infrastructure Lifecycle Framework to support community participation, protect local livelihoods and resources, and maintain institutional accountability throughout infrastructure development and across political transitions.

---


### 483. [STREAM: Sentiment-Enhanced Dynamic Policy Optimization for Multimodal Early Depression Detection in Social Media Streams](https://arxiv.org/abs/2612.22203)

**<font color=#1a73e8>作者：</font>** Yixin Sun, Bichen Wang, Yufei Hou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal early depression detection (MEDD) from social media streams aims to identify depressed users as early as possible by chronologically observing their posted videos. Unlike static video-level depression detection, MEDD requires models to handle noisy longitudinal multimodal signals and dynamically decide whether to issue an alert or wait for further evidence. Existing methods usually rely on simple feature concatenation and timestep-wise supervised classification, leading to weak temporal user representations and myopic stopping decisions. In this paper, we propose STREAM, a Sentiment-enhanced Temporal Reinforcement learning framework for EArly Multimodal depression detection. STREAM first constructs a robust user-level representation via Emotion-Guided Cross-Attention, User-level Contrastive Learning, and a Causal and Early Bias Mask, which jointly enhance depression-related affective cues while reducing daily fluctuations. It then formulates MEDD as a sequential decision-making problem and employs Group Relative Policy Optimization to learn an explicit stopping policy that balances accuracy and earliness. Extensive experiments demonstrate that STREAM achieves the best accuracy-earliness trade-off among the compared methods. Attribution and psychiatrist analyses provide exploratory evidence that STREAM attends to meaningful early-stage depression behavioral cues.

---


### 484. [Systematic lumbar vertebral trabecula assessment: micro photon-counting CT vs. clinical CT](https://arxiv.org/abs/2612.22205)

**<font color=#1a73e8>作者：</font>** Xinyu Song, Ping Wang, Ruipeng Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Purpose To quantify the gaps between clinical CT and photon-counting CT (PCCT) in lumbar vertebrae CT, and to identify candidate bridge metrics that explain these gaps and could calibrate clinically feasible CT. Materials and methods Ten ex vivo upper lumbar vertebrae from the LumbarSR dataset were imaged with micro PCCT at 52.53, 105.06, and 210.12 $\mu$m, with virtual monoenergetic images (VMI) from 10 to 80 keV, and with clinical CT at 500 and 1000 $\mu$m. The 52.53 $\mu$m micro PCCT images served as the high-resolution reference (HRR). Four slices per vertebra were analyzed in a common ROI using trabecular morphometry, local structural descriptors, image quality metrics, and visual scoring. Results Primary trabecular morphometric metrics differed across modalities (all p < 0.001). Relative to HRR, apparent trabecular thickness (this http URL) differences widened from 27.1% at 105.06 $\mu$m micro PCCT to 176.3% (500 $\mu$m) and 200.0% (1000 $\mu$m) clinical CT, while trabecular number (Tb.N) differences widened from 17.1% to 64.2% and 65.6%. The 210.12 $\mu$m micro PCCT lay between these ranges. Structural similarity decreased from 0.904 (SSIM) at 105.06 $\mu$m micro PCCT to 0.336 to 0.343 for clinical CT. Among VMI reconstructions, 40 keV showed the closest fidelity to HRR (SSIM 0.865). Candidate image quality bridge metrics, including local bone contrast variation, skeleton branch count, SSIM, gradient sharpness, and Tb.N, tracked the resolution dependent trabecular gaps across modalities. Conclusion Spatial resolution strongly determines apparent trabecular size, number, and structural continuity, and clinical CT retains substantial residual gaps despite spatial alignment and common ROI correction. Candidate image quality bridge metrics may enable calibration of clinically feasible CT for quantitative assessment of vertebral bone quality.

---


### 485. [From Fitting to Sampling: Fast and Controllable Generative Gaussian Representations for Sparse Cardiac MRI](https://arxiv.org/abs/2612.22206)

**<font color=#1a73e8>作者：</font>** Niklas Bubeck, Nil Stolt-Anso, Daniel Rueckert  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Routine cardiac magnetic resonance (CMR) imaging acquires thick two-dimensional slices separated by large gaps. This leaves the anatomy between imaging planes unobserved, making volumetric reconstruction ill-posed. Continuous representations offer acquisition-aware reconstruction, but conventional implicit and explicit methods require subject-specific optimization and rely on their inductive biases to interpolate missing anatomy. We propose to amortize this inverse problem across a population by learning a conditional flow-matching model that generates continuous anisotropic 3D Gaussian representations directly from sparse CMR slices. With alternating short-axis slices withheld, our method generates a compact continuous representation in $0.27$s, approximately $63\times$ faster than per-subject Gaussian fitting and $144\times$ faster than SIREN, while improving withheld-slice PSNR by $1.28$dB over the strongest baseline. The advantage increases with input sparsity. By varying the training-time balance between parameter-space flow matching and image-space photometric supervision, we investigate the resulting trade-off between distortion, perceptual quality, and predictive variability. Our findings distinguish the role of photometric supervision in improving conditioning from its role in contracting sample variability, motivating a perception-distortion interpretation.

---


### 486. [Neural Networks Trained with Gradient Descent Provably Learn Brittle Classifiers on Natural Image Datasets](https://arxiv.org/abs/2612.22210)

**<font color=#1a73e8>作者：</font>** Eitan Rabinovich, Yair Weiss  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Why do modern architectures trained on natural image datasets learn classifiers that are highly susceptible to small perturbations of the input? In this paper we show that the answer may rely on the interaction between the dynamics of randomly initialized gradient descent and the statistics of natural images. We leverage well-known properties of natural images which imply that natural image datasets approximately lie on a low dimensional linear subspace of the input and we prove that for such training sets and for any architecture whose first layer is linear, gradient-based learning starting from random weights will learn a brittle classifier: for any input image, the output of the network can be changed significantly by making a small perturbation which lies outside the subspace. We prove a similar result for convolutional neural networks and visual transformers of any depth when patches of the input lie in a subspace. Experiments with real image data and pretrained classifiers (e.g. CLIP, ViT16) show that our theory also predicts the behavior of commonly used neural network architectures when the data only approximately lies in a subspace.

---


### 487. [FedPDS: Dual-Path Personalized Federated Learning Under Dynamic Class-Proportion Shift](https://arxiv.org/abs/2612.22223)

**<font color=#1a73e8>作者：</font>** Junhao Xu, Zhengwei Ni, Zhengguo Sheng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In personalized federated learning with intermittent client participation, dynamic class proportion shift affects current predictions and changes class contributions to shared backbone gradients. We propose FedPDS (Federated Proportion-Guided Dual-Path Supervision) for federated classification with changing class proportions and approximately stable class-conditional distributions. Built on a shared backbone and private classification heads, FedPDS combines shared semantic prototype construction with local class-frequency-guided semantic transfer. Progressive federated prototype geometric debiasing (P-FGD) constructs shared semantic prototypes through fast-slow prototype fusion, progressive correction along the common mean direction, and reliability control. Fisher Hellinger Semantic Transfer (FHST) combines smoothed class frequencies from the current round with these prototypes to construct teacher distributions over non-target classes. It supervises private heads by minimizing a weighted sum of squared differences between the square roots of teacher and student probabilities. The shared backbone receives prototype-based discriminative supervision, with an additional margin regulated by the currently measured class-frequency change and self-normalized feature residuals. The two paths share semantic prototypes, with additional gradients applied separately to the backbone and private heads. Cross entropy jointly trains both components. We evaluate personalized accuracy over predefined round windows under four controlled class-proportion drift scenarios on CIFAR-10, CINIC-10, and UCI Human Activity Recognition (HAR). The results support the effectiveness of FedPDS across the evaluated datasets and controlled drift scenarios.

---


### 488. [Confounder-Free Visual Grounding by Attributing Object Consequents Rather than Class Logits](https://arxiv.org/abs/2612.22226)

**<font color=#1a73e8>作者：</font>** Manuel Welte, Andreas Lutz, Farnoush Rezaei Jafari 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Identifying the pixel-level visual features that define a class without spatial annotations remains a critical challenge. While explainability-based methods can derive heatmaps from image-level class predictions, these heatmaps often conflate genuine object features with spurious or contextual confounders exploited by the model. To overcome this conflation, we leverage an intuitive logical premise: the image class systematically entails a corresponding visual object - i.e., class implies object - whereas confounders co-occur only contingently. We propose to (1) search for a latent subspace and readout function that isolate the object by enforcing this antecedent-consequent relation across the available data, and (2) attribute the object consequent rather than the class logits - something we achieve robustly via Layer-wise Relevance Propagation (LRP). Our framework, termed Consequent-LRP, produces visual groundings purified of confounding patterns. Our approach outperforms competitors both qualitatively and in Relevance Rank Accuracy across all considered datasets and architectures. Furthermore, we show that our method's unique confounder-suppression capabilities can transfer to the task of full-extent object localization and serve as a reliable class-grounding reference for auditing ML models with minimal supervision.

---


### 489. [GeoPilot: Pretrained Geometry Transformers as Endpoint Predictors for Iterative 3D Reconstruction](https://arxiv.org/abs/2612.22227)

**<font color=#1a73e8>作者：</font>** Qianliang Wu, Yaqing Ding, Guangwei Gao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pretrained geometry transformers learn strong geometric priors for estimating camera poses and scene geometry from multiple images in a single forward pass. Can these same priors guide iterative refinement of the reconstruction? We introduce \textbf{GeoPilot}, which turns a frozen geometry transformer into a camera pose endpoint predictor. At each iteration, we use the current poses to transform local point maps into a common coordinate frame. We encode the resulting 3D coordinates as additional rotations in the positional encoding of cross-view attention. Given the images and this geometric feedback, the transformer predicts target poses. A separate sampler updates the current poses using these predictions. We analyze how geometric feedback and successive endpoint predictions affect pose refinement. We evaluate GeoPilot on camera pose estimation and multi-view reconstruction across multiple benchmarks. We test how Pi3 responds to changes in the input geometry and where to apply feedback in Pi3 and VGGT. With Pi3, we compare seven deterministic and stochastic samplers on uniform and nonuniform time grids and vary the number of predictor calls. Our experiments show that different sampling trajectories can lead to different endpoint predictions, even with the same input images and pretrained weights. These findings suggest that pretrained geometry transformers can serve as endpoint predictors for iterative reconstruction without additional training.

---


### 490. [AutoMorph-Wide Technical Report: See Wider and Earlier in Ultra-Widefield Retinal Image Analysis](https://arxiv.org/abs/2612.22231)

**<font color=#1a73e8>作者：</font>** Yiqun Lin, Rim Kyung Hong, Yangxu Tao 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Quantitative analysis of retinal morphology is well established for conventional 30°-45° colour fundus photography (CFP). Ultra-widefield (UWF) retinal imaging expands the field of view to roughly 200°, but downscaling higher native resolutions, distinct colour characteristics, longer vessel trees, and peripheral framing limit the direct transfer of CFP pipelines. AutoMorph-Wide is an automated AI pipeline developed for UWF retinal image analysis. From raw UWF images, it performs preprocessing, quality grading, retinal vessel and optic-disc segmentation, artery and vein identification, and extraction of 12 vascular feature families (7 core, 5 optional) across full-image, central, mid-, and far-peripheral regions. In internal cross-validation, the pipeline achieves a vessel Dice of 0.865 and an optic-disc Dice of 0.926. Evaluated out of the box on the public Zeiss CLARUS dataset (PUWF-AV), it reaches a vessel Dice of 0.799 (0.921 with 2-px tolerance), artery/vein Dice scores of 0.761 and 0.778, and 95.4% gated artery/vein accuracy on detected vessels. Independent re-runs yield >99.99% pixel agreement on vessel and artery/vein outputs; on identical masks, fractal-dimension and central-calibre calculations match AutoMorph to floating-point precision. In large-scale repeatability testing across 37,130 unique eyes, 252 vascular features showed good-to-excellent agreement (primary same-day good-good, n=10,135: median ICC 0.783, IQR 0.727-0.835; strictly centred, n=7,403: 0.806; regional vessel density 0.856-0.889; whole-image tortuosity 0.916), remaining consistent across 8--30~day visits (n=2,315: median ICC 0.759) and same-capture RG-RGB exports (n=6,361: median ICC 0.843).

---


### 491. [Causal Prediction of Time to Sleep Onset from a Four-Channel Consumer EEG Headband](https://arxiv.org/abs/2612.22246)

**<font color=#1a73e8>作者：</font>** Volodymyr Sokhatskyi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Track 3 of the EEG/EMG Foundation Challenge 2026 is about predicting when a person falls asleep. A four-channel consumer EEG headband streams the recording in 5-s windows; after each one, using only the past, a prediction is due of the time left until the first N2 epoch. The score, a binned, weighted mean absolute error (W-bMAE), puts 53% of its weight on the last 40 s before onset. This entry pools 24 small causal networks (GRUs and causal transformers over hand-crafted features and learned window encoders) and reports the time that minimises the expected metric under the pooled posterior. It placed second on the sealed test set with 31.59 s, level with the winner; the organisers' audit confirmed both. Midway through the challenge the sealed recordings lost their opening minutes, so a seeded ablation runs on cross-validation streams cut the same way. Training on streams that start at random points is worth 13.9 s to one network, more than any architecture change; models trained on uncut streams fell to the score of a constant on cut ones. The decision rule is worth 20 s over the posterior median, and plain MAE regression scores worse than a constant. Several training changes that improved every network made the pool worse by making the networks alike. Perturbation tests show that the networks rely on the ear electrodes and read the balance between frequency bands.

---


### 492. [Survival Is Not Enough: Trigger-Specific Federated Watermarking under Robust Aggregation](https://arxiv.org/abs/2612.22252)

**<font color=#1a73e8>作者：</font>** Qingyi Zhu, Hao He, Wei Wan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Black-box model provenance is crucial for auditing participant contributions and protecting intellectual property in federated learning (FL). Existing FL watermarking schemes emphasize survival under server aggregation but overlook trigger specificity, allowing nearby perturbations to produce ambiguous provenance evidence. Credible provenance therefore requires evidence that persists after aggregation and remains sharply concentrated around the legitimate secret trigger. We propose FedSTAR (Federated Specific Trigger Activation with Aggregation Robustness), which jointly targets both requirements without modifying the server protocol. FedSTAR fixes a private perturbation, suppresses target responses to sampled neighboring perturbations through an exact-response-weighted specificity objective, and uses a parallel clean reference to limit orthogonal deviations and layer-wise update magnitudes. Extensive experiments on three image benchmarks show that FedSTAR maintains average watermark success rates (WSRs) of at least 96.7\% across seven representative robust aggregation rules while limiting conditional near-trigger activation at $r=0.10$ to at most 4.27\% under FedAvg. These results confirm that aggregation survivability and trigger specificity are complementary pillars for credible black-box model provenance in federated learning.

---


### 493. [A Model-Agnostic Randomized Learning Framework based on Random Model Ensemble](https://arxiv.org/abs/2612.22256)

**<font color=#1a73e8>作者：</font>** Yiting Cao, Chao Lan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Randomized machine learning algorithms have been studied for different hypothesis classes. In this paper, we propose a model-agnostic randomized learning framework based on random model ensemble (RME). Unlike most ML techniques that learn an optimal model from a given hypothesis class, RME randomly samples models from the class and learns their optimal linear ensemble. Our main argument is that the ensemble optimization is often cheaper than individual model optimization, primarily because the former is always cast as a linear least squares problem whose cost has limited dependence on model complexity. Our theoretical analysis shows that the RME empirical error can decay polynomially in the number of sampled models. Experimental results demonstrate the efficiency of the proposed framework.

---


### 494. [Bayesian Variational Deep Learning with Stochastic Perturbations and Langevin Expectation Maximization for Unsupervised Image-Quality Enhancement](https://arxiv.org/abs/2612.22266)

**<font color=#1a73e8>作者：</font>** Vatsala Sharma, Suyash P. Awate  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unsupervised learning of deep neural networks (DNNs) for image-quality enhancement can overcome real-world challenges related to the dearth of high-quality training images in many clinical applications. Typical DNNs for weakly-supervised/unsupervised image restoration make strong assumptions that are often infeasible or undesirable in clinical scenarios, e.g., they (a) demand multiple acquired degraded instances per scene, (b) simulate degraded instances using simplistic degradation models, e.g., assuming independent identically-distributed noise per pixel/voxel, (c) demand pre-training large diffusion models on large sets of high-quality images, or (d) ignore estimating uncertainty in their outputs. We propose a brand-new Bayesian DNN learning framework for unsupervised image-quality enhancement incorporating (i) variational/distribution modeling in latent space, (ii) a novel Monte-Carlo expectation maximization of DNN parameters using Langevin sampling in latent space, (iii) a novel statistical framework for low-density sampling to produce stochastic perturbations at multiple stages within the DNN architecture, for regularization and data-driven automatic generation of realistic degraded instances, and (iv) a novel modified Langevin sampler for practically stable low-density sampling. We leverage our Bayesian learning framework for unsupervised image-quality enhancement of images exhibiting spatially-correlated degradations; specifically, for improving the quality of (reconstructed) images resulting from lower doses in X-ray computed tomography, lower doses in positron-emission tomography, and undersampling and noise in magnetic resonance imaging. Results on multiple publicly available datasets demonstrate the benefits of our DNN framework, over several existing methods, on in-distribution and out-of-distribution images.

---


### 495. [Acceptance Bands for Evaluation and Reward Modeling in Legal Drafting](https://arxiv.org/abs/2612.22272)

**<font color=#1a73e8>作者：</font>** Scott C. Worland, Matt Neary, Anthony Alers  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> An attorney's delivered work product is one of several ways to serve a client's objectives. Attorneys use the circumstances of a matter and their judgment to choose among competing negotiation priorities. An artificial intelligence (AI) system that learns only to reproduce one delivered markup can therefore treat other appropriate choices as errors. We develop an acceptance-band framework for evaluating these alternatives and estimating reward signals from live legal work. A Bayesian model estimates recurring patterns in attorney decisions, recorded context, and variation between reviews. We represent its estimated range of acceptable decisions on two axes. Recall measures coverage of contextually supported interventions, and precision measures their selectivity. Their tradeoff describes the acceptance frontier within these coordinates. The coordinates summarize drafting decisions rather than rank the value of deals delivered to clients. In a case study of venture financing work, we reserved each matter's revisions in turn, estimated the model from the other matters, and tested its predictions against the reserved revisions. The model predicted where attorneys would make changes and assigned most delivered markups to the estimated band. It distinguished those markups from the received counterparty drafts and random-edit comparisons. This framework supports constructing reward signals for reinforcement learning. Training and continually updating a drafting system with those signals remain for future research.

---


### 496. [Tight VC-Dimension Bounds for Delta Linear Attention](https://arxiv.org/abs/2612.22274)

**<font color=#1a73e8>作者：</font>** Ye Su, Yong Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We establish matching VC-dimension bounds for delta linear attention using affine projections and gates, with residual connections and without normalization or feed-forward sublayers. Let positive integers $L,T,d,r$ denote depth, sequence length, width, and head dimension, respectively, with $r\mid d$, and let $W$ be the total trainable parameter count. The class obtained by thresholding an affine readout at the final position has VC dimension \[ \Theta\left( WL\log\left(2+\frac TL\right) \right), \] with absolute constants for every admissible width and head dimension, including scalar width. Compared with the COLT 2026 bound $O(WL\log(TW))$ for hard-attention Transformers with ReLU feed-forward layers \citep{yang2026tight}, our tight bounds differ only by logarithmic factors. The upper bound retains the sharp $T/L$ dependence by tracking causal polynomial-degree growth. The main lower-bound challenge is to exploit depth and sequence reuse without reserving separate control coordinates for individual layers. Interpolation and scale separation enable code storage and recurrent polynomial decoding within the available width, including a single coordinate. In particular, the capacity is $\Theta(WL)$ for $T\le L$, revealing a contribution of depth beyond parameter count even at $T=1$.

---


### 497. [PMD: Plan Memory Diffuser for Preference Offline Planning](https://arxiv.org/abs/2612.22278)

**<font color=#1a73e8>作者：</font>** Yao Zhang, Xingyue Li, Jing Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Diffusion-based planners model complete state-action trajectories as a diffusion process and generate long-horizon plans through iterative denoising, offering a natural substrate for preference-aligned offline decision making. Existing methods typically embed preference information during training or conditional generation. As a result, adapting a planner to new preference objectives requires retraining. Unconstrained preference guidance can push generated trajectories outside the support of the offline dataset, leading to degraded task performance. We propose Plan Memory Diffuser (PMD), which moves preference alignment from training time to inference time by injecting gradient guidance into the reverse denoising process of a frozen pretrained planner. PMD comprises two plug-and-play components: Dynamic Memory Guidance (DMG), which retrieves high-quality historical trajectories from an online-updated memory bank and constructs a memory gradient that keeps candidate trajectories within the data-supported region, and Preference Diffusion Planning (PDP), which steers sampling toward preferred behaviors through gradients of a preference reward model learned from rule-derived pairwise comparisons. On three mainstream benchmarks, HalfCheetah, Walker2d, and Maze2D, PMD achieves the highest average Normalized Score and Preference Score among the compared methods, demonstrating that trajectory-level preference alignment and task performance can be jointly attained without retraining the trajectory generator.

---


### 498. [Bridging the Reachability-Completion Gap in Active UAV Vision-Language Navigation: A Benchmark and Framework](https://arxiv.org/abs/2612.22279)

**<font color=#1a73e8>作者：</font>** Lin Zhao, Xiangxian Li, Yang Gu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Vision-Language Navigation (VLN) is progressing toward instruction-driven UAV agents for autonomous inspection. Prevailing benchmarks focus on destination arrival, neglecting whether agents acquire task-valid visual evidence after arrival. We formalize this discrepancy as the reachability-completion gap, wherein navigation success does not entail embodied completion. To study this gap, we introduce AirInspect, a benchmark built on the Landmark-Target-Evidence (L-T-E) protocol that separately evaluates semantic navigation, viewpoint refinement, and evidence acquisition. We further present ActUAV, a hierarchical active-perception method that decouples long-range semantic navigation from near-field optimization via event-triggered recovery and deterministic geometric gating. Experiments in simulation show that ActUAV outperforms tested baselines, while AirInspect exposes post-arrival evidence failures (especially in fine-grained inspection) obscured by navigation-centric metrics. These findings underscore the necessity of evaluating embodied visual completion beyond mere arrival.

---


### 499. [CamTrace: Emergent Correspondence in Image-to-3D Generators Reveals the Camera Pose](https://arxiv.org/abs/2612.22282)

**<font color=#1a73e8>作者：</font>** Oscar Breiner, Angela Dai, Ronald Clark  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Voxel-based image-to-3D generators such as TRELLIS produce complete objects in their own coordinate frames, leaving their placement in the input scene unresolved. We show that their cross-attention already encodes the camera pose needed for placement. This pose emerges from attention heads that learn to link generated 3D voxels to their projections in the input image, without explicit correspondence supervision. We introduce CamTrace, a training-free readout that recovers the camera from these emergent 2D-3D correspondences during generation. First, we rank attention heads by how consistently their links agree with a single camera projection. This search is performed once per generator, requires no pose labels, and about 20 images suffice. Second, during generation, we pool correspondences from top-ranking cross-attention heads across flow steps and recover the camera with a PnP-RANSAC-based estimator. This readout works across all five tested voxel-based generators. On the real-world benchmarks SA-3DAO and Aria Digital Twin, CamTrace beats all four external pose estimators on every metric with every tested generator. It reduces rotation error by 11-35% relative to the strongest of them. CamTrace also improves on the trained pose output of SAM 3D, our most interesting comparison. CamTrace requires no rendering and takes 0.5-0.6 s per object on a single CPU thread, making it appropriate for large-scale or on-device applications.

---


### 500. [Task-State-Free Class-Incremental Learning via Structured Core Evolution](https://arxiv.org/abs/2612.22287)

**<font color=#1a73e8>作者：</font>** Jialin Wu, Jian Sun, Jian Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Class-incremental learning (CIL) with pretrained models (PTMs) often mitigates forgetting by retaining auxiliary task-induced state across sessions. Such state may take the form of retrievable prompt collections, subspace memories, or importance statistics. In this paper, we study task-state-free CIL, a stricter setting in which the current model is the only sequence-dependent state carried across sessions. After each session, the learned weight update is added to the current model, and all session-local parameters are discarded. The evolving model must therefore preserve prior knowledge while learning new classes. We address this challenge with SPACE, a structured parameterization of session-wise weight updates. SPACE adapts the model primarily through multiplicative evolution of diagonal coefficients. A sparse set of gradient-guided pairwise couplings complements this evolution with controlled off-diagonal flexibility. Across standard benchmarks, SPACE remains competitive with strong PTM-based CIL methods while retaining no auxiliary task-induced state and training substantially fewer parameters. These results demonstrate that competitive continual adaptation can be sustained by a single evolving model without auxiliary task-induced state.

---


> [!TIP]
> 当前位于：**451-500**（第 10/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-500** | [501-550](./part-11.md) | [551-595](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
