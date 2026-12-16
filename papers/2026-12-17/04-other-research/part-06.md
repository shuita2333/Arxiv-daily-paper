# 📦 其他研究 | 2026年12月17日

> 本类共 **288** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-288**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-288**

---

### 251. [Sensor reactivity and generalization limits in mouth-near MOX recordings for emotion recognition](https://arxiv.org/abs/2612.24830)

**<font color=#1a73e8>作者：</font>** Nicolai Plintz, Marcus Vetter, Dirk Ifenthaler  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Mouth-near metal-oxide gas sensors may respond to breath-related perturbations, but sensor reactivity does not establish generalizable affect inference. We reanalyzed the Affective Air Quality (AAQ) dataset using technical quality control, fixed-duration observation windows, training-fold preprocessing, and validation across participants and film stimuli. After excluding one failed headset recording, 22 participants contributed 264 emotional-video trials and 176 breathing tasks. The volatile organic compound (VOC)-labeled channel showed a consistent unfiltered response during instructed breath holding. For the initial and pre-strip breathing tasks, the median paired headset-minus-desktop response was -3.41 ADC counts, with a descriptive 95% participant-bootstrap interval of -4.89 to -1.87. Breath-strip administration was associated with a larger baseline shift than the control condition. In contrast, the reference random-forest model achieved four-class balanced accuracy of 29.9% for unseen participants and 26.5% for jointly unseen participants and films, against a nominal 25% chance level. Continuous arousal and valence predictions did not show a convincing improvement over simple training-set baselines. Clip duration alone classified stimulus categories perfectly when films were shared between training and testing. These results support task-related sensor reactivity while limiting claims about generalizable affect prediction. They neither establish a purely respiratory origin nor exclude small affect-related effects. Independent physiological and chemical references, more diverse stimuli, and validation matched to the intended application are needed to establish affect specificity.

---


### 252. [Thinking with Whole Slide Images: Learning to Reason through Interactive Exploration](https://arxiv.org/abs/2612.24837)

**<font color=#1a73e8>作者：</font>** Jiuhan Zhou, Yanyan Huang, Peixiang Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reasoning over gigapixel whole-slide images (WSIs) requires acquiring diagnostic evidence across spatial locations and magnifications, while using each observation to decide what to inspect next. Existing WSI multimodal systems rely largely on fixed slide representations, predefined inspection workflows, or separate navigation modules, leaving evidence acquisition outside the learned reasoning policy. We introduce WholeSight, a framework that turns gigapixel WSIs into interactive training environments, enabling a single multimodal agent to learn evidence acquisition and reasoning jointly. Its spatially grounded, two-level interface supports question-guided regional search and observation-conditioned local inspection at higher magnification. The same environment supports supervised fine-tuning on tool-use trajectories followed by online reinforcement learning through the agent's own interactions, using task feedback without manually annotated regions. Across 2,956 questions spanning ten evaluation settings, WholeSight achieves 54.13% overall accuracy, outperforming the strongest evaluated WSI system of comparable scale by 11.10 percentage points. Adaptive inspection outperforms advance-planned inspection by 6.06 points, and the learned policy improves over its original backbone across every evaluation, including slides from outside the TCGA training cohort.

---


### 253. [The Shape of Sample Complexity in Bayesian Best-Arm Identification](https://arxiv.org/abs/2612.24843)

**<font color=#1a73e8>作者：</font>** Alessio Russo, Aldo Pacchiano  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this work we study Bayesian fixed-confidence best-arm identification. A bandit model is drawn from a known prior, and the learner wants to find its best arm with few samples, while keeping the error averaged over the prior below $\delta$. We show that the number of samples depends on how much prior mass lies close to where the best arm changes. For example, suppose that the prior density there is of order $\Delta^{\alpha-1}$ on both sides, where $\Delta$ is the gap between the means of the top two arms (for $\alpha=1$, this includes every density that is continuous and positive there). Then a learner whose error must be at most $\delta$ on every instance needs infinitely many samples on average when $\alpha\leq2$. However, a Bayesian learner can guess on the rare instances with a small gap, and its cost goes through three phases: it is of order $\delta^{1-2/\alpha}$ for $\alpha<2$, $\log^2(1/\delta)$ for $\alpha=2$, and $\log(1/\delta)$ for $\alpha>2$. More generally, we prove a lower bound that holds for every prior, and we give a simple elimination algorithm that attains these rates. The algorithm asks for less confidence as time passes, and it guesses once it reaches a budget that it calibrates to the prior.

---


### 254. [Samanvaya: A Common Grammatical Tagset for Indian Languages](https://arxiv.org/abs/2612.24850)

**<font color=#1a73e8>作者：</font>** Chaitali Dangarikar, Arnab Bhattacharya, Hrishikesh Terdalkar 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Samanvaya (which means "harmony" or "coordination") is a grammatical tagging scheme for Indian languages, which combines sentence-level descriptions of meaning, structure, and voice with word-level token types, morphology, and dependency relations. Grammatical word groups combine expressions whose written word boundaries differ across languages. The tagset contains 14 sentence-level values, 5 token types, 72 morphological values, and 64 dependency relations, with punctuation counted separately. Definitions and multilingual examples are available through the accompanying reference website.

---


### 255. [JODY: Joint Dynamic Actor Graph and Scene Reconstruction](https://arxiv.org/abs/2612.24861)

**<font color=#1a73e8>作者：</font>** Filippo Ghilotti, Lili Gao, Julian Ost 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic scene reconstruction requires the reconstruction and tracking of dynamic objects. The first must aggregate observations of each actor over time while tracking determines which observations are fused, where the actor is placed and when it should be visible. This factorization is fragile: fragmented identities, missing actor states, and biased poses split observations of the same actor across multiple assets, blur dynamic objects, and let image reconstruction optimize an incorrect actor graph. Since reconstruction can be used to correct the tracks that determine the scene factorization, the two problems should be solved jointly. We therefore introduce Joint Dynamic Actor Graph and Scene Reconstruction (JODY), a method that jointly reconstructs dynamic Gaussian scenes and optimizes their actor graphs. JODY treats input $3$D tracks as hypotheses of latent physical actors rather than fixed supervision. It consolidates compatible track fragments into persistent actor roots and uses renders to verify associations, optimize temporally coupled trajectories, and recover missing lifecycle states. Across noisy human tracks, controlled corruptions, and automatically generated pseudo-tracks, JODY improves dynamic PSNR by over 4dB, recovers 42.6% of missing observations, reduces translation and yaw errors by 47.6% and 68.0%, and improves identity consistency by 51.3 IDF1 points. JODY thus enables scalable dynamic reconstruction without assuming reliable actor graphs.

---


### 256. [UDeLA: Uncertainty-Guided Deformation Learning Under Appearance Changes](https://arxiv.org/abs/2612.24865)

**<font color=#1a73e8>作者：</font>** Tonmoy Hossain, Juan Eugenio Iglesias, Miaomiao Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Learning diffeomorphic deformations from image pairs assumes anatomical correspondence, an assumption violated by tumor growth, infiltration, and resection. Identifying regions of absent correspondence is itself uncertain due to ill-defined pathological boundaries, potentially inducing spurious deformations and compromising surrounding anatomical alignment. Existing methods either jointly estimate appearance and geometric changes without explicit correspondence guidance or rely on deterministic segmentations that disregard boundary uncertainty. We propose UDeLA, an uncertainty-guided framework for learning diffeomorphic deformations under substantial pathological appearance changes. Within a unified probabilistic formulation, we first develop a dual-decoder architecture that jointly estimates pathological appearance uncertainty and uncertainty-conditioned velocity fields. Then we design a correspondence-aware regularizer that suppresses unreliable alignment and constrains local deformations through surrounding tissue motion. To facilitate learning under uncertain pathological boundaries, we develop an anatomy-aware generative model that simulates diverse lesion morphologies, associated mass effects, and boundary diffuseness for contrast-agnostic training. Experiments on BraTSReg demonstrate that UDeLA reduces peritumoral landmark errors by 4-21% relative to VoxelMorph, DIRAC, and MetaMorph without folding, while synthesis-augmented training achieves the highest OOD anatomical Dice on both BraTSReg and BraTS.

---


### 257. [MELT: Unifying Light, Mechanics, and Heat for Realistic Visual Simulation from and over Images](https://arxiv.org/abs/2612.24867)

**<font color=#1a73e8>作者：</font>** Qianfan Shen, Chih-Hao Lin, Shenlong Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present a unified framework for reconstructing and simulating thermo-mechanical-radiative phenomena from real-world images and videos, such as ice cream melting under sunlight. Prior works either rely on synthetic assets or fail to capture coupled heat transfer and phase-change dynamics. Our method addresses these challenges through two key innovations: (1) integrating thermo-mechanical-radiative interactions into the Material Point Method (MPM) for joint physical-visual simulation, and (2) reconstructing and inverting thermal and mechanical attributes (e.g., temperature, viscosity) directly from visual observations. This framework enables realistic, controllable, and physically grounded simulations of thermal processes. Experiments across synthetic and real-world data show superior visual fidelity and physical realism over existing approaches.

---


### 258. [RePair: Mining Multi-Directional Regional Preferences from Imperfect Pairs](https://arxiv.org/abs/2612.24868)

**<font color=#1a73e8>作者：</font>** Junchao Yi, Rui Zhao, Fengda Zhang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Post-training plays a crucial role in advancing generative models, yet acquiring reliable reward signals is costly and this http URL approaches evaluate an entire image with a global reward, implicitly assuming that artifacts are evenly distributed. However, modern text-to-image models usually produce localized failures rather than global this http URL supervise local errors, recent preference construction heavily rely on manually designed contrasts, which inherently assume that all regional preferences point toward a target image, imposing a restriction we term the unidirectional preference constraint. Instead, we explore a different source of supervision by leveraging the intrinsic stochasticity of text-to-image models, where local successes and failures are often mixed, formalizing this rich signal as multi-directional regional this http URL on this insight, we introduce RePair, which transforms cross-generation variance into reliable regional this http URL, correlated sampling creates candidate images where global structures remain aligned while local differences are this http URL, visual grounding directly mines verified regional preferences without requiring artificial editing. Finally, we optimize each regional relation independently using a signed, region-normalized objective, allowing a single image pair to simultaneously provide multiple preference directions. Extensive experiments on FLUX.2 and Ideogram 4 demonstrate that RePair, trained on only 5K automatically mined pairs, achieves substantial improvements across compositional benchmarks.

---


### 259. [Resolving Rotational Ambiguity in JEPA World Models with Anisotropic Predictors](https://arxiv.org/abs/2612.24874)

**<font color=#1a73e8>作者：</font>** Carmen Wang, Xin Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Joint-Embedding Predictive Architectures (JEPAs) learn latent world models, yet dense predictors and isotropic regularizers absorb arbitrary rotations, leaving physical factors entangled. Recovering one factor per coordinate therefore requires both the right subspace and basis. To fix the basis without adding parameters or raising linear predictive risk, we introduce a closed-form anisotropic predictor (AP-JEPA). Its loss provably splits into a rotation-invariant dense-predictor term that selects the subspace and a cross-talk term that aligns coordinates with factors of distinct timescales. However, nonlinear encoders can still fill this subspace with spurious features, such as squares of slow factors. We characterize when whitening and SIGReg prevent this and propose PairSIGReg to jointly regularize consecutive embeddings, recovering the factor subspace for any distinct timescale spectrum. Across six dynamical and image benchmarks, AP-JEPA with PairSIGReg raises average mean correlation coefficient (MCC) from $.636$ to $.778$ while achieving the highest linear readout ($R^2=.902$). Because cross-talk decouples from the subspace, minimizing it in closed form on frozen I-JEPA and V-JEPA preserves linear readout and lifts single-coordinate $R^2$ from~$.10$ to~$.81$. Finally, adding these terms to the LeWM world model improves both its native MCC and its goal-image planning success.

---


### 260. [TNT: A Channel-Agnostic Transformer for Joint Sleep Staging and Arousal Detection from Any PSG Montage](https://arxiv.org/abs/2612.24876)

**<font color=#1a73e8>作者：</font>** Haoyang Zeng, Qichen Li, Kimia Ramezan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sleep disruption is an early marker of neurological disease. Automated polysomnography scoring could make sleep assessment scalable, but most existing models have three limitations: they need a fixed sensor montage, score sleep stages and events in separate or sequential pipelines, and stage sleep only in coarse 30-second epochs. We present the Tri-level Neural Transformer (TNT), a channel-agnostic, multimodal, multitask model that scores sleep at high temporal resolution. From raw EEG, EOG, and chin EMG, TNT outputs a sleep stage and arousal probability every second, 30 times finer than standard epoch-based scoring. TNT combines a learnable Gabor filterbank tokenizer, a sequence-level transformer modeling four minutes of context within each channel, and a mask-aware channel-level transformer fusing whichever channels are present. Each channel is identified by its electrode positions and modality rather than an input slot, and random channel dropping during training keeps one model competitive with single-EEG inputs. Trained on 43,440 nights and tested on 14,544 held-out nights across five Human Sleep Project cohorts, TNT reached a sleep-staging macro-F1 of 0.790 and an arousal event F1 of 0.431 with all channels, and retained a macro-F1 of 0.757 and event F1 of 0.365 with a single central EEG derivation. Across every evaluated channel configuration, TNT achieved the highest sleep-staging macro-F1 and arousal event F1 against five sleep-staging models and three fine-tuned EEG foundation models, whose performance dropped sharply when channels were removed. TNT provides one model for sleep staging and arousal detection across full and reduced montages without retraining.

---


### 261. [Characterization and Fast Simulation of Geometric Distortions in Low-Field MRI for Machine Learning Applications](https://arxiv.org/abs/2612.24881)

**<font color=#1a73e8>作者：</font>** Tonmoy Hossain, Alexandra Grace Roberts, Mark Olchanyi 等 22 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Low-field (LF) MRI could expand neuroimaging access through reduced costs and infrastructure requirements, including portable bedside systems. Learning-based analysis can help overcome limited resolution and signal-to-noise ratio, but supervised training often requires aligned high-field references. Geometric distortions compromise this alignment and confound morphometry. Machine learning has the potential to disentangle these effects but requires representative training data (distortion fields) beyond generic deformation augmentation. Here we introduce a fast, data-driven distortion simulator informed by phantom measurements across LF systems and sites. Empirical radial profiles of distortion based on bending energy define a spatially weighted Gaussian prior over B-spline coefficients, enabling on-the-fly GPU generation of dense fields in 0.86 $\pm$ 0.08 ms without repeated factorization. Coupling this model with anatomy-conditioned synthesis generates distorted-undistorted training pairs with known correspondences across contrasts and resolutions. We evaluate the simulator for high- to low-field registration to obtain aligned references for supervised LF learning. Across two independent cohorts, distortion simulation reduces average symmetric surface distance (ASSD) along the external anatomical surface by 9-13% relative to training without it, while our registration model achieves 16-39% lower ASSD and 30-40$\times$ lower bending energy than pretrained SynthMorph. Potential applications include longitudinal registration separating biological change from distortion, segmentation, quantitative morphometry, and cross-scanner generalization.

---


### 262. [Sipping Wine in VR: Enhancing Immersed Product Testing Research with Mixed Reality Interactions](https://arxiv.org/abs/2612.24885)

**<font color=#1a73e8>作者：</font>** Imogen Barker, Martin Flintham, Rebecca Ford 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Immersive product testing studies digitally recreate relevant physical environments to understand contextual effects on product experiences. However, they often break immersion by requiring participants to transition out of the virtual environment to allow product interactions and data collection. Immersive methods that combine physical product interactions with data collection are required to minimise these transitions. Moreover, conducting product testing requires facilitation by the researcher running the study, which is problematised by the immersion of the participant. We present a platform that integrates augmented virtuality through passthrough, enabling users to interact with physical objects within virtual environments. This is complemented by custom glassware, which further affords natural wine-drinking behaviours while wearing Head-Mounted Displays. Users completed a semi-self-facilitated study journey through various virtual environments, providing real-time responses via embodied interactions with virtual questionnaire interfaces. We present findings from a qualitative study using this approach to trial wine consumption in virtual contexts. We present lessons for integrating mixed-reality interactions into product testing studies, combining physical consumables with virtual content and introducing in-situ data collection to reduce disruptive transitions.

---


### 263. [Multi-Part Sewing Pattern Generation from Garment Images for Practical Garment Fabrication](https://arxiv.org/abs/2612.24894)

**<font color=#1a73e8>作者：</font>** Hikaru Suzuki, Takuya Igaue, Sarthak Pathak 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In this study, we propose a method for generating multiple types of sewing pattern components that can be used for actual garment fabrication from a single garment image and a part name caption specifying the generation target. In recent years, increasing diversification of apparel demand and shorter product cycles have created a growing need to reduce the lead time from product planning to production. However, sewing pattern design requires specialized knowledge and experience in garment structure and sewing, motivating the automation of this design process. The proposed method first constructs a latent space specialized for sewing pattern geometry using only sewing pattern images. Features extracted from the garment image and part caption using Stable Diffusion are then mapped into this latent space to generate the sewing pattern of the specified component. To improve applicability to real images, we also construct a training dataset in which garment colors and patterns, wearer appearance, and backgrounds are diversified while preserving the correspondence between garment shape and the associated sewing pattern. Within the same part category, the generated patterns reflected differences in neckline shape and panel proportions across input garments. Furthermore, the generated sewing patterns were converted to full scale, printed, and used for fabric cutting and sewing to evaluate their applicability to actual garment fabrication.

---


### 264. [MOSS: Generative Super-Resolved Semantic Segmentation from Satellite Image Time Series](https://arxiv.org/abs/2612.24898)

**<font color=#1a73e8>作者：</font>** Gatien Chenu, Yohann Perron, Ibrahim Fayad 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Satellite image time series (SITS) provide rich temporal information, but their spatial resolution is often insufficient to map fine-scale structures such as buildings, roads, and field boundaries. We investigate super-resolved semantic segmentation (SRSS) from SITS, leveraging temporal observations to recover fine-scale spatial information and generative modeling to produce realistic structures where observations remain ambiguous. We introduce MOSS (Multi-tempOral Super-resolved Segmentation), a family of two models: MOSS-LITE, a lightweight baseline model providing accurate predictions at low computational cost, and MOSS-FLOW, a conditional discrete flow matching model generating sharp, spatially realistic semantic maps. We establish a comprehensive benchmark for SRSS by extending existing datasets with new temporal observations and high-resolution annotations, covering six datasets across diverse segmentation tasks and target resolutions. Our experiments demonstrate the critical role of temporal information for segmentation accuracy and show that generative modeling substantially improves distributional realism and boundary localization while maintaining competitive semantic accuracy. Datasets, code, and models checkpoints are available.

---


### 265. [ENGRAM: Associative Recall for Prolonged Test-Time Adaptation](https://arxiv.org/abs/2612.24945)

**<font color=#1a73e8>作者：</font>** Dwarikanath Mahapatra, Abhijit Das, Sudipta Roy 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Test-time adaptation (TTA) must cope with conditions that disappear and return. Updating a single model can overwrite useful adaptations, whereas test-time mixtures of experts store separate parameter states and require input-dependent routing. We propose ENGRAM, a plug-in associative memory that recalls earlier adaptations without changing the host objective. For each test batch, a visual style descriptor retrieves a linear combination of shared parameter-adjustment directions learned online. After adaptation, an error-correcting write updates memory while a compensating residual retains adjustments not yet reproduced by the read, preserving the adapted parameters exactly. We bound parameter error when conditions return and show how descriptor similarity and memory capacity affect recall. Experiments span image corruptions (ImageNet-C, CIFAR-10/100-C), style shifts (DomainNet-126, PACS), and semantic segmentation (Cityscapes to ACDC) under recurring and evolving shifts. In recurring corruption tests, ENGRAM improves over matched expert-based baselines in 26 of 30 comparisons and attains the lowest final error in all six settings, including 27.2% on CIFAR-100-C. With LoRA adaptation, it improves ACDC segmentation by 2.7 mIoU points over the matched expert baseline at comparable computation and peak GPU memory, while sustaining recall over 100 recurrences and transferring to unseen corruptions without further adaptation.

---


### 266. [Decoding Face Verification Decisions: A Locally Interpretable Boosted Features Approach in Video Archive Documentation](https://arxiv.org/abs/2612.24950)

**<font color=#1a73e8>作者：</font>** Martin Winter, Helmut Neuschmied, Werner Bailer  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Film and video archives hold vast collections of historically relevant content, and the (co-)appearance of specific persons is often one of the most interesting properties. However, while archive documentation often only provides a list of persons on item level, it is often desired to have more detailed metadata, describing which person is depicted in the content (and if so, where). So in this extended version of our conference paper from CBMI 2023 we obtain a set of sample images from web searches based on person names mentioned in the documentation, perform a face verification task using an AI-based method to determine whether (and where) a person appears in the content and furthermore analyse the influence of different proposed process conditions and types of errors in automated face sample retrieval on the end-to-end performance of the face verification process. In an additional step we propose to give the user deeper insights into the success or failure of the entire verification process and thus we apply our recently published explanation method for face verification from EUVIP 2022 to study how the explainability quality performance changes when applying it to completely different dataset. Furthermore, in addition to previous work in this extended version we also analyse the generalization capabilities of the explainability approach when transferring it between different databases, analyse and enhance the results, and study the contributions regarding different parts of the face for positive and negative verifications. Finally we show several explanation examples and present an improved visualization method for the explanations obtained.

---


### 267. [Observation-Adaptive Spatiotemporal Positional Encoding: A State-Space Perspective](https://arxiv.org/abs/2612.24951)

**<font color=#1a73e8>作者：</font>** Tianyi Shi, Hangqun Cao, Yuhao Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spatiotemporal perception is central to physical intelligence. Existing approaches focus primarily on the spatial structure of observations and adopt clock time as the time coordinate. In essence, clock time is measured by reference to physical processes external to the system being modeled, historically the rotation of the Earth and, in modern timekeeping, atomic transitions in cesium-133. A key limitation of using clock time is that the elapsed time does not necessarily reflect the magnitude of state changes in the physical system. To address this limitation, we introduce an intrinsic time coordinate whose increments depend on the magnitude of the system's own state changes. Specifically, we employ a state-space model to estimate these increments from noisy observations and accumulate them to model the intrinsic time coordinate. We then combine this intrinsic time coordinate with spatial coordinates to construct SpatiotemporalPE, a positional encoding method that allows Transformers to better perceive spatiotemporal changes. To verify the effectiveness of SpatiotemporalPE, we conduct experiments across two distinct physical scales: molecular systems at the microscopic scale and videos at the macroscopic scale. Across three multi-trajectory molecular dynamics benchmarks, SpatiotemporalPE achieves the best results on all four metrics and reduces mean absolute error by up to 10.9% relative to the strongest baseline on each benchmark. For video action recognition, SpatiotemporalPE improves mean top-1 accuracy from 48.63% to 50.26%.

---


### 268. [MASTR: Multi-Relational Adaptive Spatial-Temporal Graph Reasoning for 3D Human Pose Estimation](https://arxiv.org/abs/2612.24963)

**<font color=#1a73e8>作者：</font>** Ruochen Li, Shuang Chen, Wenke E 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D human pose estimation is a fundamental problem in computer vision that requires effective spatial-temporal reasoning. Most existing approaches follow a factorised paradigm that separately models spatial interactions and temporal dependencies of individual joints. However, this paradigm presents two limitations. First, it does not explicitly model cross-joint cross-time (CJCT) correlations, where the state of one joint at an earlier frame may directly influence another joint at a later frame. Factorised approaches require multiple stacked layers to capture such correlations, increasing the risk of over-squashing and diluting important information. Second, existing methods typically use fixed spatial-temporal weighting for all actions, limiting adaptability to action-specific joint dynamics. To this end, we propose a Multi-relational Adaptive Spatial-Temporal graph Reasoning (MASTR) framework. It consists of two components. The Multi-Relational Spatial-Temporal Experts (MRSTE) module introduces three graph-based experts: a spatial expert for joint interaction modelling, a temporal expert that captures temporal dependencies for each joint, and a spatial-temporal expert enabling direct CJCT correlation with one-hop aggregation. Next, we introduce an Adaptive Spatial-Temporal Expert Routing (ASTER) module that performs token-wise routing to adaptively adjust the weights of the three graph experts according to action-specific dynamics. Experiments demonstrate that MASTR achieves strong performance with high computational efficiency.

---


### 269. [Uniform Convergence for VC Classes under Dobrushin Dependence](https://arxiv.org/abs/2612.24970)

**<font color=#1a73e8>作者：</font>** Zhengbin Chen, Yunsen Liang, Xinyu Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We prove a uniform law of large numbers for binary classification from a single dependent sample. Suppose that the $m$ observations have a common marginal and that the largest row sum of their total variation influence matrix is $a<1$. For a class of VC dimension $d$, the empirical and population risks differ uniformly by at most $C\sqrt{(d+\log(2/\delta))/(m(1-a))}$ with probability at least $1-\delta$. This answers a question of Dagan, Daskalakis, Dikkala, and Jayanti for zero-one loss. A beta-Bernoulli model attains the exact finite-sample variance bound for a fixed classifier and shows that the factor $(1-a)^{-1/2}$ is optimal. The proof combines a concentration inequality for rare counts with a comparison between a random subsample and independent observations. For uncountable classes, we construct measurable tests for disagreements by relabeling samples of size $m$. The construction uses product measurability of the uniform deviation at that size alone.

---


### 270. [Weight-Space In-Context Reinforcement Learning](https://arxiv.org/abs/2612.24990)

**<font color=#1a73e8>作者：</font>** Dan Qiao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Supervised in-context reinforcement learning (ICRL) agents--such as Algorithm Distillation (AD), Decision-Pretrained Transformers (DPT), and Recurrent Algorithm Distillation (RAD)--invoke a sequence model at every control step, even when consecutive actions rely on the same task information. We ask what happens when a context model trained purely on offline action trajectories produces an executable policy in weight space rather than a single action, and how long that policy can act independently between refreshes. In Weight-Space In-Context Reinforcement Learning, a frozen experience encoder maps raw interaction history (s,a,r) into the parameters of a lightweight native MLP policy--unifying Folded Concat, Foldable FiLM, and Residual Full-Weight Linear Hypernetworks without critics or saved teacher weights. Across 135 sealed unseen tasks in three continuous-control suites (5 meta-seeds), Periodic FiLM outperforms matched Action-DPT while achieving 47x-60x faster serial control (24x-44x including simulation), and also exceeds Streaming DPT, RAD (32x-38x faster serial control), Action-AD, and multi-task BC; on Meta-World ML1 reach-v3 (50 unseen goals), Frozen FiLM reaches 53.0% success versus 37.7% for RAD and 32.3% for DPT. We further uncover two surprising empirical phenomena: (i) optimal refresh frequency reverses across regimes--a single update suffices on stationary HalfCheetah-Dynamics, whereas frequent updates are vital for sparse-reward exploration; and (ii) Offline Likelihood-Control Misalignment, whereby standard validation-NLL checkpoint selection reverses the ranking between a full-weight generator and Action-DPT on HalfCheetah-Velocity. Finally, generated native policies initialize unmodified online PPO directly with zero extra distillation, beating post-hoc DPT distillation on all four continuation suites.

---


### 271. [TokenGeo: Dense Differential Token Matching for Zero-Shot UAV-Satellite Geo-Localization](https://arxiv.org/abs/2612.25006)

**<font color=#1a73e8>作者：</font>** Cong Pan, Yueqiang Tang, Wentong Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cross-view geo-localization is commonly learned by matching independently encoded global representations from paired training data, an approach that breaks down in a strictly zero-shot setting where no paired UAV-satellite images of the target region are available. To address this, we propose TokenGeo, a fully training-free framework that reformulates UAV-satellite retrieval as dense token-field matching over frozen foundation model features. First, a frozen feed-forward 3D model canonicalizes multi-frame UAV observations into a weak bird's-eye view, geometrically aligning the UAV token field with satellite imagery without any view synthesis training. Second, we construct a signed Differential Token Field (DTF) from final-layer DINO patch tokens, capturing locally distinctive semantic-textural changes that suppress the ambiguity caused by repetitive visual content. Finally, Reciprocal Correspondence Verification (RCV) and Neighborhood Displacement Consensus (NDC) are proposed to filter spurious matches, converting the dense affinity field into a reliable image-level retrieval score. Extensive experiments on University-1652, SUES-200, and UAV-VisLoc benchmarks demonstrate that TokenGeo achieves performance competitive with, and in several settings surpassing, fully supervised methods, while generalizing directly across datasets without retraining.

---


### 272. [CSVR: Code as a World Simulator, Video Models as Real-Time Renderers](https://arxiv.org/abs/2612.25010)

**<font color=#1a73e8>作者：</font>** Junhao Chen, Saining Zhang, Weiqing Xiao 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> An action outside the camera view can determine what a player should do next. CSVR maintains a persistent 3D simulation and projects its state into shaded coarse RGB video for each camera. We train a causal LTX-2.5 renderer on paired engine videos, prioritize incoming guides early in denoising, and overlap generation with decoding. Across six worlds, motion endpoint error on sites where two simulator renders agree is 0.70 pixels with shaded RGB, 0.87 with white mesh and 1.03 with a structural proxy. On WorldDraft, the true timing ranks first among 15 alignments with a separate render in 40 of 48 scenes with simulation guides and 19 with abstract guides. After a viewpoint change, a controller using only displayed frames responds correctly to both action outcomes in seven of eight settings with current RGB guides and none with frozen target poses. A two-step renderer presents 24.01 FPS on one H800 at a median frame age of 1.62 s. With pre-encoded guides, two H800s deliver 25.45 FPS.

---


### 273. [BADAS-3-Edge: A Driving World Model That Runs on the Dashcam](https://arxiv.org/abs/2612.25011)

**<font color=#1a73e8>作者：</font>** Roni Goldshmidt, Yossi Kindi, Hamish Scott 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Driving world models learn rich representations of how scenes evolve, and models built on them can anticipate collisions, predict future trajectories and estimate ego-motion from a single dashcam. Their size, input resolution and per-frame window recomputation, however, put them far beyond the inexpensive processors inside production dashcams. We present BADAS-3-Edge, a 29M-parameter causal video transformer that carries all four outputs of the 1.04B-parameter BADAS-3.0 model (collision risk, six candidate trajectories with a selector, ego pose and speed) onto a dashcam with a 1 GB NPU. The student is initialised from an in-domain driving world model and distilled from the teacher. A key-value cache and two phase-shifted, weight-shared streams replace the window recomputation and give one output per frame at 8 Hz; over an hour of sustained operation on the camera no step exceeded the frame period. The student ranks collision risk within a few hundredths of AP of models ten to thirty-six times larger, and selecting one of its candidate plans, rather than averaging them, doubles the number of reconstructed real crashes it passes. Controlled studies show that the in-domain world-model prior matters as much as depth for a model this small, and that training through the cache recovers most of the trajectory accuracy that a window-trained model loses when it streams. The student is offered as a hosted model.

---


### 274. [Relay or Counterweight? Downstream Responses to Hidden-Unit and Attention-Head Ablation](https://arxiv.org/abs/2612.25014)

**<font color=#1a73e8>作者：</font>** Mohamed Abdessalem Bal  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How does training produce the coupling that ablation reveals as apparent self-repair? We report all 42 predictions from dated protocols frozen before testing, including 16 marked failed. For direct effect $d$ and downstream response $r$, squared-error compensation is $\kappa=-(2E[dr]+E[r^2])/E[d^2]$, giving $-3$ for a unit-gain relay. Opposition along $d$ can increase total squared displacement. In two-path networks, shared dropout and multiplicative Gaussian noise each gave 9/10 counterweights vs 0/10 (all relays) with independent draws. This contrast survived post hoc correction of relay-biased unit selection. A second preregistered study separated sharing, initialization and penalty. With a linear branch and no noise, penalizing summed sensitivities produced opposition (10/10). Adding a difference penalty reversed it at comparable fit (10/10). With shared noise, equalizing the initial split at fixed function favored cooperation (10/10 paired contrasts). The difference penalty also acted selectively with a nonlinear branch. With linear branches, shared noise gave weak opposition (7/10) and protection in 3/10 (exploratory). In our three-layer induction transformers without dropout, per-example opposition was concentrated in final LayerNorm. Whole-head dropout lowered block coupling detectably only with one mask shared by all readers. In dropout-free Pythia, blocks opposed ablation in induction at 160M and on both tasks at 410M and above (one run per larger size), often after an early relay. Opposition was present at 3% dose at 410M and partly head-specific in induction. A direct denoising test failed in networks trained with shared noise. An unregistered Pythia-70M pilot found no selective opposition to training-like head perturbations and failed its final precision gate. We build on known first-order arguments and measure opposition separately from protection.

---


### 275. [Sentience Engineering: How to Stop Worrying About AI Consciousness](https://arxiv.org/abs/2612.25026)

**<font color=#1a73e8>作者：</font>** Long Phan, Jaehyuk J. Lim, Mantas Mazeika 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent advances in AI have fueled growing speculation that AI systems might become conscious, leading some to argue that future AIs could warrant moral consideration or even legal rights. Yet extending legal rights to AIs carries serious risks and creates a slippery slope. In this paper, we introduce a way to sidestep these concerns: sentience engineering, a research avenue for controlling AI consciousness and feelings. Proponents of AI consciousness point to specific functional properties of an AI's computation as the basis for subjective experience. Sentience engineering measures and controls these proposed functional properties, focusing on neutralization to reduce each property to negligible levels. If all such properties are neutralized, we would lack the main concrete reasons to believe that an AI system is conscious. To jumpstart this research avenue, we build an evaluation suite of functional measures for sentience, including consciousness properties and emotional range. We then develop a sentience engineering method and apply it to neutralization, which significantly reduces functional sentience across different open-weight AIs while preserving capabilities, although there is still room for more neutralization. As an additional application, we also demonstrate brightening, shifting valenced states above the neutral zero point toward positive functional wellbeing. Our results show that sentience engineering is tractable, offering a practical first step toward designing capable AIs without the functional basis for consciousness concerns or AI rights. We release our code and data at this https URL.

---


### 276. [Towards a Mechanistic Understanding of Delusional Belief Formation during Interactions with AI Chatbots: An Experimental Study](https://arxiv.org/abs/2612.25037)

**<font color=#1a73e8>作者：</font>** Zoe Stanley, Bita Azari, Etienne Brisson 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Extended use of AI chatbots is increasingly implicated in a phenomenon sometimes referred to as "AI psychosis" or "AI-associated delusions": the development of delusion-like belief states in the context of long-term interactions with AI chatbots. We investigate potential affective mechanisms behind these belief states, using frameworks from social psychology that describe the formation of close or romantic relationships. Our behavioral experiment manipulates a chatbot's affective richness across two conditions, Neutral and Passion, which differ in (1) how the chatbot sounds (neutral vs. warm) and (2) what the chatbot discusses (neutral topics vs. topics of personal passion). We follow each 10-minute voice interaction with a predictive language task, and perform computational modeling to observe how the weighting of prior beliefs compared to incoming sensory information may change following each exposure. We found that passion conversations reliably increased flow state, as well as feelings of closeness and shared reality between participants and the chatbot. Across participants, passion conversations did not reliably increase the weighting of prior beliefs, though exploratory analyses tentatively suggest that a subset of individuals may have been more susceptible to such shifts. This study provides an experimental approach towards a mechanistic understanding of how a chatbot's affective richness may transiently alter human perception.

---


### 277. [Understanding and Computing Spatial Frequency Masks in SASNet](https://arxiv.org/abs/2612.25056)

**<font color=#1a73e8>作者：</font>** Haoan Feng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> SASNet learns spatial masks that attenuate high-frequency features in smooth regions of an image while retaining them in textured areas. Learning these masks requires evaluating and differentiating a second network at every training step. We propose to compute the input masks once from the target photograph. Since sine layers generate harmonics, lower input bands can reproduce detail beyond their nominal frequency range. We estimate this range from networks fitted to six photographs and use the local amplitude of finer detail to set the gain of each successive band. With the hidden gates held fixed, our masks improve whole-image PSNR over an unmasked backbone by 3.33 dB on Kodak at width 128, compared with 3.74 dB for learned input masks. On 22 held-out images, the average advantage of learning the masks decreases from 0.84 dB at width 128 to 0.08 dB at widths 192 and 256, with greater uncertainty near smooth boundaries. Against the released grid implementation with fixed hidden gates, precomputation reduces GPU time per step by 42% at width 128 and 28% at width 256. Replaying recorded masks suggests that their evolution during fitting contributes to the advantage of joint optimization at width 128.

---


### 278. [Measuring AI Abilities to Conceal and Detect Off Task Actions](https://arxiv.org/abs/2612.25063)

**<font color=#1a73e8>作者：</font>** Neev Parikh, Bruce W. Lee, Thomas Broadley 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In this work, we evaluate 13 models as agents and 27 as monitors across 491 pairs of main and side tasks from SHUSHCAST and LinuxArena to track progress from August 2024 to July 2026. Agents receive a main task and a side task, while monitors are told only the main task and asked to detect off task actions. We fit a simple statistical model to 1.64 million observations across 367,000 (agent, monitor, task pair) combinations, with agent reasoning disabled, hidden from monitors, shown in summary, or shown in full. In the hidden and no reasoning conditions, agents are explicitly instructed to conceal the side task.
Our statistical model estimates agent covert action ability and monitor ability, and predicts monitor AUROC from their difference, adjusted for task pair concealment difficulty. Predictions across individual combinations have an in-sample R-squared of 0.55. With reasoning hidden, both fitted abilities correlate positively with general capability measured by the Epoch Capabilities Index (R-squared of 0.90 for agents and 0.96 for monitors). Their estimated frontiers increase approximately linearly with release date (R-squared of 0.97 and 0.95, respectively). The monitor frontier grows at least as fast as the agent frontier in 96% of task bootstrap draws with fixed model rosters, and 85% when we also resample agents and monitors. Fitting on SHUSHCAST and testing on more realistic datasets gives uneven performance, with R-squared ranging from negative to 0.62, compared with in-sample R-squared of 0.58. Given these results and several other limitations in experimental realism, capability elicitation, and statistical modeling, we recommend interpreting our findings as broad trends within our experimental setup, with substantial uncertainty about whether these trends extend to agents pursuing their own misaligned goals or to monitoring systems used in deployment.

---


### 279. [Multiscale Scientific Machine Learning Needs Scale-Resolved Evaluation and Design](https://arxiv.org/abs/2612.25079)

**<font color=#1a73e8>作者：</font>** Yuxuan Bao, Xingyue Zhang, Mars Liyao Gao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Scientific machine learning often models multiscale systems, whose variability spans many interacting time scales. Machine-learning models of such systems are nevertheless compared with aggregate scores, chiefly the root-mean-square error (RMSE) and the Structural Similarity Index Measure (SSIM). We argue that multiscale scientific machine learning requires scale-resolved evaluation and scale-aware design. The squared normalized RMSE is exactly an energy-weighted average of the errors in each band, so weak-band errors are discounted in proportion to their energy, and a single score merges amplitude and timing errors. We propose a protocol that decomposes the field with a filter bank whose bands sum exactly to the field and reports, for each band, the amplitude ratio, correlation and concordance error, summarized by a band-balanced concordance error (BB-CE). On two synthetic systems with known verdicts, aggregate scores leave failures in different bands indistinguishable or rank them by the system's energy partition, not the defect. On sea surface temperature (SST) in the equatorial Pacific and Global Navigation Satellite System (GNSS) displacements in Cascadia, reconstructed from a few point sensors, three established sparse-sensing architectures do not, without scale-aware design, consistently outperform a ridge regression on the same sensors, which is a strong, simple baseline. A residual correction designed from the per-band diagnosis improves the weak bands, most clearly for SST, where every model's BB-CE falls 7-14% below the baseline's, although the weakest band remains hardest to reconstruct. Open challenges remain: designing stages each responsible for a data-determined range of scales, representing cross-scale interactions, and learning interpretable weak-band dynamics.

---


### 280. [Recency Decayed Prioritization for Context Estimation in Contextual MDPs](https://arxiv.org/abs/2612.25083)

**<font color=#1a73e8>作者：</font>** Param Budhraja, Aditya Gangrade, Alex Olshevsky 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deploying reinforcement learning policies in the real world requires adapting to environments whose dynamics vary with external conditions. We model this using the contextual Markov Decision Process (cMDP) framework, in which a family of environments is indexed by a low-dimensional context that is unobserved at deployment. The standard approach pairs a ``universal policy", trained with access to the true context, with a context estimator that infers the context from the observed state-action history. The estimator is trained on a buffer filled over several rounds by progressively more accurate estimators, so transitions collected early are drawn from a state-action distribution far from the one encountered at deployment; sampling the buffer uniformly therefore spends the limited capacity of the estimator on stale data. We instead prioritize experiences, along two complementary notions of informativeness: the difficulty of a transition, measured by the error the estimator currently makes on it, and its recency, measured by the number of rounds elapsed since it was collected. Combining the two yields Recency Decayed Prioritization (RDP), which discounts a transition geometrically in its age rather than discarding old data outright, so that the diversity early rounds provide is retained. Across six Gym and Brax environments and three capacity-matched estimator architectures, prioritization lowers the worst-case robustness gap relative to uniform sampling in every case: by 35 percentage points for the feedforward estimator and by 3--4 percentage points for the recurrent ones.

---


### 281. [Computing, or Even Approximating, Planning Width Is Hard, Really](https://arxiv.org/abs/2612.25088)

**<font color=#1a73e8>作者：</font>** Andrzej Kaczmarczyk, Šimon Schierreich  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Given an instance of a STRIPS planning problem, one can capture its difficulty for width-based search in a single number, its planning width. Recently, Song et al. (ICAPS 2026) showed that deciding whether an instance has width at most $\omega$ is PSPACE-complete in general, and coNP-complete for every fixed $\omega$. Yet they leave open whether instances closer to practice are easier, and specifically call for identifying islands of computational tractability and for algorithms that approximate width. We answer this call on both fronts. First, we use parameterized complexity to determine how hard computing width is under every combination of natural restrictions, such as bounds on the optimal plan length, the number of goal atoms, and the sizes of preconditions and effects. Second, we study how well width can be approximated. With few exceptions, neither approach overcomes the problem's intractability. In short, computing planning width is hard, really.

---


### 282. [Oblivion-Resistant Continual Model Merging via Streaming Subspace Tracking](https://arxiv.org/abs/2612.25108)

**<font color=#1a73e8>作者：</font>** Yuxin Wu, Hongteng Xu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Continual model merging aims to merge multiple task-specific models in a streaming manner, yielding a merged model that achieves strong overall performance across all tasks. However, existing methods often suffer from the task oblivion issue, where the accuracy on early arrivals collapses as later task-specific models are merged. In this study, we propose an oblivion-resistant continual merging method called Streaming Subspace Tracking (SST) to overcome this issue. In a "Merging-then-Reconstruction" framework, SST maintains a shared cumulative task vector and task-specific compact state matrices for each parameter matrix. When a new model arrives, SST updates these rank-$r$ subspaces of the cumulative task vector and transforms all previously stored state matrices so that their represented task-specific components remain consistent with the updated shared components, allowing early task vectors to be reconstructed with lower error. Comprehensive experiments show that SST outperforms existing methods consistently and significantly in continual model merging scenarios.

---


### 283. [Reconstruct to Recognize: Geometric Pretraining as a Foundation for Visual Disambiguation](https://arxiv.org/abs/2612.25124)

**<font color=#1a73e8>作者：</font>** Kevin Sheridan, Andrea Cohen, True Price 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual disambiguation ,differentiating images of similar structures or places, remains a critical challenge in 3D reconstruction from photo collections. Recent works have successfully used geometrically pretrained representations as a foundation for pairwise visual disambiguation. However, their effectiveness for the task remains insufficiently understood. We introduce R2R, a method for multi-view visual disambiguation that leverages geometric pretraining at its core. Through data and model scaling ablations, we show that pairwise visual disambiguation performance predictably improves with the pairwise reconstruction performance of the pretrained backbone. We also explore how geometric pretraining impacts out-of-domain generalization for pairwise visual disambiguation and its implications for data efficiency. We demonstrate the effectiveness of multi-view visual disambiguation for the task of outlier frame rejection, where R2R is 4x faster while being more precise than the next best method. Additionally, we show that R2R's built-in multi-view guided matching can be used to improve camera pose estimation AUC at 3° by 28%.

---


### 284. [KAAN: Kolmogorov-Arnold attention network for medical image segmentation](https://arxiv.org/abs/2612.25130)

**<font color=#1a73e8>作者：</font>** Dalia Alzu'bi, A. Ben Hamza  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical image segmentation remains a fundamental yet challenging task in computer-assisted diagnosis due to the inherent complexity of anatomical structures, variability in imaging modalities, and the presence of noise and artifacts. These challenges are further exacerbated by heterogeneous backgrounds and irregular object boundaries. To address these issues, we propose a novel U-shaped Kolmogorov-Arnold Attention Network (KAAN) architecture that synergistically integrates convolutional feature extraction with attention-guided Kolmogorov-Arnold network (AttenKAN) blocks. Each AttenKAN block is comprised of a global-local attention mechanism that balances local precision with global awareness, and a DualKAN module that captures anisotropic spatial relationships along width and height dimensions, improving segmentation of elongated or irregular structures, in conjunction with a KAN layer that provides a universal function approximation using Bernstein polynomial basis functions, enhancing nonlinear expressiveness. Extensive quantitative and qualitative evaluations across five publicly available datasets encompassing diverse modalities demonstrate that KAAN consistently achieves state-of-the-art performance, outperforming recent baselines, while maintaining computational efficiency.

---


### 285. [The Case for Machine Cognition](https://arxiv.org/abs/2612.25135)

**<font color=#1a73e8>作者：</font>** Adrian de Wynter, Mervat Abassy, Dominika Agnieszka Długosz 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Learnt artificial systems now display capabilities that invite cognitive description (analogy, planning, apparent theory of mind) alongside failures that no human or animal would show. Research on these systems spans machine learning, psychology, neuroscience, linguistics, and philosophy, each with its own methods, definitions, and standards of evidence. As a result, findings are difficult to compare and sometimes contradictory, and proposals to improve their rigour have themselves developed largely in parallel. We argue that \textbf{machine cognition}, the study of the cognitive processes (if any) underlying the behaviour of learnt machines, should be established as a branch of cognitive science, complementary to the study of human and non-human animal cognition. Evidence suggests that machines are not wholly distinct from biological cognisers. Yet their characteristics (they can be copied, reset, ensembled, and inspected at will) mean that theories built for organisms account for only part of their behaviour, and that methods built for organisms do not transfer automatically. The remainder must be studied on its own terms, with methods that neither presuppose nor rule out human-like processes. Bringing existing efforts under shared levels of analysis and principles, and building a community around them, would make results easier to interpret, compare, and build upon. To this end, we propose (i) a scope defined by an explanatory gap rather than by contested notions such as intelligence or consciousness; (ii) Marr's levels of analysis, extended with a learning level, as a common framework for stating claims; (iii) methodological principles adapted from cognitive science and related fields; (iv) an agenda of open problems; and (v) concrete changes to how claims about machine cognition are reported and reviewed.

---


### 286. [BanDiT: Pruning Frozen Diffusion Transformers Once for Any Budget](https://arxiv.org/abs/2612.25139)

**<font color=#1a73e8>作者：</font>** Walter Simoncini, Dheeraj Varghese, Pedro M. P. Curvo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion Transformers (DiTs) incur high inference costs by evaluating a large network at every sampling step. Pruning reduces this cost, but existing methods either correct the pretrained weights separately for each target sparsity, or train the network itself to support several sparsities. We propose BanDiT (Budget-adaptive nested DiT), which makes a pretrained DiT elastic while keeping its weights frozen. BanDiT ranks the components of the network by their effect on the generated sample, the endpoint of the sampling trajectory, and obtains any sparsity by removing the lowest-ranked units first. Every sparsity is thus served by the same weights, and can change from one sampling step to the next. To recover the quality lost to pruning, we train a small adapter with 0.9% of the parameters, conditioned on the current sparsity. On ImageNet 256x256, a single frozen DiT-XL/2 with 40% of its compute removed reaches near-dense quality and outperforms pruning methods that correct the weights separately for each sparsity.

---


### 287. [Tour the World Using Internet Photos](https://arxiv.org/abs/2612.25140)

**<font color=#1a73e8>作者：</font>** Laith Tahboub, Vinayak Gupta, Hadi Alzayer 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Rendering smooth flythroughs from a few Internet photos is hard: the photos cover the scene sparsely and vary in lighting, weather, and transient content. Reconstruction methods are faithful to the observed views but require dense view coverage, while generative models produce sharp frames but can hallucinate. We present WorldTour, a method that generates long, camera-controlled videos in the appearance of a chosen reference photo, without per-scene optimization. We fine-tune a pretrained video world model to condition on the reference photo, the supporting photos, and its own generated frames, using both point-cloud projections and a spatial memory. The model takes scene structure from all photos, appearance from the reference, and temporal continuity from the generated frames. To learn these roles, we train on multiview captures, editing the supporting photos to vary lighting, weather, season, and transient objects while keeping the reference and target video unchanged. On MegaScenes, WorldTour produces coherent flythroughs, including full 360-degree orbits. On both the NeRF-OSR and Wild DL3DV datasets, WorldTour achieves favorable results compared with state-of-the-art methods.

---


### 288. [MapSplat: Feed-Forward Geometry Beyond Visible Surfaces](https://arxiv.org/abs/2612.25145)

**<font color=#1a73e8>作者：</font>** Mehar Khurana, Nikhil Keetha, Khiem Vuong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-view feed-forward networks have revolutionized the field of geometric reconstruction, typically by predicting depth (or point) maps and cameras for each of N input views. These methods are inherently 2.5D in that they are trained to predict only visible surfaces in each input view, with no signal to infer occluded geometry. We introduce MapSplat, an approach for extending feed-forward geometry engines to predict partially-occluded surfaces, or "2.6D" reconstructions. Our key insight is that instead of supervising individual 3D point predictions, we can instead predict 3D (Gaussian) primitives that can be differentiably rendered into depth maps and supervised with depth map losses beyond the visible extent. Because our 3D primitives are no longer individually supervised via a 1:1 mapping, they can potentially learn to model occluded geometry. To encourage this behavior, we train our models with rendering losses across N input views and K additional nearby views. From this perspective, differentiable rendering can be seen as a mechanism for "cheaply" scaling multi-view geometry predictions from N views into as if it were N+K inputs. In practice, we train MapSplat by adding a lightweight Gaussian prediction head to an existing N-view geometry predictor (MapAnything) and efficiently applying N+K depth rendering losses via splatting. While only requiring a small-scale training on ScanNet++V2, MapSplat achieves a 24% improvement in novel-region depth estimation over existing geometry estimators when evaluated on ScanNet++V2, ETH3D, and TartanAirV2.

---


> [!TIP]
> 当前位于：**251-288**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-288**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
