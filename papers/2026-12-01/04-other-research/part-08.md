# 📦 其他研究 | 2026年12月01日

> 本类共 **485** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**351-400**（第 8/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-450](./part-09.md) | [451-485](./part-10.md)

---

### 351. [Interference-Aware Frequency-Domain Fusion for Multi-Modal Saliency Detection](https://arxiv.org/abs/2611.37120)

**<font color=#1a73e8>作者：</font>** Haifa Zhang, Yijing Wang, Zhiqiang Zuo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> RGB-depth (RGB-D) and RGB-thermal (RGB-T) salient object detection (SOD) exploit complementary sensing, but degraded inputs can introduce unreliable structures and misleading responses into cross-modal fusion. We address this interference with Frequency-Domain Modality Reliability Routing (FMRR), a lightweight, architecture-preserving pre-fusion contribution-routing interface for existing bimodal SOD detectors. FMRR jointly observes normalized Fourier-amplitude statistics from both inputs and allocates two relative participation weights under a fixed budget. The weights scale the complete feature hierarchies, while sample-level modality dropout (MD) trains one shared detector for complete, RGB-only, and auxiliary-only inputs via the original SOD objective. Matched comparisons show that combining MD and FMRR improves complete-input prediction and single-modality fallback. Under identical MD training, FMRR comes within 0.010 $S_m$ of an availability-flag hard gate on missing inputs and improves over alternative mechanisms on nonzero and degraded inputs. Its weights track degradation severity and the per-sample advantage of independently trained single-modality detectors. Experiments cover three RGB-T and five RGB-D benchmarks using ConTriNet, LSNet, DFM-Net, and VST-T++. On ConTriNet, the complete-input RGB-D means are 0.901 $S_m$, 0.942 adaptive E-measure, 0.898 adaptive F-measure, and 0.037 MAE, with at most 249,458 additional parameters. These results show that regulating modality contributions before fusion improves prediction while suppressing interference from unreliable inputs.

---


### 352. [RumorGuard: An Invariant Rationale Guided Graph Contrastive Learning Approach for Robust Rumor Detection](https://arxiv.org/abs/2611.37126)

**<font color=#1a73e8>作者：</font>** Yongchao Xia, Caiyan Jia  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Graph contrastive learning (GCL) has achieved strong performance in rumor detection by leveraging graph augmentation. Existing view-generation strategies generally fall into two categories: random augmentation, which risks distorting critical semantic information, and knowledge-guided augmentation, which may introduce inductive biases that degrade model performance. To address these limitations, we propose RumorGuard, a rumor detection framework grounded in the principles of rationale sufficiency and independence. Specifically, RumorGuard employs a rationale-invariant generator to identify salient nodes within rumor propagation graphs and construct rationale-aware augmented views for contrastive learning. This design effectively produces high-quality positive and negative pairs, facilitating more discriminative representation learning. By focusing on informative nodes while filtering out structural and semantic noise, RumorGuard improves detection accuracy while enhancing interpretability. Extensive experiments on five public benchmark datasets demonstrate that RumorGuard consistently outperforms state-of-the-art baselines. Additionally, early detection experiments demonstrate RumorGuard's effectiveness as comments accumulate, while a qualitative case study illustrates how the learned node scores highlight informative replies.

---


### 353. [OmniCyRisk: Reliability-oriented Multi-Consequence Forecasting of Tropical Cyclone Impacts from Limited and Partially Observed Evidence](https://arxiv.org/abs/2611.37132)

**<font color=#1a73e8>作者：</font>** Yongchuan Yang, Naiyu Wang, Yongliang Shen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tropical cyclone impact records are scarce at the event level and fragmented across consequences and locations, yet each new report may contain information about impacts that remain unobserved. We developed OmniCyRisk to test whether such partial evidence can support coordinated forecasts of affected population, affected cropland, damaged buildings, and direct economic loss. The framework combines shared spatial features and consequence-adaptive heads with exposure-consistent county supervision, simulation-assisted initialization, and masked updating. In event-blocked tests of 20 cyclones and 90 counties in Zhejiang Province, China, OmniCyRisk achieved reliability comparable to architecture-matched single-task models (macro reliability 0.685 versus 0.675), although damaged-building performance declined. Its predictions more closely reproduced five of six observed cross-consequence rank relationships, with 59.4% lower mean pairwise correlation error as a descriptive measure. Simulation-assisted initialization improved 19 of 20 consequence-fold comparisons. Retrospective updates improved all four withheld consequences and yielded positive skill point estimates for all 11 non-reporting cities within Zhejiang; across years, pooled skill was positive but two of seven cyclones showed negative transfer. Scarcity is therefore also an evidence-organization problem: related reports can inform still-unreported impacts and places, provided updates are checked for negative transfer and retained performance. This creates a testable route toward multi-sector situational awareness, pending independent-region and prospective validation.

---


### 354. [Linearized Face Representations for Open-Set Identity Unlearning](https://arxiv.org/abs/2611.37152)

**<font color=#1a73e8>作者：</font>** Rouqaiah Al-Refai, Prashant Chandra, Aditya Naresh Patel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Machine unlearning aims to remove the influence of selected training data without the computational cost of retraining a model from scratch. It has emerged as an important way to address data removal requests and to fulfill data-protection regulations. This is particularly relevant to face recognition systems, where models are trained on large-scale identity datasets to learn highly discriminative, nonlinear face embeddings, making targeted modifications to identity information difficult. Previous work on machine unlearning has focused mainly on unrealistic closed-set settings with small-scale datasets and architectures, leaving identity-level unlearning in real-world open-set face recognition underexplored. In this work, we introduce a linearizer framework that maps face embeddings into a transformed representation space in which a learnable linear transformation enables a direct modification of identity information. Building on this framework, we develop two closed-form unlearning strategies, Identity Singular Subspace Suppression (IS$^3$) and Regularized Identity Suppression (RIS). IS$^3$ identifies the dominant directions that encode a forgotten identity in the linearized representation space and suppresses them, so that the subject's representations collapse toward the subspace shared by all identities. RIS instead redirects forgotten representations toward a predefined target while preserving the original transformation of retained representations. Both strategies are computed in closed form and handle individual as well as simultaneous multi-identity removal requests. We evaluate the linearizer and unlearning pipeline in extensive experiments across multiple face recognition architectures, training objectives, and testing datasets.

---


### 355. [PhasorPT: Continuous Geometry for Convolution-Free Point Transformers](https://arxiv.org/abs/2611.37160)

**<font color=#1a73e8>作者：</font>** Christian Schott, Bernd Lüdemann-Ravit  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most state-of-the-art 3D point cloud backbones are hybrids that combine attention with sparse convolutions. While the convolutions supply local geometry, they add architectural complexity, hinder deployment, and tie the network to a discrete voxel grid. Convolution-free point transformers avoid these costs, yet they still trail the hybrids when trained on a single dataset with matched supervision. Dropping the convolutions frees the network from the voxel grid, but we hypothesize that current convolution-free backbones do not fully exploit the continuous point geometry. Pooling the points onto voxels discards their sub-voxel positions, and in attention, positions only influence where a query attends, while the values it aggregates carry no information about where they come from. We address both with operators built on phasors of the continuous point coordinates. Phasor pooling embeds each token from the exact positions of its points, and phasor attention makes the values geometry-aware while staying compatible with efficient attention kernels. Building on both, PhasorPT is a convolution-free point transformer that operates on continuous coordinates throughout. It matches or exceeds the hybrid PTv3 on multiple indoor and outdoor datasets with half its parameters and without a single convolution. With additional supervision from a convolutional teacher trained on the same data, it surpasses all baselines on ScanNet, ScanNet200, and SemanticKITTI.

---


### 356. [CoPlay: Learning When to Speak and What to Say as Game Companions](https://arxiv.org/abs/2611.37162)

**<font color=#1a73e8>作者：</font>** Chenkai Pan, Xinglong Xu, Yuxia Zhu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A game companion watches the player's screen and must decide both what to say and whether to speak at all. A warning about an incoming threat is useful only while the player can still act on it, and for most of a session silence is the right response. Question-driven video benchmarks score answers to questions that accompany a clip or a stream. They evaluate the answer rather than the decision to intervene, and a posed question marks when a reply is expected. We formulate game companionship as two complementary modes, reactive answering and proactive intervention, and build CoPlayBench: 818 first-person videos from nine games with 5,153 event-level annotations of speaking windows, success criteria and reference replies, plus a disjoint 1,635-video Train split. Evaluation covers grounded advice, situated support, response timeliness and intervention judgment in both modes. CoPlayer, trained with shared supervised fine-tuning and separate track-specific reinforcement learning, gives correct advice with fitting support on 34.3% of advice questions, against 14.5% for the best of eight frontier models. Its unprompted lines also land inside annotated speaking windows more often than a frequency-matched random speaker. GitHub link: this https URL.

---


### 357. ["Not Used Elsewhere" Is Not "Unused" in a Lean Formalization of the Riemann Hypothesis: Reverse Lookup Against the Compiled Index, Based on Eduinformatics](https://arxiv.org/abs/2611.37167)

**<font color=#1a73e8>作者：</font>** Kunihiko Takamatsu, Katsuhiko Murakami, Sayaka Matsumoto 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> On 20 November 2026 a Lean 4 proof of the Riemann Hypothesis of about 175,000 files was released, and some 200 volunteers began to consolidate and prune it. Deciding that a declaration is unused, and can be deleted, is a reverse lookup: it is only as reliable as the forward links it is built from. From the compiled files of the consolidated branch (commit e497a66) we built a forward and reverse index of all declarations, covering 47,780 of 47,885 modules. Of the 454,574 declarations that no other file uses, 96.5% are used inside their own file, so "not used elsewhere" badly overstates "unused"; a deletion based on it broke the build and had to be partly reverted. Restoring the pre-consolidation partition of 174,793 files while holding the use relation fixed leaves this share unchanged (96.7% on the mapped declarations), so the false zeros are not an artifact of the consolidation: helper declarations already sat in the files of their users. We then asked how much a capture-recapture estimate built from source text alone can say about use. When the compiled index serves both as one capture and as the ground truth, the ratio of the Lincoln-Petersen estimate to the truth equals the reciprocal of the text matcher's precision by construction; we make this identity explicit, and report what the comparison still shows: how low the precision of plausible text matchers is, how recall differs between same-file and cross-file uses, and which uses text cannot see at all. We give a procedure for safe deletion based on the compiled index.

---


### 358. [AdaSeg: Image-Adaptive Configuration for Open-Vocabulary Remote Sensing Semantic Segmentation](https://arxiv.org/abs/2611.37175)

**<font color=#1a73e8>作者：</font>** Shijun Meng, Shiwei Zhang, Yuhang He 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary remote sensing semantic segmentation(OVRSSS) supports diverse Earth observation applications by accommodating flexible semantic vocabularies. Recent approaches introduce inference-time operators (e.g., text expansion and rotation) for semantic recognition and spa?tial localization. However, their dataset-level gains can conceal regressions on individual images, while nonad?ditive operator interactions further complicate configura?tion selection. To address this issue, we initially construct FLAIR-Operator, a dataset that links image evidence and starting configurations to measured operator responses and source-supported sampling distributions. Then, we propose AdaSeg, which uses this dataset to train a vision-language policy for image-adaptive configuration selection through supervised fine-tuning followed by reinforcement learning. Conditioned on image content and prediction feedback, the policy generates an operator configuration that a frozen segmenter executes to produce the final prediction. Experiments on eight remote sensing benchmarks show that AdaSeg achieves an average mIoU of 59.9%, surpassing the previous best OVRSSS method by 6.5 percentage points. Our code and FLAIR-Operator dataset will be released.

---


### 359. [Zero-Shot versus Fine-Tuned Transformers for Sentence-Level Media Bias Detection](https://arxiv.org/abs/2611.37181)

**<font color=#1a73e8>作者：</font>** Walid fahs, Omran Berjawi, Rida Khatoun  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Detecting bias in news text remains challenging because biased language is often subtle. We compare five transformer models (BERT, DistilBERT, RoBERTa, DeBERTa-v3, and BART) for sentence-level media bias classification on the expert-annotated BABE corpus, evaluating NLI-based zero-shot inference for four of them and parameter-efficient (QLoRA) fine-tuning for four. Three of the four zero-shot models perform at or near chance, and fine-tuning outperforms zero-shot inference by 22 to 28 percentage points for every architecture evaluated in both settings. Among fine-tuned models, ranking does not follow model size: RoBERTa-base performs best (macro-F1 0.85), DistilBERT matches BERT, and DeBERTa-v3-large ranks last, and the same order holds on a second corpus. Fine-tuned RoBERTa's score lies in the range reported for approaches that rely on domain-adaptive or multi-task pre-training. When tested on BASIL without adaptation, BABE-trained models lose 15 to 21 percentage points. Because the two corpora differ in domain, in annotation granularity, and in whether informational bias is labelled, this drop should not be read as a measure of domain shift alone. These results indicate that NLI-based zero-shot classification, with the single hypothesis template tested, is not a viable substitute for supervised training on this task, and that scores on BABE are a poor guide to performance under other definitions of media bias.

---


### 360. [Zero to Hero: 6DoF Pose Estimation Through Cross-Domain Hard Ensemble Distillation](https://arxiv.org/abs/2611.37182)

**<font color=#1a73e8>作者：</font>** Naser Al-Obeidat, Ali Rafiaei, Michael Greenspan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Supervised 6DoF object pose estimators provide fast inference but require pose annotations or face a synthetic-to-real domain gap. Zero-shot models can estimate poses for unseen objects without object-specific training, but their inference cost limits deployment. We introduce Zero to Hero (Z2H), a cross-domain hard ensemble distillation framework that uses zero-shot and simulation-trained teachers to label real RGB-D images without real pose annotations. Candidate poses are refined against observed depth, filtered by a pretrained binary verifier, and selected by minimum Chamfer distance. An RGB student is then trained on the resulting silver pseudo-labels together with labeled synthetic images, without modifying its architecture or inference procedure. Across the seven core BOP datasets, ZebraPose improves from 72.0 to 75.4 AR without test-scene images and to 77.7 AR when adaptation also uses unlabeled non-target frames from test scenes. In the latter setting, SurfEmb and GDRNPP reach 70.6 and 74.3 AR, exceeding their listed real-ground-truth-supervised counterparts by 3.3 and 1.5 AR points. Under the Self6D++ protocol on LM-O, Z2H reaches 70.4 ADD(-S). Ablations show that refinement and verification make pseudo-labels more effective, while a matched-image comparison finds that the advantage over ground-truth supervision depends on the dataset. Z2H retains RGB-only student inference; depth and teachers are used only to generate training labels. We release both the BOP silver dataset and the Z2H source code to the public domain upon publication of this work.

---


### 361. [Clustering-Free End-to-End Spoof Diarization with Encoder-Decoder Attractors](https://arxiv.org/abs/2611.37187)

**<font color=#1a73e8>作者：</font>** Bongsu Jung, Donghee Kim, Wooil Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spoof diarization aims to jointly localize spoofed regions and determine which spoofing method generated each segment within a partially spoofed utterance. Existing approaches are modular pipelines that separate localization and clustering. This separation causes a training-inference mismatch, and the clustering uses the true number of spoofing classes at inference. We propose E2E-SD, to our knowledge the first clustering-free end-to-end framework for spoof diarization, which reformulates the task as variable-cardinality temporal set prediction. E2E-SD jointly learns localization and class assignment using encoder-decoder attractors with Hungarian-matched training, eliminating the need for post-hoc clustering and oracle class counts. Our framework dynamically generates class-specific attractors through an LSTM decoder and estimates the number of active spoofing classes via attractor existence probabilities. On the PartialSpoof benchmark, E2E-SD achieves a spoof Jaccard error rate ($JER_{spoof}$) of $16.01 \pm 0.95\%$ over three runs without oracle class counts. This is 34.3% lower than the previous best result (24.38%), and the number of classes is estimated with 88.4% accuracy. The largest gain is observed on unknown attacks, where $JER_{spoof}$ drops from 36.78% to 22.33% (39.3% relative improvement), suggesting that end-to-end optimization with dynamic attractors enables more attack-agnostic generalization than modular clustering pipelines. Code available at: this https URL

---


### 362. [Learning Sufficient Extensions of Linear Causal Abstractions](https://arxiv.org/abs/2611.37190)

**<font color=#1a73e8>作者：</font>** Riccardo Massidda, Davide Bacciu, Sara Magliacane  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Causal abstraction summarizes complex low-level causal models into smaller and more interpretable abstract models. Learning abstractions from data usually requires substantial abstract-level knowledge, such as the abstract graph, high-level or interventional samples, or a complete map from low-level to abstract variables. We instead consider abstracting linear Additive Noise Models without high-level data, where only the low-level causal graph and a subset of the abstract variables are known. Since a consistent abstract model might not be causally sufficient even when the low-level model is, we introduce the class of minimal sufficient extensions (MiSE) of the initial abstract variables, which guarantee causal sufficiency without redundant variables. We then propose the Relevant Sufficiency Extender (RSE) algorithm, which provably enumerates exactly the MiSE. Its data-driven variant, dataRSE, uses low-level samples and the abstraction function of the initial variables to recover an extension with a consistent abstract model and the abstraction function of the new variables. We prove that at most one extension satisfies a non-collinearity condition on the abstract coefficients, and that dataRSE recovers it under exact regression. On synthetic abstractions satisfying this condition, dataRSE recovers the missing abstract variables and the abstraction function from finite samples, supporting abstract causal effect estimation.

---


### 363. [Quantifying and Bridging the Spoken--Written Vocabulary Gap in Japanese TTS with Large-Scale Ruby-Guided Speech Synthesis](https://arxiv.org/abs/2611.37197)

**<font color=#1a73e8>作者：</font>** Hikaru Asano, Yotaro Kubo, So Kuroki  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Text-to-speech (TTS) models learn pronunciation from transcribed speech but must read written text, whose vocabulary is often rare in speech. This gap is especially severe in Japanese, where many written kanji words are rarely spoken and hard to read from their characters. We quantify this gap and bridge it with large-scale synthetic speech. Comparing 247k hours of podcast transcripts with written text, we find nearly twice as many distinct kanji words in writing at equal size, and 9.4% of written sentences with kanji contain a word seen fewer than ten times in podcasts. Our pilot experiment shows that difficult readings require hundreds of exposures per word. We therefore build the HardToRead (HTR) Dataset: 139k hours (59M verified utterances) covering 126k speech-rare, writing-frequent word-reading pairs misread by the base model, synthesized by a ruby-guided teacher given each reading. On SpeechFreq-Yomi, our 15,150-sentence pronunciation benchmark stratified by transcript frequency, adding the HTR Dataset to podcast fine-tuning raises plain-text TTS accuracy on targeted sentences from 52.9% to 92.3% and matches the ruby-guided teacher on words absent from the transcripts.

---


### 364. [EduGraph: A Data Infrastructure Connecting Curriculum Knowledge and Learner Evidence for Teaching Agents](https://arxiv.org/abs/2611.37200)

**<font color=#1a73e8>作者：</font>** Hexuan Jin, Xinglong Xu, Yuxia Zhu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Teaching agents need to connect curriculum expectations with evidence of individual learning. However, curriculum standards, textbook catalogs, and learner observations are organized around different knowledge units, making their relationships difficult to establish and maintain. We present EduGraph, a data infrastructure that uses curriculum standards as the central anchor to construct a shared and versioned concept space, onto which 527 textbook volumes from 18 publishers and editions are mapped as publisher-specific views. The knowledge space spans the K-12 education system, covering 5,269 teachable concepts from primary, junior, and senior education across ten subjects. It further organizes 4,882 prerequisite relations among concepts to represent structured learning paths across educational stages. Building on this unified foundation, EduGraph grounds each learning observation in two distinct roles: the concept targeted by the question and, when the evidence supports one, the learner issue it exposes. These groundings are recorded as append-only evidence and projected into a replayable learner state. An agent-facing interface exposes curriculum knowledge and learner state to teaching agents. Through resource audits, grounding evaluations, and teaching-decision assessments, we demonstrate how EduGraph provides a reusable data foundation that agents can directly consume or integrate with existing memory.

---


### 365. [Stochastic Gradient Descent Dynamics in Neural Networks with Exponential Spline Activations](https://arxiv.org/abs/2611.37201)

**<font color=#1a73e8>作者：</font>** Richard Oliveira, Stefano Savazzi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the dynamics of Stochastic Gradient Descent (SGD) in neural networks with $m^{\text{th}}-$order exponentially $\lambda-$damped polynomial ridge spline activations, referred to as Decaying Exponential (DE) networks, which generalize the Rectified Linear Unit (ReLU) as $\lambda \to 0$ for $m=2$. We show that the decay parameter $\lambda$ induces a form of implicit regularization, biasing the SGD trajectory on the loss landscape. Unlike ReLU networks, DE networks do not necessarily train at the Edge of Stochastic Stability (EoSS): $\lambda$ changes the loss geometry, and determines whether training approaches, crosses, or stabilizes near the stability boundary. When $\lambda$ is small, DE Single-Neuron Scalar Networks (SNSNs) behave as first-order damped ReLU networks, and establish conditions on $\lambda$, under which, their associated Lyapunov functionals have a smaller contraction factor, when compared to ReLU networks with weight decay. We further conjecture, with empirical support, that switching $\lambda$ outside an admissible interval induces larger loss spikes than switching within it. Finally, in function recovery, the decay $\lambda$ in DE SNSNs, is linked to the oscillation frequency of the function being recovered. Experiments on scalar, and fully-connected deep networks, using MNIST for denoising, and CIFAR-10 for classification, verify our proposed theory.

---


### 366. [Continual Test-Time learning in Supply Chain](https://arxiv.org/abs/2611.37206)

**<font color=#1a73e8>作者：</font>** Guangya Hao, Ge Zheng, Mike Shemko 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine learning models in supply chain operations are often deployed under changing business conditions, where relationships learned from historical data may become unreliable and outcome labels are not immediately available. How deployed models can continuously adapt without external labels remains underexplored in supply chain AI research. This study investigates supply chain challenges that can be addressed through continual test-time learning and proposes a new adaptation method for evolving supply chain data environments. Evaluated on material delivery-delay prediction across four heterogeneous domains, the approach substantially improves performance after domain changes, demonstrating the potential of continual adaptation for maintaining model reliability under evolving supply chain conditions.

---


### 367. [RiverFormer: Attention Based Operational Streamflow Forecasting](https://arxiv.org/abs/2611.37214)

**<font color=#1a73e8>作者：</font>** Atahan Ozer, Lennart Papp, Noelia Otero 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Operational streamflow forecasting requires models to translate historical meteorological conditions and future weather forecasts into discharge predictions. An important distinction from conventional time-series forecasting is that observed discharge is unavailable as an initial condition at inference time. Models must instead infer the evolving catchment state from historical meteorological forcings and static attributes by learning rainfall--runoff dynamics rather than extrapolating the observed target series. We introduce RiverFormer, an end-to-end, fully parallel Transformer architecture for this task. RiverFormer uses temporal patch tokenization to encode 365 days of historical meteorological forcings and conditions on seven days of numerical weather forecasts. It predicts the initial and complete seven-day discharge trajectory in a single forward pass, without recurrent state updates or autoregressive feedback between forecast leads. We train RiverFormer using a global set of gauges and compare it against published global operational baselines. RiverFormer matches or outperforms the recurrent baselines across forecast leads and geographic regions, demonstrating that fully parallel attention is a practical alternative for large-scale operational forecasting. By reducing temporal sequence length through patching and eliminating sequential decoding, RiverFormer provides a scalable foundation for future spatially distributed models operating directly on full meteorological grids.

---


### 368. [CH-Cache: Horizon-Aware Chebyshev-Hermite Feature Fusion for Training-Free Diffusion Acceleration](https://arxiv.org/abs/2611.37217)

**<font color=#1a73e8>作者：</font>** Hongzhe Wu, Junxiang Qiu, Shuo Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion Transformers (DiTs) achieve high-quality image generation but incur substantial computational costs due to repeated network evaluations. Feature caching reduces this cost by reusing or forecasting intermediate features across denoising steps. However, existing forecasting methods often rely on individual predictors or fixed approximation strategies, overlooking the varying reliability of different forecasters across prediction horizons and denoising stages. Even methods employing multiple forecasters, such as RACER, primarily exploit their disagreement to regulate trust in a base prediction and trigger cache refreshes, rather than combining their complementary predictions. To address these limitations, we propose Chebyshev-Hermite Cache (CH-Cache), a training-free framework with three key components: (1) Dual-basis feature forecasting, which combines Chebyshev and Hermite predictors to exploit their complementary approximation capabilities; (2) Horizon-aware adaptive fusion, which leverages relative prediction errors observed at existing Full steps to update fusion weights across nearby prediction horizons, enabling online reliability adaptation without additional network evaluations; and (3) Disagreement-guided budgeted refresh, which uses intermediate-layer predictor disagreement to guide adaptive cache refreshing, together with a refresh-and-repay mechanism that preserves the prescribed computation budget. Experiments on FLUX.1-dev and Stable Diffusion 3.5-Large across five computation budgets demonstrate the effectiveness of our framework. On FLUX.1-dev, our method improves PSNR by 0.57 dB (2.6\%) over RACER at NFE$=10$. On SD3.5-Large, it achieves average PSNR gains of 6.29 dB (63.8\%) and 5.85 dB (56.8\%) over TaylorSeer and HiCache, respectively.

---


### 369. [Prompt-Guided Primitive Alignment for Compositional Temporal Grounding](https://arxiv.org/abs/2611.37220)

**<font color=#1a73e8>作者：</font>** Jianhua Yang, Keji He, Junhui Yin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Compositional Temporal Grounding (CTG) aims to localize specific moments in untrimmed videos based on sentence queries containing novel compositions of known concepts, posing a significant challenge for robust vision-and-language understanding. Existing methods often exhibit coarse alignment between textual primitives and target moments and lack rich cross-modal interactions between video and language features. To overcome these limitations, we propose a Prompt-guided Primitive Alignment (PPA) framework for CTG. PPA incorporates a Bidirectional Masked Feature Modeling (BMFM) strategy that enhances cross-modal interactions by jointly reconstructing masked video tokens from textual cues and masked word tokens from visual cues via a co-attention mechanism. Furthermore, a Primitive Prompt Feature Modulation (PPFM) module is introduced to explicitly align textual primitives with target video regions through learnable Gaussian weighting, thereby improving primitive-to-moment correspondence and compositional generalization. Extensive experiments on Charades-CG and ActivityNet-CG benchmarks demonstrate that PPA achieves state-of-the-art performance with strong generalization capability to novel compositions and unseen words.

---


### 370. [KROMA: Knowledge-Retaining Online Multimodal Adaptation for 3D Object Detection in Changing Driving Conditions](https://arxiv.org/abs/2611.37227)

**<font color=#1a73e8>作者：</font>** Ye Tian, Md Mizanur Rahaman Nayan, Quanling Zhao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autonomous driving requires reliable multimodal 3D object detection under changing environmental conditions. Although online adaptation enables detectors to learn from incoming observations, existing methods struggle to identify and reuse relevant historical knowledge while preserving previously acquired capabilities and retaining useful adaptations. We propose KROMA, a supervised online adaptation framework integrating context-aware knowledge reuse with knowledge-preserving learning. KROMA organizes detector states according to compositional semantic attributes, enabling relevant historical knowledge to be retrieved and reused as conditions evolve. It reactivates retained states for recurring contexts, while selecting suitable historical states for new contexts based on current detection performance. Context-specific residual adaptation and knowledge-preserving mechanisms mitigate knowledge interference, while selective state retention preserves useful updates for future reuse. Extensive experiments demonstrate that KROMA achieves $AP_{3D}^{0.3}$ of 73.55%, outperforming the strongest baselines by 7.7 percentage points, while achieving a favorable accuracy-efficiency trade-off. Further analysis demonstrates its advantages under challenging driving conditions, including heavy snow, foggy mountain roads, and nighttime driving. Our code will be made publicly available.

---


### 371. [Film Look Transfer](https://arxiv.org/abs/2611.37237)

**<font color=#1a73e8>作者：</font>** Feifan Song, Mengyu Ma, Yuntian Bo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A film's look is authored in the grading suite, where a colourist times every shot to a consistent visual signature, i.e., palette, tonality and texture. Matching new footage to that look remains a largely manual, time-consuming process. We study the still-image form of this step, which we term film look transfer (FLT): given a reel, a set of reference frames sampled from one film, transfer the film's shared look to a target frame while preserving its content and composition. Existing approaches, from colour transfer to single- and multi-reference diffusion and instruction-based editing, fall short in this task: none reads the look from a reel, carries it beyond colour and keeps the content intact at a practical per-shot cost. We introduce AnswerPrint, a training-free method built on a frozen diffusion model that follows the colourist's two-pass workflow: a primary grade transfers the global look, and a secondary pass reinstates the content's own attention inside a sparse structural matte, so that fine detail survives the grade. To evaluate FLT, we build Reel-30, a benchmark of thirty films in eight categories with metrics for film identity and local structure. On Reel-30, AnswerPrint achieves the best trade-off, and human studies with trained colourists and a video diagnostic show its practical value as an assistive tool for film post-production.

---


### 372. [Evolutionary Adversarial Dataset Generation Uncovers Issues in XGBoost](https://arxiv.org/abs/2611.37240)

**<font color=#1a73e8>作者：</font>** Omar Lopez-Rincon, Anna V. Kononova, Alberto Tonda  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine Learning (ML) algorithms have been widely successful, but the complexity of trained models makes their behavior hard to analyze and predict, and their weaknesses difficult to uncover. Adversarial ML addresses this challenge by generating single samples that a victim algorithm mispredicts, while keeping such adversarial samples as close as possible to the original training data. While useful for detecting failure points, this approach cannot provide information on general algorithmic behavior. We propose a novel approach to adversarial dataset generation for tabular regression, aiming to minimize the performance of a victim algorithm while keeping the explicit function encoded in the dataset learnable by a reference algorithm. Such a function can then be studied to uncover hidden weaknesses of the algorithm. A Genetic Programming framework generates candidate functions, which are then sampled. Victim and reference algorithms are applied on the resulting datasets in a $k$-fold cross-validation, with the objective of lowering the \emph{best} performance of the victim over the folds while keeping the reference's \emph{worst} performance as high as possible. A first experiment on a trivial benchmark, with Linear Regression as the victim and Quadratic Regression as the reference, returns non-linear expressions, as expected. A second experiment with two state-of-the-art algorithms, XGBoost as the victim and Support Vector Machines as the reference, identifies a function on which XGBoost's performance suffers considerably. Analyzing the function, we uncover undocumented undesirable behavior in XGBoost's library, used by practitioners worldwide, showing the practical relevance of the proposed approach.

---


### 373. [Agent-OBJ: Prompt-Driven 3D Adversaries for Multi-modal Perception](https://arxiv.org/abs/2611.37251)

**<font color=#1a73e8>作者：</font>** Bing Li, Sean Du, Xuhong Ren 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern autonomous driving systems increasingly rely on tightly coupled Camera-LiDAR fusion pipelines to achieve robust scene understanding. While this multi-modal redundancy is designed to counter independent single-sensor failures, it implicitly assumes that physical objects cannot simultaneously deceive both modalities. In this paper, we expose the vulnerability of this assumption by proposing Agent-OBJ, a generative framework that synthesizes physically plausible 3D adversaries via a prompt-driven agent. Unlike prior works that mainly focus on sensor-specific perturbations, our pipeline instantiates a physically plausible 3D adversary by generating a canonical pedestrian geometry from a base prompt and then modulating its shape via an additional semantic prompt, while controlling appearance with a pretrained multi-view personalization model conditioned on multi-view images and a style prompt to produce view-consistent appearance. To simultaneously compromise both 2D monocular and 3D fusion detectors, the agent dynamically optimizes the generated adversary using confidence-score feedback from both detectors. Meanwhile, to ensure stealthiness, we regularize the generated 3D point cloud by enforcing similarity to a pedestrian feature bank, aligning it with the distribution of natural objects and making it visually and geometrically indistinguishable from benign instances. Furthermore, we incorporate a multi-view consistency constraint during optimization to promote cross-view robustness, ensuring the adversary remains effective under diverse viewpoints in real-world driving scenes. Extensive experiments on nuScenes demonstrate high attack success rates against both monocular and fusion detectors while preserving strong perceptual plausibility.

---


### 374. [Interface-Conditioned Message Passing for Polymer Property Prediction](https://arxiv.org/abs/2611.37252)

**<font color=#1a73e8>作者：</font>** Varun Ajith, Rocío Mercado  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate polymer property prediction requires representations that capture both the chemical environments of constituent monomers and the connectivity of polymer chains. Although graph neural networks have been adapted to model stochastic polymer connectivity, incorporating higher-level chemical context while retaining the underlying graph topology remains an important challenge. Here, we introduce an interface-conditioned extension of the weighted directed message passing neural network that enriches atom representations at polymerization interfaces through message regeneration, incorporating contextual information from recurring chemical motifs. We refer to our approach as IC-wD-MPNN and evaluate it on electron affinity (EA) and ionization potential (IP) prediction using the VIPEA dataset, and on glass-transition temperature (Tg) prediction using the PolyMetriX dataset. On VIPEA, the proposed formulation reduces mean RMSE by 36.3% for EA and 40.7% for IP relative to the baseline wD-MPNN on a comparable parameter budget. In contrast, no overall improvement is observed for Tg prediction. Ablation studies show that regenerating interface messages using contextualized atom embeddings already provides substantial gains, while incorporating motif information into these embeddings yields a further improvement. A random-message regeneration control further indicates that these gains depend on selecting messages originating from polymerization interfaces, rather than simply regenerating an equivalent number of messages. These results highlight the potential of localized interface conditioning to enrich polymer representations and improve the prediction of electronic properties.

---


### 375. [Measuring Word-Order Flexibility Without Syntactic Annotations](https://arxiv.org/abs/2611.37256)

**<font color=#1a73e8>作者：</font>** Wessel Poelman, Kushal Tatariya, Jonas Mayer Martins 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Languages exhibit different levels of flexibility regarding word order. Metrics that use syntactic annotations to measure this flexibility are limited in their applicability. We propose word-pair asymmetry, a corpus-driven metric that does not require annotations. We validate this metric against existing annotation- and typology-based metrics, finding that it (1) correlates significantly with both, and (2) correlates more strongly than an annotation-free metric inspired by previous shuffling-based approaches. We also investigate how word-pair asymmetry behaves across data sizes, domains, and parameters, showing that reliable estimates can be obtained with as few as a thousand sentences.

---


### 376. [FCEdit: Frequency-Calibrated Endpoint Correction for Source-Consistent Inversion-Free Flow Editing](https://arxiv.org/abs/2611.37258)

**<font color=#1a73e8>作者：</font>** Soyun Lee, Chaewon Park, Sehwa Lee 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Inversion-free text-guided image editing with pretrained rectified-flow models modifies real images without costly inversion or image-specific optimization. However, errors accumulated along the sampling trajectory cause preserved content to drift from the original image. Existing remedies mitigate this drift with a constant or time-scheduled scalar correction, treating every frequency component as equally reliable, which locks editing into a rigid trade-off between source fidelity and editability. We propose FCEdit, an inversion-free editing framework that calibrates this endpoint correction across time and frequency. A closed-form Wiener gain, built from a spectral prior on the latent and an uncertainty model of the learned flow, determines how far each frequency component of the correction should be trusted. This gain recovers prior scalar schedules as frequency-flat special cases. An energy-guided soft decomposition further allocates editing and correction signals without external masks or extra network evaluations. On PIE-Bench, FCEdit substantially improves source consistency while maintaining competitive editability, reducing background LPIPS by 12% relative to the strongest baseline. It is also the most preferred method in a human study.

---


### 377. [GTR-Mesh: Geometry-Texture-Ready Mesh Reconstruction from Multiview Images](https://arxiv.org/abs/2611.37259)

**<font color=#1a73e8>作者：</font>** David Berger, Simon Niedermayr, Rüdiger Westermann  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present GTR-Mesh, a fully differentiable pipeline that directly reconstructs watertight, adaptive, textured triangle meshes of unbounded scenes from multiview images. We tetrahedralize a point-based SDF representation and employ multiple implicit surfaces to induce non-local gradient flow for shape and appearance optimization. Surfaces are rendered with a novel differentiable triangle rasterizer with analytic anti-aliasing and progressively collapsed into a single opaque, watertight surface free of self-intersections. Gradient-driven refinement of the point cloud adds geometry only where the scene demands it. Appearance is modeled by a volumetric multi-resolution hash grid, which decouples view-independent color details from geometric resolution. After optimization, the hash grid is baked into a 2D texture atlas, yielding textured meshes in a shared-vertex representation. GTR-Mesh represents scenes with up to 3.7$\times$ fewer vertices than other watertight mesh reconstruction methods while achieving higher quality and rendering speed in novel view synthesis.

---


### 378. [VimRobo: Empowering Spatio-Temporal Reasoning over Long-Horizon Embodied Experience via In-Context Scene Relation Reconstruction](https://arxiv.org/abs/2611.37268)

**<font color=#1a73e8>作者：</font>** Qiuchen Wang, Shunyu Liu, Junjie Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reasoning over long-horizon embodied experience requires models to understand how visual evidence relates to motion, location, and time. However, existing methods reconstruct scenes or build explicit scene graphs offline, providing limited flexibility for organizing task-relevant evidence across instances within the model's context. We introduce VimRobo for online, in-context reconstruction of task-relevant scene relations. Our pilot study examines how memory representations and retrieval perspectives influence evidence localization and end-to-end accuracy. Building on these findings, we propose visual and motion memory from embodied experience and design multi-perspective memory retrieval to distinguish semantically similar observations using spatial or temporal task anchors. We further introduce in-context scene relation reconstruction, using task-specific skills to organize and visually verify retrieved evidence within this memory, shaping the agent's context for reasoning about scene relations. For training and evaluation, we develop a Q&A synthesis pipeline and construct RoboMemBench to assess cross-instance reasoning. Experiments on various embodied memory benchmarks demonstrate gains over baselines in descriptive, spatial, and temporal reasoning. Our code is available at this https URL.

---


### 379. [Multimodal Spatio-Temporal Summarization of Localized Image Sequences](https://arxiv.org/abs/2611.37277)

**<font color=#1a73e8>作者：</font>** Nicolas Schuler, Janik Kurtz, Félicia Teferle 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Summarization and highlight detection are essential for processing the expanding volume of multimodal data in robotics and autonomous navigation. While recent methods rely on pre-trained embeddings and transformer architectures via end-to-end learning or fixed heuristics, these can be difficult to adapt to domain-specific requirements or user-specific selection preferences. This paper introduces a modular framework that integrates visual and textual embeddings with temporal and geospatial metadata through individual scoring functions, enabling customizable keyframe extraction and visual summarization of localized recordings. We evaluate the proposed approach on a custom dataset comprising a single trajectory and show that different weight configurations yield different frame selections, illustrating how the proposed subscores influence characteristics of the generated visual summary within this experimental setting. A perturbation-based sensitivity analysis further characterizes the response of the frame selection process to changes in individual weights and reveals broadly consistent sensitivity patterns across the examined perturbation magnitudes. Code, example videos and images, anonymized example data, evaluation metrics, and experimental results are available at this https URL

---


### 380. [EEG-Based Biometric verification in Epilepsy: A Baseline Evaluation Across Multiple Stimulus Conditions](https://arxiv.org/abs/2611.37304)

**<font color=#1a73e8>作者：</font>** Krishna Patel, Narayan Vetrekar, Marissa L. de Ataide 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Electroencephalography (EEG)-based biometrics provide a promising approach for identity verification, but the influence of epilepsy on verification performance remains insufficiently investigated. This study systematically evaluates EEG-based biometric verification in healthy participants and participants with epilepsy using a balanced database comprising 60 participants (30 healthy and 30 with epilepsy), yielding 207,360 channel-wise, non-overlapping 10-s EEG segments. Thirty-two-channel interictal EEG was recorded across diverse stimulation conditions. To examine whether epilepsy-related spectral variations influence EEG-based verification, log-absolute power features were extracted from five canonical frequency bands and evaluated using two conventional machine-learning and two deep-learning methods. A progressive evaluation framework introduced increasing mismatch between the enrolment and probe data across stimulus conditions and data-collection protocols (DCP). Performance was evaluated using EER and GMR at FMRs of 0.01\% and 0.1\%, together with condition-level statistical comparisons and participant-cluster bootstrap inference. Across both cohorts, verification performance decreased as the mismatch between enrolment and probe conditions increased, while BiLSTM demonstrated the greatest overall robustness across all three experimental settings.

---


### 381. [Unmix Drift: Component-Wise Drift Representation for Online Time Series Forecasting under Delayed Feedback](https://arxiv.org/abs/2611.37305)

**<font color=#1a73e8>作者：</font>** Jierui Li, Zhuodong Liu, Weidong Tang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Online time series forecasting (OTSF) needs to adapt to concept drift under delayed feedback, where complete labels for an $H$-step forecast become available only after $H$ time steps. Existing proactive methods such as PROCEED reduce this adaptation lag by comparing global representations of the current input and the latest historical reference. However, early aggregation may obscure component-level current-historical discrepancies and limit the resulting adaptation signal. To this end, we propose Unmix Drift, a proactive adaptation framework with component-wise drift construction. It follows a decompose-compare-aggregate strategy that preserves component-level discrepancies until final aggregation, combining normalized component-wise residuals with salience derived from pre-normalization response changes to form a compact drift representation for lightweight parameter modulation. Because component decomposition depends on the learned representation while parameter generation consumes the resulting drift signal, jointly training all modules from the outset exposes downstream modules to continuously changing intermediate representations. We therefore adopt a stage-wise warm-up strategy that sequentially refines the projection, decomposition, and generation modules in dependency order, providing more stable inputs to downstream stages. Experiments across three forecasting backbones, five real-world datasets, and three forecasting horizons show that Unmix Drift achieves lower MSE than PROCEED in 44 of 45 configurations and ranks first or second in all configurations on both MSE and MAE, while maintaining comparable per-step latency and GPU memory. The code is available at this https URL.

---


### 382. [Entropy Is Invariant, Codelength Is Not: Representation and Conditional Factorization in Neural Lossless Image Compression](https://arxiv.org/abs/2611.37312)

**<font color=#1a73e8>作者：</font>** ZiGuang Li, Lang Zheng, Yan Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The coding efficiency of neural lossless image compression is determined not only by the architecture of the probability model, but also by the prediction problem induced by the representation and conditional factorization. We investigate how invertible representations can improve coding efficiency while preserving image information. Our analysis decomposes expected ideal residual codelength into conditional entropy and two excess terms arising from independent within-group prediction and imperfect model fitting. Guided by this perspective, we develop a base-guided progressive residual codec that combines integer-reversible color decorrelation with modular residuals relative to a transmitted low-resolution base. A deterministic block-raster plan organizes residual recovery into successive groups, exposing exact decoded values as context alongside multi-scale base features. Training directly targets the conditional distributions required by this recovery process, and the resulting codec reconstructs every RGB value exactly. On a controlled 256-image development set, color-residual coordinates reduce complete-file rate by 8.71% relative to direct RGB prediction under the same base, grouping, and training protocol. Evaluation on 226 original-resolution images shows lower complete-file rates than JPEG XL at effort 11 on DIV2K and both CLIC2020 subsets. These results connect information-preserving representation design and conditional organization to measurable reductions in actual coding cost.

---


### 383. [Hint-AUC: Deterministic Region-based Hint Generation for Line Art Colorization Evaluation](https://arxiv.org/abs/2611.37315)

**<font color=#1a73e8>作者：</font>** Koki Madono, Yuan Mingcheng, Edgar Simo-Serra  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Line art colorization is an important design application that has been extensively studied in recent years. Focusing on usability, most approaches have been developed for interactive use where colors are specified using user hints. However, collecting a large dataset of user hints for training is challenging. As a result, a variety of approaches have emerged for generating hints for both training and evaluation, such as color dots and scribbles. Furthermore, the lack of a common evaluation framework, differences in hint generation implementations, and limited code availability reduce reproducibility. For these reasons, highly stochastic neural network-based algorithms have made it challenging to fairly evaluate and compare different approaches. In this paper, we introduce a novel evaluation framework for line art colorization algorithms that leverages deterministic region-based hints inspired by human drawing behavior. Our framework enables in-depth, fair comparisons with existing colorization models. Moreover, the same generated hints can be incorporated into training a colorization model to significantly improve the quality of the colorization results, as shown in evaluations using both deterministically and randomly sampled hints. Our evaluation is consistent with the overall human-preference results, and training with the generated hints improves colorization quality.

---


### 384. [INFCLIP: Unified Data Valuation for CLIP Pretraining via Influence-Inspired Scoring](https://arxiv.org/abs/2611.37323)

**<font color=#1a73e8>作者：</font>** Nohyun Ki, Hye Won Chung  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Effective data valuation is essential for machine learning, especially for CLIP pretraining, where models are trained on massive and inherently noisy image-text datasets. Existing CLIP data selection methods often combine heuristic signals such as alignment, target similarity, and diversity, but lack a unified principle for estimating sample contribution. This can lead to inconsistent performance across data regimes and obscures how each sample contributes to downstream performance. In this work, we propose INFCLIP, a principled influence-inspired approach for data selection in CLIP pretraining. INFCLIP estimates the contribution of each training sample to a target task by leveraging feature representations and temperature-rescaled softmax distributions, enabling efficient computation without retraining or access to model internals. This formulation provides a unified view of alignment, informativeness, uniqueness, and target relevance within a single framework. Empirically, INFCLIP consistently outperforms existing data selection methods across a wide range of benchmarks, including zero-shot evaluation on ImageNet and distribution-shifted datasets. We also show that Self-INFCLIP enables efficient training-set analysis, including noise detection and memorization-aware data assessment, without additional retraining.

---


### 385. [MoVelo: World-Grounded Human Motion Recovery with Feedback from Conditional Velocity Field](https://arxiv.org/abs/2611.37331)

**<font color=#1a73e8>作者：</font>** Da Li, Xunshu Yang, Jiping Jin 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online human motion reconstruction aims to recover 3D body motion in a common world coordinate system from amonocular video stream, using only current and past this http URL and ambiguity between body and camera motionmake temporal coherence particularly challenging, as in-consistent frame-to-frame estimates can produce jitter andunreliable global trajectories. We introduce MoVelo, whichuses explicit motion feedback to refine latent human repre-sentations for current-frame mesh prediction. To encouragetemporal consistency while allowing corrections from newobservations, MoVelo explicitly links successive body statesthrough a conditional velocity field. Conditioned on tempo-ral tokens and previously reconstructed body states, this fieldrelates joint positions, velocities, and accelerations in a fixedworld reference through integration and differentiation. In-spired by physics-informed neural networks, we jointly super-vise these quantities and feed field-derived motion featuresback into the human representations before mesh this http URL on EMDB-2 and RICH demonstrate improve-ments in global motion accuracy and temporal consistency. Compared with Human3R, MoVelo reduces W-MPJPE from267.9 to 257.9 mm on EMDB-2 and from 184.9 to 170.7 mmon RICH. It also reduces world-coordinate jitter by 9.9% and14.5%, respectively, with lower foot sliding on both this http URL results highlight the value of explicit motion feedbackfor temporally coherent online human motion reconstructionin world coordinates. Our implementation is available onthe project page: https:// this http URL Movelo-page/.

---


### 386. [Reg4AD: Learning to Interpret Registration Discrepancies for Multi-Category 3D Anomaly Detection](https://arxiv.org/abs/2611.37333)

**<font color=#1a73e8>作者：</font>** Xuanming Cao, Hao Xu, Chengyu Tao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Registration-based 3D anomaly detection aligns test point clouds with normal references to identify anomalies. However, anomaly-induced structural differences can disrupt alignment, and post-registration discrepancies may reflect a combination of anomalies, normal shape variation, and alignment errors. This ambiguity limits the reliability of using geometric distances directly as anomaly scores. To address this problem, we propose Reg4AD, a unified framework that learns to interpret registration discrepancies for multi-category 3D anomaly detection. Reg4AD combines local residual context, which captures spatial patterns in geometric residuals, with multi-scale structural discrepancies derived from local descriptors. A context-structure fusion network integrates these cues to predict pointwise anomaly scores, which are then aggregated for object-level detection. Trained with synthetic anomalies generated from normal point clouds, Reg4AD uses one shared model across all categories within each dataset. On Real3D-AD, Reg4AD achieves mean object-level and point-level AUROC of 92.0% and 95.6%, respectively. On Anomaly-ShapeNet, it achieves 95.7% and 98.2% across 40 categories. Reg4AD achieves state-of-the-art performance on both benchmarks. Ablation studies demonstrate the importance and complementary roles of local residual context and multi-scale structural discrepancies.

---


### 387. [Constraint-Aware Decision Support for Tactical Air Mission Planning](https://arxiv.org/abs/2611.37335)

**<font color=#1a73e8>作者：</font>** Hasan Taha Bagci, Fatma Elif Yalcindag, Emre Koyuncu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Planning an air strike means choosing a course of action (COA) under limits that are not negotiable: crewed aircraft must survive, fuel reserves must hold, and closed airspace must not be entered. This paper presents CONCORD, a framework in which a learned policy generates a complete COA in a single decision, with standing down as an explicit option, and in which the word "constraint" has one of three precise meanings: a limit that can be checked before the mission is flown, a limit on the violation rate averaged over scenarios, or a limit on the violation rate in every scenario. For the limit in every scenario we propose HardNet-PPO, in which the HardNet enforcement layer confines a proximal policy optimization (PPO) policy to a certified set, the COAs that a learned and calibrated risk model admits. We compare it with unconstrained PPO and five constrained baselines in the Command: Modern Operations (CMO) wargame simulator, each with the same budget of 8,000 training missions, on five scenarios and three seeds. Every trained policy is tested on 200 held-out draws per scenario, for the COA it recommends and for COAs sampled from it, with a one-sided 95% Clopper-Pearson bound on every violation rate against a level of 5%. Unconstrained PPO earns the highest reward but violates a constraint in 44% of its test missions, and a baseline that constrains the average can meet its budget and still violate almost four times too often in a single scenario. HardNet-PPO is the only learner whose estimated violation rate stays within the level in every case, for recommended and sampled COAs alike. It also incurs the fewest violations during training, 4% of its missions, and its reward is on par with the best constrained baseline.

---


### 388. [What Remains and What Is Missing? Learning Point Cloud Semantic Representations for Partial Observations](https://arxiv.org/abs/2611.37348)

**<font color=#1a73e8>作者：</font>** Chun-Peng Chang, Shaoxiang Wang, Alain Pagani 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-supervised learning (SSL) yields strong 3D point cloud representations, yet models are primarily evaluated on complete scenes. Robotic agents, by contrast, observe partial scenes due to limited viewpoints and occlusions, raising two questions: can these models (1) understand visible regions in partial inputs, and (2) infer what lies where points are missing without costly 3D completion? Because state-of-the-art 3D SSL methods rely on masked pretraining, one might expect them to handle incomplete point clouds naturally. Surprisingly, performance degrades sharply once points are absent. We show this stems from pretraining design rather than model or data scale: mask tokens reveal the geometry they should hide, compounded by suboptimal backbones and learning frameworks. We propose Lacuna, an SSL point cloud pretraining framework that addresses these issues by removing masked points and predicting their latent features directly from visible context. Using up to $4.8\times$ fewer parameters and less pretraining data, Lacuna remains far more robust under missing points and predicts dense semantic features in unobserved regions without explicit completion.

---


### 389. [Kiln: Asynchronous Flow for Artist Mesh Generation, Editing, and Refinement](https://arxiv.org/abs/2611.37349)

**<font color=#1a73e8>作者：</font>** Kaichun Qiao, Longwen Zhang, Qixuan Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in artist-style mesh generation have demonstrated the potential of diffusion models built on continuous mesh representations. Despite this progress, preserving topological integrity while enabling local editing and explicit complexity control remains challenging: existing methods frequently suffer from fragmented surfaces or holes, and offer limited support for localized revisions. In this paper, we present Kiln, a shape-conditioned framework for mesh generation, editing, and refinement. Specifically, Kiln introduces a spatially addressable mesh variational autoencoder (VAE) that binds vertex latents to 3D anchors, paired with an asynchronous flow matching model that selectively updates target states while keeping the rest fixed. This design enables seamless local editing, topology refinement, and explicit control over vertex count within a unified architecture supporting both triangle and quad meshes. Extensive experiments demonstrate that Kiln achieves competitive geometric fidelity and superior topological quality across both triangle and quad mesh generation tasks, while showcasing strong capabilities in local editing and topology refinement.

---


### 390. [Error-Characteristic Analysis and Context-Aware Demodulation for Event-Camera-Based VLC](https://arxiv.org/abs/2611.37350)

**<font color=#1a73e8>作者：</font>** Ryota Soga, Tsukasa Shimizu, Shintaro Shiba 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event-camera-based visible light communication (VLC) is promising for communicating high-bandwidth data, since event cameras offer high temporal resolution with low data redundancy, which is suitable for high-speed LED modulation. However, fixed-bit-bin demodulation based on event counts ignores temporal event spread across bit boundaries. Consequently, bit errors are affected by neighboring bit patterns. In this work, we analyze the error characteristics of a single-transmitter event-camera VLC setup by focusing on a target bit and its neighboring bits. The results show that errors are concentrated in specific local polarity patterns, e.g., 0101 and 0100. Based on this observation, we propose context-aware demodulation (CAD), which adjusts event weights and decision intervals based on the neighboring-bit context. We also propose an event-temporal convolutional neural network (ET-CNN) demodulator that learns the temporal distribution of events around each target bit. Indoor static and moving-transmitter experiments show that both methods improve demodulation performance. ET-CNN achieves a bit error rate (BER) below 0.0001 at a data rate of 192 kbit/s and a communication distance of 3 m.

---


### 391. [Not All Tokens Should Be Treated Equally: Context Credits Reassignment](https://arxiv.org/abs/2611.37368)

**<font color=#1a73e8>作者：</font>** Shujian Gao, Yuan Wang, Jiamei Yan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal Reinforcement learning with verifiable rewards (RLVR) algorithms assign the same advantage to every token in a generated sequence, providing no differential signal for tokens with varying degrees of dependence on visual evidence. A simple experiment confirms this issue: \textbf{scaling token advantages by uninformative random noise already outperforms uniform credit}, suggesting that uniform credit is empirically suboptimal. Beyond that, we observe RLVR tuning under uniform credit weakens visual grounding along three complementary axes: attention, gradient attribution, and functional dependence on image embeddings, \textbf{collectively indicating insufficient utilization of visual evidence}. To understand this degradation, we provide a theoretical analysis showing that, under language-prior dominance and regularity conditions, uniform credit can amplify a pretrained text-favored gradient imbalance, contributing to weaker visual attention. In response, we propose Hierarchical Context Credit Reassignment (\textbf{HiCCR}), which reassigns credit at two levels: a token-level weight amplifies the advantage for visually grounded tokens, and a trajectory-level weight upweights rollouts with stronger visual engagement. The entire mechanism \textbf{adds less than 3\% wall-clock overhead} and applies to mainstream RLVR algorithms without auxiliary models or additional data. On ten benchmarks spanning mathematical and general multimodal reasoning, HiCCR consistently improves upon its corresponding base algorithm and achieves state-of-the-art results among open-source models of comparable scale, while alleviating the weakening of visual grounding observed under RLVR training.

---


### 392. [LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model](https://arxiv.org/abs/2611.37375)

**<font color=#1a73e8>作者：</font>** LightDecision-1 Team, Junhao Shen, Mingqi Gao 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A visual agent acts on what it sees, and needs to observe at each step to make fast and scene-grounded decisions. However, existing System-1 decision models risk disrupting visual-semantic representations through reused vocabulary tokens, struggle to capture option interactions without order sensitivity, and scale poorly to large option sets. Thus, we introduce LightDecision-1, a family of 4B and 27B open-vocabulary multimodal System-1 decision models that produce a probability distribution over a variable set of natural-language options in a single forward pass. These options can describe actions or answers. Specifically, the backbone encodes each option in a separate branch that shares the same multimodal state and query. A permutation-equivariant attention head compares options jointly so that reordering the options preserves the probability assigned to each one. During the post-training phase, we first apply supervised fine-tuning on hard and soft labels to establish the decision format. Then, we apply reinforcement learning for calibrated decisions with unbiased gradient estimates, sampling multiple options in parallel to improve calibration and training efficiency. Extensive experiments show strong results at both scales. Notably, the 27B model achieves 41.33% progress on GameWorld and 48.67% success on EmbodiedBench-Habitat, exceeding the strongest baselines by 5.3 and 1.3 points. Further analyses confirm sub-second latency, superior calibration, order invariance, action-set scaling, and inference speedup.

---


### 393. [Spherical Multi-Prototype Learning for Generalizable AI-Generated Image Detection](https://arxiv.org/abs/2611.37378)

**<font color=#1a73e8>作者：</font>** Kun Guo, Haoyue Wang, Sheng Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> AI-generated image detection requires generalization and robustness to unseen scenarios. Many existing detectors rely on low-level forensic traces that common post-processing can weaken or erase. Some detectors draw on pretrained vision models to distinguish real from generated images. However, such methods may underuse the rich semantic structure of the learned representations, limiting generalization to unseen scenarios. To address this challenge, we propose PE-SMP, which pairs a frozen Perception Encoder(PE) with a Spherical Multi-Prototype (SMP) head. Its design is guided by two observations of PE features. First, real and generated feature centroids exhibit systematic angular offsets within semantic classes. Second, these offsets structure exhibit a shared direction, with residual directions that align more closely among semantically related classes. To exploit this structure in pretrained features, we design SMP to learn paired real and fake prototypes for each visual context using shared and local offsets. It aggregates angular distance differences across prototype pairs through soft routing. Extensive experiments show that PE-SMP, trained solely on GenImage SD v1.4, outperforms prior baselines by 23.88% across seven benchmarks and remains robust to common post-processing. SMP also improves mean accuracy in all five tested pretrained backbone configurations. The code will be available at this https URL.

---


### 394. [Reusing Scene-Graph Readouts Across Asynchronous Robot Updates](https://arxiv.org/abs/2611.37380)

**<font color=#1a73e8>作者：</font>** Yilun Wu, Ying Liu, Yunjian Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A robot policy may finish decoding after its input scene graph has changed. We test whether a delayed readout still equals the readout on the latest committed snapshot. The runtime propagates local edits through a message-passing encoder and stamps the final-layer rows read by each request. For fixed local layers and declared inputs, a structural induction gives a sufficient condition for exact reuse. On a 4,097-node spatial lattice driven by recorded gripper traces, the median update time fell from 3.81 ms for full recomputation to 0.097 ms for incremental refresh. Six manipulation tasks with only two to eight tracked objects gave the opposite result. Including thread handoff, the learned motion head and software receipt, the 99th percentile was 0.309 ms for preallocated full recomputation and 0.446 ms for directed local refresh. Under two directed update traces with reordered inputs, slot replacements and model changes, the guard released 221 of 654 delayed readouts. Every release agreed with an independent full oracle. In a separate 64-slot stress test, checking object identity, model and decoder context together with local edits released 5,053 of 15,984 delayed requests without a stale acceptance. For small prebuilt host graphs, a captured GPU forward pass including transfers was slower than the CPU and drew 25.41 W at the discrete board under sustained execution. Shared-slot arbitration also required comparable clocks across sensors.

---


### 395. [TESLA: Native 4D Gaussian Splatting Generation with Temporally Structured Latents](https://arxiv.org/abs/2611.37387)

**<font color=#1a73e8>作者：</font>** Weiqi Zhang, Junsheng Zhou, Juntong Fang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion models have achieved remarkable success in image, video, and 3D content creation. However, extending these successes to native 4D model generation remains challenging due to the intricate coupling between temporal geometry and appearance dynamics. Existing approaches typically generate 4D content by synthesizing videos from novel viewpoints, yet they often suffer from poor spatio-temporal consistency across views and time. To address these limitations, we introduce TESLA, a novel feedforward approach for generating native 4D Gaussian Splatting (4DGS) representations. Our key insight is to decouple temporal geometry and appearance generation through a temporally structured latent representation. This decomposition allows us to first establish coarse temporal geometry that captures fundamental structural dynamics, and then synthesize fine-grained appearance details conditioned on this geometric scaffold. To bridge this decoupled representation to the final output, we design a native 4DGS decoder that directly transforms our temporal features into native 4DGS representations, enabling flexible temporal rendering across arbitrary viewpoints and timesteps. Trained on a large collection of curated animated sequences, we extensively evaluate TESLA on the 4DGS generation task, showing superior performance over existing baselines. Project Page: this https URL

---


### 396. [PerLIC: Learned Lossless Compression with Small Integer CPU Decoders](https://arxiv.org/abs/2611.37389)

**<font color=#1a73e8>作者：</font>** Daxin Li, Kai Wang, Yuanchao Bai 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Classical lossless codecs such as JPEG XL decode quickly and exactly on a CPU, which every device has. The best learned codecs reach lower bitrates but run floating-point networks on a GPU; a probability mismatch with the encoder can then break decoding, and a network small enough to decode in integers at classical speed has little capacity. We present PerLIC, a learned codec that decodes like a classical one: an eight-bit network with 11.5k to 144k parameters reads classical features and decodes entirely in integers on a CPU, while a GPU encoder fits and transmits a low-rank adapter for each image. A recurrent per-pixel state reuses the computation of earlier pixels; under exact decoding, in our runs its short unrolls pay off only from stored states, not from zeros, and a persistent state table supplies these cheaply during fitting. Decoder-side value sets recover the probability that a predicted distribution with few peaks spreads over the gaps between the values that a channel takes given the earlier channels, with only a per-image switch in the header. Our smallest model, PerLIC-S, has an 8.4% lower bitrate than JPEG XL on 250 images of seven test sets and decodes about as fast on eight AVX-512 CPU cores, with 11.3k multiply-adds per pixel and 2.15 s of encoding per image. Our largest model, PerLIC-L, matches the strongest other learned codec that we evaluated with 4x fewer multiply-adds. Every stream decodes bit-exactly, and tested subsets also do so on 5 CPU models, including Apple ARM, and on 5 GPU models.

---


### 397. [Episode-Calibrated Action Prefixes from Robot-Object Graph Forecasts](https://arxiv.org/abs/2611.37403)

**<font color=#1a73e8>作者：</font>** Aobo Li, Ying Liu, Yunjian Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An action-chunk controller must decide how long to commit before observing the scene again. We calibrate a simultaneous upper bound on the largest robot-object landmark forecast error and release the longest prefix below a task tolerance. Treating each complete trajectory as the calibration unit permits selection at prespecified decision windows under episode exchangeability. On 206 Push-T demonstrations, episode calibration at 32 pixels released 4.03 of eight steps on average and exceeded the tolerance in four of 60 test episodes. Pooling windows released 6.92 steps and exceeded it in 29 episodes. On 206 physical pushes of a rectangle, a horizon-only scale admitted longer prefixes than the graph-dependent scale. In simulator rollouts, recalibrating a retrieval policy on separate resets reduced violations from 15 to two in 60 episodes while raising calls per 100 actions from 29.0 to 55.1. A post-observation trigger gave one violation at 50.9 calls. Frozen image-conditioned policies further separated geometric error from task success. On 24 matched resets, fixed-eight and calibrated Diffusion Policy completed 2 and 3 episodes, with 21 and 0 episodes exceeding the authorized tolerance. Subsampling the physical calibration pool to 20 episodes gave a central 80% range of 4.02-5.67 released steps at 2 mm. The rank guarantee applies to the stated episode distribution. Each new execution rule requires a closedloop audit.

---


### 398. [Solving stationary Fokker-Planck equations via adaptive sampling from solution-induced and residual-guided distributions](https://arxiv.org/abs/2611.37404)

**<font color=#1a73e8>作者：</font>** Jiangfan Chen, Li Zeng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We propose Solution-Residual Adaptive Sampling (SRAS) for solving stationary Fokker-Planck equations (SFPEs) on unbounded domains using KRnet. Normalizing flows ensure normalization and non-negativity by construction, but the governing equation must still be enforced through training. The selection of training points can therefore affect the accuracy of the resulting solution. SRAS combines samples from the current density approximation with samples from Gaussian mixtures centered at points with large partial differential equation (PDE) residuals, balancing probability-mass coverage with residual-guided refinement. Numerical experiments on five problems ranging from two to eight dimensions show that SRAS generally reduces the errors in fewer adaptive iterations and improves the density approximation accuracy compared with adaptive deep density approximation and residual-based adaptive refinement.

---


### 399. [Subspace-Focused Search for Optimal Coalition Structure Generation](https://arxiv.org/abs/2611.37408)

**<font color=#1a73e8>作者：</font>** Redha Taguelmimt, Samir Aknine, Djamila Boukredera 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coalition formation is a central approach for multi-agent coordination, which has been an active research topic in AI over the past three decades. It involves partitioning agents into coalitions to maximize the system's performance. In this paper, we provide the first algorithm based on parameter configuration for optimal coalition structure generation. We analyze how parts of the solution space can be searched using a set of parameters with guarantees of fully searching them. We introduce a new algorithm that searches the entire solution space using dynamic programming with a branch-and-bound technique both focused on solution subspaces. We devise a preprocessing phase that automatically tunes all of the parameters of the algorithm. This involves analyzing the results of combining sets of parameters on the entire solution space to come up with the best set of parameters. A bit more formally, ``the best set of parameters'' here means the best sets of coalitions to consider to search the entire solution space with the shortest run time. With experiments over several common value distributions, we show that the high-performing parameters selected by the preprocessing phase enable our algorithm to rapidly search the solution subspaces and outperform current state-of-the-art for several value distributions.

---


### 400. [A linguistic evaluation of transcription errors produced by an automatic speech recognition system](https://arxiv.org/abs/2611.37415)

**<font color=#1a73e8>作者：</font>** Lauren Harrington, Jessica Wormald, Tallulah Buckley  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Automatic speech recognition (ASR) systems are increasingly employed to transcribe real-life spoken interactions. The outputs of these systems are known to contain errors, though developers often report only overall error rates which conceal vital information about the errors and their impacts on the transcript. The current article applies linguistic and phonetic analysis to errors produced by a state-of-the-art open-source ASR system with a dataset of thirteen male speakers with non-standard British English accents. We find that errors account for around 10% of the transcripts and that substitutions are the most common error type. Substitutions often involve content words such as verbs and proper nouns, and most are phonetically similar to the spoken content. The majority of substitutions do not retain the original meaning, and many do not make sense either grammatically or based on nonsense content. The article demonstrates the benefit of linguistic analyses in this domain, and concentrating on the erroneous content in ASR transcripts provides decision-makers with a better understanding of the performance of these systems and the risks that can be expected.

---


> [!TIP]
> 当前位于：**351-400**（第 8/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-450](./part-09.md) | [451-485](./part-10.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
