# 📦 其他研究 | 2026年12月07日

> 本类共 **323** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-323](./part-07.md)

---

### 201. [Efficient Generative Video Compression with Causal Latent Modeling](https://arxiv.org/abs/2612.05520)

**<font color=#1a73e8>作者：</font>** Chuqin Zhou, Xiaoyue Ling, Yunuo Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative video codecs can synthesize realistic textures at ultra-low bitrates where conventional codecs exhibit severe perceptual degradation. However, the pursuit of increasingly powerful generative priors has resulted in systems that are computationally expensive, temporally unstable, and challenging to train and deploy. We present CGVC, a Causal Generative Video Compression framework designed for practical efficiency. We observe that tokenizer design plays a more important role in reconstruction quality than is commonly recognized. Motivated by this observation, CGVC is built upon an efficient causal video tokenizer with an enlarged information bottleneck. Temporal continuity across sequentially processed groups is maintained through causal latent coding, which propagates temporal context using a lightweight cache mechanism. In addition, a unified coding framework handles both I- and P-groups within a single model, substantially simplifying the overall system design. On UVG, CGVC achieves a 91.8% DISTS BD-Rate reduction over DCVC-RT and decodes 720p videos at 39.2 FPS (5.9$\times$ faster than GLC-Video) on a consumer GPU with 79.8% fewer computations.

---


### 202. [AnyFlow 2.0: Large-Scale Video Diffusion Distillation with Distributional Trajectory Regression](https://arxiv.org/abs/2612.05524)

**<font color=#1a73e8>作者：</font>** Yuchao Gu, Guian Fang, Yiren Song 等 18 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Joint trajectory and distribution distillation aims to preserve teacher dynamics and diversity while correcting distributional drift in few-step diffusion models. However, prior joint distillation methods such as AnyFlow still suffer from diversity loss. We attribute this to insufficient guidance within large transitions and the application of trajectory and distribution supervision to different states. To address these limitations, we introduce AnyFlow 2.0, a single-stage diffusion distillation framework trained with distributional trajectory regression (DTR). The key idea of DTR is that trajectory and distribution supervision complement each other when applied to the same on-policy student states. Specifically, we continuously parameterize the student's output trajectory within each large transition and jointly apply trajectory and distribution supervision to the same intermediate states along this trajectory. By narrowing the gap between student and teacher state distributions, DTR enables more accurate teacher velocity feedback and yields more stable generation than pure velocity regression. We further introduce a parameterized fake score to mitigate distribution mixing in standard fake-score estimation, providing more accurate distributional supervision. Experiments demonstrate the benefits of joint supervision in AnyFlow 2.0, which outperforms pure trajectory-based and distribution-based methods as well as prior joint distillation baselines, achieving state-of-the-art data-free distillation across text-to-image, text-to-video, and omnimodal diffusion models ranging from 5.6B to 33B parameters. When extended to autoregressive video diffusion post-training, AnyFlow 2.0 demonstrates superior trajectory initialization in video world models and streaming generative rendering.

---


### 203. [Do Fandoms Have a Voice? Tracing Stylistic Conventions Across Fan Communities and Genre Norms](https://arxiv.org/abs/2612.05528)

**<font color=#1a73e8>作者：</font>** Marc Barcelos, Mia Jacobsen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In this paper, we employ stylistic and semantic analyses on a corpus of fanfiction to understand the differences in authorial voice across fan communities and genre norms. We compare the writing style of a random sample of fanfiction against five specific fan communities. This allows us to compare the specifics of individual fans' and fan communities' writing styles to map how the writing style of individual fans collectively create the writing style of the community. We measure both the differences between communities as well as the variation within communities over time to assess the degree of stability of communal authorial voices. Additionally, we compare the writing style of four different Maturity Ratings to reproduce findings from previous research that finds genre norms to influence the linguistic style of fanfiction. Based on a factor analysis of 71 measures, we score texts along 10 explainable factors that are then used to compare and contrast groups via coefficients derived from a multinomial logistic regression classifier. Our results indicate that fandoms have distinct writing styles that arise after a period of conventionalization and subsequently ebb and flow across a baseline writing style range. Similar for Maturity Ratings, we find General Audience texts and Explicit texts to be clearly differentiated; however, model performance indicates that Maturity Ratings are not as easily separable as fandoms when it comes to our measures of stylistic variation.

---


### 204. [Beyond Competence: On the Delegability of Expert Work to AI Agents A Study in Clinical Research](https://arxiv.org/abs/2612.05529)

**<font color=#1a73e8>作者：</font>** Yao Wang, Bingkun Zhao, Jun Yan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents can now perform much of the work that once required domain expertise, but being able to perform a task does not make it delegable. We ask what determines whether expert work can be delegated to an agent. Our hypothesis is that competence alone does not decide it: a task can also leave open decisions that its information does not settle. We treat competence as a property of the agent's configuration, which has three levers: the model's weights, the context it is given, and the procedure it must follow. We call what a configuration lacks a competence barrier, and a decision the task leaves open, where every alternative fits what it states, a discretion barrier. We test this on a benchmark of expert work with a measurable outcome: agents rebuild the patient cohort of a published clinical study from a raw electronic health record database, and a deterministic scorer recomputes the study's baseline-characteristics table from the rows they submit. Three base models each run as a general-purpose agent, with practitioner-written context, and with an enforced procedure on top. General-purpose agents are already substantially competent, and better models and engineering lower the competence barriers that remain, though whether context and procedure help or hurt depends on the model. What remains belongs to the task rather than to the agent: whether a published value is reproduced depends far more on which value it is than on the configuration, and runs diverge where a study admits more than one reading. Such choices are settled not by more knowledge or skill but by an authorized decision: delegability is a relation among the agent's configuration, the task, and the person who delegates it and bears the responsibility. This suggests that improving it rests on the right scenario, the right discretion, and the right level of abstraction.

---


### 205. [Beyond Character Accuracy: Rewarding Complete Text in Infographic Image Generation](https://arxiv.org/abs/2612.05535)

**<font color=#1a73e8>作者：</font>** Zhaoran Zhao, Bing Ma, Yingjie Yin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reliable infographic generation requires each requested text item to be rendered exactly as specified, with the correct number of occurrences and no extra text. Yet high character-level scores can conceal failures to meet these requirements in individual images. We propose TextFulfill, a post-training reward that combines character-level accuracy, exact text-item completion with equal weight per item, and image-level text compliance. It prioritizes fully compliant outputs while providing graded feedback for partial progress. We also introduce InfoGraphBench, which comprises 200 paired Chinese-English functional-page scenarios. Its evaluation protocol measures character-level matching (NCM-F1), exact text-item completion (NSEM), and image-level text compliance (NIEC) separately. We combine TextFulfill with style and palette rewards to post-train SenseNova-U1.5, yielding InfoNet, which raises the image-level text compliance rate on InfoGraphBench from 31.25% to 37.50% for Chinese prompts and from 22.50% to 35.00% for English prompts. InfoNet also achieves leading or competitive results on every reported metric across seven public text-rendering benchmarks, supporting the approach's effectiveness in diverse text-rendering settings, including dense layouts and bilingual long text. Controlled reward comparisons and ablations demonstrate the benefit of explicitly rewarding image-level text compliance, and experiments on additional generation backbones support the transferability of TextFulfill.

---


### 206. [Implementation Variability Makes Sepsis-3 an Inconsistent Measuring Model for Early AI Prediction on Clinical Data](https://arxiv.org/abs/2612.05538)

**<font color=#1a73e8>作者：</font>** Jan Mackensen, Michael Staniek, Yutong He 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Electronic health records (EHRs) have enabled AI-assisted early disease prediction. Most approaches apply consensus definitions to future clinical values and train models to predict the resulting labels from earlier observations. Using Sepsis-3 as example, we show that measurement variability limits consensus-based approaches. We distinguish variability in fundamental clinical measurements from implementation variability in derived measurement functions, including suspected infection (SI), organ dysfunction (OD), and sepsis onset. A variance component analysis of an inter-definition comparison identifies SI as primary contributor, followed by sepsis onset and OD. Similar patterns emerge when comparing Sepsis-3 implementations with site-specific expert labels. This disagreement propagates to machine learning: models trained on Sepsis-3 labels significantly underperform expert-trained models by up to 18 AUROC and 13 F1 points against ground-truth labels. Measurement variability has two consequences: Published AI results are difficult to compare because seemingly identical Sepsis-3 labels differ across studies. Discrepancies between Sepsis-3 and expert labels reduce predictive performance on site-specific ground-truth. We show that aligning implementations with expert labels reduces the gap to 3 AUROC points and 2 F1 points, however, there is no unique best definition for diagnostic and prognostic tasks. Thus, transparent reporting of implementations is essential for reproducibility and comparability in AI research.

---


### 207. [EGSplat: Multiview Evidence-Guided Optimization for Sparse-View 3D Gaussian Splatting](https://arxiv.org/abs/2612.05541)

**<font color=#1a73e8>作者：</font>** Tanveer Younis, Zhanglin Cheng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sparse-view 3D Gaussian Splatting can fit input images with primitives that appear plausible near the training trajectory but produce floaters, billboard-like structures, and geometric drift under larger viewpoint changes. We view this instability as an evidence-allocation problem: standard 3DGS applies uniform geometric update and densification rules despite differences in multiview support, particularly when limited parallax leaves primitives underconstrained. We propose EGSplat, which adapts sparse-view 3DGS optimization to the multiview evidence available to each primitive. Starting from a sparse-view geometric scaffold, we compute an Angular Support Score using scaffold-consistent visibility, pairwise parallax, and baseline-to-depth normalization. The resulting coefficient balances post-Adam photometric geometry updates with scaffold-based positional stabilization, allowing well-supported primitives to adapt while constraining weakly supported ones. This support also gates scale and rotation updates and guides splitting, cloning, and pruning. A final fixed-topology stage attenuates the opacity of weakly supported primitives using temporally smoothed support, while appearance parameters remain adaptive. Experiments on Tanks and Temples, DL3DV-10K, and Mip-NeRF 360 demonstrate improved PSNR, SSIM, and LPIPS over sparse-view 3DGS baselines, with fewer off-trajectory floaters and billboard-like artifacts.

---


### 208. [Mathematical AI-Feedback Map: Making Expert Diagnostic Reasoning Visible in Engineering Mathematics Assessment](https://arxiv.org/abs/2612.05542)

**<font color=#1a73e8>作者：</font>** Lili Chen, Winn Wing-Yiu Chow, Andrew Chester 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> This study introduces Mathematical AI-Feedback Maps, instructor-architected diagnostic flowcharts in which the points of logical divergence are predefined by the instructor and rendered for individual students through a human-in-the-loop (HITL) AI pipeline. We investigate whether supplementing traditional text feedback with these visual logic traces improves students' error localisation and reduces extraneous cognitive load, yields incremental gains in perceived clarity and actionability, and shifts students' causal attribution towards internal, controllable logical failure.

---


### 209. [Instance-Annotated Pseudo-Neuron Image Synthesis via GAN-Diffusion model for Superior Instance Segmentation](https://arxiv.org/abs/2612.05552)

**<font color=#1a73e8>作者：</font>** Zhenzhen You, Ao Cui, Zhenghao Shi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate neuron instance segmentation is critically important in neuroscience. Although deep learning has become the dominant solution, its performance is heavily constrained by the scarcity of large-scale, instance-level annotated datasets, as manual pixel-level annotation is labor-intensive, particularly in densely clustered regions like the dentate gyrus of the hippocampus. To overcome this data bottleneck, we propose a novel two-stage framework leveraging a generative adversarial network (GAN) and a diffusion model (DM) to generate large-scale and diverse pseudo-neuron images with instance-level annotations (e.g. neuron centroids). In the first stage, a GAN is employed to generate coarse pseudo-neuron images. We design a centroid loss function to avoid neuron loss from synthetic content images to generated coarse pseudo-neuron images, and introduce a contrastive loss function that compares generated pseudo-neurons with positive and negative samples in feature space to ensure semantic accuracy and morphological realism. In the second stage, a DM refines these coarse images, incorporating a centroid-guided attention module to improve intracellular cavity that could affect segmentation performance. Extensive experiments validate that our generated images maintain precise one-to-one correspondence with the synthetic content images in terms of cell quantity and position, while successfully reproducing texture and morphological features of real neurons. The resulting large-scale and diverse pseudo-neuron dataset can serve either as a standalone training set or as an extension to real neuron dataset for training neuron detection networks. Subsequent neuron instance segmentation, guided by the detected centroids through a competitive region-growing method, shows a significant performance improvement.

---


### 210. [TurnMaster: A Synthetic Spoken Dialogue Benchmark for Voicebot End-Of-Turn detection](https://arxiv.org/abs/2612.05554)

**<font color=#1a73e8>作者：</font>** Camille Lavigne, Youness Dkhissi, Valentin Vielzeuf 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> End-of-turn (EOT) detection enables real-time voicebots to respond promptly without interrupting within-turn pauses. However, existing resources may not jointly provide scale, task-oriented structure or temporal control required for EOT research. We introduce TurnMaster, a large-scale synthetic spoken-dialogue corpus derived from Taskmaster dialogues. It provides synthesized user speech, reference transcripts, dialogue-level speaker consistency, speaker-disjoint splits, and controllable variants incorporating disfluencies and extended pauses. The corpus is curated through dual-ASR validation and duration-based filtering. We also propose a response-time-conditioned streaming Conformer-Transducer, allowing EOT behavior to be adjusted at inference time. Experiments show that budget-conditioned training improves the latency/cutoff trade-off over fixed-budget models, both on TurnMaster and out-of-domain EOT-Bench evaluation.

---


### 211. [A Deep Learning Benchmark of Geometric Crack-Width Estimators for Concrete Inspection](https://arxiv.org/abs/2612.05555)

**<font color=#1a73e8>作者：</font>** Maxime Vial, Uriel Martinez-Hernandez, Alejandro Jiménez Rios 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automated crack inspection can reduce the time, subjectivity and labour associated with assessing concrete infrastructure; however, many existing approaches identify or segment cracks without converting their predictions into measurements that support engineering decisions. This study presents an integrated computer vision framework for crack classifica- tion, pixel-level segmentation, and physical width estimation, designed for computationally constrained robotic inspection systems. We evaluated three state-of-the-art lightweight image classifiers on 1,385 crack and non-crack images and selected YOLO26n-cls based on its balance of predictive performance, model size, and computational efficiency. A U- Net trained on 998 annotated images then generated binary crack masks for geometric analysis. Four width estimation methods (area-to-length estimation, skeletonisation with the Euclidean distance transform, rotating line measurement and tangent-normal orthogonal measurement) were compared using 75 manually measured reference points from 15 crack images. Area-to-length had the lowest mean absolute error (1.41 mm) and root-mean-square error (1.89 mm). The distance transform was the best local estimator (2.10 mm) and had the lowest relative error. The complete pipeline was implemented in a Python interface that visualises crack predictions, segmentation masks, measurement locations and estimated widths. These results demonstrate the potential of combining lightweight deep learning with interpretable geometric analysis to support accessible and automated structural inspection

---


### 212. [Trading Width for Depth: Exact and Approximate Serialization of Shallow Neural Networks into Deep Narrow Networks, with an Extension to Convolutional Architectures](https://arxiv.org/abs/2612.05557)

**<font color=#1a73e8>作者：</font>** Julian Stier  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study how a trained shallow and wide neural network can be transformed into a deeper and narrower network that computes the same function, either exactly or up to a prescribed uniform error~$\varepsilon$. The construction partitions the $N$ hidden units of the shallow network into $L$ blocks, evaluates one block per layer of the deep network, carries the input forward through dedicated channels and accumulates the partial output sums in further channels. For the ReLU activation the transformation is exact on all of $\R^d$ and yields width $\lceil N/L\rceil+2d+2K$, where $d$ and $K$ are the input and output dimensions. We transfer the theory to convolutional neural networks. The development culminates in a quantitative theorem for convolutional networks with smooth activations, in which an additional mask channel removes a boundary obstruction caused by zero padding and all constants are independent of the image resolution. Numerical experiments on synthetic data confirm exactness for ReLU networks, the predicted $\delta^2$ convergence rate for $\tanh$ networks, and preserved classification accuracy.

---


### 213. [Online Active Testing: Adaptive Importance Sampling for Unbiased Risk Estimation in Data Streams](https://arxiv.org/abs/2612.05567)

**<font color=#1a73e8>作者：</font>** Hugo Schmutz, Hachem Kadri, Thierry Arti{è}res  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We address the problem of evaluating machine learning models under a limited labelling budget in streaming environments, where data arrive sequentially. This setting is particularly critical for embedded and continuously deployed systems, such as autonomous driving or computer-aided diagnosis, where models must reliably assess their own performance online. We focus on a constrained online setting, where labelling decisions must be made immediately, and data cannot be stored. We introduce an online active testing (OAT) framework based on an adaptive importance sampling estimator that provides unbiased risk estimation for both regression and classification tasks. While importance sampling has been extensively studied in pool-based settings, we establish novel theoretical ground for the fully online setting, including deviation bounds and consistency guarantees. We derive an optimal sampling strategy in order to minimise the estimator's variance, which is driven by the expected second moment of the loss. This strategy is expressed for common loss functions, including mean squared error, mean absolute error, 0-1 loss, and log-loss, and analysed from a statistical perspective. We empirically demonstrate the effectiveness of OAT on synthetic benchmarks, deep learning tasks, and a real-world application involving the evaluation of machine learning models for molecular simulations, where data are generated sequentially and labels require expensive quantum chemistry computations, showing improved efficiency and reliable performance estimation under limited labelling budgets. In particular, on the real-world task, OAT requires only $\sim$35% of labels to match the accuracy of a na{ï}ve uniform baseline, compared to $\sim$20% for an oracle method that has access to the labels.

---


### 214. [Invisible Repair Work in Live Lectures: Where AI Can Augment the Lecturer-Student Loop](https://arxiv.org/abs/2612.05573)

**<font color=#1a73e8>作者：</font>** Lai Wei, Sark Pangrui Xing, Kenny K. N. Chow  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Educational AI specifies teaching as tutoring and explanation that can be scaled out of the live hour. The repair that holds a live lecture together leaves little public trace. Sensing and teacher-facing tools can already collect traces and raise what the instructor sees; that seeing still has to become a teaching move that keeps both sides in the same field. In seven matched lecturer-student dyads in undergraduate art and design, with paired interviews of a shared lecture, we follow that repair from both sides of one hour. When uptake cues thinned, lecturers tightened delivery to keep the session coherent, and that tightening closed openings for clarification. Students then repaired through peers, external media, and notes the lecturer never saw. We attach AI as a hub on the lecturer-student loop at the three breaks in that sequence: cue surfacing, repair return, and multimodal coherence support. Two further placements follow: carrying part of the slide explanation so the lecturer can stay with the room, and after class, turning private repair into material for the next session. This specifies for HCI an attachment problem in live multimodal teaching: where a system should sit in the lecturer-student loop so that this repair remains available to those who currently perform it.

---


### 215. [SIREN: Semantic Index for REcognition of aNything](https://arxiv.org/abs/2612.05574)

**<font color=#1a73e8>作者：</font>** Haonan Tong, Zeyu Li, Zheng Pan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Semantic world representations must preserve the identity of particular entities across observations, not merely encode their categories. We ask whether the visual evidence needed to find an enrolled instance can be compressed into a few discrete tokens. We introduce \textbf{SIREN} (\textbf{S}emantic \textbf{I}ndex for \textbf{RE}cognition of a\textbf{N}ything), a framework that encodes multiple boxed reference views as an ordered Semantic ID (SID). A reference encoder computes this code once, and a 0.8B grounding decoder reuses it to localize the target or reject it as absent without rereading the references. SIREN learns the interface through straight-through Gumbel--Softmax routing and a conditional-entropy regularizer that discourages different identities from sharing a SID. We introduce SIREN-B, a two-tier benchmark spanning four visual domains with target-present queries and target-absent queries containing fine-grained distractors. We retain the original benchmark comparison for context and report a subsequent archive audit that limits its interpretation: one matching checkpoint archive lists all evaluation signatures among its configured continuation inputs. The historical table describes the original evaluation and query input counts; it does not establish held-out performance or an end-to-end speedup.

---


### 216. [Gated Fusion of DINOv3 and Radiomics for Clear Cell Renal Carcinoma Classification](https://arxiv.org/abs/2612.05576)

**<font color=#1a73e8>作者：</font>** Yuan Liang, Sourav Bhattacharjee, Abraham Campbell  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We evaluated patient-specific gated fusion of frozen DINOv3 features and radiomics for distinguishing clear cell renal cell carcinoma from other renal histologies on CT. A KiTS23-derived cohort of 396 patients provided training, validation and internal test sets of 237, 99 and 60 patients, with 111 external patients. Modality weights combined 32 image components and 73 radiomic features before classification. Gated fusion and a matched concatenation comparator used equal tuning budgets and eight seeds. DINOv3+R gated fusion achieved a mean area under the receiver operating characteristic curve (AUC) of 0.779 internally and 0.862 externally, compared with 0.685 and 0.761 for DINOv3 alone. Concatenation achieved 0.775 and 0.865. Radiomics-only logistic regression achieved 0.751 and 0.860. Other comparators included RadioDINO and a frozen three-dimensional ResNet18. Across backbones and cohorts, gating produced small changes of mixed direction relative to concatenation. Permutation and attribution analyses indicated substantial radiomics dependence. Adding radiomics improved discrimination in terms of AUC point estimates and supported model interpretability.

---


### 217. [Radiomics Fusion with LingBot-Vision for Clear Cell Renal Carcinoma Classification](https://arxiv.org/abs/2612.05585)

**<font color=#1a73e8>作者：</font>** Yuan Liang, Sourav Bhattacharjee, Abraham Campbell  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We evaluated radiomics as a supplement to frozen LingBot-Vision features for CT classification of clear cell renal cell carcinoma against other renal histologies. Four configurations combined axial or multiplanar sampling with compact or full-dimensional descriptors, each with matched image-only and fusion classifiers trained using eight seeds. The cohorts included 237 training, 99 validation, 60 internal test and 111 external patients. Radiomics-only logistic regression and a frozen three-dimensional ResNet18 served as references. Radiomics increased mean area under the receiver operating characteristic curve (AUC) in all four configurations on both evaluation cohorts. Fusion using 36 multiplanar slices and full-dimensional features (MP36/raw) had the highest observed internal test AUC, 0.801 versus 0.735 without radiomics. Its external AUC was 0.855 versus 0.804. Average precision (AP) also favored MP36/raw concatenation over image-only LingBot on both cohorts, while scalar gating provided no consistent gain. Permutation showed that the combined classifier used both input branches, with greater dependence on image features. Radiomic attribution highlighted texture and intensity measurements. These findings support radiomics as a supplement to frozen LingBot features and connect the fusion score to quantifiable tumor appearance.

---


### 218. [CaliPath: Causally Calibrated Shared and Routed Pathways for Continual Learning](https://arxiv.org/abs/2612.05589)

**<font color=#1a73e8>作者：</font>** QiHe Liu, Haoxiang Zhang, YongCheng Zhong 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual visual recognition must accommodate domain shifts and recurring class groups while retaining knowledge across heterogeneous feature spaces. We propose CaliPath (Causally Calibrated Shared and Routed Pathways), which integrates frozen statistical memory, a continually updated shared pathway, low-rank banks, and local experts. Its causal invariant knowledge calibration (CIKC) enforces consistency of class-discriminative coordinates under background swaps, then projects paired-intervention second moments off the span of background-randomized class means to calibrate covariances and align a classifier using synthetic features. We establish zero covariance inflation and Fisher-ratio preservation within the protected subspace, and enable exact statistical classifier evaluation through Woodbury identities. At inference, the frozen reference supplies bank probability masses for normalized, reliability-dependent memory fusion. Local experts refine within-group conditionals while exactly preserving fused group marginals under disjoint class ownership. With a small labeled calibration memory that only selects and scales the readout, CaliPath produces globally normalized predictions for individual images without replaying images in training or requiring task, domain, or group identifiers. With all baselines rerun under the same strict per-query protocol, CaliPath achieves the highest accuracy across seven continual streams, leads the 790-class seven-domain sequence by 11 percentage points, and surpasses the best baseline's worst-group accuracy on background-confounded CUB by 17 percentage points.

---


### 219. [Unified Physical-Digital Face Security across Lossy Channels](https://arxiv.org/abs/2612.05590)

**<font color=#1a73e8>作者：</font>** Wenbo Xu, Ziqi Sheng, Wei Lu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Practical facial authentication requires a single unified detector that generalizes across digital manipulations and physical presentation attacks while surviving lossy transmission channels. However, naive unification exposes two structural bottlenecks: (1) cross-task evidence suppression in joint training, where missing physical spoofing textures on digital or diffusion forgeries cause the physical branch to output negative residuals that cancel positive forgery evidence; and (2) asymmetric probe sensitivity under lossy channels, where low-pass compression probes (e.g., JPEG) benefit physical anti-spoofing via denoising but harm clean deepfake detection by erasing subtle synthesis traces, while learned view-fusion gates fail due to strong collinearity between backbone features and the primary classification logit. To resolve both bottlenecks without test-time priors, we propose NOVA (Non-negative Orthogonal View-Adaptive framework) for unified physical-digital face security across lossy channels. First, Cross-Task Evidence Aggregation aligns task-specific heads using shared genuine references from both sources to suppress cross-task false positives. We retain positive physical residuals and bound negative digital residuals, preventing missing physical cues from suppressing digital forgery evidence. Second, Score-Orthogonal View Routing projects backbone features onto the subspace orthogonal to the primary logit via Singular Value Decomposition (SVD). Free from initial prediction bias, lightweight observers reliably sense channel degradations and task distributions. This allows the router to adaptively assign noisy or physical inputs to a debiased compression probe, while preserving clean digital inputs with a horizontal flip. Extensive evaluations across 11 benchmarks, 10 channel conditions, and multiple vision backbones validate the effectiveness of NOVA.

---


### 220. [Tuning the Tuner: The Hyper-Hyperparameter Sensitivity of AutoRL](https://arxiv.org/abs/2612.05591)

**<font color=#1a73e8>作者：</font>** Jacob Adkins, Michael Bowling, Adam White  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Properly tuned hyperparameters are critical for reinforcement learning algorithms to perform well, limiting their use in real-world applications. AutoRL aims to address this by nesting the reinforcement learning problem within an outer optimization loop, where a black-box optimizer tunes the reinforcement learning algorithm's hyperparameters leaving the AutoRL algorithm's hyperparameters (hyper-hyperparameters) fixed. We provide the first empirical study of an AutoRL algorithm's sensitivity with respect to its hyper-hyperparameters. Our results demonstrate that SMAC3 with Hyperband, used to tune PPO, is sensitive to its hyper-hyperparameters, albeit less so than PPO is to its hyperparameters, and this reduction comes at a significant computational cost. On per-environment tuned performance, SMAC3 with Hyperband falls short of the best of 64 random PPO configurations, suggesting that for this pairing the reduction in sensitivity may not justify the substantial compute and engineering overhead AutoRL imposes.

---


### 221. [PvP: Intent-Conditioned Anomaly Detection Against Tool Poisoning Attacks in Agentic AI](https://arxiv.org/abs/2612.05593)

**<font color=#1a73e8>作者：</font>** Max de Leeuw, Cristoffer Leite, Indika Kumara  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agentic Artificial Intelligence (AI) has shifted from text generators to autonomous systems that can run unsupervised; calling external tools to retrieve information and executing tasks to achieve user-defined goals. While bringing unprecedented automation, they also introduce new security risks. Current defence approaches are insufficient against tool poisoning in the agent's planning phase, which derives a tool/task execution plan: Simple filters (e.g., regular expressions) miss context, agent isolation patterns trust metadata during plan creation, and attack detection methods need access to model weights.
To improve the detection of tool poisoning attacks, this work introduces the first contextual anomaly detection approach for agentic AI planning by building on the Plan-then-Execute (Plan-and-Act) pattern, which separates task planning from its step-by-step execution. We first operationalise user intent using sentence embeddings and k-NN clustering, allowing the contextualisation of user prompts and execution plans. We then evaluate multiple features to quantify tool-name semantics, tool relevance, coherence, and tool frequency in agentic planning. We create a dataset of tool plans with anomalies by building on existing benchmarks and grafting attacks based on the MITRE ATLAS framework. After testing multiple candidate detectors, our selected approach achieves 91.7% True Positive Rate (TPR) at 5.1% False Positive Rate (FPR) with robust generalisation even to new prompts. This shows its viability for detecting tool poisoning in an Agentic AI environment and introduces an architecture that can serve as a foundation for more secure agentic systems.

---


### 222. [Video Representation and Temporal Modeling for Shoplifting Detection in Retail Environments](https://arxiv.org/abs/2612.05594)

**<font color=#1a73e8>作者：</font>** Simone Ricci, Niccolò Biondi, Alberto Del Bimbo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Shoplifting is a persistent retail-security problem that causes financial losses and increases the monitoring burden on store personnel. Automatic shoplifting detection remains challenging because the relevant evidence is brief, heterogeneous, and often confined to small hand-object interactions that are partially occluded in retail CCTV footage. This paper presents a system-level study of the representations and temporal models used for this task. We first compare a privacy-oriented, pose-only pipeline with a full-frame video pipeline that couples video foundation models with temporal anomaly scorers. We then investigate the effects of representation and temporal modeling by comparing two modern video foundation models and six scoring architectures. We validate our study on three heterogeneous shoplifting datasets and evaluate both frame-level discrimination and video-level behavior. We observe that full-frame video representations outperform the evaluated pose baseline on a specific dataset, which may be attributed to body occlusion and pose-estimation errors. Across our experiments, different video foundation models exhibit a sensitivity-selectivity trade-off. The scorer architecture comparison shows that the downstream scoring architecture materially affects system performance. We conclude with practical implications for retail-security deployment and responsible human review.

---


### 223. [SPHENE: Rethinking Oblivious ANN Indexes with Differential Privacy](https://arxiv.org/abs/2612.05609)

**<font color=#1a73e8>作者：</font>** Xiaoyu Han, Ke Yi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Outsourcing large, sensitive vector datasets to the cloud is a common deployment model for approximate nearest-neighbor (ANN) search. Encryption protects data contents, yet access patterns exposed during index operations can still leak information about the underlying records. To mitigate this leakage, oblivious ANN indexes have been developed. While full obliviousness (FO) enforces input-independent access traces, such protection often comes with substantial overhead. This motivates a relaxation that selectively releases index metadata to guide search toward promising candidates, which improves index efficiency under formal privacy guarantees.
We present SPHENE, an ANN index for server-side trusted execution environments (TEEs) that combines differentially private (DP) metadata releases with oblivious record processing, provably achieving differential obliviousness (DO) over TEE-internal and external access patterns. The static inverted-file index uses DPLloyd-based hierarchical partitioning, with DP centroids guiding search over padded posting lists and DP capacities setting scan lengths. Under a fixed lifetime privacy budget, dynamic SPHENE controls noise inflation and expected padding by buffering incoming vectors, reusing geometry between sparse reconstructions, and continually releasing capacities via an adapted Binary Mechanism. On Intel SGX, SPHENE achieves average search speedups of 94.9$\times$ (static) and 89.9$\times$ (dynamic) over the FO baseline, with amortized write costs reduced by at least three orders of magnitude.

---


### 224. [Generate, Track, Match (GTM): Zero-Shot 3D Shape Correspondence via Video Generation](https://arxiv.org/abs/2612.05610)

**<font color=#1a73e8>作者：</font>** Roy Velich, Gal Yona, Noam Rotstein 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dense correspondence between non-rigid 3D shapes remains challenging under large changes in pose and geometry, irregular sampling, and topological noise. In this work, we show that the spatiotemporal prior of a pretrained video model can be repurposed for this task. Our key insight is that a plausible visual transition must preserve the identity of parts as one shape morphs into the other, allowing correspondence to be treated as a by-product of temporal coherence. We introduce Generate, Track, Match (GTM), a zero-shot framework that generates transitions between multiview renderings of coarsely aligned shapes, tracks projected source points through the videos, and unprojects their final pixel locations onto the target geometry. Dense correspondence is then obtained by aggregating the results across views and generation seeds. GTM requires no correspondence-specific training or category-specific template, supports meshes and point clouds, and avoids intermediate 3D reconstruction or deformation fitting. Across standard benchmarks, GTM matches or surpasses the state of the art on TOPKIDS, DT4D intra, and SMAL, and outperforms the comparable point-cloud baseline on FAUST and SCAPE. We further introduce Objaverse-Animatch, a benchmark of complex animated assets, where GTM substantially outperforms all evaluated baselines.

---


### 225. [FirePFN: Fast In-Context Representation Encoding For Scaling Tabular PFNs](https://arxiv.org/abs/2612.05628)

**<font color=#1a73e8>作者：</font>** Felix Koch, Sasa Mladenovic, Marius Lindauer 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tabular foundation models (TFMs) have largely superseded boosted trees on predictive tabular machine learning (ML) tasks. However, their improved predictive performance has come with slower inference times, limiting their scalability to larger datasets. Most proposed approaches to mitigate this issue fail to address its root cause, i.e., the underlying transformer-induced quadratic complexity in the number of rows. Meanwhile, those that tackle row-wise complexity suffer a significant performance drop. This paper introduces FirePFN, the first state-of-the-art open-source TFM that scales linearly in the size of training data. Pre-trained solely on synthetic data, FirePFN performs competitively with alternatives such as TabICLv2 or LightPFN, while yielding the lowest end-to-end inference times and scaling to datasets of up to 450M training rows. FirePFN lands on the Pareto-optimality front of major tabular benchmarks: TabArena, TALENT, BeyondArena, and RamanBench. Its scaling capabilities allow it to conduct inference on more than 10 million training rows in a minute.

---


### 226. [An Evaluation Framework for Agentic AI in Manufacturing Standard Operation and Maintenance Procedures](https://arxiv.org/abs/2612.05633)

**<font color=#1a73e8>作者：</font>** Anastasios Koukas, Shaina Raza, Laura Maruster 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic AI systems are increasingly deployed in manufacturing and maintenance environments governed by Standard Operating and Maintenance Procedures (SOPs/SMPs). As these systems begin to support operational decision-making, evaluating them to ensure that they behave safely, transparently, and in alignment with procedural logic becomes essential. We propose an evaluation approach that aligns with the agentic AI workflow (encompassing a perception, planning, action, and reflection cycle) and maps each stage to operational and technical evaluation criteria relevant to industrial processes. The framework models realistic manufacturing workflows, where errors, uncertainty, and hierarchical decision structures are integral to everyday operations, and embeds evaluation directly within these settings. This work establishes the structure, logic, and metrics needed to systematically evaluate AI-driven agents in industrial contexts, providing a foundation for their reliable integration into manufacturing and maintenance systems and paving the way for future experimental validation and industry adoption.

---


### 227. [One Memory, Three Interfaces: Aligned Latent Codes for Shared World Memory and the Capacity-Interference Limit](https://arxiv.org/abs/2612.05638)

**<font color=#1a73e8>作者：</font>** Haoxuan Jia, Yang Liu, Yingguang Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World models now keep persistent, geometry-consistent latent memory, but each consumer rebuilds its own copy: a latent cache for video generation, a rendered snapshot for language queries, a token bank for action policies. The same opened drawer is stored three times, and the copies can disagree. Recent "unified" models share a backbone, attention or an action vocabulary, not the memory itself. We propose BindGram, an alignment representation that makes one latent memory readable and writable by a generative, a language-query and an action interface while every backbone stays frozen. The test is cross-interface transfer: memory written through one interface must be read correctly through another. Two results delimit when this is possible. A capacity-interference lower bound shows that below a critical code budget no encoder can drive all three interface distortions to zero; interference is moved, never removed. A transfer bound shows that cross-interface error is at most the adapter's Lipschitz constant times the write-alignment residual, and is tight. In a controlled synthetic domain, constraining the write side raises cross-interface consistency from chance to 0.94, while an unconstrained shared store reaches only 0.43. We also evaluate on embodied generation, question answering and manipulation benchmarks.

---


### 228. [The Post-Learning Era Has Arrived: Design of Nonlinear Imaging Operators by Mathematical Reasoning at Scale](https://arxiv.org/abs/2612.05644)

**<font color=#1a73e8>作者：</font>** Diego Marcondes, Ulisses Braga-Neto  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We are entering a post-learning era where algorithms will again be reasoned mathematically rather than simply learned from data. This revolution is made possible by the mathematical reasoning powers of AI at scale. Computer vision is the best known example of an area where interpretable operators derived from mathematical models have been replaced by black-box operators learned from data. In this paper, we show that a virtual lab of AI agents, which we call the AI-Morphologist, can successfully design nonlinear imaging operators by mathematical reasoning without trained models. A director agent derives an operator from a model of the images and of the phenomena they depict. Independent agents review its mathematics and empirical evidence, propose bolder ideas and bring domain knowledge, in rounds overseen by a human. A writer agent then explains, proves and corrects the final operator, and predicts where it is expected to fail. We apply the framework to two detection problems: suspicious calcification clusters in mammograms, and landmines in drone images. In both, the lab designed a transparent operator, in about 12 hours of reasoning with a frontier model, that was competitive with state-of-the-art neural networks trained on the same data. The mammography operator missed no woman with a suspicious region in the test set, and the landmine operator reached an average precision close to that of the best network, beating it in the frames taken from higher up, where the mines appear smaller. Every file produced by the labs is released, so each run can be audited and future labs can build on it, accelerating research in mathematical imaging.

---


### 229. [ICE: One Input Corrector for Many Frozen Models Across Unseen Domains](https://arxiv.org/abs/2612.05649)

**<font color=#1a73e8>作者：</font>** Xintao Pang, Wei Li, Sihan Huang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Segmentation models often degrade under imaging shifts in unseen domains, yet requiring each predictor to absorb these shifts through its own parameters or internal representations ties robustness to individual weights. Rather than adapting every deployed model separately, decoupling imaging-shift adaptation into the shared input space allows multiple frozen experts to reuse one structure-preserving correction without overfitting to a single architecture. We introduce ICE, an Input Corrector for frozEn segmenters trained on source-domain data with feedback from a small set of heterogeneous frozen representative experts. ICE first corrects shifted inputs against a fixed primary-source reference under structure-preserving constraints. It then calibrates a shared decoder and per-image blending gate using source pixel annotations and multi-objective gradient coordination across the representative experts. At inference, each image or video frame is corrected once without target-domain optimization and passed directly into the native pipelines of unseen frozen experts. For cardiac, breast, and thyroid ultrasound, separately trained correctors improve Dice in 102 of 104 external combinations across held-out architectures including CNNs, Transformers, state-space models, and video networks, with mean gains of 5.79 to 20.34 percentage points. On natural-image salient object detection (SOD), the framework improves maxF in 30 of 32 external combinations across eight held-out configurations, with a mean gain of 1.17 percentage points.

---


### 230. [Biomedical Self-Supervised Learning using Sequential and Action-Conditioned Prediction: A Proof of Concept in Histopathology](https://arxiv.org/abs/2612.05651)

**<font color=#1a73e8>作者：</font>** Linus Schilpp, Angelo Jovin Yamachui Sitcheu, Thomas Lautenschlager 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-supervised foundation models for biomedical imaging are typically trained with non-sequential objectives that encourage invariance between augmented crops or predict missing content within a limited spatial resolution or range. This paradigm can be limiting for biomedical images, where diagnostically relevant structure often depends on relationships across widely different spatial extents and resolutions. We investigate sequential, action-conditioned prediction as an alternative self-supervised pretraining objective for biomedical imaging. As a proof of concept, we adapt seq-JEPA, originally developed for natural images, to 256x256 px histopathology images by extending its action space with zoom, and introduce seq-JEPA-dense, which predicts the next representation for every step in the sequence. Under the same per-crop augmentation distribution and with one run per method, seq-JEPA-dense improved tissue classification accuracy in the aggregated linear-probe evaluation from 88.3% to 91.9%, narrowing the gap to SimCLR, which achieved 93.3%. Both sequential variants recover a held-out crop from the preceding crops and the relative action leading to it at roughly twice the chance rate within the same image, indicating that the prediction depends on the action; whether position, zoom, or both drive this remains to be isolated. These results provide proof-of-concept evidence that sequential, action-conditioned self-supervision can be adapted to histopathology by extending its action space with zoom, yielding representations that approach a contrastive baseline, a first step toward its investigation as a self-supervised approach for extended biomedical images such as whole-slide images.

---


### 231. [Unimodal, Calibrated, and Order-Aware: A Deep Architecture for Reliable Ordinal Regression](https://arxiv.org/abs/2612.05653)

**<font color=#1a73e8>作者：</font>** Guy Ben Razon, Daniel Bazar, Jonathan Svirsky 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Ordinal regression is a supervised machine learning technique aimed at predicting the value of a discrete dependent variable with an ordered set of possible outcomes. It is often hindered by a trade-off between respecting the inherent order of classes and producing calibrated probability estimates. While methods based on maximum likelihood generally perform well in terms of calibration, they disregard the ordinal nature of the labels. Conversely, Optimal Transport explicitly models this order but generates poorly calibrated outputs. To resolve this conflict, we propose UnicornNet, the first approach to address all three critical properties while guaranteeing unimodality: it leverages an optimal transport (OT) loss to model the ordinal structure, employs a novel accuracy-preserving procedure that encourages well-calibrated probabilities, and incorporates an architectural design that enforces unimodality of the output distribution, a key inductive bias for many real-world ordinal regression tasks. On six real-world image benchmarks and a tabular dataset, UnicornNet matches or improves upon recent deep ordinal regression models on both accuracy and calibration metrics, while enforcing unimodality. Our code is available at this https URL.

---


### 232. [CoReSplat: Coverage-Aware Scaffold Refinement for Feed-Forward 3D Gaussian Splatting](https://arxiv.org/abs/2612.05662)

**<font color=#1a73e8>作者：</font>** Haoren Zheng, Ruisi Zhao, Zechuan Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Query-based feed-forward 3D Gaussian reconstruction enables flexible primitive placement with a fixed query budget. Its effectiveness depends on allocating these queries to cover image observations and aggregating multi-view evidence through appropriate geometric relationships. We present CoReSplat, a Coverage-Aware Scaffold Refinement framework with two complementary designs. Angular Coverage Sampling (ACS) constructs a depth-derived scaffold by prioritizing large angular gaps across input views, promoting more even image-space coverage. Scene-Ray Geometric Attention (SRGA) uses Scene-Ray RoPE to encode relative scene layout through global positions in self-attention and query-image correspondence through camera-local directions in cross-attention, complemented by an angular bias. Queries refine Gaussian positions through 3D offsets scaled by local scaffold spacing, and the predicted centers update spatial references for appearance retrieval. This couples geometric refinement with evidence aggregation while maintaining a fixed primitive budget. On DL3DV-Benchmark, CoReSplat achieves the lowest LPIPS among evaluated methods in both pose-conditioned and pose-free settings with 2, 4, and 12 input views. In the pose-conditioned setting, it leads all three metrics at every input-view count and improves PSNR by 1.19-1.72 dB over the strongest baseline. Project page: this https URL

---


### 233. [Spiked-Wishart Predictive QDA with Empirical-Bayes Prototype Projection for Exemplar-Free Class-Incremental Learning](https://arxiv.org/abs/2612.05668)

**<font color=#1a73e8>作者：</font>** Jia-Rui Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Exemplar-free class-incremental learning (CIL) requires learning disjoint classes sequentially without storing past samples. Analytic continual classifiers avoid catastrophic forgetting via closed-form estimation on fixed or first-session-adapted Vision Transformer features. However, existing analytic CIL methods face two core limitations: homoscedastic ridge and prototype-replay classifiers ignore class-specific covariance geometry and inject pseudo-replay variance that breaks task-order invariance, while linear-space heteroscedastic classifiers forfeit nonlinear kernel separability, require manual shrinkage tuning, and suffer from finite-sample rare-class norm bias. We propose Spiked-Wishart Predictive QDA with Empirical-Bayes Prototype Projection (SW-EBP), a single-stage, replay-free analytic CIL classifier. In an Oracle Approximating Shrinkage (OAS) random-feature space, SW-EBP pairs Random-Matrix-Theory BBP-DGJ ($L_{\mathrm{ent}}$) spiked-covariance QDA with effective-dimension Bayesian predictive marginalization to model heteroscedastic geometry while removing rare-class plug-in bias, and fuses this generative log-density with a deterministic $C \times C$ Empirical-Bayes prototype Wiener filter calibrated into identical nat units via exact canonical Fisher SNR trace matching. Accumulating strictly additive sufficient statistics with canonical class ordering guarantees algebraic task-order invariance under fixed features with no per-dataset shrinkage tuning. Across 12 benchmarks (3 seeds, 36 runs) and multiple first-session adaptation regimes, SW-EBP outperforms state-of-the-art analytic CIL methods (83.99% mean Last Accuracy across 5 standard datasets; 12/12 wins over concurrent low-rank QDA), cuts task-order drift by 7x-28x ($\le 0.017\%$), and yields a half-state variant surpassing full baselines at 1.66x speed.

---


### 234. [SCULPT: Selective Class Unlearning with Layerwise Projection Transformations](https://arxiv.org/abs/2612.05678)

**<font color=#1a73e8>作者：</font>** Mahdieh Mirmahdi, Mahalakshmi Sabanayagam, Hemanth Saratchandran 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Class-level machine unlearning aims to remove learned information about one or more target classes while preserving performance on the remaining classes. However, existing unlearning methods are commonly evaluated through output-level predictions, which may not reflect the information retained in intermediate representations. A model can stop predicting a forgotten class while its internal representations remain largely unchanged. In this work, we introduce Selective Class Unlearning with Layerwise Projection Transformations (SCULPT), a projection-based framework that addresses forgetting at both the output and representation levels without updating model parameters. SCULPT progressively applies orthogonal projections across depth, using an objective that rewards lower margins for target classes and penalizes changes to logits for retained classes. Across vision and vision-language settings, experiments on CIFAR-10 and ImageNet-1K show effective single- and multi-class unlearning, with strong forgetting and retention performance compared to existing methods. Beyond output-level forgetting, SCULPT reduces forget-class recoverability from intermediate representations, addressing a limitation of classifier-level unlearning.

---


### 235. [DREP: Diffusion Response and Evolution Profiles for Multivariate Time Series Anomaly Detection](https://arxiv.org/abs/2612.05681)

**<font color=#1a73e8>作者：</font>** Xu Su, Tao Jin, Guohao Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multivariate time series anomaly detection (MTSAD) is essential for the reliable monitoring of complex systems. Although diffusion models have shown strong potential in modeling complex temporal patterns, existing diffusion-based methods still derive anomaly scores mainly from final or aggregated reconstruction and imputation errors. Such endpoint-oriented criteria compress the diffusion process into output discrepancies and may overlook discriminative response evolution across intermediate states. To address this limitation, we propose DREP, a Diffusion Response and Evolution Profiling framework for MTSAD. DREP uses DDIM inversion to construct deterministic trajectories from data to noise and retains predicted noise responses from multiple diffusion states. It further introduces timestamp-preserving Trajectory Response Profiles and Trajectory Evolution Profiles to characterize response patterns across diffusion states and changes between adjacent states, thereby preserving temporally localized trajectory evidence. The resulting representations are modeled against normal diffusion behavior to produce anomaly scores. Extensive experiments on five real-world datasets show that DREP achieves the best average F1 performance among the compared methods, demonstrating the effectiveness of diffusion-state evolution as anomaly evidence for MTSAD.

---


### 236. [Punctum: Selective Token Extraction and Evidence Adaptation for AI-Generated Video Detection](https://arxiv.org/abs/2612.05684)

**<font color=#1a73e8>作者：</font>** Haojin He, Hao Tan, Zichang Tan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> AI generated video detection aims to distinguish synthetic content from real videos. Dense readout aggregates features from pretrained visual encoders into video level representations. However, processing the full token grid mixes subtle temporal cues with redundant scene content, increasing downstream costs and diluting discriminative evidence. To address these challenges, we introduce Punctum, a framework that integrates with a range of pretrained image and video backbones to select the most informative subset of tokens and adapt contextual features for video detection. To identify these tokens while accounting for spatial displacement, we design a spatiotemporal token selection module that prioritizes locations with large residuals after local feature matching across adjacent time slices. To strengthen the temporal cues at these locations, we develop a context-guided evidence adaptation module that refines selected features and uses global video context to guide their fusion across encoder layers. From these fused features, we learn a video representation using labeled source videos and apply real reference scoring in the resulting feature space, treating local deviations from real training representations as evidence of generation. Experiments show that Punctum requires only 1.4% of tokens for downstream readout to outperform readout using all tokens and uniform sampling with the same token budget, while consistently improving detection across multiple pretrained visual encoders.

---


### 237. [Search Pathology Diagnosis for Automated Discovery](https://arxiv.org/abs/2612.05687)

**<font color=#1a73e8>作者：</font>** Alistair Cheong Liang Chuen, Zerui Chen, Soham Raychaudhuri 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated Discovery Systems (ADSes) search for solution artifacts that optimize a task-specific metric. They are usually compared on the score of their best artifact, which reveals little about pathologies in the search. Reading the search trace can motivate targeted fixes and explain whether a change helped. We therefore introduce the provenance hypergraph, a system-agnostic abstraction for ADS search traces. A node is a generated solution; a directed hyperedge points from a set of prior solutions to the new solution they could have influenced. On this hypergraph, we define detectors that locate and count two search pathologies: redundant rediscovery (RR), an exploration failure, and poorly grounded next steps (PGNS), an exploitation failure. We release five meta-evaluation datasets for grading detector implementations, and nanodiscover, an open re-implementation of TTT-Discover. On the Erdős minimum overlap problem, the detector readings helped us design a memory intervention that reaches the baseline's final score with 28% fewer solutions on the mean curve of three runs, and diagnose a second intervention that failed.

---


### 238. [ML-2DGS: Real-Time 2D Gaussian Image Fitting for Individual Targets via Learned Gradient Dynamics](https://arxiv.org/abs/2612.05695)

**<font color=#1a73e8>作者：</font>** Simon Tibensky, Marek Vanco, Gregor Rozinaj 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Two-dimensional Gaussian splatting provides an explicit image representation that renders efficiently, but fitting a previously unseen image still requires costly optimization for that target. We present ML-2DGS, a learned optimizer that retains feedback from differentiable rendering while replacing long generic optimization trajectories with a short sequence of rollouts conditioned on gradients. Starting from deterministic content-aware initialization, each rollout renders the current Gaussian state, differentiates its reconstruction loss, and applies a shared transition to the position, anisotropic scale, rotation, and color of every primitive. A compact model with two rollouts initializes, fits, and renders 30k Gaussians at 512x512 in 13.94 ms (71.72 FPS); the same checkpoint processes 105k Gaussians at 1280x720 in 22.55 ms (44.34 FPS). Under matched initialization, rendering, gradient computation, state constraints, and budget, the learned transition improves PSNR over AdamW by 1.23 dB after two gradient evaluations and by 2.76 dB after eight. A separately trained variable horizon model extends the quality versus latency range and reaches 42.93 dB in 0.895 s under a fixed cap of 50 rollouts with incumbent selection based on the objective. These results demonstrate real-time construction, rather than only real-time rendering, of Gaussian image representations for individual targets.

---


### 239. [Adaptive Feature Selection in CNNs through a Novel Feedback Mechanism](https://arxiv.org/abs/2612.05712)

**<font color=#1a73e8>作者：</font>** Chandan J, PS Sastry  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Convolutional neural networks (CNNs), which have achieved significant success in various visual tasks, are inspired by the architecture of the mammalian vision system. However, unlike CNNs, the visual cortex contains a substantial number of top-down or feedback connections. Inspired by this, recent research has investigated incorporating feedback mechanisms into CNNs. In this paper, we propose a novel feedback mechanism called 'Image-Specific Feature Selection (ISFS)' that leverages feedback to utilize only a relevant subset of filters for the given image. The proposed method operates in two passes: (i) a first feed-forward pass produces an initial prediction and a high-level representation (ii) feedback generator uses these signals to generate channel-wise binary gating signals that modulate features in a second pass, which produces the final prediction. Thus the network, in effect, chooses appropriate features for each image. Through extensive simulations, we show that the feedback improves performance both in terms of better accuracy and improved confidence calibration in classification. We show through simulations using multiple data sets and multiple architectures that the performance of ISFS is better than the state of art methods. We also discuss some interesting aspects of this image specific feature selection mechanism.

---


### 240. [GeXCo: Geometry-Aware World Model Conditioning for Biplanar X-ray-to-CT Reconstruction](https://arxiv.org/abs/2612.05724)

**<font color=#1a73e8>作者：</font>** Daniele Molino, Camillo Maria Caruso, Filippo Ruffini 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing a three-dimensional computed tomography from a pair of two-dimensional chest radiographs could bring volumetric information to low-cost, point-of-care settings. However, the problem is severely ill-posed, and existing methods trained under pixel-fidelity objectives tend to yield blurry, anatomically generic volumes. We present GeXCo, a latent diffusion framework whose conditioning encoder is a self-supervised world model pretrained with a joint-embedding predictive objective: a view-predictor learns to transform the representation of an anchor radiograph to that of the same patient at different target angles, producing features that encode both viewing geometry and patient identity. A geometry-aware fusion module lifts the two orthogonal encoded views into a three-dimensional latent grid along the known projection rays, and a rectified-flow denoiser, conditioned on this volume, synthesizes the reconstruction. On paired chest imaging from CT-RATE (in-distribution) and from LIDC-IDRI and RadChestCT (out-of-distribution), the method remains within 0.5 dB of the best competitor in volumetric PSNR while outperforming all compared methods on realism, anatomy and pathology metrics. On CT-RATE, it improves Frechet Radiomic Distance by 16%, anatomical segmentation Dice by 12.5%, and mean Average Precision by 8% over the strongest competitor, with consistent gains on both out-of-distribution datasets. A controlled, matched-capacity ablation identifies world-model pretraining and geometry-aware lifting as complementary contributors to these gains.

---


### 241. [A2O: Asset-to-Occupancy for Vision-Only Semantic 3D Occupancy Auto-Labeling](https://arxiv.org/abs/2612.05727)

**<font color=#1a73e8>作者：</font>** Konyul Park, Daehun Kim, Joonwon Choi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-only automatic annotation has emerged as a scalable alternative to LiDAR-based manual labeling for 3D semantic occupancy. However, existing methods struggle to recover complete object geometry under occlusion and limited viewpoints, producing incomplete labels for downstream occupancy learning. In this paper, we propose Asset-to-Occupancy (A2O), a novel automatic annotation framework that leverages image-to-3D models to obtain complete object geometry in dynamic driving scenes. Since the generated assets already provide the full shape of each object, the remaining problem is to determine their metric scale and pose in the scene, which we address in a coarse-to-fine manner. Specifically, Surface-Anchored Asset Alignment (SA$^3$) initializes the scale and pose of each asset from the partially observed surface, and Asset-Level Gaussian Optimization (ALGO) refines its pose through image-space supervision and its scale through temporal consistency, preserving the generated shape. Structure-aware Occupancy Splatting (SOS) then voxelizes the aligned assets together with the static scene, giving priority to objects and keeping a thin ground surface. On the Occ3D-nuScenes benchmark, A2O achieves state-of-the-art annotation quality among camera-only methods, outperforming the previous best method by 5.64\% mIoU. Furthermore, an occupancy model trained on A2O-generated labels outperforms its counterpart trained on existing auto-generated labels by 3.74\% mIoU.

---


### 242. [Beyond the Decision Boundary: Explaining Anomaly Detectors through Counterfactuals](https://arxiv.org/abs/2612.05739)

**<font color=#1a73e8>作者：</font>** Long Tuan Vo, Minh Tri Doan, Xuan Khoa Hoang Thai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Counterfactual explanations for anomaly detection aim to identify changes that make an anomalous instance acceptable to a detector. However, crossing the decision boundary does not necessarily produce a counterfactual consistent with normal data. To this end, we propose Normal-Anchored Chart Reconstruction for Explanations (NACRE), a model-agnostic framework that incorporates local normal-data geometry into counterfactual generation. NACRE constructs overlapping, bounded local charts from normal observations and reconstructs search proposals through these charts before evaluating their validity and quality. Experiments on 20 datasets with three anomaly detectors and eight baselines show that NACRE achieves full validity on all evaluated datasets and the best overall scores for Density, Distance, RMS, and Normality. The ablation results indicate that chart-based candidate generation and neighborhood locality account for the main gains. The held-out results suggest that NACRE generates counterfactuals that better reflect the local structure of unseen normal observations.

---


### 243. [Synthetic Corruptions Understate Class-Wise Conformal Failures under Real Shift](https://arxiv.org/abs/2612.05740)

**<font color=#1a73e8>作者：</font>** Nagasai Vegur, Mohit Mahendra Bhasme  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Class-wise conformal prediction promises that a segmentation model's prediction sets contain the true class with a chosen probability for every class. The promise assumes that test images resemble the calibration images, and its robustness is usually checked with synthetic corruptions such as noise, blur or simulated fog. We ask whether such checks predict real shift, such as adverse weather, night and new countries, across convolutional and transformer models. They do not. Under real shift, coverage collapses for some classes while average coverage still looks acceptable, and at the same per-image error rate real shift costs far more class-wise coverage than synthetic corruption. Most of the extra error is a change in which classes the model confuses, often over whole regions, and it follows new scene content rather than image degradation. This points to a simple repair: calibrating on other real domains plus about twenty labelled target images brings class-wise coverage to within about three points of its target at the set size of an oracle. A one-sided bound explains what remains, and no assumption-free method can do much better with so few labels. The failure and the repair carry over to aerial land-cover images.

---


### 244. [When Does Separable Structure Pay? Restriction Cost and a Predicted Crossing Size in Noise-Weighted Reconstruction](https://arxiv.org/abs/2612.05764)

**<font color=#1a73e8>作者：</font>** Dowling Wong, Markus Klute  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multichannel detectors can reconstruct pulses by projecting noise-whitened records onto a learned subspace. Restricting that subspace to a channel-by-time product, so that channels share temporal shapes, cuts parameters (191 versus 2268 in our pulse-template example) but can exclude channel-dependent shapes. When does the restriction pay at training size $N$? In coordinates whitened by the true noise covariance, the restricted-minus-unrestricted risk splits exactly into an approximation cost and two estimation terms. The cost has a lower bound, computable before any fit from the clean-signal second moment, that is zero exactly when the optimum is separable. For a positive cost, a first-order expansion predicts a crossing size $N^\star$ below which the product subspace should win. On a simulated pulse-template generator, $N^\star$ was computed from the best-found product optimum and fixed before the confirmation fits; in two geometries restriction won at $N^\star/4$ and $N^\star/2$ and lost at $2N^\star$ and $4N^\star$, as prespecified. On a fixed-spectrum generator, Kronecker shrinkage beat both classes at strongly nonseparable optima and lost at separable ones. On measured MEG noise with injected signals, restriction won for separable signals as preregistered, but the crossing test was inconclusive and two predictions carried over from simulation failed. Amplitude and energy resolution were not measured. $N^\star$ is thus a design-stage forecast, computable from a simulator and a noise model; empirical selection is still needed once data exist.

---


### 245. [Multi-Camera for Multi-Illuminant White Balance](https://arxiv.org/abs/2612.05766)

**<font color=#1a73e8>作者：</font>** Sara Lumbreras-Navarro, David Serrano-Lozano, Michael S. Brown 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-illuminant white balance from a single image remains challenging because recovering per-pixel illumination is highly ill-posed. The rear cameras on most smartphones offer an opportunity to address the problem with multiple images of the same scene. The extra views provide two complementary cues: wider fields of view that reveal light sources outside the primary view, and different spectral sensitivities that yield distinct responses to the same surface under the same light. We introduce a multi-view transformer that fuses all views with one joint attention block and performs per-pixel white balance of a designated primary view. The model needs no registration and handles any number of views at a fixed parameter count of just 164K, independent of the number of input views. Lacking multi-camera data with per-pixel ground truth, we simulate such data from an existing mixed-illuminant dataset. On simulated and real multi-illuminant camera pairs, our method reduces mean angular error by 25--35\% over the best multi-camera baseline. Code and data will be released upon acceptance.

---


### 246. [Enhancing global subseasonal forecasts with the multi-clock generative model Rescene-S2S](https://arxiv.org/abs/2612.05767)

**<font color=#1a73e8>作者：</font>** Minjong Cheon  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Subseasonal-to-seasonal (S2S) forecasts two to six weeks ahead support agriculture, energy and disaster management; however, both operational dynamical ensembles and compact data-driven models have struggled to provide skillful forecasts at week 3 and beyond. Here we develop Rescene-S2S, a multi-clock generative model that combines a slow clock, which generates week means in the latent space of a geophysical autoencoder, with two fast clocks that step the full 1.5 deg atmospheric state on the grid, to predict the week-3 to week-6 mean anomalies of the global atmosphere. Rescene-S2S is significantly better than the ensemble mean of the 50-member extended-range ensemble of the European Centre for Medium-Range Weather Forecasts (ECMWF) in all 48 global comparisons of root-mean-square error and anomaly correlation for six variables on the 91 issue dates of 2022, and it raises the week-3 anomaly correlation of 2-m temperature from 0.548 to 0.687. It also has a lower root-mean-square error than the machine-learning model FuXi-S2S for every variable and lead, and its 64-member ensemble has higher decile-event Brier skill than both ensembles for every variable verified at every lead. We further perform oracle, ablation and initial-information denial experiments, which show that week-3 skill is inherited from the synoptic evolution of week 2 and that the spatial pattern of weeks 5-6 comes from the tropical atmosphere and sea surface temperature. This study highlights Rescene-S2S as an accurate and efficient tool for subseasonal prediction, trained on 40 years of reanalysis with two to three graphics processing units.

---


### 247. [Z-Twin: From Anatomy Atlas to Physics Simulation of the Human Body - Contracting Soft-Tissue Muscles Produce Functional Movement](https://arxiv.org/abs/2612.05768)

**<font color=#1a73e8>作者：</font>** Tim Unger, R. James Cotton  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human digital twins require models in which anatomical structures relate to physical function. We propose an anatomy-first approach that starts from an open anatomical atlas (Z-Anatomy) and progressively gives its structures mechanical function. As a proof of concept, we implement a GPU-accelerated, volumetric, physics-based finite element (FEM) model of both lower limbs. Hill-type muscle forces act as fibre-direction stress in its soft-tissue elements and reach the bones through them, so that force transmission and muscle deformation are coupled. The model is driven either kinematically, with prescribed joint motion, or by its muscles, activated by a reinforcement-learning policy trained on a fast simplified version of the model and applied unchanged to the volumetric body. In kinematic walking the tissue mesh stays intact (at most 3 inverted elements per muscle, attachment gaps <= 1.4 mm). In muscle-driven walking, the volumetric model walks 4.9 m in 7 s without falling at 111 steps/min (reference 109), tracking hip, knee and ankle within 8.5, 8.6 and 9.0 deg RMSE. Simulation takes 4.6-16 min per simulated second on one GPU. This work demonstrates the feasibility of an anatomy-first concept for digital twins, a first step towards anchoring physics-based models from different fields of human physiology to the same anatomical structures, so that they can be combined into one harmonised, modular digital twin.

---


### 248. [Chance-Constrained Flow Optimization](https://arxiv.org/abs/2612.05770)

**<font color=#1a73e8>作者：</font>** Zifan Wang, Riccardo De Santi, Michael M. Zavlanos 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Adapting pre-trained diffusion and flow models to optimize downstream utilities is central to their real-world deployment. Existing steering methods typically optimize average rewards or impose constraints on average properties. However, downstream requirements often concern the probability of generating samples that meet particular criteria, which cannot be represented by average rewards or constraints. To address this gap, we propose Chance-Constrained Flow Optimization (CCFO), a distributional steering framework that maximizes expected reward while explicitly controlling the probability of constraint satisfaction. For such a constrained optimization problem, we theoretically derive a closed-form expression for the optimal dual variable, which allows to directly characterize the optimal distribution. This characterization decomposes CCFO into a scalable two-stage procedure: a lightweight dual variable estimation and a single entropy-regularized fine-tuning step via a specific pseudo-reward. By decoupling dual estimation from model fine-tuning, CCFO achieves a computational cost comparable to that of standard expected-reward fine-tuning methods. Experiments on 2D illustrative examples, high-dimensional text-to-image generation, and protein sequence design establish that CCFO achieves better reward feasibility tradeoffs than state-of-the-art baseline methods.

---


### 249. [CommonsWire: A Maintained, Rights-Checked Corpus of Openly Licensed News in 50 Languages](https://arxiv.org/abs/2612.05772)

**<font color=#1a73e8>作者：</font>** Obada Kraishan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Research on news text often rests on articles that cannot be shared, because most publishers keep the copyright in their work. Some newsrooms release their articles under Creative Commons licenses or into the public domain, but collecting them at scale raises questions that a license tag does not answer: which license applies on a given date, which articles a publisher republished from others, whose name the credit must carry, and what happens when an article is corrected or removed after it was collected. CommonsWire is a full-text corpus of openly licensed news built around those questions. Version 0.3.0 holds 297,287 articles (141.8 million words) in 50 languages from nine publishers and 62 sources, published from 2001 to 2026. Each row carries its own license and the credit line its publisher asks for. A source enters only after its publisher's own pages are read against a four-point rule, and a registry of 151 publishers and language editions keeps the page, the date and the exact words behind every verdict. Rules applied by code hold back 44,206 articles and have left out 3,827 third-party items, and every hold and drop is counted. The corpus is maintained: weekly versions add new articles, replace corrected ones and drop removed ones, and a changes file records the history of each article. A dated comparison with two other lists of openly licensed news shows how a publisher's current pages can differ from a list's tag. The data, the code and the registry are public.

---


### 250. [A Traceable, Machine-Checkable RACI Matrix for the Lifecycle of Predictive, Generative and Agentic AI Systems](https://arxiv.org/abs/2612.05774)

**<font color=#1a73e8>作者：</font>** Hernan Huwyler  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Before an AI agent acts, name the person who can stop it. If the answer is a committee, shared inbox, or "the business", accountability is not clearly assigned. This paper presents a traceable, machine-checkable RACI (Responsible, Accountable, Consulted, Informed) workbook for predictive, generative, and agentic AI. Practitioners can filter and adapt it to their organizations. The workbook separates 27 company-wide governance responsibilities from 158 project- and process-specific activities across ten lifecycle stages, from business case to retirement. It uses 18 roles and assigns one Responsible role and a different Accountable role to each activity. A single inventory includes applicability flags for all three AI system types; each activity is marked Yes or Conditional for each type. These flags support review but do not constitute separate, validated type-specific inventories. The inventory does not fully specify prompt and output-safety governance, tool authorization, bounded agent actions, or agent-specific stop and rollback. Five structural rules check assignment completeness and the separation of assurance from delivery. The released matrix passes these checks and can be rechecked after local adaptation. Passing demonstrates structural consistency, not actual authority, audit independence, or compliance. A crosswalk links each of 38 in-scope ISO/IEC 42001 Annex A controls to at least one matrix record, providing a starting map rather than proof of control effectiveness. The Excel workbook and validator are openly archived. Practitioners should test the matrix against actual organizational charters and decision rights, asking who can approve, escalate, or stop the work and whether that person is Accountable. Naming an owner does not create authority; the matrix helps make that gap visible before a system acts.

---


> [!TIP]
> 当前位于：**201-250**（第 5/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-323](./part-07.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
