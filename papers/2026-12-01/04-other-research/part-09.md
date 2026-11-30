# 📦 其他研究 | 2026年12月01日

> 本类共 **485** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**401-450**（第 9/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-485](./part-10.md)

---

### 401. [ABRA-CAD: Geometry-Guided Reconstruction of CAD Solids and Construction Programs](https://arxiv.org/abs/2611.37420)

**<font color=#1a73e8>作者：</font>** Anush Bharathi, Ramanathan Muthuganapathy  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Engineering parts are often shared as meshes, drawings or CAD files without their construction history, so they cannot be edited the way they were designed. Recovering an editable CAD program means finding both the modeling operations and their dimensions. Recent methods train large code generators to predict both. We observe that a boundary representation (B-rep) already contains most of these dimensions: a face outline can serve as an extrusion profile, and a cylindrical face as a hole. Abra-CAD therefore reads candidate tools directly off the faces and searches only for which tools to combine, and in what order. A fast Boolean search tests combinations on points inside and outside the part before running the CAD kernel, and a small learned policy finds programs that this search misses. Meshes and point clouds are first rebuilt into a B-rep by fitting surfaces such as planes and cylinders. When search cannot match the input, the method returns a program that extrudes cross-sections of the mesh. Drawings are carved into a program from their three views. On 748 ABC parts, our programs reach 0.864 mean normalized volume IoU from meshes with this fallback (0.648 from search alone), against 0.672 for CADENA, and 0.744 from drawings, against 0.334 for Ortho2CAD RL. Given the B-rep itself, our programs rebuild 403 of the 748 parts exactly. Surface- and feature-level measures reveal details that volume overlap misses.

---


### 402. [ISIC - Incremental Clustering Software Based on Stochastic Inexact Nonsmooth Optimization](https://arxiv.org/abs/2611.37421)

**<font color=#1a73e8>作者：</font>** Napsu Karmitsa, Jenni Lampainen, Kaisa Joki 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Clustering is a fundamental task in data mining and machine learning, but solving minimum sum-of-squares clustering problems is computationally demanding for very large and high-dimensional datasets. In this paper, we present ISIC, an incremental clustering algorithm based on stochastic inexact nonsmooth optimization. ISIC builds on and modifies the existing incremental clustering framework by introducing two new components. First, it introduces a new greedy starting-point algorithm that directly constructs a promising starting center for each new cluster, avoiding the costly multi-start procedure of earlier incremental approaches and eliminating the need to solve separate auxiliary clustering problems. Second, it employs the novel stochastic inexact limited-memory bundle method (SILMB) as its optimization engine. By explicitly accommodating inexact function and subgradient information, SILMB enables ISIC to better account for inaccuracies introduced by stochastic computations. The resulting incremental approach is designed to produce cost-efficiently high-quality, near-global solutions and provides solutions not only to the final $k$-partition problem but also to all intermediate partitioning problems. This is particularly useful when the optimal number of clusters is not known in advance. We evaluate ISIC on several real-world datasets and compare its performance with clustering methods designed for large and big data. The numerical results demonstrate that ISIC efficiently produces high-quality clustering solutions while reducing the computational effort required by other incremental clustering approaches.

---


### 403. [Native Scalable Memory Models with Transformers](https://arxiv.org/abs/2611.37432)

**<font color=#1a73e8>作者：</font>** Ziyang Xu, Lucia Cascone, Aniello Castiglione 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce Memory Transformer (MeT), a novel method for native visual memory modeling that opens a new scaling dimension for vision Transformers. Its hierarchical memory maintains recurrent states updated from spatial features and returned through residual readouts, making persistent context an intrinsic part of the representation hierarchy. A separate hidden-state width controls memory capacity independently of backbone width and depth, while the retained state remains bounded as the input sequence grows. MeT reveals two complementary scaling trends: increasing memory capacity consistently improves accuracy at a fixed spatial backbone, and larger models deliver further gains at matched memory widths. Studies spanning three model sizes and fifteen capacity configurations demonstrate these gains with compact states and low computational overhead relative to same-size ViTs; per-frame latency remains nearly unchanged during memory scaling. On THUMOS14 and SSv2, MeT-Large outperforms state-of-the-art methods in accuracy, improving mAP and Top-1 accuracy over same-size ViTs by 6.69 and 26.91, respectively, with comparable parameter counts, GFLOPs, and GPU peak. Compared with TRecViT-Large, MeT-Large uses 92.7% less persistent state and provides approximately 3.0$\times$ faster causal framewise inference. MeT establishes native visual memory as an independently scalable architectural resource, opening a direct route to stronger visual models. Project page at this https URL.

---


### 404. [What to Reinforce: Long-Horizon Value-Guided Preference Optimization for Test-Time Adaptation in Vision-Language Navigation](https://arxiv.org/abs/2611.37434)

**<font color=#1a73e8>作者：</font>** Zihao Zhang, Zhoujie Shi, Aming Wu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Test-time adaptation (TTA) enables Vision-and-Language Navigation (VLN) agents to adapt to unseen environments using navigation experience. However, when supervision only indicates whether a navigation attempt succeeds or fails, it is difficult to determine which intermediate decisions should be reinforced or corrected. Successful trajectories may contain inefficient detours, while failed trajectories may include useful decisions. Existing methods primarily rely on local decision signals or episode-level outcomes, making it difficult to capture the long-horizon consequences of actions. To address this challenge, we propose Multi-Horizon Outcome-Consistent Value Adaptation (MOVA), which learns long-horizon navigation values to guide decision-level preference optimization. Multi-Horizon Value Learning leverages verified navigation experience to construct candidate-level supervision across multiple temporal horizons, enabling discriminative long-horizon value estimation without fine-grained action supervision. Building upon these values, Value-Guided Preference Adaptation evaluates the reliability of learned values and translates terminal feedback into decision-level preferences, enabling evidence-grounded hindsight corrections for successful trajectories and differentiated negative preferences for failed trajectories. Experiments on REVERIE, R2R, and R2R-CE demonstrate consistent improvements in navigation success and path efficiency.

---


### 405. [A Retrospective Study of Multiscale Power Residuals and Clear-sky-index Persistence for Four-hour Photovoltaic Forecasting](https://arxiv.org/abs/2611.37438)

**<font color=#1a73e8>作者：</font>** Sun Ze, Zhou Liguo, Xu Yuqing 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An hourly irradiance forecast may miss a power drop recorded by a photovoltaic meter. A four-hour forecast must then decide how much of that departure to carry into each future quarter. Confidence-weighted innovation flux transport (CIFT) measures the signed departure from a shared weather-conditioned power response at past times. It corrects the target-time response with four residual summaries and mixes this estimate with the latest daylight power-to-envelope ratio projected onto the target's solar envelope. We evaluated 16 quarter-hour leads at eight Australian plants and ten Belgian provincial aggregates in three retrospective periods. In eight-epoch matched refits, four residual scales reduced daylight capacity-normalized mean absolute error by 0.21--0.31 percentage points relative to one scale. Adding the solar-index candidate to the tested residual path reduced error by a further 0.45--0.58 points. Unrestricted forward coefficients improved on exponential attenuation in period II. The three-seed CIFT forecast reduced absolute error by 33.6--35.5\% relative to smart persistence. Pooling all 16 leads, three-seed CIFT reduced nMAE relative to LightGBM by 0.207, 0.006 and 0.025 capacity percentage points in periods I--III, and the paired interval separates in period I. The structural refits support carrying recent power information forward, with the benefit of a particular decay law varying across periods.

---


### 406. [Parallel-Parallel Speculative Decoding](https://arxiv.org/abs/2611.37439)

**<font color=#1a73e8>作者：</font>** Michael Hersche, Ilias Mc Auliffe, Nicolas Menet 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Speculative decoding accelerates memory-bandwidth-bound inference of large autoregressive (AR) target models using a small, fast drafter model. Target-latent-conditioned parallel drafters, such as DFlash, currently offer the best accuracy-latency tradeoff, leading to the highest reported speedups. However, latent conditioning still requires executing drafting and verification sequentially, placing drafting latency on the critical path. This limits achievable speedups and prevents effective use of emerging hardware that can support concurrent drafting and verification. We introduce parallel-parallel speculative (PaPaSpec) decoding, which runs a multi-layer latent-conditioned parallel drafter concurrently with verification, hiding drafting latency entirely. The key enabler is a prefix and depth-causal latent conditioning scheme that restricts each drafter layer to only access the target latents computed so far. Hiding drafting behind verification not only removes it from the critical latency path, but also buys the drafter additional time to refine its draft. We exploit this by looping over intermediate layers until new conditioning information arrives, which increases the acceptance length while keeping the drafter size constant. For single-request decoding on H100 GPUs, PaPaSpec accelerates AR generation across seven benchmarks (covering math, coding, and chat) by 3.44-5.98 on average, a 19-31% improvement over DFlash and 9-18% over D-PACE. The gain transfers to vLLM in single-batch (5-10% over D-PACE) and multi-batch servings of up to 16 concurrent requests (1.7-11.1% on SPEED-bench).

---


### 407. [PHANTESA: Projection Harmonizes Anatomical Non-paired Trajectories, Enforcing Subject-specific Alignment for Synthesizing Missing Scans from Brain MRI](https://arxiv.org/abs/2611.37448)

**<font color=#1a73e8>作者：</font>** Yu Deng, Salah Ghamizi, Daniele Perlo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Synthesizing one type of scan from another is usually learned from paired scans of the same subjects, which few cohorts provide. Without pairs, a model can fit the target population but cannot decide which target scan each subject receives. Accordingly, we propose PHANTESA. It learns one time-indexed projection between two flow-based generative models, each trained on one scan type alone, held to the target population and pulled toward a pseudo-target built from the source scan and the target population's statistics alone. We apply PHANTESA where a patient's record lacks one of the scans that a clinical decision reads together, and synthesize the missing scan from the routine MRI for three scan types: amyloid PET to confirm amyloid pathology, T2-weighted MRI (T2) to delineate the edema and infiltrating tumor around a glioma's enhancing core, and a perfusion map to help distinguish treatment effects from tumor progression. We test whether each synthetic scan yields the imaging biomarker of the real scan. On T2 from BraTS, a tumor segmenter reads the whole tumor from PHANTESA's synthetic scan almost as well as from the paired models', and on perfusion from UPENN-GBM its map follows the tumor's blood volume as closely as theirs. Yet on amyloid PET from ADNI and OASIS-3, no model, paired or unpaired, reads amyloid burden from MRI. Even trained on each subject's real target, the projection stays well below the paired models on T2 and perfusion, where the limit is the projection's objective and application. On amyloid PET it comes close to them, and every model is held back because structural MRI does not show the amyloid uptake. Synthesis can therefore grow through a better projection where the routine MRI contains the information of the features that the target scan shows and through an input beyond the MRI where it does not, measured by imaging biomarkers beside image fidelity.

---


### 408. [Mitral-AIM: Interval-Aware Anatomy-Motion Learning for Mitral Regurgitation Detection from B-Mode 4D TEE](https://arxiv.org/abs/2611.37451)

**<font color=#1a73e8>作者：</font>** Wenlong Hou, Tsz Wai Wong, Mingjun Yin 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Mitral regurgitation (MR) results from incomplete mitral valve closure during systole and is associated with heart failure and increased mortality. MR assessment typically relies on Doppler measurements of regurgitant flow. However, accurate acquisition and interpretation of these measurements require substantial clinical expertise. Therefore, we present Mitral-AIM, to our knowledge the first deep learning framework to detect clinically significant MR directly from B-mode four-dimensional transesophageal echocardiography (4D TEE) sequences without Doppler input. The mitral valve occupies a small portion of each 4D TEE frame, temporal changes between consecutive frames are subtle, and systole is particularly informative for MR detection. To address these challenges, Mitral-AIM combines (i) local-global anatomical encoding to capture local detail and global context; (ii) inter-volume motion encoding to independently extract motion cues from frame-to-frame intensity changes; and (iii) interval-based temporal weighting to learn diagnostically informative intervals. Mitral-AIM is trained using only patient-level diagnostic labels, without valve segmentation or cardiac-phase annotations. Experiments on a privately collected dataset showed that Mitral-AIM achieved the highest patient-level AUROC among the evaluated methods ($76.7\pm1.9\%$), 4.4 percentage points above the best baseline. Further analyses demonstrated that the learned temporal weighting aligned with systole and highlighted intervals important for diagnostic performance. Representation analysis further revealed that both local and global anatomical features captured variation across cardiac phases. The source code will be available at this https URL.

---


### 409. [When Does Temporal Grounding Help Video Reasoning?](https://arxiv.org/abs/2611.37452)

**<font color=#1a73e8>作者：</font>** Yan Shu, Thomas De Min, Moreno D'Incà 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Temporally Grounded Reasoning (TGR) models first predict the video spans that support their answer, and then answer the question. Whether the answer actually depends on these spans is still unclear, and existing benchmarks were not designed to measure this dependence, which we call grounding reliance. We study this by introducing ReliaNeedle, a controlled needle-in-a-haystack benchmark whose answers require the visual evidence inside the annotated span. To measure reliance without ground-truth span annotations, we introduce ReGAP, which compares the confidence change after deleting the predicted span with that after deleting equally long random segments, and validate it on ReliaNeedle. Despite strong results on standard metrics, most TGR models rely on their predicted spans less than their pretrained backbones do. We trace this weakness to training data and recipes. For the data, we introduce RelyGen to annotate VideoQA pairs with correctly located, necessary evidence spans; training on just 20k such samples more than doubles ReGAP. Our training analysis shows that supervised initialization is needed to couple answering with localization. Subsequent reinforcement learning with a grounding-only reward improves both reliance and accuracy, whereas rewarding answers erodes reliance. Finally, better temporal grounding improves accuracy only for high-reliance models, showing that temporal grounding helps video reasoning only when the answer relies on it.

---


### 410. [Deep Prototype Learning: A Unified Taxonomy and Survey in Medical Imaging](https://arxiv.org/abs/2611.37458)

**<font color=#1a73e8>作者：</font>** Luu Le, Thanh-Huy Nguyen, Zhixiang Wang 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep learning has fundamentally transformed medical image analysis, yet its deployment in high-stakes clinical workflows remains severely hindered by black-box opacity, massive annotation requirements, and vulnerability to domain shifts. Prototype learning has emerged as a compelling paradigm to overcome these bottlenecks by introducing explicit reference structures, ranging from interpretable visual parts that mirror clinical case-based reasoning to data-efficient semantic anchors. Despite its rapid adoption, the literature remains highly fragmented across different computational formulations and clinical domains. In this paper, we provide a comprehensive survey of prototype learning in medical imaging. We present a general organizing formulation and propose a Representation, Learning Strategy, and Utilization (R-L-U) taxonomy to deconstruct the architectural evolution of prototype-based models. Utilizing this taxonomy, we critically and quantitatively analyze 101 core papers using prototypes in medical imaging, selected from 486 studies included following the PRISMA 2020 guidelines, across diverse clinical tasks, including disease classification and diagnosis, medical image segmentation, survival and prognosis prediction, anomaly detection, cross-modal radiology report generation, and other clinical and anatomical tasks. Notably, only 26 of the 101 core papers provide explicit part- or case-based explanations, and only four of them test whether these explanations are faithful. Finally, we highlight some fundamental challenges and discuss further research directions.

---


### 411. [PseudoWorld: 3D Pseudo-Supervision for Semantic Occupancy World Models](https://arxiv.org/abs/2611.37459)

**<font color=#1a73e8>作者：</font>** Nicolas Schischka, Rohit Mohan, Abhinav Valada  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D semantic occupancy world models provide rich semantic and spatial scene understanding of the environment evolution. However, their training typically requires expensive human-labeled 3D semantic annotations derived from LiDAR data. Existing approaches that avoid manual 3D annotations rely on 2D supervision, which provides only indirect constraints on 3D geometry and therefore underperforms. We propose PseudoWorld, a novel framework that leverages foundation models to generate 3D semantic pseudo-labels from posed multi-view images, enabling semantic occupancy world model training without human annotations or LiDAR data. Our pseudo-labeling approach identifies moving objects through long-term motion segmentation and completes their 3D shapes. We employ hybrid-resolution supervision that captures fine object details and harness the per-voxel motion annotations to introduce motion-guided losses, which steer the training of a sparse occupancy world model. PseudoWorld achieves state-of-the-art performance for weakly-supervised occupancy prediction on the established Occ3D-nuScenes benchmark and outperforms prior 3D label-free methods for 4D semantic occupancy forecasting on both Occ3D-nuScenes and Occ3D-Waymo, without using LiDAR depth or 2D semantic labels. Project page: this https URL.

---


### 412. [Nonstationary Multi-Armed Bandits with Heterogeneous Arm Classes](https://arxiv.org/abs/2611.37460)

**<font color=#1a73e8>作者：</font>** Orin Levy, Noam Touitou, Aviv Rosenberg  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In real-world applications such as online recommendation, nonstationarity is rarely uniform: trending items fluctuate rapidly, while the broader catalog remains stable. Existing nonstationary bandit algorithms ignore this structure, incurring regret that scales with the global product of total arms and total switches. To address this, we formulate nonstationary multi-armed bandits with heterogeneous arm classes, where $K$ arms are partitioned into $M$ known classes of sizes $K_m$ with individual change budgets $L_m$. We design an adaptive algorithm requiring no prior knowledge of these budgets that achieves expected dynamic regret of order $\sqrt{MT\sum_m(L_m+1)K_m}$, tightly pairing each class's volatility with only its own size. Finally, we establish complementary lower bounds showing that this rate is optimal up to logarithmic factors for fixed $M$, and that the $\sqrt{M}$ class-search overhead is fundamentally unavoidable in general.

---


### 413. [FlowSurf4D: Dynamic Surface Reconstruction with Dense Correspondences from Multi-View Video](https://arxiv.org/abs/2611.37461)

**<font color=#1a73e8>作者：</font>** Mohamed Ebbed, Daniele Baieri, Vladislav Golyanik 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing a deforming surface from multi-view video that is both accurate in every frame and in dense correspondence over time remains an open problem. Existing methods trade one for the other: reconstructing every frame independently gives the most accurate surfaces but no correspondences, template-based methods come with correspondences by design but miss fine details and motions that the template does not capture, dynamic Gaussian methods track primitives that do not lie on a surface, and canonical-deformation methods relate the frames only through deformations into a canonical space that are fit to each frame separately and need not agree. We present FlowSurf4D, which represents a deforming surface by a canonical signed distance field, deformation fields, and bidirectional 3D flow fields between adjacent frames that make the correspondences between frames explicit. The flow fields are supervised by optical flow, regularize the normals of adjacent frames, and are optimized jointly with the surfaces in a sliding window. Chaining the flow fields yields dense correspondences between all frames, more accurate than those obtained through the canonical space of the same model, which enables texture editing and relighting of the reconstructed 4D surfaces. On ActorsHQ and DeformingThings4D, FlowSurf4D reconstructs the most accurate surfaces among dynamic methods on every scene, with the lowest temporal consistency error on DeformingThings4D, and is competitive with per-frame static methods. On DeformingThings4D, its correspondences have a 43% lower mean geodesic error than those provided by the next best dynamic method, whose surfaces are less accurate on every scene, and on real captures they agree best with 2D point tracks in held-out cameras.

---


### 414. [Divide First: A Compact 3D Model for Per-Breast Region and Nipple Landmark Segmentation in Breast DCE-MRI](https://arxiv.org/abs/2611.37468)

**<font color=#1a73e8>作者：</font>** Hassan Alhajj, Mickael Tardy  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Together with breast-region segmentation, nipple po- sition is essential for any breast MRI AI product. We present a model and inference code for joint breast- region and nipple segmentation in DCE-MRI. We trained deep learning models on a nipple-labelled MRI dataset derived from the BreastDivider dataset and compared them under two different setups: bilateral and per-breast. The divide-first strategy processes each breast separately and restores laterality geometri- cally. The compact per-breast model achieves a sensi- tivity of 96.1% with 0.104 false-positive nipple com- ponents per bilateral volume (FP). We release the model, inference code and BreastDivider nipple pre- diction masks to support reuse in breast MRI analy- sis. This release represents an initial effort to make AI models for potential production workflows easier to reproduce and accessible to the wider community. Evaluation on 65 unseen sagittal cases is presented in Appendix A.

---


### 415. [Eye laterality classification from retinal laser Doppler holography images using YOLO](https://arxiv.org/abs/2611.37475)

**<font color=#1a73e8>作者：</font>** Matthis Guillet, Paul Witkowski, Raphaël Sauvage-Marchin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Quantitative retinal hemodynamic analysis requires correct anatomical orientation for longitudinal consistency and clinical reporting. Traditionally, laterality (left vs. right eye) has been recorded manually by operators, a process prone to human error that can compromise large-scale data analysis. We present an automated approach for laterality classification using an Ultralytics YOLO11n-cls convolutional neural network trained on moment-0 (M0) structural images. Our model correctly classified 82 of 84 images (97.62%) in a held-out test set of 42 subjects, supporting automated metadata verification in Doppler holography pipelines. The proposed method enables automatic assignment of eye laterality metadata, reducing reliance on manual entry while providing an independent verification mechanism to detect potential labeling errors.

---


### 416. [TokAudit: Auditing What Extra Capacity Buys in Time-Series Tokenizers](https://arxiv.org/abs/2611.37477)

**<font color=#1a73e8>作者：</font>** Haofeng Guo, De-hua Chend  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> What improves when additional tokenizer capacity reduces reconstruction error? We introduce TokAudit, a framework for measuring what extra capacity buys in trained time-series tokenizers. Given a known or declared state and a conditional observation-noise model, TokAudit separates marginal reconstruction gains into a conditional-mean state component and a noise-related component through noise replay. It reports this split alongside realized occupancy, an occupancy-matched Gaussian reference and independently measured downstream utility. Training contrasts at approximately matched reconstruction and occupancy reveal reproducible composition differences. Across capacity levels, output variance can increase enough to worsen single-draw state error even as the conditional-mean response approaches the state. While gains are predominantly noise-related in the tested pointwise codecs, a window-compression bottleneck shifts to state-dominated gains at higher SNR. The window reference agrees with the observed direction of change. TokAudit makes marginal gain composition measurable, allowing capacity increases to be compared by what their reconstruction improvements preserve.

---


### 417. [A Scopus-Based Scoping Review of Semantic Web Technologies for Transport Decarbonisation](https://arxiv.org/abs/2611.37478)

**<font color=#1a73e8>作者：</font>** Joseph D. Preece, Navya Nayak, Haoruo Zhao 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Transport is a core component of modern economies, producing approximately $6.9 trillion of global GDP. However, it also contributes a fifth of total global greenhouse gas emissions. Decarbonising transport is therefore crucial and urgent for meeting climate change goals, yet progress towards these targets is frustrated by fragmented data, heterogeneous systems, and limited interoperability across operational, infrastructural, environmental, and policy domains. Semantic technologies can address these challenges by providing structured, machine-interpretable representations supporting data integration and reasoning. In particular, Semantic Web technologies provide a standardised approach through W3C specifications. This paper provides a scoping review of the literature at the intersection of semantic technologies, transport, and decarbonisation, with a focus on the adoption of Semantic Web technologies. Using a filtering approach based on Scopus indexed keywords, we refine an initial corpus of 222 publications to 60 papers for detailed analysis. We find that decarbonisation remains minimally addressed, with only seven papers positioned at the full intersection of semantic technologies, transport, and decarbonisation, and rarely as the leading motivation. We also find that 67% of the in-scope studies adopt W3C standards; however, this adoption does not clearly translate into reproducibility or reuse, as only 22% of such studies provide accompanying artefacts. Finally, we note that digital twins are emerging as a notable application trend. Overall, this paper identifies substantial opportunities for future research, particularly as advances in Semantic Web technologies create new possibilities for interoperable, reusable, and reasoning-enabled transport decarbonisation systems.

---


### 418. [Particle Forcing: Guiding Spatio-Temporal Layouts, Learning Physics-Aware Generation](https://arxiv.org/abs/2611.37479)

**<font color=#1a73e8>作者：</font>** Liang Dong, Haowen Xu, Tieyue Yin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating physically coherent videos from a first frame, a scene description, and an action instruction requires coordinating subject motion with scene geometry and visibility over time. Existing methods commonly use image-plane motion, trajectories, geometry, or rendered outputs as control conditions. Three-dimensional spatial information plays a crucial role in guiding physically plausible video generation, as it helps resolve the inherent ambiguity of 2D visual conditions by providing cues about scene geometry, depth ordering, and occlusion relationships. We introduce ParForce, a physics-conditioned video generation framework that jointly guides spatial-temporal layouts using perspective particle state and a surface-depth condition. Obtaining fully paired supervision from real-world videos is inherently challenging, as monocular observations cannot uniquely recover the underlying 3D dynamics, particularly in regions involving occlusions and complex physical interactions. We construct scalable synthetic video-particle-depth triplets that provide spatially and temporally aligned motion and geometric supervision. We adopt a hybrid training strategy that incorporates real-world video-depth pairs to bridge the synthetic-to-real domain gap, enabling physics-aware video generation without requiring particle annotations from real-world scenes. Experiments across three video generation backbones demonstrate the effectiveness and generalizability of ParForce, achieving up to 74.4% lower FVD and 57.1% lower optical-flow Endpoint Error (EPE) compared with existing motion-conditioned approaches under matched backbone settings. Furthermore, we distill the particle-based dynamics modeling into a student model, enabling video generation from a first frame and text without explicitly estimating particle states at inference time and improving the Physics-IQ Verified score by 7.36 points.

---


### 419. [Graph-Based Aggregation for Writer Identification and Retrieval](https://arxiv.org/abs/2611.37481)

**<font color=#1a73e8>作者：</font>** Oliver Pilizar, Marco Peer, Florian Kleber  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Writer identification and writer retrieval aim to assign handwritten documents to their correct authors or to retrieve documents written by the same individual. While current text-independent, offline approaches achieve high performance at the page level, their accuracy degrades substantially for line- and word-level tasks, partly due to simplistic aggregation methods that fail to preserve fine-grained stylistic information. This paper proposes a graph neural network-based aggregation framework for writer identification and retrieval, representing documents or lines as graphs of local handwriting features with explicitly modeled spatial relationships. A hybrid feature extraction strategy is employed, combining different local descriptors within a unified graph representation. The approach is evaluated with respect to identification accuracy, hard Top-k, and mean average precision.

---


### 420. [Multi-Scale Selective State-Space Memory for Temporal Knowledge Graph Extrapolation](https://arxiv.org/abs/2611.37486)

**<font color=#1a73e8>作者：</font>** Xitong Xu, Pingyang Huang, Yuqian Gao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Temporal knowledge graph (TKG) extrapolation forecasts future facts from strictly causal histories, where predictive cues span conflicting timescales: acute recent triggers, durable long-range regimes, and repeated subject-relation habits. Existing methods typically flatten history into a single temporal resolution and aggregate or copy past events passively, diluting immediate shifts with stale noise, truncating long-range regularities, or degrading sharply on novel entities. We propose MS3M (Multi-Scale Selective State-Space Memory), which reframes TKG extrapolation as multi-resolution selective memory consolidation paired with recurrence-calibrated open-space forecasting. MS3M first constructs a causal multi-scale pyramid via parameter-free, mask-aware coarsening to separate event-level triggers from coarse behavioral trajectories. Within each scale, an input-dependent diagonal selective state-space recurrence governs memory retention, writing, and readout exposure in strictly linear $O(dL)$ time, avoiding nonlinear RNN hidden-state coupling. Finally, query-conditioned attention retrieves multi-scale memory for full-entity generation, softly calibrated by a frequency- and recency-aware recurrence branch via a supervised adaptive gate. Across six benchmarks, MS3M leads Hits@1 on all six datasets and MRR on five (up to +6.53 Hits@1 on WIKI, +5.67 MRR on YAGO), with up to +32.1% relative MRR gains on novel entities.

---


### 421. [Building Resilience in Immature Organisations Against Cyber Crises Through Immersive Training](https://arxiv.org/abs/2611.37487)

**<font color=#1a73e8>作者：</font>** Marc Parenthoen, Jose Manuel Castillo, Nicolas Louveton 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The R{é}SISTeCC exercise protocol is the result of three years of interdisciplinary work spanning incident response, crisis management, and cognitive ergonomics. The R{é}SISTeCC project stands for resilience through strategic and technical immersive simulation of cyber crises and was funded by NextGenerationEU and France 2030 through the DEFFINUM call for proposals. The latest version of this protocol offers a seven-hour cyber crisis training session designed for organisations with limited cybersecurity experience. Its purpose is to assess and test crisis management processes from both technical and strategic perspectives. The exercise protocol involves a strategic unit and a technical unit responsible for cyber crisis management, which are required to collaborate and coordinate their actions simultaneously. Only the technical unit is immersed in a cyber range simulating a generic ''LOREM'' information system. Both units receive phone calls from the facilitators and can call or visit one another. Traditionally, cyber crisis management exercises require careful consideration during their design due to their socio-technical complexity. Likewise, their management and execution typically depend on a predefined and fixed schedule of events developed in advance. In the case of the R{é}SISTeCC exercise protocol it has been possible to establish a dynamic exercise management approach that adapts pedagogical objectives and related injects to the participants' actual responses and actions throughout the exercise. This paper provides an assessment of the activities carried out during the testing of the R{é}SISTeCC protocol, describing the needs in cyber range topologies for IT services and how these infrastructures should be populated with data according to the type of target organisations: local governments, small and medium-sized enterprises (SMEs), healthcare and long-term care facilities, fire and rescue services. We delve into the conception and progression of the exercise from its initial stages right through to crisis management and the importance of these different phases for situation awareness, once the attack occurs. We explain real-time participants' performance measurements and how they are used to contribute to the facilitators' pool of injects based on pedagogical objectives and on the actual state of the IT infrastructure in relation to the cyberattack and the actions of those involved. These lessons learnt are based on the design, implementation, and testing of 28 exercises involving crisis response teams ranging in size from 2 to 30 people.

---


### 422. [CytoCoScientist: Within-Task Recursive Self-Improvement for Autonomous Biological Research](https://arxiv.org/abs/2611.37495)

**<font color=#1a73e8>作者：</font>** Jun Huo, Junjie Pang, Kai Liao 等 22 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present CytoCoScientist, an autonomous biological research system built for long-horizon scientific exploration that realizes within-task recursive self-improvement (RSI) under fixed model parameters across bioinformatics algorithm development and open-ended bioinformatics inquiry. During a multi-stage investigation, retrieved literature and empirical outcomes continually reshape how hypotheses, computational methods, and analytical workflows are judged and revised, separating whether a result was produced from whether it is admissible to support a conclusion. A central main agent sustains this self-correcting loop over a persistent research state through three coupled mechanisms: multi-branch evolution in explicit candidate search spaces that decouples branch selection from critique-guided revision; evidence-based control spanning pre-execution checks, layered post-execution review, completion gating, and independent outer-loop meta-review; and isolated subagent execution paired with a revisable timeline, hierarchical provenance-linked memory, and on-demand domain skills that update superseded interpretations while accumulating reusable experience. CytoCoScientist reduced three-tissue MSE by 4.7% versus MAGIC on OpenProblems and improved C-index by 0.0508 over matched DeepProg on the fixed TCGA-LUAD split. It traced within-patient sepsis trajectories, distinguished memory B-cell TOP2A elevation from compositional shifts, and examined CXCL13 origin in paired ESCC nodes. In acute aortic dissection, it aligned five blood modalities, found a cross-material SMAD3 association, and retracted an unsupported chromatin-contact claim. By coupling open-ended exploration with empirical admissibility control, CytoCoScientist enables autonomous systems to refine not only computational implementations, but also the underlying biological hypotheses, analytical designs, and scientific conclusions.

---


### 423. [CoptV2X: Coupling-Aware Bilevel Optimization for V2X Perception Model Compression and Backend Scheduling](https://arxiv.org/abs/2611.37501)

**<font color=#1a73e8>作者：</font>** Chengzhi Ji, Yuming Ge, ChengZhong Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Cooperative vehicle-to-everything (V2X) perception extends sensing coverage, but deploying its computationally demanding models on resource-constrained edge devices requires balancing accuracy, latency, and energy consumption. Model compression and backend scheduling are often optimized separately, even though pruning and quantization reshape operators and execution paths, while backend capabilities determine whether those changes yield deployment gains. We present CoptV2X, a coupling-aware bilevel optimization framework that coordinates hardware-aware compression search with candidate-specific execution-schedule optimization. Computation-graph dependencies and hardware capabilities jointly define a compact feasible search space. Within this space, an outer loop explores pruning and quantization configurations, an inner loop tunes backend execution, and multi-metric cost models prioritize promising candidates under a limited hardware-measurement budget. Measured results feed back into subsequent search rounds. We evaluate three representative cooperative-perception models on DAIR-V2X and OPV2V, using 1,789 and 2,170 evaluation samples, respectively, across NVIDIA H800 and Jetson AGX Orin platforms. Under an accuracy-loss budget of $\Delta\mathrm{AP}_{70}\leq0.10$, CoptV2X reduces latency and energy consumption by 28.03\% and 32.94\% on average, respectively, over the strongest feasible decoupled baseline across the two H800 backend profiles, while achieving an average inference speedup of $12.94\times$ over the original deployments on Jetson AGX Orin. These results demonstrate the value of jointly optimizing model compression and backend execution for efficient V2X perception deployment.

---


### 424. [From Architectural Traces to Conditional Key-Recovery Bounds for Deterministic secp256k1 ECDSA](https://arxiv.org/abs/2611.37502)

**<font color=#1a73e8>作者：</font>** Ilia Prosianoi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> RFC 6979 derives the ECDSA nonce from the signing key $d$ and the 32-byte digest $h$ via HMAC_DRBG. Earlier work (arXiv:2611.18449) isolated the assumption $A^*$ for multi-query unforgeability on $\mathbb{Z}_n^*$ and reduced $A^*$ in the ideal-compression model to discrete logarithm with a signing oracle. Here we ask when the instruction and memory-address trace $T$ of an AArch64 secp256k1 signer, observed with one low-$s$ signature $(r,s)$ on a fixed digest $h$ under a prior $J$ on $(d,h,z)$ - such as $D_j = [2^{j-1},2^j)$, where $H(d\mid Q)=0$ and restriction from $\mathbb{Z}_n^*$ loses $(n-1)/|D_j| \approx 2^{257-j}$ - helps recover $d$. For a pinned AArch64 build of Bitcoin Core v0.14.0, SLEIGH p-code and Z3 proofs partition runs of at most $H$ attempts into $M_H = 2(4^H-1)/3$ trace templates ($3^H-1$ when $h \equiv 0 \pmod n$). Under uniform nonces on secp256k1, $T$ is publicly simulable from $(r,s)$ up to $\mathbb{E}_J[q_X^H] < 1.395\cdot 10^{-77}$ at $H=2$. Relative to signature-free recovery $S_Q^{\mathrm{native}}$, we prove Lean 4 reductions for $b$-bit views of $s$, verification-point views $(Q,r,T_{\mathrm{ver}})$, and two-stage bounded-degree polynomial solvers; meta-reductions and a $(n-1)/(2n)$ liftability test rule out random symmetric coordinate tables. Passing to HMAC_DRBG reduces to nonce-prefix indistinguishability ($\mathrm{LR\text{-}PRF}_Q$), which under ideal compression reduces to $S_Q^{\mathrm{native,IC}}$ via $256 q_f$ key checks with no signing oracle and no $(n-1)/|D_j|$ loss, and after initialization splits into $2$- and $3$-query HMAC-PRF hybrids. Physical side channels, historical attribution, general full-$s$ native reductions, and fixed-SHA-256 initialization bounds remain open.

---


### 425. [Generating Synthetic Data with Diffusion Models for Writer Identification](https://arxiv.org/abs/2611.37507)

**<font color=#1a73e8>作者：</font>** Hamza Yazbeck, Marco Peer, Andreas Fischer  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Writer identification aims to determine the author of a handwritten sample based on individual writing characteristics. In this work, we investigate the use of diffusion-based handwritten text generation for data augmentation in offline word-level writer identification, which is particularly useful when lacking data. Specifically, we employ DiffusionPen to synthesize writer-conditioned handwriting samples and study their impact on writer identification performance in both contemporary and historical settings. Experiments are conducted on the CVL dataset and the historical BullingerDB dataset. Our results show that synthetic augmentation consistently improves writer identification accuracy on binarized images, yielding gains of 1.2 percentage points on CVL and 1.33 on Bullinger. Furthermore, we observe that grayscale image representations outperform alternative input representations across all experimental settings, for which synthetic data does not improve performance. We additionally demonstrate that synthetic data is particularly effective in low-resource scenarios, where the relative improvement increases as the amount of available real training data decreases.

---


### 426. [GALA-3D: Self-Supervised Global and Local Anatomical Pretraining for Label-Efficient 3D Medical Image Segmentation](https://arxiv.org/abs/2611.37515)

**<font color=#1a73e8>作者：</font>** Aloys Portafaix, Laurent Létourneau-Guillon, Samuel Kadoury  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Annotating three-dimensional medical images for segmentation is labour-intensive, and self-supervised pretraining on unlabelled images can reduce this burden. However, existing objectives either reconstruct voxel intensities, favouring local appearance over anatomical semantics, or rely on momentum teachers and other anti-collapse mechanisms that add training complexity. We propose GALA-3D, a teacher-free framework that extends the joint-embedding objective of LeJEPA to 3D images with two components. First, anatomy-aware multi-view sampling draws global and local views from a shared foreground-anchored region, so that positive views depict related anatomy. Second, a dense branch predicts the latent representations of masked patches from their visible context. Because teacher-free dense prediction is prone to collapse, we stabilize it with a patch-level isotropic Gaussian regularizer. The dense branch adds only 5% to the computational cost. Pretrained on a single GPU with 25,414 abdominal CT images disjoint from all evaluation datasets, GALA-3D obtains the highest mean Dice among state-of-the-art methods on seven public CT segmentation datasets at every label budget, and GALA-B exceeds the strongest external model by 2.2 to 3.1 Dice points from one labelled case to 10% of the labels. A masked autoencoder pretrained on the same images with the same encoders trails GALA-3D by 2.3 to 5.8 points at these budgets, which attributes the gain over masked reconstruction to the pretraining framework rather than to the data. Pretrained on a head CT cohort, GALA-3D also becomes the best method on an intracerebral haemorrhage dataset with limited labels. Code and weights will be released at this https URL.

---


### 427. [RICOLA: Rigid Component Discovery without Labels from 3D Trajectories](https://arxiv.org/abs/2611.37520)

**<font color=#1a73e8>作者：</font>** Xiaojie Zhang, Tom Fischer, Viktor Larsson 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding dynamic scenes goes beyond observing how objects move to reasoning about how they are physically organized. Rigid components offer a compact representation of scene structure through 3D rotations and translations, while 3D point trajectories provide motion cues for discovering them. However, noisy trajectories make motion relationships ambiguous, and rigidity consistency alone cannot prevent unnecessary fragmentation. We propose a self-supervised framework that jointly learns trajectory representations and rigid-component assignments by fusing motion and appearance features with competitive slot attention. A novel motion-aware redundancy regularizer complements geometric rigidity constraints to encourage compact decompositions while preserving distinct rigid motions. Without ground-truth component annotations or rigid poses, our method discovers temporally consistent rigid components across rigid and articulated scenes. Experiments on Kubric and iTACO outperform current unsupervised methods and achieve competitive performance to supervised methods across different trajectory sources.

---


### 428. [Information-directed excitation for potential identification in generalized interacting diffusions from unlabeled data](https://arxiv.org/abs/2611.37524)

**<font color=#1a73e8>作者：</font>** Chao Wanga, Zeyuan Wang, Haiguang Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Identifying external and interaction potentials from particle observations is an inverse problem in collective dynamics. In practice, particle correspondences across observation times are often unavailable, and passive evolution explores only part of the state space, so the potentials are hard to estimate accurately. We address both difficulties with an active identification framework for controlled interacting diffusion. Starting from a mobility-weighted force-error risk, we derive a controlled self-test loss that can be evaluated from unlabeled observations and known inputs, without numerical time derivatives. For linearly parametrized potentials, the risk is quadratic in the coefficients, and the loss gives joint normal equations, whose Gram matrix characterizes uniqueness and parameter distinguishability. An error bound separates stochastic noise from observation-grid quadrature error. Guided by this analysis, we use proximal policy optimization (PPO) to learn bounded feedback inputs, with an observable reward that balances regularized log-determinant gains against input energy. The policy is trained in simulation with coefficients sampled from a prior, then frozen and used to collect identification data. Experiments on a scalar diffusion with localized wells and a planar anticipated-position flock show that the learned PPO policy achieves lower coefficient estimation error with less input energy than random and sinusoidal baselines.

---


### 429. [Manekko: Training Small but Foundational 3D Medical Models by Mimicking Natural Vision Model Features](https://arxiv.org/abs/2611.37538)

**<font color=#1a73e8>作者：</font>** Puru Vaish, Michael Baumgartner, Tobias Heimann 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-supervised learning (SSL) for 3D medical imaging typically learns representations directly from unlabelled volumes. We study whether features from pretrained 2D natural-image models provide effective targets to train 3D medical vision foundation models. Our method, Manekko, extracts features from axial, coronal, and sagittal slices, normalizes them using foreground statistics, and trains a 3D encoder to regress to the resulting patch and affinity statistics. We pretrain separate models on brain MRI and multi-anatomy CT and evaluate over various anatomies, modalities and tasks. Across 15 segmentation datasets, Manekko achieves matches or exceeds in mean DSC among the evaluated encoders, both frozen and after full fine-tuning, with approximately 8x fewer encoder parameters and 18x fewer medical pretraining volumes compared to larger encoders. Additional frozen classification, regression, and retrieval evaluations demonstrate the utility of Manekko's global representations. We find that across seven reference models to regress from, in-context scene understanding on natural images strongly correlates with frozen segmentation evaluation providing a recipe to choose a reference model pre-hoc. These results support natural-image features as effective targets for training 3D medical foundation models.

---


### 430. [RRC Ping-Pong: Pre-Authentication Denial-of-Service Loops in 4G and 5G](https://arxiv.org/abs/2611.37545)

**<font color=#1a73e8>作者：</font>** Elias Nechwatal, Dominik Brunke, Nicolai Kröger 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The availability of 4G and 5G networks underpins critical infrastructure, yet the control plane's pre-authentication signaling remains a potent attack surface. Prior work showed that a single Fake Base Station (FBS) can deny service by injecting unauthenticated Radio Resource Control (RRC) messages. Our pretests reveal that modern smartphones do not follow the specification uniformly, and vendor-specific hardening such as retry budgets, Tracking Area (TA)-scoped failure counters, and signal-strength-driven reselection neutralizes most single Base Station (BS) techniques after only a handful of attempts.
We show that coordinated FBSs can circumvent these defenses. We introduce the Connection-Loop Attack. The attack keeps the User Equipment (UE) cycling through pre-authentication setup on attacker-controlled cells -- via coordinated FBSs, or for the Reject variant a single cell -- so it never obtains the Idle reselection window needed to reach a legitimate cell. Where the network bars a UE by counting failures, the redirection also resets the attach-attempt counter, defeating the single BS attack. Together these turn a time-limited nuisance into a persistent Denial-of-Service (DoS). From this concept we derive and validate three concrete variants exploiting RRCRelease, RRCReconfiguration, and RRCReject in 5G Standalone (SA) and the corresponding 4G messages, evaluating them on 11 modern smartphones spanning Qualcomm, MediaTek, Apple, and Google Tensor Systems-on-Chip (SoC). The results reveal pronounced chipset-dependent deviations and confirm loop viability in both 4G and 5G SA, establishing a resource-efficient, signaling-based alternative to interference-based DoS. We also discuss architectural countermeasures for securing early signaling.

---


### 431. [Disentangling Policy Design in Task-Driven MRI Acquisition](https://arxiv.org/abs/2611.37548)

**<font color=#1a73e8>作者：</font>** Lemuel Puglisi, Olivier Jaubert, Brett Levac 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Task-driven magnetic resonance imaging (MRI) aims to reduce scan time by prioritizing measurements relevant to automated diagnostic prediction. Recent methods use reinforcement learning to optimize acquisition policies that guide the sequential selection of measurement readouts, yet how policy design shapes the trade-off between acquisition cost and diagnostic performance remains unclear. In this paper, we examine three key design axes in a controlled setting: (i) policy inputs, comparing patient-dependent readout selection with learned sequences shared across scans; (ii) policy optimization, comparing greedy optimization of immediate rewards with longer-horizon strategies; and (iii) action space, evaluating different readout geometries, such as Cartesian lines and radial spokes, across diagnostic tasks. We also investigate unifying these geometries into a shared action space, termed a Bank of Readouts (BoR), where policies can learn which geometries to use and how to combine them for each task. We evaluate these choices on three pathology prediction tasks on the NYU fastMRI knee and brain datasets at fixed acceleration factors and under confidence-based stopping. Our results provide three main takeaways: (i) in contrast to reported benefits in prior work, patient-dependent inputs offer no consistent advantage over learned shared sequences; (ii) greedy learning performs competitively with longer-horizon optimization; and (iii) different tasks favor different readout geometries, while BoR is competitive with the strongest single-geometry alternatives. We believe that our findings help identify which aspects of policy design yield measurable gains and prioritize directions for future research.

---


### 432. [Patient-Specific Residual-Error Modeling in Personalized Mandarin Dysarthric ASR: Distributional Fidelity and Correction Diagnostics](https://arxiv.org/abs/2611.37554)

**<font color=#1a73e8>作者：</font>** Zhongzhen Ding, Yuxuan Wu, Zhaojie Luo  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Personalized ASR can reduce errors in dysarthric speech, yet the substitutions, deletions, and insertions that remain after adaptation may still vary across patients. Recent studies have used synthetic data for ASR personalization, but mainly ask whether it improves recognition; whether it reproduces a target patient's post-adaptation error distribution remains unclear. We estimate patient-specific residual-error distributions from reference-hypothesis alignments and use them to generate corrupted text. With clean text, edit counts and locations, randomization, and generation budgets matched, we compare patient-specific and target-excluded population models using residual-error distribution fidelity (the agreement between generated and observed error distributions). Patient-specific generation better matched observed errors for seven of eight patients, showing that post-adaptation errors retain patient-specific structure useful for synthetic error design. In a matched correction diagnostic, training on patient-specific errors produced nearly five times as many exact repairs as training on population errors, but its higher edit rate introduced enough harmful changes to erase the net gain. These results support patient-specific residual-error modeling for synthetic text design while separating distributional fidelity from correction utility: net gains also require better correction candidates and selective edit acceptance.

---


### 433. [MGOE: Mask-Guided Object Exclusion for Feed-Forward 3D Reconstruction](https://arxiv.org/abs/2611.37560)

**<font color=#1a73e8>作者：</font>** Yuhang Zhang, Sören Schwertfeger  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce MGOE, a mask-guided framework that enables feed-forward 3D reconstruction to exclude user-specified objects and recover background geometry supported by other input views. Dynamic objects can disrupt reconstruction, while even static objects may be unwanted in scene representations used by downstream applications. Deleting unwanted points after reconstruction does not itself recover the occluded background or correct camera pose errors caused by object motion. We train the model through geometry-guided synthetic occlusion, masking surfaces observed in other views while retaining their original geometric supervision. We study feature-wise linear modulation (FiLM) and attention bias as alternative mask-conditioning mechanisms, yielding MGOE(FiLM) and MGOE(AttnBias), respectively. The FiLM variant yields stronger object exclusion on real dynamic scenes, reducing median background depth AbsRel from 0.2457 to 0.0257 and median foreground leakage from 84.01\% to 2.74\% on Bonn relative to a controlled fine-tuning baseline. Evaluations on four clean-scene benchmarks further demonstrate that this configuration preserves general-purpose geometric reconstruction performance while improving selected metrics over a controlled fine-tuning baseline. Code is available at this https URL.

---


### 434. [A Boltzmann Kernel for Discrete Diffusion: How Locality and Equivariance Explain Creativity](https://arxiv.org/abs/2611.37573)

**<font color=#1a73e8>作者：</font>** Alberto Bechara, Navonil Neogi, Nabil Iqbal 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Despite the strong generative capabilities of discrete diffusion models, the mechanisms that enable them to generalize beyond their training data remain poorly understood. We study this question through the architectural inductive biases of locality and translation equivariance. For Uniform Discrete Diffusion Models (UDMs), we derive an analytical characterization of the optimal denoiser under these constraints. The resulting predictor takes the form of a Boltzmann-like kernel over training patches, weighting each patch exponentially by its Hamming distance to the noisy input. Experiments on MNIST and CIFAR-10 show close agreement between trained models and the analytical prediction, with discrepancies increasing as receptive-field and vocabulary sizes reduce local data coverage. We further extend our analysis to Masked Diffusion Models (MDMs), where we introduce a relaxed kernel formulation that captures their empirical generalization behaviour, and validate it experimentally.

---


### 435. [Conformal Cache: Reliable Proxy-Discrepancy Caching for Fast Generative Inference](https://arxiv.org/abs/2611.37574)

**<font color=#1a73e8>作者：</font>** Wenxiao Wu, Yukang Feng, Yachen Gao 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While diffusion and flow-based generative models have achieved impressive performance in high-fidelity image and video synthesis, this capability comes at the cost of substantial inference overhead during iterative sampling. Cache-based acceleration alleviates this cost by reusing intermediate computations across adjacent denoising or transport steps, typically relying on lightweight proxy discrepancies to decide when cached outputs should be refreshed. However, such proxy-discrepancy rules are inherently unreliable: the proxy is only a point estimate of the inaccessible oracle discrepancy and can misalign across prompts, timesteps, and generation dynamics. This mismatch induces asymmetric failures: proxy underestimation may cause unsafe reuse of stale cached computations and degrade generation quality, while proxy overestimation leads to overly conservative refreshes and reduced acceleration. To address these issues, this paper introduces Conformal Cache, dubbed CCache, a training-free conformal calibration framework for reliable cache-based generation acceleration. Our key insight is to formulate cache reuse as a one-sided risk-control problem and adaptively calibrate a timestep-wise upper correction for the signed proxy-to-oracle gap based on split conformal prediction. CCache is plug-and-play and can be integrated with different proxy-discrepancy caching baselines without structural modifications or parameter updates to the generative model. Extensive experiments on image and video generation demonstrate that CCache improves generation quality and cache reliability while preserving favorable speed-quality trade-offs. The source code is available in this https URL.

---


### 436. [Situated Memory for Future Agent Decisions: Roles, Value, and Feedback](https://arxiv.org/abs/2611.37601)

**<font color=#1a73e8>作者：</font>** Zhibao Chen, Qian Cheng  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A personal agent must decide what to remember before it knows its next task. The same statement can be approval or advice, depending on who has authority to act. In the situated memory model, the writer compares feasible stores by expected future loss and uses observed action outcomes to revise retention. In paired simulations with a fixed byte budget, changes in authority or error costs reversed some retention choices. In one simulation, verification made outcomes comparable but cost more than it saved. In an exploratory direct-JOIN replay on a MemoryArena travel subset, the mean case-level slot score was 73.89% for the workflow-structure estimator and 42.84% for rolling recency. The replay used family-level cross-validation, complete offline demand labels, and reference plans from completed rounds. Adding cues from the preceding request reduced the gain. Cross-domain transfer remains open.

---


### 437. [Thinking Like a Mathematician: Counterexample-Guided Bidirectional Reasoning for Mathematical Discovery](https://arxiv.org/abs/2611.37608)

**<font color=#1a73e8>作者：</font>** Weitao Huang, Renzhen Wang, Yichen Wu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As AI integrates into mathematical research, a major unresolved risk is the pursuit of intermediate goals that are either stronger than required by the theorem or too weak to support its conclusion. Mathematicians handle such impasses by reasoning forward from hypotheses and backward from the goal, testing proposed claims against counterexamples, and revising the goal when a route fails. Our agent workflow mirrors this practice, running the three modes concurrently and revising intermediate goals from independently checked findings. It answers Yukic's question with a sharp almost-sure transport law on the square, proves Le Gall's circle-packing conjecture, and proves positive measure for the volumes of field-free tori near axisymmetric vessels, as Grad conjectured. On nine previously solved Erd$ő$s problems it develops alternative proofs, extensions and conjectures, plus a half-density theorem for a Problem 5 variant. Recording why each goal changed, and what it rests on, turns automated research into reasoning that mathematicians can examine, understand and build on. This study is hopeful to provide a general paradigm for building mathematical research agents inspired by how mathematicians think and reason, and shed light on how to evaluate open-ended automated mathematical discovery beyond merely checking final-theorem correctness.

---


### 438. [Structured Token Statistics Transformer: Linear-Time Attention via Tighter Coding-Rate Bounds](https://arxiv.org/abs/2611.37614)

**<font color=#1a73e8>作者：</font>** Menghui Zhou, Po Yang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Token Statistics Transformer (ToST) obtains linear-time attention by summarizing projected tokens through coordinatewise second moments. This efficient statistic omits cross-coordinate moments: for fixed projections and memberships, different joint second-order structures can produce the same diagonal filter. Its coding-rate upper bound is tight only when the projected group moments are diagonal, a condition that a shared learned basis need not satisfy for each input. We introduce Structured Token Statistics Transformer (SToST), which retains joint moments within small feature-coordinate groups. Applying the Hadamard--Fischer inequality yields a coding-rate upper bound that is no looser than ToST's diagonal surrogate under matched projections and memberships, and strictly tighter when a retained within-group off-diagonal moment is nonzero. A gradient step produces Structured Token Statistics Attention (STSA), replacing scalar coordinate gates with small positive definite linear solves. Singleton groups recover the theoretical ToST operator. Group sizes may differ; when their maximum size is bounded independently of sequence length and head width, the statistical core retains ToST's $O(np)$ time and $O(p)$ statistics storage, with additional constant overhead. In single-run size-two-group pilots, SToST improves CIFAR-10 accuracy from 86.42% to 86.81% and reduces WikiText-2 test perplexity from 326.09 to 318.91, with higher measured training time in both settings. The resulting architecture preserves selected cross-coordinate statistics without introducing token-pair attention.

---


### 439. [Recombination without composition leads to systematic limits of meta-learned neural networks for compositionality](https://arxiv.org/abs/2611.37618)

**<font color=#1a73e8>作者：</font>** Hannah Willkomm, Tim Woydt, Antonia Wüst 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Fodor and Pylyshyn argued that connectionist networks, lacking symbolic machinery, cannot support the structure-sensitive operations that systematic thought requires. Meta-learning for compositionality (MLC) has been offered as evidence that statistical learning alone suffices, a premise that has since been extended to human cognition and visual reasoning. We introduce a hierarchy of evidence for compositional competence, from benchmark accuracy through behavioural tests to grammar- level analysis, and evaluate MLC-trained Transformer and LSTM models. High benchmark accuracy mostly requires assigning new symbols to structures attested in meta-training. Systematic tests reveal within-range failures: accuracy declines with sequence and argument length, and the Transformer answers both parts of a two-rule chain correctly yet fails at their composition, while novel pairings of attested rule components succeed where single property changes fail at matched demonstration frequency. Success thus reflects recombination, not rule abstraction. MLC as trained provides no guarantee of systematicity, leaving Fodor and Pylyshyn's challenge open.

---


### 440. [Does Better Drift Detection Always Yield Better Models? An Empirical Study on Stream Learning](https://arxiv.org/abs/2611.37631)

**<font color=#1a73e8>作者：</font>** Valerie Vaquet, Fabian Hinder  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Stream learning algorithms often rely on drift detectors to trigger model updates, implicitly assuming that accurate detection ensures better predictive performance. However, the interplay between detector quality and model accuracy remains underexplored. This work empirically investigates this relationship using synthetic datasets with real drift. We evaluate four hypotheses regarding the impact of correct detections, false alarms, detection delay, and repeated updates on model error. Our results reveal that drift detection is beneficial in scenarios with severe drift. In milder drift settings, false alarms and excessive updates can degrade performance. We conclude that active adaptation strategies must be carefully calibrated to the specific drift characteristics, as passive adaptation can be equally effective when drift is mild.

---


### 441. [What Truly Grounds a Concept? Evidence-Aligned Concept Bottleneck Model](https://arxiv.org/abs/2611.37635)

**<font color=#1a73e8>作者：</font>** Di Yan, Beibei Feng, Yan Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Concept Bottleneck Models (CBMs) route classifications through human-readable concepts, enabling inspection of classifier decisions. Yet correct concept predictions can rely on co-occurring parts or context rather than the intended visual evidence. We introduce EA-CBM (Evidence-Aligned Concept Bottleneck Model), which averages one spatial evidence map per concept into the bottleneck used for classification. Region-filter matching and spatial concept grounding align these maps with annotated regions. Matched regional perturbations encourage larger response drops under target-region removal than under control-region removal, while limiting control-induced changes. Region annotations are used only during training; inference requires the image alone. Across six datasets with concept-region annotations, EA-CBM achieves the highest concept mAP and Concept Trustworthiness Score (CTS) among twelve CBM baselines, improving CTS over each dataset's strongest method by 8.6 to 42.2 percentage points. Classification accuracy remains competitive with concept-supervised CBMs. With concept labels and masks on only 5% of training images and class supervision elsewhere, EA-CBM surpasses every baseline in CTS on all six datasets with regions.

---


### 442. [SnapMat: Native-Resolution Video Matting via Context-Guided Sparse Refinement](https://arxiv.org/abs/2611.37667)

**<font color=#1a73e8>作者：</font>** Shijun Li, Yixin Yang, Yiheng Lin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-resolution video matting requires fine-detail recovery and temporal consistency, yet faces high computational costs and limited supervision. We propose Sparse Native-resolution Alpha Prediction, a sparse refinement framework that separates target propagation from detail recovery. Given a first-frame target mask, we adapt SAM2 with continuous alpha supervision for temporal propagation and coarse alpha prediction on the backbone grid. Dense Image-Context Encoding extracts low-resolution target and temporal context, which Sparse High-resolution Alpha Residual Prediction fuses with native-resolution RGB to predict alpha residuals in selected regions through two-dimensional sparse computation. Real-scene references guide coherent foreground-background generation, while generated RGBA layers provide foreground color and alpha. Compositing, review, and targeted correction yield the Reference-guided Alpha Layer Matting dataset, with 10,054 image samples and 1,007 four-frame clips. Our method achieves leading results across multiple evaluation settings on YouTubeMatte, VideoMatte240K, and HHM2K, with 4K inference at 21.76 FPS and 2.11 GB of peak allocated GPU memory on an NVIDIA RTX 5090. Ablations and equal-source-frame comparisons validate the refinement design and the training value of generated images and four-frame clips.

---


### 443. [BRACE: Calibrated Multi-View Tabular Ensembles for Interbank Credit Rating and Graph Anomaly Detection](https://arxiv.org/abs/2611.37669)

**<font color=#1a73e8>作者：</font>** Zihe Wei, Zilong Yang, Sheng Xiang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Risk assessment on networked entities is essential for credit rating and graph anomaly detection. Traditional tabular approaches focus on isolated node features, overlooking historical transitions and relational context. Graph-based techniques, particularly Graph Neural Networks (GNNs), advance node-level modeling using relational information. However, in real-world benchmarks, topologies span reconstructed bank exposures and heterophilous, disconnected anomaly graphs under shifting priors. Existing GNN and graph-flattening methods, though effective in some scenarios, struggle to separate informative edges from noise. To address these challenges, we propose a novel framework, Bank Rating with Calibrated Ensembles (BRACE), decoupling views from calibrated decisions. Specifically, our approach pairs tabular foundation priors with convex log-score pooling under uncertain graph quality. Banking panels are first converted into ego and historical-transition views, whereas static anomaly graphs form ego, relational, and deflated Beta wavelet views in \emph{BRACE-Ultra}. Then we cross-fit tabular foundation models, plus cutoff-realigned historical heads on panels, gating views via KKT-certified log-score pooling. Furthermore, bias-corrected temperature scaling, panel MAP-EM, and F1-aligned decoding calibrate imbalanced decisions. Experiments on interbank rating and four anomaly graphs demonstrate that our approach outperforms state-of-the-art models. Additionally, U.S.\ Call Report transfer and controlled edge-rewiring tests validate BRACE's robustness and practical applicability. Code: this https URL.

---


### 444. [Beyond Sparse Prompts: Reference-Guided Progressive Prototype-Prompted SAM for Vessel Segmentation](https://arxiv.org/abs/2611.37682)

**<font color=#1a73e8>作者：</font>** Donghang Lyu, Zichen Zhang, Oleh Dzyubachyk 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vessel segmentation across diverse anatomies and imaging modalities remains challenging due to complex vascular morphologies, large-scale variations, and low contrast. Although foundation models such as the Segment Anything Model (SAM) have shown promising generalization, their conventional sparse prompting at the initial decoding stage provides limited guidance for recovering fine vascular structures. Moreover, the original decoder struggles to preserve tiny vessels and fine-grained details. In this work, we go beyond conventional sparse prompting by proposing reference-guided progressive prototype-prompted SAM (RPP-SAM) for 2D vessel segmentation. It incorporates vascular prompt embeddings into every upsampling stage through a dedicated attention mechanism, enabling progressive refinement of multi-scale vascular features during decoding. However, vascular prototypes typically require ground-truth masks, which are unavailable during inference. To address this, we propose reference-guided vascular prototype learning, which estimates query-specific prototypes from top-$k$ vascular reference graphs retrieved from a database, eliminating the need for query mask annotations at inference. Together, these components enable fully automatic segmentation while preserving fine-grained vascular characteristics. Extensive experiments on 20 public datasets across multiple anatomies and imaging modalities demonstrate that RPP-SAM consistently outperforms existing general medical and vessel-specific segmentation foundation models, improving the overall Dice and IoU by 2.78 and 4.45 percentage points on average, respectively. Code and model weights will be publicly released.

---


### 445. [Investigating the effect of spontaneous speech features on by-speaker automatic speech recognition performance](https://arxiv.org/abs/2611.37690)

**<font color=#1a73e8>作者：</font>** Jessica Wormald, Lauren Harrington  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> There is growing interest in using automatic speech recognition (ASR) systems to produce transcripts of real-life spoken interactions. ASR systems consistently perform less well with spontaneous speech compared with planned speech. Using a dataset of thirteen adult males of non-standard varieties of British English, we provide a linguistic evaluation of by-speaker ASR performance, analysing disfluency and articulatory imprecision to better understand ASR transcription errors. We observe between-speaker variability across the dataset and a complex interaction of speech features that can explain peripheral performance. The work demonstrates that ASR performance can be better understood by accounting for speech- and speaker-related factors.

---


### 446. [Neuro-Duo-MIL: A Dual-Branch DINOv3 Framework for Leakage-Aware Alzheimer's Disease Classification Using 2D MRI and Clinical Data](https://arxiv.org/abs/2611.37692)

**<font color=#1a73e8>作者：</font>** Rafiul Arefeen Islam, Rihila Sumayya, Adib Ahmed 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Alzheimer's Disease (AD) is one of the most challenging neurodegenerative disorders to diagnose early. Most automated methods rely on a single modality, or on full 3D MRI volumes whose computational cost limits large-scale deployment. We present a subject-level multimodal framework combining axial and coronal 2D MRI slices with clinical and cognitive data. Two separate DINOv3 branches extract features from both views, while multi-instance learning and attention mechanisms identify informative slices and fuse imaging with clinical features. Evaluated on 842 baseline ADNI1 participants under a subject-level split that prevents data leakage, the model achieved 94.49% test accuracy and a macro F1-score of approximately 0.94 for three-class CN-MCI-AD classification, showing that complementary 2D views combined with clinical information give strong subject-level performance without full 3D volumes.

---


### 447. [Demographic bias and likelihood-ratio calibration in forensic face comparison, measured with synthetic faces and checked against real ones](https://arxiv.org/abs/2611.37694)

**<font color=#1a73e8>作者：</font>** Zeno J. M. H. Geradts  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Face recognition scores in forensic casework are increasingly reported as likelihood ratios (LRs). Whether these are equally well calibrated for every demographic group is hard to test, for lack of casework-like data with known identities. I generated 4,991 synthetic persons, balanced over 18 ancestry groups, gender and age, and rendered them as passport photos, edited scenes, degraded CCTV stills and simulated video (689,484 comparisons). A commercial system used in forensic practice and seven open-source recognisers were tested, with LRs calibrated by logistic regression with ELUB bounds, globally and per group. Results were checked on real faces (FairFace, BFW, RFW, SCface) and with a second image generator. On passport photos the groups hardly differed. On CCTV and video all systems ranked the groups in the same way: South and Southeast Asian and Afro-Caribbean faces had two to three times the average false match rate, European faces almost none. One global calibration therefore overstated the LR for the first groups and understated it for European faces, about fivefold between the extremes. Newer recognisers were more accurate, but not fairer. Real faces with identities showed the same direction, with a similar size on BFW and a smaller one on the cleaner RFW images, and a second generator halved the effect. Label-free cohort normalisation reduced but did not remove the differences. Synthetic faces show the direction of demographic bias and are useful for testing mitigation, but do not give its exact size; validation per group and image condition on real material remains necessary.

---


### 448. [REE-BoN: Efficient Best-of-N Scoring via Depth-wise Retrieve-Rerank](https://arxiv.org/abs/2611.37705)

**<font color=#1a73e8>作者：</font>** Tianyi Li, Aditya A. Ramesh, Nacime Bouziani 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Best-of-N selection scores N candidates with a reward model, requiring N full forward passes. Since intermediate transformer layers are known to carry rich task-relevant information, we ask whether early layers of a reward model can filter candidates before committing to full-depth evaluation. We propose REE-BoN, a "retrieve-rerank" pipeline along the depth axis of a reward model: shallow layers cheaply narrow the candidate set, and deeper layers discriminate among the shortlist. To make early layers reliable filters, we train lightweight exit heads on a frozen backbone with a margin-weighted multi-response Bradley-Terry loss. We jointly optimize which layers filter and how many candidates each keeps on a small calibration set, but also provide a zero-calibration alternative. With a default setting shared by all 20 configurations, spanning five reward models, two preference datasets and two policies, the pipeline cuts reward-model scoring FLOPs by 41% on average. In 17 of the 20 configurations, its selection quality is at most 1% below full depth, on a scale normalized between random and oracle selection. When savings are reinvested into additional candidates, the pipeline improves selections at matched budget.

---


### 449. [Learning Dual-Continuous-Time Schedules for Diffusion Caching](https://arxiv.org/abs/2611.37710)

**<font color=#1a73e8>作者：</font>** Ziyu Li, Zhanyang Jin, Yingxin Xie 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion models generate high-quality data through an iterative denoising process, but the sequential computations incur substantial inference latency. Feature caching addresses this problem by reusing earlier features to approximate later ones, thus significantly accelerating generation. However, existing feature caching methods typically either make binary decisions at each timestep about whether to reuse cached features or adjust computation times while keeping the operation order fixed. Their limitations include insensitivity to trajectory geometry and the propagation of local approximation errors during feature reuse. To address these limitations, we propose to reformulate cache scheduling as a dual-continuous-time optimization problem, with two separate timelines. One timeline determines when to compute features, while the other determines when to reuse previously computed features, inspired by fast- and slow-varying denoising dynamics, respectively. We then merge these two timelines into a unified sampling schedule. More concretely, we train a stochastic policy via reinforcement learning to learn the positions on both timelines jointly, guided by global generation feedback. On SD3 Medium and SD3.5 Large with zero- and first-order caching at two computation budgets, our method outperforms four strong baselines in reference-based LPIPS and SSIM across all eight settings, while achieving 1.33-2.62$\times$ speedups over full computation. Further trajectory analysis shows that the learned schedules reduce mean cumulative step-weighted local error by 14.7%-79.4%.

---


### 450. [SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video Generation](https://arxiv.org/abs/2611.37711)

**<font color=#1a73e8>作者：</font>** Junsong Chen, Shuchen Xue, Yitong Li 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce SANA-Video 2.5, a 16B model that generates 5-15 s 768p videos with synchronised sound in seconds on a single GPU. Linear attention keeps a fixed-size state at any length, suiting long-horizon generation. SANA-Video 2.5 scales the hybrid linear-attention backbone of SANA-Video 2.0 to 16B parameters and 15 s clips with sound. Core designs include: (1) Parallel audio stream: a 2B audio stream exchanges information with every layer of a 14B hybrid video model through time-aligned cross-attention. (2) Staged pre-training: audio is bootstrapped beside the frozen, LoRA-adapted video weights, then all 16B parameters train jointly. (3) Cross-latent few-step distillation: 4- and 8-step students learn from the stronger 33B MiniMax-H3 in its own latent space, and a Gauss-Newton pullback through a learned adapter raises the realised cosine of the teacher's update from 0.33 to 0.88. On one GB200, the 4-step student generates a 5 s 768p clip with audio in 2.9 s, about 45x faster than the 50-step teacher and 6-7x faster than few-step H3 models, yet scores higher than both on HPSv3. The 8-step student generates a 15 s clip in 14.7 s, faster than 8-step LTX-2.5 distilled (20.8 s), and in 9.0 s with Sol-Engine, MXFP8 and a tiny VAE decoder. Fine-tuned with read-only reference banks, the model further generates video and sound from multiple reference images, clips and sounds, following H3, with each asset bound to a subject in the prompt.

---


> [!TIP]
> 当前位于：**401-450**（第 9/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-450** | [451-485](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
