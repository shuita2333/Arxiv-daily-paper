# 📦 其他研究 | 2026年12月24日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-287](./part-06.md)

---

### 151. [GeneMorphGen: Gene Expression-Aware Reference-Guided Conditional Generation for 3D Neuron Morphology](https://arxiv.org/abs/2612.36609)

**<font color=#1a73e8>作者：</font>** Karina Kuang, Yaxuan Song, Xuanhua Yin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Neuronal morphology is closely linked to transcriptomic identity, yet existing generative models for 3D neuron synthesis rely solely on morphological signals, ignoring underlying molecular context. We investigate whether transcriptomic conditioning can improve neuron morphology synthesis fidelity beyond morphology-only frameworks by formulating the task as reference-guided conditional generation. Specifically, we propose GeneMorphGen, a multimodal framework for autoregressive 3D morphology generation that reconstructs variations of reference morphologies while conditioned on single-cell transcriptomic profiles. To address the sparsity and noise of high-dimensional gene expression, we leverage biological process gene sets as a structured inductive bias. This enforces the learning of biologically interpretable latent factors that affect cellular morphology. We design a cross-attention module that combines gene-set-level transcriptomic representations by modelling their interactions. The resultant, compact and biologically grounded transcriptomic embedding is integrated with spatial geometric priors, utilising biological signals to guide the local generation of branching structures. Experiments are conducted on the M1-EXC, M1-INH and VISp datasets, demonstrating that GeneMorphGen consistently improves morphometric fidelity, generating in silico reconstructions that exhibit higher morphological alignment with biological reference structures than state-of-the-art unimodal baselines.

---


### 152. [Malware Family Classification, Temporal Robustness, and Multi-Label Capability Detection on the MABEL Benchmark](https://arxiv.org/abs/2612.36612)

**<font color=#1a73e8>作者：</font>** Erick-Andrei Tudor, Stelian Spînu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We investigate automated malware family classification by applying supervised learning to static features from Windows Portable Executable (PE) binaries. Evaluating over 82,000 samples across 400+ families in the condensed MABEL v2.10 corpus, we address three literature challenges: experimental bias and leakage, label noise, and concept drift. First, we train and tune thirteen classifiers via Optuna's Tree-structured Parzen Estimator under a strict anti-leakage protocol; gradient-boosted trees lead, with XGBoost achieving 0.9504 accuracy and 0.9502 weighted F1, while SHAP reveals convergence on core structural features. Second, enforcing the TESSERACT temporal split (training up to 2020, testing on 2021-2023 without retraining), we demonstrate that random partitions inflate operational metrics: XGBoost's weighted F1 falls by ~18 points and linear or distance-based models collapse, driven primarily by the rapid rise of unseen families. Third, we reframe the problem as multi-label capability detection across 12 MITRE ATT&CK and YARA behaviors. Here, XGBoost achieves 0.0106 Hamming loss and 0.9140 subset accuracy, maintaining nearly identical accuracy on novel families where family classifiers fail.

---


### 153. [Piecewise Bernstein Networks: Scalable, Compatible and Universal Learnable Activations](https://arxiv.org/abs/2612.36615)

**<font color=#1a73e8>作者：</font>** Ibrahim Albool, Siqi Li, Yasser Shoukry  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learnable activation functions (like Kolmogorov-Arnold networks KAN, Polynomials, and Rational) increase model expressivity by enabling individual neurons to adapt their non-linear shapes to data. However, three critical obstacles prevent them from replacing fixed activations: a lack of scalability to large, complex architectures such as Vision Transformers, a lack of architectural compatibility, and limited expressivity in existing flexible formulations. We introduce piecewise Bernstein networks (PBN), a family of learnable activations formed by K+1 Bernstein polynomials of degree n joined continuously at K interior knots. We prove that PBN neurons can exactly reproduce foundational activations like ReLU, LeakyReLU, and PReLU as special cases and can approximate any other continuous activation function, rendering them into universal neurons. Against ten other activations on 13 benchmarks and in six settings, spanning function fitting, tabular MLPs, ResNets on CIFAR and ImageNet, an FT-Transformer and a vision transformer, PBN ranks first on nine benchmarks and second on the other four, and it is never behind the best fixed activation beyond seed noise. It raises ImageNet top-1 over ReLU by 1.00 points with ResNet-34 and 0.61 with ResNet-50, and the accuracy of a vision transformer by 1.5 and 2.0 points on CIFAR-10 and CIFAR-100, at 1.4 to 3.1 times ReLU's epoch time. On 12 of the 13 benchmarks, its validation-selected configuration reaches ReLU's final validation value in fewer epochs than ReLU.

---


### 154. [TopTree: Generating 3D Tree Models from Aerial Images](https://arxiv.org/abs/2612.36617)

**<font color=#1a73e8>作者：</font>** Sarker Miraz Mahfuz, Niklas C. Koser, Xiaochen Zhou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present TopTree, a method for the approximate 3D reconstruction of trees from a single top-down RGB image of urban and forest scenes. Recon- structing trees from top-down images is difficult and ill-posed because the upper canopy occludes the trunk and main branches, which existing meth- ods first attempt to detect. TopTree first segments individual trees, estimates metric depth and species labels, and back-projects each visible canopy into a point cloud. Conditioned on this point cloud and the predicted species, a graph-generative neural network generates a plausible 3D skeletal branch- ing structure, which is converted into branch geometry and completed with procedurally generated foliage. We show that our method generates complex 3D tree models of various species, and we validate TopTree using established point-cloud and image-space metrics. Complex tree models of up to 6,000 nodes can be generated in 5.4 seconds, while we can achieve an average scene IoU of 0.61.

---


### 155. [FoVDet3D: Multi-Camera 3D Object Detection from UAVs without a Fixed 3D Output Region](https://arxiv.org/abs/2612.36624)

**<font color=#1a73e8>作者：</font>** Sungjun Shin  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In oblique aerial images, vehicles can remain visible well beyond the boundaries of a detector's 3D output region. We present FoVDet3D, a multi-camera detector for unmanned aerial vehicles (UAVs) that predicts 3D box centers without specifying this region in advance. Each query predicts the image projection of a box center in one camera and its height above a reference plane. Camera calibration, attitude, and height above the plane then determine the location of the center along the viewing ray. We use image coordinates and relative height for matching and regression. A final pass over higher-resolution features adjusts the image point and recomputes depth at the predicted height. On the official UAV3D task, our single-frame model achieves 0.684 validation mAP and 0.678 test mAP. Across the training and validation splits, 55% of cars meeting our visibility criterion lie outside the official label boundary. We therefore evaluate detection on all visible cars in the validation and test splits. On the visible-car test set, image-plane refinement improves single-frame mAP by 0.012 within 50 m and by 0.155 at 150-200 m. Switching from the official training labels to visible-car labels raises mAP outside the boundary from 0.000 to 0.607. Overall, our single-frame model achieves 0.733 mAP, compared with 0.409 for the official DETR3D implementation at twice its original horizontal range, its best setting on validation.

---


### 156. [OneField: A Shared Embedding Space for NeRFs and 3D Gaussian Splatting](https://arxiv.org/abs/2612.36625)

**<font color=#1a73e8>作者：</font>** Filippo Bartolucci, Andrea Amaduzzi, Pierluigi Zama Ramirez 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Radiance fields are a data modality where an object is stored as a function of space. Recent encoders read that function directly to perform classification, retrieval, segmentation, and language-based tasks. A radiance field is commonly stored in one of two formats: Neural Radiance Fields (NeRFs) or 3D Gaussian Splatting (3DGS). These formats exhibit a different trade-off between memory footprint and rendering speed: NeRFs are memory-efficient but slow to render, whereas 3DGS enable fast rendering at a substantially higher memory cost. Existing encoders can process only one format, i.e., a model trained on NeRF weights does not read Gaussian primitives, and vice versa. Yet, the two formats can be trained on the same rendered views of an object. Thus, they differ in the representation used to model the object, not in the object they encode.
OneField is an encoder that maps both formats into a common embedding space, aligned across formats by a contrastive objective, and with a shared decoder enforcing the object's field reconstruction. In this space, the format of the input no longer matters: in classification, part segmentation, and language tasks, a head trained on one format transfers to the other one, with little to no performance degradation. OneField remains competitive with format-specific encoders in all tasks. In addition, it enables retrieval from a unified gallery containing both formats, a task that no format-specific encoder can do, and retrieves the correct object at 88-90% recall at 1, 14-18 points above a CLIP baseline processing rendered views.

---


### 157. [Learning Layer-Specific Ternary Thresholds via Hypernetwork Meta-Optimization](https://arxiv.org/abs/2612.36638)

**<font color=#1a73e8>作者：</font>** Cornelius Maroa Masese, Ali Hussein, Ashery Mbilinyi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Ternary quantization restricts weights to {-1, 0, +1}, achieving up to 16x theoretical memory reduction, but its effectiveness hinges on choosing appropriate thresholds, a choice complicated by the orders-of-magnitude variation in per-layer weight distributions, gradient scales, and activation sparsity found in modern neural architectures. A single static threshold is too aggressive for concentrated-weight layers and too conservative for diffuse ones, a tension that grows with architectural heterogeneity. We address this by learning layer-specific thresholds adaptively. Our learned adaptive quantization policy is implemented as a compact 4,610-parameter hypernetwork that maps real-time per-layer activation and gradient statistics to asymmetric, layer-specific ternary thresholds. Training stability is achieved via a temperature-controlled differentiable quantizer that maintains smooth gradient flow, with the overall pipeline trained via bilevel meta-optimization decoupling weight adaptation from threshold-policy learning. On CIFAR-10, CIFAR-100, and ImageNet, our method achieves up to 93.9%, 72.4%, and 78.3% top-1 accuracy, outperforming all evaluated ternary quantization-aware training baselines. Gains over the strongest baseline, Learned Step Size Quantization (LSQ), range from +3.7% on uniform CNNs to +4.9% on ConvNeXt and +4.8% on Transformer architectures, compressing the ternary-to-full-precision accuracy gap by 3-4x. These gains come at modest cost: the hypernetwork adds less than 0.3% to parameter count and 1.06-1.10x memory overhead, with roughly 30% additional training time per epoch, reducible to approximately half with fewer inner-loop steps and minimal accuracy loss. Relative to this overhead, our method offers a favorable accuracy-efficiency tradeoff for ternary deployment.

---


### 158. [DriveReGen: Generating Driving Scenes as Gaussians in Reconstruction Space](https://arxiv.org/abs/2612.36641)

**<font color=#1a73e8>作者：</font>** Yiyuan Liang, Changxin Gao, Nong Sang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Collecting real driving data is costly. Video models offer an alternative by generating driving scenes from text and layouts, yet they control these layouts only in 2D space and cannot ensure consistent geometry across frames and views. Recent methods generate Gaussian scenes from generated videos or video latents, but the reconstructed geometry may not fully match the generated appearance. General-scene methods instead generate in feed-forward reconstruction state space to jointly model geometry and appearance. However, metric driving layouts require scene-specific scale and decoder FOVs. We introduce DriveReGen, which generates driving scenes in reconstruction space with scene-specific scale and decoder fields of view for metric layout conditioning. Our two-stage layout control first aligns content with projected HD maps and actor tracks, then uses decoded calibration to encode metric layouts as reconstruction rays and depths. To directly constrain decoded outputs, Hierarchical Decoding Supervision (HDS) backpropagates feature, geometry, and image errors through frozen decoding. Given text, calibrated cameras, and layouts, DriveReGen generates 3D Gaussians without target images or LiDAR. On Waymo, DriveReGen reduces FVD by 58.0% and improves lane F1 by 3.77 percentage points over InfiniCube. With physical-camera export, its road/actor LiDAR AbsRel is 17.0% lower than InfiniCube.

---


### 159. [Open-World 4D Visual Grounding in Dynamic Point Cloud Sequences](https://arxiv.org/abs/2612.36647)

**<font color=#1a73e8>作者：</font>** Feng Xiao, Hongbin Xu, Chenhui Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Current 3D visual grounding approaches struggle in dynamic real-world scenarios where objects move and deform over time, as they are inherently constrained by static environmental assumptions. In this work, we introduce 4D visual grounding, a novel task of localizing language-described targets in dynamic point cloud sequences. The core challenges include: 1) disturbed observation caused by mutual occlusion among dynamic objects; 2) interfering objects with similar appearance that require motion-aware discrimination; 3) open-world generalization towards unseen dynamic scenes. To address these challenges, we propose OVG4D, an open-world visual grounding framework specifically tailored for 4D dynamic scenes. It operates via a two-stage paradigm that first extracts entity candidates from point cloud sequences and then aligns their dynamic visual representations with textual descriptions, with three key innovations: 1) a visibility-aware neighbor attention module for 4D encoding under intermittent observations; 2) a hierarchical relational context aggregation module to enhance understanding of motion in interfering objects; 3) training on a large-scale, open-world dataset providing diverse dynamic object-text supervision to strengthen generalization. To support this task, we construct ReferAny4D-136K, the first open-world 4D visual grounding benchmark featuring large-scale point cloud sequences across both indoor and outdoor dynamic scenes, comprising 33K scenes and 136K target-aligned natural language descriptions. Our method surpasses the 3D and 4D baseline by 7.51% and 5.77% in overall localization accuracy.

---


### 160. [How Much Does Label Smoothing Help?](https://arxiv.org/abs/2612.36649)

**<font color=#1a73e8>作者：</font>** Harsh C. Parikh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Three claims about label smoothing, that it improves calibration, helps accuracy only on some architectures and makes teachers worse for distillation, rest mainly on one study (Müller et al., 2019). We tested them on CIFAR-10/100 in an independent implementation, under verdict rules locked before the first run (a self-recorded date) and deposited publicly only after the core analyses. Calibration replicates: expected calibration error (ECE) falls by 0.142, against the original's 0.126. Accuracy replicates only in part: over ten seeds the standard CIFAR ResNet-56, half the width of the network in the code the original cites, gains +0.135 points on CIFAR-100 (registered 90% CI [-0.17, +0.44]), below the original's +0.6, though not significantly once its reported spread is allowed for, while our AlexNet on CIFAR-10 gains +1.89 where the original reported -0.1, a reversal confounded by recipe and by our AlexNet's departures from the original's. For distillation the registered rule returns replicated, but the three arms tie within seed noise, and the premise of a more accurate smoothed teacher is absent at our alpha=0.1, below the original's teacher grid. In a post-hoc count over 14 clean configurations, smoothing at alpha=0.1 raised ECE in the four with unsmoothed ECE below 0.06, worsening well-calibrated models, and lowered it in the other ten, to between 0.014 and 0.060. The threshold comes from a line fitted to four of them; it passed five of six registered test cells but missed on a new architecture and fails under corruption. Post hoc, temperature scaling alone matched smoothing within seed noise on ResNet-56/CIFAR-100 and beat it on both CIFAR-10 cells we compared.

---


### 161. [Masked Generative Pretraining Improves Cross-Dataset Transfer in Pixel-Space Diffusion](https://arxiv.org/abs/2612.36664)

**<font color=#1a73e8>作者：</font>** Shu Wei, Jiachen Lei, Jiahong Wu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pixel-space diffusion models have recently seen a revival in image generation, yet their training remains less efficient than that of their latent-space counterparts. Existing methods reduce this cost by equipping diffusion models with external representations from clean images. In contrast, representation consistency training, a new generative pretraining paradigm, stands out as it eliminates the need for any off-the-shelf semantic encoders. It proposes pretraining the diffusion model to simultaneously capture meaningful visual semantics from clean images while aligning them with data points across various noise levels. Nevertheless, its training depends on contrastive learning with hand-crafted augmentations. These augmentations impose predefined invariances during pretraining, potentially limiting model performance when transferred to downstream target distributions that substantially deviate from the pretraining manifold. To address this, we propose Masked Pixel-space Generative Pretraining (MPG), an augmentation-free framework based on masked image modeling. MPG trains the encoder to recover masked image regions and aligns the resulting predictions across different noise levels. Under the same architectures and fine-tuning settings, MPG produces better generation performance across seven downstream datasets, while retaining competitive generation quality on ImageNet-256. Further analyses show that MPG exhibits weaker invariance to hand-crafted augmentations and better preserves its pretrained representation geometry during downstream fine-tuning. These results suggest masked generative pretraining as a practical alternative for training pixel diffusion models.

---


### 162. [Co-Optimizing Watermarking and RAWtoRGB Rendering](https://arxiv.org/abs/2612.36671)

**<font color=#1a73e8>作者：</font>** Pierre Helas, William Guicquero, William Puech  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper introduces a novel co-optimized framework for embedding watermarks during the RAWtoRGB rendering process, leveraging the stylistic degrees of freedom inherent in image signal processing (ISP) pipelines. Unlike conventional watermarking, our method actively integrates watermark embedding into the rendering stage, improving the trade-off between invisibility and robustness. By combining pre-trained deep learning compact ISP (SYENet and GRENet) and proven watermark embedding methods (StegaStamp and Invismark), we demonstrate that beyond preserving the watermark integrity it also enhances rendering performance qualitatively compared to baselines, while maintaining or even enhancing robustness. Multiple simulation experiments across selected models confirm that this approach mitigates visual artifacts, achieving up to +1.82dB PSNR, +9.3 MUSIQ, -0.95~CIEDE2000 while preserving message bit accuracy against model associated attacks (JPEG, Crop, Rotation, Combined). This offers a holistic solution for secured, high-quality image generation from raw data.

---


### 163. [Online Newton Step without Mahalanobis Projections](https://arxiv.org/abs/2612.36679)

**<font color=#1a73e8>作者：</font>** Haomin Bai, Yihan Zhang, Lijun Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Online Newton Step (ONS) achieves $O(d\log T)$ regret for exponentially concave losses in $d$ dimensions over $T$ rounds, but its Mahalanobis projection can be computationally expensive even on a Euclidean ball. In this paper, we propose Normalized ONS, a simple and efficient variant of ONS that completely eliminates Mahalanobis projections while retaining the regret guarantee. In each round, our algorithm updates an unconstrained iterate via a Newton step and uses its Euclidean projection for prediction. The main challenge is that the linearized regret at an unconstrained iterate can grow arbitrarily large and thereby invalidate the quadratic bound underlying ONS. Our key observation is that, after a standard gradient correction, moving from the prediction to the unconstrained iterate adds the same nonnegative amount to the linearized regret for every comparator. By rescaling the corrected gradient according to this common increase, we keep the linearized regret bounded and preserve the quadratic bound, thereby retaining the $O(d\log T)$ regret bound. Overall, Normalized ONS requires only one Euclidean projection and $O(d^2)$ additional time per round on any compact convex set. We further illustrate its applications to online regression, stochastic optimization, and logistic bandits.

---


### 164. [More transparency on transparent image classification models](https://arxiv.org/abs/2612.36682)

**<font color=#1a73e8>作者：</font>** Robin Pujol, Celestin Meyer, Ronan Sicre  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper focuses on concept-based explainable-by-design models for image classification, also referred to as transparent models. More specifically, we study part- or prototype-based models. These models base their decisions on a short latent vector that aggregates the scores of latent concepts, named parts. These parts are activated by spatial regions in images and can be interpreted to better understand the model's decisions. Since existing models are not easily comparable, our goal is to provide more transparency on the impact of architecture design and constraint choices. Specifically, we propose a unifying framework with interchangeable backbones, part extractions and numerous regularizations. These configurations are evaluated in terms of accuracy, but we also propose several visualizations and metrics inspired by the eXplainable AI (XAI) field to quantify the explainability capabilities of the learned parts. Finally, our framework allows novel part extractions and constraints. In particular, we propose a region-based part learning method and binary or ternary part activations to simplify the understanding of model decisions.

---


### 165. [WISP: A Lightweight RAW-to-Watermarked-RGB ISP Toward Secure Rendering Pipelines on Imagers](https://arxiv.org/abs/2612.36685)

**<font color=#1a73e8>作者：</font>** Pierre Helas, William Guicquero, William Puech  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The widespread use and manipulation of digital images underscore the need for ownership protection and authentication. Traditional watermarking methods struggle to balance imperceptibility, capacity, robustness, and edge device computational complexity. This paper introduces WISP, a novel end-to-end RAW-to-watermarked-RGB processing pipeline, merging Image Signal Processing (ISP) and watermark embedding into a single, lightweight model. By eliminating the need for a dedicated watermark encoder, WISP embeds 100-bit messages with only 17k parameters, achieving near-baseline rendering quality (+0.13 dB PSNR, -2.58 MUSIQ score) while ensuring robustness against JPEG compression, noise, and color distortions. Our approach reduces the number of parameters deployed on edge devices by 100x compared to cascaded ISP-watermarking pipelines, bridging the gap for future on-device integration.

---


### 166. [Event-CFAR: Background-Adaptive Event Denoising via Constant False Alarm Rate Detection](https://arxiv.org/abs/2612.36695)

**<font color=#1a73e8>作者：</font>** Yunze Xiao, Liang Geng, Wenjia Ju 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event cameras offer high temporal resolution and dynamic range, but background activity (BA) noise can reduce the reliability of downstream vision tasks. BA-noise statistics may vary over time, across scenes, and between polarities, causing fixed thresholds to retain excessive noise or reject valid events. To address this problem, we propose Event-CFAR, a background-adaptive denoising method based on the constant false alarm rate principle. First, we construct P-count, a polarity-aware bidirectional statistic that measures local support by counting same-polarity events within short past and future spatiotemporal neighborhoods. Event-CFAR estimates the distribution of P-count under the background-noise hypothesis from the current background state and generates integer thresholds conditioned on temporal blocks and event polarities. By estimating positive and negative BA states separately within each temporal block, it tracks temporal variations and accounts for polarity-dependent noise characteristics. This mechanism reduces threshold mismatch and adapts to different noise levels and polarity distributions. We also construct BA-Shift, a controlled evaluation dataset containing temporal variations in noise intensity and shifts in the noise-polarity distribution. Experiments show that, using a single parameter configuration, Event-CFAR maintains a stable balance between noise suppression and event preservation across uniform and temporally varying BA noise, while remaining robust to controlled polarity-distribution shifts.

---


### 167. [FAQC-DETR:Foreground Prior-Guided Asymmetric Query Competition for Maritime Small Object Detection](https://arxiv.org/abs/2612.36696)

**<font color=#1a73e8>作者：</font>** Chenfei Hou, Hui Xu, Henglai Wei 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In maritime search and rescue, background pruning reduces computation but risks missing small objects. Spatial weighting mitigates this risk by focusing on potential objects while retaining image-wide information. However, stronger visual responses to background clutter can still cause missed detections. In this paper, we propose Foreground Prior-Guided Asymmetric Query Competition (FAQC-DETR), a detection transformer that employs a soft foreground prior to help objects with weak visual responses compete for limited query slots while retaining all image regions. Specifically, we first construct this prior through ambiguity-weighted matching of local embeddings against back ground prototypes. Because the prior may favor clutter or miss objects resembling the surrounding water, we further propose an asymmetric query competition mechanism. Candidate positions whose prior exceeds the mean receive a bounded gain that decreases as visual confidence rises, whereas all others retain their original scores. Finally, we propose lightweight multi-scale fusion to form the decoder's complete feature memory more efficiently. Experiments on the SeaDronesSee and TinyWOD datasets show that FAQC-DETR outperforms state-of-the-art methods on key detection metrics while requiring lower computational cost. Moreover, we deploy and test FAQC-DETR in field trials, confirming effective real-time detection amid strong background clutter. Our open-source code is available at this https URL.

---


### 168. [DRAFT-Solver: Dynamic spaRse Attention via node draFTing](https://arxiv.org/abs/2612.36698)

**<font color=#1a73e8>作者：</font>** Francesco Pio Ramunno, Semin Kwak, Greta Chiaravalli 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning surrogate models for steady-state partial differential equations (PDEs) on large unstructured meshes represents a challenging task because relevant interactions may span the entire domain, while accurate predictions often require additional computation only in localized, task-dependent regions. Dense attention captures long-range dependencies but becomes impractical on large discretizations, whereas sparse and multiscale approaches commonly prescribe where fine-scale processing should occur using geometric or physical priors. To address these limitations, we introduce DRAFT-Solver (Dynamic spaRse Attention via node draFTing), a dual-scale architecture that learns its computational allocation directly from data. DRAFT-Solver combines global information exchange through softly constructed latent tokens with fine-grained self-attention over a learned, fixed-budget subset of nodes. Both token routing and node selection are trained end-to-end without predefined surface regions or manually specified masks. Across benchmarks spanning two- and three-dimensional aerodynamics, semiconductor-device simulation, and biomolecular electrostatics, DRAFT-Solver achieves competitive or improved performance relative to graph-, neural-operator-, and transformer-based baselines.

---


### 169. [ISCMark: Semantic-Guided Watermarking for Proactive Deepfake Forensics in Image Semantic Communication](https://arxiv.org/abs/2612.36707)

**<font color=#1a73e8>作者：</font>** Chunzhou Tu, Dan Ma, Jiyou Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image semantic communication (ISC) enables efficient and robust visual information transmission and holds promise as an important communication paradigm for future sixth-generation (6G) networks. However, existing proactive forensic methods remain focused on conventional image transmission scenarios, limiting their applicability to ISC. To bridge this gap, we propose ISCMark, the first end-to-end semantic-guided watermarking framework for proactive deepfake forensics in ISC. Specifically, we design an Adversarial Semantic Reconstruction (ASR) mechanism that employs reconstruction surrogates to simulate ISC transmission. ASR guides the encoder to embed the watermark in semantically relevant features, improving watermark resistance to semantic transmission distortions. Moreover, we formulate a Forensic Recovery Constraint (FRC) mechanism to enhance watermark robustness against deepfake manipulation after ISC transmission. To support end-to-end training, we develop a Selective Gradient Propagation (SGP) strategy that approximates the Jacobians of the surrogate reconstruction at early steps as identity matrices, thereby reducing backpropagation cost. Experiments across four ISC systems and four deepfake techniques show that ISCMark is more robust than state-of-the-art forensic methods against semantic transmission distortions and subsequent deepfake manipulation while preserving visual imperceptibility, suggesting its promise for proactive forensics in future ISC-enabled networks.

---


### 170. [DPG-MVS: Decoupled Plane-Graph Propagation for Aerial Multi-View Stereo](https://arxiv.org/abs/2612.36711)

**<font color=#1a73e8>作者：</font>** Zhihua Hu, Min Yao, Kao Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Urban aerial multi-view stereo (MVS) requires coherent reconstruction of large planar surfaces while preserving fine geometric details in complex regions. However, weakly textured roofs provide limited evidence for pixel-wise matching, while indiscriminate use of planar constraints may oversmooth boundaries and non-planar details. Moreover, reliable regional plane propagation is challenging because neighboring hypotheses may not adequately explain the target region, and depth and surface orientation may require different neighborhood support. To address these challenges, we propose DPG-MVS, a target-aligned framework that combines decoupled plane-graph propagation with reliability-guided pixel-plane selection. Specifically, we evaluate neighboring plane hypotheses on the same target region and align their depths through target centroid-ray intersection, then aggregate depth and normals using independent learned gates. To preserve details where planar assumptions are unreliable, we combine learned plane confidence with multi-view geometric consistency to selectively adopt plane-derived depth while retaining pixel-wise estimates elsewhere. Experiments on WHU-MVS and ENRICH-Aerial demonstrate the lowest full-image MAE and RMSE among the compared methods. Relative to PatchmatchNet on WHU-MVS, DPG-MVS reduces full-image and planar-region MAE by 16.9% and 31.0%, respectively. Controlled analyses further show that plane propagation improves regional geometry, while reliability-guided selection maintains depth accuracy in non-planar regions.

---


### 171. [mcDINO: Revisiting the Need for Domain-Specific Pretraining in Scientific Imaging](https://arxiv.org/abs/2612.36713)

**<font color=#1a73e8>作者：</font>** Paul Jünger, Matilde Fonseca, Neerav Karani 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scientific imaging increasingly relies on foundation models pretrained on domain-specific data. Yet such datasets are costly to assemble, and since channels vary in number and meaning even within a field, the resulting models do not always transfer across datasets. We revisit the question of whether domain-specific pretraining is necessary at all by adapting a single foundation model pretrained on natural images, which are far more abundant. Such models expect three color channels, and we find that the fusion depth, i.e. where in the backbone the channels of a scientific image are combined, decides whether the adaptation works. In controlled experiments, early fusion breaks down as channels are added, and late fusion as tasks require reasoning across channels. We therefore propose multichannel DINO (mcDINO), which adapts DINOv3 through mid fusion: the first blocks process each channel separately, the remaining blocks process them jointly. Channel representations are most aligned near the best fusion depth, which gives a label-free starting point for choosing it on new datasets. Without any domain-specific pretraining, mcDINO is best or within one point of the best specialized model on 14 of 16 multichannel benchmarks across microscopy, remote sensing and radiology. In radiology, it also outperforms the best entries with published methods on the hidden test sets of the PI-CAI and MAMA-MIA challenges. The exception is H&E histopathology, where millions of slides share one standardized stain and pathology foundation models stay ahead. These findings suggest that domain-specific pretraining pays off where very large pretraining corpora share the channels of the downstream task. Elsewhere, adapting a natural-image model is the far cheaper alternative. Code is available at this https URL.

---


### 172. [Anchor Collapse: Overfit Regressors Make Generative Downscaling Overconfident](https://arxiv.org/abs/2612.36719)

**<font color=#1a73e8>作者：</font>** Xi Wu, Xuekang Zhu, Hao Guo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Two-stage generators, in which a regressor predicts an anchor and a diffusion or flow model samples the residual around it, underpin CorrDiff-style weather downscaling and residual diffusion for super-resolution. We identify a failure mode that appears when training data are scarce. The generator learns how wrong the anchor can be from the training set, exactly where an overfit regressor is almost never wrong. On new data it then collapses onto the anchor and produces sharp, plausible and badly overconfident ensembles. We call this anchor collapse and show that it is predictable: across regressor checkpoints and architectures, the generator's spread-skill ratio tracks the regressor's ratio of training to held-out error, a diagnostic that costs one evaluation. The fix is to train the generator on anchors that are wrong the way test-time anchors are. Cross-fitted anchoring gives every training year the anchor of a regressor that never saw it; it sets aside no data, needs no error model, and leaves inference unchanged. On DualPath-S2S, a testbed that downscales 1.5° subseasonal forecasts to 0.0625° observations over China, directly or through a regional climate model (RCM), cross-fitting lowers the test CRPS of a CorrDiff-style generator at the first lead by 8%, and anchor noise, scaled by the same diagnostic and tuned on the validation year, by 11%, while at least doubling its spread-skill ratio. The collapse also distorts an old question: once it is removed, generators here gain nothing from the costly RCM at the leads we compare, although regression still benefits from it at short leads.

---


### 173. [Rethinking Directional Constraints in Continual Learning through Spectral Capacity](https://arxiv.org/abs/2612.36720)

**<font color=#1a73e8>作者：</font>** Longhua Li, Jiaze Xu, Junhao Lv 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Subspace-based continual learning methods constrain update directions in seemingly contradictory ways: some isolate task updates in orthogonal subspaces to reduce interference, whereas others encourage subspace sharing to promote transfer. Despite these opposing designs, both families exhibit similar update-spectrum patterns that differ markedly from unconstrained fine-tuning. To isolate this spectral effect, we replace each method's directional constraint with a training-time constraint that matches the spectrum recorded from its updates while leaving update directions unconstrained. This spectrum-only intervention matches or even surpasses the original direction-constrained methods. We further find that precise matching of the full spectrum is unnecessary: controlling only update spectral capacity, measured by spectral energy and effective rank, through simple schedules of training factors such as LoRA rank already substantially improves continual learning. Building on this insight, we propose SPAR (Spectral Probing for Adaptive Rank), which uses a few probing updates to estimate each task's demand for update spectral capacity and allocates its LoRA rank accordingly. Across diverse benchmarks, this simple scheduler achieves competitive or superior performance without elaborate directional constraints or auxiliary mechanisms. The code is available at this https URL.

---


### 174. [Spatio-Temporal GraphSAGE Framework for Generalizable Power Grid Representations](https://arxiv.org/abs/2612.36724)

**<font color=#1a73e8>作者：</font>** Liana Toderean, Tudor Cioara, Vasilis Michalakopoulos 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> To address the need for generalizable representation in foundational grid models, we propose a heterogeneous GraphSAGE framework that learns tokens for grid elements representation by combining temporal behaviour and physical attributes with network context obtained through edge message passing. The model is jointly trained with multiple objectives to encourage general-purpose representations, and is evaluated on multi-horizon forecasting and state estimation. Across two ACTIVSg grids, the model achieves in most cases performance comparable to task specific baselines while supporting zero-shot transfer to an unseen grid. The results suggest that the learned representations can be applied across tasks and topologies, but their quality on unseen grids needs further evidence.

---


### 175. [Learning Hamiltonian dynamics on graphs with unobserved nodes](https://arxiv.org/abs/2612.36737)

**<font color=#1a73e8>作者：</font>** Sunniva Meltzer, Sølve Eidnes, Alexander Johannes Stasik  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physics-informed machine learning is a common approach for learning dynamical physical systems from data, since incorporating domain knowledge can constrain the solution space of the model and improve long-horizon accuracy. However, many physics-informed models, including Hamiltonian neural networks, require the full state space of the system to be observed, and can only be applied to systems of the same size as they were trained on. Here, we introduce graph neural Hamiltonian ordinary differential equations (GNHODE), a framework for learning graph-structured Hamiltonian systems where some nodes are never observed. This is done by using a flexible rollout-based training procedure that allows the loss to be evaluated on observed nodes only. The initial state of the hidden nodes is either known or inferred by a separate graph neural network from a short history of the trajectories of the observed nodes. We evaluate the method on nonlinear mass-spring systems in two and three dimensions and on chaotic n-pendulum systems, and compare it with two graph neural ODE baselines without Hamiltonian structure. We show that our GNHODE models can generalize to different geometries, number of nodes and number of hidden variables, and that the Hamiltonian structure improves the long-horizon accuracy of the predictions.

---


### 176. [Prepare to Commit: Four-State On-Policy Self-Distillation for Proactive Video Response Timing](https://arxiv.org/abs/2612.36752)

**<font color=#1a73e8>作者：</font>** Wenxuan Zhao, Xiaokun Feng, Rongkang Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Proactive video assistants often decide at each step whether to respond or remain silent. If an event appears imminent but never occurs, an assistant can ignore the changing evidence and still predict every binary label correctly. We introduce Prepare to Commit (P2C), a four-state controller that can wait, prepare a response, cancel that preparation, or respond. Supervised fine-tuning (SFT) combines binary labels with reviewed four-state annotations. Since only pending preparations can be canceled, we recompute targets from reviewed evidence and the student's own action history. These targets guide sample selection and teacher feedback during on-policy self-distillation (OPSD). P2C-OPSD outperforms continued SFT on all eight timing metrics, gaining 2.92 points on LiveProBench Event Sensitivity, 8.00 points on Omni-MMI Proactive Alerting, and 0.82 points on IPI Bench Proactive Timing under continuous evaluation. Compared with full-window inference, state-guided compression and direct action decoding reduce median controller latency by 31.7%.

---


### 177. [Scene-to-Scene Translation in 3D with Video Generative Priors](https://arxiv.org/abs/2612.36757)

**<font color=#1a73e8>作者：</font>** Yuheng Liu, Xinke Li, Lingxiao Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scene-to-scene translation seeks to alter a 3D scene's appearance consistently across viewpoints, yet collecting paired multi-view editing data at scale remains a bottleneck. We present S2S3D, a unified framework that pairs an image editor for editing sparse anchor views with a shared video generative prior for multi-view propagation. Our key insight is that fitting edited anchors to a decolorized Gaussian scene casts multi-view propagation as geometry-conditioned video completion, enabling us to fine-tune the video prior only on unedited videos. Throughout generation, the Gaussian scene serves as an evolving spatial memory: with geometry fixed, it accumulates generated appearance across clips and renders updated views to condition subsequent clips. Finally, joint geometry and appearance fitting consolidates the generated video into a renderable scene. Without task-specific retraining, S2S3D matches specialized methods across artistic stylization, interior redesign, environmental changes, and lighting modification. Project Page: this https URL.

---


### 178. [Learning a Spatial Memory Codec for Video World Models](https://arxiv.org/abs/2612.36761)

**<font color=#1a73e8>作者：</font>** Maksym Aslianskyi, Kfir Aberman, Chaim Baskin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative video world models are emerging as a foundation for interactive agents, simulators, and creative tools that synthesize visual trajectories through spatial environments. Scaling such models to long trajectories requires more than local temporal coherence: when a place is revisited, the model must recover visual information from much earlier observations. Since keeping all observations in the model's context is not scalable, the model needs a long-term memory that preserves useful visual information while keeping storage compact and retrieval efficient. Existing approaches summarize history into a fixed-size state, retain a growing archive, or rely on explicit 3D reconstruction. These choices can lose important visual information, incur high storage and retrieval costs, or require handcrafted update rules. We introduce a learned spatial memory codec that stores history in compact learned entries. These entries are retrieved by a reader through a hierarchical, pose-indexed mechanism that efficiently selects those most relevant to each generated view. Specifically, each video chunk is compressed into a small set of entries, each paired with a compact index representation that we call a landmark. Each landmark summarizes its corresponding entry and records where and when it was observed. To form the generation context, the reader first selects a fixed-size set of the most relevant landmarks and then uses only their corresponding entries. We show that our memory codec balances compact storage, efficient retrieval, and consistent generation across challenging revisits, including viewpoint changes and full U-turns. We further demonstrate retrieval from nearly two hours of observations, far beyond the training horizon.

---


### 179. [Conformal Prediction for Multivariate Time Series over Graphs](https://arxiv.org/abs/2612.36762)

**<font color=#1a73e8>作者：</font>** Sonakshi Dua, Sundeep Prabhakar Chepuri, Gonzalo Mateos  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Conformal prediction (CP) is a model-free uncertainty quantification framework that produces prediction regions with guaranteed coverage. In this work, we study CP in forecasting tasks for multivariate time series over graphs. We propose new graph-aware non-conformity scores whose ellipsoidal shape is estimated from fewer residuals than nodes via graph regularization. The shape regularization is viewed as averaging over graph-informed additive and multiplicative random perturbations of the prediction residuals. Additive perturbations, which correspond to graph filtering of the prediction residuals, shrink the shape toward a graph prior, whereas multiplicative perturbations preserve correlations between nearby nodes and attenuate those between distant ones. We use the resulting scores in two novel conformal procedures. A sliding-window scheme recomputes the prediction region from a window of the most recent residuals. We establish its finite-sample coverage under $m$-dependent residuals and show that the graph reduces the variance of the estimated shape. An online algorithm recursively updates the region with every new residual and provably yields long-run coverage for arbitrary residual sequences. We reveal the key role of the graph in maintaining a well-conditioned shape and in shortening the memory needed to track distributional drift. Experiments on synthetic and real-world graph time series show reductions of up to $45\%$ in per-dimension volume relative to graph-agnostic baselines, at comparable empirical coverage.

---


### 180. [Certified Directional Re-Screening for Real-Time Planning With Learned World Models](https://arxiv.org/abs/2612.36767)

**<font color=#1a73e8>作者：</font>** Gen Zhang, Yingying Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Sampling-based model predictive control with a learned world model scores a library of candidate action sequences, keeps a few survivors, and may receive several state updates before the next cycle. Re-scoring only the survivors can miss a better pruned candidate; re-scoring the whole library repeats most of the work. We ask when a pruned candidate can be discarded without changing the decision. We first show that norm-based triggers are ill-suited to this task: near a safety boundary, an isotropic trigger that never misses a switch fires with probability tending to one as the dimension grows, even when scaled by the gradient norm. We then propose certified directional re-screening. Each trajectory cost is split into a smooth part and monotone, possibly discontinuous, barrier terms, and trajectory sensitivities computed once per cycle give lower bounds after the update. A deterministic certificate based on layerwise curvature bounds of tanh networks returns the full re-scoring decision; a split-conformal variant does so with probability at least 1-alpha and remains effective for the deeper and higher-dimensional models we test, including a latent world model with learned cost and clearance heads. On five benchmarks with state or latent dimension up to 16, the conformal certificate re-evaluates 1.5-17.4% of the pruned candidates without missing a switch and needs 1.9-14.8 times fewer rollouts than its isotropic counterpart. End-to-end CPU latency falls by up to 2.5 times; in closed loop on the unicycle, decisions match full re-planning and, after a per-cycle preparation, each update is answered about three times faster.

---


### 181. [Navigate on the Fly: Efficient Graph-Based Visual Navigation in Complex Scenes from Monocular Video Without a Map](https://arxiv.org/abs/2612.36778)

**<font color=#1a73e8>作者：</font>** Mihai Pîrvu, Sebastian Mocanu, Marius Leordeanu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present a low-cost, graph-based, vision-only navigation method for complex real-world environments, requiring neither GPS, maps, nor 3D reconstruction. Nodes are keyframes (1-2 fps in recorded videos), while edges encode relative 3D pose changes (translation and rotation), estimated by a fast, accurate neuro-analytical method based on image-based visual servoing (IBVS) that combines keypoint matching with modern monocular depth estimation. Once the graph is constructed in as little as linear time in the number of nodes, navigation from any novel viewpoint to a target node proceeds in two fast steps, resulting in previously unseen but better 3D trajectories that optimally connect existing nodes: 1) matching the initial view to its closest node using image embeddings and estimating the required 3D motion via IBVS; 2) finding the shortest graph path to the target (e.g., using Dijkstra's algorithm) and following the precomputed edge motions until the target is visible. Deviations are adjusted on the fly using the same efficient IBVS-based approach.
We evaluate our method on four novel drone flights through highly complex, labyrinthine environments, comparing it against classical appearance-only epipolar methods and modern 3D reconstruction and SLAM approaches. Our method achieves good path optimality at substantially lower computational and memory costs, while maintaining a high level of safety (lower estimated collision rates).

---


### 182. [MCNN-QMTE: Multi-Scale Convolutional Neural Network via Quantum Multi-Depth](https://arxiv.org/abs/2612.36780)

**<font color=#1a73e8>作者：</font>** Dongmei Wei, Hanxiu Xu, Xuezheng Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> With the rapid development of deep learning in computer vision, image classification puts forward higher demands on feature extraction from models. Convolutional Neural Networks (CNNs) struggle to effectively capture the hierarchical structural information in image data due to their fixed kernel sizes and limited receptive fields. Moreover, existing quantum CNNs still face challenges with noise accumulation and training difficulties when deployed on Noisy Intermediate-Scale Quantum (NISQ) devices. Therefore, we propose a Multi-Scale Convolutional Neural Network via Quantum Multi-Depth Tree-Structured Encoding (MCNN-QMTE). The QMTE is designed by constructing binary trees of various depths in parallel, which significantly improves the ability for this model to capture nonlinear features and cross-scale relational information in images. Meanwhile, the MCNN is introduced to remarkably develop the ability of this model to represent spatial features in images. Furthermore, the quantum circuit requires only four qubits, making it highly suitable for NISQ devices. Experimental results show that MCNN-QMTE achieves the validation accuracies of 99.51%, 94.36%, and 87.73%, significantly outperforming prevalent models. This paper presents a practical framework for implementing a hybrid quantum-classical model in NISQ environment for visual tasks.

---


### 183. [Knowledge Graph-Guided Distillation for Modality-Incomplete RGB-Event Pedestrian Attribute Recognition](https://arxiv.org/abs/2612.36812)

**<font color=#1a73e8>作者：</font>** Xiao Wang, Jiarui Xu, Shiao Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> RGB images capture color and texture, while event cameras record motion-induced changes in brightness. These complementary cues help identify pedestrian attributes, but existing fusion methods typically require both modalities at inference. We study pedestrian attribute recognition when only one frame is available. In the Event-only setting, every sample provides an event frame. In the missing-modality setting, each sample provides either an RGB frame or an event frame. We propose a knowledge graph-guided distillation method that transfers attribute information from paired observations to a single-branch student. The graph links each attribute to visual examples of pedestrians exhibiting it. During training, a teacher fuses paired RGB and event frames and retrieves similar examples from the graph for each attribute. Given only the available frame, the student learns to match the teacher's fused features, attribute-specific retrieval results, and attribute prediction scores. At inference, the student runs independently and requires about half as many floating-point operations as the teacher. On EventPAR, it achieves instance F1 scores of 88.90% with Event-only input and 89.29% with missing modalities, outperforming all 15 publicly available baselines in both settings. On DukeMTMC-VID-Attribute with simulated events, our method ranks first with an equally weighted mean instance F1 of 74.82% across the two settings. The source code and pretrained models will be released on this https URL.

---


### 184. [WhereMoves: Informative and Efficient Point Trajectory WAMs by Anticipating Where Motion Will Occur](https://arxiv.org/abs/2612.36837)

**<font color=#1a73e8>作者：</font>** Om Khangaonkar, Ahmadreza Moradipari, Kyungtae Han 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World-action models (WAMs) are only useful for robots if they anticipate informative changes in the scene. Point trajectory WAMs offer an alternative to video generation by forecasting motion without predicting appearance. However, we observe that their heuristic pixel selection wastes compute when generating static or redundant trajectories and conditions policies on irrelevant motion. We introduce WhereMoves to learn where future motion will occur before predicting how it will unfold. We formulate this as jointly localizing pixels representing distinct and informative future motions and grouping pixels with redundant future motion. We combine these subtasks by generating trajectories for the small set of localized pixels and then propagating those trajectories to other pixels within each motion group. This decouples the number of generated trajectories from the number supplied to the policy, speeding up the WAM in addition to improving rollouts. Simply selecting and grouping pixels with WhereMoves improves task success rate over heuristic baselines, while reducing WAM FLOPs by over 6x from generating 64x less trajectories. Our findings suggest learning where future motion occurs can enable more informative and efficient point trajectory WAMs.

---


### 185. [CAPT: Cross-modal Anchored Prompt Tuning for Universal Cross-Domain Retrieval](https://arxiv.org/abs/2612.36840)

**<font color=#1a73e8>作者：</font>** Chanmin Park, Minyoung Kang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Universal Cross-Domain Retrieval (UCDR) aims to retrieve relevant images from unseen domains and categories, requiring generalization under both domain and semantic shifts. Recent methods improve UCDR by learning or simulating source-domain prompt components, but such source-based adaptation may still entangle class semantics with domain-specific visual cues. We instead propose CAPT (Cross-modal Anchored Prompt Tuning), a parameter-efficient framework that adapts a fully frozen CLIP backbone without domain-specific prompts or backbone fine-tuning. The key module, DSIP (Deep Self-Instance Prompting), reads out layer-wise instance-specific visual prompts from CLIP's frozen text-class anchors, constraining per-image adaptation to convex combinations of those anchors rather than to free visual features or source prompts. For cross-domain feature alignment, PACE (Per-sample Alignment via Cross-domain Gap Estimation) routes each sample between contrastive alignment and prototype anchoring using a residual domain gap, measured by the similarity difference between same-domain and cross-domain class prototypes. Routing on this gap removes the hand-tuned loss weight between the two objectives and chiefly protects UdCDR retrieval. Across DomainNet, Sketchy, and TU-Berlin, CAPT sets a new state of the art on the Unseen and Mixed protocols with only 1.35M trainable parameters. Code is available at this https URL.

---


### 186. [Taming TRELLIS.2: Topology-Aware Online Post-Training for 3D Mesh Generation](https://arxiv.org/abs/2612.36843)

**<font color=#1a73e8>作者：</font>** Zheng Xia, Manyi Li, Zichen Zhong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Directly generating 3D assets is essential for scalable 3D content creation. Recent latent flow-based 3D generative models, such as TRELLIS.2, achieve impressive generation quality and efficiency by employing expressive 3D representations that support arbitrary topology. This flexibility can introduce non-manifold structures when regular topology is desired. We propose TopoFT, a topology-aware fine-tuning method for online post-training of pretrained 3D generators that improves topological regularity without modifying the underlying O-Voxel representation or restricting its support for arbitrary topology. Our diagnostic analysis identifies Stage-2 shape-SLat generation as a major source of topology irregularity. Since topology is evaluated globally while individual irregularities are spatially localized, TopoFT decomposes each mesh-level group-relative advantage into additive token attributions that sum to the mesh-level advantage. An anchored dual-branch objective then reinforces favorable local trajectories while stably suppressing unfavorable ones. Across four unseen benchmarks, TopoFT consistently reduces non-manifold edges, non-manifold vertices, and boundary edges without systematic degradation in geometric fidelity. These improvements translate into substantial downstream benefits: the target-reaching rate under aggressive QEM simplification increases from 52.7-91.0% to 95.8-99.4%, while the open-wall ratio in downstream slicing decreases from 15.7-22.9% to 8.0-14.5%.

---


### 187. [Erase Where It Matters: Spatially Targeted Concept Unlearning](https://arxiv.org/abs/2612.36844)

**<font color=#1a73e8>作者：</font>** Mateusz Zbrocki, Maciej Zięba, Przemysław Spurek  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Flow-based text-to-image models can generate highly realistic images, including legally protected content such as trademarks. Existing concept-erasure methods can remove unwanted concepts, but their modifications can also affect unrelated image content. This is particularly important for tasks such as brand removal, which requires removing brand-specific features while preserving the rest of the image. To address this, we introduce EWiM (Erase Where It Matters), a spatially targeted concept-unlearning method that uses spatial masks to balance concept erasure and preservation during training. Our approach encourages the removal of the target concept within the masked region while preserving the original model's predictions outside it. It further incorporates targeted attention suppression and object-region regularization to minimize unintended changes. On the UNBRANDING benchmark, our method achieves the highest unbranding score among reported methods and improves over a same-pipeline unmasked baseline. These results show that spatially targeted unlearning improves the trade-off between erasure and preservation, and additional experiments on nudity and celebrity erasure suggest that it extends to other spatially localized concepts.

---


### 188. [R2Loc: Raster-and-Ray Geometry for Feed-Forward UAV-to-Map Localization](https://arxiv.org/abs/2612.36846)

**<font color=#1a73e8>作者：</font>** Yibin Ye, Xichao Teng, Shuo Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Absolute visual localization enables UAVs to estimate their global pose in GNSS-denied environments. A common setting is to localize an onboard UAV image against a georeferenced map, such as a digital orthophoto map (DOM) or satellite map. Existing approaches typically rely on image retrieval, feature matching, and geometric pose estimation, requiring multiple processing stages. Feed-forward pose regression offers a more direct alternative, but existing models are primarily designed for perspective-to-perspective settings and do not explicitly model the asymmetric geometry of UAV-to-map localization. We present R2Loc, a Raster-and-Ray framework tailored to this asymmetry. R2Loc encodes reference-map tokens using local metric raster coordinates and UAV-image tokens using camera rays derived from known intrinsics. Lightweight visual-conditioned gates adaptively integrate these complementary geometric representations with visual features to directly regress metric horizontal position and full 3D orientation, without requiring additional 3D scene geometry at inference. To improve robustness to uncertain pose priors, we further introduce Pose-Prior Uncertainty-Aware Pair Construction, which diversifies training pairs across candidate-map extents and footprint overlaps. Experiments across six datasets demonstrate competitive localization accuracy, robustness to uncertain pose priors, and promising zero-shot generalization. In the comparative evaluation, R2Loc achieves a 2.7x inference speedup over RoMa v2-based localization. Code will be released at this https URL.

---


### 189. [Information-Condensed EEG Representations for Open-World Auditory Attention Decoding](https://arxiv.org/abs/2612.36856)

**<font color=#1a73e8>作者：</font>** Xue Yuan, Haoran Duan, Haijie Shang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Auditory attention decoding (AAD) from electroencephalography (EEG) remains challenging in open-world scenarios. The inherently low signal-to-noise ratio (SNR) of EEG signals, together with unpredictable distribution shifts induced by variations in acoustic conditions and subjects, severely degrades decoding performance in cross-trial and cross-subject settings. To address this challenge, we propose BottleFlow, a robust AAD framework built upon information condensation, designed to learn generalizable EEG representations by refining representation and enabling distribution-adaptive transformations. First, BottleFlow introduces a spatiotemporal bottleneck to suppress noise and obtain compact task-relevant representations. Second, BottleFlow further incorporates a feature-driven dynamic routing mechanism, which adaptively selects transformation paths according to the latent distributional characteristics of the input features, thereby improving the model's robustness to unknown distribution shifts. Experiments on a self-collected dataset (N = 31) and the public KUL dataset (N = 16) showed that BottleFlow achieved the highest accuracy across both datasets and evaluation settings, with particularly notable gains in the more challenging cross-subject setting, outperforming the previous state-of-the-art method by up to 5.69%. It also maintained superior performance on higher-noise EEG, demonstrating robustness to signal noise and non-stationary distribution shifts. These results highlight the robustness and generalizability of BottleFlow for EEG-based AAD under non-stationary signal variability, benefiting the development of practical neuro-steered hearing systems.

---


### 190. [ReCASE: Cross-Embodiment Evaluation of Robot Execution Quality](https://arxiv.org/abs/2612.36861)

**<font color=#1a73e8>作者：</font>** Weiling Chen, Siyu Liao, Yinhua Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Execution quality in robot manipulation is still judged against task-specific rubrics, so the resulting scores are neither comparable across platforms nor reusable on new tasks. In this paper, we show that a single reference behavior video can instead anchor one common quality scale across embodiments. The reference can be a human demonstration or a well-executed robot rollout. Quality is then the similarity between a robot execution and this reference. At deployment, applying this evaluator to a new task needs no per-task criteria or judge tuning and no platform-specific instrumentation. We propose the Reference-anchored Cross-embodiment Action Similarity Evaluator (ReCASE). ReCASE computes this similarity to be insensitive to viewpoint and appearance, to unsynchronized timing, and to kinematic differences. ReCASE instantiates these insensitivities with interaction-centric hand-object features, differentiable stage-level alignment, and a language-conditioned shared human-robot space, and then aggregates multiple views into one score. On a curated RH20T subset covering 104 tasks and three robot configurations, ReCASE reaches PLCC 0.6890 and SRCC 0.7092 against operator ratings, with a mean absolute error of 1.9260 on the 0 to 9 scale. Under brightness, noise, JPEG, and speed perturbations, mean absolute score changes stay below 0.37 points on the 0 to 9 scale. Code will be released after the peer review process.

---


### 191. [A Quantitative Strategic Logic for Reasoning about Bias in Probabilistic Multiagent Systems](https://arxiv.org/abs/2612.36864)

**<font color=#1a73e8>作者：</font>** Chunyan Mu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As AI and multiagent systems (MASs) increasingly influence consequential decisions such as lending, hiring, and healthcare, it is important to understand not only whether bias exists, but how much bias arises and which agents can cause or prevent it. We propose a quantitative framework for reasoning about bias in MASs under strategic and probabilistic behaviour. Building on concurrent stochastic games, we introduce bias-aware stochastic MASs and define a family of degree-of-bias measures: the disparity that a fixed strategy profile induces between states differing only in bias-sensitive attributes, the largest disparity a coalition can induce between the probabilities it can guarantee, the smallest worst-case disparity a coalition can guarantee against the other agents, and variants of the latter two for coalitions restricted to a finite set of admissible strategies. We then introduce qBATL, a quantitative strategic temporal logic with modalities for strategic probability and for these degree-of-bias measures. We show that qBATL model checking is decidable via a reduction to the first-order theory of the reals and is in ExpTime, exploiting that temporal operators in qBATL apply only to propositional conditions. For coalitions restricted to finitely many admissible strategies, the degree-of-bias operators are in PTime, NP or coNP, whereas even on turn-based models the probabilistic operator is at least as hard as solving simple stochastic games.

---


### 192. [MMPS-TTA: Test-Time Adaptation for Multimodal Polyp Segmentation](https://arxiv.org/abs/2612.36867)

**<font color=#1a73e8>作者：</font>** Zhengyi Liu, Junnan Zhou, Zhiqiu Yu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal polyp segmentation models that integrate visual features with the structured lesion attributes often suffer from performance degradation under domain shifts and missing texts, which commonly occur in real-world clinical scenarios. To address these challenges, we propose a novel test-time adaptation framework for multimodal polyp segmentation, named MMPS-TTA, which jointly handles visual domain shifts and textual modality absence during this http URL to MMPS-TTA is the domain catalyst strategy, which identifies and selectively modulates distribution-shift-sensitive points in shallow-layer features, allowing the adaptation effects to progressively propagate to deeper layers and reduce discrepancies between target-domain representations and source-domain this http URL address missing textual information, MMPS-TTA further introduces a semantic agent reconstruction strategy, which recovers the structured lesion attributes from an attribute vault through the cross-modal interaction learned by the source multimodal model, enabling robust segmentation when textual guidance is unavailable. Extensive experiments on multimodal polyp segmentation benchmarks demonstrate that MMPS-TTA achieves superior performance under domain-shift and modality-missing scenarios. Additional generalization experiments further validate the effectiveness of the proposed framework across diverse adaptation settings.

---


### 193. [Conformal Inference on the Number of Changepoints with Corrupted Observations](https://arxiv.org/abs/2612.36880)

**<font color=#1a73e8>作者：</font>** Seunghun Yu, Meiyi Zhu, Joonhyuk Kang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Detecting changes in the statistical behavior of a system is a core problem in monitoring, where the number of changes is often unknown. The Conformal LOwer bound on Changepoint Count (CLOCC) scheme returns a lower bound on this number with a finite-sample, distribution-free guarantee. Real sequences, however, frequently contain outliers that replace a random fraction of the samples. While the guarantee of CLOCC is preserved under corruption, the bound can fall below the true number of changepoints, since corruption weakens the evidence needed to rule out smaller counts. This paper proposes weighted CLOCC (W-CLOCC), which downweights observations with high classifier uncertainty and is proved to retain the guarantee of CLOCC. Since the fraction of corrupted samples is typically unknown, meta-learning W-CLOCC (MW-CLOCC) further fine-tunes the uncertainty model so that no knowledge of this fraction is needed. Experiments on CIFAR-100 show that both methods substantially increase the probability that the bound equals the true number of changepoints when many samples are corrupted, while maintaining the target coverage.

---


### 194. [Temporal stability limits of AI-based pathology: A longitudinal stress test of Gleason grading models](https://arxiv.org/abs/2612.36881)

**<font color=#1a73e8>作者：</font>** Xiaoyi Ji, Anders Blilie, Nita Mulliqi 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While batch effects in different dimensions in digital pathology AI have been studied, temporal robustness, which is the ability of models to maintain stable performance as data characteristics change over time, remains largely unexplored. We investigated this issue through a controlled longitudinal stress test: a fixed set of 119 prostate core needle biopsy slides was repeatedly scanned on a Hamamatsu NanoZoomer S60 scanner every 14 days for one year, alongside a color calibration slide to assess color quality assurance across histopathology stains. We evaluated foundation model (FM) encoders and diagnostic models trained on ~60,000 WSIs either end-to-end or relying on FMs. FMs encoded strong temporal signatures in their representations; task-specific training partially reduced this encoding, while end-to-end training nearly eliminated it. The degree of temporal encoding varied across encoders and corresponded only partially to downstream performance stability, demonstrating that prediction-level monitoring alone may not detect underlying representational vulnerabilities. Neither including target-domain data nor adding training data beyond a minimal threshold reliably mitigated temporal sensitivity. Scanner color reproducibility fluctuated over the study period, with a distinct shift after a scanner maintenance event, indicating a potential source of non-biological, time-related signatures. This study reveals that FM encoders inherently preserve time-related signatures, highlighting the need for representation-level quality assurance to ensure robust AI-assisted diagnostics over time.

---


### 195. [Separating Online and Private Learnability Using Random Graphs](https://arxiv.org/abs/2612.36889)

**<font color=#1a73e8>作者：</font>** Shay Moran, Alexander Shlimovich, Chao Yan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We resolve three open problems in differentially private PAC learning. First, we construct a total multiclass concept class with an unbounded label space and Littlestone dimension two that is not approximately privately PAC learnable. In contrast, every total multiclass class of Littlestone dimension at most one is approximately privately PAC learnable, even with no bound on the label space. Second, we construct a partial binary concept class of Littlestone dimension one that is not approximately privately PAC learnable, whereas every such class of dimension zero is. These two results show that the equivalence between online and private learnability for total binary classes does not extend to either setting, resolving two questions left open by Fioravanti et al. (2024). Finally, we answer a question of Hanneke et al. (2025) by showing that finite $k$-Littlestone and $k$-monotone dimensions do not together suffice for private $k$-list learning.
All three separations follow from a direct construction based on cliques in random graphs. We developed this construction to give a simpler proof of a theorem of Alon, Hanneke, Holzman, and Moran (2021): a partial binary class of VC dimension one can have no total disambiguation of finite VC dimension. Our construction achieves this with Littlestone dimension one as well.

---


### 196. [Counterfactual Identification under Markov Equivalence](https://arxiv.org/abs/2612.36892)

**<font color=#1a73e8>作者：</font>** Min Woo Park, Sanghack Lee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Counterfactual identification asks whether the answer to a counterfactual query---a ``what if'' question about a hypothetical scenario---is uniquely determined by the available data and causal assumptions. Existing work provides complete counterfactual identification algorithms when the true causal diagram is known. However, observational causal discovery in the presence of latent confounding may provide only a Markov equivalence class (MEC) of the causal diagram, represented by a partial ancestral graph (PAG). In this paper, we introduce a sound and complete algorithm for identifying joint counterfactual queries from a PAG and a positive observational distribution in the absence of selection variables. We further extend our results to joint counterfactual queries conditioned on factual evidence.

---


### 197. [AvatarSR: One-Step DiT for Real-Time Real-World Video Super-Resolution of Audio-Driven Talking Heads](https://arxiv.org/abs/2612.36901)

**<font color=#1a73e8>作者：</font>** Lang Tian, Yingping Cui  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recently, significant progress has been made in video super-resolution (VSR) based on Diffusion Transformer (DiT) architectures. In audio-driven "talking-head" videos, the precise reconstruction of fine facial structures is crucial; however, conventional video super-resolution methods often leave the mouth and teeth regions appearing blurry. In this paper, we introduce AvatarSR, a streaming video restoration framework based on a single-step diffusion model. It enhances video resolution while maintaining the stability of the teeth region, without introducing artifacts or degradation. This approach effectively restores blurred lip and teeth details without the need for face detection, facial cropping, or image compositing. The training process consists of two stages: "latent trajectory learning" followed by "pixel-space refinement." Extensive experiments demonstrate that AvatarSR achieves state-of-the-art performance on both synthetic datasets and real-world benchmarks, while offering superior inference efficiency compared to specialized face-restoration models.

---


### 198. [Evaluating Any-to-Any Instruction Following with Omni-modal Instruction](https://arxiv.org/abs/2612.36905)

**<font color=#1a73e8>作者：</font>** Joonki Min, Hyungwook Choi, Jinbae Im 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Any-to-any models are expected to follow user instructions and respond in multiple modalities. In this setting, instruction following is not limited to satisfying content or format constraints, but also requires understanding how the instruction is conveyed. To extensively assess this capability of any-to-any systems, we introduce a novel benchmark, OMNI-INSTRUCT, which evaluates instruction following in any-to-any models with various context, instruction and output modalities across text, image, and audio. Using our proposed framework, we extensively evaluate recent any-to-any models, decoupling the output-modality routing from instruction compliance. From our study, we discover that 1) routing failure is the dominant factor for most apparent performance drops, 2) even when correctly routed, models show distinct compliance failure patterns, and 3) models remain vulnerable to omnimodal instructions, struggling to understand and follow requests conveyed through images or speech.

---


### 199. [Collusion-Resistant Distributed Image Encryption for Mobile Edge Computing via Chaotic Proactive Secret Sharing](https://arxiv.org/abs/2612.36917)

**<font color=#1a73e8>作者：</font>** Xuan Huang, Houming Qiu, Ning Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Distributed image encryption is increasingly important in mobile edge computing (MEC), where sensitive visual data are processed and stored across mobile devices and edge nodes with heterogeneous trust, intermittent connectivity, and diverse resource constraints. These characteristics make centralized key storage vulnerable to single-point compromise and complicate threshold key recovery when nodes become unavailable or are compromised at different times. However, existing chaos-based image ciphers mainly emphasize statistical ciphertext properties, which are insufficient to protect the encryption key in such distributed settings. Meanwhile, threshold key-management schemes seldom address collusion, forged responses, and cross-epoch share accumulation within a unified design, leaving deployments vulnerable to undetected incorrect-key reconstruction and eventual key compromise. To address these challenges, this paper proposes a distributed image-encryption framework that integrates a two-dimensional Salomon-based chaotic map, 2D-SALCRE, with verifiable and proactive threshold key management. The encryption key is split into four components and shared over a prime field using Shamir sharing. Pedersen commitments enable noninteractive share verification, node-specific chaotic masks protect stored shares, and zero-constant-term renewal preserves the secret while preventing cross-epoch share accumulation. The recovered key drives a three-stage cipher of pixel permutation, XOR with high-low nibble exchange, and bidirectional diffusion. We formalize three security guarantees through games and reductions and derive computation, communication, and storage costs analytically.

---


### 200. [CoRe-WAM: Condition-Aligned Distillation and Recurrent Action Refinement for Efficient World-Action Models](https://arxiv.org/abs/2612.36925)

**<font color=#1a73e8>作者：</font>** Feiyang Fu, Jianrong Zhang, Hehe Fan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World-Action Models (WAMs) integrate world prediction with action generation, but iterative sampling increases inference latency during closed-loop control. In this paper, we focus on the sequential formulation, which first predicts future videos and then generates actions conditioned on them, rather than jointly sampling both modalities. Distribution Matching Distillation (DMD) offers a way to accelerate both stages by training few-step generators with distribution-level supervision. However, a direct branch-wise DMD adaptation that retains ground-truth video conditioning for action matching introduces a mismatch with the student-generated futures used at inference. Moreover, video distribution matching alone provides no explicit action-level feedback for updating the predicted futures. To address these issues, we propose CoRe-WAM, a framework that combines Condition-Aligned Distribution Matching Distillation (CA-DMD) with Recurrent Action Refinement (RAR). CA-DMD shares the same student-generated future across the action sampler and both the teacher and fake action score models. A vector-Jacobian product (VJP) further propagates the action distribution-matching gradient through the action sampler to the video generator, incorporating downstream action feedback alongside video distribution matching. During inference, RAR constructs a proposal from the final action latent of the preceding chunk and refines the noise-perturbed proposal under the current video prediction. Experiments on RoboTwin 2.0, LIBERO, and LIBERO-Plus demonstrate competitive manipulation performance with significantly reduced inference latency. On RoboTwin 2.0, our method reduces the mean inference latency per recurrent chunk from 5443.70 ms for the original LingBot-VA teacher to 281.38 ms on an NVIDIA PRO 6000 GPU, yielding a $19.35\times$ speedup. Code: this https URL

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
