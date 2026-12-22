# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**551-600**（第 12/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | **551-600** | [601-650](./part-13.md) | [651-655](./part-14.md)

---

### 551. [SegESR: Segmentation Enhanced Super-Resolution via Structurally Guided Diffusion](https://arxiv.org/abs/2612.34731)

**<font color=#1a73e8>作者：</font>** Andrea Tomasoni, Romeo Lanzino, Marco Raoul Marini 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion-based Image Super-Resolution (ISR) models achieve remarkable perceptual quality but often suffer from structural hallucinations. Specifically, existing semantic-aware methods rely on high-level tags or text prompts that inherently lack fine-grained geometric information. In this work, we propose Segmentation Enhanced Super-Resolution (SegESR), a framework leveraging the hierarchical layout-preserving features of a foundational segmentation model, alongside text, to construct a robust structural scaffold for the restoration process. To effectively integrate these priors, we introduce the Parallel Attention Fusion Block (PAFB), which disentangles semantic and spatial conditions, injecting them via a parallel stream architecture. Furthermore, we design a perceptual loss optimized directly within the pre-trained segmentation feature space. Extensive experiments demonstrate that SegESR effectively mitigates hallucinations, substantially improving synthetic fidelity (+2.22 dB PSNR, +0.06 SSIM) and providing competitive real-world perceptual quality.

---


### 552. [RESynth: Reverse Engineering Netlists for Logic Synthesis Tool Identification](https://arxiv.org/abs/2612.34742)

**<font color=#1a73e8>作者：</font>** Kevin Xu, Maxwell Guo, Majd Almudhry 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Unauthorized usage or theft of proprietary synthesis tool software is a major security concern for electronic design automation (EDA) companies and export control enforcers. EDA vendors currently depend on a variety of licensing techniques to defend their software, but these techniques do not account for the scenario where the software has already been compromised and employed to illegally fabricate chips. To address this problem, this paper presents RESynth, a machine learning (ML)-based logical reverse engineering (RE) solution that identifies the synthesis tool used to generate a gate-level netlist and provides forensic evidence to support investigations into such misuse. The solution integrates hyperdimensional computing (HDC) and a graph neural network (GNN). The HDC technique utilizes path, ring, and star encodings, along with a novel bidirectional encoding. For training and evaluation, we curate a database of 99 register-transfer level (RTL) designs synthesized using one open-source and two commercial synthesis tools. RESynth achieves up to 96.4\% and 98.2\% classification accuracy for the GNN and HDC models, respectively, and successfully distinguishes the open-source tool from the commercial synthesis tools. Among the four HDC encoding schemes, the proposed bidirectional encoding provides the highest classification accuracy. Experimental results verify the effectiveness of RESynth in the RE of chip design software, and establish synthesis-tool provenance analysis as a new research direction. We also open source the design database and source code to facilitate future research.

---


### 553. [Behavioral Change Supervision for Sequential Decision Making](https://arxiv.org/abs/2612.34758)

**<font color=#1a73e8>作者：</font>** Liyuan Mao, Zhi Zhou, Weinan Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this work, we develop a learning paradigm of sequential decision making that extracts and exploits information about behavioral changes (shifts in policy behavior along trajectories). Inherent in the structure of sequential data, this information is crucial yet largely overlooked. We start from two fundamental but deceptively simple questions: how to characterize behavioral change in the data, and how should the learner interpret it? Answers applicable across diverse problem settings and policy types are nontrivial. Behavioral change admits a principled and general characterization through differences between the policy's probability measures across states. To clearly interpret this change, the learner should use its corresponding first-order variation with respect to the state. These answers exactly constitute a new policy supervision paradigm, which we call behavioral change supervision (BCS). The first identifies what provides the supervisory signal; the second specifies which learner quantities are supervised. From these principles, we derive tractable objectives for classical and modern policies, including Gaussian and flow policies. Extensive experiments demonstrate that BCS significantly improves performance in both RL and IL. In-depth analyses substantiate the rationale behind both answers and show that the near-orthogonality of the BCS gradient could enable generalization beyond the data support.

---


### 554. [Filling Long Gaps in Wind and Irradiance Records with a Global Temporal Fusion Transformer](https://arxiv.org/abs/2612.34764)

**<font color=#1a73e8>作者：</font>** Viktor Walter, Andreas Wagner  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Wind and photovoltaic generation rest on measured wind speed and irradiance. In one German station network, 94 irradiance and 204 wind stations carry 3260 interior gaps over three years, and gaps beyond 48 hours hold 76 and 80 % of the missing time. Temporal interpolation, the state of practice, fails on long gaps, where it must give way to a meteorological source that covers the gap: the ERA5 reanalysis for wind speed, and for irradiance the CAMS satellite retrieval, closer to the measurement than ERA5. We formulate gap filling as masked imputation with that source as covariate and train one temporal fusion transformer per resource for a national network, with the station identity as a learned embedding, where earlier work fits one model per site. On held-out test data the wind model reaches a skill of 0.60 against the reanalysis in a one-hour gap and 0.46 with the window fully masked. Against the satellite the irradiance skill is 0.29 and 0.24 for the global and 0.45 and 0.36 for the diffuse component. The model holds the wind distribution where pointwise regressions deflate it. At a site never seen in training the irradiance model keeps a skill of 0.18 where it has 0.23 at a known station, while the wind model falls from 0.47 to 0.06.

---


### 555. [Safe Policy Improvement From Abstracted Observations: Reliable Offline Reinforcement Learning at Scale](https://arxiv.org/abs/2612.34767)

**<font color=#1a73e8>作者：</font>** Kasper Engelen, Marnix Suilen, Thiago D. Simão 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Safe policy improvement (SPI) is an offline reinforcement learning problem that seeks a new policy that is guaranteed to outperform the existing one. Specifically, given a fixed dataset collected by a so-called behavior policy, SPI methods reliably compute a new policy that outperforms the behavior policy with high probability. We consider the new setting of SPI methods for datasets consisting of abstracted observations, and present the first SPI method for abstracted datasets. Given a known abstraction, we derive probabilistic correctness guarantees as a function of the performance loss bounds of the abstraction, based on the SPI with baseline bootstrapping (SPIBB) algorithm. As the empirical evaluation demonstrates, abstraction makes SPI more sample-efficient and scalable, highlighting its application to problems that were previously too large for SPI methods with formal guarantees.

---


### 556. [Learning Distance for Short and Long Contexts: Shared Token Coordinates and Query-Key Caps](https://arxiv.org/abs/2612.34777)

**<font color=#1a73e8>作者：</font>** Haokun Zhou  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Token offsets assign the same length to a keyword and a fragment of an identifier. Should they contribute equally to the distance between a query and a key? We introduce two positional encodings. Distance learns a positive width for each token, accumulates these widths into ordered coordinates shared across layers, and bounds the penalty for separation. Distance-QK lets the query and key jointly adjust this bound. We compare positional rules in hybrid decoders trained on Python or English and in fully global decoders trained on Python. With 30 of 144 heads global at 123M and 40 of 192 at 200M, both methods outperform hybrid RoPE and NoPE at 4K and 16K. At 32K, twice the longest training window, we isolate the two contributions in 123M hybrid models. Replacing physical offsets with learned distances reduces perplexity by 2.40% on Python and 2.59% on English. Conditioning the bound reduces it by a further 2.34% and 3.75%, respectively. Across settings, Distance-QK lowers 32K perplexity by 3.87-8.99% relative to hybrid RoPE and 2.09-5.07% relative to hybrid NoPE. In fully global 123M Python models, Distance-QK reduces 32K perplexity by 3.58% relative to RoPE.

---


### 557. [Plug-and-Compress with Frozen-model Inversion via per-eXAmple overfitted Token Embeddings](https://arxiv.org/abs/2612.34782)

**<font color=#1a73e8>作者：</font>** Leonardo Magliolo, Gabriele Spadaro, Giuseppe Valenzise 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Extremely low bitrate image compression increasingly relies on pretrained diffusion decoders, whose generative prior synthesizes fine-grained details the bitstream cannot afford. In diffusion-based codecs such as StableCodec, however, the conditioning is purely descriptive, fixed in advance or inferred from the input, and not fitted to the reconstruction. The prior, rather than the source, resolves the ambiguity, and the decoder generates plausible details inconsistent with the original, trading pixel-level fidelity for realism, an instance of the perception-distortion trade-off. In this work, we propose FIXATE, a plug-and-play module that makes the conditioning of a pretrained diffusion-based codec instance-specific and improves fidelity. At the encoder, a per-image conditioning vector is fitted by gradient descent through the frozen decoder under a rate-distortion objective and entropy-coded with a codec-agnostic entropy model. Since the vector acts on the denoising trajectory alone, the decoder weights and denoising steps are unchanged. At equal total bitrate, FIXATE reduces detail inconsistent with the original: with the same entropy model for all three codecs, it improves the PSNR of StableCodec, RDEIC, and DiffC on every dataset. Realism improves substantially on DiffC, is preserved on RDEIC, and decreases slightly on StableCodec.

---


### 558. [SPORE: Semantic-Aware Global Post-Training for Reusable Single-Cell Representations](https://arxiv.org/abs/2612.34783)

**<font color=#1a73e8>作者：</font>** Zhentao He, Yanzhe Lv, Lihua Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pretrained single-cell foundation models encode broad biological variation, yet their representations are not explicitly organized to make cell identity, biological context, and gene semantics accessible for downstream use. We introduce SPORE, a semantic-aware global post-training framework that adapts a pretrained single-cell foundation model once with heterogeneous biological supervision and yields a reusable checkpoint for deployment across studies and tasks. SPORE couples gene-semantic embedding alignment, ontology-aware cell supervision, and structured biological-context alignment to expose complementary biological semantics across scales. We evaluate the resulting checkpoint without target-specific backbone fine-tuning across complementary tests of downstream transfer, representation structure, and direct semantic inference. Across controlled evaluations, SPORE improves downstream transfer, makes biological information more accessible in frozen representations, and supports direct cell-type inference in new studies. These results support semantic-aware post-training as a means of organizing complementary biological semantics into a reusable single-cell representation.

---


### 559. [TopoRadar: Learning Persistent Topological Structure for Multi-View Radar Semantic Segmentation](https://arxiv.org/abs/2612.34784)

**<font color=#1a73e8>作者：</font>** Ali Zia, Muhammad Umer Ramzan, Usman Ali 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Radar semantic segmentation requires recovering foreground structure from sparse and fragmented observations. Range--angle, range--Doppler, and angle--Doppler projections provide complementary spatial and motion information, yet their different projection geometries can separate or merge object responses. Pixel-wise supervision does not explicitly constrain the resulting connectivity errors. We formulate multi-view radar semantic segmentation as a topological structural recovery problem, seeking to recover annotation-consistent foreground structure while respecting differences between views. We introduce \textbf{TopoRadar}, which couples persistent feature conditioning with component-level structural supervision. Its \textbf{DuoPerLay} module computes sublevel and superlevel cubical persistence from learned multi-view features, characterising connectivity and holes across filtration thresholds to condition the segmentation representation. A structural consistency loss uses optimal transport to align persistent component summaries between predictions and annotations within each output view, providing component-level supervision for foreground structure. On CARRADA, TopoRadar achieves 64.87\% range--Doppler mIoU, outperforming the published TransRadar and recent HyperRadar results by 0.97 and 1.07 percentage points, respectively; in the range--angle view, it exceeds HyperRadar while remaining below TransRadar and MARSS. Relative to a TransRadar backbone re-trained under our protocol, TopoRadar reduces connected-component error by approximately 30\% and spurious-component counts by approximately 35\% across both views. A single-view adaptation achieves 83.17\% mIoU on RADIal, improving TransRadar by 2.07 percentage points.

---


### 560. [SAMPO: A Self-Adaptive Reasoning Framework for UIE via Masked Preference Optimization](https://arxiv.org/abs/2612.34791)

**<font color=#1a73e8>作者：</font>** Lubingzhi Guo, Zixuan Yi, Javier Sanz-Cruzado 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Universal Information Extraction (UIE) systems translate free text into structured knowledge automatically given a set of target information types to look for. They are an important foundational technology for the construction of knowledge bases and are increasingly relevant to agentic AI to extract key facts from long contexts. Developing UIE systems is training-intensive; generative models learn from large UIE datasets to increase the range of information types they can accurately recognise. However, it is now common for UIE models be asked to extract content for ad-hoc tasks for which no training data exists. In this paper, we argue that stacking more training datasets is not the only answer; models can learn how to reason more effectively about unseen tasks, and we introduce a new learning framework, SAMPO (Self-Adaptive Reasoning via Masked Preference Optimization), to do this. SAMPO supervises the reasoning process directly using self-generated reasoning traces; it learns how to adapt the reasoning trajectory and stopping criteria per example, a capability that we show transfers to unseen schemas at inference time. Through extensive experiments over 26 zero-shot UIE benchmarks, we show that SAMPO increases extraction effectiveness by a statistically significant margin over the strongest baseline, while also reducing thinking tokens (cost) by 26% on average, balancing extraction effectiveness with computational efficiency on unseen extraction tasks.

---


### 561. [Constitution-grounded RLAIF for Efficient Small-Model Safety Moderation](https://arxiv.org/abs/2612.34794)

**<font color=#1a73e8>作者：</font>** Sangho Kim, Jae Sang Rho, Hyekyung Ryu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Search-query moderation requires a model to distinguish harmful requests from legitimate searches in just a few words and to defer a decision when the available context is insufficient. We ask what reinforcement learning adds to supervised fine-tuning (SFT) when a small model learns these judgments from a larger model. We trained a 4B Student on fixed references generated by a 27B Teacher under a 41-clause constitution. After SFT, we compared a reward based on decision agreement with a structured reward that also scores the policy clauses cited and the evidence identified in the query. On a 5,000-query English test, SFT raised allow/block Macro-F1 from 0.830 to a three-run mean of 0.876 on the 4,801 queries labeled allow or block. The Teacher scored 0.875. Neither RL reward improved on the common SFT starting checkpoint. At seed 17, both reduced the number of legitimate queries blocked but allowed more queries that should have been blocked. Seven of the eight trained Students never deferred a test query for further review. Fixed Teacher references can improve a small model's allow/block decisions, but evaluating policy alignment also requires measuring missed violations and the ability to defer.

---


### 562. [SuperStream: Incremental Superquadric Decomposition from Egocentric Videos](https://arxiv.org/abs/2612.34795)

**<font color=#1a73e8>作者：</font>** Giacomo Cirò, Elisabetta Fedele, Marc Pollefeys 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing a scene from egocentric video requires building a coherent 3D representation from a stream of partial views. As the camera moves, newly revealed geometry must be integrated while information about regions that leave the field of view is retained. Superquadric primitives offer a compact representation of objects, but existing decomposition methods have been developed on synthetic data and to reconstruct input point clouds in a single forward pass, without accumulating information across frames. We introduce SuperStream, the first method for incremental superquadric reconstruction from real egocentric RGB-D video. SuperStream learns to aggregate partial views into a compact latent superquadric state, recovering object geometry without storing or revisiting past inputs, keeping memory constant over the sequence. Experiments show that SuperStream preserves geometry and, relative to a full-cloud oracle, keeps improving as coverage increases, while baselines plateau or deteriorate. It achieves higher IoU with both ground-truth and estimated cameras and masks.

---


### 563. [ARTS: Autoregressive Reconstruction of Hidden Trees in Particle Physics and Beyond](https://arxiv.org/abs/2612.34796)

**<font color=#1a73e8>作者：</font>** Shichen Zhou, Runxiang Wang, Kai Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Inferring latent tree structure from noisy, variable-size observations is a central challenge across the sciences: a collider event is seen only through the stable particles that survive a decay cascade, and a tissue's division history only through heritable barcode edits in sampled cells. Prevailing learning approaches predict pairwise ancestral relations, requiring $O(N^2)$ independently classified labels that need not assemble into a valid tree, as well as explicit handling of non-participating inputs when background candidates are present. Here we show that trees can instead be generated directly. ARTS (Autoregressive Reconstruction of Tree Structures) encodes a topology as a sequence of input indices and nested parentheses whose length is linear in the number of participating leaves. Generating the indices and their grouping together lets ARTS select candidates and reconstruct the tree without explicit background labels. Many sequences encode the same tree. Ablations show that grounding index tokens to individual inputs is critical and that resampling equivalent serializations during training improves reconstruction. Our sample of 1.3 million simulated events from the Beijing Spectrometer III (BESIII) experiment spans 200 decay-tree categories. ARTS reconstructs 55.8% of the 130,082 held-out test events exactly, roughly doubling the accuracy of two pairwise baselines. The margin widens as trees grow. After replacing the input encoder and retraining on simulated cell lineages, ARTS achieves triplet accuracy comparable to that of Startle and LAML, with approximately 9-fold and 466-fold speedups, respectively, under the reported inference settings. These results support autoregressive generation as a general approach to reconstructing hidden trees from their leaves.

---


### 564. [Compositional Diffusion with Maximal-Noise Transitions for Long-Horizon Planning](https://arxiv.org/abs/2612.34797)

**<font color=#1a73e8>作者：</font>** Kyowoon Lee, Haedong Jeong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Compositional diffusion planners generate long-horizon trajectories by composing short local plans that are denoised jointly and kept consistent on their overlaps. However, when local plan distributions are multimodal, averaging incompatible local modes can produce infeasible composed plans. We attribute the persistence of mode-averaging to the predicted noise direction retained in the sampling transition. To address this challenge, we propose Maximal-Noise Compositional Diffusion (MaxCD), a training-free method that modifies sampling transitions on the overlaps. MaxCD constructs the next noisy state from the denoised estimate and fresh Gaussian noise, removing the predicted noise direction without additional denoiser evaluations. We additionally introduce a spectral split that applies maximal-noise transitions to low-frequency components and retains the original transition on high-frequency components to preserve fine details. Experiments demonstrate that MaxCD substantially improves long-horizon planning performance on OGBench and the visual consistency of compositional panorama generation. Project website at this https URL.

---


### 565. [FraudZero: Taxonomy-Guided Privacy-Preserving Aggregation for Cross-Institution Fraud Reporting](https://arxiv.org/abs/2612.34805)

**<font color=#1a73e8>作者：</font>** William J. Buchanan, Jamie Gilchrist, Nanik Ramchandani  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Financial institutions hold detailed fraud records but face privacy and commercial constraints when sharing them. We present FraudZero, an application architecture that combines shared fraud-category definitions with verifiable distributed aggregation functions (VDAFs) for cross-institution statistical reporting. Institutions locally encode predefined fraud measurements and submit secret-shared inputs to independently operated aggregators; an authorised collector reconstructs only the aggregate result. The prototype uses Prio3 with three aggregators and supports bounded sums and Boolean counts. We evaluate workloads of 10--10,000 synthetic inputs and distinguish per-input cryptographic costs from the sequential-submission overhead of the benchmark harness. At 10,000 inputs, measured end-to-end throughput is 17.1 inputs/s for sum and 10.0 inputs/s for count under this sequential harness; these results are not estimates of concurrent production capacity. The contribution is a domain-specific reporting architecture and a distributed implementation study, not a new VDAF construction. We identify limitations concerning taxonomy consistency, small-cohort inference, reporting truthfulness, and the absence of realistic multi-category and concurrent-deployment experiments.

---


### 566. [HiLo-CBCT-LTR Dataset: A Comprehensive High- and Low Dose Cone Beam CT Phantom Dataset for Learned Tomographic Reconstruction](https://arxiv.org/abs/2612.34808)

**<font color=#1a73e8>作者：</font>** Sepideh Hatamikia, S M Ragib Shahriar Islam, Poorya MohammadiNasab 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical image reconstruction is the process of transforming raw measurement data into clinically interpretable volumetric images and directly affects the quality of the resulting image. Artificial intelligence-based tomographic reconstruction extends this process by utilizing data driven models that better handle noise, sparse view acquisition, and low dose settings. However, these methods are data hungry and require large datasets to be trained effectively. This dataset provides a rich collection of 1,045 pairs of low- and high-dose cone-beam computed tomography (CBCT) projections acquired using a novel phantom with a wide range of variation capabilities, along with their corresponding reconstructed images. Its primary research application is to train learnable tomographic reconstruction methods so that a model can take low dose projection data as input and reconstruct an image with the quality of a high dose acquisition. Hence, the model leverages the benefits of low dose exposure while still achieving the high image quality of with high dose scans. This is the first CBCT dataset providing paired low- and high-dose raw projections and corresponding reconstructions making it a valuable benchmark resource for advancing AI-driven low-dose CBCT reconstruction research and clinically deployable reconstruction algorithms.

---


### 567. [Minimax Limits of Adaptive Averaging and Batching in SGD](https://arxiv.org/abs/2612.34814)

**<font color=#1a73e8>作者：</font>** Jiarun Shen, Xiao Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Averaging SGD checkpoints can improve on the last iterate, while larger batches reduce gradient noise but consume more samples. We ask how much these choices can improve the worst-case guarantee under prescribed learning rates and the fixed SGD update rule. To characterize these limits, we study convex quadratics with curvature at most $L$ and additive IID noise, using convex averages with the same averaging weights in every coordinate. We prove that, for fixed batch sizes, choosing averaging weights from the observed trajectory has the same minimax value as fixing them optimally before training. For joint averaging and batching, integer batch sizes may also adapt to training feedback, with a total sample budget and a maximum batch size per update enforced on every run. The minimax value then equals that of the best randomized plan specifying all batch sizes and averaging weights before training, independently of the instance and samples. These randomized plans can strictly improve on deterministic plans. Both equalities hold for any positive learning-rate sequence, with the worst case taken over all finite dimensions. For inverse-root rates $\gamma_t=c/\sqrt{t+1}$, $0<c\leq1/(2L)$, we further prove that the optimal additional risk above the exact noiseless minimax value for the same rates is $\Theta(C^{-1/2}T^{-3/4}+\log(T)/T)$, with $T$ updates, $qT$ samples, and maximum batch size $C\geq q$. Here $q>1$ is a fixed integer, and initialization and noise budgets are fixed, positive, and finite. We conclude that these exact values provide benchmarks for comparing learning-rate sequences and bounding the improvement available beyond feasible averaging and batching plans.

---


### 568. [Separating Active State from Historical Output: Memory-Aware Programming Patterns for Agent-Based Economic Models](https://arxiv.org/abs/2612.34836)

**<font color=#1a73e8>作者：</font>** Soheyla Tofighi, Patrik Christen  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Context: Large-scale agent-based economic models store evolving population states and extensive historical output, where retaining and reprocessing full trajectories increases runtime and memory in long simulations. Inquiry: How can memory-aware programming strategies reduce active memory and runtime in array-based economic simulations while preserving the history needed for computation and post-hoc analysis? Approach: Informed by static inspection of the INET Oxford macromodel, we built a standalone prototype reproducing its data structures and access patterns, and compared four strategies in controlled experiments: selective historical access, bounded rolling histories, incremental archival, and compact numeric representations. Knowledge: Bounding active histories to computational dependencies yields the largest combined gains, while separating active state from external incremental archival preserves full analytical trajectories at controlled storage and reconstruction trade-offs, and field-specific mixed precision halves remaining array footprints with trajectory deviations within the chosen tolerances. Grounding: Across ten repetitions at 240 simulated months, selective access reduced logically required historical payload by 99.17% and median runtime by 18.94%; bounded rolling histories cut retained history payload by 98.86% and gave a 9.33x speedup over the baseline without archival; and mixed precision reduced retained array payload by 48.59% and peak resident-memory increase by 34.89%, with a maximum relative L2 deviation of 5.41e-6. Importance: Matching state retention to computational dependencies and decoupling active execution state from analytical archival substantially lowers memory bottlenecks in agent-based simulations. The resulting design patterns, validated in a controlled prototype, apply to production economic models and inform data-oriented simulation architectures.

---


### 569. [Segmentation and Classification of Breast Lesions Using Promptable Models](https://arxiv.org/abs/2612.34848)

**<font color=#1a73e8>作者：</font>** Florian Delberghe, Simona Turco, Zimei Lin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Purpose: Automated segmentation can help reduce observer dependency in ultrasound acquisitions of breast lesion. This could provide more quantitative shape descriptors, which can be used for diagnosis. As fully automatic models tend to generalize poorly, we evaluate instead the promptable ultrasound foundation model UltraS4M, which segments lesions from four prompt points placed at the ends of a lesion's major and minor axes. This stands in for calipers placed on ultrasound images to measure lesion sizes. Methods: We used 179 grayscale breast ultrasound images, acquired at low mechanical index during contrast-enhanced ultrasound at a single center, with expert delineations. Generalization performance of the promptable model was evaluated by simulating caliper points from the reference delineations. Different prompts sampling strategies and perturbations were employed to estimate robustness. Then shape descriptors were extracted from the segmentations and used to classify the lesions as benign or malignant. Results: Zero-shot, UltraS4M reached a Dice-Sørensen score of 89.3% (95% CI, 88.4--90.2), rising to 92.4% (95% CI, 91.8--93.0) with four refinement points. Performance was robust to prompt perturbation: the median score stayed within inter-observer variability (82%) at a 2 mm displacement. Shape features achieved an area under the receiver operating characteristic curve of 70%, no different from expert delineations, but below BI-RADS (82.5%). Conclusion: Prompts simulating routine caliper placement allow a foundation model to segment breast lesions accurately on an unseen dataset, with limited user interaction. Shape features offer a fast, observer-independent measure of the likelihood of malignancy, but is not a replacement for BI-RADS.

---


### 570. [ANCHOR: Adaptive Non-parametric Continual Hyperspherical Open-set Recognition for Home-Robot Object Recognition](https://arxiv.org/abs/2612.34851)

**<font color=#1a73e8>作者：</font>** Rishav Kumar, Darshita Jain, Anima Majumder  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual open-set domain adaptation requires a system to adapt across a domain shift, reject unknown objects, and learn new classes without forgetting. The standard approach of aligning target features to the source pulls unknown objects into the known region and compromises the open-set boundary; updating the network online further causes catastrophic forgetting of earlier classes. On the COSDA-HR benchmark, even a carefully tuned gradient-trained pipeline reaches only $17\%$ known-class accuracy once $90\%$ of unknowns must be rejected. We propose ANCHOR to resolve both conflicts without updating the network: on a frozen backbone, it decouples classification and open-set rejection into separate feature spaces, classifying in a domain-aligned space to bridge the domain gap while scoring rejection in the raw feature space so the source-calibrated boundary is never corrupted by alignment. Evaluated on COSDA-HR with a DINOv2-B backbone, ANCHOR reaches an H-Score of $63.58$, outperforming all baselines, and is the only method to achieve positive backward transfer, doing so across both self-supervised transformer and supervised CNN backbones. On a constructed CORe50 protocol it again leads on H-Score, with positive backward transfer on the same backbone. The framework requires no backpropagation on the target stream.

---


### 571. [One-Step Paired Transport Is Regression: Bridge Matching and Boundary Supervision in Dense Inertial Odometry](https://arxiv.org/abs/2612.34862)

**<font color=#1a73e8>作者：</font>** I-Hao Lu, Dongsoo Han  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> State-of-the-art learned inertial odometry has largely converged on window-level displacement regression in the benchmarks we evaluate: EqNIO returns one displacement per one-second IMU window, i.e., one estimate per second at 100 Hz, and estimators that keep the input rate are less accurate or sample iteratively. For deterministic paired bridges, source-conditioned matching is regression in disguise: the deployed one-step map is fixed by the boundary drift, and standard uniform timestep sampling never draws it. We establish this collapse analytically -- interior bridge targets are algebraically identified and one Euler step is exact at the optimum -- and the empirical evidence is consistent with it: under a matched control the paired tests do not detect an improvement in converged trajectory accuracy from the interior bridge term, and we claim no equivalence; the ten-epoch matched sweep's uniform-scheduling failure is attributed to convergence-rate under stacking (the converged rho = 0 x stacking cell is unrun). The testbed, InertialBridge (IB), predicts 100 samples of 3D velocity per one-second IMU window in a single network evaluation; on RoNIN its paired tests do not detect an ATE difference from the window-level state of the art, and we do not claim equivalence. Its gain is output resolution: 100 estimates per evaluation versus 1, about 8.7 versus 840 MFLOPs per estimate at equal cost per second of data (0.87 vs. 0.84 GFLOPs), non-causal within a window. The structured kinematic loss and the backbone, not the interior bridge term, carry the accuracy effects we report; the residual dense-output gain is uncontrolled against reference differentiation noise.

---


### 572. [DTD-Amodal: Structure-and-Detail Dual-Teacher Distillation for Fast and High-Quality Amodal Completion](https://arxiv.org/abs/2612.34863)

**<font color=#1a73e8>作者：</font>** Chengjie Yi, Xinyang Li, Zhangyu Lai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Amodal completion aims to reconstruct plausible content for occluded regions. Although diffusion models exhibit strong generative ability, their application to amodal completion is limited by scarce ground-truth occlusion data and expensive iterative sampling. We propose DTD-Amodal, a novel Structure-and-Detail Dual-Teacher Distillation framework for fast and high-quality amodal completion. A structure-aware teacher provides structural completion guidance, while a detail-rich generative teacher enhances visual realism. Notably, the student distillation stage requires no paired amodal annotations and can leverage large-scale unlabeled web images. To coordinate the two teachers, we introduce Noise-Adaptive Teacher Routing, which routes supervision according to the diffusion noise level: the Structure Teacher guides high-noise stages for structural reasoning, while the Detail Teacher refines low-noise stages for texture fidelity. This design enables efficient 4-step inference while preserving structural consistency and photorealism. Extensive experiments show that our method improves structural accuracy and visual quality over strong baselines, generalizes qualitatively to unseen scenes, and supports flexible text-guided control.

---


### 573. [Reading Other Agents through a Self-Learned Forward Model: A Minimal Case of Submentalizing](https://arxiv.org/abs/2612.34864)

**<font color=#1a73e8>作者：</font>** Aditya Ratan Jannali, Peter Vickers  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An agent that models its own actions treats itself as a hidden cause of its data. Simulation theories of mindreading hold that the same model can be used to read others. We test how far this goes in a toy world with a hidden layout. We train two transformers on the outcomes of a single agent's interventions: a self-active one conditioned on its actions, and a self-passive one that never sees them. The self-active model learns the world's geometry and which entities its actions control. At inference, the models see only the effects of a second agent, an independent copy of the first, acting around a hidden goal location. The self-active model locates the goal almost as accurately as the true per-entity probabilities; the self-passive model stays at chance. A third, other-observing model, trained only on the second agent, needs about $1.6\times10^5$ labeled training transitions to match the self-active one, which used $2\times10^4$ unlabeled ones. The self-active model represents no beliefs or desires, only where the agent's own actions reach, and the goal enters only as a place where actions land. This is submentalizing in a minimal form (Heyes 2014). But the self-active model is slow to tell an agent from a non-agent with the same flip rates, needing about 16 times as many observations as a model of joint flips.

---


### 574. [When Should Models Adapt? Calibrated Point-wise Gains from the Flip Set](https://arxiv.org/abs/2612.34865)

**<font color=#1a73e8>作者：</font>** Linhe Zheng, Zhuolin Zhong, Ziyan Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Test-time adaptation (TTA) helps on average but often hurts: applied always, published TTA methods lower accuracy on up to 92% of corruption domains, and without target labels nobody can tell when. We study the deployment decision itself: should a label-free update be used on this batch, and on which points? An update changes predictions only on its flip set, where it disagrees with the deployed model; the flip set is observed, only how its flips split into corrections and errors is not. CAG-Nest learns this split from labelled shift domains, applies an update only to flips expected to be corrections, and calibrates the decision by conformal prediction over domains, so that, under exchangeability of calibration and deployment domains, it is worse than the deployed model on at most an $\alpha$ fraction of new domains, whatever the learned split. On CIFAR-10-C, CIFAR-100-C and ImageNet-C with ten TTA methods or nine learning rates, CAG-Nest keeps the harm rate at 0-7% and, on unseen corruption types, beats the best of nine label-free baselines by 1.5-4.9 points, and any single update chosen with the test labels or by an A/B test with 300 labels per domain. A simpler point-wise gain regressor performs within 0.2 points of CAG-Nest, suggesting that learning which flips to retain accounts for most of the improvement. With a ResNet-50 CAG-Nest stays below $\alpha$ on held-out natural shifts, and so it does on census data, with a ViT and on single-image and continual streams, but it fails when the labelled shifts are unlike the deployment shift, as for zero-shot CLIP on held-out groups; 98 of 108 pre-registered checks pass.

---


### 575. [How Can We Refine Corrupted Graphs without Erasing Anomalies? Intervention-Guided Co-Refinement under Joint Corruption](https://arxiv.org/abs/2612.34867)

**<font color=#1a73e8>作者：</font>** Xudong Liu, Zhao Qin, Shenghe Zheng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph anomaly detection often relies on discrepancies between nodes and their neighborhoods. When graph structure and node features are both corrupted, joint denoising can reinforce unreliable agreement between the two views and smooth away residuals that reveal anomalies. We propose EchoSafe, a dual-channel framework that refines representations for anomaly detection by separating neighborhood consensus from protected residuals. In each round, EchoSafe tests the evidence for refinement by temporarily removing low-credibility edges and masking the representation dimensions with the largest deviations from the neighborhood consensus. An anti-echo gate prevents fragile agreement from increasing edge credibility, and a residual selector retains node-specific deviations that persist under the interventions. Edge credibility is maintained across rounds, while feature credibility is recomputed in each round. Across six benchmarks, EchoSafe achieves the highest mean AUROC on four under independently generated structure and feature corruption and on five under coupled corruption.

---


### 576. [Assessing the Representation of Suicidal Ideation in Social Media Datasets Relative to Suicide Notes](https://arxiv.org/abs/2612.34868)

**<font color=#1a73e8>作者：</font>** Merve Kavut, Amina Dzafic, Ulya Bayram  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Clinical records are inaccessible due to legal restrictions, and genuine suicide notes are scarce, limiting the availability of verified suicidal expression data. Consequently, most Natural Language Processing (NLP) studies rely on widely accessible social media datasets containing expert annotations or heuristic labels. However, it remains unclear how expressions of suicidal ideation in these datasets relate to the ideation in genuine suicide notes. In this study, we address this gap by comparing manually annotated social media datasets in English and Turkish, as well as automatically labeled English datasets, directly against genuine suicide notes using a combination of linguistic and statistical analyses, classification models, and zero-shot embedding-based representations. Results show that expert-labeled social media data exhibit limited overlap with suicide notes across both languages while remaining distinguishable, whereas automatically labeled data diverge substantially from the notes in all analyses. These findings indicate that the annotation method critically shapes the signals learned by the computational models and that social media data capture different stages or forms of ideation than those in suicide notes. Overall, our findings emphasize the importance of careful dataset evaluation and caution against misinterpreting model performance in suicide risk detection research, given the shared objective: supporting global suicide prevention efforts.

---


### 577. [Marketing to Shopping Agents: When More Recommendations Lead to Fewer Authorised Orders](https://arxiv.org/abs/2612.34869)

**<font color=#1a73e8>作者：</font>** Mohammad Amin Abbasi, Farnaz Sadat Mirnezami  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Promoting one product to a shopping agent can cost a retailer sales across its range. An agent uses commercial information to compare offers and to establish whether a shopper's instructions permit a purchase. A cue that changes the preferred offer can displace an alternative whose terms were easier to verify. Conversely, evidence that resolves the last outstanding condition can enable a purchase without changing a single ranking. We integrate research on consideration, delegation and disclosure with studies of shopping agents, mapping seven commercial inputs to five decisions. Experiments document changes in selection. Few trace those changes through to authorised payment. We derive a condition for the reversal and show how a factorial experiment can estimate the value of verification for the shopping episodes in which a cue changes the winner. Six propositions explain how this value depends on the shopper's rule, the evidence already available, the agent's search behaviour and the possibility of asking for approval.

---


### 578. [Identity Leakage in Near-Infrared Eye Images for Driver Monitoring](https://arxiv.org/abs/2612.34888)

**<font color=#1a73e8>作者：</font>** Goran Oreški  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Driver-monitoring systems record near-infrared (NIR) images of the driver's eyes to detect eye closure and drowsiness, and such systems are becoming mandatory in new vehicles. We ask how much these eye crops reveal about who the driver is. On two NIR datasets, MRL Eye and LPW, we attack eye images with closed-set identification and open-set verification, separately for open and closed eyes, with and without glasses, across recordings, and at the resolutions eye-state models use. Within a session, a retrained attacker identifies 91.9% of MRL eye crops among 31 people (chance 3.2%), still 89.9% at $8\times8$ pixels, and closed eyes as well as open ones. Across recordings made at different places, it identifies 64.1% of LPW frames among 22 people (chance 4.5%), where acquisition statistics alone reach 10.9%. An eye-state classifier trained only for open/closed encodes the identity of people it never saw: its features identify them 88.2% of the time among groups of six or seven (chance 16.2%), and even its two-dimensional output does so 46.3% of the time. Downsampling, blurring and adding noise to the images cost eye-state accuracy, while a retrained attacker still identifies at least 78.2% of the defended images among 31 people, and adversarial identity removal keeps eye-state accuracy but only partly removes identity from the features. Eye crops used for driver monitoring should therefore be treated as biometric data; we release our evaluation protocol.

---


### 579. [Laminar Latent Diffusion](https://arxiv.org/abs/2612.34917)

**<font color=#1a73e8>作者：</font>** Ivan Oseledets  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mapping discrete sequences and sensory inputs into a smooth, learnable continuous latent space remains challenging: over-regularized embeddings collapse to noise, whereas unconstrained Gaussian-channel autoencoders exhibit cryptographic Gaussianity---matching a Gaussian marginal while hiding structure in high-frequency codes invisible to any denoiser. We introduce Laminar Latent Diffusion (LLD), a parameter-free variational framework grounded in an exact identity linking mutual information, denoising error, and stochastic change of measure. Jointly training an encoder-decoder with a continuous predictor cancels the channel capacity term identically and penalizes only what the predictor fails to denoise. With zero $\beta$-KL weights or anti-collapse heuristics, this single objective eliminates collapse and cryptographic encoding, straightening trajectories into smooth, laminar flows over a well-conditioned, linearly steerable manifold. Starting diffusion at a small positive log-SNR $s_{\min} > 0$ further yields variational power control: without normalization layers or hard power constraints, the encoder learns zero-mean latents whose power adapts to each task's entropy. At web scale on OpenWebText, few-step distilled LLD achieves strong perplexity and diversity at $25\times$ higher single-GPU throughput than autoregressive models and $5.7\times$ higher than full-sequence discrete diffusion; its frozen autoencoder also transfers zero-shot to an unseen web corpus. Across block size $B$ and modalities, the same exact ELBO unifies continuous-state autoregressive reasoning ($B=1$), block-causal diffusion ($1 < B < L$), bidirectional diffusion ($B=L$), joint text-image generation, and a preliminary AFHQ-128 experiment ($4.4\times$ lower FID than an equal-budget pixel DiT from scratch).

---


### 580. [UniBraD: A Unified Multimodal Multitask Framework for Non-invasive Brain Decoding](https://arxiv.org/abs/2612.34929)

**<font color=#1a73e8>作者：</font>** Yulin Zhou, Jintao Guo, Shumeng Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent progress in vision--language and generative models has substantially accelerated the development of non-invasive brain decoding. However, existing studies typically investigate hemodynamic signals measured by fMRI, EEG and MEG in isolation, leaving unified decoding across these fundamentally different neural modalities largely underexplored. Meanwhile, most multimodal approaches remain task-specific, relying on separate architectures, and optimization objectives for individual decoding tasks. Extending such systems to new output formats consequently requires substantial model redesign and retraining, limiting their scalability beyond a predefined set of tasks. General-purpose models for natural-image understanding and generation offer a promising solution by formulating heterogeneous decoding objectives within a unified framework, thereby supporting applications, such as stylized generation. To this end, we introduce UniBraD, a unified multimodal multitask framework for decoding fMRI, EEG, and MEG signals. To support unified training and evaluation, we further construct Neuro2K, which harmonizes public fMRI, EEG, and MEG recordings at the visual-concept level, covering 2,341 unique concepts from approximately 1,036.2 recording hours. UniBraD maps heterogeneous neural observations into shared brain tokens and decodes them with a general-purpose generative backbone. Conditioned on task instructions, the unified model supports brain-to-image retrieval, brain-to-text caption generation, brain-to-image reconstruction, and brain-guided image editing. Experiments on three public datasets, THINGS-fMRI, THINGS-EEG2, and THINGS-MEG, demonstrate that UniBraD consistently outperforms both modality-specific and unified baselines across neural modalities and decoding tasks by 14.25% in semantic retrieval. The code is available at this https URL .

---


### 581. [A Statistical Human-in-the-Loop Framework for Diagnosing and Addressing Performance Drift of Clinical AI Models](https://arxiv.org/abs/2612.34935)

**<font color=#1a73e8>作者：</font>** Marianna V. Elia, Harvineet Singh, Andrew M. Bishara 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Clinical artificial intelligence (AI) models can degrade when deployed in new settings. Retraining on deployment data may obscure the underlying causes of degradation and alter model behavior in unaffected patient subgroups. We evaluated a statistical human-in-the-loop (HITL) framework for diagnosing performance drift and guiding targeted corrections. The framework iterates through three steps: (1) applying a hierarchical hypothesis test to identify affected subgroups, shift types, and associated variables; (2) conducting expert-guided root-cause analysis through data auditing, workflow investigation, and chart review; and (3) implementing targeted corrective actions that preserve prior model behavior when possible. We evaluated the framework in two case studies: prospective silent deployment of a post-operative acute kidney injury (AKI) prediction model and cross-institutional transfer of SHIELD-RT, an acute care prediction model previously evaluated in a randomized trial. Statistical HITL was able to close the performance gap relative to the original validation benchmarks for both cases by identifying and correcting issues in data-processing and requiring only minimal model updating.

---


### 582. [HALBench: Evaluating Agents on a French Live Scholarly API](https://arxiv.org/abs/2612.34938)

**<font color=#1a73e8>作者：</font>** Estelle Zheng, Sébastien Warichet, Emmanuel Helbert 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Questions about research papers, such as how many conference papers a laboratory published in a period, need complete paper lists and exact numbers rather than a few relevant examples. We introduce HALBench, a benchmark of 263 French questions that agents answer by querying the live public API of HAL, France's national open archive. The questions ask for paper lists, count comparisons, and ratios; nine have no matching papers. For each question, a reference program queries HAL to collect the expected papers and compute the answer. Because HAL records keep changing, these programs can be rerun to update the answers, and their templates generate new questions. On the 254 questions with matching papers, five agents answer 50.4\% to 60.6\% correctly. They do well on paper lists but answer at most 33\% of comparisons and 15\% of ratios, and none solves any of the ten questions requiring more than 150 papers. Most wrong paper lists contain extra papers, which mainly enter through follow-up searches and loosely matched venues. A human reviewer judged 11 of 12 sampled questions feasible, including questions every agent missed. HALBench thus tests whether agents give complete and correct answers, not just relevant ones.

---


### 583. [Provably Fair Disappointment: You Still Didn't Win, but Now You Can Verify It](https://arxiv.org/abs/2612.34951)

**<font color=#1a73e8>作者：</font>** Iyán Méndez Veiga  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Every year on the 22nd of December, the Spanish Christmas Lottery gives away thousands of million of euros in prizes among the holders of 1807 winning numbers. Although the ceremony is public, broadcast live and supervised by officials, no one watching it can verify a posteriori that the winning numbers were drawn uniformly at random. Worse still, no one can rule out that somebody knew some of them in advance. We analyze the complete lists of winning numbers from 2011 to 2025 and find them compatible with an ideal uniform draw. However, we argue that statistical compatibility is not evidence of fairness. A perfectly predictable draw would pass the same statistical tests. We then formalize what it means for a lottery draw to be uniform, unpredictable and publicly verifiable, and propose a protocol that meets these requirements by combining two independent sources of randomness: the public randomness beacon produced by the drand quicknet network of the League of Entropy, and fresh randomness produced on site by a quantum random number generator, committed to before the beacon round is released. Anyone who knows which commitment was shown during the live broadcast can verify the outcome of the draw from a short public transcript. The draw remains uniform and unpredictable as long as at least one of the two sources is honest, and more than two thirds of a small group of independent custodians, who prevent the operator from aborting the draw, are honest too. In particular, an adversary who fully compromises the drand network learns nothing about the winning numbers, which greatly reduces the incentive to attack, bribe or take down the randomness beacon. We conclude with a discussion of the limitations of the protocol and open problems, most notably the migration to a post-quantum randomness beacon.

---


### 584. [longanon: Statistical Analysis of Disclosure-Controlled Longitudinal Data Releases in R](https://arxiv.org/abs/2612.34965)

**<font color=#1a73e8>作者：</font>** Marko Miletic, Murat Sariyar  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Coarsening dates in a longitudinal data release can reduce the information available for matching records while also changing which analyses the file supports. The R package \pkg{longanon} constructs candidate releases, counts compatible histories under specified matching assumptions, and computes statistics or bounds from the resulting files. We study how two outcomes. In 948 retail account histories, thirty-day intervals determine six of eight timing and order statistics withheld from construction. A probe using two known timed events gives no unique matches among 785 eligible accounts. Adding the exact invoice count gives 46. In simulated activity histories, we ask whether more than 55\% of units have at least three time units of overlap between two activities in a fixed window. Grouping on overlap, lag and endpoints establishes this in 15 of 16 cohorts with switching timing regimes. Grouping on endpoints establishes it in 10. With continuously varying timing, the corresponding counts are one and zero. Both groupings meet the same audited limits, while candidate sets still differ across units. These examples show how to choose released fields for a specific analysis and check what those fields disclose under the matching assumptions.

---


### 585. [Rashomon Recall: What Makes a Memory System Win, Architecture or Benchmark?](https://arxiv.org/abs/2612.34986)

**<font color=#1a73e8>作者：</font>** Deepesh Sonar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The same conversational memory, unchanged, wins on one benchmark and loses on another. With a 2,000-token memory, plain vector search with dates is 11.1 points ahead of ICE, a memory we built, on LongMemEval, and ICE is 17.4 points ahead on six people's real chat histories; counting only the evidence each memory puts in the prompt, with no answering model and no judge, the sign flips the same way. We ask what makes a memory system win, its architecture or the benchmark, by taking one memory apart and one test apart: ICE has a switch for every part, and LSREP replays a conversation through a memory and asks each question again as the history grows, against keys that change when a fact does. Across 19 histories, three public benchmarks, five memories and two answering-and-judging set-ups, in a pre-registered study with every revision dated, we find that (i) the sign is set mostly by whose words a question asks about: on the user's words ICE and vector search cannot be told apart, on the assistant's ICE leads by 18.5 accuracy points, because a search over single messages finds the short question and not the long reply, and tests differ widely in how often they ask about replies; (ii) who wins depends on the test, and the order of other memories moves too; (iii) on long real chats at a 2,000-token budget one part carries ICE's lead, a reranker, and nothing ICE adds beyond two searches and a reranker was shown to change accuracy; and (iv) a wrong answer has three causes, not found, not kept, or misread, which one score adds up. We release the harness, the synthetic suite and the means to rebuild the six public histories.

---


### 586. [DUET: Separating Predictive Error and Observation Support in Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.34987)

**<font color=#1a73e8>作者：</font>** Annamalai Lakshmanan, Wojciech Samek, Olaf Hellwich  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic Gaussian Splatting reconstructs time-varying scenes efficiently, but its renders do not indicate where predictions are likely to be inaccurate or where the training observations provide insufficient evidence. To study when the two failure modes separate and when they should be combined, we introduce DUET, a framework that attaches two post-hoc outputs to a frozen dynamic Gaussian reconstruction. One score estimates predictive error from model-derived uncertainty signals, and the other score measures observation support from training-view evidence. We evaluate each output against its corresponding task to understand whether predicting rendering error also reveals insufficient observation support. Across three backbones on DyCheck, the two signals capture different failure modes. The predictive error score is strong for ranking rendering error but weak in identifying lack of support, while the support score reaches $0.85$--$0.91$ AUROC against image-derived covisibility labels. The two signals become more aligned only under extremely sparse single-camera capture. At matched predicted error, newly acquired frames reduce L1 error by $17.7\times10^{-3}$ more in low-support regions than in well-supported ones, relative to a refinement-only control. On N3DV with five training cameras, predictive error scores approach random for detecting limited-redundancy regions, while the support score remains strong. We therefore recommend reporting the two separately and combining them for decisions that need both.

---


### 587. [Imprint Learning for Few-Step Generative Modeling](https://arxiv.org/abs/2612.35006)

**<font color=#1a73e8>作者：</font>** Ray Zhang, Weirui Ye  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive image creation demands fast generative models that produce diverse images faithful to user prompts. Compressing a multi-step teacher generator into a few-step student accelerates sampling, but often sacrifices output diversity or realism. We show that a student's diversity and compositional accuracy track those of its teacher-generated targets, enabling effective per-prompt target selection, which unlocks much larger gains when the matching loss preserves those targets. We therefore introduce Imprint Learning, a post-training framework that pairs target selection with an attraction field designed to preserve the selected targets' properties when matching completed student samples in the teacher's feature space. This method separates layout learning from refinement of the student's own generations, requiring no reference images or external rewards. At 512x512 resolution, our 4-step SD3.5-Medium student achieves the lowest FID and highest diversity among the evaluated few-step baselines, including those trained with real images or rewards. Imprint Learning matches or exceeds its teacher targets in FID, diversity, and GenEval at 5.2x lower inference latency. Our method provides a scalable objective for training fast generators of diverse, high-quality images.

---


### 588. [Analyzing and Stabilizing Classifier Score Distillation for Text-to-Image Synthesis](https://arxiv.org/abs/2612.35009)

**<font color=#1a73e8>作者：</font>** Liangyu Yuan, Dongyang Liu, Zheng Xiong  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Distribution Matching Distillation (DMD) accelerates diffusion and flow-matching models by compressing their iterative sampling process into a few steps. Recent work shows that its gradient can be decomposed into a DM term and a CFG-augmentation (CA) term, with CA providing a particularly strong distillation signal in text-to-image generation. Yet why CA is effective, and what constraints are needed to stabilize it, remain underexplored. To analyze its effectiveness, we first conduct synthetic experiments illustrating that finer condition groupings yield more discriminative classifier-score directions. We then probe the corresponding score-space mechanism in text-to-image models through interpolation, where retaining more fine-condition score information prolongs the effective distillation phase. These findings further support repositioning classifier score as the central distillation signal, motivating a reconsideration of stabilization within the classifier score distillation (CSD) framework. Within this framing, we ask whether sustaining CA necessarily requires online estimation of the evolving student distribution. We compare distribution matching, including fake and student side tracking strategies, with transition anchoring, which instead constrains student transitions using frozen teacher dynamics without maintaining an online fake-score model. We further equip transition-anchoring variants with a final-step perceptual loss to alleviate CA-induced oversaturation and local-detail degradation. Empirical analysis across SD3.5-M/L and FLUX.2-Klein-4B/9B demonstrates that both families improve training stability, while revealing trade-offs among preference-oriented quality, teacher agreement, and computational cost. Code: this https URL.

---


### 589. [Improved Regret Bounds for Stochastic Contextual Bandits with General Constraints](https://arxiv.org/abs/2612.35010)

**<font color=#1a73e8>作者：</font>** Ahmed Ben Yahmed  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We consider the contextual bandit problem with general constraints, in which the learner sequentially observes contexts and seeks to maximize cumulative reward subject to a broad class of feasibility requirements. We operate under a general realizability assumption, positing that the expected reward and cost functions belong to rich function classes. Prevailing approaches predominantly employ primal--dual methods, which generally yield $\tilde{\mathcal{O}}(\sqrt{T})$ bounds on both regret and cumulative constraint violation. By contrast, we develop a purely primal framework that exploits online regression oracles to estimate the reward and cost functions, and proceeds by sequentially solving approximations of the offline benchmark problem. We establish that the proposed algorithm attains logarithmic instance-dependent regret while simultaneously preserving $\tilde{\mathcal{O}}(\sqrt{T})$ guarantees on constraint violation. These results hinge on a refined analysis of the offline benchmark structure.

---


### 590. [aviary: A Modular Framework for ML Inference on Geospatial Data](https://arxiv.org/abs/2612.35014)

**<font color=#1a73e8>作者：</font>** Marius Maryniak, Alexander Roß, Tim Barz-Cech 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Geospatial data has become increasingly available, while advances in Machine Learning (ML) have substantially improved the ability to derive meaningful insights from such data. However, the operationalization of geospatial ML models remains inefficient and fragmented. It often relies on redundant application-specific implementations that address data access, model execution, and other geospatial and ML-related processing steps without standardized and reusable abstractions.
To address these challenges, we propose aviary, a modular framework for geospatial ML inference. Aviary provides domain-specific abstractions consisting of core types that represent geospatial data, reusable components that operate on these core types, and configurable pipelines that orchestrate the execution of these components. The framework is agnostic to specific tasks, modalities, and ML backends. It includes commonly required functionality such as reading and writing raster and vector data as well as ML-related pre- and postprocessing. Furthermore, it supports the integration of custom functionality through extensibility mechanisms. Both programmatic and non-programmatic interaction are supported through a high-level Python Application Programming Interface (API) and a configuration-driven Command-Line Interface (CLI), respectively. Four application scenarios illustrate the applicability of the framework. Aviary is open source and available on GitHub: this https URL .

---


### 591. [A Unified Perspective on Cooperative Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2612.35016)

**<font color=#1a73e8>作者：</font>** Zhiyuan Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Cooperative multi-agent reinforcement learning has produced a wide variety of objectives, value factorizations, and update schedules for coordinating decentralized agents. In this work, we show that a single policy-projection equation unifies many of these seemingly distinct methods. Specifically, each algorithm minimizes an expected $\alpha$-divergence between two conditional action distributions: a centralized target policy conditioned on global state information, and a restricted team policy conditioned on each agent's available information. Under this formulation, policy gradients, value decomposition, sequential updates, autoregressive policies, and optimistic learning all arise as closed-form instances of the same projection problem. Expressing these families in one equation separates their core design choices, such as divergence order, teammate reference, and conditioning structure, so techniques from one family transfer naturally to another. Beyond connecting over 25 representative methods, the closed-form solution clarifies when sequential updates outperform simultaneous ones and shows how coordination difficulty scales with team size. It also yields a simple two-stage projection that applies optimism to uncertain teammates while taking an ordinary expectation over environment randomness.

---


### 592. [Decentralized Free-Support Wasserstein Barycenter](https://arxiv.org/abs/2612.35021)

**<font color=#1a73e8>作者：</font>** Xinbao Qiao, Bokai Hou, Peihua Mai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the decentralized computation of free-support Wasserstein barycenters (WBs) over arbitrary connected undirected graphs. Existing decentralized WB methods typically prescribe a shared support and optimize only its associated weights. Although this formulation leads to a tractable convex consensus problem, it prevents the WB support from adapting to the geometry of the input measures. We instead propose a decentralized free-support WB solver that learns continuously movable locations. We establish theoretical guarantees under two distinct aggregation schemes: under fully connected aggregation, we prove monotone MM descent and a best-iterate Clarke-stationarity guarantee; under gossip-based aggregation, we characterize two regimes: using a fixed gossip depth yields topology-dependent bounds on disagreement and the network-average update, whereas increasing gossip sufficiently over rounds ensures that disagreement vanishes and every accumulation point of the exact-transport iterates is Clarke stationary. To our knowledge, this is the first fully decentralized framework for $p$-WB computation for arbitrary finite $p \geq 1$ with continuously movable support locations. Experiments on synthetic measures, image distributions, and 3D point clouds show that learning movable supports improves both barycenter quality and resource efficiency. Compared with representative fixed-support decentralized solvers, our method achieves lower WB objectives and better geometric fidelity while reducing computation and communication by up to three orders of magnitude. The resulting WBs also provide effective nominal distributions for cooperative data-driven distributionally robust optimization (DRO), achieving the lowest validation loss among the decentralized-DRO baselines.

---


### 593. [MindShape: Superquadric-Constrained High-Fidelity 3D Reconstruction from fMRI](https://arxiv.org/abs/2612.35022)

**<font color=#1a73e8>作者：</font>** Xiaoquan Shen, Ming Li, Jianxiong Gao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent advances in neural decoding have enabled the reconstruction of 3D visual content from functional magnetic resonance imaging (fMRI) signals, opening a route toward brain-conditioned 3D generation. Nevertheless, existing approaches largely rely on semantic or multi-view priors without explicitly modeling 3D geometric constraints, often leading to structural distortions and degraded geometric fidelity. To address this limitation, we propose MindShape, a geometry-aware neural decoding framework for fMRI-conditioned 3D reconstruction. Unlike previous methods, MindShape decodes superquadric geometry as an explicit, low-dimensional structural constraint and jointly conditions the 3D generation process on both geometric primitives and semantic descriptions, enabling semantically consistent and geometrically faithful reconstructions. Experiments show that MindShape improves reconstruction quality in terms of geometric consistency and semantic fidelity over existing baselines. These results suggest that explicit geometric primitives provide an effective structured interface between noisy neural measurements and controllable 3D generation.

---


### 594. [Mixture of Components (MoC): Composable Models and Efficient Serving for Long-Horizon Physical AI Inference](https://arxiv.org/abs/2612.35034)

**<font color=#1a73e8>作者：</font>** Siddhant Ray, Ganesh Ananthanarayanan, Xenofon Foukas 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physical AI applications increasingly rely on fleets of robots executing long-horizon tasks, which contain individual milestones with different computational requirements. Serving these tasks using a single generalist model is inefficient as expensive models waste compute on simpler milestones, while lightweight models compromise reliability on harder ones. While milestone-specific models can improve the tradeoff between inference latency and task success, serving them independently incurs redundant model weight storage, fragmented batching, and costly model switching delays. We present Mixture of Components (MoC), a new, modular model architecture for physical AI, that enables component sharing and specialization within a unified model. We instantiate our MoC with a shared backbone and heterogeneous, specialized action heads, with an inbuilt routing layer to select heads matching milestone requirements. This preserves specialization, enables shared-backbone batching, and reduces memory and model switching overheads. To serve MoC under limited GPU memory deployments, we develop MoC-Serve, which employs an affinity-aware component management policy to anticipate future requirements and manage GPU residency. Its scheduler combines estimated milestone execution times, component usage, and loading delays to jointly schedule tasks with component management for inference. Across a range of real and simulator long-horizon robotic workloads, MoC and MoC-Serve improve successful task completion rates by 1.38 - 3.39x and reduce task completion latency by 1.26 - 3.33x compared to existing model-serving baselines.

---


### 595. [Risk Control Across Routing and Specialist Models in Medical AI](https://arxiv.org/abs/2612.35058)

**<font color=#1a73e8>作者：</font>** Zhiyuan Wang, Binyu Tan, Yu Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Medical imaging workflows must select the right diagnostic pathway and decide which predictions to retain or refer for human review. Testing only correctly routed cases can miss the risk of accepting a plausible answer to the wrong task. Our two-stage framework links these decisions, calibrating specialist acceptance on router-assigned cases and counting accepted misroutes as errors. Retrospective, patient-disjoint, source-capped evaluation covered ten study-defined pathways from ten public imaging datasets across five modality groups. At exploratory routing and specialist accepted-error targets of 1% and 20%, accepted-case error was 17.0%, model coverage 79.7% and modeled referral 20.3%. Compared with routed specialist-only rejection, accepted wrong-route contamination fell from 3.00% to 0.49%, with coverage 1.3 percentage points lower. Here we provide a foundation for predeployment evaluation of which decisions to retain under explicit risk criteria and whether unnecessary human review could be reduced.

---


### 596. [CPTFNet: Category-Prototype Guided Attention and Task-Feedback Correction Network for HSI-LiDAR Classification](https://arxiv.org/abs/2612.35077)

**<font color=#1a73e8>作者：</font>** Qiya Song, Huiyun Liu, Shutao Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Although hyperspectral image (HSI) and Light Detection and Ranging (LiDAR) data capture complementary spectral and structural information, jointly classifying these two modalities remains challenging. Existing HSI-LiDAR fusion methods, however, primarily rely on feature- or token-level interactions, with limited use of category-associated semantic prototypes to guide cross-modal attention. Moreover, classification predictions are seldom fed back to correct misclassified fused representations using task-level prototypes. To address these limitations, we propose the Category-Prototype Guided Attention and Task-Feedback Correction Network (CPTFNet). The Category-Prototype Guided Attention (CPGA) module constructs modality-aware category-associated semantic prototypes, stabilizes them with a momentum-based memory, and uses them as semantic anchors to enhance HSI features through cross-modal attention. The Task-Feedback Correction (TFC) module integrates HSI and CPGA features through joint-gated fusion. It uses preliminary predictions to identify misclassified training samples. Their fused features are then adaptively corrected toward target-class prototypes based on prototype distortion and prediction confidence. Correctly classified samples update the task-level prototypes during training, and the explicit correction branch is disabled during inference. Experiments on three public HSI-LiDAR datasets demonstrate the effectiveness of CPTFNet.

---


### 597. [VetDINOv3: Specialising on Vet Data to Generalise To Human Radiographs](https://arxiv.org/abs/2612.35079)

**<font color=#1a73e8>作者：</font>** Nicole McNally, Xiaoli Qiao, Tim Elsner 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in (medical) computer vision have largely been driven by increasing computational resources, foregoing explicit inductive biases. Explicit inductive data-aware biases and regularisation are now often left to data-scarce regimes. In specialised domains such as veterinary radiology, however, where tens of millions of images are available despite limited domain diversity, neither strategy alone may be optimal. In this work, we combine both paradigms, and show the effectiveness of using the generalist, domain-agnostic, and mostly bias-free pre-training paradigm of DINO, followed by a domain-specific adaptation. For this, we introduce additional data-specific biases and regularisation that help our model to move from pixels towards semantics in veterinary radiology tasks. This specialisation encourages our model to develop a stronger anatomical understanding, leading away from pixels and to a more semantic features. Our resulting model outperforms both existing domain-specific approaches and generalists across downstream tasks. Initially counter-intuitive, our stronger guidance and data biases obtained through specialisation on our data, produce a model that even outperforms specialised human radiograph approaches despite never seeing human radiographs. These findings show that general-purpose scaling principles and carefully designed domain-specific inductive biases are complementary rather than competing strategies.

---


### 598. [GazeLIFT: Gaze-Guided Few-Shot Adaptation for Medical Image Segmentation](https://arxiv.org/abs/2612.35097)

**<font color=#1a73e8>作者：</font>** Mohammed Oussama Benyahia, Marouane Tliba, Mohamed Amine Kerkouri 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Expert gaze guides target localization but does not delineate boundaries, particularly in low-contrast medical images. Training-free feature refinement does not learn task-specific transformations of pretrained representations. We propose GazeLIFT, a gaze-guided, parameter-efficient adaptation framework that combines semantic conditioning with wavelet-based image-detail fusion. Expert fixations guide foreground--background feature contrast across multiple depths of a frozen DINOv3 encoder, while a learnable lifting-wavelet transform followed by fixed average pooling provides complementary spatial detail during decoding. Experiments on Kvasir-SEG and NCI-ISBI show that GazeLIFT outperforms the existing state-of-the-art methods achieving 93.35% and 89.24% mean Dice, respectively, with only 0.82 million trainable parameters, excluding the frozen encoder. Notably, in the few-shot setting, GazeLIFT achieves mean Dice scores of 83.16% and 80.85% using only nine training masks on Kvasir-SEG and six on NCI-ISBI, respectively, demonstrating its effectiveness under extremely limited training annotations. Code, implementation and Demo are available at on Hugging Face this https URL

---


### 599. [CodecSplat: Exploiting Video-Coding References for Online Dynamic Gaussian Splatting](https://arxiv.org/abs/2612.35100)

**<font color=#1a73e8>作者：</font>** Hao Feng, Jingyu Hu, Ka-Hei Hui 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online dynamic scene reconstruction updates a 3D Gaussian scene frame by frame from multi-view videos under a tight per-frame time budget. At each frame, it must decide which Gaussians to update, how existing Gaussians move, and how new Gaussians are initialized. We observe that video codecs already answer these questions in 2D: when compressing a frame, a codec records which blocks cannot be predicted from earlier frames, where each block moved from, and which earlier content it refers to. Since multi-view videos are usually transmitted in compressed form, this information is available at decoding time with almost no extra computation. We present CodecSplat, which turns these codec records into 3D Gaussian updates through three contributions: (1) codec-evidence-driven update allocation, which uses prediction errors and coding modes to select Gaussians in regions that earlier frames cannot explain; (2) multi-view verified motion initialization, which combines per-view codec motion vectors into reliable 3D Gaussian displacements and rejects geometrically inconsistent views; and (3) codec reference-aware densification, which follows codec references to earlier Gaussians and initializes new Gaussians from their moved positions. Experiments on N3DV and Meet Room show that CodecSplat achieves state-of-the-art rendering quality with faster per-frame updates, without relying on optical-flow networks.

---


### 600. [Beyond the Cover: Motion Alignment Meets Reference-Guided Refinement for Live Photo Enhancement](https://arxiv.org/abs/2612.35101)

**<font color=#1a73e8>作者：</font>** Wenrui Li, Zitong Hu, Boyun Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A Live Photo captures both a high-quality cover photo and a short video clip, preserving fleeting moments and allowing users to select their preferred frame as the cover. However, real-time processing constraints and compression often degrade the spatial details and color quality of video frames. Restoring a reselected frame as a high-quality cover therefore requires both texture reconstruction and photometric enhancement. This task faces two major challenges. First, inter-frame motion and spatial discrepancies between the reference image and target frame hinder the effective aggregation of complementary details. Second, photometric differences between the original cover and target frame complicate intensity adjustment and color correction. To address these challenges, we propose a Motion-aware Reference Refinement Network (LiveMoRe) for Live Photo enhancement. Specifically, a multi-scale temporal alignment and fusion module aligns neighboring frames through coarse-to-fine motion estimation and deformable sampling. A reference texture aggregation module refines local correspondences for detail transfer, followed by HVI-based dual-branch modulation for intensity and color correction. Furthermore, we construct LiveSpectrum-1.6K, a real-world Live Photo dataset comprising 1,605 Live Photos captured across multiple smartphone models, diverse scenes, camera and object motions, and varying lighting conditions from daytime to nighttime. Extensive comparisons with existing super-resolution methods demonstrate the effectiveness of LiveMoRe in restoring high-quality cover frames under real-world capture conditions. Code is available at this https URL.

---


> [!TIP]
> 当前位于：**551-600**（第 12/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | **551-600** | [601-650](./part-13.md) | [651-655](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
