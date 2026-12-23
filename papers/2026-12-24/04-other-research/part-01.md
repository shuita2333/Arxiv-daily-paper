# 📦 其他研究 | 2026年12月24日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

---

### 1. [A Survey of 3D CT Report Generation: From Volume to Text](https://arxiv.org/abs/2612.35529)

**<font color=#1a73e8>作者：</font>** Renjie Liang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Computed tomography (CT) is a widely used medical imaging technique that produces three-dimensional images of the internal structures of the human body. Radiologists examine the entire CT volume, consider the patient's clinical history and compare the scan with prior examinations when available. They communicate their findings and clinical interpretation through radiology reports. As the number of CT examinations grows, radiology services face increasing pressure to deliver timely reports. Automated CT report generation aims to translate rich volumetric information into accurate, coherent and clinically meaningful radiology reports. Its primary clinical goal is to reduce radiologists' reporting workload by providing drafts they can efficiently verify, correct and finalize.
This survey provides a comprehensive overview of 3D CT report generation across medical imaging, machine learning and clinical practice. We present a unified framework for understanding how automated systems transform 3D CT images into radiology reports. We review the available datasets and supervision strategies, examine how models represent and compress volumetric information, and discuss how they generate and revise reports. We also examine training and inference strategies, automated evaluation and clinical validation. Our review covers 142 papers on 3D CT report generation, including quantitative results from 124 papers. We show how differences in model inputs, test populations, reporting targets and evaluation protocols can complicate comparisons across studies, even when they use the same dataset. We discuss the challenges of preserving clinically relevant information, verifying generated reports and integrating these systems into clinical workflows.

---


### 2. [Organ-System Representation Learning for Interpretable Pre-operative Mortality Prediction](https://arxiv.org/abs/2612.35532)

**<font color=#1a73e8>作者：</font>** Thrisha Rajkumar, James Pope, Natalie Blencowe 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Representation learning can compress complex clinical records into a single patient embedding for downstream tasks such as mortality prediction. The problem is that the learned features have no obvious clinical meaning, making it difficult for clinicians to tell why a model predicts high or low risk for an individual patient. We extend this approach by organising pre-operative data into eight organ systems and using a shared transformer to learn a separate embedding for each system through self-supervised pretraining. We then fine-tune the model to predict in-hospital death within 30 days of the last recorded operation, combining the embeddings with whole-patient information so that clinicians can inspect how each system raises or lowers the predicted risk. In the full INSPIRE cohort of 99,886 patients, the model achieved an AUROC of 0.918 and an area under the precision-recall curve (AUPRC) of 0.353 on 19,978 held-out patients. It outperformed ASA and NEWS2 individually, but the difference in AUPRC compared with seven-variable logistic regression was not statistically significant (paired difference +0.027, 95% CI -0.068 to +0.117). In a mortality-enriched subset of 10,942 patients, an earlier model version produced additive terms that summed exactly to the prediction logit. However, two organ-system terms were more sensitive to other systems' inputs than to their own. This work introduces a way to structure learned patient representations around clinically recognisable organ systems and tests how faithfully the resulting contributions reflect each system's inputs.

---


### 3. [Rethinking World Models: Turning Intermediate Results into Premises](https://arxiv.org/abs/2612.35533)

**<font color=#1a73e8>作者：</font>** Mohan Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We ask how a neural network should organize its computation, and use this question to examine the design of world models. We propose an ideal state machine that can discover and evaluate intermediate propositions or representations on its own. We then train a neural network to approximate this machine directly. With about one tenth as many parameters as LeWM (1.8M versus 18M) and just one epoch of training, our model improves mean success on the generalization sets of four visual control tasks by 16.25 percentage points. Fitting the state machine to LeWM's representations also substantially improves planning on Push-T. Experiments that intervene on the intermediate propositions show that the machine makes use of what it generates.

---


### 4. [TiaoQi: A Solved Game as Exact Ground Truth for Concept Discovery and Its Validators](https://arxiv.org/abs/2612.35534)

**<font color=#1a73e8>作者：</font>** David Y. Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Concept-discovery methods return features with names, and the field validates a name against the model, its activations or human labels, never against whether the concept is true. A strongly solved game supplies that ground truth: every position has an exact value, so a claimed concept can be checked against it, and so can the test that validated it. We introduce TiaoQi, a benchmark on Chinese checkers that, to our knowledge, is the first to check every concept claim about a network against exact truth, and the first to use the same truth to grade its own tests, by measuring how often they pass a random direction and how often a passing feature passes again. On it, a standard sparse-autoencoder pipeline returns few but real causal handles on the network's moves: 39-62 features per agent whose overwriting moves the network's play as the concept predicts, where random directions would pass 0-3.8 times under the same rule. The handles fall on the positions of concepts that players of the game name, the features returned for a concept are needed for play as a set, and the count holds across seeds, layers, positions, dictionaries and rule variants. The same truth grades four of the field's validation practices. A control that shuffles the labels passes every dictionary we graded, while a random direction fired at the same rate does not. A pass rule that scores a feature by how it moves the network's value estimate, a common readout, lets 1.8% to 5.5% of random directions through. A single feature's label survives a fresh draw of controls about half the time, so claims belong at the level of counts. What a probe can read from the network and what the network's play uses come apart in both directions.

---


### 5. [Can You Track Your Post-Quantum Migration? Lessons from a Ground-Truth Testbed for PQC Readiness Tools](https://arxiv.org/abs/2612.35590)

**<font color=#1a73e8>作者：</font>** Ferhat Ozgur Catak, Murat Kuzlu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In recent years, organizations have widely used assessment tools and cryptographic inventories to track their migration to post-quantum cryptography (PQC). This study aims to investigate and evaluate well-known assessment tools on an open testbed of 16 TLS, SSH, and MQTT server configurations with 108 predefined properties. It also measured the default key exchange of client applications along with merged network, certificate, and source-code scans into a Cryptography Bill of Materials (CBOM). Results indicated that several tools did not report supported post-quantum groups, especially on servers with NIST-curve hybrid groups, pure ML-KEM groups, or an ML-DSA certificate. While 13 of the 16 services support post-quantum key exchange, no post-quantum algorithms were identified among the 66 algorithm entries in the combined inventory of 112 assets. This suggests that organizations relying only on assessment reports or cryptographic inventories may underestimate their progress toward post-quantum migration. This study also discusses the implications for network operators and makes the testbed along with the experimental results publicly available.

---


### 6. [Physics-based Reconstruction of Hand-Object Interaction](https://arxiv.org/abs/2612.35608)

**<font color=#1a73e8>作者：</font>** Jiaheng Han, Wei-Cheng Huang, Shaoxiong Yao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-fidelity reconstruction of hand-object interactions (HOI) from video is useful in many applications including robot policy learning, task understanding, and dataset annotation. Existing vision-based reconstruction methods generate non-physical artifacts including interpenetration, contact sliding, and phantom forces. This paper presents PB-HOI, a physics-based optimization approach to regularize vision-based HOI reconstruction, which jointly estimates 3D hand pose, object geometry, and contact forces. The key insight is that appearance, geometry, and forces constrain one another: geometry determines where contact can occur, while physics constrains the forces that explain observed motion and deformation. The proposed method jointly optimizes for rendering loss, penetration, deformation energy, force balance, and force validity terms. Experimental results show that our approach reconstructs HOI more accurately than state-of-the-art vision-based methods in tracking rigid and deformable objects from RGB-D videos. PB-HOI also reduces artifacts found in "ground truth" annotations in the widely used DexYCB HOI dataset.

---


### 7. [W$^4$Mem: Relevance, Reliability, and Timing for Long-Horizon Video World Memory](https://arxiv.org/abs/2612.35621)

**<font color=#1a73e8>作者：</font>** Bonan Ding, Abdelrahman M. Shaker, Mubarak Shah 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models can generate realistic short sequences. However, they often lose scene identity as observations leave the local context and generation errors accumulate. We argue that effective long-horizon memory is not only a storage problem, since its utility depends on which observations are retrieved, how reliable the memory is, and when it is read during denoising. We introduce W$^4$Mem, a memory framework that collectively addresses these three factors through Role-factorized Retrieval, Diffused Memory Conditioning, and Denoising-Stage Routing. W$^4$Mem retrieves stable anchors, target-view revisits, and complementary views, and combines them with role and target-relative geometry. During training, our Diffused Memory Conditioning trains the model to use memories with query-dependent fidelity without expensive autoregressive rollouts. Denoising-Stage Routing allocates memory roles across denoising stages, reducing unnecessary computation. With the same backbone and memory budget as the baseline, our W$^4$Mem reduces MSE by 36.1%, LPIPS by 35.6%, and FID by 82.0%, while improving PSNR by 3.68 dB over Minecraft 500-frame rollouts. It also reduces inference time by 23.5% and peak memory of the GPU by 36.9%. On 300-frame forward-and-return RealEstate10K trajectories, W$^4$Mem also improves long-horizon scene consistency. Our results show that long-horizon world modeling benefits from jointly controlling memory relevance, reliability, and timing.

---


### 8. [RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering](https://arxiv.org/abs/2612.35623)

**<font color=#1a73e8>作者：</font>** Ramin Nakhli, Antoine Mercier, Mahesh Reddy 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Game objects conventionally get their appearance from textures and materials that must be authored separately for every object. We investigate a step toward texture-free games with RenderWeave, a neural renderer that combines per-object visual references with engine depth, object-ID masks, and a scene prompt to synthesize RGB frames. Our object-routed attention and canvas guidance associate each object with its reference, while reference consistency training encourages correct-reference use and discourages changes outside conditioned objects. RenderWeave jointly renders referenced characters, props, and architectural surfaces, supporting dense scene-wide conditioning. We also introduce RenderWeave Worlds, an Unreal Engine benchmark pairing references with directly exported depth and object-ID buffers in Character, Scene, and Scene-Cut settings. Across four multi-object settings, RenderWeave achieves the highest average composite score among evaluated baselines and the highest object fidelity in all four settings. Selective reference changes and lighting/weather variations illustrate object appearance control integrated with scene-wide conditions absent from the references.

---


### 9. [MemoryRoPE: Camera-Ray Rotary Position Embedding with Memory for View-Consistent Video Generation](https://arxiv.org/abs/2612.35659)

**<font color=#1a73e8>作者：</font>** Yangyang Xu, Chendong Xiang, Xi Ye 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in camera-controlled video generation enable synthesis along prescribed camera trajectories. However, adherence to camera motion does not ensure scene consistency: previously observed regions may change in appearance when revisited. We hypothesize that implicit history reuse contributes to this limitation, since geometric encoding establishes cross-view compatibility without explicitly determining how historical appearance should inform current-frame denoising. To address this gap, we propose ray-aware history re-attention, which retrieves clean historical features for noisy-frame queries using fixed-depth camera-ray rotary encoding. A bounded causal set combines an initial anchor with recent frames, providing long-range appearance references and short-range temporal context. This independently normalized history read makes appearance evidence directly available to the denoising process without requiring explicit pixel correspondences. We instantiate the mechanism as \method{} within causal video flow-matching models, introducing noisy-branch residual updates during teacher-forced training while preserving the backbone self-attention pathway. On ViewBench, \method{} improves reconstruction and loop-closure metrics for $30^\circ$ and $75^\circ$ excursions, with budget-matched ablations supporting the anchor-and-recent design. These gains are achieved with historical retrieval disabled during autoregressive sampling. Matched RealEstate10K comparisons show modest PSNR/SSIM gains over the no-memory baseline but higher FVD and camera trajectory errors. Project page: this https URL.

---


### 10. [Online Conformal Risk Control with Regret Guarantees via Constrained Online Optimization](https://arxiv.org/abs/2612.35662)

**<font color=#1a73e8>作者：</font>** Christopher Yeh, Natalia Zhang, Yisong Yue 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study online decision-making under conformal risk constraints, where decisions must remain safe despite potentially adversarial distribution shift. Existing online conformal prediction and online conformal risk control methods provide long-run guarantees on miscoverage or a safety loss, but generally do not account for the quality of the decisions used to achieve them. We introduce an explicit objective for decision quality and characterize performance by regret on this objective, which we call decision regret. Our key perspective is to optimize decision quality while treating risk control as a constraint, connecting online conformal risk control to constrained online optimization and yielding simultaneous sublinear decision regret and long-run safety guarantees for convex decision and safety losses. We further develop algorithms for monotone, potentially discontinuous safety losses, including indicator-type losses common in conformal prediction, and show that the resulting decision-regret and safety guarantees extend to optimized certainty equivalent risk measures such as conditional value-at-risk (CVaR). Experiments across several online decision-making tasks show that explicitly optimizing decision quality can substantially reduce cost while maintaining long-run risk control.

---


### 11. [Building Activity Representations with Pascal-Coded Signatures](https://arxiv.org/abs/2612.35675)

**<font color=#1a73e8>作者：</font>** Erlend Aune, Fabian N. Harang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Activity recordings combine static postures that persist across a window, transient movements distinguished by the ordering and spacing of displacements, and periodic motions concentrated in characteristic frequency bands. When such sequences are represented by path signatures for a linear readout, we ask what each discrete increment should represent and how to expose spacing across time steps or frequency bins without increasing truncation depth. We study a polynomial lift that weights copies of each increment by polynomials in its index before path accumulation, using a normalized Pascal basis. At depth two, the signed area between constant and linearly weighted copies sums products of increments over ordered pairs, weighted by their index separation, exposing movement spacing in time and recovering one quarter of the Gini mean difference on normalized power spectra. We develop the lift's basis and shift algebra, connecting binomial shift equivariance and twisted Chen concatenation to canonical QR orthogonalization and position-only Volterra signatures. We relate the lift to higher-depth ordinary signatures through a depth-three collision under simultaneous clock interpolation and an exact scalar staircase projection through depth $2P-1$ for $P$ polynomial copies. We also show why algebraic span alone does not determine regularized linear predictions. In exploratory experiments on the official subject-disjoint UCI HAR split, a 368-feature linear ridge model combining coded temporal and spectral logsignatures with scale and geometric summaries achieves 98.03% accuracy, essentially matching a 708-feature depth-four staircase control (98.00%). Additional studies on NATOPS gestures, eight-subject DSADS transfer, and single-thread CPU runtime examine how channel interactions, feature width, and regularization govern empirical behavior.

---


### 12. [Extending Kernel Fusion of Dynamic Shapes in PyTorch](https://arxiv.org/abs/2612.35687)

**<font color=#1a73e8>作者：</font>** Joshveer Grewal, Cyrus Desai, Eric Ni 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine learning workloads frequently encounter variable sequence lengths, batch sizes, and image resolutions. While PyTorch's this http URL supports these dynamic shapes through symbolic dimensions, TorchInductor often generates more kernels than it does for equivalent static shapes, increasing memory traffic and kernel launch overhead. We traced these missed fusions and organized our fixes into a four-category taxonomy: equalities the compiler had already recorded but did not use, equalities that hold only for some inputs, operations that a shape fact proves trivial, and supporting infrastructure. For the first category, every fusion decision now goes through one check that consults the recorded shape facts. For the second, the scheduler guards the most profitable blocked fusion and keeps the unfused graph as a fallback. All 26 shape-proven rewrites reduced the number of Metal launches on an Apple M5, with speedups of up to $9.17\times$, and 23 of them also shortened compilation. On NVIDIA A40 and RTX PRO 6000 Blackwell GPUs, splitting a normalized tensor into attention heads ran $1.17$--$1.30\times$ faster for a medium-sized input tensor, and up to $2.32\times$ faster for a large input tensor size on Blackwell.

---


### 13. [Generative Auto Encoders via Picard Iterated Wasserstein Gradient Flows](https://arxiv.org/abs/2612.35692)

**<font color=#1a73e8>作者：</font>** Sai Sanjay Narayanan, Gautham Govind Anil, Karthikeya Polisetty 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Variational Auto-Encoders are trained to reconstruct inputs accurately from latents and to match the latent distribution to a desired prior (typically standard Gaussian). Due to the tradeoff between reconstruction and prior regularization in ELBO-based training, the latent distribution is far from the desired prior, which can result in poor generative quality. Motivated by the problem of shaping a latent distribution to the Gaussian, we introduce the smoothed KL divergence, a geodesically non-convex functional on the space of probability distributions and consider its Wasserstein Gradient Flow (WGF). This WGF requires only the score function of the smoothed distribution and is easily learned via denoising score matching. We prove that it converges to the target distribution (Gaussian) via a Lyapunov decay argument, bypassing Polyak-Lojasiewicz type conditions usually used in this context. We apply the smoothed KL WGF to derive a novel generative modeling algorithm based on autoencoders, called PC-VAE (Picard-Corrected VAE). Our algorithm introduces a time-parameterized neural network in the latent space to represent trajectories, and during training we iteratively update the entire family of trajectories using Picard iteration, to align them with the WGF. Simultaneously, we adapt the decoder to reconstruct from the end-points of the trajectories using autoencoder reconstruction losses. Once trained, generation requires only a single decoder evaluation on a Gaussian sample. We show theoretical guarantees for convergence of the WGF to Gaussian and convergence of the Picard iterates to the WGF solution, under mild assumptions on the initial latent distribution. We also provide a theoretical guarantee for the robustness of Picard iteration to approximation errors. We empirically establish the efficacy of our method on the unconditional datasets CelebA-HQ, LSUN Church and LSUN Bedroom.

---


### 14. [The Pygmalion Problem in Video Generation Models](https://arxiv.org/abs/2612.35704)

**<font color=#1a73e8>作者：</font>** Xujun Che, Ritabrata Chakraborty, Rajatsubhra Chakraborty 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video generation models used as world models for driving and robotics must determine which visible entities can move. They exhibit the Pygmalion problem, confusing a symbol with its referent. In our study, we find video generators animate depictions of people and animals, such as photo posters, paintings and statues, about as often as their real counterparts: in Cosmos, photo posters move in 59% of rollouts and the real ones in 57%. We study this with DualRep-Bench, a benchmark of minimal pairs that differ only in whether a subject is real or depicted, and calibrated motion detectors. Although Wan2.2's features separate the two almost perfectly, whether a depiction moves is settled in the first, noisiest part of denoising in Wan2.2 and Cosmos. Dual-Representation Anchoring (DRA) is a training-free sampler that carries the depicted content through this window instead of letting the model imagine it. It reduces rollouts in which a depiction comes to life from 52% to 7.8% in Cosmos, from 65% to 0.6% in Wan2.2 and from 25% to 1.6% in LTX-Video, and also works on photographs with automatic masks. Asked to show a robot arm picking up an object that exists only on a poster, Cosmos conjures a graspable copy in 38% of rollouts, against 15% with DRA.

---


### 15. [Learning to Warm-Start the Network Pricing Problem](https://arxiv.org/abs/2612.35705)

**<font color=#1a73e8>作者：</font>** Nazim Abdeerhmane Aouni  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Network Pricing Problem (NPP) is a bilevel problem in which a leader sets tolls on some arcs of a network and users respond by taking shortest paths. Exact mixed-integer linear programming (MILP) formulations become slow on large networks, and local search depends strongly on where it starts. Because operators often solve similar NPP instances repeatedly, we propose to learn good starting points from previously solved instances. An ensemble of graph neural networks, trained on solutions produced by heuristics, predicts toll vectors for a new instance. A breakpoint coordinate search then refines these predictions, evaluating each candidate with the exact response of the users. On 200 public benchmark instances, under a 60-second budget that includes inference, the learned starting points reach 93.5% of the best-known revenue, 1.5 percentage points above the best method without learning. This gain grows to 3.2 and 3.6 points on two classes of larger networks unseen during training, one of which has a topology absent from the training data, and all three gains are statistically significant. We also find that cheap heuristic labels train better starting points than time-limited MILP labels, and that high-revenue toll vectors are usually concentrated in a single region, so a point regressor is sufficient.

---


### 16. [Learning When Temporal Consistency Should Begin in Video Object-Centric Learning](https://arxiv.org/abs/2612.35706)

**<font color=#1a73e8>作者：</font>** Sieu Tran, Duc Nguyen, Hao Vo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unsupervised video object-centric learning must both discover new objects and preserve representations of objects already present in the scene. Slot-slot contrastive learning (SSC), a common temporal-consistency objective, favors the latter by encouraging each slot to match its previous-frame state. We show that stronger SSC improves representations of existing objects but progressively degrades representations formed for newly appearing objects, even when idle slot capacity remains available. This reveals an acquisition-maintenance trade-off in how temporal consistency is imposed. We introduce SlotCommit with learned-onset SSC, which learns a slot-specific onset for temporal consistency to support new-object acquisition without sacrificing the consistency of established representations. This onset is tied to a learned activity gate that determines whether a slot contributes to reconstruction. Upon first activation, the slot becomes committed, and its temporal-consistency constraint begins on the following transition. The first enabled SSC loss also trains the activation decision through commitment, coupling slot recruitment to a representation-dependent consistency cost. On matched MOVi-C models, learned-onset SSC increases acquisition of new objects by idle slots from 27.5% to 50.9% and improves simultaneous entrant-resident representation on separate slots from 25.5% to 33.2%. It also improves overall acquisition and both entrant and resident representation quality. Ablations show that both delaying the onset of SSC and training this onset through commitment contribute to the observed gains. On standard video grouping benchmarks, SlotCommit also improves over SlotContrast across MOVi-C, MOVi-E, and YouTube-VIS. Project page: this https URL

---


### 17. [CATA-KEY: Compromise-Aware Trust-Adaptive Authenticated Key Establishment Framework for Smart Grids](https://arxiv.org/abs/2612.35711)

**<font color=#1a73e8>作者：</font>** Muhammad Asfand Hafeez, Amna Zafar, Kazi Hassan Shakib 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Smart grid deployments require authenticated key establishment for millions of field devices with varying computational capabilities and risks of compromise. Existing schemes commonly rely on fixed handshakes, imposing the same cryptographic cost on trusted and suspicious nodes while lacking independent authentication when identity credentials are compromised. This paper presents CATA-KEY, a compromise-aware, trust-adaptive authenticated key establishment framework for smart grids. The server evaluates node trust using authentication results, network behavior, platform integrity, and meter-data validation. Based on the trust score, nodes are assigned to four modes: Resume using ticket-based PSK-ECDHE, Full using certificate-authenticated signed ECDHE, Recovery using an independent hardware-backed credential stored in a secure element, and Quarantine. The security analysis considers adaptive node compromise and exposure of identity and recovery credentials. Under standard assumptions, CATA-KEY provides mutual authentication, authenticated key exchange security, forward secrecy, replay resistance, and mode binding. Exposure of the identity credential alone does not enable impersonation in Recovery. Experimental results show server/node processing costs of 0.415/1.697 ms, 1.021/4.412 ms, and 1.774/4.737 ms for Resume, Full, and Recovery, respectively, with communication overheads of 662 B, 807 B, and 955 B. Deployment-level evaluation under representative operating distributions demonstrates reduced computational and communication overhead. Integration with ANSI C12.22 further demonstrates the practicality of CATA-KEY within existing smart grid infrastructures.

---


### 18. [HAMP: Hessian Aware Automatic Mixed Precision QAT for Resource Constrained AI Systems](https://arxiv.org/abs/2612.35715)

**<font color=#1a73e8>作者：</font>** Abhijeet Manoj Pal, Adithya Thonse, Manu Mathew  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Resource constrained AI Systems require aggressive model compression while preserving accuracy. Existing quantization methods are ill suited for this setting. Post Training Quantization (PTQ) fails on small, domain-specific datasets which are prevalent in microcontroller (MCUs) applications. Uniform Quantization Aware Training (QAT) assigns identical bitwidths to all layers regardless of sensitivity. This causes catastrophic accuracy loss on regression tasks and models are not compressed as they could have been. We present HAMP, a fully automatic, deterministic, Hessian aware mixed precision QAT pipeline that assigns hardware constrained bitwidths per layer. It uses a greedy algorithm and automatically selects the target average bitwidth using a binary search over calibration runs. On a regression task, HAMP recovers model performance where uniform 8-bit QAT fails completely (R$^2$: -172 to 0.99). It also achieves 1.03x-1.73x faster inference over uniform 8-bit QAT and 1.3x-5.5x SRAM reduction over float32 baselines for classification datasets. It is validated across 23 datasets spanning classification, regression, anomaly detection and forecasting on commercially available MCU devices. It is also benchmarked at MLPerf Tiny benchmark datasets.

---


### 19. [Generalized conservative confidence bounds for the reliability of software-based systems with different operational and test profiles](https://arxiv.org/abs/2612.35717)

**<font color=#1a73e8>作者：</font>** Peter Bishop, Andrey Povyakalo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Assessment of reliability of software-based systems is a critical component of industrial PSA/PRA. The paper presents a substantial generalization of the interval reliability estimate method for a new operational profile that was published earlier. The generalization comprises three conservative estimation algorithms that are applicable given different constraints on the type of prior operational experience that is available. These algorithms eliminate the need for numerical optimization and/or statistical simulation to derive a bound. In addition, the algorithms are applicable whether or not failures were observed in past operation. These estimation methods were validated with numerical simulation using known failure rates and a range of different test and operational profiles. A comparison of the confidence bound estimates showed that the least conservative estimates were produced using a projection method for mapping prior usage observations to the new profile. The results from the new estimation method are consistent with earlier research where a conservative bound was derived for new operational profile when zero failures are observed.
This method could enable prior operating experience data to be reused to estimate reliability for any new operational context.

---


### 20. [Machine-Checked Security and Correctness Verification of the pKVM Hypervisor](https://arxiv.org/abs/2612.35739)

**<font color=#1a73e8>作者：</font>** Xuheng Li, Elaine Li, Jason Nieh  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The protected KVM (pKVM) hypervisor in the Android Linux kernel protects security-critical workloads from a compromised host. Its guarantees rest on a lowvisor deployed on millions of devices but assured to date only through code review and testing. We present the first machine-checked verification of pKVM, proving both its security and its correctness. For security, we prove confidentiality and integrity of protected VM CPU and memory state against a malicious host. For correctness, we prove conditional virtualization equivalence, a reformulation of the classical Popek-Goldberg property that establishes lowvisor correctness without verifying the rest of KVM. To verify pKVM, we develop new techniques: (1) ownership-conditional rely-guarantee reasoning for objects whose lock changes; (2) a concurrent ideal/real paradigm for the security of non-atomic operations; (3) a virtualization-aware Arm machine model that compares virtualized and bare-metal executions, including SMMU-mediated DMA; (4) relaxed-memory verification conditions that keep sequentially consistent proofs valid on Arm despite changing page tables; (5) lens projections that verify pointer-based data structures in isolation; and (6) a multi-agent interactive proof harness that lets AI agents build and check Rocq proofs incrementally and in parallel. We mechanically translate pKVM's unmodified C code into Rocq specifications and use AI agents to generate higher-level abstractions and hundreds of thousands of lines of refinement, security and equivalence proofs, all checked independently by Rocq, requiring no trust in AI. Our verification uncovers over forty bugs, including security vulnerabilities, some exploitable through Iago attacks. These results show that new verification techniques and AI-assisted proof construction can make machine-checked security verification practical for complex, unmodified production systems.

---


### 21. [Does Quantum Advantage Survive Classical Baseline Tuning? ECG and Collider Anomaly Detection](https://arxiv.org/abs/2612.35740)

**<font color=#1a73e8>作者：</font>** Georgios Kritopoulos, Georgios Neofotistos, Georgios D. Barmparis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Quantum kernels are sometimes reported to outperform classical methods, but some comparisons rely on untuned classical baselines or random data splits. We test this claim on ECG and Collider anomaly detection. A convolutional autoencoder compresses each heartbeat into a latent vector, an eight-qubit feature map embeds it, and the resulting fidelity kernel is used in a one-class support vector machine trained on normal beats only. We use the MIT-BIH and PTB-XL databases with patient-disjoint training, validation and test sets. The hyperparameters of every detector are chosen on the validation patients, using their labelled anomalies. Following the default setting of the released code of Belis et al., the test patients are then scored once, after an earlier exploratory run, on a balanced sample of 720 events in five folds, for five repeats with different random-number-generator (RNG) seeds. On MIT-BIH the best quantum kernel reaches an AUC of 0.821 (95% CI 0.728 to 0.898). This is not distinguishable from the best-tuned classical kernel (difference-0.003, CI-0.038 to 0.034). We detect no effect of entangling gates on either dataset, although the intervals allow effects of up to about 0.05. On PTB-XL the quantum kernel beats an untuned RBF kernel by 0.083, but not a tuned one, and it stays below an RBF trained on all data (-0.050). On PTB-XL the apparent advantage therefore depends on how carefully the classical baseline is tuned. The reconstruction error of the autoencoder alone has the highest AUC on MIT-BIH (0.872). A reassessment of the original LHC benchmark reproduces its reported quantum-default-RBF gap, but finds that it does not persist in AUC against a validation-tuned classical RBF and Laplacian kernels in the examined settings.

---


### 22. [Graph-Informed MLPs: Exploring the Utility-Verifiability Trade-off in Graph Learning](https://arxiv.org/abs/2612.35751)

**<font color=#1a73e8>作者：</font>** Qinwen Ge, Ping He, Anne Tumlin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many real-world systems are inherently relational. Graph neural networks (GNNs) exploit these relationships to improve predictive utility, but their message-passing operations introduce dependencies that make formal verification computationally expensive or even infeasible. Conversely, conventional multilayer perceptrons (MLPs) are generally easier to verify but sacrifice predictive utility by ignoring graph structure. In this work, we investigate whether graph-informed MLPs can provide a favorable balance by retaining relational information without requiring message passing in the learned prediction architecture. We examine two complementary approaches: (i) GNN-to-MLP knowledge distillation, which transfers graph-informed knowledge through training, and (ii) graph feature precomputation, which decouples graph aggregation from learned nonlinear transformations. For the latter, we develop an exact projection-composition formulation that enables formal verification against perturbations of the original node features. Using CORA, we systematically evaluate predictive utility, certified robustness, and verification efficiency across five graph-learning benchmarks. Graph feature precomputation can substantially improve predictive utility while retaining efficient verification under localized perturbations. On CiteSeer, for example, SIGN achieves 71.8\% accuracy with a 96.0\% certified rate, compared with 55.2\% accuracy for a conventional MLP. However, knowledge distillation provides substantial predictive improvements on four of the five benchmarks but yields lower certified rates than conventional MLPs at $\varepsilon=0.01$, while all-node perturbations reveal significant verification challenges for SIGN arising from input dimensionality. These findings demonstrate that the benefits depend on how relational information is incorporated and the perturbations being verified.

---


### 23. [Measuring Effective Field of View in Virtual Reality](https://arxiv.org/abs/2612.35752)

**<font color=#1a73e8>作者：</font>** Jinghui Hu, Hock Siang Lee, Hans Gellersen  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> The field of view (FOV) reported for a VR headset can differ from what a wearer sees. We measured effective FOV, the angular extent of the virtual scene visible to a wearer, in two studies. In Study 1, 24 participants used manual adjustment and perimetry on a Meta Quest Pro. Effective FOV varied across participants and decreased when they looked towards the display edge. Manual adjustment was faster than perimetry and yielded equivalent estimates within $\pm2^\circ$ when averaged across bearings. In Study 2, eight returning participants showed a similar gaze effect on a Vive Pro Eye and additional variation across Quest Pro fittings. We provide guidelines for VR researchers on when to measure effective FOV, when to require and verify central fixation, and how to place peripheral stimuli.

---


### 24. [Unbiased Covariance, Biased Spectrum: Sampling in Spectral Regularization](https://arxiv.org/abs/2612.35753)

**<font color=#1a73e8>作者：</font>** Fariborz Taherkhani, Rohola Zandie, Farhan Khodaee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spectral regularizers act on minibatches, but their intended target may be the covariance of an entire molecular library. Repeated activity measurements create unequal state inclusion probabilities, and even an unbiased covariance estimate can yield a biased spectral slope. We specialize finite-population covariance analysis to derive an exact sampling variance and sufficient bounds for log-rank slopes and losses, and construct populations with identical covariance but opposite slope biases. A local curvature expansion identifies the term canceled by two-size extrapolation; at one molecular checkpoint, this retrospective diagnostic reduces absolute slope discrepancy from 0.0300 to 0.0060. In a potency regressor with separate activity-row and uniform-state streams, five paired runs reduce the full-state exponent's standard deviation from 0.0668 to 0.0095, while primary scaffold-held-out RMSE changes from 0.9003 to 0.8953 (nominal paired 95% interval for the change: [-0.0116, 0.0016]) and all-row RMSE increases by 0.0018. These results support geometric control on one molecular split; they do not establish a predictive benefit or a training guarantee from the fixed-checkpoint theory.

---


### 25. [A CUDA-centric fixed-radius nearest-neighbor implementation for point clouds](https://arxiv.org/abs/2612.35755)

**<font color=#1a73e8>作者：</font>** Debashish Ratnam, Xiangyang Ju  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fixed-radius nearest-neighbor (FRNN) search is a basic operation in scientific computing and in graph-based machine learning, where it builds the neighborhood graph that downstream models operate on. Existing GPU implementations, such as the widely used uniform-grid FRNN library for PyTorch, are fast, but their performance degrades as the dimension grows. We present libFRNN, an exact, standalone C++/CUDA FRNN library that is substantially faster than this baseline on point clouds with ten to thirty dimensions and a large cap on the number of neighbors per point. Its kernels were optimized with an AI-driven workflow described in a companion paper. Here we describe the resulting implementation, including the application of a principal-axis basis to the uniform grid: a principal component analysis (PCA) rotation aligns the grid axes with the highest-variance directions. The rotation is used only to assign and prune grid cells, and distances are evaluated in the original coordinates, so the output remains exact. On simulated ATLAS Inner Tracker (ITk) events, libFRNN builds identical graphs with a median speedup of 2.98x (up to 3.5x) and reduces peak GPU memory by 44%. Disabling only the rotation makes it 1.43x slower on these events and 1.3-1.6x slower on synthetic inputs with 12 to 32 dimensions and at least $5\times10^5$ points. On isotropic or uniform data, where no direction dominates, the rotation does not help; at 24 dimensions both grid libraries then scan nearly all points, and libFRNN is up to 1.2x slower than the original library at $10^5$ points and 1.2-1.8x faster at larger point counts. Below about $10^4$ points a tiled brute force is faster than either grid library. libFRNN can replace the original library in the graph-construction step of tracking pipelines based on graph neural networks (GNNs).

---


### 26. [Joi 1: Real-Time Causal Streaming Avatar Generation and Full-Duplex Interactive Intelligence](https://arxiv.org/abs/2612.35768)

**<font color=#1a73e8>作者：</font>** Zhengjia Li, Mingjun Zhao, Xiaopeng Sun 等 18 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive avatars must generate video continuously while accepting speech and action instructions during an ongoing session. Joi 1 is a real-time audiovisual interaction system built around Joi-Avatar-1.0 and Joi-interaction. Joi-Avatar-1.0 converts a bidirectional video generator into a causal streaming model that responds to newly arrived instructions. It combines Rolling Prompt Anchoring (RPA) for improved temporal instruction following with Audio Lookahead Attention (ALA) for speech synchronization. Its optimized distillation, super-resolution, and quantization pipeline supports single-GPU deployment on an RTX 4090 and reaches 35.13 FPS at 720p on one H800. Joi-interaction continuously listens, manages full-duplex turn-taking, and coordinates spoken responses with visual actions as a conversation unfolds. Together, the two components enable responsive, controllable, and long-running avatar interaction under practical latency and compute constraints.

---


### 27. [From Adaptive Filtering to Diffusion Models on Natural Image Manifolds: A Primer](https://arxiv.org/abs/2612.35771)

**<font color=#1a73e8>作者：</font>** Peyman Milanfar, Mauricio Delbracio  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We show that modern diffusion and flow-matching models can be understood as multi-scale generalizations of classical data-adaptive pseudo-linear filters operating on curved image manifolds. Applying an optimal denoiser in one shot blurs fine details, and naively cascading denoisers either collapses the spectrum or distorts coarse and fine scales; embedding the clean-signal predictor inside a discretized reverse-ODE step avoids both failures by blending an identity term with the denoiser across a shrinking noise aperture. For bias-free Diffusion Transformers (DiTs), including conditional classifier-free guidance (CFG), this locally linear operator is exact across all noise scales via the scale-invariant network Jacobian. Meanwhile, by Tweedie's covariance identity, the Bayes-optimal (MMSE) denoiser Jacobian is proportional to the symmetric positive semi-definite local posterior covariance. Tracking its eigen-structure reveals how denoising becomes generation through two coupled spectral tasks: Basis Locking, where eigenvectors lock onto global training-corpus principal axes at high noise and rotate onto an image's local tangent space while nulling normal directions; and Eigenvalue Telescoping, where consecutive ODE steps lift single-step variance shrinkage into the exact standard-deviation scaling needed to synthesize sharp images from white noise. This spectral view offers a compact and intuitive perspective on feature caching, classifier-free guidance, high-order ODE solvers, looped diffusion transformers, prediction correctors, and one-step generators, supported by experiments on exact-ground-truth Gaussian and manifold benchmarks as well as ImageNet-256 SiT-B/2 and SiT-XL/2.

---


### 28. [PathGrow: Learning from Report Errors for Whole-Slide Pathology Reporting](https://arxiv.org/abs/2612.35774)

**<font color=#1a73e8>作者：</font>** Hanzhong Zhang, Yupei Zhang, Hao Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Whole-slide pathology reporting requires morphology and diagnosis concepts supported by tissue evidence and consistent with medical knowledge. Existing reporting agents can revisit a slide to refine a report, but converting feedback from individual cases into reusable reporting strategies remains challenging. Learning from report errors requires reviewing the evidence behind each judgment and checking what the agent learns against medical knowledge. We introduce PathGrow, a multi-level evidence-guided agent framework for structured WSI reporting. PathGrow records each report concept and its supporting evidence. To learn reusable reporting strategies, it reviews report discrepancies alongside evidence from correctly assessed cases. Proposed updates are checked against fixed medical knowledge and evaluated jointly on validation cases. In five-fold patient-level cross-validation on TCGA, learned experience raises concept balanced accuracy from 0.542 to 0.677 and the Clinical Report Quality Score (CRQS) from -0.010 to 0.328.

---


### 29. [FlipPy: Pythonic Probabilistic Programming](https://arxiv.org/abs/2612.35808)

**<font color=#1a73e8>作者：</font>** Mark K. Ho, Carlos G. Correa  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Probabilistic programming languages provide a user-friendly interface for specifying complex probabilistic models and inference algorithms over those models. Within psychology and cognitive science, probabilistic programming languages have been used to formally characterize human concept learning, social reasoning, intuitive physics, and planning, among many other higher-level cognitive phenomena. Meanwhile, Python is a widely used, general-purpose programming language that is commonly taught and increasingly used by students in psychology, neuroscience, and computer science. While several probabilistic programming frameworks currently exist in the scientific Python ecosystem, these require beginners to learn new framework-specific syntax for specifying models and not all of them are universal (i.e., allow specification and inference over any computable distribution). FlipPy is a package for specifying probabilistic programs directly in Python syntax and allows users to express any computable distribution.

---


### 30. [Where AI Assurance Ends: Designing Forensic Readiness into AI Systems](https://arxiv.org/abs/2612.35813)

**<font color=#1a73e8>作者：</font>** Ali Dehghantanha, Sileshi Nibret Zeleke  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence (AI) systems are now evaluated before deployment, monitored while they run and constrained by runtime policy. These assurance practices answer a question asked while the system is operating: is it behaving as intended? Forensic investigation asks a different question after the fact: what did the system do, why, and can that account be defended to someone who was not present? This brief argues that the records that assurance leaves behind are necessary but not sufficient for that second question. Depending on the claim, reconstruction may require a state that assurance pipelines rarely keep: the exact model and serving configuration in force at the time, the environment and data the system changed, and records the system itself could not alter. Because AI outputs are not reproducible on demand and deployed models drift, this state cannot be recovered later by replay. We therefore treat forensic readiness as a design property that has to be built into AI deployments before an incident occurs. We set out what assurance records capture and miss, why non-determinism and adversarial agents change the evidential position, and eight open research problems, ranging from snapshot-based preservation of agent environments to forensic validation of AI-assisted investigation tools.

---


### 31. [A Semi-Free-Start Collision for 42-Round SHA-256](https://arxiv.org/abs/2612.35824)

**<font color=#1a73e8>作者：</font>** Jeremy Benisek  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Prior semi-free-start (SFS) collisions for round-reduced SHA-256 reached 38 steps (Mendel, Nad, and Schlaffer, EUROCRYPT 2013), 39 steps (Li, Liu, and Wang, EUROCRYPT 2024), and 40 steps (AIMind, 16 December 2026). We exhibit a concrete SFS collision for the unmodified FIPS 180-4 SHA-256 compression function reduced to its first 42 rounds. The witness consists of a single freely chosen 256-bit chaining value and two distinct 512-bit message blocks whose 42-round outputs agree including the Davies-Meyer feed-forward addition. The blocks agree on message words 0..4 (p = 5), inject a single-bit modular difference in W[13] and a late cancelling kick in W[27], and remain equal across 14 quiet final schedule words W[28..41], so that the internal states agree from round 28 through round 42 and diverge at round 43. The witness was found in 335.8 s of GPU search time (9.43 x 10^11 raw candidates at 2.81 x 10^9 /s) on one NVIDIA GeForce RTX 3070. This is a single-pair discovery time rather than a general attack complexity bound, and the result applies strictly to the round-reduced compression function with a freely chosen chaining value; full 64-round SHA-256 retains a 22-round margin and is unaffected. A companion paper describes our independent 41-round witness.

---


### 32. [Convex Information-Theoretic Formulation for Source-Free Multiple-Source Domain Adaptation](https://arxiv.org/abs/2612.35825)

**<font color=#1a73e8>作者：</font>** Noga Zemer, Yishay Mansour, Shai Fine  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce XI-FORM, a convex and globally solvable framework for source-free multiple-source domain adaptation. We study the classical mixture-adaptation setting in which the target distribution is an unknown convex mixture of source domains, while only fixed pretrained source experts and aggregate source-level information are available; source training data and target labels are not. Although distribution-weighted hypotheses possess strong theoretical guarantees, existing constructive methods rely on non-convex optimization and provide only stationary-point guarantees. We reinterpret the problem as a constrained channel-capacity problem and derive convex programs that jointly learn global source weights and instance-level expert responsibilities under source-risk constraints. The resulting solutions are globally optimal, keep all source experts fixed, and admit explicit optimality conditions and a posteriori risk certificates. Experiments on controlled source-mixture targets demonstrate consistent improvements over the closest non-convex distribution-weighted baseline and performance approaching an oracle with knowledge of the true target mixture.

---


### 33. [MARVEL: Safe and Resilient Multi-Agent Reinforcement Learning under Actuator-Side Attacks](https://arxiv.org/abs/2612.35837)

**<font color=#1a73e8>作者：</font>** Keshawn Smith, Mohamadamin Rajabinezhad, Shan Zuo  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Multi-agent reinforcement learning (MARL) enables cooperative decision-making in connected autonomous vehicles (CAVs), yet ensuring safety under actuator-side corruptions remains challenging. While recent advances in safe reinforcement learning integrate control barrier function (CBF)-based safety filtering and reward shaping to encourage policies to internalize safety constraints, extending this paradigm to address resilience against actuator-side attacks remains largely unexplored. We propose MARVEL, a unified framework for resilience-aware cooperative learning and control that integrates attack-resilient control barrier functions (AR-CBFs) into MARL training. MARVEL combines attack-resilient safety filtering with resilience-aware reward shaping to minimize corrective interventions and preserve future maneuver feasibility, encouraging policies to internalize both safety and resilience objectives. Preliminary CARLA highway experiments using only a nominal CBF-QP at runtime suggest that MARVEL reduces collision rates under attack from 18% to 4% and recovery time by 65% compared with filter-only training, while reducing training-time filter interventions from 28.4% to 11.3%. Physical validation on cooperative F1TENTH vehicles is planned.

---


### 34. [ScorePlace: Physical-Feedback Score-Based Diffusion for Timing-Aware Chip Placement](https://arxiv.org/abs/2612.35839)

**<font color=#1a73e8>作者：</font>** Ruogu Chen, Jie Han  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion-based generative placers take circuit graphs as input and learn the distribution of placement solutions for each circuit. A single learned generative placer can produce diverse layouts and generalize to circuits unseen during training. Existing methods construct these distributions from offline synthetic datasets generated by optimizing proxy objectives such as compactness and wirelength. However, recent benchmarks show that these proxies correlate weakly with timing after routing. This paper proposes ScorePlace, which learns a generative placement distribution from measured timing feedback without external training data. ScorePlace generates its own candidates, uses inexpensive macro-level features to allocate a fixed post-global-routing evaluation budget, and weights these candidates according to Pareto dominance and diversity across measured routed timing, wirelength, and congestion. A score-based diffusion model then learns from the resulting feedback-weighted archive. Once trained, the same model can generate macro placements for unseen circuits or refine macro outputs from existing placers without retraining. On six ChiPBench designs held out from training, ScorePlace achieves the best mean post-route worst negative slack on four designs and total negative slack on five among all evaluated methods. ScorePlace also improves both metrics on all four unseen ICCAD2015 circuits when it refines analytical placements.

---


### 35. [Interpreting and Specifying Rhythmically Encoded Motion Direction and Speed](https://arxiv.org/abs/2612.35841)

**<font color=#1a73e8>作者：</font>** Alessio Bellino, Davide Rocchesso, Chiara Mascetti  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Many objects, whether animate or mechanical, produce rhythms as a result of their movement in space. The rhythmic pattern and tempo are strong indicators of the object speed. In human-machine interaction, it has been shown that it is possible to control the trajectories of objects in two-dimensional space by producing rhythmic sequences. A study using two cross-modal mapping tasks aims to investigate how well humans can (i) Interpret concurrent isochronous pulse sequences, cued by panning and spectral brightness, as speed and direction, to be imparted by object dragging, and (ii) Perform, by tapping one axis at a time, rhythmic cells that, once iterated and overlapped, are made to correspond to the speed and direction of a moving visual object. Accuracy and precision measures are provided for interpretation and specification of rhythmically encoded velocity vectors.

---


### 36. [Arrow Flow Matching for Reaction Mechanisms](https://arxiv.org/abs/2612.35855)

**<font color=#1a73e8>作者：</font>** Milan Papež, Vítězslav Šimek, Filip Uhlík 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Chemists explain a reaction by drawing arrows. Each arrow moves one pair of valence electrons, and an elementary step made of such arrows creates no atom and no electron. We propose a generative model of these arrows. Its state is an integer bond--electron matrix, and its dynamics is a Markov chain trained by discrete flow matching. The central design choice is the elementary event, the change that one update of the chain applies to the state. The common choice is an edit of one entry of the matrix. We prove that a model which draws every entry independently conserves the electron count exactly only if it is deterministic in every entry. Arrow Flow Matching instead takes as its elementary event one move from a four-element alphabet, the matrix form of an arrow that chemists draw. Every move leaves the electron count unchanged, and the chain may stop only where a table of valid per-atom states allows it. Conservation therefore reduces to an algebraic identity and validity to a lookup on one softmax class, and both hold with probability one. As every update is an arrow, the trajectory of the model reads as a mechanism that a chemist can inspect. These guarantees cost almost no accuracy. Arrow Flow Matching and our entrywise model are more accurate than every earlier model we retrain. Arrow Flow Matching is as accurate as the entrywise model, which needs a filter, resampling and several times the network evaluations to be as valid. Every candidate of Arrow Flow Matching conserves, so its pathway search never expands a broken intermediate and solves the most pathways within a small budget of expansions.

---


### 37. [PointEdit: Precise and Intuitive Image Editing with Sparse Control Points](https://arxiv.org/abs/2612.35856)

**<font color=#1a73e8>作者：</font>** Yuhan Wang, Zhiqin Chen, Zhen Chen 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern generative image editors typically edit an input image based on a text instruction, sometimes with additional controls such as masks. However, precise object manipulation remains challenging as such inputs lack sufficient spatial information on how the edit should be performed. Sparse points offer an intuitive way for users to specify an edit yet carry precise spatial information, making them a natural interface for general-purpose editing. Nevertheless, due to the lack of training data with explicit point correspondences, existing drag-based editing methods learn from point tracks in videos or from renderings of moving object parts and thus cannot handle common edits such as object insertion. In this paper, we present PointEdit, an image editing model controlled by sparse points, where each point is a token placed at its own coordinates by the rotary position embedding of a diffusion transformer. To address the data gap, we train PointEdit on synthetic renderings, where exact correspondences are known for surface points visible in both views. Leveraging a pretrained editor's strong generative prior, we show that synthetic data alone suffice to learn precise point-based editing capabilities. PointEdit supports a wide range of edits, including object movement, rotation, scaling, articulation, removal, and insertion. To enable a systematic evaluation, we introduce two benchmarks, PointEdit-Render and PointEdit-Real. Our experiments show that edit precision improves substantially from the FLUX.2 backbone, while outperforming general-purpose commercial baselines.

---


### 38. [DID for Secure AIS Messages and Data Delivery for Maritime Vessels](https://arxiv.org/abs/2612.35866)

**<font color=#1a73e8>作者：</font>** Roshan Singh, Sushant Pandey  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> GNSS and AIS messages are prone to spoofing, man-in-the-middle, or replay attacks. Protection against rogue vessels flooding AIS messages remains a challenge. Furthermore, vessels currently lack an accountability mechanism for their reported coordinates. Consequently, a vessel with malicious intent or one that has been compromised may potentially provide false positional information, thereby disrupting maritime operations.
Solutions such as Galileo OSNMA provide signal authentication but fail to assure the signal origin. To address this issue, the Signal Authentication Service (SAS) is introduced, which assures the origin of the signal is a Galileo satellite. However, for the SAS to work, it requires certain artifacts to be made available in advance before verification can begin. These artifacts are time-bound and their generation beyond a certain timeframe is considered to be insecure. The delivery of these artifacts to vessels operating offshore is a challenge. At the same time, direct dependency on the Galileo GSC server is a privacy risk. Thus, a secure decentralized data delivery system is required.
In this work, we propose an AIS-based data delivery system. We use a decentralized identity (DID) to authenticate AIS messages, provide replay protection, and the delivery of SAS artifacts. This work relies on LEO constellations for data delivery and falls back to peer-to-peer data sharing when needed.

---


### 39. [Probabilistic End-to-End Hierarchical Forecasting with Conditional Flow Matching](https://arxiv.org/abs/2612.35874)

**<font color=#1a73e8>作者：</font>** Gabriel della Maggiora, Glenn Anta Bucagu, Filippo Fedeli 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Probabilistic forecasting in hierarchical settings requires generating distributions over future trajectories that satisfy strict aggregation constraints while capturing complex uncertainty. We propose Hierarchical Conditional Flow Matching (HCFM), an end-to-end framework in which future trajectories are generated by integrating a continuous-time dynamical system that combines a learnable residual flow with explicit terms for past consistency and hierarchical coherence. The framework supports two complementary instantiations: projected dynamics that preserve sample-wise coherence throughout integration, and soft-guided dynamics with exact endpoint reconciliation. In both cases, HCFM produces individually coherent forecast samples without committing to a fixed parametric output family. Across six public benchmarks, a single configuration (HCFM-UNet) attains the lowest mean overall scaled Continuous Ranked Probability Score (sCRPS) on four of the six datasets we tested, while being comparable to the previous state-of-the-art in the rest, achieving an average relative reduction of 13.4% against CLOVER across all six datasets and competitive point-forecast accuracy.

---


### 40. [Measuring the Value of Interaction Modeling in Human Trajectory Prediction](https://arxiv.org/abs/2612.35890)

**<font color=#1a73e8>作者：</font>** Andrew Stratton, Christoforos Mavrogiannis  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interaction is prevalent in pedestrian spaces, so modeling it is central for accurate human trajectory prediction. Because interaction is hard to specify analytically, state-of-the-art models learn it implicitly through neural architectures with inter-agent functions. Recent performance gains are routinely credited to better interaction modeling, yet how much interaction contributes beyond individual motion modeling remains untested. Our key insight is that while interaction is hard to measure, its absence can be enforced structurally: a predictor models no interaction if each agent's forecast is invariant to all other agents' histories. Observing that human trajectory predictors generally share a structure of layered updates to per-agent states and scene-level variables, we systematically modify them to satisfy this invariance while preserving all other components, and define Interaction Utility as the resulting performance difference. Across four models and two datasets, we study how data availability and inductive biases affect Interaction Utility. We find that (1) Interaction Utility is mostly negative on the widely used ETH/UCY benchmark; (2) it becomes positive and grows with additional data on our new ATC benchmark; and (3) incorporating permutation and geometric equivariance into a recent flow-matching model achieves state-of-the-art performance and Interaction Utility gains as data scales. These results indicate recent benchmark gains do not stem from better interaction modeling, and point to more informative datasets and exploiting symmetries as promising directions for learning interaction.

---


### 41. [Seeing Beyond the Target: Guiding Multimodal Lifelong Navigation with Visual Context](https://arxiv.org/abs/2612.35901)

**<font color=#1a73e8>作者：</font>** Hongyan Feng, Xuanyu Liu, Miao Pan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal lifelong navigation requires an agent to find successive targets in the same environment by reusing historical observations alongside the current observation. These observations provide spatial-semantic context that can guide search even when the target is not visible. However, retrieving observations through detected objects or room labels can overlook regional context or differences within a room. Relevant observations are then used mainly for target matching or geometric frontier scoring, leaving useful cues untapped for proposing new search locations. Once these candidates are exhausted, relevant but insufficiently observed areas may remain unchecked. We propose TreeNav to use spatial-semantic context throughout retrieval, exploration, and reinspection. Its adaptive Spatial-Semantic Hierarchical Index organizes historical observations by regional spatial context and retrieves representative observations from target-relevant regions. Visual Semantic Frontiers use cues from the retrieved observations and the current observation to propose reachable search locations that supplement geometric frontiers. When no executable candidates remain, Coverage-Aware Active Reinspection combines regional relevance with observation sufficiency to prioritize locations that need further observation. Without task-specific model training, TreeNav achieves a success rate (SR) of 73.14% and success weighted by path length (SPL) of 50.14% on the full GOAT-Bench val-unseen split, exceeding the best compared baseline for each metric under the same evaluation protocol by 6.62 and 5.44 percentage points, respectively.

---


### 42. [On the Robustness of Geometric Graph Neural Networks to Manifold Perturbations](https://arxiv.org/abs/2612.35909)

**<font color=#1a73e8>作者：</font>** Caio F. Deberaldini Netto, Joshua Brown, Luana Ruiz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When graph neural networks (GNNs) are trained on graphs built from embeddings of manifold-valued data, the graph operator is tied to the data itself, so that perturbing a handful of embeddings can reshape every edge of the underlying kernel. Whether this fragility propagates to the output of the trained GNN is the question we address in this paper. Starting from a perturbation model at the level of the embeddings, we derive deterministic, expected, and high-probability bounds on the induced Gaussian-kernel deviation, and propagate them through a GNN to obtain an end-to-end output-stability guarantee that makes explicit the roles of the kernel bandwidth, the embedding geometry, the perturbation energy, the sample size, and the network amplification factor. Across four image-classification benchmarks, the resulting bounds predict, both in shape and in relative magnitude, the output deviations we observe in practice.

---


### 43. [Asterism: 3D Parallel Sparse Attention for Large-Scale Graph Transformers](https://arxiv.org/abs/2612.35924)

**<font color=#1a73e8>作者：</font>** Cunyang Wei, Abhinav Bhatele  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph transformers (GTs) have emerged as a promising graph neural network approach to learn from graph data. GTs allow nodes to attend directly to other nodes, and have improved the state of the art in various areas of science from weather forecasting to molecular and materials modeling. However, full-graph GT training on graphs with millions of nodes exceeds the memory capacity and practical runtime limits of a single GPU. Existing distributed GT systems rely on suboptimal parallel strategies and kernels, and they fail to scale to large GPU counts. We present Asterism, a new library for training GTs, which tackles these challenges and scales to graphs with billions of edges and millions of nodes, on over a thousand GPUs. We employ a custom 3D hybrid parallel approach in Asterism to parallelize training. To improve computational efficiency, we develop fused graph attention kernels for graphs that are highly sparse and have highly uneven node degrees. Furthermore, we introduce a performance model to predict the best strategy and configuration at any scale. We evaluate Asterism on Perlmutter, where it runs up to 3.7x faster than the parallel strategies of prior work. Our strong scaling results further demonstrate its parallel efficiency.

---


### 44. [A Privacy Washing Evaluation Framework](https://arxiv.org/abs/2612.35929)

**<font color=#1a73e8>作者：</font>** Ana-Maria Cretu, Patricia Guerra-Balboa, Thorsten Strufe 等 21 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Privacy washing happens when an organization claims to implement measures to protect privacy while omitting potential harms that remain in spite of the measures, or are introduced by them. We propose a methodology to help data protection officers, regulators, researchers, and journalists recognize privacy washing, illustrated with real-world examples.

---


### 45. [PriorAdapt: A Design Space for Reliability-Aware Prior Conditioning in Medical Image Segmentation](https://arxiv.org/abs/2612.35931)

**<font color=#1a73e8>作者：</font>** Chengyin Li, Qisheng He, Doris N. Rusu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Patient-specific mask priors are increasingly available in adaptive medical segmentation, but their deployment-time reliability is non-stationary: a prior may be accurate for one case and stale, misregistered, or absent for the next. This exposes a safety-floor problem (prior conditioning can push accuracy below an image-only baseline when the prior is unreliable) that clean-prior evaluation does not reveal. We recast prior conditioning as a design problem and study PriorAdapt, a three-axis design space (entry point, gating granularity, and prior-pathway fallback/initialization) instantiated by three members: input-channel concatenation (PriorAdapt-CC), bottleneck dual-encoder fusion with a presence switch (PriorAdapt-BDE), and dense reliability-gated decoder fusion (PriorAdapt-DRG). Under a matched training budget across three adaptive-radiotherapy benchmarks, the best member depends on the prior's failure mode. Simple input fusion attains the best clean-prior Dice, most clearly on prior-rich benchmarks where the image-only baseline leaves headroom, yet falls below the image-only floor on 11 of 15 corruption cells (4 by more than one patient-level standard error), whereas the presence-aware members BDE and DRG show no meaningful floor violations. A cheap presence switch (BDE) is therefore the practical default, while per-voxel reliability gating (DRG) may be worth its added cost only when the prior is present yet locally wrong, where it matches rather than significantly beats the cheaper switch. Code: this https URL

---


### 46. [The Impact of US Age Verification Laws on Adult Content Consumption](https://arxiv.org/abs/2612.35940)

**<font color=#1a73e8>作者：</font>** Alejandro Cuevas, Mohamed Moustafa Dawoud, Zhibin Shen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Age verification (AV) laws are gaining traction worldwide to reduce children's exposure to potentially harmful content online. However, critics argue that AV laws are either ineffective because they can be easily bypassed (e.g., with VPNs), or counterproductive because they may displace minors and adults alike from compliant to potentially less safe sites. Evaluating these hypotheses is challenging, as websites respond to AV laws differently (if at all), and experiments may fail to capture the sensitive, private context in which users encounter age verification. We address this challenge by combining a large panel of mobile browsing histories from 2022 to 2025 (n=107,444) with measurements of how 948 adult websites responded to AV laws across all 50 US states. We conduct two complementary difference-in-differences studies: the first exploits the staggered enactment of AV laws to estimate their impact on compliant and non-compliant adult website visits and VPN use; the second estimates how users respond to age-verification gates and geolocation-based blocks. We find that AV laws reduce time spent on compliant websites relative to non-compliant ones, but this substitution is driven more by geolocation-based blocks than by age-verification gates. When given the option to verify their age, many users do so rather than switch to a non-compliant website. Altogether, our findings suggest that the effects of AV laws depend critically on how websites comply and reveal a gap between users' stated privacy concerns and revealed behavior.

---


### 47. [Quiet Multi-Agent Systems via Predictive World Modeling and Selective Communications](https://arxiv.org/abs/2612.35942)

**<font color=#1a73e8>作者：</font>** Anthony Goeckner, Justin Yao Liu, Zhian Ruan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> For a multi-agent system to achieve global objectives, agents must coordinate their actions amongst themselves. Existing methods often use extensive inter-agent communication to achieve this or rely on accurate knowledge of the global system state. However, communication can often be expensive or even carry risk. Therefore, we aim to achieve decentralized multi-agent/multi-robot cooperation in a partially observable environment using only limited communications when needed. To this end, we design a predictive world model which is capable of uncertainty quantification, and we use this model to effectively communicate and reach objectives. We call this predictive, minimally-communicative system a Quiet Multi-Agent System (QMAS).

---


### 48. [When Delsarte meets Regev: a quantum algorithm for sampling dual points from Homogeneous spaces](https://arxiv.org/abs/2612.35946)

**<font color=#1a73e8>作者：</font>** Thomas Debris-Alazard, Maxence Jauberty  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Regev's quantum reduction has proved to be a fundamental quantum algorithm in cryptography, but also in quantum computing. This reduction demonstrated that Learning With Errors (LWE) is a problem particularly well-suited to cryptography by identifying its source of hardness and thereby providing strong guarantees regarding its difficulty. Regev's framework has also proved to be useful in demonstrating quantum advantages.
We extend Regev's reduction to a much more general context using objects from Delsarte's association scheme theory, in particular Gelfand pairs and Fourier theory derived from homogeneous spaces via representation theory. We obtain a quantum reduction which identifies the Learning With Orbits (LWO) problem and its source of hardness. LWO is a problem parametrized by the choice of a group and a set on which it acts. We show how to make this choice in order to recover LWE, but also problems that appear unrelated, such as deciding whether two Euclidean lattices or two linear codes are isometric, as well as problems whose hardness is used as a security assumption in multivariate- and isogeny-based cryptography. Therefore our quantum reduction makes it possible to identify the source of hardness for the vast majority (if not all) of the problems used in quantum-safe cryptography.
Another of our contributions is to show how to use Sendrier's support-splitting algorithm as well as the quantum Fourier transform over $\mathbf{GL}_{n}(\mathbb{F}_2)$, to obtain in sub-exponential time a quantum sampler that would, in principle, require exponential time in the classical setting. This thus demonstrates how our approach can be used to achieve potential new quantum advantages.
These are preliminary results. Our quantum algorithm offers a huge degree of freedom: to be instantiated, it requires only a homogeneous space, that is, a group acting transitively on a set.

---


### 49. [StatefulSplats: From Pixels to Pose for 3D Gaussian Splatting Change Detection](https://arxiv.org/abs/2612.35960)

**<font color=#1a73e8>作者：</font>** Matthew Strong, James Brown, John Paul Francis  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D change detection is traditionally presented as a binary masking problem where a set of "pre-change" images is compared to a set of "post-change" images in order to visually detect 2D object-level discrepancies across a changed 3D scene. Given recent step changes in vision foundation models, agentic reasoning, and 3D Gaussian Splatting capabilities, we propose an extension of traditional change detection methods to also estimate a changed object's 4D rigid-body pose from significantly improved 2D object masks. Our method achieves SOTA across multiple change detection datasets, while also estimating multi-object 4D pose-estimation results without depth sensors, in order to deliver object-level edits that are competitive with the post-change ground truth reconstruction. Finally, we perform a proof-of-concept robot demonstration to move objects from one pose to another. Our method presents a paradigm shift for change detection to agentic, object-aware methods, improving its accuracy while also demonstrating its potential within the broader domain of dynamic scene reconstruction and understanding.

---


### 50. [From Skill Representations to Coaching Decisions: A Skill-Conditioned Policy for Real-Time Instruction](https://arxiv.org/abs/2612.35964)

**<font color=#1a73e8>作者：</font>** Mariah L. Schrum, Deepak Edakkattil Gopinath, Zixuan Lao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Pretrained representations of people can support personalization by encoding stable individual characteristics. When an agent uses such a representation to act, its errors can affect the person it represents. We ask which decisions a pretrained human representation influences, whether those effects align with human behavior, and how mismatches affect interaction. In real-time verbal coaching for high-performance driving, we train a hierarchical policy conditioned on a skill embedding learned independently of coaching data and frozen during policy training. In participant-held-out evaluation, skill conditioning yielded little improvement in moment-level instruction-onset discrimination, but reduced participant-level coaching-rate error by 46% and improved instruction-category prediction over both a no-skill ablation and a scalar lap-time baseline. Swapping skill embeddings across drivers while holding driving context fixed changed coaching frequency and three of six instruction categories. Other categories showed skill-related patterns in held-out predictions but were unaffected by the swaps. In a 36-participant within-subject study, matched skill conditioning yielded greater above-chance compliance, greater end-of-block lap-time improvement, and better perceived skill calibration than deliberately mismatched conditioning. Compared with no skill conditioning, matched conditioning most clearly improved perceived calibration, with no statistically significant gains in compliance or lap-time improvement. These findings motivate evaluating human representations by the decisions they influence and the effects of representational errors on the people who experience those decisions.

---


> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
