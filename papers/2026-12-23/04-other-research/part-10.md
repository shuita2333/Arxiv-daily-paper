# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**451-500**（第 10/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-500** | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

---

### 451. [KinePart: Self-Discovered Kinematic Part States for 4D Controllable Video World Models](https://arxiv.org/abs/2612.34143)

**<font color=#1a73e8>作者：</font>** Quanhui Tang, Daiguo Zhou, Peng Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models require precise, disentangled 3D control over both camera ego-motion and dynamic foreground objects. However, existing 3D-aware frameworks typically represent each object as a single monolithic proxy, leaving fine-grained articulated motion to the generative prior, while point-based and parametric alternatives either lack compact part-level handles or remain restricted to specific categories. We introduce KinePart, a video world model for part-level 4D control that jointly directs camera trajectories and articulated part dynamics from a reference image. At the core of our approach is the Kinematic Part State (KPS), a compact representation pairing a static background point cloud with oriented part ellipsoids governed by continuous-time SE(3) trajectories in a shared world frame. Given monocular videos, we discover category-agnostic, piecewise-rigid parts by partitioning 3D point tracks via motion-rigidity spectral clustering, and parameterize each part trajectory with a dual polynomial-Fourier basis to suppress tracking jitter and interpolate occlusions. Using canonical principal-axis color coding to resolve axial rotational ambiguities, we then project the KPS into pixel-aligned RGB, depth, and mask control maps, conditioning a frozen video diffusion backbone via a lightweight adapter. This explicit formulation naturally supports training-free part-level edits, including motion freezing, amplification, and temporal retiming. For scalable training and benchmarking, we build an automated monocular annotation pipeline and curate KineParts-106K, a dataset of 106.5K real-world video clips annotated with captions and 4D part trajectories. Extensive experiments show that KinePart achieves an FVD of 28.8 and reduces endpoint tracking error by 65.4% and 67.2% relative to 4Director and VerseCrafter, respectively, while preserving object identity and camera fidelity.

---


### 452. [How Many Tags Does Flat NER Need? Minimum Alphabets, Capacity, and Redundancy](https://arxiv.org/abs/2612.34150)

**<font color=#1a73e8>作者：</font>** Yingjia Cai  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Sequence labeling for flat named entity recognition (NER) uses tag sets of several sizes: with $N$ entity types, IO has $N+1$ tags, BIO $2N+1$, BIOES $4N+1$, and other schemes fall in between. We ask which of these sizes the task actually requires, and what the extra tags provide. First, $N+2$ tags are the minimum for encoding every flat annotation without loss: IO fails only because it cannot separate two adjacent entities of the same type, and a single extra tag fixes this. Counting annotations exactly shows that this minimum stays nearly tight even if tags need not be assigned one per token. Second, we introduce Untyped-I BIO, which keeps BIO's typed begin tags but replaces its $N$ continuation tags with a single untyped $I$ ($N+2$ tags); it attains the minimum, and it is the only scheme of that size in which every left-to-right decoding action has a fixed tag. Requiring instead that every tag be readable without context yields BIO, and adding one token of lookahead to each yields simplified BILOU and BIOES. Finally, because all of these schemes have the same number of valid tag sequences, their extra tags can be compared directly as redundancy: about one bit per token for BIO and simplified BILOU and two for BIOES; this redundancy is what tag-bigram constraints exploit to catch invalid sequences.

---


### 453. [Learning near-identity transport from unlabelled particle snapshots](https://arxiv.org/abs/2612.34155)

**<font color=#1a73e8>作者：</font>** E. Li, W. Cheng, J. Wong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Two point clouds can be close in Wasserstein distance while the particles generating them move substantially farther. We ask how many particles resolve the velocity of the distribution when the particle identities have been erased. In a periodic Sobolev model we obtain matching minimax bounds for the normalized transport displacement with an unknown source density. The risk depends on the lag, signal amplitude and physical movement through a frequency sum. For order-one velocities, the necessary and sufficient consistency conditions are $Nh^2\to\infty$ for independent snapshots, $Nh\to\infty$ under a diffusive movement bound, and $N\to\infty$ under an order-$h$ movement bound. A monotone inverse equation attains these rates using the difference of empirical measures. A restriction to convex residual maps with $J$ supporting planes adds a sharp $J^{-2/d}$ term to squared field risk. We also give conditions for accelerated fitting across bursts, a two-lag temporal lower bound and a positive Euler correction for an integrated fast process. Equal first-order density expansions and equal covariances can coexist with different tail classes. Experiments compare fixed and resampled clouds, nonlinear inversion, two-dimensional diffusion, chemotaxis and a trading model with feedback. They exhibit both substantial savings from initialization and a reversal when the sequence of fits changes abruptly.

---


### 454. [Efficient First-Order Contextual Bandits with Large Action Spaces](https://arxiv.org/abs/2612.34157)

**<font color=#1a73e8>作者：</font>** Mason Yin, Hao Qin, Chicheng Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study contextual bandits and semi-bandits with large action spaces, where regret bounds that scale with the number of actions can become vacuous. For contextual bandits with continuous actions, we compete with the best $h$-smoothed policy, whose action distributions have density bounded by $1/h$ relative to a base measure. For contextual combinatorial semi-bandits (CCSB), we compete with the best policy selecting a feasible combinatorial action at each context. Under realizability assumptions with respect to a mean-loss function class $\mathcal F$, we develop efficient algorithms for both settings assuming access to an online regression oracle. For finite $\mathcal F$, we establish expected regret bounds of $O(\sqrt{L_T^\star\log|\mathcal F|/h}+\log|\mathcal F|/h)$ for continuous actions and $O(\sqrt{A L_T^\star\log|\mathcal F|}+A\log|\mathcal F|)$ for CCSB with $A$ base arms, where $L_T^\star$ denotes the expected cumulative loss of the best policy in the respective setting. Neither algorithm needs prior knowledge of $L_T^\star$. Before our work, efficient algorithms with such first-order regret bounds for contextual bandits with general function classes were only known in the discrete-action setting. Our analysis uses an adaptive relaxation of the optimization problem underlying the decision-estimation coefficient (DEC), with a Hellinger-type estimation penalty. As a by-product, we establish a new one-sided error bound for off-policy evaluation based on log-loss regression, which may be of independent interest.

---


### 455. [FedDAP+: Reliability-Aware Domain-Specific Prototype Learning for Federated Learning](https://arxiv.org/abs/2612.34186)

**<font color=#1a73e8>作者：</font>** Huy Q. Le, Loc X. Nguyen, Yu Qiao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Federated learning (FL) enables multiple clients to collaboratively train a global model without sharing private data. However, clients in practical FL scenarios often collect data from different domains, leading to severe domain shift and degraded global model performance. In our conference work, we addressed this problem by constructing domain-specific prototypes to preserve domain semantics and guide local training. However, this approach assumes that every class is observed within each domain, which may not hold when clients have heterogeneous label distributions. The coexistence of domain and label heterogeneity introduces two major challenges. First, domain-specific prototypes may be missing or unreliable when the corresponding classes are absent or represented by only a few samples. Second, local classifiers tend to be biased toward locally dominant classes, resulting in biased global decision boundaries after model aggregation. To address these challenges, we propose FedDAP+, which consists of two complementary components. First, we introduce a reliability-aware prototype refinement mechanism that reconstructs missing prototypes and refines unreliable ones on the server using same-class prototypes from other domains. Second, we introduce a prototype-guided classifier calibration that uses the refined prototypes as anchors to correct the biased classifiers and align decision boundaries across clients. These two components complement each other, as prototype refinement provides more reliable anchors for classifier calibration. Extensive experiments on DomainNet, Office-10, and PACS demonstrate the effectiveness of FedDAP+ under coupled domain and label heterogeneity.

---


### 456. [Motion Planning Before Pixel Synthesis in Image-to-Video Generation](https://arxiv.org/abs/2612.34189)

**<font color=#1a73e8>作者：</font>** Qingran Cai, Huaiyu Wu, Shaobo Cui  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video diffusion models can render strikingly realistic collisions yet send objects flying, make them vanish, or stop a collision chain early. Existing methods guide denoising with physical supervision or supply external motion controls. We identify motion-state leakage as a shortcut in standard diffusion training, which couples motion reasoning with pixel synthesis. At most noise levels, noisy target frames reveal which objects move, allowing the denoiser to recover part of the collision outcome without inferring it from the initial scene. Motivated by this finding, we present Augur, an image-to-video model that plans motion before it paints the pixels. Given the first frame and prompt, a physicist pass groups pixels into objects and predicts their motion, and a painter pass of the same model renders the video along that plan. To supply object-level physics supervision at scale and evaluate collisions beyond visual fidelity, we introduce ChainReaction-52K, with 52K videos of 13.7K simulated scenes spanning 420 mechanisms. Within the same mechanism, a small change in release height can determine whether a ball reaches the next object. Per-object 3D trajectories supervise the plan and let us score which objects move and in what direction. On held-out scenes, Augur achieves 18% to 54% higher direction-aware balanced accuracy than four physics-aware methods and standard fine-tuning. It scores 83.2% on Cosmos3-Edge and 84.7% on Wan2.2-TI2V-5B while maintaining comparable visual quality.

---


### 457. [Co-occurring Emotion Prototype Learning for Multi-label Emotion Recognition in Conversation](https://arxiv.org/abs/2612.34190)

**<font color=#1a73e8>作者：</font>** Xinzheng Wang, Dongsheng Hong, Chao Che 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-label Emotion Recognition in Conversation aims to identify multiple emotions expressed in each utterance within a conversation. Existing methods usually treat each emotion as an independent prediction target, paying limited attention to explicit correlations among distinct emotion categories and thus limiting their ability to capture fine-grained relationships in complex multi-emotion expressions. To address this limitation, we propose CEPL, a framework in which each emotion is formulated as a distinct prototype and each utterance representation is aligned with the prototypes of the emotions it expresses. To further address the insufficient modeling of correlations among co-occurring emotions, CEPL dynamically estimates emotion correlations from inner-batch co-occurrence patterns and uses them to guide prototype updating. Experimental results on M3ED, IEMOCAP, and MELD show that CEPL surpasses strong methods, achieving at least average improvements of 2.8% in Macro-F1 and 2.3% in Weighted-F1.

---


### 458. [From Evidence Conflict to Self-Correction in Multimodal Diagnostic Agents](https://arxiv.org/abs/2612.34191)

**<font color=#1a73e8>作者：</font>** Tinghan Xu, Feng Liang, Naifu Jiang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Repeated readings of the same medical image or measurement can favor different diagnoses. Averaging the readings yields a single score but obscures which interpretation could change the decision. We introduce Dual-Stage Expert Review (DSER) for multimodal diagnostic agents. BASE fuses image readings, structured measurements, and specialist predictions while retaining each interpretation. The InHoC expert checks conflicting readings against their source before fusion. After fusion, the PostHoC expert identifies the fewest source changes needed for each competing diagnosis to take the lead. It applies a revision only when the evidence supports the alternative. We evaluated DSER on 1,819 images in three paired runs with fixed BASE evidence. Both reviews improved the task score in every run. Across runs, DSER achieved an average glaucoma F1 of 0.717 on REFUGE2, macro-F1 of 0.761 on BUSI, and accuracy of 0.809 on HAM10000. These scores exceeded the strongest individual source on each task. InHoC contributed the larger gain on REFUGE2, whereas PostHoC contributed the larger gain on BUSI and HAM10000. Across the three runs, PostHoC corrected 278 wrong decisions, 231 by revising a single source.

---


### 459. [When Context Matters: Addressing Contextual Heterogeneity in Time Series Classification](https://arxiv.org/abs/2612.34192)

**<font color=#1a73e8>作者：</font>** Seungyoon Choi, Hyunchul Kim, Yerin Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time series classification aims to assign class labels to sequential data generated under diverse conditions and contexts. Existing methods often generate predictions based solely on time series signals, neglecting the categorical exogenous features that are commonly present in real-world scenarios. Recently, context-aware methods have been proposed that incorporate these exogenous features by jointly optimizing them with the downstream task. However, we identify two forms of heterogeneity induced by these categorical contexts: (1) decision boundary heterogeneity and (2) class distribution heterogeneity, both of which limit the effectiveness of such methods. Building on these insights, we propose TS-C3, a novel framework that decouples the learning process into a context learning phase and a context-aware classification phase. This factorized design enables the model to effectively encode contextual semantics, empowering it to generate robust, group-specific classifications. Moreover, we introduce a context-guided augmentation strategy that alleviates class distribution discrepancies across different context groups. Extensive experiments on public benchmarks and a large-scale industrial dataset demonstrate the superiority of TS-C3, demonstrating its effectiveness in leveraging categorical exogenous features for real-world time series classification. Our source code is available at this https URL.

---


### 460. [ContextPainter: Negative Context and Positive Local Modulation for Video Inpainting and Outpainting](https://arxiv.org/abs/2612.34197)

**<font color=#1a73e8>作者：</font>** Lina Lei, Fan Li, Chenyang Wu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent diffusion-based video painting methods achieve strong generative quality, yet supporting both video inpainting and outpainting within a shared model remains challenging. Outpainting requires strong generative capacity for large missing regions, but this can cause undesired object regeneration in inpainting when the model relies on misleading cues such as residual shadows. Both tasks also suffer from boundary artifacts due to insufficient use of nearby context. In this paper, we propose ContextPainter, a diffusion-based framework that performs both inpainting and outpainting within a single model, which adopts a ControlNet-style conditional branch to preserve the base model prior and incorporate conditional information efficiently. ContextPainter predicts a token-wise Feature Reliability Map to characterize reliable background, unreliable masked regions, and partially reliable shadow regions. Conditioned on this reliability, we apply two complementary self-attention logit modulations: Negative Context Modulation and Positive Local Modulation. Negative Context Modulation suppresses attention from reliable queries to unreliable keys, reducing undesired object regeneration while improving background fidelity. Positive Local Modulation encourages unreliable queries to aggregate reliable evidence from local neighborhoods, improving context consistency around the mask boundary. Experiments demonstrate that ContextPainter achieves state-of-the-art overall performance on both video inpainting and outpainting.

---


### 461. [Behavior-Aware Task-State Conditioning for Robust Cross-Session Neural Decoding](https://arxiv.org/abs/2612.34203)

**<font color=#1a73e8>作者：</font>** Yuqi Yang, Tengjun Liu, Yulong Peng 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Cross-session variation in neural recordings remains a major challenge for reliable long-term motor decoding. For fully implantable brain-machine interfaces (iBMIs), such robustness must also be achieved under tight model size and computational budgets. Existing approaches address cross-session variation primarily from the neural side, through cross-session alignment or multi-session pretraining. Yet closed-loop motor tasks provide a complementary source of information: task geometry and decoded trajectory history retain consistent physical meanings even when neural statistics drift across sessions. We introduce the Behavior-Aware Task-State (BAT) Encoder, which organizes static task geometry and causal trajectory feedback into a compact trial-state representation while preserving task-space semantics. We then formulate continuous motor decoding as task-state-conditioned inference and instantiate it in Neural BAT, a lightweight autoregressive spiking decoder that uses the BAT state as a query to condition neural evidence and recursively updates this state with predicted positions, enabling causal inference. Neural BAT achieves the highest mean performance across all single-session benchmarks and leading held-out performance against alignment- and pretraining-based baselines with a favorable performance-parameter trade-off. As a transferable plug-in, the BAT Encoder improves held-out performance across all backbone-subject combinations and complements neural-data pretraining. These results establish causal task-state conditioning as a complementary pathway toward accurate, robust, and parameter-efficient long-term closed-loop motor decoding.

---


### 462. [Sharp Resolution Limits for Recovering Metric Graph Topology from Diffusion Scores](https://arxiv.org/abs/2612.34206)

**<font color=#1a73e8>作者：</font>** Ziqi Zhao, Run Xu, Yu Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A diffusion score can achieve low average denoising error yet miss a short connector that holds a graph together. How accurately must a score be learned to preserve global topology? For regular embedded metric graphs, we characterize the critical population excess risk below which the score uniquely determines topology. Under a normalized power-law noise schedule with exponent $a \ge 0$, this threshold scales as $C_a \rho^{a+1}$ with dimension-independent constants. At feature scale $\rho$, this rate combines the feature's probability mass with the schedule weight assigned near $\rho$. We derive matching bounds from a single weighted Jensen-Shannon heat-flow identity. Moment-matched graphs show when distinct topologies can share a score, while Gaussian probes with clipped denoising residuals recover the graph despite arbitrarily large local score errors. Analytic and learned-score experiments illustrate this resolution law and its impact on topology recovery.

---


### 463. [Adaptive Correction Learning for Time Series Forecasting with Future Exogenous Variables](https://arxiv.org/abs/2612.34208)

**<font color=#1a73e8>作者：</font>** Xinhao Wu, Yutai Duan, Jie Liu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many real-world time series forecasting tasks rely on future exogenous variables, which are typically obtained from external forecasting systems and jointly affect the endogenous series over the forecast horizon. Although some existing methods incorporate future exogenous sequences as model inputs, their effects on the endogenous series are not always explicitly modeled. To address this limitation, we propose CorrNet, a novel forecasting method that learns output-level corrections from exogenous series and applies them to endogenous predictions produced by existing forecasting models. This correction-based approach adaptively captures perturbations induced by exogenous signal variations while decoupling them from the intrinsic temporal dependencies of the endogenous series. Specifically, CorrNet first introduces a Gated Corrective Network that selectively activates exogenous signals at each time step and regulates their corrective contributions to endogenous forecasts. The Attentional Variate Aggregator further learns variate-wise attention weights to capture the importance of different exogenous variables. Furthermore, CorrNet employs a Correction-based Loss to guide the learning of corrective terms, thereby promoting accurate corrections across the forecasting horizon. CorrNet is a plug-and-play correction framework that can be readily integrated into existing forecasting models. Extensive experiments across three categories of tasks involving 11 datasets demonstrate that CorrNet achieves state-of-the-art performance and strong generalizability.

---


### 464. [SlidingPillar: Sliding-Window Attention in the BEV Transformer of PillarDETR for Real-Time 3D Object Detection](https://arxiv.org/abs/2612.34213)

**<font color=#1a73e8>作者：</font>** Smit Kadvani, Shriya Gumber, Sai Srinivas 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> An object query in a LiDAR detector has an estimated position. How much does it gain by reading features far from that position? We test this question in a reimplementation of Pil- larDETR, replacing dense decoder attention with a window that follows each predicted box and extending encoder attention to finer reso- lutions. On the KITTI grid, a radius of three cells cuts the number of spatial keys per query from 70,308 to 147. Yet median inference time on an NVIDIA A10G rises from 41.7 to 72.1 ms under FP16 autocast. Both attention stages take longer; the encoder accounts for most of the difference. In FP32 the ordering re- verses. Across five window radii, KITTI Mod- erate mAP ranges from 32.5 to 34.6 without a monotonic trend. Learned deformable sam- pling reaches 37.3 mAP at 68.3 ms. Our dense control did not converge under the shared train- ing schedule, so it cannot establish the accuracy cost of restricting attention. The spatial pair count predicts neither the fastest detector nor the best sampling rule on this setup.

---


### 465. [Spectra-lPalm A Fourier-based Framework for Contactless Palmprint Identification on Edge Devices](https://arxiv.org/abs/2612.34222)

**<font color=#1a73e8>作者：</font>** Kwun Wai Chan, Ajay Kumar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper introduces a lightweight, spectral domain framework for accurate contactless palmprint identification. Existing CNN-based methods demonstrate strong performance but are limited by their restricted receptive fields, which can hinder the acquisition of global palmprint features. To address this challenge, we employ Fourier convolutions within a compact CNN, enabling the simultaneous extraction of local textures and global structures to uncover rich, discriminative embeddings. We rigorously evaluate the proposed approach across multiple contactless palmprint datasets, using cross-dataset and challenging match protocols, and benchmark it against recently published methods. Such enhancements make the approach particularly well-suited for deployment on resource-constrained mobile and edge devices, where low latency and minimal memory footprint are critical.

---


### 466. [ARBITER: Keep What Persists, Catch What Changes in Longitudinal Radiology Report Generation](https://arxiv.org/abs/2612.34226)

**<font color=#1a73e8>作者：</font>** Tao Yang, Zhenghao Li, Jingjing Wei 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Longitudinal radiology report generation conditions the current report on prior examinations, yet how much each prior statement should be trusted is usually left to implicit feature fusion, and aggregate metrics cannot tell whether the history is used or merely copied: on a longitudinal test set, copying the prior report outperforms most longitudinal methods. We introduce counterfactual history interventions at the exam$\times$finding level (keep, remove, or swap in another patient's history) and uncover two opposite failure modes: models either ignore the history and lose persistent findings, or inherit it and lose up to 21.0 points on findings that changed. We therefore treat the history as a set of clinical hypotheses to be re-examined finding by finding and propose ARBITER. Shared clinical queries map the prior report and the current image onto a common four-state vocabulary; the predicted conflict decides whether a prior statement is revisited and the relative reliability of the current observation decides how far, and their product forms a bounded, per-finding update gain. Anatomical region-comparison evidence enters the decoder through the same conflict gate. ARBITER achieves the best clinical efficacy and GREEN on MIMIC-CXR and Longitudinal-MIMIC, and the highest accuracy on changed findings while preserving persistent ones. Code is available at this https URL.

---


### 467. [Evidence-Guided Local Route Cooperation for Source-Free Cross-Domain Few-Shot Segmentation](https://arxiv.org/abs/2612.34228)

**<font color=#1a73e8>作者：</font>** Jianming Liu, Weihuang Nie, Fan Xu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In source-free cross-domain few-shot segmentation, the top-ranked representation on the support set can still make local errors on a query image. Other representations can correct them, but uniform averaging gives helpful and harmful changes equal weight. We propose Evidence-Guided Local Route Cooperation (ELRC). Each route pairs a representation with its adaptation and prediction procedure. The route with the highest support score is the anchor. The other routes are challengers. ELRC groups each challenger's changes into four actions according to whether it adds or removes foreground and whether it is more confident than the anchor. In 5-shot segmentation, ELRC uses cross-fitting to construct, select, and adapt routes on four support images, holding out each image in turn. It evaluates each action on the held-out image and applies the resulting weight to the same challenger and action type on the query image. In 1-shot segmentation, all weights default to one because no independent held-out image is available, so fusion reduces to uniform averaging. We evaluate ELRC on 8,400 episodes using DINOv3 ViT-L/16. Foreground intersection over union, averaged across classes within each domain and then across domains, reaches 71.90\% in 1-shot and 79.06\% in 5-shot. On the same episodes, ELRC outperforms our reproduction of Hierarchical Exemplar Representation Adaptation (HERA) by 3.65 and 1.83 percentage points, respectively, with gains in every domain under both settings. In 5-shot segmentation, action evaluation further improves the four-domain mean over uniform averaging of the same candidate predictions.

---


### 468. [On the Evaluation of Blind Super-Resolution: What Lies Behind Superior Results?](https://arxiv.org/abs/2612.34233)

**<font color=#1a73e8>作者：</font>** Quoc-Huy Le, Duc-Phuong Doan-Ngo, Thanh-Dang Diep 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Blind super-resolution (SR) aims to restore a high-resolution image from the low-resolution input under unknown degradations. Owing to its wide applicability in various real-world scenarios, it remains one of the most attractive research problems. Numerous methods have been proposed, demonstrating superior performance on benchmark datasets. However, the evaluations of existing methods exhibit several limitations. First, their evaluations lack coverage of different performance aspects and provide inadequate experimental analysis. Second, they are conducted under inconsistent conditions (e.g., varying benchmark datasets), resulting in unfair comparisons among methods. Finally, although a few studies have conducted performance analyses, they focus on redundant experimental benchmarks and fail to identify the gaps between academic research and real-world applications. Consequently, the absence of thorough evaluation hinders the practical deployment of state-of-the-art methods. To address these issues, we conduct a comprehensive theoretical analysis and provide an in-depth benchmarking framework for blind SR across multiple factors affecting the output image quality and computational efficiency. Our study clarifies ambiguities in previously reported results and provides valuable insights into model performance in blind SR, facilitating future research and real-world deployment.

---


### 469. [From Which to When: Multiple Instance Learning for Temporal Localization in Time Series](https://arxiv.org/abs/2612.34242)

**<font color=#1a73e8>作者：</font>** Jaehoon Ahn, Giyong Moon, Soonmin Hwang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multiple instance learning (MIL) enables time series classification from annotations that list the classes in a sequence without their temporal locations. We extend MIL for time series from sequence classification to temporal localization, which requires locating each class at the timesteps where it occurs. Knowing which classes occur does not determine when they occur, and we therefore identify two design principles for recovering the latter. Specifically, evidence should be selected sparsely and separately for each class, and instances outside the selected evidence should receive supervision constrained by the bag label. We propose StepMIL, which combines class-wise sparse temporal pooling with Local Soft-Target Propagation (LSTP). The pooling bases each class prediction on a few timesteps selected for that class. LSTP propagates bag-constrained soft targets between neighboring timesteps, weighted by source reliability and edge affinity, and is used only during training. We evaluate StepMIL on six datasets from human activity recognition, sleep staging and electrocardiography, with bags of up to 90,000 instances, against five MIL methods for bag classification. StepMIL improves temporal localization and sequence classification together, attaining the highest instance macro-F1 and Cohen's $\kappa$ on every dataset and the highest bag mAP on five of the six datasets. Code is available at this https URL

---


### 470. [SoK: How Smart Pointers Go Wrong - Risks to Spatial Memory Safety in Rust](https://arxiv.org/abs/2612.34246)

**<font color=#1a73e8>作者：</font>** Rahul George, Javier Vargas, Manu Sridharan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Rust relies on smart pointers that often combine pointers with metadata to provide safe memory access abstractions. Memory safety relies on preserving relationships among the pointer, referenced memory region, and any associated metadata (e.g., bounds). However, developers can implement their own smart pointer types, encoding type-specific relationships, and use existing smart pointers in unsafe ways. Despite Rust's safety guarantees, errors in maintaining these relationships have caused spatial memory safety vulnerabilities, which raises questions about how these vulnerabilities arise and the level of risk in current Rust programs. In this paper, we study the causes of reported vulnerabilities to identify expected spatial invariants and characterize the operations that may invalidate or recover them. We use this knowledge to evaluate existing Rust memory-safety defenses, including an empirical evaluation of a state-of-the-art static analysis tool. We also develop a static-analysis methodology to measure the prevalence of spatial invalidations and characterize where they occur in the smart pointer lifecycle. Our study of the 95 most-downloaded Rust programs identifies 18 user-defined smart pointer types with spatial metadata. We find that invalidations that may affect spatial memory safety occur across most smart pointer types, including during the creation of one smart pointer from another. We further find that reasoning about spatial invariants is challenging as some user-defined types have invariants that span multiple metadata fields. Our evaluation of a recent static analysis approach also reveals limitations in detecting known vulnerabilities that arise from invariant violations. These findings demonstrate that the safety of the smart pointer abstractions relies on spatial invariant management, which is not comprehensively addressed by existing defenses.

---


### 471. [Canonicalization-Free 3D Shape Completion with Generative Priors](https://arxiv.org/abs/2612.34247)

**<font color=#1a73e8>作者：</font>** Zhaiyu Chen, Dekai Zhu, Dominik Narnhofer 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pretrained 3D generative models offer powerful shape priors, but their canonical frames depend on complete geometry that is unavailable from partial observations. We introduce AnyCo, which repurposes these priors for shape completion by anchoring their spatial representation to the observation rather than assuming canonical placement. Since missing geometry may extend beyond the observed extent, we adopt a foveated parameterization that accommodates unbounded space within the prior's finite grid. We condition the Trellis.2 sparse structure flow on partial geometry, then refine its predictions to reinforce observation fidelity. Evaluations without privileged canonicalization on synthetic point clouds, real scans, and VGGT-estimated geometry demonstrate effective recovery of missing geometry, with and without image guidance. With image guidance on Toys4K, AnyCo reduces Chamfer distance by 58% relative to the strongest generative baseline. Our work extends pretrained generative priors to more realistic observation settings. Project page: this https URL.

---


### 472. [GPDNet: Bidirectional Joint-Muscle Alignment via Discrete Global Priors and Prior-Guided Residualization](https://arxiv.org/abs/2612.34254)

**<font color=#1a73e8>作者：</font>** Tengwei Li, Pengfei Ren, Chu Tang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Similar poses can accompany different muscle activations, and sparse surface electromyography (EMG) measurements leave whole-body motion underdetermined. We introduce the Global-Prior Decomposition Network (GPDNet) to predict muscle activity from motion and motion from muscle activity. The key idea is to use patterns shared across movements as a reference while leaving the timing and amplitude of each repetition to the temporal predictor. A vector-quantized autoencoder learns shared prototypes from paired motion and EMG clips. At inference, GPDNet retrieves a clip-level reference from the observed modality alone. The predictor subtracts the aligned reference from frame-level features to model departures from the shared pattern, then uses a learned correction to restore global context. We evaluate three temporal backbones on Muscles in Action (whole-body joint positions) and Gait120 (leg angles). When both training stages exclude the test participants or exercises, adding GPDNet to the same backbones lowers error in 21 of 24 comparisons. For example, when predicting muscle activity for unseen participants on Muscles in Action, adding GPDNet to a convolutional Transformer reduces prediction error by 11.0%.

---


### 473. [ReSegMap: Online Zero-Shot 3D Instance Segmentation with Continual Correction in Evolving Scenes](https://arxiv.org/abs/2612.34265)

**<font color=#1a73e8>作者：</font>** Bo Feng, Xinyang Zhu, Yuanyang Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online zero-shot 3D instance segmentation enables embodied agents to build instance maps from RGB-D streams without category-specific 3D training. However, existing methods mainly accumulate observations, allowing errors from noisy or incomplete 2D masks to persist and propagate as incorrect instance associations and fragmented or mixed regions. They also leave outdated geometry when objects change outside the camera's field of view. Therefore, we present ReSegMap, an online zero-shot framework that continually corrects instance structures and scene geometry. ReSegMap combines an explicit surfel representation with a revisable region-association graph. Its multi-observation temporal correction uses confidence-weighted mask evidence to associate complementary object parts, minimum-cut optimization to correct erroneous associations, and region partitioning to resolve mixed regions. Its change-aware map correction uses depth evidence to remove outdated surfels and update affected instances. Experiments on static and changing-scene datasets demonstrate that ReSegMap outperforms existing methods while maintaining up-to-date 3D instance maps.

---


### 474. [EmbedWarp: Transform the Embedding, Not the Input](https://arxiv.org/abs/2612.34268)

**<font color=#1a73e8>作者：</font>** Fatma Müge Tekin, Anwai Archit, Constantin Pape  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision foundation models have become increasingly effective for segmentation in biomedical imaging. However, their application to volumetric data often requires exploring different spatial orientations on-the-fly to accurately segment structures with complex geometries. Since these models operate on precomputed image embeddings and lack transformation-equivariant features, changing the input orientation requires expensive re-encoding, limiting the efficiency of interactive workflows. We introduce EmbedWarp, a framework for learning spatial transformations directly in the feature space of vision foundation models. EmbedWarp enables the reuse of existing embeddings across orientations and scales without repeated volumetric encoding. Our approach supports transformations in both 2D and 3D and is designed to accommodate different foundation model architectures. We train EmbedWarp for $\mu$SAM2 and nnInteractive across microscopy and medical imaging, covering automatic and promptable segmentation tasks. For $\mu$SAM2, it closes on average over 90% of the gap to re-encoding while cutting the runtime by up to 50 times. Overall, EmbedWarp introduces a novel method for pretrained feature adaptation to transformations. Furthermore, it advances foundation model-based applications by enabling fast interactive exploration of orientations in practice. Our code and trained models are available at this https URL.

---


### 475. [A clinically conditional deep learning model for predicting histological subtypes of pituitary neuroendocrine tumors from hematoxylin-eosin whole-slide images](https://arxiv.org/abs/2612.34294)

**<font color=#1a73e8>作者：</font>** Aiping Zheng, Run Lin, Caiqi Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Histological subtype classification of pituitary neuroendocrine tumors (PitNETs) is essential for prognostic assessment and therapeutic decision-making. However, conventional classification relies heavily on extensive immunohistochemistry, which can be costly, time-consuming, and tissue-consuming. We developed a clinically conditional deep learning model integrating routinely available clinical features with hematoxylin-eosin-stained whole-slide images (WSIs) to predict five histological subtypes of PitNETs. A pathology-informed patch selection strategy was designed to identify diagnostically relevant tumor regions, and a masking strategy was employed to simulate missing clinical features. Model performance was evaluated at the slide level using ensemble predictions from five cross-validated models. On the internal hold-out test set (68 WSIs from 67 patients), the clinically conditional model achieved an overall accuracy of 91.8% and an area under the receiver operating characteristic curve (AUC) of 0.934, outperforming the WSI-only model (accuracy of 87.3% and AUC of 0.905, P < 0.05). On the combined temporal and external validation set (52 WSIs from 37 patients), the clinically conditional model achieved an accuracy of 86.9% and an AUC of 0.901, compared with 84.6% and 0.868 for the WSI-only model (P < 0.05). Attention heatmaps highlighted morphologically meaningful regions associated with individual PitNET subtypes. These preliminary findings suggest that integrating clinical information with histopathology may improve subtype classification and assist pathologists in prioritizing ancillary tests, optimizing diagnostic workflows, and improving resource allocation, particularly in resource-constrained settings.

---


### 476. [Learning to Control Feasibility$\unicode{x2013}$Objective Trade-off for Integer Linear Programs](https://arxiv.org/abs/2612.34301)

**<font color=#1a73e8>作者：</font>** Tae-Hoon Lee, Min-Soo Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Solution predictors for integer linear programs (ILP) struggle to balance feasibility against objective quality, and no existing method learns to control this trade-off at inference. We introduce LibrAx, an unsupervised solution predictor that exposes this trade-off as a spectrum controllable at inference: a single forward pass yields the spectrum. Unlike soft-constrained losses, its semi-hard constrained loss keeps the penalty bounded. On the Very Hard tier of Distributional MIPLIB, LibrAx achieves better primal gaps than existing ILP solution predictors on two of three domains. On the unseen, harder tier, it achieves better primal gaps on all three domains, with its relative advantage becoming more pronounced. LibrAx also attains 100% feasibility across all six main benchmark datasets, indicating that it balances objective quality and feasibility.

---


### 477. [Retrieving Historical Forecast Errors for Time Series Anomaly Detection](https://arxiv.org/abs/2612.34302)

**<font color=#1a73e8>作者：</font>** Manikandan Ravikiran, Aditi Gautam  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A forecaster may repeatedly miss the same peak during normal operation. An anomaly detector that ranks errors by magnitude can then overlook a smaller error with no historical precedent. We propose predictive discrepancy retrieval (PDR), which compares errors in the predicted value and local shape with errors recorded in an unlabeled history of the target series. A geometric bound gives sufficient conditions for a smaller error to outrank a recurrent one. Across three frozen forecasters and three benchmark tracks, PDR consistently improves mean volume under the precision--recall surface (VUS-PR) over likelihood scoring. With Chronos-2, it raises VUS-PR from 0.4147 to 0.5023 on univariate TSB-AD, from 0.3395 to 0.3686 on multivariate TSB-AD and from 0.2929 to 0.3355 on mTSBench. When we hold the search rule fixed, observed window statistics achieve the highest mean on both TSB-AD tracks and raw forecast errors lead on mTSBench.

---


### 478. [Anchor-Constrained Generation for Reusing Sentinel-2 Models on Landsat](https://arxiv.org/abs/2612.34307)

**<font color=#1a73e8>作者：</font>** Yihe Tian, Zhengbo Zhang, Kwan Man Cheng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reusing 10 m Sentinel-2 models on the longer 30 m Landsat record requires translating Landsat inputs into images that frozen models can read without retraining. Existing super-resolution (SR) methods either lack fine detail, alter coarse content or assume a 30 m measurement of the target image, which does not exist across sensors. We propose anchor-constrained generation (ACG), which fixes the 30 m view of every output to a regression anchor and generates only the missing detail. A rectified flow trained in the null space of the degradation operator supplies this detail without altering the anchor. ACG is trained without task labels or downstream supervision, so one generator serves all frozen models. We build a global benchmark that evaluates SR outputs with 15 frozen Sentinel-2 models across five tasks and three architectures. ACG improves all three regression backbones that we test. It beats every existing method on 14 of the 15 benchmark models and on all four public models released by others. In contrast, the output with the highest PSNR is among the least useful inputs for the frozen models. Furthermore, projecting an unconstrained generator onto the anchor after sampling does not recover the gains of constrained training. This projection gap shows that the constraint has to be imposed during training. The benchmark is available at this https URL.

---


### 479. [PACT: Watermarking Jev-like Decision Models via Private Semantic Conventions](https://arxiv.org/abs/2612.34308)

**<font color=#1a73e8>作者：</font>** Xin Guo, Huajie Chen, Qianyu Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are now built into applications and agents that make small decisions, such as where to route a request. System One models such as Jev are trained for these decisions: an application asks the model questions and acts on the answers. A third party may illegally obtain an owner's model and deploy it in its own application. The owner then needs to verify whether a suspicious application uses this model. Most existing watermarking methods verify whether a model gives specific answers to marked inputs. This fails for Jev-like models for two reasons. First, the application may use the model's answer only to select an action. The owner thus sees the action but not the answer, and has no ground-truth labels to tell whether the action is correct. Second, the owner does not know what the third party will use the model for, so the answer assigned before release may not be valid. To overcome them, we introduce PACT, the first watermarking framework for System One decision models. PACT tags statements with secret pseudo-word markers, and a secret key decides whether each marker affirms or negates its statement. To address the first, the owner sends the suspicious application a marked statement and two plain statements that affirm and negate the same statement, and checks which one leads to the same action. A randomization test then claims ownership only if these actions follow the owner's key better than nearly all other keys. To address the second, PACT trains the model during Reinforcement Learning for Calibrated Decisions to give each marked statement the correct answer for the plain statement with the same meaning, so the watermark stays valid whatever question the model is asked.

---


### 480. [Feasibility-guided inverse design of pressure-tunable interlocking structures using random forest](https://arxiv.org/abs/2612.34319)

**<font color=#1a73e8>作者：</font>** Jiawen Xu, Guohui Wang, Run Lin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Structures with tunable mechanical properties enable adaptive load bearing and energy absorption, yet their inverse design remains challenging because structural parameters, confinement conditions, and mechanical responses are coupled through nonlinear and many-to-one relationships. These difficulties are amplified in small-data settings, where deep generative models are hard to train and often lack physical interpretability. Here, we propose a random-forest-guided inverse-design framework for tunable-stiffness interlocking structures under prescribed confinement conditions. A calibrated RF forward model identifies feasible design regions for a target stiffness band and generates diverse candidate structures through likelihood-guided sampling, avoiding direct learning of a nonunique response-to-design mapping. Using fewer than 250 finite-element-generated geometry-pressure samples, the framework demonstrates improved sample efficiency, feasible-design ranking, and design-space coverage compared with genetic algorithms and covariance matrix adaptation evolution strategies. PDP, SHAP, and interaction analyses reveal how pressure and geometry jointly control stiffness accessibility and regime transitions. Additional finite element analyses show that increasing confinement activates inter-particle contacts, promotes particle rearrangement, enhances frictional dissipation, and forms connected force-transmission pathways, thereby increasing stiffness, peak force, and energy absorption. The calcaneal off-loading example further demonstrates the framework's potential for application-oriented design of adaptive load-bearing and energy-absorbing systems.

---


### 481. [ZymPro: Transition-Aware Generative Modeling of Enzymatic Reaction Processes](https://arxiv.org/abs/2612.34323)

**<font color=#1a73e8>作者：</font>** Chenao Li, Xubo Zhang, Yaochi Guo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Enzymatic reactions are fundamental to biological processes and underpin a wide range of biotechnological applications. During these reactions, transition states represent key molecular configurations that reflect enzyme-specific catalytic environments, which lower the activation barriers to product formation. However, despite extensive research on enzymatic reaction prediction, transition states remain underexplored in generative modeling, leaving unclear how they can support reaction prediction. Thus, we introduce ZymPro for generative modeling of enzymatic reaction processes through explicit transition-state geometry generation. ZymPro employs energy-based process supervision from computational reaction paths and introduces a novel process-corrected diffusion that refines denoising predictions toward the computational transition-state references. The learned process knowledge is then transferred to product generation and enzyme compatibility ranking. Extensive experiments demonstrate that ZymPro achieves strong performance in enzyme compatibility ranking for unseen reaction rules and high accuracy in product generation for unseen products. The code is available at this https URL.

---


### 482. [Finite Structural Queries for Asymptotically Optimal Matroid Semi-Bandits](https://arxiv.org/abs/2612.34328)

**<font color=#1a73e8>作者：</font>** Nam Nguyen, Tuan Dam  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study stochastic matroid semi-bandits with Bernoulli rewards, where the learner accesses a loopless matroid only through an independence oracle. We show that a learner can attain the optimal logarithmic regret coefficient of the known-matroid problem with only finitely many queries in expectation over an infinite horizon. Our algorithm, ECR-KL, stores a basis and assigns each outside arm an exchange partner, a basis arm that it can replace. Each basis arm and the outside arms assigned to it form a group, and choosing one arm per group always gives a basis. ECR-KL also tests $d-1$ comparisons between the unknown arm means and, after a rejection, revises the mean order on fresh samples. When all comparisons hold, the stored basis is optimal and each partner's mean equals the insertion threshold that sets the optimal sampling rate of its arm. ECR-KL allows arbitrary ties, uses $O(d)$ words of memory, and makes $O(d^2\log(r+1))$ expected queries, a bound that does not depend on the horizon. Our lower bound uses matroids that share the arm means and the unique optimal basis yet require different sampling rates, so a learner that is optimal on every instance must learn more than an optimal basis. When all means are distinct, a full-order variant matches the optimal $\Theta(d\log d)$ worst-case expected query complexity at balanced rank.

---


### 483. [Search or Sequence? Hardware Advantage of Proof of Work and Verifiable Delay Functions in Consensus](https://arxiv.org/abs/2612.34329)

**<font color=#1a73e8>作者：</font>** Homayoun Maleki, Nekane Sainz, Jon Legarda 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Consensus weighted by computation gives power to whoever computes most. Money turns into such power through two channels: it buys more devices under any kind of work, and specialized hardware multiplies what each dollar buys. The multiplier depends on the kind of work. In proof of work, a search, any number of chips can share one puzzle. In a verifiable delay function (VDF), a sequence, each step needs the previous one, so extra hardware cannot finish it sooner. We examine what this choice means for who can take part in consensus and how power concentrates. We classify existing consensus designs as searches or sequences, define an advantage ratio of the best hardware over an ordinary core, show that it grows with the hardware under a search but is capped under a sequence whose input is fixed for each identity, and measure it on public data. Under proof of work, the best machines are about a million times more cost-effective; under a VDF, 2 to 8 times. A dedicated VDF chip built in 2023 is only about three times faster than the best processor, as predicted. Hence, in a proportional contest with a deadline, a laptop people already own stays competitive under a VDF but not under proof of work, and a pool can no longer merge its members' work on one evaluation. A sequence does not stop money from buying more machines, but it largely stops specialized hardware from multiplying it, which pushed ordinary computers out of proof of work.

---


### 484. [From Event to Representation: Exploiting Event-Driven Interaction Modeling in Multi-event Video-Text Retrieval](https://arxiv.org/abs/2612.34349)

**<font color=#1a73e8>作者：</font>** Hou Xia, Zheren Fu, Fangcan Ling 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-event Video-Text Retrieval (MeVTR) aims to retrieve untrimmed videos in which only a specific moment is relevant to the given query text. Due to the unknown locations and durations of target segments in the video, existing methods generally focus on constructing exquisite sliding windows of different sizes to capture all potential events. They then separately aggregate the frames within each individual proposal to generate event-level representations for subsequent event-text alignment. However, this paradigm suffers from two major limitations. On one hand, the exhaustive window-search mechanism inevitably leads to severe computational inefficiency due to the massive redundancy in the generated proposals. On the other hand, these methods fail to model sufficient inter- and intra-event interactions, ultimately resulting in impoverished event representations for accurate alignment. In this paper, we explore a paradigm shift toward event interaction modeling rather than exhaustive event enumeration. Under this core philosophy, we use a heuristic method to partition the video into succinct events, instead of relying on excessive event proposals. We introduce an Event-driven Representation (EvRep) learning framework, which (1) adaptively divides the video into several key events, (2) explicitly facilitates the event interaction with our tailored event-driven interaction modeling module, and (3) hierarchically discriminates the event relations and revises video-text alignment. Extensive experiments demonstrate the effectiveness of our approach, which outperforms the state-of-the-art methods on three datasets and two commonly used backbones.

---


### 485. [REPLICA: Synthetic Spectra for Data-Efficient De Novo Peptide Sequencing](https://arxiv.org/abs/2612.34350)

**<font color=#1a73e8>作者：</font>** Zhi Song, Zejian Ding, Zidong Thomas Su 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep models for de novo peptide sequencing require large collections of labeled tandem mass spectra, yet new instruments, proteases, and low-input protocols rarely provide enough labeled measurements for effective training. Protein databases offer millions of candidate sequences, while standard spectrum predictors output a single deterministic intensity pattern per peptide and omit the peak dropout and intensity fluctuations observed across repeated acquisitions. We present REPLICA, a two-stage generator that separates sequence-conditioned fragment intensity prediction from an intensity-conditioned stochastic observation model fitted to repeated measurements. An angular distance decomposition shows why close agreement with single measurements can still conceal missing repeat-to-repeat variation, and guides dispersion and discrepancy calibration. Across 14 held-out Orbitrap and timsTOF benchmarks, REPLICA achieves the highest median spectral angle and Pearson correlation in every comparison, and raises full-spectrum cosine similarity on yeast from 0.380 to 0.555. On complete, label-independent MGF scans, fine-tuning Casanovo with 1,000 measured C. elegans inputs and disjoint synthetic spectra from any of four source proteomes raises mean full-peptide recall by 9.19-10.17 percentage points across three seeds using a reusable human HeLa profile. With 100 measured inputs, recall rises from 22.59 percent to 34.27 percent, exceeding count-matched measurement replay by 8.58 points. Alongside downstream gains in database rescoring, candidate reranking, and modification ranking, we release a quality-controlled 5.08-million-spectrum human and PTM synthetic atlas and a 432,000-spectrum plug-and-play generator benchmark.

---


### 486. [Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule](https://arxiv.org/abs/2612.34357)

**<font color=#1a73e8>作者：</font>** Chengxiang Huang, Haopeng Zhang, Rui Dai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Muon orthogonalizes momentum so that the norm of each matrix update is fixed by the learning rate and the matrix shape. However, we observe that weight norms keep growing during training while update norms remain nearly constant, so each update moves the weights by a shrinking fraction even at a constant learning rate. We refer to this as implicit step decay: the angular step, i.e., the update norm relative to the weight norm, decays at a rate dictated by weight growth rather than by the learning-rate schedule. Based on this insight, we propose Angle-Scheduled Muon (ASM), which replaces implicit step decay with an explicit schedule. ASM keeps Muon's orthogonalized update direction and sets each update's length to a prescribed fraction of the current weight norm, so that every weight matrix follows the same angular-step schedule. Crucially, ASM is a drop-in modification of Muon that adds only norm computations, requiring no additional orthogonalization or gradient evaluations. Experiments on language modeling and image classification show that ASM consistently improves over Muon and recent Muon variants with limited overhead.

---


### 487. [Moonwalk: Recursive Backward Suffix Grafting in a Frozen Visual World Model](https://arxiv.org/abs/2612.34362)

**<font color=#1a73e8>作者：</font>** Zeev Hananis, Guy Nachshon, Gil Zorenstein  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> With a limited budget of model calls per MPC round, forward search in visual world models can miss goal-reaching actions as the planning horizon grows. Searching backward from the goal suggests how to finish, but errors accumulate over backward steps. We show that an imperfect backward predictor (20.12M parameters in a 26.52M-parameter auxiliary stack) improves planning under a fixed call budget. Moonwalk grows a backward tree from the goal to propose short action suffixes and uses latent proximity to shortlist attachment points in an independent forward tree. Within a verification budget, the frozen forward model replays the closest complete candidate joins, competing against the best forward-only branch.
Across frozen DINO-WM benchmarks (PushT, PointMaze, Wall), Moonwalk achieves higher observed success than Forward RRT, KPIECE, and iCEM in 83 of 90 matched comparisons (64 surviving within-family Holm-Bonferroni correction, one significant loss; conditioned on one auxiliary training run per environment). On the independently generated Fresh120 PushT cohort, Moonwalk solves 69.4% and 70.3% of trials at 256 calls/round under state and goal-conditioned priors, matching the 69.2% and 69.7% of the strongest forward baselines at 1,250 calls (54.7%-69.7% across all six forward arms). On PushT 200, goal-conditioned KPIECE leads at 256 calls (34.5% vs. 28.2%) before plateauing near 43.5%, while goal-conditioned Moonwalk reaches 57.0% at 1,250 calls.
On PushT, open-loop backward validity declines with depth, yet conditional on Moonwalk's shortlisted suffixes, random same-depth or goal-only host selection reduces success by 6.7 and 13.7 pp (shuffling within the shortlist changes success by 0.8 pp). In a separate default-cost ablation, forward replay with a fallback improves success by 7.3 pp over choosing the closest latent pair.

---


### 488. [3DIS: Real-Time Hybrid Relighting via 3D Importance Sampling from 3DGS Scenes](https://arxiv.org/abs/2612.34372)

**<font color=#1a73e8>作者：</font>** Jingjiao You, Yuanyang Zhang, Yilong Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Gaussian Splatting enables realistic scene reconstruction and efficient rendering, but its appearance-based representation makes object-level interaction difficult. Inserting mesh objects offers a practical way to enrich these scenes with editable and interactive content. However, achieving consistent lighting remains challenging because Gaussian appearance does not explicitly describe the scene illumination. A single environment map cannot fully capture spatial lighting changes, while independently estimated HDR maps may have inconsistent brightness and colors. We propose a method that reconstructs a shared spatial lighting field from multiple HDR probes using virtual point lights (VPL). Semantic light-source constraints guide direct lighting, while additional point lights approximate indirect illumination. We first optimize light energy, then refine light colors while encouraging spatial consistency. The resulting lighting field supports mesh placement and movement, with material-aware shading and shadow map based visibility used to render the appearance and shadows. Experiments on the ComGS benchmark and a custom Blender-rendered mesh-insertion benchmark demonstrate that our method achieves lighting-consistent object insertion and supports real-time relighting during interactive object movement. Project repository: this https URL.

---


### 489. [Beyond Averages: Learning with Annotator Disagreement in STS](https://arxiv.org/abs/2612.34377)

**<font color=#1a73e8>作者：</font>** Alejandro Benito-Santos, Adrián Ghajari  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This work investigates capturing and modeling disagreement in Semantic Textual Similarity (STS), where sentence pairs are assigned ordinal similarity labels (0--5). Conventional STS systems average multiple annotator scores and focus on a single numeric estimate, overlooking label dispersion. By leveraging the disaggregated SemEval-2015 dataset (Soft-STS-15), this paper proposes and compares two disagreement-aware strategies that treat STS as an ordinal distribution prediction problem: a lightweight truncated Gaussian head for standard regression models, and a cross-encoder trained with a distance-aware objective, refined with temperature scaling. Results show improved performance in distance-based metrics, with the calibrated soft-label model proving best overall and notably more accurate on the most ambiguous pairs. This demonstrates that modeling disagreement benefits both calibration and ranking accuracy, highlighting the value of retaining and modeling full annotation distributions rather than collapsing them to a single mean label.

---


### 490. [Bidirectional Latent World Models](https://arxiv.org/abs/2612.34388)

**<font color=#1a73e8>作者：</font>** Filipe Laitenberger, Patrick Haller, Alan Akbik  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Latent world models plan by imagining the future from the current observation, a search that becomes unreliable when the goal lies far away. We introduce ReWorldModel, a joint-embedding predictive world model that learns the dynamics of an environment in both directions of time and uses both directions to plan. ReWorldModel (1) trains a single predictor to predict the next latent from the current one and the previous latent from the next one, and (2) plans with subgoals that it generates itself by rolling out actions backward from the (given or imagined) goal. This planner requires neither stored observations nor a learned distance, a subgoal generator or a policy. Furthermore, a backward predictor can be added to a world model that has already been trained, which leaves the original model unchanged. Across all four environments of LeWorldModel (Two-Room, PushT, Reacher and Cube) and a nine-room maze, ReWorldModel reaches distant goals more often than forward planners given the same number of predictions, with the largest gains in navigation and PushT. More broadly, learning dynamics in both directions of time offers a simple, general way to unlock long-horizon planning in joint-embedding world models without pixel decoders, replay buffers or extra networks.

---


### 491. [What Becomes of Intent? Lifecycles and Representations in Human-AI Interaction](https://arxiv.org/abs/2612.34389)

**<font color=#1a73e8>作者：</font>** Yun Wang, Junze Li, Yan Lu  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> An AI system may forget a preference that still matters or keep applying one that no longer fits. To understand how intent is represented and reused, we analyze 241 records of AI systems and interaction probes from academic publications. We identify seven lifecycle dimensions and four cumulative reaches. Our analysis finds a bottleneck in documented continuation across task boundaries. Over half the records (143/241) describe how users can revisit an intent representation across actions to reason about a task. Of these, only 14 (9.8%) establish that the same representation continues to shape later work while remaining open to user revision or withdrawal. Ten of the 14 lack evidence that the system tracks where intent came from or how it changed. Our vocabulary distinguishes semantic roles, structural forms, and operational capabilities. A system can represent a plan without executing it or encode a constraint without enforcing it. Six cases illustrate why editability and reuse need separate evidence. The policy cases distinguish the ability to test a proposal from the authority to adopt a rule based on it. We discuss how interfaces can help users trace a result to an earlier commitment, correct the result, or prevent further reuse.

---


### 492. [Order-Blind, or Just Blind to the Test? Three Patterns of Position Bias in Decision-Model Judges](https://arxiv.org/abs/2612.34397)

**<font color=#1a73e8>作者：</font>** Yusuke Takahashi, Kyle Wild  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> To operate AI systems reliably in production, we need dependable automated judges. Decision models are a new type of judge: they select one option from a given list and output a probability for each option, with low latency and low cost. As these models become more widely used, users need to understand their behavior and limitations. In this paper, we examine whether changing the order of candidate options affects their decisions. We evaluated seven decision models on RewardBench 2 by presenting each item in four different orders. Our results reveal three patterns of position bias: a preference for the first slot, a preference for earlier slots, and a preference for slot 2. The standard primacy/recency test averages the middle slots and therefore cannot detect the third pattern. As a result, Jev, a leading decision model, passes the standard test despite showing a clear slot preference. Overall accuracy also hides this issue: mean accuracy changes very little across orderings, yet about one in five items receives a different selection. Adding a common prompt instruction to avoid position bias does not reduce this effect, whereas averaging probabilities across two orderings improves stability for every model. Reporting all pairwise slot differences and item-level changes, rather than relying only on the standard test, allows users to apply decision models more reliably.

---


### 493. [Low-Latency Uzbek Speech Synthesis in the 2026 Latin Alphabet: VITS Trained on a Punctuation-Free, Pause-Segmented Corpus and Its Deployment for Telephony](https://arxiv.org/abs/2612.34401)

**<font color=#1a73e8>作者：</font>** Ilyos Khujayarov, Mannon Ochilov, Malika Abdullaeva 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Commercial voice services in Uzbek need speech synthesis that is intelligible, fast enough for telephony, free of non-commercial licence restrictions, and ready for the Latin alphabet adopted in 2026, which replaces the digraphs o', g', sh and ch by ö, ğ, ş and ç. We train VITS from scratch on a proprietary single-speaker corpus of 25.67 h whose text was read without punctuation and whose audio is segmented at pauses, using the new letters directly as input units. We formalise the orthographic conversion, the corpus partition by text group, a spoken-form normaliser whose rewrite cascade and pause function produce phrases that match the segmentation of the training data, and a serving model in which deterministic synthesis enables phrase caching. Evaluated with an Uzbek speech recogniser on 200 held-out sentences, the 600k-step model reaches a character error rate of 0.44% and a word error rate of 3.06%, against 0.46% and 3.10% for the recordings; the paired bootstrap difference in WER is -0.04 [-0.96, +0.92] points. Intelligibility saturates after 400k steps, and deterministic durations lower the WER by 0.52 points (not significant). On an RTX 5090 the first audio chunk is ready after a median of 13.4 ms (real-time factor 0.010); one server process delivers 91-121 s of speech per second. The system is integrated with the FreeSWITCH telephony platform through a two-level cache.

---


### 494. [DCSCI: A LiDAR-derived index of canopy structural complexity based on spherical directional representation](https://arxiv.org/abs/2612.34406)

**<font color=#1a73e8>作者：</font>** Yiya Qiao, Sheng Nie, Cheng Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Canopy structural complexity (CSC) describes 3D foliage and branch arrangement and influences forest biodiversity, habitat, and productivity. Existing LiDAR indices may underrepresent directionality and be sensitive to scale, orientation, plot boundaries, and terrain. We propose the Directional Canopy Structural Complexity Index (DCSCI), which characterizes canopy structure from angular distributions in a spherical-coordinate framework. Projected onto a unit sphere, canopy points are analyzed using effective-sector volume normalization, spherical kernel density estimation, and relative entropy against a domain-specific uniform reference to quantify directional evenness. Boundary-aware, terrain-adaptive domains accommodate different plot geometries and sloping terrain without height normalization. We evaluated DCSCI using 1,037 field LiDAR plots from 10 sites spanning temperate, subtropical, and tropical forests in China and the United States, plus simulated data and projection-equivalent scenes. DCSCI increased with canopy density and vertical stratification and was higher in shorter multilayer than taller single-layer stands, suggesting reduced confounding by canopy height. For scenes with identical XY, XZ, and YZ distributions, canopy entropy (CE) was identical but DCSCI differed, indicating additional information on 3D canopy arrangement. DCSCI was stable to azimuthal rotation (relative range <=0.040%) and correlated with canopy cover (R^2 = 0.50), while retaining variation near cover saturation. The DCSCI-CE relationship strengthened when canopy height was constrained, indicating different sensitivities to vertical extent. DCSCI provides a geometrically consistent measure of canopy directional spread and evenness, potentially linking plot-scale point clouds with footprint-scale laser observations.

---


### 495. [Universal Brain Model: scaling a single architecture across recording devices](https://arxiv.org/abs/2612.34411)

**<font color=#1a73e8>作者：</font>** Hubert Banville, Stéphane d'Ascoli, Simon Dahan 等 32 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Human brain activity can be recorded with a variety of devices to resolve, down to the millisecond and the sub-millimeter scales, the unfolding of neural processes. This technical diversity has led clinical and cognitive neuroscience to a scattered set of practices, datasets and models. Here, we introduce Universal Brain Model, the first foundation model to unify five major modalities of human brain recording: electroencephalography (EEG), magnetoencephalography (MEG), intracranial EEG (iEEG), functional MRI (fMRI), and functional near-infrared spectroscopy (fNIRS). We trained a single architecture on more than 100,000 hours of recordings from over 35,000 individuals, using both self-supervised and supervised learning. We compare it with 60 foundation and task-specific models on NeuralBench, a benchmark we here extend to all five devices with 74 cognitive, physiological and clinical tasks. Universal Brain Model obtains the highest overall score on every device and is in the top-3 on 73% of task-device pairs. It outperforms highly specialized architectures on competitive tasks such as epileptic seizure detection or text decoding. Performance improves steadily with model size and pretraining compute on all five devices, demonstrating the scalability of this approach. We release the training code, the weights of Universal Brain Model and NeuralBench publicly to accelerate progress in cognitive and clinical neuroscience.

---


### 496. [CURB: A Continual Learning Benchmark for Vehicle Motion Forecasting in Urban Scenarios](https://arxiv.org/abs/2612.34413)

**<font color=#1a73e8>作者：</font>** Zirui Li, Yunlong Lin, Lei Wei 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A vehicle motion predictor updated with data from a new location can lose accuracy at locations it has already learned. Fixed-split forecasting benchmarks cannot measure this loss, and published continual forecasters differ in predictor, task stream, and metric. We present CURB, a continual learning benchmark for vehicle motion forecasting. CURB separates the data stream, base predictor, continual learning algorithm, and evaluator; it defines a reference stream of eleven locations from the INTERACTION dataset, holds the UQnet endpoint predictor fixed, and re-tests every learned location after each update to build a stage--task error matrix. We benchmark six continual learning algorithms on CURB. Averaged over three runs, their errors at acquisition span only 0.766--0.872 meters, whereas their final errors span 0.844--1.645 meters. The location-resolved matrices show that a single highway merge accounts for 58--70 percent of the net increase in final error for the three methods without an example buffer, and that its error peaks before the final checkpoint. Backward transfer does not separate the two strongest methods, whose order depends on whether it is averaged over stages or taken at the last checkpoint. Across all 24 orders of four road-layout groups, synergetic memory rehearsal attains the lowest final error in 22 orders, whereas the method with the lowest acquisition error changes with the order. CURB therefore reports the stage--task matrix, per-location and intermediate regressions, and the dispersion across runs and orders alongside the final average.

---


### 497. [Sparse Hotspot Readouts for Early Seed Triage in Text-to-Video Diffusion](https://arxiv.org/abs/2612.34419)

**<font color=#1a73e8>作者：</font>** Nannan Shi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Text-to-video (T2V) diffusion models exhibit large seed-dependent quality variation, and the standard best-of-
workflow draws many seeds per prompt only to discard most of them after full generation. We ask whether the model's own early cross-attention already reveals which candidate seeds are worth continuing. Our key finding is that early cross-attention contains a sparse, localized signal: a small number of \emph{(analysis level, branch, step, layer)} hotspots in the first denoising steps expose attention entropy and dispersion patterns that correlate with final seed quality. We turn this observation into a lightweight seed-selection method. Given a pool of seeds for the same prompt, we run only an early two-step probe, extract scalar statistics from the four discovered hotspots, and use a ridge readout to decide which seeds should continue to full generation. On Wan2.1-T2V-1.3B, evaluated on 91 unseen prompts of the VBench overall-consistency suite with 20 seeds per prompt, the readout consistently separates selected from rejected seeds, yielding positive gaps in our per-clip embedding-distance target on both held-out prompts and the full VBench-scale evaluation ( , 95% CI at top-1 keep). Under an identical two-step probe budget, seed-selection rules transferred from four published mechanisms all land below a permutation-based random reference. Coupled with Wan2.1's native \texttt{stop_after_step} hook, the method saves 79.7% wall-clock time in a two-GPU deployment while operating as a population-level soft pruner. These results suggest that early internal attention can serve as a practical pre-generation signal for reducing wasted compute in video generation.

---


### 498. [SiteScribe: Compile Once, Segment on Every Visit](https://arxiv.org/abs/2612.34422)

**<font color=#1a73e8>作者：</font>** David Yan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When a robot revisits a room, earlier masks can teach it to recognize familiar categories on surfaces that no earlier view captured. SiteScribe compiles automatically named regions from ten unlabeled views into a fixed-size visual head and an editable vocabulary. A classifier distinguishes competing names while a text regressor shares evidence across them. We fold both mappings into one head that preserves their combined scores even for names added later. Across 39 3RScan sites, the head beats retrieval of the four closest patches per name by 3.44 mIoU points outside all enrollment views, using identical TIPSv2 patches and labels. For classes present in both regions, the lead more than doubles from 1.60 points at depth matches to 3.48 outside. SiteScribe segments each return frame in 20.03 ms without teacher calls or model updates.

---


### 499. [Multi-Partner Project: SustainML - A Framework for Sustainable Machine Learning](https://arxiv.org/abs/2612.34433)

**<font color=#1a73e8>作者：</font>** Daniel Geißler, Raul Sanchez-Mateos Lizano, Bo Zhou 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine Learning (ML) drives innovation across science, industry, and everyday life, but its growing computational and energy demands create a rising environmental footprint. SustainML is a Horizon Europe project establishing an application-aware, life-cycle-oriented model-hardware co-design framework for sustainable and energy-efficient ML. The project introduces life-cycle assessment methods to identify avoidable inefficiencies and integrates energy awareness throughout the ML pipeline, from design and training to deployment and reuse. By combining cross-layer optimization, efficient hardware architectures, and human-centric design, SustainML unifies scattered research on efficiency into a transparent, usable framework that enables truly sustainable Artificial Intelligence (AI). SustainML started in October 2022 and is currently in its final project phase, ending in June 2026. The project is a multinational collaboration of research institutes, universities, and companies across Europe.

---


### 500. [Progressive Gaussian Reconstruction of Long Driving Sequences with Feed-Forward Refinement](https://arxiv.org/abs/2612.34448)

**<font color=#1a73e8>作者：</font>** Haiyun Wei, Jianan Fu, Fan Lu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing long driving sequences requires a scene representation that remains coherent across temporal clips. Independent feed-forward predictions can disagree across clips, while scene-specific optimization is costly. We propose SceneGrow, combining progressive global Gaussian scene growth with multi-stage feed-forward refinement. Clip-level reconstructions are accumulated into a common static background and canonical dynamic instances, preserving existing spatial support while admitting newly observed content. A refiner then predicts bounded geometry and appearance updates from multi-view image features, rendering residuals, depth relationships, and photometric-gradient cues. Offline-optimized Gaussian attributes provide parameter-space supervision, complemented by image-space supervision. At inference, all network weights are frozen, and six feed-forward passes predict scene corrections. Experiments on driving sequences examine reconstruction fidelity and cross-clip continuity; qualitative Argoverse 2 results assess cross-dataset transfer.

---


> [!TIP]
> 当前位于：**451-500**（第 10/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-500** | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
