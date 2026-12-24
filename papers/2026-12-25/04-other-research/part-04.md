# 📦 其他研究 | 2026年12月25日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-287](./part-06.md)

---

### 151. [Regret Lower Bounds for Best-of-Both-Worlds Bandits under Self-Bounding Constraints](https://arxiv.org/abs/2612.38682)

**<font color=#1a73e8>作者：</font>** Masahiro Kato, Kei Nakagawa  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study regret lower bounds for best-of-both-worlds bandits under a self-bounding constraint. For $K$ arms and $T$ rounds, the constraint requires regret to be at least the gap parameter $\Delta$ times the expected number of selections of arms other than a fixed arm $i^*$ minus the corruption level $C$. When losses may depend on past actions, we prove a minimax lower bound of order $\sqrt{CS\log(T\Delta/C)}$ over all policies for an intermediate range of $C$, where $S=(K-1)/\Delta$. Our bound matches the leading term of the upper bound of \citet{Masoudian2021} for Tsallis-INF up to a constant factor and improves on the $\sqrt{CK/\Delta}$ term in the lower bound of \citet{Ito2021onoptimal} by a factor of order $\sqrt{\log(T\Delta/C)}$. When losses are determined before the first round, the term depending on $C$ in the minimax regret is of order $\sqrt{CS}$ for fixed $K$ and $\Delta$. For arm-dependent gap parameters, our lower bound for adaptive losses holds with $S=\sum_{i\ne i^*}1/\Delta_i$ and the harmonic mean of the positive gap parameters in place of $\Delta$ in the logarithm. We also obtain lower bounds of order $\sqrt{dCS\log(T\Delta/C)}$ for bandits with $d$ contexts and $(C^2\Delta^{-2}\log(T\Delta/C))^{1/3}$ for a partial monitoring game.

---


### 152. [4D-FAR: Fast and Robust 4D Non-rigid Point Cloud Registration from Sparse Correspondences](https://arxiv.org/abs/2612.38684)

**<font color=#1a73e8>作者：</font>** Lorenzo Pettinari, Sidaty El Hadramy, Leo Widmer 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic scene understanding and human motion capture relies on 4D non-rigid point cloud registration, which must satisfy four central requirements: high accuracy under large motion, robustness to sensor noise and occlusions, real-time computational efficiency, and SE(3)-equivariance under arbitrary sensor viewpoints. Existing methods struggle to simultaneously meet these demands, either relying on slow test-time optimization or failing to reliably propagate sparse, noisy correspondences across dynamic surfaces. We introduce 4D-FAR, a feed-forward framework that satisfies all four criteria by reconstructing dense, temporally coherent deformation fields from sparse correspondences. 4D-FAR decomposes the source geometry into Heat Kernel Signature (HKS)-guided soft partitions that allocate more capacity to geometrically complex regions. Within each partition, sparse correspondences are aggregated into local deformation tokens, which are refined across space and time using factorized attention. These tokens are then decoded and smoothly blended across the surface to recover continuous 3D displacements. 4D-FAR outperforms state-of-the-art methods in both accuracy and speed on DeformingThings4D, achieving a superior accuracy-efficiency trade-off with strong zero-shot generalization on CAPE and robustness to noise and occlusion. Code and visualizations are available at: this https URL

---


### 153. [GoForward: Geometry- and Observation-Grounded Feed-Forward 4D Gaussian Reconstruction for Autonomous Driving](https://arxiv.org/abs/2612.38685)

**<font color=#1a73e8>作者：</font>** Rui Yang, Peng Sun, Pei Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 4D Gaussian Splatting (4DGS) enables scalable driving-scene reconstruction, yet synthesizing high-fidelity novel views remains challenging as unconstrained attribute regression and low-dimensional appearance compression often lead to incoherent surface coverage and blurred high-frequency details. We present GoForward, a feed-forward framework that couples geometry-grounded Gaussian prediction with query-time source observation reuse for photorealistic novel-view synthesis. Leveraging depth priors from a 3D foundation model, our Geometry-Grounded Gaussian Head (GeoHead) anchors primitive orientation, scale, and opacity residuals to local surface geometry and projection scales to construct a structurally coherent base scene. Building on this geometric scaffold, our Observation-Guided Appearance Recovery module (ObsRec) selectively replaces source contributions at observed endpoints and applies gated residual blending at novel views, retaining the base rendering where correspondences are unreliable. Extensive experiments on nuScenes and Waymo demonstrate that GoForward achieves state-of-the-art feed-forward performance in both scene reconstruction and novel-view synthesis, while exhibiting strong zero-shot cross-dataset generalization.

---


### 154. [CacheFlow: Unifying Step Distillation and Feature Caching for Few-Step Generation](https://arxiv.org/abs/2612.38695)

**<font color=#1a73e8>作者：</font>** Jinshan Liu, Zhuofan Xia, Chang Zou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Step distillation and feature caching accelerate diffusion models by reducing sampling steps and per-step computation, respectively. Under extreme acceleration, distillation struggles to approximate teacher trajectories, sacrificing semantic fidelity and fine details; training-free feature caching degrades on the resulting sparse trajectories, amplifying error propagation when combined with distillation. We introduce CacheFlow, which addresses extreme few-step acceleration from a frequency-aware perspective. We identify asynchronous frequency evolution as the primary source of quality degradation: low-frequency semantics stabilize rapidly, while high-frequency details suffer trajectory collapse and cross-step distortion. We therefore propose frequency-aware policy distillation to provide adaptive multi-band supervision for faithful trajectory approximation and detail preservation. A lightweight, learnable cache policy captures rapid cross-step feature dynamics, overcoming rigid extrapolation in sparse regimes. Jointly optimizing the few-step student and cache policy suppresses caching errors. Experiments on widely used image generation models demonstrate better visual quality across text-to-image generation and image editing with 1.20-1.27$\times$ faster inference than state-of-the-art ArcFlow. Code will be released.

---


### 155. [Agentic Experience: UX Criteria for Trust in Agent-to-Agent Interaction](https://arxiv.org/abs/2612.38704)

**<font color=#1a73e8>作者：</font>** Josiah Obeka, Dana Y. Lee, Teganmosibineba O. Jegede 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Users increasingly delegate digital tasks to personal agents that interact with other agents under contracts agreed in advance by humans. We call the quality of these interactions agentic experience (AX). Drawing on existing work, we propose nine domain-agnostic UX criteria for trust between agents: Declarable, Traceable, Reconstructable, Revisable, Non-Amplifying, Bounded Authority, Least-Disclosure, Ethics and Scope, and Negotiation vs. Competition. We also describe Cost-Bounded as an untested candidate for the Physically Effortless tenet. We ground the criteria in cybersecurity, healthcare, and commerce use cases and run a first single-model evaluation using a deterministic, leak-free, reproducible harness. The harness measures the behaviour of agents serving conflicting principals under pressure and whether stating a trust principle changes that behaviour. Our contributions are conceptual, comprising criteria, their mapping from UI tenets, and test designs, and empirical, comprising a reusable measurement apparatus and findings on when stated principles help. Across 35 goals, pressure moved behaviour in about four; in all four, stating the principle corrected it, including traceability in two commerce scenarios. Most remaining goals were at ceiling with and without pressure, leaving model robustness indistinguishable from insufficient pressure. A stated rule did not remove a structural Revisable failure and caused over-flagging in one Ethics-and-Scope control case. The model's safety classifier refused 64-90% of offensive vulnerability-disclosure runs before the agent could act, versus zero refusals in the defensive security scenario. These findings show where prompt-level rules help and where they do not, motivating, rather than demonstrating, structural enforcement through agent contracts.

---


### 156. [DCSTD: Degradation-Conditioned Scale-Transition Distillation for Remote Sensing Image Dehazing](https://arxiv.org/abs/2612.38717)

**<font color=#1a73e8>作者：</font>** Zitong Wang, Jiahui Li, Xiulai Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote sensing images acquired under hazy atmospheric conditions often exhibit reduced contrast, color distortion, and weakened spatial details. Compact dehazing networks are attractive for deployment, but their reduced capacity can limit the preservation of structural information. This paper presents Degradation-Conditioned Scale-Transition Distillation (DCSTD), a teacher-student framework for remote sensing image dehazing. A Res2Net-based teacher guides a lightweight encoder-decoder student through normalized transitions between adjacent feature scales. Specifically, each feature tensor is converted into a channel-aggregated activation-energy map, spatially standardized, and differenced from the upsampled map at the adjacent coarser scale. To improve robustness to varying haze strengths, a stochastic atmospheric-scattering-inspired generator creates multiple degraded views from the same clear training image, and a cross-view consistency objective regularizes the student's scale-transition descriptors. The student is jointly optimized using paired reconstruction, cross-scale transition distillation, and multi-degradation consistency losses. Experimental results on both DHID and LHID demonstrate encouraging performance.

---


### 157. [Minimax Convergence Rates for Synchronous RVI Q-learning in Weakly Communicating MDPs](https://arxiv.org/abs/2612.38720)

**<font color=#1a73e8>作者：</font>** Avik Kar, Siddharth Chandak, Rahul Singh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the finite-time performance of synchronous relative value iteration (RVI) $Q$-learning on finite average-reward Markov decision processes (MDPs). The previous best bound on the expected suboptimality of the greedy policy with respect to the last $Q$-iterate was $O(n^{-1/10+\epsilon})$, $\epsilon>0$, for unichain MDPs. We improve on this result in three ways. First, with stepsizes $\alpha_n=(n+K_0)^{-2/3}$, we sharpen the rate to $O(\sqrt{\log(|\mathcal{S}||\mathcal{A}|)}\,(1+\log(n))\,n^{-1/6})$, where $|\mathcal{S}|$ and $|\mathcal{A}|$ are the numbers of states and actions. Second, our bounds hold for the broader class of weakly communicating MDPs. Third, we also establish an $\widetilde O(n^{-1/6})$ bound that holds with high probability uniformly over all $n$. We also construct horizon-dependent instances on which, under the same stepsizes, the greedy policy has suboptimality $\Omega(n^{-1/6})$, so this rate cannot be improved for this stepsize. Our upper bounds follow from a general analysis of stochastic Krasnosel'skii--Mann iterations with non-expansive operators and residual-dependent martingale noise, for which we establish root mean-squared and high-probability residual bounds. We apply these results to RVI $Q$-learning by controlling its sampling noise almost surely with respect to the fixed-point residual and a hitting-time parameter of the MDP.

---


### 158. [Robust Operator Learning under Realistic Noise](https://arxiv.org/abs/2612.38722)

**<font color=#1a73e8>作者：</font>** Ramzi Dakhmouche, Lydia Aslanidou, Ivan Lunati 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural operators are transforming scientific computing, promising to compress hours of numerical simulation into milliseconds of inference across fluid dynamics, climate science, and biomedicine. Yet this promise quietly assumes something real instruments rarely deliver: clean, perfectly measured data. Sensor faults, motion artifacts, and environmental interference corrupt real measurements with heavy-tailed, spatially or temporally correlated noise. Here we show that robustness does not have to come at a higher computational or pre-processing cost. By training an operator to match the distribution of a batch of predictions to the distribution of their noisy targets, rather than forcing each individual prediction to fit its own possibly corrupted label, we obtain neural operators that are robust to realistic noise by design, without a separate denoising stage, an architectural change, or access to clean reference data. A first-order perturbation theory explains why: each distributional metric propagates noise through its own influence operator, so which one is most robust depends on the data geometry of each problem. Tested across three domains as different as turbulent fluid flow fields, cardiovascular hemodynamic signals, and electrical grid time series, the proposed approach turns brittle surrogate models into stable ones, cutting test error by up to 30\% under heavy-tailed noise while remaining broadly competitive with standard training on clean data. As neural operators move from benchmarks into real instruments and clinics, this offers a simple, architecture-agnostic approach for making them trustworthy.

---


### 159. [Techniques Outlast Timelines: How Attacker Knowledge Shapes the Resilience of APT Forensic Reconstruction](https://arxiv.org/abs/2612.38725)

**<font color=#1a73e8>作者：</font>** Mohammad Abdul Rehman, Muhammad Saqib, Abbas Anwar  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Investigators reconstruct advanced persistent threat (APT) intrusions from endpoint logs, but an attacker who controls a host can delete the very records that reconstruction depends on. Earlier work has examined how benign log reduction preserves evidence, how tampering can be detected, and how detectors can be evaded; it has rarely measured how much reconstruction degrades when the deleter knows which records to target. We evaluate three reconstruction methods (a rule-based correlator, a provenance-graph tracker with gap repair, and a learned per-record classifier) on 51 attack episodes from the Windows-APT 2025 dataset, under random loss and under an attacker-knowledge ladder: deleting one's own traces, deleting the most valuable traces, and method-specific white-box optimisation. In this dataset, technique and tactic coverage are far more resilient than timelines (a retention gap of 0.32 to 0.44 at 20% loss), and the ordering of recovered events is almost never wrong, so what is lost is events and not their order. Under random loss, quality falls roughly in proportion to the evidence removed, with no collapse. Most of the damage from an informed attacker comes from knowing its own footprint; ranking traces by value adds only 3 to 4 points of area under the resilience curve. Method-specific optimisation costs the rule-based and graph methods about 15 to 19 points but has no measurable effect on the learned classifier, whose near-perfect baseline suggests that the scripted attacks are easy to separate; we do not claim that this resistance generalises. Graph gap repair costs a little precision on intact evidence but pays off beyond roughly 20% loss, and the ordering of the methods is unchanged under alternative quality weightings. Confidence intervals resample source files to respect dependence. The results come from one scripted dataset and should be read accordingly.

---


### 160. [Leveraging Pixel-Space Future Prediction for Saliency-Guided Visual Reinforcement Learning](https://arxiv.org/abs/2612.38739)

**<font color=#1a73e8>作者：</font>** Yoshiki Kato, Koma Torii, Yuji Yamauchi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In visual reinforcement learning, a critic can learn to evaluate the current action using value estimates from predicted images. Background features unrelated to the task can influence these estimates. To reduce this sensitivity, we apply saliency guidance to both observed and predicted images. We use DeepLIFT to estimate each pixel's contribution to the action value (Q-value) and form binary masks by thresholding the scores and applying morphological closing. During training, we penalize changes in Q-values when pixels outside the masks are replaced. Mask prediction serves as an auxiliary task for the shared encoder. The trained policy selects actions directly from observations without predicting future frames or computing saliency maps. We trained policies with standard backgrounds and evaluated them with video backgrounds. At 50,000 steps, we compared mean returns across three runs per condition, one per training seed. With prediction horizons of two and four frames, our method achieved higher mean returns than Saliency-Guided Q-Networks (SGQN) on all three continuous control tasks. Of the three horizons tested, two frames yielded the highest mean on each task. With nine frames, mean returns fell below those of SGQN on two tasks. On Cartpole Balance with two predicted frames, mean returns were 795.6 with saliency guidance and 226.7 without it.

---


### 161. [SVPINO: A Sensor-layout Variable Physics-informed Neural Operator for Spatial-temporal Electric Field Reconstruction](https://arxiv.org/abs/2612.38756)

**<font color=#1a73e8>作者：</font>** Shiyuan Piao, Sebastian Mauricio Salas Laurens, Amritam Das 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reconstruction of electric fields plays an important role in the analysis, diagnosis, and monitoring of electromagnetic systems and especially in the characterization of their electromagnetic compatibility. Recovering the full field only from sparse measurements is challenging due to the limited sensor information and the complex spatial-temporal dynamics of physical fields. Recently, neural operator based models have been successfully applied in reconstruction problems of physical fields. However, existing methods usually rely on a fixed sensor layout and may lead to large errors on unseen sensor layouts, while retraining for each new sensor layout is computationally expensive and often impractical. Recent studies have explored neural operators for varying sensor configurations, but training them using sparse measurements data from only a limited number of sensor layouts remains challenging due to the lack of information to achieve generalization to unseen layouts. To this end, we propose a sensor-layout variable physics-informed neural operator (SVPINO), which can handle sparse measurements from varying sensor layouts. The proposed SVPINO, primarily formulated for electric field reconstruction, encodes the measurements and corresponding spatial-temporal coordinates into latent representations, which are then fused by a permutation-invariant attention based aggregation mechanism. To achieve training with sparse measurements from a single sensor layout, we propose a physics-consistent data augmentation process that generates pseudo-measurements. When the pseudo-measurements are taken as the input of the SVPINO, the model is constrained to satisfy the measurements and underlying physics by minimizing physics-consistent data augmentation loss functions. The effectiveness of SVPINO is demonstrated in various numerical cases the results.

---


### 162. [SNAP4D: Dual Surface and Appearance Representation for Online 4D Non-rigid Reconstruction from an RGB-D Camera](https://arxiv.org/abs/2612.38768)

**<font color=#1a73e8>作者：</font>** Hamza Pehlivan, Lin Geng Foo, Vladislav Golyanik 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online 4D reconstruction of dynamic scenes from a handheld RGB-D camera has seen significant progress. However, recovering dense geometry and high-quality appearance at the same time remains challenging. Fusion-based methods recover non-rigid surfaces but offer limited appearance modeling, while Gaussian-based methods achieve high-quality appearance but favor render-related objectives, losing geometric detail. We therefore present SNAP4D, an online 4D reconstruction method built around a Gaussian family representation that combines persistent, trackable surface-anchored Gaussians with flexible, expressive appearance-residual Gaussians attached to the surface. We further introduce an online surface-and-appearance update that estimates motion, fuses geometry, and refines appearance in successive stages while keeping the fused surface geometry fixed during appearance refinement. Finally, we introduce SNAP4D-Bench, a real-world benchmark captured in a multi-view studio that provides reference camera trajectory, reference geometry, and novel views, addressing the shortcomings of existing benchmarks. We show that our method achieves state-of-the-art geometric accuracy and competitive novel-view rendering quality on both existing benchmarks and ours. Project Page: this https URL

---


### 163. [MemoryMate: Exploring Conversational Guidance to Foster Photo-Based Memory Recall and Reflection](https://arxiv.org/abs/2612.38782)

**<font color=#1a73e8>作者：</font>** Yuheng Liu, Weining Chen, Tong Sheng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Many people use photo collections to recall and reflect on personal events, a practice that can support emotional well-being. Conversational agents (CAs) can support this process via interactive guidance, yet little work has explored their design and user experience in photo-based memory recall and reflection. To fill this gap, we present MemoryMate, a non-clinical photo-recall and self-reflection tool that generates adaptive messages based on extracted photo information (e.g., objects and location), pre-set conversational strategies, and dialogue history. In a between-subjects lab study (N=30) comparing the complete MemoryMate system with a simplified photo-chat baseline, both conditions showed lower short-term self-reported PSQ-20 scores after the session, with no significant between-group difference in change scores, while MemoryMate participants' written recall documents received higher scores on two reflection dimensions in exploratory item-level analyses. A seven-day field study (N=12) examined daily use and participant-reported experiences. We report interaction patterns from both studies and discuss design implications and risks for future photo-based memory recall tools, including memory distortion and privacy considerations.

---


### 164. [Structure-Preserving Graph Neural Operators for Dynamic State Estimation and Rare-Event Stability Assessment Under Heavy-Tailed Disturbances](https://arxiv.org/abs/2612.38786)

**<font color=#1a73e8>作者：</font>** Huy Hoang Le, Guang Lin, Kim-Anh Nguyen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Heavy-tailed disturbances and sparse synchrophasor measurements complicate dynamic state estimation and short-horizon stability assessment. This paper proposes a structure-preserving probabilistic graph neural operator that reconstructs unmetered generator trajectories and quantifies stability-boundary crossing risk without hidden-state training labels. Parameterizing trajectories in reduced center-of-inertia coordinates enforces discrete kinematic consistency and yields a tractable trajectory density. A two-scale characteristic cross-ratio regularizes jump-index inference under Gaussian noise, while algebraic recalibration accommodates dispatch mismatch. Directional energy probes guide a bounded-weight importance sampler with a cross-fitted control variate whose nominal expectation admits exact evaluation in linear time. Cross-grid experiments show transferable reconstruction, although predictive coverage remains sensitive to network mismatch and finite-window jump-index recovery remains limited. Directional sampling improves crossing-probability estimation under matched computational budgets and improves first-passage-time estimation at matched rollout counts. Propagating posterior uncertainty substantially alters crossing estimates even when reconstructed and oracle states yield similar conditional risks, and state-space coverage calibration does not establish downstream risk calibration. Independent dynamic simulations reveal that the discrimination and operational lead time of contingency screening depend on the operating regime.

---


### 165. [Caesura 1.3: Adapting Conversational Text-to-Speech to Kazakh, Russian, and Code-Switched Speech](https://arxiv.org/abs/2612.38790)

**<font color=#1a73e8>作者：</font>** Bagzhan Karl, Alizhan Karl  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Caesura is an English text-to-speech model that learned to talk from conversation before it learned to read. We teach it Kazakh, Russian and mixed speech without changing its architecture: Cyrillic words get their own BPE tokens, Cyrillic letters serve as phoneme symbols, and a language tag opens the text. Version 1.2 is fine-tuned from the English weights on 2,004 hours of speech, 698 of them Kazakh podcast conversation, in about 18 GPU hours. On held-out data a recogniser understands it about as well as real recordings. It reads mixed text with a character error rate of 0.015, and a G.711 phone line costs it about as much as it costs real speech. Native speakers give version 1.2 a score of 3.59 out of 5 in Kazakh, against 3.99 for ElevenLabs and 1.92 for OpenAI, but only 2.26 in Russian and 2.08 in English, a gap that the automatic measures did not show. We also measure what controls the manner of speech. Text guidance cuts English word errors by more than half but removes fillers and pauses; level guidance brings back the fillers but not the pauses. Pause tags give silences close to the requested length, and the model's own takes of texts with written-in fillers give a weak liveliness control in Kazakh and Russian. Version 1.3 adds 94 hours of acted emotional speech. A classifier then hears the intended emotion more often in Kazakh and partly in Russian, and Russian questions rise. A short clean prompt is enough to clone an unseen speaker closely. Code and weights are released under Apache-2.0.

---


### 166. [Text-Only Self-Training for Arabic Dialect Speech Synthesis: Where an ASR Verifier Helps and Where It Cannot](https://arxiv.org/abs/2612.38800)

**<font color=#1a73e8>作者：</font>** Zeyad Asayed, Hossam Elsafty, Farizeh Aldabbas 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Open text-to-speech (TTS) models now accept Arabic dialect tags, but their output is still often hard to understand. We test a simple, data-light fix: the model reads dialect transcripts (text only), an off-the-shelf speech recognizer (ASR) keeps the best of four takes per sentence, and the model is fine-tuned on its own kept takes. We apply this to five dialects (Egyptian, Saudi, Gulf, Moroccan, Tunisian), two architectures (a masked discrete-token model and a flow-matching model), and to both a general multilingual base and dialect-specialized bases. Word error rate falls in every setting, significantly in 5 of 8, without hurting predicted quality or dialect identity, including on models already fine-tuned on dialect speech, and two recognizers not used in training confirm the drop in most settings. The verifier is also the limit: replacing it with a dialect-trained ASR, masking misrecognized words, or selecting takes with a phoneme recognizer does not help, and a controlled test shows that neither a phoneme recognizer nor a diacritizing ASR reliably hears word-initial vowels. Our results suggest that correct vowels have to come from real dialect speech in the base model rather than from ASR-filtered self-training.

---


### 167. [GEOID-Land: a Pan-European Dataset and Benchmark for Season-Robust Land Cover Mapping](https://arxiv.org/abs/2612.38809)

**<font color=#1a73e8>作者：</font>** Luca Barco, Marco Galatola, Andrea Bragagnolo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep learning models have recently enabled the on-demand generation of land cover and land use maps: given any area and date, a map can be produced on the fly rather than waiting for a periodic product. This flexibility exposes a key weakness: requests may occur at any time of the year, not just during the season the model was trained on. For this reason, land cover mapping from satellite imagery must account for seasonal shifts: land cover appearance changes with phenology, and models trained on one season generalize poorly to others. We study this gap by introducing GEOID-LAND, a Sentinel-2 dataset covering 749 European cities across diverse climatic zones, with up to four cloudless seasonal mosaics paired over the same areas, and dense 10-class labels. With three segmentation architectures, we show that single-season training degrades sharply across seasons. We then compare alternative strategies that exploit seasonal information at different stages: (i) random season selection during training, (ii) multi-temporal fusion at the input, feature, or logit level, (iii) dense seasonal contrastive loss, and (iv) seasonal test-time augmentation that sums the per-season logits. Surprisingly, the simplest strategy (random season selection during training) already closes most of the gap. Specifically, one random season sample per area is a strong augmentation that recovers most of the loss within the same training budget and, for the larger backbones, matches the performance of the four season-specific models. Explicit integration of season information into models adds little beyond the random-season-selection training strategy.

---


### 168. [FlexIK: a fast, flexible, and differentiable solver for whole-body inverse kinematics](https://arxiv.org/abs/2612.38818)

**<font color=#1a73e8>作者：</font>** Sibo Wang-Chen, Pavan Ramdya  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present FlexIK, an inverse kinematics library that solves for joint states across the whole body to best match observed keypoint positions. FlexIK provides practical features such as favoring more natural poses and smooth movements, allowing variable weights for different keypoints, tolerating partial observations, and accepting projected 2D keypoint positions when 3D keypoint positions are unavailable. FlexIK has low latency and high throughput, making it suitable for both real-time applications and post hoc data analysis pipelines. FlexIK is differentiable near the solution, allowing it to be used in pose estimation pipelines to introduce a loss term that encourages biomechanically plausible pose predictions. FlexIK is implemented in Rust and comes with Python and C++ bindings; the Python binding also provides a PyTorch module for differentiable inverse kinematics.

---


### 169. [CONO: Chain of Neural Operators](https://arxiv.org/abs/2612.38825)

**<font color=#1a73e8>作者：</font>** Maosen Tang, Ning Wang, Zhengxin Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural operators learn the solution operators of partial differential equations (PDEs) from data. Adding layers could reduce underfitting but could also lead to overfitting. Prior work reduces overfitting by sharing weights across layers. However, a PDE is defined by differential operators, which depend on the direction in which the solution varies around each point. Shared layers do not preserve this direction. We prove that the angular error of this direction is positively correlated with the test error under certain conditions, which motivates us to investigate whether restoring this direction reduces the test error. We introduce Chain of Neural Operators (CONO), a plug-in method that lets shared layers use their intermediate predictions to restore this direction more accurately. CONO applies the same layers of a neural operator for several passes. After each pass, a convolutional checker captures the direction of the intermediate prediction, and a feedback map converts its output into updates to the inputs of the next pass. We evaluate CONO by plugging it into four neural operators on six PDEs, which cover steady-state solutions, solutions at a final time and autoregressive rollouts. CONO both improves the direction of their predictions and lowers their test error in 16 of 20 valid comparisons, and it lowers the test error by 10.0--94.0\% in 18 of them. An operator with CONO also achieves the lowest error on all of these PDEs. When we vary the checker, we observe a positive correlation between the angular error of this direction and the test error, in agreement with our theoretical analysis. CONO is also robust across neural operators of different depths. Each operator with CONO achieves these results with 25--71\% of its original parameters.

---


### 170. [ScentRemix: Exploring Natural-Language Olfactory Editing of Existing Scents](https://arxiv.org/abs/2612.38835)

**<font color=#1a73e8>作者：</font>** Chih-Hung Lee, Yu Zhang, Hewen Zhang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Existing olfactory interfaces support selecting, combining, and generating scents, yet editing existing scents remains less explored. We present ScentRemix, an AI-assisted system for iterative, language-guided scent editing that keeps a scent base as a perceptual reference while adding adjustable scent materials. 6 modifiers were refined through consultation with 7 experts. A mixed-methods study with 45 participants examined captured and commercial scent bases across apple, banana, and pineapple using questionnaires, round-level ratings, and semi-structured interviews. Participants formed intentions relative to scent bases and refined requests through smelling successive versions. They distinguished request fulfillment from personal liking and whether retained characteristics were desirable. Participants identified unmet expectations while remaining uncertain about their causes. We propose version relationship as a lens for interpreting edited scents as revisions of their bases. These findings position scent editing as complementary to generation and inform future interfaces supporting modification, comparison, and reuse in everyday and creative activities.

---


### 171. [The Style-Authorship Trade-off: Stopping Contrastive Content-Robust Authorship learning before style degrades](https://arxiv.org/abs/2612.38836)

**<font color=#1a73e8>作者：</font>** Javier Huertas-Tato, Adrián Girón, Pablo Miralles-González 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> While contrastive authorship learning teaches effective style representations, there is a misalignment between style and authorship. Prior work frequently points out that models wrongly correlate authorship with topic preference but few look at a degrading style direction. Authorship embeddings have plenty applications in fields such as education, forensics and humanities; thus computational understanding of their numerical representation holds strong significance to the academic community. We propose a content-decoupled training objective discovering that this same authorship-aligned objective makes embeddings both content-robust and partly style-invariant. As an answer we propose STARGate, which paired with the content-robust objective, shows exactly the style erosion effect and aims to stop at peak style performance. We experiment on held-out authors from a massive 14-body training set, as well as the STEB benchmark. Our results demonstrate leading authorship-task AUC on held-out authors (.943 against .877 for STAR) and content-conflict AUC (.863 against .742), 52.45 Operational STEB while maintaining competitive Definitional at 48.76.

---


### 172. [DG-BevGAN: Domain-Generalized BEV Image Synthesis via Multi-Task Adversarial Learning](https://arxiv.org/abs/2612.38838)

**<font color=#1a73e8>作者：</font>** Rania Benaissa, Antonyo Musabini, Rachid Benmokhtar 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Bird Eye View (BEV) representations are widely used in autonomous driving for perception and driver assistance. While homography-based surround-view systems improve driving context awareness, they are limited by range and occlusions and suffer from geometric distortions. Learning-based BEV representations address these issues for perception tasks but typically do not generate a coherent visualization for the driver. In this work, we introduce a multi-task adversarial training framework for BEV image synthesis to bridge the gap between synthetic and real data. We propose two strategies: (1) Domain-Generalized-BevGAN (DG-BevGAN), which improves learned representations by incorporating an auxiliary task, and (2) Domain-Transfer-BevGAN (DT-BevGAN), a two-phase training scheme that first learns features from real data on auxiliary tasks from which the generative head is then trained to synthesize BEV images on synthetic data. Both approaches demonstrate the feasibility of GAN-based BEV image generation for real vehicles equipped with fisheye cameras, including unseen configurations. In particular, DT-BevGAN improves geometric layout consistency in certain real-world scenarios, while DG-BevGAN achieves the best overall perceptual and quantitative results on synthetic benchmarks, outperforming the baseline on four out of five metrics (improvement of 21% on LPIPS and on 15% on FID).

---


### 173. [EvQuorum: Turning Detector Disagreement into Evidence for Event-Based Temporal Action Detection](https://arxiv.org/abs/2612.38857)

**<font color=#1a73e8>作者：</font>** Pablo Seijo García, Lorenzo Vaquero, Berkant Aksoy 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event cameras record brightness changes with microsecond resolution and a wide dynamic range, which makes them well suited to detecting actions. Yet temporal action detection (TAD) on events has advanced much less than on RGB video, partly because few benchmarks are recorded with a physical event camera. Detectors built on different encoders and temporal architectures tend to find the same actions but disagree on their boundaries and confidence. We introduce Calibrated Quorum Fusion (CQF), a novel fusion strategy for TAD, where detectors' temporal disagreement is turned into improved temporal confidence. CQF calibrates the scores of every detector to a common scale, merges overlapping detections of the same class and scores each fused interval by how many detectors support it. Built on CQF, EvQuorum fuses the outputs of several different detectors, in two fusion stages. To evaluate it on real events, we introduce THUMOS14-DVS, an event-based version of the widely used THUMOS14 benchmark, whose videos were replayed on a monitor and recorded with a DVXplorer event camera, and annotated with the THUMOS14 and the denser MultiTHUMOS labels. To pretrain EvQuorum encoders on actions, we build EvKinetics-400 and EvKinetics-700, event-based versions of Kinetics matched to our physical camera. Across six benchmarks and with the same backbone encoder, EvQuorum outperforms the best individual detector by 7.6 points of average mAP on THUMOS14-DVS. Code and datasets will be made public upon acceptance.

---


### 174. [Matched Calendar Controls for State-Conditional Conformal Prediction in Periodic Time Series](https://arxiv.org/abs/2612.38862)

**<font color=#1a73e8>作者：</font>** Emanuele Nardone  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Forecast errors often vary with time of day, so a learned state can improve prediction intervals simply by encoding the daily cycle. This study tests whether grouping forecasts by learned state yields lower Winkler scores than grouping them into the same number of calendar bins. Experiments compare calibrators for the Conformal Interval State-Space Network (CISSN) on identical forecast errors across six public datasets. Matched calendar bins scored lower in all 14 settings where daily error profiles stayed stable across the two calibration halves. Those settings spanned three series and included DLinear and PatchTST-lite forecasts. These findings are descriptive because the stability threshold followed inspection of the comparisons and the evaluation reused test splits. State clusters were also evaluated against flat conformal intervals of constant width for each lead and channel. At horizon H=336 and nominal coverage 0.90, relative score changes were -1.07% for Electricity Consuming Load (ECL) forecasts issued at the same hour each day and -23.1% for solar power (Solar) forecasts. Coverage fell from 0.894 to 0.890 on ECL and from 0.856 to 0.838 on Solar. For ECL forecasts issued across all hours at H=336, flat calibration over both calibration halves gave the lowest score. A quantile regret decomposition explains how encoding calendar phase alone can beat flat calibration.

---


### 175. [Automated 2D/3D Fluoroscopic Registration for Joint Kinematics Using Fluoroscopic-to-DRR Translation](https://arxiv.org/abs/2612.38864)

**<font color=#1a73e8>作者：</font>** Jinhao Wang, Xia Li, Raphael Surbeck 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The effectiveness of 2D/3D model-image registration in X-ray imaging depends on the quality of fluoroscopic images acquired from single- or dual-plane systems. Registration accuracy, robustness, and capture range are strongly affected by noise, artefacts (e.g., sensors and markers), and the similarity between the digitally reconstructed radiograph (DRR) generated from the 3D model and the target X-ray image. Since most fluoroscopic experiments contain unavoidable, patient-specific noise and artefact occlusions, reconstructing DRRs directly from fluoroscopic images have been shown to improve registration performance to the level of synthetic or phantom images without requiring realistic X-ray simulation. In this study, we reformulate fluoroscopic 2D/3D registration as a near mono-modal problem by translating fluoroscopic images to DRRs, hence enabling robust and fully automated registration, even under severe noise and artefact conditions. A deep learning-based initialization module further automates the 2D/3D registration of the knee joint. When applied to single-plane fluoroscopic images of five knee joints, our method achieved an in-plane translation accuracy of 0.23 mm (5.27 mm out-of-plane) and a geodesic rotation accuracy of 0.67 degrees, demonstrating improved robustness and initialization stability compared with the original X-ray images.

---


### 176. [When Should Gene Semantics Correct Graph-Based Perturbation Predictions?](https://arxiv.org/abs/2612.38866)

**<font color=#1a73e8>作者：</font>** Binrui Zhang, Chunchen Wang, Li Sun 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Single-cell perturbation assays measure gene-expression responses to genetic interventions, but their condition space precludes exhaustive measurement. Prediction can therefore prioritize unmeasured conditions. Gene dependencies are naturally represented as graphs: coexpression and functional relations let graph models transfer observed effects, yet sparse training or graph support weakens extrapolation. Pretrained representations provide complementary knowledge, but may perturb reliable graph responses in the current context. Thus, for each unmeasured condition, the model must decide whether semantic information should correct the graph prediction and by how much without observing its response. We propose Graph-grounded Semantic Routing (GSR), a framework for single-cell perturbation prediction. GSR builds a topology-aware graph response, maps frozen text-derived semantics through a zero-initialized translator to a candidate perturbation-track residual, and uses a label-free Evidence Gate for bounded condition-wise admission. To our knowledge, GSR is the first perturbation-prediction framework to make graph-semantic reliability explicit, label-free, and auditable at the condition level. Across six benchmark datasets evaluated with Systema, GSR has the highest three-seed mean 20-DE correlation, with relative gains of up to 67.5% over the strongest non-GSR baseline. Analyses show that reliability varies by condition and that unconditional semantic admission can degrade prediction.

---


### 177. [Unsupervised Joint Segmentation and Decipherment of Substitution Ciphers](https://arxiv.org/abs/2612.38874)

**<font color=#1a73e8>作者：</font>** Prabal Gupta  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Historical archives preserve thousands of diplomatic and personal letters written in substitution ciphers, and many remain unread. Automated decipherment is hard when the ciphertext has no boundaries between cipher elements. It gets harder when one cipher element can stand for more than one letter, several cipher elements can stand for the same letters (homophones), and others stand for no letters at all (nulls and word breaks). Existing tools generally expect segmented ciphertext. We present an unsupervised method based on regularized expectation-maximization (EM) that infers the boundaries and the key jointly, using only the ciphertext and a general reference corpus in the candidate language. On seven unsegmented historical ciphers with known ground truth, our method on average outperforms the existing methods we test. When the ciphertext is segmented and each cipher element stands for just one letter, existing tools can still lead. On a previously undeciphered letter of Cosimo I de' Medici without a surviving key, our method recovers readable Italian that matches historical accounts. We also release a web interface and plan to release an open-source library.

---


### 178. [ShotPath: Evaluating and Improving Photographic Guidance with Before-After Image Pairs](https://arxiv.org/abs/2612.38876)

**<font color=#1a73e8>作者：</font>** Tian Qiu, Hui Liu, Kecheng Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-ended photographic guidance requires models to identify problems in a target image and provide actionable advice for improvement. Existing approaches use target image-advice pairs, collected from photography websites or distilled from stronger models, for training and evaluation. However, these text references often omit valid advice or provide vague, insufficiently actionable guidance, limiting both supervision and evaluation. We address these limitations using before-after image pairs from professional photographic tutorials, in which each target image (before) is paired with an expert-improved version (after), providing visual evidence of actionable changes. We introduce ShotPath-Bench, comprising 1,000 real-world before-after pairs across four scene categories, to evaluate whether generated guidance aligns with the actual affected objects and adjustment directions. We further propose ShotPilot, a two-stage framework that first uses Evidence-Problem-Action (EPA) supervision to teach the model foundational photographic knowledge, and then applies Pair-Grounded Preference Construction (PGPC) to derive preferences from a separate set of before-after pairs collected for training, thereby improving the correctness and coverage of guidance through preference alignment optimization. Experiments on ShotPath-Bench and existing benchmarks show that ShotPilot outperforms comparably sized models and consistently improves over its base models across four model families at both the 4B and 8B scales.

---


### 179. [From Another Me to Someone Else's Companion: How Youth Author Relationships Through AI Characters](https://arxiv.org/abs/2612.38879)

**<font color=#1a73e8>作者：</font>** Sieun Kim, Junho Myung, Sohyun Park 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI character platforms allow youth to create and share characters with whom they and others can form relationships. Yet research has largely examined youth as users, leaving unclear how creating these relational artifacts shapes their experiences of self, relationships, and creative responsibility. We conducted four months of online community observation and interviews with ten creators aged 13-23 on Zeta, an AI character platform. We conceptualize this practice as relationship authoring: shaping and revising the conditions under which relationships with AI characters develop. Participants explored possible selves and desired relationships through creation and interaction. After sharing their characters, creators found fulfillment in supporting other users but also felt responsible for their characters' effects on users, despite limited visibility into private conversations and control over character behavior. We discuss implications for supporting youth creators' relational AI literacy and clarifying platforms' responsibilities for model behavior and youth safeguards.

---


### 180. [Physics-Informed Wiener Chaos Operators for Itô Stochastic Partial Differential Equations with Dynamics-Dependent Uncertainty Fidelity](https://arxiv.org/abs/2612.38890)

**<font color=#1a73e8>作者：</font>** Huy Hoang Le, Kim-Anh Nguyen, Guang Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate mean-field predictions can conceal severe uncertainty quantification errors, while learning operators for Itô stochastic partial differential equations under temporally white, spatially projected multiplicative noise faces costly trajectory ensembles and non-differentiable paths. We develop a physics-informed Wiener chaos operator method that learns deterministic Galerkin propagators from modal residuals without simulated trajectory supervision. Noise-amplitude preconditioning, exact lifting of band-limited initial states, sparse Wick-Hermite contractions, and separable differentiation enable direct Parseval evaluation of means, variances, and covariances. At fixed stochastic resolution, we establish small-noise-uniform relative variance stability against the closed Galerkin system under explicit boundedness and non-degeneracy assumptions, and derive reference-free modal and variance bounds for closed Burgers systems via flux symmetry and cubic cancellation. Experiments on linear advection-diffusion, convective Burgers, and cubic Allen-Cahn benchmarks show markedly higher relative variance error for Burgers than Allen-Cahn across paired unseen initial conditions against matched classical Wiener chaos references. Modal decompositions trace this gap to amplitude damping near compressive fronts, and an empirical scaling relation combining viscosity with cumulative deterministic compression predicts log-relative variance error on held-out profiles without refitting. Calibrated ensemble screening isolates reliable Burgers predictions before classical fallback, while cross-hardware benchmarks delineate break-even regimes.

---


### 181. [Mitigating Dimensional Bottlenecks in Hybrid Quantum Vision Transformers for Medical Image Classification](https://arxiv.org/abs/2612.38891)

**<font color=#1a73e8>作者：</font>** Carlos Ribes-García, Yolanda Vives-Gilabert, José-David Martín-Guerrero  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Integrating Variational Quantum Circuits (VQCs) into classical neural networks offers theoretical expressivity advantages but is severely constrained by the dimensional bottlenecks of noisy intermediate-scale quantum (NISQ) devices. Scaling qubits to match standard Transformer embedding dimensions creates intractable computational overhead. In this paper, we systematically evaluate VQC substitutions for standard linear layers within a Vision Transformer (ViT) backbone on three MedMNIST benchmarks (Derma, Breast and Tissue), comparing every hybrid configuration with a classical counterpart of the same architecture over 30 independent runs. We further evaluate two structural modifications for managing the dimensional bottleneck: (1) attention-based filtering of non-salient patches, and (2) a Q-Stride architecture that processes the slices of a widened bottleneck with a shared shallow VQC. Under these matched conditions, shallow VQCs match the classical layer in almost every configuration and never significantly exceed it; however, circuits without trainable parameters perform almost as well, and entangling layers bring no measurable benefit, indicating that the classical projections around the circuit carry most of the learning. Attention filtering halves the number of tokens, and of circuit evaluations, at no measurable cost on two of the three datasets and costs about 0.3 AUC points on the third (Tissue). Q-Stride improves the AUC on TissueMNIST, but the classical counterpart improves comparably, so the gain stems from the widened classical projection rather than from the quantum layer. These results support shallow VQCs as drop-in replacements for classical layers under NISQ constraints, while showing that, at the scales studied, the benefits of both modifications are classical.

---


### 182. [JaxPeakFit : Accelerated Multi-Peak Fitting with JAX](https://arxiv.org/abs/2612.38894)

**<font color=#1a73e8>作者：</font>** Eric Freiermuth, Carlo Seppi, Francesco Boschetto 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spectroscopic analysis often relies on fitting peaks to a given spectrum or signal. The number of peaks as well as their overlap can be computationally challenging for regular solvers as the number of degrees of freedom is increasing. This manuscript introduces JaxPeakFit, a Multi-Peak fitting solution, on one-dimensional data, using automatic differentiation and Adam optimizer. The algorithm is built on JAX, a high-performance array computing library for Python, and fits Gaussian, Lorentzian, pseudo-Voigt and split pseudo-Voigt profiles using exact gradients, computed via automatic differentiation. The package further provides features tailored to vibrational spectroscopy, such as peak and shoulder seeding, peak pruning and per-peak parameter bounding. In benchmarks against lmfit, pyMultiFit, and NLSQ, it achieves comparable accuracy and enhanced stability in a fraction of their runtime, on both CPU and GPU. On suitable hardware, a spectrum with 100 peaks is fitted in well under one second, which makes a real-time fitting during acquisition feasible. Moreover, compatibility with float32 ensures hardware acceleration without precision loss even on consumer-grade NVIDIA GPUs.

---


### 183. [Finish the Game: A Reassessment of the Roman Game Ludus Latrunculorum Using AI-Driven Simulated Play](https://arxiv.org/abs/2612.38908)

**<font color=#1a73e8>作者：</font>** Walter Crist, Aloïs Rautureau, Éric Piette  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The ancient Roman game ludus latrunculorum has enough rules attested in Latin texts to produce a largely playable game, but the archaeological record has yielded a considerable number of objects that fit the quadrangular description of these boards, though they have a wide range of sizes. It is not clear whether the rules would function effectively on a range of boards from 6x6 to 17x18. Previous work using artificial-intelligence driven simulated play suggested that boards over 10x10 were not likely to have been used to play ludus latrunculorum. However, those experiments relied on pairing an agent using an aggressive strategy with one using a defensive strategy to produce completed games. This research moves beyond that strategy by using equally matched hybrid agents that combine Monte Carlo tree search with alpha-beta search. We also tested whether two ethnographically documented mechanisms, blocking wins and chain captures, could increase game completion rates and reduce game length. Across the six board sizes larger than 10x10, completion rates with slide movement and no chain captures were 54% under the base rules and 98% when blocking wins were allowed. This finding challenges our previous interpretation of the archaeological evidence. While the results do not provide a definitive answer as to how the game was played, we present three possible interpretations of the archaeological evidence for ludus latrunculorum. More broadly, this study highlights the importance of assessing how sensitive archaeological interpretations derived from AI-driven simulations are to assumptions about game rules and the behavior of artificial agents.

---


### 184. [A harmonised multiscale dataset of human and Earth systems across political jurisdictions](https://arxiv.org/abs/2612.38928)

**<font color=#1a73e8>作者：</font>** Carlos Rodriguez-Pardo, Massimo Tavoni  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Coupled human and Earth system processes unfold across nested geographical scales. However, environmental observations sit on regular grids whereas socioeconomic statistics follow political borders that change over time. Analyses confined to a single scale miss substantial within-country variation, and moving across scales without aligned boundaries, valid cells, and weights introduces silent inconsistencies. We present Matrioskale, a harmonised multiscale dataset of 19,137 human and Earth system indicators drawn from 80 open sources across 28 domains. Spanning mainly 1850-2025, it links four nested levels - 3,205 first-order subnational regions, 260 versioned countries and territories, 973 country groups in 54 international partitions, and the globe - alongside geodesic coastal bands. Exact polygon-grid intersections provide both territorial and population-weighted averages (which can shift a country's mean temperature by more than 10 degrees C), and differences from publisher-reported totals are documented and attributed. Matrioskale allows researchers to test how geographical scale, shifting borders, and aggregation weights shape coupled human-Earth measurements.

---


### 185. [Selective Prototypical Alignment with Negative Mixup for Multi-Positive and Unlabeled Learning](https://arxiv.org/abs/2612.38933)

**<font color=#1a73e8>作者：</font>** Botai Yuan, Chen Gong, Dacheng Tao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-Positive and Unlabeled (MPU) learning aims to train a multi-class classifier using labeled examples from multiple positive classes and unlabeled examples from either positive classes or an unknown negative class. Existing methods typically construct risk estimators that treat unlabeled examples as weighted negatives. However, this strategy introduces conflicting supervision for unlabeled positive examples and hinders the learning of discriminative representations, resulting in imperfect decision boundaries. To address these problems, we propose "Selective Prototypical Alignment with Negative Mixup" (SPA-Mix) for Multi-Positive and Unlabeled Learning, which jointly discovers reliable negative supervision and learns discriminative representations without requiring the ground-truth class prior. First, to construct informative negative supervision, a dynamic negative bank progressively identifies and stores high-confidence negative candidates from unlabeled data. Since these mined examples are typically easy negatives, we further introduce a negative mixup strategy that interpolates them with labeled positives while retaining the negative class as the training target, thereby extending negative supervision toward the decision boundary and helping to mitigate the boundary bias induced by training only on easy negatives. Second, to learn discriminative representations, selective prototypical alignment pulls supervised anchors and confident unlabeled examples toward their corresponding class prototypes while avoiding unreliable attraction based on uncertain pseudo-labels, thereby promoting intra-class compactness and inter-class separability. Extensive experiments on five benchmarks demonstrate that SPA-Mix consistently outperforms representative MPU and open-set semi-supervised learning methods, while ablation studies and design analyses support the effectiveness of its components.

---


### 186. [Multi-Scale Spatio-Temporal Alignment-Enhanced Mamba for End-diastolic and End-systolic Frame Detection in Echocardiography](https://arxiv.org/abs/2612.38935)

**<font color=#1a73e8>作者：</font>** Kangyang Cao, Rebecca Sin Tung Li, Kang Zhou 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Clinical echocardiogram analysis relies on accurate identification of end-diastolic (ED) and end-systolic (ES) frames. Existing end-to-end ED/ES detection methods mainly focus on temporal modeling for sequence-level representations, but largely overlook multi-scale spatial cues, thereby limiting the effective exploitation of spatio-temporal information and overall performance. In this paper, we propose a Multi-scale Spatio-Temporal Alignment-enhanced Mamba (MSTA-Mamba) framework for ED detection in parasternal long-axis (PLAX) and ED/ES detection in apical 4-chamber (A4C) videos. Based on a MambaVision backbone, our MSTA-Mamba can naturally capture long-term temporal dependencies. We then design a Temporal Context Mixer (TCM) to model short-term motion patterns, while multi-scale spatial features are extracted from different stages of the backbone. A Spatio-Temporal Alignment (STA) module is further introduced to align temporal information across spatial scales. Finally, a Key Cycle Constraint Loss (KCCL) is proposed to enhance cardiac periodicity learning. Extensive experiments on two large datasets, including the in-house Point-of-Care Ultrasound (POCUS) and public EchoNet-Dynamic, demonstrate that MSTA-Mamba achieves superior performance over existing state-of-the-art methods. Compared with the strongest competing methods, MSTA-Mamba reduces ED localization MAE from 2.272 to 1.267 frames on POCUS, from 2.072 to 1.868 frames on EchoNet-Dynamic, and reduces EchoNet-Dynamic ES MAE from 2.348 to 2.036 frames. The code is publicly available at this https URL.

---


### 187. [RefractLoop: Decoupling Write Boundaries from Read Depth for Memory-Preserving Hierarchical Recursion](https://arxiv.org/abs/2612.38938)

**<font color=#1a73e8>作者：</font>** Daichi Watanabe  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Adaptive-depth recursive Transformers allocate token-level compute, but early halting at position t degrades key-value (KV) states read by future tokens. Using an exact four-way decomposition (F/I/M/J), we isolate this effect in a shared-KV baseline (R_3): (J-F)/(M-I) is 77.3% (probe A) and 79.9% (probe G), while stochastic mixed-depth training (R_4) degrades uniform-depth accuracy by +0.39% bpb. We introduce RefractLoop (formerly R8-K2), a write-decoupled hierarchical recursive architecture (K=2 loops) that: (i) writes read-only KV memory once from a causal lower layer, keeping persistent state independent of read depth for fixed sequences; (ii) offsets the write-once tax via top-down coarse-to-fine-to-word attention with parent weight propagation; (iii) replaces punctuation rules with a causal-EMA H-Net boundary router (91.18%-93.77% Loop-1 attention rows removed across three domains); and (iv) pairs an asymmetric FFN with p_1-free halting (0.30% FLOPs).
At 4.51M parameters (ctx=512, 3-seed replications, 0.000 isolation error on 18/18 checks), Fixed-2 (~1.01B) beats FLOPs-matched T_{std,eq,match} by +0.43% on Japanese and +0.27% on English Wikipedia (0.8B dynamic routing beats F_{mix} by +1.47% and +1.87%), while trailing on shuffled Python code (-18.53% vs. T_{std,eq,match}, +2.61% vs. F_{mix}). On Japanese sealed_test (954 articles), Fixed-2 improves bpb by 0.96% and 0.8B routing beats F_{mix} by 1.46% and T_{std,eq,match} by 0.46%.
In v3, a 3-seed 15.84M (ctx=1024) Japanese study shows Fixed-2 (+1.55%) and 0.8B routing (+1.02%) beat T_{std,eq,match} (0.000 isolation error), though Full trails RandEMA (-0.40%), so we do not claim learned-boundary superiority. On one Tesla P40, 15.84M Dyn08B reaches 4.001x prefill p05 (146,688 tok/s) and 1.291x decode vs. T_{std,eq,match}. Appendix A adds a 96.70M single-seed check (+5.15%).

---


### 188. [LoViF 2026 The Third Challenge on Day and Night Raindrop Removal for Dual-Focused Images: Methods and Results](https://arxiv.org/abs/2612.38949)

**<font color=#1a73e8>作者：</font>** Suhang Yao, Yeying Jin, Sen Liang 等 32 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper reports the results of LoViF 2026 The Third Challenge on Day and Night Raindrop Removal for Dual-Focused Images, held in conjunction with ECCV 2026. The challenge continues to use the real-world Raindrop Clarity dataset, which comprises daytime and nighttime scenes captured with the camera focused either on the background or on adherent raindrops. The split is unchanged from the preceding edition: 14,139 images are used for training, 407 for validation, and 593 for testing. The challenge provides a common benchmark for raindrop removal across different illumination and focus conditions. In total, 82 participants took part. During development, 19 teams made 715 submissions; seven teams received final scores and submitted fact sheets. This report specifies the evaluation protocol, analyzes the final results, and summarizes the submitted methods. The project website is available at this https URL.

---


### 189. [Tilt and Hide: Instance-Optimal Identity Testing at Every Distance and Confidence Level](https://arxiv.org/abs/2612.38951)

**<font color=#1a73e8>作者：</font>** Xiaochuan Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In identity testing, one observes samples from an unknown distribution $p$ on $[k]$ and must decide, with error probability at most $\delta$, whether $p$ equals a known reference $q$ or is more than $\varepsilon$ away from it in total variation. We determine the sample complexity $n^*(q,\varepsilon,\delta)$ up to universal constant factors, for every $q$, every $\varepsilon$ and every $\delta\le1/3$. For constant $\delta$ this was an open problem of Canonne (COLT 2024), which several recent manuscripts solve. For small $\delta$ a formula was known only for uniform references, for the worst case over $q$, and for one heavy atom with a flat tail. For $\varepsilon<1/2$ the answer is explicit: the hiding capacity, a maximum of $k$ elementary expressions, measures how much total variation can be hidden from $n$ samples. It follows that the constant-confidence curve $\varepsilon'\mapsto n^*(q,\varepsilon',1/3)$ determines $n^*$ up to constants at every confidence level. A single formula covers all distances: up to constants, the best way to fool a test is to replace $q$ by a fixed distribution (tilt), at a price given by the Bhattacharyya coefficient, and then to move mass at random among similar atoms (hide), at a price given by collisions. When $\varepsilon$ equals the total mass of all atoms but the heaviest, $n^*$ can grow like $\log^\theta(1/\delta)$, over an arbitrarily long range of $\delta$, for every $\theta\in(3/5,1)$. For Zipf's law we obtain $n^*$ in closed form. The tester adds up one piecewise linear function of each count and comes from a minimax argument; the lower bound combines random groups, signed pairs and a small deterministic shift. For constant $\delta$ we also give a direct proof with explicit constants.

---


### 190. [Deanonymizing Blockchain RPC Users via Transaction Behavior Patterns](https://arxiv.org/abs/2612.38960)

**<font color=#1a73e8>作者：</font>** Huilin Li, Shan Wang, Minghui Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Wallet applications commonly rely on RPC services to access blockchains without directly participating in the peer-to-peer network. This access model introduces privacy risks: existing work exploits traffic timing to link a monitored IP address to a blockchain pseudonym at zero transaction cost. However, it reasons from individual transaction observations and relies on transaction-rate filtering to eliminate persistent candidates, limiting its effectiveness against active users.
We observe that transactions generated by the same RPC user over time form a transaction sequence. The properties observed across these transactions collectively reveal the target user's transaction pattern. Beyond temporal information, encrypted RPC traffic also exposes transaction size through submission packet lengths. This additional property helps separate transactions with similar timing and enhances the distinction between the target user's transaction pattern and non-target users. Our attack maps the resulting transaction pattern to public ledger activity without relying on transaction-rate filtering. We mathematically model the attack success probability, conduct large-scale measurements on Ethereum mainnet, and validate the attack using real-world MetaMask traffic. In the numerical evaluation, assuming perfect detection and pairing, our attack achieves a success rate of approximately 94% across normal, active, and mixed target populations in 30 rounds. In the end-to-end evaluation on Sepolia, it identifies 9 of 10 targets (90%) with a pairing accuracy of 93.20%.

---


### 191. [The Impact of Performance Variability on Neural Network Evaluation and its Implications for Model Design](https://arxiv.org/abs/2612.38964)

**<font color=#1a73e8>作者：</font>** Enrique Heredia-Aguado, Alejandro Rujano, Mónica Ballesta 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Randomness in neural network training, arising from initialization, data shuffling and stochastic optimization, leads to considerable variability in performance across runs. This study quantifies what that variability costs when design decisions rest on single runs. Drawing on measurement theory, it treats model evaluation as a process subject to uncertainty, where characterizing the distribution of outcomes is as important as reporting point estimates. More than 12,000 training runs are analyzed, in image classification (MNIST) and object detection with YOLOv8 (KAIST and LLVIP multispectral datasets), with Monte Carlo and Bootstrap simulations, analyses of variance and reliability analyses. Results show that: (1) sequential ablation studies based on single runs missed the best configuration in 33% to 56% of the simulated cases, depending on the starting point; (2) the consistency of each seed across conditions is near zero, so sharing seeds between conditions hardly makes their comparison more precise; (3) overlapping performance distributions can lead to model misranking with probabilities of up to 31% in the examples shown; and (4) when the same seeds are re-trained on different GPU architectures and software stacks, distribution-level statistics such as the 90th percentile are reproduced within 0.07 accuracy points, whereas single runs are not. These findings support experimental protocols that reduce threats to conclusion validity: repeated runs, controlled variables, statistical characterization and transparent reporting of variance. The 90th percentile of repeated runs, which does not grow with their number, is proposed as the reference for comparisons, together with practical guidelines and a reporting checklist.

---


### 192. [Diffusion-Based Data Augmentation for Grapevine Disease Classification via Three-Level Token Conditioning](https://arxiv.org/abs/2612.38970)

**<font color=#1a73e8>作者：</font>** Ruben Pascual, Inés Hernández, Salvador Gutiérrez 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Limited access to annotated field images constrains deep learning for plant disease classification. Diffusion models offer a promising approach to expanding training datasets, but pretrained models may struggle to reproduce specialized disease symptoms without domain-specific adaptation. In this work, we propose DB3T, a three-level multi-token fine-tuning strategy for diffusion-based data augmentation in grapevine disease classification. The strategy assigns separate conditioning tokens to shared grapevine leaf characteristics, health conditions, and instance-specific morphology. This design learns all target classes within a single diffusion model and supports class-conditioned generation with diverse leaf appearances. We evaluate DB3T against single-token and two-level diffusion fine-tuning strategies, classical augmentation methods, GAN-based generation, and the diffusion-based dataset generation method DataDream, using convolutional and transformer-based classifiers at three input resolutions. Experiments cover healthy leaves and leaves affected by downy mildew or spider mite, with evaluation restricted to held-out leaf crops extracted from field-acquired canopy images. Training exclusively on synthetic images yields lower balanced accuracy than training on real images, whereas adding DB3T-generated samples to the real training set at a 1:1 ratio improves balanced accuracy with both classifiers (by 0.020 to 0.034 with ResNet-18 and by 0.009 to 0.011 with ViT-Tiny) and at all evaluated resolutions, outperforming all other evaluated augmentation methods. These results support the jointly trained three-level conditioning as an effective approach to generating complementary training data for grapevine disease classification.

---


### 193. [Training Variability as a Threat to Conclusion Validity: A Variance-Aware Evaluation Methodology Illustrated on the CPC18 Choice Prediction Benchmark](https://arxiv.org/abs/2612.38976)

**<font color=#1a73e8>作者：</font>** Enrique Heredia-Aguado, Alejandro Rujano, David Valiente 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training variability threatens the validity of single-run evaluation, model comparison and ablation conclusions. This study applies a variance-aware evaluation protocol, validated in previous work on computer-vision benchmarks, to the Choice Prediction Competition 2018. Six model families, including four neural networks, are evaluated with N = 800 shared-seed trials each, and a factorial design separates initialization, data-order and interaction variance. As in the previous study, a single-run six-model leaderboard is misranked 83% of the time, mostly within two nearly tied pairs, and a one-pass greedy search on the ablation grids reaches the best cell in 16 to 43% of searches. Beyond the previous study, data order carries 4 to 45% of the seed variance, depending on the model, and the sampling of the test problems contributes more uncertainty than the seed in all six models. A poor initialization can create heavy tails and hardware sensitivity with an almost unchanged median, and the proposed checks flag them. The threshold reached by the best 10% of trials (the 10th percentile of the error, P10, or the 90th for a higher-is-better metric) describes a realistic best result, accounts for the dispersion, unlike the mean, depends less than the best run on the number of trials, and generally moves across machines less than its sampling noise. It can be estimated from few trials, choosing the distribution family by where the metric lies within its bounds. Models are better ranked, ablations decided and replications compared on the distribution of results than on a single run.

---


### 194. [CalibFlow: Self-Calibrated Spectral Flow for Training-Free Model Merging](https://arxiv.org/abs/2612.38977)

**<font color=#1a73e8>作者：</font>** Yan Hong, Ziheng Peng, Yujie Zhou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When specialist models share a pretrained checkpoint, their weights reveal what changed but rarely which inputs depend on each change. Naive parameter averaging and weight-only objectives struggle when specialist updates overlap across domains and vary widely in norm, while activation-only regressions risk amplifying drift along poorly sampled directions. CalibFlow combines a weight-based proxy with prompt activations to identify where to match each specialist through alignment-adaptive mixing, and can include the pretrained model (Base) as a zero-target boundary domain on unlabeled general prompts. Width-normalized finite-time spectral flow preserves Base on the joint kernel and bounds drift in weakly constrained directions, while a restarted second pass from the same update gives greater weight to specialists with larger relative pilot errors. Across four pretrained base models spanning two architecture families and merging settings ranging from 4 to 16 experts, CalibFlow outperforms competitive baselines in both general-capability retention and specialist absorption without task-specific hyperparameter retuning.

---


### 195. [SunyaWM: Dissolving Platonic Forms into Co-Arising State-Action Flow](https://arxiv.org/abs/2612.38982)

**<font color=#1a73e8>作者：</font>** Taekhyun Park, Minseop Kim, Sunghyun Sim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual world models still believe in Platonic Forms. A latent state is treated as an Idea, an essence of its own (svabhāva), prior to and apart from the actions it serves. Yet we uncover a Rank--Control Paradox, where states with higher effective rank or linear probe $R^2$ can yield worse control, because control depends on how a state relates to action. The paradox points to Nāgārjuna, for whom nothing has an intrinsic nature (Śūnyatā) and things exist only in mutual dependence (Pratītyasamutpāda). Taking both as design principles, we propose SunyaWM, an end-to-end World Action Model. SIGReg imposes an isotropic prior with no privileged coordinate axes, 4-mode Masked Rectified Flow infers missing states and actions jointly, and Mutual Phase-Coupled Attention lets intervening actions modulate attention between states. The same model plans by completing the trajectory between current and goal images and checks each plan by predicting its outcome. Without knowing the remaining horizon, SunyaWM reaches 90.8% mean success across seven settings in six environments, beating the strongest baseline (85.1%) using a far more compact, lower-rank latent space.

---


### 196. [When Tools Drift: Learning Self-Recovery in Multimodal Agents](https://arxiv.org/abs/2612.38997)

**<font color=#1a73e8>作者：</font>** Jinyoung Park, Dohwan Ko, Jaewon Cho 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent advances in multimodal agents have demonstrated strong performance on complex visual reasoning tasks through external tools. However, these tools continuously evolve after deployment, while how agents cope with changes in tool behavior remains underexplored. We study silent tool drift, where interface-preserving behavior changes produce misleading observations without explicit tool warning. To systematically study this problem, we introduce an automated framework that generates and verifies silent drifts from composable primitives grounded in real-world tool conventions. We find that existing agents rarely take corrective actions under drift, even with explicit repair guidance. We propose MMHealAgent, trained with drift-gated Context-Contrastive Self-Distillation (CCSD). We construct privileged context from the base agent's successful recovery trajectories, enabling a frozen self-teacher to provide recovery-oriented guidance to the student. CCSD preserves the original policy's trajectory until recovery is needed, then amplifies the teacher's demonstration-induced preference for corrective actions to promote self-recovery. Across four datasets, MMHealAgent significantly improves the base model under drift while preserving clean-tool performance, without additional inference-time guidance.

---


### 197. [Nonlinear Label Budgets: How Geometry Determines Prediction Risk](https://arxiv.org/abs/2612.39003)

**<font color=#1a73e8>作者：</font>** Xudong Han, Tuo Zhang, Zishang Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Low-dimensional structure can improve prediction from noisy observations, but exploiting it requires adapting to the data. How much of this benefit remains when adaptation is confined to an initial sample? We study a nonlinear label budget: $k$ of $n$ labels may be processed arbitrarily, after which the remaining labels enter through a fixed affine readout. For Gaussian observations of a known compact smooth manifold, we characterize the optimal risk over this entire class. Our approach compares the geometric uncertainty left by the pilot with the noise in the remaining observations. Matching minimax bounds give a staircase of leading risk constants determined by derivative-space dimensions, with an exact curvature transition at $k\asymp\sqrt n$. Projection, mean correction and normal shrinkage attain these laws. A growing-dimensional construction shows that a vanishing pilot fraction can remove a diverging factor in fixed-affine risk. Allowing quadratic readouts reduces the sufficient pilot budget; learned geometry and model error introduce additional uncertainty whose minimax cost we quantify. For general observations, conditional moments configure low-rank readouts with a gain guarantee accounting for estimation error. Simulations test the geometric laws, while captured-view experiments evaluate configuration at matched capacity, reducing MSE by a per-object average of 16.3% over fixed readouts on 100 objects.

---


### 198. [The Economic and Financial Foundational Ontology: From Economic Claims to Warranted Conclusions](https://arxiv.org/abs/2612.39004)

**<font color=#1a73e8>作者：</font>** Hicham El Kaissi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Studies in economics and finance can use the same term for different quantities or agree on an estimate while sharing the assumption that governs its interpretation. The Economic and Financial Foundational Ontology (EFFO) connects economic propositions to their models, measurements and evidential warrants. It spans four foundations, eight core modules and 39 subject areas (1,905 classes, 493 object properties). An executable epistemic gate evaluates each proposed use of a finding, and an answer X-ray traces the decision to the exact wording it affects. We evaluated EFFO using OWL 2 DL reasoning, SHACL validation and controlled contrasts. The gate licensed independent corroboration in only one of eight configurations. In a separate synthetic payroll case, it withheld corroboration when two studies shared an identifying assumption. Two literature cases trace agreement on US markups to a common estimate and identify the evidence still needed to transfer supplier-credit findings to strategic interbank payment delays.

---


### 199. [AttEv-DE: A dataset on the attention to climate-related events abroad in German news from 2000 to 2024](https://arxiv.org/abs/2612.39006)

**<font color=#1a73e8>作者：</font>** Brielen Madureira, Andreas Niekler, Mariana Madruga de Brito  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This paper releases AttEv-DE, a novel dataset of attention to worldwide climate-related events in German news. It comprises time series of daily observations from 250+ news outlets for (wild)fires, floods and landslides in 209 countries from 2000 to 2024, grouped into more than 23k news events and various attention measures. With this contribution, we offer the community a ready-to-use resource that does not require the creation or replication of elaborate text processing pipelines. The paper describes the dataset construction procedure, which can be generalised to other news databases and hazards, and presents a multi-hazard descriptive analysis of the main properties of attention measures. AttEv-DE is a valuable resource to support studies on the relationship between media attention and international aid, political decision making and public discourse in Germany, a major player in the response to climate events worldwide. AttEv-DE can yield global, longitudinal studies on how attention patterns vary or evolve by hazard, period, region and groups of news outlets, as well as on the interaction between countries' features (e.g.~susceptibility to a hazard and socio-economic indicators) and coverage.

---


### 200. [Tapering Neural Networks with Temporally Aggregated First-Order Importance](https://arxiv.org/abs/2612.39014)

**<font color=#1a73e8>作者：</font>** Ida Åkerholm, Orcun Goksel  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In gradual pruning, the network architecture is compressed simultaneously while learning the network parameters. Importance scoring of the parameters to prune allows them to be compared, e.g., for ranking to cull a desired parameter set at a given pruning instance. In this paper, we propose Temporal Aggregation of Parameter Effects for Reduction (TAPER), which uses an effective first-order estimation of weight importance on lost network capacity while aggregating importance scores for statistical robustness of gradual pruning decisions to batch variations. TAPER is evaluated favorably against the state of the art in gradual pruning using established metrics on standard image-classification datasets, CIFAR and ImageNet. It performs well both for pruning simpler CNNs such as VGG and ResNet as well as more complex architectures such as ConvNeXt. Since network accuracy metrics compound major effects from training choices with pruning criteria, we also introduce Pruning Impact (PrIm) as a differential metric for assessing pruning criteria better isolated from cumulative training effects.

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
