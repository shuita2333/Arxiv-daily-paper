# 📦 其他研究 | 2026年12月21日

> 本类共 **333** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-333](./part-07.md)

---

### 51. [Stem Fission: Source Separation Using Pre-learned Embeddings](https://arxiv.org/abs/2612.27694)

**<font color=#1a73e8>作者：</font>** Reuben Dunn, Labinot Polisi, Zhentian Qian 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Music source separation is conventionally formulated as a purely supervised learning problem, where models train on mixtures paired with ground-truth isolated stems. However, high-quality multitrack recordings with separated stems are scarce compared to the vast corpora of mixed audio available for self-supervised representation learning. We introduce Stem Fission, a music source separation architecture that conditions a separator on features extracted from a self-supervised music foundation model, PupuM2D, pre-trained on millions of songs without access to isolated stems. Stem Fission bridges the gap between stem-labeled datasets and large-scale unlabeled music.
We conduct systematic, single-variable ablation studies across conditioning backbones, encoder scale, spectral front ends, band counts, transformer geometry, temporal context, and more, isolating the design choices that govern separation performance. On the standard MUSDB18-HQ four-stem benchmark, our model achieves a 14.97 dB average cSDR (15.30 vocals, 16.84 drums, 15.68 bass, 12.05 other; 14.48 dB even under the strictest joint museval protocol), establishing a new state of the art across every stem that substantially exceeds all prior published academic baselines and commercial products.

---


### 52. [Secant-Guided Counterfactual Evolution of Dynamical Systems via Physics-Informed Inverse Learning](https://arxiv.org/abs/2612.27697)

**<font color=#1a73e8>作者：</font>** Jianxin Xie  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physics-informed inverse learning reconstructs un- observed system dynamics and estimates physical parameters from limited, indirect observations. However, accurate recon- struction of factual dynamics does not necessarily ensure reliable prediction under unseen interventions, particularly when the identified physical models are imperfect. Existing counterfactual learning methods generally rely on multiple trajectories collected under diverse intervention conditions, which are often expensive or infeasible to acquire in complex physical systems. Conventional model correction methods improve factual model fidelity without explicitly characterizing responses to unseen interventions. Con- sequently, counterfactual prediction from indirect observations of a single factual trajectory remains a fundamental challenge. To address this challenge, we propose Secant-Guided Counterfactual Evolution (SGCE), a physics-informed learning framework that extracts dynamical response information from reconstructed factual dynamics. SGCE shifts the learning objective from individual state transitions to the evolution of state differences, identifying a shared, low-dimensional correction through non- linear secants and physical parameter sensitivities. The iden- tified correction is subsequently incorporated into a factual- anchored propagation mechanism that reevaluates its dynamical contribution at evolving counterfactual states under prescribed this http URL experiments on cardiac electrophysiolog- ical dynamics demonstrate the superior performance of SGCE under both individual and sequential unseen interventions across different observation noise levels, highlighting the effectiveness of response-oriented learning for counterfactual prediction under imperfect physics.

---


### 53. [Post-hoc, Source-agnostic Image Watermarking Robust Against Next-frame Prediction Attack](https://arxiv.org/abs/2612.27719)

**<font color=#1a73e8>作者：</font>** Tin Thein Thwel, Kar Wai Fok, Vrizlynn L. L. Thing  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> With the prominence of AI, existing image watermarking techniques fail to defend against removal attacks powered by deep generative models, which undermines proof of content ownership. The recent Next Frame Prediction Attack (NFPA) defeats state of-the-art imperceptible watermarking schemes previously considered robust. NFPA regenerates the image through an adversarial latent warp, which removes the watermark while preserving visual quality. To defend against NFPA attack, we propose a post-hoc, source-agnostic, multi-bit watermarking system. Our proposed system uses a frozen latent diffusion model as a defender-controlled codec: the input image is inverted to its noise-state latent, and an error-correction-coded payload is written into the Fourier magnitude of one latent channel, leaving the phase spectrum untouched. Spatial translation leaves the magnitude spectrum invariant, so the adversarial warp cannot displace the payload. At extraction, a null-calibrated zero-bit gate precedes payload decoding at a 1% false-positive rate. We evaluate on six image sources: four generative models (Stable Diffusion 2.1, SDXL, Flux.1, PixArt) and two real-image datasets (MS-COCO, FFHQ). After NFPA, the proposed system achieves a true positive rate of 0.900 to 0.997 at a 1% false positive rate across the six image sources, while ZoDiac reaches 0.014 to 0.088 and VINE-R 0.002 to 0.038 under the same attack. The embedded 16-bit payload is recovered exactly on 0.860 to 0.992 of the images across the six sources. The proposed system also withstands standard distortions, from JPEG compression and noise to rotation and cropping.

---


### 54. [Joint Argument Identification and Causal Relation Classification for Discourse Causality Extraction](https://arxiv.org/abs/2612.27722)

**<font color=#1a73e8>作者：</font>** Ken Yano, Manabu Okumura  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Causality extraction from natural language text is an important task for various NLP applications, including question answering, information retrieval, and summarization. Previous methods have often relied on manually constructed linguistic and syntactic rules, frequently tailored to domain-specific datasets. With the increasing availability of large datasets and computational resources, however, approaches that do not rely on manually engineered features or rules have become increasingly popular. In this study, we use the PDTB-3.0 corpus, originally developed for discourse analysis, to investigate causality extraction by focusing exclusively on the corpus's annotated causal relations. We define causality extraction as the task of identifying a connective, when present, and its corresponding argument pair in the input, and determining whether the arguments are causally related. The arguments may occur within a single sentence or across two adjacent sentences. We propose and evaluate two models based on transfer learning from BERT: (1) a two-step pipeline model and (2) a multi-task model. Our results show that the multi-task model outperforms the two-step model and performs on par with or better than previously proposed state-of-the-art models.

---


### 55. [RigiTree: Pose-Free 4D Reconstruction of Dynamic Urban Scenes from a Moving Camera Rig](https://arxiv.org/abs/2612.27727)

**<font color=#1a73e8>作者：</font>** Vladislav Lomtev, Denys Nartsev, Marc Pollefeys 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing dynamic urban scenes from RGB videos requires disentangling camera motion, scene geometry, and object motion. Existing methods often simplify the task by relying on externally provided camera poses, LiDAR measurements, or object annotations. We present RigiTree, a method for reconstructing dynamic urban scenes as explicit 4D Gaussians using only images from a calibrated moving camera rig. Our central insight is that all cameras of a rig share one body trajectory, which constrains the reconstruction. RigiTree combines rig-aware structure-from-motion for pose estimation, cross-camera association that keeps a moving object as one track across camera views, and an ego-motion-compensated scene-flow test that also detects cars moving along the driving direction. To evaluate novel view synthesis away from the training path, we introduce ReplayDrive, a CARLA benchmark. We evaluate our approach using a single 360-degree camera in ReplayDrive and the surround-view camera rig of Argoverse 2. RigiTree reduces pose estimation error by an order of magnitude compared with single-camera estimation. With the same depth input, RigiTree outperforms methods that use ground-truth poses and 3D bounding boxes on ReplayDrive, both on and away from the training path. On real Argoverse 2 data, it also renders held-out frames with higher PSNR than box-based methods. These results show that camera rig geometry provides a powerful constraint for image-only 4D reconstruction of dynamic scenes. Code is available at this https URL

---


### 56. [The Jacobian Energy Deficit in Generative Modeling](https://arxiv.org/abs/2612.27729)

**<font color=#1a73e8>作者：</font>** Konpat Preechakul, Jorge Diaz Chao, Donghoon Ahn 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Why are noise-to-image generative models hard to train? Why do the best ones need many sampling steps? Why does guidance help so much? We argue that these questions are connected through a single quantity, the Jacobian Energy (JE), which measures how much the noise-to-image map stretches. For a given noise, JE indicates how typical (close to the training set) the resulting image will be. Measured across many noises, a model's JE tracks how good the model is. JE rises when a model is trained for longer, made larger, sampled with more steps or guided. A model's JE also indicates how difficult one generative task is relative to another. The reason behind these connections is that generative modeling demands high JE. Turning a smooth, typically unimodal noise distribution into a multimodal data distribution demands a map that stretches sharply, such that nearby noises may need to map to very different images. The neural network that implements this map must meet that demand, but due to their smoothness bias, neural networks tend to prefer solutions with low JE. In other words, neural networks have a JE deficit, the difference between the JE the task demands and the JE the network supplies. This JE deficit applies to all push-forward generative models, and we observe it across one-step and multi-step diffusion, GANs, and Drifting models. We demonstrate that one can reduce the JE deficit and improve generation by 1) choosing low-JE noises, which repairs broken images; 2) using models that supply more JE, which generate better images; and 3) using data that demands less JE, which is easier to generate. Finally, by estimating how much stretch a latent space demands, we can predict which latent spaces will give better FID before any generator is trained.

---


### 57. [Depth- and Rank-Selective Multilinear Transformation Layers for Compact CNNs](https://arxiv.org/abs/2612.27737)

**<font color=#1a73e8>作者：</font>** Van Tien Nguyen, Mayur Dhanaraj, Panagiotis Markopoulos  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Convolutional Neural Networks (CNNs) have become indispensable in modern computer vision, yet their deeper layers are often heavily overparameterized and computationally inefficient. We present Multilinear Transformation Layers (MTLs), a simple and effective alternative that replaces select convolutional layers with global multilinear transformations applied directly on activation tensors. By shifting from kernel-level factorization to activation-level projections, MTLs retain expressivity while offering substantial reductions in parameters and multiply-accumulate (MAC) operations. We introduce two complementary strategies: D-MTL (Depth-selective MTL), which replaces the $T$ deepest convolutional layers, and Rk-MTL (Rank-selective MTL), which replaces layers whose normalized effective rank falls below a threshold $\tau$. Both variants are fully differentiable and end-to-end trainable. Empirical studies on ResNet-50 (ImageNet-1K), ResNet-101 (CIFAR-10), and YOLOv11x (DOTA-v1) demonstrate consistent parameter reductions while matching or improving accuracy. On ImageNet-1K, D-MTL achieves up to 29% fewer parameters within 1.5 pp of baseline Top-1 accuracy, outperforming LR by 4-6 pp; Rk-MTL delivers up to 41.7% latency reduction in well-calibrated settings. On CIFAR-10, D-MTL reduces parameters by up to 30% while matching or surpassing accuracy. On DOTA-v1, D-MTL cuts parameters by up to 20% with commensurate MAC and latency reductions. In well-calibrated configurations, both variants consistently outperform prior tensor-based methods.

---


### 58. [SOLAR: Neural Operator Training with Solver Online Labeling and Replay](https://arxiv.org/abs/2612.27738)

**<font color=#1a73e8>作者：</font>** Átila Ambrósio Luna, Ulisses Braga-Neto, Maziar Raissi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We propose a novel training paradigm for neural operators where the learning targets are provided by a classical PDE solver applied on the neural operator outputs themselves. Training with solver online labeling (SOL) changes the traditional logic of applying the classical solver offline, storing its rollouts, and then training the neural operator on those. The methodology can be applied in principle to any neural operator and classical solver. By training the neural network on outputs of the solver on the network outputs, the neural operator becomes a fast surrogate of the classical solver during inference-time rollouts. Inspired by imitation learning with replay, SOLAR (Solver Online Labeling And Replay) achieves higher training efficiency by storing a limited number of previous pairs of inputs and outputs and not querying the solver at every step. A theoretical analysis shows that the rollout error of an autoregressive neural operator is bounded by its solver residual on its own states and that a SOLAR-trained neural operator that fits the archive drives the residual to the approximation error of the network class. On seven one-dimensional PDE benchmarks, SOLAR-FNO (Fourier Neural Operator with SOLAR training) is more accurate than SOL-FNO without replay on 12 of 14 equation-grid pairs while using one quarter of the solver evaluations, reproduces the Cahn-Hilliard solver to 0.2% where SOL-FNO and a conventionally trained FNO stay at the error of the identity map, and, without any offline dataset, is as accurate as a conventionally trained FNO on half of the pairs where the latter learns; on two-dimensional Navier-Stokes it reaches a lower error than the conventionally trained FNO in less training time.

---


### 59. [Towards a Faster FPRAS for #CFG](https://arxiv.org/abs/2612.27744)

**<font color=#1a73e8>作者：</font>** Jialiang Sun, Kuldeep Meel  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> #CFG is the problem of counting the distinct strings of length-n generated by a context-free grammar (CFG). It is known to be #P-complete and fundamentally challenging in formal language theory, with various applications in verification, databases and software testing. The first fully polynomial-time randomized approximation scheme (FPRAS) for #CFG, by Meel and de Colnet, reduces #CFG to counting distinct monomials in a homogeneous multilinear \((+,\times)\)-program and applies a costly depth reduction to this program to control estimation errors. However, this approach is impractical due to its time complexity of O(g^{14}n^{57}\varepsilon^{-4}\log_2(\delta^{-1})) for a grammar of size g in Chomsky normal form, relative error \varepsilon and failure probability \delta. In this paper, we propose a significantly faster FPRAS for \#CFG with a time complexity of O(g^2n^5\varepsilon^{-2}\log_2(\delta^{-1}) by directly exploiting the CFG structure and applying adaptive sampling rates to different strings. The Lean 4 formalization of this paper is available at this https URL.

---


### 60. [Generalizing Multi-Modal Learning with Causal Complete Cause Discovery](https://arxiv.org/abs/2612.27757)

**<font color=#1a73e8>作者：</font>** Jingyao Wang, Wenwen Qiang, Jiahuan Zhou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-Modal Learning (MML) aims to learn effective representations across modalities for accurate prediction. Existing approaches typically emphasize modality consistency or specificity, but from a causal perspective, they risk producing representations that are insufficient or unnecessary. We argue that effective MML representations must be both causally sufficient and necessary. To achieve this, we introduce Causal Complete Cause ($C^3$), which quantifies the probability that a representation satisfies sufficiency and necessity. Unlike prior works that rely on strong assumptions such as exogeneity and monotonicity, we relax these conditions to account for practical challenges in MML, including spurious correlations, modality conflicts, and causal sustenance under interventions. We first establish the definition and identifiability of $C^3$, supported by an instrumental variable that enables estimation without exogeneity or monotonicity. We then propose $C^3$ risk as a measurement framework, operationalized through a twin network: (i) a real-world branch that employs the instrumental variable to extract causal factors with causal bundle constraints for sufficiency evaluation, and (ii) a hypothetical-world branch that generates counterfactuals via gradient-based adjustments and sustenance-preserving constraints for necessity evaluation. Theoretical analyses confirm the reliability and generalization of this design. Finally, we develop $C^3$ Regularization, a plug-and-play method that minimizes $C^3$ risk to enforce causal completeness in learned representations. Extensive experiments across various benchmarks validate its effectiveness and robustness in practical MML settings.

---


### 61. [Causal Health Agent: From Wearable Sensor Anomalies to Evidence-Grounded Explanations](https://arxiv.org/abs/2612.27764)

**<font color=#1a73e8>作者：</font>** Farnaz Sadat Mirnezami, Heidar Davoudi, Ali Neshati  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Smartwatches provide continuous longitudinal measurements of physiological and behavioral health, creating new opportunities for personalized health monitoring. However, translating an individual's anomalous wearable patterns into interpretable explanations of what may have contributed to those changes, and determining whether such relationships are supported by medical evidence, remains underexplored. To address this challenge, we present Causal Health Agent, a personalized framework that connects smartwatch anomalies with lag-aware temporal causal structure, ranks candidate upstream explanations, verifies the resulting pathways against medical evidence, and generates evidence-grounded health narratives. We evaluate the framework on longitudinal smartwatch data by assessing the performance of its individual components, comparing approaches for retrieving medical evidence, and evaluating the generated health narratives through automated assessment and physician evaluation.

---


### 62. [What Does Topography Tell a Flood Map Downscaling Model? An Empirical Study of Topographic Guidance](https://arxiv.org/abs/2612.27768)

**<font color=#1a73e8>作者：</font>** Zihao Luo, Zhonghou Xu, Conrad Zorn 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Simulating accurate, high-resolution flood maps with hydrodynamic models on fine grids is computationally expensive and time-consuming for large catchments. A cheaper and faster alternative is to simulate the flood on a coarse grid and then apply flood map downscaling, which refines the resulting flood maps onto a fine grid. To address the ill-posedness of the refinement, flood map downscaling should be formulated as a guided super-resolution problem, with the fine-grid topography as the guidance. However, most of the recent studies simply incorporate the fine-grid topography and fuse it with the coarse-grid flood map at a single scale. What the topography tells a flood map downscaling model remains poorly understood. Therefore, we conduct an empirical study of topographic guidance on a public benchmark. We first compare, to our knowledge, all open-source flood map downscaling models. With the strongest of them, the Topography-Guided Progressive Focused Transformer (TG-PFT), we remove and perturb the topographic features, vary the fusion strategy of the fine-grid topography, and evaluate the model under rainfall outside the training distribution and in an unseen catchment. Results show that topographic guidance improves the prediction of the flood extent and the water depths, with most of this improvement provided by the digital elevation model (DEM). Fusing the fine-grid topography at every scale from the coarse to the fine grid outperforms fusing it at a single scale or omitting it altogether. The advantage of this multi-scale topographic guidance over single-scale fusion increases with the downscaling factor. Furthermore, topographic guidance improves out-of-distribution generalization and cross-catchment transferability. Our code will be made publicly available.

---


### 63. [TerriFi: Territory Fields of the Earth](https://arxiv.org/abs/2612.27792)

**<font color=#1a73e8>作者：</font>** Maan Qraitem, Brian Wei, Daniel Cher 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Location encoders map geographic coordinates to representations summarizing local semantic information. However, most use a single network to represent a huge, constantly changing Earth. Fitting this into one model is difficult, and updating it as new data arrives is costly. Moreover, these models represent the Earth through scale-ambiguous points, whereas people understand geography through various regions, from cities to biomes. Building on this intuition, we propose TerriFi, which partitions the Earth into semantically coherent territories that can be fitted and updated independently, mirroring how geospatial data is natively stored. Each territory is represented by a compact local code that a shared decoder maps to a full embedding. This structure enables efficient, localized updates, as fitting to new imagery only requires updating the territories the new data covers, while additional modalities can be incorporated as independent layers. TerriFi also natively represents the Earth as a collection of regions instead of scale-ambiguous points, giving a native way to answer region and polygon queries: any area is a composition of the lightweight territories it overlaps with no expensive point sampling. Despite being one-third the size of the strongest published location encoder, TerriFi outperforms it on point and regional benchmarks. Compared with an implicit encoder trained on the same data, TerriFi is more accurate and faster, while supporting local updates and additional modalities without degrading performance.

---


### 64. [Loghub-3.0: A Large-Scale SWE-Aligned Observability Benchmark for Agentic Cloud Systems](https://arxiv.org/abs/2612.27806)

**<font color=#1a73e8>作者：</font>** Shihao Weng, Jiongchi Yu, Yang Feng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Cloud observability and AIOps pipelines are often evaluated on loud faults such as crashes, resource spikes, and packet drops. In agentic cloud systems, services can accept well-formed but unauthorized requests while containers stay healthy and resource usage remains flat. We present Loghub-3.0, an observability benchmark that links runtime telemetry to real software defects and the source revisions deployed before and after each fix. We reproduce 40 vulnerabilities across 410 runs on Atrium, an enterprise cloud platform integrating 27 unmodified open-source products. Running the same request on vulnerable and patched deployments lets us distinguish successful exploits from blocked attempts. Our monitoring pipeline detects 76.7% of injected faults (96.7% per service). Across 19 AIOps and security detectors, the best detection rate drops from 60.8% for attacks versus benign traffic to 6.7% for successful versus blocked attacks. Fusing logs, metrics, packets, execution traces, and security rules catches only 9 of 40 CVEs (1 of 16 quiet CVEs on consecutive patches), and 12 unmodified root-cause analysis methods achieve zero lift over blocked-run topology bias. Conventional telemetry records request syntax and resource impact while omitting security decisions, and 30 of 40 CVEs lack a check to log. Checking extracted action context externally against intended policy separates 12 of 30 quiet CVEs at zero false positives and transfers unchanged to all 3 wire-visible CVEs across 7 unseen AI products, motivating resource-sink spans for decision-plane observability.

---


### 65. [How Language Structure Shapes Cross-Lingual Model Merging](https://arxiv.org/abs/2612.27812)

**<font color=#1a73e8>作者：</font>** William Lane  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Weight-space model merging transfers reasoning from English into underrepresented languages without joint retraining, yet succeeds unevenly across languages and architectures. Across 30 languages spanning 15 families and 15 scripts, three dense model families, and two training objectives, we show that cross-lingual parameter interference obeys a Tripartite Depth Law: middle layers preserve positively aligned reasoning circuits in all 30 languages, while early and late layers diverge. At scale, this divergence is governed by a base model's pretrained activation alignment to English and its subword entropy rather than static URIEL typological distances. We also uncover an orthogonal norm-dominance failure mode in which language updates silently outweigh task updates even under matched budgets. Across 22 pairwise MGSM evaluations and simultaneous multi-language merges, one-line per-matrix norm capping (SCE-Norm) beats all eight 2023-2025 baselines -- including DELLA, TSV-Merge, and Iso-C -- reaching 51.38% pairwise and 58.39% in multi-language merges. Adding soft tripartite protection (Diag-SCE-Norm) leads across multilingual backbones at 59.58% and proves strictly required to halt English code-switching on fragmented scripts.

---


### 66. [FlexShark: Maliciously Secure Mixed-Bitwidth Transformer Inference with Efficient Modulus Conversion](https://arxiv.org/abs/2612.27818)

**<font color=#1a73e8>作者：</font>** Yansong Zhang, Xiaojun Chen, Tingyu Fan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The widespread deployment of Transformer-based inference services has raised serious privacy concerns about proprietary models and user data. Secure two-party computation (2PC) offers a cryptographic solution by allowing two parties to collaboratively perform inference without revealing their inputs. However, securely evaluating transformer models incurs substantial overhead, particularly for complex nonlinear operators whose cost grows with the computation bitwidth. Although mixed-bitwidth computation effectively alleviates this overhead in the semi-honest setting, this paradigm cannot be directly adopted in the maliciously secure setting due to the lack of efficient authenticated modulus conversion. In response to these challenges, we introduce FlexShark, a maliciously secure 2PC framework supporting efficient mixed-bitwidth transformer inference. We first propose novel authenticated modulus conversion protocols that carefully decompose modulus conversion into truncation operations through authentication-preserving primitives. We further develop an operator fusion framework that seamlessly absorbs modulus conversion into existing computation, eliminating nearly all conversion overhead in mixed-bitwidth execution. Experimental results show that FlexShark achieves up to $4.57\times$ faster preprocessing generation, $2.21\times$ lower nonlinear operator latency, $1.48\times$ lower end-to-end latency, and $1.29\times$ lower communication cost compared with the state-of-the-art Shark (S\&P'25).

---


### 67. [PanoViT: Applying Spherical Geometry to Vision Transformers for Efficient 360° Panoramic Understanding](https://arxiv.org/abs/2612.27824)

**<font color=#1a73e8>作者：</font>** Eunji Chon, Inpyo Song, Jangwon Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite the strong generalizability of vision foundation models, they struggle to achieve comparable performance on panoramic images due to spatial distortion and horizontal boundary discontinuity. Existing methods attempt to mitigate distortion by replacing conventional square patches with tangent patches. However, they retain the original patch locations and strides, resulting in severe oversampling near the poles. This leads to computational redundancy and conflicts with the non-overlapping patch sampling used in Vision Transformers. To address these limitations, we propose PanoViT, which adjusts tangent patch sampling to reduce overlap from 81.5% to 1.3%. We further introduce a 3D RoPE that incorporates continuous spherical geometry into positional encoding while adapting to varying input resolutions. Experiments on panoramic depth estimation and semantic segmentation demonstrate that PanoViT outperforms directly finetuned vision foundation models and achieves competitive performance with state-of-the-art methods. Furthermore, PanoViT reduces the number of patches by 36.1%, significantly improving efficiency. PanoViT can be applied to various ViT architectures, addressing spatial distortion and boundary discontinuity while improving computational efficiency.

---


### 68. [Can Contrast Modulation Reverse the Estimated Direction of Rightward Motion at Two Speeds? Correlation Detectors and the FlyVis Optic Flow Model](https://arxiv.org/abs/2612.27825)

**<font color=#1a73e8>作者：</font>** Vasilii Korolkov  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A grating can drift steadily to the right while changes in contrast reverse a motion detector's estimate. If a different contrast waveform can reverse the estimate at each of two speeds, can one waveform reverse both? For a two-delay correlation detector we construct two such speeds and prove that every shared periodic gain with the specified positive floor and fixed mean leaves at least one normalized response at or above 72/121. This bound is attained. For a first-order temporal filter, individual reversals coexist with exclusion of a shared reversal throughout the retention interval 0.859-0.861 per frame. At retention 0.95 an explicit waveform reverses both. We then measured an internal horizontal motion signal in one connectome-constrained FlyVis network trained to estimate optic flow. At its configured 20-ms update, all 18 in-band sinusoidal modulations preserved direction at both starting phases. For the phase-mean responses, carrying forward the control amplitude gave a mean absolute error of 0.028 tuning peaks, compared with 0.090 for a quadratic rule based on the stimulus spectrum. In a separate apparent-motion test, an 80-ms gray interval reversed the population response at the configured update. At 2.5 ms the response was positive at both tested wavelengths. All measurements use checkpoint 000. The other 49 released networks were not measured. The benchmark provides the stimulus pixels, signed responses and exact certificate checks for reproducing these results.

---


### 69. [JEPA-SIM: Render-Free Closed-Loop Driving Simulation](https://arxiv.org/abs/2612.27831)

**<font color=#1a73e8>作者：</font>** Linqi Yang, Shengyi Chen, Mantang Guo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Closed-loop driving simulation requires observations that respond to a driving policy's executed actions. Rendering camera images and re-encoding them incurs repeated computation and can introduce reconstruction artifacts into the policy's inputs. We present JEPA-SIM, a render-free simulator that predicts multi-camera features directly while keeping the downstream driving model frozen. Following the principle of joint-embedding predictive architectures (JEPA), the predictor learns from real-image features produced by the same frozen encoder, conditioned on feature history, executed ego motion, and camera-space agent and map layouts. We train the predictor on its own predicted histories to expose it to accumulated errors during closed-loop rollout. On nuScenes and OpenScene, JEPA-SIM improves open-loop planning consistency over rendering-based simulators, with $10$-$18\times$ faster observation generation on nuScenes and $8$-$26\times$ on OpenScene. In closed-loop autoregressive rollouts against the driving model's real-vehicle trajectories, it achieves the lowest error on six of seven consistency metrics and an $8\times$ observation-generation speedup.

---


### 70. [Can Video Generators Simulate Strategic Behavior?](https://arxiv.org/abs/2612.27842)

**<font color=#1a73e8>作者：</font>** Han Yi, Yulu Pan, Gedas Bertasius  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Planning in multi-agent environments requires anticipating how other agents will respond to alternative actions. Video generation models offer a way to simulate how such alternatives unfold directly from visual observations. In this work, we study whether pretrained video generators can serve as zero-shot simulators of strategic behavior. We use team sports as a testbed that combines complex multi-agent interaction with explicit rules and measurable outcomes. Given a single broadcast frame at a decision point in a basketball or soccer game, a pretrained image-to-video model generates multiple continuations of the play. Domain experts screen the generated continuations for physical and behavioral plausibility, and value models trained on real games estimate the scoring opportunity that each continuation creates. We examine whether the generated continuations are realistic, strategically valuable, and diverse in a study that covers nine video generators, 200 scenes, over 6,000 generated continuations, and about 12,000 expert annotations. Most generators fail to produce coherent multi-agent plays. The strongest model, Seedance 2.0, generates coherent plays for most scenes, but a detailed expert review still finds at least one physical or behavioral error in 34% of its continuations in basketball and 73% in soccer. Even so, with 16 continuations per scene, the best continuation without errors reaches on average 1.54 expected points in basketball and 0.28 expected goals in soccer, compared with 1.02 and 0.08 for the real plays. These results show that pretrained video generators, combined with plausibility screening and value-based selection, can serve as zero-shot simulators of strategic behavior, although realism remains their main limitation. The code and data are available on project page.

---


### 71. [DreamTeam4D: Collaborative Motion Understanding via Forecasting](https://arxiv.org/abs/2612.27848)

**<font color=#1a73e8>作者：</font>** Chi Hsuan Wu, Kumar Ashutosh, Arjun Somayazulu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding collaborative group behavior is essential for AI agents to anticipate how to respond to one another and optimize team coordination. Whereas existing work focuses on pedestrian trajectories or specific dyadic (two-person) interactions, understanding collaborative behavior entails distinct challenges in modeling dynamic motion dependencies and role-specific decisions. To address this gap, we formulate a self-supervised forecasting objective for multi-person collaboration understanding. Given 3D body motion histories, our framework jointly models body pose, trajectory, and attention to forecast both group motion and individual reactions. Experiments on six datasets across three diverse collaborative domains (team sports, group dance, and shared-space everyday activities) show that our approach reduces forecasting error by 9% to 32% over the strongest method, while handling densely interactive scenes with two to 22 people. Beyond forecasting, our model enables analysis of team skill and playing style, role-dependent actions, and group-level coordination patterns, demonstrating how motion prediction can unlock richer understanding of collaborative behavior.

---


### 72. [Breaking the Harness Ceiling: Formalizing Crash Capabilities with API Recomposition](https://arxiv.org/abs/2612.27850)

**<font color=#1a73e8>作者：</font>** Zian Luo, Yunlong Lyu, Yinuo Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Fuzzing is an effective method for finding memory safety bugs, but determining their security impacts from crashes remains challenging. Existing approaches assess crash capabilities by varying inputs within a fixed fuzzing harness. However, input variation cannot reveal security consequences that require API calls the harness never invokes. In C/C++ libraries, such calls can change which objects and data a faulty memory access reaches or how the accessed data is subsequently used. We present CapLift, a framework for assessing memory corruption bugs that breaks this harness ceiling through capability formalization and API recomposition. We formalize crash capabilities using an eight-attribute profile that relates the target memory access to its observed effects under a given API usage. This formulation turns capability assessment into a search for API sequences and inputs that satisfy specified access and effect conditions. To construct these sequences, CapLift composes API calls using the dependencies, state updates, and data-flow relations recovered by path-sensitive analysis. For each resulting sequence, CapLift generates a harness and combines constraint solving with execution feedback to find inputs that satisfy these conditions. Our evaluation on CVE-reported vulnerabilities in real-world libraries shows that CapLift uncovers crash capabilities beyond the reach of the original harnesses.

---


### 73. [Decoupled Conservation Flow Matching for Ambiguous Inverse Problems on Physical Networks](https://arxiv.org/abs/2612.27854)

**<font color=#1a73e8>作者：</font>** Yunxiao Liang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Inferring component faults and unobserved flows in physical networks from sparse pressure sensors is severely ill-posed: distinct anomalies yield indistinguishable pressures yet sharply different flows. Existing physics-constrained flow matching enforces conservation under known operating conditions, leaving open a central question: when sparse faults and unknown diagnostic sinks (leaks) must be inferred jointly with conserved flows under $Au + B\ell = 0$, how can flow matching enforce exact conservation without distorting the posterior? We introduce Decoupled Conservation Flow (DeConFlow), a permutation-equivariant flow-matching model evolving in scale-weighted, leak-decoupled coordinates $u = Pw + L\ell$. Deriving the exact block decomposition of coupled projection onto $\ker([A,B])$, we prove it anisotropically compresses sink prior covariance to $K_\ell = (I_k + L^\top L)^{-1} \preceq I_k$ and injects pipe errors via $K_\ell L^\top$; evolving directly in $(w,\ell)$ removes both distortions. We further show that coordinate-wise active/inactive weighting breaks fixed-$k$ realizability under ambiguity and triggers cross-block cancellation masking miscalibration. Across 21 real networks (an aircraft fuel manifold and 20 public hydraulic grids), our theory predicts empirical coupled compression ($\rho = 0.81\text{--}0.95$). Under a shared encoder, DeConFlow lowers zero-shot leak RMSE by $24.5\%$ over coupled flow matching, preserves multimodal pump posteriors and misspecification coverage, and runs $6\text{--}60\times$ faster than diffusion and online solvers.

---


### 74. [Action-Conditioned Visual Prediction on a Product of Spheres](https://arxiv.org/abs/2612.27858)

**<font color=#1a73e8>作者：</font>** Youyan Chen, Hangxin Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Does a higher cosine similarity to an observed outcome imply better retrieval of that outcome? We investigate this question with Product-Sphere Tangent Updates (PSTU), which represent a visual state as eight 64-dimensional unit vectors and predict a tangent direction and step length for each block. For a fixed direction, we derive the cosine-optimal step and characterize when matching the target displacement is worse than copying the initial state. We train on 24,576 AURORA transitions and evaluate on 2,400 held-out transitions using two frozen reference spaces. In SigLIP, target recall at one is 55.1% for projected copy, 56.7% for PSTU, and 57.2% for a byte-conditioned variant with early text alignment and no learned vocabulary table. In DINOv2, PSTU reaches 36.9%, compared with 44.4% for projected copy. Nevertheless, PSTU improves target cosine over its own decoded input on 82.0% of query-seed pairs. These pairs account for 73.2% of the gross recall loss relative to projected copy. Without text alignment, byte conditioning trails learned subword embeddings by 6.5 percentage points on eight-way DINOv2 inverse action retrieval. The results distinguish progress toward a target in feature space from instance retrieval and instruction discrimination.

---


### 75. [Adaptive Asymmetric Loss Balancing for Physics-Informed Neural Networks](https://arxiv.org/abs/2612.27867)

**<font color=#1a73e8>作者：</font>** Ben Duffus, Simon Denman, Ethan Goan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physics-informed neural networks (PINNs) enforce physical laws by minimising a composite loss function; however, the loss terms (the PDE residual, boundary and initial conditions, and observational data) may produce gradients that differ by orders of magnitude and point in conflicting directions. Motivated by these issues, we propose an adaptive loss balancing scheme named Gradient-Signal Progressive Weighting (GSPW), which treats PINN training as asymmetric multi-task optimisation. The PDE residual is the designated primary objective, while each auxiliary constraint is modulated by the product of two independent signals: (i) gradient-norm scale calibration, and (ii) a gradient self-consistency gate. We evaluate GSPW against state-of-the-art adaptive loss balancing and resampling schemes on the 22-problem PINNacle benchmark with fixed hyperparameters. GSPW achieves the lowest mean $\ell_2$ relative error and the best average rank, while requiring roughly half the training time of the nearest accuracy-matched competitors. GSPW's gains are problem-dependent and reach an order of magnitude gain on a subset of benchmarks, while remaining comparable on the rest. However, no statistically significant global difference (i.e., when pooling results from all problems) emerges among the tested methods and no scheme surpasses the uniform-weighted baseline on every problem.

---


### 76. [Pose-JEPA: Learning Pose-Grounded Representation for Latent World Models](https://arxiv.org/abs/2612.27869)

**<font color=#1a73e8>作者：</font>** Kenta Ito, Hideo Saito, Masashi Hatano  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Learning-based 3D vision has made significant progress in both camera pose estimation and novel view synthesis. While pose estimation infers the camera motion between observed views, novel view synthesis generates images from a given camera pose. Bridging these directions requires a representation that is both grounded in pose and predictive of unseen appearance. We propose Pose-JEPA, a camera-pose-conditioned latent world model that unifies relative camera pose estimation and novel view prediction. Given a context image and a relative 6-DoF camera pose, Pose-JEPA predicts the latent representation of the target view. By shaping the representation with pose-grounding objectives, the correct relative camera pose becomes identifiable through latent-space search without an explicit pose head or additional post-training. On WildRGB-D, Pose-JEPA achieves an AUC@30 of 87.9, outperforming two-view geometry models. The predicted latent can be decoded into a target-view image and a depth map given a relative camera motion. These results demonstrate that a single pose-grounded latent dynamics model supports both inverse camera pose estimation and forward prediction of unseen views.

---


### 77. [Inside the Maze: Explicit Planning Costs for Navigation Latent World Models](https://arxiv.org/abs/2612.27870)

**<font color=#1a73e8>作者：</font>** Liuyang Bai, Xinhao Liu, Jing Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Latent world models support visual planning by predicting and evaluating the consequences of candidate actions. In partially observed image-goal navigation, short imagined rollouts often end at intermediate viewpoints, whose latent similarity to the goal can misrepresent progress along the remaining route. We introduce NavLWM, a task-directed latent world model with a joint-embedding predictive architecture (JEPA). It jointly learns visual dynamics, remaining geodesic distance, and blocked-motion risk, and uses these costs to evaluate imagined action sequences. On 200 Gibson episodes, learning and planning with explicit distance costs increases arrival success from 40.5% to 62.5%. Incorporating blocked-motion prediction and its corresponding planning cost further raises success to 71.0% and reduces the blocked-action rate from 35.4% to 17.8%. Training and planning ablations further show benefits from jointly learning these costs with latent dynamics and combining them during action selection. These results establish the value of explicit costs for guiding progress through partially observed spaces.

---


### 78. [Unpaired Image Denoising via Iterative Multi-Mask Distillation](https://arxiv.org/abs/2612.27876)

**<font color=#1a73e8>作者：</font>** Chenglong Bao, Zuowei Shen, Hui Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unpaired image denoising alleviates the practical challenge of acquiring accurately aligned clean-noisy image pairs, but the correspondence between clean and noisy images remains unidentifiable. Building on a probabilistic graphical model, we construct realistic pseudo-pairs in both the clean and noisy domains to enable efficient denoiser training. We further introduce a multi-mask strategy to mitigate the effects of imperfect synthetic samples on denoiser training and provide a theoretical analysis supporting its effectiveness. In addition, we develop an iterative self-distillation strategy to improve denoising performance and inference efficiency. The resulting framework, termed Learn from Unpaired Data with Iterative Multi-Mask Distillation (LUD-IMMD), outperforms existing self-supervised and unpaired denoising methods on real-world benchmarks and challenging cryo-electron microscopy (cryo-EM) denoising tasks.

---


### 79. [NebulaGuard: A Unified Content-Safety and Action-Risk Guardrail for Mobile GUI Agents](https://arxiv.org/abs/2612.27884)

**<font color=#1a73e8>作者：</font>** Zhiguo Ding, Zhengyu Wang, Liu Yang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mobile graphical user interface (GUI) agents can now directly operate phone interfaces to authorize, pay, and publish content, and the coupled content-safety and action risks they intro?duce exceed the design envelope of session-level guardrails. Existing work focuses on content safety for general agents, considers only the current step, and lacks implementation evidence from real pipelines. We present NebulaGuard, a unified guardrail for GUI agents that checks user intent before execution, performs step-level dual judgment of action risk and content safety during execution, and closes the loop with immediate content blocking and three-level graded handling of risky actions. NebulaGuard features (i) a dual-protection label system covering nine action-risk categories and ten content-safety categories; (ii) an automated data flywheel and multi-agent red team that continuously produce about 30k risk trajectories, with Group reward-Decoupled normalization Policy Optimization (GDPO) jointly optimizing content safety and action risk; and (iii) a multi-head classification architecture and training-free robability calibration for real-device deployment, improving inference efficiency and decision confidence. We achieves an avg F1 of 0.914 on instruction-level content-safety benchmarks, outperforming general-purpose industry guardrails by 4%, and attains an F1 of 0.979 for action risk with an 85.3% task completion rate on NebulaGuard-TrajectoryBench. In service deployment, it adds 874 ms (18.1% of end-to-end latency) and sustains 5 QPS under a P99 < 2 s constraint. The model and datasets will be publicly released.

---


### 80. [A Unified Framework for Automated Report Generation from Multi-Sequence Fetal Brain MRI](https://arxiv.org/abs/2612.27888)

**<font color=#1a73e8>作者：</font>** Xuguang Bai, Hongjia Yang, Zhonghan Wang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fetal magnetic resonance imaging (MRI) complements prenatal ultrasound in assessing fetal brain abnormalities and obstetric conditions. However, reviewing images across multiple sequences and planes is time-consuming, and radiologists specializing in fetal MRI are scarce. Automated report generation could reduce radiologists' workload but remains largely unexplored in fetal MRI. To fill this gap, we propose FetalRep, a unified two-stage framework for multi-sequence fetal brain MRI report generation. We developed and evaluated FetalRep using 14,356 examinations (96,026 3D volumes) paired with clinical reports from three centers. In Stage 1, FetalRep trains sequence-specific 3D encoders to align full volumes and brain crops with reports. Compositional Semantic Matching weights image-report pairs by similarity in abnormalities, placental location, fetal position, and gestational age. Each encoder also learns to predict latent features of other sequences from the same examination. In Stage 2, FetalRep conditions report generation on frozen multi-scale features and structured findings predicted by a dedicated classifier. Reinforcement learning rewards reports that faithfully convey these findings. Extensive experiments demonstrate that FetalRep achieved the highest clinical report quality score (CRG-final) in within-scanner (0.509 vs. 0.405 for DEAR), cross-scanner (0.391 vs. 0.383 for DEAR), and external validation (0.438 vs. 0.394 for M3D-LaMed). Together, FetalRep establishes a scalable foundation for automated multi-sequence fetal MRI reporting and advances standardized prenatal neuroimaging assessment across diverse clinical settings.

---


### 81. [Learning symbolic Koopman representations to discover governing equations from sparse observations](https://arxiv.org/abs/2612.27891)

**<font color=#1a73e8>作者：</font>** Zhexuan Zeng, Dongming Xie, Ruoying Yan 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse measurements record states at separated times, whereas governing equations specify instantaneous rates of change. Recovering these rates can introduce spurious terms or biased coefficients, compromising mechanistic interpretation and prediction. Here we introduce SEEK (Symbolic Equation Extraction via Koopman operators), which constructs rich symbolic representations of sampled evolution and extracts sparse equations from their estimated Koopman generators. Auxiliary functions may represent evolution without entering the recovered equation, whose agreement with observed increments guides representation selection and expansion alongside propagation accuracy and complexity, and then integral and trajectory fitting refine retained equations. SEEK achieves lower median vector-field errors than baselines on canonical systems and the diverse MDBench, where it also leads in complete-system recoveries. Experimental recordings support accurate prediction and physical-quantity estimation. Coupled power systems and a 50-dimensional hematopoietic surrogate extend to higher-dimensional dynamics. These results establish equation-informed representation search as a practical route to interpretable continuous-time modeling from sparse measurements.

---


### 82. [Mental Health Effects of a Wearable Heartbeat-Synchronized Haptic Device](https://arxiv.org/abs/2612.27892)

**<font color=#1a73e8>作者：</font>** Minsol Michelle Kim, Nathan W Whitmore, Phoebe Chua 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Interoception, the capacity to sense and process internal bodily signals, is strongly linked to emotional experience and mental health, but whether amplifying access to bodily signals causally improves mental well-being remains unknown. We conducted a preregistered, within-subject wearable intervention testing whether everyday cardiac haptic feedback improves psychological outcomes. Participants wore a customized watch delivering either real-time heartbeat-synchronized feedback or temporally shifted sham feedback for two weeks, with repeated measures of mental health, interoceptive accuracy, awareness, confidence, and daily mood. Feedback condition showed no significant effect on mental health, interoceptive accuracy, confidence, daily mood, or mood variability. However, exploratory analyses revealed that baseline anxiety significantly moderated the effects of feedback. Individuals with higher baseline anxiety showed significantly greater reductions in anxiety, depressive symptoms, and general distress, with significantly larger effects under sham feedback than real feedback. Baseline general distress also significantly moderated changes in depressive symptoms across conditions. Symptom improvements were not accompanied by significant increases in interoceptive accuracy, confidence, or awareness. These findings provide the first causal, in-the-wild test of interoceptive amplification on mental health. Our results suggest that it may be helpful for anxiety but appears to work by shifting the interpretation of interoceptive information rather than improving interoceptive accuracy, as initially hypothesized.

---


### 83. [NOMUS-preview, A Neural Operator Model for Universal Simulation](https://arxiv.org/abs/2612.27896)

**<font color=#1a73e8>作者：</font>** E. W., Yi Tan, Mingzhi Ye 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Building a universal physical foundation model across fluid dynamics, solid mechanics, materials science, wave propagation, granular flow, and plasma physics remains difficult: physical inputs span heterogeneous spatial representations, dynamics couple multiscale interactions, and strict accuracy constraints compete with throughput. We present NOMUS-preview, a universal physical computation framework that combines a neural physics core with a multi-path numerical collaboration engine. The neural core has approximately 3B parameters with a hidden dimension of 2,048 across 24 hybrid layers. Six heterogeneous encoders map distinct input modalities into a unified physical latent space while preserving geometry and topology; four parallel branches (multiscale neural operators, spatial attention, selective temporal state space models, and physics coupling) advance the latent dynamics, followed by multiscale decoders, physics consistency modules, and residual and uncertainty heads. A two-stage physics-aware router schedules four computation paths, namely parameterized response reuse, direct neural inference, residual-driven local numerical refinement, and standalone numerical solving, supported by adaptive time integration and a multi-stream mixed-precision GPU runtime for full FP64 host delivery. We evaluate NOMUS-preview on a single consumer GPU across 11 benchmark families and 98 measured operating points. Under tight error control or improved accuracy relative to official baselines, NOMUS-preview achieves multi-fold to order-of-magnitude end-to-end speedups for forward simulation, sub-micrometer error convergence with complete decision agreement in inverse design, and matched DFT accuracy against strict independent references. Same-device measurements and cross-device references are reported under strictly separated protocols.

---


### 84. [SuperDose: Sample-Efficient Treatment Learning Inside a Neural World Model for Mechanistic Physiological Models](https://arxiv.org/abs/2612.27897)

**<font color=#1a73e8>作者：</font>** Bing Hu, Helen Chen, Anita T. Layton  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mechanistic models of physiology can serve as virtual patients for learning treatment policies, but model-free reinforcement learning may require tens of millions of simulated steps. We examined whether fitting a neural world model to simulator transitions could reduce this computational cost, including when the simulator provides no usable gradient. SuperDose fits a world model to predict physiological state one control step ahead and trains a dosing policy by backpropagating the treatment objective through 32-step rollouts of the learned model. We evaluated SuperDose using a published potassium homeostasis model and the UVA/Padova type 1 diabetes simulator with insulin-pump rules. World-model training matched the treatment score achieved by direct training through the mechanistic model while requiring up to 8.9-fold fewer simulations. With insulin-pump rules, for which the exact gradient is zero almost everywhere, it matched training through a manually relaxed simulator. Learned policies maintained normal-range potassium as long as a tuned dosing rule and kept glucose in range 83.5% of the time, compared with 77.5% for a tuned proportional-integral-derivative controller. A world model fitted once to one million designed simulations also reproduced published experiments within 0.04 mmol/L and supported additional applications without further mechanistic simulation, although rollouts diverged for some held-out virtual adults with diabetes. Neural world models can substantially reduce the mechanistic-model simulations required to learn treatment policies, including when the simulator provides no usable gradient. Their reliability, however, depends on adequate coverage of the relevant states and interventions in the training data. These findings apply to simulated physiological systems and do not establish clinical treatment performance.

---


### 85. [STaR: Learning Radar Semantic Occupancy with Spatially Grounded Temporal Aggregation](https://arxiv.org/abs/2612.27906)

**<font color=#1a73e8>作者：</font>** Sagun Singh Shrestha, Saimunur Rahman, Peyman Moghadam  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Radar-based semantic occupancy prediction enables dense scene understanding under adverse illumination and weather conditions. However, sparse radar observations provide incomplete information about surrounding objects and surfaces. We present STaR, a spatially grounded temporal aggregation framework that integrates information from successive radar observations for semantic occupancy prediction. STaR maintains an ego-motion-aligned recurrent BEV representation, progressively incorporating historical information through a learned gated update. When cameras are available, features of an adapted vision foundation model provide complementary semantic information. Experiments on nuScenes Occupancy and OmniHD Scenes datasets demonstrate improvements in geometric and semantic occupancy performance over existing methods in both radar-only and radar-camera settings. Temporal aggregation also improves the robustness to missing and degraded radar observations. Experiments on NVIDIA Jetson platforms demonstrate that STaR supports real-time inference at the evaluated operating rate.

---


### 86. [Don't Worry About the Future, Live in the Present: FNO Is Already a Strong Baseline for Learning SPDEs](https://arxiv.org/abs/2612.27907)

**<font color=#1a73e8>作者：</font>** Dai Shi, Luke Thompson, Zhiyong Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In learning stochastic partial differential equations (SPDEs), the Fourier neural operator (FNO) usually underperforms SPDE-specific models such as the neural operator with regularity structure (NORS). We find that the weak performance of FNO stems mainly from previous studies supplying the entire Brownian trajectory at every space-time point, which creates an information bottleneck in the lifting layer. We prove that this bottleneck imposes a strictly positive lower bound on the error of FNO. To avoid this information loss, we propose FNO with causal features (FNO-CF), which takes the instantaneous Brownian increment as input. FNO-CF requires no prior knowledge of the SPDE while improving on FNO by up to an order of magnitude and even surpassing NORS on the singular dynamical $\boldsymbol{\Phi}^4_2$ model. Although FNO-CF already challenges NORS, we show that the weak performance of NORS across noise resolutions also arises because previous studies renormalise only the solution data and fail to renormalise the input model feature vectors (MFVs). NORS is thus forced to predict a convergent solution from a divergent input. We develop \texttt{BPHZ-Renorm}, the first package for BPHZ renormalisation of MFVs, which reduces the error of NORS by up to another order of magnitude. Our results show that FNO is already a strong baseline for many SPDE benchmarks and that theoretically informed adjustments to existing SPDE-specific models unlock substantial further performance. Our code and \texttt{BPHZ-Renorm} can be found at this https URL

---


### 87. [Surrogate Tracking for Single-Loop Hessian-Free Bilevel Optimization: Sharp $κ^4$ Scaling and Tight Step Sizes](https://arxiv.org/abs/2612.27908)

**<font color=#1a73e8>作者：</font>** Jialin Ying, Guohua Wu, Yihuan Liao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Single-loop bilevel algorithms achieve optimal sample complexity, yet rely on exact Hessian- and Jacobian-vector products whose retained autodiff graphs inflate memory and runtime on large models. Replacing second-order products with directional finite differences yields a fully Hessian-free single-loop template, but existing theory faces two barriers: restrictive difference steps such as $\delta \lesssim \epsilon$ or $\epsilon^{1.5}$ that fall below floating-point roundoff, and severe condition-number scaling of $\kappa^{12}$--$\kappa^{24}$. We overcome both barriers through exact surrogate tracking and function-value Lyapunov decomposition. Restricted to a clipping ball $\mathcal{B}_R$, a difference quotient acts not as a noisy perturbation of the exact product but as an unbiased evaluation of a smooth surrogate map with $\delta$-independent Lipschitz moduli, eliminating $\delta$ from variance-reduced recursions and isolating truncation bias to a clean stationarity floor. We then construct a four-part Lyapunov function combining the upper objective, a lower function-value potential $\Phi_y$, a local-curvature quadratic potential $\Phi_z$, and a split-staleness estimator residual. Canceling intermediate errors via telescoping sums relaxes finite-sum scaling from $\kappa^{12}$ to $\kappa^4$, STORM scaling from $\kappa^{18}$ to $\kappa^9$, and difference steps to tight $\Theta(\sqrt{\epsilon})$ for forward differences and $\Theta(\epsilon^{1/4})$ for central differences. Plugging standard estimators into this framework yields the FD-SPABA, FD-SFFBA, FD-SAGA, FD-SRMBA, and FD-SOBA suite, delivering $1.59\times$ speedup with $2.83\times$ lower memory at $d_y = 102{,}400$ and $2.3\times$ speedup with $3.1\times$ lower memory on ResNet-18 CIFAR-10 hyper-cleaning.

---


### 88. [Accelerated-JKO: Discretizing Wasserstein Accelerated-Information Gradient Flow](https://arxiv.org/abs/2612.27910)

**<font color=#1a73e8>作者：</font>** Sujong Lee, Atsushi Nitanda  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Wasserstein gradient flows (WGF), discretized by the Jordan-Kinderlehrer-Otto (JKO) scheme, are widely used in optimization, sampling, and generative modeling. For geodesically strongly convex energies, WGF admit an exponential convergence rate $O(e^{-\beta t})$ for $\beta$-convex energy function. Accelerated Information Gradient Flow (AIGF) augments the density with a momentum for improved convergence rate, but existing realizations integrate the accelerated particle ODE explicitly which does not fully leverage the well-posed benefit of the JKO proximal step. We introduce Accelerated JKO (A-JKO), momentum-augmented JKO scheme that discretize the AIGF momentum dynamics while keeping each step a well-posed variational problem, and prove its convergence to the Wasserstein AIGF as step size vanishes. Building on this scheme, we construct a neural sampler that transports a prior to the target through a flow-based velocity field, trained with an off-policy matching loss. On generative modeling task and synthetic sampling benchmarks (DW-4, LJ-13, LJ-55), A-JKO outperforms its JKO-based counterparts and is competitive with recent neural samplers.

---


### 89. [Intelligent but Unanchored: Rethinking Data and Benchmarks for AI-Driven Materials Discovery](https://arxiv.org/abs/2612.27911)

**<font color=#1a73e8>作者：</font>** Ludi Wang, Yang Gao, Pengfei Huang 等 21 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence (AI) can now design crystals, plan syntheses, and run robotic experiments. Yet progress is still judged by accuracy and leaderboard rank, which do not show whether a new material has been discovered. What AI can learn and prove depends on the evidence its data contain. We review 130 datasets and benchmarks, classify them by task type, workflow stage, and data type, and score each for task intelligence and experimental orientation, finding the two almost unrelated ($r = 0.055$). Materials AI has become intelligent but unanchored: the most advanced tasks are judged by computational proxies, while rich experimental records are rarely used for decisions. Benchmarks have grown fast, but almost none sends its top-ranked candidates to the laboratory. A higher rank is therefore not yet proof of discovery. Most data also omit process conditions, failed attempts, uncertainty, and matched predictions and measurements, so they teach models to recommend but not to revise. The bottleneck is how data are organized, not how much data exist. We call for benchmarks that act as shared validation infrastructure and for data that record decisions and their outcomes. All assessments are available through DCAI4M.

---


### 90. [Beyond Motion Style Similarity: Camera Motion Plagiarism Detection and Localization in Generative Videos](https://arxiv.org/abs/2612.27918)

**<font color=#1a73e8>作者：</font>** Chengguo Zhang, Ping Ping, Zhiying Zhu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camera motion is a fundamental technique in filmmaking and video production that conveys the artistic intent of creators, yet remains an overlooked high-value copyright asset. With the rapid development of generative video models, distinctive camera motions can now be easily reproduced through simple prompts, raising new concerns about camera motion plagiarism. However, CineGuard, the first method for camera motion plagiarism detection, still suffers from an unclear plagiarism criterion, limited motion representation, and inadequate temporal localization. To address these limitations, we extend CineGuard in three aspects. First, the original method mainly groups camera motions based on style similarity, we therefore adopt a stricter plagiarism criterion that further considers motion direction, speed, and trajectory. Second, we augment its original motion representation, which combines optical flow and vorticity, with divergence to more comprehensively characterize translation, rotation, and zoom motions. Third, we extend the original global detection to temporal localization, enabling precise identification of reused motion segments. To support these extensions, we further expand CineFlow dataset into CineFlow++, providing pairwise samples of varying difficulty together with temporal annotations. Extensive experiments across diverse open-source and closed-source video generation models demonstrate the effectiveness and generalization of our method in both plagiarism detection and temporal localization. Code is available at this https URL

---


### 91. [What Limits Few-Step Diffusion Bridge Sampling?](https://arxiv.org/abs/2612.27924)

**<font color=#1a73e8>作者：</font>** Sankarshana Venugopal, Mohammad Mostafavi, Jonghyun Choi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training-free samplers for diffusion bridge models differ in the coordinate in which the denoiser is integrated and where along each step it is evaluated. Why one choice succeeds where another fails has not been fully understood. We analyze these samplers as approximations to one weighted integral of the denoiser per step, whose weighted measure is determined by the bridge dynamics and prediction parametrization. The coordinate, the interpolation basis, and the evaluation nodes remain free. This lets us examine each choice separately. In DBMSolver's log-SNR coordinate, the quadratic integration moment has no elementary closed form but can be computed numerically. In DBIM's coordinate $\log u$, every polynomial moment is elementary and follows from a one-step recurrence. For the constant-mixing parametrizations considered, the weight density is monotone in $u$, and $x_0$-prediction places 78% of its mass where the denoiser shows under 9% of its variation. Node placement has a particularly large effect. With the basis and moments held fixed, moving the evaluation nodes increases FID by 40% to 311%. These results give High-Order Bridge Samplers (HOBS), which use a single configuration across benchmarks. At 8 NFE, HOBS-3 reduces FID by 6.7% to 47.4% relative to the stronger of DBIM-3 and DBMSolver on each of four benchmarks. HOBS-3 also achieves lower FID than our extension of DBMSolver with numerically computed moments on all four benchmarks.

---


### 92. [E-SDS: Energy-guided Score Distillation Sampling for Realistic Text-to-3D Synthesis](https://arxiv.org/abs/2612.27926)

**<font color=#1a73e8>作者：</font>** Jaeeun Ko, Uchae Jun, Jiwoo Kang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Score Distillation Sampling (SDS) transfers pretrained 2D diffusion priors to text-to-3D generation but often produces over-smoothed, view-inconsistent geometry. We propose Energy-Guided SDS (E-SDS), which adds a viewpoint-aligned energy critic learned within the pretrained VAE of a latent diffusion model. For each rendered viewpoint, the critic uses diffusion references conditioned on matched view descriptors, mitigating the front-view bias of text-to-image priors. We fine-tune only the VAE decoder and define a multi-scale Perceptual Alignment Energy (PAE) that aligns encoder and decoder activations without external supervision. On DreamFusion gallery and Objaverse prompts, E-SDS improves CLIP similarity and FID over state-of-the-art methods; user studies confirm improved perceived 3D coherence and photorealism.

---


### 93. [What Makes a Watermark Survive? Understanding Robust Image Watermarking through Representation Margins](https://arxiv.org/abs/2612.27927)

**<font color=#1a73e8>作者：</font>** Chengguo Zhang, Ping Ping, Zhiying Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Advances in generative models have driven increasing industry adoption of post-hoc robust image watermarking. Existing methods typically learn robustness through end-to-end training with noise layers. Despite its effectiveness, this paradigm faces three challenges that constrain further progress: deficiency of generalization, lack of interpretability, and neglect of vulnerable bits. To address these challenges, we propose a margin-guided watermarking method. First, we formulate bit decoding as binary classification and selectively reinforce weak bits near decision boundaries, improving robustness to unseen attacks without relying on predefined noise layers. Second, we relate bit-wise margins to decoding stability and theoretically explain when reinforcement improves these margins, providing an interpretable account of watermark robustness. Third, we reinforce the least reliable bits to improve message recovery and prioritize message accuracy over average bit accuracy, emphasizing the practical need for exact identifier recovery. Experiments on three diverse datasets demonstrate strong message-level robustness with a 256-bit effective watermark length under unseen valuemetric and geometric attacks, highlighting generalization without noise-layer training. Moreover, our margin-guided principle improves seven widely used watermarking baselines without retraining their models, demonstrating its transferability. Beyond robustness, our training-free method requires neither pretrained checkpoints nor GPU acceleration, facilitating practical edge deployment. Code is available at this https URL

---


### 94. [Representation Regularization and Human Alignment in Embedding-Based Text Evaluation](https://arxiv.org/abs/2612.27932)

**<font color=#1a73e8>作者：</font>** Zahra Sadeghi, Gabriel Spadon, Evangelos Milios  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Embedding-based text evaluation metrics rely on contextual representations to assess semantic similarity, yet the influence of representation regularization on their alignment with human judgments remains insufficiently understood. This study investigates whether modifying BERT encoder training through different regularization strategies can improve human-aligned summary evaluation. Building on BERTScore, we incorporate regularization terms targeting embedding sparsity, embedding magnitude, and attention statistics, and use the resulting representations to compute evaluation scores. We evaluate the resulting models on two text-generation tasks: summarization and story generation, examining correlations with human judgments across relevance, coherence, and overall quality. The results reveal a task-dependent relationship between representation regularization and human alignment. Sparsity-oriented methods achieve consistently strong correlations across evaluation criteria on summarization, while attention-oriented methods perform best on story generation. These findings suggest that selective embedding representations are particularly beneficial for reference-based summarization evaluation, whereas attention regularization can be more effective in prompt-based story generation evaluation. Overall, the results demonstrate that representation regularization is not merely an optimization choice but an important factor influencing the behavior and human alignment of embedding-based evaluation metrics. They further suggest that human judgments may rely on semantic representations shaped by different textual properties depending on the evaluation task. Consequently, the choice of contextual embedding representation should account for the characteristics and requirements of the text-generation task rather than rely on a single representation objective.

---


### 95. [HMS: Bounded Harmonic-Mean Parameter Perturbations for Stochastic Regression Optimization](https://arxiv.org/abs/2612.27937)

**<font color=#1a73e8>作者：</font>** Rathinaraja Jeyaraj, Barathi Subramanian, Hemanth Thulasiraman 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Stochastic gradient descent (SGD) and its adaptive variants are widely used for optimizing machine learning models. However, their performance in regression tasks can be sensitive to limited training data and stochastic gradient variability. To address these challenges, we propose the Harmonic Mean-based Scalar (HMS), a lightweight, history-dependent parameter perturbation mechanism that can be integrated into SGD-family optimizers without modifying their underlying gradient computations. HMS constructs an elementwise correction from the regularized harmonic mean of consecutive parameter magnitudes and applies a direction-dependent perturbation controlled by a decaying scaling factor. Theoretical analysis establishes bounds on the correction magnitude and characterizes its asymptotic behavior under explicit assumptions. Experimental evaluations across 13 SGD-family optimizers, multiple regression datasets, and model architectures demonstrate reductions in test mean squared error with approximate mean improvements of 8\%. The results indicate that HMS can improve regression performance across different optimization settings while preserving the gradient computations of the underlying optimizers.

---


### 96. [DetailTune4D: A Plug-in for Refining Local Detail in Dynamic Gaussian Models](https://arxiv.org/abs/2612.27945)

**<font color=#1a73e8>作者：</font>** Deliang Wang, Chenxu Zhang, Lei Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monocular dynamic scene reconstruction aims to generate a 4D scene from a single video. Dynamic Gaussian models can reproduce motion, but fine contours and textures may be lost in novel views. This loss often occupies only a few pixels and is difficult to perceive. We therefore construct a dedicated Obs4D benchmark with clear local detail loss across seven synthetic scenes to evaluate how faithfully monocular reconstructions perform. To further refine these local details across diverse dynamic Gaussian models, we propose DetailTune4D, a plug-in optimized jointly with each pretrained backbone and the original training video. The plug-in uses trajectories from the backbone to coordinate attribute updates among Gaussians with similar motion, and allows asymmetric deformation within selected Gaussians. Experiments on Obs4D across nine backbones show that DetailTune4D raises PSNR by 0.62 dB and reduces LPIPS-VGG by 2.6\% for full-image evaluation, and by 1.03 dB and 12.4\% for tracked local evaluation.

---


### 97. [Compress What You Can't Predict: Compressing Long Fixed-Camera Videos with a Learned Scene Prior](https://arxiv.org/abs/2612.27955)

**<font color=#1a73e8>作者：</font>** Finn Eitreim, Konnor Kooi, Sean Allesina-McGrory 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We study a restricted case of video compression, focusing on long, fixed-camera streams such as those captured by webcams and security cameras. When captured over long periods of time, these streams have unique redundancies and predictable structure not shared by general videos, which have been the focus of most recent compression research. In this work, we propose a generative scene prior, available to both the encoder and decoder, that predicts appearance based on diurnal and seasonal trends, leaving the compressed bitstream free to represent only less predictable phenomena. We show that straightforwardly integrating our learned prior into a traditional codec (H.266/VVC) by encoding only the residual at I-frames yields an average BD-rate improvement of 55.7% over the H.266/VVC baseline when compressing video from within the training timespan. Our work highlights the potential for compression efficiency gains on this class of video streams.

---


### 98. [How Deep Should We Retest? A Precision Phase Transition in Learning from Repeated Feedback](https://arxiv.org/abs/2612.27957)

**<font color=#1a73e8>作者：</font>** Zehao Lin, Erenkai Zhu, Xixuan Hao 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> After $n$ trials on a new task, should we try again or take a fallback with known success probability $p$? Each task has a success rate drawn independently from an unknown population and produces conditionally independent Bernoulli trials at that rate. The law of $n+1$ outcomes identifies the optimal decision after $n$ trials, yet efficient learning can require order $n$ extra trials per task. Splitting length-$n$ records achieves regret $\varepsilon=a/\sqrt n$ relative to the population oracle at cost $O_a(\varepsilon^{-2})$ for every fixed $a>0$. When $\varepsilon\sqrt n\to0$, minimax cost over populations and public fallbacks is $\Theta(\varepsilon^{-2})$ exactly when the extra depth allowance is $\Omega(n)$, even with adaptive sampling. In this regime, two unknown arms raise the cost to $\Theta(\sqrt n/\varepsilon^2)$, one of sixteen numbered results we verify in Lean 4.

---


### 99. [Spectral Energy Allocation Enables Source-Free Domain Adaptation in Time Series Forecasting](https://arxiv.org/abs/2612.27960)

**<font color=#1a73e8>作者：</font>** Zhimin Mei, Gezheng Xu, Mohammad Hossein Moslemi 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Source-free domain adaptation (SFDA) adapts a pre-trained source model to an unlabeled target domain without access to source data. However, existing SFDA studies have predominantly focused on classification tasks, leaving time series forecasting (TSF), a fundamentally different problem with continuous outputs and complex temporal dependencies, largely unexplored. In this work, we identify unique characteristics and key challenges of SFDA in TSF: 1) forecasting labels correspond to future temporal segments of the same underlying signal, enabling us to split target input and construct a self-supervised learning task, thereby training an accurate short-term forecasting model to provide high-quality pseudo-labels; 2) however, such supervision remains inherently local rather than global for long-horizon source model adaptation. To fill this gap, we propose the notion of Spectral Energy Allocation (SEA) pattern, defined over a short-long signal pair. The SEA pattern provides a structured correspondence that bridges signals across different temporal horizons, enabling reliable short-horizon pseudo-labels to guide long-horizon adaptation. Extensive experiments demonstrate that our method substantially outperforms baselines across different forecasting backbones.

---


### 100. [FoodBody: Exploring Multidimensional Human Self-Prediction with Personalized AI Agents in Everyday Eating Decisions](https://arxiv.org/abs/2612.27967)

**<font color=#1a73e8>作者：</font>** Minsol Michelle Kim, Chelsea E. Boccagno, Navya Tiwari 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Beyond improving AI's ability to model and predict users, can we help people better anticipate the outcomes of their own choices? We explore human self-prediction as an explicit design and evaluation target for personalized AI. We present FoodBody, a mobile app supporting repeated prediction-experience-reflection practice, with agents drawing on personal histories to resurface past experiences (Retrospective) or suggest forecast-informed alternatives (Prospective) at subsequent meal decisions. In a three-week mixed-methods field study (N = 34; 1,011 logged meals), participants were randomly assigned to predict either multidimensional Body outcomes or Decision satisfaction, with on-demand AI support during Week 2. Self-prediction accuracy improved significantly within both conditions during and after AI support relative to baseline; experienced decision satisfaction increased more under Decision focus; and self-reported Body-Food Choice Congruence increased from pre- to post-study. Despite higher ratings for Prospective support, interviews revealed distinct uses for both orientations, informing when and how personal agents can support human self-prediction in everyday decisions.

---


> [!TIP]
> 当前位于：**51-100**（第 2/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-333](./part-07.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
