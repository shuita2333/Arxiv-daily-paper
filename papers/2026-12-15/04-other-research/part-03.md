# 📦 其他研究 | 2026年12月15日

> 本类共 **286** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-286](./part-06.md)

---

### 101. [Rethinking Secure Patient Discovery: Matching Federation with Fine-Grained Consent](https://arxiv.org/abs/2612.17936)

**<font color=#1a73e8>作者：</font>** Johannes Lohmöller, Klaus Wehrle, Jan Pennekamp  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Electronic Health Records (EHRs) drive clinical care and medical research, yet hospitals, clinics, and research institutions routinely pool their records into central registries operated by a single party. Such centralization enlarges the attack surface, concentrates trust in the operator, and offers limited protection against misbehavior. Decentralized alternatives mitigate these risks but lack dynamic, fine-grained consent, and their multi-party protocols resist adaptation to this need. We present FeCaD, a deployable architecture that couples decentralized patient discovery through homomorphic encryption with dynamic, per-record consent enforcement. FeCaD allows researchers to submit encrypted predicates over distributed cohorts and to obtain encrypted indicator vectors of matching records without exposing sensitive attributes during processing. Distinctively, a per-query cryptographic consent token authorizes query classes against attribute subsets, replacing enrollment-time policies with cryptographic enforcement at evaluation time. We evaluate our open-source prototype across three representative cohorts, a clinical workload (MIMIC-IV), a domain-specific nuclear-medicine cohort, and a hospital-discharge benchmark (HCUP NIS), and find that consent-bound equality queries over 10,000 records complete on a single provider in 36s. A hundred-provider federation returns within 14min, placing biobank-scale discovery in the order of minutes.

---


### 102. [Beyond Payment Checks: A Security Analysis of Fund Recovery in x402](https://arxiv.org/abs/2612.17937)

**<font color=#1a73e8>作者：</font>** Jianyi Zhang, Jinxu Shi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> x402 lets software agents pay for web resources with on-chain transfers, but its guarantees end at settlement. Refunds, unused-balance returns, and merchant settlements depend on add-on recovery mechanisms that release held funds or require merchant or operator liquidity after disbursement. We model each recovery obligation by its amount, beneficiary, and funding source, and separately test whether the beneficiary was paid, whether a permitted path can pay it, and whether evidence verifies payment. Using documentation, source code, paired adverse and control executions, and paid interactions with live x402 services, we analyze 28 implementation and service paths across nine mechanism families. We identify four ways payment-level checks succeed while recovery fails or cannot be verified: (i) Beneficiary binding: a valid, replay-protected refund signature pays its submitter, then locks the buyer out, violating the prototype's documented rule. (ii) Reserve protection: after an authorized withdrawal, whole-claim refunds leave a buyer unpaid even when the pool's shortfall is smaller than the claim. (iii) Path preservation: captured refunds remain bound to a failing plugin, and a Solana program sends an unspent deposit to the treasury after the payer's token account is closed. (iv) Attribution: status and API responses misreport fund movement, and a finalized live-service transfer cannot be tied to the approved refund obligation. Recipient-bound claims, surplus-only withdrawals, and recreating accounts before distribution prevent or restore several of these outcomes. We derive four design requirements from these findings.

---


### 103. [Look Again: Interactive Gaussian Scene Segmentation with Agent-Guided Correction](https://arxiv.org/abs/2612.17945)

**<font color=#1a73e8>作者：</font>** Wentao Sun, Yiping Chen, Jingxiang Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Selecting an object in a 3D Gaussian scene requires both a consistent set of primitives and dense masks in every registered image, and correcting that selection requires inspecting the scene from many viewpoints. We present Look Again, an interactive Gaussian segmentation framework in which a learned segmentor and a visual agent operate on one shared primitive target. Frozen DINOv3 descriptors are lifted onto Gaussians and processed by a point transformer with signed click attention. The predicted primitive probabilities are projected into each view and refined by an RGB decoder, so every correction updates the 3D target first and its image masks second. Full-region image supervision and correspondence-restricted consistency train both outputs jointly, and independent class vocabularies extend the same architecture to automatic semantic segmentation. A multimodal agent then reuses the trained network as a tool: it inspects registered views, places clicks grounded to exact Gaussian owners, and decides when to stop, without ground-truth feedback or retraining. The segmentor achieves the highest 3D and 2D instance mIoU among the compared methods on indoor and aerial benchmarks, and the highest 3D IoU on all three semantic benchmarks. From an identical one-click initialization on 78 targets, the agent improves Residence scene-mean 3D and image IoU by 5.07 and 4.94 points, including in views it never observes, while gains on Desktop are smaller.

---


### 104. [Blind One-to-Any Image Restoration via a Degradation-Aligned Feature Frame](https://arxiv.org/abs/2612.17964)

**<font color=#1a73e8>作者：</font>** Jinook Lee, Hong-Goo Kang, Moon Gi Kang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Blind all-in-one image restoration (IR) identifies and removes the present degradations within the network, whereas non-blind all-in-one IR relies on external degradation priors supplied via textual prompts processed by a text encoder or predictions from an auxiliary classifier. In practice, however, users often want only a subset of degradations removed, specifying what to remove rather than what the image contains. For example, a pipeline set to remove noise while keeping rain must also handle scenes without rain or noise. We formalize this setting as blind one-to-any IR, which neither framework supports: blind methods lack request-level control, while non-blind methods must be told which degradations are present. To bridge this gap, we inspect pretrained blind networks and observe that shallow encoder features passed via skip connections already separate each degradation linearly, though along arbitrary trained directions. We therefore propose a degradation-aligned feature frame that fixes one orthogonal block per degradation type in these skip-connection features, so a request removes its target degradations by projection without a text encoder, classifier, or added parameters. We enforce this alignment with two losses that route each degradation into its block while keeping clean content outside the frame, and train across all degradation subsets. Consequently, one network executes all $2^K$ requests over $K$ degradation types in a single forward pass each, including requests for absent degradations. Our method achieves superior performance in both the one-to-any and all-in-one settings.

---


### 105. [DILUT: Difference-Indexed Look-Up Tables for Efficient Image Restoration](https://arxiv.org/abs/2612.17971)

**<font color=#1a73e8>作者：</font>** Jongwon Ko, Jinook Lee, Moon Gi Kang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Look-up table (LUT) methods enable fast image restoration on edge devices, since each precomputed output is retrieved by indexing with the input values. Multidimensional (N-D) LUTs index each entry by N input values together and hold their interaction, but their storage grows exponentially with N. Later methods separate them into 1-D LUTs, each indexed by a single input value, so the storage grows linearly but the interaction between inputs arises only from stacked layers. To take the best of both structures, we propose Difference-Indexed Look-Up Tables (DILUT), a 1-D LUT network that holds this interaction within each block, as 2-D LUTs do. We first show that learned 2-D LUTs, which substantially improve accuracy over 1-D LUTs, are almost entirely expressed by 1-D LUTs of the two input values, their difference, and their sum, with the difference as the key. Our difference-indexed (DI) block sums the 1-D LUTs of the two input values and their difference for the best trade-off between expressiveness and cost, and accumulates its LUT outputs in a halving adder tree that compensates for most of the added inference time. Sensitivity-weighted knot removal (SKR) then stores each LUT as a few knots selected by the sensitivity of the network output, reducing the storage of DILUT-S5 by 6.5x. Across super-resolution, denoising, and JPEG deblocking, DILUT is more accurate than prior 1-D LUT methods with smaller storage at comparable or shorter inference time.

---


### 106. [Learning to Revise When Updates Arrive Mid-Reasoning](https://arxiv.org/abs/2612.17973)

**<font color=#1a73e8>作者：</font>** Kaiwen Zhong, Yuchen Gao, Yilun Hua  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Users often update the details of a request while a model is in the middle of producing a reasoning trace to solve it. An update can invalidate parts of the reasoning the model has already done, requiring it to reflect what has changed while preserving what remains correct. Recent work shows that such interruptions and request updates substantially degrade model performance, even though the model can solve the updated request if it is given upfront. We extend the prior work's evaluation with new protocols for in-depth analysis and present a method to improve this ability through training. Our training uses an automated pipeline to synthesize training data, where a model needs to revise the parts of its reasoning invalidated by information updates while preserving the useful content of the reasoning. We then design reinforcement learning rewards to separately credit such revision and preservation. Our training brings significant and generalizable improvement to the model's robustness to updates, with accuracy gains of 4.1-8.6 percentage points on new datasets outside of the training domain.

---


### 107. [A Conditional Diffusion-based Model with Adaptive Transformation Fields for Probabilistic Forecasting](https://arxiv.org/abs/2612.17974)

**<font color=#1a73e8>作者：</font>** Jiawei Guo, Meng Zhao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Probabilistic forecasting of spatial fields and temporal trajectories requires modeling not only marginal predictive distributions but also the cross-dimensional dependence among outcomes. However, existing forecasting models often provide limited flexibility in combining information across these dimensions, making it difficult to explicitly characterize their interactions. To address this challenge, we propose Adaptive Transformation Fields (ATF), which integrates input-dependent transformations into conditional diffusion models for probabilistic forecasting. ATF supports additive aggregation of individual corrections and their compositional integration through residual transformations, enabling the representation of higher-order interactions. The proposed framework is evaluated through two real-world case studies: weather forecasting on the ERA5 dataset and traffic forecasting on the METR-LA dataset. Benchmark results show that ATF improves marginal and joint probabilistic forecasting scores over conventional diffusion baselines in both applications, highlighting the value of adaptive transformations for structured probabilistic forecasting.

---


### 108. [Refocus-Consistent Watermarking for Light-Field Images via DC-QIM Embedding in the Sub-Aperture Image Domain](https://arxiv.org/abs/2612.17980)

**<font color=#1a73e8>作者：</font>** Vishakha Bhandari, Siba Sundar Panda, Khushi Dixit 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Light-field cameras capture both spatial and angular information, allowing images to be refocused and new views to be synthesized after acquisition. However, protecting the ownership of light-field content is challenging because watermarks must remain detectable in 2D renderings produced at different focal depths, even without access to the original multi-view data. This paper presents a refocus-consistent watermarking framework for light-field images based on the property that the DC coefficient of a spatial block is preserved under the shift-and-sum refocusing operation. The method embeds a binary watermark into the luminance DC coefficients of each Sub-Aperture Image (SAI) using Quantization Index Modulation (QIM). This allows the watermark to be recovered from refocused images across different focal depths. Block selection is guided by a joint criterion that considers cross-view consistency and DC stability during refocusing. BCH error correction coding and key-based bit scrambling are used to improve extraction reliability and protect the watermark payload. The framework also supports optional lossless recovery of the original light-field data using stored side information. Experiments on the standard light-field bicycle dataset, comprising a 9 by 9 angular grid with a spatial resolution of 512 by 512 pixels, achieve a PSNR of 40.27 dB and an SSIM of 0.9924. Perfect watermark extraction is obtained from both the original light-field data and an off-grid refocused rendering under attack-free conditions, with a bit correct rate of 1.0 and a bit error rate of 0. The method also maintains watermark robustness under JPEG compression with quality factors of 70 or higher, moderate scaling, and mild noise. Lossless recovery is verified through SHA-256 hash matching against the colour-space round-trip baseline.

---


### 109. [PACE: Progressive Arbitration of Clicks with Evidence for Training-Free GUI Grounding](https://arxiv.org/abs/2612.17984)

**<font color=#1a73e8>作者：</font>** Yi Zou, Shun Zou, Jinming Yao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> GUI grounding on professional desktop interfaces remains challenging because actionable elements are often small and densely packed, while their visual details are easily lost under a limited visual-token budget. Test-time zooming can improve local resolution, but it may also exclude the target, discard useful layout context, or amplify an initial localization error. We therefore propose Progressive Arbitration of Clicks with Evidence (PACE), a training-free framework for GUI grounding. PACE first uses Canvas Guideposts to highlight instruction-relevant regions on the intact screenshot, and then applies Winner-Stays Refinement to compare the current click with a new prediction from a zoomed-in view before deciding whether to update it. Across twelve general-purpose and GUI-specialized backbones ranging from 3B to 72B parameters, PACE improves average grounding accuracy by 11.2 and 3.3 percentage points on ScreenSpot-Pro and UI-Vision, respectively. On the challenging L3-L5 settings of WinDeskGround, PACE further achieves an average gain of 4.6 points, demonstrating consistent benefits in increasingly complex desktop environments with occlusion, visual interference, and multi-window layouts across diverse applications and increasingly difficult visual conditions.

---


### 110. [Optimal Private Learning and Prediction from Representations](https://arxiv.org/abs/2612.17990)

**<font color=#1a73e8>作者：</font>** Mohit Kumar, Somayeh Kargaran  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study which information representations must retain for optimal private prediction and how accurately predictors can be learned from private data. Summarizing representations can reduce sample requirements but may increase prediction error. Existing work lacks sharp error bounds for summarization and learning under separate training and prediction privacy budgets. We consider bounded scalar regression with a fixed public encoder, pure central differential privacy for complete training records, and pure local differential privacy for new inputs. We compare minimum expected squared errors using the original representation and its deterministic summary. Each error is minimized over the input randomization mechanism and decoder under the same local privacy budget. We identify summaries that preserve the original minimum error. We bound the worst-case prediction error added by summarization using mean squared reconstruction error of the conditional target mean. For representations with finitely many possible values (at least four), we bound the smallest worst-case expected gap between a learned predictor's error and the optimal private error for a known distribution. For local privacy budgets at most $\log 4$, the upper and lower bounds differ only by universal constant factors. These results quantify prediction accuracy and sample requirements for learning from summaries of representations.

---


### 111. [The Power of Memory: Memory-Computation Tradeoffs in Semi-Amortized Parametric Optimization](https://arxiv.org/abs/2612.17997)

**<font color=#1a73e8>作者：</font>** Shijie Pan, Zeyu Shen, Agustin Castellano 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning-enabled decision systems often use offline information to reduce online computation, yet the memory required to achieve a desired accuracy under a fixed online budget remains poorly understood. We study this question through amortized parametric optimization, where previously solved instances are used to learn a predictor offline that warm-starts $K$ online projected-gradient steps. We consider both a nearest neighbor (NN) predictor and arbitrary predictors. For smooth convex problems over a compact domain, we characterize the resulting memory-computation-accuracy tradeoff. For strongly convex objectives, we establish asymptotically tight bounds on the memory required for $\varepsilon$-accuracy. Under a $\beta$-growth condition ($\beta > 2$), we obtain near-matching bounds and identify a phase transition in the online budget beyond which only constant-order offline memory is needed to meet the prescribed accuracy. Our results quantify the memory cost of acceleration and show that it is governed by the optimizer's convergence rate and the objective's parametric sensitivity. Experiments on parameterized ridge regression support the predicted tradeoffs. We also observe similar trends in larger-scale tasks, including MuJoCo control, IMDB age prediction, and wildfire spreading prediction, suggesting that the scaling behavior extends empirically beyond the convex problem class covered by our theory.

---


### 112. [Exposing Lattice-Consistent Generative Traces via Sine-Based Nonlinear Embedding](https://arxiv.org/abs/2612.17998)

**<font color=#1a73e8>作者：</font>** Shilei Zhao, Wenxuan Liu, Xuemei Jia 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Photorealistic image generation poses a growing challenge for digital image forensics. Existing detectors exploit frequency patterns, noise residuals, and local pixel dependencies, yet the resulting cues can vary with image content, generator architecture, and post-processing. We revisit upsampling-related traces from a representation perspective. Discrete upsampling assigns output pixels to recurring positions within an upsampling cell. Although the resulting residual patterns and magnitudes can vary across images and generators, their statistics can depend on these recurring lattice phases. We hypothesize that a detector can exploit this spatial organization more effectively when local intensity variations are presented in a suitable input representation. To this end, we introduce a sine-based nonlinear intensity embedding that converts additive residual variations into bounded, content-gated responses while retaining their pixel locations. An exact trigonometric analysis characterizes this response and distinguishes the intensity-domain period from the spatial upsampling factor. We then select the patch with the highest structural energy in the embedded image and classify it with a convolutional network. On GenImage, the method achieves $(98.92 \pm 0.03)$% mean accuracy and 99.92% mean average precision across eight generator subsets, with accuracy above 98% on each subset. These results show that a pointwise intensity embedding and a single local patch can support effective detection across the evaluated generators.

---


### 113. [Back to Reverse-Time Dynamics: Quantifying Intrinsic Text-Conditioned Jailbreak Sensitivity in Text-to-Image Generative Models](https://arxiv.org/abs/2612.18001)

**<font color=#1a73e8>作者：</font>** Yuhan Lyu, Lu Yu, Shuofeng Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Text-to-image (T2I) models remain vulnerable to jailbreak attacks despite increasingly sophisticated safeguards. This persistence suggests that jailbreak sensitivity is likely to be inherently tied to the generative process shared across T2I models. Existing studies mainly focus on designing adversarial prompts and safeguard mechanisms, but the role of the generative process in this persistent vulnerability remains underexplored. In this work, we investigate, from an analytical perspective, how text-conditioning perturbations propagate through reverse-time generative dynamics and influence jailbreak-risk sensitivity. We formulate T2I models within a unified continuous-time framework and introduce Local Jailbreak Sensitivity (LJS), which quantifies the first-order sensitivity of a differentiable surrogate for expected jailbreak risk to text-conditioning perturbations. We establish two-sided bounds on LJS, identifying sufficient conditions for non-vanishing sensitivity and characterizing how safeguard regularity and an intrinsic drift amplification factor constrain jailbreak sensitivity through reverse-time latent transport. These bounds provide a dynamics-based characterization of jailbreak-risk sensitivity independently of specific attack strategies. We further examine whether this theoretical link manifests in practical T2I models. Our experiments reveal non-negligible risk-relevant generative responses along adversarial conditioning directions, a positive association between directional generative responses and LJS, and a positive association between average LJS and empirical attack success rates. Together, these findings highlight the role of generative dynamics in shaping jailbreak-risk sensitivity and provide a complementary perspective to existing attack- and defense-oriented studies.

---


### 114. [MERGE: Learning Multidimensional Generative Rewards for Emotional Support Conversations](https://arxiv.org/abs/2612.18013)

**<font color=#1a73e8>作者：</font>** Yukun Chen, Zihan Zhang, Shi Feng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Effective emotional support requires replies that fit seekers' current needs, help relieve distress, and make difficulties more manageable. Whether a reply meets these goals depends on seekers' circumstances and readiness, making support quality difficult to capture with fixed reward rules. We propose MERGE, a learning method that characterizes support through interactional fit, emotional trajectory, and problem progress. A generative reward model learns contextual comparative rationales and preferences for each dimension from supervision grounded in simulated continuations, then guides policy optimization. We evaluate complete simulated interactions using emotional recovery assessment from an existing dynamic evaluation framework, supplemented by two measures of problem progress and turn-level need matching. MERGE achieves the highest observed means on all three metrics under three simulation configurations. Ablations and blind human comparisons of complete dialogues further support multidimensional generative rewards for emotional support learning.

---


### 115. [PermeaSense: Toward a Studio-Ready Fabrication Pipeline and Toolkit for Liquid-Metal Deformable On-Body Interfaces](https://arxiv.org/abs/2612.18020)

**<font color=#1a73e8>作者：</font>** Sark Pangrui Xing, Zhengtao Ma, Le Fang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Prototyping wearables for deforming body sites, such as the neck, fingers, or knee, requires conductors that stretch and conform to skin. While liquid metal handles these movements, its fabrication depends on specialist lab routines that are difficult to repeat in a design studio. PermeaSense adapts these methods toward a studio-oriented fabrication pipeline and toolkit. Developing wrist and knee probes across two making cycles, we examined conductive textiles, elastomers, and four patterning routes alongside materials scientists, producing readable waveforms for touch gestures and joint flexion. We addressed two recurring studio obstacles: pure Galinstan beading on smooth polymers and dense stencil sheets lifting in a laser cutter's airflow. Our four-step sequence (design, cut, apply, laminate) pairs silver nanoparticle-modified Galinstan with multi-layer laser-cut paper stencils and sealed polymer encapsulation. A web generator splits dense meanders into three registerable stencil layers, accompanied by fabrication notes and a narrow, inductively powered controller verified for wireless bring-up. Cross-studio repeatability, electromechanical and whole-stack permeability characterization, and wireless sensor readout remain ongoing work to examine at TEI.

---


### 116. [ReVARE: Scale-Routed Concept Erasure via Residual Alignment in Visual Autoregressive Models](https://arxiv.org/abs/2612.18026)

**<font color=#1a73e8>作者：</font>** Hongbo Xu, Xiaoyan Gu, Rong Yin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While visual autoregressive (VAR) models excel at text-to-image synthesis, their coarse-to-fine generation mechanism presents unique structural challenges for safe concept erasure. Recent efforts attempt to stabilize autoregressive erasure by filtering out low-error tokens to supervise only conflicting predictions. However, because unsafe and neutral trajectories naturally diverge in posture and texture across all scales, purely token-level filtering creates an erasure signal that spreads flatly across the entire hierarchy. Consequently, strengthening this signal to remove a target concept inevitably destroys surrounding structural integrity. To overcome this scale-blindness, we propose ReVARE, a scale-routed residual erasure method. By decomposing each scale's prediction into an inherited coarse prior and a newly introduced semantic residual, ReVARE routes erasure supervision strictly to concept-bearing scales based on unsafe-neutral residual discrepancies. This converts concept erasure from broad token overwriting into scale-aware semantic alignment. Experiments demonstrate cleaner concept removal, reduced structural collapse, and superior general visual preservation. These results support a sharper abstraction for VAR erasure: after stabilizing the autoregressive trajectory, erase the semantic residual through which a concept enters the hierarchy, not every token where unsafe and neutral predictions disagree.

---


### 117. [3D-GIFs: 3D Gaussian Infrared Fields for Multisensory Scene Reconstruction](https://arxiv.org/abs/2612.18033)

**<font color=#1a73e8>作者：</font>** Janghyun Kim, Minseong Kweon, Ukcheol Shin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Joint RGB-thermal 3D reconstruction requires a shared representation that explains two physically distinct imaging processes. However, existing multi-modal rendering methods do not jointly constrain spatial temperature interactions and their coupling to scene geometry, resulting in incoherent temperature fields and weak geometric cues. We propose 3D-GIFs, an RGB-thermal 3D Gaussian Splatting framework built on two physics-inspired priors. First, a voxel-based Fourier heat-conduction module aggregates thermal attributes into a structured voxel field and applies a fixed finite-difference operator, allowing neighboring regions to interact before rasterization and emulating real-world heat exchange. Second, a depth-aware radiation prior, motivated by the Stefan-Boltzmann and inverse-square relations, couples thermal appearance with rendered depth. This prior is enforced through an uncertainty-aware structural loss that improves supervision in textureless thermal regions. Experiments on the ThermalGaussian and ThermoScenes benchmarks show that 3D-GIFs improves thermal reconstruction while preserving high-fidelity RGB rendering. The project page is available at this https URL.

---


### 118. [Spectral Test-Time Adaptation for Multivariate Time Series Forecasting](https://arxiv.org/abs/2612.18035)

**<font color=#1a73e8>作者：</font>** Boshi Gao, Yianan Li, Yian Zha 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning for time series forecasting (TSF) often suffers from performance degradation due to non-stationary distribution shifts. Existing Test-Time Adaptation (TTA) methods, typically limited to local time-domain affine transformations, face two fundamental challenges: (1) Spectral Entanglement, where structural shifts in trend and seasonality are intertwined with noise in the time domain, hindering effective calibration; and (2) Spatial Maladaptation, where channel-independent strategies overlook dynamic correlations among multivariate series. To address these limitations, we propose FreTA (Frequency-domain Test-Time Adapter), a novel parameter-efficient framework that adapts to distribution shifts via global spectral shaping. FreTA utilizes a Legendre Trend Adapter and a Spectrum Shaper to separately model low-order structural corrections and frequency-specific patterns. Furthermore, it incorporates a low-rank Spectral Cross-Variate Mixer to capture inter-channel dependencies while maintaining minimal overhead. Operating as a plug-and-play module, FreTA adapts frozen pre-trained models with negligible computational cost. Extensive experiments across 144 configurations show that FreTA reduces MSE by 9.70% on average over frozen backbones and consistently outperforms existing TSF-TTA baselines.

---


### 119. [Learning Stable Visual Tokens for Predictive Robot Control](https://arxiv.org/abs/2612.18040)

**<font color=#1a73e8>作者：</font>** Heeseok Jung, Soo-Kyoung Sohn, Minjae Won 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable robot control requires anticipating how a visual scene will evolve following an action. Prior work models this through video prediction in a compact visual token space. However, despite remarkable progress in video prediction, semantically consistent future prediction remains a major challenge. We argue that an important factor underlying this limitation is the instability of visual tokenization. Since existing visual tokenizers are primarily optimized for frame reconstruction, they often produce spurious changes in token assignments across time, introducing unnecessary uncertainty into temporal prediction and leading to inconsistent visual plans. To investigate this phenomenon, we analyze the geometry of the tokenizer's latent space and show that insufficient separation between latent modes is associated with unstable token assignments and degraded prediction quality. Motivated by this observation, we propose a contrastive tokenizer training objective that explicitly encourages mode separation while preserving reconstruction fidelity. We integrate the resulting tokenizer, which yields temporally stable visual tokens, into a standard autoregressive video prediction framework and evaluate it on three complementary benchmarks spanning language-conditioned video prediction, visual planning, and robot manipulation. Our method achieves state-of-the-art performance across all benchmarks and, importantly, improves downstream model-predictive control performance on robotic manipulation tasks.

---


### 120. [GOAT: Learning Geometry-Guided Mapping via Optimal Transport for Fast Adsorption Configuration Identification](https://arxiv.org/abs/2612.18044)

**<font color=#1a73e8>作者：</font>** Yipeng Su, Yujie Yang, Yujiao Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Identifying the most stable configuration for a given adsorbate-catalyst system is crucial for catalyst design. Traditional methods rely on computationally expensive density functional theory computations. Although geometric deep learning has emerged as an efficient alternative, its high computational cost for processing complex 3D structures limits scalability in high-throughput screening. This work proposes an optimal transport-based framework that learns a mapping from textual descriptors to geometric structures, enabling geometry-free inference at test time for high-throughput screening. Specifically, we formulate the mapping between textual descriptor distributions and geometry distributions as an optimal transport problem. We propose a refined optimal transport approach that operates at both the group level and the sample level, enabling high-precision one-to-one mapping from textual descriptors to geometries. Once trained, our model predicts relaxed adsorption energies of configurations directly from textual descriptors alone, allowing rapid energy prediction across numerous candidate configurations and identifying the optimal one. On the initial structure-to-relaxed-energy task, the proposed method achieves comparable accuracy while being more than 12x faster than geometric models.

---


### 121. [DraftCAD-Bench: Every DrawingCounts inParametricCADGeneration](https://arxiv.org/abs/2612.18046)

**<font color=#1a73e8>作者：</font>** Heng Meng, Zhaoyang Xi, Liang Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Turning a multi-view, dimensioned engineering drawing into a parametric computer-aided design (CAD) program whose execution builds the 3-D part would make industrial design archives executable and editable. We introduce DraftCAD- Bench,screening10,000candidatesfrom114,049authorized industrial source files into 9,512 validated triples that pair each drawing with an expert-written program for build123d, an open-source Python CAD library, and pre-existing refer- ence STEP geometry in a vendor-neutral 3-D exchange for- mat; every reference program executes. Under our evaluation protocol, a case counts as solved only if the predicted pro- gram runs, exports valid geometry, and clears a threshold on volumetricoverlapbetweenpredictedandreferencesolids(in- tersection over union, IoU); drawings that fail any stage stay in the denominator. At one attempt, valid-geometry cover- age and mean IoU on valid outputs rank 21 of 36 compara- this http URL,DimF1 measures numeric agreement between expert and generated programs,andaplanscorefittedon2,000separateexpertpro- gramsandfrozenbeforeevaluationtracksconstructionstruc- ture. Execution records identify where programs stop. Of the 647 first-attempt build123d outputs that pass both code-level checks, 243 (37.6%) fail to execute; across up to three at- tempts, 18.0% of drawings defeat all ten evaluated systems. DraftCAD-Bench measures how often a system turns an in- dustrialdrawingintovalidCADandwherelossesoccuracross dimension values, construction structure, and runtime execu- tion.

---


### 122. [LoRA Rank Allocation from a Searched Mixture of Three Layer Signals Gives No Gain over Uniform Rank: A Controlled Study](https://arxiv.org/abs/2612.18087)

**<font color=#1a73e8>作者：</font>** Hironmoy Roy Rudra, Priyankan Biswas, Zamiul Rashid 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Low-rank adaptation (LoRA) gives every adapted layer the same rank. Several methods instead distribute a rank budget by an estimate of layer importance. We introduce and test one such design, task-specific dynamic LoRA (TSDLoRA). It scores each layer before fine-tuning by attention entropy, a gradient norm and a rollout increment. Searched weights mix the three signals, and rank goes to the query and value projections. The primary evaluation uses eight commonsense tasks, three decoders of 1-1.5B parameters, five seeds and a holdout split unseen by the search. TSDLoRA trains half the adapter parameters of LoRA. It is less accurate on 22 of 24 pairs, by 2.23 points on average. Control arms split this difference into three steps. Uniform rank on the same projections is 0.28 points above the searched allocation (p = 0.036, not significant after correction). LoRA at rank 4 on all four attention projections has the same parameter count and adds 0.89 points. The LoRA baseline at rank 8, with twice the parameters and its own training settings, adds 1.06. On 11 encoder pairs the allocation is 1.05 points below uniform rank, and one pair supplies 66 percent of that. The gradient and rollout signals order the layers by depth in opposite directions, the rollout signal largely by construction. In this study the searched allocation therefore gives no gain over uniform rank. The experiments do not separate rank from the update scale that changes with it, and they do not identify the cause.

---


### 123. [FATES: Training-Free Multi-Scale Evidence Aggregation for Time-Series Anomaly Detection](https://arxiv.org/abs/2612.18093)

**<font color=#1a73e8>作者：</font>** Zhixin Guo, Hua Zhu, Qi Shi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multivariate time-series anomaly detection (TSAD) is important for monitoring complex systems, where anomalies may involve channel variability, cross-channel dependencies, or local temporal patterns. Training-based methods achieve strong performance but often require per-series optimization. Classical training-free detectors avoid this optimization but trail the strongest learning-based methods. We propose FATES, a training-free multi-scale evidence aggregation method for time-series anomaly detection. FATES scores windows using three reference-relative statistics, which we call witnesses: marginal variance deviation, the squared norm of each window's residual from a low-rank subspace estimated from reference windows, and subsequence-shape novelty. At each of four scales, FATES smooths and standardizes the witness responses, averages the two largest, and combines the scale scores using fixed weights. FATES requires neither per-series gradient optimization nor external pretraining. On the 180-series evaluation split of TSB-AD-M (17 source datasets), FATES achieves a five-seed mean VUS-PR of 0.4968, the highest among 25 methods. Paired per-series testing finds no statistically significant difference from training-based AxonAD. FATES's mean VUS-PR is 9.9% higher than ExCal's (0.4520), the strongest training-free baseline. This margin is descriptive because ExCal has no per-series results. The reported result uses transductive batch calibration. Cross-fitted reference-only calibration yields a lower score.

---


### 124. [How Editable Is OOD Generalization? Exploring Beyond Trained Weights](https://arxiv.org/abs/2612.18094)

**<font color=#1a73e8>作者：</font>** Yue Zhang, Weijie Tu, Jiaxuan Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The generalization of a neural network is typically assessed using the weights obtained through training. Yet a single trained solution may reveal only part of the out-of-distribution (OOD) behavior accessible nearby in weight space. How much can OOD performance vary while the model's in-distribution (ID) outputs remain approximately unchanged? We investigate this question across visual classifiers and distribution shifts using target-label-guided searches that approximately match the original model's logits on a fixed ID probe set. Small relative weight displacements yield both higher and lower OOD accuracies, despite limited changes in the evaluated ID outputs. The searches exhibit repeatable displacement directions across steps and random seeds, and reversing a displacement can reverse its effect on target accuracy. Higher OOD accuracy persists under small random weight perturbations, extending favorable outcomes beyond a single selected configuration. Interpolating between lower- and higher-accuracy weights also produces a gradual change in OOD accuracy while ID outputs remain approximately unchanged. However, weight changes that improve accuracy on one distribution often provide little benefit on another. Together, these findings reveal that nearby weights with approximately matching ID outputs can exhibit different OOD behavior.

---


### 125. [EgoReal2Sim: Generating Physically Grounded Egocentric Interactions via Self-Improving Agentic Simulation](https://arxiv.org/abs/2612.18100)

**<font color=#1a73e8>作者：</font>** Zhiyi Jiang, Yang-Yang Li, Lin Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present EgoReal2Sim, a physics-grounded agentic framework that generates egocentric hand--object interactions with force labels from real captures and text prompts. For captured interactions, the framework reconstructs them in simulation and modifies their motions to produce novel variations. For interactions without demonstrations, it generates new motions directly from text prompts. Both pathways share a self-improving loop in which physical and visual checks guide generation, successful solutions are retained as reusable experience, and recurring failures drive revisions to shared simulation tools. To provide force supervision for both captured and simulated interactions, our labelling pipeline combines object dynamics with contact and grip priors tailored to each data source to derive hand force labels at every mesh vertex. The labels satisfy Newton--Euler consistency on 98.4% of carried frames from an unseen subject and are validated against calibrated pressure measurements. The self-improving loop raises average generation success from 21.1% to 60.2%. Finally, compared with training on pressure-pad data alone, adding simulated supervision reduces total hand force estimation error on carried frames by 21.3%.

---


### 126. [Bayesian Hamiltonian Neural Networks for Scalable Probabilistic Dynamics Learning](https://arxiv.org/abs/2612.18115)

**<font color=#1a73e8>作者：</font>** Matthis R. Vosberg, Niklas Wahlström, Thomas B. Schön 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Port-Hamiltonian neural networks learn energy-consistent dynamics models from data, but provide no measure of their predictive uncertainty. Related energy-constrained Gaussian Process (GP) models quantify this uncertainty in closed form, yet their cubic computational cost restricts them to sparse data. To resolve this limitation, we propose Bayesian Hamiltonian Neural Networks (B-HNNs), which approximate a system's energy function, the Hamiltonian, with a neural Bayesian last layer, enabling closed-form uncertainty quantification of both the Hamiltonian and the state dynamics. A closed-form expectation-maximization algorithm then learns the aleatoric measurement noise and the exact last-layer posterior, which captures epistemic uncertainty due to missing data, at negligible cost on top of standard network training. We show that every posterior sample yields an energy-consistent port-Hamiltonian system, enabling multi-step uncertainty propagation, and that, for fixed features, the model is equivalent to an exact GP port-Hamiltonian system with a learned finite-rank kernel. On simulated benchmarks, B-HNNs recover the noise level, distinguish in- from out-of-distribution states, and scale to datasets beyond the reach of GPs, requiring less training computation from $N\approx230$ on. Thus, B-HNNs provide uncertainty-aware, energy-consistent models for non-sparse data, e.g., for stochastic control or safety-critical applications.

---


### 127. [PQ-DNS over QUIC: An Empirical Analysis](https://arxiv.org/abs/2612.18118)

**<font color=#1a73e8>作者：</font>** Fokke Heikamp, Syed W. Shah, Je Sen Teh 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> DNSSEC, the security extension of DNS, will suffer from a `maximum message size issue' once NIST's newly selected post-quantum digital signature algorithms are adopted. This could slow resolution when the standard DNS protocol with TCP fallback is used and significantly increase the proportion of queries over TCP. Additionally, unlike conventional DNS, the Internet community is increasingly leaning toward encrypted DNS, especially between resolvers and authoritative servers. In light of these two issues, we investigate DNS over QUIC (DoQ) as a solution for the post-quantum era. To do this, we built a custom testbed with QUIC support while ensuring a quantum-safe state. We then deployed our testbed on AWS across different geographic locations, simulating a real-world DNS infrastructure, and conducted comprehensive data collection and analysis under different settings and modes. Our investigation shows that DoQ with 0-RTT offers benefits over standard DNS with TCP fallback and leads to 43-57\% faster resolution when hybrid signatures are used in DNSSEC. Similarly, with UDP-DoQ, the resolution time with hybrid signatures stays within 4 - 5 ms of what was observed with classical signatures or vanilla DNS (i.e., without DNSSEC). This demonstrates DoQ's efficacy for the post-quantum era in terms of resolution time. However, this advantage comes with CPU overhead that may be partly due to faster resolution over QUIC. Further investigation is needed to pinpoint the exact cause and devise an appropriate remedy for optimising the CPU usage.

---


### 128. [Probabilistic Projection for Adaptive Camera Optimization in Gaussian Splatting](https://arxiv.org/abs/2612.18122)

**<font color=#1a73e8>作者：</font>** Kaimin Liao, Luchao Wang, Yaohua Tang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camera refinement is essential to Gaussian splatting, but large pose errors can misalign projected splats with image observations and weaken the photometric gradients needed for correction. We introduce ProbProj, a probabilistic projection framework for adaptive camera optimization. ProbProj represents each camera pose with a learnable distribution and propagates its covariance to projected splat centers. Marginalizing their coverage produces spatially varying, anisotropic smoothing with amplitude compensation. Jointly optimizing pose means and covariances allows this smoothing to expand under poor alignment and contract as alignment improves, without a prescribed schedule. The same model supports refinement against a fixed scene and joint camera--scene optimization. Integrations into three pipelines spanning VGGT-initialized refinement and COLMAP-free incremental reconstruction demonstrate improvements in camera accuracy and reconstruction quality. Controlled optimization trajectories illustrate adaptive uncertainty during alignment, while component ablations and camera-perturbation experiments examine its role in tracking and joint reconstruction.

---


### 129. [CardKS: Residual Key-Structure Modeling for Long-Horizon Decisions](https://arxiv.org/abs/2612.18124)

**<font color=#1a73e8>作者：</font>** Zhenxin Lin, Zhouzheng Xu, Yuchen Zou 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Imperfect-information games require agents to make long-horizon decisions under partial observability and large, structured action spaces. In combinatorial card games, each action not only determines the immediate play but also reorganizes the remaining resources into different playable combinations. Existing methods commonly rely on learned return-based value models to score legal actions or filter candidate sets. However, learning reliable rankings from sparse, delayed rewards demands extensive self-play, and estimation bias can prematurely exclude structure-preserving actions before the downstream policy can explore them. To address this challenge, we propose CardKS, a residual-structure modeling framework for card games with large combinatorial action spaces. For each legal action, CardKS computes the directly induced residual hand and performs a bounded depth-first search with optimistic upper-bound pruning over its feasible arrangements---disjoint complete covers by legal combinations. A linear structural-value function jointly evaluates remaining group burden, preserved combination assets, and context-dependent control potential, with coefficients calibrated from human-expert decisions to retrieve a compact Top-$K$ candidate support. A candidate-conditioned Actor--Critic then encodes the information state, candidate actions, and explicit residual-structure summaries to learn long-horizon decisions via online PPO self-play. We also construct KSCB, a de-identified human-expert benchmark for GuanDan and DouDizhu, and develop KSPlay for high-throughput rule simulation and parallel evaluation. Extensive experiments across GuanDan, DouDizhu, and Gin Rummy---including equal-budget retrained structural ablations and Top-$K$ sensitivity analyses---demonstrate consistent gains over domain-specialized baselines.

---


### 130. [Information-Shared Transformer for Efficient Image Super-Resolution](https://arxiv.org/abs/2612.18129)

**<font color=#1a73e8>作者：</font>** Hesong Li, Ying Fu, Debin Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Single-image super-resolution (SR) aims to reconstruct high-resolution details from a low-resolution image. Transformer-based methods have achieved great success on SR by using self-attention operations, but the high computational complexity of the self-attention mechanism hinders their application, especially for lightweight models and high-speed applications. In this paper, we propose an efficient SR Transformer architecture, named information-shared Transformer, by increasing feature diversity and sharing channel and spatial information. Firstly, we design a channel-shared gate to enhance the efficiency of feature conversion between self-attention operations. It represents the required nonlinear mapping efficiently via a symmetric double-branch gate structure and channel information sharing. Secondly, we propose spatial-shared embedding to enhance the efficiency of feature embedding for self-attention operations. It embeds patches of different sizes into a token in different self-attention heads, thereby learning multi-scale long-distance dependencies in the image and reducing the computational complexity of self-attention operations by reducing tokens. Experimental results show that with the proposed designs, our information-shared Transformer outperforms state-of-the-art SR methods in different model sizes with higher efficiency. The code and pretrained models will be accessible.

---


### 131. [PolySplat: Workload-Regime-Aware Rasterization for 3D Gaussian Splatting](https://arxiv.org/abs/2612.18148)

**<font color=#1a73e8>作者：</font>** Longzan Luo, Bin Cui, Xupeng Miao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Rasterization dictates the interactive budget of 3D Gaussian Splatting (3DGS). However, the comparative speed of modern CUDA rasterizers is typically evaluated on a narrow canonical benchmark, masking severe regime-dependent performance reversals. This limited scope hides three critical kernel-level bottlenecks: warp lane underutilization, exposed global-memory latency during pixel shading, and terminal-tail penalties from hardware thread scheduling. In this paper, we present PolySplat, a workload-regime-aware 3DGS rasterizer designed to overcome these inefficiencies. PolySplat introduces a warp-saturating tile-key emitter with adaptive three-way dispatch, asynchronous shared-memory staging in the render kernel, and a persistent kernel architecture with centralized atomic dispatch to strictly bound tail latency. To rigorously validate our system, we introduce an extended 76-target benchmark that achieves comprehensive workload-regime coverage by stratifying targets across extreme Gaussian counts (up to 56.5M), high resolutions (up to 9K), and six diverse scene categories. Evaluated on this comprehensive suite, PolySplat achieves dataset-balanced geometric-mean speedups of 1.42x to 7.87x over state-of-the-art rasterizers at lossless visual quality. Notably, under sustained 60Hz interaction at extreme resolutions, PolySplat strictly meets 1-vsync display deadlines where existing renderers suffer from massive queue divergence and input-to-photon lag.

---


### 132. [When Debaters Are Self-Interested: Free-Riders Emerge in Multi-Agent Debate](https://arxiv.org/abs/2612.18151)

**<font color=#1a73e8>作者：</font>** Yifei Zou, Ziqing Lu, Senmao Qi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> In multi-agent debate (MAD), self-interested debaters may replace costly reasoning with low-cost participation while seeking rewards comparable to those of honest debaters, a behavior we refer to as free riding. In this paper, we investigate free riding in MAD by asking three questions: Is it viable in practice? How does it affect debaters' strategic choices? How can it be mitigated? To answer these questions, we first develop an automated two-stage free-riding framework. Experiments across five benchmarks show that a single free rider using this framework can reduce its inference cost by 64.7% to 79.2% while retaining approximately 25% of the total reward among four debaters. We then model MAD as a public goods game and characterize its pure-strategy Nash equilibria, showing when free riding is strictly dominant and universal free riding is the unique equilibrium. Finally, we propose a deposit-refund mechanism and derive a sufficient condition under which full honesty is the unique equilibrium. Together, these results show that free riding can yield individual payoff advantages while posing a system-wide risk in MAD.

---


### 133. [NAVSIMv2+: When Does LiDAR Help End-to-End Driving?](https://arxiv.org/abs/2612.18155)

**<font color=#1a73e8>作者：</font>** Youngwan Jin, Junyong Lee, Daehan Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> NAVSIM and NAVSIM v2 have made end-to-end (E2E) planning research comparable and reproducible at scale, and they continue to accelerate it. E2E planners on these benchmarks are mostly camera-only, yet many works exploit the advantages of LiDAR to improve performance. Two conditions are still outside the scope of these benchmarks: navhard, the hardest protocol of NAVSIM v2, renders only cameras, and navtest contains only daytime driving, so the value of LiDAR has never been measured where it should matter. Building on them, we introduce NAVSIM v2+, which provides validated synthetic LiDAR for navhard and synthetic-night versions of navtest and navhard, a condition that is hard for cameras. With paired camera-only and camera+LiDAR planners, we show that adding LiDAR improves performance when the architecture uses it. The gain comes from more precise far-range road boundaries, which reduce drivable-area failures. Under synthetic night on navtest, the camera-only planner of each pair degrades more than its camera+LiDAR counterpart. Based on these findings, we present FuseDrive, a state-of-the-art fusion-based planner. FuseDrive achieves the best navtest scores averaged over day and synthetic night and is comparable to the best methods by day. Project page: this https URL

---


### 134. [An Automated Pipeline for Building Family Trees from Scanned Chinese Genealogies](https://arxiv.org/abs/2612.18159)

**<font color=#1a73e8>作者：</font>** Yue Yu, Carol H. Shiue, Wolfgang Keller  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Chinese genealogies are among the longest continuous records of families available for any historical population. Although tens of thousands of these books survive, many covering fifteen or twenty generations, only a small fraction have been used in quantitative research. The challenge is not simply one of transcription. Genealogies typically express kinship relationships between individuals spatially in page layouts, and biographical entries of close relatives may extend across pages, sometimes in different sections of the volume, requiring individuals to be identified from references scattered throughout the book. We develop an automated end-to-end pipeline that addresses these problems by combining layout-specific reading with the extraction of structured records, and finally the reconstruction of intergenerational links. Applied to a random sample of 120 genealogies, our pipeline recovers information on more than 250,000 men. Comparison with a manually transcribed genealogy shows agreement on 97 percent of father-son links, including differences arising from adoption conventions. Additional checks using information within each book and comparisons with historical demographic evidence provide further evidence of reliability. Beyond Chinese genealogies, the approach offers a framework for recovering structured and relational information from sources in which the organization of the original documents carries information that ordinary transcription cannot preserve.

---


### 135. [Energy-Efficient Inference of Multi-Model Workloads on Mixed-Precision Accelerator Systems](https://arxiv.org/abs/2612.18162)

**<font color=#1a73e8>作者：</font>** Benedikt Dietrich, Patrick Schmidt, Konstantinos Balaskas 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Heterogeneous multi-accelerator systems are a promising hardware platform for the concurrent execution of DNNs. They improve system utilization through accelerator-level parallelism and offer flexibility to address diverse network and layer characteristics with specialized logic. This work focuses on a specific form of hardware heterogeneity: the precision of the multiply-accumulate units in each sub-accelerator. Combined with mixed-precision quantization of the DNNs, such mixed-precision accelerators (MPAs) have the potential for a substantial increase in energy efficiency, enabled by fine-grained navigation of the accuracy--energy--latency design space. Although prior work has targeted multi-DNN inference on heterogeneous platforms, mixed-precision quantization remains an overlooked optimization dimension. To this end, we present the first mixed-precision quantization and scheduling framework for multi-DNN workloads on MPAs that holistically considers layer properties and hardware capabilities, as well as the impact of scheduling decisions on the achievable accuracy of each DNN. We evaluate our framework using established simulators and achieve an average (maximum) reduction of the energy-delay product of 26\% (52\%) compared to four state-of-the-art baselines across 25 workloads, two MPA designs, and two accuracy thresholds.

---


### 136. [MolParser-2-Evolving: A Self-Evolving OCSR System without Human Annotation](https://arxiv.org/abs/2612.18167)

**<font color=#1a73e8>作者：</font>** Xi Fang, Chaozheng Huang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The growing use of AI agents in scientific literature analysis increases the need for optical chemical structure recognition (OCSR) that reliably converts molecular diagrams into machine-readable representations. MolParser has enabled large-scale, low-cost, and accurate end-to-end recognition of chemical structures in real-world literature, while E-SMILES has broadened the range of representable molecules and Markush structures. Nevertheless, substantial challenges remain at the boundaries of both representation and recognition. Complex stereochemical configurations often require interpretation beyond local atom--bond extraction, and intricate Markush structures can exceed the expressive capacity of existing representations. These cases also make training data increasingly difficult to annotate because conventional chemical drawing tools impose representational constraints, and tracing a source diagram does not necessarily recover its intended stereochemistry. We present MolParser-2-Evolving (abbreviated as MolParser-2-Evo), a self-evolving OCSR system that jointly advances molecular representation, training data, and recognition without additional human annotation. The system uses large-scale inference over scientific literature to identify challenging cases, guiding the evolution of E-SMILES and the iterative refinement of training data and models. This coupled process expands the space of encodable structures while improving recognition within it. MolParser-2-Evo aims to reduce reliance on manual annotation and drawing-tool development while advancing OCSR for complex stereochemical and Markush structures. API usage is documented on this https URL.

---


### 137. [DRPAD: A Dynamic-Aware and Robust Paradigm for Time Series Anomaly Detection](https://arxiv.org/abs/2612.18168)

**<font color=#1a73e8>作者：</font>** Yujue Zhou, Kaixiang Yang, Hong Peng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Forecasting and reconstruction-based anomaly detectors score discrepancies between observations and model estimates, but their reliability can be degraded by distribution heterogeneity, anomaly-contaminated contexts, and sparse dimension-wise anomalies. We propose DRPAD, a plug-in refinement framework for frozen forecasting and sliding-window reconstruction detectors. DRPAD combines Segmentation-Based Normalization (SN), Safeguarded Context Replacement (SCR), and Peak-Dimension Logarithmic Evidence Fusion (PD-Log). SN is consistently applied to the fitting, calibration, and test sequences to align regime-dependent scales. SCR limits context contamination by inserting target-aligned estimates only into subsequently processed replay contexts while retaining the pre-replacement error at the scored target, and PD-Log restores calibrated peak-dimension evidence diluted by average aggregation. Across 14 detectors and five metrics, the mean relative gain is 11.56\% on 180 TSB-AD M series and 11.58\% on nine original uncut datasets.

---


### 138. [H-SynerFlow: Learning Synergetic Spatio-Temporal Flows via Hypergraph Structures for Action Quality Assessment](https://arxiv.org/abs/2612.18182)

**<font color=#1a73e8>作者：</font>** Shaowu Yao, Qing Lei, Hongbo Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-term action quality assessment (AQA) evaluates the performance of long-term actions that occur in a video. Existing methods typically rely on global temporal modeling or decoupled spatio-temporal processing. However, global modeling approaches often suffer from over-smoothing of fine-grained quality-critical cues, while decoupled methods disrupt the intrinsic spatio-temporal consistency that is essential for capturing coordination dynamics. This work argues that local fine-grained spatio-temporal consistency representation is more effective than global temporal modeling for action quality assessment, since decisive quality cues often manifest in subtle, transient coordination patterns rather than holistic semantics. To this end, we propose H-SynerFlow, a unified spatio-temporal hypergraph framework that explicitly models high-order dependencies across frames and joints within a local observation window. Specifically, the Synergetic Hypergraph Stream (SHS) constructs multi-granularity hyperedges---fine-grained for capturing local rhythmic variations, and coarse-grained for stable execution patterns---to enforce joint-time consistency via semantics-driven rules. Then, a Semantic-Aligned Multi-Kernel Hypergraph Operator (SA-MKHO) mitigates the semantic gap between recognition-based features and the quality assessment target, while the Quality Perceptive Module (QPM) projects these aligned features onto a set of learnable scoring elements that indicate key quality factors. Extensive experiments on RG and Fis-V validate H-SynerFlow, and experiments on FS1000 further demonstrate the effectiveness of SHS. In particular, H-SynerFlow achieves a Spearman's correlation of 0.870 on RG, representing a 7.4% improvement over the previous best result of 0.810. Code is available at this https URL.

---


### 139. [Convergence-Aware Temporal Exit for Efficient Spiking Neural Network Inference](https://arxiv.org/abs/2612.18185)

**<font color=#1a73e8>作者：</font>** Yongqi Ding, Rui Zhang, Hanpu Deng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Spiking Neural Networks (SNNs) have long been plagued by inefficiency in multi-timestep iterative inference. Existing early exit methods rely solely on spatial metrics and ignore spike temporal dynamics, resulting in suboptimal efficiency-performance trade-offs due to redundant confidence accumulation and prediction drift. In this paper, we establish the asymptotic stability of SNN's predicted outputs, and show that temporal prediction consistency can serve as a quantitative stable convergence metric. Based on this insight, we construct a spatio-temporal joint metric that integrates multi-step temporal prediction consistency with instantaneous spatial confidence, enabling immediate exit upon stable convergence to eliminate temporal redundancy. Furthermore, we relax the rigid constraint of multi-timestep consistency to a convergence-aware dynamic threshold across timesteps, thereby proposing the Convergence-Aware Temporal Exit (CATE) framework as a generalized confidence-based early exit paradigm, with the standard fixed confidence threshold serving as a special case. Extensive experiments across various foundational SNNs in 1D, 2D, and 3D benchmarks validated the effectiveness and generality of the proposed CATE framework. Notably, on CIFAR10-DVS, CATE reduces average inference timesteps and energy consumption by 67.6% and 66.07% respectively, achieving 86.8% accuracy with only 3.24 timesteps and even outperforming full-timestep inference by mitigating prediction drift.

---


### 140. [CipherScope: Runtime Semantic Observability and Diagnosis for OpenFHE Programs](https://arxiv.org/abs/2612.18194)

**<font color=#1a73e8>作者：</font>** Kimon Antonios Provatas, Ilias Georgakopoulos-Soares, Samuel-Karim Elyes Benhamou  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Applications built using fully homomorphic encryption (FHE) schemes present several challenges for developers attempting to understand their execution. Traditional profiling tools identify where execution time is spent, but generally do not capture semantic properties relevant to the correctness and efficiency of encrypted programs. Examples include whether multiple rotations operate on the same ciphertext, whether generated evaluation keys are subsequently used, and how much of the configured multiplicative-depth budget is consumed during execution. Such properties are often best examined at runtime. We present CipherScope, a diagnosis and observability system for OpenFHE programs. CipherScope reconstructs program execution as a validated graph of ciphertext versions, state transitions, and provenance information. It applies a collection of conservative diagnostic rules to this graph to identify potential optimizations and configuration problems. Each rule records the evidence supporting its finding and provides an explanation when its preconditions are not satisfied. An additional focus of the system is measuring its observation boundary. Runs are assigned coverage classifications, and only completely observed runs are included in the evaluation. We evaluate CipherScope across CKKS, BFV, and BGV, measuring tracing fidelity and workload coverage. We also verify that instrumentation preserves program output for all three schemes. On a known-answer benchmark, the system detects all seeded positive cases without triggering on the hard negatives. On an independently authored workload corpus, six of eight adjudicated findings were considered actionable. Applying the corresponding changes produced speedups of up to 4x.

---


### 141. [EvaMM: Relational Evidence Access in Multimodal Memory for Long-Video Reasoning](https://arxiv.org/abs/2612.18196)

**<font color=#1a73e8>作者：</font>** Mingyue Yu, Tianyidan Xie, Yanlun Peng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-video reasoning requires locating specific details in extensive video content, where important moments can be buried among similar recurring activities. Distinguishing and interpreting these details often depends on related context, while complex questions may require bringing together related evidence from different parts of the video. We introduce EvaMM, a multimodal memory framework for relational evidence access during memory construction and retrieval. During construction, EvaMM groups mutually supporting observations around a shared focus into an Evidence Note, and dynamically organizes related Notes into an Event spanning a coherent activity. During retrieval, a match on either a Note or an Event summary returns the corresponding Event together with all of its Notes, providing related evidence from the surrounding activity. To retrieve evidence across events, EvaMM can use relations expressed or implied by the question to link multiple Event searches or anchor a search to previously retrieved instances. EvaMM outperforms the strongest baselines across three long-video question-answering benchmarks, achieving 78.6%, 78.0%, and 80.0% accuracy on EgoLifeQA, Ego-R1 Bench, and Video-MME (Long), respectively, with gains of 8.0, 4.7, and 2.3 percentage points. EvaMM also improves inference efficiency over the compared long-video memory systems, with fewer retrieval rounds and lower input token consumption per question.

---


### 142. [Quantitative Competency Referential Alignment for Curriculum-Labor Market Analysis](https://arxiv.org/abs/2612.18201)

**<font color=#1a73e8>作者：</font>** Amine Boulahmel, Gr{é}gory Smits  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Competency-based approaches structure curricula around the competences students are expected to acquire, yet competency referentials remain largely informal, heterogeneous, and difficult to compare quantitatively. This limits the ability of institutions to assess whether prescribed curricula remain aligned with the competences emerging from professional practice. This paper introduces a formal representation of competency referentials as problem-resource structures, capturing both the contextual nature of competences and the combinatorial role of resources in problem resolution. Building on this representation, we define quantitative indicators for comparing prescribed and operational competency referentials. The proposed alignment architecture reconstructs institutional referentials from open educational and occupational data, infers operational referentials from job-offer descriptions, and compares them through a common formal representation. The pipeline is instantiated on two programs from the French open data ecosystem, and a longitudinal case study illustrates how the proposed indicators characterize the temporal evolution of curriculum-labor market alignment. Robustness analyses across alternative semantic embedding backends show that the principal coverage and necessity indicators remain stable under implementation changes.

---


### 143. [A Conceptual Framework for Intelligent Dialogue Augmentation with Interactive Visual Scaffolds](https://arxiv.org/abs/2612.18203)

**<font color=#1a73e8>作者：</font>** Matthijs Jansen op de Haar, Tobias Stähle, Robin Shing Moon Chan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> We introduce a conceptual framework for intelligent dialogue augmentation using interactive visual scaffolds. Spoken dialogue helps people make tacit knowledge explicit, yet the subjective, experience-based nature of this knowledge makes it difficult to elicit and represent in a shared form. Visual scaffolds can support this process by helping participants surface and contextualize ideas and build mutual understanding. Our framework examines how dialogue informs these visual representations, how they support further elicitation, and how users and systems could share initiative in this process. To inform the framework, we conducted semi-structured interviews with nine practitioners in organizational consulting and healthcare about their dialogue practices, use of visual scaffolds, and the support they envisioned from mixed-initiative systems. Drawing on prior literature and the interviews, we characterize spoken knowledge externalization and the role of visual scaffolds. We identify eight challenges in surfacing, representing, and sharing knowledge through dialogue. Building on these challenges and practitioners' perspectives, we propose six formative design guidelines for mixed-initiative systems that use interactive visual scaffolds to support spoken knowledge externalization. We discuss these guidelines and opportunities for future applications.

---


### 144. [MiroHand: A Unified Multimodal Model for Egocentric Hand Reconstruction](https://arxiv.org/abs/2612.18207)

**<font color=#1a73e8>作者：</font>** Yifan Wu, Boran Wang, Zijing Yang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> To enable scalable embodied AI and human-centric learning, recent methods increasingly use 3D hands recovered from Internet videos and egocentric capture devices. Since these sources span heterogeneous cameras and sensors, a unified model that can handle all of them is essential. We present MiroHand, a unified multimodal framework for world-space, metric-scale, egocentric hand reconstruction. MiroHand uses a Mixture-of-Transformers to jointly reason over RGB images, depth, camera intrinsics, and extrinsics, and predicts each hand in a ray-aligned virtual camera, handling diverse camera models under a single formulation. This design enables a single framework to utilize different sensor information available in practical deployments. Experiments show that we achieve state-of-the-art absolute metric accuracy on multiple benchmarks.

---


### 145. [ObsOcc: Observation-Structured Gaussian Occupancy for Embodied Scenes](https://arxiv.org/abs/2612.18211)

**<font color=#1a73e8>作者：</font>** Yanheng Wen, Jing Yang, Yuehai Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Semantic occupancy prediction enables embodied agents to build 3D scene representations by integrating single-frame predictions into a streaming map. Existing ray-based Gaussian methods use rays for candidate sampling before independent regression, overlooking the relationships among candidates originating from the same pixel. For streaming mapping, dense Gaussian memory represents unknown space at high cost, while sparse variants leave primitive-free regions ambiguous between empty and unknown. We present ObsOcc, which preserves the projective structure of observations from decoding to mapping. Its Ray Decoder treats geometry-anchored ray candidates as structured Gaussian queries, allowing ray-wise interaction and query-specific multi-scale feature retrieval through self-attention and deformable cross-attention. For streaming mapping, ObsOcc voxelizes and discards frame Gaussians, then accumulates categorical predictions within an endpoint-and-path update range using a training-free Dirichlet update. A fixed voxel grid provides exact cross-frame correspondence without learned temporal refinement, and the update range separates supported empty voxels from unknown regions. ObsOcc achieves state-of-the-art performance, reaching 66.96 IoU and 61.74 mIoU on Occ-ScanNet, and 63.31 IoU and 57.12 mIoU on EmbodiedOcc-ScanNet.

---


### 146. [Robust Lithology Identification Across Unseen Wells and Missing Log Curves via Missingness-Explicit Dual-View Fusion](https://arxiv.org/abs/2612.18221)

**<font color=#1a73e8>作者：</font>** Yixin Wu, Haipeng Li, Jin Ning  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Well-log lithology identification is scored by an asymmetric penalty matrix, must answer every depth of a requested interval, and is routinely trained on curves that are partly absent. We show that a widespread preprocessing step, unbounded within-well interpolation, silently fabricates absent curves: on the FORCE 2020 benchmark it writes synthetic neutron and density values onto 33% and 17% of labeled test rows and 53% of labeled rows of spatially isolated wells, almost all as constant copies of an edge reading. We propose CWC-Fusion, a lithology identification system with four elements. A missingness-explicit representation interpolates only gaps of at most ten samples, keeps longer gaps missing, and replaces them with a learned token under curve-level dropout. An interval-aware dual view treats the interpreted interval as input and blends a full-well model, which adds interval-normalized channels to whole-well context, with an interval-cropped model. A confidence-weighted, penalty-soft-label objective aligns training with the scoring matrix. Gradient-boosted trees are fused in the log domain, and a single temperature calibrates the output; every weight is selected on validation wells. Under a well-isolated split of 118 wells, CWC-Fusion reaches a penalty of -0.469 on interpolation wells and -0.315 on extrapolation wells, outperforming ten published model families in all 20 comparisons on the rows they all answer. When every labeled row must be answered regardless of logged curves, it is best in eight of nine metrics on interpolation wells and seven on extrapolation wells, including eight families retrained on every row (accuracy 0.818 and 0.857 against at most 0.747 and 0.764). Controlled ablations over eight imputation and mask designs, and a prototype-attention test that led to its removal, delimit the method space.

---


### 147. [CrashDefNet: Autoregressive Crash Prediction on Finite Element Meshes with Contact and Material State in the Loop](https://arxiv.org/abs/2612.18233)

**<font color=#1a73e8>作者：</font>** Felix Stocker  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learned surrogates can predict a crash step by step on the finite element mesh, each state from the one before, with contact taken from the predicted geometry and the predicted material state fed back. Their autoregressive rollouts accumulate errors. A comparison of temporal prediction strategies by Akhare et al. on a design of experiments of an OpenRadioss bumper beam in a pole impact (135 runs) reports the highest accuracy for time-conditional prediction, competitive accuracy at minimal training overhead for one-shot prediction, and an unstable autoregressive rollout over 50 steps. This paper takes up this point on the same design. It presents CrashDefNet, open research software for learned crash simulation developed for the autoregressive scheme, and the physical modelling of the data it is built on: contact edges between the nodes of the shells, rebuilt from the predicted positions at every step; the signed distance to the analytic pole; the membrane and bending stress and the plastic strain, fed back as the state of the material; thickness and yield stress on nodes and mesh edges; and the vehicle as a rigid body. A MeshGraphNet-Transformer with 0.51 M parameters is trained on single steps with input noise, scheduled sampling and loss terms on edge stretch and vehicle velocity, in 7.3 h on one GPU. From the undeformed state it predicts the whole impact, 50 steps of 2 ms, in about 8 s per run. The validation error falls over the training, and in all 14 test runs the rollout does not diverge: over the 50 steps the error stays below the displacement the run has reached; the vehicle springs back in all 9 test runs in which it does in the simulation. Measured on graphs built from copies of its states, training and rollout steps fit graphs of 2.4 M nodes on one 16 GB GPU, with memory and time growing linearly with the nodes, and three GPUs train an epoch 2.6 times as fast as one.

---


### 148. [PTLUT-Fuse: Persistent State-Conditioned Lookup Dynamics for Efficient Infrared-Visible Video Fusion](https://arxiv.org/abs/2612.18234)

**<font color=#1a73e8>作者：</font>** Xilai Li, Chusheng Fang, Yang Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Infrared-visible video fusion must preserve thermal target responses and visible structures while allowing the fusion rule to evolve consistently with accumulated video context. Local temporal windows provide recent evidence, but for models without an explicit recurrent state or external memory, observations outside the active window no longer influence the current mapping through a persistent state pathway. A frame-wise lookup table (LUT) queried mainly by current observations has a related limitation: similar current inputs tend to access similar table regions regardless of the preceding video history. We therefore propose PTLUT-Fuse, an efficient framework that assigns different temporal authority to accumulated context and recent changes. A fixed-width spatial state recursively summarizes the processed video prefix and is encoded as a continuous coordinate of the Base Fusion LUT. Together with the current visible luminance and infrared response, this coordinate changes the accessed table entries and interpolation weights before the fused output is formed. Recent aligned deviations are handled separately: they query a Temporal Repair LUT to produce a bounded residual whose spatial amplitude is regulated by TrustGate. Persistent context thus selects the base fusion rule, whereas recent evidence is restricted to corrective influence. PTLUT-Fuse operates strictly causally with a temporal working set that does not grow with the number of processed frames. Experiments on multiple infrared-visible video datasets show that PTLUT-Fuse achieves superior fusion quality and temporal consistency over representative methods while improving downstream task accuracy.

---


### 149. [A Cycle-Consistent Generative Meta Learning Model Using Limited Data for Intelligent Fault Diagnosis](https://arxiv.org/abs/2612.18241)

**<font color=#1a73e8>作者：</font>** Wenjie Liao, Like Wu, Shihui Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> With the advancement of industrial technology, intelligent fault diagnosis methods have been increasingly adopted for condition-based maintenance (CBM). However, these methods typically rely on large-scale training datasets, while in practice, acquiring sufficient fault samples is often infeasible due to the rarity and unpredictability of fault occurrences. Therefore, this situation leads to the issue of fault diagnosis with limited data, which significantly impacts the diagnostic accuracy and reliability. To solve the mentioned problem, a novel fault diagnosis model CycleML-AC based on Cycle-GAN is proposed in this study. Within the model agnostic meta learning (MAML) framework, this method constructs multiple different training subsets based on different tasks, which can be defined as different transformation between normal samples and different fault samples. After that, the training subsets are utilized to train the base learner based on Cycle-GAN. To address the issue of insufficient learning, an auxiliary classifier has been introduced into the model as another base learner, which imposes a domain-consistent constraint on the generator. Besides, this method also introduces feature transformation to build new training and testing set. By merging the hidden features from the trained classifier, a more distinctive representation is achieved, thereby enhancing subsequent fault diagnosis. The effectiveness of the proposed method is validated on three cases for fault diagnosis purpose. The results also indicate that the proposed method outperforms other fault diagnosis methods.

---


### 150. [Transforming Commodity IP Cameras into Smart Biometric Vision Nodes: A Production Hybrid Edge-Cloud Architecture for Real-Time Face Recognition](https://arxiv.org/abs/2612.18253)

**<font color=#1a73e8>作者：</font>** Naqcho Ali Mehdi, Aamir Alir Drigh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Millions of commodity closed-circuit television (CCTV) and Internet Protocol (IP) cameras deployed across schools, enterprises, hospitals, industrial sites, retail stores, and residential campuses remain passive forensic recorders, whereas dedicated biometric terminals require costly hardware replacement and introduce entry bottlenecks. This paper presents TrackingFace (this https URL), a deployed commercial vision platform that transforms ordinary IP/CCTV cameras into intelligent, privacy-preserving facial recognition and anti-spoofing nodes using standard edge PCs. TrackingFace introduces a three-mode hybrid edge-cloud architecture executing CPU-optimized local neural recognition models in parallel with AWS cloud face recognition. On the edge, each camera feed runs an isolated detector (SCRFD-10G or YuNet), a configurable Gate Detection Zone (ROI), 5-point affine alignment (112x112), crowd-safe margin clamping, pose-aware multi-object tracking with best-shot selection, and a four-layer Presentation Attack Detection (PAD) gate combining handheld-spoof geometry, a self-unlocking static poster tracker, MiniFASNet V2 neural liveness, and passive skin-chrominance analysis. Selective Conv-only static INT8 quantization of AdaFace IR-101 delivers a ~9x CPU speedup (~55-65 ms vs. ~500 ms FP32) with cosine drift <= 0.013, alongside Apache-2.0 OpenCV SFace. A live Dual Shadow Benchmark Mode validates local accuracy and latency side-by-side against AWS cloud face recognition prior to zero-cloud-cost edge cutover. Production safeguards (ambiguity rejection, multi-pose enrollment checks, hardware-bound auth, offline queues, and ephemeral snapshots) generalize across attendance, enterprise access, healthcare safety, industrial mustering, smart retail, and residential security.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-286](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
