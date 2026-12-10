# 📦 其他研究 | 2026年12月11日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

---

### 101. [$A^2$-R1: Aesthetics Censorship Circumvention via Reinforcement Learning](https://arxiv.org/abs/2612.14375)

**<font color=#1a73e8>作者：</font>** Wenqi Guo, Kuan-Hao Huang, Jiayi Xu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image (T2I) models tuned for mainstream beauty often block users from making raw or ``ugly'' (anti-aesthetic) images, a form of aesthetic censorship. Existing fixes need negative prompts or model edits, which many APIs and distilled models do not support. We build ACC-Bench (17 anti-aesthetic dimensions) and $A^2$-R1, a prompt rewriter trained with reinforcement learning (DAPO) to turn user requests into positive-only prompts for a frozen generator. On Z-Image-Turbo, $A^2$-R1 gets the highest dimension score (4.124) and lowest HPSv3 (7.898), beating base rewriters and fixed negative guidance (NAG) on anti-aesthetic strength; pairing it with NAG brings further gains where supported. It also generalizes to unseen styles, transfers across generators to varying degrees, and does not spontaneously generate unsafe images.

---


### 102. [Uni-Nutri: A Unified Framework for Food Nutrition Estimation with Arbitrary RGB-Anchored Modality Combinations](https://arxiv.org/abs/2612.14380)

**<font color=#1a73e8>作者：</font>** Dongjian Yu, Weiqing Min, Xin Jin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Food nutrition estimation plays an important role in health management, dietary monitoring, and intelligent healthcare. Existing methods are typically designed for fixed input configurations, such as RGB, RGB-D, or RGB-D with ingredient information. However, not all modalities are available in real-world applications, and supporting different input configurations often requires separate models, leading to increased training and storage costs. To address this limitation, we propose Uni-Nutri, a unified framework for food nutrition estimation that handles arbitrary RGB-anchored modality combinations within a single model. Specifically, we introduce a complementarity-aware multimodal fusion that flexibly integrates available modalities while accounting for heterogeneous modality absence. We further propose Optimal Transport (OT)-guided depth proxy learning to recover missing geometric cues, while recoverability-aware ingredient semantic completion selectively recovers ingredient semantics supported by visual evidence. To better exploit the interaction between visual content and available ingredient information, we design visual-guided ingredient reasoning that identifies and emphasizes visually consistent ingredient semantics. Finally, we introduce progressive full-to-partial modality learning, transferring knowledge from complete observations to partial modality settings and improving robustness to missing modalities while preserving full-modality performance. Extensive experiments on multiple food nutrition estimation datasets demonstrate the effectiveness and robustness of Uni-Nutri under varying modality availability. Our code is available at this https URL

---


### 103. [Forecast-Guided Interaction Forces for Crowd Simulation](https://arxiv.org/abs/2612.14383)

**<font color=#1a73e8>作者：</font>** Tengfeng Lin, Donghyun Kwon, Chuanbo Hua 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate crowd simulation is crucial for public safety management and emergency evacuation planning. Physics-based models such as the Social Force Model characterize pedestrian interactions through interpretable, hand-crafted rules. Recent physics-guided deep learning frameworks learn interaction dynamics from data and support long-term autoregressive simulation. Despite advances in social, environmental, and macroscopic dynamics modeling, these recent physics-guided frameworks map current and historical crowd states directly to the interaction force, leaving anticipated neighbor motion implicit in their learned representations. Pedestrian decision-making, however, is inherently anticipatory: individuals modulate their motion based on anticipated encounters beyond the instantaneous proximity available at the current step. We propose ForCrowd, a crowd simulation framework that uses trajectory forecasts as internal interaction signals to produce forecast-guided interaction forces. ForCrowd forecasts neighboring trajectories, estimates first-contact time-to-collision (TTC), maps this first-contact TTC to risk energy using an empirically grounded law of pedestrian interactions, and differentiates this energy to obtain an anticipatory force for autoregressive rollout. Extensive experiments on real-world crowd datasets show that ForCrowd achieves state-of-the-art long-term simulation performance. It attains the lowest mean absolute error on UCY, GC, and HOTEL and ties with STDDN on ETH at the reported precision, while matching real-crowd collision levels most closely. Beyond the comparison with prior methods, our ablations attribute these gains to the forecast-to-force mechanism, demonstrating the benefit of explicitly modeling anticipation through trajectory forecasts as internal interaction signals.

---


### 104. [UniTabBank: A Large Scale Multi-Lingual, Multi-Layout, Multi-Type, Multi-Format Dataset for Table Detection](https://arxiv.org/abs/2612.14386)

**<font color=#1a73e8>作者：</font>** Ajoy Mondal, Saumya Mundra, Avijit Dasgupta 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Tables play a key role in conveying structured data across documents. Accurate table detection is crucial for downstream tasks such as structure recognition and information extraction. However, current datasets lack diversity in format, language, and layout, limiting their generalization to real-world scenarios. This underscores the need for well-annotated datasets that are multilingual, layout diverse, document agnostic, and format rich.
To address these limitations, we introduce UniTabBank, a large-scale and diverse table detection dataset designed to reflect realistic use cases. UniTabBank is characterized by five key attributes: (i) Multi-Lingual: supporting 28 languages, including Arabic, English, and Hindi; (ii) Multi-Layout: encompassing both single-column and multi-column documents; (iii) Multi-Type: covering a wide range of document genres, such as annual reports, books, newspapers, and magazines; (iv) Multi-Format: comprising scanned documents, photographed pages, and PDFs; and (v) Scale and Annotation Quality: consisting of 55,443 document page images with 82,114 accurately annotated table instances, providing both scale and annotation precision.
Additionally, we introduce UniTabDet, a YOLO-based model for table detection, which outperforms state-of-the-art methods on eight out of nine table detection benchmarks. Cross-benchmark evaluation highlights the strong generalization capability of UniTabBank compared to existing benchmarks. The dataset and models are publicly available.

---


### 105. [The Implicit Bias of Normalized Momentum Mirror Descent for Separable Linear Classification](https://arxiv.org/abs/2612.14387)

**<font color=#1a73e8>作者：</font>** Yixuan Yang, Gao Huang, Xiangkun Wu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Understanding the implicit bias of optimization algorithms is central to explaining which interpolating solutions are selected by overparameterized models. In this paper, we characterize the implicit bias of normalized momentum mirror flow (NMMF) and normalized momentum mirror descent (NMMD) for separable linear classification with exponentially tailed losses and absolutely homogeneous mirror potentials. Within a unified framework for the continuous and discrete dynamics, we prove that the NMMF trajectory and the iterates generated by NMMD converge in direction to the maximum-margin classifier induced by the mirror geometry. We further establish convergence rates for both the Bregman directional error and the maximum-margin gap. Our results distinguish the roles of geometry and momentum: the mirror potential determines the selected maximum-margin solution, while momentum affects the optimization dynamics without altering the implicit bias. This perspective also connects with existing implicit bias results for optimizers such as Adam and Muon, suggesting more broadly that differences in solution selection may reflect the geometry induced by the optimizer. Experiments on linear models and neural networks corroborate these theoretical predictions.

---


### 106. [Adaptive Policy Orchestration Across Temporal Boundaries in BVR Air-Combat Simulation](https://arxiv.org/abs/2612.14393)

**<font color=#1a73e8>作者：</font>** Haocheng Sun  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Adaptive control in multi-agent domains faces a fundamental design choice: whether to switch policies mid-episode for rapid tactical responsiveness, or between episodes in a repeated match once full-trajectory evidence is available. Switching mid-episode is notoriously brittle when candidate policies maintain private temporal state and early sensor histories remain ambiguous. We present a paired study of both temporal boundaries in a partially observed beyond-visual-range (BVR) air-combat simulator, where engagements couple radar tracking, missile employment, and defensive maneuvering. For within-episode adaptation, we distill learned and scripted policies into timed hierarchical finite-state machines (T-HFSMs) bound by an explicit shared state contract, enabling state-preserving handoffs governed by a causal sequence router and an out-of-distribution (OOD) uncertainty gate. For cross-episode adaptation, we pair episode-level Bayesian opponent inference with finite-horizon backward induction over a heterogeneous policy pool. On a 396-game held-out single-episode suite, synchronized within-episode orchestration achieves 80.43\% overall score and boosts Team~B performance to 84.34\% (vs.\ 81.06\% overall and 79.29\% on Team~B for the strongest fixed baseline). On 132 held-out best-of-three (BO3) series, cross-episode orchestration over the heterogeneous pool reaches a 92.05\% score and 91.67\% series win rate---a 9.85 percentage-point gain over the strongest fixed baseline ($\chi^2=7.579, p<0.01$). Together, our results demonstrate that the effective boundary for policy orchestration is dictated by information quality: shared temporal state makes mid-episode handoffs viable and side-balanced, whereas full-episode evidence unlocks decisive strategic gains across episodes.

---


### 107. [A unified model for multitracer PET-only brain parcellation and quantification](https://arxiv.org/abs/2612.14396)

**<font color=#1a73e8>作者：</font>** Cheng Tang, Hanyi Fang, Anqi Tang 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> INTRODUCTION: Regional brain PET quantification supports evaluation of Alzheimer's disease (AD) and other neurodegenerative disorders, yet typically requires paired structural MRI. We developed DCCC Seg, a unified PET-only whole-brain parcellation model, and evaluated its quantitative and clinical performance.
METHODS: We analyzed 3,155 local PET/MR scans and multicenter Alzheimer's Disease Neuroimaging Initiative (ADNI) cohorts spanning 13 tracers across six pathways (glucose metabolism, dopamine transporters [DAT], amyloid-beta, tau, amino acid transport, and neuroinflammation). Nine methods were benchmarked against quality-controlled MRI references in internal (n = 629), unseen-tracer (n = 88), and combined ADNI (n = 1,632; 1,115 participants; median age, 73 years [IQR, 68-78]) cohorts. Clinical utility was compared with PET-only registration (DCCC Morph) across AD staging, cerebrospinal fluid (CSF) concordance, frontotemporal dementia (FTD) differentiation, DAT reporting, and longitudinal tracking.
RESULTS: DCCC Seg achieved the lowest regional uptake error across cohorts: 1.98% internally (Dice similarity coefficient [DSC], 0.72), 3.04% on unseen tracers (DSC, 0.62), and 3.97% in ADNI (DSC, 0.60), matching MRI-assisted SynthMorph-MR (4.39%) externally and the FDG-specific model (FDG-NeuroSegmenter) on ADNI 18F-FDG (3.60% vs 4.05%). It strengthened ADNI 18F-FDG discrimination (AUC, 0.71 vs 0.68; P = .004), 18F-florbetapir-CSF A$\beta_{42}$ concordance (rho, -0.62 vs -0.60; P = .004; n = 800), and longitudinal 18F-florbetapir tracking (54.6% vs 50.6% increasing SUVr; P = .008), while matching DAT reports (AUC, 0.97-1.00) with comparable CSF p-tau (P = .12) and FTD-versus-AD (P = .14) results.
DISCUSSION: DCCC Seg enables accurate, multitracer MRI-free brain PET quantification, strengthening key diagnostic and CSF biomarker endpoints whenever structural MRI is unavailable.

---


### 108. [Pictorial Bias in Two-View Feed-Forward 3D Reconstruction](https://arxiv.org/abs/2612.14400)

**<font color=#1a73e8>作者：</font>** Yuhe Hu, Aizierjiang Aiersilan, Shao-Jun Xia 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 3D reconstruction models estimate depth and cameras from multiple images. Their depth predictions may draw on both the appearance of individual images and geometric evidence across views. We measure these contributions by changing a scene's depth variation while keeping its reference image fixed. Across five models and three datasets, two-view predictions largely retain the depth suggested by the image, even when the underlying surface is flat. This weak response to geometry persists with known camera intrinsics and with a camera arrangement that removes focal-length ambiguity. On that arrangement, response slopes range from 0.02 to 0.11, compared with 1 for perfect recovery. An uncalibrated classical pipeline recovers the altered relief from the same images. On the orbit rig, camera errors change systematically with relief, consistent with a first-order bas-relief account. True poses and additional views help some models. With eight views and true poses, Depth Anything 3 tracks most relief changes on two datasets. Our experiments show that pictured content can dominate depth predictions despite available geometric evidence. They also provide a controlled way to measure when additional information reduces this bias.

---


### 109. [Near-Balanced Signed Graph Learning & Filtering for Depression Score Prediction](https://arxiv.org/abs/2612.14406)

**<font color=#1a73e8>作者：</font>** Junyi Yao, Yang Liu, Parham Eftekhar 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent studies have shown that strongly anti-correlated signals often induce nearly balanced signed graphs containing only a small number of inconsistent negative cycles (frustrations). However, existing methods do not learn such statistics as near-balanced signed graphs nor exploit this graph structure for signal filtering. We formulate an optimization that jointly learns a near-balanced signed graph and filters signals by alternating between balanced and frustrated graph components. Specifically, we build a generalized expectation maximization (GEM) framework that alternates between graph learning (M-step) and signal estimation (E-step). The M-step constructs a near-balanced graph from learned features and then regulates frustration, while the E-step denoises a signal by minimizing a graph Laplacian regularizer, alternating between low-pass filtering on the balanced component and solving a linear system for the frustrated component. Unrolling the resulting iterations yields a lightweight transformer-like neural network with direct correspondence to the underlying optimization steps. Applied to fMRI-based depression score prediction, our constructed network matches state-of-the-art (SOTA) performance while reducing parameters to fewer than 5% of SOTA methods, outperforming both positive and full-balanced graph models.

---


### 110. [MapLift: Multi-View Pointmap Prediction from Orthorectified Satellite Imagery](https://arxiv.org/abs/2612.14409)

**<font color=#1a73e8>作者：</font>** Jingfeng Wang, Ganchao Liu, Yichen Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Overlapping satellite maps capture buildings from different viewing directions, offering a source of observations for urban 3D reconstruction. Their geometry, however, differs from that of raw satellite images: terrain orthorectification aligns the ground while leaving elevated structures displaced in each view. We present MapLift, which reconstructs dense building surfaces from overlapping map images. The key is to model the residual displacement through building height and an image-wide projection vector. MapLift jointly estimates these quantities and relative registration translations across views, combining them with the map grid and a shared scale to produce metric pointmaps in a common coordinate frame. We construct Sat3D, a dataset of real and simulated maps with dense geometric labels, and train MapLift with this dataset and terrain-orthorectified US3D observations. On held-out Seattle and US3D test locations, MapLift outperforms seven publicly released reconstruction models transferred to this task. Increasing the input from one to four observations reduces building point error by 28.8% and 33.4%, respectively. Controlled comparisons show that distinct source images improve reconstruction and that joint prediction produces more accurate pointmaps and higher fused-surface F1 than independent prediction with the same model. We further demonstrate reconstruction over a 4.43 km$^2$ area of London. The code and model are available at this https URL.

---


### 111. [HiDraft: Long Context Speculative Decoding with Hierarchical Drafter KV](https://arxiv.org/abs/2612.14420)

**<font color=#1a73e8>作者：</font>** Po-Shen Chen, Brian J Chan, Chi-Chih Chang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Speculative decoding drafters have moved to sliding-window attention to bound their KV memory and drafting time at long context, but a window cannot read distant context, and acceptance length falls by up to 43% at 256K tokens. We present HiDraft, a training-free, lossless method that gives a sliding-window drafter distant context at the memory and drafting time of its window. In every verification pass, the target's attention selects the pages of distant context that the drafter reads, and a hierarchical drafter KV keeps unselected pages in host DRAM and fetches selected ones while verification runs. Across eleven drafter-target pairs, HiDraft decodes up to 2.6x faster than the sliding window, and it raises the mean speedup of DFlash2 over the target from 2.82x to 4.04x. It also enhances full-attention drafters at long context, making DSpark decode 45% faster at 256K tokens. In concurrent serving, HiDraft supports 2.2x more requests than GPU-resident selection at a step latency close to the window's. Our code is available at this https URL.

---


### 112. [Who Says What? Controlling Speaker Assignment in Joint Audio-Video Generation](https://arxiv.org/abs/2612.14429)

**<font color=#1a73e8>作者：</font>** Yu Wang, Juhyung Ha, Frangil M Ramirez 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Joint audio-video generators can produce coherent conversations while assigning lines to the wrong people, even when the script explicitly specifies which person in the input image should speak each line. We address this gap by grounding the same speaker assignments in both visual states and textual contrasts. Visual references derived from the first frame depict the designated characters speaking while the others listen. Contrastive script guidance reinforces these roles by comparing the requested script with a counter-script that reallocates the same lines. Together, these conditions redirect a pretrained generator during sampling, without task-specific training, supplied speech, or a driving video. We apply references locally in space and time, and on LTX use audio-to-text attention to place them within the ongoing generation. We construct a benchmark with paired scripts that keep the input image and spoken words fixed while changing speaker assignments. On LTX, joint conditioning improves whole-script adherence by 75\% and increases the rate of satisfying both assignments by a factor of 3.3 relative to native generation. It also follows scripts for which both individual components misassign the same line, while retaining comparable measured motion and audiovisual synchronization. On the MOVA model, the method improves per-line speaker adherence by 13.2\% relative to native generation, extending speaker control to a second backbone.

---


### 113. [Same Checkpoint, Different Verdict: An Audit of How Forgetting Is Evaluated](https://arxiv.org/abs/2612.14433)

**<font color=#1a73e8>作者：</font>** Gongce Cao, Mingyang Lyu, Yu Chen 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Unlearning benchmarks such as TOFU declare that a model has forgotten some data when a statistical test fails to tell it apart from a model that never saw the data. Such a verdict should not depend on how much of the model's output the test reads. It does. On the official evaluator's outputs, TOFU's released NPO checkpoint fails the test when all twenty forget authors are read and passes when almost any two are (189 of the 190 pairs). Across all 398 public TOFU checkpoints, and on FIUBench, smaller evaluations pass models that larger ones reject, and not the other way round. Forgetting is a claim of equivalence, yet the benchmarks presume it whenever a test fails to find a difference; the burden of proof falls on the evaluation, and the less it sees, the more forgetting it finds. We confirm three further predictions of this account: only rules that count a non-significant test as a pass loosen as evaluations shrink; carrying such a rule into MUSE carries the reversal with it; and the same presumption lets the evaluation's other blind spots, such as a single reference model or averages over authors, settle the verdict. We then put the burden of proof back on the claim. A model counts as forgotten only when an equivalence test, resampling whole authors, places its distance from the reference within a declared margin and each author lies within the range of models that never saw the data; an evaluation too small to decide says "not enough evidence". On 124 control models with known ground truth, TOFU's test errs on 13.3% of two-author evaluations and this rule on none; at no size does the rule err on more than 3.2%. Of the 74 TOFU checkpoints that pass the benchmark's test, at most three pass ours. Much of the forgetting reported on these benchmarks measures how little was read. A model may be said to have forgotten only when the evaluation could have shown that it had not.

---


### 114. [Towards Losless Abstraction for Strategic Abilities in Hierarchical Models](https://arxiv.org/abs/2612.14436)

**<font color=#1a73e8>作者：</font>** Emilia Śliwka, Wojciech Jamroga, Damian Kurpiewski  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Model checking for multi-agent systems using Alternating-time Temporal Logic (ATL) often suffers from state-space explosion, even when using structured models like HCGMs. To reduce the size of the state space, in this report we propose a lossless abstraction method for the leaf modules of HCGMs. We simplify leaf modules by replacing their internal states with direct input to output transitions and a single abstract placeholder state, which preserves the module's behavior. Ultimately, this method maintains the strategic abilities of agents while establishing a mathematical foundation for developing a fully 3-valued, coalition-labeled abstraction.

---


### 115. [Consistent Multi-Image Multi-Turn Editing with Memory-Conditioned Fusion](https://arxiv.org/abs/2612.14437)

**<font color=#1a73e8>作者：</font>** Xingyuan Li, Kehan Li, Yu Lu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent diffusion-based image editing models have demonstrated strong capabilities in instruction-driven visual manipulation. However, existing methods still struggle in realistic workflows that involve multiple reference images and extended multi-turn edits: they often fail to disentangle visual information across references and suffer from identity drift and quality degradation as edits accumulate. To address these limitations, we first construct a dedicated multi-turn multi-image dataset consisting of chained editing trajectories, where each turn includes a source image, a reference image, and a textual instruction, and the output is fed into the next turn. Built upon this data foundation, we develop a Multi-Turn Image Editing Framework that enables diffusion-based editors to learn progressive refinement and long-horizon consistency from sequential supervision. To further preserve consistency across iterative edits, we incorporate a Cross-Turn Visual Memory Mechanism that selectively retrieves relevant information from previous turns and conditions it into the current editing process. Extensive experiments demonstrate that our method achieves state-of-the-art performance.

---


### 116. [Decoupling Preconditioning from Prioritization: Covariance-Aligned Flow Matching for Representation Autoencoders](https://arxiv.org/abs/2612.14441)

**<font color=#1a73e8>作者：</font>** Yifei Zhu, Mingyi Shi, Yangyang Cai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Representation autoencoders (RAEs) expose diffusion models to semantically rich but strongly anisotropic latents. We show that the linear shaping transforms applied to such latents act twice: they set the coordinate preconditioning the network trains under, and they set the metric that prioritizes its prediction errors. Every constant positive-definite metric preserves the population-optimal velocity field; finite models learn its metric-weighted projection, at rates set by learnability times metric weight. This yields a feature-priority criterion: weight the directions that are learnable, still wrong, and valuable after decoding. A coordinate-metric factorial on a DINOv2 RAE pipeline confirms the account--restoring only the metric inside ZCA coordinates recovers 93% of the whitening FID gap--and decoder-band probes locate decoded value almost entirely in the covariance head. These measurements motivate the latent covariance as a zero-parameter instance of the criterion--covariance-aligned flow matching (CovAlign)--which on ImageNet 256x256 with DiT-B reduces FID-50k from 42.53 to 20.22 without guidance and from 17.15 to 9.73 under per-model guidance tuning, and reaches the equal-MSE 400k quality within the first quarter of the budget.

---


### 117. [CTC-Based Token-to-Frame Knowledge Distillation for End-to-End Speech Translation](https://arxiv.org/abs/2612.14442)

**<font color=#1a73e8>作者：</font>** Jianan Chen, Chenhui Chu, Tatsuya Kawahara  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> End-to-End Speech Translation (ST) relies on speech encoders to capture semantic information for target-language generation. Although pre-trained speech encoders provide strong acoustic representations, they often contain less semantic knowledge than text encoders trained on large-scale text data. Knowledge Distillation (KD) from text encoders offers a promising approach to transfer such knowledge to speech encoders. However, existing methods mainly rely on the sequence-level representations and discard token-level semantic features due to the lack of fine-grained alignment between speech frames and text tokens. In this work, we propose a CTC-based token-to-frame cross-modal KD framework for ST. We use alignment probabilities derived from Connectionist Temporal Classification (CTC) to align text tokens with speech frames. We then introduce a frame-level KD objective for fine-grained semantic knowledge transfer and further combine it with the conventional sequence-level objective. Experiments on Libri-Trans, CoVoST2, and MuST-C show better performance than conventional sequence-level KD.

---


### 118. [Task-Interleaved Test-Time Adaptation of Universal Segmentation Models via Image-specific Joint Adaptation](https://arxiv.org/abs/2612.14448)

**<font color=#1a73e8>作者：</font>** Wei Li, Hongze Zhu, Jingyang Zhang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Universal segmentation models exhibit significant potential for diverse tasks that differ in imaging modality and segmentation objective. Test-time adaptation (TTA) has emerged as a promising solution for adapting a universal model to unseen tasks using unlabeled test data, given high annotation cost. However, existing TTA methods primarily focus on appearance shift under a fixed segmentation objective and assume that data from each task arrive as complete units. We investigate a more practical paradigm termed Task-Interleaved Test-Time Adaptation (TI-TTA), where test data from heterogeneous segmentation tasks arrive as free-form fragments of arbitrary lengths with random arrival order. This setting introduces unforeseen concurrent shifts in image appearance and segmentation objective between task fragments. To mitigate such shifts, we propose Image-specific Joint Adaptation (I-JA), which learns image-specific appearance- and objective-related representations from incoming images. We propose Joint Perturbation Consistency Training (JPCT), which acquires appearance- and objective-related representations via appearance- and objective-aware perturbation consistency, mitigating concurrent appearance and objective shifts. To ensure these representations are tailored to each image, we introduce Image-Specific Prior Adapters (ISPA) to inject appearance and structure priors into the model, enabling it to capture distribution shifts across free-form task fragments and mitigate unforeseen inter-fragment shifts. Experiments on six segmentation tasks show that I-JA improves the overall Dice similarity coefficient of the pre-trained universal model from 73.69% to 85.65% and outperforms existing TTA methods under such concurrent shifts.

---


### 119. [Beyond Closed Vocabularies:A Benchmark for Continual Knowledge Tracing](https://arxiv.org/abs/2612.14457)

**<font color=#1a73e8>作者：</font>** Chaofan Pan, Yifei Wen, Xiangkun Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Knowledge tracing estimates learner knowledge from educational interaction sequences. Online platforms continually introduce new exercises, yet standard benchmarks rarely specify when an exercise identity becomes directly addressable over time. Under the same chronological split, building a global item index in advance versus expanding the vocabulary through training history alters identity exposure at each evaluation boundary. We formalize this distinction through a dynamic item-incremental benchmark that expands the visible item vocabulary only through permitted training history and audits old, newly visible, and unseen target items at each task boundary. Comparisons holding item inputs, model capacity, and training schedules fixed show near-zero aggregate differences between global and shared Out-Of-Vocabulary (OOV) policies, establishing that item-identity visibility is a protocol contract to declare explicitly rather than infer from score gaps. Under this strict boundary-visible protocol, sequential fine-tuning leaves a cumulative-support gap relative to retraining on all permitted historical data. We examine Student-State Trajectory Distillation (STTD), which matches recurrent hidden states across valid timesteps on historical probe sequences, to test whether preserving state trajectories recovers this support. Across matched five-seed boundary evaluations, STTD shows strong stream and scoring-unit dependence: it improves ranking on the multi-skill expanded Assist2009 stream, yields no confirmed gain on Assist2012, and reverses sign on Assist2009 under single-row item-log deduplication. Mechanism diagnostics show that reducing hidden-state drift does not guarantee improved historical prediction. Together, the protocol, matched controls, and diagnostic boundaries provide an auditable foundation for continual knowledge tracing under expanding item spaces.

---


### 120. [Physics-Informed Fine-Grained Alignment for Structure Elucidation in Mass Spectrometry](https://arxiv.org/abs/2612.14462)

**<font color=#1a73e8>作者：</font>** Wentao Wei, Xichen Sun, Xinye Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> High-throughput structure elucidation via tandem mass spectrometry (MS/MS) is a prerequisite for deciphering complex biological systems. Despite the promise of contrastive learning, existing methods operate predominantly at a coarse-grained global level. This limitation engenders a fundamental granularity mismatch, where the absence of physical fragmentation guidance obscures the causal dependencies between spectral peaks and molecular substructures. To bridge this gap, we propose Physics-Informed Fine-Grained Alignment (PiFA), a unified framework that synergizes topological semantics with fragmentation logic. Specifically, PiFA explicitly disentangles associations between spectral peaks and local cleavage substructures by reconstructing Peak-Fragment Associations. To anchor this reconstruction in chemical reality, we leverage a physics-based simulator to derive explicit peak--fragment relationships and integrate them as a Physically-Grounded Inductive Bias, which softly guides attention alignment toward chemically valid dissociation and mitigates spurious correlations. Crucially, this prior is used only during training; and since we treat it as weak, corrigible supervision rather than ground truth, PiFA degrades gracefully rather than catastrophically when the prior is noisy, incomplete, or absent. Empirical results on the MassSpecGym benchmark demonstrate state-of-the-art performance, and controlled ablations confirm that the gains stem from fine-grained alignment itself rather than added supervision or model capacity. Its extension to peptide identification demonstrates its applicability across distinct molecular representations and fragmentation patterns within MS/MS.

---


### 121. [NaviCraft: Scaling Generalizable 3D Scene Editing in Native 3D Latent Space](https://arxiv.org/abs/2612.14469)

**<font color=#1a73e8>作者：</font>** Yecong Wan, Fan Li, Mingwen Shao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In this work, we propose \textbf{NaviCraft}, a generalizable 3D scene editing framework that performs direct scene manipulation in the native 3D latent space. In contrast to existing approaches that typically rely on images or videos as intermediate representations, making it inherently difficult to preserve consistency across viewpoints, NaviCraft operates directly on the underlying 3D representation, enabling more coherent editing with improved instruction fidelity and geometric consistency. In particular, we introduce NaviVAE, a dedicated variational autoencoder that consolidates arbitrary unposed views into a compact native 3D latent representation, further enriched by semantic feature distillation to facilitate subsequent generative modeling. Building upon this representation, NaviCraft adapts a pre-trained diffusion transformer through dedicated mapping modules and flow matching to directly perform text-guided 3D scene editing in the native 3D latent space. We further devise a progressive four-stage training strategy that successively aligns textual semantics with native 3D representations, enables text-guided native 3D manipulation, and refines editing capabilities through reinforcement learning. To facilitate this paradigm, we construct NaviEdit-1M, a large-scale dataset comprising 1M high-quality cross-view-consistent editing samples, along with NaviEdit-Bench for benchmarking scalable 3D editing models. Extensive experiments substantiate the superiority of NaviCraft, demonstrating its effectiveness in achieving precise edits, strong cross-view consistency, and generalization across diverse scenes.

---


### 122. [Find the Structure, Solve the PDE: Autonomous Reasoning in High Dimensions](https://arxiv.org/abs/2612.14471)

**<font color=#1a73e8>作者：</font>** Jianda Du, Youran Sun, Haizhao Yang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> High-dimensional problems often become tractable once the right representation is found, such as a separable product, a cancelling substitution, or an ansatz that collapses a nonlocal term. We develop an autonomous reasoning mechanism for finding such representations and an AI system that implements it. Starting only from the problem statement, with no reference solution values, the system proposes candidate representations, derives a consequence of each that can be checked, such as energies that add across coordinates, and reviews each candidate against the equation and its constraints. Across 34 problems in up to 100 dimensions, including elliptic, transport, nonlinear Schrödinger, committor, nonlocal jump, and eigenvalue equations, the system recovers exact formulas or reductions to one-dimensional integrals in all but three cases, and each candidate comes with the argument that produced it. For a 100-dimensional jump-diffusion equation, a quadratic ansatz reduces the jump term to a second moment. For a ten-dimensional double well, the eigenfunctions factor across coordinates, and comparing one-dimensional spectral gaps explains which coordinate carries the first excitation. These representations both solve the problems and explain why they simplify.

---


### 123. [Parameter Efficient Domain Adaptive Object Detection via Noise-Guided Layer Selection](https://arxiv.org/abs/2612.14474)

**<font color=#1a73e8>作者：</font>** Tzuhsuan Huang, I-Sheng Fang, Pin-Yen Chiu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Domain Adaptive Object Detection (DAOD) aims to adapt a detector trained on a labeled source domain so that it generalizes well to an unlabeled target domain with a different data distribution. Existing DAOD methods typically fine-tune the entire source model on the target domain, resulting in unnecessary parameter updates and increased GPU memory consumption. In contrast, we show that fine-tuning only a subset of backbone layers can achieve comparable or even superior performance. In this paper, we propose Noise-Guided Layer Selection, NGLS, to efficiently identify these layers. Specifically, we measure the stability of each backbone layer by assessing the similarity of its outputs on clean inputs and noise-injected inputs, and we select stable layers for fine-tuning. To demonstrate the effectiveness of NGLS, we integrate it into both Source-Free Object Detection (SFOD) and Unsupervised Domain Adaptive Object Detection (UDAOD) methods, which use different detectors such as Faster R-CNN (FRCNN) and Deformable DETR (DeDETR) as the base model. The experimental results demonstrate that our method significantly reduces the number of trainable parameters and GPU memory usage while maintaining comparable or even surpassing performance compared to baseline methods. For example, on the Cityscapes to Foggy Cityscapes adaptation, our method reduces 98% of trainable parameters and 20% of peak memory usage when adapting a DeDETR-based SFOD model, and improves the detection performance by 0.9% mAP.

---


### 124. [HeteroGS : Heterogeneous GPU-DLA Acceleration for Real-Time 3D Gaussian Splatting on Edge Devices](https://arxiv.org/abs/2612.14477)

**<font color=#1a73e8>作者：</font>** Sewoong Park, Geonhui Lee, Yaesop Lee  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) represents 3D scenes using millions of explicit Gaussian primitives, enabling high-quality real-time novel view synthesis with superior efficiency compared to NeRF-based approaches. Despite its effectiveness, deploying 3DGS on resource-constrained embedded platforms remains challenging. A major bottleneck arises during rasterization, where sequential alpha blending operations must be performed across all pixels covered by projected Gaussian primitives, resulting in substantial memory bandwidth consumption and pixel processing overhead that hinder real-time performance. To address this challenge, we propose a heterogeneous GPU-Deep Learning Accelerator (DLA) pipeline for real-time 3DGS on embedded platforms. The proposed framework reduces rasterization workload through low-resolution rendering while preserving image quality using asynchronous DLA-based superresolution. To further improve execution efficiency, we introduce low-level renderer optimizations that reduce framework overhead, improve memory utilization, and enable efficient overlap between rendering and super-resolution inference. Furthermore, zero-copy memory binding and asynchronous pipelining minimize communication overhead and maximize hardware utilization across the GPU and DLA. Experimental results on an NVIDIA Jetson AGX Orin demonstrate that our method outperforms LightGaussian, a representative optimization-based 3DGS acceleration method, by up to 2.76x in rendering throughput while maintaining comparable rendering quality.

---


### 125. [MatNova: Asymptotically Efficient Matrix Triple PCGs with GPU Acceleration](https://arxiv.org/abs/2612.14478)

**<font color=#1a73e8>作者：</font>** Neha Jawalkar, Nishanth Chandran, Divya Gupta 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Efficient secure two-party computation (2PC) relies on correlated randomness. Pseudorandom correlation generators (PCGs) provide an efficient way to generate it from short correlated seeds that parties expand locally. Although practical PCGs exist for simple correlations such as oblivious linear evaluation (OLE), generating more complex correlations, such as the matrix triples needed for secure machine learning and data analytics, remains costly.
We present a novel PCG construction for matrix triples that reduces seed size by at least a factor of $k$, where $k$ is the matrix dimension, and computational cost by a factor of $r\log k$, where $r$ is a parameter that can be set to $64$. For $2048$ instances of $512\times512$ matrix triples, our construction achieves a $3000\times$ reduction in seed size and requires $360\times$ fewer field operations than the best prior PCG construction, due to Li et al. (Eurocrypt 2025). We further extend our construction to support convolution triples and authenticated matrix triples.
We present MatNova, the first implementation of a PCG for matrix triples, with optimized CPU and GPU implementations of our construction. Compared with prior approaches that generate matrix triples using PCGs for simpler correlations, MatNova achieves a $10^6\times$ speedup and a $3\cdot10^5\times$ reduction in communication. State-of-the-art systems for generating matrix triples use non-PCG approaches, such as homomorphic encryption (HE). Compared with the best GPU-based HE systems, MatNova achieves a $17$-$43\times$ speedup and reduces communication by $1541$-$8808\times$.

---


### 126. [Text-to-Image Diffusion Distillation with Conditional Attraction and Marginal Repulsion](https://arxiv.org/abs/2612.14481)

**<font color=#1a73e8>作者：</font>** Lu Wang, Zhenyu Zhou, Can Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-step text-to-image generation can be achieved by distilling a pretrained diffusion model with Distribution Matching Distillation (DMD), or by training a generator directly on data with drifting models. These methods impose distinct training requirements: DMD incurs substantial overhead from training an auxiliary diffusion model, whereas drifting models require large sets of generated samples for each condition to estimate the drifting field. Both limitations arise from estimating the evolving conditional generator distribution. To address this issue, we propose Conditional Attraction and Marginal Repulsion (CAMR), a framework that preserves conditional attraction while defining repulsion against the marginal reference. CAMR combines a teacher-derived field formed from the conditional-unconditional score difference with a sample-derived field that repels from the evolving generator marginal, approximated using a queue shared across conditions. This formulation removes the need for auxiliary score estimation and large sample sets for each condition. Experiments on three Stable Diffusion 3 backbones demonstrate that CAMR achieves superior generation quality while reducing training time by approximately 80% compared to DMD2. Project page: this https URL.

---


### 127. [H2-DETR: Hierarchical Hybrid Vision Transformer for Real-Time Object Detection](https://arxiv.org/abs/2612.14489)

**<font color=#1a73e8>作者：</font>** Longfei Liu, Yuting Li, Zhe Feng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Distillation from large pretrained vision transformers (ViTs) has made compact ViT backbones competitive for real-time object detection. Yet among the real-time DETRs we compare, ViT-based models tend to lag behind their CNN-based counterparts on small objects at comparable overall accuracy. This gap motivates us to rethink the feature hierarchy of compact ViTs, given the importance of multi-scale representations, particularly high-resolution features, for small-object detection. We introduce H2-DETR, a real-time detector built upon a hierarchical hybrid ViT backbone, which learns fine-scale features directly through high-resolution convolutions and uses global self-attention at coarser resolutions to capture context efficiently. To distill this multi-scale backbone from a plain ViT teacher operating on a single spatial grid, we interpolate features from multiple backbone stages to a common spatial resolution and jointly align them with those of the teacher. On VisDrone, where small objects predominate, the small and medium variants improve AP over ECDet by 3.0 and 3.6 points, respectively. H2-DETR establishes a new state of the art in real-time object detection on COCO. With Objects365 pretraining, H2-DETR improves COCO small-object AP (AP$_S$) over ECDet by 2.1--3.0 points across four model sizes. Notably, H2-DETR-X achieves 61.0 box AP on COCO, surpassing RF-DETR-2X by 0.9 points with only 41% as many parameters and 1.68$\times$ faster inference speed. It also achieves 51.1 mask AP on COCO instance segmentation, surpassing all existing real-time this http URL and pretrained models are available at this https URL.

---


### 128. [Same Pose, Different Pieces: Aligning and Canonicalizing Partial Point Clouds Across Object Categories via Semantically Guided SO(3)-Equivariant Pooling](https://arxiv.org/abs/2612.14494)

**<font color=#1a73e8>作者：</font>** Roy Amoyal, Ianir Ideses, Sagie Benaim 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most 3D registration methods assume observations of the same underlying geometry. Aligning different instances, both within and across object categories, is particularly challenging: geometry varies, and partial observations may share little or no visible structure. We tackle cross-instance and cross-category point-cloud alignment over the full SO(3) rotation space, using only geometry coordinates and without requiring overlapping regions or explicit point correspondences. Our key insight is that successful alignment requires understanding both what structures are observed and how they are oriented. We learn to infer semantic features directly from geometry, even for partial observations containing spatially disconnected regions, and combine them with SO(3)-equivariant geometric features through novel semantically guided pooling. The resulting representations enable correspondence-free, feed-forward pairwise alignment via closed-form Procrustes. For single-object canonicalization, we introduce a learnable canonical feature reference, jointly optimized with the equivariant representation, enabling independent alignment to a shared canonical frame through the same mechanism. On ShapeNetCore, our pairwise approach reduces partial-to-partial macro median rotation error from 123.5$^\circ$ to 8.2$^\circ$ and improves Acc@15$^\circ$ from 0.7% to 70.4%. Our canonicalization approach achieves 3.4$^\circ$ median error and 82.9% Acc@15$^\circ$. A single pairwise model trained on mixed-category pairs enables direct alignment across 55 cross-category combinations, achieving 2.4$^\circ$ median error and 90.3% Acc@15$^\circ$ on complete objects, and 9.9$^\circ$ and 66.8% on partial observations, without independent canonicalization. We further demonstrate robustness to near-opposite viewpoints and zero-shot transfer to real scans. Project page: this https URL

---


### 129. [Depth-Guided Colonoscopy Region Segmentation via Diffusion-Based Temporal Modeling](https://arxiv.org/abs/2612.14497)

**<font color=#1a73e8>作者：</font>** Daining Ma, Sijia Du, Qingwei Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate colonic region localization supports lesion reporting and colonoscopy quality assessment by assigning anatomical labels to video intervals. However, similar mucosal appearances across regions and redundant observations challenge 2D appearance-based temporal segmentation. Beyond visual appearance, anatomical geometry from predicted depth offers complementary cues for distinguishing colonic regions. To exploit these cues, we propose a depth-guided framework built on diffusion-based temporal modeling, incorporating depth into keyframe selection and feature representation. First, depth-guided keyframe selection (DGKS) combines appearance and depth cues to identify informative views. Second, depth-conditioned residual adaptation (DCRA) introduces depth-derived spatial residuals into RGB features, enabling the diffusion model to jointly use geometric and appearance cues for temporal segmentation. On CAS-Colon, the framework outperforms representative temporal segmentation methods, achieving an Edit score of 89.24%. It also achieves the best performance among evaluated methods on external REAL-Colon. These results demonstrate the potential of depth-derived geometry for colonic region segmentation.

---


### 130. [GazeMem: Gaze-Guided Object Memory for Long Egocentric Video Question Answering](https://arxiv.org/abs/2612.14510)

**<font color=#1a73e8>作者：</font>** Seungjoo Lee, Ashee B. Bansaal, Mayank Goel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A wearable assistant could help users recall details from past activities, such as where they left a water bottle, which requires locating relevant object observations within hours or days of video. Existing long-video question answering (QA) systems often rely on clip-level scene descriptions for retrieval, but these can omit individual objects and their details. Tracking and describing every detected object is costly, while the objects relevant to future questions are unknown. We introduce GazeMem, a gaze-guided object memory that augments existing QA systems with detailed object evidence. The wearer's gaze determines which objects receive detailed records. Because a brief look may not reveal an object's state or location, GazeMem tracks selected objects before and after moments of attention to gather complementary views. Describing these views together makes object observations searchable even when scene descriptions omit them, while retained images support inspection of visual details. At question time, GazeMem retrieves relevant object records and supplies them alongside the existing QA system's evidence, without modifying its retrieval or answering model. Across two long egocentric video QA benchmarks, GazeMem improves accuracy on object-related questions by 4.8-16.4 percentage points when integrated with two memory-based QA systems. By using gaze to select which objects receive detailed records, GazeMem matches exhaustive selection in coverage of queried objects while producing 42% fewer records.

---


### 131. [Fine-Tuning a Pretrained Actigraphy Transformer for Interpretable Mild Cognitive Impairment Classification](https://arxiv.org/abs/2612.14511)

**<font color=#1a73e8>作者：</font>** Vasileios Klearchos Chatzitolios, Eleni Panagiotopoulou, Alberto Moreno 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Mild cognitive impairment (MCI) is a prodromal stage of dementia for which scalable, low-burden assessment tools remain limited. Wrist actigraphy captures circadian rest-activity patterns associated with cognitive status, yet machine learning approaches based on hand-crafted actigraphy features have achieved only modest MCI discrimination (AUC $\approx$ 0.70). We investigated whether an actigraphy foundation model could perform comparably without feature engineering and whether its learned representations could be interpreted in terms of circadian patterns relevant to MCI. We fine-tuned the Pretrained Actigraphy Transformer (PAT), pretrained on 29,307 NHANES participants, for binary classification of cognitively normal (NC) versus MCI subjects using six-day wrist-actigraphy recordings from 150 clinically characterized participants in the ALBION cohort. Two fine-tuning strategies were evaluated: a frozen encoder and ULMFiT-style partial adaptation. The model achieved an AUC of approximately 0.70 and a Matthews Correlation Coefficient of approximately 0.49, comparable to feature-engineered baselines evaluated on the same cohort. We used an interpretability framework including Integrated Gradients with a fold-specific healthy-control baseline, learned attention pooling, and occlusion analysis to reveal a polarity-switching circadian sensitivity profile in which both elevated nocturnal activity and daytime hypoactivity contributed toward MCI classification. Partial encoder adaptation refined these representations without substantially altering their temporal organization. As a single-cohort proof of concept, these findings demonstrate that pretrained actigraphy representations transfer to MCI classification and provide interpretable insight into the temporal features underlying deep learning model predictions.

---


### 132. [CIDER: Progressive Cell-Conditioning for Drug Synergy Prediction](https://arxiv.org/abs/2612.14516)

**<font color=#1a73e8>作者：</font>** Jixuan Peng, Tingfang Wu, Weiran Cai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Drug synergy prediction aims to determine whether a drug pair produces synergistic effects in a specific cellular context. The task is challenging because the same drug pair may produce markedly different responses across cellular environments. Although recent methods use the target cell to adapt drug representations, drug-cell interactions, or cell-specific biological networks, cellular context is typically applied within a particular representation pathway. Less explored is how the same cellular condition can be preserved when independently encoded molecular features and relational evidence are brought into interaction. We propose CIDER, a framework that treats the target cell explicitly as a persistent conditioning variable across biological views. Intra-view cell conditioning reprograms drug features in each of the microscopic molecular and macroscopic KG-derived relational views. Cross-view cell conditioning then uses a cell-anchored summary from one view to condition the complementary view, enabling cell-mediated evidence exchange. Experiments on DrugCombDB and OncologyScreen show that CIDER consistently outperforms strong baselines in transductive and cold-start settings. Ablations further show that both view-specific cell conditioning and cell-mediated cross-view exchange contribute beyond late fusion of individually conditioned views. A literature-supported case study provides qualitative evidence for the biological plausibility of high-ranking unobserved candidates. Overall, the results highlight persistent cell conditioning of heterogeneous biological evidence as an effective strategy for robust drug synergy prediction.

---


### 133. [LoopChem: Addressing Representation Alignment and Derivation-State Decay across Loops in Molecular String Generation](https://arxiv.org/abs/2612.14519)

**<font color=#1a73e8>作者：</font>** Farshad Noravesh, Gholamreza Haffari, Mohammad Sajjad Ghaemi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Weight-tied recursive (looped) transformers offer strong parameter efficiency for sequential modeling by reusing a single shared block across recurrent passes, yet applying them to molecular string generation (SMILES) often causes representation alignment drift and derivation-state decay across deep loops. We introduce \textbf{LoopChem}, a parameter-efficient looped transformer for de novo molecular generation evaluated on \textbf{QM9}, \textbf{ZINC250k}, \textbf{ChEMBL}, and \textbf{COCONUT}. LoopChem combines continuous step-positional injection, layer-normalization re-centering, and an auxiliary centered kernel alignment (CKA) training objective to anchor latent representations to initial token semantics and preserve formal grammar states across recurrent iterations. We analyze fixed-point attractor collapse, chaotic trajectories, and step-modulated stability via CKA and contraction mapping theory, and introduce a parameter-free, inference-only CKA-convergence early stopping rule for token-adaptive compute depth. Across benchmarks, LoopChem achieves near-parity with 8-layer decoders and outperforms MolGPT (up to $99.2\%$ validity on QM9 and CKA $>0.88$ across loops), while reducing parameter counts by up to $7.1\times$ ($<15\%$ of baseline parameters), cutting peak GPU VRAM by over $70\%$, and boosting throughput by $20\%$ (from $3,120$ to $3,740$ tokens/sec at $\tau_{\text{CKA}}=10^{-3}$) without auxiliary halting heads.

---


### 134. [GeoRefiner: Ephemeris- and Attitude-Free Georeferencing of Satellite Imagery via Deep Feature Matching and Rational Function Models](https://arxiv.org/abs/2612.14524)

**<font color=#1a73e8>作者：</font>** Luca Marini, Joris Timmermans, Gabriele Meoni 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Small satellites often lack accurate geolocation, limiting their use in precision Earth observation applications such as disaster monitoring. For PhiSat-2, the observed onboard georeferencing errors reach 5.6-35.9 km. We present GeoRefiner, a largely automated pipeline that corrects these errors without satellite ephemeris, attitude records, a sensor model or manually collected ground control points. GeoRefiner matches each tile against a temporally close Sentinel-2 L1C reference with deep feature matchers, assigns each correspondence a digital elevation model (DEM) height and fits a 3D rational function model (RFM) with height-free denominators from scratch. Because the correspondences contain many outliers, hypotheses are generated with a six-point first-order RFM and the full model is estimated by local optimization (RFM1-LO). Per-pixel georeferencing maps are obtained by inverting the RFM, and monotonicity-constrained refinement (MCR) replaces local coordinate reversals. On seven PhiSat-2 tiles spanning coastal, urban, arid, forested and mountainous terrain, evaluated at 13-15 independent check points per tile, GeoRefiner reduces the RMSE with respect to Sentinel-2 to 4.9-18.4 m (mean 10.6 m). Among nine sparse and dense matchers, only RoMa stays below 19 m at every site. Compared with RANSAC on the full RFM, RFM1-LO lowers the error in most matcher-site pairs and halves RoMa's worst-site error. DEM heights reduce the error 20-fold on Alpine terrain viewed about 12° off nadir, whereas an optional water filter and MCR bring no significant gain.

---


### 135. [Beyond Vertex Interpolation: Mesh-Coupled Residual Appearance for Novel View Synthesis](https://arxiv.org/abs/2612.14535)

**<font color=#1a73e8>作者：</font>** Jiaxiang Pan, Ting Wu, Jianan Fu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Radiance fields based on triangle primitives offer a promising path toward integrating novel view synthesis (NVS) with standard mesh-based graphics pipelines. MeshSplatting advances this direction by optimizing opaque, connected meshes for NVS. However, it loses fine-grained appearance details due to the linear interpolation of per-vertex attributes within each triangle. To overcome this limitation, we present Beyond Vertex Interpolation (BVI), a residual neural appearance field that recovers high-frequency details within each face. To attach residual appearance to visible mesh support, BVI selects the triangle with the largest alpha-compositing contribution and lifts its rasterized barycentric coordinates to a 3D point. At the queried surface points, a hash encoder maps positions to multiresolution spatial features. A compact MLP decodes these features into degree-3 residual spherical-harmonic coefficients, which are evaluated along the viewing direction to produce an RGB correction, enabling nonlinear appearance variation within each face. The field adds its correction to the mesh rendering, and both are trained jointly against the ground-truth image. Across 13 scenes from Mip-NeRF360, Tanks and Temples, and Deep Blending, BVI achieves the best mean PSNR, SSIM, and LPIPS among the compared mesh-based NVS methods, reducing mean LPIPS from 0.310 to 0.260, a 16.1% relative reduction over the previous state-of-the-art method, MeshSplatting.

---


### 136. [AfricanHealth Lingual: A 546-Hour Parallel Scripted Maternal and Child Health Speech Corpus for Four Nigerian Languages](https://arxiv.org/abs/2612.14539)

**<font color=#1a73e8>作者：</font>** Thanni Adewuyi, Lily Aimas-Love, Samuel Omolaiye 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We introduce AfricanHealth Lingual, a parallel scripted speech corpus for maternal health, child health, and vaccination communication in four Nigerian languages: Yoruba, Hausa, Igbo, and Nigerian Pidgin. The corpus comprises 200,000 utterances totaling 546.59 hours of 16 kHz mono speech from 233 speakers, balanced at 50,000 utterances per language (~4.36 million whitespace-delimited tokens). De-identified English healthcare texts from clinical question banks, maternal-health guidelines, medical literature, electronic medical records, and chatbot conversations were clinically reviewed by 13 contracted female physicians and an internal physician team over ten working days (140,085 candidates; 106,637 approved prompts). All four language teams followed a unified four-stage platform workflow (native translation, translation validation, speech recording, and recording validation), preserving native orthography and diacritic tone marks while linking every recording to its English prompt. Deterministic audio auditing and parallel-first selection yield 49,980 four-language recording groups spanning 48,545 distinct English sentences. We establish matched-size speaker-disjoint ASR benchmarks by fine-tuning Whisper-small (244M) and XLS-R-300M (300M) separately per language under identical splits and diacritic-preserving NFC scoring. Full-test WER ranges from 10.75% to 13.98% on Yoruba, Hausa, and Nigerian Pidgin, and 40.27% to 40.68% on Igbo (CER 3.75%-13.34%). Across all four languages, XLS-R achieves 11.2%-24.2% lower CER and 13-32x faster greedy decoding than Whisper, whereas Whisper attains lower WER on Yoruba and Nigerian Pidgin. Restricting evaluation to strictly unseen scripts shifts WER by less than 0.9 percentage points across all eight models.

---


### 137. [AsymmAR: Effects of Asymmetric Augmented Reality Access in Co-located Collaboration](https://arxiv.org/abs/2612.14541)

**<font color=#1a73e8>作者：</font>** Michael Anderson, Rajas Kejriwal, Nelusa Pathmanathan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Collaboration is a key application of augmented reality (AR) systems and has been extensively explored for both remote and co-located contexts. Especially in co-located collaboration, embedding information into the environment through AR can improve communication and efficiency. These benefits have been found in symmetric scenarios where everyone had access to AR. Asymmetric collaboration, where the access to AR content is limited, presents unique challenges arising from unequal access to information not present in symmetric scenarios. Nonetheless, this situation remains underexplored, and the impact of AR on communication, role definitions, and teamwork is unclear.
To understand the effects of asymmetrical access to AR content, we conducted a user study with 24 participants solving tangram puzzles in pairs. Participants had to solve the task either with access to an AR outline of the puzzle shown on an optical see-through display (HoloLens 2) or only the outline on a poster on the wall. Participants solved the task in a symmetrical condition (both having no access to AR or both having access to AR) or an asymmetrical condition (only 1 partner having access to AR). Our findings show that AR always improved how fast participants assembled the puzzle, even in asymmetrical conditions. Additionally, access to AR overlays significantly affected communication, gaze behavior, and engagement of the participants, highlighting challenges that must be overcome to support smooth collaborations in asymmetric constellations.

---


### 138. [h2-tsne: Linear-Time t-SNE via H$^2$ Matrix-Vector Multiplication](https://arxiv.org/abs/2612.14547)

**<font color=#1a73e8>作者：</font>** Xin Xing  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> t-Distributed stochastic neighbor embedding (t-SNE) is one of the most widely used tools for visualizing high-dimensional data, but every iteration requires the repulsive forces between all pairs of embedded points, an $O(N^2)$ computation. Existing accelerations approximate these forces with Barnes-Hut trees, at $O(N\log N)$ cost, or with FFT-based interpolation on a regular grid, whose accuracy is set by discretization parameters and which released implementations provide only in one and two dimensions. We present h2-tsne, which computes the repulsive forces as $1+d$ matrix-vector products with a single translation-invariant kernel matrix on the $d$-dimensional embedding, evaluated in $O(N)$ time with H$^2$ matrices under one error tolerance. The computation can be reduced further without sacrificing embedding quality: reusing the repulsive force rather than the H$^2$ matrix, whose entries depend on the embedding, amortizes the construction cost to $O(N/r)$ per iteration for a rebuild period $r$. On a single-cell atlas with up to one million points, h2-tsne scales linearly in $N$. In two dimensions, at embedding quality matched to FFT-based FIt-SNE, it optimizes 2.1-4.0x faster on one thread and 4.7-11.6x faster on twelve threads. In three dimensions, where FIt-SNE falls back to its Barnes-Hut gradient, h2-tsne is 2.9-5.1x faster on one thread and 9.4-15.6x faster on twelve threads. h2-tsne is available as the open-source Python package tsne-h2pack.

---


### 139. [Rig Attention: Training-Free Multi-Camera Video Generation](https://arxiv.org/abs/2612.14551)

**<font color=#1a73e8>作者：</font>** Or Greenberg, Michael Green, Eran Kishon 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-video diffusion models have no notion of a multi-camera rig: separate runs from one prompt yield unrelated scenes. Training-free methods trade cross-view consistency for per-view quality: panorama methods join the views at low per-view quality under one global condition, while overlap-editing methods align only the pixels that cameras share. Shared attention across cameras, the standard training-free alternative, fails on RoPE-based video transformers: every camera uses the same positions, so a neighbour lands on top of the attending camera's frame and the views copy one another. We introduce Rig Attention (RigAttn), a training-free mechanism that makes the camera calibration an input to generation. Each camera runs its own copy of the frozen model, and its self-attention also reads the tokens of neighbouring cameras, with their RoPE positions reassigned to where their rays fall in its own frame and continued past its borders. Each view thus remains a full-resolution video with its own prompt or condition, yet the views form one scene, even when the cameras share no pixels. On such a rig, RigAttn is the only method that joins the views while staying close to the backbone's per-view quality, and it ranks first overall, both on the metrics and in a user study. On nuScenes, it has the lowest cross-view error (MEt3R 0.306) of the tested automotive generators, all trained on that dataset, with competitive fidelity. Finally, we demonstrate that the mechanism also transfers to text-to-image and text-to-audio models. Code, videos and demos are on the project page.

---


### 140. [Probabilistic Time-aligned Tensor Decomposition for Spike Count Data](https://arxiv.org/abs/2612.14558)

**<font color=#1a73e8>作者：</font>** Yididiya Y. Nadew, Xuhui Fan, Christopher John Quinn  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In neuroscience, experiments are often conducted in repeated trials under controlled conditions, yielding high-dimensional spike count data sets. A central challenge is to disentangle and interpret the multiple sources of variability across trials, time, and neurons. Tensor decomposition is a widely used framework for uncovering such variability via a low-dimensional representation. However, multi-trial neural data often exhibit temporal distortions, such as shifts, stretches, and compressions, that violate the assumptions of standard tensor models. Recent approaches incorporate parametric time-warping to align the trials into a common temporal profile. Yet these methods require the selection of warping functions and a complex fitting procedure, limiting their broader applicability. In this work, we present an efficient, probabilistic \underline{T}ime-aligned \underline{Te}nsor \underline{D}ecomposition (\tted) model based on smooth Gaussian processes and a rich class of warping functions. Our inference jointly learns latent factors and trial alignments in a principled manner. We present experiments on both synthetic and real-world data sets that show the effectiveness of our method.

---


### 141. [Morph-VTON: Morphology-aware Virtual Try-on for Individualized Garment Adaptation](https://arxiv.org/abs/2612.14561)

**<font color=#1a73e8>作者：</font>** Tongze Wang, Jing Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The same garment can drape differently on wearers of similar height and weight because their body proportions and local contours vary. We propose Morph-VTON, a diffusion-based framework for individualized garment adaptation that uses 3D body geometry estimated from a single image to capture wearer-specific variations in silhouette and folds while preserving the reference garment's cut and visual details. Its Multi-scale Morphology-aware Adapter encodes depth and surface normals rendered from the estimated body mesh and injects these features into the denoising network at multiple resolutions, providing spatial cues about body proportions and local surface orientation. The Human-Garment Semantic Interaction module uses bidirectional attention to refine reference garment features using geometry-informed person features. This helps the model capture how closely a fitted or loose garment follows the wearer's contours. Morph-VTON achieves the lowest FID and KID among the evaluated methods in both paired and unpaired settings on VITON-HD and across all three garment categories on DressCode. In a user study with 63 participants, Morph-VTON was selected in 67.3 percent of evaluations for perceived body-shape adaptation, compared with 16.3 percent for the strongest baseline. Source code is available at this https URL

---


### 142. [LoST: Localized Sparse Fine-Tuning for Large-Scale Pre-Trained Models](https://arxiv.org/abs/2612.14563)

**<font color=#1a73e8>作者：</font>** Zijun Xiong, Xianchao Guan, Zheng Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Parameter-efficient fine-tuning (PEFT) provides a practical alternative to full fine-tuning (FFT) for adapting large-scale pre-trained models, yet existing low-rank and sparse paradigms face fundamental structural limitations: low-rank methods constrain updates to a restricted subspace, while contemporary sparse methods often rely on decentralized sparsity patterns that fail to ensure complete information propagation. To address these issues, we propose Localized Sparse Fine-Tuning (LoST), a deterministic and structurally guided framework that enhances expressivity and stability through two complementary components. At the intra-layer level, a Regularized Sparsity Pattern (RSP) guarantees that every input sub-vector contributes to all output dimensions through localized structured updates. At the inter-layer level, a Pattern Sliding Mechanism (PSM) systematically varies sparsity patterns across depth to enrich information pathways and improve representational flexibility. Experiments across 21 tasks in four domains demonstrate that LoST consistently outperforms state-of-the-art low-rank and sparse baselines while maintaining strong parameter efficiency. Notably, LoST even surpasses FFT on several benchmarks, highlighting its effectiveness and robustness. Code is available at this https URL.

---


### 143. [Mono4D: Lifting Single-Image 3D Gaussian Reconstruction to Coherent 4D Scenes from Monocular Videos](https://arxiv.org/abs/2612.14568)

**<font color=#1a73e8>作者：</font>** Jingrui Ye, Ziqi Zhang, Linjie Guan 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monocular 4D scene reconstruction is a challenging yet important task for immersive 3D applications. Existing optimization-based methods require multi-view inputs and costly per-scene optimization, while camera-controlled video generation lacks explicit 3D representations and demands repeated inference for new camera trajectories; recent feedforward 3D reconstruction models perform well on static scenes but suffer from severe geometric and inter-frame inconsistencies on dynamic scenes. To address these challenges, we introduce Mono4D, a framework built upon geometry-aligned temporal Gaussian consolidation that lifts single-image feedforward 3DGS models to monocular dynamic videos without extra 4D training or per-scene optimization, enabling efficient nearby novel view rendering. Given a monocular video, Mono4D first estimates camera poses and obtains frame-wise 3DGS predictions from the feedforward backbone, then aligns per-frame Gaussian primitives into a shared world coordinate via geometry alignment and cross-frame correspondence. Background Gaussians across frames are aggregated into a globally coherent representation via spatial fusion, while foregrounds are modeled as temporally indexed Gaussian sequences. A boundary-aware Gaussian assignment strategy reduces edge artifacts near fine structures. We further propose motion-aware spatiotemporal Gaussian encoding leveraging spatial sparsity and temporal redundancy via Gaussian pruning, cluster-level motion encoding and residual coding for compact 4D scene representation. Experiments on novel view synthesis benchmarks show that Mono4D outperforms existing approaches for monocular 4D reconstruction in visual fidelity and inference efficiency.

---


### 144. [High-Probability Global Convergence of Stochastic PPO-Clip with Regularized Policy Objectives](https://arxiv.org/abs/2612.14570)

**<font color=#1a73e8>作者：</font>** Qiming Dai, Yin Liu, Zaiwen Wen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> PPO-Clip is one of the most widely used policy optimization algorithms in reinforcement learning. However, its theoretical behavior remains insufficiently understood in stochastic settings. To address this gap, we study stochastic PPO-Clip in discounted finite MDPs with tabular softmax policies and regularized policy objectives. Although simplified, this setting preserves the main analytical difficulties of PPO-Clip and permits a precise characterization of its optimization geometry. In particular, within a suitable interior region, the forward KL regularized objective is locally smooth and satisfies a Polyak-Łojasiewicz (PL) inequality. In the deterministic setting, these properties can be exploited because the iterates can be shown to remain in such a region. Establishing the same pathwise containment in the stochastic setting is substantially more delicate and requires careful treatment of sampling errors and data reuse. We combine this local geometry with a pathwise ascent analysis to prove high-probability last-iterate bounds for stochastic PPO-Clip, with an explicit error neighborhood determined by bias and accumulated stochastic errors. The analysis further extends to a class of coercive \(f\)-divergences satisfying suitable regularity and curvature conditions. Numerical experiments are also conducted to support the theoretical findings.

---


### 145. [SRCE: Sensor-Relative Context Encoding for Ultra-Sparse LiDAR Object Detection](https://arxiv.org/abs/2612.14576)

**<font color=#1a73e8>作者：</font>** Xin Zhao, Kun Jiang, Mengmeng Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable detection of distant obstacles is essential for autonomous driving, as it enables timely hazard assessment and motion planning. However, limited spatial sampling at long range and partial occlusion can leave road users represented by only a few LiDAR returns, making them difficult to distinguish from surrounding clutter. We propose Sensor-Relative Context Encoding (SRCE), which organizes surrounding returns using the sensor origin and nearby observed surfaces as geometric references, encoding local support, inward-outward distributions, and relative height. A shared encoder and conditional residual fusion module integrate this context into detection features at distant, sparsely sampled locations, complementing the limited geometry of the target itself. In a matched-budget ten-class nuScenes experiment, SRCE increased correct car and pedestrian detections by 3.06% and 10.98%, respectively, over an advanced sparse baseline for targets at 40-50 m with one to five returns. Their false positives per frame decreased from 0.275 to 0.256 and from 0.565 to 0.518; ten-class sparse mean center-distance AP increased from 7.66% to 8.07%. Car and pedestrian detections also increase with fewer realized false positives across all five evaluated development-budget settings, showing that the improvement is not confined to a single operating point. Separate training and evaluation on Waymo road scenes and STF data containing adverse weather examined applicability across sensor configurations and environmental conditions, with improvements for some distant ultra-sparse targets. These findings show that explicitly representing the geometry of surrounding measurements can complement learned object features under sparse sampling, improving the use of available LiDAR observations for long-range perception.

---


### 146. [AtlasFunGraph: Semantic Atlas-Guided Functional 3D Scene Graph Construction](https://arxiv.org/abs/2612.14580)

**<font color=#1a73e8>作者：</font>** Jun Tian, Zhichao Liao, Yangqianyun Ou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Functional 3D scene graphs encode objects, functional parts, and their relationships to support scene understanding and interaction. However, existing methods struggle with fine-grained part detection and reliable functional relation inference. We propose AtlasFunGraph, a Semantic Atlas-guided framework for functional 3D scene graph construction. The Semantic Atlas progressively updates scene-specific knowledge of object and part categories, part--host ownership links, and local functional relation templates, guiding hierarchical part detection and local relation candidate generation. Hierarchical detection combines global and host-conditioned searches to improve part coverage, while local-to-remote reasoning integrates semantic, geometric, and multi-view evidence to establish local functional structures that guide remote relation inference. Experiments on SceneFun3D, FunGraph3D, and FunThor show that AtlasFunGraph outperforms the best baseline for each dataset and metric by 17.5, 13.0, and 22.0 percentage points in part node R@3, and by 11.3, 17.8, and 34.8 percentage points in overall functional triplet R@5, respectively. Downstream functional question answering further validates its utility for functional reasoning and operation planning. The code is available at this https URL

---


### 147. [Finding a Reference in the Reference-Free: Revealing Image Quality through Diffusion Inversion Gaussianity](https://arxiv.org/abs/2612.14590)

**<font color=#1a73e8>作者：</font>** Kejin Li, Fangyuan Qi, Yue Shi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion models learn to generate natural images by transforming Gaussian noise into samples from a complex image distribution. While previous studies mainly exploit this forward generation process, we ask whether the inverse trajectory can reveal information about the observed image itself. We discover that diffusion inversion provides a measurable signal of observation-prior compatibility: high-quality images that better agree with the learned image distribution tend to recover terminal latents with Gaussian-like statistics, whereas low-quality images induce increasingly atypical latent distributions. Based on this finding, we introduce Diffusion Inversion Gaussianity Score (DIGS), a training-free measure that evaluates image quality by quantifying the deviation of inversion latents from the intrinsic Gaussian prior. Beyond marginal statistics, we further characterize channel-wise and spatial deviations to obtain DIGS$^{*}$. Extensive experiments demonstrate that diffusion inversion statistics correlate strongly with human perceptual judgments across authentic and synthetic distortions and achieve state-of-the-art (SOTA) performance among training-free no-reference image quality assessment methods, without reference images, or additional training. Our results reveal diffusion inversion as a new measurement space for probing how observations interact with learned generative priors.

---


### 148. [Applying Reinforcement Learning to Fast Matrix Multiplication via Flip Graphs](https://arxiv.org/abs/2612.14593)

**<font color=#1a73e8>作者：</font>** Haoshuo Fu, Masood S. Mortazavi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Beginning with Volker Strassen's discovery, which reduced the rank for $2 \times 2 \times 2$ matrix multiplication from $8$ to $7$, a variety of schemes have been developed and used to discover rank reductions -- some direct and some dependent on earlier reductions. The problem poses challenges related to the large exploration space and the plethora of symmetries involved. In the present work, we first review and advance a scheme for finding reductions by random walks on (term-rewriting) ``flip graphs''. Next, inspired by reinforcement learning ideas, we develop a model for inferring more effective tours of flip graphs. We train a decision transformer using successful and efficient random-walk sequences that reduce the $2 \times 2 \times 2$ multiplication rank from $8$ to $7$. We use the trained decision transformer to infer rank reductions in other small-format matrix multiplications such as $2 \times 3 \times 3$, $2 \times 3 \times 4$, and $3 \times 3 \times 3$. This transition proves that our model has generalization capabilities, and that our scheme can be an effective method for rank reduction in a range of formats. Furthermore, our model significantly decreases the number of steps required to arrive at reduced ranks.

---


### 149. [VistaSpec: Preventing Speculative Decoding Degradation in Long-Horizon Multimodal Agents](https://arxiv.org/abs/2612.14598)

**<font color=#1a73e8>作者：</font>** Hengjie Zhu, Bo Wang, Dayan Wu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent works accelerate vision-language generation via speculative decoding with lightweight feature-level drafters. However, we find that directly applying existing drafters to long-horizon multimodal agents suffers from steady speedup erosion as interaction turns accumulate. We further analyze the causes of this degradation through controlled experiments, tracing it to unpruned drafter caches with rotary position gaps and past-image shifts in target hidden features. Based on these findings, we introduce VistaSpec, a lossless, retraining-free framework that manages agent history along two dimensions: drafter context and feature alignment. For drafter context, we propose Turn-Aware Context Compaction, which physically prunes distant turns from the draft cache into contiguous gap-free positions to bound latency and restore local attention. For feature alignment, we propose Visually Gated Feature Rectification, which gates a low-rank multi-depth residual on hidden-history target attention mass to realign shifted target features without environment labels. Experiments across three target architectures, seven drafters, and four long-horizon benchmarks show that VistaSpec eliminates trajectory erosion with exact greedy outputs, achieving up to 5.79x decode speedup over autoregressive decoding and 2.29x --2.86x over native drafters. Code is available at this https URL.

---


### 150. [PathoAlign: Pathology-Adapted Dense Correspondence for Gigapixel Whole-Slide Image Registration](https://arxiv.org/abs/2612.14605)

**<font color=#1a73e8>作者：</font>** Yi Wang, Jiamin Yang, Xiaoyu Tang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Whole-slide image (WSI) registration is fundamental to integrating spatial information across tissue sections, enabling quantitative biological and medical studies of tissue organization, disease processes, and three-dimensional anatomy. Existing WSI registration methods are predominantly landmark- or anchor-based and rely on sparse correspondences or isolated local regions. Such representations provide insufficient spatial constraints for complex local alignment because gigapixel WSIs contain substantially denser structures over a wider range of scales than ordinary images. Additionally, in existing dense matching methods, coarse errors constrain subsequent local refinement, and the best resolution varies across WSI pairs. We present PathoAlign, the first pathology-adapted dense feature matching-based WSI registration model. PathoAlign combines large-scale synthetic WSI training, quality-aware supervision, and multi-resolution correspondence fusion during inference to achieve robust global matching and accurate local refinement under cross-stain appearance variation, nonlinear deformation, and partial tissue loss. Extensive experiments on multiple public benchmarks and a new expert-annotated serial-section mouse retinal dataset for three-dimensional reconstruction demonstrate state-of-the-art performance, particularly in challenging registration scenarios.

---


> [!TIP]
> 当前位于：**101-150**（第 3/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
