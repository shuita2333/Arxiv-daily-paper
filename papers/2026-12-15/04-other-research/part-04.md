# 📦 其他研究 | 2026年12月15日

> 本类共 **286** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-286](./part-06.md)

---

### 151. [The Space of Fitting Queries for Temporal Data Examples](https://arxiv.org/abs/2612.18254)

**<font color=#1a73e8>作者：</font>** Vladislav Ryzhikov, Frank Wolter, Michael Zakharyaschev  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A query fits a set of positive and negative data examples if it returns all positive examples and none of the negative ones. Fitting queries underpin the query-by-example paradigm, serve as summaries of positive examples, and define the search space for query learning. In this article, we investigate this space for temporal data and temporal conjunctive path queries. We first determine the computational complexity of two fundamental problems: existence, which asks whether any fitting query exists, and verification, which asks whether a given query fits a given set of examples. We then analyse the structure of the fitting space, establishing tight complexity bounds for the existence and verification of (i) most specific (logically strongest), (ii) most general (logically weakest), and (iii) shortest and longest fitting queries. We also determine the complexity of deciding uniqueness of such queries and of counting them. Most of our results are accompanied by optimal algorithms for constructing fitting queries. Finally, we outline a SAT encoding of fitting queries, which offers an alternative way of constructing the required queries using off-the-shelf SAT solvers.

---


### 152. [Micro-Level Inductive Bias Enables Macro-Level Learning of Neural Agent-Based Models](https://arxiv.org/abs/2612.18257)

**<font color=#1a73e8>作者：</font>** Matteo Tusoni, Aldo Glielmo, Andrea Coletta 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent-based models (ABMs) explain macroscopic dynamics through the behavior and interactions of individual agents. Classical ABMs rely on hand-designed behavioral rules; Neural ABMs replace them with flexible neural networks. This flexibility comes at a cost: when only aggregate observations are available, many distinct agent-level behaviors can reproduce the same macroscopic dynamics. To guide the choice among these behaviors, we introduce Micro-to-Macro (M2M), a two-stage framework for learning Neural ABMs from aggregate data. M2M first pretrains the neural behavioral rule on micro-level trajectories simulated by a classical ABM, and then fine-tunes the full model end-to-end on the observed macro-level dynamics. Crucially, the classical ABM does not need to be correctly specified. We show that macro-level calibration alone can under-identify agent behavior and that pretraining provides an inductive bias that selects among macro-compatible solutions. Fine-tuning corrects, to first order, the components of the pretrained policy's error that are observable through the aggregates. We give theoretical guarantees on the accuracy of the learned agent behavior. In our main experiments on Schelling segregation, Chiarella financial markets, and predator--prey models with deliberately misspecified pretraining rules, M2M achieves comparable or better macro-level predictive accuracy while recovering substantially more accurate agent-level behavior than macro-only training. These results show how misspecified classical ABMs can provide a useful inductive bias for learning flexible ABMs from aggregate observations.

---


### 153. [Personalising language embeddings reveals structured individual differences in how humans represent meaning](https://arxiv.org/abs/2612.18258)

**<font color=#1a73e8>作者：</font>** Fabian Schneider, Helen Blank  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> People differ in the meanings they associate with words, but how these differences are organised across concepts remains unclear. Here we tested whether individual semantic judgements reveal stable, generalisable structure and whether personalising language embeddings can capture it. We measured semantic geometries using multiple-arrangement judgements across multiple sessions. Participants' judgements were more similar within and across sessions than to those of other people or embeddings. Adapting embeddings to individuals using ten minutes of behavioural data improved prediction of held-out judgements by approximately 45%, with benefits extending to word pairs and words absent from training. Demographic and experiential characteristics predicted both embedding-human divergence and individual departures from shared semantic structure. Individual departures varied systematically across semantic domains and word properties. These findings show that individual semantic differences contain stable, learnable structure that extends across concepts and is associated with demographic, experiential and word characteristics.

---


### 154. [ProtWorld: An Action-Conditioned World Model of Protein Molecular Dynamics](https://arxiv.org/abs/2612.18259)

**<font color=#1a73e8>作者：</font>** Jeongchan Kim, Hongeun Kim, Jong Chul Ye  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Protein function often relies on transitions between long-lived conformations, known as metastable states, which are costly to capture with molecular dynamics (MD) simulations that advance in femtosecond steps. Existing generative approaches sample equilibrium conformations or emulate MD, but steering them toward a chosen state relies on a specified target structure or on external guidance. We introduce ProtWorld, an action-conditioned protein dynamics world model that predicts future structures at a specified physical time lag. Trained solely on unlabeled MD trajectories, an action lens maps protein structures to discrete codes that capture persistent conformational behavior and generalize to unseen proteins. The code assigned to each future MD frame serves as a hindsight action for training an action policy and an action-conditioned flow-matching generator. Selecting a target code steers a protein toward that state (Task 1), while sampling codes from the learned policy produces coarse trajectories at specified physical times (Task 2). On tetrapeptides, for target codes forecast to be rarely visited, a single call reaches the target in 47.3% of requests versus 31.2% for tuned classifier guidance, with substantially fewer deep atomic overlaps. On held-out protein domains at 450 K, trajectories spanning 500 ns take at most five calls and agree with MD better than MARS in secondary structure and benchmark state populations, and better than chained MDGen in time-resolved unfolding.

---


### 155. [Continual Facial Deepfake Detection Using Relative Representations](https://arxiv.org/abs/2612.18270)

**<font color=#1a73e8>作者：</font>** Gianluca Giuliani, Niccolò Biondi, Andrea Ciamarra 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Facial deepfake detection is increasingly challenged by the rapid emergence of new generative models, whose artifacts may differ substantially from those observed during training. While existing detectors often achieve strong closed-set performance, adapting them to new forgery domains can cause catastrophic forgetting. In this work, we formulate facial image deepfake detection as a dataset-incremental learning problem, where the binary task remains fixed but the fake distribution changes over time, and previous synthetic samples are not stored or replayed. We propose CFD-RR, a Continual Facial Deepfake detection approach based on Relative Representations. CFD-RR keeps the backbone frozen, selects a fixed set of real facial anchors, and represents each image through its similarities to these anchors, enabling lightweight updates in which only a compact classifier is trained across sequential domains. We evaluate CFD-RR on HQFD, a novel facial deepfake benchmark, and on the established CDDB benchmark. Results show that CFD-RR achieves strong final AUC, reduces forgetting, and improves forward transfer compared with representative continual-learning baselines. Code at this https URL.

---


### 156. [Prior Learning for Variational Human Pose Generation](https://arxiv.org/abs/2612.18273)

**<font color=#1a73e8>作者：</font>** Cuong Le, Ioannis Athanasiadis, Pavlo Melnyk 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human motion capture remain a challenge in computer vision due to the complexity of the human body. The body articulation propagates errors between joints and causes implausible poses when encountering occlusions or scene ambiguity. Prior work make use of a prior distribution of valid human poses to constrain the search range of the motion captures, e.g. the standard VPoser with a vanilla variational autoencoder (VAE) architecture. However, the single-modal Gaussian prior in the vanilla VAE is unsuited for the complex human pose distribution, potentially leading to a smoothing effect where the model is encouraged to generate the population-average poses during inference. On the contrary, the distribution of natural human poses is inherently multi-modal, with multiple modes correspond to different types of pose, and the prior should be modeled as such. To this end, we propose the learning of multi-modal latent prior for the VAE, specifically as Mixtures of Gaussian with learnable parameters, to better capture the complexity of the human pose prior distribution. The experiment results show clear advantages of multi-modal prior to single-modal on the large-scale human dataset AMASS, with major improvements on generative and accuracy metrics such as Recall, Precision, FID and reconstruction errors. We further demonstrate the benefit of the learned multi-modal prior on the downstream task of SMPL mesh fitting on the popular Human3.6M dataset, using the 2D human keypoints estimated from monocular view by an off-the-shelf 2D estimator. The 3D poses recovered via our model achieve the highest accuracy, with the improvement in MPJPE-PA up to 15.8% to the closest performing model.

---


### 157. [Version, fragment or shared content? Approximate matching tools judged against five forensic ground truths](https://arxiv.org/abs/2612.18282)

**<font color=#1a73e8>作者：</font>** Tanguy Gernot  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Approximate matching tools are usually ranked as if similarity were a single notion. An examiner asks different questions: is this file a version of that one, does this fragment come from that file, do these documents share content? We measured eleven implementations and configurations of ssdeep, TLSH, sdhash, mrsh-v2, LZJD and FbHash-E on 4,680 originals drawn from govdocs1 and NapierOne, 205,465 generated versions and 1,113,357 pairs, judged by five ground truths: same lineage, direct descent, byte containment, byte resemblance and content containment. Protocol, analysis code and decision criterion were deposited before the dataset was generated. The ranking depends on the question: we found 117 substantial pairwise inversions, all but one between a provenance truth and a byte or content truth, and 96 of the 102 inversions observed on a pilot were reproduced on new files. FbHash-E ranks first for provenance (AUC 0.963) and mrsh-v2 for shared bytes (Spearman 0.815); LZJD and TLSH rank above ssdeep for provenance and below it for bytes. At a false-positive rate of 10^-3 , only mrsh-v2 among the eleven detects small fragments and files embedded in larger ones, while FbHash-E, LZJD and TLSH resist random noise that defeats mrsh-v2 and ssdeep. Every tool misses about half of the office documents that were edited and saved again, and sdhash 4.0, unlike its stable version 3.4, gives its maximum score to 1.2% of the unrelated pairs. A tool should be chosen for the examiner's question, and an evaluation should state which question it answers.

---


### 158. [Solving PDEs on Spaces of Probability Measures: Applications to HJB and Mean Field Game Master Equations](https://arxiv.org/abs/2612.18287)

**<font color=#1a73e8>作者：</font>** Xianjin Yang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We develop a Gaussian process (GP) method for numerically solving time-dependent partial differential equations (PDEs) on spaces of probability measures, with a focus on Hamilton-Jacobi-Bellman (HJB) equations arising in mean field control (MFC) and master equations arising in mean field games (MFGs). These equations are challenging to solve numerically because their value functions are defined on an infinite-dimensional space of probability measures. Some existing approaches reduce them to high-dimensional PDEs by discretizing the state space or representing probability measures through finitely many features. Here, we propose to approximate the value functions at each fixed time by the posterior means of zero-mean GPs defined directly on the space of probability measures for HJB equations and on the space of state-measure pairs for MFG master equations. Rather than using finite-dimensional features to formulate PDEs in feature coordinates, we use them only in the GP covariance kernels to measure the similarity between probability measures. The GPs are conditioned on the solution values at selected collocation points. These values are determined by enforcing the PDEs at the collocation points, which yields a closed system of ordinary differential equations (ODEs). We integrate this system backward in time from the terminal data with standard ODE solvers, so no collocation in time is needed and the time step can be chosen adaptively. The resulting approximations can be evaluated at new states and measures without solving the original equations again. We demonstrate the method on an HJB equation from MFC and on two MFG master equations, one with common noise and one for a displacement-monotone MFG.

---


### 159. [Behind the Façade: Towards Automated Fingerprinting and Identification of TLS Server Libraries](https://arxiv.org/abs/2612.18289)

**<font color=#1a73e8>作者：</font>** Ben Swierzy, Timo Pohl, Marc Ohm 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Transport Layer Security (TLS) is the predominant protocol for ensuring the security of Internet communications. While numerous vulnerabilities are associated with the protocol, the majority of issues is caused by flaws in the implementation of TLS libraries. However, due to the unknown distribution of TLS libraries across the Internet, estimating the number of affected servers is challenging. Existing research in the area of TLS fingerprinting is directed towards application fingerprinting which provides little benefit in estimating TLS server library popularity. To improve the situation, we propose TLSident, an active fingerprinting technique aimed at identifying TLS libraries powering server applications in an opaque box scenario. Backed by methods from specification-guided testing, TLSident derives stable fingerprinting features by comparing the behavior of various configurations and versions of TLS libraries. It achieves a precision of up to 88% on real-world applications. Furthermore, we roughly estimate the current state of deployed TLS server libraries in the real world by using TLSident for scanning web and mail server ports on a large sample of the public IPv4 address space. This showcases the general utility in for expressive impact assessments when new vulnerabilities in TLS server libraries are discovered.

---


### 160. [SurgAnon: Out-of-Body Detection in Robotic Surgical Video via Gated Multi-Prompt Text Fusion with Temporal Modeling](https://arxiv.org/abs/2612.18295)

**<font color=#1a73e8>作者：</font>** Suyash Kumar, S{é}bastien Frey, Ezem Sura Ekmekci 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Out-of-body (OoB) detection identifies frames in which the laparoscopic camera exits the patient. It is a prerequisite for privacypreserving surgical video anonymisation and downstream AI tasks, yet no standardized evaluation protocol exists for the robotic domain under annotation scarcity. We address this gap with three contributions. First, a lightweight timestamp annotation protocol requiring only 15-20 minutes per video, enabling institutions to annotate robotic procedures without per-frame clinical review. Second, a controlled comparative evaluation of 17 da Vinci robotic procedures across 12 procedure types ($\approx$ 24h 26 min; 5 training, 12 test), on which OoBNet, IODA (zero-shot and supervised), and four ablated variants are all evaluated under identical training conditions. Third, GatedTextFusion-LSTM, a strong baseline that fuses SurgVLP visual embeddings with dynamically gated class-specific text prompts and models the sequence with a stateful LSTM, achieving F1 smooth = 0.9849 and AP = 0.9956 on the held-out test set, outperforming OoBNet supervised (F1 smooth = 0.9390, AP = 0.9572) and IODA supervised (F1 smooth = 0.9663, AP = 0.9883) with 24% fewer parameters compared to IODA. Notably, our model yields only 1 missed (false negative) OoB segment across the 12 test videos, and this residual error occurs at an IB$\leftrightarrow$OoB transition frame rather than mid-segment inside an out-of-body scene. A semi-supervised extension via LSTM self-training on 15 pseudo-labelled videos further improves AP to 0.9964, demonstrating that the evaluation protocol enables labelefficient research. On the gynaecological procedure, the model achieves perfect segment-level accuracy (zero FP/FN), addressing the heightened privacy sensitivity of such cases for women's health surgery.

---


### 161. [Harvesting Private Keys at Internet Scale: A Ten Billion Signature Study of Weak Nonces in Digital Signatures](https://arxiv.org/abs/2612.18307)

**<font color=#1a73e8>作者：</font>** Samson Umezulike, Fabian Bäumer, Sebastian Strasda 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Commonly deployed elliptic curve signature schemes require a unique per-signature ephemeral secret, called a nonce, that must remain unpredictable to an attacker. Revealing or reusing a nonce directly exposes the private key, while partially predictable nonces or nonces with fixed bits can enable key recovery from only a few signatures. Standards warn of these dangers and prescribe randomness, deterministic generation from secret values, or a combination of both---but the mathematical constructions do not prevent implementations from reusing nonces or generating predictable ones, and signatures with such nonces remain valid.
We evaluated over 10 billion ECDSA, Schnorr, and EdDSA signatures from seven sources, spanning blockchains and network security protocols. To our knowledge, this is the first study to analyze Schnorr and EdDSA signatures at this scale. Beyond biased nonces, we find cross-key nonce reuse: wherever a single operator signs for many keys in one operation, a shared nonce exposes all of them. In total, we recover 410,566 private keys holding about 6.6 million USD, mostly from 678 Bitcoin Taproot keys whose wallets hold 98% of the funds. Our findings show that silent but exploitable nonce-generation failures persist in active real-world deployments, even for schemes with well-specified nonce-generation procedures.

---


### 162. [Identifiability Limits and Native Signal Preservation inPhysics-Based Pre-Contrast MRI Synthesis](https://arxiv.org/abs/2612.18309)

**<font color=#1a73e8>作者：</font>** San Guang, Ping Zhang, Fang Shen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Estimating a missing pre-contrast magnetic resonance image from a post-contrast observationis an underdetermined inverse problem because native relaxation and contrast-agent uptake jointlyinfluence the measured signal. We derive this ambiguity for an idealized spoiled gradient-echomodel and investigate the sensitivity of intensity-based reconstruction to native this http URL independent simulation sceds generate 300 training phantoms and 1,800 independent testphantoms spanning reference and native-bright conditions, three signal noise levels, and twoactual flip angles. Six point estimators include an identity reference, direct quadratic regression,a fitted brightness-based uptake proxy, a deliberately noisy auxiliary uptake proxy, an oracleusing true synthetic uptake, and a feasible-interval midpoint. We additionally propagate boundedconcentration and signal noise into a feasible pre-contrast intensity interval. At the nominal flipangle and moderate noise, the brightness proxy achieves a mean global absolute error of 0.00303in the native-bright stress condition, yet its signed error in the nonenhancing native-bright regionis -0.03524, compared with -0.00472 in the reference condition. The oracle achieves a globalerror of approximately 0.00124. Feasible-set coverage in the stress condition is 97.66 %, withmean interval width 0.06212 in normalized signal units. These results illustrate why whole-imageerror may conceal regional suppression and why uncertainty width should accompany coverageThe study uses synthetic phantoms and does not establish clinical diagnostic performance orequivalence to acquired pre-contrast MRI.

---


### 163. [ProtoQPM: General, Backbone-Aligned Prototypes for Globally Interpretable Image Classification](https://arxiv.org/abs/2612.18322)

**<font color=#1a73e8>作者：</font>** Robert Zimmermann, Thomas Norrenbrock, Bodo Rosenhahn  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision foundation models, such as the DINO family, are strong feature extractors, yet simple classifiers built on top of them remain hard to interpret. Prototype-based classifiers offer a path to interpretability, but they often lack general prototypes, needing an impractically large number to reach state-of-the-art performance. We present ProtoQPM, a globally interpretable image classifier with general prototypes built on top of strictly frozen backbones. ProtoQPM (i) grounds every prototype in a real training patch; (ii) learns few broadly shared prototypes, enabling global interpretability via contrastive class representations; and (iii) keeps the interpretable adapter aligned with the frozen backbone through similarity conservation. Applied across a variety of vision foundation models on four fine-grained benchmarks and large-scale ImageNet-1k, ProtoQPM reaches accuracy competitive with prior interpretable prototype classifiers while using far fewer, general, fully grounded prototypes that enable global interpretability via class comparison, the first model to unite global interpretability with reasoning by prototype similarity. Relative to the prototype-free sparse decision layer adapter it builds on, ProtoQPM adds real-patch grounding and achieves backbone alignment markedly stronger than that adapter's and than that of the competing prototype classifiers that adapt the representation.

---


### 164. [ColorGUI Technical Report: A Robust Real-Device Mobile GUI Agent Built on Model-Harness Co-Evolution](https://arxiv.org/abs/2612.18323)

**<font color=#1a73e8>作者：</font>** Teng Wang, Qiqiang Lin, Hongjiang Chen 等 22 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Building reliable mobile GUI agents for real-world deployment requires not only strong model capabilities but also continuous adaptation to evolving application environments and execution requirements. We present ColorGUI, a production-oriented mobile GUI agent system built on the co-evolution of the model and Harness. The Harness coordinates knowledge-conditioned planning, stepwise action generation, and asynchronous memory compression, while automated failure-driven knowledge evolution improves task execution through validated standard operating procedures (SOPs) without updating model parameters. To align training and deployment, we establish a Harness-aware data flywheel that collects real-device trajectories across more than 100 applications and continuously adapts training data to model and Harness updates. Our post-training pipeline combines decision-level offline RL, which optimizes the Operator using more than 150K training samples without additional application execution, with online RL, which jointly optimizes the Operator and Compressor through real-device rollouts on about 1.5K verifiable tasks across real applications and trace-grounded mock apps. To assess real-world capabilities and guide system evolution, we construct a user-oriented internal benchmark of 1,000 manually authored tasks across more than 80 applications, with multi-dimensional evaluation and structured failure analysis. Built on a 27B backbone, ColorGUI achieves success rates of 76.7% on our internal benchmark and 86.32% on the GUI-only split of MobileWorld without SOP assistance, outperforming all compared models and agents on both benchmarks. In a separate evaluation on 206 tasks selected through automated failure detection, SOP guidance improves success rate by 4.85 percentage points. Asynchronous dual-screenshot memory compression reduces mean step latency by 28.4%-50.2% over synchronous execution.

---


### 165. [UniVAD: A Unified Framework for Detecting Unseen Anomalies with Visual Test-Time Prompts](https://arxiv.org/abs/2612.18327)

**<font color=#1a73e8>作者：</font>** Guangpin Tao, Tianjia Jiang, Wei Zhu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> General anomaly detection (GAD) aims to detect unseen anomalies with a single model and no further training on the target task. Existing methods make limited use of test-time visual prompts. We propose UniVAD, which supports normal-only, anomalous-only, and contrastive visual prompts. UniVAD consists of two core components: dynamic prototype mapping (DPM) and compact prototype constraint (CPC). DPM constructs dynamic prototypes from prompt embeddings for both local patch and global image tokens, facilitating anomaly classification. CPC enforces separation between normal and anomalous tokens within the same anomaly category, improving the discriminability of latent visual representations. Episodic training uses image labels and pixel masks to supervise prototype-based classification at both levels and improve generalization to unseen tasks. Extensive experiments on \textit{twelve} real-world datasets under various prompt settings show higher mean anomaly detection and localization scores for UniVAD on the main benchmarks.

---


### 166. [SituFit: Reasoning about Relative Object Suitability under Task, State, and Relation Changes](https://arxiv.org/abs/2612.18333)

**<font color=#1a73e8>作者：</font>** Jimin Yun, Jin Hyun Kim, Sungeun Hong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Choosing an object for a task takes more than knowing what it can do. Its state and relations to nearby objects also decide whether it is ready to use. Their importance depends on the task: a dirty cup can water a plant but should not hold drinking water without cleaning. Task-oriented detection benchmarks largely evaluate each task-scene pair in isolation, offering limited support for testing whether judgments shift correctly as conditions change. We introduce VERSO-Bench, which labels 41K candidate-task instances as ready to use, usable but suboptimal, or unsuitable and includes paired task, state, and relation changes. A task change alone alters the most suitable objects in 68.6% of same-scene pairs. Existing models struggle most with usable-but-suboptimal objects, reaching at most 24.3% F1 on unseen tasks. To address this, we propose SituFit, which asks whether a candidate meets the task's essential requirements and whether it is ready to use relative to others. SituFit outperforms the strongest competitors in Macro-F1 on seen (71.3% vs. 62.9%) and unseen tasks (69.7% vs. 59.2%). On usable-but-suboptimal objects in unseen tasks, it raises F1 from 24.3% to 38.8%. Paired evaluations further show that SituFit better captures task-induced changes in object suitability than competing models.

---


### 167. [PERLE : A Rule-Based Interpretable Approach for Detecting Peer Effects](https://arxiv.org/abs/2612.18335)

**<font color=#1a73e8>作者：</font>** Hadhami Elouni, Nathalie Pernelle, C{é}line Rouveirol 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Peer effects -the influence that individuals exert on one another's decisions within a social group -have attracted growing attention across economics, sociology, and computer science. Identifying such effects remains challenging, and one of the most widely used frameworks for this purpose is the linear-in-means model, which assumes that individuals are influenced linearly by the average characteristics and behavior of their peers. In this paper, we propose an alternative perspective grounded in first-order logic rule mining. Given that no existing rule mining method is specifically designed to capture peer effects, we introduce tailored language biases and aggregate social predicates to reveal peer behavior in individual-level rules. We evaluate this approach on two real-world datasets: a microfinance dataset and a survey on medical students' specialty preferences prior to residency position selection. The rule-based approach is compared to the linear-in-means model and other baseline classifiers, in terms of predictive performance and its ability to capture peer effects.

---


### 168. [WorldTriage: Typed Evidence Repair for Multimodal World Models](https://arxiv.org/abs/2612.18338)

**<font color=#1a73e8>作者：</font>** Yupeng Tang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A corrupted multimodal observation can distort a world model's belief and its predicted future. Noise, semantic conflict, delay, and staleness require different responses, and some repairs are unsupported by available evidence. We introduce WorldTriage, a belief-conditioned inference-time repair layer for frozen multimodal world models whose declared scope is local embedding noise and anchored suffix conflict. WorldTriage separates whether to intervene from how to repair. An event head uses the predictive prior and innovation to route local noise to temporal shrinkage; a set-level head localizes a conflicting suffix and routes it to a last-trusted estimator. Corrected evidence is re-filtered before rollout; low-confidence decisions and invalid anchors follow an exact identity path. Under a strictly causal feature protocol and across three independently trained EPIC-KITCHENS-100 models, WorldTriage reduces semantic-conflict rollout risk by 1.095 nats and improves future video/audio R@1 by 4.36/12.23 percentage points, with every per-model video-bootstrap interval above zero. The gains transfer to AVE, posterior-mean belief propagation, Transformer-encoder world models, off-grid suffix boundaries, and simultaneous noise and conflict, and they carry over to action anticipation. Swapping the type-specific estimators turns the conflict and joint gains negative, confirming that failure-to-repair matching is essential. WorldTriage thus repairs supported corruptions at test time while leaving unsupported cases unchanged.

---


### 169. [Constrained Online Feature Refreshing for Distributed Inference with Stale Inputs](https://arxiv.org/abs/2612.18345)

**<font color=#1a73e8>作者：</font>** Min-Su Kim, Seong-Ho Park, Hyun-Suk Lee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Refreshing every feature before each prediction is costly when features are distributed across sensors, edge devices, agents, or remote feature stores. We study which stale features an inference node should refresh online under a communication budget when predicting from a cached vector. Freshness-based scheduling focuses on information age, while active feature acquisition typically treats features as one-shot missing variables. Local sensitivity and stale-gap growth bounds define an ideal stale-risk reduction reward. Since this reward is generally unknown before scheduling, our Lagrangian primal-dual algorithm uses bounded plug-in estimates of the corresponding scores. A priced trajectory-conditioned average-budget benchmark evaluates alternative actions on the scheduler-induced staleness trajectory. We bound the ideal reward gap by an online primal-dual optimization term plus a plug-in reward-error term uniform over feasible actions, without assuming any particular hand-crafted freshness or feature-importance surrogate is correct. In the linear random-walk case, the oracle score reduces to an AoI-like prediction-aware freshness score. Synthetic experiments validate the separation and budget regulation. On the CHL water-quality dataset, the proposed scheduler achieves 33.1\% lower normalized stale-input prediction discrepancy than LinUCB under the same communication budget.

---


### 170. [Spatial Operators Converge, Temporal Operators Diverge: A Factorial Study of Representational Identity in Traffic Forecasting](https://arxiv.org/abs/2612.18347)

**<font color=#1a73e8>作者：</font>** Soban Nasir Lone, Hamza Begic, Constantinos Antoniou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spatiotemporal graph neural networks (STGNNs) for traffic forecasting have concentrated architectural effort on the spatial operator while treating the temporal module as interchangeable. We test whether that allocation is justified by what these models learn. A $2 \times 2$ factorial grid exchanges a spatial slot (GCN or GAT) and a temporal slot (BiLSTM or Transformer) against an otherwise identical template, with 13 positionally matched probes measuring representational change via centered kernel alignment calibrated against random-initialisation variance. Across five road networks in three countries and 100 trained models, the gap between the lowest and highest MAE averages about 1% across datasets and forecast horizons, yet exchanging the temporal operator moves the learned representation by 3.4 to 8.0 times the initialisation noise floor, while exchanging the spatial operator barely clears it. Gradient measurements rule out the natural explanation: the spatial slot receives at least as much optimisation pressure as the temporal slot, so the two spatial operators converge rather than being neglected. Dirichlet energy increases with depth in every configuration, so oversmoothing does not account for the shallow designs that are conventional in this literature. Cross-dataset analysis shows that representational compatibility between networks depends on the temporal module: which dataset pairs are compatible changes with the choice of temporal module, and the structure that generalises across same-type networks is formed in the first block and lost in the second. The findings argue for reallocating STGNN design effort toward the temporal component and for computing any representational compatibility screen on the deployment architecture.

---


### 171. [Thermodynamic Approach and Saddle-Dominated Capacity of the LSE Dense Associative Memory](https://arxiv.org/abs/2612.18354)

**<font color=#1a73e8>作者：</font>** Tatiana Petrova, Evgeny Polyachenko, Radu State  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the retrieval capacity of the log-sum-exp (LSE) Dense Associative Memory, whose update is a softmax-attention step, on the $N$-sphere under the noise inevitable in real systems, set by a finite temperature $T$ of the environment. Above a critical load $\alpha^*$, retrieval is lost to Kramers escape into a collective non-retrieval basin. At leading order in $N$ this basin is set by the saddle of the softmax sum over non-retrieval patterns; the resulting spinodal is the retrieval boundary, recovering the known $T = 0$ capacity. We call this boundary the saddle-dominated capacity; at smaller loads the highest retrieval temperature is set by the best-aligned patterns. We validate the prediction with three Monte Carlo schemes: Full, Cone, and Bulk. Full samples all $M$ patterns directly. Cone restricts the pattern set to a cone around the target, matching Full at the shared budget and reaching much larger $M$. Bulk drops the patterns entirely and runs the chain on the analytical bulk potential, reaching $N$ large enough to approach the spinodal.

---


### 172. [MeTeoR++: Parallel Materialisation of DatalogMTL Programs](https://arxiv.org/abs/2612.18357)

**<font color=#1a73e8>作者：</font>** Zhenxing Liu, Dingqi Chen, Yushan Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> DatalogMTL combines Datalog with metric temporal logic (MTL) and enables expressive reasoning over temporal data. Several approaches have already been developed for DatalogMTL reasoning. However, to the best of our knowledge, few has considered the parallelisation of DatalogMTL reasoning algorithms. Indeed, reasoning in DatalogMTL is challenging and often involves complex rule matching and termination checking steps. In this paper, we make a first attempt towards developing a parallel reasoning algorithm that handles recursive DatalogMTL programs, allowing both rule matching and termination checking steps to proceed concurrently rather than in a serialised manner. Furthermore, we introduce a novel benchmark derived from real-world train timetables and featuring complex periodic structures. Experiments on publicly available and newly introduced datasets show that the performance of our approach improves significantly and consistently over the state-of-the-art approach, sometimes by orders of magnitude.

---


### 173. [Linking Biological Spatial Progression to Time to Dementia in Alzheimer's Disease](https://arxiv.org/abs/2612.18360)

**<font color=#1a73e8>作者：</font>** David Calhas, Sara Calhas, Petroula Proitsi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Amyloid (A$\beta$) and misfolded tau (Tau) proteins spread through the brain's anatomical connections and drive the atrophy and clinical decline of Alzheimer's disease. Recently developed network models reproduce this spreading, but do not predict when a patient will progress to dementia. We jointly model regional A$\beta$ and Tau dynamics, MRI-derived brain atrophy, and time to dementia using a graph-based ordinary differential equation framework initialised from baseline PET measurements. The model matches regional Cox baselines in ADNI and transfers to NACC without refitting, and its hazard recovers a Braak-like Tau and default-mode A$\beta$ topography. The anatomical graph is marginally better than random edge swaps, and patient-specific rates are equivalent to the population model. Overall, these results suggest that the risk of dementia is already encoded in the spatial pattern of pathology at the first scan, and that simulating its biology makes this risk interpretable, specifically identifying regional trajectories and risk maps, at no cost in predictive accuracy. Code is available at this http URL.

---


### 174. [Correspondence-Preserving Bézier Splines for Editable Video Rotoscoping](https://arxiv.org/abs/2612.18363)

**<font color=#1a73e8>作者：</font>** Laszlo Rikker, Yijie Guo, Yue Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern segmentation models produce accurate video mattes, but their rasterized outputs lack the editability of spline-based representations, limiting adoption in professional rotoscoping for visual effects. We present a two-stage matte-to-spline model that converts matte sequences into temporally coherent Bézier splines. Stage A predicts a fixed, ordered set of contour anchors that remain stable across frames. Stage B completes them into editable Bézier handles conditioned on the input matte and local contour geometry. On a synthetic benchmark, our method preserves contour fidelity while substantially improving temporal stability over frame-wise fitting and differentiable vector optimization baselines.

---


### 175. [TNI-Seg: Textual Non-Interference for Medical Vision-Language Segmentation under Prompt Interventions (Extended Version)](https://arxiv.org/abs/2612.18370)

**<font color=#1a73e8>作者：</font>** Fan Zhang, Shaolin Xin, Hua Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical vision-language segmentation uses textual prompts to guide pixel-level prediction, yet many existing methods encode the entire prompt as a unified condition, allowing heterogeneous textual attributes to jointly affect the predicted mask. When the image and annotated target remain fixed, however, changes to diagnostic, uncertainty, severity, or redundant descriptions should not necessarily alter the segmentation boundary, while image-inconsistent text should not override the available visual evidence. To study this problem, we propose TNI-Seg, a framework for textual non-interference under prompt interventions. TNI-Seg first predicts an image-only base mask and then allows independently extracted, rule-based attribute phrases to modify it only through clause-local gated residuals. Counterfactual consistency is imposed on rule-defined mask-invariant edits, while residual-energy suppression is supervised using parser-identified negations. We evaluate clean-prompt segmentation, controlled mask-invariant edits, held-out image-inconsistent prompts, and selected out-of-domain visual shifts across multiple modalities, anatomical sites, and lesion types. The results show that TNI-Seg maintains competitive clean-prompt accuracy, preserves the utility of mask-relevant text, and reduces prediction changes induced by the evaluated mask-invariant and image-inconsistent prompts. This extended version presents additional matched controls, annotation audits, and evaluations of limited target-switching and free-form settings.

---


### 176. [Discrete Weight Updates for Extreme Low-Bit Training without Master Weights](https://arxiv.org/abs/2612.18371)

**<font color=#1a73e8>作者：</font>** Seung-gyeom Kim, Sukmin Yun  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Memory consumption has become a major bottleneck for training and deploying large models. Although models with binary and ternary weights can offer large memory savings at inference, their updates still rely on full-precision master weights for effective optimization. Stochastic rounding enables training without these master weights by matching the target continuous update in expectation, but rounding variance at extreme low-bit precision can undermine the desired loss decrease. In this paper, we introduce a scalable yet memory-efficient framework, coined Discrete Updates for Extreme Low-Bit Training (DUET), that enables effective optimization directly in binary and ternary weight spaces without full-precision master weights. Specifically, DUET minimizes the expected squared error between discrete and target continuous updates while matching only the target update magnitude in expectation. This constraint determines the expected number of discrete transitions, which is stochastically rounded to decide how many weights to update. Consequently, DUET can achieve more effective loss reduction by allocating these transitions to weights with the largest target update magnitudes. We further compress the optimizer states guiding these transitions while maintaining competitive training quality even over long training horizons. Across extensive experiments on extreme low-bit models, DUET consistently outperforms ECO and remains competitive with the STE baseline, while its relative memory savings increase with model size, reaching an 8.8x reduction in peak memory per GPU compared to STE in the 235B-scale fine-tuning setup.

---


### 177. [Robustness and adaptation in rotation-based subspace tracking](https://arxiv.org/abs/2612.18374)

**<font color=#1a73e8>作者：</font>** Jack Basmaci, Kris Lokere  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Rotation-Based Subspace Tracking (RBST) is a recently proposed approach to streaming principal component analysis that augments gradient-based updates with a two-stage rotation update based on the Grassmann manifold. In this work, we improve RBST's computational efficiency through a low-rank formulation of its rotation updates and evaluate its performance against established subspace tracking algorithms, including Oja's subspace rule, GROUSE, and GRASTA. Using synthetic piecewise-stationary data streams, we evaluate convergence speed, steady-state subspace estimation accuracy, and robustness to outlier contamination across varying spectral configurations, angular separations, and contamination modes. Experimental results indicate that RBST achieves superior steady-state accuracy at the expense of slower adaptation under Gaussian and isotropic contamination conditions, while demonstrating substantial improvements in both convergence and estimation accuracy under structured contamination when robust modulation is enabled in linear data streams. Configuration comparisons reveal that disabling the rotation mechanism can improve performance in certain regimes, highlighting configuration-dependent trade-offs. Together, these findings identify conditions under which RBST offers advantages over established methods while demonstrating its sensitivity to rotation configuration and the underlying distribution geometry, particularly in nonlinear streams.

---


### 178. [Calibrating the weight of normal and abnormal findings in radiology report evaluation](https://arxiv.org/abs/2612.18376)

**<font color=#1a73e8>作者：</font>** Lukas Buess, Tri-Thien Nguyen, Hannah Marie Schuster 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Automated metrics often weight normal and abnormal findings equally when evaluating generated radiology reports, although omitted or hallucinated abnormalities matter more clinically. Building on the GREEN metric, we introduce OCHRE, which compares generated and reference reports, explains finding-level matches and errors, and scores them using radiologist-calibrated weights that distinguish normal from abnormal findings. The abnormal-finding counts also yield dataset-level precision, recall and F1, providing familiar classification measures. Upweighting abnormal relative to normal findings and excluding errors in normal findings improved agreement with radiologists; adjusting error-type weights gave no further gain. We fine-tuned 18 open-weight models (six families, 270M-8B parameters) and release RadEval-MF, adding 324 radiologist-annotated, text-grounded matched findings to the error-annotated RadEval dataset. OCHRE exceeded GREEN on three radiologist benchmarks (accuracy 0.70 against 0.62; correlations 0.65 against 0.59, 0.49 against 0.39), including one with mainly non-chest reports. Both the new evaluator and revised scoring improved agreement with radiologists.

---


### 179. [Monocular Vision-Based Flood Depth Assessment for Autonomous Aerial Search and Rescue: A Unified Segmentation and Depth Estimation Framework](https://arxiv.org/abs/2612.18392)

**<font color=#1a73e8>作者：</font>** Zarin Anjum Madhiha, Antar Mazumder, Amirul Islam 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autonomous aerial vehicles, such as drones, show great promise for search-and-rescue missions in flooded regions, but they must balance payload against flight time. Depth sensors such as Light Detection and Ranging (LiDAR) and RGB-D cameras provide depth information about subjects of interest relative to flood levels, which is crucial for rescue planning, prioritizing victims, and reconstructing the affected zone. However, these heavy sensors drain batteries faster, reducing flight time and coverage, and their data is computationally expensive to process, making 3D object detection impractical in time-critical flood scenarios. In contrast, lightweight 2D cameras with onboard real-time detection consume less power and sustain longer flights, but the absence of depth information hampers autonomous path planning, since the system cannot distinguish the relative heights of subjects to prioritize rescue. In this paper, we address these gaps with a joint segmentation and 3D-mapping framework based on monocular depth estimation, which requires only the drone's image feed to recover the relative depth of victims and artifacts in flood-affected regions. Our pipeline segments four classes in 3D, namely flood, human, vehicle, and house, and computes per-class relative height statistics to support autonomous 3D path planning for search-and-rescue missions. For precise offline 3D maps, we use Roboflow Detection Transformer Segmentation (RF-DETR-Seg-Medium), which achieves the highest mask mAP@50-95 of 67.2% (51.3% on the human class), while the You Only Look Once segmentation model (YOLO11l-seg) enables real-time onboard inference for autonomous search-and-rescue decision-making.

---


### 180. [Accelerating Neural Network Training with Augmented Koopman Dynamics](https://arxiv.org/abs/2612.18399)

**<font color=#1a73e8>作者：</font>** Jingyi Huang, Keyan Miao, Kostas Margellos 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural network training can be viewed as a discrete-time dynamical system whose trajectory can be learned and extrapolated to reduce the cost of repeated backpropagation. Koopman operator theory, which represents nonlinear dynamics as linear evolution in a space of observables, has been used for this purpose, but prior approaches model network parameters alone. This provides an incomplete state description for modern optimisers, whose updates depend on momentum and adaptive gradient statistics. We propose a training acceleration method based on augmented Koopman dynamics, in which the state comprises both model parameters and optimiser internal states. We estimate a strided, multi-step Koopman operator from training snapshots taken every $d$ iterations, thereby suppressing high-frequency fluctuations induced by mini-batch training and reducing snapshot storage. The learned linear model jointly extrapolates parameters and optimiser states, bypassing an adaptively chosen number of backpropagation steps. A safeguarding mechanism evaluates candidates over multiple horizons on a freshly sampled training mini-batch and accepts only candidates that outperform the most recent backpropagation iterate on that mini-batch. We instantiate the method for SGD with momentum, AdaDelta, Adam, and AdamW. Experiments on MNIST, CIFAR-10, and ImageNet-1K demonstrate substantial reductions in backpropagation steps and wall-clock training time while maintaining or improving final model performance.

---


### 181. [Translating Research to Slides: Audience-Grounded Presentation Generation via Verifiable Transduction Graphs](https://arxiv.org/abs/2612.18405)

**<font color=#1a73e8>作者：</font>** Runze Li, Lingyong Yan, Yukun Zhao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generating a scientific talk from a paper is a constrained translation problem. One shared deck must serve listeners with different knowledge and goals while preserving evidence, required conditions, and claim scope. Prior systems organize source content, plan for audiences, and refine rendered slides, but generally leave implicit how a shared narrative links source meaning to audience purpose, presentation order, and preservation requirements. We formulate this setting as joint-audience semantic transduction. Audience needs may change expression and order, but cannot authorize unsupported claims. AudienceDeck aligns source-anchored semantic units and audience specifications into a frozen contract defining evidence bindings, audience goals, required conditions, and presentation budgets. Each adaptation becomes an executable transduction graph that records source meaning, transformation operation, story role, and conditions that must remain visible. Candidates must satisfy fidelity, core coverage, structure, slide, and time constraints. A claim appearing before its required conditions triggers rejection before selection. A prefix-sensitive selector compares feasible graphs by prefix inference risk and final audience goal attainment. The selected graph guides traceable slide compilation, rendered-output verification, and bounded repair. On Academic50, AudienceDeck ranks first among the seven primary systems in macro coverage (0.7811), correctness (0.9744), and correctness-discounted time efficiency (1.9604), and second in uncorrected time efficiency (2.015). On ArcBench, AudienceDeck reaches 86.6 on Judge and 83.8 on Quiz, outperforming a joint-audience ArcDeck baseline by 19.0 and 1.6 points. In a separate 28-paper ablation under terminal selection, replacing a structured outline with the executable transduction graph raises Quiz by 8.29 points and Judge by 1.28 points.

---


### 182. [GestaltHeart: Mending a Broken Heart from Fragments That Never Align](https://arxiv.org/abs/2612.18406)

**<font color=#1a73e8>作者：</font>** Junjie Cheng, Linyang Tian, Naicheng Jiang 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Complete patient-specific heart models for simulation require many anatomical structures. Clinical datasets, however, are built for specific applications and annotate only the structures each needs. Public data therefore come as annotation fragments that are never annotated together in a complete case. Naive pooling treats an unannotated structure as background, that is, as absent, whereas it is in fact present but unobserved. Since a case easily reveals its dataset, especially in real data, a model then learns to leave such structures empty instead of learning them. Prior cardiac completion methods avoid the issue by relying on complete cases. This limits them to small datasets or few structures. We introduce GestaltHeart, a generative model that learns the whole heart from fragments. Each structure has its own slot of latent tokens. One diffusion model over all slots is trained on each case using only the slots its fragment fills. An unannotated structure is therefore never taken as absent. In a controlled experiment on simulated fragments, learning from the fragments loses only about 2 IoU points on structures never annotated together, compared with a fully observed oracle. Trained on 4 public datasets whose fragments never align, with 29 structures in 2,024 cases, it completes each case with the structures its dataset never annotated, generates whole hearts with all 29 structures, and transfers labels across datasets. In a blinded user study, a cardiac surgeon preferred its completed and generated hearts over those of strong baselines. Code and model weights are available through this https URL.

---


### 183. [Enjoying the High: One-Time Multi-Input Functional Encryption for Polynomials](https://arxiv.org/abs/2612.18412)

**<font color=#1a73e8>作者：</font>** Linda Scheu-Hachtel, Jasmin Zalonis  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Multi-input functional encryption (MIFE) enables fine-grained computation over data encrypted by multiple clients by issuing function-specific decryption keys. Since full-fledged MIFE requires impractical tools, even in the presence of just one client, efficient constructions from standard assumptions are known only for restricted function classes such as affine or quadratic functions.
In this work, we present a compact MIFE scheme for polynomials of arbitrary degree by focusing on schemes restricted to one ciphertext per client, so-called one-time MIFE schemes. Our construction is recursive, using a one-time function-hiding MIFE scheme for degree $D-1$, in which the decryption key hides the function it encodes, to build a one-time MIFE scheme for degree $D$. This MIFE scheme for degree $D$ can in turn be made function-hiding using a single-input function-hiding scheme for affine functions. Consequently, arbitrary degrees can be obtained by iterating this construction, starting from a linear base case. The security of our construction relies directly on the security of its underlying building blocks, without any additional hardness assumptions.
We present our scheme as a partially function-hiding scheme that lets each decryption key designate which coefficients stay secret and which are public, improving efficiency for sparse polynomials without affecting the fully function-hiding and non-function-hiding variants.

---


### 184. [Mechanism Operations in Learned Representation Space Using Structured Natural Language: Preliminary Study on Context-Guided Operations and Design-Intent Injection](https://arxiv.org/abs/2612.18413)

**<font color=#1a73e8>作者：</font>** Kazuki Abe, Kenjiro Tadakuma  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> The initial stage of mechanical mechanism synthesis is difficult to formalize; traditionally, it has relied solely on the creative insights of experienced designers. This paper introduces a methodology for mechanism synthesis that leverages the characteristics of the representation space within AI models. Focusing on the fact that conceptual relationships within the representation space shift dynamically depending on the context, the study attempts to extract and utilize both conceptual knowledge and operational methods from the learned model (Representation Space Operation, Design in Learned Representation Space). We structure the otherwise unformalized process of mechanism synthesis as a design problem represented by a matrix of "abstract axes" and "phase axes." By formulating this structure using structured natural language, we conduct an exploratory investigation into how conceptual-level operations ---such as abstraction, concretization, analogy, and synthesis, at which the representation space excels--- contribute to mechanism synthesis.

---


### 185. [ArchaeoRestore: 3D Archaeological Restoration via Text-Guided Video Generation](https://arxiv.org/abs/2612.18421)

**<font color=#1a73e8>作者：</font>** Yiming Du, Xuqin Wang, Yang Bai 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Digital restoration of archaeological artifacts is important for cultural heritage preservation. However, under multi-type degradation, reconstructing fine texture and complete 3D geometry while preserving the intact surface remains challenging. 2D inpainting often introduces cross-view 3D inconsistencies, while 3D generative models rarely restore geometry and texture jointly under text guidance. We introduce ArchaeoRestore, a text-guided framework that repairs damaged scans using video restoration and Evidence-Anchored Lifting, preserving the intact surface and adding fill only where the input mesh is incomplete. Since paired data are scarce, we build ArchaeoPairs Dataset with damaged-intact pairs, rendered videos, text descriptions, and damage masks for domain adaptation and evaluation. Benchmarking image-to-3D, direct 3D, and video-based methods across intact, damaged, and missing regions in 2D and 3D shows that ArchaeoRestore preserves the intact surface while restoring damaged regions and the missing shape with minimal invented surface.

---


### 186. [An Epistemic First-Order Modal Logic for Actual Causality](https://arxiv.org/abs/2612.18425)

**<font color=#1a73e8>作者：</font>** Daxin Liu, Shakil M. Khan, Vaishak Belle 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce an epistemic first-order modal logic for reasoning about actual causality. Unlike previous attempts that involved second-order logical constructions in the language, our approach builds on the first-order modal logic ES. This allows for a significantly simpler account of knowledge and causality in dynamic contexts. We build on the definitions of actual causality from previous work while demonstrating that regression operators can be defined for our causal modality. Significantly, we show that reasoning about causal and epistemic modalities reduces to first-order reasoning without the need for second-order axioms and complex arguments based on Craig's Interpolation Lemma. Our formalism enables AI agents to epistemically reason about narratives, hypotheticals, and causation, crucial for anticipating and preventing harmful outcomes in responsible AI systems.

---


### 187. [Surface-Anchored Correspondence Injection for Video Reshooting](https://arxiv.org/abs/2612.18434)

**<font color=#1a73e8>作者：</font>** Boying Li, Cheng Zhang, Meng Wei 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video reshooting aims to change the camera trajectory of an existing video while preserving the recorded event. High-quality results depend on stable correspondence between source and target views in space, time, and appearance. Existing methods either leave this correspondence implicit or inject it indirectly through warped source renderings. We instead propose a new paradigm, in which a framework anchors source-target correspondence to observed surfaces and injects it directly into the network. First, a proposed unified camera-geometry positional encoding places local ray frames at observed surfaces, establishing token-level correspondence within attention, and reduces to its camera-only form where no surface is observed, maintaining reliable camera control under large camera motion. Second, we introduce surface-anchored noise, which transports information from the source video into the target views and, with the rendered source appearance, turns the starting state into a dense, cross-view carrier of spatial, temporal, and appearance correspondence. Injecting correspondence through both positional encoding and noise aligns the model's internal interactions with its generative starting state, enabling high-fidelity reshooting that is spatially aligned, temporally faithful, and appearance-consistent. Extensive experiments demonstrate that our method improves camera control and source-content preservation over state-of-the-art reshooting methods while maintaining strong temporal consistency across diverse and challenging camera trajectories, with only 3.8% additional parameters.

---


### 188. [Fast Inference, Better Generalization: Region-Aware Supervision for World Action Models](https://arxiv.org/abs/2612.18449)

**<font color=#1a73e8>作者：</font>** Xiaoyang Liu, Xi Ye, Mengfei Xia 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fast-WAM enables efficient robot control without generating future videos at inference, but exhibits weaker generalization than future-conditioned and joint-prediction variants on more challenging benchmarks such as LIBERO-Plus. We investigate a possible representation bottleneck through a controlled linear--quadratic--Gaussian (LQG) abstraction of Context learning. Within this bottleneck, action-relevant and nuisance information compete for capacity; emphasizing relevant future targets reduces action error. Inspired by this finding, we introduce RAS-WAM, which reweights region-normalized video velocity losses using task masks only during training. At a regional weight of $0.75$, RAS-WAM improves success rates on LIBERO-Plus and five-task RoboTwin by 8.42 and 4.40 percentage points, respectively, with unchanged model size and inference computation. Video diagnostics show that better control need not coincide with better future video fidelity.

---


### 189. [Removing the Last Trusted Server: Self-Hosted VPNs with Live Post-Quantum Rekeying Through NATs](https://arxiv.org/abs/2612.18453)

**<font color=#1a73e8>作者：</font>** Manuel Herrador  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> VPNs are among the most widely used privacy tools, yet they move trust rather than remove it: a commercial provider sees its customers' destinations and identity, and mesh VPNs depend on a coordination server that registers every device, distributes its keys and learns its addresses and online times. Providers now add post-quantum key exchange against "harvest now, decrypt later", but the trust model stays. We present PQP2P, a personal VPN between a user's own devices that needs no account, provider or coordination server. Two devices pair once through a 558-byte encrypted file on any untrusted web space, or a pasted code; the pairing transcript yields the first pre-shared key. The devices then traverse NATs on one UDP port, fall back to the user's own relay only when no direct path exists, and run unmodified WireGuard whose pre-shared key is replaced every two minutes by a hybrid ML-KEM-768/X25519 exchange in the tunnel's own socket, so the post-quantum exchange follows hole-punched and relayed paths alike. The tunnel starts only after the first exchange and fails closed when the key stops refreshing. A commit-reveal safety number bounds a man-in-the-middle's success to $10^{-6}$, opt-in remembered devices reconnect without codes, and the user's own server can be the exit, with IPv6 and (except on macOS) DNS leak protection. We evaluate PQP2P in a NAT laboratory, on six platforms and on real devices and networks, measure its costs (0.5 ms of CPU and 2.6 kB per rekeying), and report a NAT failure mode in which the order of the first probes decides whether a direct path exists.

---


### 190. [AI for the Energy System - Review of a joint Workshop by IEA Wind Tasks 51 and 63](https://arxiv.org/abs/2612.18456)

**<font color=#1a73e8>作者：</font>** Giebel Gregor, Drax Caroline, M{ö}hrlen Corinna 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This paper reports the findings of a workshop on AI in the Energy System held in April 2026 in Paris and organised jointly by IEA Wind Tasks 51 and 25/63. Electric grid systems aiming to operate with high penetrations of weatherdriven renewable generation and other weather-related components need interdisciplinary forecasting approaches to optimise system economics and reliability. Both Tasks are anchored in the IEA Wind Technology Collaboration Programme. Task 51 'Forecasting for the Weather Driven Energy System' maximises forecasting performance and value across a wider scope that includes PV, hydro, biomass, hydrogen, storage and collaboration with other IEA Technology Collaboration Programmes and IEC standardisation. Task 25/63 focuses on large-scale integration of variable renewables into power systems. The workshop addressed topics from AI weather prediction and AI-assisted downscaling to power-system management, privacy-preserving data sharing through federated learning, and opportunities for collaboration.

---


### 191. [On the Computational Complexity of Explaining Graph Neural Networks](https://arxiv.org/abs/2612.18457)

**<font color=#1a73e8>作者：</font>** Christoph Sandrock, Thomas Gärtner, Sagar Malhotra  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the computational complexity of local post-hoc explanations for graph classification using Graph Neural Networks (GNNs). These explanations clarify why a GNN predicts a label on a given graph. Explaining these predictions is key to their safe deployment and can enable scientific knowledge discovery. Factual explanations highlight a subgraph that suffices for the prediction, and counterfactual explanations identify a minimal change that flips it. We use computational complexity to analyse these explanations. We make three key contributions. First, we formalise computational problems that capture factual and counterfactual GNN explanations. Second, we fully characterise their computational complexity. Our complexity analysis treats the GNN as fixed, rather than as part of the input, and establishes hardness even in this setting. Third, we show that for fixed bounded GNNs, these problems are fixed-parameter tractable on bounded-treewidth graphs. Our results give a systematic basis for comparing different types of GNN explanations and establish tractability for practically relevant graph classes.

---


### 192. [AnchorWorld: Spatially Controllable 3D World Generation via Optimal Transport](https://arxiv.org/abs/2612.18458)

**<font color=#1a73e8>作者：</font>** Yinghao Li, Lingdong Shen, Jiacheng Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D world generation aims to create coherent, explorable 3D environments from sparse high-level inputs such as text prompts or spatial layouts, supporting applications including immersive content creation, virtual reality, and autonomous driving simulation. Recent works have scaled pretrained 3D asset generators to worlds by composing local assets or coordinating overlapping windows, reducing reliance on scene-level training data. However, multi-prompt spatial control remains challenging because existing fusion strategies do not explicitly model feature correspondences between prompts: they either assume that matching sequence positions imply semantic correspondence or blend independently computed predictions. Local decoding of overlapping regions can also cause inconsistent Gaussian parameters and boundary artifacts. To address these limitations, we propose AnchorWorld, a training-free framework for spatially controllable 3D world generation from sparse text anchors, integrating three key components: 1) Spatial token transport: We represent contextual tokens as empirical distributions and compute spatially weighted Wasserstein barycenters to establish feature-level correspondences between prompts. 2) Stage-specific world generation: We use transported conditions for sparse-structure generation and prediction blending for structured-latent generation, while overlapping windows update a shared world state. An optional module composes sketch-guided structures between the two stages. 3) Coordinated Gaussian decoding: We align local outputs by world voxel and Gaussian slot, pool raw predictions before nonlinear conversion, and redistribute opacity among overlapping copies. Experiments on diverse multi-anchor scenes demonstrate faithful regional control, coherent semantic transitions, and consistent decoding across overlapping regions.

---


### 193. [TBDM: Temporal Boundary Distillation Module for Surgical Gesture Segmentation](https://arxiv.org/abs/2612.18461)

**<font color=#1a73e8>作者：</font>** Ezem Sura Ekmekci, S{é}batien Frey, Snehashis Majhi 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Purpose: Achieving fine-grained understanding of surgical gestures remains a fundamental challenge in computer vision, due to the subtle and temporally overlapping nature of surgical motions. Gesture boundaries, where transitions between surgical actions occur, present challenges for precise temporal localization. We propose a temporal boundary analysis framework that improves overall surgical gesture segmentation by explicitly modeling transitions between actions. While most existing methods rely on both RGB and kinematic data, our approach operates on RGB-only video, without requiring additional annotations or computational overhead at inference. Methods: We introduce a Temporal Boundary Distillation Module (TBDM) that leverages privileged information during training to learn boundary-aware features. TBDM employs cross-attention between class-present and class-absent temporal regions derived from ground-truth annotations, explicitly encoding transition information. A lightweight projection layer learns boundary-aware features through knowledge distillation from TBDM, supervised by classification and distillation loss (MSE). At inference, only the trained projection layer is required, resulting in no additional computational cost. Results: We evaluated TBDM on CholecT50 and RARP-45 surgical datasets. TBDM consistently improved baseline models across all metrics, achieving up to +8.5 edit score improvement on CholecT50. On RARP-45, our approach achieved state-of-the-art edit score (81.4) and F1@50 (77.9), demonstrating effectiveness across different architectures and datasets. Conclusion: TBDM provides a generalized, plug-and-play framework for fine-grained surgical gesture segmentation, using RGB-only data. By explicitly modeling temporal boundaries, it achieves consistent improvement across multiple architectures and surgical datasets without increasing inference complexity. Code is publicly available at this https URL.

---


### 194. [Don't Disconnect, Just Redirect: Rotation-Based Residual Steering for Multi-Instance Image Editing](https://arxiv.org/abs/2612.18495)

**<font color=#1a73e8>作者：</font>** Jing-Cheng Yang, Ling Lo, Jian-Yu Jiang-Lin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-instance image editing requires a model to execute several local instructions simultaneously while preventing interference between edits and maintaining visual coherence. Existing methods commonly separate edits through independent denoising branches or attention restrictions, but often produce visually incoherent results with visible seams or artifacts. To address this tension, we propose RoSIE, Rotation-based Steering for Instance Editing, a training-free framework that steers residual updates after each transformer block, preserving cross-instance interactions during attention computation. RoSIE derives complementary steering signals from reference-image, instruction, and neighboring-instance tokens within the same forward pass to control source appearance, guide target semantics, and discourage instance fusion. It combines these objectives into a single rotation of each token's residual-update deviation, adjusting its direction while preserving its magnitude. Experiments on multi-instance editing benchmarks demonstrate improved instance disentanglement and edit fidelity with limited perceptual quality degradation, yielding a more favorable trade-off than existing approaches. Further analyses show that rotation-based steering offers a better edit-fidelity--quality trade-off than additive steering under matched average strength. The same steering configuration also transfers from FLUX.2 Klein 4B to the deeper 9B model without retuning.

---


### 195. [An Approach and Evaluation of Visual Counterfactual Explanations Using Semantic Parts Metadata](https://arxiv.org/abs/2612.18497)

**<font color=#1a73e8>作者：</font>** Florence Böttger, Tim Barz-Cech, Willy Scheibel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Counterfactual explanations are widely used to explain black-box models, with some approaches generating counterfactuals as a set of edits between two images. However, such explanations often do not guarantee coherence between the edits. We expand on an existing counterfactual creation approach by using semantic parts metadata that contains the locations of keypoints in the image. Using this metadata, we encourage counterfactuals that edit a given semantic part with other instances of that part. In a series of computational experiments on the CUB-200-2011 dataset, we determine that the proposed approach (1) decreases the number of edits by 0.1, (2) increases the keypoint accuracy of editing between two keypoints by at least 7.3 pp, and (3) increases the keypoint accuracy of editing between the same keypoint by at least 17.7 pp. In order to evaluate the impact of the generated explanations on human perception, we perform a user study where participants are aided by the explanations in a task of distinguishing two classes. This user study found that the proposed approach performs worse than the existing one w.r.t. human perception, with a loss in accuracy of at least 6.7 pp and up to 31.3 pp. Based on the performance mismatch between the computational experiments and the user study's results, we present a critical discussion on the choice of metrics as well as the design of the experiments.

---


### 196. [EO-DINO: Self-Distillation with No Labels for Earth Observation](https://arxiv.org/abs/2612.18500)

**<font color=#1a73e8>作者：</font>** Gajesh Ladhar, Shashank Vasisht, Bharati Khanijo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce EO-DINO, an Earth observation foundation model that extends DINO-style self-distillation to optical and radar imagery through sensor-specific inputs and a shared encoder. The model combines a shared vision encoder with three lightweight sensor-specific input adapters. A wavelength-conditioned dynamic hypernetwork supports different optical band configurations when wavelengths are provided, such as Sentinel-2 and Landsat; dedicated RGB and convolutional SAR adapters process high-resolution RGB and dual-polarization radar imagery. Training follows a teacher-student framework using an exponential-moving-average teacher and augmented global and local views. Sketched Isotropic Gaussian Regularization (SIGReg) complements self-distillation by encouraging the learned image representations to follow an isotropic Gaussian distribution, while masked patch prediction preserves spatial information. Together, these objectives learn image-level and local representations without labels. Pretraining uses multispectral optical and dual-polarization SAR observations alongside sub-meter-resolution RGB imagery, without requiring paired acquisitions across sensors. Across 18 classification, segmentation, and change-detection tasks, EO-DINO achieves the best average rank among the evaluated models and leads on six tasks, supporting high-resolution RGB, multispectral, and radar inputs within one model.

---


### 197. [OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics](https://arxiv.org/abs/2612.18501)

**<font color=#1a73e8>作者：</font>** Yixiong Chen, Yue Ma, Shujia Liang 等 73 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Can autonomous AI agents make verifiable advances on open problems in physics? Answering this question requires measuring scientific progress when the optimal solution is unknown. We introduce OpenPhysics-Bench, a benchmark of 50 research tasks across seven subdomains of physics, including 41 open research problems. Each task establishes a research reference from the literature or verified results and uses a programmatic verifier to measure further progress. The benchmark is validated through domain-expert review, adversarial verifier testing, and trajectory audits. Using OpenPhysics-Bench, we evaluate 20 model-harness configurations across 1,200 autonomous research runs, with a six-hour budget per task. AI agents advance beyond established research references on 30 of the 41 open problems. Agents are more successful at advancing existing results through rigorous proofs and certified computations than through new constructions or optimization. Beyond benchmark performance, these experiments yield 35 new scientific results identified through independent verification and literature comparison. Among them, agents establish optimal distances for seven quantum error-correcting code-table entries, rigorously prove the existence of periodic three-body orbits, and construct a configuration of five equal positive charges with more equilibrium points than conjectured by Maxwell.

---


### 198. [Stroke-JEPA: Sketching the World One Stroke at a Time](https://arxiv.org/abs/2612.18513)

**<font color=#1a73e8>作者：</font>** Chaitat Utintu, Arkaprabha Basu, Yi-Zhe Song  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A photograph records how the world looks. A sketch records how a person builds a picture of it, one stroke at a time, deciding at every moment what to draw next. Every sketch is thus the recorded rollout of a human predictive process, with the state, the actions and the hierarchy on the page. Sequential and hierarchical JEPAs assume this structure, and images lack it: a sequential JEPA on images must invent an order, and a saliency order also picks the targets. Stroke-JEPA is a JEPA trained on this record. A causal context encoder reads strokes in drawing order, and a predictor, told only where the next stroke starts, regresses the full-attention target encoder's embedding of it. Without sequence-position embeddings, permuting a sketch changes the prediction trajectory but no target, so drawing order can be ablated alone: the human order is prominent among five. On Sketchy, a coarse predictor at part boundaries found from pen jumps forecasts the next part and the gist of the rest: a hierarchy whose slow timescale the drawing sets, with no part labels. Pre-trained on QuickDraw, Stroke-JEPA transfers to TU-Berlin and Sketchy better than raster JEPAs trained on the same sketches, with a third of their parameters and under a sixth of their compute on an average sketch, and it leads where the record matters: it recognises unfinished sketches earlier, spots a foreign stroke, matches strokes across views without training (96% vs. 79% Recall@1) and picks a sketch's missing stroke by prediction error (17% vs. 6% Top-1).

---


### 199. [Learning Monitorable Specifications for Early Failure Detection via Robustness-Guided Memetic Search](https://arxiv.org/abs/2612.18518)

**<font color=#1a73e8>作者：</font>** Andrea Brunello, Luca Geatti, Angelo Montanari 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Early failure detection aims at identifying precursors of system failures early enough to enable corrective intervention. One promising approach is to learn interpretable temporal logic specifications from historical system traces and use them as formal runtime monitors that detect such precursors during system execution, issuing irrevocable verdicts. Existing learning methods, however, treat the formula space as an unstructured combinatorial search problem, often ignoring its formal semantic structure. To address this limitation, we focus on pure-past Signal Temporal Logic and show that its formulas are naturally organized by relations of generalization and restriction induced by its quantitative semantics, i.e., robustness. We identify a set of structural rewriting rules that transform a formula into a more general or more restrictive one, and prove that these rewritings are sound with respect to these relations. We leverage this theoretical result to develop a memetic formula-learning algorithm that combines evolutionary search with robustness-guided structural refinement, and optimization of numerical thresholds and temporal bounds. Experiments on three early failure detection benchmarks show that our approach matches or surpasses state-of-the-art F1 scores with reduced search effort, while offering a choice of trade-offs between false alarms and preemptiveness.

---


### 200. [Learning What to Transfer: Permission-Routed Mechanism Experts for Multimodal Short-Video Misinformation Detection](https://arxiv.org/abs/2612.18541)

**<font color=#1a73e8>作者：</font>** Yanyu Li, Liang Han  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Detecting misinformation in short videos requires reasoning over both internal multimodal content and external event evidence. Existing methods often fuse heterogeneous internal cues into a shared representation or directly incorporate retrieved precedents, overlooking differences among manipulation mechanisms and the transferability of external information. To address this issue, we propose Permission-Routed Mechanism Experts (PRME). PRME assigns soft Strong, Weak, and No permissions to retrieved precedents: Strong permits factual feature transfer and mechanism guidance, Weak retains only mechanism-level priors, and No relies solely on internal evidence. A shared pool of mechanism-specific experts then performs specialized authenticity reasoning. Experiments on FakeSV and FakeTT demonstrate that PRME consistently improves retrieval-augmented misinformation detection, achieving notable gains on the FakeSV temporal and event splits and the FakeTT temporal split. Ablation and relation-stratified analyses further validate the effectiveness of permission-aware evidence transfer and mechanism-specific expert routing.

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-286](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
