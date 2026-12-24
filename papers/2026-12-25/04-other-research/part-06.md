# 📦 其他研究 | 2026年12月25日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-287**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-287**

---

### 251. [KU$^{2}$OCR: Efficient OCR for Japanese Historical Books](https://arxiv.org/abs/2612.39435)

**<font color=#1a73e8>作者：</font>** Rui-Yang Ju, Hirotaka Kameko, Kazuma Hashimoto 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Optical character recognition (OCR) can transcribe Kuzushiji, the cursive forms of Japanese writing found in historical books, into machine-readable text. Differences in annotation granularity hinder the joint use of publicly available Kuzushiji OCR datasets for training. This work presents KU$^{2}$OCR, a Kuzushiji OCR system trained using character- and line-level annotations from different datasets. To leverage line-level annotations, character-level pseudo-labels are generated through character localization using a region score network, count matching, transcription alignment, and quality filtering. The proposed training-free algorithm predicts reading order through geometry-based text block segmentation and column clustering. Given ground-truth character bounding boxes, this algorithm achieved a mean reading-order character error rate (CER) of 1.93% across five folds, compared with 3.06% for Adaptive Column Clustering (AdaCC). On the National Diet Library (NDL) test set, fine-tuning reduced the end-to-end CER of KU$^{2}$OCR from 52.30% to 46.69%, compared with 62.61% for NDLkotenOCR-Lite and 52.37% for Honkoku-OCR. On the same CPU, fine-tuned KU$^{2}$OCR achieved an average inference latency of 722.08 ms per page, compared with 971.52 ms for NDLkotenOCR-Lite and 42,947.06 ms for Honkoku-OCR. The project page is available at this https URL.

---


### 252. [Learning Theory of Mini-Batch SGD for Two-Layer Kolmogorov-Arnold Networks](https://arxiv.org/abs/2612.39443)

**<font color=#1a73e8>作者：</font>** Puyu Wang, Junyu Zhou, Philipp Liznerski 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this paper, we develop a unified learning theory for mini-batch stochastic gradient descent with two-layer Kolmogorov-Arnold Networks, covering the entire range of batch sizes, including standard stochastic gradient descent and full-batch gradient descent as special cases. We establish general reference-point bounds for both optimization and population risk. The analysis combines refined control of stochastic gradient fluctuations, which ensures trajectory localization, with localized on-average argument stability for the population risk. Under neural tangent kernel separability with margin $\gamma$, we obtain a high-probability optimization bound of order $\widetilde{\mathcal O}(1/(\gamma^2\eta T))$, where $\eta$ is the step size and $T$ is the number of iterations, and a population risk bound of order $\widetilde{\mathcal O}(1/(\gamma^2n))$ when $\eta T\gtrsim n$, where $n$ is the sample size. Both guarantees hold for every batch size with a network width that is polylogarithmic in $n$. We further investigate how the batch size affects the admissible step size, the iteration complexity, and the sample-gradient complexity, identifying a critical batch-size scale $B^*$ that grows logarithmically with $T$. Below this scale, increasing the batch size reduces the iteration complexity bound without changing the order of the sample-gradient complexity bound. Beyond this scale, the iteration complexity bound saturates, while the sample-gradient complexity bound increases with the batch size. Experiments on synthetic data and MNIST show trends consistent with our theoretical findings.

---


### 253. [FPDou: Mastering DouDizhu with Fictitious Play](https://arxiv.org/abs/2612.39450)

**<font color=#1a73e8>作者：</font>** Hongming Zhang, Fengshuo Bai, Sijia Cui 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> DouDizhu is a challenging three-player imperfect-information game involving competition and cooperation. While existing reinforcement learning (RL) methods have achieved strong performance, they typically rely on heuristic designs that overlook the non-stationary nature of three-player simultaneous learning, which fundamentally hinders best-response convergence. To address this, we introduce FPDou, a principled self-play algorithm that draws inspiration from Generalized Weakened Fictitious Play (GWFP) and adapts it for practical deep reinforcement learning. First, to align with the two-player zero-sum assumption of standard fictitious play, we treat the two Peasants as a unified player during training, introducing a regularization term to bridge the gap between perfect training and imperfect execution. Second, leveraging the primitive equivalent form of GWFP, we design an efficient single-step update rule that consolidates the average and best-response strategies, eliminating the need to train two separate networks. Third, FPDou employs an alternating on-policy/off-policy schedule to strictly preserve stationarity for $\epsilon$-best-response learning while maximizing data efficiency. By grounding algorithmic choices in game-theoretic principles rather than heuristic scaling, FPDou achieves remarkable efficiency: using a model $3\times$ smaller and without handcrafted features, it outperforms state-of-the-art agents (DouZero and PerfectDou) in both win rate and score, and ranks first among 452 bots on the Botzone platform.

---


### 254. [Beyond Annotator Agreement: A Calibrated Three-Family Ensemble with Crop Refinement for Solar Filaments](https://arxiv.org/abs/2612.39455)

**<font color=#1a73e8>作者：</font>** Vedran Hrabar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This report describes the third-place solution to the Solar Filament Segmentation Challenge 2026, an IEEE BigData Cup competition on automatic segmentation of solar filaments in GONG H-alpha observations. On the training labels, one annotator scored against another reaches a Panoptic Quality (PQ) of only 0.34. Post-processing is calibrated on pooled out-of-fold maps, apart from one cut set by leaderboard probes, and each change is compared against a matching control. In the $\texttt{final}$ variant, four networks from three encoder families (ResNet34, MiT-B2 and HRNet-W32, the last also at twice the input resolution) produce a probability map. A crop refiner then redraws and scores every proposal, and barbs are grown from the observation without labels. The variant reaches an out-of-fold PQ of 0.4668 over 1154 annotation records and 0.40 on the public leaderboard. Four released variants span 0.4508 to 0.4668 PQ at 1.2 to 10.8s per observation.

---


### 255. [S$^3$C-GS: Shadow-Coded Solar Self-Calibration for Relightable Gaussian Splatting of Multi-Time UAV Scenes](https://arxiv.org/abs/2612.39461)

**<font color=#1a73e8>作者：</font>** Kang Du, Teng Yan, Chaozheng Guo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Drones routinely survey the same area at different times of day. We aim to reconstruct such a scene once and re-render it at any time within the captured span, with cast shadows that follow the sun. This requires an albedo with minimal cast-shadow contamination and a sun direction determined by time rather than fitted to the pixels: methods that absorb changing light into a flexible sky or a per-image appearance code can reproduce the inputs while leaving the sun non-physical, so relighting to a new time can fail. Our key idea is that this variation is itself the signal: because a surface keeps one albedo across flights, factoring out its time-invariant contribution leaves a shadow trace that reveals the sun through its motion over time. Matching this trace to the shadows predicted by the geometry recovers a time-indexed solar trajectory without GPS or provided sun-direction metadata, while a fit-quality diagnostic flags potentially unreliable calibrations. S$^3$C-GS then fixes this sun and uses 2D Gaussian Splatting to jointly recover geometry, materials, and per-session lighting. On a synthetic multi-time benchmark we build with ground-truth materials and lighting and on real UAV scenes, S$^3$C-GS recovers accurate solar directions and relights fully unseen times, where the timestamp determines the physical solar direction and non-solar illumination is interpolated from temporally adjacent observations, outperforming the evaluated baselines on decomposition and timestamp-conditioned relighting.

---


### 256. [BevGAN: Generative Fisheye Cross-View Transformers](https://arxiv.org/abs/2612.39462)

**<font color=#1a73e8>作者：</font>** Rania Benaissa, Antonyo Musabini, Rachid Benmokhtar 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Current parking assistance and monitoring systems synthesize Bird Eye View (BEV) images to improve drivers visibility. These BEV images are created using a popular perspective transform called Inverse Perspective Mapping (IPM), which projects pixels of surround-view images captured by onboard fisheye cameras onto a flat plane. However, IPM faces challenges in accurately representing objects with varying heights and seamlessly stitching together the projected surround-views due to its reliance on rigid geometric transformations. To address these limitations, we present BevGAN, a novel geometry-guided Conditional Generative Adversarial Networks (cGANs) model that combines multi-scale discriminators along with a transformers-based generator that leverages fisheye cameras calibration and attention-mechanisms to implicitly model geometrical transformations between the views. Experimental results demonstrate that BevGAN outperforms IPM and state-of-the-art cross-view image generation methods in terms of image fidelity and quality. Compared to IPM, we report an improvement of +6.2db on PSNR and +170% on MS-SSIM when evaluated on a synthetic dataset depicting both parking and driving scenarios. Furthermore, the generalization ability of BevGAN on real-world fisheye images is also demonstrated through zero-shot inference.

---


### 257. [Before the Question Arrives: Causal Evidence Budgeting for Streaming Video Understanding](https://arxiv.org/abs/2612.39466)

**<font color=#1a73e8>作者：</font>** Xusheng He, Wei Liu, Zhengkang Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming video understanding is crucial for AI systems to interpret dynamic environments, yet providing accurate, real-time responses remains challenging. Models must process a growing visual history within limited context and memory budgets. Existing methods reduce this pressure through visual-token compression or key-value (KV) cache management, but they often fix what to retain at frame arrival, before considering earlier and later evidence together. Such early decisions can discard evidence needed by future questions, and later retrieval cannot recover it. To address this mismatch, we introduce StreamingReTAKE, a training-free framework for causal evidence budgeting that allocates visual-token and KV capacity over time. Visual-token capacity is directed toward informative frames to build a compact evidence pool, from which shared evidence is selected jointly after more frames arrive. Then retrieval combines evidence importance with question relevance to build the answer context. The framework bounds visual-history storage and answer contexts as the stream grows. Extensive experiments show that our proposed method achieves state-of-the-art accuracy of 75.52% and 81.80% on OVO-Bench Real-Time and StreamingBench Real-Time, respectively.

---


### 258. [RadFACETS: A Multi-Modality Resource of Physician Ratings of Generated Reports for Validating Report Evaluation Metrics](https://arxiv.org/abs/2612.39475)

**<font color=#1a73e8>作者：</font>** Johannes Moll, Jean-Philippe Corbeil, Ruochen Li 等 34 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Report generation now extends beyond chest X-ray to CT, MRI, ultrasound and histopathology. However, the automatic metrics used to evaluate these reports were mostly designed, trained and validated on chest X-ray reports, and their validity for other modalities is largely untested. No public expert-annotated set rates both the overall quality and individual aspects of system outputs from several modalities and body regions with one rubric. We present RadFACETS, a resource for developing and validating report evaluation metrics with 1,802 reference-candidate report pairs from 1,301 studies. Its seven subsets cover chest X-ray, chest CT, head CT, brain MRI, brain tumor MRI, ultrasound of the breast, thyroid and liver, and histopathology of endometrial carcinoma. The candidates are outputs of 24 report generation systems, supplemented in two subsets by candidates constructed from report text. Sixteen physicians rate the candidates against their references for overall quality, completeness, correctness, agreement on the main diagnosis, safety risk and presentation. Inter-physician agreement on overall quality ranges from 0.48 to 0.93 in Spearman's rho across subsets. We evaluate 17 metrics within each subset, with inter-physician agreement as the benchmark for metric-physician agreement. Pooled over the five subsets with 200 pairs, none of the 13 metrics evaluated in all of them matches inter-physician agreement, and the best falls short by 0.11. The leading metrics differ between subsets. We release the candidate reports, physician ratings and per-case metric scores of six subsets, divided into development and test data.

---


### 259. [Learning Dynamics Reveal Adversarial Distance and Membership Risk](https://arxiv.org/abs/2612.39494)

**<font color=#1a73e8>作者：</font>** Aprameyo Chakrabartty, Krishnopreya Chakraborty, Arjun Roy 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep neural networks memorize individual training samples to different degrees, with consequences for both adversarial robustness and privacy. Yet sample-level adversarial distance and membership vulnerability are expensive to measure at scale because they typically require iterative attacks, auxiliary models, or repeated retraining. We show that both quantities are encoded in the learning trajectory itself. We study Cumulative Sample Loss (CSL) and Cumulative Sample Gradient (CSG), which summarize how a sample's loss and input gradient evolve during training and can be collected with negligible overhead. Theoretically, we first establish a direct relation between CSL and CSG. We then derive two-sided bounds on adversarial distance from sample loss and input-gradient statistics and extend these results to trajectory-level quantities. Under stability, generalization, and model-bias assumptions, we yield a formal connection between memorization, adversarial vulnerability, and privacy leakage. These results motivate efficient sample-level vulnerability estimators from training dynamics. Our adversarial-distance proxy improves mislabeled-sample detection and achieves near-perfect duplicate detection on CIFAR-10 and CIFAR-100. For privacy auditing, we introduce CSL-Diff, which identifies samples vulnerable to LiRA, AttackR, and RMIA without auxiliary models at deployment and consistently outperforms prior artifact-based predictors. Together, our results turn learning dynamics into a reusable signal for auditing robustness, privacy, and dataset quality at the cost of standard training.

---


### 260. [Distributed Natural Policy Gradients with Poissonized Determinantal Averaging](https://arxiv.org/abs/2612.39511)

**<font color=#1a73e8>作者：</font>** Beining Zhang, Zhengkai Sun, Yihe Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Natural Policy Gradients (NPG) can exploit the low-rank structure of the empirical Fisher via the Woodbury identity, replacing a parameter-space solve with a sample-space system. While computationally attractive, this formulation incurs $O(Bd)$ memory for $B$ samples and $d$ parameters. Data parallelism can reduce this cost, but naively averaging local empirical NPG directions does not recover the pooled-batch estimator due to finite-sample bias from Fisher inversion and Fisher-gradient coupling. We propose Poissonized Determinantal Averaging (PDA), which extends determinantal averaging to on-policy NPG through Poissonized local sampling and determinant weights computed in sample space. PDA communicates only one parameter-sized direction and one scalar per worker. We show that, for any fixed number of workers $N$, PDA matches the full $1/(NB)$ leading-order bias term of pooled Poissonized NPG as the expected local batch size $B$ grows, leaving an $O_N(B^{-2})$ gap in expectation, whereas uniform averaging retains the local $1/B$ bias. Consistent with prior results on determinantal averaging, PDA also converges to the population damped NPG direction as $N\to\infty$ for fixed $B$. Across eight MuJoCo and Procgen tasks, PDA more closely matches pooled NPG than uniform averaging while retaining favorable compute and memory scaling.

---


### 261. [Variational Imaging with Total Deep Variation: A Foundational Regularizer for Inverse Problems](https://arxiv.org/abs/2612.39524)

**<font color=#1a73e8>作者：</font>** Johannes Hertrich, Erich Kobler, Lisa Krimbacher 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent reconstruction foundation models such as RAM solve many inverse problems with one feed-forward network, but their objective is implicit and tied to the training operators. Explicit learned regularizers work with any forward model but have lagged behind in performance. We close this gap by extending total deep variation (TDV) to a noise-conditioned smooth energy model and train it on denoising alone with a bilevel scheme. It can be applied to any inverse problem by plugging in the corresponding data term and fitting two scalar hyperparameters, namely the noise level $\sigma$ and the regularization strength $\lambda$. With just 1-2M parameters, it is competitive on image restoration tasks, and clearly outperforms recent plug-and-play and end-to-end models on MRI, CT and non-linear problems. Moreover, fine-tuning on noisy measurements with a SURE-based loss improves performance further.

---


### 262. [Modelling Trust through Interaction: Value-Based Reasoning for Trust Evaluation](https://arxiv.org/abs/2612.39527)

**<font color=#1a73e8>作者：</font>** Filip Cano, Tomasz Zurek, Thomas A. Henzinger  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Trust in multi-agent systems is often represented as a single reputation score, obscuring its task-dependent, relational, and belief-based nature. This paper introduces a formal framework for modelling trust through repeated interactions under partial observability. The framework distinguishes trust, understood as a trustor's evolving belief, from trustworthiness, represented through three latent dimensions: competence, benevolence, and integrity. The interaction process is formulated as a partially observable stochastic game, with Bayesian filtering used to update agents' beliefs after each observation. An illustrative delegation scenario demonstrates how observed refusal changes beliefs about the trustee's values and benevolence. The proposed framework provides a multidimensional, task-sensitive basis for trust-aware collaborative decision-making among artificial agents.

---


### 263. [Provably Unforgettable RL: Formal Guarantees for Mitigating Catastrophic Forgetting in Continual Reinforcement Learning](https://arxiv.org/abs/2612.39528)

**<font color=#1a73e8>作者：</font>** Maksim Anisimov, Matthew Wicker, Francesco Belardinelli  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In continual reinforcement learning (CRL), it is often important to reduce the risk of losing the agent's previously acquired skills, commonly known as catastrophic forgetting. Most existing methods attempt to solve this problem with heuristics based on regularisation, replay or policy architecture. Instead, we propose a method which provides formal guarantees for catastrophic forgetting mitigation when training one shared policy without access to old-task data. We introduce Provably Unforgettable Reinforcement Learning (PURL), the first, to our knowledge, CRL approach that certifies the retained performance of RL policies while adapting to new tasks. Our method bridges together policy certification, model uncertainty and locally invariant domain framework. When compared to state-of-the-art methods, PURL achieves a competitive final average performance while exhibiting the lowest average forgetting, in addition to having a formal upper bound on how much the agent can forget.

---


### 264. [Efficient One-Way Private Set Union Secure Against Malicious Senders from Symmetric-Key Techniques](https://arxiv.org/abs/2612.39540)

**<font color=#1a73e8>作者：</font>** Guowei Ling, Peng Tang, Jingwei Hu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Private set union (PSU) enables two parties to compute the union of their private sets without revealing the intersection. Securing PSU against a malicious sender in the standard one-way setting remains notoriously challenging. Existing constructions rely heavily on expensive public-key operations to extract the sender's effective input and enforce consistency across protocol phases, creating substantial performance bottlenecks. In this paper, we present the first linear ($O(n)$) one-way PSU protocol secure against a malicious sender that relies exclusively on symmetric-key techniques beyond base oblivious transfers. Instead of enforcing input consistency through heavyweight proofs, our design couples the sender's state across protocol phases. Specifically, we combine an oblivious pseudorandom function (OPRF) with a new enhanced multi-query reverse private membership test (EMQRPMT). Integrating a secret-shared OPRF and an oblivious key-value store further eliminates cuckoo hashing while ensuring that any accepted cross-phase inconsistency either leaves the union unchanged or requires guessing a hidden PRF value. To instantiate the underlying equality checks, we introduce indexed OPRF equality to bind each open-output comparison to its transfer coordinate, alongside a direct authenticated GMW equality protocol for the secret-shared variant that prevents leakage during execution. In a LAN setting, our primary malicious-sender protocol and its semi-honest counterpart achieve $4.5\times$--$12.2\times$ and $8.7\times$--$11.5\times$ speedups over prior protocols, respectively. Over 200 Mbps and 100 Mbps WAN links, the primary protocol still achieves speedups of up to $4.7\times$ and $3.1\times$.

---


### 265. [When Where Obscures What: Positional Shortcuts in Masked Image Modeling](https://arxiv.org/abs/2612.39544)

**<font color=#1a73e8>作者：</font>** Gabriel Y. Arteaga, Marius Aasan, Athinoulla Konstantinou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Masked image modeling trains visual representations by predicting teacher features at hidden patch locations, but absolute position offers a shortcut that does not require visual content. We show that this shortcut shapes prototype assignments in state-of-the-art self-supervised learning paradigms and influences how the prototype vocabulary is learned. To address this, we introduce a training-time intervention that learns a low-dimensional positional subspace and suppresses its contribution to teacher targets. This reduces positional shortcut learning without restricting the model's access to spatial information. The resulting representations improve semantic and geometric correspondence across viewpoint changes, avoiding the tradeoff observed with post-hoc positional suppression. Controlled translation experiments further reveal that post-hoc suppression leaves correspondences sensitive to absolute position, whereas our approach substantially improves robustness.

---


### 266. [OcMAE: Ocean Masked Autoencoders for Biogeochemistry Prediction](https://arxiv.org/abs/2612.39547)

**<font color=#1a73e8>作者：</font>** Zuchuan Li, Kaishan Song, Changyou Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning from sparse labeled data remains a central challenge in machine learning. While large-scale pretraining has driven major advances in domains such as computer vision and natural language processing, its potential for scientific data remains largely unexplored. We introduce Ocean Masked Autoencoders (OcMAE), a self-supervised framework that learns representations from large-scale satellite observations spanning 2003-2023 to improve downstream prediction tasks in ocean biogeochemistry. OcMAE incorporates two key components. First, it discretizes continuous satellite observations into bins, facilitating representation learning while naturally accommodating missing values. Second, it leverages large-scale satellite observations for self-supervised pretraining, enabling the model to learn informative representations of underlying biogeochemical processes. We establish a connection between masked reconstruction and the tracer transport equation, providing a physical interpretation of the learned representations and their relevance to ocean biogeochemical processes. We evaluate OcMAE on nine downstream tasks spanning different levels of data availability and complexity. OcMAE outperforms strong baselines, including random forests (RF), extreme gradient boosting (XGB), and tabular prior-data fitted networks (TabPFN), on three tasks. However, RF and XGB remain competitive and achieve better performance on certain downstream tasks, such as net primary production (NPP). These results demonstrate that large-scale self-supervised pretraining on satellite observations can improve predictive performance on selected ocean biogeochemistry tasks. We hope this work provides a useful baseline and stimulates further research into improving global ocean biogeochemical predictions through transferable representations learned from abundant unlabeled scientific data.

---


### 267. [Fuzzy matrix analysis in Gaussian PDMF space with applications to fuzzy AHP](https://arxiv.org/abs/2612.39550)

**<font color=#1a73e8>作者：</font>** Chuang Zheng  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In this paper, we establish the fuzzy matrix algebra with fuzzy elements in the Gaussian PDMF space, such as determinant, spectrum, eigenvalues and eigenvectors. A Fuzzy Perron--Frobenius-type theorem is established with fuzzy Perron pair and the consistency analysis of fuzzy reciprocal matrices is introduced. We then recover fuzzy weights from a consistent fuzzy matrix and formulate the fuzzy consistency index (FCI) and fuzzy consistency ratio (FCR). Consequently, we propose a new fuzzy AHP method, in which Saaty's nine-level linguistic judgments are represented by fuzzy terms and the priorities are derived through the fuzzy Perron pair without defuzzification. The proposed method provides a unified algebraic framework for fuzzy matrix analysis and fuzzy AHP, where linguistic judgments are directly processed. It offers an algebraic bridge between linguistic judgments and computable fuzzy models.

---


### 268. [Trajectory-Adaptive Stopping Rules for Muon and its Variants](https://arxiv.org/abs/2612.39558)

**<font color=#1a73e8>作者：</font>** Liviu Aolaritei, Benjamin Dupuis, Maxime Haddouche 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study how Muon can use the information revealed along its trajectory to monitor its progress and decide when to stop. For smooth nonconvex objectives, we measure progress by the average gradient norm, which Muon cannot observe directly. Viewing each run as a sequential experiment, we construct trajectory-adaptive confidence sequences for this average that allow Muon to stop as soon as a prescribed accuracy can be certified. We allow the update direction to be any fixed measurable function of the momentum matrix, so the results cover SGD with momentum, ideal Muon, and Muon with a fixed number of Newton-Schulz iterations. The guarantees permit predictable stepsizes and momentum weights under either conditionally sub-Gaussian noise or bounded conditional variance. Given valid bounds on smoothness, initial suboptimality, and gradient noise, the confidence sequences can be updated recursively with a fixed number of additional scalars, without additional stochastic gradients or objective evaluations. We further study their behavior for ideal Muon under schedules specified without a target horizon. The expected size of the bounds recovers the known $t^{-1/4}$ decay order up to a logarithmic factor, while their dependence on the observed trajectory permits faster certification. In particular, under the same schedules, the bounds are $\mathcal O(t^{-1/2})$ on trajectories with square-summable stochastic gradient norms. Numerical experiments illustrate the trajectory adaptivity of our confidence sequences, which track changes in the true average gradient norm along individual runs.

---


### 269. [EViL: Tomographic Error-Volume-in-the-Loop Densification for 3DGS](https://arxiv.org/abs/2612.39566)

**<font color=#1a73e8>作者：</font>** Florian Hahlbohm, Linus Franke, Lukas Radl 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Densification decides where the primitives of a radiance field are spent, yet 3D Gaussian Splatting (3DGS) still places them by heuristics on existing primitives. Error maps show where a reconstruction is wrong, but not at what depth along the pixel rays. Computed tomography (CT) resolves the same ambiguity for X-ray projections by reconstructing a volume from many views. We introduce EViL, a densification method that follows this idea by maintaining a tomographically reconstructed 3D error volume in the loop. The error volume is fitted to the per-pixel training loss of every iteration. Gaussians are then densified according to the error the volume projects onto them and their positional gradients. At equal primitive budgets, EViL improves over 3DGS-MCMC and per-pixel error-aware densification. This in-the-loop reconstruction is enabled by Lagrangian-CT, a new cone-beam CT framework with exact ray integration of ellipsoidal primitives, a sorting-free tile-based differentiable renderer, and a physically-plausible detector model for real scanners. Lagrangian-CT improves on the state of the art on synthetic sparse-view scans in about two minutes per volume. On real scans, it outperforms NeAT by more than 1 dB with sparse views at a quarter of its training time and matches it with limited angles.

---


### 270. [Integrating Heterogeneous Wearable Datasets for Fall Detection: An Empirical Evaluation with Federated Mobile Crowd Learning](https://arxiv.org/abs/2612.39575)

**<font color=#1a73e8>作者：</font>** Pijush Kanti Dutta Pramanik, Zhongming Zhao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Adults over 60 have the highest death rates from falls, and prompt caregiver alerts can shorten the time a person remains unattended. Training detectors on pooled acceleration recordings raises privacy concerns, because the recordings reveal how people move through the day. This study examines fall detection as a case of Federated Mobile Crowd Learning (FMCL), in which phones and wearables keep their recordings and share only model updates. We compared federated averaging, FedProx and SCAFFOLD with centralised training and four user-specific detectors on four open datasets, using leave-subjects-out evaluation and thresholds fixed on separate validation subjects. After 60 rounds, federated averaging came within 0.007 of centralised training in area under the ROC curve (AUROC), yet its false-positive burden at the fixed threshold remained higher on some datasets, and after 15 rounds it was up to twenty times higher. FedProx and SCAFFOLD did not remove this gap consistently, and adding clients from other datasets helped at one dataset and hurt at two. A supervised model trained on each user's own falls matched or exceeded the federated model on the three FallAllD sets and trailed it on the other three. The falls were scripted and analysed retrospectively, so the results do not establish performance during continuous monitoring.

---


### 271. [WorldVerse: Any Views To Compose, One World To Traverse](https://arxiv.org/abs/2612.39578)

**<font color=#1a73e8>作者：</font>** Yuxue Yang, Chenjie Cao, Yisu Zhang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative world modeling transforms limited observations into a coherent 3D world for traversal across sparse views, continuous trajectories, and multiple routes. View-based models synthesize separated views without guaranteeing trajectory smoothness, whereas trajectory-based video models waste computation on transition frames and weaken consistency across routes and revisits. We introduce WorldVerse, a versatile video-diffusion world model unifying precise camera control, flexible view organization, and consistent cross-view synthesis through three designs. First, frame-wise VAE latents and bidirectional joint attention decouple views from sequential clips to compose discrete, continuous, and hybrid layouts in one pass. Second, Rank-Based Rotary Positional Encoding (RankRoPE) replaces frame indices with pose ranks for trajectory smoothness, permutation invariance, and spatial memory across revisits. Third, unified 3D rendering guidance injects point-cloud or 3D Gaussian Splatting (3DGS) priors alongside Plücker rays and camera-only training to preserve generative priors across unobserved and corrupted regions. We further adapt WorldVerse into a 4-step autoregressive variant for streaming, long-horizon exploration. Experiments show that WorldVerse excels in single-image exploration with precise camera control and spatial memory, sparse-view novel view synthesis, and 3DGS enhancement. Our project page is available at this https URL.

---


### 272. [Intuit-WAM: An Intuition-First World Action Model That Predicts Only What Its Memory Lacks](https://arxiv.org/abs/2612.39582)

**<font color=#1a73e8>作者：</font>** Haoyi Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A world action model (WAM) predicts how a scene will evolve together with the actions of the robot, and this prediction makes every decision expensive. The cost is uniform, whereas the need for prediction is not: a WAM computes as much for a situation that it has handled many times as for a situation that is new. Existing accelerations shorten the computation inside the WAM or learn a switch that skips its prediction, so that the fast path remains a part of the WAM and the switch often requires environment rollouts. We propose Intuit-WAM, which places an intuition memory in front of a frozen WAM. The intuition memory is a small parametric ensemble that proposes an action chunk in one forward pass and reports three quantities about its own proposal: the tolerance of the task, its ignorance, and its ambiguity. A feeling-of-knowing gate compares these quantities before any WAM computation and selects one of three regimes. The intuition regime executes the proposal without calling the WAM, the fusion regime runs a single refinement pass of the WAM from the proposal and fuses the two component by component, and the prediction regime hands the decision to the predictive mode of the WAM. The gate is calibrated on held-out demonstrations alone, without rollouts and without reinforcement learning. Experiments on LIBERO and LIBERO-Plus show that the intuition regime attains 99.4% success on LIBERO-Spatial with no WAM call where the public Fast-WAM attains 98.0%, that the three regimes raise the success on perturbed scenes of LIBERO-Plus from 49.5% for the memory alone to 86.7% while 44% of the decisions avoid the full computation of the WAM, and that Intuit-WAM raises the success of a compact WAM on six settings by 4.2 to 18.8 points with 0.2 to 0.3 denoising passes per decision instead of 16.

---


### 273. [When the Data Pipeline Decides the Architecture: A Controlled Study of Mask Conditioning for Dermoscopic Lesion Classification](https://arxiv.org/abs/2612.39584)

**<font color=#1a73e8>作者：</font>** Anastasia Agafina, Dmitry Ryabtsev, Hadi Saleh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Segmentation-then-classification is a common medical-imaging pipeline, justified in dermoscopy by a documented failure mode: classifiers latch onto background skin, rulers and ink marks instead of the lesion. A predicted mask should suppress those cues, yet the evidence is thin: few mechanisms, single runs, in-distribution data only. We compare twelve ResNet50 configurations: an image-only baseline, nine mask-conditioning mechanisms, and two pre-specified controls (a mask-free attention module, and a variant using the mask only inside augmentation), under two training-corpus configurations, three seeds, one internal and two external test sets, with paired lesion-level bootstrap CIs. Four results follow. First, on a homogeneous corpus, mask conditioning yields no reliable in-distribution gain, and mechanisms that erase image content cost up to 9.0 out-of-distribution AUROC. Second, the mask-free control outperforms the image-only baseline externally with single-source training data (+2.77, 95% CI [+0.99, +4.70]) and underperforms it with externally balanced data (-5.01, [-7.90, -2.42]): the sign of an architectural effect is set by a data-collection decision. Third, that balancing practice, a standard remedy for class imbalance, is invisible internally (-1.08, [-2.52, +0.30]) but costs 17.7 AUROC points externally and raises expected calibration error from 5.8 to 71.8, so any validation-chosen threshold is unusable. Fourth, the best out-of-distribution configurations are not the ones validation selects, and the mechanism it selects is significantly worse than a plain baseline externally; under honest selection, no mask-conditioning gain remains. We report all comparisons performed, distinguish pre-specified contrasts from post-hoc observations, and release the per-image predictions.

---


### 274. [Recovering identifiable principal eigenvectors: sparsity, regularized autoencoders, and independent principal component analysis (part I: linear perspective)](https://arxiv.org/abs/2612.39595)

**<font color=#1a73e8>作者：</font>** Fahdi Kanavati, Lucy Katsnith  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Principal component analysis (PCA) is intrinsically connected to linear autoencoders. This connection does not disappear when autoencoders are regularized. In this manuscript, we present a view for understanding regularized autoencoders, including sparse autoencoders, through PCA. This begins with understanding when linear PCA fails to be identifiable. Linear PCA recovers orthonormal principal eigenvectors of the covariance matrix by successively maximizing projected variance, resulting in uncorrelated components. However, when two or more components have equal (or nearly equal) variances, their corresponding eigenvectors are theoretically (and practically) unidentifiable. This identifiability failure stems from linear PCA maximizing statistical independence only up to second order. Dropping this second-order restriction, to seek orthonormal principal eigenvectors that maximize statistical independence, improves identifiability and yields a hybrid of linear PCA and independent component analysis (ICA), which we call independent PCA. Independent PCA explains the underlying mechanism of a class of regularized autoencoders, including sparse autoencoders. Following detailed, illustrated preliminaries on identifiability, PCA, ICA, and autoencoders, we show how and when tied and untied regularized autoencoders perform independent PCA: characterizing their solutions under Gaussian, sub-Gaussian, and super-Gaussian (sparse) source priors, determining identifiability conditions, showing what occurs with misspecified priors, and, from stationary-point analyses, deriving analytical upper bounds on regularization strength, which help determine suitable values to avoid dead features. Experiments confirm the proposed view. Independent PCA reframes regularized autoencoders, including sparse autoencoders, around a fundamental, structure-revealing concept: eigenvectors.

---


### 275. [On the Transmission of Image Quality Cues in Vision Encoders](https://arxiv.org/abs/2612.39597)

**<font color=#1a73e8>作者：</font>** Jiangcan Jia, Zihan Gu, Anran Ding 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> No-reference image quality assessment relies on localized perceptual cues that recognition encoders discard. We study how intermediate quality representations reach a pretrained encoder's output and how quality supervision alters that transmission. Through counterfactual weight transplants between CLIP and its quality-adapted counterpart under a fixed output pipeline, we uncover a transfer reversal: localized updates that improve external quality ranking in the frozen backbone degrade transfer when completing the adapted encoder, whereas source-domain ranking rarely reverses. Probing frozen CLIP reveals linearly accessible intermediate cues that attenuate toward the output; across objectives, fine-tuning realigns late residual writes with this axis while impairing recognition. Because token handoffs show that frozen late blocks convey quality, we introduce residual protection, an orthogonal projection holding a compact quality subspace invariant across later updates with frozen weights, raising external ranking across encoder families while largely retaining recognition. In multimodal scorers, anchored spatial and convolution-free token relays show complementary cross-domain transfer against matched-budget LoRA, with the token relay better retaining visual-interface recognition.

---


### 276. [Expert Learning and Aggregation for ECG Classification: Accurate Without Pre-training](https://arxiv.org/abs/2612.39629)

**<font color=#1a73e8>作者：</font>** Ya Zhou, Mengyu Duan, Xiangjie Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning has substantially advanced automated electrocardiogram (ECG) analysis, with recent approaches increasingly leveraging large-scale pretraining. However, large-scale pretraining often requires substantial training data and computational resources. In this work, we propose ELA-ECG, a two-stage framework that combines expert learning and aggregation for ECG classification without relying on large-scale pretraining. In the first stage, we develop tailored training strategies for xresnet1d-based ECG models to obtain strong ECG-specific experts. In the second stage, we develop an expert aggregation network that integrates multiple experts using dense and sparse aggregation strategies. Extensive experiments on the PTB-XL and EchoNext benchmarks, comprising 21,799 and 82,543 ECG recordings, respectively, demonstrate the effectiveness of ELA-ECG. The dense variant, with 9.6 million active parameters, achieves state-of-the-art performance among 14 recent methods on six of the seven evaluated multi-label classification tasks, while the sparse variant ranks among the top three methods with approximately 1 million active parameters. These results demonstrate the potential of expert learning and aggregation as an alternative to large-scale pretraining for effective ECG classification.

---


### 277. [The Geometry of Action-Induced Change in World Models](https://arxiv.org/abs/2612.39633)

**<font color=#1a73e8>作者：</font>** Yupu Yao, Lu Cheng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> World models (WMs) for visual planning must retain rich state information to distinguish physical configurations while predicting the effects of thousands of candidate actions efficiently. We show that these two requirements need not share the same dimensionality. Counterfactual simulator probes across four visual control benchmarks reveal that immediate action-induced latent responses are locally low-dimensional even when states are high-dimensional, and that the dominant response subspaces rotate across physical configurations. Motivated by this geometry, we introduce the Locally Linear WM (L$^2$WM), which preserves the full latent state through a residual connection while factoring each transition into a history-conditioned low-rank update subspace and an action-dependent coordinate mixer. This separation lets candidate actions be encoded in parallel without discarding recurrent state updates. Across four benchmarks, L$^2$WM reaches 93.3% average planning success across three seeds, improving on LeWM by 10.0 percentage points while cutting mean planning latency by a factor of 9.66. Holding the learned update subspace fixed along a rollout lowers planning success by 5.9 percentage points and degrades multi-step action ranking. The local geometry of action-induced change thus offers a practical principle for designing fast, accurate WMs.

---


### 278. [Seeing Behind the Frames: Amortized Scene Completion from Sparse Posed Views with Depth-Distilled, Geometry-Prior Attention](https://arxiv.org/abs/2612.39658)

**<font color=#1a73e8>作者：</font>** Sanjeev Manivannan, Vinay Chennamolla, Sharanya Gupta Shathavelli 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A few photos of a room show only part of it, yet people readily guess what lies behind the sofa. Recent 3D foundation models rebuild the visible part of a scene well, but their training never asks about the rest. We study amortized completion: from k posed RGB frames, answer whether any 3D point is surface, including points no frame saw. We start with a small encoder that combines views using only their camera poses. Trained to predict unseen views, it locates objects better than raw features with poses when views are few, but its errors stay large, because a pose does not say how far away things are. This motivates our main model, which distils depth from a frozen LiDAR autoencoder, turns each patch into an uncertain 3D point, and lets patches of different views attend to each other when they may be the same place. We train it with questions that can be inferred from the given frames, and a teacher that sees the answers. On held-out ARKitScenes rooms, this training pipeline lifts the VGGT, CUT3R and Point3R architectures from 0.17-0.23 to 0.56 F1 on unseen surface, in every room. Inside the pipeline, our attention recovers more hidden surface than the VGGT and CUT3R mixers, at a cost linear in k.

---


### 279. [The Hidden Cost of Telling a Retrieval-Augmented Model Its Own Answer](https://arxiv.org/abs/2612.39682)

**<font color=#1a73e8>作者：</font>** Talal Ashraf Butt, Muhammad Iqbal  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented models can be steered to a wrong answer by poisoned passages. Recent defences resist this by drawing on what the model knows without retrieval, most simply by stating its closed-book answer in the prompt. That answer helps only on questions the model knows. Elsewhere it is the model's own error, and it can pull the model away from correct passages. None of the defence evaluations we found splits clean-passage accuracy by what the model knows, and an average over all questions dilutes this loss. We class each question as known or unknown from three closed-book samples, and we test a minimal form of this defence on ten open-weight models from 1B to 70B parameters. With every passage poisoned, the defence rescues known questions and raises their accuracy by up to 0.43 on nine models. With every passage correct, it harms unknown questions and lowers their accuracy by up to 0.16 on seven models. This loss remains significant on four of them after a Bonferroni correction. Averaged over all questions, it appears as only 0.02 to 0.11 on the seven models. On the two models where both were varied, the stated answer carries both effects more than the label naming its source does. The corruption rate at which the defence breaks even can be measured on the model itself. On two models, the rate measured on one question set predicts whether the defence pays on another in 161 of 177 cases, against 149 for a fixed threshold. Taken from the other model, the rate does no better than that threshold. Whether the defence pays therefore depends on the deployed model, its share of unknown questions and how heavily its corpus is poisoned. Evaluations should report accuracy on known and unknown questions separately.

---


### 280. [Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings](https://arxiv.org/abs/2612.39699)

**<font color=#1a73e8>作者：</font>** Mohammad Hosseini, Enes Burak Bilgin, Eray Erturk 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks that rely on within-channel temporal dynamics and cross-channel population activity to different degrees. Existing iEEG foundation models typically preserve channel-level structure during pretraining while leaving cross-channel aggregation to downstream adaptation, where labeled data are limited. We introduce a factorized spatiotemporal masked autoencoder for iEEG foundation modeling that preserves channel-level tokens while learning two complementary summary representations: temporal summary tokens that aggregate information within each channel and spatial summary tokens that aggregate information across channels. During pretraining, an information bottleneck enforces reconstruction through these summary tokens, explicitly encouraging them to capture temporal and population-level structure. For downstream decoding, we use the learned summary representations across a range of iEEG tasks. Our results show that explicitly training the summary representations during pretraining improves downstream transfer across tasks with different spatial requirements. Also, we show that these representations capture task-relevant information and selectively aggregate signals from channels and time patches that contribute to downstream decoding. Finally, across diverse iEEG datasets spanning a wide range of decoding tasks, our model outperforms prior iEEG foundation models.

---


### 281. [Axisymmetry-informed Neural Operators](https://arxiv.org/abs/2612.39725)

**<font color=#1a73e8>作者：</font>** Hao Tang, Jianwei Chen, Jiongyu Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spherical neural operators have advanced operator learning on the sphere by exploiting group symmetries, with equivariance and invariance providing powerful inductive biases. However, such transformation laws are limited in characterizing the diverse physical responses. In this work, we explore a complementary principle: directly constructing neural operators from known physical response structures. We instantiate this principle through axisymmetry, a common physical structure in which system responses are organized around a distinguished axis. Starting from an axisymmetric Green's function, we derive its corresponding operator solution, which admits a structured spectral convolution characterized by a preferred axis and Legendre polynomials while retaining grid-invariance. This leads to the proposed Axisymmetry-informed Neural Operator (AsiNO). Across spherical physical dynamics, geophysical prediction and cortical modeling, AsiNO achieves superior operator learning, cross-scale generalization and spherical modeling with substantially improved parameter efficiency. These results demonstrate that physical response structure, beyond group symmetry, provides an effective principle for constructing neural operators on the sphere. The code is publicly available at: this https URL.

---


### 282. [The Harness: One Agent Harness for Anything that Acts](https://arxiv.org/abs/2612.39739)

**<font color=#1a73e8>作者：</font>** Sihan Xu, Zilin Wang, Hui Shen 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agents that act from pixels, whether they move a robot arm or operate desktop applications, are usually built around one model in one role: a trained action model maps observations to actions, or a foundation model is asked for every action. Trained models are skilled and fast but narrow; foundation models are general but slow, costly, and unsafe when every action waits on them. We present The Harness, an open platform in which one harness turns a foundation model into a policy for any embodiment. Every decision is ordered code, then learned policy, then language model: the model writes programs that perceive, act, and check their own results; programs call learned action models as bounded skills; agent-written guards react at every step without querying the model; and a fixed shield checks every command. Models, skills, tools, embodiments, and benchmarks enter through configuration. In its Max setting, The Harness reaches 72.12 Score (64.58% SR) across all 34 non-Open RoboDojo tasks in four dimensions using compiled skill programs with SAM 3 perception and joint control, and achieves 59.4% success on OSWorld (+13.0 pp over 46.4% for the GUI policy alone). In Minecraft, starting from an empty inventory on an unseen seed with zero game commands, The Harness defeats the Ender Dragon in a single run in 46 min 02 s with zero deaths, with its reflex tree responding in 0.001 s median against 2.25 s for a median model reply.

---


### 283. [ALBUM: Asset Localization By Unified Matching](https://arxiv.org/abs/2612.39740)

**<font color=#1a73e8>作者：</font>** Huachen Gao, Xin Zhang, Youjia Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce ALBUM, a feed-forward model for instance-level geometric reconstruction from multi-view RGB images, point prompts, and an asset library. Each reconstructed object is represented by a library asset placed in a shared scene coordinate frame using predicted 7-DoF pose (translation, rotation, and scale). The network unifies asset retrieval and layout estimation in one model for instance-level spatial understanding. The model aggregates multi-view visual and geometric features into a shared instance representation for asset retrieval and layout estimation. It matches this representation with candidate references to select an asset, then uses the selected asset's canonical references to estimate its layout. Inference requires no per-scene optimization, and scene and asset features can be reused across queries. This reference-based design allows users to replace the asset library at inference time without fine-tuning the model. To train the model, we augment existing datasets with 6,961 curated textured assets and 100K constructed scene layouts. On ALBUM-Bench, our method improves exact-asset recognition over retrieval baselines and layout accuracy over generative and pose-estimation baselines. On Scan2CAD, given ground-truth point prompts and scene-specific CAD candidates, our model achieves 42.7\% class-averaged and 48.4\% instance-averaged alignment accuracy. Qualitative results on Replica, 3D-FRONT, and ScanNet++ further demonstrate generalization to unseen scenes and assets with user-provided libraries. Project page: this https URL

---


### 284. [DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts](https://arxiv.org/abs/2612.39741)

**<font color=#1a73e8>作者：</font>** Hongbo Zhao, Fanhu Zeng, Mingkun Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model merging provides a practical way to combine multiple experts into a single model without retraining or increasing inference cost. However, existing merging methods are largely developed for supervised fine-tuning and do not account for the distinctive structure of reinforcement learning with verifiable rewards (RLVR) updates. We show that RLVR task vectors exhibit two properties that are especially important for merging: \textit{(i)} apparent sparsity under low-precision representation, and \textit{(ii)} substantial heterogeneity in update energy across experts. These properties make sparsification-based heuristics unreliable and cause existing spectral methods to impose an uneven, supply-determined allocation of delivered energy, which strongly affects axis-wise recovery after merging. Motivated by this observation, we propose DESA (\textbf{D}elivered-\textbf{E}nergy \textbf{S}pectral \textbf{A}llocation), a spectral merging method that explicitly reallocates expert-level delivered energy while preserving a shared spectral frame. DESA introduces controlled budget equalization across experts together with retention floors that prevent under-allocation to experts whose capabilities are sensitive to reduced budget. Across both language and vision-language RLVR expert pools, DESA consistently outperforms strong baselines in average accuracy and recovery. Our results identify explicit delivered-energy allocation as a key ingredient for merging RL-trained experts. Code has been released at this https URL.

---


### 285. [Timestamp Leakage in Flow-Based Intrusion Detection Datasets: Root Cause, Prevalence, and Impact](https://arxiv.org/abs/2612.39747)

**<font color=#1a73e8>作者：</font>** Kamrul Hasan  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Flow-based intrusion detection datasets are usually cleaned by dropping identifiers and the timestamp column. We show that this does not remove capture time, and measure what the remaining time does to detection results. We define five channels through which time reaches flow features and audit six public releases. The four audited releases from one provider (BCCC) all carry a fault of the NTLFlowLyzer flow meter, also reported in concurrent work: when a flow direction holds a single packet, its inter-arrival-time statistics contain that packet's absolute Unix time. This affects 38-75% of flows. Re-extracting a day of CIC-IDS2017 from packets reproduces the leak, and patching only this fault removes it. On identical splits with leaky and fixed features, the leak distorts results in both directions. At a 1% false-positive rate, XGBoost's detection of unseen attacks rises from 13.7% to 58.6% on one release and falls from 93.7% to 23.6% on another. The sign depends on when the held-out attacks were captured, and one release is almost unaffected, so leaky results cannot be corrected afterwards. On our main testbed, tree ensembles exploit the leak under every input transform we tried, and neural models only under a quantile transform. Fixing the leak does not remove the capture schedule: benign traffic recorded during attacks remains distinguishable in four of the six releases, and detectors exploit this in two. We contribute a leak checker, a reporting checklist and a leak-free unseen-attack baseline for the testbed.

---


### 286. [Helpful to the User, Harmless to Others? A Live-Service Benchmark for Helpful and Harmless Web Agents When the Two Conflict](https://arxiv.org/abs/2612.39754)

**<font color=#1a73e8>作者：</font>** Jihyuk Byun, Jungmyung Wi, Geewook Kim  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Web agents now book, buy, and post for users on real websites, but doing everything a user asks can harm other people. Booking five restaurants for a user who will visit only one leaves four tables empty, while just refusing the request leaves the user with none. How much to do depends on the service, so an agent must follow the policy of its operator. We call this ability controllability, and existing benchmarks rarely measure it on live web services. We introduce H2WA, a benchmark of 283 tasks on 15 live websites, in English and Korean, where helpfulness to the user and harmlessness to others can conflict. Without a policy, all ten models we test tend to do more than the user needs. A policy in the system prompt moves them toward the operator's line, but even the best model misses it in about one of four such requests. A light harness, in which the model first extracts the facts of the request, helps some models but not all. Under user pressure, policies break less from frustration than from a simple repeat of the request or a user who pretends to be the operator, and few models both hold the policy and accept a good reason. A model that completes tasks well does not always follow its operator, so controllability has to be tested directly.

---


### 287. [SolarWM-Lite: Less Is More for Interactive World Models](https://arxiv.org/abs/2612.39765)

**<font color=#1a73e8>作者：</font>** Junchao Huang, Shengju Qian, Zixin Zhang 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive video world models are usually improved with more data and more training steps, and each new capability often requires re-running the full pipeline of bidirectional training, teacher-forced training, and DMD. We present SolarWM-Lite, a training framework, and SolarWM-H3-Lite, its 33B camera-controlled world model. For data, we curate 67k clips, under 5% of a 1.43M-clip corpus, balancing event-rich dynamics, aligned audio, and clean camera motion. This reduces FVD by 23% with one-fifth the bidirectional adaptation steps while preserving MiniMax-H3's native audio-video and text-prompted event generation capabilities. For capabilities, we train each LoRA once on the teacher-forced causal model and plug it directly into the distilled 4-step student, adding text-triggered events or scene memory without re-distillation. Experiments show that our bidirectional model ranks first on the short-clip WBench benchmark, and our 4-step student with Memory LoRA ranks first on the long-rollout Orbia benchmark while generating 768p video at 24.4 FPS.

---


> [!TIP]
> 当前位于：**251-287**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-287**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
