# 📦 其他研究 | 2026年12月17日

> 本类共 **288** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-288](./part-06.md)

---

### 1. [From dietary data to dietary decisions: building reliable agentic AI systems for precision nutrition](https://arxiv.org/abs/2612.22979)

**<font color=#1a73e8>作者：</font>** Salvo Danilo Lombardo, Ava Rikkers, Andres Aldana 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Nutrition is a major and scalable determinant of human health, yet access to sustained, evidence-based dietary guidance remains limited. Meanwhile, digital nutrition platforms now generate increasingly rich dietary, behavioral, and physiological data through food imaging, wearable sensors, continuous glucose monitoring, and self-tracking. These advances create new opportunities for precision nutrition but also expose a fundamental mismatch: granular characterizations of individual exposures and responses are interpreted through nutritional knowledge that remains fragmented and unevenly representative, while some of the richest longitudinal dietary data are held by proprietary commercial platforms. In this evolving ecosystem, artificial intelligence (AI) is accelerating the transition from dietary assessment to personalized recommendation, while emerging agentic systems could further integrate multimodal information, external evidence, and predictive models to support adaptive dietary decision-making. In this Perspective, we examine the data foundations, emerging architectures, and governance challenges of AI-enabled precision nutrition. We argue that trustworthy deployment will require representative data infrastructures, transparent validation, privacy-preserving data-sharing, and regulatory oversight proportional to the decision authority of increasingly adaptive AI systems.

---


### 2. [UFOP-EEG: A two-session eight-channel dry-electrode EEG dataset for biometric and motor-task analysis](https://arxiv.org/abs/2612.23006)

**<font color=#1a73e8>作者：</font>** Ederson N. F. G. Júnior, Guilherme Silva, Pedro Silva  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> The UFOP-EEG dataset contains raw, anonymized electroencephalography (EEG) recordings collected at the Federal University of Ouro Preto, Ouro Preto, Minas Gerais, Brazil. EEG signals were recorded from 51 volunteers using a Unicorn Hybrid Black wearable eight-channel EEG headset with dry electrodes and a sampling rate of 250 Hz. Each participant completed two recording sessions separated by at least 15 days. In each session, participants performed eight conditions: resting state with eyes open, resting state with eyes closed, real left-hand movements, real right-hand movements, simultaneous real movements of both hands, and the corresponding motor-imagery tasks. The released data are anonymized CSV files containing the raw EEG signals recorded during the central 60 seconds of each task. Files are organized in subject-specific folders using the pattern SXXX/SXXXTYYRZZ.csv, where XXX is the anonymized participant identifier, YY identifies the task, and ZZ identifies the run/session. The dataset is accompanied by scripts for reading the CSV files and is intended for research on EEG-based biometrics, wearable low-density EEG acquisition, motor-task EEG analysis, inter-session variability, and reproducible data-loading pipelines.

---


### 3. [Decoding User Satisfaction from EEG During Generated Image Evaluation](https://arxiv.org/abs/2612.23009)

**<font color=#1a73e8>作者：</font>** Junzi Zhang, Yuxuan Chen, Weijie Tu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Evaluating text-to-image generation typically relies on au- tomatic metrics or explicit user ratings, which capture useful but in- complete views of user satisfaction. Can user satisfaction with generated images be inferred from EEG activity during generated-image evalua- tion? We study this question as an EEG decoding problem. We intro- duce BLID, a generated-image evaluation EEG dataset collected from 10 participants, containing 1,300 trials with consistency-checked satis- fied/unsatisfied labels. We benchmark both handcrafted classifiers and end-to-end EEG models for binary satisfaction decoding. LaBraM achieves the best performance with 80.68% accuracy and 87.91% AUROC under a within-subject protocol, while SVM reaches 77.85% accuracy and 86.58% AUROC. Temporal, spatial, and subject-level analyses further charac- terize how decoding performance varies across EEG windows, channels, and participants. These results provide initial evidence that EEG carries satisfaction-related information during generated-image evaluation.

---


### 4. [Contractible Industrial AI: Evidence and Conditional Adoption](https://arxiv.org/abs/2612.23011)

**<font color=#1a73e8>作者：</font>** Yu Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An AI score alone is not a contract. The buyer and seller must also agree on which events count, what proof is needed, when the result is final, and what it costs to check. We set out an Industrial Verification Protocol that fixes the event universe before advice, allows only prior exclusions from the quality count, and treats missing proof as unknown, not known failure. It locks the engineering result and keeps that result apart from money. A posted-offer model gives a test for high-type entry and strict low-type exclusion with a cash budget and a cap on retained pay. A second test asks if the buyer should adopt it rather than its best feasible alternative, after setup, audit, and dispute costs. Three studies test distinct parts. A Tennessee Eastman holdout gives 16 green results in 160 contract windows; late labels give none. One operator gets three valid first model outputs on four tasks, then four assisted completions. A price-rule study computes 80 main-window amounts with non-blind independent checks. A sealed challenge matches core results in 42 comparable cases of 45 registered cases. Known defects and gaps remain disclosed. These results do not establish plant savings or profitable firm adoption.

---


### 5. [From Undersampling to Latent Shifts: Characterizing Spatiotemporal Degradation Sensitivity of a Frozen V-JEPA Encoder in Accelerated Cardiac Cine MRI](https://arxiv.org/abs/2612.23060)

**<font color=#1a73e8>作者：</font>** Christina Washington, Kishor Gupta, Khalil Shujaee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cartesian k-space undersampling reduces cardiac cine magnetic resonance imaging (MRI) acquisition time but introduces aliasing and loss of spatial detail. This study investigates how physical measurement degradation propagates into learned spatiotemporal representations using a frozen Video Joint-Embedding Predictive Architecture (V-JEPA 2.1). Using fully sampled cardiac cine sequences from the Ohio State Cardiac MRI Raw Data (OCMR) dataset, we apply controlled undersampling across acceleration factors and magnetic field strengths. We develop a quantitative framework for latent-space displacement, spatial error localization, and image reconstruction using a lightweight Vision Transformer decoder. We introduce the Latent Degradation Scaling Model (LDSM), an empirical power-law formulation relating the fraction of k-space measurements removed to global latent displacement. Global latent shifts closely track within-scan image degradation (PSNR, SSIM, and NMSE), with consistent trends across sampling masks, temporal contexts, encoder architectures, and magnetic field strengths. Spatial analysis distinguishes global degradation sensitivity from localized reconstruction error detection. Linear probing demonstrates that error information remains accessible within frozen representations, although image-domain cues achieve comparable or stronger performance. Decoder experiments identify a reconstruction fidelity ceiling even under fully sampled conditions. Adaptation primarily mitigates intensity bias, achieving PSNR approaching the zero-filled baseline at high acceleration factors. These findings provide a quantitative foundation for representation-aware reconstruction and reliability assessment in accelerated MRI.

---


### 6. [Structural Composite Feature Triangulation for Visual Object Search](https://arxiv.org/abs/2612.23062)

**<font color=#1a73e8>作者：</font>** Sinduja Subbhuraam  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This paper proposes a new Structural Composite Feature Triangulation (SCFT) framework for Visual Object Search. Visual Object Search methods often use feature matching approaches which adopt Bag-of-Words (BoW) image representation and employ Geometric Verification (GV) to check the geometric consistency of the putative matching feature pairs between the query and the database image. However, these approaches are unable to handle multiple object instances in an image and they do not utilize the joint local structural information of the matching feature pairs to perform visual search. In view of this, this paper proposes the SCFT method to address these shortcomings. Its key contributions center on the formulation and proposal of a Structural Composite Feature Triangulation method to mine and detect composite structures from Delaunay Triangulation. The composite structures perform detection and localization of multiple object instances within an image. Experimental results on the Belgalogos dataset [1] and the Traffic sign dataset [2] demonstrate that the proposed method can detect multiple object instances, and the top retrieved images show that the proposed method is able to effectively retrieve the relevant images. The results show that SCFT achieves around 4% increase in mean Average Precision (mAP) when compared with that obtained by state-of the-art methods for the Belgalogos dataset.

---


### 7. [Grid2Lane: Cells Estimate Geometry, Queries Decide Lanes for Monocular 3D Lane Detection](https://arxiv.org/abs/2612.23065)

**<font color=#1a73e8>作者：</font>** Xiang Jia, Zhicheng Xu, Jiangdong Xia 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monocular 3D lane detection must deliver whole lanes in real time on the embedded processor of a car. Dense methods estimate the lateral position and height of a lane from the local evidence in each cell of the BEV grid, but they form lanes after the network by clustering or graph search, in which score thresholds decide whether a group of cells is a lane and where the lane ends. We find that 84% of the false positives of clustering on a strong dense baseline are errors in these two per-lane decisions. We therefore propose Grid2Lane (G2L), which retains the per-cell geometry in a dense head and assigns the per-lane decisions to a fixed set of queries. The dense head predicts objectness, lateral position and height for each cell over a road-profile prior that maintains IPM alignment on slopes. Each query predicts a membership for each cell, is matched one-to-one to a ground-truth lane and is supervised on the whole lane. Decoding applies two thresholds and takes a membership-weighted average of the dense geometry, so that the detector and its decoding form one static graph. On identical dense outputs, G2L improves the whole precision-recall curve over clustering, row linking and learned adjacency with graph search. Its precision at equal recall is 3.7 points higher than that of clustering. When the queries of G2L replace the clustering in BEV-LaneDet without any other architectural change, F1 improves by 1.4. On OpenLane, G2L achieves the highest F1 with all three backbones. With ResNet-18, it reaches 67.5 F1, outperforming every published method with a ResNet backbone, including those that use LiDAR, multiple frames or map priors. With ResNet-50 and a frozen DINOv3 ViT-B, it reaches 68.3 and 69.1, respectively, outperforming all published methods. G2L-S runs in 12.1 ms on a Jetson Orin Nano Super, and its latency grows by 0.3 ms from zero to more than ten lanes.

---


### 8. [ClinCards: Turning Clinical Error Descriptions into Training Data for Rehabilitation Exercise Assessment](https://arxiv.org/abs/2612.23072)

**<font color=#1a73e8>作者：</font>** Wenyue He, Lucas He, Zhonghao Zhan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Rehabilitation exercise assessment must classify specific movement errors, yet labelled recordings are scarce and generic synthetic perturbations lack specific error information. We introduce ClinCards: structured error cards, written by a rehabilitation specialist in training, that state where, how much and when an error occurs. A deterministic kinematic engine executes each card on correct repetitions to generate labelled erroneous training samples for any skeleton classifier, changing nothing at inference. On REHAB26, ClinCards improves eight of eleven classifiers, including five of seven published rehabilitation models, under both leave-one-subject-out (LOSO) and cross-view protocols (paired 95% intervals above zero), with MotionBERT best overall (0.644 LOSO and 0.616 cross-view balanced accuracy). Controls tie gains to card content and the hardest errors. Without real error labels, cards alone detect KERAAL patient errors as well as instructed recordings (AUROC 0.830). Cards, code and videos will be released upon acceptance.

---


### 9. [H2MTP: Hierarchical Hyperbolic Learning with Predictive Route Contrast for Trajectory Prediction](https://arxiv.org/abs/2612.23073)

**<font color=#1a73e8>作者：</font>** Jiayang Wu, Yonghao Wu, Wensheng Gan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predicting future trajectories from GPS traces underpins intelligent routing, fleet dispatch, and traffic control. Real-world urban mobility observations, however, are highly unevenly distributed in space: major arterials are densely sampled, whereas residential streets and infrequent turns have few observations. Single-resolution encoders face a granularity tradeoff: fine grids capture street-level detail but yield unreliable estimates under sparsity, while coarse grids stabilize estimation at the cost of obscuring local route distinctions. Existing multi-scale methods process resolutions in parallel or merge them via flat concatenation, overlooking strict parent-child containment among regional, neighborhood, and local grids and struggling to separate trajectories that share a corridor before diverging. We propose Hierarchical Hyperbolic Learning for Multi-Scale Trajectory Prediction (H2MTP), a dual-geometry framework aligning each modality with its native manifold. Continuous kinematics and road topology stay in Euclidean space, while nested three-scale grids are embedded in a Poincare ball ($\kappa=-1$) whose exponential volume growth accommodates hierarchical branching. Hierarchical Scale Transmission (HST) cascades dense parent states downward via learned gates to reinforce sparse local cells without erasing local dynamics, while training-only Hyperbolic Multi-Scale Predictive Contrast (HMPC) aligns observed states with recorded continuations and repels feasible Dijkstra route alternatives across all three scales with zero inference overhead. Across six real-world datasets, H2MTP ranks first on 23 of 24 prediction metrics (reducing MAE by up to 21.9%) and all 12 masked recovery metrics, with the largest gains under sparse observations and winding routes. Code is available at this https URL.

---


### 10. [One-Shot Collaborative Learning via Generative Data Synthesis](https://arxiv.org/abs/2612.23079)

**<font color=#1a73e8>作者：</font>** William Weijia Zheng, Hang Liu, Ying-Jun Angela Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning requires large volumes of training data, which are often distributively acquired across edge devices, IoT sensors, and other data-generating or collecting clients. To alleviate the substantial communication overhead associated with repeated data or model uploading, one-shot collaborative learning (CL) has emerged as a promising paradigm. Existing one-shot CL methods typically upload either locally trained models or local predictors for server-side aggregation, which may suffer from insufficient representation of local data or high sensitivity to data heterogeneity. In this work, we argue that representations of local data distributions can provide sufficient information for the server to synthesize training samples and perform downstream learning. Motivated by this, we propose a communication-efficient one-shot CL approach in which each client uploads a locally trained parametric generator, and the server selectively synthesizes a training dataset for downstream centralized training. We show that the downstream learning performance is governed by the Wasserstein distance between the true and synthetic data distributions, and we develop a data-mixing algorithm to optimize the mixing proportions of samples synthesized by individual generators by minimizing the feature-domain Fréchet Distance (FD), which serves as a tractable surrogate for distribution matching. Experiments on real-world image-classification datasets demonstrate that the proposed approach outperforms existing baselines, particularly under heterogeneous data distributions.

---


### 11. [FlourishFinder: Expert-Guided Similarity Search for Medieval Pen Flourishing](https://arxiv.org/abs/2612.23094)

**<font color=#1a73e8>作者：</font>** Florian Kibler, Jakob Huber, Aleksandar Miloradović 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The manual analysis of pen flourishing in medieval manuscripts is a time-intensive task that becomes increasingly difficult to sustain as digitization efforts expand the volume of accessible historical material. We present FlourishFinder, a web application that supports domain experts in similarity-based retrieval of pen flourish motifs through metric learning and human-in-the-loop feedback. The system segments manuscript page scans into patches, embeds them using a Siamese Neural Network, and retrieves visually similar motifs. Similar Feature Activation Maps provide visual explanations of retrieved matches, while expert feedback is used for periodic model fine-tuning. A preliminary usability assessment with domain experts indicates that the system is well-received, providing a practical basis for expert-guided annotation and refinement workflows. FlourishFinder demonstrates that metric learning combined with expert feedback is a viable approach for AI-driven style analysis in digital humanities, reducing the effort required for manual visual comparison of ornamental manuscript features.

---


### 12. [VulDelta: Difference-Centric Pairwise Vulnerability Detection via Joint Role Attribution](https://arxiv.org/abs/2612.23102)

**<font color=#1a73e8>作者：</font>** Wenjing Cai, Jiayu Meng, Weisong Sun 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Paired vulnerability detection asks which of two highly similar code snippets is vulnerable andwhich this http URL detectors fail for three reasons:independent scoring causes label collapse on near-identical code, identical code bulk dilutes the few decisive lines, and knowledge retrieval often serves asalabel shortcut rather than directional evidence. We present Vul Delta, a difference-centric framework that formulates paired detection as joint role attribution. Vul Delta resolves these issues via one decision structure and two support-ing representations:a symmetric four-way hypothesis space for joint role attribution, a difference-centric profile (diff, bilateral behaviors, and shared context), and a two-layer knowledge graph for symmetric evidence retrieval. On the Prime Vul benchmark, Vul Delta achieves 84.60% pair accuracy: +12.9 pp over a single joint-prompt baseline (C1: 71.72%) and +64.4pp over retrieval-and debate-basedpaired detectors (Vul-RAGand Vul Trial: 20.23%each), at 6.7x token cost. Ablations confirm joint attribution as the dominant, sta-tistically significant gain. Error analysis reveals that 97.0% of remaining errors are direction reversals, pinpointing directional security semantics as the next frontier.

---


### 13. [The Deepfake Hydra: An empirical audit of open-weights deepfake models post-takedown](https://arxiv.org/abs/2612.23104)

**<font color=#1a73e8>作者：</font>** Will Hawkins, Chris Russell, Brent Mittelstadt  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In May 2025 tens of thousands of downloadable model weights designed to generate images of specific identifiable people, mostly women, were removed by the Civitai platform. Over a year later we audit the impact of this takedown. We follow 34,439 deepfake models previously hosted on the site, finding that 99.3% were removed by Civitai. Using CivArchive, an index that tracks model files via SHA-256 hashes, we determine whether models continue to persist on other platforms. We show that 98.9% of deepfake models remain indexed online. A hash-identical mirrored file can be found for 83.5% of models, mostly found on two platforms: TensorFiles and Hugging Face. 50,767 mirrors in total are identified, with some models mirrored over 100 times. Although Hugging Face has taken sporadic enforcement action against deepfake models, more continue to be uploaded. This creates a "hydra effect" where deleted models persist through a web of mirrors. These results show that removal of weights from one platform does not ensure that they disappear from the ecosystem. We propose deploying and maintaining hash matching databases of model weights to combat this. A cross-industry hash-index could be an initial step to create friction for users seeking to access or share deepfake models. We discuss the open policy questions associated with our findings and proposals.

---


### 14. [Beyond Spatial Smoothing: Aligning Transcriptomic Heterogeneity for Gene Expression Prediction from Histopathology](https://arxiv.org/abs/2612.23156)

**<font color=#1a73e8>作者：</font>** Zhuoyan Ge, Sinuo Xu, Dexuan He 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Predicting spatial gene expression from histopathology offers an accessible alternative to spatial transcriptomics, yet preserving transcriptomic heterogeneity remains challenging. Recent methods combine pathology foundation model (PFM) features with contextual modeling to improve expression prediction. However, pretrained features may underrepresent transcriptomic differences between spots, while aggregation of overlapping neighborhood context can further weaken these differences. We introduce FRECKLE, which integrates regionally pooled patch tokens with global CLS embeddings from a frozen PFM to capture fine-grained morphology. Before global contextual aggregation, a KL-divergence objective aligns inter-spot feature similarity distributions with targets derived from measured expression correlations, encouraging transcriptionally meaningful representations. Distance-aware global attention and a regression head then predict the spatial gene expression. Experiments on ST-Net, HER2ST, and SCC demonstrate state-of-the-art gene expression prediction and improved preservation of inter-spot transcriptomic heterogeneity. Experiments across multiple PFMs further support the applicability of FRECKLE beyond a single encoder. Our code is available at this https URL.

---


### 15. [Variational Autoencoder-Based Latent Space Alignment for Weakly Supervised Domain Adaptation in Chest X-Ray Classification](https://arxiv.org/abs/2612.23164)

**<font color=#1a73e8>作者：</font>** Ricardo Godoi Kurashiki, Luiz Eduardo Soares de Oliveira, Eduardo Cunha de Almeida 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep learning has significantly advanced Computer-Aided Diagnosis (CAD), particularly in chest X-Ray analysis, achieving high accuracy; however, domain shift remains a key limitation, as distribution discrepancies between training and target data degrade performance (e.g., a model trained on data from one hospital often fails to generalize to another due to differences in acquisition protocols, equipment, and patient populations). Conventional domain adaptation strategies (e.g., transfer learning) are constrained by the high computational cost of model retraining, dependence on labeled target data, and catastrophic forgetting. This paper proposes a weakly supervised domain adaptation framework based on latent space alignment, employing a Variational Autoencoder (VAE) on compact feature embeddings extracted from a source-trained model. Class centroids are used as prototypes to guide target embeddings via a center loss, reducing intra-class variance and inter-domain discrepancy. Operating in a low-dimensional latent space reduces computational overhead compared to image-level adaptation or full retraining. Cross-dataset experiments on the Kermany and RSNA chest X-Ray datasets demonstrate performance recovery up to ~92%, while requiring only 20%-40% labeled target data and avoiding full model retraining, resulting in reduced computational cost and annotation effort.

---


### 16. [Subliminal Learning Leaves Traceable Representations in MNIST Autoencoders](https://arxiv.org/abs/2612.23168)

**<font color=#1a73e8>作者：</font>** Chayanon Kitkana, Shivam Arora  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Knowledge distillation is a widely adopted technique that allows us to efficiently produce cheaper but capable student models from expensive-to-deploy teacher models. However, this can induce a side effect where the student inherits traits from the teacher that were not the intended objective of the distillation, through a phenomenon called subliminal learning. In this short note, we study an auxiliary-logit distillation setup of subliminal learning, similar to prior studies. Using gradient routing, we demonstrate that in an MNIST autoencoder, a student trained only to imitate auxiliary logits on random noise inputs subliminally acquires reconstruction-relevant information and teacher-specific representation in its encoder representation. Where prior work demonstrates transfer of behavioral traits via classifier performance, our result shows that a mechanistic representation trait is also transmitted and furthermore, we demonstrate that it can be used to trace back the teacher model by comparing their internal representations.

---


### 17. [B-PAC: Training Ten Million Logic Gates Without Real Numbers](https://arxiv.org/abs/2612.23184)

**<font color=#1a73e8>作者：</font>** Huzi Cheng, Thomas Weber, Xiaodong Ren 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Logic gate networks run fast at inference with multiplier-free bitwise operations, yet training them typically relies on floating-point optimization. Continuous relaxations can require tens of gigabytes of memory at million-gate scale, whereas many existing discrete $\{0, 1\}$ methods either use a single gate primitive or have been demonstrated only on circuits with a few thousand gates. We present \textbf{\method}\anon{\codefootnote}{} (\textbf{B}oolean \textbf{P}ropagation, \textbf{A}ccumulation, and \textbf{C}onsolidation), a method that learns gate functions and wire connections directly in $\{0, 1\}$ without floating-point weights. Each step propagates exact bit-flip effects (preserving co-flips across reconvergent paths and reducing to an $O(D)$ reverse \texttt{AND} sweep on single-wire spines), scores candidate edits in closed form from four truth-table buckets, and consolidates edits on a fixed holdout split. Using scalar loss differences at the output, in-memory \method trains $10.24\text{M}$ deep gate slots to $58.64\%$ on CIFAR-10 in $1.9\text{ GB}$ of GPU memory (versus $59.61\%$ and $12.0\text{ GB}$ for $200$-epoch continuous relaxation), while raw-image streaming lowers peak GPU memory to $56\text{ MB}$ at $57.45\%$ accuracy. Allocating slots to four-layer width reaches $30.80\%$ on CIFAR-100 at $10.24\text{M}$ slots (versus $30.60\%$ for relaxation) and retains $10.84\text{M}$ active LUT-2 gates after pruning in $2.1\text{ GB}$. Replacing scalar loss differences with binary margin masks eliminates floating-point arithmetic ($54.45\%$ streaming at $10.24\text{M}$ slots), enabling a zero-DSP FPGA trainer that learns $1{,}000$-gate MNIST circuits on-chip to $92.85\%$ accuracy in $7.1\text{ s}$.

---


### 18. [Global Fidelity Hides Queue Churn: Evaluating Compressed Tree Ensembles for Retrospective Fraud Review](https://arxiv.org/abs/2612.23208)

**<font color=#1a73e8>作者：</font>** Zhaoyi Li, Chuhong Xu, Hang Xiao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Fraud systems compress boosted tree ensembles to reduce scoring cost, but analysts can review only a small fraction of incoming transactions. Compression is often assessed by label agreement or the area under the receiver operating characteristic curve (AUC), neither of which directly measures changes in the cases sent for review. We compare seven compression strategies on retrospective e-commerce and card-transaction windows using queue fidelity (QF): the fraction of the original review queue retained at a fixed capacity. On the first chronological split, truncated models retain at least 98.7% label agreement while changing up to 52% of review cases; a second split shows changes of up to 68%. Nine full models retrained with different seeds change about 3% of the e-commerce queue and 13% of the card queue without compression. Distillation generally preserves more cases at small model sizes; retained trees or small retrained models lead at larger sizes. In an exploratory selection analysis, adding QF to conventional model selection changed the chosen model in 39 of 48 dependent comparisons. Later-window QF rose in 31 of them, significantly in 22 under unadjusted pointwise 95% intervals, and fell in 7, never significantly; 16 of the 39 changed choices used larger models. Recall non-inferiority held in all 17 changed e-commerce comparisons but in only 7 of 22 on the card data. Exact-QF tree selection generally keeps more of the later queue than a smooth surrogate fitted on sampled rows. These findings support reporting queue overlap, fraud recall, scoring cost, and retraining variation when compressing fraud models.

---


### 19. [MinuNet: Efficiency-driven design for volumetric medical image segmentation](https://arxiv.org/abs/2612.23222)

**<font color=#1a73e8>作者：</font>** Mehdi Rejali, Maryam Jabbari, Mohammad Moein Firouzi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present MinuNet, a depthwise-separable convolutional neural network within an nnU-Net-derived framework, with a planner that jointly selects target spacing and stem stride. Depthwise-separable blocks lower feature-extraction cost, while anisotropy-aware planning allows a strided stem to reduce the encoder's spatial workload. After development on KiTS 2023, we compare width scaling, finer spatial processing, and dynamic convolutions across KiTS 2023 (kidney and tumor segmentation), AMOS 2022 (abdominal organ segmentation), BraTS 2023 (adult glioma), and BraTS 2024 (post- operative glioma). In synthetic measurements, the highest-scoring MinuNet configuration on each dataset reduces inference cost per physical volume by approximately 71-78% relative to nnU-Net ResEnc M. Mean Dice is 1.06 percentage points above the published ResEnc M score on KiTS and 0.50 and 0.26 points below on AMOS and BraTS 2023, respectively. On BraTS 2024, the finer spatial preset leads the locally trained ResEnc M by 0.53 points under nnU-Net scoring. When correctly empty regions receive full credit, the wider preset leads by 1.40 points. Increasing width or using finer spatial processing improves mean Dice across all four datasets, with task-dependent costs. Dynamic convolutions add parameter capacity at modest execution overhead but give inconsistent quality gains. Longer training also narrows the benefit of width in development experiments. These results show improved or near-baseline segmentation quality at substantially lower measured inference cost, and support choosing architecture, spatial processing, and training budget together. The code is available at this https URL .

---


### 20. [Semantics from Structure: Unsupervised Representation Learning from Multi-View Images via Distillation with Feature Fields](https://arxiv.org/abs/2612.23249)

**<font color=#1a73e8>作者：</font>** Jordan A. James, Wongi Park, Heather K. Manching 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unsupervised representation learning typically relies on heavy data augmentation and massive datasets. Reducing these dependencies is necessary for applications in domains where large-scale data collection is impractical. To this end, we introduce Semantics from Structure, a novel paradigm for unsupervised representation learning from multi-view observations that leverages 3D geometry to learn robust visual representations from limited data. Central to our methodology is Distillation with Feature Fields, which performs bidirectional distillation between a radiance field and a randomly initialized image encoder. We show that our framework successfully learns multi-view consistent semantic representations from a small collection of images without any augmentation or momentum encoders. The learned representations achieve strong downstream performance on 2D and 3D multi-view segmentation across a variety of scenes with no additional fine-tuning. Our approach demonstrates that learning from structural priors yields robust representations with drastically reduced data requirements.

---


### 21. [AnaMorph: Efficient Analog-Initialized Latent Transport for Probabilistic Downscaling across Regional Domains](https://arxiv.org/abs/2612.23252)

**<font color=#1a73e8>作者：</font>** Ophélia Miralles, John Bjørnar Bremnes, Aram Farhad Shafiq Salihi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Operational global forecasts preserve synoptic evolution but do not resolve kilometer- scale regional structure. We introduce AnaMorph, an analog-initialized transport model that retrieves complete historical regional residuals from similar global states and adapts them to the current conditions. Atmospheric residuals are represented on a compressed latent space, where the generative model is trained, then a shared decoder reconstructs fields on the native grid using high-resolution terrain and land-cover information, including elevation, roughness, water, vegetation and urban fractions. We train the same model over several regional analysis datasets across Europe with different geometries, resolutions and update frequencies. Individual members sampled from the analog bank recover organized frontal, orographic and convective structures while remaining consistent with the large-scale circulation. The complete training chain uses 3840 GPU-hours over approximately 30 accumulated hours of wall time, and a 20-member regional ensemble takes less than five minutes to generate on one GPU. AnaMorph provides a fast route from operational global forecasts to probabilistic, analysis-like regional fields across heterogeneous European domains.

---


### 22. [BRUSH: Bottleneck Retrieval Using Stain-level Human-interpretable concepts](https://arxiv.org/abs/2612.23259)

**<font color=#1a73e8>作者：</font>** Sebastian Musiał, Michał Szymocha, Matthias Zeppelzauer 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Retrieving molecules from Cell Painting images, and images from molecules, is becoming a standard tool for linking chemistry to cell biology. But a match alone says little: to understand a mechanism or improve a drug candidate, scientists need to know which chemical group causes which cellular change. Current retrieval models cannot answer this, nor let scientists steer the search toward the effect they care about. To make this possible, we introduce BRUSH, which represents molecules and cells in a shared space of interpretable concepts. Each concept has two faces: on the molecular side, it is expressed by chemical fragments, and on the image side, by prototypical cells in a single fluorescence channel. Every retrieval can therefore be traced to the fragments, concepts, and individual cells behind it. Moreover, a scientist can steer the retrieval by removing a fragment from the query molecule or excluding the cells that carry a concept from the query well, and directly observe how the ranking changes. BRUSH outperforms black-box retrieval models while using a fraction of their parameters. On a synthetic screen with predefined causes, it recovers the true fragment, cellular change, and affected cells. Molecule-phenotype retrieval can thus be both accurate and interpretable, making it a practical tool for mechanism discovery and drug design. The code and dataset are available at this https URL.

---


### 23. [AlphaCast: A Diffusion-Based Probabilistic Weather Forecasting System](https://arxiv.org/abs/2612.23267)

**<font color=#1a73e8>作者：</font>** Gyeonghoon Ko, Yegon Kim, Jeongjun Lee 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present AlphaCast, a diffusion-based probabilistic weather forecasting system developed from GenCast. AlphaCast-v0 implements the reference forecasting task in PyTorch with block-wise sparse attention, while AlphaCast-v1 increases processor capacity, expands the variable set, jointly predicts 6- and 12-h states, and changes fine-tuning loss weights. We pool complete forecast trajectories from separately trained models, combining stochastic variability within models with differences between their predictive distributions. We also adapt AlphaCast-v1 to operational GDAPS-KIM analyses and introduce a joint global--regional architecture that couples separate grid--mesh transfers through a shared processor, forecasting globally at \(0.25^\circ\) and over East Asia at \(0.125^\circ\). On 24 ERA5 initialization dates from the 2019 validation year, v1 achieves mean relative reductions of 3.0\% in ensemble-mean root-mean-square error and 3.7\% in continuous ranked probability score against v0, averaged over 83 shared non-precipitation channels and 30 common 12-h lead times. These gains accompany greater underdispersion at short lead times. Three-model v1 pools reduce underdispersion and improve day-5 scores for four representative variables in both 2019 and 2023 with 50 members in total. KIM adaptation reduces errors associated with dataset mismatch; day-5 scores remain higher than with ERA5 training and evaluation, possibly reflecting the shorter KIM fine-tuning record. The regional branch reduces wind and temperature errors in the tested fine-scale band relative to the same forecasts reconstructed from a \(0.25^\circ\) grid.

---


### 24. [BCG-FM 2: Poly-Window Contrastive Learning for Estimating Biological Age from Ambient Cardiac Health Sensing](https://arxiv.org/abs/2612.23270)

**<font color=#1a73e8>作者：</font>** Alex Fedorov, Magnus Ruud Kjaer, Haejun Han 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Ambient bed ballistocardiography (BCG) captures mechanical signals from heartbeats, breathing, and body movements during sleep. A foundation model for bed BCG (BCG-FM) showed that frozen features learned from pairs of windows can be used to estimate age. We introduce BCG-FM 2, which extends this approach with poly-view contrastive pretraining across several windows from a user's nights. BCG-FM 2 uses a revised encoder with attention pooling and an updated optimization procedure. For test users aged 18-70, a linear ridge probe on frozen BCG-FM 2 features yields a person-level mean absolute error of 3.27 years. Among test users with at least six nights, BCG-FM 2 reaches BCG-FM's six-night accuracy with just one or two nights, and its error falls further as more nights are averaged. BCG-FM 2 reaches an overall test error of 2.97 years, between the 2.43 and 3.19 years reported in state-of-the-art studies of age estimation from wearable photoplethysmography (PPG).

---


### 25. [Tractable Fragments of Topological Temporal Sequences of Constant-Size Moving Regions](https://arxiv.org/abs/2612.23274)

**<font color=#1a73e8>作者：</font>** Quentin Cohen-Solal  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In this paper, we focus on qualitative temporal sequences of topological information about constant-size moving regions and on the multi-algebra framework from which it is de- fined. We start by identifying properties to simplify the ap- plication of tractability theorems of the multi-algebra frame- work. We then consider the context of topological temporal sequences describing the evolution of constant-size regions at consecutive time points. We show that unlike the context of variable-size regions, there are (large) algebraically tractable fragments containing all basic relations.

---


### 26. [Tractability of Multi-Scale Mereological Relations](https://arxiv.org/abs/2612.23278)

**<font color=#1a73e8>作者：</font>** Quentin Cohen-Solal  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In this paper, we formalize multi-scale mereological relations and study the tractability of the satisfiability decision for qualitative constraint networks based on such relations.

---


### 27. [Ask Twice: Turning a Frozen Quantile Forecaster into a Path Generator](https://arxiv.org/abs/2612.23306)

**<font color=#1a73e8>作者：</font>** Vladimir Poludnyakov, Alexey Zaytsev  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time-series foundation models forecast each future step separately, as a set of quantiles, but many decisions depend on the whole path: whether a peak crosses a limit or when it comes. Training-free methods couple the steps with a dependence estimated from the history, which ignores what the model expects for the coming horizon. We propose AskTwice, a training-free adapter that queries the frozen model twice, on the series and on its first differences. If two neighboring steps are each uncertain but their difference is not, they must move together, so the two forecasts give a target correlation for every pair of neighboring steps; the sampler keeps the forecast marginals and costs one extra forward pass. On targets observed after the release of every model we use (32 sources) and with 96 observations of history, AskTwice lowers the CRPS of the path maximum by 30% against the historical AR(1) copula, and by 15.5% against the same sampler fed with the historical correlation, which isolates the second query. The second query improves the paths of five forecaster architectures, and with TimesFM-3, AskTwice outperforms the trained path generator PathFM-300M on fps-bench.

---


### 28. [Forecasting AI Adoption Across U.S. States](https://arxiv.org/abs/2612.23309)

**<font color=#1a73e8>作者：</font>** Khandker Sadia Rahman  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As Artificial Intelligence (AI) adoption expands across sectors, understanding where and how adoption occurs has become an important research and policy question. However, AI adoption forecasting remains largely underexplored, partly due to the limited availability of timely and geographically detailed adoption data. The United States (U.S.) Census Bureau's Business Trends and Outlook Survey (BTOS) recently began tracking AI use across businesses, providing a new opportunity to study AI adoption dynamics at a fine geographic scale. In this paper, we formulate state-level AI adoption as a temporal forecasting problem and present, to the best of our knowledge, one of the first model-based approaches for forecasting AI adoption across U.S. states. We further use graph-derived features to capture cross-state adoption patterns and evaluate their predictive value beyond a state's own adoption trend. Specifically, we evaluate lagged features from national adoption trends, geographically neighboring states, and states with similar workforce composition. Our experiments show that these cross-state adoption features improve forecasting performance over models that rely only on a state's prior adoption values. Combining national, geographic, and workforce-based cross-state features provides the strongest overall performance, while state-level results show that their benefits vary geographically. These findings provide baseline models for AI adoption forecasting and offer insight into how cross-state adoption factors shape adoption dynamics across U.S. states.

---


### 29. [Rate-Constrained Edge Metadata for Sender-Receiver Generative Video Super-Resolution](https://arxiv.org/abs/2612.23313)

**<font color=#1a73e8>作者：</font>** Jiaqi Guo, Mingzhen Li, Haohong Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world television and streaming pipelines often deliver compressed HD video to increasingly capable displays, making video super-resolution (VSR) both practically important and fundamentally ambiguous. Many generative VSR methods are formulated as receiver-only reconstruction, requiring the model to infer missing high-frequency structures from degraded pixels alone. We propose MetaVSR, a rate-accounted sender--receiver collaborative framework that transmits compact structural edge metadata as bitrate-constrained side information for generative VSR. MetaVSR builds on a one-step video diffusion transformer and encodes both the low-quality video and transmitted metadata through the native 3D VAE, enabling token-level fusion within the original DiT attention blocks without additional control branches. We further introduce a rate-aware Canny edge metadata selection strategy that allocates metadata bits to structurally challenging regions, and evaluate reconstruction quality under matched total transmission budgets that include both compressed video and metadata. Across five public VSR benchmarks, MetaVSR shows that budgeted sender-side structural metadata can improve reconstruction over the receiver-only DOVE-5B baseline, increasing PSNR by 1.03 dB and SSIM by 0.055 on average while using a smaller 2B backbone. On MetaSPS, our rate--distortion evaluation shows approximately 20\% rate saving under light-noise degradation and more than 50\% under heavy-noise degradation compared with a no-metadata generative baseline. These results support bitrate-efficient VSR with Canny edge metadata within the evaluated DOVE/CogVideoX receiver family; the allocation benefit depends on the total budget and degradation.

---


### 30. [Guarding Agentic Conversations: Safety based Guard Models and Multi-Label Benchmark for Realtime Agent-to-Agent Traffic](https://arxiv.org/abs/2612.23324)

**<font color=#1a73e8>作者：</font>** Ray Joseph, Pranav Narayanan Venkit, Vaibhav Vats 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents increasingly negotiate, delegate and transact across organizational boundaries, introducing risks beyond conventional content safety. Existing guards primarily judge isolated messages against fixed harm taxonomies, overlooking contextual violations and tenant-specific policies. We introduce A2X-MultiLabel, a multi-label benchmark for agent-to-agent conversations spanning privacy, behavioral integrity and coordination failures. We also introduce A2X-Semantic-Guard, a family of guard models that evaluate each message in session context, with branched architectures that support independently editable policies. Our best guards achieve more than twice the micro F1 of a hosted general-purpose decision model, with over twentyfold fewer false alarms at comparable message-level detection rates. These findings highlight the importance of contextual, multi-label and policy-conditioned guarding for agentic traffic.

---


### 31. [Seeing Between the Lines: Measuring Visual Similarity from Text Alone](https://arxiv.org/abs/2612.23330)

**<font color=#1a73e8>作者：</font>** Dana Levin, Tomer Morad, Dafna Shahaf  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal embedding models align images with their textual descriptions, suggesting that they should also capture visual similarity between texts. Surprisingly, we show that this is often not the case: existing models struggle to distinguish visually consequential changes from textually specific but perceptually minor details. We formalize this capability as a new task, visual similarity between texts, and introduce VISTA (Visual Similarity from Text Alone), a large-scale contrastive benchmark targeting common failure modes. We further present VISTA-CLIP, which substantially improves performance on the task while preserving CLIP's existing visual-semantic capabilities.

---


### 32. [Targeted Test Generation for Uncovering Cell-Embedded Hardware Trojans](https://arxiv.org/abs/2612.23340)

**<font color=#1a73e8>作者：</font>** Raghul Saravanan, Sudipta Paria, Swarup Bhunia 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Hardware Trojans (HTs) pose a significant threat to the security and trustworthiness of integrated circuits. Traditional HT detection techniques primarily target malicious logic introduced at the Register-Transfer Level (RTL) or gate-level netlist. Recently, a new threat has emerged in which HTs are embedded within compromised standard-cell implementations, allowing the gate-level netlist to remain structurally legitimate while malicious behavior remains hidden inside the cells. Such Trojans are difficult to detect using conventional RTL- and gate-level detection techniques, as they do not explicitly target intra-cell behavior. To address this challenge, we propose a cell-aware test-generation framework for detecting cell-embedded HTs. Our proposed methodology identifies rare intra-cell conditions and employs Boolean satisfiability (SAT) to derive feasible cell-input conditions for activation. It employs directed Automated Test Pattern Generation (ATPG) to generate design-level test patterns followed by compatibility-based pattern compaction. We evaluate our proposed methodology across a diverse set of benchmark designs. Experimental results demonstrate an average Trojan coverage of 97.6%, substantially outperforming random simulation, test generation, and existing HT detection techniques under the evaluated threat model for cell-embedded HTs.

---


### 33. [Non-Deterministic Planning with Axioms](https://arxiv.org/abs/2612.23362)

**<font color=#1a73e8>作者：</font>** Connor Little, Christian Muise  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Many extensions to modelling automated planning problems have been developed to help researchers solve more complex and expressive problems. Two such extensions are the introduction of non-determinism and derived variables (axioms). We further introduce \textit{\sys}, a new planner capable of handling both of these extensions. We introduce a suite of 7 novel benchmarks that involve both non-determinism and axioms based on combinatorial games and modifications of existing benchmarks to help test our implementation and compare \sys with other planners capable of handling the same formalism: Paladinus and MyND. Our planner outperforms the others across most domains, with notable exceptions where \sys fails. Additionally, we motivate the need for these problems by showing that equivalent domains without axioms yield far poorer performance across the board, with exceptions where axioms are used as one-to-one replacements.

---


### 34. [Rollout or Routine? A Frozen V-JEPA Predictor versus Workflow Priors for Surgical Step Anticipation](https://arxiv.org/abs/2612.23371)

**<font color=#1a73e8>作者：</font>** Luis Gerardo Rodriguez Garcia, Sebastian Morelli Moreno, Marien Escobar Gomez 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Latent world models such as V-JEPA pair a video encoder with a predictor trained to fill in masked regions in representation space. We ask whether the frozen predictor of a general-purpose video model carries information about how a surgical procedure will unfold, beyond the encoder and beyond the procedure's own script. On GraSP (13 robot-assisted radical prostatectomies, 21 steps), we anticipate the step under way 30 s, 2, 5 and 10 min ahead. Attentive probes with one shared recipe read four frozen feature sets: V-JEPA 2.1 encoder tokens, encoder plus predicted future tokens, a token-matched control with predictor outputs at observed positions, and InternVideo2. They are compared with label-only workflow priors that use the recognized or the ground-truth current step, under a decision rule fixed before probe training (exact paired sign-flip tests over procedures). On fold 1 $\leftrightarrow$ fold 2, future predictor tokens change macro-F1 by less than one point at every horizon, as does the token-matched control. The primary comparison is inconclusive. No frozen video arm beats the best label-only prior that knows the current step, which leads by at least 26 and 12 points at 30 s and 2 min. From 5 min the comparison is inconclusive. Post hoc, given the ground-truth current step and its timing, video features add about 7 points at 5 and 10 min and then beat the prior.

---


### 35. [Anchor Tracking and Prediction with Triplane Channel-to-Spatial Mapping for Dynamic Gaussian Splatting Compression](https://arxiv.org/abs/2612.23390)

**<font color=#1a73e8>作者：</font>** Birendra Kathariya, Tsung-Wei Huang, Dae Yeol Lee 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Triplane-based solutions have emerged to model 3D Gaussian Splatting (3DGS) scenes while emphasizing compactness for practical, real-world deployment. However, existing solutions lack a mechanism to effectively capture temporal motion dynamics in a scene. To address this limitations, we introduce three key contributions: (1) We propose anchor moving which allows the positions of a sparse set of anchors to be adapted based on temporal motion in the scene; (2) We further propose a position prediction scheme to exploit temporal redundancy, improving the compression efficiency of anchor points; and (3) We propose a pixel-shuffle strategy when packing triplane features into YUV video format, better leveraging spatial and temporal correlations for improved 2D video coding performance. These contributions are implemented in a baseline framework, Triplane-Video based Gaussian Splatting (TVGS). The evaluations on various dynamic 3D sequences demonstrate that our approach achieves significant Bjøntegaard Delta (BD) bitrate savings over the original TVGS baseline, while also outperforming other prior methods.

---


### 36. [From expert elicitation to computable scientific context for connected laboratories](https://arxiv.org/abs/2612.23398)

**<font color=#1a73e8>作者：</font>** Luis F. Schachner, Vinith Thamizhazhagan, Sara Tanenbaum 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Elicitation captures how experts work, why methods are chosen, and what can go wrong. Yet conversations are temporary, and documents often preserve only part of that context. In connected laboratories, automated workflows may complete or recover from failure without retaining enough information to determine whether outputs support the intended scientific decision. We studied five Bioanalysis cases covering protocol interpretation, mass-spectrometry method selection, parallel workflow views, scientific decision-making, and automation failure and recovery. The cases were intentionally heterogeneous, not experimental replications. Retained records were normalized toward reviewable assertions while preserving source, applicability, evidence role, compoundness, and review state. An assertion ledger separates expert communications from their subsequent normalization and modeling. Eligible, status-qualified assertions were projected into a knowledge graph linking decisions, evidence requirements, workflows, capabilities, failures, signals, and provenance, without upgrading their evidentiary status. Elicitation designs exposed complementary context: method rationale, conditional choices, evidence-selection guidance, and recovery knowledge. The automation case illustrated why technical completion alone does not establish scientific usability: failure, recovery, and surviving records may be visible to different observers. We propose a scientific transfer package and operational-validity framework that distinguish intended work, candidate realization, observed execution, review, and scientific interpretation. Together, the ledger, graph, and framework offer an initial trust architecture for incorporating expert feedback into connected laboratories without making representations more authoritative than their sources. Future work should test it across a real transfer or execution boundary.

---


### 37. [Horizon-Adaptive Residual Learning for Multi-Horizon Phycocyanin Forecasting](https://arxiv.org/abs/2612.23418)

**<font color=#1a73e8>作者：</font>** Md Abu Taher, Md Nazmul Kabir Sikder, Farah Ferdaus  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Phycocyanin fluorescence serves as a continuous indicator of cyanobacterial biomass, with multi-horizon forecasting aiding early bloom detection and water treatment planning. Long-term prediction presents challenges due to diminishing dependence between current and future states as lead time increases. This study redefines multi-horizon phycocyanin forecasting as a residual estimation problem: each model predicts the deviation of the future value from the most recent observation, inherently maintaining persistence. We evaluate direct and residual variants of Random Forest, XGBoost, and LightGBM models; introduce the Horizon Conditioned Residual (HCR)-LightGBM, which shares residual structure across different lead times by incorporating lead time as an input; and propose the Horizon Adaptive Residual Persistence (HARP) Ensemble, combining persistence, seasonal climatology, and HCR-LightGBM using non-negative weights optimized on validation data. Experiments utilize 15-minute interval records from two USGS stations near Houston, Texas, at six forecast horizons ranging from 12 hours to 10 days. Relative to the best-performing direct models, residual and hybrid methods decrease the mean root-mean-square error (RMSE) by 19.57% at Station A and 27.03% at Station B. Additionally, they maintain positive $R^2$ values at longer horizons where direct models often exhibit negative values. The best forecasting method remains station- and horizon-dependent.

---


### 38. [Every Pose That Fits: Registering Close-Range Partial Views](https://arxiv.org/abs/2612.23420)

**<font color=#1a73e8>作者：</font>** Elias De Smijter, Renaud Detry, Christophe De Vleeschouwer  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present an estimator that predicts the set of all poses at which a close-range partial view of an object fits its CAD model, rather than a single pose. Such sets arise when extended reality (XR) headsets anchor virtual content by registering the model to their depth sensor's partial point cloud. Up close, beyond symmetries, which make only the orientation ambiguous, repeated structure can make the location ambiguous too. A flow matching model, trained with labels redrawn from the exact fits of each view, generates pose samples spread over this set, and a short point-to-plane fit makes each one precise. We also introduce a synthetic benchmark of sheet-like objects in which this set is known for every view. On held-out objects, 94% of our samples are valid registrations, against at most 65% for learned baselines and 48% for multi-start ICP, whose wider coverage comes from fits that sensor noise alone admits.

---


### 39. [NeMo Safe Synthesizer: Multimodal Synthetic Time Series Generation for Sensitive Data](https://arxiv.org/abs/2612.23422)

**<font color=#1a73e8>作者：</font>** Sean T. Yang, Nina Xu, Marjan Emadi 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Sequential datasets that combine structured events and natural language support industrial forecasting, workflow modeling, and agentic AI, but sensitive content often prevents their reuse. We present NeMo Safe Synthesizer, an open-source library for generating ordered mixed-type records under a shared schema. It jointly models numeric, categorical, and free-form text fields, preserves within-entity order, and supports training and generation in customer-managed environments. Because customer use cases involve sensitive data, the associated datasets and evaluation outcomes are confidential. We therefore use two public datasets to provide reproducible evidence of technical performance and the intended application workflow. TimeMMD evaluates forecasting utility across diverse real-world domains, while the Action-Based Conversations Dataset (ABCD) demonstrates how practitioners can transform sensitive sequential data into synthetic training data for downstream model development. On TimeMMD, Safe Synthesizer provides the best synthetic-data utility in nine of ten domain-region series and across all three forecasters. Mixed-type generation also outperforms the numeric-only ablation in nine series and for every forecaster. On ABCD, models trained only on synthetic conversations retain 90.4% of combined downstream utility. The privacy audit finds no exact replay of a complete training conversation, and model sweeps expose distinct privacy-utility operating points. Targeted synthetic enrichment improves downstream utility in all 12 action-state-tracking and 11 of 12 cascading-dialogue conditions. These results demonstrate the feasibility of generating useful mixed-type sequential data from sensitive records while balancing utility, privacy exposure, and deployment constraints.

---


### 40. [Agentic AI for Real-World Evidence-Driven Eligibility Optimization in Clinical Trials](https://arxiv.org/abs/2612.23428)

**<font color=#1a73e8>作者：</font>** Xiaodi Li, Sai Vuruma, Sunyang Fu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Objective: To develop and evaluate an agentic AI framework for optimizing clinical trial eligibility by integrating protocol information, real-world feasibility, and treatment-outcome heterogeneity, using Alzheimer's disease trial NCT00428389 and Mayo Clinic data. Methods: We adapted the trial to longitudinal medication trajectories, defining donepezil-only, donepezil-to-rivastigmine switching, and rivastigmine-only cohorts. Criteria were classified as strict inclusion, strict exclusion, confounder, or operational/drop using protocol information, clinical knowledge, observability, and physician review. We assessed 25-week adverse events using propensity-score matching and adjusted Cox models. Given nonsignificant overall associations, a heterogeneity of treatment effect (HTE) Optimization Agent identified clinically interpretable predicted-benefit and predicted-risk eligibility subgroups. Results: Overall associations were nonsignificant for switching (HR 1.014, 95% CI 0.572-1.800; P=0.9613) and rivastigmine-only treatment (HR 1.068, 95% CI 0.848-1.345; P=0.5777) versus respective donepezil-only controls. After optimization, switching was associated with lower adverse-event hazard in the predicted-benefit subgroup (HR 0.434, 95% CI 0.205-0.917; P=0.0287) and higher hazard in the predicted-risk subgroup (HR 2.608, 95% CI 1.147-5.930; P=0.0222). Rivastigmine-only treatment showed similar patterns: lower hazard in the predicted-benefit subgroup (HR 0.405, 95% CI 0.198-0.827; P=0.0132) and higher hazard in the predicted-risk subgroup (HR 1.449, 95% CI 1.040-2.018; P=0.0282). Conclusion: Agentic AI can integrate protocol knowledge, real-world feasibility, and treatment heterogeneity to generate interpretable eligibility strategies. Optimized subgroups are hypothesis-generating and require independent prospective validation.

---


### 41. [A multi-region AIS dataset with temporally aligned maritime context for vessel trajectory forecasting](https://arxiv.org/abs/2612.23444)

**<font color=#1a73e8>作者：</font>** Kun Ma, Qilong Han, Xiao Han 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Automatic Identification System (AIS) archives record maritime traffic at scale, but few are released as forecasting-ready datasets with fixed splits, multiple prediction horizons, sample-aligned context and auditable quality control. We present MARIS-Forecast, a multi-region AIS dataset for context-aware vessel trajectory forecasting, built from four public sources covering Danish, United States, Greek and Norwegian waters. One shared pipeline normalises schemas, filters invalid reports, resamples trajectories to a 20-second grid, splits by vessel and attaches per-sample context. Two tracks pair 10 min of history with a 10 min future, and 30 min with a 60 min future. A stable identifier links each window to its trajectory arrays, environmental rasters and signed-distance fields, shoreline vectors, social neighbours, and anchor-time weather, sea-state, port and traffic fields. The short-term track draws on 9,855 vessels and 42,536 trajectory segments, the long-horizon track on 4,156 vessels and 10,500 segments; the cleaned segments and a window-to-segment mapping are also released for assessing sample dependence. An OpenStreetMap temporal-consistency audit flags every window; the recommended view retains 326,316 of 330,000 short-term and 99,191 of 106,857 long-horizon samples.

---


### 42. [CHASER: Consistent Human-Anchored Metric Reconstruction of People, Scene and Camera with Motion Priors](https://arxiv.org/abs/2612.23448)

**<font color=#1a73e8>作者：</font>** Zhiyin Qian, Siwei Zhang, Bharat Lal Bhatnagar 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Jointly reconstructing human motion, scene geometry, and camera trajectories from monocular video in a common metric world frame remains challenging. Despite recent progress, existing methods struggle to simultaneously achieve accurate, metric-scale human-scene reconstruction, plausible motion, and faithful image alignment. The scarcity of jointly annotated human-scene data further motivates effective exploitation of complementary geometric, human, and motion priors. We therefore present CHASER, a two-stage framework designed to preserve the strengths of these priors while leveraging their complementary information to overcome their individual limitations. First, we introduce a human-prompted scene reconstruction module that conditions a frozen scene reconstruction backbone on pretrained human features to improve human-scene relative placement; we further leverage estimated human bodies as metric references to recover scene scale through robust, training-free fitting, avoiding learned scale prediction from limited training data. Second, we incorporate a generative motion prior trained on large-scale motion capture data to recover plausible world-space motion. Finally, a learned fusion mechanism combines generated motion with image-aligned observations, while scene-aware guidance encourages physically plausible human-scene interactions. Our framework recovers humans, scene, and camera in a unified metric world frame, producing a consistent reconstruction that is accurate, temporally plausible, and aligned with the input video. Extensive experiments demonstrate substantial improvements in human motion reconstruction and metric scene accuracy over existing approaches.

---


### 43. [TV-GS: Triplane Video-based Dynamic 3D Gaussian Splatting Representation for 2D Video Coding](https://arxiv.org/abs/2612.23454)

**<font color=#1a73e8>作者：</font>** Birendra Kathariya, Dae Yeol Lee, Tsung-Wei Huang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) enables high-quality free-viewpoint rendering of volumetric video but transmitting 3DGS information efficiently is challenging. It is difficult to exploit spatial and temporal redundancies in the millions of independent Gaussians, each with separate attributes, that represent dynamic scenes. To address this, we propose Triplane Video-based 3DGS (TV-GS). TV-GS is an anchor-based neural Gaussian framework compatible with 2D video codecs. TV-GS uses anchor positions, triplanes, and lightweight Multi-Layer Perceptrons (MLPs) to represent the appearances and locations of neural Gaussians relative to their anchors. For dynamic scenes, 3DGS information is organized into 2D planes to form triplane videos that capture the scene's structure and motion over time. TV-GS enables spatial and temporal redundancies to be efficiently leveraged using standard 2D video compression, making it a practical and deployable solution for volumetric video streaming.

---


### 44. [No Single Lens on Uncertainty: How Decision-Makers Vary in Their Use of Uncertainty in Environmental Maps](https://arxiv.org/abs/2612.23475)

**<font color=#1a73e8>作者：</font>** Petra Kuhnert, Sarah Hartman, Sevvandi Kandanaarachchi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Despite growing emphasis on uncertainty quantification for risk-based decision-making, the practical value of communicating uncertainty through visualisation in spatial applications remains underexplored. While many uncertainty visualisation methods have been proposed, it is unclear how effective these visualisations are in professional practice and sense-making, where material must be interpreted, judged and acted upon. Using an environmental case study of sediment pollutants in the Great Barrier Reef (GBR), we examined expert decision-making using conventional (univariate) and uncertainty-aware (bivariate) maps generated with the R package Vizumap. Thirty-nine participants from diverse professional roles provided perspectives on how uncertainty information is incorporated into decision-making. Quantitative and qualitative responses were analysed using statistical and content analysis methods, respectively. Results revealed that visualisation preferences varied among respondents, with just over half (54\%) reporting that uncertainty information was useful for decision-making. Qualitative responses highlighted that cognitive load, decision context, and familiarity with statistical concepts impacted decision-making. Preferences also shifted in some instances where map patterns were more variable, suggesting that both the characteristics of the visualisation and domain knowledge can influence decision-making. Overall, the findings indicate that uncertainty visualisations are not interpreted uniformly and that accounting for multiple user perspectives during visualisation design may support more informed decision-making.

---


### 45. [C-Looped-DiTs: Compressed Looped Diffusion Transformers for Efficient Text-to-Image Synthesis](https://arxiv.org/abs/2612.23492)

**<font color=#1a73e8>作者：</font>** Shufan Li, Akash Gokul, Konstantinos Kallidromitis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Looped Diffusion Transformers (Looped-DiTs) have shown considerable potential in text-to-image generation tasks. By iteratively applying the same transformer blocks in a recurrent manner, a looped diffusion transformer can generate higher-quality images than vanilla diffusion transformers by progressively refining its own internal representations before making a final prediction. Despite their strong performance, Looped-DiTs are inefficient, as each extra loop adds new compute overheads. To address this challenge, we propose Compressed Looped Diffusion Transformers (C-Looped-DiTs). Instead of looping all tokens directly, C-Looped-DiTs compress the image tokens before the loop operation and decompress them after the loop operation, greatly reducing the computational overhead of each additional loop. The compression modules employ an entropy-based region grouping policy that prioritizes compressing low-complexity regions that benefit little from extra looped refinement passes. Using Looped-DiT-B/16 as the base model, C-Looped-DiT-B/16 achieves comparable performance on text-to-image generation benchmarks such as GenEval, DPG and SpatialGenEval while reducing the total compute by 40% during sampling. These results establish C-Looped-DiT as an effective and efficient method for building image generation models.

---


### 46. [QIFSXAI-CGM: Reliability-Aware Quantum-Inspired Feature Selection for Glucose Estimation and Glycemic State Classification from Multimodal Wearable Signals](https://arxiv.org/abs/2612.23494)

**<font color=#1a73e8>作者：</font>** Md Shohel Rana, Tanoy Debnath  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Accurate glucose estimation from wearable physiological signals remains challenging, particularly in underrepresented glycemic ranges. Conventional feature-selection methods primarily optimize aggregate predictive performance, potentially overlooking substantial errors at glycemic extremes. This study introduces QIFSXAI-CGM, a reliability-aware quantum-inspired feature-selection framework integrating global and worst-range regression errors, feature redundancy, selector consensus, and modality-aware acquisition burden under an exact feature-budget constraint. Preliminary reliability-aware local-search (RA-LS) experiments on a recorded-group-held-out PhysioCGM-derived benchmark retain 10 of 27 candidate features and achieve a mean absolute error (MAE) of 20.05 mg/dL, compared with 23.31 mg/dL for QIFSXAI-REG and 21.12 mg/dL for mutual-information selection. Worst-range MAE decreases from 65.36 to 51.81 mg/dL relative to QIFSXAI-REG, while a paired recorded-group bootstrap yields an MAE difference of -3.27 mg/dL (95% interval: [-3.87,-2.65]). Direct five-state classification using the selected features achieves a macro-F1 score of 0.734 and a quadratic-weighted kappa of 0.777. Nevertheless, regression predictions remain concentrated within the target glucose range, limiting hypoglycemia recognition. These findings motivate reliability-aware feature selection while emphasizing the distinction between numerical accuracy and glycemic state recognition. Validation of the integrated optimizer, authenticated participant-independent evaluation, and prospective synchronized measurements remain necessary before clinical application.

---


### 47. [Using Metareasoning for Strategy Guidance during Troubleshooting](https://arxiv.org/abs/2612.23505)

**<font color=#1a73e8>作者：</font>** James R. Kirk, Steven J. Jones  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Troubleshooting, the ability to identify and repair faults, is an essential capability of intelligent agents. Existing SoA computational approaches focus on single strategies selected to match the fault class when it is known a priori. To address novel faults, when the class is unknown beforehand, an agent must consider multiple strategies, but selecting the right one is challenging given the unknowns. Inspired by human troubleshooters, we look to metareasoning (reasoning about reasoning) to guide strategy selection. We present an approach to multi-strategy troubleshooting within a cognitive architecture that integrates multiple troubleshooting strategies and implements appraisals to facilitate the metareasoning needed to inform strategy selection and change. We describe the theory of our approach and provide details of the implementation of new metacognitive state appraisals, troubleshooting strategies, and metareasoning. Our initial results show that the approach efficiently solves various novel fault scenarios in the Factorio factory simulation game by using multiple strategies and switching between them when the agent fails to make progress.

---


### 48. [Class-Preserving Cross-Modal Knowledge Distillation](https://arxiv.org/abs/2612.23525)

**<font color=#1a73e8>作者：</font>** Shicai Wei, Luyi Chen, Kaijie Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cross-modal knowledge distillation (CMKD) transfers knowledge between models trained on heterogeneous modalities. Recent methods improve heterogeneous knowledge transfer through adaptive response selection and feature alignment. However, they ignore class-level performance discrepancies between modalities: a globally stronger teacher can still be weaker on specific classes. They also overlook class-structure differences when transferring cross-modal knowledge. Consequently, distillation can improve overall accuracy while degrading individual classes. To address these limitations, we propose Class-Preserving Cross-Modal Knowledge Distillation (CP-CMKD). Student-Adaptive Transfer Calibration uses correctness-aware entropy to focus supervision on misclassified and uncertain samples, while native-model anchoring limits destructive class-space drift. This reduces negative transfer from unnecessary or unreliable cross-modal supervision. Cross-Modal Consensus Distillation extracts shared response and prototype relations instead of directly aligning heterogeneous knowledge. This preserves transferable class structure and reduces negative transfer caused by cross-modal incompatibility. Extensive experiments on multiple benchmarks demonstrate that CP-CMKD improves overall accuracy while reducing the number and severity of degraded classes. The code is available at this https URL.

---


### 49. [SemiColon: Learning Colonoscopy Geometry and Materials from Rendered Supervision](https://arxiv.org/abs/2612.23533)

**<font color=#1a73e8>作者：</font>** Romain Hardy, Lucia Morris, Andrea Dunn Beltran 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing geometry foundation models carry priors from natural scenes that transfer poorly to the colon, but real colonoscopy video lacks the ground-truth labels needed to adapt them. We present SemiColon, a synthetic data pipeline that produces colonoscopy video with both realistic appearance and exact labels. First, we simulate endoscope trajectories through colon segments of CT colonography scans to produce exact depth and camera labels. Second, a video generation model conditioned on this depth produces clips with the appearance of real colonoscopy, but with only approximate geometry. Then, we fit surface materials to the generated frames and re-render each clip on the segmented geometry, giving the training images realistic appearance and exact geometry and material labels. We fine-tune the multi-view geometry model Déjà View on 25,000 SemiColon clips to obtain DV-Colon, which predicts depth, camera poses, relative albedo, and specular highlights from endoscopic video. DV-Colon reduces depth error by 46% relative to the strongest baseline on the C3VD phantom benchmark. On whole synthetic videos, DV-Colon's camera trajectory error is 11.9 mm, against 47.0 mm for the next best model. We further evaluate geometry by inverse rendering of synthetic deforming scenes, where DV-Colon's predictions recover tissue motion with an error of 1.2 mm, against 3.2 mm from VGGT-$\Omega$'s predictions. Physically based synthetic data thus offers a practical route to geometry foundation models in domains without real labels.

---


### 50. [Automated Auditing: Expanding Independent Oversight of Frontier AI Companies](https://arxiv.org/abs/2612.23541)

**<font color=#1a73e8>作者：</font>** Joshua C. Yang, Catherine Ge-Wang, Addie Foote 等 46 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Frontier AI companies are increasingly using AI agents to conduct research, run experiments, and train new models. As AI agents take on more research and engineering work, human auditors face a growing volume of increasingly complex records, including agentic traces of model reasoning, tool calls, and environment outputs. Meanwhile, the rapid pace of AI development means that audit findings can quickly become outdated. How can independent oversight keep pace with frontier AI development?
We propose automated auditing, in which AI agents support or conduct investigations on behalf of independent human auditors. AI agents running within a frontier AI company's infrastructure could examine sensitive internal records and release findings and supporting evidence under agreed disclosure rules. This could expand the capacity of human auditors to examine evidence, investigate more complex claims, and verify safety commitments even in low-trust settings.
We develop a framework for automated auditing and identify five minimum requirements for its credibility: complete, tamper-evident logging, protected access to evidence, reliable AI auditors, reviewable findings, and independence from the audited company. We examine risks and failure modes, including incomplete records, adversarial manipulation, and false assurance.
We outline a research agenda and propose bounded pilots as steps towards continuous, independent oversight of frontier AI development. In the longer term, such oversight could open up new possibilities for strengthening international coordination, broadening democratic participation in shaping AI development, and mitigating the concentration of power in the hands of a few frontier AI companies.

---


> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-288](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
