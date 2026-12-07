# 📦 其他研究 | 2026年12月07日

> 本类共 **323** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**301-323**（第 7/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-323**

---

### 301. [Path Grammars: Separating Surface Order from Structure in Incremental Syntax](https://arxiv.org/abs/2612.06231)

**<font color=#1a73e8>作者：</font>** Aarne Talman, Stergios Chatzikyriakidis  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Human sentence processing is incremental, but phrase-structure grammars are usually given a semantics in which the order of rule applications plays no role. In this paper we introduce Path Grammars, a family of rewriting systems in which derivations follow a stack-controlled path traversing a phrase-structure tree from left to right. At each branching node, one child expands immediately while its right sister waits on a control stack, emitting words in surface order and maintaining a connected partial tree throughout. We prove that basic Path Grammars derive exactly the unlabelled derivation trees of context-free grammars. Extending the item structure with slashed categories (carrying filler terms) and LINK structures inspired by Dynamic Syntax enriches the assigned syntactic structures while preserving context-freeness and cubic-time recognition. Letting a slashed category carry a stack of pending fillers makes the formalism mildly context-sensitive: its languages are linear indexed languages, recognisable in polynomial time, and it generates cross-serial dependencies, as in Swiss German, with every argument placed in its canonical position. The crossing arises from the interaction between the filler stack and the control stack. The correspondence theorems, the incrementality results, the linear indexed upper bound and the cross-serial example are mechanised in the Rocq proof assistant.

---


### 302. [CADRoom3D: One Image, Shared Geometry, Structured Rooms](https://arxiv.org/abs/2612.06233)

**<font color=#1a73e8>作者：</font>** Can Gümeli, Weihang Li, Luca Collorone 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> CADRoom3D recovers CAD objects and room structure from a single image in a feed-forward manner. The result is a compact 3D representation of the scene in the image. Using shared scene-wide geometric features, CADRoom3D performs object-normalized pose regression and produces CAD retrieval embeddings and plane sets. Lightweight heads sit on top of a feed-forward geometry transformer that serves as the image-level backbone. To exploit retrieved shape information while accommodating imperfect matches, we combine CAD-free and CAD-conditioned pose hypotheses at little additional cost. On ScanNet, CADRoom3D improves the state of the art from 21.0% to 35.4% in retrieval-aware alignment accuracy and from 50.5% to 69.6% in camera-frustum plane AP. Our CAD alignment generalizes zero-shot, and our pose regression heads outperform state-of-the-art CAD-free and CAD-conditioned pose estimators. CADRoom3D is fast, running in 63 ms (excluding segmentation) for an image containing 8 objects.

---


### 303. [Fewer Guesses, Expensive Guesses: The Practical Impact of Grover's Algorithm on Password Cracking](https://arxiv.org/abs/2612.06234)

**<font color=#1a73e8>作者：</font>** Cillian Vickers-Hayes, Hannah McAleese, Hazel Murray  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Grover's algorithm is widely regarded as a significant threat to password security because it reduces the complexity of unstructured searches from O(N) to O(sqrt(N)), but does this reduction translate directly into faster password-cracking times? Using Grover's algorithm for password guessing requires the implementation and repeated execution of the password-verification function as a reversible, fault-tolerant quantum circuit. This paper analyses the computational and hardware costs that are often overlooked when evaluating the impact Grover's algorithm has on password security. We review published resource estimates for SHA-256 and related primitives, showing that, due to differences in circuit scope, the reporting of gate and depth metrics, and varying optimisation assumptions, direct comparison is not possible. This paper presents a fault-tolerant resource model used to cost each Grover iteration in physical qubits and wall-clock attack time. Under the hardware assumptions and circuit implementations considered, the earliest crossover at which a Grover-based attack outperforms a single classical GPU occurs at a uniform search-space size of 59.5 bits. For a uniform search space of 2^20 candidates, the expected classical brute-force search time on a single GPU is between 8.7 x 10^5 and 5.6 x 10^7 times shorter than the modelled full-depth Grover runtimes. Applying our model to published query estimates for non-uniform password distributions does not overturn the classical runtime advantage in the scenarios considered. These findings demonstrate that Grover's theoretical reduction in search complexity does not necessarily translate into a practical advantage for password cracking, particularly at search-space sizes relevant to human-chosen passwords.

---


### 304. [Multi-View Representation Learning for Regional Opportunity Spaces and Industrial Path Development](https://arxiv.org/abs/2612.06239)

**<font color=#1a73e8>作者：</font>** Philipp Stark, Alexandros Sopasakis, Ola Hall 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Regional opportunities for industrial development arise when local conditions favor particular economic activities. These conditions depend in part on a region's existing industry profile and on the economic relationships among its activities. Heterogeneous data sources on mobility, production, and firm ownership provide complementary evidence about this underlying industrial structure. We therefore develop a multi-view representation-learning framework for industries that integrates these different sources into a shared latent representation. By using graph diffusion, the framework captures both direct and indirect connections between industries. Applied to Swedish industries over three decades and three classification versions, the learned representation places industries from different classification periods within a common latent space. To evaluate this operationalization of opportunity, we construct an opportunity-density measure by combining latent similarity with local industry size. Higher opportunity density is consistently associated with industry entry and startup formation and with lower industry exit. Across classification periods, a one-standard-deviation increase in opportunity density is associated with 5.3-6.2 percentage-point higher industry-entry probabilities (117-136% of baseline rates), 8.9-13.7 percentage-point lower industry-exit probabilities (145-208%), and 1.1-1.7 percentage-point higher startup-formation probabilities (131-187%). Opportunity density remains associated with these outcomes in 41 of 42 models after accounting for information contained in the individual data sources. Our machine-learning framework shows how heterogeneous data can be integrated into a common latent structure and used to operationalize regional opportunity spaces, providing a new approach to studying industrial path development.

---


### 305. [Dr. SAM3: Towards Generalizable Text-Prompted 3D Medical Segmentation](https://arxiv.org/abs/2612.06248)

**<font color=#1a73e8>作者：</font>** Sangwoo Youn, Xiaoke Huang, Joonhyuk Seo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-prompted medical segmentation offers a simple interface: name a target and obtain its mask. However, even strong benchmark accuracy does not guarantee transfer: existing models, including medical adaptations of SAM3, degrade on external datasets or when computed tomography (CT) scans are preprocessed differently. We introduce Dr. SAM3, which adapts SAM3 to medical volumes by changing only its training and inference, not its architecture: training is rebalanced toward under-represented modalities and rare targets, and the model segments each slice independently or adds mask propagation between slices. On MedSegFM, the public five-modality benchmark used for training, the slice-wise model leads the evaluated models using public medical training data, with 77.8 mean semantic Dice and 40.5 mean instance F1. Without further fine-tuning, it attains the highest Dice among all evaluated text-prompted models on external CT and magnetic resonance datasets, and it segments organs in positron emission tomography, where training provides labels only for lesions, far more accurately than every baseline. Its accuracy changes by only 2.1 Dice points across three CT intensity conversions, whereas baselines adapted on the same data lose up to 37.0.

---


### 306. [GlimpseBC: Learning Saccadic Visual Policies from Global View Demonstrations](https://arxiv.org/abs/2612.06251)

**<font color=#1a73e8>作者：</font>** Ijay Narang, Jia Deng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual policies often process entire camera frames at every step, despite only small regions being relevant to control. In this paper, we study behavioral cloning subject to a hard pixel constraint. We introduce GlimpseBC, a simple learning algorithm in which a model jointly learns where to look and what to do from offline global view trajectories. Our model uses a differentiable crop to learn where to look from full-frame trajectories during training and a hard crop during inference, ensuring that it cannot access full-frame observations. On RoboMimic and Push-T, our models are competitive with full-frame policies (with comparable architecture) while reducing the computational cost in both training and inference. We additionally use the LIBERO-Spatial benchmark to study where narrow glimpses struggle. Code is available at this https URL.

---


### 307. [Rethinking Text Simplification Evaluation as Preference Learning](https://arxiv.org/abs/2612.06254)

**<font color=#1a73e8>作者：</font>** Michele Papucci, Felice Dell'Orletta, Giulia Venturi  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Learned evaluation metrics have recently become a promising direction for Text Simplification, yet they formulate evaluation as the prediction of absolute targets, such as human quality ratings, reading levels, or edit quality. We instead formulate simplification evaluation as a preference learning problem and introduce the SIMPLE Score (SImplicity Metric via Preference LEarning), a reference-free learned metric that jointly predicts an interpretable quality score and its uncertainty. Experiments across multiple evaluation benchmarks show that SIMPLE consistently outperforms previous metrics, achieving the strongest agreement with human judgments, better capturing human perceptions of simplicity, and generalizing to outof-domain scenarios.

---


### 308. [Cluster-Robust Information Fusion for RGB-D Gaussian Splatting SLAM in Degenerate Scenes](https://arxiv.org/abs/2612.06255)

**<font color=#1a73e8>作者：</font>** Gaia Borghi, João Carlos Virgolino Soares, Claudio Semini  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite its ability to generate photorealistic scene reconstructions, 3D Gaussian Splatting (3DGS) SLAM still faces challenges in reliable camera tracking in scenes with limited texture or poor geometric structure. Recent approaches address degeneracies through Hessian analysis and additional constraints. However, the Hessian reflects how strongly measurements constrain the solution, not necessarily how reliable those constraints are, and may become overconfident when residuals share common errors. We propose CR-GS SLAM, a joint tracker that estimates the camera pose through a Gauss-Newton optimization over robust G-ICP residuals, a map-to-frame photometric term, and a constant-velocity motion prior. Instead of trusting each term's Hessian, we correct its information using a cluster-robust sandwich estimator over image tiles, reducing confidence along directions affected by correlated residuals. Errors shared by the whole frame, which may escape tile statistics, are addressed through innovation tests between the registration estimates and the motion prior. As a result, each source of information contributes constraints according to its estimated directional reliability. Experiments on TUM RGB-D and OpenLORIS datasets show lower ATE RMSE in structureless and self-similar environments compared with several state-of-the-art methods. On OpenLORIS corridors, our method achieves the lowest error among the evaluated methods, with up to 69% reduction compared with GS-ICP SLAM, and 21% compared with Spectral GS-SLAM. The corrected information also reduces the average normalized estimation error squared (ANEES) by approximately a factor of 2.3, while running at 27 FPS on a laptop GPU.

---


### 309. [Freedom to Group: Gaussian Object Representations for Volumetric Instance Segmentation](https://arxiv.org/abs/2612.06273)

**<font color=#1a73e8>作者：</font>** Paul Büschl, Julia Wolleb, Ezequiel de la Rosa 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recovering irregular nuclei as complete, separate objects is essential for quantitative 3D microscopy, where fragmentation distorts object counts and measured shapes. We introduce Freedom to Group, a novel volumetric instance representation framework in which learned local Gaussian elements and their object memberships directly define continuous instance fields. Given a 3D intensity volume, a network jointly refines Gaussian geometry and membership in object slots under volumetric instance-mask supervision. Elements with different positions, extents, and orientations can thus represent one irregular object. Across four nuclear test cohorts, Freedom to Group leads the evaluated methods in mean instance F1 (86.34\%) and panoptic quality (68.25\%), exceeding the strongest baseline by 2.29 and 2.34 percentage points, respectively. On held-out bone-marrow scans, it improves instance F1 from 74.67\% to 78.81\% while reducing the fraction of nuclei involved in split errors from 11.71\% to 1.79\% relative to fine-tuned CellposeDINO. Experiments with separately trained models on CT, electron microscopy, and MRI demonstrate applicability beyond nuclear microscopy. The predicted Gaussian parameters and memberships can be stored to render instance fields on different voxel grids without re-encoding the image. Freedom to Group offers a new perspective on volumetric instance segmentation: learning complex objects as groups of adaptable local shape elements with a shared identity and continuous, grid-independent instance fields.

---


### 310. [Clay4D: A Video Dataset of Whole-Body and Hand Interactions with Deforming Clay](https://arxiv.org/abs/2612.06274)

**<font color=#1a73e8>作者：</font>** Zhewen Zheng, Simon Minami, Jyun-Ting Song 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing pottery making requires tracking the potter's whole-body and hand movements alongside the changing shape of the clay. This is challenging because the hands occlude the very regions of clay being deformed, while the clay's continuous deformation makes it difficult to attach markers that remain fixed relative to the material without interfering with the shaping process. Developing and evaluating reconstruction methods therefore requires data that jointly capture body motion, detailed hand movements, and evolving clay geometry, which no existing dataset provides. To address this gap, we introduce Clay4D, a multi-view ego-exo dataset of wheel-thrown pottery, together with a markerless annotation pipeline that reconstructs the body, both hands, and clay in a shared metric frame. Clay4D contains 8 complete shaping sessions (165 sequences, 2.2 hours), recorded by 17 synchronized, calibrated exo cameras and Aria glasses, with SMPL-X body and hand annotations and time-varying clay surfaces. Our pipeline first fits SMPL-X across views and refines hand geometry through multi-view triangulation. We then leverage the reconstructed hands to guide clay reconstruction through multi-view volumetric fusion, which recovers clay occupancy across views while excluding hand-occupied regions. Finally, we aggregate occupancy across time and exploit the rotational symmetry of wheel-thrown clay to fit parametric surfaces of revolution, yielding complete and temporally consistent clay geometry. We benchmark existing monocular hand, object, and hand-object reconstruction methods on Clay4D, highlighting their limitations in reconstructing hand motion and clay deformation during shaping.

---


### 311. [HeSIV: Heterogeneous System Identification from Videos](https://arxiv.org/abs/2612.06279)

**<font color=#1a73e8>作者：</font>** Zhewen Zheng, Yuner Zhang, Chujun Tang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual system identification fits a physical model to motion observed in video, but real scenes contain spatially varying materials, while learned constitutive models are fitted with one set of weights or one code per scene or object. HeSIV instead fits one code per particle under one frozen pretrained constitutive model, through a differentiable Material Point Method, from a start screened among 32 pretrained codes, without assigning a material family to any region. We introduce HeSIV-Bench, a synthetic multiview benchmark of seven scenes with spatially varying materials, each in two variants, for 14 trajectories. One frozen model and one fitting recipe fit all 14, across five material families, to an observed Chamfer distance of 0.073-0.280 x 10^3 mm^2, below an adapted OmniPhysGS on all 14. Without any family label, the fitted fields are below MOSIV, which is given each object's family, in observed and future error on seven of the fourteen trajectories, and the per-particle fit has a lower future error than both one-code fields, the screened start and a shared fit, on 13 of 14. On PAC-NeRF, without its family annotation, HeSIV has the lowest mean Chamfer distance.

---


### 312. [RulerEdit: Quantitative Image Editing via 3D Rulers](https://arxiv.org/abs/2612.06292)

**<font color=#1a73e8>作者：</font>** Jinglin Chen, Shiyi Zhang, Zetong Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Current image editing models follow the semantics of instructions but cannot change an object by a user-specified 3D length. We attribute this to a lack of spatial intelligence: 2D editing models learn only on the image plane and cannot measure or follow lengths in 3D. We propose RulerEdit for quantitative image editing. RulerEdit first converts the editing request into a target ruler in 3D space and then renders it into depth-aware visual cues, namely a shifted scene that describes the motion and a swept surface that describes the final shape, which guide the editing model. Since a single image carries no absolute scale, the ruler length is defined relative to a reference ruler in the same image, and a user or an agent constructs the ruler by picking five points on visible surfaces, which are lifted to 3D with monocular depth. Trained only on procedurally generated Blender data, RulerEdit directly edits real photographs. We also introduce RulerBench to evaluate quantitative editing. Compared with other editing models, RulerEdit edits sizes more accurately and achieves clearly lower errors on multiple metrics.

---


### 313. [DDMD-V: Distilling Uniform Discrete Diffusion Models into a One-Step Video Generator](https://arxiv.org/abs/2612.06298)

**<font color=#1a73e8>作者：</font>** Jinbin Bai, Yuanzhi Zhu, Zheng Lu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Discrete diffusion has emerged as a competitive paradigm for visual generation, yet high-quality generation still relies on repeated refinement steps, limiting its use in low-latency interactive video generation. Compressing this process into a single forward pass is particularly challenging for video, where tens of thousands of categorical variables must jointly establish coherent spatial structure and temporal dynamics without subsequent correction. In this work, we present DDMD-V, to our knowledge the first one-step distillation framework for uniform discrete diffusion video generation. DDMD-V extends on-policy distribution matching to the uniform discrete diffusion setting, using student-induced intermediate states along the teacher's metric-dependent corruption path. To complement token-level distribution matching, we further introduce spatiotemporal adversarial regularization in the FSQ embedding space, providing a learned signal over multi-token spatial and temporal configurations. Distilled from URSA-1.7B, our student Mei generates a 49-frame $320\times512$ video comprising 33,280 discrete tokens in a single network forward pass. It achieves a VBench Total of 82.25 compared with 81.75 for the 50-step teacher, while reducing the number of function evaluations (NFEs) from 100 to one when counting the teacher's conditional and unconditional guidance branches. With BF16 inference, Mei reaches a generation throughput of more than 50 video frames per second on a single H200 GPU. These results demonstrate that a strong discrete video diffusion model can be distilled into a one-step generator with comparable performance, providing a promising path toward low-latency generative video models.

---


### 314. [Self-Reinforcing Creativity in Diffusion Generative Models](https://arxiv.org/abs/2612.06302)

**<font color=#1a73e8>作者：</font>** Maya Vishnevsky, Shelly Golan, Guy Ohayon 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Creativity is commonly understood as the production of content that is both novel and meaningful. While existing diffusion models can synthesize images that appear to generalize beyond the training data, their creative capacity remains limited. In this paper, we present a method for fine-tuning a diffusion model to generate highly creative image samples that extend beyond its initial output distribution. This is achieved by rewarding the model for generating images that are perceptually distant from its original outputs, using a distance function derived from the model itself. At the same time, we keep its distribution close to the pre-trained one through a KL penalty. Despite using no external supervision or reward functions, our model preserves the pre-trained model's image quality while producing highly novel samples. We further show that existing reinforcement-learning methods for diffusion-model post-training can fine-tune such models directly, as they optimize KL-regularized reward objectives of the same form. These off-the-shelf methods can therefore use the model's own novelty signal to amplify its creative capacity, making the process self-reinforcing. We demonstrate our method across settings ranging from a simple two-dimensional distribution and unconditional MNIST generation to a large-scale text-to-image model. Across these domains, the fine-tuned models produce outputs that depart from the typical generations of their pretrained counterparts while preserving coherent structure. The resulting models generate such outputs through standard sampling, eliminating the need for per-sample optimization or specialized inference-time steering.

---


### 315. [Divide and Accelerate: Exploiting Source-Target Asymmetry for Efficient Video Editing](https://arxiv.org/abs/2612.06310)

**<font color=#1a73e8>作者：</font>** Hao Phung, Matan Levy, Kfir Aberman 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern video editing models are typically built upon pretrained video generation models, inheriting their substantial computational demands while introducing additional overhead to process the source video. This creates a paradoxical compute regime: editing requires additional computation to process the source video, even though source tokens encode content that is given and need not be synthesized from scratch. In this work, we uncover a consistent computational asymmetry between the source and target tokens, finding that source features are more redundant than target features across both denoising steps and neighboring frames. Motivated by this observation, we introduce DnA, a training-free, role-aware acceleration framework that independently optimizes feature caching and temporal token reduction for source and target tokens under a given compute budget. Across diverse video editors, editing tasks, and acceleration methods, our approach consistently improves the quality-compute trade-off, preserving visual fidelity even at aggressive acceleration rates of up to 10x in FLOPs.

---


### 316. [Sphere Encoders for One-Step Text-to-Image Generation](https://arxiv.org/abs/2612.06311)

**<font color=#1a73e8>作者：</font>** Ruchit Rawal, Menglin Jia, Kaiyu Yue 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> One-step text-to-image generators are typically distilled or fine-tuned from pretrained multi-step diffusion models, as training them from scratch remains challenging. Sphere encoders are an emerging alternative to diffusion that natively support fast, single-step generation. We extend the sphere approach to text-to-image generation while leveraging the latent space of a standard frozen visual encoder. To achieve strong single-pass performance, we introduce a new self-compression loss that trains the one-step prediction to match the model's current few-step generation from the same starting point, resulting in single-pass images that match the quality of a more expensive multi-step pipeline. Trained from scratch, our model achieves 0.82 on GenEval in a single forward pass without guidance. Operating on dense visual latents, the model also performs zero-shot edits on images by deleting, moving, rescaling a subject's tokens, remapping tokens to follow a painted layout, or shifting their latents along attribute directions--each in one forward pass without inversion. Interpolating captions or latents on the sphere produces coherent intermediate images. With brief fine-tuning, the same model handles one-step inpainting, outpainting, spatial control, and instruction-based editing in a single forward pass.

---


### 317. [Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](https://arxiv.org/abs/2612.06312)

**<font color=#1a73e8>作者：</font>** Jerry Xiong, Ying Shen, Ismini Lourentzou  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autoregressive video diffusion has emerged as a promising approach for training expressive world models which can simulate complex interactions in dynamic environments. However, existing video diffusion models are typically highly expensive to train, which can often limit open-source research to fine-tuning of existing models or inference-time approaches with limited flexibility. In this work, we introduce WDDQ, a computationally efficient training recipe for a world model for Minecraft. In particular, we develop an autoencoder with a highly compressed latent space, a high-fidelity causal diffusion decoder, and a world model architecture combining an efficient masked predictor with a diffusion model that generates latent frames conditional on predictor outputs. Using this recipe, we train a world model that outperforms existing open-source models while training from scratch using less than 50 GPU hours. Unlike prior work, we accomplish this without distilling pretrained visual encoders, overfitting on specific scenes, or leveraging privileged information about 3D positions or geometry

---


### 318. [ScaleTok: How Should Latent Token Budgets Scale for Diffusion Transformers?](https://arxiv.org/abs/2612.06314)

**<font color=#1a73e8>作者：</font>** Yusuf Dalva, Arpit Bansal, Ashwini Pokle 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training generative vision models natively across multiple resolutions and aspect ratios is costly with standard patch-based tokenizers. The visual token count grows linearly with image area, while the cost of computing self-attention scores in a diffusion transformer (DiT) grows quadratically with token count. We introduce ScaleTok, a continuous visual tokenizer that decouples latent sequence length from the patch grid. Its Continuous Aspect-Aware Positional Embeddings (CAPE) crop a shared coordinate grid to each aspect ratio before interpolation, enabling us to compare fixed, square-root, and linear allocation while training a single tokenizer per configuration jointly across four ImageNet-1K geometries. To distinguish the capacity available inside the tokenizer from the visual budget passed to the generator, we vary the number of padded text positions while holding the class name and visual budget fixed. With a ViT-B/16 backbone, these additional positions improve reconstruction FID under fixed and square-root allocation at larger image sizes but worsen it under linear allocation, suggesting a register-like role when the visual budget is constrained. We show that the visual budget can grow with the square root of image area while retaining both reconstruction fidelity and generation quality. At 512x512 with 256 text-token positions, square-root allocation approaches linear reconstruction fidelity with half as many visual tokens and yields comparable generation FID at roughly half the estimated DiT-XL cost per denoising step.

---


### 319. [ControlEarth: Controllable Ultra-High-Resolution Image Generation for Earth Observation](https://arxiv.org/abs/2612.06315)

**<font color=#1a73e8>作者：</font>** Ziqi Ye, Zepeng Xin, Zhen Zou 等 18 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training models to interpret Earth observation (EO) imagery requires diverse images paired with reliable annotations, motivating controllable synthesis as a scalable source of supervision. Useful synthetic EO scenes require radiometric realism, accurate semantic layouts, and long-range spatial context, yet pixel-aligned control at $4096\times4096$ poses substantial spatial-conditioning and attention-memory bottlenecks. We introduce ControlEarth, a framework for direct 4K EO image generation guided by semantic layouts, injecting regional category prompts and structural conditions into a pretrained multimodal flow-matching Transformer. Its Memory-Efficient Regional Hybrid Attention (MERHA) decouples unmasked global visual context from spatially restricted regional text access, fusing both branches exactly via online log-sum-exp partition statistics without materializing dense joint masks. We also construct ControlEarth-4K, a dataset of 161,012 $4096\times4096$ EO images paired with dense semantic maps. Against 26 competing methods, ControlEarth achieves the best results on 10 of 12 generation metrics. With fixed real training sets, adding four times as many synthetic images improves all six evaluated downstream tasks under both in-domain and few-shot settings, and improves segmentation across four domain transfer directions. These results establish controllable 4K synthesis as an effective data augmentation resource for Earth observation. Our project homepage is available at this https URL.

---


### 320. [LoopDrive: Compact End-to-End Autonomous Driving with Selectively Looped Transformers](https://arxiv.org/abs/2612.06316)

**<font color=#1a73e8>作者：</font>** Haodi Weng, Bohan Li, Tong Zhao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> End-to-end autonomous driving increasingly relies on Transformer architectures, yet their growing parameter count and inference cost remain major obstacles to real-time deployment. We investigate whether looped Transformers, which reuse a small set of blocks across computation steps, can reduce model size and inference cost without sacrificing driving performance. Taking a strong Transformer-based driving architecture as our testbed, we systematically introduce looping into its perception, trajectory generation, and trajectory scoring modules. We find that looping is effective for perception and trajectory generation, reducing model size and computation while retaining competitive driving performance. Surprisingly, the same strategy does not help the trajectory scorer and slightly lowers driving performance. This asymmetry may reflect the nature of the underlying computation: perception and trajectory generation iteratively refine representations, whereas scoring involves several different judgments that a single shared block may not serve equally well. We further find that directly adapting a pretrained vision backbone to a looped architecture yields worse driving performance than distilling it first. We therefore adopt a two-stage training strategy: first distilling pretrained DINOv2 features into the looped encoder, then adapting it to driving with lightweight LoRA parameters while keeping the distilled backbone frozen. Together, these findings lead to LoopDrive, a compact end-to-end driving architecture with selectively looped Transformers that achieves a better model-size-compute-performance trade-off. Beyond model compression, our study reveals that the benefit of looping depends on each module's computational role, providing a practical principle for designing compact autonomous driving models.

---


### 321. [LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration](https://arxiv.org/abs/2612.06318)

**<font color=#1a73e8>作者：</font>** Mian-Heng Shan, Cheng-De Fan, Cheng-Yu Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. Recently, forecasting-based methods have shown that module features evolve predictably across timesteps, enabling temporal extrapolation for feature forecasting. However, storing module-level features and their historical states introduces substantial cache memory overhead. To solve this problem, we propose LiteCa, a training-free and plug-and-play memory-efficient feature caching framework. We observe that the Adaptive Layer Normalization (AdaLN) modulation parameters exhibit a low-rank structure, enabling LiteCa to build a more compact cache representation with an adjustable rank for different memory budgets. We further introduce Test-Time Correction to improve generation quality without changing the original forecasting method. Experiments on recent DiT models show that LiteCa reduces feature-cache memory by 90-99% compared with module-level caching, while improving both inference speed and generation quality and achieving state-of-the-art performance. Project page: this https URL

---


### 322. [EvEgoIMU: Event-based Egocentric-Inertial 3D Human Motion Capture](https://arxiv.org/abs/2612.06320)

**<font color=#1a73e8>作者：</font>** Wataru Ikeda, Ryosuke Hori, Mariko Isogawa 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Egocentric 3D human motion capture is a fundamental and challenging problem. While RGB-based methods achieve high accuracy under favorable conditions, they degrade during fast movements, low-light conditions and severe occlusions. Alternative visual sensors like event cameras offer high temporal resolution and illumination robustness; however, visual-only modalities remain inherently vulnerable to occluded or out-of-frame body parts. Conversely, inertial measurement units (IMUs) provide motion cues independent of visibility but lack spatial visual context. To address these limitations, we propose EvEgoIMU for a sensing setting that combines a body-facing monocular event camera with sparse body-worn IMUs for egocentric 3D full-body pose estimation. To the best of our knowledge, this is the first human motion capture setting to combine event and IMU sensing for this task. Our fusion architecture processes event streams and IMU measurements through dedicated encoders, converting heterogeneous data into spatiotemporal tokens. Joint queries with temporal cross-attention then aggregate these complementary cues using joint and time-dependent weights. For evaluation, we construct two real-world event and IMU motion capture datasets: EIHP-FastMotion, focusing on highly dynamic actions, and EIHP-Visibility, targeting severe occlusions and challenging illumination. On EIHP-FastMotion, EvEgoIMU reduces MPJPE relative to EventEgo3D++ and E-3DPSM by 8.4% and 22.1%, respectively. On EIHP-Visibility, it achieves a 49.9% MPJPE reduction over GlobalPose, while outperforming event-only and IMU-only variants under severe occlusions. Our project page is available at this https URL.

---


### 323. [Linear? Representation? Hypothesis?](https://arxiv.org/abs/2612.06321)

**<font color=#1a73e8>作者：</font>** Benjamin Heinzerling, Kentaro Inui  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Uses of the linear representation hypothesis (LRH) combine different, often implicit assumptions about what "linear" and "representation" mean, yielding hypotheses with distinct empirical claims. Building on prior work, we develop a framework that organizes these claims into seven categories and defines assessment criteria for each. Applying these criteria clarifies when studies invoking the LRH provide evidence for the same claim and when they address different questions. The evidence broadly supports linear decodability, with more variable findings for geometry, transfer, and behavioral control. We illustrate these distinctions through experiments on number representations, finding accurate decoding alongside limited transfer across prompts and unsuccessful interventions based on probe predictions. Our framework can help contextualize existing findings and guide experiments that test explicit representational claims. Since many of these distinctions are independent of linearity, we expect the framework to be useful beyond the LRH.

---


> [!TIP]
> 当前位于：**301-323**（第 7/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-323**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
