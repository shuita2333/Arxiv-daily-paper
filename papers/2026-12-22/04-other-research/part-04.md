# 📦 其他研究 | 2026年12月22日

> 本类共 **288** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-288](./part-06.md)

---

### 151. [COGENT: Co-Evolving a Privileged Information Generator with Student Feedback for On-Policy Self-Distillation](https://arxiv.org/abs/2612.30374)

**<font color=#1a73e8>作者：</font>** Shaojie Shi, Teqi Hao, Bohao Lv 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Privileged information (PI), such as hints or worked solutions, can improve a student model during training even though it is unavailable at inference time. On-policy self-distillation (OPSD) is a standard transfer mechanism, but prior methods fix the PI source in advance and cannot adapt as the student improves. We show that the most effective PI type depends on the reasoning domain and shifts as student capability grows, creating both domain mismatch and capability mismatch. We introduce COGENT, a closed-loop framework that co-evolves a dedicated PI generator alongside the student it teaches. COGENT cold-starts the generator via supervised fine-tuning on diverse PI types and refines it through reinforcement learning from verifiable student outcomes. Outcome-calibrated selection, a multiplicative leakage-robustness ladder, and reliability-gated outcome-conditioned credit convert noisy student rollouts into a reliable reward that favors transferable hints while filtering answer leakage. The refined generator then drives OPSD on student rollouts, and fresh feedback from the updated student initiates the next refinement round. Across nine mathematical, code, and financial reasoning benchmarks, COGENT achieves the highest solve rate on every dataset. Under matched student updates and distillation rollouts from the same base model, COGENT raises the equal-weighted average solve rate from 56.37% to 63.82%, outperforming the strongest baseline by +5.78 points (95% CI [+4.50, +7.00]) with zero inference-time overhead. Gains are largest on difficult tasks, lifting code_contests from 21.82% to 35.00%. COGENT maintains strong accuracy under both answer-perturbation tests and structural or topical distribution shifts while preserving general capabilities across three external benchmarks.

---


### 152. [PRISM: Progressive Initial Noise Optimization on a Spherical Manifold for Training-free Inpainting](https://arxiv.org/abs/2612.30390)

**<font color=#1a73e8>作者：</font>** Jiwon Jeong, Sungjoon Choi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Optimizing the initial noise of pretrained text-to-image models enables training-free inpainting with strong structural consistency, but existing approaches require full denoising trajectories at every optimization iteration, making optimization costly. We observe that Jacobian-free noise optimization primarily improves low-frequency structure, which can be captured by early partial-denoising clean estimates. Building on this insight, we propose PRISM, which efficiently optimizes initial noise using intermediate clean estimates, allocating shallow denoising depths to structural alignment and deeper ones to detail refinement. Since updates guided by these estimates can inflate the noise, PRISM suppresses this drift by constraining the noise to a fixed-norm manifold and projecting Adam updates in its own adaptive metric. Across three inpainting benchmarks, PRISM achieves the lowest LPIPS and FID among the evaluated training-free methods while reducing the cost of noise optimization by more than half.

---


### 153. [Dynamic Adverse Weather Video Restoration with Event-Based Disturbance-Aware Mask](https://arxiv.org/abs/2612.30398)

**<font color=#1a73e8>作者：</font>** Yuxing Duan, Xiaoran Zhang, Yun Guo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Disturbances in dynamic adverse weather often involve large-range brightness fluctuations and partial similarities to background structures, which pose significant challenges for accurate video restoration. Existing methods typically pay little attention to both the brightness complexity of degradation and its critical decoupling from background, leading to substantial obstacles in removing wide-range fluctuation disturbances while preserving similar structural details. Event cameras offer distinct advantages in tackling these issues, owing to their high-speed response and sensitivity only to brightness changes, enabling them to effectively capture fast-moving disturbances such as raindrops and snowflakes. We observe that dynamic disturbances exhibit a unique event response characteristic: a conjugate relationship between the two bipolar channels, which aids in uncovering the spatiotemporal cues of degradation. In this work, we propose an event-guided video restoration framework (EGVR). Specifically, we decouple disturbances and background using a disturbance perception module (DPM). Next, by leveraging the resulting degradation mask, we construct an event-integrated deformable cross-region correlation in the image domain to restore the affected regions from a reconstruction perspective. Finally, extensive experiments on comprehensive datasets validate the effectiveness of the proposed restoration framework.

---


### 154. [The Cost of Symmetry: Universality and Hardness for Permutation-Invariant Neural Networks](https://arxiv.org/abs/2612.30403)

**<font color=#1a73e8>作者：</font>** Dashiell Bhattacharyya  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Permutation-invariant machine learning architectures, such as DeepSets, Set Transformers, Graph Neural Networks, and $k$-GNNs, are each highly used and studied individually. We unify them into a single complexity-theoretic framework: noisy symmetric circuits. Each architecture falls into our hierarchy at a level $k$, parameterized by the order of interactions it captures. Within this framework, we characterize the representational parameter overhead of imposing symmetry. At level $1$, where DeepSets operate, every symmetric function on boolean input computable by a neural network has an equivalent stacked DeepSet, at the cost of an additive blowup nearly linear in the input size; for an explicit function the resulting size is optimal up to polylogarithmic factors. This same function strictly separates level $1$ from level $2$ in parameter count. At level $2$, where Set Transformers and GNNs operate, an additive blowup nearly linear in the input size suffices for WL-invariant functions. These results show that symmetric compilation is \textit{low-cost} for the invariant targets covered by our theorems. Synthetic experiments illustrate the framework.

---


### 155. [One Lesion, Many Views: Disentangled Vision-Language Pretraining for Multi-Dimensional Lesion Understanding](https://arxiv.org/abs/2612.30409)

**<font color=#1a73e8>作者：</font>** Yifei Sun, Haibo Jin, Yuan Gao 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language Pretraining (VLP) has emerged as a powerful paradigm for medical image understanding by leveraging unstructured reports. However, existing medical VLP methods often fall short in fine-grained lesion understanding, primarily due to the inherent sparsity of lesion-specific information within free-text reports and the lack of explicit lesion-level anchoring during alignment. To address these limitations, we propose Lesion-CLIP, a disentangled VLP framework for multi-dimensional lesion understanding, organizing the lesion-centric VLP along three axes: (1) what to align, via multi-dimensional data decoupling that decomposes 3D CT scans and radiology reports into five distinct semantic dimensions; (2) where to align, through dimension-specific space decoupling which projects image features into distinct subspaces; (3) how to align, using asymmetric direction decoupling to perform hierarchical dimension-level and lesion-level alignment. To support this framework, we curate LiLA, a pathology-calibrated 3D CT lesion dataset spanning type, size, location, phase, and attribute. Extensive experiments on LiLA and the public MSWAL dataset demonstrate that Lesion-CLIP achieves state-of-the-art performance across both discriminative and generative tasks.

---


### 156. [Curriculum scheduled multi objective reinforcement learning with physical plausibility terms for structure based ligand design](https://arxiv.org/abs/2612.30414)

**<font color=#1a73e8>作者：</font>** M. Ahmed Afzal, Tehseen Zia  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative models for structure based drug design often propose molecules that score well on predicted affinity but carry strained torsions and high internal energy, and such geometry rarely survives experiment. The field answers this after the fact: benchmarks like PoseBusters and PoseCheck score poses so pipelines can filter out failures. Filtering improves what is kept, not what is produced.
We asked whether those constraints can be learned instead, and trained a pocket conditioned autoregressive policy over ligand SMILES whose reward joins torsional strain and internal energy to docking, an activity prior, drug likeness and synthetic accessibility. Because timing is itself a design choice, we compared four ways of phasing them in on three CrossDocked2020 pockets.
In the shared warmup one molecule in 480 cleared a joint bar on validity, docking, drug likeness, synthetic accessibility, strain and internal energy, and none on one pocket. After training the adaptive schedule cleared it about one in five on every pocket, the others one in 6 to 11. Strain and internal energy fell, docking improved even as molecules got smaller, and PoseBusters validity rose from 75.6 to 83.7 percent on a check the reward never saw, while PoseCheck clash counts rose. Two schedules matched on total weight differed only in timing, the staged one better on three properties on every pocket over the final 30 steps. Training also shifted rings away from the five and six membered range, and each cell used one seed.
No arm removes the physical terms alone, so the gain belongs to the whole reward. Two of the four schedules are matched on total weight by construction, showing the gain depends on when objectives enter, not only which. We release the pre registered protocol and the training and analysis code.

---


### 157. [From Generalization to Memorization: Training Regimes of Diffusion Models for Scientific Datasets](https://arxiv.org/abs/2612.30415)

**<font color=#1a73e8>作者：</font>** Mehdi Noor, Tony Bonnaire, Aurélien Decelle 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion models achieve state-of-the-art performance on generative tasks across a wide range of disciplines. In scientific domains, however, limited training data causes models to overfit and memorize quickly, hindering them from achieving the high statistical fidelity needed for scientific analysis. We follow the training dynamics of diffusion models through four successive training regimes: distribution learning, generalization, overfitting, and memorization. Training U-Net diffusion models on four datasets, ranging from natural images to physical fields from cosmological and turbulence simulations, we find that larger models overfit and memorize earlier, whereas larger datasets delay the onset of both and improve the quality of the generated distribution. These regimes also tend to set in later for data of higher intrinsic dimension, and we find that augmenting a small dataset with basic symmetries delays their onset about as much as training on an equally large set of independent samples. In the overfitting regime, basic statistics (the probability density function and the power spectrum) of the generated distribution deviate from the target before any sample is characterized as memorized by standard metrics. We propose a simple analytical model of overfitting, based on the partial pull of a generated sample toward a training sample, that reproduces the power deficit observed in trained models. Once a large fraction of samples is memorized, the summary statistics return toward those of the training set, so that statistical fidelity alone does not indicate generalization. Losses, memorization metrics, and summary statistics must therefore be monitored together to decide when to stop training.

---


### 158. [The Illusion of Visual Erasure: An Empirical Security Analysis of Image, Document, and Container Redaction Failures, and a Formal Framework for Safe Redaction](https://arxiv.org/abs/2612.30426)

**<font color=#1a73e8>作者：</font>** Aman Kumar  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Visual redaction is routinely treated as an irreversible erasure boundary: practitioners blur credentials, mosaic faces, paint translucent dark markers, draw opaque rectangles in PDFs, or crop sensitive screen regions. In practice, deployed workflows violate information-theoretic guarantees across three layers: (1) signal-preserving linear or bijective filters (swirl, Gaussian blur, mosaic pixelation), (2) leaky overlay and metric channels (unexcised PDF text or image streams, 8-bit alpha highlighters, and proportional font-width oracles on 100%-opaque flattened boxes), and (3) container persistence bugs (un-truncated trailing DEFLATE streams past PNG IEND or virtual-canvas crop chunks). We formalize epsilon-irreversible visual redaction and pair six deterministic synthetic attacks with an empirical study across 8 live desktop/PDF tools, 6 pinned open-source codebases, 15 live captures from Windows, Android, iOS, Discord, and WhatsApp, a 7-codec JPEG/WebP matrix, and a 6-font by 3-entity (N=1,000) corpus. Our measurements recover 100.0% of characters from ImageMagick blur/pixelation and GIMP 2.10 Gaussian blur, expose linear-RGB compositing in GIMP gegl:pixelize (18.8% naive sRGB vs. 100.0% after IEC 61966-2-1 linearization), break default ShareX pixelation (98.75%) and ksnip 4-pass IIR blur (82.50%) while Flameshot's outer-fringe control stays at chance (3.75%), show that live WhatsApp JPEG transcoding preserves 97.6%/89.3% highlighter Ink F1 and 100.0% exact Depix recovery, recover 100% of text beneath Edge /Ink and iOS Quartz /Stamp PencilKit PDF overlays, and leak 5.16 bits on real Snipping Tool and Android captures (up to 8.59 bits on vector PDFs). Finally, we release an automated pre-publication auditor inspecting /AP PDF overlays, PNG oFFs/caNv chunks, WebP trailers, incremental PDF revisions, and embedded image XObjects.

---


### 159. [TinyCycle: Time-Series Forecasting in 30 Parameters with Closed-Form Fitting](https://arxiv.org/abs/2612.30439)

**<font color=#1a73e8>作者：</font>** Xiang Ao, Fanda Fan, Qian Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In long-term time-series forecasting, lightweight models can compare to those of complex models, but aggregate metrics reveal little about the information these models recover or the sources of their performance differences. Based on phase recurrence across cycles, we decompose both the true future and model predictions into Structure and Dynamics. We then use orthogonality to decompose MSE. Diagnostics across multiple models show that models recover Structure substantially better than Dynamics, and that modeling Structure can account for most of their predictions. Motivated by this observation, we propose TinyCycle, which directly models the Structure of the data without modeling complex temporal mappings. Across experiments, TinyCycle recovers most of the forecasting performance of mainstream time-series forecasting models with no more than 31 parameters using closed-form fitting. Code is available at this https URL.

---


### 160. [FALQON-AMP: Noise Injection for Automatic MXFP8/NVFP4 Mixed-Precision in Fused LoRA](https://arxiv.org/abs/2612.30441)

**<font color=#1a73e8>作者：</font>** Myeonghwan Ahn, Sungjoo Yoo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Parameter-efficient fine-tuning (PEFT) methods have been introduced, including FALQON, which employs fused math and per-tensor FP8 matrix multiplication for efficient PEFT. In this paper, we extend FALQON to per-layer mixed-precision over MXFP8 and NVFP4 formats. We first present a framework that supports MXFP8 and NVFP4, and study its properties to suggest a strong baseline: MXFP8 Fprop, NVFP4 Dgrad and BF16 Wgrad. We then introduce noise injection as a proxy for automating mixed-precision selection on top of the framework, and show that it enables an efficient and consistent search over the per-layer Fprop datatype. The proposed method requires a single additional fine-tuning run with noise injection, costing $1.16\text{--}1.19\times$ a plain fine-tuning run of the same length, paid once per (model, dataset) pair. The following mixed-precision training achieves up to $2.06\times$ speedup over QLoRA and 25% less GPU memory than the strong baseline, with benchmark results within the variance of uniform-precision counterparts.

---


### 161. [LOBRE: Transferable Limit Order Book Representations for Low-Data Regimes](https://arxiv.org/abs/2612.30442)

**<font color=#1a73e8>作者：</font>** Eljas Linna, Kestutis Baltakys, Juho Kanniainen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Limit order book (LOB) forecasting models are often trained end to end for a single task, requiring substantial labeled data. We introduce LOBRE, a transformer encoder for irregular Nasdaq Level-3 message streams that represents each message as one token, and Aggregate Activity Forecasting (AAF), a label-free pretraining objective. AAF trains the pooled sequence representation used for frozen downstream adaptation to predict subsequent order-flow aggregates. We evaluate four short-horizon forecasting tasks with one and fifteen days of labels on six pretraining and six held-out assets. Our primary checkpoint combines AAF with BERT-style masked message modeling (MMM). With the encoder frozen and only a small task-specific head trained, LOBRE improves on the same transformer trained from scratch by a mean of 0.049 Macro-F1 across the twelve assets, with gains on every asset and the largest gain with one day of labels. It also matches gradient-boosted trees and logistic regression trained on 28 hand-crafted microstructure features, a level that no tuned end-to-end deep model in our study reaches. The advantage over training from scratch extends to six additional assets from other sectors, tested six months later (+0.049 Macro-F1). The choice of pretraining objective is crucial: MMM alone leaves the pooled representation untrained, yielding a frozen encoder no better than training from scratch and below the feature models even after its readout is trained on target labels. Adding AAF with the same pretraining data and schedule raises mean Macro-F1 by 0.055, with gains on all six pretraining assets. Retraining both encoders' readouts preserves 0.039 of that gain, indicating that AAF changes the representation itself. An encoder pretrained with AAF alone performs at least as well and, when frozen, exceeds both feature models on all six pretraining assets.

---


### 162. [Beyond Codebook Uniformity: Triplet-Level Metrics and Triplet-Driven Semantic IDs for Generative Retrieval](https://arxiv.org/abs/2612.30455)

**<font color=#1a73e8>作者：</font>** Xiang Tan, Dongliang Liao, Junwu Du 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generative retrieval replaces item IDs with Semantic IDs(SIDs) decoded autoregressively by a sequence model. Playing the role of tokenizer, the codebook largely determines the quality of generative retrieval. Existing codebook metrics, however, only characterize the global uniformity of code usage and do not reveal whether an individual SID correctly represents its item or separates it from others. To address this problem, we propose two metrics and a matching training objective. Firstly we build a query-centered triplet dataset (q, a, p, n) from large-scale user behavior. On top of this dataset we define Overlap, a prefix-based distance between two SIDs, and Pairwise Overlap Ranking (POR), the fraction of triplets where a codebook places the positive closer to the anchor than the hard negative. Both metrics correlate strongly with downstream Hit Rate in GR. We then introduce the Differentiable Soft Overlap Loss (DSOL) to incorporate these two metrics into training and optimize the codebook directly. On a public e-commerce benchmark (ESCI-us) and a large-scale industrial video search dataset, DSOL improves HR and POR over standard SID baselines.

---


### 163. [CNS-Adapter: Exploring Cross-View Normal Support in Industrial Anomaly Detection](https://arxiv.org/abs/2612.30461)

**<font color=#1a73e8>作者：</font>** Zhenyu Fan, Yunkang Cao, Xiaokai Bai 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Industrial anomaly detection (IAD) across viewpoints is restricted by view-induced variance and limited training data. Existing paradigms directly derive and integrate intrinsic normality from multi-view samples, but they rely on specific view configurations or extensive training data. Although reference-based AD methods provide an effective way in data scarcity settings, the variance between query and references from different views constrains their applicability. To address these, we propose a new solution for multi-view normality modeling termed Cross-view Normal Support (CNS), focusing on the reliable cross-view associations between references and the query. Building on CNS, we propose CNS-Adapter, a plug-in method that enhances the reconstruction backbone for cross-view anomaly detection with limited training data. Specifically, we introduce the coupled correspondence and identity anchors to establish and fully exploit CNS as the reconstruction guidance. The proposed dual-source anomaly scoring additionally extends CNS to final discrepancy comparison. All these CNS-based components complementarily contribute to the new state-of-the-art performance on four benchmarks and six backbones, demonstrating the effectiveness and versatility of our CNS-Adapter. Code will be available soon.

---


### 164. [Learning Spatial-Pyramid Visual Representations for Autoregressive Image Generation](https://arxiv.org/abs/2612.30465)

**<font color=#1a73e8>作者：</font>** Jinhua Zhang, Leheng Zhang, Wei Long 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autoregressive image generation relies on two coupled components: visual token representation and token distribution modeling. Many existing tokenizers preserve spatial correspondence through single-scale grids or aggregate global information with flat sequences, leaving the organization of tokens across spatial granularities largely unexplored. Although end-to-end training aligns representation learning with generation objectives, it does not by itself determine how hierarchical visual information should be organized for conditional prediction. We introduce a spatial-pyramid 1D visual representation that organizes global tokens and regional tokens at multiple spatial granularities within a single 1D sequence. The corresponding context model generates global tokens causally and predicts each regional level in parallel, conditioned on all coarser groups, yielding a global-to-local factorization. This factorization retains all latent tokens while reducing sequential decoding depth compared with token-wise prediction. We jointly optimize the tokenizer and context model so that the learned representation adapts to the proposed factorization. With distribution-alignment post-training and classifier-free guidance, our large model achieves a gFID of 1.21 on ImageNet at $256\times256$ resolution using 19 sequential decoding steps.

---


### 165. [Palette Augmentation: When Texture Matters for Domain Generalization in Medical Image Segmentation](https://arxiv.org/abs/2612.30473)

**<font color=#1a73e8>作者：</font>** Paul Hoareau, Hendrik Möller, Nathan Molinier 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Convolutional networks trained on one image domain often fail on another. A standard answer is domain randomization, which trains networks on images whose appearance is randomized. In medical images, the leading method for domain generalization, SynthSeg, fills each region of a label map with random noise, discarding texture altogether. Yet texture is sometimes what defines the target. Medical targets come in two kinds: some, such as organs, are bounded by an anatomical interface; others, such as lesions and tumors, are defined by their appearance. We introduce Palette Augmentation, which changes the contrast of a training image by remapping the real intensities of each region around a random new mean, preserving the texture information. Our benchmark has ten tasks, four with appearance-defined targets and six with interface-bounded ones, covering 18 imaging domains across MRI and CT. To isolate texture, we compare Palette with an otherwise identical flat-fill variant, which fills each region with the new mean intensity alone. Texture helps where it defines the target: compared with the flat-fill variant, Palette raises out-of-domain Dice by 1.3 to 8.7 points on all four appearance-defined tasks, and changes it by at most 0.7 on the interface-bounded ones (p=0.008 for the difference between the two groups). Added to its strongest competitor, the augmentation pipeline AugLab, Palette significantly improves it on eight of ten tasks, and the combination significantly outperforms every competitor on six. Keeping texture improves domain generalization on appearance-defined targets and costs little on interface-bounded ones.

---


### 166. [Communication-Efficient Federated Learning via Global Dynamic Projection](https://arxiv.org/abs/2612.30475)

**<font color=#1a73e8>作者：</font>** Xiangtao Zhang, Xinwei Ou, Jiaqi Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated learning (FL) has received widespread attention due to its distributed training and privacy protection. However, existing federated learning methods encounter significant challenges, such as increased communication costs and degraded model performance, when processing non-independently and identically distributed (non-IID) data. This paper jointly alleviates these problems by exploiting the low-rank properties of global model trajectories with a streaming subspace update strategy, which results in a general federated learning framework, Federated Learning in Streaming Subspace (FLSS). Specifically, FLSS maintains a dynamically updated streaming subspace at each edge device, designed to effectively represent global model behavior under heterogeneous data. Local updates are projected into this subspace to obtain low-dimensional representations, which are then aggregated by the server to update the global model, thereby reducing communication costs and relieving bandwidth pressure. Comprehensive experiments verify the effectiveness of our framework. On CIFAR-10, the FLSS-equipped FL method outperforms the baseline by 2.58% while reducing the communication cost by 80%. FLSS exploits the early training information of the global model to improve communication efficiency and promote the alignment of global and local models.

---


### 167. [GraftGS: Grafting Gaussians by Shape Inheritance and Color Harmonization for 3D Scene Inpainting](https://arxiv.org/abs/2612.30480)

**<font color=#1a73e8>作者：</font>** Ming Yang, Yaoxing Wang, Shuohui Shi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D scene inpainting aims to integrate completed backgrounds with the surrounding geometry and appearance. Yet underconstrained Gaussians can produce floating artifacts, while localized dark patches disrupt appearance continuity. Direct color smoothing also risks suppressing texture contrast. We propose GraftGS, based on the insight that Gaussians on the same local surface share their shape but not their color. Shape Inheritance transfers shape priors from compatible retained Gaussians for constrained Geometric Adaptation, while Color Harmonization coordinates additive color increments over a surface graph with geometry held fixed. Photometric and reference-detail supervision guide brightness correction and texture fitting. Regularizing increments avoids directly smoothing existing texture colors. The optimized Gaussians support native novel-view rendering without image post-processing. Experiments on Inpaint360 and 360-USID demonstrate the effectiveness of GraftGS in producing geometrically coherent completions with harmonized colors.

---


### 168. [ADTT: Identifying JavaScript Trackers via Interaction Simulation and Dynamic Taint Tracking](https://arxiv.org/abs/2612.30492)

**<font color=#1a73e8>作者：</font>** Jaeho Bae, Chaeyoung Moon, Yuseok Jeon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Modern websites commonly embed advertising and tracking service (ATS) JavaScript files, raising privacy concerns. To address this problem, prior work has proposed machine learning-based approaches that model and classify common ATS script behaviors. However, these approaches have largely overlooked ATS scripts that are dynamically loaded in response to user interactions, leading to performance degradation. We attribute this degradation to fragmented ATS scripts that are prevalent among interaction-triggered scripts, in which multiple JS files collaborate to carry out tracking.
In this paper, we present AdTT, an ATS analysis framework that combines user interaction simulation with dynamic taint tracking to identify ATS scripts hidden behind those interactions. To enable this capability, we propose two data-driven techniques for interaction scheduling and taint source identification that minimize the search space while improving detection accuracy. AdTT achieves 98.96% accuracy on scripts collected from 2K websites and maintains consistent detection performance on interaction-triggered scripts. In contrast, existing tools exhibit an 11.87% drop in recall on these scripts. Notably, user interactions expose 2.52x as many ATS scripts as the initial page load does. Our analysis further shows that 67.15% of interaction-triggered ATS scripts are fragmented. Finally, in a large-scale analysis of 1.27M websites, AdTT uncovers 13,842 ATS scripts, including 1,282 scripts missed by existing filter lists. We reported the corresponding URLs to filter-list maintainers, 583 of which have since been incorporated into their lists.

---


### 169. [FlashAttention Backward Pass on a NoC-Connected Core Grid](https://arxiv.org/abs/2612.30497)

**<font color=#1a73e8>作者：</font>** Bazyli Klockiewicz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We describe a scheduling strategy for the causal FlashAttention-2 backward pass that avoids atomic accumulations while perfectly balancing work across cores. We map this schedule onto a rectangular grid of interconnected cores, keeping key and value blocks and their gradients on the cores in SRAM, while passing query blocks and their gradients only between adjacent cores at each timestep. This arrangement largely avoids main memory accesses after the initial load, requiring only occasional block swaps. Our implementation on Tenstorrent Blackhole is compute bound, yet it takes as little as half the bandwidth-based minimum time for FlashAttention-2 implementations that communicate through main memory. Measured separately, data movement takes as little as one-sixth of this bound, leaving room for further compute optimization. The resulting kernel also enables an efficient implementation of the ring attention backward pass for context-parallel training on Tenstorrent hardware.

---


### 170. [Causal Intervention Matters: The Pursuit of Invariant Cues in Single-Domain Generalized Deep Metric Learning](https://arxiv.org/abs/2612.30511)

**<font color=#1a73e8>作者：</font>** Meiqi Wan, Xin Yuan, Yixiong Zou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Single-domain generalized deep metric learning (SDG-DML) aims to learn distance metrics that generalize to unseen categories and domains under both category and domain shifts. Recent adversarial augmentation approaches, known as domain expansion, improve generalization by simulating potential domain variations. However, these methods typically mimic shifts from training data, resulting in entangled metrics where task-relevant invariant cues are mixed with spurious factors (\textit{e.g.}, background, object, and domain variations), thereby limiting generalization. To address this issue, we propose \underline{I}nvariant \underline{C}ues via \underline{P}rogressive \underline{C}ausal \underline{I}ntervention (ICPCI), an intervention-based framework for SDG-DML motivated by a causal view of invariant and spurious cues. Specifically, ICPCI progressively suppresses three sources of spurious variation through three dedicated modules: \textit{1)} the Domain Causal Intervention Module (DCIM) reduces style bias via instance normalization and channel-wise residual selection, preserving structure-invariant representations; \textit{2)} the Context Causal Intervention Module (CCIM) alleviates background confounding via multi-environment learning and gradient invariance regularization; and \textit{3)} the Category Invariant Pursuit Module (CIPM) improves unseen-category generalization by preserving class-shared semantic anchors while adaptively perturbing discriminative attributes. DCIM and CCIM constitute the domain intervention phase (DIP), while CIPM performs the category intervention phase (CIP). Extensive experiments on \textsc{CUB-200-2011 Ext.}, \textsc{Cars196 Ext.}, \textsc{DomainNet}, and \textsc{Office-Home} demonstrate that ICPCI consistently achieves state-of-the-art performance under diverse domain and category shifts.

---


### 171. [Averaging Principles for Central Flows at the Edge of Stability](https://arxiv.org/abs/2612.30515)

**<font color=#1a73e8>作者：</font>** Francesco Triggiano  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We use two complementary averaging principles to derive a central flow that governs the macroscopic behavior of gradient descent at the edge of stability. For the stochastic analysis, we introduce a fast slow system by formally separating gradient flow into stable and unstable components, then adding stochastic forcing to represent the rapid oscillations of the unstable component. Under appropriate geometric conditions on the loss function, we show that sharpness stabilizes asymptotically near its critical threshold and prove a stochastic averaging principle for the stable component. For the deterministic analysis, we prove an averaging principle directly for discrete gradient descent on a structured class of loss functions. The two approaches lead to the same effective differential equation: a correction to classical gradient flow accounts for the accumulated effect of fast oscillations on the slow dynamics through a correction to classical gradient flow that counterbalances progressive sharpening. It follows that the stable components of the stochastic model and discrete gradient descent remain asymptotically close over macroscopic time intervals.

---


### 172. [Quantum-Inspired Hyperparameter Optimization for Driver Monitoring Models](https://arxiv.org/abs/2612.30519)

**<font color=#1a73e8>作者：</font>** Alexander Benítez-Buenache, Aitor Gutiérrez-López, Laia Domingo-Colomer 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hyperparameter optimization (HPO) is a computationally demanding stage in developing machine-learning models for advanced driver assistance systems. This study investigates a quantum-inspired HPO framework based on tensor train cross approximation, executed entirely on classical hardware. The framework supports heterogeneous hyperparameter domains and integrates direct and quantized tensor train representations with fixed or adaptive rank enrichment. An experimental evaluation examines the influence of these design choices across three settings: precomputed black-box benchmarks, reservoir-based residential energy forecasting, and temporal classification of driver facial activities. The analysis considers predictive performance, best-so-far search trajectories, and variability across optimizer configurations and initializations. Results show that selected tensor-based configurations recover high-performing solutions early, while aggregate performance depends on the task, representation, and rank settings. The forecasting study yields test errors close to those of the classical comparator, and the driver-monitoring study demonstrates integration of the selected classifier into an embedded in-vehicle pipeline. These findings characterize the practical benefits and limitations of tensor train cross approximation HPO and support its further investigation for learning problems with restricted evaluation budgets.

---


### 173. [Beyond Training the Child: A Scoping Review and Interview Study of Everyday Fairness in Children's Conflict Technologies](https://arxiv.org/abs/2612.30522)

**<font color=#1a73e8>作者：</font>** Jiangtao Gong, Yuhan Zhou, Yuxuan Weng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Children experience unfairness in how conflicts are handled: who is heard, who may decide, and how blame and repair are assigned. We introduce a six-issue fairness framework for analyzing unfair treatment and guiding conflict-support design. A scoping review of 221 peer-reviewed reports (213 study or project families) identifies allocation, procedure, jurisdiction, accountability, autonomy, and recognition. Interviews with 75 participants in mainland China examine 68 retrospectively described events, including seven same-event child-caregiver pairs. The cases show how fairness issues overlap, shift, and arise through adult intervention. We apply the framework to reported conflicts and derive three design propositions for fairness-aware conflict support, connecting disputed issues to their sources, authorized support, and proportionate records across an event.

---


### 174. [A Laboratory Model for Studying a Simplified Transformer II](https://arxiv.org/abs/2612.30526)

**<font color=#1a73e8>作者：</font>** Natan Kruglyak  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Our goal is to explore possible mathematical mechanisms behind the operation of Transformers. A Transformer contains many interacting components, including attention, feed-forward networks, residual connections, softmax, and normalization layers. The roles of these components are not yet fully understood.
We approach this question through simple problems that can be solved exactly by simplified Transformers. Here we study the construction of positional maps of motifs for texts over a finite alphabet. In our construction, attention uses only positional information, and a feed-forward network selects the positions where the motif occurs. The construction uses neither softmax nor normalization layers, and does not rely on residual connections.
We first present the construction using one complex-valued attention head, which makes the underlying mechanism clearer. We then show that the same construction can be realized using two real-valued attention heads.

---


### 175. [Generalized Tensor Factor Networks](https://arxiv.org/abs/2612.30540)

**<font color=#1a73e8>作者：</font>** Marco Bertolini, Djork-Arné Clevert  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Factor models explain data through a product of latent components, and with sparse factors each component selects a cluster of entries. For tensors of order $D \ge 3$, multi-dimensional clusters (polyclusters) arise from the sparse rank-one terms of a CANDECOMP/PARAFAC (CP) decomposition. Existing sparse CP methods fit point estimates under a fixed noise model and need hand-set thresholds to read out cluster members. We introduce Generalized Tensor Factor Networks (GTFNs), a class of probabilistic CP models with learnable and separable noise across modes, in which every mode has its own prior, posterior constraints, and is treated variationally. In the matrix case, GTFNs recover bilinear models such as Factor Analysis for Bicluster Acquisition and Rectified Factor Networks. We derive variational EM updates and a symmetry step that maximizes the evidence lower bound along the orbits of the likelihood symmetries. For matrices, this step is the closed-form solution of a Riccati equation over $\text{GL}(K)$. For tensors, it fixes the scale of the CP factors and significantly reduces the number of iterations. With sparse priors and rectified posteriors, GTFNs extract polyclusters as the supports of the rank-one components. We demonstrate the effectiveness of our approach through experiments on synthetic datasets of various sizes, complexities and dimensionalities. On synthetic count tensors of order three to five, GTFNs outperform all baselines. On a DNA-encoded library screen, they recover chemical series displaced by a competitive inhibitor.

---


### 176. [Physics-Based Multimodal Cardiac Image Synthesis](https://arxiv.org/abs/2612.30545)

**<font color=#1a73e8>作者：</font>** Elias Stenhede, Eirik Fagerbakke, Joanna Sulkowska 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce CardioForger, a fast 4D cardiac simulation with physics-based image renderers whose parameter distributions are learned from real images. The simulation couples cellular electrophysiology with whole-heart tissue mechanics, valve dynamics, circulation, and blood flow in a detailed four-chamber model with coronary vessels. Simulating one complete heartbeat takes about 20 minutes on an NVIDIA RTX 5090 GPU. Differentiable 4D renderers turn the same simulated heartbeat into ultrasound, computed tomography, and magnetic resonance images with inherent labels. Drifting learns distributions of tissue and acquisition parameters from unpaired, unlabeled real images. The simulated anatomy, motion, and labels stay unchanged. We show that drifting reduces feature distance to real images significantly, and that our generated synthetic data improves fine-tuning performance on downstream tasks. Code is available at this https URL

---


### 177. [Controllable Synthetic Data for Data-Efficient Object Detection](https://arxiv.org/abs/2612.30551)

**<font color=#1a73e8>作者：</font>** Jose R. Peña-Seco, Jonay Suárez-Ramírez, Adrian Penate-Sanchez 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The performance of object detectors depends on the availability and diversity of representative training data, which are difficult to obtain in complex real-world environments, especially when observations are scarce or environmental configurations are infrequent. We address data scarcity and diversity from a data-centric perspective through a controllable, training-free pipeline for synthetic object-detection augmentation.
The framework combines structured prompt generation, off-the-shelf image synthesis, and open-vocabulary pseudo-labeling to produce annotated synthetic samples. Through configurable attributes such as environment, weather conditions, object category, and quantity, the approach enables controlled diversification of training data without task-specific fine-tuning of the generative or annotation models.
The approach is evaluated across six heterogeneous detection datasets under full-data and low-data regimes and with multiple detector architectures and capacities. Synthetic augmentation improves detection performance in most settings, including a +9.0 pp increase in AP50 on PASCAL VOC and gains of up to +7.2 pp in AP on Vessels \& Boats, an industrial maritime dataset. The benefits are particularly pronounced when real training data are scarce: on PASCAL VOC with 1,000 real images, augmentation improves AP50 by up to +35.4 pp, and on Vessels \& Boats one third of the real images plus synthetic data matches the AP of the full real training set.
We further analyze the synthetic-to-real gap in feature space to investigate why synthetic augmentation is beneficial in some domains but less effective in others. The results suggest that synthetic-data utility depends on both its compatibility with the target distribution and the amount of available real data.

---


### 178. [GRASP: Target-Aware Nullspace Selection via Generalized Rayleigh Quotients For Concept Erasure](https://arxiv.org/abs/2612.30560)

**<font color=#1a73e8>作者：</font>** Thanh-Hai Nguyen, Thinh-Phuc Nguyen, Trung-Nghia Le 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Retain nullspaces protect preserved concepts in closed-form concept erasure by restricting weight updates to directions those concepts barely use. In this paper, we prove that this subspace alone determines how much target energy the edit can reach and how much retain energy it can disturb, making subspace selection the central design variable of closed-form erasure. To this end, we propose Generalized RAyleigh quotient Subspace Projection (GRASP), which chooses where to edit by considering erased and preserved concepts jointly. Its key element is a target-to-retain energy criterion that favors directions carrying substantial target information with limited overlap with retained concepts. A generalized eigenvalue problem selects the subspace that optimizes this criterion, and a closed-form weight update maps target embeddings toward neutral anchors within it. GRASP keeps the closed-form, training-free character of prior editors and adds only two eigendecompositions, computed once for all edited layers. Extensive experiments on Stable Diffusion and FLUX show that GRASP achieves a better or on-par balance between erasure and preservation than prior closed-form editors, with the largest gains when many concepts are erased at once, while editing a model in seconds.

---


### 179. [Learning with Small Data by Transferring Marginal Effects from Large Data](https://arxiv.org/abs/2612.30572)

**<font color=#1a73e8>作者：</font>** Yann Claes, Pierre Geurts, Vân Anh Huynh-Thu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While current deep learning applications are trained on vast amounts of data, there still exist domains for which only limited amounts of high-quality data are easily available, for example in healthcare or biological applications where acquiring such data can be costly. However, partial information about the input-output relationship could be available in abundance, for instance through pairs of easily measurable features and their corresponding output value on which we can fit a partial model, or through some given model of this partial relationship. In such a setting, we derive a principled approach to learn a model robust to data scarcity, by constraining modulations of this partial model. In particular, on a range of regression problems, we show that our approach consistently yields high-performance models in low-data regimes against several baselines.

---


### 180. [UHR-GS: Which Gaussians to Add in 3D Gaussian Splatting from Ultra-High Resolution Aerial Images](https://arxiv.org/abs/2612.30578)

**<font color=#1a73e8>作者：</font>** Sunjae Jeong, Heejin Yun, Haesung Park 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) is typically trained on images of about one megapixel. Aerial images can have hundreds of times as many pixels. Recent methods save GPU memory by rendering images in blocks or limiting the number of Gaussians. At ultra-high resolution, scene details can outnumber the Gaussians that fit in memory. To our knowledge, this is the first analysis of 3DGS on images exceeding 300 megapixels. We find that scoring positions independently during densification can concentrate new Gaussians on a few details while leaving others blurred. UHR-GS ranks candidates by their marginal gain, the additional error reduction each provides given those already selected. We estimate these gains in two rounds from the mean residual computed in one pass over the training views. At equal Gaussian counts, UHR-GS outperforms the individual scoring rules we tested. On one RTX 3090, UHR-GS reduces mean LPIPS by 25% to 35% relative to BoundedGS on three aerial datasets with 61 to 340 megapixels per image. It also improves F1 scores for thin, bright ground features such as road markings.

---


### 181. [ACTS: Controlling Evidence Acquisition Before Writing Questions for Search Agents](https://arxiv.org/abs/2612.30580)

**<font color=#1a73e8>作者：</font>** Yidan Huang, Wentao Tan, Yicheng Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Training search agents for open-world problems requires high-quality long-horizon trajectories that remain scarce and costly. The bottleneck begins before teacher rollout: a synthetic question can appear semantically complex yet collapse to one lookup when its clues reside on a single page, while a larger evidence graph may add redundancy without requiring new retrieval. Existing synthesis methods control end-product properties such as hop count, graph size, or question-level difficulty, but not the acquisition process realized during task construction. This creates a search-demand gap between apparent complexity and realized acquisition. We introduce ACTS (Acquisition-Controlled Task Synthesis), which designs a task's evidence-acquisition topology before writing its question. From construction-time retrieval, ACTS builds linked entity and document-navigation hypergraphs that record grounded evidence and the queries and documents that made it reachable. Complementary search policies expand a shared state, and a lexicographic max-min objective selects the branch subset that maximizes the weaker of its semantic and acquired-evidence scores, with mean quality and nonredundancy as later tie-breakers. ACTS separately chooses evidence for question writing and the next construction frontier, preserving exploration without exposing every observation to the writer. Generated questions are screened for answer leakage and no-tool shortcuts, then independently solved by a tool-using teacher. In matched construction, ACTS increases mean committed evidence sources from 4.50 to 9.69 while achieving a 70.17% teacher solve rate. Under anti-contamination evaluation, ACTS-trained models reach 67.61% on full BrowseComp and 52.13% on HLE-Text with SFT alone, demonstrating that acquisition-controlled synthesis produces effective supervision across diverse search settings.

---


### 182. [RF-Repair: Evidence-Qualified Soft Installation for WiFi CSI Human Activity Recognition](https://arxiv.org/abs/2612.30586)

**<font color=#1a73e8>作者：</font>** Yangyang Gu, Zhixiang He, Meng Jia 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Persistent WiFi channel state information (CSI)-based human activity recognition (HAR) services encounter propagation, user, and hardware shifts throughout their operational lifetime. Adaptation produces a candidate model, but deployment still requires a separate decision about how strongly that candidate should enter the maintained service. We present RF-Repair, an evidence-qualified soft-installation controller that extends binary checkpoint replacement to discrete probability-mixture actions. It qualifies actions using shifted-domain and retained-service evidence, adjusts candidate contribution according to installation evidence strength, and offers two application operating modes. Conservative mode reduces observed harmful deployment units while preserving the binary acceptance boundary. Expansion mode admits eligible partial actions beyond that boundary to improve intervention coverage. We evaluate 224 candidate-matched maintenance episodes across six WiFi CSI HAR dataset--shift axes and 46 independent deployment units. Conservative preserves the binary policy's 0.581 axis-balanced coverage while recording eight rather than ten harmful units, with mean deployed gain of +0.076 versus +0.082. Expansion raises coverage from 0.581 to 0.714 and obtains +0.078 gain, with 11 harmful units. RF-Repair thus provides evidence-controlled deployment choices that binary replacement cannot express, with explicit utility, risk, and serving-cost trade-offs.

---


### 183. ["I Don't Like That, Show Me Less": Why Adolescent's Attempts to Manage Personalization on Social Media Backfire, and How Design and Policy Can Support Them Better](https://arxiv.org/abs/2612.30589)

**<font color=#1a73e8>作者：</font>** Luka Bekavac, Alice Palmieri, Jannis Strecker-Bischoff 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Social media platforms personalize young users' feeds through recommender systems, shaping what they encounter online. Personalization makes feeds enjoyable but raises concerns about excessive use, homogeneous recommendations, and exposure to harmful content. Pressured by regulation, platforms increasingly offer controls that promise users agency, yet whether young users can find, understand, and use them is unclear. In a mixed-methods workshop study in Switzerland, 18 children (10-14) and 12 older adolescents (16-20) drew and discussed their filter bubbles, attempted to diversify preconfigured Instagram feeds, and completed an algorithmic awareness scale before and after. Children's awareness scores rose on all dimensions, yet this did not translate into effective control: they could not locate explicit personalization controls and used actions, such as commenting, that recommenders read as engagement, thereby inadvertently reinforcing patterns they tried to get rid of; older adolescents used purpose-built controls to reach their goals. We derive five design requirements and their policy implications, arguing that platform assessments should evaluate controls' practical usability, not merely their availability.

---


### 184. [GRIT: Geometry-Regularized In-Context Transfer of Character and Camera Motion](https://arxiv.org/abs/2612.30594)

**<font color=#1a73e8>作者：</font>** Zeming Liu, Haoxue Wu, Jie Ma 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video motion transfer requires preserving both character actions and camera movement, whose effects are inherently coupled in image space. Geometry-conditioned methods provide explicit motion constraints but depend on error-prone estimators at inference. In contrast, recent RGB-driven in-context methods avoid this dependency, yet their generation objectives lack explicit constraints to distinguish character motion from camera movement, often leading to inaccurate actions and camera drift. To bridge this gap, we propose GRIT, a geometry-regularized framework that brings explicit geometric supervision into in-context motion transfer without requiring geometric conditioning at inference. Our key idea is to regularize generative representations through lightweight readout heads that predict human poses and camera trajectories from intermediate diffusion features. We first train these readouts on a frozen generative backbone, then freeze them to guide backbone optimization with complementary geometric objectives. This encourages faithful character and camera motion transfer while retaining direct RGB-video conditioning at inference. To support cross-identity training, we construct GRIT-Pairs through real-world reenactment, generative synthesis, and Unreal Engine rendering, and introduce GRIT-Bench to evaluate character and camera motion fidelity separately. Extensive experiments show that GRIT improves motion fidelity and visual quality over existing methods.

---


### 185. [Edge-Aware Constrained Graph Hamiltonian Networks for Chaotic Dynamics Prediction](https://arxiv.org/abs/2612.30612)

**<font color=#1a73e8>作者：</font>** Ruibiao Zhu, Claire Yang, Sai Ma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate prediction of chaotic mechanical systems is central to scientific simulation, yet remains difficult because small state errors amplify rapidly, interactions are structured and state-dependent, and generic neural predictors often violate energy consistency. We propose \emph{Edge-Aware Constrained Graph Hamiltonian Networks (ECGHN)}, a Hamiltonian graph-learning framework that represents physical components as nodes and models pairwise couplings through directed, edge-aware message passing. ECGHN encodes relative displacements for the gravitational three-body problem and angular differences for a real experimental double pendulum, aggregates interactions with sender and receiver incidence matrices, and adds an explicit energy-loss term to regularize the learned dynamics. We evaluate ECGHN on Runge-Kutta (RK4) generated three-body trajectories and real double-pendulum measurements against Hamiltonian Neural Networks (HNN), Hamiltonian Graph Networks (HGN), and HNN-Transformer baselines using different evaluation metrics. The results show that ECGHN improves position prediction and substantially reduces energy error on both chaotic tasks. Ablations further analyze the effect of conservation regularization strength and activation choice. These findings indicate that edge-aware Hamiltonian message passing can improve chaotic dynamics prediction and motivate future work on stronger conservation guarantees and structure-preserving extensions.

---


### 186. [Reliability-Aware Contactless Electrocardiogram Monitoring via End-to-End Learning From Raw FMCW Radar Signals](https://arxiv.org/abs/2612.30614)

**<font color=#1a73e8>作者：</font>** Jiawei Jia, Sheng-quan Xie, Zhi-qiang Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-term electrocardiogram (ECG) monitoring with skin electrodes causes discomfort, whereas frequency-modulated continuous-wave (FMCW) radar can reconstruct the ECG without skin contact. However, body motion easily corrupts the weak cardiac component of the radar signal, and an erroneous reconstruction can look as plausible as a correct one. In this article, we propose a reliability-aware contactless ECG monitoring method, which outputs a continuous ECG together with a calibrated reliability for each second. An end-to-end dual-branch network reconstructs the ECG waveform and detects heartbeats directly from raw radar signals, with a front end that tracks the chest frame by frame and samples multiple points on the chest, and a beat branch that reads the features of the waveform branch to decouple heartbeat detection from waveform reconstruction. Following the beat-by-beat comparison used for medical devices, the detection confidence, missed-beat evidence, and interval deviation in the network's outputs are combined into the probability that each second is reliable. Experiments on seven healthy subjects sitting still or leaning forward give median correlations with the reference ECG of 0.940 and 0.858, respectively. Without body motion, the per-second accuracy is 99.8%, and all erroneous seconds lie among the 5% of these seconds with the lowest reliability. With body motion, the seconds with a reliability of at least 0.9, about 40% of them, reach an accuracy of 98.7%. These results show that the proposed method enables stable ECG monitoring in recordings that include body motion, and that its per-second reliability identifies the erroneous seconds.

---


### 187. [Compression, Selection, and Gating: Towards Efficient Medical Image De-annotation](https://arxiv.org/abs/2612.30647)

**<font color=#1a73e8>作者：</font>** Tao Huang, Zhiwei Wang, Wentao Jiang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Clinical annotations in medical images obscure anatomy and induce spurious correlations; their removal requires anatomically coherent restoration. Existing two-stage pixel-space reconstruction methods rely on predicted masks to define restoration regions, causing localization errors to propagate directly to the recovered content. Diffusion-based latent-space restoration is a promising alternative, offering high fidelity at reduced computational cost. Representation Autoencoders (RAE) push this further by reconstructing images from the features of a pretrained visual encoder. However, generic visual encoders may not adequately capture medical image features, while the resulting high-dimensional tokens make diffusion expensive. In this paper, we propose CSG (Compression, Selection, and Gating), a redundancy-aware latent diffusion framework for annotation removal in multimodal medical images. Compression removes redundant latent channels, Selection identifies the regions that matter, and Gating allocates restoration capacity across channels. Guided by this principle, CSG concentrates diffusion computation on annotation-affected regions while preserving anatomical context, requiring no mask input at inference. Across real clinical ultrasound data and CT, MRI, and X-ray data with synthetic annotations, CSG achieves strong reconstruction and annotation-region restoration. Relative to the full-grid Plain variant, CSG cuts per-step Decoupled Diffusion Transformer (DDT) computation by 98% and full-trajectory FLOPs by 87%. Code and models are available at this https URL.

---


### 188. [CombiCast: Human-in-the-Loop Multi-Agent Decision Support for Combination-Therapy Partner Selection](https://arxiv.org/abs/2612.30658)

**<font color=#1a73e8>作者：</font>** Youhan Lee, Jongmin Sung, Yehlin Cho 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Choosing drug combinations requires evidence on efficacy, safety, feasibility, and suitability for the intended patients, drawn from papers, trial registries, and labels. We present CombiCast, a human-in-the-loop decision-support application that discovers, evaluates, and prioritizes potential combination partners for a user defined treatment backbone within a specified clinical context. Its multi-agent design represents complementary perspectives involved in pharmaceutical development, including scientific, translational, clinical, safety, regulatory, statistical, and development-strategy review. In the end-to-end multiple-myeloma case, agents assessed candidate combination partners across four discussion phases, linking assessments to source records and preserving rationales, disagreements, and evidence gaps. A fixed-rule Chair combined these assessments into ranked research priorities, with isatuximab and daratumumab prioritized as partners for carfilzomib-dexamethasone while unresolved patient-selection and drug-interaction questions remained visible for user review. Across 32 runs in eight cancer-treatment contexts, the generalist reproduced the peer-review team's full ordered shortlist in five of eight cases using 12-13% of the team's input-plus-output tokens. Specialist agents additionally contributed trial-planning analyses, including event-count estimates and missing planning inputs. Qualitative review by two independent clinical reviewers identified limitations in development novelty, clinical relevance, and missing considerations, underscoring the need for expert scrutiny of generated priorities.

---


### 189. [Can Action-Free Vision Mislead World-Action Models?](https://arxiv.org/abs/2612.30659)

**<font color=#1a73e8>作者：</font>** Zihang Lyu, Rui Zhang, Feng Ye 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World-action models (WAMs) are trained to predict future observations alongside actions and can therefore leverage action-free videos to improve policy learning. Such videos may contain visual conditions absent from action-labelled demonstrations. In this work, we study whether future supervision alone can mislead a WAM. When fine-tuning a WAM in simulation, we add a visual marker to selected training examples, remove their action labels, and replace their future targets with a static scene, leaving all other action labels unchanged. Training on static rather than true future targets reduces success under the marker from 95.5% to 0.2%, while preserving clean-task success. Through this training, the failing model learns to associate the marker with a static future. To test whether this association necessarily leads to policy failure, we vary action-label placement. At a fixed label budget, labels on marked examples suppress the failure, whereas the same number of labels placed on unmarked examples does not. Yet the suppressed models still predict near-static futures under the marker. The failure and its suppression also recur across WAM architectures and in real-robot experiments. These findings show that future supervision alone can silently mislead WAM policies and that action-label placement determines whether the learned association is expressed in behaviour. Future prediction and policy reliability are therefore distinct dimensions of WAM evaluation. Code will be made publicly available.

---


### 190. [A Needle in a Haystack: Defending Federated Learning Backdoor Attacks via Orthogonal Subnetwork Pruning](https://arxiv.org/abs/2612.30664)

**<font color=#1a73e8>作者：</font>** Zihan Ma, Guangchi Liu, Xiangyu Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Federated Learning (FL) enables collaborative model training without exposing private data, but remains vulnerable to backdoor attacks, where malicious clients inject backdoor updates into the global model. Detecting such attacks is challenging due to the noisy and heterogeneous nature of benign updates obscuring backdoor patterns. To this end, we propose Peeler, a lightweight backdoor defense framework that accurately identifies backdoor by dynamically isolating normal model weights orthogonal to malicious ones within client-submitted updates. Peeler employs circuit discovery to prune subnetworks associated with the main task, and utilizes gradient-based layer selection to eliminate layers that are non-critical for backdoor objective adaptation. The remaining parameters are then flattened into feature vectors, enabling distance-based anomaly detection across client-submitted model updates. To validate Peeler, we perform a Neural Tangent Kernel (NTK)-based analysis, showing that Peeler effectively retains backdoor-relevant weights while filtering out benign ones. Experiments across diverse scenarios and recent defense benchmarks demonstrate the superiority of Peeler. Peeler reduces the Attack Success Rate (ASR) to 2.79\% on average, significantly outperforming the prior state-of-the-art defense (11.48\% for FLAME). Even under highly heterogeneous data distributions (with Dirichlet parameter $\alpha = 0.3$), Peeler achieves an ASR of 10.4\%, compared to the prior state-of-the-art defense (27.3\% for FLTracer).

---


### 191. [Off-the-Shelf CLIP and DINOv2 Embeddings for Ocular Age and Gender Estimation](https://arxiv.org/abs/2612.30668)

**<font color=#1a73e8>作者：</font>** Mahmoud Alibrahim, Kevin Hernandez-Diaz, Fernando Alonso-Fernandez  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Estimating age and gender from the ocular region is challenging due to the limited facial information available. This paper investigates the use of general-purpose foundation models for ocular soft-biometric estimation without task-specific adaptation of the feature extractors. We evaluate frozen visual embeddings from CLIP and DINOv2 using four downstream classification methods: LinearSVC, five-shot SVM, five-shot cosine similarity, and cosine similarity to class-mean embeddings computed from the full training set. Experiments are conducted on 22,598 ocular images extracted from 11,299 face images of the Adience database, following its predefined five-fold protocol. LinearSVC achieves the highest accuracies, reaching 75.21% for gender and 43.04% for age-group classification with DINOv2. Mean-vector cosine similarity performs relatively close to LinearSVC for gender without requiring classifier training, whereas age estimation is considerably more challenging. Although CLIP and DINOv2 achieve similar overall accuracies, DINOv2 achieves a higher macro age accuracy (38.96% vs 34.05%), indicating different performance patterns across age groups. These findings demonstrate the potential of off-the-shelf foundation model representations for ocular soft-biometric estimation while highlighting the importance of per-class evaluation.

---


### 192. [PICS: a billion-scale 3D point cloud dataset of synthetic indoor environments](https://arxiv.org/abs/2612.30678)

**<font color=#1a73e8>作者：</font>** Maxime Mérizette, Nicolas Audebert, Pierre Kervella 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Semantic and instance segmentation of 3D point clouds is fundamental to applications such as autonomous driving, robotics, and Building Information Modeling (BIM). Indoor point clouds in particular remain challenging due to their high density of small objects. Benefiting from deep learning in these scenarios requires alleviating the cost of point cloud acquisition and labeling at a large scale. We present PICS (Procedural Indoor Point Cloud Synthesis), a dataset entirely generated and labeled without any human input, focusing on challenging indoor residential environments. PICS achieves a high-level of diversity thanks to procedural generation, allowing us to generate a virtually infinite number of 3D scenes without human action. We then produce realistic 3D point clouds using physics-based simulation based on virtual TLS sensors, to reproduce the high-density clouds, artifacts and occlusions found in real scans. PICS covers more than 65 billion points over 100,000m$^2$, labeled across 80 semantic classes, thus making it the largest indoor synthetic point clouds dataset for instance and semantic segmentation. We show that PICS can serve as a pretraining dataset for semantic segmentation of 3D indoor point clouds benchmarks, such as S3DIS, INLUT3D and 3DSES. Our experiments demonstrate that pretraining on PICS achieves on par or better performance compared to models pretrained on real datasets (e.g., ScanNet), improving mIoU by +3.6% on average across INLUT3D and 3DSES. Additionally, we show that PICS surpasses training from scratch by +14.3% on average, cutting down on training times. We release PICS, both the labeled point clouds and the original 3D scenes, at this https URL.

---


### 193. [Do World-Action Models Need Dense World Context? Progressive Sparse Forcing for Action DiTs](https://arxiv.org/abs/2612.30683)

**<font color=#1a73e8>作者：</font>** Hua Hu, Zikang Zhou, Chengtai Cao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> World-Action Models (WAMs) built on Diffusion Transformers (DiTs) have become a powerful framework for embodied control, generating actions by denoising action tokens conditioned on visual world states. Across diverse visual conditioning layouts, existing WAMs typically ground action prediction through dense action-to-world attention at every DiT layer. This raises an underexplored question: which visual tokens do noisy action tokens attend to during denoising? Analyzing WAMs under mainstream conditioning layouts, we find that dense conditioning often becomes homogenized across depth and task phases, and frequently anchors on task-irrelevant regions rather than action-relevant physical cues. To make visual grounding adaptive, we introduce Progressive Sparse Forcing (PSF), a general action-to-world conditioning framework that converts dense visual-context aggregation into active visual focusing. PSF couples a depth-decaying sparsity schedule with an end-to-end learned action-world router, forcing noisy action tokens to select denoising-relevant visual context from the original training objective. On robotic manipulation, PSF improves closed-loop success on LIBERO and substantially strengthens zero-shot spatial robustness on LIBERO-Plus. On autonomous driving, it improves long-horizon planning performance across 4K-100K training clips from the PhysicalAI-AV dataset. Beyond accuracy, PSF reaches strong performance with fewer action denoising steps and reduces inference computation via sparse conditioning.

---


### 194. [Quantum Algorithms for Risk-Sensitive Bandits: Matching Upper and Lower Bounds for Quantum CVaR Estimation](https://arxiv.org/abs/2612.30689)

**<font color=#1a73e8>作者：</font>** Vidur Jannapureddy, Huan-Hsin Tseng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-armed bandit algorithms decide which option to try next when each choice both yields an outcome and reveals information. Standard methods rank options by average reward, but finance, medicine, and safety-critical control care about lower-tail performance, average performance in the worst $\alpha$ fraction of cases, formalized by the conditional value-at-risk. Quantum algorithms accelerate average-reward bandits, and risk-sensitive bandit theory is well developed classically, but the intersection has been empty. We give the first quantum algorithms for risk-sensitive bandits, with matching lower bounds. Our core primitive estimates conditional value-at-risk using quadratically fewer oracle queries than the analyzed classical sampling baseline, and an amplitude-aware refinement adds a further square-root advantage in the tail level by exploiting the fact that the estimated quantity is intrinsically small deep in the tail. Building on it we obtain best-arm identification that improves quadratically in the arm gap, a coherent variant whose query complexity matches our worst-case lower bound up to logarithmic factors, and regret with no polynomial gap dependence, with high probability and in expectation. Adversary-method lower bounds show the estimator is optimal in both parameters.

---


### 195. [Automatic Die Studies Benchmark](https://arxiv.org/abs/2612.30691)

**<font color=#1a73e8>作者：</font>** Hervé Le Borgne, Héloïse Aumaître, Clément Cornet 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In the domain of numismatics and ancient economy, die studies are the best way to understand the mint outputs and therefore the relation of coinage to Politics and History. For large series, it is humanly impossible, thus motivating to do it automatically, in particular with computer vision approaches. Several such approaches exist but each is evaluated on different data, that is most of the time kept private, making hard to compare them. We thus release several sets of coin images, with the corresponding ground truth (manual die studies), and a set of programs to easily estimate the performances of the automatic approaches and analyze their errors. The five datasets are based on two collections which manual die studies have been conducted and constitute the ground truth for the automatic performance estimation. We thus provide five datasets and ground truth to estimate the performance of an automatic approach, that vary in terms of size, difficulty and image resolution. We propose to report five metrics to estimate the performances. Beyond the classical Precision and Recall, we selected three metrics of the Clustering literature which are complementary and avoid some known biases in such a context. We evaluate a baseline approach on these datasets and report the performance, as well as detail on the hardware used to conduct the experiments and the duration of the experiments.

---


### 196. [Adaptive Data Analysis Beyond the Privacy Barrier](https://arxiv.org/abs/2612.30694)

**<font color=#1a73e8>作者：</font>** Florian E. Dorner, Moritz Hardt  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Researchers reuse datasets extensively, leading to the problem of adaptive data analysis: subsequent interactions with the data depend on earlier ones. This feedback loop invalidates classical statistical guarantees. A powerful connection with differential privacy brings provable guarantees to adaptive data analysis through noise addition. However, these methods necessarily introduce error that scales polynomially with the number of queries, a consequence of lower bounds for differential privacy. This privacy barrier is where progress in adaptive data analysis has been stuck for years. In this work, we prove new guarantees for adaptive data analysis that, in certain regimes, match non-adaptive lower bounds up to polylogarithmic factors. In the benchmark setting of Blum and Hardt, the goal is to estimate the risk of the best model in an adaptively chosen sequence of $k$ models. For $n$ test points, we give a deterministic algorithm with error $O(\log^{3/2}(n)\sqrt{\log(kn)/n})$, matching the non-adaptive lower bound up to polylogarithmic factors. By a reduction, this yields an algorithm that answers $\tilde\Omega(\sqrt{n})$ queries in the general adaptive data analysis setting with $\tilde O(1/\sqrt{n})$ error. This result is counterintuitive for two reasons: First, it is a deterministic algorithm, in contrast with all existing strong guarantees for the adaptive setting, which use randomization. Second, it matches the statistical error rate for a single query at $\tilde\Omega(\sqrt{n})$ queries. Unlike existing methods, our approach sidesteps lower bounds by not requiring accuracy on the full sample: It splits the sample into logarithmically many blocks and only one of them needs to accurately estimate population risk, while the other blocks absorb adaptivity.

---


### 197. [When Does Grammar Help Quantum Natural Language Processing? A Controlled Study of Hindi Sentiment and Negation](https://arxiv.org/abs/2612.30698)

**<font color=#1a73e8>作者：</font>** Gautami Sanjay Naik, Krishna Bhatia, Aswath Babu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Quantum natural language processing (QNLP) in the DisCoCat tradition uses grammatical reductions to compose word representations. Whether that structure improves prediction, rather than merely defining a circuit, remains an empirical question. We examine Hindi sentiment using 700 manually typed sentences across seven constructions, of which 696 pass grammatical verification. A fixed-width hybrid classifier couples a frozen lexical model to a grammar-conditioned quantum residual. Across five seeds, two qubit widths and eight evaluation settings, none of 96 matched comparisons detects a grammar benefit. Thirty negation pairs likewise show no improvement. The lexical classifier alone lies within 0.01 macro-F1 of the hybrids, while the circuit encodes only 16--26 distinct interaction patterns. We prove a prediction-stability bound for the residual design: only 13.4\% of evaluated inputs lie within the band in which the circuit can change the base decision. Direct DisCoCat classifiers also perform poorly on the main corpus, where held-out vocabulary coverage is limited. In closed-vocabulary diagnostics, grammar-aware quantum models distinguish grammatical roles: for sentiment conditioned on whether a woman was harmed, accuracy reaches 99.1\%, compared with 91.4\% for sequential and 90.8\% for bag-of-words quantum models. A classical word-pair classifier reaches 100\%, so these results do not establish quantum-specific improvement. Hardware comparisons on three IBM processors show inconsistent directions of grammar effects. These findings distinguish conditions under which grammatical information matters from evidence that a quantum implementation is necessary.

---


### 198. [Layer-wise Client Geometry for Personalized Federated Learning](https://arxiv.org/abs/2612.30702)

**<font color=#1a73e8>作者：</font>** Cristian Pérez-Corral, José I. Mestre, Alberto Fernández-Hernández 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Personalized federated learning must decide how much each client should draw on its peers. Because the layers of a neural network capture features at different levels of abstraction, the answer may vary across layers. We ask whether the way locally trained models organize a common set of inputs can guide this choice at each layer. To do that, we propose Layer-wise Activation Geometry Aggregation (LAGA), which describes each layer of a client model by the pairwise disparities between the binary activation patterns it assigns to a shared probe set. Distances between these descriptions define a collaboration graph for each layer and round, and each client averages every shared parameter block with weights that combine its peers' sample counts with their layer-wise affinity, which amounts to one smoothing step on that layer's graph. In a controlled study on Digits, the distances recovered client groups defined by their label distributions, with clearer separation in the deeper layer. Across 72 image classification scenarios with Dirichlet label skew, compared with FedAvg and seven personalized federated learning baselines, LAGA obtained the best mean rank, ranked first in 34 scenarios and exceeded FedALA, the strongest baseline by mean rank, by 1.44 percentage points on average. These results suggest that layer-wise representation geometry is a useful signal for deciding which clients should contribute to each layer.

---


### 199. [Bayesian Inference for Block-Regularized Cross-Validation: Model Evaluation and Selection in Text Learning](https://arxiv.org/abs/2612.30736)

**<font color=#1a73e8>作者：</font>** Jihong Li, Yan Xue, Ruibo Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model evaluation and selection in supervised learning on text data are usually carried out by hold-out (HO) or $K$-fold cross-validation. Since annotated units attach to sentences or documents, the smallest split unit is a sentence or paragraph; random splitting readily yields inconsistent class-label distributions between the two sets, conclusions depend on a single split, reproducibility is low, and the modeling process lacks quantitative statistical inference.
This paper treats data splitting as a problem of experimental design and data analysis, proposes a block-regularized cross-validation ($m{\times}2$ BCV) approach, and builds a unified Bayesian inferential framework for the whole modeling process. A Dirichlet--multinomial model gives the posterior of the class-label frequencies, the KL divergence measures the consistency between the two sets, and the minimum sample size $n$ under each splitting proportion is characterized. Under $m{\times}2$ BCV we derive the sampling distribution of the confusion matrix and the posteriors of the simple-average and vote-aggregated estimators of accuracy, precision, recall and $F_1$, proving vote aggregation superior; Bayesian tests cover model significance, two-model comparison, and feature and hyperparameter importance; the final model is built by incremental vote aggregation.
On English semantic role labeling (SRL) with FrameNet 1.7, and in reproducibility experiments on English NER and Chinese chunking, selection under $m{\times}2$ BCV is more reproducible and the final model performs better than under the conventional 8:2 split; the vote-aggregated model attains $F_1=0.7579$ on the FrameNet 1.7 open test set, above the $0.7473$ of the baseline AGED model. The framework applies equally to fine-tuning and hyperparameter tuning of pre-trained large models on small annotated corpora.

---


### 200. [SAGE: A Few-Shot Adaptive Model for Semantic-Geometric Scene Understanding](https://arxiv.org/abs/2612.30745)

**<font color=#1a73e8>作者：</font>** Arda Eren Dogru, Gabriele Rosi, Fabio Cermelli 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autonomous robots require real-time, multi-task scene understanding from raw sensor data, yet existing models demand large annotated datasets and full retraining whenever the deployment environment changes. We introduce a new few-shot multi-task scene understanding setting in which a single model is adapted to a new environment from a handful of annotated images, and propose SAGE, a few-shot adaptive model designed for this setting. SAGE jointly predicts semantic segmentation, depth, and surface normals from a single RGB image through a shared query-based architecture with task-specific decoding heads and the segmentation head classifying queries against CLIP text embeddings of the target classes. The model is first pre-trained on Hypersim, a large-scale photorealistic synthetic dataset, to acquire a general semantic-geometric representation, and then adapted to a target environment efficiently via LoRA, updating only a small subset of weights while preserving the jointly learned representations. Experiments on NYU Depth v2, Cityscapes, DIODE, KITTI and VKITTI2 show that SAGE adapts across all three tasks with as few as 24 annotated images, matching or surpassing state-of-the-art methods trained with substantially more data.

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-288](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
