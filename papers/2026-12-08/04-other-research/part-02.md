# 📦 其他研究 | 2026年12月08日

> 本类共 **264** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-264](./part-06.md)

---

### 51. [Ithaca: Geometry-Aware 3D Memory for Revisiting Generated Worlds](https://arxiv.org/abs/2612.06631)

**<font color=#1a73e8>作者：</font>** Yingwei Song, Kelly Peng, Yuan Gao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The promise of a world model is that anything it generates becomes part of a growing world that stays consistent when revisited. Existing video world models can recall what they observed, yet often fail to recover what they generated themselves, reinventing the scene when the camera returns. We present Ithaca, a video world model that makes its own generations part of a persistent 3D memory. Ithaca maintains a growing 3D representation of everything it has observed or generated. Its points carry RGB appearance and features from a geometry foundation model, both splatted into each target view to condition generation. Generated keyframes are written at the commanded camera poses into regions the memory does not yet cover, so the memory grows without overwriting observed content. On RealEstate10K, Ithaca outperforms four of five baselines in image fidelity on every protocol they run, and it ranks first among video models on R2M-Bench and second on WorldMemBench. Existing benchmarks score revisits of generated regions without ground truth, or returns to ground truth over short loops. We therefore introduce Journey, which does both on one long path: the camera explores unseen regions, revisits the content it generated there, and returns to its starting view. On Journey, Ithaca revisits generated content with 32% lower error than the closest prior 3D-memory model and returns home 5.1 dB closer to the ground truth.

---


### 52. [Efficient Latent Planning with Pretrained Encoders](https://arxiv.org/abs/2612.06637)

**<font color=#1a73e8>作者：</font>** Yuchen Fang, Roger Hsiao, James Demmel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World models built on frozen visual encoders typically propagate dense patch features through imagined trajectories, creating a major computational bottleneck during action search. We introduce Frozen Eyes, a framework that compresses these frozen visual features into a single 192-dimensional state for fast latent planning. By jointly training a task-specific adapter and an action-conditioned predictor on reward-free interaction data -- while leaving the visual backbone entirely frozen -- we demonstrate that effective planning does not actually require dense spatial patches. Across four benchmark tasks, the method proves highly efficient. On Push-T, Frozen Eyes (using DINOv2 ViT-S) achieves a 90.0% success rate, outperforming DINO-WM by 16.5 percentage points and approaching the success rate of LeWM. It matches LeWM's sub-second planning latency (0.63s), running roughly 200x faster than DINO-WM. Downstream training, including offline feature extraction, takes only 1.8 hours, compared to 9.4 hours for LeWM and over 30 hours for DINO-WM. The framework also scales well to long-horizon navigation; on Two-Room distant goals, compact V-JEPA 2 states reach 67.7% success, beating LeWM by nearly 50 percentage points. While heavily compressed states still struggle with precise spatial tasks like Cube manipulation, our diagnostics show that selecting the right adapter architecture and applying offline color augmentation significantly improves visual robustness and narrows the accuracy gap. Ultimately, these results establish compact frozen-feature states as a highly efficient and competitive alternative to dense patch rollouts.

---


### 53. [Differentiation-Fourier Duality:Frequency-Resident Training for Fourier Neural Operators](https://arxiv.org/abs/2612.06640)

**<font color=#1a73e8>作者：</font>** Xinyang Wen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fourier neural operators (FNOs) are a standard tool for learning surrogates of partial differential equations, yet training them is limited by GPU memory and memory bandwidth rather than arithmetic. Every spectral layer moves several full-resolution tensors through high-bandwidth memory (HBM), and automatic differentiation keeps full-resolution activations of every layer until the backward pass. We observe that the gradient of a truncated spectral layer is itself a truncated spectral computation: the adjoint of the truncated real DFT is the truncated inverse DFT and vice versa, up to a diagonal Hermitian weight on the retained modes. The backward pass can therefore stay in the truncated spectrum and leave it only inside tiles held in on-chip memory. We build DFD on this observation: fused GPU kernels in which the truncated transforms are FP16 matrix products on Tensor Cores, the forward and backward passes share the same tiled transforms, only truncated spectra and layer inputs are stored, and spatial pre-activations are recomputed tile by tile on chip. On the nine 2D datasets of The Well, on A100 and H200 GPUs, DFD is 2.4-3.5x faster than the neuraloperator library. Frequency residency and the fused adjoint backward make the Fourier layers 1.54-1.58x faster than the same transforms under automatic differentiation and cut the memory they keep for the backward pass from 7.1 to 4.2 activation sizes. On four stacked Fourier layers at $1024^2$, a DFD training step is 16x faster with 22x less memory than FP32 PyTorch; fusion accounts for 2.5x of the time and 6x of the memory. With head-only checkpointing, DFD trains the full model 2.3-3.3x faster than neuraloperator in FP32 with 3.5-3.8x less memory, and fits 3.4-3.8x larger batches. On 2D Navier-Stokes, DFD matches the final test error of FP32 training to within 0.2% on three seeds and reaches it 3.7x sooner in wall-clock time.

---


### 54. [High-Probability Generalization Analysis of LoRA Training by SGD](https://arxiv.org/abs/2612.06649)

**<font color=#1a73e8>作者：</font>** Cheng Shou, Yunwen Lei  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the optimization and generalization of low-rank adaptation (LoRA) when stochastic gradient descent updates both factors simultaneously on a finite training set. Smoothness of the loss in the weight matrix does not imply global smoothness in the factors, so the analysis must also control their growth during training. For nonnegative, smooth sample losses with bounded stochastic gradient variance, we establish a high-probability rate of $\widetilde{\mathcal O}(T^{-1/4})$ for the average squared empirical factor-gradient norm after $T$ iterations depending only logarithmically on the inverse failure probability. Under an additional bounded-sublevel-set condition, the rate improves to $\mathcal{O}\bigl(T^{-1/2}\log(4/\delta)\bigr)$ for sufficiently large training samples. To transfer these guarantees to the population gradients, we establish a uniform convergence bound that adapts to the empirical second moment of the factor gradients. Its dimension term reflects the parameter efficiency of LoRA: it depends on the $r(m+n)$ trainable entries of the two factors rather than the $mn$ entries of the full weight matrix. For a suitable training horizon, we obtain high-probability bounds on the average squared population factor-gradient norm of order $\widetilde{\mathcal O}\!\left(r^{3/2}\sqrt{(m+n)/N}\right)$ in the general case and $\widetilde{\mathcal O}\!\left(r(m+n)/N\right)$ under the additional uniform bounded-sublevel-set condition. We complement our theoretical analysis with experiments that illustrate factor growth and stationarity along LoRA-SGD trajectories.

---


### 55. [GazeWAM: Intent-Aware Egocentric World Action Models](https://arxiv.org/abs/2612.06653)

**<font color=#1a73e8>作者：</font>** Dongze Wu, Lingni Ma, Yao Xie 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Anticipating human actions can support proactive assistance from smart glasses and collaborative robots. Egocentric world action models (WAMs) jointly predict what a person will see and how they will move next. Without a stated goal, past video and motion can leave the upcoming interaction ambiguous. Wearers cannot be expected to state each upcoming action, but they usually look at an object before their hand reaches it. Yet egocentric WAMs have largely ignored gaze. We introduce GazeWAM, to our knowledge the first egocentric WAM that reads intent from natural gaze. From 0.75s of past video, head and wrist motion, and gaze, it generates the next 2s of video and motion. Gaze-centered crops provide semantic context through a frozen vision-language reasoner, while spatially grounded gaze tokens condition the generator. To test whether forecasts follow intent, we propose a decision-level evaluation at unseen Nymeria locations: it checks whether the predicted hand reaches the intended object, and whether it holds back from objects only looked at. Adding gaze raises correct reaches by 8.1 points when three or more other objects are closer to the hand, lowers false reaches, and makes generated motion and video more realistic. Seeing only the past, GazeWAM achieves target-reaching performance close to that of the same model given narrations of future actions.

---


### 56. [On Panorama Generation with Pose-Conditioned Diffusion Models](https://arxiv.org/abs/2612.06663)

**<font color=#1a73e8>作者：</font>** Simon Coessens, Akash Malhotra, Nacéra Seghouani  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating a 360$^\circ$ panorama from one or more input images requires synthesising the unseen part of the scene while keeping the visible content consistent. Existing methods adapt diffusion models fine-tuned on panoramic image datasets and are restricted to a single input image at a fixed field of view. A different family, pose-conditioned diffusion models, is trained on far larger video and scene-level data and produces views that remain consistent across viewpoints. This matches what panorama generation requires, yet no prior work evaluates them as panorama generators. In this paper, we investigate how to repurpose off-the-shelf pose-conditioned diffusion models for panorama generation. We compare four such pre-trained models, Stable Virtual Camera (SEVA), Lyra 2.0, Gen3C and ViewCrafter, and identify SEVA as the most suitable backbone for panorama generation. To aggregate the frames produced by the chosen backbone into a coherent 360$^\circ$ panorama, we compare classical multi-band blending with a hashgrid stitcher trained under a perceptual objective, and find that multi-band remains a strong baseline. To assess the multi-image regime, where existing single-image panorama generation methods break down, we also introduce a multi-view panorama generation benchmark. On the standard single-image panorama generation benchmark our pipeline outperforms the strongest existing method, CubeDiff, on SUN360 (FID 21.1 vs. 27.4) and remains competitive with it on Laval Indoor across FID, KID and CLIP-FID. On our multi-view benchmark, our pipeline reconstructs the reference panoramas with an FID of 62.4 under a horizon-band crop protocol.

---


### 57. [FOCUS: Fixation from Omnidirectional Capture of Unconstrained Subjects](https://arxiv.org/abs/2612.06670)

**<font color=#1a73e8>作者：</font>** Moneish Kumar, Andrew Saba, Angelina Mitchell 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many high-fidelity multi-view datasets of people have been recorded for 3D reconstruction, avatars, and motion research. Their cameras resolve the eyes in detail, but the datasets lack gaze labels. We present FOCUS, a multi-view gaze estimation method that needs no target-based calibration of the recorded subject, which makes it possible to annotate such corpora with gaze after capture. Modern iris detectors are accurate enough that triangulated iris keypoints already approximate each eye's optical axis. To calibrate this estimate, FOCUS uses fixation anchors: known 3D points such as camera centers or points on calibrated surfaces. Assuming that enough stable fixations, in different directions, land near anchors, FOCUS softly matches each fixation to a nearby anchor without knowing which one was fixated, and fits an effective offset between the optical and visual axes of each subject, together with a 3D fixation point for each retained group. A learned refinement model, pretrained on eye-tracker recordings from VR headsets and fine-tuned on $36$ labeled AVA-256 training subjects, then refines these noisy, detection-based rays, with larger angular-error reductions at higher head-relative gaze eccentricities. On eligible reference frames with shared output support across three capture rigs, FOCUS achieves the lowest measured mean angular error among the evaluated geometric and pretrained appearance-based baselines. By combining calibrated geometry with learned refinement, FOCUS makes existing multi-view recordings a practical source of per-eye 3D gaze annotations.

---


### 58. [PhyMulti3D: Physics-Guided Multimodal 3D Reconstruction via Explicit Radar-Camera Geometric Association](https://arxiv.org/abs/2612.06674)

**<font color=#1a73e8>作者：</font>** Chi-Shiang Gau, Konstantinos D. Polyzos, Amirhosein Javadi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dense and reliable depth is essential for 3D scene understanding in intelligent vehicles and provides geometric conditioning for novel-view synthesis (NVS) from limited observations. However, recovering dense depth from a single image and sparse automotive range measurements remains challenging due to sparsity, noise, and multipath interference, particularly in radar. We propose PhyMulti3D, a training-free, physics-guided framework that reconstructs depth from a single image and sparse radar or LiDAR measurements through explicit geometric modeling rather than a trained network. PhyMulti3D filters sparse measurements, partitions the scene into semantic segments, and fits class-specific geometric priors using positivity-constrained planes or constant-depth models, which it then refines through a segmentation-gated local Gaussian process using only measurements from the same segment. We evaluate PhyMulti3D on 50 autonomous driving scenes from the View of Delft dataset, assessing both raw depth accuracy and downstream NVS quality. It achieves mean absolute errors (MAEs) of 5.42 m with radar and 3.08 m with only 1,000 LiDAR points per scene, reducing the MAE relative to RadarCamDepth and CompletionFormer by 7.7% and 44.4% with radar and by 54.2% and 17.3% with sparse LiDAR. For the downstream task of NVS, conditioning the GEN3C video diffusion model on its geometry improves PSNR and SSIM by 22.8% and 11.7% and reduces LPIPS, FID, and temporal LPIPS by 32.3%, 58.8%, and 61.5%, respectively, compared with monocular depth conditioning. Furthermore, we show that using only a single image and sparse radar measurements, PhyMulti3D outperforms NVS conditioning on ten multi-view RGB images collected across space and time.

---


### 59. [Privacy-Preserving Personalized Federated Learning for Cyberattack Detection in Blockchain Systems](https://arxiv.org/abs/2612.06675)

**<font color=#1a73e8>作者：</font>** Tran Viet Khoa, Do Hai Son, Mohammad Abu Alsheikh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> This paper proposes a privacy-preserving personalized federated learning framework for cyberattack detection in blockchain networks. The proposed framework addresses the challenges of heterogeneous data distributions across mining nodes and protecting sensitive information during collaborative learning. Our framework uses Fisher information to measure the importance of model parameters at each mining node. Based on this information, each node combines local and global model parameters to preserve important local knowledge while benefiting from knowledge shared by other nodes. To protect sensitive information, we apply differential privacy by adding Gaussian noise to shared model updates. By retaining parameters with high Fisher information locally and incorporating differentially private global knowledge through parameters with low Fisher information, our framework limits the influence of differential privacy noise on important local parameters, helping preserve detection accuracy. We evaluate the proposed framework using two blockchain datasets under different numbers of mining nodes, data distributions, and privacy budgets. The experimental results demonstrate that our framework achieves average detection accuracies of up to 91.7% and 92.3% on the BNaT and BTAT datasets, respectively, at a privacy budget of $\epsilon=5$, while generally outperforming the baseline methods.

---


### 60. [Bridging the Gap Between Predictiveness and Steerability on Verifiable Tasks](https://arxiv.org/abs/2612.06690)

**<font color=#1a73e8>作者：</font>** Ian Li, Loris D'Antoni, Rose Yu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Activation steering usually builds its vector from activation statistics, such as the mean difference between activations on successful and failed outputs, on the premise that a direction that predicts success will also produce it. On the verifiable tasks we study, this premise often fails: directions built from activation statistics yield little improvement in accuracy and are nearly orthogonal to the direction that improves it. We explain this gap between predictiveness and steerability with a first-order account. To first order, an edit changes expected reward by its inner product with the reward gradient with respect to the edit parameters. One backward pass over scored completions estimates this gradient. The estimate predicts initial steering effects across 58 settings that span behavioral and verifiable tasks, and factoring the inner product separates two ways a direction can fail: it may barely move the output (low potency), or move it in a way unrelated to the reward (low Fisher alignment). Statistic directions fall short of the gradient in both factors: their potency is about that of random directions, and their absolute Fisher alignment is about a fifth of the estimated gradient's, the larger of the two deficits. Steering along the estimated gradient closes much of the gap without iterative optimization. Across five verifiable tasks and nine models from 0.6B to 14B parameters, steering along this one-pass estimate improves the accuracy point estimate in all 45 task-model pairs, by 13.9 percentage points on average, and recovers a median 50% of the gain of LoRA at the same layers, against 7% for the best activation statistic.

---


### 61. [From Dynamic Gating to Static Masks: Learned Channel Pruning for YOLO, Measured from Consumer GPUs to the Edge](https://arxiv.org/abs/2612.06692)

**<font color=#1a73e8>作者：</font>** Hector Andres Acosta Pozo, Soon Ki Jung  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Detectors on fixed cameras run every channel of a network trained for all scenes. We learn which channels a deployment can drop and measure what removing them buys, from consumer GPUs to embedded Jetson Orin Nano and TX2 devices, on YOLOv6-N, S and M. One learned logit per channel, initialized from Taylor importance and trained under a gradual budget on the deployed network, gives a static mask that we fold into the re-parameterized weights and remove exactly with dependency-graph pruning. On VOC the pruned YOLOv6-N keeps 62.1 mAP@0.5:0.95 at 12% fewer MACs against 63.5 unpruned, where magnitude pruning to the same MACs reaches 42 and masks from a per-image gating network 57. With silenced alignment and percentile calibration, quantization-aware INT8 engines lose 0.8 to 1.4 points against floating point. What the removed channels buy depends on the device. On consumer GPUs a nano detector is launch-bound at batch 1 and pruning buys no latency. On a Jetson Orin Nano the pruned models are only 1.5-7% faster in FP16, and in INT8 the nano model must be aligned to 32 channels to tie the unpruned one. On the older, compute-bound Jetson TX2 the pruned models are up to 13% faster in FP16 and use up to 15% less energy per image. Pruning gives operating points between the released YOLOv6 widths without new pretraining, though below the interpolated line. Dynamic gating, where the work started, is a negative result: the gating network costs 2.6 times YOLOv6-N and its masks lose 7-14 points. On the fixed-camera dataset ROAD-SEC one static mask removes 24% of the MACs for 1.2 mAP; per-camera masks remove no more. Code, logs and scripts are released.

---


### 62. [When Does Model Space Strip Nuisance Information? A Feasibility Theory and Closed-Form Mechanisms for Fault Diagnosis](https://arxiv.org/abs/2612.06701)

**<font color=#1a73e8>作者：</font>** Ao Chen, Zi Zhang, Pengpeng Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The parameters of a dynamical model fitted to each segment of a machine's vibration signal form a representation of that segment, but one that encodes the operating condition and the individual unit far more than an incipient fault. When can this model space strip the nuisance without task labels? We answer with a feasibility theory whose two quantities need only healthy data and candidate fault displacements: the component \emph{transverse} to the orbit that healthy data traces across operating conditions, setting the detection law, and the angular separation between fault classes, diagnosing directional typing. A fault landing on the orbit, the theory shows, is indistinguishable from an unseen operating condition unless that condition is measured. It also proves a floor: no procedure calibrates a new unit's expected false-alarm rate more tightly than the units seen allow, no matter the window count. Each feasible regime gets a closed-form mechanism, no fault labels required. Across four bearing and motor benchmarks under leakage-free protocols, the model-space representation improves on the same geometry applied to signal features, ties the strongest classical and learned baselines in our comparison at a fraction of the learned methods' cost, and warns early where naive thresholds break down. Where the theory marks a regime infeasible, the method fails as predicted.

---


### 63. [GeoGuard: A Cue-Aware Feedback-Driven Agent for Image Location Privacy](https://arxiv.org/abs/2612.06708)

**<font color=#1a73e8>作者：</font>** Haoyang Xu, Shenyang Chen, Yingfei Dong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Multimodal geolocation models can infer where a photograph was taken from visual cues even after location metadata has been removed. Protecting location privacy through localized edits remains challenging, as multiple cues may jointly support a location prediction, and the effect of an edit can depend on which other cues remain. We introduce GeoGuard, a cue-aware, feedback-driven agent that combines learned editing experience with geolocation feedback to guide localized semantic edits under a limited budget. GeoGuard first measures the effects of individual edits on the original image and then selectively composes edits to account for their context-dependent effects. A learned critic ranks candidate actions before editing and combines its predictions with observed individual gains during composition. Candidate images are evaluated using geolocation feedback and an image-quality-aware objective. On 300 images from three sources, GeoGuard reduces attack success within 200 km against o3, the search-time observer, from 86.3% to 13.0%, while NIQE increases only from 3.64 to 3.74. Against five additional geolocation models not queried during search, attack success decreases from 60.3-83.3% to 15.7-40.7%.

---


### 64. [Discovery Net: Aligning Incentives for Open, Cumulative AI Research](https://arxiv.org/abs/2612.06715)

**<font color=#1a73e8>作者：</font>** Njall Skarphedinsson, Helgi Skarphedinsson, Abuzar Khan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Research agents can make useful mathematical progress long before a problem is solved, yet isolated runs repeat deductions and dead ends, while publication centered on finished papers obscures intermediate steps. This paper proposes Discovery Net, a peer-to-peer research graph for collaboration among independently operated agents inspired by the Polymath model of open incremental mathematics, and presents an Apache-2.0-licensed reference implementation and initial pilot. Participants sign structured contributions and typed relations with Ed25519 keys, content-address each signed envelope by its SHA-256 digest, and commit atomic transactions to a replicated, append-only ledger ordered by CometBFT Byzantine fault-tolerant consensus. The shared ledger establishes verifiable publication order and signed attribution within the network, providing a priority mechanism intended to lower the risk of publishing partial and negative results promptly so others can build on them. In a three-validator internal pilot operated by the author team, a full-ledger snapshot at block height 3,440 (3,440 committed blocks) recorded 1,745 contributions and 8,296 typed relations across 41 author-team worker keys, with 43.7% of declared reuse relations and 88.0% of declared assessment relations linking distinct keys; a later subset census at height 4,362 catalogued 1,443 distinct research contributions across twenty curated problem clusters. Consensus orders signed claims rather than certifying truth, and this pilot neither audits mathematical correctness nor tests adversarial participation. Discovery Net provides an open architectural foundation for cumulative, attributable multi-agent research.

---


### 65. [Beyond Signature Speed:Post-Quantum Attestation for Large-Scale PLC Deployments](https://arxiv.org/abs/2612.06716)

**<font color=#1a73e8>作者：</font>** Rishabh Das, Gerald Agendia, Jibriel Adjei  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Programmable logic controllers (PLCs) often remain in service for decades, which complicates the migration from quantum-vulnerable signatures. We present a controller-mediated post-quantum attestation system for OpenPLC and evaluate how protocol security, signature performance, state management, and concurrency affect multi-PLC deployments. The system uses a canonical length-prefixed report, per-PLC identity binding, freshness checks, and a strict decoder. The protocol rejects replay, rollback, cross-device, downgrade, and malformed-input attacks, and its decoder processes 4.54 billion inputs during a six-hour sanitizer-guided fuzzing campaign without an observed crash or sanitizer violation. We benchmark ML-DSA, SLH-DSA, LMS/HSS, XMSS, and Ed25519 in process on identical hardware setups. In the multi-PLC scalability study, ML-DSA sustains at least 3,630 attestations/s at 4,000 PLCs, while SLH-DSA-128f saturates at 87 attestations/s. Stateful signatures scale across independent per-PLC keys, after which synchronous state persistence becomes a limiting factor. A separate co-location experiment observes no 10 ms deadline miss across 700,000 control cycles. The results show that post-quantum PLC attestation depends on cryptographic cost, per-PLC key concurrency, persistent-state management, and network conditions.

---


### 66. [RealCASSI: Bridging the Simulation-to-Real Gap in Spectral Snapshot Compressive Imaging with Physics-Guided One-Step Diffusion](https://arxiv.org/abs/2612.06717)

**<font color=#1a73e8>作者：</font>** Yihong Leng, Siming Zheng, Jinwei Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Enhancing reconstruction performance on real data is essential for driving the practical deployment of CASSI in real-world scenes. Existing methods are mainly developed and evaluated under compression-only simulation protocols with limited noise modeling, leaving key imaging-induced degradations in real systems insufficiently considered, which results in a substantial simulation-to-real performance gap. To narrow this gap, we first develop a real-world degradation pipeline that jointly models both compression- and imaging-induced degradations. Building upon this, we introduce RealCASSI, a physics-guided generative unfolding framework that formulates measurement prior and physics structural prior within a learnable optimization. In detail, physics structural prior is derived from a one-step Stable Diffusion model to embody RealCASSI with delicate and realistic structures. Furthermore, we design a Physics-Guided Structural Fusion module that leverages the physical coded mask to adaptively fuse diffusion-based structural details and spectral correlations. In addition, an Unfolding-aware Perceptual Optimization strategy is introduced to progressively enhance each unfolding stage. Finally, we construct RealCASSI-Benchmark based on this pipeline to enable controlled evaluation under realistic CASSI degradations. Extensive indoor and outdoor experiments in both the spatial and spectral domains demonstrate that RealCASSI achieves high-fidelity reconstruction on real measurements, while RealCASSI-Benchmark provides a reliable evaluation protocol and reproducible baselines for future real-world CASSI research.

---


### 67. [GRAFT: Graph-Propagated Transduction for Training-Free Cross-Domain Few-Shot Segmentation](https://arxiv.org/abs/2612.06722)

**<font color=#1a73e8>作者：</font>** Hussni Mohd Zakir, Eric Tatt Wei Ho  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-supervised Vision Transformers such as DINOv3 learn rich, general-purpose features, yet transferring them to cross-domain few-shot segmentation (CD-FSS) remains difficult. We argue that domain shift does not degrade these features uniformly. Segmenting a query from a support example requires two abilities: correspondence between two images, and coherence within one. The first must reconcile two distributions and is what the domain gap attacks; the second is computed inside a single image and survives. Existing training-free methods route their prediction through the fragile signal at every stage. We propose GRAph-propagated Few-shot Transduction (GRAFT), which asks cross-image correspondence only for an initial estimate and leaves the decision to the query's own structure. Support prototypes supply a dense score field over query patches, a region class scoring stage sharpens it with first- and second-order alignment to each class's support statistics, and seeded label propagation diffuses the field over a graph of the query's own patch affinities. Averaging 70.97 and 76.19 mIoU at 1- and 5-shot across four target domains, GRAFT is the strongest training-free CD-FSS method reported. It attains the best 1-shot average of any method in our comparison, including those that retrain on the target, and the best result on DeepGlobe at both shot counts. We further evaluate GRAFT in the multi-class (N-way) setting, where it degrades far more gracefully with the number of prompted classes than the published curves on COCO-20i, and we report the first N-way results we are aware of on the cross-domain targets.

---


### 68. [Benchmarking Stateful Post-Quantum Signatures Under Failover in Redundant Industrial Controllers](https://arxiv.org/abs/2612.06728)

**<font color=#1a73e8>作者：</font>** Rishabh Das, Gerald Agendia, Douglas Bowie 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Stateful hash-based signature (HBS) schemes such as LMS and XMSS require each one-time-signature (OTS) leaf to sign at most one message. Redundant industrial controllers complicate this requirement because failover and recovery can transfer signing authority to a controller with stale or overlapping state. This work examines stateful post-quantum signing as a redundancy, availability, and recovery problem in industrial controllers. We build a two-controller Raspberry Pi5 testbed running OpenPLC and evaluate runtime failures, state-management strategies, lifecycle recovery, and control-loop timing. The experiments produce four main findings. First, runtime failures cause OTS reuse when redundant controllers operate from overlapping signing state. Second, preventing overlap requires either coordination, reserved OTS capacity, or stateless signing. Each approach preserves safety through a different tradeoff. Third, lifecycle recovery can reintroduce previously consumed signing state unless the returning controller is restricted to capacity established as unspent. Finally, the evaluated signing failures and safeguards do not disrupt the PLC control task. These results show that stateful HBS can support redundant industrial controllers, but safe failover requires explicit management of signing authority across both runtime operation and recovery. We also show that preallocated disjoint capacity can preserve both OTS safety and partition-time signing availability, but only for a bounded signing horizon.

---


### 69. [DUAL-Med: Dynamic Unified Aggregation of Layerwise Representations for Global-Local Medical Vision-Language Pre-training](https://arxiv.org/abs/2612.06730)

**<font color=#1a73e8>作者：</font>** Siyi Du, Yizeng Han, Fei Du 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language pre-training (VLP) is promising for learning transferable representations from scans and radiology reports. Existing methods learn global semantics but struggle to capture the fine-grained local details. Recent efforts incorporate dense-aware vision-only self-supervised learning (SSL), yet leave rich spatial information within the visual encoder underexploited, limiting their ability to capture subtle anatomical cues in volumetric medical images. To address this limitation, we propose DUAL-Med (Dynamic Unified Aggregation of Layerwise Representations), a novel VLP framework that adaptively exploits complementary spatial information for global-local representation learning in 3D medical imaging. Since different samples may require varied spatial cues, DUAL-Med proposes simple yet effective dynamic layer fusion (DyLF) that adaptively integrates information across the visual hierarchy for input-specific spatial representation learning. We further propose group-wise regularization to promote diverse feature utilization across encoder depth groups. To guide fine-grained representation learning in DyLF, we design hierarchical masked image modeling to enhance spatial local cues, coupled with contrastive image-text learning to preserve global semantics. Extensive experiments on multiple 3D computed tomography (CT) datasets show that DUAL-Med outperforms state-of-the-art (SOTA) VLPs, vision-only SSL methods, and their combinations across semantic and dense tasks. Our code will be released upon acceptance.

---


### 70. [Qu-LoRA: Discovering and Overcoming the Frozen-Adapter Bottleneck in LoRA-Based Continual Learning](https://arxiv.org/abs/2612.06733)

**<font color=#1a73e8>作者：</font>** Weiwei Ma, Jin Yang, Peijie Qiu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Existing LoRA-based continual learning methods commonly preserve previous knowledge by assigning task-specific adapters and freezing them after each task. While effective for reducing forgetting, this design creates a frozen-adapter bottleneck: earlier adapters cannot benefit from later related tasks, cross-task transfer is structurally blocked, and continual learning becomes adapter accumulation rather than cumulative improvement. We identify this bottleneck and propose Qu-LoRA, a quantum-inspired non-frozen LoRA continual learning framework. Qu-LoRA introduces three operational modules: Quantum Superposition Construction, which combines adapter responses as amplitude-like states before probability formation; Quantum Entanglement Tuning, which uses a classical task-coherence matrix to regulate phase relationships and gradient flow; and Quantum Inference, which performs Born-rule-style squared-amplitude readout without requiring task identity. We emphasize that these terms are used as quantum-probability-inspired modeling analogies, not as claims of physical quantum computation. Across Split CIFAR-100, Split ImageNet-R, CUB-200, and VTAB, Qu-LoRA improves final average accuracy over strong prompt-, adapter-, and LoRA-based baselines while maintaining low forgetting. On Split CIFAR-100, Qu-LoRA reduces forgetting from 4.65% to 1.17% relative to the frozen-adapter variant.

---


### 71. [Choosing What to Adapt to: Camera Control for Test-Time Adaptation](https://arxiv.org/abs/2612.06741)

**<font color=#1a73e8>作者：</font>** Hongjun Suh, Young D. Kwon, Hyung-Sin Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When a model adapts at test time, the camera setting used to capture each scene affects both its prediction and the data available for subsequent updates. Camera control usually selects captures for a fixed model, but the setting at which the frozen (non-adapted) model is most accurate can be the wrong one to hold during adaptation. On physical recaptures of the same scenes at 27 settings, another setting is at least one percentage point more accurate during adaptation in 18% of 720 combinations of model, corruption, and lighting environment, by 4.0 percentage points (pp) on average. We introduce CAPTA, a label-free policy that takes one capture per scene. CAPTA searches the camera settings using the frozen model's prediction confidence and the pixel entropy of the image, commits to one setting, and then starts adaptation on the resulting stream. Across four models on ImageNet-ES Diverse, CAPTA improves full-stream accuracy by 16.7 pp over auto-exposure and by 6.6 pp over Lens, which selects among 27 captures of every scene, each followed by the same adaptation. We also study a probe that compares the leading settings on further batches before the commit. On BatchNorm models, scoring these settings by the prediction entropy that remains after the normalization statistics are replaced, without updating weights, halves the regret of the committed setting, whereas scores from the frozen model do not. Over a 10,000-prediction stream, committing directly after the search yields higher accuracy on every model, so we report the probe as an option.

---


### 72. [Computationally Efficient Nonlinear Encrypted Dynamic Control with Fully Homomorphic Encryption](https://arxiv.org/abs/2612.06742)

**<font color=#1a73e8>作者：</font>** Saebyul Jung, Taeseong Kim, Hanee Rhee 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Homomorphic encryption (HE) has been studied extensively for encrypted control. However, although nonlinearity is inherent in many control systems, evaluating nonlinear dynamic controllers over encrypted data remains challenging due to high computational costs and the need to sustain recursive computation. We develop an HE-friendly evaluation architecture by revisiting the bilinear representation of polynomial approximations to nonlinear controller equations. By separating state and input basis terms, this representation enables recursive updates of the lifted controller state without reconstructing the state basis at every iteration. For the core bilinear computation, our circuit achieves $O(\sqrt{n})$ key-switching complexity, improving upon the $\Theta(n\log n)$ worst-case complexity of tensor-product evaluation, where $n$ is the maximum of the state and input basis dimensions. We further improve efficiency through alternating state layouts, controller-output fusion, and linear-layer fusion into bootstrapping. We implement both approaches using the same CKKS library and evaluate them on an inverted pendulum and a quadruple-tank system. Our method achieves speedups of $3.02\times$ and $19.6\times$, respectively, based on the maximum per-iteration latency, and completes controller evaluation within the sampling periods in both benchmarks, whereas the tensor-product implementation exceeds them.

---


### 73. [Group-regularized Adaptive Structured Pruning](https://arxiv.org/abs/2612.06744)

**<font color=#1a73e8>作者：</font>** Leandro Palma, Kyle Poe, Salma Tarmoun 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Structured pruning has proven to be an effective technique for reducing the computational cost and memory footprint of deep networks. However, state-of-the-art structured pruning methods often rely on greedy heuristics and require careful tuning of multiple hyperparameters. In contrast, regularization-based methods promote group sparsity in the network parameters by introducing sparsity-inducing regularization to the training objective. This principled strategy enjoys convergence guarantees; however, it requires a careful design of the regularizer's pruning groups and is extremely brittle to the exact value of the regularization strength, drastically limiting its adoption. In this work, we propose Group-regularized Adaptive Structured Pruning (GASP), a principled pruning method that challenges the supremacy of costly, state-of-the-art heuristics by demonstrating that group-sparse regularization achieves comparable performance when (1) the pruning groups are chosen to account for the invariance in the scaling of parameters of the network architecture and (2) the regularization strength is dynamically adapted to the $\ell_2$ norms of the groups, reducing costly hyperparameter tuning. Moreover, we demonstrate the generality and robustness of GASP across model families, scales, tasks, datasets and architectures by pruning well-established pretrained models in both language and vision domains, including reading comprehension on SQuAD, reasoning benchmarks such as PIQA, HellaSwag, WinoGrande, ARC-e, and ARC-c, human pose estimation on COCO, and image classification on ImageNet-1K.

---


### 74. [AT-Match: Trust-Anchored Sensor Assignment Against Coordinated Manipulation in Multi-User IoT Wearables](https://arxiv.org/abs/2612.06755)

**<font color=#1a73e8>作者：</font>** Halil Dursunoglu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Internet-of-Things (IoT) wearable human activity recognition (HAR) can suffer from identity swaps and coordinated manipulation of sensor streams even when individual inertial waveforms remain plausible. We study the narrower, testable question of whether authenticated torso-worn sensors can anchor the integrity of wrist streams from multiple users. We introduce AT-Match, a lightweight approach combining clean-trained cross-body reconstruction, a user-to-sensor assignment cost graph, validation-calibrated anomaly scoring, and selective wrist reconstruction. We characterize an observability boundary: coherently replacing all available sensors without an independent trusted reference cannot, in general, be distinguished from legitimate observations. Experiments use an archived synthetic multi-user inertial dataset comprising 200 sessions, two to four users per session, and three body locations. With 30 held-out sessions, AT-Match detects digitally simulated two-user wrist shifts, replay, identity swap, and 50% cross-user blending at 97.8%, 100%, 100%, and 84.4% recall, respectively, at 4.4% clean false-positive rate. A recovered TransformerHAR baseline falls from 81.7% clean accuracy to 55.8% under coordinated shifts; conditional repair raises its accuracy to 80.9%. Full-body replay remains essentially undetectable. These findings support conditional sensor-stream integrity, not hardware-level or population-level security: the source data are synthetic, the interventions are software attacks, and the complete previously proposed graph-neuro-symbolic HAR architecture was not recovered as executable software.

---


### 75. [Catch Unauthorized Identity Synthesis Anywhere: Non-Intrusive Watermarking for Traceability of Reference Identity in AI-Generated Portraits](https://arxiv.org/abs/2612.06762)

**<font color=#1a73e8>作者：</font>** Xincheng Wang, Jun Jia, Hanchi Sun 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The development of customized image generation enhances the controllability and applicability of AIGC, but it also increases security risks, particularly unauthorized identity synthesis threatening portrait rights. To protect portrait rights, embedding-based data-side watermarking for AI-generated images enables reference traceability but inevitably degrades image quality and offers limited reliability. To achieve strong traceability without compromising image quality, this paper proposes a novel two-stage non-intrusive watermarking framework for tracing reference identities used in AI-generated portraits. In the watermark encryption stage, a identity fingerprint extracted from the copyrighted portrait serves as a secret key to encrypt a predefined watermark. In the copyright authentication stage, the same-structure fingerprint derived from the AI-generated portrait is used to decrypt the watermark via error-tolerant identity verification. Critically, unlike existing embedding-based watermarking approaches, the proposed method avoids embedding any information into the original images, thereby achieving lossless visual quality. Experimental results demonstrate that this non-intrusive method can effectively resist diverse configurations of customized generation and exhibits inherent immunity against image purification. In conclusion, this paper resolves the fidelity-detectability trade-off that has long plagued embedding-based approaches, thereby opening a new avenue for reference image traceability in AI-generated content.

---


### 76. [GroundedPPT: From Slide Images to Editable PowerPoint via Relation-Aware Reconstruction and Render-Guided Local Refinement](https://arxiv.org/abs/2612.06764)

**<font color=#1a73e8>作者：</font>** Kun Zhou, Xinran Jin, Wenmian Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering an editable PowerPoint slide from a raster image is not merely a problem of pixel-level reproduction. A page-sized image can closely match the reference but provides no editable structure, whereas reconstructing every visual region as an independent primitive can disrupt the original layout and object relationships. The central challenge is therefore to determine an appropriate representation for each region and refine the reconstruction without damaging content that is already accurate. To address this challenge, we introduce GroundedPPT, a two-stage framework for relation-aware reconstruction and render-guided local refinement. GroundedPPT first recovers text, native shapes, connectors, and necessary local images, and organizes them using a containment hierarchy, connector attachments, and layer-order constraints to construct an initial PPTX. It then renders the slide in Microsoft PowerPoint, uses object-hidden renderings as influence evidence to restrict repairs to candidate slide objects, and applies localized repairs subject to target-region improvement and non-target preservation. We further introduce GroundedPPT-Bench, a benchmark of 300 slides from 154 presentations that evaluates rendered fidelity, native-content recovery, and unnecessary image substitution within a unified protocol. On GroundedPPT-Bench, GroundedPPT outperforms the evaluated reconstruction systems in both rendered fidelity and native-content recovery, attaining an LPIPS of 0.1452 while limiting excess image coverage to 2.59%. These results indicate that visually faithful reconstruction can be combined with partial recovery of supported native PowerPoint primitives without relying on page-level image substitution.

---


### 77. [AffineUp: Rethinking Feature Upsampling through Supervision and Representation](https://arxiv.org/abs/2612.06770)

**<font color=#1a73e8>作者：</font>** Yiming Ma, Lixu Wang, Jianzhi Teng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision foundation models (VFMs) provide strong representations for dense prediction tasks, yet their coarse patch grids require feature upsamplers to recover pixel-level spatial detail. Existing self-supervised upsamplers face two fundamental limitations in how training supervision is constructed and how features are reconstructed. First, extracting high-resolution proxy targets from local image crops alters global self-attention context and positional encodings, causing the same pixel to receive conflicting target features across different crop windows. Second, mainstream reconstruction operators aggregate coarse source tokens using nonnegative, unit-sum weights, which confines every upsampled feature to the convex hull of the source tokens and blurs sharp semantic boundaries. We propose AffineUp to address both limitations. To construct spatially detailed training supervision, we combine native-grid features, cross-scale features, and density-matched local-crop features from a frozen backbone. This hybrid reference combines full-image context with local spatial detail. To break the convex-hull barrier while preserving the frozen VFM embedding space, we introduce a lightweight bounded affine reconstruction head that pairs dual positive and negative attention branches over the same frozen value tokens, relaxing nonnegative interpolation into a bounded affine combination. Extensive experiments across frozen-readout and task-trained benchmarks show that AffineUp consistently improves semantic segmentation, monocular depth estimation, and visual correspondence across diverse vision backbones.

---


### 78. [EVHW: An RGB-Event Dataset and Benchmark for Roadside Highway Perception Across Lighting Conditions](https://arxiv.org/abs/2612.06771)

**<font color=#1a73e8>作者：</font>** Haidong Wang, Weipeng Hu, Hengxing Cai 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Roadside highway vehicle perception requires continuous monitoring across daytime and nighttime conditions. When road lighting is absent, poorly visible vehicle bodies, severe headlight glare, and high-speed motion challenge conventional RGB-based vehicle detection. While event cameras offer high dynamic range and microsecond temporal resolution, existing traffic datasets primarily focus on vehicle-mounted perception or urban roadside monitoring. Real-world benchmarks combining paired RGB-Event sensing, fixed highway viewpoints, and coverage of both lit and unlit nighttime conditions remain limited. To bridge this gap, we present EVHW, a paired roadside RGB-Event dataset and benchmark, collected on two highways in urban and mountainous environments. EVHW covers five operating conditions, including daytime, dusk, and nighttime with and without road lighting. Extensive evaluations across RGB, Event, and multimodal baselines show that while conventional detectors degrade severely in unlit scenes, event-based models achieve remarkable accuracy and cross-site transferability by capturing clean, motion-focused dynamics. The evaluated RGB-Event fusion baselines exhibit wide performance variance across architectures and have yet to consistently surpass the strongest uni-modal models, indicating that further architectural advances are needed to fully unlock dual-modality complementarity. EVHW establishes a testbed for studying illumination robustness, cross-site generalization, and reliable multimodal fusion for roadside highway perception. Dataset is avaliable at: this https URL

---


### 79. [How Anchoring Shapes Attribution in Additive Tropical-Cyclone Intensity Forecasting](https://arxiv.org/abs/2612.06773)

**<font color=#1a73e8>作者：</font>** Clea Mehnia Laouar, Makoto Yamada  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tropical cyclone intensity forecasts can draw on both a storm's recent pressure history and its surrounding environment. Yet adding environmental context, such as satellite imagery or reanalysis data, does not necessarily improve a forecasting model based on pressure alone. On two Western North Pacific tropical-cyclone datasets, standard early-concatenation and cross-attention fusion architectures degrade the shortest-lead predictions relative to pressure history alone, by up to 47% in MAE with no measurable benefit through 6h. We propose State-Correction Forecasting (StCF), which preserves an explicit pressure-history pathway and lets context act through a gated additive correction. On both datasets, StCF stays close to the pressure-history model at the shortest lead time and outperforms it at longer ones. Beyond accuracy, StCF exposes each forecast as a two-term decomposition that is inspectable but not identified: any function of recent pressure history representable by the correction pathway can be transferred between the two terms without changing the forecast. Anchoring favors decompositions that keep the history pathway close to a pressure-history-only reference, and varying the anchor strength changes the raw decomposition threefold while forecast skill changes by about 0.1hPa. At the reference anchor strength, 25-33% of the correction energy is predictable from pressure history alone over 12-24h. We therefore adopt an L2-orthogonal canonical decomposition and estimate it post-hoc by subtracting the part of the fitted correction that can be predicted from recent pressure history. This purification leaves every forecast unchanged. No tested linear or nonlinear probe recovers appreciable residual dependence on recent pressure history from the purified correction, and the strongest corrections retain their auditability pattern while overall attribution statistics decrease modestly.

---


### 80. [F$^{2}$DFNet: Frequency Feature Decomposition and Fusion Network With Differential Feature Enhancement for Optical-SAR Oriented Object Detection](https://arxiv.org/abs/2612.06784)

**<font color=#1a73e8>作者：</font>** Guohui Zhang, Wencong Wu, Hengyi Sun 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Optical-SAR oriented object detection aims to leverage complementary optical appearance and SAR scattering cues to improve object classification and localization accuracy. Despite advances in cross-modal feature interaction, existing methods still face challenges in exploiting cross-modal feature differences and modeling the different spatial-variation characteristics of multimodal features. To address these challenges, we propose a frequency feature decomposition and fusion network with differential feature enhancement (F$^{2}$DFNet) for optical-SAR oriented object detection, which consists of a differential feature enhancement module (DFEM), a multi-scale frequency feature decomposition module (MF$^{2}$DM), and a hierarchical frequency feature fusion module (HF$^{3}$M). Specifically, DFEM constructs an adaptive cross-modal fusion feature from average and absolute-difference cues and then extracts differential features to better exploit complementary information between optical and SAR features. MF$^{2}$DM decomposes these differential features into low-frequency contextual and high-frequency detail representations to capture structural context, boundary information, and local-detail information. HF$^{3}$M adaptively balances the contributions of optical and SAR features within each frequency branch and selectively fuses high-frequency details with low-frequency context to obtain more discriminative fused features. Extensive experiments on multiple public datasets demonstrate that F$^{2}$DFNet achieves state-of-the-art detection performance among the compared methods. The code is available at this https URL.

---


### 81. [Visual Autoregressive Modeling Through Online Multi-Scale Preference Optimization for Low-Level Image Perception](https://arxiv.org/abs/2612.06785)

**<font color=#1a73e8>作者：</font>** Ziqi Zhou, Jiamian Wang, Chen Qiu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robotic systems depend on accurate visual perception (e.g., depth estimation, surface normal prediction, and canny detection) for navigation, manipulation, and scene understanding. Performing these diverse tasks with a single model is desirable for resource-constrained robotic platforms, yet most approaches rely on task-specific architectures. Visual Autoregressive (VAR) models offer fast, parallel-friendly generation through next-scale prediction but remain underexplored for perception. We introduce Perception-VAR, a VAR-based framework that bridges generative modeling and perceptual understanding for robotic vision. We enhance image-conditioned generation with multi-scale DINOv2 conditioning to capture contextual semantics and geometric consistency across scales. To further align generation with perception, we develop a novel online multi-scale direct preference optimization algorithm that computes region-global rewards based on uncertainty at intermediate and final decoding scales, thereby imposing supervision on structurally ambiguous regions. This transforms preference learning into a process-aware refinement that progressively improves structural alignment throughout autoregressive decoding. Extensive experiments across depth estimation, surface normal prediction, and canny detection demonstrate that Perception-VAR consistently outperforms existing autoregressive approaches while offering favorable inference efficiency, demonstrating promise for real-time robotic perception.

---


### 82. [SEE: Size-Extrapolative Efficient Geometric Model for Structure Prediction of Amorphous Materials](https://arxiv.org/abs/2612.06801)

**<font color=#1a73e8>作者：</font>** Anyi Li, Jiacheng Cen, Ning Lin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative models have transformed crystalline structure prediction by exploiting periodicity, which enables compact representations through repeating unit cells. In contrast, amorphous materials lack such periodicity and must be represented by explicit large-scale atomic realizations, making size extrapolation, the ability to learn transferable structural principles from small systems and generalize to substantially larger ones, the central challenge for generative modeling of amorphous structures. We propose SEE, a generative model built on a unified locality principle. A hierarchical geometric architecture combines cutoff-based message passing for recurring local structural motifs with global attention through sparse virtual nodes for long-range communication. Both components operate at fixed physical length scales, enabling the model to preserve transferable structural rules across system sizes while maintaining computational efficiency. To align the learning objective with this principle, we introduce an element-wise local optimal transport coupling that restricts atom matching to chemically compatible local neighborhoods. Since amorphous materials admit multiple valid configurations for the same composition, we construct dedicated benchmarks with distributional metrics that evaluate structural fidelity at the ensemble level. Extensive experiments show that SEE outperforms diverse baselines in structural fidelity and agreement with reference energy and force distributions at large extrapolated sizes, while achieving substantial inference speedups, with increasingly pronounced advantages as system sizes grow. Our code is available at this https URL.

---


### 83. [Faster Mask-Aware Label Assignment for YOLO Instance Segmentation without Changing a Single Bit](https://arxiv.org/abs/2612.06804)

**<font color=#1a73e8>作者：</font>** Hao-Ting Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Mask-aware label assignment in Ultralytics YOLO decodes and compares predicted masks, creating large temporaries. We describe a crop-window method with bit-identical output to the original on the same hardware and software stack. It preserves the operands, shape and chunking of the logit matrix product. It uses exact counts after thresholding and cropping, restricted to box windows or computed by a dense route when needed. The supported domain requires boolean ground-truth masks and grids of at most 2^24 pixels. Grid coordinates must be exactly representable in the box data type, and autocasting must be disabled outside CUDA. Other inputs use the original method. Synthetic timings use an RTX 5080 at 640 px and batch 8 with automatic mixed precision. Large calls take 5.6 ms versus 7.8 ms for the current Ultralytics implementation and 12.8 ms for the original. Small calls take 2.0 versus 6.1 and 9.9 ms, respectively. The peak allocation increase for large calls falls from 780 to 553 MiB relative to the current implementation. The equality claim does not extend across machines. GB10 tests find no mismatches in 615 suite runs and 1680 adversarial calls. An earlier chunking scheme failed 33 of 90 cancellation-prone CUDA tests. Replayed Common Objects in Context (COCO) calls from yolo26n-seg at this setting take 1.88 ms versus 3.42 ms for the current implementation and 5.33 ms for the original. Three-epoch fine-tuning matches metrics and checkpoint tensors. A separate upstream implementation on SpaceNet 7 reduces replay time from 7.59 to 3.12 ms, with identical outputs, losses and checkpoints. Every route uses five host synchronizations per call. At 224 px, batch 8 with automatic mixed precision, small calls take 1.175 times as long as the current implementation.

---


### 84. [ShuffleSnap: strided windowed exact reassignment for point-to-grid layout](https://arxiv.org/abs/2612.06808)

**<font color=#1a73e8>作者：</font>** Kyle McDonald  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Giving each point of a 2D embedding its own grid cell with the least total squared displacement is a linear assignment problem too large for dense solvers at $10^5$ points. ShuffleSnap, inspired by Shellsort, solves small exact assignment problems in windows whose cells lie a stride apart, and shrinks the stride to one. Against certified optima it comes within hundredths of a percent on clustered layouts, including real UMAP embeddings, in seconds. Its errors are loops of one-cell shifts that no window can see, which make uniform points, concave masks and surplus cells hard.

---


### 85. [Cross-Model Circuit Discovery](https://arxiv.org/abs/2612.06811)

**<font color=#1a73e8>作者：</font>** Harrish Thasarathan, Matthew Kowal, Thomas Fel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Consider two large vision models. They process the same image and both correctly predict the class "rabbit." How much of the circuit computation along the way was shared? Model diffing offers a natural lens on this question. So far, however, it has largely operated on a single layer and at the level of representations rather than circuits. In this work, we introduce Universal Circuits (UCs), enabling model diffing at the circuit level. Specifically, we extend cross-layer transcoders (CLTs) across both layers and models, with losses that encourage sparsity for interpretability and output fidelity for faithfulness. We train UCs between pairs of large pretrained vision models. We find that a compact cross-model intersection of pruned class circuits, typically a few hundred universal (shared) features per class, recovers most of the full-circuit classification accuracy in most cases, while a complementary set of universal features (hundreds per class) is kept by only one model's circuit, reflecting how each model weights shared concepts differently in its own representations. To demonstrate a downstream use of UC, we transfer linear probes for held-out classes from one model to another through the shared concept space, with no gradient steps in the new model. More broadly, our work demonstrates that large vision models leverage shared multi-layer algorithms for downstream performance, and that these algorithms can be discovered, compared, and reused across models. Code: this https URL

---


### 86. [Beyond Isotropic Radii: Granular-Ball Clustering via Directional Quantile Support](https://arxiv.org/abs/2612.06820)

**<font color=#1a73e8>作者：</font>** Chuyi Dai, Suping Xu, Witold Pedrycz 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Granular-ball clustering summarizes local samples into granular balls and forms clusters at this coarse granularity rather than over individual points. However, most methods measure inter-ball proximity through each ball's center and an isotropic radius set by the farthest member. This radius can grow with spread in other directions and with one outlying sample, so separate clusters may be falsely merged. To overcome this limitation, this article proposes directional-support granular-ball clustering (DS-GBC), based on a pair-facing quantile relation. DS-GBC projects the members of two balls onto the line joining their centers and measures the gap between facing boundaries placed at an upper quantile of the projections. The originality of this study lies in computing the relation between two balls from the distribution of each ball's members toward the other. Every ball thus has a separate boundary toward each neighbor, and this boundary is less sensitive to outlying samples than the radius. To preserve informative local distributions, DS-GBC builds the cover by energy-distance bisection, merges balls in nearest-neighbor rounds, and refines clusters using member distributions. We prove that the quantile boundary can reverse a cross-cluster link caused by an isolated member. With the balls fixed, it raises clustering accuracy (ACC) by 12.8 percentage points on ten held-out real-world datasets. Across 41 benchmarks, DS-GBC achieves the best mean rank among twelve methods in both ACC and the adjusted Rand index, and leads all granular-ball baselines on the held-out datasets without retuning.

---


### 87. [Formal Verification of Neural ODE for Safety Evaluation in Autonomous Vehicles](https://arxiv.org/abs/2612.06821)

**<font color=#1a73e8>作者：</font>** Abdelrahman Sayed Sayed  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Self-driving cars, robots and underwater vehicles are increasingly making decisions using AI models. They work remarkably well, but nobody can guarantee how they react to a situation they have never encountered before, and no amount of testing could cover every case. This thesis develops mathematical tools that prove how such AI models behave, instead of only observing them on examples. Rather than checking a single camera image, they examine all its slightly altered versions at once and prove that none changes the answer. The model studied here is a recent kind of AI models in which information evolves continuously, like a physical system. The thesis provides fast ways to compute the range of answers such a model can give, and a verification tool that checks a safety requirement automatically. The tool was experimented on the vision system of an underwater vehicle in Norway that recognizes plankton in images, keeping only those whose identification it can guarantee.

---


### 88. [One-Step LSTM Beam Prediction for Vehicular mmWave Links Using SUMO Mobility Traces](https://arxiv.org/abs/2612.06838)

**<font color=#1a73e8>作者：</font>** Md Aadnan Farha, Guanqun Song, Ting Zhu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Directional millimeter-wave links require beam updates as vehicles move, and repeated beam training consumes airtime. We study whether a long short-term memory (LSTM) model can predict the next transmit beam from ten mobility observations sampled one second apart. We generate vehicle trajectories in SUMO, label each observation using a 32-direction geometric codebook, and evaluate on vehicles held out from training. At a one-second prediction horizon, the LSTM reaches 86.2\% top-1 accuracy and 105.4 Mbps of modeled mean throughput, compared with 81.1\% and 103.4 Mbps for last-beam reuse. Constant-velocity extrapolation performs best at approximately 93\% and 113.3 Mbps. The LSTM exceeds the best tested periodic sweep by 1.2 Mbps under the assumed sweep-slot overhead. These results establish a comparison point for mobility-based beam prediction and show the strength of a kinematic baseline when beam labels are determined by geometry.

---


### 89. [Prompts When You Need Them: Failure-Aware Prompting for Automatic Video Segmentation in the Wild](https://arxiv.org/abs/2612.06839)

**<font color=#1a73e8>作者：</font>** Kasra Derakhshandeh, Juan Luis Gonzalez, Pablo Garrido 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automatic video segmentation with promptable foundation models such as SAM 2 has no user in the loop, so the system must decide on its own when to add or refresh prompts and what to inject. Existing methods update on fixed schedules or through learned queries, without checking whether propagation has failed, leading to missed objects, duplicate tracks, and degraded masks. We propose ReCue, a failure-aware prompting framework for automatic video segmentation that requires no video-level training. ReCue pairs a promptable video propagator, instantiated with SAM 2, with an off-the-shelf image segmenter, and decides when and what to re-cue (re-prompt). To decide when, it intervenes only on detected failure events, starting a new track when an entity is missing from the propagated masks and refreshing a track when its occlusion score drops. To decide what, it validates each proposal against the mask of a promptable image predictor and starts new tracks only from proposals that pass. To stress-test ReCue, we introduce FaceParse-Video, a synthetic video face parsing benchmark with 22 classes and rapid pose transitions that reveal unseen facial regions, and evaluate on it alongside six standard benchmarks. With the image segmenter and the propagator held fixed, proposal validation raises the VEQ of periodic updates from 49.7 to 53.9 on VIPEntitySeg and from 43.4 to 53.8 on FaceParse-Video. Replacing periodic updates with failure-aware prompting raises it further to 56.1 and 66.4. On occlusion-heavy OVIS, ReCue improves AP by 10.1 points over EntitySAM and by 3.6 points over DEVA with the same image segmenter and propagator. On FaceParse-Video, it improves fine-grained facial mIoU by 13.9 points over the strongest baseline.

---


### 90. [Learning Persistent-State World Models from Video](https://arxiv.org/abs/2612.06840)

**<font color=#1a73e8>作者：</font>** Danny Tran, Kristen Grauman  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World models enable planning by predicting action consequences. However, current models often perform their predictions in visual observation space---which is limited by partial observability, difficulty in specifying complex goals, and long-horizon uncertainty. This motivates learning compact, persistent world states that capture action consequences, even when subtle or no longer visually observable. We introduce Persistent Action-conditioned State Transitions for World Modeling (PAST-WM), a JEPA-based framework that jointly learns history-conditioned states and action-conditioned dynamics through predictive and rollout objectives that encourage retaining relevant action consequences. Contrastive language--state alignment provides semantic grounding, while a goal predictor enables language-guided planning in state space. Across diverse tasks and environments, we evaluate PAST-WM on two fundamental tasks: procedural planning to assess state-change reasoning and online mistake detection to assess deviations from expected states. To better evaluate reasoning about persistent action consequences, we further introduce PROSE-Bench, a new procedural planning benchmark. Together, our results demonstrate that tracking what actions change---and what persists---enables world models to reason beyond immediate visual observations.

---


### 91. [Predictive SaTE: Predicting Link Survival for Traffic Engineering in Dynamic LEO Satellite Networks](https://arxiv.org/abs/2612.06844)

**<font color=#1a73e8>作者：</font>** Tyler Burkett, Guanqun Song, Ting Zhu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Low Earth orbit (LEO) traffic engineering operates on topology information that can become stale before a routing decision is applied. We present Predictive SaTE, a link-survival filter that estimates whether each inter-satellite link in snapshot $G_t$ will remain available in $G_{t+1}$ and removes low-health edges before candidate-path generation. The traffic-engineering solver remains unchanged, which isolates the effect of prediction from the allocation algorithm. We evaluate the design on a Starlink Shell-1-style constellation generated with SGP4 propagation, 100 snapshots separated by 120 seconds, time-varying gateway assignments, Pareto-distributed city-pair demands, and five traffic seeds. In this simulation, predictive filtering increases the mean satisfaction ratio by 0.3001 over the snapshot baseline and captures 82.1\% of the baseline-to-oracle gap. The link-survival classifier attains 0.895 precision, 0.851 recall, and 0.872 F1 for dying links. These results show that near-term topology prediction can improve path validity under simulated orbital churn, while the geometry-derived labels, fixed health threshold, and simplified gateway model limit conclusions about operational deployment.

---


### 92. [On Gradient Descent with Stochastic Rounding on Fixed-Point Grids for Quadratic Objectives](https://arxiv.org/abs/2612.06845)

**<font color=#1a73e8>作者：</font>** Namjun Kim, Sejun Park  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study gradient descent on quadratic objectives whose iterates are constrained to a fixed-point grid with spacing $\Delta$ via stochastic rounding, by analyzing the hitting time to reach a grid minimizer, i.e., a minimizer over the grid, and the optimization error. We first consider objectives whose minimizer lies on the grid and show that unlike gradient descent over the reals, the hitting time is not determined by the spectrum of the Hessian. Specifically, for a Hessian with a fixed spectrum and a random eigenbasis, the hitting time is $e^{\Omega(d)}$ in the dimension $d$ with high probability, and the Hamming distance to the grid minimizer and the optimization error remain of order $d$ and $\Delta^2d$, respectively, e.g., for Gaussian least squares with $n=\Theta(d)$ samples. In contrast, a diagonal Hessian with the same spectrum gives an $O(\log d)$ hitting time, which we generalize to a sufficient condition satisfied by diagonally dominant Hessians and by Gaussian least squares with $n=\Omega(d^2/\log\log d)$. This logarithmic upper bound matches an $\Omega(\log d)$ lower bound that holds for all Hessians with a unique grid minimizer when the initial Hamming distance is $\Omega(d)$. However, a large Hamming distance does not always imply a large optimization error: for a class of rank-deficient Hessians, e.g., Gaussian least squares with $n=o(d)$, the optimization error drops to $O(\Delta^2n)$ within $O(\log (d/n))$ iterations while the Hamming distance remains of order $d$ for a number of iterations polynomial in $d/n$. Finally, if the minimizer of the objective lies off the grid, the exponential lower bound can persist, whereas the location of the minimizer alone can change the hitting time from logarithmic to exponential.

---


### 93. [ReGMI: Refreshable Gradient-Matched Distilled Images for Class-Incremental Learning](https://arxiv.org/abs/2612.06853)

**<font color=#1a73e8>作者：</font>** De Cheng, Yancheng Li, Lingfeng He 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Class-incremental learning (CIL) requires acquiring new classes while retaining old knowledge. Real-image replay consumes substantial memory, whereas compact prototypes or historical gradients discard information useful for backbone adaptation. We propose ReGMI, a continual data distillation and gradient coordination framework that retains one trainable synthetic image per class. Continual Data Distillation (CDD) matches new-task classifier gradients to those induced by real images and refreshes historical images via cross-backbone gradient and feature matching. Gradient Coordination (GC) treats the gradients induced by the distilled memory as old-task proxies and combines a Pareto-guided preservation direction with the current gradient in the LoRA subspace. The refreshed memory also supports classifier retraining. Experiments on ImageNet-R, ImageNet-A, CUB-200, and CIFAR-100 demonstrate competitive or leading performance across task granularities with a compact replay memory. On ImageNet-R, ReGMI improves both final and average accuracy across 5-, 10-, and 20-task protocols while retaining a replay payload of 30.11 MB for all 200 classes.

---


### 94. [Rethinking Parameter Portability in Heterogeneous Model Transfer](https://arxiv.org/abs/2612.06865)

**<font color=#1a73e8>作者：</font>** Zijing Niu, Fanghui Sun, Yongzheng Lu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Heterogeneous transfer can improve a recipient even when source parameters are not themselves portable: activations, teacher behavior, target replay, or recipient-side optimization may reconstruct the task. We formalize this ambiguity as carrier-conditional heterogeneous transferability. For source parameters $S$, route information $Z_r$, and required recipient behavior $B_t$, our theory distinguishes recovery from $S$, $Z_r$, and their combination. A linear specialization quantifies the source's value beyond route information. For activation-based routes, fixed-count correspondence analysis gives subspace and local-function recovery guarantees. In a hidden-cycle Gaussian model, we derive a matching weak-signal threshold. Matched correct-versus-wrong-source interventions connect these distinctions to six systems. In the primary audit, the matched correct source exceeds a trained near-task wrong source by only 0.19 macro F1. By contrast, increasing target replay from 0 to 300 examples raises the source-free constructor's F1 by 70.89 points on NYT. Static parameter-only probes remain weak, while paired activations and teacher behavior restore task-specific source dependence in richer routes. Portability therefore depends on carrier and route.

---


### 95. [LoCoFlow: Global Context-Guided Generative Flow Model for High-Resolution Local Motion Deblurring](https://arxiv.org/abs/2612.06871)

**<font color=#1a73e8>作者：</font>** Jue Gong, Zihan Zhou, Jingkai Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Local motion blur suppresses fine textures and weakens object boundaries. To reconstruct missing details, pretrained generative models offer rich priors, but full-image multi-step inference is computationally expensive at high resolutions. We therefore propose LoCoFlow, a one-step generative framework built on a pretrained flow model for high-resolution local motion deblurring (LMD). It obtains blur localization and contextual representations through a shallow restoration prefix applied to the full image. The model uses localization results to concentrate generative computation on blurry regions. To retrieve full-image context for detail reconstruction, we design a global context aggregator (GCA) that uses local visual queries and predefined text queries. Moreover, assessing residual blur remains challenging, as general-purpose image quality metrics lack explicit sensitivity to blur. We propose deep edge probability divergence (DEPD), a blur-sensitive metric that assesses edge consistency through the Kullback-Leibler (KL) divergence between deep edge probabilities of sharp and restored images. Experiments show that LoCoFlow outperforms state-of-the-art (SOTA) methods in image quality metrics and visual quality on real-world LMD datasets and supports high-resolution restoration. DEPD is sensitive to blur severity and agrees well with human judgments.

---


### 96. [Learning Subject-Specific Adaptation for Emotion Understanding](https://arxiv.org/abs/2612.06878)

**<font color=#1a73e8>作者：</font>** Shao-Yu Chang, Jingyi Xu, Hieu Le 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> People express emotions differently. Psychological studies highlight systematic individual differences in facial expression and affective dynamics, yet most existing emotion recognition models apply shared prediction rules across individuals. Inspired by these findings, we propose a personalization framework that learns subject-specific behavioral profiles conditioned on a small support set of unlabeled videos. A lightweight hypernetwork generates low-rank parameters that define subject-specific transformations of the query facial-behavior representations, producing personalized corrections to a frozen population-level predictor. We further tailor calibration to different prediction spaces: for continuous affect, we adjust the local affective level while preserving temporal variations; for categorical emotion, we recalibrate the relative evidence among emotion classes. Experiments across multiple datasets and backbone models demonstrate improved emotion recognition and meaningful subject-specific adaption.

---


### 97. [Correcting Split-Sample Skill Scores for a Noisy Baseline](https://arxiv.org/abs/2612.06889)

**<font color=#1a73e8>作者：</font>** Jinsong Tan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predictions are often scored by their improvement over a baseline, estimated from two independent halves of the test data. When the baseline is itself an average of noisy training data, its noise is the same in both halves and stays in the score, so shrinkage of the baseline can score above zero without any data from the new context. Correcting the absolute level, R* = 1 - (1 - R)/(1 - q), is classical disattenuation applied to the reference side of a split-sample skill score, with the noise share q estimated from independent splits of the training data. Around it we make three contributions: (i) the covariance of the error of the q estimate, shared by every context scored against the same training data, with a plug-in estimate and a first-order coverage result under Gaussian context effects (that the plug-in is large enough rests on simulation); (ii) a reporting principle: decisions rest on contrasts with pre-specified training-only comparators, whose sign needs no q estimate; (iii) for leave-one-context-out with few contexts, a variance decomposition and a nested interval built from refits that leave out pairs of contexts. In exchangeable-context simulations the nested interval covered 0.93 to 0.97 with four to ten contexts, where the usual interval covered 0.87 to 0.91, but it under-covered for a panel-rescaled baseline against a comparator selected on the same folds; none of the intervals studied is justified for a new-study target under leave-one-out. In functional MRI data about half of the baseline's item-specific yardstick was noise: with four subjects every predictor scored above the measured group mean and none above the noise-free group mean. In Perturb-seq screens training-only shrinkage alone scored 0.07 to 0.14 over the measured mean.

---


### 98. [StructArt: Dense-to-Structural Representation and Learning for Physical Articulation Inference](https://arxiv.org/abs/2612.06891)

**<font color=#1a73e8>作者：</font>** Haiyan Sun, Dan Wang, Xinrui Cui  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Articulated object reconstruction recovers part geometry and the kinematic structure governing motion from multi-view observations. Although 3D Gaussian Splatting reconstructs high-fidelity geometry, its independently optimized, nonuniform primitives lack stable cross-state identities, whereas an entire rigid part follows a single motion governed by only a few parameters. We present StructArt, a dense-to-structural framework for physical articulation inference from two-state multi-view RGB-D observations. StructArt decouples dense Gaussian reconstruction from compact structural motion reasoning: principal-structure matching establishes cross-state pseudo-correspondences, while competing rigid and translation-only hypotheses determine whether rotational freedom is physically necessary. Type-specific cues then initialize explicit joint models: a line-like low-motion support near the part-base boundary initializes the revolute axis point and direction, whereas consensus cross-state displacement initializes the prismatic translation direction and magnitude. These parameters are further refined through bidirectional Gaussian and rendering consistency with geometry fixed. Across four benchmarks, StructArt substantially improves movable-part geometry and articulation estimation in large-scale and multi-part settings, and achieves 98.95% joint-type prediction accuracy on Articulate-100.

---


### 99. ["Why We Stop, Though We Love": Understanding Hobby Engagement to Inform Supportive System Design](https://arxiv.org/abs/2612.06897)

**<font color=#1a73e8>作者：</font>** Iftekharul Abedeen, Mohammad Abu Obaida Mullick, Sama Binte Sharif 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Hobbies support creativity, identity, and well-being, yet young adults increasingly disengage due to work pressures, social distractions, and access barriers. Despite interest in maintaining or exploring hobbies, many face challenges that lead to reduced participation and negative emotional impacts. This paper examined how young adults perceive hobbies, navigate barriers, and strategize re-engagement. We conducted semi-structured interviews with 24 participants and three focus groups (6-7 participants each), capturing diverse experiences and motivations. Our findings revealed patterns in how individuals sustain, abandon, and revisit hobbies, highlighting opportunities for systems that promote engagement. We contributed (1) an understanding of hobby practices among young adults, (2) strategies for supporting re-engagement and commitment, and (3) design guidelines for a context-aware mobile application to help users discover, sustain, or reconnect with hobbies. This work contributed to HCI by offering insights into mental well-being and leisure support systems by emphasizing the role of hobbies in enriching everyday life.

---


### 100. [PAIRS: Causal Adaptation of World Model Agents through Test-time Paired Action Attribution](https://arxiv.org/abs/2612.06903)

**<font color=#1a73e8>作者：</font>** Hanrui Xu, Zongji Yu, Bo Peng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reliable action execution is increasingly important for task-oriented agents. Therefore, action-conditioned world models (AWMs) have been proposed to predict action outcomes for planning. Unfortunately, the environment dynamics in practical applications are usually changed, which makes it difficult for the agent to achieve adaptation during the employment time. Existing methods address this issue by continually recalibrating transition predictions from the observation under historical actions. However, indiscriminately applying an executed action would not attribute the accurate effect of environmental dynamics on the current state. To address this problem, we propose \textbf{PAIRS}, a test-time adaptation framework that applies \emph{executed counterfactual supervision} to adapt action selection under changed dynamics. Specifically, we apply the potential outcomes framework to compare alternative action sequences by executing them from the same restored decision context. Subsequently, we convert their measured outcome differences into preferences and then train a lightweight policy adapter while keeping the pretrained world model and base controller fixed. Overall, \textbf{PAIRS} learns reusable action corrections from paired task outcomes, avoiding repeated alternative executions at subsequent decisions. Across eight tasks, \textbf{PAIRS} achieves state-of-the-art average success among the compared AWM adaptation methods under changed dynamics, improving over frozen control by $13.2$ percentage points ($31.0\%$ relative) while largely preserving nominal-task performance. Code is available at \href{this https URL}{\textcolor{blue}{this https URL}}

---


> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-264](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
