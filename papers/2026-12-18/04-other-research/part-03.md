# 📦 其他研究 | 2026年12月18日

> 本类共 **261** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-261](./part-06.md)

---

### 101. [SPECTRA: A Stereo Event Camera Driving Dataset for Multimodal Perception](https://arxiv.org/abs/2612.26043)

**<font color=#1a73e8>作者：</font>** Jihed Dachraoui, Anass El Moudni, Elsa Planterose 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event cameras offer a high temporal resolution and a high dynamic range, but driving datasets with stereo events and dense depth labels remain scarce. We present SPECTRA, a stereo event camera driving dataset recorded with two 1280x720 event cameras, a stereo RGB pair, a 32-beam LiDAR and an RTK-aided GNSS/INS. A GPS-aligned 20 Hz trigger exposes the RGB cameras and is recorded by the event streams. The release contains 26 curated sequences (24.8 min, 10.2 km) recorded by day, at dawn, at night and in tunnels, with 29,553 stereo RGB pairs, 25.7 billion events and 27,648 depth frames, provided wherever the LiDAR map is confirmed by the live scan. Each depth frame comes with the measured LiDAR points as sparse ground truth, a dense depth map filled from them, a per-pixel support map, a moving-object layer and the stereo disparity. Each sequence has its own calibration and a trajectory anchored to the GNSS/INS. We validate the dataset with established methods for three tasks: RGB depth estimation, LiDAR odometry, and stereo event-based depth estimation. Fine-tuning a stereo event network on SPECTRA reduces its disparity error by 33%, which shows that the labels are suitable for training as well as evaluation.

---


### 102. [ExtremeOceanBench: Benchmarking Global Ocean Forecasting Models Under Extreme Events](https://arxiv.org/abs/2612.26048)

**<font color=#1a73e8>作者：</font>** Ziyue Jiang, Zheng Jiang, Wei Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent advances in Artificial Intelligence (AI) have revolutionized ocean forecasting, enabling AI models to outperform leading physics-based numerical models. Meanwhile, climate change is driving increasingly frequent ocean extremes, such as marine heatwaves and low-oxygen events, which are characterized by rare occurrence, long duration, broad spatial coverage, nonlinear evolution, and compound occurrence. However, whether current AI ocean models remain reliable under such high-impact conditions remains largely unknown. In this paper, we present ExtremeOceanBench, a benchmark for evaluating global ocean forecasting models under comprehensive extreme conditions in operational settings. ExtremeOceanBench provides 10,133 spatiotemporal event objects spanning 18 event types across hydrographic, biogeochemical, and dynamical extremes. Beyond conventional forecasting accuracy, it evaluates model reliability from three perspectives: forecast performance, event-scale evolution, and physical process consistency. Experimental results reveal that forecast accuracy and physical process consistency degrade during specific extreme events, and that their spatial extent and evolution remain difficult to predict. We further identify substantial discrepancies between reanalysis and near-real-time datasets, highlighting challenges for operational deployment. ExtremeOceanBench advances the development of AI ocean forecasting systems for real-world high-stakes applications. The project repository is available at this https URL.

---


### 103. [Beyond Stability: Attention-to-MLP Interaction in Infinite-Depth Transformers](https://arxiv.org/abs/2612.26055)

**<font color=#1a73e8>作者：</font>** Zihan Yao, Ruoyu Wu, Tianxiang Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Standard Transformer blocks pass the attention output to the MLP. However, we find that the depth scaling used to stabilize residual accumulation can make this interaction vanish as depth increases, even though the architecture remains computationally sequential. We study this effect under Depth-$\mu$P and CompleteP residual scalings at initialization and during training (one gradient-descent update). By jointly controlling representation moments and weight-reuse responses, we identify sufficient stability conditions under which the interaction coefficient can remain order one independently of residual scaling. As a result, the accumulated interaction can remain order one as depth increases. By contrast, under the standard tied choice, the accumulated interaction decays as $O(L^{-1/2})$ for Depth-$\mu$P and $O(L^{-1})$ for CompleteP, where $L$ is the model depth. Consistent with this analysis, experiments support the predicted depth trends and show that suitable independent coefficients can retain interaction and improve learning over the tied baseline. However, we also observe that the performance gains are sensitive to the interaction coefficient. This leads us to explore input-dependent gates that adapt the interaction strength during training. In our comparisons, these adaptive gates indeed further improve performance, with signed SiLU and linear gates outperforming positive-only sigmoid gates. These findings motivate separating the interaction coefficient from residual scaling, enabling a model design choice between retaining interaction when beneficial for representation learning and using explicitly parallel blocks for concurrent computation.

---


### 104. [LeakChain: Detecting Sensitive Data Leakage Across Distributed Serverless Applications](https://arxiv.org/abs/2612.26063)

**<font color=#1a73e8>作者：</font>** Maryam Rostamipoor, Aliakbar Sadeghi, Michalis Polychronakis  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Serverless applications routinely handle sensitive data such as API keys, access tokens, and database credentials, which flow across functions via queues, storage buckets, databases, and other services. Existing static analysis tools are not designed to track sensitive data across these service boundaries, nor do they account for potential misconfigurations of the cloud resources through which data flows. We present LeakChain, a static analysis framework that detects sensitive data leakage in serverless applications by combining taint tracking with Infrastructure-as-Code (IaC)-derived execution semantics and resource security configurations. LeakChain extracts function trigger relationships and misconfiguration annotations from IaC templates, and uses them to augment a unified taint analysis that tracks sensitive data across intra-function, inter-function, and service-mediated paths. We implemented LeakChain on top of CodeQL for Python-based AWS Lambda applications deployed with the Serverless Framework and AWS SAM, and evaluate it on LeakBench, a purpose-built benchmark comprising 36 serverless applications, as well as 1,698 real-world multi-function, multi-service applications from GitHub. LeakChain achieves 100% precision and 92.4% recall on LeakBench, and detects 1,170 sensitive data exposure flows in the real-world study, 880 of which are manually confirmed (75.2% precision). Nearly half of the detected flows (44.2%) cross function or service boundaries, exposures that are invisible to conventional code-only analysis, while 83% of the applications that deliver sensitive data to a cloud service send it to at least one resource their own IaC leaves insecurely configured.

---


### 105. [Bit-Exact INT8 Requantization with Sparse Corrections](https://arxiv.org/abs/2612.26065)

**<font color=#1a73e8>作者：</font>** Yuntian Chen, Tianpei Lu, Jingjuan Yu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Integer inference and proof compilers commonly implement requantization with a multiplier and a shift, but a deployed kernel may round a floating-point intermediate before producing the integer code. We give an exact test for when a single multiplier suffices. For accumulators of magnitude at most 2 to the power of 24, we prove that the stored multiplier needs at most one point correction per output threshold. An independent checker verifies the resulting integer map. A single multiply and shift suffices for 1,526 of 1,794 sampled channels in four ONNX classifiers. For 141 channels, even a real slope and offset fail; in 131 of these cases, three legal layer inputs prove impossibility. On the 3,925-image Imagenette validation split, replacing only stem requantization by exact rational scaling changes a unique winning class on 22 EfficientNet-Lite4 images and 95 MobileNetV2 images in ONNX Runtime. On MobileNetV2, the certified plan matches all 1.58 billion ONNX Runtime stem codes and differs from an OpenVINO CPU deployment at four codes. Our certified arithmetic reduces constraints by 20.2% on matched scalar circuits and 18.8% on a complete digit classifier, without an observed reduction in median Groth16 proving time.

---


### 106. [A Network Calculus Framework for Worst-Case Adversarial Defense Guarantees in Lightweight Network Intrusion Detection Systems](https://arxiv.org/abs/2612.26068)

**<font color=#1a73e8>作者：</font>** Md Mehedi Hasan, Rafiqul Islam, Quazi Mamun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Machine-learning-based network intrusion detection systems (NIDS) are usually judged by recall and precision. These flow-count metrics can stay almost unchanged while the volume of undetected malicious traffic varies greatly. This paper bounds that volume in the worst case using network calculus. We model the adversary as any traffic process with a bounded burst and rate, and the detector as a system with a guaranteed service rate. From this model we derive a closed-form bound on the undetected malicious backlog and a bound on the detection delay. We prove that the delay bound decreases strictly as the service rate grows. Motivated by this result, we propose an adaptive detection threshold that depends on payload size. Its service rate is never lower than that of a static threshold, even if the adversary manipulates payload size. We evaluate the policy on two datasets, four detector architectures, a Raspberry Pi 5 and six crafted evasion attacks. It never increased the median backlog. It reduced the backlog by 25.8-100% in the five scenarios where the static policy leaves a backlog, at a precision cost of at most 0.23 percentage points. The gain in the delay bound is small (0.89%) and not statistically significant. Under crafted evasion, the policy caught up to 67.4% of the flows that evaded the static policy. Finally, a hardware-grounded check finds one case where the stability condition fails, so no finite bound exists.

---


### 107. [Conditional Generative Alignment for Non-Aligned RGB-T Tracking](https://arxiv.org/abs/2612.26086)

**<font color=#1a73e8>作者：</font>** Binxin Luo, Haorui Zuo, Meihui Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Leveraging complementary visible (RGB) and thermal infrared (TIR) signals, RGB-T tracking promises robust results. However, it must rely on precise spatial correspondence between the two modalities. In practice, sensor displacement and platform motion often lead to poor correspondence, thereby neutralizing RGB-T tracking benefits. To address that, existing approaches either estimate explicit geometric transformations, which become unreliable under complex misalignment, or rely on tracker-specific implicit fusion strategies, which lack generalization. We address this bottleneck by developing a first-of-its-kind method that reformulates cross-modal alignment as a conditional feature generation problem, and introduce Conditional Generative Alignment (CGA). Conditioned on RGB and TIR inputs, CGA reconstructs an RGB-referenced pseudo-TIR representation from a Gaussian latent, enabling flexible thermal feature reorganization under large or locally varying misalignment. To improve conditional generation, CGA introduces two key components: (i) Template-relative Correspondence Prior, which exploits search-template interactions to guide feature reorganization, and (ii) Structural Feedback Alignment, which employs Mamba-based discrepancy modeling to correct residual structural inconsistencies. A lightweight adapter enables CGA to integrate seamlessly with various RGB-T trackers without modifying their fusion or prediction modules. We establish the efficacy of our approach with an extensive evaluation, improving the precision rate by 6.1% on a strong baseline on challenging datasets while maintaining practical online tracking speeds.

---


### 108. [Task-Importance-Guided Semantic Image Transmission for UAV Reconnaissance](https://arxiv.org/abs/2612.26104)

**<font color=#1a73e8>作者：</font>** Guang Li, Yanbo Li, Jianjun Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Small objects can occupy few pixels in aerial images, yet their reconstruction matters for downstream detection. On bandwidth-limited unmanned aerial vehicle (UAV) links, image-level coding objectives give these regions no explicit priority, while an external saliency model or a diffusion sampler adds to the onboard workload. We propose a semantic image codec that learns regional importance during training. A box-supervised estimator with 0.558 million parameters weights the distortion term. A single training parameter, mix, interpolates between uniform and importance-weighted distortion while the entropy model estimates the rate independently. The deployed encoder requires neither the estimator nor a detector. On the COCO subset, the task-oriented settings reduce target-region learned perceptual image patch similarity (LPIPS) by 3.0% to 7.6% relative to the variant without importance weighting. Background LPIPS changes by at most 3.5%, and bitrate stays within 7% of that variant. At mix=0.5, average precision (AP) retention reaches 51.6%, compared with 43.3% for the variant. On UAV imagery, our codec exceeds ResULIC by 2.72dB in peak signal-to-noise ratio (PSNR) at a comparable bitrate and matches HiFiC in multi-scale structural similarity (MS-SSIM) at about 66% lower bitrate. In channel simulations, giving the hyperprior stronger Bose--Chaudhuri--Hocquenghem (BCH) protection yields zero observed image losses at the tested signal-to-noise ratios (SNRs) of $6$~dB and above, using 23.5% fewer transmitted bits than uniform strong protection.

---


### 109. [Closing the Loop: Training-Aware Active Preference Querying for Offline Preference-Based RL](https://arxiv.org/abs/2612.26113)

**<font color=#1a73e8>作者：</font>** Lirong Zhou, Qin-Wen Luo, Yi-Chen Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Offline preference-based reinforcement learning (PbRL) learns reward functions from offline datasets and limited preference annotations, avoiding manual reward design and additional environment interaction. Existing offline PbRL methods typically decouple preference querying from policy optimization, focusing on reward modeling and offline policy learning given a fixed preference dataset. However, the coverage of the preference set fundamentally constrains the attainable policy performance, while a static set may fail to match the evolving supervision needs of the learned policy. To address these two challenges, we introduce an active learning perspective that formulates offline PbRL as a closed-loop learning process and propose Training-Aware Active Preference Querying (APQ). APQ distributes a fixed query budget across multiple rounds, allowing preference querying to adapt to the changing needs of policy training. At each round, APQ selects preference comparisons by jointly considering Preference Coverage and Behavior-Support Mismatch. Preference Coverage promotes representative supervision in undercovered regions of the offline dataset, whereas Behavior-Support Mismatch provides informative comparisons for regions where actions favored by the current policy receive insufficient support from the behavior data. A controlled GridWorld study demonstrates the complementary effects of the two criteria. Experiments on D4RL and Meta-World show that APQ improves query efficiency and downstream policy performance over existing offline PbRL methods.

---


### 110. [Distribution-free learning by ordinary SGD can require superpolynomial dimension in fixed features](https://arxiv.org/abs/2612.26136)

**<font color=#1a73e8>作者：</font>** Zhengbin Chen, Yunsen Liang, Xinyu Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We construct a sequence of Boolean hypothesis classes that are learnable under every input distribution by fully connected, bias-free ReLU networks with independent Gaussian initialization, using single-example logistic SGD. All weights are updated simultaneously at one fixed learning rate, with architecture and hyperparameters independent of the target and the input distribution. Taking the sign of the average network score over the second half of training yields expected classification error tending to zero uniformly over targets and distributions. For these classes, exact dimension complexity (the minimum dimension of a shared feature map in which every target is represented exactly by a linear classifier) exceeds every fixed polynomial in $ST$, where $S$ is the parameter count and $T$ is the number of SGD updates. The learner uses a quasipolynomial parameter-step budget in the input dimension, and the separation already holds at fixed constant learning error. We resolve in the negative the ordinary-SGD formulation of the COLT 2026 open problem of Feldman, Kamath, and Srebro.

---


### 111. [Which Fields Need a Solve? Auditing Confidence Scores for Neural Operators](https://arxiv.org/abs/2612.26149)

**<font color=#1a73e8>作者：</font>** Cheng Chen, Yi Xu, Wenzhuo Lei 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Which neural operator predictions should a solver check? We compare verification policies on fixed predictions. We select two policies for similar pressure risk and different discharge errors. On 20,000 new Darcy fields they exchange 45.6% of their solver slots and leave mean discharge errors of 2.62% and 2.77%. At a 20% quota, equation defects recover the most field error on average in all four tasks, yet lead on only one of four physical observables. On 64^3 phase fields, propagating a dense covariance through free energy raises the share of free-energy loss recovered from 13.17% to 25.55% at the same 100 checks. Partial solves introduce a second reversal. In a dielectric scattering replay at a mean cost of 2 ms per arrival, residual screening recovers 1.37% of field loss, below random selection at 4.32%. A policy trained to predict recoverable error reaches 9.36%. We provide case-level scores and replay code to evaluate these choices at fixed quotas, mean costs and deadlines.

---


### 112. [Light-Cone Monte Carlo: Exact Batched Incremental Inference of Message-Passing Networks inside Metropolis Chains](https://arxiv.org/abs/2612.26150)

**<font color=#1a73e8>作者：</font>** Haipeng Yuan, Ruge Zhang, Haozhi Han 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Metropolis sampling with a graph neural network requires many energy evaluations, each of which may change the inputs to the next. We introduce Light-Cone Monte Carlo, a method that evaluates local edits in parallel and retains intermediate features across acceptances and rejections. For an L-layer network with one-hop updates on a fixed graph, we prove that edits more than 2L hops apart can share a cache snapshot. Committing any accepted subset restores the exact cached features of a fresh forward pass, and a nonlinear readout of a pooled summary requires only the acceptance tests to run in order. Across seven interatomic potentials, double-precision energy differences agree with full evaluation to within 3x10^-9 eV. On a 128,000-atom alloy, caching intermediate features reduces steady-state time per trial by 3.2-8.8x over optimised local recomputation across four potentials in both double and mixed precision.

---


### 113. [PuzzleGS: Learning Editable Texture Atlases from Object-Centric 3D Gaussian Splatting](https://arxiv.org/abs/2612.26152)

**<font color=#1a73e8>作者：</font>** Chengkun Li, Kai Chen, Shi Qiu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) supports high-quality reconstruction and real-time rendering, but its appearance is stored in unstructured per-primitive attributes rather than a coherent texture map, making object-level texture editing difficult. We present PuzzleGS, an editable representation that organizes surface-aligned Gaussians as adaptive puzzle pieces in a shared canonical texture atlas. Starting from a pretrained 3DGS, we learn a distortion-aware bidirectional mapping between its frozen reconstructed geometry and the atlas domain. A customized rasterizer performs per-pixel atlas queries within each surfel footprint using a Jacobian-based texture-coordinate approximation. PuzzleGS factorizes appearance into shared albedo, per-surfel shading, and view-dependent spherical-harmonics residuals, while local alpha textures control surfel support. A residual surfel layer recovers localized details that are poorly represented by a single atlas. Texture replacement and painting therefore modify only the global atlas, preserving geometry and the remaining appearance factors without retraining. Experiments demonstrate more coherent multi-view editing and visibly lower texture distortion than Texture-GS, while retaining rendering fidelity close to reconstruction-oriented Gaussian baselines.

---


### 114. [DiffuSchEd: Encoder-only Diffusion for Job Shop Scheduling in Latent Solution Space](https://arxiv.org/abs/2612.26156)

**<font color=#1a73e8>作者：</font>** Xiangjie Xiao, Ziwei Huang, Ni Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Job Shop Scheduling Problem (JSSP) is a classical combinatorial optimization task characterized by heavily coupled precedence and machine capacity constraints. While recent learning-based methods in scheduling follow either sequential construction or iterative improvement paradigms, they are typically implemented with decoder-only or encoder-decoder frameworks that interleave step-wise neural decisions with scheduling environment interactions, limiting efficient refinement of complete solutions. In this paper, we address this limitation by proposing DiffuSchEd for JSSP. We formalize its underlying encoder-only learning pipeline, which predicts complete solution representations in a latent solution space and maps them to feasible solution space through decoding. We instantiate this framework using the operation relations of a disjunctive graph and jointly design three interdependent components around this representation (solution encoding, decoding strategy, and training objective). For this instantiation, we adopt discrete diffusion with a denoiser parameterized by an edge-aware Transformer to progressively refine these representations over multiple inference steps. Across open benchmarks, DiffuSchEd consistently outperforms strong learning-based baselines and achieves state-of-the-art performance.

---


### 115. [LIVoice-Simul Technical Report](https://arxiv.org/abs/2612.26159)

**<font color=#1a73e8>作者：</font>** Hao Guo, Wenqiang Liu, Zeyang Song 等 25 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We introduce LIVoice-Simul, an open-weight family of end-to-end streaming models for simultaneous speech-to-speech translation. The 0.6B model translates between Chinese and English, and the 4B model supports ten directions across Chinese, English, Japanese, and Korean. Both use a Thinker--Talker architecture with explicit read/write decisions. A gated bridge passes committed text and contextual states to the Talker, and a causal acoustic backend renders speech in the source speaker's voice. A five-stage training curriculum teaches the models to maintain prosody across consecutive commits. At inference time, asynchronous queues coordinate streaming generation, RelayCache bounds the 4B model's cache memory, and an adjustable write threshold controls startup latency without retraining.
A translation can start promptly and still stall mid-phrase. We introduce \textbf{FluentS2STBench}, a benchmark for playback continuity covering 13 subsets of RealSI, ACL~60/60, and FLEURS. Its core metric, the Grammar-Aware Pause Score (GAP), measures excess silence in seconds per 100 non-whitespace characters. GAP allows longer pauses between sentences than within words.
LIVoice-Simul 4B ranks first or second by GAP on 12 of 13 subsets and achieves the lowest GAP in both directions into Korean. It averages 23.17 ASR-BLEU across ten FLEURS directions and ranks first in speaker similarity and prosody preservation on ACL~60/60 English-to-Chinese. On RealSI, the 0.6B model delivers first audio in a median of 1.33~s for English-to-Chinese and 1.38~s for Chinese-to-English.

---


### 116. [Seeing Rooms as Lines: Online Floorplan Reconstruction from Unposed RGB Streams](https://arxiv.org/abs/2612.26163)

**<font color=#1a73e8>作者：</font>** Seunghan Paek, Sung Rok Kwon, Juyong Jeong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online multi-room layout reconstruction from sequential monocular RGB observations is challenging due to incomplete structural evidence, camera pose errors, and inconsistent depth scales. We propose a floorplan-centric framework that incrementally constructs a global vector floorplan without pre-estimated camera poses. Learned structural lines provide bearing constraints toward architectural landmarks, while depth-derived wall observations constrain wall orientation and position in a shared gravity-aligned 2D representation. These complementary observations are jointly optimized to refine global wall geometry, camera poses, and frame-wise depth scales. For incremental reconstruction, uncertainty-guided optimization selectively updates immature walls and their observing camera poses while keeping mature wall orientations and offsets fixed during regular updates. Wall merges or newly introduced loop constraints trigger broader optimization with adaptive expansion. After processing the complete sequence, a final global optimization refines the floorplan, while both online and final maps are retained. Connected multi-room layouts are recovered from the reconstructed floorplan. Using per-room ground-truth heights for 3D evaluation, our method achieves 3D IoUs of 85.7% and 61.8%, with Chamfer distances of 0.276m and 0.49m, on ASE and ScanNet++, respectively.

---


### 117. [SurgTTE: Distributional Time-to-Event Modeling for Online Surgical Workflow Anticipation](https://arxiv.org/abs/2612.26170)

**<font color=#1a73e8>作者：</font>** Weiyao Tao, Nisarg A. Shah, Dehshini Ali 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Surgical workflow anticipation, which involves predicting which step occurs next and when, is critical for proactive operating room assistance. Existing methods typically rely on regression for remaining-time prediction, yielding point estimates that do not represent ambiguity in the next event or its timing. We introduce SurgTTE, an online framework that reframes surgical workflow anticipation as discrete time-to-event distributional modeling. In one forward pass, SurgTTE predicts the current step, a competing-risks joint distribution over next-step identity and transition time, and, when completion labels are available, a distribution over time to the end of the current step. These distributions also provide confidence scores without test-time sampling or ensembling, adding no inference cost. Under matched representations, SurgTTE improves next-step accuracy by 6.6 and 6.8 points on the two public cataract datasets and by 14.6 points on Cholec80-40/40. On the highly variable D99 dataset, it improves next-step accuracy from 28.8% to 60.1% over Trans-SVNet and reduces timing error by 21.7% against its feature-matched regression counterpart.

---


### 118. [Decoupled Backbone Adaptation and Adapter Recovery for Modality-Incremental and Lifelong Person Re-Identification](https://arxiv.org/abs/2612.26180)

**<font color=#1a73e8>作者：</font>** Yongtai Deng, Jialong Zuo, Hanyu Zhou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing lifelong person re-identification (LReID) studies mostly assume a single visible modality or a fixed cross-modal setting, overlooking practical Modality-Incremental Person Re-Identification (MI-ReID) deployments where diverse query modalities arrive progressively. Under such large cross-modal shifts, coupling new-task adaptation with retention constraints on a shared backbone severely restricts model plasticity. We find that historical capabilities are not permanently lost after unconstrained backbone updates, but can be recovered post-hoc by realigning task-specific encoding pathways using shared visual inputs. Accordingly, we propose Backbone Adaptation and Adapter Recovery (BAAR) to decouple historical recovery from new-task adaptation. BAAR first freely adapts the shared backbone to the current task without retention constraints, preserving full plasticity. It then freezes the backbone and reuses the RGB images readily available at each stage as proxies to train lightweight paired adapters against the previous-stage model, restoring historical pathways while maintaining compatibility with fixed galleries. To systematically evaluate MI-ReID, we establish MI-Bench, a six-stage benchmark supporting both standard and re-indexing-free retrieval protocols. Extensive experiments on MI-Bench and established LReID benchmarks show that BAAR achieves strong adaptability and near-zero forgetting, surpassing the strongest MI-Bench competing method by 20.07% and 21.40% in mAP under the two protocols. The code and benchmark will be made publicly available at this https URL.

---


### 119. [PhiMixer: Forecast-Origin Phase Conditioning for Long-Term Time-Series Forecasting](https://arxiv.org/abs/2612.26191)

**<font color=#1a73e8>作者：</font>** Sumit Satishrao Shevtekar, Chandresh Kumar Maurya  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multivariate time-series forecasting involves temporal and cross-channel dependencies whose dynamics can vary across recurring cycles. We investigate whether forecast-origin phase can serve as a conditioning signal for adapting forecasting transformations to the underlying rhythmic state. We introduce PhiMixer, a lightweight phase-conditioned architecture that separates learnable multi-period cyclic components from the input and uses forecast-origin phase to modulate temporal and cross-channel processing. Its rhythm-aware relative attention (RRF) captures periodic temporal structure, while the Phase-Informed Low-Rank Channel Mixer (PILCM) generates phase-dependent low-rank channel transformations without dense O(C^2) interactions. PhiMixer achieves the best average MSE on 6 of 12 benchmarks and the best average MAE on 8 of 12 benchmarks among the compared methods. Ablation studies show that active phase conditioning provides consistent gains, particularly on periodic traffic data, with conditioning consistently outperforming phase-as-feature concatenation. With approximately 126K parameters and linear channel scaling, PhiMixer offers an efficient approach to phase-aware long-term multivariate forecasting.

---


### 120. [Safe but Not Certified: The Calibration Cost of a Risk-Controlled Stopping Policy](https://arxiv.org/abs/2612.26192)

**<font color=#1a73e8>作者：</font>** Yuexin Wu, Vasile Rus  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A test that rarely certifies unsafe stopping policies can also fail to certify safe ones. In a clinical replay with 367 cases, the same exact test certifies the cheapest safe deterministic rule with probability 0.10, another deterministic rule with 0.85, and a randomized policy with 0.86. We derive the information $I$ per case against violations of the risk or coverage target. For strictly safe policies with nondegenerate outcomes and $0<I<\infty$, the optimal mean time to almost-sure certification is asymptotic to $\log(1/\delta)/I$ as the false certification limit $\delta$ vanishes. Across 40 clinical policies, Hoeffding-Bentkus tests needed a median of 1.43 times as many cases as the exact test for 90% power. For randomized policies, complete episodes reveal what every rule would have done. Near a binding constraint, information increases by a factor of about $1/(1-s)$ when rule selection accounts for a fraction $s$ of the variance in that constraint's score. In the clinical replay, complete episodes reduced mean certification time from 406 to 375 cases under sequential betting, yet the exact outcome test was more powerful at 367 cases. In a controlled example with known restrictions on joint outcomes, complete episodes achieved 97.2% power at 150 cases, above the 94.6% bound for every valid test seeing only the selected rule and its outcome.

---


### 121. [A Benchmark and Physics-Aware Framework for Joint UAV Low-Light Enhancement and Deblurring with Flight-State Priors](https://arxiv.org/abs/2612.26193)

**<font color=#1a73e8>作者：</font>** Ronghua Xu, Jin Xie, Jing Nie 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Low-light UAV imaging couples insufficient illumination with motion blur, as longer exposures amplify motion blur and produce spatially varying blur governed by viewing geometry and flight states. Despite advances in joint low-light enhancement and deblurring, UAV-specific benchmarks remain scarce, and existing restoration methods largely overlook readily available flight states. We introduce UAV-DarkBlur, the first benchmark for joint low-light enhancement and deblurring of UAV images with frame-aligned flight logs. It comprises 20,901 synthetic image pairs and 1,048 real images covering diverse scenes and flight conditions. Building on this benchmark, we propose UAV-DBIR, a lightweight physics-aware network combining frequency-aware enhancement with flight-state-guided deblurring. Its Dual-Band Amplitude Modulator (DBAM) independently adjusts global luminance and local contrast, followed by low-rank denoising to suppress amplified noise. For deblurring, flight-state parameters inform a directional blur kernel set and image-specific geometry maps encoding depth-dependent translational and position-dependent rotational image motion. These complementary priors guide spatially adaptive inverse filtering through a Geometry Kernel Modulator (GKM). Experiments demonstrate superior restoration on the synthetic subset with the fewest parameters among the compared state-of-the-art methods, alongside competitive restoration on real captures. Improved downstream vehicle detection further supports flight-state-guided restoration as a new paradigm for UAV vision.

---


### 122. [InfraGen: Metric-Anchored and Morphology-Consistent Generative 3D Reconstruction of Roadside Infrastructure from Sparse Street-view Images](https://arxiv.org/abs/2612.26194)

**<font color=#1a73e8>作者：</font>** Chong Liu, Mingyu Xie, Yang Jia 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing roadside infrastructure from street-view imagery supports urban mapping and infrastructure inventory, but sparse viewpoints and occlusion limit the geometric completeness of conventional multi-view reconstruction. Single-view 3D generative models can infer complete shapes from partial observations, yet their outputs remain unscaled and morphologically inconsistent across repeated instances. We propose InfraGen, a test-time optimization framework that combines generative shape completion with geometric constraints to recover metric-anchored and morphology-consistent roadside infrastructure without retraining the generative model or requiring LiDAR as reconstruction input. InfraGen selects a reliable primary view for SAM3D-Objects initialization, aligns the generated object through differentiable multi-view rendering with two complementary objectives, view-space projective alignment and metric-space spatial anchoring, and applies consensus-driven skeleton unification with per-instance multi-view consistency verification to transfer reliable exemplar structures across morphologically similar instances. Experiments on the Shanghai, Wuhan, and Nanjing subsets of WHU-Infra3D (2,846 valid objects across 10 infrastructure categories) show that InfraGen reduces the overall micro-averaged Chamfer Distance from 0.1113 m to 0.0767 m (macro-averaged from 0.1382 m to 0.0729 m) and increases the reconstruction success rate (CD < 0.5 m) from 83.59% to 96.49% (SR@0.1 m from 51.65% to 79.13%) under sparse street-view conditions, while running 20.2\times faster than known-pose COLMAP.

---


### 123. [Level-Aware Consistent Multilevel Map Translation From Satellite Imagery](https://arxiv.org/abs/2612.26200)

**<font color=#1a73e8>作者：</font>** Ying Fu, Zheng Fang, Linwei Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> With the rapid development of remote sensing technology, we can get high-quality remote sensing images. They contain rich cartographic information and make it possible to translate remote sensing images into maps quickly and conveniently by using the deep learning technique. However, existing methods either only focus on the generation of single-level remote sensing images to maps, or do not fully consider the challenges of the generation of multi-level remote sensing images to maps and tackle them. In this paper, we propose a novel level-aware fusion network for the remote sensing based multi-level map generation task. The proposed method aims to tackle three challenges of this task, including the large domain gap, level-dependent content differences, and main content consistency. To deal with the large domain gap, we propose to generate maps in a coarse-to-fine way. Specifically, we first employ a map element extractor to extract the main geographic element feature from remote sensing images, which is helpful to keep the main content consistency. Secondly, we take a variety of information as inputs to improve the result of a render generator. The remote sensing image, level label, and feature are fed together into a render generator to generate the preliminary map. Thirdly, we design a level classifier to further explore the different levels of the map, which can well keep the level-dependent content differences. Finally, we design a multi-level fusion generator to generate a consistent multi-level map from the multi-level preliminary map, which further ensures the main content consistency. In addition, we collect a high-quality multi-level dataset for this task. Experimental results show that the proposed method provides substantial improvements over the current state-of-the-art map generation methods in terms of both objective metric and visual quality.

---


### 124. [Digital World Models: Foresight on Cloud by Learning the Physics of Infrastructure](https://arxiv.org/abs/2612.26213)

**<font color=#1a73e8>作者：</font>** Annah Augier, Arthur Chevalier, Benjamin Rey 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce Digital World Models (DWMs), a family of novel world models that learn the physics of clouds. Cloud infrastructure downtime already costs hundreds of billions of dollars a year, while AI agents are increasing system failures and security breaches at machine speed, making maintenance challenging. Existing solutions rely on observability and are reactive. They detect incidents only after they happen. World models let physical AI predict consequences of actions, in the real world (e.g., robotics and self-driving cars). In the cloud, we model system load, API calls and telemetry as a dynamical system. We present two DWMs: (1) cloud-1, a latent predictive model, designed to learn how an environment responds to users and agents, predicts events ahead of time to prevent incidents and maintain systems in a healthy state. (2) cloud-g, a diffusion model that generates realistic cloud scenarios and serves as a simulator. We evaluate them, in a first study, on scenario workloads run on real infrastructure, always on environments or sessions unseen in training. Both DWMs, with 1.3M and 8.0M parameters respectively, outperform 29 forecasting models run in more than 50 configurations, including state-of-the-art time-series foundation models (up to 2.5B parameters) given covariates and fine-tuned when possible. The specificity of infrastructure data makes this problem uncharted. DWMs are paving the way with next-gen intelligence to provide foresight to clouds.

---


### 125. [Adaptive Knot Quantization with Usage-Weighted Error for Efficient Look-Up Table Compression in Image Super-Resolution](https://arxiv.org/abs/2612.26217)

**<font color=#1a73e8>作者：</font>** Yuheng Xu, Jie Liu, Tong Lu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Look-Up Table (LUT) based methods have emerged as a promising paradigm for efficient image super-resolution by replacing expensive convolution operations with fast memory lookups. However, the storage requirements of LUT-based models remain a critical bottleneck for deployment on resource-constrained edge devices. The state-of-the-art LUT-based method, ShiftLUT, uses Error-bounded Adaptive Sampling (EAS) to compress individual LUTs by selecting a uniform sampling stride under a per-LUT error tolerance, but its uniform stride assumption ignores the curvature of learned LUT functions and its error calculation ignores the query frequency distribution across input indices. In this paper, we propose two novel methods to compress LUTs. First, Adaptive Knot Quantization (AKQ) replaces uniform-stride quantization with adaptive knot placement, allocating more samples where the LUT function exhibits high curvature and fewer where it is near-linear. Second, Usage-Weighted Error (UWE) enhances the interpolation error calculation with a query-frequency-weighted error objective, so rarely queried indices do not dominate the compression decision. Combining our proposed AKQ and UWE with EAS reduces LUT storage from 107.52 KiB to 33.38 KiB-a 69.0% reduction-with almost no PSNR drop.

---


### 126. [Variational Wrapper for Predictive Resampling](https://arxiv.org/abs/2612.26240)

**<font color=#1a73e8>作者：</font>** Deukhwan Cho, Yejoon Yoon, Mohammad Emtiyaz Khan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predictive resampling can enable principled uncertainty quantification for neural networks by repeatedly imputing future data, without explicitly specifying a prior and likelihood. The martingale property is central to this approach, as it ensures that the resampled predictions converge to a stable belief state and remain centered at the current prediction on average. However, there remains a substantial gap between theory and practice. One issue with recent applications is that resampling can violate this property, causing the predictions to drift under the model's own generated data. Here, we propose a simple fix to this via the variational wrapper. The wrapper leaves the original model and resampling intact and only uses the resampled future to construct an auxiliary sequence of variational distributions that quantifies uncertainty about the forecaster's predictive parameter at a given query, such as a predictive mean or class probabilities. We show that, under an exponential-family assumption, its natural parameters not only form a martingale centered at the current prediction but also admit a simple closed-form online update. Convergence in total variation is also possible under additional conditions. Across several regression and classification tasks, we demonstrate that the wrapper preserves the predictive quality of the pretrained forecaster while providing better uncertainty quantification.

---


### 127. [Tree Score Model](https://arxiv.org/abs/2612.26248)

**<font color=#1a73e8>作者：</font>** Florent Jacquemard  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Tree structures provide a natural representation of music notation, particularly regarding rhythmic aspects, as they capture hierarchical organization and relationship with metre. In this paper, we propose a representation based on Directed Acyclic Graphs (trees with shared nodes) that encodes all temporal information exclusively within the graph structure, while node labels, drawn from a finite alphabet, carry only non-temporal attributes. Based on this clear separation between types of content, we propose the application to such structures of theoretical tools from the domains of tree and graph rewriting rewriting, formal languages, and tree metrics. Finally, we briefly illustrate how this model serves as an Intermediate Representation for addressing challenging problems in music score comparison and automatic music transcription.

---


### 128. [Lorikeet: A Unified Multimodal Model for Panoramic Photography, Perception, and Editing](https://arxiv.org/abs/2612.26249)

**<font color=#1a73e8>作者：</font>** Junsong Zhang, Ziyang Wang, Zhijie Shen 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Consumer dual-fisheye panoramic cameras have made panoramic capture widely accessible, yet existing pipelines typically require stitching images before passing them to separate downstream models, each of which must independently handle the inherent panoramic properties (\textit{e.g.}, horizontal continuity and geometric distortion). Although some panoramic models support multiple tasks, they rely on stitched equirectangular projection (ERP) inputs, leaving dual-fisheye stitching as a separate step, and cover limited types of tasks. We present Lorikeet, which incorporates panoramic photography tasks like stitching, and further bridges panoramic perception and editing, making it the first multimodal model to unify 13 tasks in the panoramic community. The model unifies panoramic vision tasks through prompt-guided generation on an ERP canvas and supports panoramic language tasks through view-consistent text generation across spherical orientations. Beyond unifying these tasks, Lorikeet extends input format to camera-native, unstitched dual-fisheye views while remaining compatible with a single ERP image. All tasks and both input formats share the same framework, without task-specific output heads or adapters. We also build a panoramic multi-task dataset for joint training. Our results on the constructed test set and public benchmarks demonstrate competitive performance compared with the specialized models. To promote the development of the panoramic community, we will release the code, model, and dataset.

---


### 129. [The Geometric Origin of Grokking: Accelerating Generalization via Active Structural Reorganization](https://arxiv.org/abs/2612.26251)

**<font color=#1a73e8>作者：</font>** Kefei Tao, Zhang Zhang, Mingze Qi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Grokking, the phenomenon where models suddenly generalize long after overfitting training data, remains a puzzling challenge in neural network dynamics. Through mechanistic analysis, we find that this transition is fundamentally driven by a structural reorganization of token representations, with the onset of grokking entailing a shift toward a well-defined geometry, and reveal the model's distinct understanding of data's dual characteristics. Building on these geometric insights, we propose R2G (Repel-to-Grokking) Loss, an active intervention that reshapes the representation manifold by enforcing structural repulsion. The versatility of R2G is empirically validated in both algorithmic and linguistic tasks, while our theoretical analysis and ablation studies jointly demonstrate that angular reorganization is the primary driver of grokking. Our work offers a novel mechanistic perspective on the evolution of grokking and provides a useful tool for enhancing model efficiency and reliability.

---


### 130. [CertSkip-FPS: Certified Update Skipping with Fused Scale-Adaptive Execution for Exact Farthest Point Sampling](https://arxiv.org/abs/2612.26257)

**<font color=#1a73e8>作者：</font>** Mingfan Zhao, Wendong Mao, Zhongfeng Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Farthest point sampling (FPS) is a common downsampling operator in point-cloud networks, but it repeatedly updates the maintained nearest-sample distance for every point. As point clouds scale up, these full updates become a bottleneck for large-scene inference. Existing throughput-oriented accelerators can reduce computation, but they often alter the sampling trajectory, breaking ordered-index consistency with a deployed FPS implementation and potentially degrading downstream task accuracy. We propose CertSkip-FPS, an FPS accelerator that skips redundant distance updates while preserving the complete sampling order. For safe skipping, a conservative point-to-axis-aligned bounding box (AABB) lower bound determines whether an entire spatial leaf remains unchanged, allowing its distance updates to be safely skipped. For exact candidate maintenance, we design a fused-flat path that unifies skip-certificate evaluation, exact refresh of unresolved points, and winner reduction. For large inputs, we construct a monotone witness hierarchy. This hierarchy reduces global candidate-maintenance overhead by reusing still-valid exact shard champions. A deterministic dispatcher selects between the two exact execution paths based solely on problem scale. We prove certificate safety and complete ordered-index equivalence between CertSkip-FPS and FPS-CUDA under matched execution semantics. Experiments on an NVIDIA RTX 4090 GPU show that CertSkip-FPS preserves the task metrics of PointVector-L and PointNeXt-L on the S3DIS and ScanNet datasets while achieving 1.81--2.06$\times$ end-to-end speedups. In real-cloud operator benchmarks, it exactly reproduces all reference sequences and achieves a 5.08$\times$ weighted operator speedup. Moreover, comparable acceleration is observed on NVIDIA RTX 2080 Ti and A800 GPUs, which further demonstrates the generality of our method.

---


### 131. [EviLoom: Query-Time Evidence Weaving from Multimodal Memory](https://arxiv.org/abs/2612.26268)

**<font color=#1a73e8>作者：</font>** Dannong Xu, Xinjiang Wang, Jinglu Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal memory systems must answer questions that arise long after their records are collected, without knowing in advance which records and details those questions will need. Existing methods prepare associations and descriptions offline, before any question is known. Following prepared relations can bring irrelevant records into the answer context, and compressed descriptions can omit visual details that a later question requires. We present EviLoom, a framework that decides which records to combine and which details to examine only after the question is known. Offline, EviLoom builds searchable records and keeps the source media, without precomputing relations. At query time, multi-round retrieval identifies the items that the reasoning depends on, and the images among them anchor a local completion step that adds records captured nearby in time and place. A consolidation step keeps these key items while fitting the evidence within a fixed budget, and the answerer reads the source media of this bounded evidence set directly. On ATM-Bench for personal long-term memory and MultiHaystack for general-domain multimodal retrieval, EviLoom achieves state-of-the-art results under both open-source and proprietary backbones. It improves the overall score on ATM-Bench by up to 3.8 percentage points while reducing online cost by at least 5.6 times relative to the strongest baselines. Code is available at this https URL.

---


### 132. [SP-LoRA: Functional Subspace Decomposition for Stable-Plastic LoRA-based Continual Learning](https://arxiv.org/abs/2612.26269)

**<font color=#1a73e8>作者：</font>** Junkang Liu, Fanhua Shang, Jin Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continual learning (CL) aims to adapt models to evolving tasks while preserving previously acquired knowledge. With the emergence of parameter-efficient fine-tuning (PEFT), Low-Rank Adaptation (LoRA) has become a promising approach for continual adaptation of large pretrained models. However, existing LoRA-based CL methods predominantly follow an isolation paradigm, where task updates are separated to reduce interference. In this work, we show that such an isolation strategy overlooks the functional roles of LoRA update directions: shared subspaces can encode transferable knowledge beneficial for future tasks, while isolated directions may provide insufficient adaptation capacity. Therefore, the stability--plasticity dilemma in LoRA-based CL is not merely an optimization issue, but fundamentally a subspace allocation problem. Motivated by this observation, we revisit LoRA from the perspective of feature-subspace projection and propose Stable-Plastic LoRA (\texttt{SP-LoRA}), a principled subspace decomposition framework that separates LoRA adaptation into two complementary components: a stable subspace for accumulating transferable knowledge and a residual plastic subspace for discovering task-specific variations. By explicitly controlling the functional roles of LoRA projection spaces and optimizing their corresponding updates through subspace-aware gradient learning, \texttt{SP-LoRA} achieves simultaneous knowledge preservation and efficient adaptation. Furthermore, we introduce a feature-aware merging strategy that consolidates learned updates while mitigating representation drift. Extensive experiments on diverse continual learning benchmarks demonstrate that \texttt{SP-LoRA} outperforms existing PEFT-based CL approaches, validating the effectiveness of functional subspace decomposition for balancing stability and plasticity.

---


### 133. [Automated derivation of FAIR cyber risk scenarios through ontology mapping](https://arxiv.org/abs/2612.26276)

**<font color=#1a73e8>作者：</font>** Taeoh Hong  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We describe AZWOL, a cyber risk analysis platform that uses a three-layer ontology to derive scenarios under the Factor Analysis of Information Risk (FAIR) taxonomy. We trace omissions from organizational findings through public incident retrieval and final effect selection. In a retrospective replay of 26 incidents, the original screen retained 25 of 37 recorded effect occurrences. All 12 proprietary losses were excluded before classification. Requiring earlier incident years for both comparison records and input reconstruction left 11 cases without a donor. The other 15 cases retained all 15 of their recorded occurrences. The resulting overall coverage of 15/37 reflects the availability of prior evidence. In a separate temporal sample of 131 incidents, detailed assets changed the mean five-label Brier score by -0.00140 relative to action alone (95% cluster bootstrap interval -0.00522 to +0.00243). In an exploratory ten-profile pilot, effect repeat agreement was 6/10 with direct choice and 10/10 with screening. Full-tuple agreement was 6/10 and 9/10. Model reviews of asset specificity varied with the run and voting rule. The evidence supports tracing exclusions to particular decisions. General predictive and financial benefits remain unestablished.

---


### 134. [Domain-Adversarial Training Under Label Shift Can Silently Invert Out-of-Distribution Detection](https://arxiv.org/abs/2612.26278)

**<font color=#1a73e8>作者：</font>** Duc-Vinh Tran, Quyet-Thang Huynh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Domain-adversarial training (DANN) removes site and device shortcuts in medical imaging. Deployed models also carry out-of-distribution (OOD) monitors for unfamiliar inputs. We show that DANN can invert this monitor. We align ISIC 2019 (lesion-disjoint split) to smartphone images (PAD-UFES-20) with a dual-encoder skin lesion classifier. With gradient reversal, Mahalanobis AUROC on held-out smartphone images falls from 0.825 to 0.381 (95% CI [0.358, 0.404]). The monitor now ranks these images as more in-distribution than the model's test images. Three clinical datasets unseen in training also fall below 0.5 (Fitzpatrick17k 0.405, MED-NODE 0.288, SD-198 0.376). In-distribution balanced accuracy barely changes (paired change -0.009, 95% CI [-0.026, +0.006]), so the usual checks miss it. Confident (>0.9) melanoma-to-nevus errors on unseen datasets rise from 13% to 51-81%, and the monitor accepts nearly all of them. In our runs the inversion on unseen datasets appeared only when the aligned domains differed in class mix and held-out domain leakage was near chance. Giving the adversary the target's class mix raises AUROC on these three datasets by 0.24-0.37; removing only the two classes absent from the target changes it by at most 0.022. These conditions are not sufficient: CORAL reaches the same leakage without inverting, whereas kernel MMD alignment also inverts it on smartphone images. DANN moves unfamiliar images toward the majority class. A standard domain probe then reads chance-level leakage, yet the domain stays readable within class. Evidence comes from one source-target pair and dual-encoder models with two backbones (EfficientNet-B3, DINOv2-S/14). We recommend re-checking OOD detection after domain alignment and measuring leakage within class.

---


### 135. [Reward is All You Need for Adversarial Evaluation and Hardening of Agentic AI Systems](https://arxiv.org/abs/2612.26283)

**<font color=#1a73e8>作者：</font>** Ilias Tsingenopoulos, Shae McFadden, Abel Rodriguez Romero 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The security of agentic AI systems is inseparable from our ability to discover their vulnerabilities. In the absence of general robustness guarantees for agentic AI systems, security must be assessed empirically against adversaries of specified capability. The credibility of such assessments depends on the adversary's ability to both optimize attacks and adapt to deployed defenses. However, the composition of models, guardrails, and external tools into non-differentiable systems challenges conventional gradient-based adversarial optimization, even under white-box access. We posit that reinforcement learning (RL) provides the methodological foundation for addressing this problem. By formulating adversarial evaluation as sequential decision-making, RL recovers gradient-based optimization of attacker policies from observable system-level outcomes, without requiring gradients through the target system. We formally establish this property for adversarial prompt generation, even under binary attack-success feedback. This capability underpins both empirical security assessment and iterative adversarial hardening. We therefore advocate RL-driven adversarial evaluation and hardening as foundational practices for agentic AI security, emphasizing that security claims are only as credible as the adversaries against which they are tested.

---


### 136. [Spatial Risk Patterns of PTW Collisions under Cognitive Stress: Implications for Safety Management](https://arxiv.org/abs/2612.26288)

**<font color=#1a73e8>作者：</font>** Sumit Satishrao Shevtekar, Chandresh Kumar Maurya, Gourab Sil 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Powered two-wheelers (PTWs) are widely used in low- and middle-income countries for short-distance urban trips, yet their riders face disproportionately high crash risk, and how cognitive stress shapes the spatial distribution of that risk remains poorly characterized. There is insufficient evidence on where PTW collision risk concentrates under time pressure and how roadway geometry interacts with rider behavior to produce that concentration. The present study aims to fill this gap by performing a hotspot-detection analysis of PTW collisions using high-resolution simulator data from 153 rides (51 participants under no, low, and high time pressure), analyzed with DBSCAN clustering, 3D risk topography, and 2D histogram visualization. Within the simulated scenario, 98.9% of all collision windows concentrate in two spatial hotspots, with a single primary hotspot at the route's main intersection accounting for 92.8% of these windows. XGBoost feature importance ranks the time-pressure condition first (0.76), followed by dangerous overtaking (0.60) and incorrect speed at intersections (0.59); collision concentration at the primary hotspot rises from 83.7% under no time pressure to 99.5% under high time pressure, alongside a 62.9% increase in mean riding speed. These findings are consistent with an infrastructure-localized risk interpretation in which roadway geometry may influence where collision-associated windows concentrate, while cognitive stress appears associated with the degree of concentration. The 12 identified hotspots captured 99.9% of collision windows. This study's findings will be useful for targeted, coordinate-specific safety interventions, subject to field validation, supporting the Safe System Approach by concentrating safety measures where they are most needed.

---


### 137. [An Ontology-Guided Policy Compiler for Verifiable Agentic Security Operations](https://arxiv.org/abs/2612.26294)

**<font color=#1a73e8>作者：</font>** Taeoh Hong  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A security agent can update an asset register correctly and still miss a duty to reassess the asset. How can a reviewer find where the duty was lost? We present a policy compiler that links source clauses and organizational decisions to conditional tasks, Skill versions, execution capabilities, and evidence of effects. We study five asset controls at one organization. In an open planning experiment, all six plans derived from the source included reassessment. All six based on the stored procedure inherited its omission. In a controlled experiment with supplied tasks, agreement with local decisions rose from 30 of 42 repeated task rows to 42 when planners received both class attributes and execution settings. Prose carrying the same decisions also yielded 42. Withholding the operation map alone led planners to assign tools to five of six rows with no stored binding. In a simulated inventory, agents using either source-derived graphs or a configured procedure registered the same test asset when instructed and proposed no writes during review. In AZOWL, we call a registered execution target a Runner. A separate engineering check identified eligible Runners for 12 of 14 task definitions. The compiler generated review drafts for the two unbound disposal steps without assigning a Runner. The case shows why policy coverage, task assignment, and evidence of an effect need separate checks. It establishes no execution advantage for the ontology on the registration tested.

---


### 138. [Mapping the Limits of Sensor-Based Human Activity Recognition](https://arxiv.org/abs/2612.26295)

**<font color=#1a73e8>作者：</font>** Elian Riveros  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How much can wearable sensor data be degraded before human activity recognition (HAR) performance declines? We map a multidimensional sufficiency frontier by varying sensor channels and body locations, sampling rate, spectral content, window length, and signal quality, both individually and in combination. We evaluate DLA, MHealth, and PAMAP2 using leave-one-subject-out validation and three complementary diagnostic probes: logistic regression, an RBF-kernel support vector machine, and MiniRocket. We classify each condition using a paired 95\% bootstrap confidence interval for balanced accuracy loss and a sufficiency margin of 2 percentage points. Applied individually, low-pass filtering at 6.25~Hz and 5\% packet loss met the sufficiency criterion across all datasets and probes. Three exploratory profiles combining mild degradations were sufficient in 25 of 27 dataset--probe comparisons. The most restrictive profile sufficient across all three probes was Mild-3 for DLA and PAMAP2 and Mild-1 for MHealth. These results show that the extent to which sensing can be reduced depends on the dataset, the degradation, and the diagnostic probe.

---


### 139. [Cross-Client Skill Poisoning in Federated Agent Systems](https://arxiv.org/abs/2612.26296)

**<font color=#1a73e8>作者：</font>** Yu Qiao, Yuyi Ou, Kaiwen Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Federated agents reuse knowledge across clients through shared skills. In this paradigm, a central server uses the skills and feedback submitted by individual clients to determine how shared knowledge is distributed and skills are aggregated for each client. This creates a trust boundary between client-submitted information and the server's cross-client decisions, giving rise to two primary security risks. 1) the knowledge-sharing mechanism may expose proprietary business knowledge, allowing an attacker to access information that should not have been distributed to them. 2) the personalized aggregation mechanism may propagate malicious skills into honest clients' skill libraries, contaminating knowledge and decisions across the federated system. This paper investigates whether an attacker can exploit these mechanisms during the collaborative evolution of federated skills to induce condition-triggered decision-making contamination across clients. To examine this risk, we developed FedAgentPoison. Controlling only its own skills and feedback, the attacker submits gap-inducing feedback during the learning phase to obtain knowledge distributed by the server. The attacker then uses this knowledge to construct a malicious skill and submits it alongside falsified contributions. We evaluated FedAgentPoison on the SkillFlow benchmark across three task families and four model and tool configurations. The results show that the attacker can obtain business process knowledge accumulated by honest clients through knowledge sharing. They also show that the server's personalized aggregation can propagate the malicious skill into honest clients' skill libraries, where it triggers erroneous decisions under specific conditions. In the Document-Fraud-Detection task family, with heterogeneous models and tools, the strict attack success rate (S-ASR) reached 80% when the specified trigger conditions were met.

---


### 140. [PI-EMG: Enhancing Surface Electromyographic Decoding using Privileged Information](https://arxiv.org/abs/2612.26306)

**<font color=#1a73e8>作者：</font>** Hannah Y. Lee, Nima Hadidi, Ebrahim Feghhi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> The emg2pose benchmark facilitates training generic models for surface electromyography (sEMG) hand pose decoding, which can be used for novel intuitive human-computer interaction modalities. This benchmark defines two tasks: tracking, where hand pose is predicted from sEMG starting from a ground-truth initial pose, and regression, where the initial pose is not provided. After stabilizing position training, position decoding reduced tracking errors by 3.5% - 5.1% relative to matched velocity models. On the regression task, we find that initial pose conditioning provides valuable privileged information (PI), with multi-task tracking and regression training reducing regression task error by 5.3% - 8.0% for position decoding. Other privileged information that is not available at test time, such as metadata, can also be used to enhance training. To take advantage of metadata such as user ID and sample ID, we implemented Metadata-conditioned Layers (McLayers), which stochastically use either metadata-conditioned mappings or generic mappings during training, but default to generic mappings at test-time. McLayers improved emg2pose performance by 1.3% - 6.8% vs. an optimized baseline. Our model, PI-EMG, incorporates architecture and hyperparameter optimization, multi-task training, and train-time metadata-conditioning, to reduce causal pose decoding angular and landmark distance error by 8.8% - 16.4% relative to the vemg2pose baseline across tracking and regression for unseen users and/or movements. PI-EMG therefore achieves a new published state-of-the-art for causal sEMG decoding on the emg2pose benchmark. Likewise, for the emg2qwerty benchmark, which evaluates two-handed sEMG typing, adding user-wise McLayers to prior published state-of-the-art models reduced beam search character error rates by 7.5 - 13.1% for unseen users.

---


### 141. [Rethinking Synthetic Data Hardness: Generative Models Favour Hard Samples](https://arxiv.org/abs/2612.26309)

**<font color=#1a73e8>作者：</font>** Pawel Pukowski, Raffaele Marchesi, Venet Osmani  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Prioritizing hard training samples improves classifier generalization on real data, which has motivated development of recent hardness-aware generative methods. These approaches operate under the premise that standard generative models predominantly synthesize easy samples. In this work, we test this assumption by tracking the hardness spectrum of synthetic data across the training trajectory of class-conditional diffusion models (EDM) and generative adversarial networks (StyleGAN2-ADA) on CIFAR-100 and Tiny ImageNet. Contrary to prevailing assumptions, we find that synthetic data remains consistently skewed toward higher hardness relative to real data throughout training. As generators converge and image fidelity (FID and IS) improves, the synthetic hardness distribution shifts toward easier samples, yet retains a residual bias toward higher difficulty even at convergence. Crucially, training classifiers on hardness-stratified synthetic subsets reveals that downstream utility decreases monotonically with sample hardness: classifiers trained on the easiest synthetic samples achieve nearly double the test accuracy of those trained on the hardest samples. This reversal occurs likely because classifier-based hardness metrics conflate informative boundary examples with unrealistic generative artifacts, demonstrating that sample hardness cannot serve as a direct proxy for synthetic data utility without accounting for sample plausibility.

---


### 142. [Online Maximization of Non-Decomposable Test and Population Utilities](https://arxiv.org/abs/2612.26310)

**<font color=#1a73e8>作者：</font>** Wojciech Kotłowski, Marek Wydmuch, Krzysztof Dembczyński  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study sequential learning for classification metrics that are non-decomposable across instances and are general functions of the confusion matrix, such as the Jaccard index and the $F$-measure. The learner observes instances sequentially, makes irrevocable predictions, and is evaluated by the final empirical performance metric, leading to an online-regret objective. After observing the sequence, the learner also returns a classifier for future population use, leading to a population-regret objective. This single protocol connects two central frameworks for optimizing non-decomposable metrics: Expected Test Utility (ETU) and Population Utility (PU). For smooth concave utilities of the confusion matrix, we show that the ETU benchmark is controlled, in expectation, by the population PU comparator, and that an algorithm with small online regret also yields PU guarantees by an online-to-batch conversion. We then turn to non-concave linear-fractional metrics. We devise a general stochastic Dinkelbach-root method that tracks the relevant metric parameter online and gives online and population regret of order $n^{-1/2}$, up to logarithmic factors, with explicit dependence on conditional-probability estimation error. Our empirical studies evaluate these methods on benchmark datasets.

---


### 143. [Distribution Matching for Long-tailed Dataset Distillation](https://arxiv.org/abs/2612.26322)

**<font color=#1a73e8>作者：</font>** Minseok Son, Inyong Koo, Changick Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dataset distillation aims to compress a large training set into a compact synthetic subset while retaining its predictive characteristics. Among dataset distillation methods, trajectory matching (TM) and distribution matching (DM) are two representative paradigms. Although DM methods achieve competitive performance with higher computational efficiency than TM, their behavior under long-tailed data distributions remains underexplored. In such settings, class imbalance introduces bias during pretraining and distorts synthetic feature optimization, while the scarcity of tail samples can cause synthetic feature collapse. We propose Long-Tailed Distribution Matching (LTDM), the first DM-based framework for long-tailed dataset distillation. LTDM addresses imbalance through two components. First, Stage-wise Bias Mitigation applies Balanced Softmax during pretraining and Equalization Softmax during distillation to prevent bias propagation. Second, Imbalance-aware Collapse Suppression introduces augmented initialization and a weighted Real-to-Synthetic Contrastive loss to mitigate feature collapse in tail classes. Experiments on CIFAR-10-LT, CIFAR-100-LT, and Tiny-ImageNet-LT show that LTDM outperforms existing methods in most settings, with larger margins under severe imbalance, while significantly reducing runtime and memory overhead compared to TM methods.

---


### 144. [StreamReason: Observer-Centric Streaming Reasoning over Persistent Spatial Memory](https://arxiv.org/abs/2612.26331)

**<font color=#1a73e8>作者：</font>** Guangyu Chen, Qiwei Liang, Shaolong Zhu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming spatial understanding requires models to accumulate scene information as video frames continuously arrive and to reason under changing observer viewpoints and temporal contexts. However, repeated observations increase redundancy in historical representations, while accumulated spatial information must be transformed into inputs suited to the current observer. We present StreamReason, a framework for streaming spatial understanding that combines persistent spatial storage in a world coordinate frame with observer- and time-conditioned readout. StreamReason uses 3D geometry to associate observations across frames, fuses visual semantics in a capacity-limited spatial map, and maintains compact records of observation and revisit times. Map updates proceed independently of the question. At each decision, StreamReason re-encodes all retained entries for the current viewpoint and temporal context, using the latest map to decide whether to continue observing or answer. StreamReason achieves state-of-the-art performance on Stream3D-Bench and competitive results on VSI-Bench while using approximately 81% fewer visual input tokens.

---


### 145. [PanoWorld 2.0: Closing the Loop for Whole-House Reconstruction and Generation](https://arxiv.org/abs/2612.26339)

**<font color=#1a73e8>作者：</font>** Jinrang Jia, Yifeng Shi, Zhenjia Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating diverse, renderable, and editable 3D assets from sparse observations of a single home remains challenging. Synthesized scenes often lack the explicit spatial structure needed for editing and reuse. We present PanoWorld 2.0, a framework that closes the loop between whole-house reconstruction and generation. At its core is PanoWorld-Inverse, a room-centric feed-forward network that jointly reconstructs a renderable 3D Gaussian scene and its explicit spatial structure from sparse posed panoramas. Sparse panoramas leave parts of the home unobserved, and occlusions across rooms can make feature associations ambiguous during multiview fusion. To address these challenges, we organize spatial reasoning around rooms, which link local objects to the overall architecture. Predicted Gaussian centers anchor reconstruction and semantic features in a multiscale voxel pyramid. Entity-specific queries retrieve evidence from this pyramid, and room-centric relation attention uses predicted geometry to guide information exchange between room queries and queries for building elements and scene contents. From the recovered structure, we assemble an untextured white model that can be edited with PanoWorld-Edit. Conditioned on the resulting geometry and style references, PanoWorld synthesizes multiple whole-house panorama sequences. PanoWorld-Inverse reconstructs each sequence into a distinct 3D asset that can guide further generation. We introduce a benchmark of 3,118 homes furnished by professional designers. On 500 held-out homes, our fine-tuned model achieves an input-view PSNR of 30.37 dB. At an IoU threshold of 0.50, F1 scores are 87.47%, 53.69%, and 23.56% for room regions, building elements, and scene contents, respectively. An eight-round study on ten homes reveals cumulative geometric drift, particularly for building elements and major furnishings.

---


### 146. [Values Are Not Single Labels: Distributional Value Profiling Across Groups and Contexts](https://arxiv.org/abs/2612.26341)

**<font color=#1a73e8>作者：</font>** Woojin Kim, Jaeyoung Do  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Human values are not single labels, but distributions: they vary across individuals, contexts, and their relationships with other values. Yet most alignment approaches still compress group-level values into scalar scores or single representative targets, obscuring within-group variation and context-dependent expression. We introduce Distributional Value Profiling, a framework for representing group-level value expression as distributions over expression modes, intensity, and inter-value relationships. Using large scale text corpora associated with cultural, political, and religious groups, we construct profiles that capture how values are expressed, how strongly they are emphasized, and how they relate to one another. We then model context-dependent shifts in these profiles using optimal transport, revealing structured redistributions of value expression across situations. To investigate how these profiles can support alignment, we use them as targets for prediction and activation-based steering. A lightweight profiling model predicts held-out expression distributions, intensity summaries, and contextual shift magnitudes within the constructed value and context space, while profile-derived steering improves average agreement with survey-response distributions at inference time across the evaluated benchmarks. Together, these results establish distributional value profiling as a concrete step toward pluralistic alignment, treating within-group diversity not as noise to be averaged away, but as structure to be measured, predicted, and used to guide model responses.

---


### 147. [Beyond Token Counts: Efficient Video Encoding Across Tasks](https://arxiv.org/abs/2612.26345)

**<font color=#1a73e8>作者：</font>** Michael Dorkenwald, Guillaume Le Moing, Chris Duvarney 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video encoders devote substantial computation to temporally redundant observations, but processing fewer tokens changes the features available to downstream tasks. We study token selection, feature construction, and readout training using Selective Deep Processing (SDP), a simple baseline that applies deeper encoder layers only to selected tokens. We evaluate SDP on recognition, depth estimation, tracking, and mask propagation. In a jointly pretrained recurrent model, SDP reduces estimated model FLOPs by 40%, with a drop of 0.78 percentage points in SSv2 accuracy. In frozen VideoMAE and V-JEPA encoders, halving the token count reduces modeled encoder FLOPs by 55%, with a drop of 0.2 percentage points in SSv2 accuracy when readouts are trained on retained features alone. At 75% token removal, trained attention heads predict full depth maps from retained features alone, with 9-18% higher ScanNet depth error relative to dense encoding. Reusing earlier deep features lowers depth error for attention heads trained on dense features, but this advantage over zero filling largely disappears when heads are trained on reduced features. Trained grid-based linear heads continue to benefit from reuse. With temporal reuse at the same removal budget, random and feature-change selection yield similar recognition accuracy. Random selection gives lower mean depth error with attention heads, while feature-change selection gives higher DAVIS mask propagation scores. These findings motivate evaluating token reduction together with feature construction, readout training, and downstream task requirements.

---


### 148. [Any CLUE Wheres WALDO?: Golden Circuit-Free Standard Cell Localization and Classification from Noisy IC SEM Images](https://arxiv.org/abs/2612.26352)

**<font color=#1a73e8>作者：</font>** Tishya Sarma Sarkar, Shivam Choudhury, Abhishek Chakraborty 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fabless companies outsource IC fabrication to external foundries, exposing designs to malicious logic alterations, hardware Trojans, IP piracy, overproduction, counterfeiting and reverse engineering. Detecting such modifications in fabricated ICs with existing hardware reverse engineering (HRE) tools demands substantial domain expertise, since most modifications are dormant or structurally stealthy. These tools also rely largely on manually annotated images, which are costly and slow to produce, and SEM-based inspection further requires a golden GDSII file of original design. We propose CLUE for WALDO, an end-to-end pipeline that infers a fabricated IC's standard-cell map from SEM images alone, without GDSII or high-level functional details. It first localizes the repetitive power rails, reducing each image to bounded row strips, then localizes the cells within each strip by combining zero-shot segmentation with a heuristic mask-quality assessment, and finally classifies them, producing a standard-cell map and the corresponding GDSII-equivalent tile for each image. We demonstrate the pipeline on SEM images of three ICs designed with the open-source IHP 130nm and SkyWater 130nm PDKs, and show that power-rail and cell localization generalize to four further nodes: 28, 40, 65 and 90nm. Power rails are localized with a micro F1-score of 0.97. Against IHP-130nm ground-truth boxes, cell localization reaches 0.839 AP50, 0.813 mean IoU, 0.687 precision, 0.953 recall and 0.798 F1-score. Without manually labelled training data, a ConvNeXt-Base classifier achieves 80% top-1 accuracy (95% CI: 75.2-83.7%), 80.1% balanced accuracy and 0.802 macro-F1 on localized cells. To the best of our knowledge, this is the first work to localize, classify and infer the logic-cell map of an IC directly from noisy SEM images without a priori knowledge of the golden circuit.

---


### 149. [SyDH: An Audiovisual Speech Corpus of Audio-Driven Digital Humans](https://arxiv.org/abs/2612.26353)

**<font color=#1a73e8>作者：</font>** Dinh Nam Pham, Alexander Wißmann, Jasmin Riegel 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Virtual humans are increasingly deployed across different platforms in several domains, yet little is known about how they influence the perception of audiovisual speech. We introduce SyDH, a large-scale corpus of audio-driven digital humans designed to address this gap. Our pipeline follows industry-standard workflows for 3D character creation, using Character Creator, facial animation with NVIDIA's Audio2Face, and real-time rendering in Unity, ensuring compatibility with practical deployment scenarios. The corpus comprises 27,200 video clips (22.6+ hours) from 12 digital humans, with a subset varying lighting, expressiveness, facial symmetry, and temporal smoothing. Quality metrics confirm high fidelity, and automatic audiovisual speech recognition experiments demonstrate audiovisual benefit under noise. SyDH enables researchers to investigate how talking digital humans shape human perception and communication, informing the design of more effective and naturalistic virtual avatars across multimedia applications. The complete Unity project and the SyDH corpus are released for non-commercial use.

---


### 150. [LingDT-Decision-Extract: Unified Multi-granularity Learning for Direct Decision Models](https://arxiv.org/abs/2612.26357)

**<font color=#1a73e8>作者：</font>** Wenzhe Gu, Jiawei Liu, Shaokang Dong 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Direct decision models based on candidate matching operate over explicit answer options in the input. Information extraction under dynamic schemas poses a different problem: the model must determine whether the source text contains a match for a given target, and how many matching spans exist and where they occur. We introduce LingDT-Decision-Extract, which extends candidate matching to token-level membership prediction. We develop competitive and non-competitive decision heads: the former assigns each token to at most one target, while the latter accommodates overlapping spans across targets. Both recover source spans in a single backbone forward pass. We investigate whether sequence-level judgment and token-level localization benefit from jointly learning a decision-layer matching function. Under non-competitive inside-outside (IO) labeling, we compare UniDecision, which unifies query and key projections across granularities, with SepDecision, which uses task-specific decision heads. With extraction-only supervised fine-tuning, SepDecision attains higher extraction Macro-F1 on three of four backbones; sequence-level supervision reverses the ranking on all three. Averaged across the four backbones, UniDecision moves from a 1.88-point deficit to a 3.27-point advantage. We further propose Structured Decision Post-Training (SDPT), which first optimizes complete extraction predictions via reward-guided learning and then refines local membership decisions using a teacher's label distributions. Relative to joint supervised fine-tuning, SDPT improves extraction Macro-F1 and Micro-F1 by averages of 3.24 and 3.01 points across eight configurations of the 4B and Tiny backbones. Although both stages train exclusively on extraction data and select models by extraction performance, mean single-choice accuracy improves in all eight configurations, with an average gain of 0.57 points.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-261](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
