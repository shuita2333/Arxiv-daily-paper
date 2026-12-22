# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**501-550**（第 11/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | **501-550** | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

---

### 501. [The Shape of Forgetting: Modeling Retrained Outputs for Machine Unlearning](https://arxiv.org/abs/2612.34452)

**<font color=#1a73e8>作者：</font>** Alessio Mora, Paolo Bellavista  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine unlearning is commonly evaluated against an oracle model retrained without the data to be forgotten. In this paper, we empirically investigate whether the outputs of such a retrained model on forget samples can be approximated using only the original model and forget data. This is particularly relevant when retain data, i.e., the original data excluding the forget samples, are no longer available. We study recurring patterns in the transformation from original to retrained outputs by decomposing it into four questions: which forget samples change argmax, which class loses probability mass, how much mass is removed, and where it is redistributed. We observe that uncertainty predicts argmax-change propensity, removed mass concentrates on the original top-1 class in high-accuracy regimes, gained mass favors high-ranked alternatives, and even argmax-stable samples require calibration. Based on these observations, we construct synthetic retrained targets and distill an unlearned model directly on forget data. An extensive set of experiments on Food-101, Oxford Pets, Stanford Cars, CIFAR-100, Tiny-ImageNet with ResNet-18, DeiT-T, and ViT-S evaluate the approach in forget-only regimes with different fractions of removed samples. We show that an unlearned model distilled from the proposed synthetic targets achieves a favorable tradeoff between forgetting, utility, and distributional alignment: across random 10% and 20% forgetting settings, it generally tracks the retrained model more closely than competing forget-only baselines on forget samples, as measured by Kullback--Leibler (KL) divergence, total variation (TV) distance, and Jensen--Shannon divergence (JSD). It remains competitive in test accuracy and membership-inference evaluation and is substantially faster than retraining.

---


### 502. [Small Generative Models Learn Better in Latent Coordinates Shaped by Large Ones](https://arxiv.org/abs/2612.34467)

**<font color=#1a73e8>作者：</font>** Shiyu Chen, Jinjia Zhou  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A frozen visual tokenizer often serves generative models of different sizes. We adapt its latent coordinates without changing reconstruction. During joint training, a model's prediction errors shape an invertible linear interface with 295K degrees of freedom. On class-conditional ImageNet $256\times256$ with RAE-DINOv2 latents, DiT-B spends one eighth of its budget shaping the interface and continues training on the frozen coordinates. Under velocity prediction, its FID-50K falls from 22.94 to 20.81 at equal total training compute. Should each model then shape its own coordinates? For DiT-S, whose width is half the token dimension, self-shaping gives an FID-50K of 55.65, compared with 56.84 without an interface. With the same training budget, DiT-S reaches 43.34 in coordinates shaped by DiT-B. We therefore propose CALI (Capacity-Aware Latent Interface), which transfers a frozen interface from a wide model to a narrow one. With clean-latent prediction, DiT-S scores 27.32 without an interface, 25.36 with self-shaping and 22.82 with CALI. Under velocity prediction, errors in the directions DiT-S cannot output account for about two thirds of its loss but matter little for its samples. Yet its own interface stretches low-variance directions where these errors are large. Among the remaining directions, DiT-S errs most along high-variance ones, as does DiT-B. The interface shaped by DiT-B stretches these directions, helping DiT-S capture more of their variation and reduce its average prediction error there. A narrow model's own errors can thus mislead the adaptation of its coordinates, while a wider model's errors reveal which directions it benefits from stretching.

---


### 503. [Uncertainty-Aware and Risk-Controlled Identification of Abnormal Parametric Changes in Space Launcher Electrical Valve Actuators](https://arxiv.org/abs/2612.34471)

**<font color=#1a73e8>作者：</font>** Luis Basora, Julien Demange-Chryst, Sebastien Priotto 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In the context of health monitoring for the next generation of reusable space launchers, this work presents an uncertainty-aware method for detecting and diagnosing off-nominal parameter variations in the electrical system that drives engine valves. The study relies on data generated from a physics-based model, where deviations of nine key parameters simulate realistic faults and degradations.
The proposed pipeline combines domain-driven segmentation to isolate valve-motion intervals, automated statistical feature extraction, and multiclass gradient-boosting-based classification, together with out-of-distribution detection using an isolation forest. To enable uncertainty-aware decisions with user-defined confidence levels, all predictive stages are calibrated through a learn-then-test risk-control framework, providing finite-sample guarantees for out-of-distribution rejection, fault detection, and diagnosis via prediction sets.
Numerical results on the available data demonstrate the effectiveness of the pipeline and an improvement over our previously published approach. However, a class-separability analysis reveals intrinsic limitations of the available signals for near-nominal fault classes, underscoring the need for improved observability or alternative modeling assumptions in future real-data deployments.

---


### 504. [Temporal-Physiological Gaze Tracking Model under Edge Resource Constraints](https://arxiv.org/abs/2612.34483)

**<font color=#1a73e8>作者：</font>** Shilei Huang, Mingxu Zhou, Yitao Jin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate gaze tracking is essential for augmented reality (AR) glasses, yet reliable estimation on always-on near-eye devices remains challenging because of low-resolution sensing, sparse temporal sampling, and strict computational constraints. We propose a Temporal-Physiological Gaze Tracking Model comprising three coordinated components. The Dynamic Gaze Tracer (DGT) captures short-term oculomotor continuity, Physiology-Informed Regularization (PIR) encourages biomechanically plausible predictions, and Gaze Adaptive Inference (GAI) uses low-cost image-change observations to avoid redundant model executions. In a four-configuration evaluation on TEyeD, the complete estimator achieves a mean angular error of $0.712^\circ$ at $128\times128$ resolution and 15 FPS. Under a separate six-subject nested leave-one-subject-out protocol at $240\times240$ resolution and 15 FPS, image-change-based GAI skips 78.38% of DGT executions while achieving a mean error of $0.803^\circ$, compared with $0.691^\circ$ for full DGT inference. On Raspberry Pi 5, GAI reduces post-segmentation pipeline latency from $52.60\pm1.76$ ms to $32.28\pm1.15$ ms, corresponding to a 38.63% reduction. Qualitative cross-dataset evaluation on Nymeria further indicates temporally stable gaze tracking under realistic egocentric motion.

---


### 505. [What Drives Near-Perfect Accuracy in Autism-Labeled Face Classification? An Interventional Study of Benchmark Confounding](https://arxiv.org/abs/2612.34492)

**<font color=#1a73e8>作者：</font>** Yassine Himeur, Khadija Slimani, Shadi Atalla 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep networks are reported to separate autistic from typically developing (TD) children in face photographs with 90--99% accuracy. We ask what such classifiers learn. We audit FADC, to our knowledge the largest public autism-labeled face set (7,921 images) and the one with the highest reported accuracy (99.81%), by intervening on the evaluation design and on the classifier's input, and by using negative controls whose correct outcome is known in advance. Face-recognition clustering and the structure of the file names agree that the 3,976 autism-labeled images come from a few dozen videos; ten identity clusters hold 73% of the class, and under a random split 99.3% of autism-labeled test images have the same child in training. A linear probe on frozen features reproduces the published accuracy (99.9%) and reaches 97.9% on random labels assigned per child. Identity-disjoint evaluation removes up to 7.6 points, but AUC stays above 0.98, because the classes differ in collection source. JPEG file size alone gives 84.5%; two TD sub-sources are separated as well as "autism" from TD (AUC 0.997--0.999); and for 39 of 41 representations a same-label source contrast is at least as separable as the classes. Landmark-only face shape predicts the label (AUC 0.945) but separates two TD collections at least as well (0.97) and memorizes random per-child labels. We also report what did not hold: matching TD images to the sharpness of the other source changes few decisions and matching colour as well changes under a tenth, so the source signature is not mainly a quality difference. Performance on this benchmark cannot be attributed to autism. We provide the protocol as a checklist for face-based health benchmarks.

---


### 506. [Physics Inspired Spatiotemporal Graph Forecasting of Monthly NO2 Across European Monitoring Stations](https://arxiv.org/abs/2612.34496)

**<font color=#1a73e8>作者：</font>** Mahima Kumavat, Khushwant Pilaniwala, Aditya Maheshwari  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We propose Chronos-GNN-PINN (CGP), a novel hybrid fusion architecture that integrates a pretrained Chronos-Bolt-Tiny model, a Graph Attention Network (GAT), and Physics Informed Neural Network (PINN) principles. This model estimates monthly NO2 concentration for the next one, three, and six month horizons based on twelve month historical observation data from 25 European air quality monitoring stations. Within this framework, the frozen Chronos encoder identifies temporal variations within each station's data, while GAT learns the spatial dependencies among stations with correlated NO2 patterns. A cross attention mechanism integrates these two types of information to derive a learned residual correction for each month. This residual is then added to a physics inspired baseline derived from seasonal patterns and inter station graphs diffusion. We compared this model against eight other models and found that the CGP model achieved the lowest Mean Absolute Error (MAE) across all three forecast horizons, with 1.7406, 1.7540, and 1.9189 $\mu g/m^3$ respectively. Furthermore, an ablation study on the three month horizon demonstrated that removing the learned residual increased the MAE by 53.3% (the most significant impact observed in our ablation study), whereas removing the physics informed loss resulted in a minor 0.5% MAE increase. This framework provides a realistic, physics inspired solution for operational air quality forecasting at a continental scale and directly supports traffic management strategies, low emission zone planning, public health alerts and decarbonisation of road transport across Europe. Code and dataset are available here- this https URL.

---


### 507. [From Detection to Recovery: High-Efficacy Secret Data Extraction in Black-Box Steganalysis](https://arxiv.org/abs/2612.34498)

**<font color=#1a73e8>作者：</font>** Dehua Zhu, Yajie Wang, Zheng Lu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large-capacity image steganography can conceal an entire secret image within a single stego image while introducing little perceptual distortion, posing growing challenges to digital forensics, Internet censorship circumvention analysis, and cybercrime investigation when misused for covert communication. Existing image steganalysis methods primarily focus on detecting whether hidden data are present, but provide limited support for recovering the concealed secret data. In this paper, we propose Secret-data Recovery Steganalysis (SRS), a steganalysis framework for recovering secret data from stego images generated by unknown large-capacity image steganography models under a data-limited black-box scenario. SRS is built on the observation that revealing networks from different large-capacity image steganography models exhibit transferability in capturing secret-related signals. SRS leverages this transferability to construct a surrogate revealing pipeline trained with only a small number of labeled secret-stego image pairs, without access to the corresponding cover images or the target model's architecture and parameters. Specifically, SRS uses publicly available revealing networks as transferable priors to extract secret-related representations from stego images, and then reconstructs the secret data from these representations via a transformation network. Beyond recovery, SRS outputs also provide discriminative cues for distinguishing stego images from cover images. Extensive experiments on multiple datasets show that SRS achieves high-quality secret recovery. When combined with a standard classifier, SRS further improves stego detection over existing steganalysis baselines in terms of accuracy and F1 score. To the best of our knowledge, SRS is the first steganalysis framework for secret-data recovery from large-capacity image steganography.

---


### 508. [Unifying Training-Free Underwater Open-Vocabulary Segmentation with SAM3](https://arxiv.org/abs/2612.34499)

**<font color=#1a73e8>作者：</font>** Heyu Sun, Hao Zhu, Xinyuan Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Comprehensive underwater scene understanding requires perceiving targets at both instance and semantic levels. While the recent Segment Anything Model 3 (SAM3) offers a promising foundation for training-free underwater open-vocabulary segmentation (TF-UOVS), directly applying it to complex aquatic environments yields suboptimal results. Our analysis reveals that evaluating text prompts in isolation induces target-level category misidentification and redundant masks alongside scene-level pixel assignment conflicts. To bridge this gap, we propose UOVSAM, a unified training-free framework that turns isolated SAM3 proposals into consistent predictions. Specifically, Vocabulary-Wide Regional Calibration leverages frozen SigLIP2 to re-evaluate candidate regions across the full vocabulary, coupling semantic likelihood with geometric objectness. Building on this, Collaborative Instance Arbitration eliminates duplicate masks via category-aligned priority decay, while Collaborative Semantic Aggregation fuses regional distributions with local crop completion and contextual responses to resolve pixel ownership across overlapping targets and background boundaries. Extensive experiments on MARIS and UOVSBench demonstrate that UOVSAM significantly outperforms existing methods across both instance and semantic segmentation tasks without extra training. Our code will be available at this https URL.

---


### 509. [Sensitivity-Guided Knot Allocation for Compact 2D Gaussian Video](https://arxiv.org/abs/2612.34513)

**<font color=#1a73e8>作者：</font>** Ryohei Goto, Hiroaki Santo, Shunsuke Saruwatari 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Storage limits video dataset scaling. We propose a compact 2D Gaussian video representation and a budget-constrained construction method for dataset compaction. Our main contributions are (1) a representation with a variable number of temporal control points (knots) for each Gaussian attribute trajectory and (2) a method that allocates knots under a per-video storage budget using rendering-sensitivity-weighted approximation-error reduction per additional byte. Experiments on UVG and UVG-VCM show a favorable trade-off between reconstruction quality and storage cost relative to the baselines at the evaluated low storage ratios. On our reconstructed UVG-VCM videos, frozen SAM2.1 achieves mask-propagation performance close to that on the original videos.

---


### 510. [ClockRace on TGB-Seq: Exact Paths and Walks for Predicting Unseen Temporal Links](https://arxiv.org/abs/2612.34514)

**<font color=#1a73e8>作者：</font>** Tero Keski-Valkama  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When a reader adds a link to a Wikipedia page or a patent cites earlier work, the destination often has no previous link from that source. Can a small model rank it using earlier events alone? We evaluate ClockRace on six TGB-Seq datasets with the official test negatives and Evaluator. Against the strongest comparable results we found by 13 December 2026, every seed is ahead on three tasks and behind on three. Test mean reciprocal rank over three seeds is 0.7634 on Patent against 0.7138 for Temporal Sheaf Neural Networks, 0.6830 on GoogleLocal against 0.6777 for CRAFT-Improved and 0.8799 on WikiLink against 0.8623 for a directional personalized PageRank mixture. SeqFilter leads on Flickr, YouTube and Taobao by 0.1234, 0.1114 and 0.0727. ClockRace uses event times and exact counts on paths or masses of walks. Only eight of 101 candidates receive its deep refinement. This stage costs 19.65 million multiply-adds per query versus 200.9 million if applied to every candidate. It improves validation rank on all six tasks. Each model has about 448,000 parameters, trains on four CPU cores and uses no node or edge attributes, external data or pretrained weights.

---


### 511. [Can Human-Human and Human-Robot Conversation Share a Brain Encoding Model?](https://arxiv.org/abs/2612.34518)

**<font color=#1a73e8>作者：</font>** Ricardo Santana, Ekaterina Torubarova, Julia Uddén 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Human-robot interaction research relies largely on subjective and behavioral measures, which capture cognitive state coarsely and intermittently. Predictive neuroscience offers a complementary perspective through brain encoding models that predict continuous patterns of neural activity from multimodal interaction. We adapt a TRIBE-based multimodal whole-brain encoding model to HRI and evaluate it across two conversational fMRI datasets with 70 participants. Both use the Furhat robot platform but differ in interaction design: one uses pre-scripted utterances, synthetic speech, and minimal robot movement, while the other uses virtual-reality teleoperation with natural speech and spontaneous facial and head movement. We test whether encoding models transfer between human-human (HH) and human-robot (HR) conversation, which multimodal input differences are associated with transfer, and how well models generalize across corpora. Transfer is asymmetric in the corpus with larger HH-HR differences in its multimodal dynamics: HH-trained models transfer to HR better than the reverse. No significant transfer cost is observed in the corpus with smaller HH-HR differences. Partner video differs most between HH and HR input dynamics and shows the strongest participant-level association with transfer cost, though this association is correlational and does not survive correction across input channels. In the brain, the HH-HR condition difference is focal and predominantly visual, whereas applying a robot-trained model to human conversation reduces prediction across all cortical networks. Across datasets, a corpus mismatch costs more than a partner mismatch, while joint training does not reduce prediction accuracy. These findings suggest that transfer between HH and HR conversation may depend on the multimodal dynamics and broader context of the interaction, rather than on partner category alone.

---


### 512. [Analytical Neural Operator (ANNO): Learning Reusable Analytical Structures for Time Evolution in PDE Families](https://arxiv.org/abs/2612.34523)

**<font color=#1a73e8>作者：</font>** Zhixuan Wu, Hongkai, Zhao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural operators have emerged as an efficient framework for learning solution operators of PDE families. For time-dependent PDEs, existing learning-based solvers typically learn temporal responses from transient trajectories, either by predicting full spatiotemporal solution fields or by learning recursive propagators. For systems governed by known PDEs, however, the temporal evolution is already constrained by the governing equations. We propose the Analytical Neural Operator (ANNO), which learns reusable analytical structures from steady-state problems and reuses them for time evolution within PDE families. ANNO explicitly represents the lifting function, spatial eigenmodes, and modal coefficients, and constrains the learned modes through the corresponding spatial eigenproblem. After steady-state training, the Learnable Mode Network and Learnable Coefficient Network are frozen and reused for time-dependent PDEs in the same family, while the dynamic modal coefficients are advanced solely according to the target PDE dynamics. This requires neither transient training trajectories nor network retraining. Across seven experiments, ANNO accurately recovers steady-state solutions and spatial eigenstructure, and reuses the learned analytical structure for 1D diffusion, 2D wave, and 2D and 3D engineering thermal dynamics under nonzero initial conditions, spatiotemporally varying sources, time-varying boundaries, and varying physical parameters. For 1D diffusion, 2D wave, and 2D and 3D thermal dynamics, ANNO achieves mean relative $L_2$ errors of 0.1910%, 0.3823%, 0.7849%, and 1.2012%, respectively, while substantially outperforming fully supervised transient baselines trained on complete trajectories. Ablation studies validate the proposed analytical structure, while comparisons with classical numerical modal methods highlight ANNO's accuracy advantage.

---


### 513. [Robust prediction of colorectal cancer death from histopathology images using deep learning](https://arxiv.org/abs/2612.34526)

**<font color=#1a73e8>作者：</font>** Joakim Kalsnes, Ole-Johan Skrede, Knut Liestøl 等 30 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Personalising adjuvant therapy in early-stage colorectal cancer (CRC) requires more precise prognostic markers. Although numerous artificial intelligence-based systems have been proposed, none have reached routine clinical implementation. A main challenge is the lack of robustness to inter-laboratory and equipment-related variability. We aimed to develop and validate a method allowing consistent and accurate prognostic assessment in early-stage CRC. To enhance robustness, we employed a novel training framework that enforces consistent scoring of corresponding image regions obtained from two different scanners. The robust DoMore-v1-R-CRC marker was developed using five cohorts comprising 3365 patients operated for CRC. The Combined Analysis of Pathologists and Artificial Intelligence (CAPAI) system integrates DoMore-v1-R-CRC, pT, pN, and number of lymph nodes sampled. External validation of the systems followed a predefined protocol and included whole-slide images from 3073 SCOT trial patients. The DoMore-v1-R-CRC marker strongly predicted cancer-specific survival (CSS) with an HR for poor vs. good prognosis of 3.70 (95% CI 2.92-4.69). When applied to slides imaged on five different scanners, the marker demonstrated similar or better prognostic performance, with over fivefold lower inconsistency compared to previous state-of-the-art approaches. The DoMore-v1-R-CRC marker also performed consistently on slides prepared and imaged at different laboratories. CAPAI strongly predicted CSS with an HR for high-risk vs. low-risk of 8.00 (95% CI 5.79-11.05). The DoMore-v1-R-CRC marker achieves vastly superior robustness compared to previous state-of-the-art models, promoting safe decentralised use. When integrated with clinicopathological characteristics, it facilitates more personalised adjuvant therapy for patients with early-stage CRC in routine clinical practice.

---


### 514. [Best-of-Both-Worlds Bandits under Global Differential Privacy](https://arxiv.org/abs/2612.34531)

**<font color=#1a73e8>作者：</font>** Keqin Chen, Yulian Wu, Canzhe Zhao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Best-of-both-worlds bandit algorithms exploit stochastic losses while retaining worst-case guarantees against adversarial losses, without knowing the environment in advance. Achieving this adaptivity under differential privacy requires balancing efficient learning and adversarial robustness within a fixed privacy budget. We introduce Private Detect-and-Switch (PrivDaS), which extends the detect-and-switch approach of Bubeck and Slivkins (COLT 2012) to private bandit learning. PrivDaS combines private successive elimination with tests for consistency with stochastic losses, continues to sample and monitor eliminated arms, and switches to a private adversarial algorithm when a test fails. Our construction controls the privacy cost across elimination, monitoring, and switching. For $K$ arms over $T$ rounds, PrivDaS satisfies pure global $\epsilon$-differential privacy and has expected regret \[ O\bigg((\log^2 T)\sqrt{\frac{KT}{\epsilon}}+\frac{1}{\epsilon}\bigg) \quad\text{and}\quad O\bigg( \sum_{i:\Delta_i>0} \frac{(\log T)\bigl(1+\log(1/\Delta_i)\bigr)} {\min\{\Delta_i,\epsilon\}} \bigg) \] against oblivious adversaries and in stochastic environments, respectively, where $\epsilon$ is the privacy parameter and $\Delta_i$ is the suboptimality gap of arm $i$. These bounds recover, up to additional logarithmic factors in the inverse gaps and the horizon, the gap-dependent stochastic guarantee of Azize and Basu (NeurIPS 2022) and the adversarial guarantee of Asi, Raman, and Talwar (ICML 2025), previously obtained by algorithms designed separately for the two environments. To our knowledge, PrivDaS is the first bandit algorithm to achieve best-of-both-worlds regret guarantees under global differential privacy.

---


### 515. [ClockRace on NeuroBench and Event Cameras: Race Levels with Learned Lag Clocks](https://arxiv.org/abs/2612.34537)

**<font color=#1a73e8>作者：</font>** Tero Keski-Valkama  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can the same family of models learn new words from five examples each, decode movement from neural spikes and recognize actions from event cameras? We test ClockRace on three NeuroBench tasks and two event-camera benchmarks. The models learn which earlier events matter and how far back to look. We train a separate model for each task. On NeuroBench keyword learning, a frozen network adds 100 spoken keywords from ten previously unseen languages with five examples per word. Its session-average accuracy over three seeds is 94.18%, compared with 89.27% for the strongest published result (M5) as of 30 November 2026. On NeuroBench primate reaching, three models trained within each session decode fingertip velocity every 4 ms. Their six-session test R^2 is 0.7139, compared with 0.698 for the strongest causal, validation-selected result (bigRSNN) as of 30 November 2026. On NeuroBench Mackey-Glass forecasting, our ensemble has a mean error (sMAPE) of 11.59 over 30 windows. A Gaussian kernel model reported on 15 December 2026 has lower error in every window, averaging 2.93. On THU-EACT-50-CHL, the model classifies clips of 50 actions by four unseen people with 76.53% accuracy, compared with 73.85% for the strongest published result trained on the same data (CGSSN) as of 30 November 2026. On DVS128 Gesture the same construction, trained separately, achieves 96.64%, behind 13 published results from 96.87% to 99.92%. We report memory use, operation counts and earlier use of the test sets.

---


### 516. [V2B: Quantized Bimanual Gesture Input for Precision Spatial Editing in Extended Reality](https://arxiv.org/abs/2612.34538)

**<font color=#1a73e8>作者：</font>** Doo Yon Kim  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> A designer editing a virtual model may know the required change in length without knowing how far to move a hand to produce it. V2B separates these decisions. One hand selects a Cartesian axis and the other requests a signed increment. We reconstruct two gesture vocabularies from a 2016 virtual reality prototype and ask how many target changes each can express within a fixed number of commands. We compare 385 sets of one to four magnitudes under three rules for intermediate values. For 20 target changes from 5 to 100 ticks in steps of 5, the original magnitudes of 10, 25 and 50 reach 17 targets in at most three commands when intermediate values are unrestricted, and 15 when they must stay between the start and the target. Under the latter rule, 5, 20 and 50 reach 19 targets. This is the unique best triple among all 19,600 choices of distinct integer magnitudes from 1 to 50. Allowing a five-tick excursion on either side lets a different triple, 5, 30 and 50, reach all 20 targets. These results show how the permissible path of an edit affects the choice of gesture increments. They quantify numerical reachability under correct command recognition. Human performance and tracking accuracy remain open empirical questions.

---


### 517. [Lip and speech synchronization using supervised contrastive learning and cross-modal attention](https://arxiv.org/abs/2612.34545)

**<font color=#1a73e8>作者：</font>** Munender Varshney, Mayurakshi Mukherji, Senthil Raja G 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The temporal consistency between audio and video is of utmost concern for understanding the lip movements and the corresponding speech content. Learning this temporal relationship between the video and audio can be used for classification, detection, or generation purposes. So, identifying if both the modalities are temporally consistent or not i.e., synchronization detection of modalities, is a very crucial problem that can be used to solve various downstream tasks. In this work, we are learning the temporal correlation/mapping between a speaker's speech and the sequence of lip movement in an unconstrained and large vocabulary to identify if both are synchronized. We model the frame sequence using an encoder network and use cross-attention between the frame sequences and audio to learn the embeddings jointly. We learn temporal synchronization using supervised contrastive learning with a hard negative sampling strategy for differentiating the embedding of two modalities with different alignments while improving the similarity for temporally aligned ones. We have trained our model on the LRS2 and a dataset of singing voices to evaluate synchronization tasks in an unconstrained natural setting. Extensive evaluation using qualitative metrics shows that our method outperforms on Acappella dataset by a good margin of more than 1.5% and 0.5% on LRS2 across a frame count of 5 with the state-of-the-art model.

---


### 518. [Ichnia: From General to Medical Deep Research](https://arxiv.org/abs/2612.34550)

**<font color=#1a73e8>作者：</font>** Ichnia Project Team  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Deep research agents search iteratively to answer factual questions or synthesize evidence from multiple sources into reports. In medicine, these agents must assess the strength and applicability of evidence and determine when new findings warrant revising scientific understanding or clinical recommendations. We introduce Ichnia, a family of 35B-A3B agents for general (Ichnia-base) and medical (Ichnia-med) deep research. To preserve key information across context compression, both agents maintain a structured research state that records candidate answers, supporting and conflicting evidence, and open questions. Each state update is checked against tool outputs to maintain consistency and source traceability. Training combines supervised fine-tuning and reinforcement learning on multi-step research tasks, with trajectories selected for factual accuracy, evidence support, and search quality. Ichnia-med additionally draws on medical literature curated for relevance and timeliness and receives specialized training in medical evidence synthesis. Ichnia-base led agents below 40B parameters across six general benchmarks, scoring 88.1% on BrowseComp and 63.5% on the text-only subset of Humanity's Last Exam with tools. Ichnia-med scored 52.4/100 on MedProbeBench for guideline generation and 20.8/100 on GuideEvo-Bench for guideline revision, leading compact agents and outperforming two of three larger open-weight models on each benchmark. Analysis of execution traces showed that Ichnia reformulated queries in response to new clues and adjusted the balance between search and reading across tasks. We will open-source Ichnia-base and release a subset of our training data to support further research on medical evidence synthesis and guideline updates, helping connect emerging medical evidence with clinical practice.

---


### 519. [PERSIST: Per-Transition Scoring with Class-Conditional Inter-Layer Statistics for Out-of-Distribution Detection](https://arxiv.org/abs/2612.34556)

**<font color=#1a73e8>作者：</font>** Chuanjie Cheng, Chenxi Liu, Ningkang Peng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most post-hoc out-of-distribution (OOD) detectors score final outputs or individual hidden states. Yet an OOD input can produce a familiar prediction through unusual changes between layers. A transition can be common within one in-distribution (ID) class and rare when all ID classes are pooled. We propose PERSIST, an ID-only post-hoc detector for frozen classifiers. PERSIST learns class-specific transition patterns and scores each transition against the classifier's top predicted classes. It combines this evidence with a score from the final logits, using held-out ID data for calibration. With a ViT-B/16 fine-tuned on CIFAR-100, PERSIST achieves 97.81% AUROC and 9.27% FPR95, averaged over six OOD datasets. Under full-spectrum ImageNet-1K evaluation with frozen CLIP, PERSIST outperforms the compared baselines on both near and far OOD.

---


### 520. [FGSC-RSCIR: Fine-Grained Semantic Composition for Remote Sensing Composed Image Retrieval](https://arxiv.org/abs/2612.34560)

**<font color=#1a73e8>作者：</font>** Shuhuai Wang, Zhi Cao, Songwei Pei 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote Sensing Composed Image Retrieval (RSCIR) aims to retrieve target images using a reference image and a textual modification. Compared with natural images, remote sensing images contain complex scenes with numerous small objects, requiring greater attention to fine-grained details. Existing methods struggle to preserve and compose these details according to textual modifications, while more targeted benchmarks are needed to assess such fine-grained capabilities. To address these challenges, we propose a novel Fine-Grained Semantic Composition Framework (FGSC-RSCIR) together with the Attribute-guided Remote-sensing Composed Image Retrieval (ARCIR) benchmark. Specifically, we first propose a Visual Detail Aggregation Module (VDAM) to enhance fine-grained visual representations via global and local feature aggregation for both reference and gallery images. Subsequently, we propose a Text-Guided Composition Module (TGCM) to capture and compose details relevant to the requested modification via image editing and text-guided integration of reference and edited visual information. Finally, we construct ARCIR, a benchmark designed to evaluate fine-grained composed retrieval through object and attribute changes specified by textual modifications. Extensive experiments on ARCIR, PatternCIR, and xView2-CIR demonstrate that FGSC-RSCIR substantially outperforms state-of-the-art methods. The ARCIR benchmark is available at this https URL, where the code will also be released.

---


### 521. [Whose Abilities, Whose Accountability?: Understanding ADHD Software Developers' Strengths, Burdens, and Steadiness in Vibe Coding](https://arxiv.org/abs/2612.34561)

**<font color=#1a73e8>作者：</font>** Joonyoung Park, Se Hee Kim, Hyunji Huh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> ADHD software developers' traits often surfaced as difficulties in conventional programming, where progress requires continuous attention across every step of implementation. Vibe coding delegates implementation to AI agents, shifting programming from writing code to setting directions and orchestrating agent work. This reorganization of programming work raises the question of how vibe coding interacts with ADHD traits. Using 3-day diaries and interviews with 19 ADHD software developers, we found vibe coding aligned with how they already worked, letting them turn divergent ideas into prototypes, orchestrate parallel tasks, and complete projects through interest-driven focus. Yet this interaction also burdened ADHD software developers, as broadened contexts drained interest and sessions lacked stopping points. To sustain work across days, participants valued steadiness: making progress during low focus and stopping before exhaustion. We propose design implications for vibe coding tools to preserve nonlinear exploration, coordinate agent work with attention, and share responsibility for stopping.

---


### 522. [PixWorld4D: Unified Video Generation and 4D Reconstruction through Gaussian Transport](https://arxiv.org/abs/2612.34562)

**<font color=#1a73e8>作者：</font>** Minchao Jiang, Yuechuan Pu, Hao Li 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video generation and 4D Gaussian reconstruction provide complementary capabilities for modeling dynamic worlds: the former offers strong temporal priors but lacks explicit geometry and cross-view consistency, while the latter recovers a structured, renderable scene but struggles to infer continuous motion at unobserved times from sparse observations. We present PixWorld4D, a unified framework that combines video generation and 4D reconstruction. Given sparse observations from a monocular video, a shared video backbone jointly predicts RGB frames and optical flow, while a Gaussian head predicts depth and per-pixel 3D Gaussians. To establish consistent correspondences between generated pixels and a time-varying 3D scene representation, we propose Gaussian transport, which combines pixel correspondences from the generated flow with reconstructed depth to propagate Gaussians from observed times to target times. This transport converts generated pixel motion into explicit scene dynamics. The generated RGB frames and optical flow thus provide continuous dynamic observations for the Gaussian scene, while renderings of the transported Gaussians constrain video denoising with geometric structure and appearance details. This bidirectional interaction allows PixWorld4D to recover a dynamic 4D scene from sparse observations and render it at unobserved times and from novel viewpoints. Experiments on novel-view synthesis, tracking, and video generation demonstrate the mutual benefits of coupling generation and reconstruction.

---


### 523. [Each Camera Teaches the Other: Cross-Sensor Feature Prediction for Semi-Supervised Visible-Infrared Perception](https://arxiv.org/abs/2612.34564)

**<font color=#1a73e8>作者：</font>** Prashant Pandey  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Labeling paired visible and infrared images is slow and costly. Semi-supervised learning eases this burden, yet current frameworks learn from unlabeled pairs only through task predictions such as pseudo-labels, and overlook a simple fact: the two images are pixel-aligned views of the same scene. We propose Cross-Sensor Supervision (CroSS), a training-only objective that turns this alignment into a dense, label-free target. At aligned locations, the features of each sensor learn to predict the teacher's features of the other sensor, whether or not a confident pseudo-label exists there. We show that, when the two sensors' noise is independent given the scene, this objective separates into an irreducible sensor-specific term and a term that only the shared scene content can lower. A complementary contrastive term organizes pseudo-labeled regions by class. Added to three semi-supervised frameworks, CroSS improves semantic segmentation on FMB in every setting, by up to 0.87 points of mean intersection-over-union, and object detection on M3FD by 0.86 points of average precision at 50% overlap, with no change to the deployed network.

---


### 524. [PAMI-Net: Prototype Alignment and Multimodal Interaction for Cross-Subject EEG--Eye Emotion Recognition](https://arxiv.org/abs/2612.34568)

**<font color=#1a73e8>作者：</font>** Yi Zheng, Guixing Fu, Jiaqi Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Electroencephalography (EEG) and eye-tracking signals provide complementary information for emotion recognition, and effective cross-modal interaction can improve recognition performance. However, inter-subject distribution shifts and modality heterogeneity make such interactions vulnerable to irrelevant feature variations and mismatches in emotional semantics. Existing alignment methods mainly reduce overall inter-subject distribution discrepancies, but often fail to preserve the discriminative structure of emotion categories while establishing instance-level correspondences between heterogeneous modalities. This limits the effective use of cross-modal complementarity. To address these challenges, this paper proposes the Prototype Alignment and Multimodal Interaction Network (PAMI-Net) for cross-subject multimodal emotion recognition. PAMI-Net integrates domain-level distribution alignment, class-conditional prototype alignment, and bidirectional cross-modal instance matching based on synchronized EEG-eye pairs. These mechanisms reduce inter-subject discrepancies, preserve category discriminability, and establish instance-level correspondences between modalities. In addition, a low-rank cross-modal interaction module captures multiplicative relationships between modalities, enabling efficient fusion of complementary features while retaining modality-specific information. Experiments on SEED, SEED-IV, and SEED-V demonstrate that PAMI-Net achieves average accuracies of 93.91%, 89.85%, and 87.55%, respectively, under the mixed-session protocol. Under the per-session protocol, it achieves the highest average accuracy in all nine dataset-session combinations. These results demonstrate the effectiveness of the proposed alignment and fusion mechanisms.

---


### 525. [XPFN: Learning Zero-Shot Tabular Prediction and Explanation from Prior-Sampled Response Functions](https://arxiv.org/abs/2612.34571)

**<font color=#1a73e8>作者：</font>** Rui Deng, Ziqi Li, Mingshu Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tabular foundation models (TFMs) make predictions in a single forward pass, but explaining these predictions still relies largely on expensive post-hoc attribution. Extending the prior-data fitted network (PFN) paradigm from prediction to explanation is a promising alternative, as it would let a TFM itself act as a cross-task Shapley estimator. However, the cost and error of generating attribution supervision have kept such models far below the pretraining scale of TFMs. We introduce XPFN, a TFM that produces zero-shot regression predictions together with their Shapley attributions in one forward pass. Our key design is to draw attribution supervision from the prior itself. A structural causal model generates the feature columns and a prior-sampled response function generates the target, so the function that defines each synthetic task can be queried under any feature coalition. This yields exact coalition labels without fitting a surrogate model or re-evaluating the TFM. On 40 real datasets, XPFN's direct attributions agree with the Shapley values of its own predictions (r=0.91), and its predictions are competitive with tuned tree ensembles such as XGBoost and CatBoost. Its explanations are up to 88$\times$ faster than TreeSHAP on XGBoost and over 1,500$\times$ faster than KernelSHAP on TabPFN-v3 and TabICLv2. Controlled ablations further show that our decoupled prior delivers more accurate and cheaper supervision labels than existing methods, which enables efficient pretraining of XPFN on 11 million synthetic tabular tasks. Code and model weights are available at this https URL .

---


### 526. [PriorGuard-GS: Continuous Prior Guidance for Sparse-View Reconstruction](https://arxiv.org/abs/2612.34582)

**<font color=#1a73e8>作者：</font>** Bate Li, Houqiang Zhong, Tianchi Zhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward Gaussian models reconstruct a 3D scene from a few photographs in one pass, but post-optimizing with sparse inputs leads to overfitting, because the learned prior is used only once at initialization. We present PriorGuard-GS (PGGS), a plug-and-play post-processing module that keeps the pretrained prior in the loop throughout optimization and adapts it to a new scene without retraining. Prior-Guided Geometry Adaptation updates the scene features with a shared geometry-focused low-rank transformation, and re-decodes them with the frozen pretrained decoder, so the prior shapes the geometry throughout optimization and the refined geometry remains an output of the pretrained decoder. Prior-Conditioned Compensation attaches separate rendering Gaussians to the decoded prior primitives, corrects their local geometry, decouples appearance from the prior, and adapts the scene capacity, so scene-specific detail is no longer bound to the pretrained feature layout. PGGS delivers large gains across different feed-forward models, improving PSNR over feed-forward prediction by up to 5.38 dB. On a new split with widely separated inputs, it improves over direct optimization by up to 1.29 dB, for every model and input view count, and exceeds the best of 6 optimization-based sparse-view 3DGS methods by up to 2.84 dB. It also attains the best SSIM and LPIPS on LLFF. In our experiments, PGGS plugs into 6 feed-forward models of different architectures and input types without retraining, including 2 for unposed inputs.

---


### 527. [Soft Metrics: Continuous Relaxations of ChrF, BLEU, and ROUGE](https://arxiv.org/abs/2612.34587)

**<font color=#1a73e8>作者：</font>** Vilém Zouhar, Niyati Bafna, Maike Züfle 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Automatic surface-level metrics such as ChrF, BLEU, and ROUGE are widely used to measure the text output quality. However, their discrete operations make them non-differentiable. This means we cannot use them directly for model optimization or gradient-based analysis. This work presents soft-ChrF, soft-BLEU, and soft-ROUGE, as continuous approximations of their "hard" counterparts, by replacing discrete n-gram matching with expected n-gram counts. We show that the soft metrics are equivalent to the hard versions in deterministic cases. On probabilistic inputs, they align with expected hard scores and provide gradient directions matching REINFORCE, at substantially lower computational cost.

---


### 528. [Standard Evaluation Metrics for Generative Image Models Do Not Isolate and May Reward Hallucinations](https://arxiv.org/abs/2612.34588)

**<font color=#1a73e8>作者：</font>** Andreas Sideras, Elias Zavitsanos, George Vouros 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We reveal an important problem with standard evaluation metrics for image generation: they cannot distinguish two kinds of flawed samples, poor inliers and hallucinations. Poor inliers preserve the semantic properties that define the target distribution but are rendered imperfectly (e.g., blurred). Hallucinations violate them, while often looking plausible. The distinction is semantic rather than visual, and it determines the remedy. We show that the metrics' scores are consistent with many combinations of the two failures, so a model that hallucinates more but renders better inliers can score as well as or better than one that hallucinates less, and that adding hallucinations can even improve the score. We then analyse what governs their response to hallucinations relative to inlier quality. Controlled experiments and trained generators show that extractors often embed hallucinations near inliers, so degraded inliers can score worse than them, and that, even when features separate them, per-sample scores often do not. When hallucinations are scored far from inliers, averaging dilutes them, while a statistic over the most atypical samples recovers them and ranks models differently.

---


### 529. [Does the Video Come from the Brain? Evaluating and Preserving Brain Information in Brain-to-Video Reconstruction](https://arxiv.org/abs/2612.34589)

**<font color=#1a73e8>作者：</font>** Erfan Baghaei Potraghloo, Parsa Razmara, Saeid Shokoufa 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Brain-to-video decoders are judged by one shared evaluation protocol, whose raw scores do not show how much of a reconstruction comes from the brain. Using released outputs and data, we compute chance as implemented (0.75 for two-way accuracy instead of 0.5, first noted in a CineBrain issue), brain-free outputs, a brain gain tested against time shifts and a position-matched floor, both calibrated on footage without brain signal, and identification bits, a lower bound on what an output reveals about the viewed clip. One training clip, chosen as the best constant output on training data and returned for every test clip, matches or beats every published video two-way value we read. A constant class distribution scores above every published CC2017 two-way value and CineBrain $N$-way value (both comparisons exact only for NEURONS). Three CC2017 decoders have brain gains, yet NEURONS and SemVideo carry 26% to 29% as many DINOv2 identification bits as a linear readout of the same subjects' fMRI. On CineBrain, four of the six released CineSync$^\star$ checkpoints, run in two independent pipelines, show no measurable brain gain under the documented pairing. Shared stimulus-locked fMRI signal emerges only after within-run standardisation, omitted in the release. In a controlled test with a frozen image generator, an adapter trained from scratch on brain readouts carries fewer bits than one trained only on stimuli, most clearly when rendering from noise, while a fine-tune on readouts is not consistently lower. As a proof of concept, and not as a better decoder, a decoder whose generator is never trained on brain data scores 0.178 more bits than NEURONS in DINOv2 features, the space used to tune it, also on interleaved confirmation clips. On Friends, linear retrieval with decoder and rule fixed in advance exceeds the position-matched floor for all four subjects.

---


### 530. [Young Measures for Sublabel-Accurate Lifting Methods beyond TV Regularization](https://arxiv.org/abs/2612.34592)

**<font color=#1a73e8>作者：</font>** J. Bostelmann, S. Saier, J. Lellmann  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We investigate the use of Young measures in functional lifting for solving non-convex problems. In many cases, non-convex problems can be convexified by reformulating them in a higher-dimensional space. We propose lifting original integral-type energies into the space of Young measures by maximizing the residual of a generalized Hamilton-Jacobi equation. We prove that this lifting agrees with the original energy on graph measures and discuss the conditions under which this lifted energy behaves linearly. We implement this formulation to address the non-convex task of optical flow estimation/image registration. We show that our parametrization can achieve accurate solutions below the label spacing that often concentrate on the graph of a function, and discuss the corresponding discretization scheme.

---


### 531. [Complementary Views, Unified Descriptions: Cross-View Semantic Multi-Object Tracking](https://arxiv.org/abs/2612.34593)

**<font color=#1a73e8>作者：</font>** Jiaqi Li, Yuan Zhou, Bokai Cui 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cross-view multi-object tracking links a pedestrian's locations across cameras and over time. A trajectory tells us where a person went, but a numerical identity says little about what the person wore or carried. We introduce Cross-View Semantic Multi-Object Tracking (Cross-View SMOT), in which the tracker maintains a single natural-language description for each global identity. Different cameras can reveal details that remain hidden throughout an individual track. To study how these observations complement one another, we construct a benchmark covering 14 scenes and 64 camera streams. It contains 1,186 camera-specific trajectories, 543 human-verified descriptions and 4,072 labeled attribute values. We propose MuSTrack, which maintains two representations of each pedestrian. A tracking prototype links detections across cameras and time. A semantic prototype retains visual details in a set of learned slots. Each slot weights the views according to observation quality and the relevance of their content. A Transformer decoder attends to both prototypes to describe the pedestrian. With three views, MuSTrack improves upon the best single view on all four description metrics, raising CIDEr from 0.2984 to 0.3269.

---


### 532. [SampleSplat: Efficient Feed-Forward 3D Gaussian Splatting via Scene-Aware Spatial Sampling](https://arxiv.org/abs/2612.34595)

**<font color=#1a73e8>作者：</font>** Ruishu Zhu, Kai Jiang, Xiaozhen Qiao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 3D Gaussian Splatting enables rapid scene reconstruction, but pixel-aligned Gaussian allocation couples representation capacity to input resolution and view count, preventing adaptive allocation of the Gaussian budget according to scene complexity. To address this limitation, we present SampleSplat, a feed-forward framework that decouples Gaussian generation from the input pixel grid through scene-aware probabilistic sampling. Given 3D anchors constructed from image features and estimated geometry, our sampling module jointly learns anchor selection and spatial offsets, enabling Gaussians to be adaptively allocated and positioned under a shared budget. The module is trained end-to-end using only reconstruction supervision, without handcrafted complexity measures or auxiliary allocation labels. As a result, SampleSplat supports variable-view inputs, including monocular input, and flexible input resolutions within a single model, while enabling adaptive allocation under a controllable Gaussian budget. Experiments on DL3DV-10K demonstrate state-of-the-art novel view synthesis performance across these settings, with monocular reconstruction taking $90.97$~ms at the native resolution of $540\times960$.

---


### 533. [Bayesian optimization of synthesis trees without offline pretraining](https://arxiv.org/abs/2612.34604)

**<font color=#1a73e8>作者：</font>** Alejandro Flores Sepulveda, Jean-Louis Reymond  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Molecular design often requires finding promising compounds after only a few hundred evaluations. Restricting the search to synthesis routes introduces a further challenge: choosing compatible reagents from large catalogues with little evidence about which combinations will work. Here we introduce GROVE, a Bayesian optimizer that uses one Gaussian process to retrieve reagents and guide edits to synthesis trees without offline pretraining. The model uses features of previously scored molecules to identify what a reaction intermediate may still lack. Across 22 molecular optimization tasks, GROVE achieved the highest mean top-10 score after 100 evaluations and the largest mean area under the running top-10 curve at 1,000 and 10,000 evaluations. At 1,000 evaluations, it led every synthesis-constrained comparator on all 22 tasks by area under the curve. Experiments with fixed batch sizes showed that guided reagent retrieval improved sample efficiency. The same optimizer transferred without retuning to six protein docking targets.

---


### 534. [When Interpretation Is Not Enough: A Design Probe for Consequential Science Communication](https://arxiv.org/abs/2612.34618)

**<font color=#1a73e8>作者：</font>** Avina Nakarmi, Xiao Du, Dipti Reddy 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Consequential science communication reaches people in ongoing crises, yet understanding a result may not answer what it establishes about their own household: a cross-scale evidential reach that has received less attention. Through a multistage study, we developed a lead-in-water design probe with the Newark Water Coalition, a New Jersey water organization. A formative survey of ninety residents, followed by two focus groups with seven of them, motivated the central construct of this paper, which we call situated reconciliation, a socially supported form of cross-scale evidential judgment. In making that judgment, residents assess whether evidence produced for a city, a sample, or a neighborhood can warrant a conclusion about their own household. Seventeen residents from the surveyed households, none of whom took part in the focus groups, then participated in facilitated group discussions based on lead-in-water test data from 100 households. We analyze how a question-led probe and facilitated discussion helped residents make, contest, or refuse such inferences, and from these episodes we derive evidential reach as a design requirement for communicating what evidence covers and what it leaves open, rather than a solved encoding. These discussions show how reconciliation reached varied, legitimate endpoints and how participants' possible responses were bounded by affordability, housing arrangements, and control over infrastructure.

---


### 535. [Real-time deep learning-based image synthesis for bronchoscopy](https://arxiv.org/abs/2612.34619)

**<font color=#1a73e8>作者：</font>** Xinyuan Jiang, Marian Himstedt  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The limited availability of real bronchoscopy data motivates the use of image synthesis methods for generating realistic training and simulation data from virtual endoscopic images. BronchoGAN has demonstrated promising potential for translating depth representations into realistic bronchoscopy images. However, its suitability for real-time applications remains unclear. This work aims to evaluate the real-time feasibility of BronchoGAN for bronchoscopy image synthesis. For this purpose, a video-based evaluation pipeline is implemented to analyze the influence of different Depth-Anything-V2 model variants on runtime performance and image quality. By focusing on the relationship between computational efficiency and visual quality, this study aims to identify suitable model configurations for interactive bronchoscopy applications.

---


### 536. [High-quality deep learning-based image synthesis for bronchoscopy](https://arxiv.org/abs/2612.34625)

**<font color=#1a73e8>作者：</font>** Haowei Huang, Marian Himstedt  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Virtual bronchoscopy simulators provide safe medical training environments and valuable synthetic data, but their utility is limited by a significant visual domain gap compared to real clinical images. To address this discrepancy, we propose a novel image synthesis framework utilizing a ControlNet-conditioned diffusion model. Our method separates anatomical structure control from texture generation. Specifically, depth maps extracted via DepthAnything-V2 serve as spatial conditions to preserve airway geometry, while a pre-trained Stable Diffusion model, guided by text prompts, synthesizes realistic tissue textures and specular reflections. We evaluated the proposed framework on the clinical Edinburgh bronchoscopy dataset against a baseline conditional GAN (BronchoGAN). Experimental results demonstrate that our approach significantly improves the perceptual realism of synthesized images, reducing the Fréchet Inception Distance (FID) from 185.08 to 131.46 and the Learned Perceptual Image Patch Similarity (LPIPS) score from 0.4027 to 0.3500. While exhibiting slightly lower pixel-level metrics due to the perception-distortion tradeoff, the generated images maintain strict anatomical consistency, proving the framework's potential to enhance virtual medical training systems.

---


### 537. [Protection on Whose Terms? Participatory Enactment and Co-Design for Security, Safety, and Privacy in Romantic AI](https://arxiv.org/abs/2612.34639)

**<font color=#1a73e8>作者：</font>** Rongjun Ma, Shijing He, Xue Xiao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Romantic AI users are often stigmatized as lonely or vulnerable, and positioned as subjects to be managed through top-down security, safety, and privacy (SSP) interventions. Yet users also seek safer environments on their own terms. What, then, does protection look like from their perspective? We conducted four participatory workshops with 16 romantic AI users, combining enactment and co-design. Our findings show that welcoming AI initiative does not imply consent to all AI behaviors; externally imposed protection can become relational harm; users seek agency in shaping protection; and protection requires coordination and mutual constraint across actors. We synthesize participants' proposals into six design directions, including designing for relational continuity, differentiating safeguards by age and context, giving users meaningful control over data, and making platforms reachable and accountable. We discuss implications of user-informed SSP and participatory approaches to romantic AI protection.

---


### 538. [Multiplicity Is Not Diversity: Replication-Invariant Ensemble Clustering](https://arxiv.org/abs/2612.34653)

**<font color=#1a73e8>作者：</font>** Jiaxuan Xu, Yidan Zhang, Yan Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Ensemble clustering combines multiple base partitions into a consensus, yet most formulations operate on the ensemble as a multiset. Presenting the same decision repeatedly can change the result even though no new decision information is introduced. We study this multiplicity failure in the decision-only setting and formulate replication invariance. It requires the optimized consensus to remain unaffected by arbitrary copies of an observed partition. The challenge is to achieve replication invariance while retaining contributions from multiple distinct partitions. We propose LINE, a repLication-invariant ensemble clustering method that addresses this challenge by coupling consensus fidelity with a geometry of decision redundancy. Each partition is represented by a normalized centered co-assignment kernel, while its fidelity to the consensus is measured by normalized conditional code length. We show that the resulting objective admits a quotient representation over decision-equivalence classes, establishing exact replication invariance. We further derive a redundancy-adjusted effective ensemble size and establish stability under near replication, with a perturbation bound independent of replication multiplicity. In addition, \method{} has linear time complexity with respect to the number of samples, supporting efficient large-scale ensemble clustering. Experiments on twelve datasets demonstrate strong clustering performance and substantially improved robustness to both exact and near replication. The source code is provided in the supplementary material.

---


### 539. [Double Blindness and Parsimony in Heterogeneous Molecular Ensembles under Scaffold Shift](https://arxiv.org/abs/2612.34657)

**<font color=#1a73e8>作者：</font>** Yanting Li, Lei Wang, Wen-Cai Ye 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Scientific machine learning routinely combines foundation models, neural networks, and tabular learners, yet ensembling heterogeneous predictors under structured shift remains poorly understood. Drug-discovery ADMET assays exemplify this regime, with discrete Bemis-Murcko scaffold shifts, incompatible scales, and shifting paradigm dominance. We diagnose why standard heuristics fail here and establish two structural principles governing reliability and complexity. First, we uncover double blindness in ensemble uncertainty: disagreement misses errors when diverse models trained on the same library share a bias (agreement blindness), while post-stacking fold variance loses opposing shifts cancelled in the average (fold-cancellation blindness). Applying the Law of Total Variance to existing K-fold models yields an exact, parameter-free, single-query three-way ANOVA identity separating both effects, plus a Delta-Method aleatoric-epistemic boundary predicting when calibrated entropy governs binary risk versus when fold sensitivity dominates regression. Second, we establish dual parsimony: a provably dimension-free single-parameter local probe shows that dynamic routers fail not merely from high-dimensional overfitting but from scarce local signal, and linear residual fusion with fold sensitivity beats nonlinear learners. Across 22 TDC-ADMET and 45 external MoleculeNet assays, aligned convex stacking plus fold sensitivity (SCADA) ranks first among 13 ensembles, lifts blind-spot AUROC up to 0.799 externally, and cuts conformal Interval Scores by up to 19.5%.

---


### 540. [Angular Low-Frequency Modeling and Action Refinement for General Vision-and-Language Navigation](https://arxiv.org/abs/2612.34667)

**<font color=#1a73e8>作者：</font>** Xiangzhu Kong, Shaokun Wang, Peng Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-and-language navigation (VLN) requires agents to ground language instructions in visual observations and make sequential navigation decisions in unseen environments. However, generalization across diverse scenes, instruction styles, and tasks, as well as sim-to-real transfer, remains challenging. We therefore propose FLARE-Nav, a Frequency-Guided Learning and Action REfinement method for General VLN, and evaluate it across these four dimensions. First, to improve spatial understanding for generalization, we introduce an \textbf{angular low-frequency spatial representation} of panoramic observations and incorporate it into world-model training via \textbf{frequency-guided spatial representation learning}. Second, we design \textbf{Spatio-Temporal Action Refinement (STAR)}, which integrates the predicted spatial representation with navigation history to refine navigation decisions through stopping adjustment, candidate assessment, and on-demand resampling. Experiments demonstrate that FLARE-Nav achieves the best overall performance across the four generalization dimensions, with a notable 4.18 percentage point improvement in SPL over Memoir on the GSA-R2R N-Basic split. Behavioral analyses further show that it effectively mitigates directional selection and stopping decision errors.

---


### 541. [Neural Time-Spectral Compensation for Uniformly Accurate Integrators from Relativistic to Nonrelativistic Multiscale Regimes](https://arxiv.org/abs/2612.34668)

**<font color=#1a73e8>作者：</font>** Zhangyong Liang, Huanhuan Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this paper, we propose Neural Time-Spectral Compensation (NeuralTSC), a hybrid Schur-residual preconditioner for parallel-in-time integration of dispersive wave equations. As the multiscale parameter $\varepsilon$ decreases from the relativistic regime ($\varepsilon\to1$) to the nonrelativistic limit ($\varepsilon\to0$), the carrier frequencies scale as $\mathcal{O}(\varepsilon^{-2})$. At a fixed time step, classical integrators can lose accuracy as $\varepsilon$ decreases, particularly when the step is comparable to the oscillation period. Pure neural operators struggle to resolve rapid carriers and stall at their approximation floor. Exploiting this separation of scales, NeuralTSC delegates the fast carriers and commuting unitary dynamics to numerical propagation, while a neural operator compensates the remaining slowly varying phase and envelope defects in demodulated parameters without modifying the fine discrete equations. Our framework comprises two complementary realizations: Schur-residual correction between successive sweeps, and coarse-propagator compensation, which embeds the learned correction directly into the coarse propagator. We derive the exact singular spectrum of the Schur Jacobian for a causal unitary model and establish sufficient conditions for local contraction of a reduced-inverse preconditioner. Numerical experiments across five wave equations demonstrate robust generalization to out-of-distribution data and varying problem resolutions, and validate substantial reductions in iteration counts and wall-clock time relative to classical splitting methods, sequential uniformly accurate integrators, and classical Parareal in stiff oscillatory regimes, while fourth-order splitting remains competitive for weak oscillations.

---


### 542. [Verifiable Information-Theoretic HSS over General Adversary Structures](https://arxiv.org/abs/2612.34679)

**<font color=#1a73e8>作者：</font>** Yang Liu, Liang Feng Zhang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Homomorphic secret sharing (HSS) is a cryptographic framework enabling clients to distribute private inputs among multiple servers. These servers subsequently evaluate a function over the shares without compromising the confidentiality of the underlying data. In an additive HSS scheme, the final result is reconstructed by summing the output shares provided by the servers. Although efficient, standard HSS assumes that servers follow the protocol honestly. Verifiable HSS (VHSS) adds a layer of security by requiring servers to prove their computations are correct, protecting against active adversaries that might return modified output shares. However, most existing VHSS schemes are restricted to threshold adversary structures and rely on cryptographic assumptions, lacking information-theoretic security. Moreover, the few existing information-theoretic schemes exhibit significant limitations. They either restrict the adversary to multipartite structures, incur an impractical $O(m^d)$ proof size overhead, or require a stronger $Q_{d+1}$ adversary structure (where no $d+1$ unauthorized subsets cover all the servers) to evaluate degree-$d$ polynomials. This paper addresses these gaps by proposing a generic compiler that transforms any standard additive information-theoretic HSS scheme into a VHSS scheme capable of evaluating full degree-$d$ polynomials. Our compiler supports general adversary structures of type $Q_d$ and achieves a significantly smaller, linear proof size of $O(m)$. To the best of our knowledge, this is the first information-theoretic VHSS scheme for degree-$d$ polynomial evaluation over $Q_d$ adversary structures with linear proof size.

---


### 543. [Plans, Not Positions: Discrete Step Codes as Compact, Editable Text Latents](https://arxiv.org/abs/2612.34680)

**<font color=#1a73e8>作者：</font>** Mohit Joshi, Soumyadeep Nag, Vasu Sharma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Concept models first write a compact latent that fixes what an answer will say, then decode it into text. They are judged by that text, which hides whether a failure lies in the latent or in the generator that predicts it. We measure the two apart. Decoding the encoded reference answer, we ask how many entropy-coded bits a latent needs to reach a given task score, and whether changing one symbol changes only the text it describes. We also propose Discrete Step Codes (DiSC): one discrete gist code per answer and a small trace code per step, learned by reconstruction through a decoder that writes all steps in parallel. What a code is attached to matters. On grade-school derivations, the same model at the same size recovers 47.9% of the answers when its codes follow the steps and 17.2% when they follow fixed runs of positions, and NCM, which codes runs of positions, needs 12.7 times the bits of DiSC to reach its score (4.2 times on stories, 1.89 times on news summaries). On derivations and stories, editing one trace code rewrites its step and, by design, no other. Generating from the prompt is the open problem. DiSC is close to a masked diffusion model of its size on derivations and behind autoregressive models on all three tasks, because its planners spend several times the bits a token model needs for the whole answer: the codes are easy to decode and hard to predict.

---


### 544. [Interpretable Client Contribution Evaluation in Federated Learning via Partial Information Decomposition](https://arxiv.org/abs/2612.34685)

**<font color=#1a73e8>作者：</font>** Bochen Zhao, Nils Hallerfelt, Giacomo Tarroni 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In federated learning (FL), multiple clients collaboratively train a shared model without sharing their raw data. Understanding how much each client contributes to the global model is central to fair incentive design, principled client selection, and the detection of unreliable or harmful participants. Yet client contribution is typically summarised by a single scalar utility, which conflates fundamentally different sources of value: information that is unique to a client, information that is duplicated elsewhere in the federation, and information that emerges only when several clients are combined. We propose FedPID, an information-theoretic framework for client contribution evaluation based on Partial Information Decomposition (PID), characterising each client's value in terms of these three components rather than a single number. FedPID builds class-conditioned PIDs for each client from predictions on a shared server-side validation set, producing round-wise profiles of unique, redundant, and synergistic information that can be inspected directly as a diagnostic, used to compare clients, or converted into contribution-guided aggregation weights. Across heterogeneous client settings on CIFAR-10, Fed-ISIC, and ImageNet-100, FedPID recovers expected contribution orderings from first-round profiles, identifies specialist clients' class-specific contributions that scalar methods do not capture, and separates useful clients from noisy ones. As one downstream use, PID-derived aggregation weights improve performance in noisy-client settings compared with baselines. FedPID thus reframes client contribution as an informational composition rather than a single opaque score, providing both an interpretable diagnostic and a control signal for aggregation.

---


### 545. [CA3: Progressive APT Investigation Using a Forensic Memory Graph](https://arxiv.org/abs/2612.34696)

**<font color=#1a73e8>作者：</font>** Yiren Chen, Xueying Han, Wentao Li 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Advanced persistent threats (APTs) pose increasing risks to information infrastructure. APT investigation systems typically follow an attack-detection-to-reconstruction pipeline. However, most of them remain sensitive to detection errors, struggle to connect temporally scattered evidence, and offer limited control over investigation under unknown attack boundaries. In this context, we present CA3, a framework for progressive APT investigation. A Collector constructs complexity-controlled provenance graphs (PGs), and a Detector supplies provisional anomaly labels and contextual evidence. CA3 organizes topology-derived communities into a forensic memory graph, preserving witnessed cross-window relations and references to archived traces. Through delayed labeling and hierarchical reasoning, a Lead agent refines the global attack backbone while an Assistant performs bounded local verification. An evidence-gated Controller validates proposed updates and governs backward expansion and stopping, reusing investigation state as earlier windows are activated. Evaluation on four DARPA E3 and E5 datasets demonstrates the benefits of investigation-time label refinement. CA3 achieves the highest node- and edge-level Jaccard scores compared to baselines and, in a conditional scope-control evaluation initialized from fixed campaign-associated seeds, accurate-stop rates of 70\%--87\% under blind historical access. The overhead analysis on E3-CADETS further shows that incremental FMG updates reduce cumulative processing and investigation time by 57.8\% compared with rebuilding the FMG at each checkpoint. These results support CA3 as a promising framework for progressive APT investigation.

---


### 546. [Fairness-Auditable Lightweight Emotion GraphNet for Real-Time Affective Human-Robot Interaction](https://arxiv.org/abs/2612.34701)

**<font color=#1a73e8>作者：</font>** Alam Noor, Mohamed Daoudi, Muhammad Ali Farooq  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> FER models for affective human--robot interaction (HRI) are typically large, resolution-hungry, and demographically unaudited. We answer affirmatively with EmoGraphNet. Its building blocks are a landmark-graph GATv2 backbone, dataset bias metrics (ENS, SEI, Cramér's $V$, Ducher's $Z$), and group-balanced resampling, each build on prior work; our contribution is their \emph{integration} into one deployable system that closes the measure$\rightarrow$mitigate loop, and the experimental finding that this integration improves fairness and accuracy \emph{together}. A face becomes a 68-node Delaunay landmark graph processed by GATv2 blocks and a multi-scale fusion readout; at \textbf{0.19}--\textbf{0.73}\,M parameters and \textbf{37.7}\,M FLOPs it runs end-to-end in \textbf{12}--\textbf{16}\,ms ($>$60\,fps), an $8$--$230\times$ parameter reduction over CNN/Transformer baselines. A demographic bias audit is embedded in training and reported as a per-group reliability artifact. Feeding it back into an intersectional group-balanced sampler is our key result: on FERPlus (EmoGraphNet-L, reweighting exponent $\alpha{=}0.25$) overall accuracy \emph{rises} from \textbf{72.12}\% to \textbf{74.39}\% while the apparent-age accuracy gap is halved (\textbf{21.98}$\rightarrow$\textbf{10.78} points) and apparent gender reaches near-parity, gaining accuracy and fairness together, at a measured cost in macro (balanced) accuracy (\textbf{64.22}$\rightarrow$\textbf{58.95}\%). The deployed class-balanced model attains \textbf{57.5}\%, \textbf{71.9}\%, and \textbf{58.1}\% overall accuracy on FER2013, FERPlus, and AffectNet-7, and is integrated in an affective robotic-arm case study a complete, auditable, fairness-aware affective HRI system. The code is available at this https URL

---


### 547. [Where Safety Lives in Joint Attention: Localizing and Suppressing Unsafe Content in Multimodal Diffusion Transformers](https://arxiv.org/abs/2612.34704)

**<font color=#1a73e8>作者：</font>** Wenchao Zhang, Dongjie Zhang, Wangjia Yu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal Diffusion Transformers (MM-DiTs) have become a strong foundation for text-to-image generation, yet they can still produce unsafe content. Existing safety methods are primarily designed for U-Net diffusion models, where explicit cross-attention offers a natural interface for locating and editing unsafe concepts. In contrast, MM-DiTs instead mix text and image tokens through joint attention, leaving it unclear where unsafe semantics are represented and which components should be edited. To address this gap, we study safety in MM-DiTs from a localize-then-align perspective: we first use activation patching to identify the joint-attention components that control unsafe generation, and then restrict safety fine-tuning to them. Our analysis reveals that control over unsafe generation is highly localized. Across joint-attention components, the key-value (content-transport) projections are the most effective intervention targets, and patching them in only a few critical transformer blocks steers generation toward safe content nearly as effectively as patching all blocks. We then use this localization to guide safety fine-tuning. The text-side key-value projections prove to be the most reliable alignment target across multiple MM-DiT backbones and harm categories, so we restrict fine-tuning to them within their critical blocks. On SD3-M, this localized alignment matches or surpasses global fine-tuning on three of five safety benchmarks while better preserving benign quality with only a fraction of the trainable parameters, and it remains competitive with prior safety methods. These results provide mechanistic insight into where unsafe generation is controlled in MM-DiTs, together with a targeted, parameter-efficient strategy for safety alignment.

---


### 548. [Latent Bridge Trajectory Distillation for 3D Super-Resolution](https://arxiv.org/abs/2612.34705)

**<font color=#1a73e8>作者：</font>** Zhe Xiao, Jun Xiao, Jiarong Lian 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Synthesizing high-resolution (HR) novel views from given low-resolution (LR) observations with known camera poses is intrinsically ill-posed. Existing 3D Gaussian Splatting (3DGS) super-resolution (SR) methods typically incorporate pretrained restoration priors into the optimization process. However, conventional diffusion-based restoration methods follow a noise-to-HR trajectory that is poorly aligned with the 3DGS optimization initialized from LR observations, and HR details inferred independently across views can be inconsistent. To address these issues, we propose Latent Bridge Trajectory Distillation (LBTD), which progressively distills restoration knowledge along an LR-anchored restoration trajectory into the 3D representation. Specifically, a multi-view latent bridge transports LR observations directly toward the HR distribution, while a cross-view adapter enables pose-nearest views to exchange complementary information for more consistent detail recovery. Trajectory distillation then maintains a persistent bridge trajectory across successive 3DGS optimization stages, where clean HR images are estimated at intermediate steps and updated 3D renderings are fed back to advance the trajectory. For detail enhancement, we propose detail-aware Gaussian splitting, which allocates finer primitives along directions where SR supervision reveals structures beyond the evidence available in the LR observations. Experiments show that LBTD achieves state-of-the-art performance, outperforming 3DSR by 0.31-0.89 dB in PSNR while using fewer Gaussians. In addition, LBTD recovers richer details with fewer distortions, leading to sharper and more faithful HR renderings.

---


### 549. [Conformal Prediction Sets for Permutations as Bipartite Matching Graphs](https://arxiv.org/abs/2612.34712)

**<font color=#1a73e8>作者：</font>** Ran Eisenberg, Ofir Lindenbaum, Jacob Goldberger  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Permutation prediction sets may contain factorially many complete assignments, making explicit enumeration unusable even when statistical calibration is straightforward. We study how to represent such sets exactly while preserving the one-to-one constraint. A bottleneck score assigns a permutation the nonconformity of its worst selected edge; at every threshold, the accepted permutations then coincide exactly with the perfect matchings of a bipartite graph of admissible edges. The graph uses at most $n^2$ edges and supports membership, feasibility, representative-assignment, feasible-partner, and localization queries without enumerating its perfect matchings. Split conformal calibration selects the graph threshold and gives finite-sample marginal coverage of the complete assignment under exchangeability. We characterize the scope of this representation: every threshold set of a permutation score is exactly graph-representable if and only if the score has a bottleneck form. Across synthetic, sorting, and frozen pretrained keypoint-matching experiments, the method achieves near-nominal coverage and exposes localized and global ambiguity. In sorting, roughly 149 edges represent a median $2.99\times10^{12}$ accepted permutations.

---


### 550. [FolioKV: State-Complete Prefix Reuse for Disaggregated Sparse-Attention Serving](https://arxiv.org/abs/2612.34721)

**<font color=#1a73e8>作者：</font>** Chunyang Zhao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A sparse-attention server can hold a session's main KV history yet fail to reuse it, because the model's index (the per-position keys that select which historical tokens each query attends to) may be evicted while main KV survives. Reusing a prefix therefore requires both state groups to remain valid, addressable, and correctly accounted: a reusable prefix ends at the earliest missing position in any required group. We present FolioKV, a disaggregated prefill-decode system built on this state-complete prefix contract, with selection-driven read-plan materialization in prefill (SRP, integrating prior read-plan work), backing-aware reclamation (BAR), owner-mapped compact sharded indexer state at the decoder (OMS), and per-domain allocation (PDA). On GLM-5.3 with two eight-H20 nodes, against a tuned vLLM/HiSparse baseline, FolioKV reduces cold 1M-token TTFT by 44.1-44.6% (largely SRP) and four-session wall time by 75.3-75.4% (largely BAR), and cuts the makespan of eleven 512K requests by 21.7% at a 20-GiB device-KV budget where the baseline refuses the eleventh request; at 24-28 GiB, where both systems admit all eleven, the gap is 5.1-5.4%. A twelve-request run at 20 GiB finishes 16.3-16.5% sooner in both orders. The gains are bounded: a cold sweep places the TTFT crossover between 256K and 384K (2.7-6.3% slower at 64-192K), and a sixteen-request 256K completion run is 13.0% slower in one order. A pre-registered wave-2 quality screen (286 cases, 294 rows: the frozen 46 cases plus 240 adapted RULER cases) establishes equivalence at +/-0.05 in both orders; it is not an official benchmark score or a lossless-precision proof.

---


> [!TIP]
> 当前位于：**501-550**（第 11/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | **501-550** | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
