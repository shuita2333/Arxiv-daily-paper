# 📦 其他研究 | 2026年12月16日

> 本类共 **595** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

---

### 51. [Safira: A Hardware-Software Architecture for Secure and Dynamic I/O Sharing in Autonomous Systems](https://arxiv.org/abs/2612.19329)

**<font color=#1a73e8>作者：</font>** Fatemeh Arkannezhad, Nader Sehatbakhsh  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> As autonomous vehicles evolve into increasingly interconnected and cooperative systems, they must support multiple, potentially untrusted software components and stakeholders sharing sensing, computation, and I/O resources. This shift toward multi-tenant autonomous systems enables collaborative perception and flexible functionality but introduces fundamental security challenges. Shared resources must remain protected against unauthorized access and interference, even when privileged system software is compromised, without violating stringent real-time latency requirements. Existing hardware-based isolation mechanisms, such as trusted execution environments (TEEs), and software-based access controls lack the combination of fine-grained I/O isolation, temporal exclusivity, and dynamic policy enforcement required by these systems. Addressing these limitations requires a microarchitectural approach that moves security-critical enforcement outside the untrusted software stack while retaining runtime flexibility.
We present SAFIRA, a security architecture designed as a dedicated security ECU. SAFIRA enables fine-grained, hardware-enforced access control over shared sensors and I/O resources, supporting static permissions and authenticated runtime policy updates. By combining a hardware I/O isolation module with a minimal trusted runtime for secure context switching and policy management, SAFIRA preserves spatial and temporal isolation even under a fully compromised host operating system, while minimizing enforcement latency and trusted computing base complexity. We implement SAFIRA on an FPGA-based RISC-V platform running Zephyr RTOS with multiple sensor modalities. Our evaluation shows that SAFIRA incurs only 6.45 percent.

---


### 52. [Ixtli: Thumbnail-Guided Tile Selection for Efficient Whole-Slide Image Classification](https://arxiv.org/abs/2612.19332)

**<font color=#1a73e8>作者：</font>** Dagoberto Pulido-Arias, Mason Cleveland, Diana Mindroc-Filimon 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multiple instance learning (MIL), the standard approach for pathology whole-slide image (WSI) classification, requires an encoder to process every tile within a WSI. As WSIs generally possess thousands of tiles, a limitation of MIL is its high computational cost, which is dominated by feature extraction over every tile. This makes deployed MIL models slow and expensive, and limits their use where high-end GPUs are scarce. Here, we introduce Ixtli, which chooses the tiles to encode from a single pass of a lightweight U-Net over the low-resolution slide thumbnail. A differentiable relaxation of top-k selection allows the tile selector and classifier to be jointly trained. Across six datasets spanning biomarker prediction, cancer subtyping, and metastasis detection, Ixtli matched or exceeded full-bag AUROC on five while encoding only 256 tiles per slide. For slides of about 10,000 to 15,000 tiles, this is fewer than 3% of the tiles, which reduced compute by 37- to 58-fold and cut CPU-only inference from 23 hours to 21 minutes per slide. Our results show that Ixtli advances the accuracy-efficiency Pareto frontier of WSI classification and offers a practical step towards deploying computational pathology tools where compute is limited. Code and folds for all public datasets are at this https URL.

---


### 53. [Iroha: Iterative Refinement of Hand-drawn Anime Paint-Bucket Colorization with Line-Typed Context](https://arxiv.org/abs/2612.19348)

**<font color=#1a73e8>作者：</font>** Zhiheng Zhang, Mujie Xu, Yuedong Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In cel animation production, filling every line-enclosed region of a frame with a flat palette color remains a labor-intensive manual task. Existing methods automate this line art colorization process via region matching, transferring colors from reference frames (painted keyframes) to target frames by comparing region appearance features. However, they treat the line art merely as raw input pixels and do not explicitly leverage its neighborhood structure when deciding colors, especially across color lines, the red and blue strokes animators draw to separate highlights and shadows from base colors. To leverage this structure at inference, we introduce Iroha, a training-free refinement module for any region matcher. By recording which regions touch across each line type and linking regions across adjacent frames, Iroha uses line-typed neighborhood context to iteratively refine all region colors. This enables Iroha to color all in-betweens of a cut jointly from its painted keyframes, matching studio workflows. In addition to this refinement, we propose new region matchers that combine frozen global and local DINOv3 views (Aoba) with lightweight LoRA adaptation trained directly with the inference matching objective (Momiji). Across diverse datasets and reference protocols, our approach consistently resolves cross-color-line confusions made by existing matchers, transfers to an unseen title without retraining, and reaches a state-of-the-art 95.1% region accuracy on production cuts.

---


### 54. [Vision Transformer-Based Hand Gesture Classification using Surface Electromyography Signals and Time-Frequency Analysis](https://arxiv.org/abs/2612.19364)

**<font color=#1a73e8>作者：</font>** Muhammet Cagri Yeke, Metin Sagik, Abdurrahman Gumus  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hand gesture classification is a key technology in human-computer interaction, enabling intuitive communication through natural hand movements. Surface electromyography (sEMG) signals, which capture muscle activity, have gained attention for their ability to detect subtle gestures. In this study, an innovative approach is introduced, combining sEMG signals with advanced time-frequency analysis and vision transformer models to enhance hand gesture classification. A publicly available dataset consisting of four-channel sEMG recordings from 40 subjects performing 10 distinct gestures is utilized. Time-series data are transformed into image-based representations through time-frequency analysis techniques, including Short-Time Fourier Transform (STFT) and Continuous Wavelet Transform (CWT). These transformed images are analyzed using three vision transformer variants: the base Vision Transformer, Swin Transformer, and Multi-Axis Vision Transformer (MaxViT). We evaluate the impact of different time window sizes (250 ms, 500 ms, and 1000 ms) and compare fine-tuning against feature extraction training strategies. Results show that fine-tuned models significantly outperform feature extraction, with the MaxViT model achieving up to 98.40% accuracy for both STFT and CWT using a 500 ms window. Cross-validation further highlights the robustness of this approach, with MaxViT reaching 98.87% accuracy across time-frequency analysis methods. These findings demonstrate the potential of combining signal processing with vision transformer models to advance EMG-based gesture recognition, with applications in human-computer interaction and prosthetics. To facilitate further research in this field, the complete source code for this study along with the processed image-based dataset have been made publicly available on GitHub: this https URL.

---


### 55. [From Representation Learning to Reshaping Latent Geometry in World Models](https://arxiv.org/abs/2612.19374)

**<font color=#1a73e8>作者：</font>** Rémi Al Ajroudi, Oumayma Bounou, Frederike Dümbgen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Latent world models encode high-dimensional observations into compact representations, where the dynamics can be learned and used for planning. Their representation quality is typically evaluated based on few-step prediction accuracy, while goal-conditioned planning aims to minimize the distance between long-term predictions and an encoded goal. In this work, we show that without proper supervision, the representation's metric consistency is poor, meaning that latent distances do not align well with the optimal cost of reaching the goal. We then reshape latent geometry using these costs and generalize the method through temporal ordering within recorded trajectories. Next, we show that geometry reshaping does not require extensive visual representation learning. We introduce an inexpensive test for representation sufficiency, based on the recovery of task-relevant state variables. We show empirically that this test is an early indicator that adaptation in latent space may be worthwhile. After two epochs of visual training in TwoRoom, a checkpoint fixed in advance, the representation already passes our sufficiency test, but CEM planning success is only 11%. Freezing the encoder and continuing training in latent space raises success to 88% with proportional task-distance supervision and 90% with temporal ordering, compared with 27% using the base objective. Continued expensive visual training without reshaping plateaus at 37%.

---


### 56. [PurCA: a physics-based generative model for cardiac digital twins](https://arxiv.org/abs/2612.19380)

**<font color=#1a73e8>作者：</font>** Francisco Sahli Costabal, Simone Pezzuto  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Cardiac digital twins promise to transform cardiovascular care, but their widespread adoption is limited by the need for advanced imaging and computationally intensive patient-specific calibration. Here we present PurCA, a physics-based generative model for accurate, scalable and genuinely multimodal cardiac digital twins. Using more than three million curated, high-fidelity ventricular simulations, PurCA embeds a mechanistic model within a variational autoencoder, learning a joint distribution of cardiac anatomy and electrophysiology from more than half a million clinical ECGs. PurCA generates patient-specific distributions of digital twins conditioned on any combination of supported clinical measurements, from routine ECGs, echocardiography and chest X-rays to magnetic resonance and computed tomography imaging. In seven patients undergoing cardiac resynchronisation therapy, left ventricular activation inferred without imaging agreed with invasive electroanatomical maps comparably to that obtained using the true anatomy (mean correlations of 0.68 and 0.73, respectively). PurCA further enables the simulation of paced ECGs using the physiology inferred before pacemaker implantation. Across 125,475 patients, the inferred physical parameters provide mechanistically interpretable biomarkers of cardiac and non-cardiac disease, including physiological signatures detectable years before clinical diagnosis. PurCA makes cardiac digital twins accessible from clinical measurements, bridging the gap between large clinical databases and personalised mechanistic models.

---


### 57. [Adaptive Supervision Helps Tiny Recursive Models Learn Better](https://arxiv.org/abs/2612.19383)

**<font color=#1a73e8>作者：</font>** Zhe Wang, Siqi Liu, Linyi Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tiny recursive models (TRMs), as a class of latent depth-recursive models, demonstrate powerful reasoning capabilities and provide promising avenues for scaling reasoning capabilities in limited model size. Despite remarkable progress, training recursive models faces challenges in how supervision is applied across thinking steps. Supervising only the final output provides sparse learning signals, while TRMs address this by applying full supervision at every thinking step. However, at early thinking steps, full supervision can be noisy since the model may need more steps to derive a complete solution. Building on this intuition, we introduce AS-TRM, a simple yet powerful training method for TRMs with Adaptive Supervision. The core idea is to use the outcome of each thinking step to partition the training signals into focus and non-focus sets. We analyze AS-TRM through gradient and loss landscape diagnostics, and show that it reduces supervision noise and leads to faster convergence. Despite its simplicity, AS-TRM delivers substantial gains in both training speed and final performance: on Sudoku-Extreme, it achieves a 7.9-point accuracy gain (11.3% relative) and speeds up training by up to 1.79x; on Maze-Hard, AS-TRM enables flip and rotation augmentation, improving final accuracy by 6.3 points over an already strong baseline; and on ARC-AGI-1, it achieves up to 1.51x speedup.

---


### 58. [Human-in-the-loop instance dataset curation for sticky-trap pest imagery using segmentation proposals and active learning](https://arxiv.org/abs/2612.19398)

**<font color=#1a73e8>作者：</font>** Hasan Jahanifar, Hasan Mirzakhaninafchi, Wesley M. Porter 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Preparing instance-mask datasets from dense sticky-trap images requires reliable object boundaries and consistent class decisions. We present a candidate-first, human-in-the-loop workflow that connects SAM2 mask proposals, handcrafted and ResNet-derived features, XGBoost scores, and recorded review decisions. We studied cotton jassid (Amrasca biguttula) on one yellow-card type photographed in two nearby cotton fields during one imaging campaign. In a retrospective audit of 10,097 labelled candidates from ten cards, checkpoint r92 achieved average precision (AP) of 0.974 and precision, recall, and F1 of 0.901, 0.966, and 0.932 at threshold 0.50. These values describe classification within the archived proposal and feature pool, not independent model selection. A five-card diagnostic audit separated proposal coverage of 737/740 insects from final point coverage of 622/740. On a non-independent three-card subset containing 416 reference polygons, automated output before corrective review achieved instance precision, recall, and F1 of 0.862, 0.825, and 0.843. Mean intersection over union (IoU) and Dice were 0.747 and 0.852 across 343 matched pairs. A controlled ablation showed the largest engineered-feature AP loss after colour removal, but no clear benefit from adding deep features to the manual-feature subset. In an unmatched, single-annotator pilot, log-based time estimates were 74.0-90.3% lower for candidate review than for bounding-box job activity; equivalent final quality and total cost were not established. A separate fixed-pool simulation favoured uncertainty sampling at the 200-2,000-label budgets, which exclude upstream supervision already represented in the input. The study provides a traceable curation workflow and separate measures of quality and effort, rather than a new detector architecture or evidence of prospective annotation performance or cross-domain transfer.

---


### 59. [VIREO: Visual-Inertial-based Reconstruction with Euclidean-Distance Optimization](https://arxiv.org/abs/2612.19402)

**<font color=#1a73e8>作者：</font>** Yuze Du, Chuchu Chen, Zijun Sha 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> While recent feed-forward 3D reconstruction models offer a powerful vision-based solution by regressing dense pointmaps from images, their inherent scale ambiguity, cross-frame inconsistency, and unconstrained computational cost hinder long-horizon and/or real-time deployment. This paper presents an online visual-inertial-based reconstruction framework with Euclidean-distance pose optimization that integrates three modules: (i) Visual-Inertial Motion Tracking as frontend (ii) Per-keyframe dense pointmap prediction, with customized keyframe selection, a feed-forward 3D reconstruction network to predict dense pointmap and sparse-to-dense depth alignment to recover metric-scale pointmap, and (iii) Euclidean Distance Field (EDF)-based pose optimization to efficiently refine the current keyframe pose, without analytical (re-)evaluation of distance residuals in optimization iterations. The refined keyframe pose and its uncertainty serve as a global pose measurement fed back to the frontend to reduce long-term drift. Extensive evaluations on the public benchmarking datasets demonstrate the proposed VIREO achieves superior localization accuracy and dense reconstruction fidelity over the state-of-the-art (SOTA) methods. Moreover, we successfully deploy it on a humanoid robot, processing a 5900-frame sequence entirely on a Jetson Orin NX (16,GB) and achieving real-time navigation with approximately 10 FPS dense reconstruction on selected keyframes.

---


### 60. [On the Similarity of Occupations](https://arxiv.org/abs/2612.19405)

**<font color=#1a73e8>作者：</font>** Alexander M. Esser, Thomas Reiser, Jan Jürjens 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> How can we measure the similarity of two occupations? This question is relevant for a wide range of applications in vocational education and training (VET) and labor-market research. Methods for the automatic classification of job titles, the extraction of occupations from textual documents, or the analysis of vocational terminology all require a similarity metric in the background; they must be able to robustly determine whether two occupational expressions refer to closely related occupations or not.
In this paper, we propose an approach for measuring the similarity of occupations, taking into account two complementary types of similarity: lexical and semantic similarity. Lexical similarity captures how similar two occupational titles are with respect to their string representations. It is useful for handling spelling variants, typographical errors, and minor differences. For example, electrician and electricain (including a typo) have a high lexical similarity, as they differ only by one swapped letter. However, lexical similarity alone is insufficient for many occupational use cases, since different expressions may refer to the same or to highly similar occupations while being lexically different, for instance, software developer and programmer.
To address this limitation, we combine lexical and semantic similarity. While lexical similarity can be computed directly from the string representations of two occupations, semantic similarity is calculated on the basis of vector representations. Occupational titles are embedded into a numerical vector space such that semantic similarity is preserved.
To demonstrate the approach in practice, we also provide an online demo: this https URL

---


### 61. [When Do Redundancy Diagnostics for Frozen Representations Agree? A Preregistered, Cross-Domain Evaluation and a Shared Failure Mode](https://arxiv.org/abs/2612.19407)

**<font color=#1a73e8>作者：</font>** Mayukh Debnath, Manan Roy Choudhury  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Practitioners often combine frozen pretrained embeddings with classical descriptor features, yet naive concatenation can fail to improve or even reduce downstream performance. We formalize two complementary diagnostics, motivated by separate unpublished pilot analyses. The residualization score removes the component of an embedding linearly predictable from a classical descriptor, then tests whether the residual improves downstream prediction. The bidirectional-probing asymmetry score measures, without using downstream labels, whether more descriptor information can be recovered from the embedding than vice versa. We identify a small-sample failure in residualization: its principal-component step can retain enough capacity to memorize its regression target, collapsing the diagnostic to a degenerate value. We also identify a related boundary condition in the asymmetry score. We evaluate both diagnostics on 16 preregistered task-encoder configurations, disjoint from the pilot tasks, spanning protein property prediction, natural language understanding, four encoder families, and two label types. The diagnostics agree above chance (Spearman correlation 0.890, p<1e-5), while the residualization score predicts the sign of held-out outcomes correctly in 12 of 16 cases (p=0.038), matching pilot results on new data. Permutation calibration, intended to guard against dimensionality-driven inflation, is reliable only when descriptor dimensionality is small relative to the training sample. We diagnose its failure otherwise and trace it to the mechanism underlying two additional small-sample failures. Finally, although the diagnostics predict whether pretrained representations are useful, residualized fusion does not reliably outperform naive concatenation on held-out data (7 of 16 cases, not above chance). This limits the practical recommendation supported by either diagnostic alone.

---


### 62. [Robust and accurate physics-informed neural networks](https://arxiv.org/abs/2612.19408)

**<font color=#1a73e8>作者：</font>** Joseph Webb, Coralia Cartis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present a robust approach to training physics-informed neural networks (PINNs) that yields highly accurate solutions of partial differential equations (PDEs) based on substantial improvements to our DSGNAR optimiser and framework. These consist of a careful interplay of modified step and model selection procedures. By exploiting the curvature that a Gauss-Newton model neglects, the trial steps of the optimiser's search are efficiently corrected, and this curvature is further leveraged to determine step lengths. Further changes, such as a truncated factorisation, reduce the cost of each iteration and make the choice of step more reliable. Our new DSGNAR algorithm brings new classes of problems within reach of PINNs. We demonstrate that using PINNs, Navier-Stokes problems can now be solved to near machine precision, the chaotic Kuramoto-Sivashinsky equation to the accuracy of spectral schemes in double precision, and the Black-Scholes-Barenblatt equation in 100 dimensions to machine precision at 99% of sampled points. We also obtain complex flow phenomena with PINNs, including a vortex street behind a cylinder at Reynolds number 1000 and cascades of nested corner eddies in a lid-driven cavity at Reynolds number 10,000. The same optimiser solves inverse problems, recovering unknown coefficients and fields from sparse data. The optimiser can also obtain approximate solutions accurate to more than 3 figures for many PDEs within seconds. We also present a package for training PINNs and a website of examples, available at this https URL.

---


### 63. [MLIP Embeddings Predict Extraordinary Material Properties](https://arxiv.org/abs/2612.19415)

**<font color=#1a73e8>作者：</font>** Luis Carretero López, Nofit Segal, Sathya Edamadaka 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Extraordinary materials have properties beyond the range of typical training datasets, so discovering them requires predictors that can extrapolate past the labels they were trained on. Here, we test whether the representations learned by machine learning interatomic potentials (MLIPs) support this out-of-support (OOS) prediction. On seven crystal properties, we hold out the largest 5% of labels and compare a pretrained MLIP, probed or finetuned, against training from scratch and against two classical descriptors under the same predictor. Physics-based descriptors are the conventional choice for extrapolation and led earlier tests, yet we find that MLIP embeddings lead on OOS error on every task. Probed, they correctly identify a median 55% of the held-out materials, against 8% from scratch and 23% for the better descriptor, and their error falls faster with data. Finetuning aligns the property along the first principal component of the embeddings, and the pretraining prior extends that axis only a finite distance past the training range: within it the held-out materials stay ordered, beyond it they scatter into the training mass.

---


### 64. [Generative Aircraft Trajectory Prediction with Flow Matching Conditioned on Air Traffic Control Transcription](https://arxiv.org/abs/2612.19422)

**<font color=#1a73e8>作者：</font>** Alex Zongo, Mathurin Petit, Louis Brusset 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Air traffic control (ATC) advisories can reveal intended maneuvers before they appear in surveillance data, but automatic speech recognition (ASR) errors can obscure both the instruction and its recipient. We develop a probabilistic generative model that predicts an aircraft's next 60 seconds of trajectory from 30 seconds of Automatic Dependent Surveillance-Broadcast (ADS-B) history and an imperfect ATC transcript. A semantic belief model estimates a distribution over structured instruction representations describing the intended recipient and lateral, vertical, and speed advisories. A conditional trajectory predictor trained with flow matching generates future trajectories for sampled representations. Together, these models account for uncertainty in transcript interpretation and variability in aircraft response. Training uses recorded ADS-B trajectories paired with synthetic ATC transcripts and simulated transcription errors. We evaluate predictive distributions using energy scores, for which lower values indicate better agreement with observed trajectories. On synthetic transcripts, the framework outperforms a model that bypasses the semantic representation. Retaining alternative interpretations helps most when the most probable interpretation is incorrect. On recorded ATC communications matched with ADS-B data, the framework reduces horizontal energy score by 22% relative to an equivalent ADS-B-only model. These gains vary across instruction categories and do not extend to vertical prediction, where performance degrades. Further uncertainty calibration is needed before practical aviation use.

---


### 65. [ShellSleuth: A Pipeline and Dataset for Command Line Behavior Analysis](https://arxiv.org/abs/2612.19426)

**<font color=#1a73e8>作者：</font>** Sergio Valderrama, Taya Ambrose, Sebastian Castro 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Command line interface (CLI) traces provide an auditable record of system activity. Interpreting their intent and detecting malicious behavior is important for intrusion detection and monitoring shell activity, including the emerging security requirements for Computer Using Agents (CUAs). However, existing emulation frameworks and corpora often have inconsistent labels, limited context, and lack benchmark-ready standards. To address these challenges, we present ShellSleuth, a dataset, a classification pipeline, and a benchmark for ATT&CK-grounded classification of command-line behavior.
ShellSleuth contributes (1) a curated dataset that aggregates heterogeneous CLI sources, normalizes and deduplicates entries, and adds contextual metadata with intent descriptions; (2) a modular classification pipeline that converts shell commands into natural-language descriptions, retrieves candidate ATT&CK techniques from a structured knowledge base, and outputs a label with confidence, risk score, and rationale; and (3) ShellSleuth-Bench, an annotated evaluation suite with standardized scoring for reproducible model comparison.

---


### 66. [Leveraging Joint Subject-Preheader-Sender Encoding for Transformer based Email Open Rate Prediction](https://arxiv.org/abs/2612.19434)

**<font color=#1a73e8>作者：</font>** Madhav Sagar Sudam, Daniel Lorenzo, Huiyi Tan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Open rate prediction is a foundational component of content recommendation in email marketing automation platforms. Subject line, pre-header text and sender details, together constitute the inbox-visible content a recipient sees before deciding whether to open an email. Prior work has relied mainly upon hand-crafted features extracted from subject line alone, leaving pre-header text and sender information entirely unexploited. We present a BERT based regression model that jointly encodes subject line, pre-header text, sender email domain, and industry vertical, all within a single sequence, enabling the model to capture semantic, syntactic, and structural signals. To the best of our knowledge, this is the first attempt to incorporate such a comprehensive representation of signals for open rate estimation. Signals that required hand-crafting earlier, such as, presence of emojis, currency tokens, punctuation patterns, and personalization markers, are all encoded implicitly and learned from data. The model is trained on more than 3.4 million campaigns from more than 43,000 companies spanning across 15 industry verticals with sanitized open signal obtained after removing any bot activity. Our model achieves RMSE of 0.091 and R-squared of 0.63 on the held-out test set, outperforming strong baseline models including XGBoost, Bi-LSTM and SVM trained with TF-IDF, bag of words, word2vec embeddings. Ablation experiments were performed to establish the relative contribution of different input signals. Further, attribution analysis was performed using Integrated Gradients to surface the most influential per-field tokens, providing interpretable, field-level content signals for campaign optimization.

---


### 67. [Disagreement in, Disagreement Out? Uneven Downstream Effects of Harm Classifier Differences](https://arxiv.org/abs/2612.19448)

**<font color=#1a73e8>作者：</font>** Vyoma Raman, Aditya Vashistha, Angelina Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Harm classifiers are machine learning models used to detect harmful text. Their downstream uses include moderating content on online platforms, selecting the most effective alignment interventions for deployed models, and eliciting preferences for model alignment. Prior work has established that popular harm classifiers disagree substantially, but little is known about how these differences affect downstream outcomes. We investigate how differences between 10 harm classifiers propagate across these three applications and find uneven effects. In content moderation, some pairs of harm classifiers assign opposite labels to a majority of texts, and in intervention selection, five of six alignment interventions appear to perform best according to at least one harm classifier. In preference alignment, however, models aligned using different harm classifiers do not differ much in aggregate harm: even when two harm classifiers disagree on 55% of texts, models aligned using their judgments differ in harmful response rates by less than three percentage points. These minimal differences persist across variations in data construction, optimization, and evaluation. However, even when aggregate harm is similar across models, the content they generate may still differ. When models are aligned using harm classifiers that are more likely to flag text containing a particular content feature, such as political content or mentions of identity groups, they generate that feature less frequently. Our findings demonstrate that harm classifier choice substantially affects intended outcomes in content moderation and intervention selection, which use harm classifiers to make decisions. In preference alignment, which instead uses harm classifiers to shift model behavior, classifier choice has a minimal effect on aggregate harmful response rates but affects how often models generate particular content features.

---


### 68. [SEMix3D: Statistical-Energy Multiscale Mixing for Efficient 3D Medical Image Segmentation](https://arxiv.org/abs/2612.19456)

**<font color=#1a73e8>作者：</font>** Nand Kumar Yadav, Debesh Jha, William C. W. Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate 3D medical image segmentation requires both fine boundary detail and context across a large volume. Capturing that context, however, can be costly. We present SEMix3D, a volumetric encoder-decoder built around the Statistical-Energy Multiscale Mixer (SEMix). Rather than computing pairwise token affinities or propagating a recurrent state, SEMix uses activation statistics to reweight features and then mixes them through parallel depthwise $1\times1$, $3\times3$, and $5\times5$ in-plane filters. A hierarchical encoder-decoder and local 3D refinement retain information across slices. DisagreeFiLMGate3D adjusts skip features according to the difference between aligned encoder and decoder representations, while LGAAD adds grouped 3D refinement at the bottleneck. With fixed channel widths and kernels, SEMix has linear spatial complexity in the voxel count $N=DHW$. SEMix3D achieves 87.89% mean Dice with an HD95 of 7.54 on Synapse and 92.94% mean Dice on ACDC. In the controlled ACDC replacement, SEMix3D obtains 92.94% Dice, compared with 92.57% when SEMix is replaced by efficient paired attention (EPA), while using 50.98M versus 69.19M parameters and 26.98G versus 43.76G FLOPs. For the Synapse $128\times128\times64$ crop, SEMix3D uses 46.31G FLOPs, 1.68 GB peak GPU memory, and 52.9 ms inference time; the corresponding Swin-UNETR measurements are 384.2G, 12.2 GB, and 176.2 ms. These results show that activation-based weighting and multiscale filtering can provide an efficient context mechanism within a 3D segmentation network.

---


### 69. [MR-World: An Evidence Dynamics World Model for Active Multi-Task MRI Understanding](https://arxiv.org/abs/2612.19482)

**<font color=#1a73e8>作者：</font>** Zhenxuan Zhang, Anbang Wang, Chenyu Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Clinical brain MRI relies on complementary contrasts for tumor delineation, disease recognition and reporting. Acquiring additional contrasts extends examination time, creating a need to improve interpretation from partial scans and select further acquisitions according to task needs. The central technical challenge is to preserve diagnostic information from observed images while predicting the benefit of an unseen contrast. We introduce MR-World, an evidence dynamics world model that learns how diagnostic evidence changes across acquisitions over fixed anatomy. Shared-subset supervision assigns different acquisition paths a common observed target when they reach the same contrast subset. Chained action-conditioned prediction learns evidence updates through imagined intermediate states. Task adapters decode observed Belief for segmentation, classification and reporting. Task values rank predicted updates, and each acquired image re-grounds the state. A conditional regret bound separates state-prediction error from task-score error. MR-World leads the compared segmentors in three-contrast mean Dice (0.915) and trained report generators in two-/four-contrast keyword macro-F1 (0.112/0.108). Its policies lead internal/external budget-average Dice (0.892/0.681). On MR-RATE development data, Belief increases fixed-path classification macro-F1 from 0.1610 to 0.1655, and one-step dynamics reduces weighted-BCE regret by 17.6 under a common read-out. These results demonstrate the complementary value of learned Belief representations for downstream interpretation and predicted evidence updates for acquisition.

---


### 70. [Learned Euler-Lagrange Equilibria Across Tokamaks](https://arxiv.org/abs/2612.19487)

**<font color=#1a73e8>作者：</font>** Lyra Zhornyak, M. Ani Hsieh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Challenge 2 of the NeurIPS 2026 Fusion Equilibrium Challenge asks if a model trained on one tokamak (DIII-D) can produce accurate predictions of the poloidal flux $\psi$ for another tokamak (MAST) when magnetic sensor information is not available. This entry builds on Euler--Lagrange Minimization (ELM) by formulating flux surface reconstruction as two coupled Euler--Lagrange problems, the equilibrium and the diffusion of its current, and by using machine-normalized quantities where appropriate. The two primary learned components both target $j_\phi$: a network mapping machine-normalized quantities to an initial estimate of the current density profile, and a correction to the plasma resistivity that describes how the current diffuses. The achieved transfer rests on keeping machine geometry out of learned components. Our entry achieves a transfer ratio of $G = 0.9223$ and ties for second place in Challenge 2.

---


### 71. [Evaluating Vulnerability Detector Generalization to AI-Attributed Code in Open-Source Software](https://arxiv.org/abs/2612.19494)

**<font color=#1a73e8>作者：</font>** Mohammad Farhad, Jack Quinn, Shuvalaxmi Dass  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI coding assistants increasingly contribute to open-source software, raising questions about how reliably existing vulnerability detectors identify vulnerabilities in AI-assisted code. Although learned detectors report strong results on established benchmarks, their generalization to code associated with AI-attributed commits remains poorly understood. We investigate cross-dataset generalization in two transformer-based vulnerability detectors, LineVul and VulBERTa, by evaluating pretrained models on LLMVul (18,751 functions), a dataset drawn from AI-attributed open-source commits. We also evaluate them on human-written code from PrimeVul (24,788 functions), with BigVul and Devign serving as original-domain benchmarks. On LLMVul, LineVul's F1-score falls from 91.42% to 10.49%, while VulBERTa's falls from 56.99% to 14.26%, relative to their original-domain results. ROC-AUC scores on LLMVul are 0.597 and 0.553, respectively. Comparisons with PrimeVul help contextualize these results against performance on independently collected human-written code. We further investigate vulnerability prevalence, dataset labeling, preprocessing, and training-data overlap, including matched-cohort comparisons to assess the robustness of these findings. Our findings reveal substantial cross-dataset performance degradation, highlighting the importance of evaluating vulnerability detectors on independently collected code, including AI-attributed code, rather than relying solely on established benchmark performance.

---


### 72. [A Workforce Agent for Labor Market Question and Answering](https://arxiv.org/abs/2612.19497)

**<font color=#1a73e8>作者：</font>** Raghav Gupta, Mohan Reddy, Yuri Yerastov  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The global labor market is in constant flux, driven by technological advancement, demographic change, and evolving skill dynamics. These shifts intensify the complexity of workforce analysis, as organizations seek to answer nuanced, multi-step questions concerning hiring bottlenecks, competitive signals, emerging skill needs, and organizational redesign. Yet today's analytics remain dominated by fixed dashboards and coarse supply-demand views; they rarely handle open-ended queries or produce decision-ready answers with reproducible provenance. We introduce Ishara, a novel agentic system for workforce and labor-market question answering. Ishara connects to a large-scale, governed data lake of job postings, resumes, and company metadata, augmented by specialized workforce tools. It interprets natural-language questions, decomposes them into executable analytical plans, invokes labor market tools, generates Text2SQL, and applies structural guardrails through a SQL-to-AST pipeline to ensure consistency across standardized organizational taxonomies and the safe querying of databases. The results are synthesized into dynamic, interactive visualizations and narrative reports grounded in traceable empirical data. We detail the system architecture and key engineering decisions underpinning its design, positioning Ishara to catalyze the next generation of autonomous, data-driven workforce intelligence systems.

---


### 73. [Cross-Subject Visual Brain Decoding from Unlabeled Sessions](https://arxiv.org/abs/2612.19514)

**<font color=#1a73e8>作者：</font>** Shen Xu, Hui Chen, Vikas Singh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual brain decoding seeks to identify the image that was shown to a person from their EEG recording. When given a fixed image dataset, we can train a model on EEG recordings with known image identities/indices. But the accuracy of such a model often drops for a new person (not in the training dataset). We study whether we can correct the performance of the model using only the new person's unlabeled recordings. In the standard setting, we combine repeated recordings to obtain one response per gallery image, but the associations to the corresponding EEG measurements are not known. If several responses favor the same image, we know these decisions cannot all be right. We fit one "correction" across all of the person's responses, allowing several possible image targets for each response. We then use the known image frequencies to adjust the predictions jointly. On THINGS-EEG2, we find that this simple idea improves Top-1 retrieval by about 30 percentage points while keeping the trained encoders fixed. A short encoder update then further improves the performance. We also find improvements across research-grade EEG, MEG and consumer-grade EEG in 200-way retrieval using the unlabeled test session. On THINGS-EEG2, the correction also improves responses excluded from fitting by about 26 percentage points, with the frequency adjustment turned off. Finally, decoding the same 40 queries improves by more than 15 percentage points as we increase the number of available responses from 40 to 200 responses, keeping the encoders and gallery fixed. Our construction outperforms the comparison methods on all three benchmarks.

---


### 74. [PoFormer: Recurrent Pointer Addressing for Length Generalization](https://arxiv.org/abs/2612.19518)

**<font color=#1a73e8>作者：</font>** Entang Wang, Tianze Chang, Michael Hahn  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Length generalization requires a model trained on short sequences to reuse the same computation on longer inputs. Looped Transformers provide recurrent computation but do not explicitly retain previously attended locations, making precise traversal difficult when repeated symbols render content matching ambiguous or when the next address depends on the current state or retrieved content. We introduce PoFormer, a recurrent Transformer whose recurrent state is factorized into a controller state that carries intermediate computation and a pointer state that tracks the active memory location. Selected attention heads act as pointer heads that maintain and update active addresses over the input, enabling local address shifts and global content-conditioned jumps while preserving content-based retrieval. We formalize this mechanism with P-RASP, a recurrent pointer extension of RASP, and constructively show that PoFormer can simulate P-RASP programs over finite execution horizons. Across controlled algorithmic tasks, PoFormer substantially improves out-of-distribution (OOD) length generalization over standard and looped Transformer baselines. Its interpretable pointer trajectories reveal stable traversal strategies and expose local addressing failures such as pointer drift and stalled reads. Together, these results establish explicit recurrent address state as an effective inductive bias for length generalization in tasks requiring precise, stateful addressing.

---


### 75. [ShadowPatch: Taint-Guided Structural Evasion Against Vulnerability Detection Models](https://arxiv.org/abs/2612.19519)

**<font color=#1a73e8>作者：</font>** Sabbir Rahman, Mohammad Farhad, Shuvalaxmi Dass  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> ML-based vulnerability detectors provide scalable source-code analysis, yet their predictions remain susceptible to adversarial modifications. Prior attacks show that code transformations can induce misclassification, but may also alter the underlying vulnerability, complicating the assessment of meaningful evasion. We present ShadowPatch, a taint-guided structural evasion framework that restricts transformations to regions outside identified vulnerability-relevant code. Using dependence-based taint analysis, ShadowPatch identifies protected statements and employs genetic search over 18 structural transformations to reduce vulnerability scores. Three complementary post-hoc checks assess protected-region identity, edit legality, and behavioral consistency independently of attack success. We evaluate ShadowPatch against four established vulnerability detectors (LineVul, ReVeal, IVDetect, and GraphCodeBERT) across four C/C++ datasets (BigVul, Devign, DiverseVul, and PrimeVul). ShadowPatch achieves up to 69.9% attack success rate, with cross-model transfer reaching 57.1% without target-model queries. Approximately 85% of generated variants satisfy both structural preservation checks. We further investigate whether these transformation constraints can support adversarial detection. To this end, we propose D5, a PDG-taint-based defense that achieves 89.8% detection, 4.0% false positives, and 92.7% F1 against previously generated variants. These findings highlight the sensitivity of vulnerability detectors to constrained structural transformations and the potential of taint-aware adversarial detection.

---


### 76. [DIGEST: Personalized Counterfactual Diet Recommendation with a Gut-Brain Explainable Structural Twin](https://arxiv.org/abs/2612.19525)

**<font color=#1a73e8>作者：</font>** Yasamin Moghaddas, Arshia Ilaty, Amir M. Rahmani  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Gastrointestinal (GI) and mental-health (MH) symptoms are closely linked, and diet affects both, yet patients respond differently to the same food. Choosing a patient's next food requires predicting both outcomes for foods the patient has not eaten. We propose DIGEST (DIet recommendation with a Gut-brain Explainable Structural Twin), an interpretable model that scores every food on a menu for both outcomes. A shared ridge model over named nutrient and FODMAP (fermentable oligo-, di- and monosaccharides and polyols) features predicts next-step symptoms, and an online ridge layer adapts it to each patient over the same food properties, using only earlier outcomes. Because real records lack outcomes for uneaten foods, we evaluate DIGEST on a synthetic benchmark with a sourced 36-food catalog, nutrient and FODMAP-component measurements where available, randomized logging, and oracle outcomes for every candidate. On 6,750 held-out patients in 45 cohorts, DIGEST matched the oracle-best food in 39.5% of decisions, against 30.0-31.5% for adapted DoFlow, G-Net, G-Transformer and Causal Transformer, and lowered expected regret by 37-43% with 390 shared parameters instead of 27,000-81,000. The property-level patient layer drives the gain: a per-food patient layer was 9.2 points worse, and adding DIGEST's layer to the neural baselines brought them within 0.6-1.6 points. A GI/MH weight learned from a few preference questions lowered regret further, and exact contrastive explanations show why one food is recommended instead of another. These simulation results show how the design behaves when its assumptions hold, not clinical effectiveness.

---


### 77. [Two Views, One Truth: Dual Visual Representation for Video Deepfake Detection](https://arxiv.org/abs/2612.19530)

**<font color=#1a73e8>作者：</font>** Ramita Chongcham, Xiatian Zhu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most video deepfake detectors rely on a single pretrained backbone, chosen by domain knowledge or experience. This gives them only one visual representation of each frame. Yet backbones pretrained with different objectives capture complementary cues. We study whether combining multiple such representations improves generalisable video deepfake detection. We benchmark three fusion strategies: feature averaging, feature concatenation, and expert-based fusion. The final fusion model improves video-level detection performance. However, its optimal decision threshold varies considerably across datasets, so a fixed threshold is unreliable on unseen videos. We attribute this to frame-specific nuisances, such as occlusion, noise and low contrast, which differ between datasets. Frames from the same video share content and label, so their representations should be consistent. We therefore propose \textit{Global-Local Frames Alignment} (GLoFA), a training regulariser that aligns the token-similarity structure of paired frames. This encourages the model to rely on consistent local and global evidence. Extensive experiments on five video deepfake benchmarks show that GLoFA consistently outperforms strong single-representation alternatives and previous representation fusion methods in both accuracy and threshold stability.

---


### 78. [Deer AI: Supporting Invasive Axis Deer Mitigation with Automated Detection from Aerial Videos in Maui County, Hawaii](https://arxiv.org/abs/2612.19543)

**<font color=#1a73e8>作者：</font>** Adam Hess-Dunlop, Ivan Zvonkov, Ana M. Tárano 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Invasive axis deer are one of the greatest threats to natural ecosystems and human livelihoods in Maui County, Hawaii. Evaluation and implementation of management strategies are based on regular surveys to estimate the population of axis deer. Aerial surveys are one of the most common methods for conducting wildlife population estimates, but they require a heavy time investment manual counting during post-survey analysis. Previous studies have demonstrated the use of machine learning to accelerate the analysis of aerial footage for wildlife surveys. However, there are no general-purpose or standard methods, as the problem setting and imaging conditions vary dramatically depending on the region, wildlife, and application context. We developed a machine learning pipeline for automatically detecting and counting axis deer in aerial thermal videos collected across Maui County. We applied user-centric design principles to construct a method and deployment app that fit the needs of local land managers. Evaluated on a held-out test set, our total model-based counts differ from human expert counts by 13.3%. In deployment tests where annotators used the app to assist manual counting, annotators found that the model detections and counts greatly accelerated their survey analysis. DeerAI is now being used operationally to accelerate aerial deer survey counts.

---


### 79. [Physics-Informed Learning for Quadrotor Dynamics](https://arxiv.org/abs/2612.19549)

**<font color=#1a73e8>作者：</font>** Zikai Zhao, Chaoran Yuan, Fadi Kurdahi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A data-driven learned quadrotor dynamic model can predict force and torque based on features such as motor speeds and velocity, but the error in the prediction may accumulate over a long trajectory. We examine several physical constraints to see if they can reduce the error which is accumulated under long trajectories on the NeuroBEM flight dataset. Two models with comparable numbers of parameters, a temporal Kolmogorov--Arnold network (HybridKAN) and a multilayer perceptron (MLP), are used to predict the body-frame force and torque from recent motion and motor speeds. We use three one-frame constraints and two forms of long-trajectory supervision to improve the model. The force and torque constraints improved the local physical responses they targeted, with mixed effects on endpoint position error. Across 13 held-out flights, adding both the terminal-state loss and the velocity checkpoint loss to the model with all three local constraints reduced mean 1-s endpoint position error by 35.9% for HybridKAN and 30.9% for the MLP.

---


### 80. [Privileged Semantic Information Bottleneck for Efficient Low-Light Image Enhancement](https://arxiv.org/abs/2612.19553)

**<font color=#1a73e8>作者：</font>** Lidong Xie, Ju Dai, Yang Shen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Low-light image enhancement (LLIE) remains challenging due to the severe ambiguity in under-exposed observations, where local image evidence is often insufficient for recovering reliable structures, textures, and illumination layouts. Recent methods leverage foundation models to provide semantic priors, but typically inject high-dimensional pretrained features into enhancement networks, introducing task-irrelevant semantics, backbone-specific fusion designs, and substantial computational overhead. In this paper, we propose PSIB, a Privileged Semantic Information Bottleneck framework for efficient LLIE. Instead of directly using foundation-model features, PSIB treats them as privileged information available only during training and compresses enhancement-relevant semantics into a compact stochastic bottleneck posterior. A teacher network learns this privileged posterior with access to frozen foundation-model embeddings, while a lightweight student prior generator predicts the posterior from the low-light image alone. The decoded student latent serves as a compact bottleneck prior and modulates existing LLIE backbones through lightweight adapters. During deployment, PSIB requires neither the foundation model nor the teacher network. Extensive experiments on paired and unpaired LLIE benchmarks show that PSIB consistently improves diverse enhancement backbones with only 27K additional parameters and negligible computational overhead, demonstrating the effectiveness, compactness, and reusability of the learned prior.

---


### 81. [Toward scalable virtual imaging trials: Synthesizing virtual patient populations using guided diffusion models informed by body size](https://arxiv.org/abs/2612.19554)

**<font color=#1a73e8>作者：</font>** Cornelio Salvador III Salinas, Pengfei Guo, Can Zhao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Purpose: Virtual imaging trials require virtual patient populations that replicate the anatomical and body-size variability found in real populations. Traditional human modeling relies on a time-consuming process involving scan acquisition, organ segmentation and registration, and model refinement, making large-scale population expansion less feasible. The purpose of this study was to develop a scalable framework for creating whole-body virtual patient models using a conditional latent diffusion model (DukeGen-BMI). Methods and Materials: This study used a training dataset of 2500 whole-body CT patients selected to form a population with a wide range of heights and weights. The bodies were augmented using grid warps and converted into embeddings using a pretrained encoder. These patients were paired with a body-size metric that served as the condition for the latent diffusion model. Cross-attention and classifier-free guidance were utilized to improve adherence to this condition. The realism of the generated patients was characterized using two proposed metrics. CT simulation was performed on the generated patients to demonstrate the utility of body-size-controlled generation. Results: DukeGen-BMI enabled the generation of virtual patients with user-specified body mass characteristics. Using the proposed framework, the condition body mass index input and the actual virtual patient index output had a mean absolute percentage error of 7.66%. The Frechet distance between the synthetic and real patients using the encoder feature network was 5.3e-5, compared with 4.7e-4 using current state-of-the-art models. Conclusions: DukeGen-BMI provides a scalable approach for realistic generation of whole-body virtual patient models with controlled body sizes. This framework can improve virtual imaging populations by replicating the anatomical and body-size diversity of patient populations.

---


### 82. [Share the Indicators, Not the Victim: Revocably Anonymous CTI Sharing with DACTIE](https://arxiv.org/abs/2612.19561)

**<font color=#1a73e8>作者：</font>** Veronique Momeu, Fabian Pröbstle, Alexander Giehl  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A breached organization holds indicators that could be helpful to others, but sharing them reveals that it became a victim. Sender anonymity is a solution, yet it also lets members share malicious cyber threat intelligence (CTI) without consequence. We present DACTIE, a permissioned, decentralized CTI sharing network with revocable anonymity: a sender stays anonymous unless a threshold of specific opening authorities (archives) jointly opens its group signature. We validate its requirements in three workshops with 50 professionals from 25 organizations. DACTIE composes GossipSub, Messaging Layer Security, and threshold dynamic group signatures, and adapts them where they conflict. DACTIE delivers encrypted and signed MISP/STIX messages of up to 256 KiB within 26 ms on average, without latency drift over a 33-hour soak test. Unlike prior blockchain-based proposals, we also evaluate sender linkability at the network level: across 108 configurations, the mean success of a colluding first-spy adversary stays below our analytical bound. Our fully-functional Rust prototype includes the first public implementation of the signature scheme.

---


### 83. [Fidelity-Aware Diffusion for All-in-One Image Restoration](https://arxiv.org/abs/2612.19565)

**<font color=#1a73e8>作者：</font>** Yan-Ting Chen, Yu-Syuan Xu, Hao-Wei Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> All-in-one image restoration aims to recover high-quality images from diverse degradations with a single model. Diffusion-based methods recover high-frequency detail at the cost of pixel-level fidelity, which forces a commitment to one end of the distortion--perception tradeoff before training begins. An analysis of the reverse sampling dynamics traces this loss to two distinct sources: an estimation term from the score network's per-step predictions, and a stochastic term from the injected noise. Fidelity-Aware Diffusion for All-in-One Image Restoration (FADIR) targets both. A regression prediction supplies context that conditions the score network and anchors its per-step output, which reduces the estimation term without becoming the sole input to diffusion. Fidelity is therefore not capped by the regression stage, and diffusion reaches the distortion regime that regression methods have held. A controllable sampling strategy governs the remaining stochastic term and turns the tradeoff into an inference-time choice. FADIR attains the highest average PSNR (31.12~dB) and SSIM among all-in-one methods across five restoration tasks under deterministic sampling, and the same trained model reaches the best LPIPS (0.059) by adjusting the noise scale. One deployed model therefore serves both fidelity-critical and perception-critical applications.

---


### 84. [MERA: Learning to Remember and Respond in Streaming Video](https://arxiv.org/abs/2612.19566)

**<font color=#1a73e8>作者：</font>** Zixuan Zou, Xinyan Liu, Weidong Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Proactive video answering requires an assistant to monitor a video stream and respond when sufficient evidence becomes available. This demands preserving temporally dispersed evidence within bounded memory and distinguishing new answerable events from those already reported. Existing methods may compress historical observations by similarity, which can discard answer-relevant details, or decide when to answer without tracking answer history, which can lead to repeated responses. We propose Memory-guided Evidence-aware Response Activation (MERA), which combines answer-supervised visual memory compression with a question-conditioned gate. The compressor keeps recent features intact and learns adjacent-pair selection and residual fusion for older features through reference-answer supervision with a frozen backbone. The gate uses visual memory, the question, and timestamped answer history to decide whether to respond. It is adapted with LoRA. The same backbone generates answers with LoRA disabled and previous answers omitted. With bounded visual memory, MERA achieves state-of-the-art results on ProactiveVideoQA and OVO-Bench's Forward Active Responding tasks, obtaining an average PAUC of 51.05 at $\omega=0.5$ and a FAR score of 58.24, respectively. Gate adaptation reduces generated responses by 70.2% and total inference time by 32.8% relative to the unadapted gate.

---


### 85. [Cheap Physics and Costly Labels in Neural Operators: How Much Physics Pretraining Is a Label Worth?](https://arxiv.org/abs/2612.19569)

**<font color=#1a73e8>作者：</font>** Shuo Zhang, Senwei Liang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural operators map partial differential equation (PDE) inputs, such as initial conditions, to solutions. Obtaining accurate labels requires expensive numerical solvers, whereas training on physics residuals is solver-free and cheap, but stalls at a discretization floor from the numerical scheme. To lower solver cost, recent studies combine physics pretraining with label fine-tuning. Yet their trade-off remains unclear and raises a key question: how much physics pretraining is a label worth? We develop a spectral analysis of this interaction, quantifying pretraining by the steps needed for label fine-tuning to beat label-only training by a fixed factor. Our analysis shows that label fine-tuning erases pretrained error, including the discretization floor, on label-covered frequencies while leaving uncovered ones unchanged. Required steps thus depend on how fast physics pretraining reduces error on uncovered frequencies. Accordingly, we establish an exchange law showing that adding labels can decrease, leave unchanged, or counterintuitively increase required steps, with a scaling exponent governed by factors such as PDE order and input smoothness. Experiments in a linear reference model reproduce the theoretical scaling exponents. With deep operator models on linear and nonlinear PDEs, we confirm the predicted floors, their removal by labels, and, in most settings, the scaling trends across label counts and resolutions.

---


### 86. [Mask First, Attribute Second: Training-free Joint Salient and Camouflaged Object Detection](https://arxiv.org/abs/2612.19573)

**<font color=#1a73e8>作者：</font>** Zhuo Dong, Chenxu Zhang, Lei Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Joint salient and camouflaged object detection (JSCOD) aims to identify objects with distinct visual attributes using a unified model. However, existing methods typically rely on extensive annotations and require a predefined task during inference to activate task-specific predictions. In this paper, we propose Mask-Attribute Decoupling (MAD), a training-free framework to decouple the JSCOD task into task-agnostic foreground segmentation and context-guided attribute recognition. First, we propose Dual-Evidence Mask Selection (DEMS), which collects diverse mask candidates from multi-modal foundation models with multiple prompts, and then selects the optimal foreground mask based on complementary evidence. A multi-cue scoring module is designed to evaluate mask quality based on comprehensive scoring, while a reliability-guided re-ranking module is proposed to evaluate mask reliability based on external statistical priors. Second, we propose Relation-Grounded Attribute Assignment (RGAA), which constructs a reference bank to capture relation between object and context, and then assigns attributes to each foreground instance through reference matching. Extensive experiments demonstrate that the proposed training-free method effectively detects salient and camouflaged objects without a predefined task, achieving competitive performance compared to training-based methods.

---


### 87. [Clean accuracy does not predict how a virtual sensor responds to one faulty sensor](https://arxiv.org/abs/2612.19575)

**<font color=#1a73e8>作者：</font>** Samrendra Roy, Kazuma Kobayashi, Yoon Pyo Lee 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Single-sensor fault vulnerability can differ sharply between trained virtual sensors with nearly identical clean accuracy. We show that the ordering of vulnerable instances persists on later experimental tokamak measurements. A query-only audit measures sustained decision error, detector visibility and recovery by a fixed alternative estimator from identical faulty readings. On Mega Amp Spherical Tokamak (MAST) measurements, two networks with clean field errors of 6.08% and 6.09% had failure rates of 40.7% and 71.2%. Failure meant that at least one of 76 separately tested half-gain probe faults caused a sustained magnetic-axis error of at least 3 cm relative to EFIT, unflagged by a subspace-residual check. On 245 later discharges of the same machine, the same two networks again differed (51.0% versus 77.1% on 153 shared eligible discharges), and failure-rate rankings replicated across 30 networks (Spearman $\rho=0.80$; 0.59-0.79 among the ten seeds of each architecture). In a registered selection test, the audit-chosen network failed in 14.2% of the same 155 clean-eligible discharges on which the accuracy-chosen network failed in 55.5%. A redundancy check flagged most faults; fault-aware training lowered failure in all 30 matched pairs, but six exceeded the clean-error allowance. Other sensing cases showed different failure mechanisms; earthquake-location seeds failed at similar rates. These offline results support qualifying each trained virtual sensor together with its detector, beyond clean accuracy alone.

---


### 88. [When the Reviewer Goes Silent, Who Answers the Rebuttal?](https://arxiv.org/abs/2612.19583)

**<font color=#1a73e8>作者：</font>** Jiabin Fan, Shanzhi Zhang, Xinjia Fan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Peer review for computer science conference papers often depends not only on the initial reviews but also on how reviewers re-engage after authors submit a rebuttal. When a reviewer remains silent, it becomes unclear which concerns were resolved, which still stand, and whether the reviewer's assessment would have changed. The missing response introduces noise into the peer-review process and potentially excludes valuable work from publication. We take a computational approach to this gap, casting it as a prediction task we call silent-reviewer assistance: given a manuscript, an initial review, and an author rebuttal, a system should produce (1) a synthesized reviewer follow-up and (2) a score-update prediction. To support this task, we introduce RebuttalThreads, a multi-venue benchmark of review-author discussion records with observed follow-ups and score updates. We further propose DIALOGIC, an argumentation-theoretic algorithm grounded in Toulmin-Walton theory. DIALOGIC reads a review as a set of concerns and asks, for each one, whether the rebuttal actually answers it or only appears to, recording every verdict in an auditable per-concern ledger that drives both outputs. Together, RebuttalThreads and DIALOGIC provide the first task formulation, evaluation resource, and auditable baseline for the silent-reviewer setting.

---


### 89. [Learning-Based Adaptive Use of Appearance Features for Efficient Multi-Object Tracking](https://arxiv.org/abs/2612.19585)

**<font color=#1a73e8>作者：</font>** Koki Kanazawa, Takumi Muto, Shuhei Tarashima 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In Multi-Object Tracking (MOT) employing a Tracking-by-Detection paradigm, using the appearance features of objects as well as their geometric features enables accurate association of objects across frames. However, using appearance features is computationally expensive, which slows down processing. To address this issue, we propose a method to improve the efficiency of MOT by adaptively using appearance features only when necessary. Unlike the existing approach that relies on hand-crafted selection rules, our method employs a discriminative model that predicts the necessity of appearance features based on multiple object states. To train this model, we introduce an automated data construction scheme that labels training samples by comparing tracking results with and without appearance features. We implement this model using a lightweight supervised decision tree, which effectively suppresses unnecessary computation related to appearance feature extraction. Experimental results show that our method accelerates MOT by 13% on MOT17 and by 109% on MOT20, while maintaining tracking accuracy comparable to or better than the existing method.

---


### 90. [Risk-Sensitive Bayesian Optimization with Unknown Random Covariates](https://arxiv.org/abs/2612.19606)

**<font color=#1a73e8>作者：</font>** Wenjie Xu, Yu Chen, Longbo Huang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study risk-sensitive Bayesian optimization when each evaluation depends on an uncontrollable random environmental variable whose distribution is unknown. Unlike existing approaches that focus on particular risk measures or assume access to a known and manipulable environmental variable distribution, our setting is fully online: at each round the decision is chosen before the environmental variable is observed, and the variable is then sampled from its unknown population distribution. We use optimized certainty equivalents (OCEs), a broad class that includes mean, CVaR, and entropic risk, to provide a unified treatment of risk-sensitive objectives. We propose an optimistic plug-in algorithm that combines an RKHS confidence set with the empirical distribution of previously observed environmental variables. We establish a high-probability cumulative-regret bound in terms of the metric entropy of the RKHS ball and the maximum information gain. For squared-exponential kernels, the resulting rate is of order $\tilde{\mathcal O}(\sqrt{T})$; for Matérn kernels, the rate depends explicitly on the smoothness and the dimension of the augmented decision--variable space. We also develop a finite-dimensional formulation of the optimistic OCE step and discuss computationally tractable special cases.

---


### 91. [Prototype-Guided Representation Learning for Open-Set Graph-Level Anomaly Detection](https://arxiv.org/abs/2612.19630)

**<font color=#1a73e8>作者：</font>** Yunfei Zhang, Yawen Zou, Yijin Wei 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Supervised graph-level anomaly detection (GLAD) typically assumes that the anomaly classes encountered at test time are represented in training. In open-set GLAD, a detector trained on labeled normal graphs and seen anomalies must also recognize anomalies from previously unseen classes. We propose Open-Set Graph-Level Anomaly Detection (OSGLAD), a framework that uses learned normal patterns to guide both graph representation and anomaly scoring. OSGLAD first trains a graph encoder and clusters the embeddings of normal training graphs to obtain a set of prototypes. These prototypes provide a context for weighting nodes during graph readout, allowing different normal patterns to guide attention when multiple prototypes are used. A separate set of reference vectors is initialized from the prototypes and trained to score each graph by its highest cosine similarity to a reference. A low similarity to every reference yields a high anomaly score. On both open-set benchmarks, OSGLAD leads the evaluated methods on unseen anomalies in mean area under the receiver operating characteristic curve (AUROC) and mean area under the precision-recall curve (AUPR). Under closed-set evaluation, it achieves the highest AUROC on 11 of 12 datasets and the highest AUPR on eight.

---


### 92. [LapDiGS: Real-Time Anatomy-Consistent Laparoscopic Simulation via Video Diffusion and Relightable Gaussian Splatting](https://arxiv.org/abs/2612.19636)

**<font color=#1a73e8>作者：</font>** Xuanwei Chang, Fangjie Li, Ayberk Acar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating training data through surgical simulation provides an alternative to collecting data from real laparoscopic procedures. However, the visual domain gap between simulated and real surgical scenes limits the use of synthetic data for robotic learning. Existing image and video translation methods can improve visual realism, but maintaining temporal and geometric consistency while enabling real-time interaction remains challenging. We propose a sim-to-real framework that uses video diffusion for appearance initialization and Gaussian Splatting for real-time laparoscopic rendering. We adapt a video diffusion model to real laparoscopic videos and introduce four control branches for depth, edge, optical flow, and semantic segmentation. The generated multi-view observations are used to jointly optimize tissue-specific Gaussian representations, material properties, and illumination parameters. By binding Gaussians to the simulator meshes, the learned tissue appearance follows tissue deformation and changes in illumination without repeated diffusion inference. Our method improves the visual realism of the original simulator output and achieves the highest long-term point tracking accuracy among the seven evaluated methods. After 48 frames, 84.97% of continuously visible points are tracked within 3 pixels of their ground-truth positions on average (Percentage of Correct Keypoints, PCK@3px). COLMAP reconstruction from our rendered images achieves the lowest Chamfer distance to the ground truth anatomical surface. Our framework enables real-time interactive simulation at 17.57 and 30.28 frames per second (FPS) using one and four NVIDIA RTX A6000 GPUs, respectively. This framework provides a simulation environment for robotic learning with realistic visual observations and access to geometric ground truth. Our code will be made publicly available upon acceptance.

---


### 93. [Identity Lives in the Task Outputs: Measuring Re-identification Risk in Multitask Face and Body Embeddings](https://arxiv.org/abs/2612.19637)

**<font color=#1a73e8>作者：</font>** Ricardo Ornelas, Kianna Ng, Ross Greer  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A single embedding that serves many face and body tasks suits settings such as driver monitoring, where one camera must read emotion, gaze, pose and action. Such an embedding is also biometric data. We measure how much identity a multitask face-and-body embedding carries, built on frozen CLIP and DINOv2 ViT-B backbones, using a learned attacker evaluated on unseen identities. Our main finding is that identity is carried by the task outputs themselves. Given only the 154 outputs of the emotion, age, gaze, pose and action heads, the attacker verifies CelebA identities with AUC 0.85-0.91, against 0.89-0.94 from the full 1024-D embedding, and random projections of the embedding to the same width leak slightly more. This is not specific to our models: the non-demographic outputs of two public multitask models, FaceXFormer for faces and Hulk for bodies, verify identities outside their training data at AUC 0.92. Hard decisions still leak: four class labels alone give AUC 0.69-0.76, and every hard-decision interface we tested falls outside our utility tolerance. This persistent leakage is consistent with what happens when we try to remove identity. Linear subspace removal (including iterative null-space projection), gradient-reversal adversaries and two nonlinear erasers either leave identity recoverable (CelebA AUC at least 0.86 wherever utility is kept) or break a task, and the nonlinear erasers met our gender and race targets in none of 18 runs. Cosine-similarity evaluation hides this: after linear identity removal on DINOv2, cosine AUC falls to 0.53-0.58 while the learned attacker still reaches 0.74-0.86. Privacy claims for shared human representations should be tested with learned attackers on disjoint identities.

---


### 94. [Eye-Tracking Quality in Retail Marketing Reports: Product Rankings and EEG Evidence](https://arxiv.org/abs/2612.19643)

**<font color=#1a73e8>作者：</font>** Liang Zhao, Pablo Rivas  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Eye tracking and electroencephalography (EEG) link consumer attention and brain activity to retail products. Gaze drives rankings and EEG assignment, yet their joint sensitivity to gaze quality remains unclear. Here we show that controlled gaze changes alter rankings and reduce reportable EEG evidence. Using NeuMa recordings from 42 participants across six brochure pages, we evaluate 73 conditions with fixed EEG features. At 20% gaze loss, 36.67% of evaluated top-three lists change, mean EEG support retention falls to 67.87%, and absolute relative-alpha drift averages 0.39 percentage points on shared support. These findings motivate joint reporting of ranking uncertainty and EEG support.

---


### 95. [VeriChain-FL: Decentralized federated learning via verifiable computation and consensus](https://arxiv.org/abs/2612.19644)

**<font color=#1a73e8>作者：</font>** Zhizhong Tan, Xingxing Yang, Jiaowen Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Current decentralized federated learning faces two unresolved challenges. consensus and privacy preservation remain decoupled, with aggregation correctness relying on behavioral trust in coordinators; cross-domain collaboration lacks a decentralized verification framework, hindering auditable collaboration under data sovereignty constraints. We propose VeriChain-FL, which integrates Byzantine fault-tolerant consensus with verifiable secret sharing to shift aggregation, correctness verification from node, trusted to a collectively provable one, eliminating reliance on a central coordinator. A hierarchical cross-domain architecture with intra-domain attestation and inter-domain secondary consensus, complemented by threshold encryption and aggregate signatures, enables secure collaboration without a trusted third party. The on-chain contribution metric strongly matches the Shapley value-theoretic optimum, forming a verifiable training, validation, incentive loop. Experiments show 76.89% accuracy on CIFAR-10 under non-IID settings, only 1.36 percentage points below SCAFFOLD; under 10% malicious-node attacks, degradation stays below 0.4 percentage points; against gradient inversion attacks, SSIM remains below 0.035 and shard recovery success below 12%. Communication, computation, and on-chain overheads remain practically acceptable. Amid tightening global data sovereignty regulations, this approach offers a decentralized, auditable, incentive-compatible pathway for cross-domain federated collaboration, extending federated learning's applicability in sensitive-data scenarios.

---


### 96. [Tailored Teaching: Parameter-Subset Optimization for Cross-Architecture Knowledge Distillation](https://arxiv.org/abs/2612.19647)

**<font color=#1a73e8>作者：</font>** Jiangcheng Song, Jixin Wang, Haodong Jing 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in cross-architecture knowledge distillation (CAKD) have primarily focused on what knowledge to transfer and where to align teacher and student representations. However, most methods still optimize the student as a single parameter set, implicitly assuming that teacher-driven and label-driven losses update all reachable parameters under a uniform preference. We revisit this assumption by examining gradient stability across student parameter subsets. In heterogeneous students, teacher-driven and label-supervised gradients can exhibit different empirical cross-mini-batch stability profiles on front representation-oriented and back decision-proximal parameter groups. Motivated by this asymmetry, we propose Parameter-Subset Distillation (PSD), a training-time gradient-routing framework that preserves the baseline distillation objective while controlling which student parameter subsets receive its gradients. PSD partitions the student into front and back parameter subsets. It computes a teacher-heavy update for the front subset through the current back network as a fixed differentiable readout, and a task-heavy update for the back subset from a stop-gradient split representation. PSD leaves the deployed student architecture unchanged and adds no inference-time overhead. Experiments on CIFAR-100 and ImageNet-1K, together with transfer results on COCO object detection, show that PSD consistently complements diverse KD baselines and extends beyond image classification. These results support parameter-subset gradient routing as a simple, complementary optimization dimension for cross-architecture distillation.

---


### 97. [PACO: Partial-order-Augmented Continuous Optimization for Differentiable Causal Discovery](https://arxiv.org/abs/2612.19650)

**<font color=#1a73e8>作者：</font>** Xiaoxuan Li, Junda Wu, Julian McAuley 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Differentiable structure learning transforms DAG discovery from a combinatorial search into a continuous optimization problem, enabling gradient-based recovery of causal structures. In many applications, researchers possess partial-order priors over the variables (e.g., from biological signaling cascades or temporal ordering), which substantially narrow the space of plausible causal graphs. Existing approaches integrate such priors by decomposing the prior order graph into a collection of paths and evaluating prior-aware acyclicity constraints path by path; this is correct but its constraint-evaluation cost scales linearly with the number of induced maximal paths, a bottleneck for multi-chain priors. We propose PACO, Partial-order-Augmented Continuous Optimization, which encodes the same partial-order compatibility through a single masked-reachability matrix, that masks the matrix exponential of the learned graph by the strict transitive closure of the prior. The constraint and its Frechet-adjoint gradient are computed in a single $2d{\times}2d$ block matrix exponential whose dominant cost is independent of the number of induced prior paths. We prove that PACO has the same exact zero-level feasible set as the path-decomposition formulation. Across synthetic and real-data experiments under matched priors and dataset seeds, PACO matches path-decomposition on structural recovery and substantially reduces wall-clock cost in multi-chain prior settings.

---


### 98. [Reading Space, Learning Regions: Grounding and Policy Optimization for Medical Reasoning Segmentation](https://arxiv.org/abs/2612.19652)

**<font color=#1a73e8>作者：</font>** Yuming Chen, Tao Zhou, Yawen Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Medical reasoning segmentation requires interpreting clinical queries and delineating corresponding image regions. Our analyses reveal limited linear decodability of spatial attributes from segmentation-token representations and show that continuous losses can decrease without changing discrete spatial decisions. We propose AFFIRM-Seg, combining affinity-guided grounding with Counterfactual Spatial Policy Optimization (CSPO). AffiConn aligns contextual answer and segmentation-token representations with image features through learned affinities, producing sparse semantic and dense spatial prompts with coarse-mask supervision. CSPO models mask generation as a conditional Bernoulli policy and compares foreground and background Hard Dice rewards at each location while holding other sampled actions fixed. These counterfactual differences guide location-specific updates to AffiConn and the segmentation decoder, complementing group-relative language-policy optimization without additional segmentation-network evaluations. We further introduce ComLesion++-24K, comprising 24,017 samples from 26 public datasets with expanded coverage of challenging lesions and anatomical structures. AFFIRM-Seg achieves 47.17% Dice on ComLesion++-24K and 51.46% on U-MRG-14K, surpassing the strongest competing baseline on each dataset by 7.36 and 1.29 percentage points, respectively. Ablations support the complementary contributions of spatial grounding and policy optimization.

---


### 99. [Not All Labels Need the Same Semantics: Label-Aware Semantic Anchoring for Heterogeneous Graph Multi-Label Classification](https://arxiv.org/abs/2612.19669)

**<font color=#1a73e8>作者：</font>** Chenghao Zhang, Qingqing Long, Ludi Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In heterogeneous multi-label node classification, different labels of a node may rely on different relational structures. However, many heterogeneous graph neural networks (HGNNs) construct a shared semantic context for all labels. We term this phenomenon label-support mismatch and show that reusing one normalized selector across labels creates a cross-label probability-mass allocation conflict when their supports overlap weakly. To address this conflict, we propose LASA (Label-Aware Semantic Anchoring), an asymmetric architecture that pairs complementary structural views. For each node-label pair, its anchoring branch scores a shared pool of meta-path-instantiated semantic channels and aggregates the top-ranked reachable channels into a compact label-specific anchor. Its label-agnostic coverage branch encodes the full heterogeneous graph, preserving contextual information beyond the finite candidate pool. Our theoretical analysis establishes the shared-selector limitation, the support-preserving property of Top-
compression, and the parameter efficiency of a low-rank label-path prior. Experiments show that LASA outperforms the strongest baselines across all benchmarks.

---


### 100. [Context Bounded Plans for Hierarchical Task Networks](https://arxiv.org/abs/2612.19684)

**<font color=#1a73e8>作者：</font>** A. R. Balasubramanian  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Hierarchical Task Network Planning (HTN Planning) is a well-studied framework for planning that allows to express complex constraints on the solutions of the underlying domain. Because of its expressive power, the plan existence problem for HTN planning is known to be undecidable. To overcome this undecidability barrier, various restrictions and relaxations have been studied for the problem. In this paper, we propose a new infinite family of under-approximations for the problem, which we call $K$-context bounded planning (one for each $K \in \mathbb{N}$). We show that 0-context bounding already generalizes totally-ordered HTN. Furthermore, we show that this family converges in the limit, i.e., an HTN problem has a plan iff there is some $K$ such that there is a $K$-context bounded plan for it. Finally, we show that $K$-context bounded plan existence is EXP-complete for any $K$, thereby generalizing the result for totally-ordered HTNs. In addition, we also study various subclasses of HTN planning and show that $K$-context bounded plan existence is PSPACE-complete for all of them.

---


> [!TIP]
> 当前位于：**51-100**（第 2/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
