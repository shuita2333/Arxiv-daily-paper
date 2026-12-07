# 📦 其他研究 | 2026年12月08日

> 本类共 **264** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-264**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-264**

---

### 251. [FruitPoseFormer: Multi-Instance Fruit Pose Estimation with Support-Conditioned Spatial Readout](https://arxiv.org/abs/2612.07931)

**<font color=#1a73e8>作者：</font>** Al Bashir, Razia Sultana Rimi, Partho Ghose 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robotic fruit harvesting requires accurate fruit pose estimation to support target selection and detachment. Existing detector-based approaches rely on predefined fruit regions, while general-purpose multi-instance pose estimators are not tailored to fruit geometry. This paper presents FruitPoseFormer, a detector-free framework for jointly detecting fruit instances and estimating their keypoints directly from RGB images. Geometry-aware instance queries predict fruit regions that guide a support conditioned spatial keypoint estimation module. Keypoint coordinates are decoded from spatial probability distributions, while a distribution-informed pose-quality module improves pose selection without modifying the predicted coordinates. Evaluated on strawberry, apple, and tomato datasets against five multi-instance pose estimation baselines, FruitPoseFormer achieves F1 scores of 94.42%, 82.35%, and 88.22%, respectively, outperforming the strongest baselines by 0.56, 14.66, and 19.61 percentage points. Distribution-informed scoring further improves F1 by up to 8.42 percentage points over native objectness. These results demonstrate the effectiveness of integrating instance detection, spatial keypoint estimation, and pose-quality assessment for multi-instance fruit pose estimation.

---


### 252. [The Representation-Performance Gap: Evaluating Adaptive Internal Representations in Dynamic Multi-Agent Task Allocation](https://arxiv.org/abs/2612.07937)

**<font color=#1a73e8>作者：</font>** Julius Vetter  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> In large heterogeneous multi-agent systems, task allocation becomes a critical problem that involves agent--task fit and task interactions, but the orchestrator's internal representation may be different from the real allocation objective. We ask in which cases assignment-derived adaptation can improve allocation quality compared to a static energy-based formulation and study one specific mechanism which keeps a representation of the environment, updates it and applies two different solvers. Our benchmark evaluates five different orchestrator conditions across four simulated scenarios with two solvers (for the energy-based orchestrators) and 20 deterministic seeds using absolute post-perturbation excess energy against an exact reference as our primary metric. In our stationary scenario, adaptation does not perform significantly better or worse than a static energy-based orchestrator. The same applies to a scenario in which a change in agent capabilities is simulated. For simulated changing tasks, the examined adaptation mechanism produces significantly worse assignments; when a change in dependencies between tasks happens, adaptation has lower excess energy, but the contrast is nonsignificant. Interestingly, a secondary diagnostic finds the internal representation of the adaptive orchestrator further away from the external graph. The choice of the solver does not influence the allocation quality significantly in the examined scenarios. Thus the accuracy of the internal representation of external task--task relationships does not directly match allocation quality and the studied mechanism is not uniformly better in the tested settings. The behavior of the mechanism when problem size scales and ablations for different parts of the mechanism are left for future work.

---


### 253. ["This AI Can Make Mistakes": How Disclaimer Wording Affects Reliance on a Biased AI](https://arxiv.org/abs/2612.07938)

**<font color=#1a73e8>作者：</font>** Katherine Zellner, Oded Nov  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI systems warn users that they can make mistakes, yet little evidence establishes how the information conveyed by these disclaimers affects reliance on AI advice. In this paper, we ask whether a disclaimer's wording and its first- vs. third-person presentation affect users' agreement with incorrect AI recommendations, and whether disclaimers reduce the shift in users' independent judgment that follows biased AI assistance. We conducted an online experiment (N = 266) in which participants judged equipment-maintenance cases alone, then with a systematically biased AI that displayed a disclaimer, and then alone again, all without corrective feedback. Four disclaimer conditions crossed error rate wording (a numeric error rate of 25% vs. the generic "can make mistakes") with presentation (first- vs. third-person), and a fifth condition showed no disclaimer. Participants agreed with 41% of incorrect recommendations in the numeric error-rate conditions, 51% in the generic conditions, and 62% without a disclaimer. Participants shown the numeric error rate also rejected more correct recommendations, and decision accuracy did not differ across conditions. After assistance ended, participants in every condition flagged more machines than they had before assistance, including machines that should have remained in service. No disclaimer condition significantly reduced this post-assistance shift in unaided judgment relative to the no-disclaimer condition. Within the disclaimer conditions, first-person presentation was associated with a larger post-assistance shift toward the AI's bias than third-person presentation. These findings suggest that evaluations of disclaimers should measure decision accuracy and subsequent unaided judgment in addition to agreement with incorrect advice.

---


### 254. [Denoising Predictive Coding: End-to-End Generative World Models](https://arxiv.org/abs/2612.07941)

**<font color=#1a73e8>作者：</font>** Dongwon Kim, Yeho Gwon, Gawon Seo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World models predict how an environment evolves from past observations and actions, a basis for policy learning and planning. Real-world observations are partial and bury high-level structure in perceptual detail, calling for a stochastic world model whose representation is learned end to end with the dynamics. However, existing stochastic world models predict in pixels or in reconstruction-oriented VAE features fixed before the dynamics are learned. To address this, we propose Denoising Predictive Coding (DPC), which turns a video generative model into a Joint-Embedding Predictive Architecture (JEPA): its high-level representation is learned end to end by predictive coding with the denoising loss itself, the error in denoising future latents from past ones. On real-world driving and navigation, DPC improves over a frozen representation and deterministic prediction. DPC-WAM, our World-Action Model trained from scratch on 4,500 hours of robot data, is comparable to recent vision-language-action and world-action models with far fewer parameters.

---


### 255. [PANAME: An Open-Source Library for Evaluating the Privacy of AI Models](https://arxiv.org/abs/2612.07943)

**<font color=#1a73e8>作者：</font>** Raphaël Couronné, Nicolas Berkouk, Benoît Marion 等 24 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We introduce PANAME (Privacy AuditiNg of AI ModEls), an open-source Python library to evaluate the privacy of AI models. PANAME provides a unified and modular framework based on model wrappers, supporting models accessed locally or remotely through APIs, across different frameworks and tasks. Currently, it implements extraction methods such as membership inference and data reconstruction, covering a wide range of threat models and adversarial capabilities. The library also provides a standardized audit workflow: model integration, dataset specification, attack execution, risk measurement, and report generation. By promoting reusable implementations and reproducible evaluations, PANAME aims to support both research on privacy attacks and the practical assessment of AI models by organizations, including in the context of compliance with data protection regulations. We also seek to foster an active community of contributors to expand the library with new extraction methods and ensure that it remains up to date.

---


### 256. [CutTex: Sharp Heat Kernel Textures via Learnable Cuts and Heights](https://arxiv.org/abs/2612.07945)

**<font color=#1a73e8>作者：</font>** Heyuan Li, Xiaoning Huang, Shujian Yu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Heat Kernel Textures (HKTex) represents mesh appearance directly on the surface using learnable anisotropic heat kernels, avoiding UV seams and parameterization distortion. However, their approximately elliptical footprints and gradually decaying responses leak color across sharp boundaries, resulting in blur and artifacts. HKTex uses signed color residuals to compensate for this leakage, but doing so can trigger chains of compensatory updates among overlapping kernels, propagating errors into surrounding regions; clamping out-of-range RGB values further blocks gradients. We introduce CutTex, which learns a cut line for each kernel to cut away unwanted color influence and capture sharp transitions in text, barcodes, and high-contrast graphics. Instead of signed color residuals, CutTex blends directly learned RGB colors in [0,1]. To retain flexible control over this blend, we introduce learnable virtual heights: higher kernels suppress lower kernels' color contributions, providing layer-like control without changing geometry. We adapt HKTex's optimization to the augmented kernels and store cut parameters only for kernels that use them, limiting storage overhead. Experiments demonstrate improved reconstruction quality on both objects with sharp texture boundaries and general textured objects. Our code is publicly available at this https URL.

---


### 257. [Manifold-Weighted Neural Networks](https://arxiv.org/abs/2612.07950)

**<font color=#1a73e8>作者：</font>** Junyu Ren, Lek-Heng Lim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We establish universal approximation for neural networks whose weight matrices take values in matrix manifolds. The nonlinear matrix manifolds considered here arise as orbits of classical Lie group actions and are embedded in an ambient space of matrices. We present a catalog of such manifolds, one that includes many well-known manifolds in geometry and physics, and that is complete in a qualified sense, namely, if one desires closed-form expressions for Riemannian optimization. Our manifolds are embedded as smooth submanifolds of $\mathbb{R}^{d \times k}$, and equipped with a Lie group action that leads to closed-form expressions in terms of standard matrix functions and matrix decompositions. We emphasize that only such matrix submanifolds, but not matrix quotient manifolds, may serve as weight space for a neural network. Our centerpiece is a universal approximation theorem: For any manifold $\mathcal{M}$ in our catalog, real-valued $\mathcal{M}$-weighted ReLU networks with residual connections are $L^p(K)$-universal for every compact $K$ and every $p\in [1,\infty)$. To prove this, we introduce two sufficient conditions corresponding to distinct approximation constructions; universality follows from verifying one or the other for each $\mathcal{M}$ in our catalog. We also show that residual connections are generally indispensable for universality, i.e., manifold-weighted ResNets are generally universal, but manifold-weighted MLPs are generally not.

---


### 258. [To Keep or to Drop? Quality-Conditional Set Intervention for Multimodal Generation](https://arxiv.org/abs/2612.07968)

**<font color=#1a73e8>作者：</font>** Feng Yuan, Dingdu Hu, Xi Xuan 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> An available source can degrade a multimodal generator rather than help it, yet prior work mostly treats reliability via soft weighting or input scoring rather than a counterfactual question: does physically deleting that source improve the synthesized target? We introduce Quality-Conditional Set Intervention (QCSI), defining source reliability as the signed fidelity gain of physical deletion and regeneration paired with an absolute feasibility certificate, tested via four falsifiable contracts. Combining unary statistics with target-space relational disagreement, QCSI scores every nonempty subset, regenerates from the certified beneficial subset minimizing the upper loss bound under simultaneous Bonferroni feasibility bounds, falls back to certified keep-all when no drop is beneficial, or abstains when no subset qualifies. On BraTS MRI (480 patients), label-informed deletion confirms $+0.0350$ SSIM headroom, while relational and unary evidence complement each other across spatial versus intensity corruptions. On CodeBrain (420 patients), bias-field deletion lowers SSIM whereas noise deletion raises SSIM while harming high-frequency and lesion-boundary fidelity, decoupling utility from corruption labels. On 90 locked patients, QCSI cuts action regret by 73\% over keep-all and 51\% over matched soft attenuation, and abstains under negative transfer on cloudy SEN12MS-CR SAR--optical data. Code: this https URL

---


### 259. [What Dating Apps Show About Us: A Sociotechnical Measurement Study of Security and Privacy Weaknesses in Android Dating Applications](https://arxiv.org/abs/2612.07974)

**<font color=#1a73e8>作者：</font>** Ayush Daga, Laraib Asif, Sanchari Das  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Dating applications process highly sensitive personal data, including location, relationship intent, sexual orientation, and intimate communications, whose exposure can lead to documented real-world harms such as stalking, coercion, outing, and reputational damage. We present a measurement study of 127 Android dating applications, each with at least one million downloads, using an automated MobSF-based static analysis pipeline. We examine four dimensions of risk: permission declarations, manifest-level misconfigurations, cryptographic weaknesses, and third-party tracker integration. Across the corpus, we identified 964 permission declarations spanning three protection-level categories, of which 915 were classified as dangerous-level under our Android-based classification, with a mean of 7.20 and a median of 7 dangerous-level permissions per application. We also identified 708 exported-activity instances, 7 applications permitting cleartext traffic, and 12 applications using CBC encryption with PKCS padding. Applications contained an average of 2.06 trackers, with a median of zero, and most contained no MobSF-detected third-party tracker SDK. Applications with higher tracker counts declared fewer, not more, dangerous-level permissions ($\rho = -0.281$, $p = 0.001$, $n = 127$), a result inconsistent with a simple shared-SDK-integration explanation. We report findings from prior general-app tracking and dating-app studies, while noting that differences in samples, years, and analysis pipelines preclude direct statistical comparison. Overall, our findings characterize recurring security and privacy weaknesses in applications that process uniquely sensitive personal data and highlight opportunities for improved developer practices, platform review, and future user-centered research.

---


### 260. [Re-Aim: Correcting Trajectory Drift in Frozen Video World Models](https://arxiv.org/abs/2612.07976)

**<font color=#1a73e8>作者：</font>** Alican Karaomer, Yordanka Velikova, Liming Kuang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Camera-controlled video world models enable long-horizon scene exploration, yet their realized camera trajectories can drift substantially from the commanded ones. Standard trajectory alignment can obscure this drift, masking 75 to 95 percent of the position error across six released models. We introduce Re-Aim, a training-free, plug-and-play closed-loop controller that corrects camera drift in frozen world models. After each generated chunk, Re-Aim estimates the realized camera pose from generated frames and re-aims subsequent commands towards the planned trajectory. An online motion-response gain further compensates for generators that move farther than commanded. Evaluated with an independent pose estimator and recorded reference views, Re-Aim reduces position error across all eight tested models, by factors of 3 to 18 on five of them, while generally improving viewpoint agreement. These results establish closed-loop camera feedback as an effective and broadly applicable approach to improving controllability in video world models.

---


### 261. [PIVOT: A Unified Agentic Framework for Streaming Long-Video Understanding](https://arxiv.org/abs/2612.07981)

**<font color=#1a73e8>作者：</font>** Qiushi Lyu, Qianlan Yang, Ziqi Pang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming long-video understanding is a realistic setting for always-on video assistants, where visual input arrives continuously and users may ask questions at arbitrary times. We study streaming long-video question understanding (QA) under a unified temporal formulation in which multiple questions are revealed over time and may concern the past, present, or future relative to their query times. The model receives no task-type labels and must operate under strict sequential access and bounded shared memory, deciding whether each active question is already answerable or should remain open for future evidence. To evaluate this formulation, we propose Ref2Stream (Reference-to-Stream), a general benchmark-conversion protocol that turns temporally grounded offline video QA benchmarks into streaming QA benchmarks. Instantiated on LVBench, Ref2Stream yields LVBench-Ref2Stream, which mixes past, present, and future questions under strict sequential access and evaluates both answer accuracy and answer latency. Existing streaming video methods typically improve efficiency or response timing through predefined compression, retrieval, or response policies, while offline video agents perform adaptive evidence gathering but assume access to the full video and target question. We introduce PIVOT (Planning over Incremental Video Observations for Timely Answering), a unified agentic framework that incrementally updates bounded memory from the observed stream and uses a planner-controlled action loop to retrieve relevant memory, analyze current evidence, reflect on candidate answers, and decide whether to answer or defer. Our work suggests that agentic reasoning is a promising direction for building streaming long-video systems that can adaptively gather evidence and answer only when sufficient information has been observed. We release our code and benchmark at: this https URL.

---


### 262. [ReGIC: Reciprocal Geometry Guidance with Image-Layer Coupling for Physically Stable Single-Image Amodal Scene Reconstruction](https://arxiv.org/abs/2612.07983)

**<font color=#1a73e8>作者：</font>** Jaehyeok Kim, Dan Xu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Single-image amodal scene reconstruction requires complete object shapes that remain faithful to the observation and compatible with their surroundings. Independently generated shapes can exhibit geometric incompatibilities that pose and scale alignment alone cannot resolve, while monocular estimates can misrepresent the relative structure of partially occluded objects. We introduce ReGIC, a training-free framework that combines complementary priors from pretrained 3D object generation and monocular geometry estimation models. Reciprocal Geometry Guidance (RGG) uses object-relative depth to optimize the image features of a frozen scene refiner, and the refined geometry guides object regeneration in its scene context. Token Routing for Image-Layer Coupling (TRIC) reduces geometric disagreement across same-view images with different occlusion configurations. It routes corresponding tokens within a frozen encoder according to surface persistence, followed by one scalar alignment per image. Homography-based Rectification with adaptive framing aligns scene crops with the pixel-aligned generator's object-centered camera and accommodates observed geometry within its generation volume. On 80 3D-FRONT scenes, ReGIC improves geometric accuracy and achieves 97.31% source-view IoU and 84.48% stability. Across three AI-generated scenes and two captured SPIn-NeRF scenes, ReGIC also achieves the highest mean source-view IoU and physical stability among the seven methods evaluated on each set.

---


### 263. [Predicting Final Model Behavior with Function Coordinates is Feasible](https://arxiv.org/abs/2612.07984)

**<font color=#1a73e8>作者：</font>** George Stoica, Yashas Samaga, Ali Farhadi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Forecasting a model's final performance from partial training trajectories can reduce the cost of large-scale pretraining. Existing approaches typically predict aggregate metrics such as accuracy or loss, but these metrics provide an incomplete picture of how a model will behave on individual examples. We introduce the problem of function-space endpoint forecasting: estimating a model's final predictive behavior from its partial training trajectory. We represent models through function coordinates, the predicted class distributions over a fixed evaluation set, and use a simple non-parametric estimator from analog forecasting that transfers changes in function space from similar completed runs to forecast the endpoint of an unseen run. We study 1,061 CLIP vision-encoder pretraining runs comprising over 15,500 checkpoints across 13 Vision Transformer configurations and three pretraining datasets. We find that observing as little as 20% of a new run enables strong estimates of its final predictions, both for runs sharing an architecture with previously completed models and for larger architectures forecast from smaller ones. In the matched-architecture setting, the estimator achieves approximately 0.5-0.7 nats of KL divergence from the final distributions, compared with 1.8-2.1 nats for the latest observed checkpoint. These estimates also predict aggregate and per-class accuracy competitively with direct learning-curve extrapolation, while supporting finer-grained predictions of individual class decisions and confusion matrices. Our results establish that a model's final predictive behavior can be forecast early in training, extending performance forecasting from aggregate metrics to individual examples. this https URL.

---


### 264. [StereoViT: Stereo Vision Transformer for Robust Robot Manipulation](https://arxiv.org/abs/2612.07985)

**<font color=#1a73e8>作者：</font>** Dingxi Zhang, Alexey Gavryushin, Bernt Schiele 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Stereo cameras give robots metric geometry from passive, cheap sensors, and stereo input has been shown to improve manipulation policies over monocular RGB. Yet unlike monocular vision, stereo lacks a widely adopted feature backbone for robot learning: leading stereo models rely on cost volumes, feature warping, and iterative refinement, so their geometry emerges over many refinement steps, leaving intermediate features less suited for direct reuse. Inspired by recent evidence that these inductive biases are not strictly necessary for accuracy, we present StereoViT, a streamlined stereo vision transformer that provides both accurate disparity and transferable stereo features for robotic manipulation. StereoViT first uses a depth-pretrained ViT to encode each view, and then a transformer decoder to relate the stereo pair with attention, predicting disparity in a single feed-forward pass. With one checkpoint, StereoViT ranks first on KITTI 2012 and 2015 (all metrics), ETH3D (BP-0.5), Middlebury (BP-4), and Spring (all metrics) and is 1.5-4.8% faster than most competing methods. Its depth yields the highest grasp success among stereo methods, while its frozen stereo features match the strongest diffusion policy baselines in clean scenes and achieve much higher success rates under domain randomization on the RoboTwin 2.0 benchmark. Real-world experiments further confirm these gains in unseen scenes. Project Page: this https URL

---


> [!TIP]
> 当前位于：**251-264**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-264**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
