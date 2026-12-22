# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

---

### 201. [Scale-Dependent Geometry of Language: From String Metrics to Spherical Similarity and Hyperbolic Macro-Structure](https://arxiv.org/abs/2612.32580)

**<font color=#1a73e8>作者：</font>** Oleg Kiselev  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Natural language representations typically use a single metric space -- Euclidean or spherical -- regardless of granularity. We test a scale-dependent geometry hypothesis: optimal text geometry shifts from edit metrics (orthography, morphology), through spherical geometry (words, sentences), to hyperbolic geometry at macro-document scales. We evaluate four fixed corpora -- English (EN; 1,256 articles, plus 5 disjoint folds) and Russian (RU; 556 articles) Wikipedia, OpenAlex scientific papers (963 articles, 7,318 citations), and 261 non-Wikipedia Rhetorical Structure Theory (RST) documents across 22 genres (GUM) -- alongside UniMorph, STS-B, SimLex-999, and AntSynNET. Across equal-dimension manifolds ($\mathbb{E}^d$, $\mathbb{S}^d$, $\mathbb{RP}^d$, $\mathbb{H}^d$, $\mathcal{M}^d_\kappa$), we pair direct graph embeddings (Contour A) with equal-capacity probes over five frozen (non-fine-tuned) transformers scaling 11M-335M parameters (Contour B). Edit distance leads at the micro-scale (AUC = 0.999-1.000) even against 335M encoders (0.570 on typos). Flat similarity graphs -- including BM25 paragraphs and abstracts -- remain spherical ($\kappa^* > 0$ across all four corpora). Curvature turns negative at hyperlinks ($\kappa^* \in [-4.5, -1.8]$, 5/5 EN folds; $-2.63$ RU), citations ($-0.54$ at $d=8$; $-1.05$ at $d=4$), and single-document RST trees ($-3.89 \pm 0.24$, 20/20 docs). Contrasting both contours exposes a distortion-vs.-noise regime: $\mathbb{H}^d$ cuts distortion 30-38% on observed trees ($\mathrm{Dist} \approx 0.06\text{--}0.19$), while bounded $\mathbb{S}^d$ better regularizes noisy unseen-document predictions even at 335M ($\mathrm{Dist} \approx 0.36\text{--}0.48$).

---


### 202. [Message-Dependent Decryption Failure and an Equivariant Decoder for HQC-1 under Model 2](https://arxiv.org/abs/2612.32581)

**<font color=#1a73e8>作者：</font>** Joshua Bauer, Aurélie Duriez, Christophe Tommasini  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Under the correlated-hypergeometric Model 2 of HQC v5.1, we certify a separation between fixed-message and average decryption failure for the HQC-1 reference decoder. For a public fixed message the failure probability is at least $1.0463\times 10^{-38}$. The mean over uniform messages is between $1.7448\times 10^{-40}$ and $2.2897\times 10^{-39}$. With the same code and reference Reed-Solomon decoder, a translation-equivariant nearest-neighbor rule in each inner block gives a full failure probability (failure to recover the transmitted message after concatenated decoding) between $2.26456\times 10^{-40}$ and $2.26410\times 10^{-39}$ for every message. This upper bound is below the HQC-1 cutoff in Table 8 and the Model 2 value in Table 16 of the HQC v5.1 specification. The original worst-message failure probability exceeds the modified one by a factor greater than $4.62$ under Model 2. We also prove a pointwise message-translation identity, which makes the modified PKE failure probability independent of the message at each key. The quantitative bounds use Model 2. The actual HQC noise law and KEM correctness require separate analysis.

---


### 203. [Fractal learning resolves tumor microenvironments across spatial scales](https://arxiv.org/abs/2612.32586)

**<font color=#1a73e8>作者：</font>** Song Wang, Konstantinos Tsingas, Mufan Qiu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multiplexed imaging captures the molecular heterogeneity of complex tissue structures across biological scales. Most computational methods depend on cell segmentation or analyze tissue at a single scale, obscuring how fine molecular patterns relate to broader spatial neighborhoods and tissue phenotypes. Here we present FractalTME, a segmentation-free, self-supervised generative model that uses fractal learning to recursively reconstruct nested image regions, linking subcellular distributions to local tissue architecture. Across four imaging mass cytometry and CODEX cohorts comprising 1,247 clinically annotated patients, FractalTME recovered withheld protein markers more accurately than state-of-the-art image encoders, while its representations enhanced the prediction of cell, spatial niche, and patient-level phenotypes. In breast cancer, FractalTME identified HER2-rich local microenvironments associated with shorter overall survival, including in clinically HER2-negative, PAM50 Luminal A tumors. FractalTME offers a multiscale framework for decoding tumor tissue landscapes directly from high-dimensional spatial proteomics data.

---


### 204. [Avatars as a Medium for Anonymized Sharing of Personal Testimonials. Perceived Authenticity, Empathy, and Prosocial Outcomes](https://arxiv.org/abs/2612.32594)

**<font color=#1a73e8>作者：</font>** Anne Bartsch, Simon M. Luebke, Lea Teders 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> We explored the potential of avatars as an anonymized mode of communication that combines naturalistic verbal and nonverbal expression with a protective layer of identity. In a 2x2 between-subjects experiment, participants viewed personal testimonials of individuals with stigmatized experiences (sex work or homelessness). Personal testimonials were presented either as video recordings of the original human protagonists or by an AI avatar performing the same verbal and nonverbal message. This allowed us to assess effects of avatar-mediated testimonials compared to video-mediated testimonials on communication outcomes. Avatars were rated lower on perceived authenticity and empathy, but message acceptance and prosocial attitudes did not significantly differ. However, avatar-mediated communication had negative indirect effects on message acceptance and prosocial attitudes via perceived authenticity and empathy. These effects were not moderated by attitudes toward AI. Based on these findings, practical and ethical implications for avatar-mediated communication and anonymization of vulnerable protagonists are discussed.

---


### 205. [Small Hyperbolic Blocks, Direction-and-Magnitude Optimization, and Brier Scores for Embedding Hierarchies](https://arxiv.org/abs/2612.32595)

**<font color=#1a73e8>作者：</font>** Bram Cohen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hyperbolic space, a non-Euclidean geometry in which volume grows exponentially with distance, has become the standard setting for embedding hierarchies such as taxonomies and lexical databases. We explore how far this idea can be pushed by changing how hyperbolic embeddings are built and trained, rather than by adding model complexity. Three changes do most of the work. First, instead of placing each item in a single hyperbolic space, we split its vector into many small hyperbolic spaces of four or five dimensions each, which does far better than one large space with the same number of parameters. Second, we train the direction and the magnitude of each small space separately, since the two play very different roles in hyperbolic space. Third, we train the model's probabilities on their Brier score in place of the usual log loss, which cuts the remaining error roughly in half at small sizes and is not specific to geometry. On standard WordNet benchmarks these methods give material improvements over the best published results at the same number of parameters per item: at ten numbers per noun, for example, the average rank of a noun's true ancestors falls from 1.46 to 1.05. We release complete code for the main results.

---


### 206. [Reinforcement Tractography: a Hybrid Approach for Robust Segmentation of Complex Fiber Bundles](https://arxiv.org/abs/2612.32600)

**<font color=#1a73e8>作者：</font>** Ryan P. Cabeen, Arthur W. Toga  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We develop and evaluate a novel hybrid tractography algorithm for improved segmentation of complex fiber bundles from diffusion magnetic resonance imaging datasets. We propose an approach inspired by reinforcement learning that combines the strengths of both probabilistic and deterministic tractography to better resolve pathways dominated by crossing fibers. Given a fiber bundle query, our approach first explores an array of possible pathways probabilistically, and then exploits this information with streamline tractography using globally optimal fiber compartment assignment in a conditional random field. We quantitatively evaluated our approach in comparison with deterministic and probabilistic approaches using a realistic phantom with Tractometer and 88 test-retest scans from the Human Connectome Project. We found that the proposed hybrid method offers improved accuracy with phantom data and more biologically plausible topographic organization and higher reliability with in vivo data. This demonstrates the benefits of combining tractography approaches and indicates opportunities for integrating reinforcement learning strategies into tractograpy algorithms.

---


### 207. [Theorem Reuse and the Language of a Formalization](https://arxiv.org/abs/2612.32601)

**<font color=#1a73e8>作者：</font>** Michael Alexander, Philipp Petersen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can the way a theorem is stated and proved reveal its general value beyond the problem that motivated it? For a theorem in a Lean project, one sign of that wider value is its later inclusion in Mathlib, Lean's shared mathematics library. We ask whether that later decision could have been anticipated from an earlier version of the project. To study this question, we use LeanMine to trace the project declarations mentioned in each theorem's statement and proof and to search for related results in Mathlib. LeanMine uses these relationships to rank candidates for transfer. It gives lower priority to theorems whose statements it can derive by applying an existing Mathlib result in the project. Our comparison rule also uses this proof search and gives priority to theorems in files that import no other file from their project. Across the full lists, LeanMine did better in 17 of 19 projects at placing theorems that later entered Mathlib ahead of those with no recorded transfer. With a budget of up to 100 suggestions per project, LeanMine's lists contained more later transfers in each of the three test groups, but the size of that advantage remains uncertain. In each group the 95% interval for the number of additional transfers included zero. The main failure mode we identified was judging lemmas individually when they moved as a family. In the polynomial Freiman--Ruzsa project, the original ranking penalized lemmas because they used a definition introduced by the project. Mathlib later adopted that very definition together with 59 of those lemmas.

---


### 208. [SlotWorld: A Fast Object-Centric World Model for Robot Learning](https://arxiv.org/abs/2612.32619)

**<font color=#1a73e8>作者：</font>** Liangguang Zhou, Charles Cheng Ji, Tianxing Zhou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> World models let robots plan and learn policies without costly trials on real hardware. Existing world models typically learn dynamics on top of a frozen visual representation that was never trained to be predictable, and are either too slow for policy learning or inaccurate over long horizons. We present SlotWorld, a world model that represents every frame with a few object slots and learns them jointly with their action-conditioned dynamics, predicting hundreds of steps from a single frame. This small object-centric state makes its rollouts up to two orders of magnitude faster than prior world models, fast enough to run as a real-time interactive simulator on a consumer GPU. SlotWorld predicts long rollouts of real bimanual manipulation and dynamics more accurately than prior world models, and makes reinforcement learning in imagination practical. An air-hockey policy trained inside SlotWorld in 29s beats one trained for over 15 hours inside a state-of-the-art video world model. SlotWorld also supports planning and behavior cloning, and renders 3-D scenes better than a recent 3-D world model.

---


### 209. [Spatiotemporal Heat Demand Analysis and Regional Transformer-Level Load Disaggregation for Heat Pumps: Case Study of Styria, Austria](https://arxiv.org/abs/2612.32620)

**<font color=#1a73e8>作者：</font>** Adil Mukhtar, Thomas Schneidergruber, Florian Sebastian Kienhoefer 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Heat pump systems recover heat from diverse sources, contributing to reduced CO2 emissions and improved energy efficiency. In Austria, complex Alpine topography and regional weather variability affect the timing and magnitude of heat pump demand. Simultaneous heat pump operation can increase peak loads, making electrical demand estimation relevant to distribution grid planning and operation. However, direct measurement of individual heat pump loads at scale is limited by data privacy regulations and metering costs. This work develops a regional-scale framework for transformer-level heat pump load disaggregation in an Austrian province. First, a spatiotemporal analysis of more than 450,000 buildings quantifies regional variations in heating demand and energy efficiency across construction periods. Heat demand profiles are simulated using demandlib and converted into heat pump electrical load profiles using corresponding coefficient of performance (COP) values. The simulated profiles serve as target sequences for supervised learning from hourly transformer-level net loads and auxiliary features. A multi-level Mixture of Clustered Experts (MoCE) framework is proposed to account for regional and temporal demand variability. XGBoost, LSTM-based Encoder--Decoder, and adapted BERT4NILM experts are evaluated across 14 regional clusters comprising 36 transformers against their globally trained counterparts using four-fold forward-chaining cross-validation. MoCE-based architectures achieve or share the lowest MAE and RMSE in 13 of the 14 clusters while capturing regional heating demand variability, including in regions where global models exhibit limited predictive capabilities. The results indicate that MoCE improves the estimation of heat pump electrical demand from aggregated transformer-level net loads across different learning architectures.

---


### 210. [Concept-Level Scaling Laws For Medical Text-to-Image Generative Models](https://arxiv.org/abs/2612.32625)

**<font color=#1a73e8>作者：</font>** Stefania Moroianu, Magdalini Paschali, Dennis Hein 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image models may help address data scarcity in medical imaging, but must learn findings from the same limited, imbalanced data they are meant to supplement. A chest radiograph can show multiple findings (concepts) with prevalences differing more than tenfold. How much training each concept needs is unknown. We present, to our knowledge, the first concept-level scaling laws for medical text-to-image generation. We define concept exposure as the number of images showing a concept seen during training, counting repeats. We fine-tune Stable Diffusion 3.5 Medium on eleven nested chest radiograph datasets. Classifiers trained on real radiographs assess how reliably generated images depict each prompted concept (AUROC). For nine concepts, AUROC follows sigmoid curves with exposure (R-squared 0.85 to 0.94). Curves fit to eight training runs forecast three held-out runs (R-squared 0.87 to 0.96). Required exposure does not track prevalence: emphysema (2.2% prevalence) reaches real-image AUROC with one-tenth the exposure required for pleural effusion (29.8%). At lower exposure, conditioning on concept keywords rather than full report impressions yields faster AUROC gains for eight of nine concepts. Within tested budgets, larger datasets offer no consistent advantage over more training on smaller datasets at matched compute. Yet high AUROC does not ensure diversity: synthetic coverage is 0.43 to 0.69 versus 0.75 to 0.93 for real images. Check coverage before using synthetic images for augmentation. These findings make concept exposure a practical unit for planning and forecasting medical generative model training. Code, model weights, and synthetic radiographs will be released at this https URL.

---


### 211. [HyperSense-GS: Sensor Aware Spectral-Angular Gaussian Splatting for Hyperspectral Novel View Synthesis](https://arxiv.org/abs/2612.32626)

**<font color=#1a73e8>作者：</font>** Christopher Thirgood, Simon Hadfield  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hyperspectral novel view synthesis must preserve spatial detail and view-dependent spectral signatures despite wavelength-dependent sensor effects. Existing approaches emphasize latent compression or material dictionaries, but cannot distinguish measurement artifacts from scene errors, which can distort spectra and misdirect where Gaussians are added. We present HyperSense-GS, a sensor-aware Gaussian framework that jointly fits spectral scene appearance and a learned model of the camera response. Each Gaussian decodes a continuous spectrum from view-independent and directional bases, with a shared angular deformation across wavelengths. An anchored observation model maps scene spectra to measurements through learned spectral, radiometric and spatial response. Reliability-weighted spectral errors and boundary support guide Gaussian growth, and a spectral-spatial transformer predicts amplitude-limited image corrections. On BaySpec and Surface Optics scenes, HyperSense-GS ranks first on every metric, improving object-region PSNR over the strongest baseline by 1.63 and 1.04\,dB and lowering cosine-SAM by 11\% and 17\%.

---


### 212. [A Critical Review of Quantum Machine Learning for Remote Sensing: Where Quantum Components Fit and What the Evidence Shows](https://arxiv.org/abs/2612.32658)

**<font color=#1a73e8>作者：</font>** Md Aminur Hossain, Rajeev Ranjan Dwivedi, Vinod K. Kurmi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In remote sensing and Earth observation (EO), classical feature extraction and dimensionality reduction make it difficult to isolate the contribution of quantum machine learning (QML). We review 101 studies available through November 2026 and identify six families of quantum-executable methods. We classify each study by design philosophy, data encoding, architectural placement, EO task, sensor modality, and execution environment. Of the 83 studies assessed in full text, 41 compare a quantum component with a classical replacement at the same position and on the same inputs. Among these comparisons, 19 favour the quantum or hybrid model, two favour the classical model, 12 show comparable results, and eight yield mixed results. None establishes quantum advantage under matched information and resource budgets. Of the 17 studies reporting task results from physical devices, we assessed 13 in full text and four from abstracts alone. Quantum annealers account for 10 of these studies. At 1,000 shots per evaluation and 10,000 shots per second, the estimated device time for one forward pass over a Sentinel-2 tile is about 50 minutes on a compressed feature grid and 140 days for a per-pixel circuit. Among the 14 multisource studies, only one documents direct fusion by a quantum circuit, combining two bands from a single sensor. Under our definition, none documents direct quantum fusion across sensors. We propose a radar-optical flood-mapping benchmark to test whether a quantum circuit improves cross-sensor fusion when a classical operator receives the same features and both are evaluated on geographically held-out events.

---


### 213. [Continuous-Time Unlearning](https://arxiv.org/abs/2612.32662)

**<font color=#1a73e8>作者：</font>** Guangsheng Yu, Yanna Jiang, Minfeng Qi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continuous-time (CT) models use shared dynamics over time, making local retrospective unlearning of a single temporal segment difficult without affecting retained behavior. We find that CT segment unlearning is close to an empirical worst case, with little retain-preserving freedom for local parameter edits. This motivates a prospective design that isolates deletable content from shared parameters in advance. We present CISU (Controlled-Invariant Segment Unlearning), a CT architecture that quarantines designated deletable units in keyed fast-state blocks that the protected slow backbone never reads or learns from. Removing a block therefore provides exact, granular, and constant-cost deletion without changing retained outputs, independent of the integration step size. Our evaluation across six datasets shows that CISU preserves retained utility, while membership-inference attacks return to chance after deletion. CISU also supports data-quality correction, matching clean retraining with $\bigoh(1)$ deletion, while retrospective methods fail to recover the lost utility.

---


### 214. [Assessing Intrinsic Cognitive Load in Immersive Environments using Eye Movement Dynamics: A Data-Driven Approach with a Novel Dataset](https://arxiv.org/abs/2612.32665)

**<font color=#1a73e8>作者：</font>** Tuga Yousif, Abdullah Bulbul  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Accurately assessing intrinsic cognitive load in immersive virtual reality (VR) remains challenging. Many studies treat cognitive load as a single construct, limiting the isolation of mental demands arising from task difficulty. This study focuses on intrinsic cognitive load by systematically manipulating task difficulty while minimizing extraneous demands. The framework incorporates three progressively challenging VR tasks targeting attention, memory, and reasoning. This design enables assessment across different cognitive functions rather than relying on a single task. Eye-tracking and task- performance data were collected from 35 participants. Intrinsic Cognitive load was formulated as a binary classification problem, with task performance serving as an objective proxy. Machine-learning classifiers were evaluated using engineered eye-movement features, while deep-learning models learned temporal representations from raw gaze time series. The best-performing machine-learning configuration, a Random Forest classifier combining correlation-based filtering and ANOVA feature selection, achieved 82.29% accuracy, 80.56% macro-F1, and 0.860 ROC-AUC. The best-performing deep-learning model, a Transformer classifier, achieved 84.53% accuracy, 82.34% macro-F1, and 0.8773 ROC-AUC. These findings demonstrate the potential of eye tracking to estimate intrinsic cognitive load across diverse cognitive tasks and provide a foundation for adaptive VR systems. We also provides an open-source experimental framework and dataset to support reproducibility and future research.

---


### 215. [Multi-Agent Reinforcement Learning for MLIR Compiler Optimization](https://arxiv.org/abs/2612.32670)

**<font color=#1a73e8>作者：</font>** Prakanth Thilakaraj, Gihan R. Mudalige  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine learning-guided compiler optimization has gained increasing attention as an alternative to manually designed heuristics for exploring larger and hardware-dependent optimization spaces. While reinforcement learning (RL) has been explored for individual compiler optimization problems, existing approaches largely formulate optimization decisions independently or within a single optimization space. In this paper, we introduce MARLIR, a new cooperative multi-agent reinforcement learning (MARL) formulation of compiler auto-tuning for MLIR-based compiler pipelines. MARLIR represents the compiler intermediate representation as a graph that captures control-flow and data-flow and uses a GNN to extract its features, which is then used by reinforcement learning agents to predict compiler optimization configurations. Different agent policies can be used for different classes of optimization problems, while a shared critic uses information from the wider program to guide training. The predicted configurations are applied through the compiler's existing transformation mechanisms and then compiled and executed. The measured execution time then directs the reward for training agents. The formulation supports multiple sequential optimization levels, specifically targeting MLIR's lowering pipeline. MARLIR is instantiated in the IREE compiler for tile-configuration prediction of contraction and convolution operations. Separate policies predict structure of the tiles for these operation classes, which are then materialized as IREE transform-dialect tuning specifications. Evaluation on machine learning workloads including AlexNet, VGG16, and ResNet18 demonstrates an end-to-end runtime improvement of up to 2.05x and 1.82x over IREE's baseline compiler configuration on CPUs and GPUs.

---


### 216. [More Statistics, Fewer Updates: Statistics-Driven Continual Detection of AI-Generated Images](https://arxiv.org/abs/2612.32673)

**<font color=#1a73e8>作者：</font>** Hao Wang, Zhangyi Shen, Dong Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual detection of AI-generated images, which aims at absorbing emerging generators while retaining those already seen, has become a critical countermeasure against the misuse of generative models. However, prior studies usually adapt through per-task gradient updates, which cause order sensitivity and catastrophic forgetting while typically requiring costly optimization at every task, thereby hindering real-world deployment. To overcome these shortcomings, we propose a novel statistics-driven framework, i.e., Multilayer Order-robust STatistics (MOST), tailored for continual detection of AI-generated images. Specifically, we integrate frozen multilayer feature extraction, per-task statistic summaries, and closed-form classification into a unified framework, endowing the detector with the capability to absorb new generators without storing past images or overwriting earlier knowledge. Moreover, we elaborate a simple yet effective validation-gated low-rank adaptation that triggers gradient updates only when the frozen multilayer feature fails to handle the task. Extensive experiments on CDDB-Hard and a customized benchmark show that our approach achieves higher detection accuracy with milder forgetting and faster training speed than state-of-the-art methods.

---


### 217. [Beyond the Captured Views: Angular Coverage and Regularization in Per-Texel Spherical Harmonic Textures](https://arxiv.org/abs/2612.32675)

**<font color=#1a73e8>作者：</font>** Danyal Sarfraz, Raja Mubashar Karim, Muhammad Tufail  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In dense captures, interleaved test views stay close to the training cameras. We hold out contiguous camera sectors to measure whether per-texel spherical harmonic (SH) textures still improve on diffuse textures inside a gap in coverage. Both textures use the same mesh, UV atlas, and training photographs. Across 12 arcs in six scenes, the reference degree-3 fit's peak signal-to-noise ratio (PSNR) advantage over diffuse falls by 1.95--5.56 dB from near to far views. A local leverage diagnostic finds poorly supported directions even on frequently photographed patches. On the three original core arcs, a single ridge weight keeps degree 3 ahead of diffuse on all 44 far views. Renders from a Gaussian splatting model trained on the same photographs supply targets inside the gaps. These targets let degree 1 outperform the best photo-only SH fit tested on each of those arcs, with worse LPIPS on Garden. The final asset retains its mesh and UV atlas and uses two textures and a shader.

---


### 218. [IMP-act: JAX-Accelerated Multi-Agent Reinforcement Learning Benchmarks for Scaling Infrastructure Management Planning](https://arxiv.org/abs/2612.32677)

**<font color=#1a73e8>作者：</font>** Daniel Hettegger, Prateek Bhustali, Pablo G. Morato 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Infrastructure management planning (IMP) poses significant challenges for multi-agent reinforcement learning (MARL) due to the complexity of system-level interactions among components, large-scale decision domains, and global signals in objectives and constraints. Existing MARL environments rarely capture all these aspects systematically at the scale necessary for real-world implementation. To address this gap, we introduce IMP-act, a suite of multi-agent environments that model the interaction between maintenance actions and traffic dynamics in multi-component transportation networks under global budget constraints. Implemented in JAX, our environments achieve up to 90x speedup in training time compared to their equivalent NumPy/PyTorch implementations, enabling efficient experimentation at scale. We leverage this computational efficiency to benchmark state-of-the-art MARL algorithms against expert-based heuristic baselines in environments with up to 178 agents. Our results show that MARL methods can outperform the heuristic baselines, especially when agents need to coordinate maintenance actions under finite budgets. However, as the environment size increases, MARL algorithms exhibit greater performance variability and sometimes converge to suboptimal policies. To further examine the limitations exhibited by MARL policies, we introduce a budget-aware action-selection strategy that prioritizes local maintenance actions when the cost of a proposed joint action exceeds the available global budget. This budget-aware policy generally results in higher expected returns compared to the evaluated MARL policies, underscoring remaining challenges and the need for methodological advances in multi-agent learning, particularly under global constraints and network-wide interdependencies. The IMP-act benchmark suite is publicly available at this https URL.

---


### 219. [Pixel Perceiver: Turning Latent Video Diffusion Transformers into Pixel-Space Generators](https://arxiv.org/abs/2612.32684)

**<font color=#1a73e8>作者：</font>** Quan Dao, Mamshad Nayeem Rizve, Prem Seetharaman 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video diffusion models generate in the latent space from a separately trained autoencoder. Therefore, their outputs can never be sharper than what autoencoder reconstructs. Although generating raw pixels removes this ceiling, pixel-space models learn semantics slowly and training pixel video from scratch is extremely expensive. We instead turn a pretrained latent video model into a pixel-space model, keeping its semantic and temporal knowledge while dropping the autoencoder. Our Pixel Perceiver replaces the autoencoder and patch embedding of any latent video diffusion transformer, compressing video patches across time into one order-invariant content token for persistent appearance and a few time-anchored motion tokens for temporal changes at each spatial position. It preserves the backbone's native token layout with a token count independent of video length. Fine-tuned from MiniMax-H3, our model achieves a competitive VBench score of 84.78, outperforming the encoder-free PixelUMM while matching the visual quality of its latent counterpart and improving prompt alignment. Project page: \href{this https URL}{this http URL}

---


### 220. [Document-Grounded Contextualization for Exploratory Data Analysis](https://arxiv.org/abs/2612.32691)

**<font color=#1a73e8>作者：</font>** Ian Thomas, Vidya Setlur  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> While visual analytics tools play an important role in exploratory data analysis (EDA), they often capture what is happening in the data but lack the surrounding context needed to support deeper interpretation. This context is often found in documents, web articles, and reports, which remain largely decoupled from visual analytics workflows. We investigate how an intelligent visual analytics interface can bring document-based context into the flow of exploratory analysis. To this end, we present Nebula, a mixed-initiative research prototype that combines conversational input, direct visualization interaction, and document retrieval to contextualize visual patterns. Rather than relying on natural language alone, Nebula employs user utterances together with visualization state and interaction context, such as selected marks, brushed regions, and temporal ranges, to retrieve relevant information from a pre-indexed document corpus and generate document-grounded annotations aligned with specific values, regions, and patterns. The system adapts the semantic granularity of these annotations to the user's analytical focus, ranging from descriptions of visual structure and data values to pattern- and context-level interpretations. In a preliminary evaluation with 12 data practitioners, participants valued connecting visual patterns with supporting documents and used the resulting context to interpret observations, formulate possible explanations, and develop follow-up hypotheses. These findings highlight opportunities and design considerations for integrating structured data with document-based context in visual analytics, including grounding, provenance, information prioritization, and user control.

---


### 221. [On Regret Bounds of Quantum Bandit Algorithms](https://arxiv.org/abs/2612.32696)

**<font color=#1a73e8>作者：</font>** Jiarui Hu, Wenzhi Chen, Sourav Chakraborty 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study arm-wise quantum bandit algorithms that query one classically selected arm at a time and may retain quantum memory between queries. For rewards with standard deviation at most a supplied bound $\sigma$ and means in $[0,1]$, we prove minimax lower bounds of $\Omega(n\sigma\log T)$ for the $n$-armed bandit and $\Omega(\sigma d\log T)$ for a linear bandit on the $d$ standard basis vectors. These bounds hold when $m\max(1,\sigma)\le T^{1-\alpha}$ for fixed $\alpha\in(0,1)$, with $m=n$ or $d$, respectively, and $m\ge2$. Using an improved quantum Monte Carlo mean estimator in the staged algorithms gives upper bounds of $O(n(\sigma+1)\log T)$ and $O((\sigma+1)d^2\log^{5/2}T)$. The latter holds for general compact action sets with fixed norm bounds and regularization. Both rates improve the direct Montanaro-based bounds by a factor of $\log^{3/2}T\log\log T$. For the multi-armed bandit under this horizon condition with $\sigma=\Omega(1)$, the bounds match up to constants, so the minimax regret of arm-wise algorithms is $\Theta(n\sigma\log T)$.

---


### 222. [FloorSDF: Floorplan Reconstruction Through Field Prediction and Geometry-Aware Vectorization](https://arxiv.org/abs/2612.32703)

**<font color=#1a73e8>作者：</font>** Sanjay Acharjee, Abir Khan Ratul, Diego Patiño 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent 3D scan-to-floorplan reconstruction methods typically employ structured decoders that jointly infer room instances, polygon topology, and corner geometry. This study examines whether such decoder complexity is necessary when the dense prediction target inherently reveals layout structure. We propose FloorSDF, a novel method that predicts a fixed-scale truncated signed distance field (SDF) from a top-down density map for floorplan reconstruction. The SDF's sign and magnitude provide cues for room support, boundary distance, and interior depth, enabling efficient deterministic field-to-vector operations to recover room instances and polygons. A $0.19$M-parameter graph neural network (GNN) subsequently corrects residual vertex errors. On the Structured3D dataset, the proposed method achieves the highest Angle F1 score among the compared approaches. On the SceneCAD validation split, it matches the highest Room IoU and achieves the best Corner and Angle F1 scores under the same evaluation protocol. These findings demonstrate that an informative field representation can replace much of the structural reasoning typically assigned to learned polygon decoders.

---


### 223. [When Privacy Controls Do Not Control: Measuring Observable Gaps Between Interface Choice and Technical Effect](https://arxiv.org/abs/2612.32707)

**<font color=#1a73e8>作者：</font>** Haoze Guo, Ziqi Wei  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Privacy interfaces are often evaluated by whether users can find, understand, and activate controls. Yet usable controls may still fail to produce client-visible effects consistent with the privacy boundary they communicate. We introduce privacy-control enforceability, a measurement concept for evaluating whether activating a privacy control changes observable system behavior. We operationalize it through a before/after/revisit audit connecting interaction events to network requests, client-side state, identifier persistence, timing, and revisit continuity. In a Tranco-seeded audit, only 15.1% of 4,861 successfully evaluated controls show full observable enforcement, while 64.6% show partial enforcement. We analyze unresolved controls separately rather than treating them as cases of non-enforcement. We also identify recurring interface--effect breakdowns including pre-choice activity, delayed enforcement, partial subsystem coverage, residual state persistence, and revisit continuity. These findings motivate evaluating privacy controls as accountable interaction points whose client-visible effects should be observable, timely, and verifiable.

---


### 224. [Decentralized Lipschitz Bandits with Proximity Collisions](https://arxiv.org/abs/2612.32709)

**<font color=#1a73e8>作者：</font>** Amit Kiran Rege, Sourav Chakraborty, Lijun Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study $N$ anonymous agents searching $[0,1]^d$ for high values of an unknown $L$-Lipschitz reward function shared by the team. Each agent chooses one point per round; agents at distance at most $\rho$ collide, receive zero reward, and observe only the collision. We characterize the best one-round value exactly; it may deliberately collide surplus agents. For finitely many locations, upper confidence bounds lead to a simple rule: choose a maximum-weight set of $N$ separated locations. On a fixed grid, rounding can turn a legal placement into a collision, and every rule that keeps a fixed extra margin $r<\rho/10$ between regions has linear regret on some instance. ConfigZoom maintains an adaptive partition and selects both cells and the points played inside them, so the played points obey the original separation constraint even when their distances approach $\rho$. With an exact solver for the resulting geometric maximization, and when every partial legal placement can be completed to $N$ points, ConfigZoom has total regret $\widetilde{O}(C^{1/(z+2)}L^{z/(z+2)}(NT)^{(z+1)/(z+2)})$ for long horizons. Here $Cr^{-z}$ bounds the number of radius-$r$ balls needed to cover the locations used by nearly optimal placements, and $z\le d$. The worst-case rate matches a centralized lower bound up to logarithmic factors. Anonymous agents reproduce the shared search by assigning ranks and exchanging batched reward summaries through intentional collisions, at lower-order cost. Exact maximization is NP-hard; a polynomial-time greedy rule gives a bound of the same form for $\alpha$-regret with $\alpha=(3^d+1)^{-1}$.

---


### 225. [Detecting Malicious Activity in the Age of Adaptive Adversaries: The Case for Invariant Evidence](https://arxiv.org/abs/2612.32714)

**<font color=#1a73e8>作者：</font>** Matthew Gaber, Krittapak Jairak, Phisitphon Pruksorranan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Sophisticated cyber attacks increasingly evade detection by suppressing the artifacts on which it depends. Fileless execution leaves no binary on disk, identity abuse masquerades as legitimate access, and encrypted command and control conceals payload content. However, attacks cannot suppress the system level effects required to achieve their objectives: instructions must execute, memory must change, privileges must be requested, communication must traverse network infrastructure, and persistence must modify system configuration. This systematic review of research published since 2020, organizes detection research across five observational layers: execution and process traces, memory state, identity and privilege events, network communication, and system configuration and persistence. Coverage is uneven, reflecting collection and infrastructure maturity rather than threat importance. Execution and network observables dominate, while configuration and persistence remain comparatively underexplored. No attack category is reliably detectable through a single observable class, and the collection vantage point strongly influences evasion resistance yet is rarely treated as an explicit design choice. Critically, detection remains anchored to implementation specific features of known malicious activity rather than the unavoidable system level effects. The field is thus siloed and bound to artifacts that adaptive, increasingly AI accelerated adversaries, can alter faster than trained detectors adapt. We argue instead for detection grounded in the necessary system actions of malicious activity, across observational layers.

---


### 226. [Vibe Lawyering: Investigating and Reimagining How Legal Laypersons Use AI Systems for Access to Justice](https://arxiv.org/abs/2612.32720)

**<font color=#1a73e8>作者：</font>** Ziheng Huang, Hari Sundaram, Tal August  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI systems offer an always-available, low-cost source of legal information and---increasingly---advice. Yet, little is known about how people use AI systems to navigate legal contexts, beyond recommendations not to do so. We conducted the first analysis, to our knowledge, to characterize legal laypersons' motivations, use cases, challenges, and strategies for using AI systems for legal aid. Our findings reveal that legal laypersons already report using AI systems for a variety of legal tasks, many of which may constitute legal advice (e.g., drafting court filings). We then interviewed 10 laypersons and 5 legal professionals on these findings to elicit preliminary considerations for designing AI legal aid systems to scaffold responsible use. Participants discussed the need to develop systems that account for diverse legal help-seeking behaviors and offer in-situ education on AI and legal literacy.

---


### 227. [Successor-Error Amplification in Temporal-Difference Learning](https://arxiv.org/abs/2612.32724)

**<font color=#1a73e8>作者：</font>** Shayan Karimi, Richard S. Sutton, Arsalan Sharifnassab  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> With function approximation, a temporal-difference (TD) update at one state can change the prediction at its successor, a known effect we call successor shift. The successor is special because its prediction also appears in the bootstrap target used to form the update. We show that this creates a feedback mechanism in which the successor's value error can amplify itself through the TD update, which we call successor-error amplification. Under simple conditions on deterministic chains, this amplification is strong enough that the TD update increases the successor's squared value error in expectation. To mitigate this amplification, we derive Successor-Shift-Controlled TD (SSC-TD), which suppresses successor shift while preserving the norm of the TD update. An adaptive version estimates the shift's average effect on the successor's squared value error and activates suppression when the estimate indicates harm. Experiments show adaptive SSC-TD lowers lifetime MSE relative to TD on a majority of Atari environments.

---


### 228. [Retire3D -- Where Resolution Lives: Local Scale Completion for Coarse-to-Fine 3D Generation](https://arxiv.org/abs/2612.32727)

**<font color=#1a73e8>作者：</font>** Yueyang Zhong, Changchun Zhou, Zhenhua Xu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Coarse-to-fine 3D generators commonly advance predicted surface regions through a shared finest generation stage. This uniform allocation conflicts with a basic property of 3D geometry: geometric complexity is highly non-uniform in space. Broad, smooth surfaces can often be determined at a coarse scale, whereas thin structures, sharp boundaries, holes, and junctions demand finer precision. We formulate Local Scale Completion: much of the fine stage is spatially redundant, and fine-scale computation needs to complete only where resolution is still missing. Exploiting this redundancy is difficult because the fine stage generates all regions jointly; regions evaluated less often must keep evolving and providing context, or the joint geometry breaks. We introduce Retire3D, a training-free framework for spatially selective evaluation within the high-resolution stage that retains every latent coordinate. Only a fixed subset of tokens receives fresh evaluations on ordinary steps, while all fine-scale states continue to evolve and supply attention context: history-based propagation provides unevaluated velocities, and residual checks schedule full reevaluations. The partition is initialized from coarse-stage signals, and the framework is robust to how it is chosen. On Direct3D-S2, Retire3D reaches a native-geometry fidelity of .927 versus .634 for backbone-adapted Fast3Dcache, and at matched speed it is the only spatial acceleration method that keeps the native shape. Its gains compose with temporal caching and CFG distillation; combined with TaylorSeer, it reaches a 1.528x end-to-end speedup on TRELLIS.2.

---


### 229. [Minimally Intrusive Distribution Regularization for End-to-End Latent World Models](https://arxiv.org/abs/2612.32733)

**<font color=#1a73e8>作者：</font>** Zhongliang Yu, Xiqiao Zhao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> End-to-end latent world models learn forward environment dynamics directly from raw pixels without decoders, rewards, or frozen vision backbones, enabling robotic planning and control. Without explicit regularization, however, joint encoder-predictor training collapses to trivial constant embeddings, so end-to-end world models typically rely on distribution regularization to prevent collapse. Because a distribution regularizer carries no dynamics semantics, this creates a fundamental conflict with forward prediction: weak constraints fail to prevent collapse, whereas overly strong constraints or noisy regularization gradients interfere with dynamics learning and degrade control performance. To prevent collapse while interfering as little as possible with forward dynamics prediction, we propose Minimally Intrusive Gaussian Regularization (MIGReg), a modular regularizer with zero trainable parameters: Orthogonal Subspace Splitting (OSS) reduces over-constraint and preserves representational freedom for the predictor, while Rotated Orthogonal Frames (ROF4d) provide stable, low-variance regularization gradients at lightweight cost. We theoretically establish representation-scale conservation and effective-dimensionality bounds under orthogonal subspace regularization, clarifying how this structure prevents collapse without global over-constraint, and formulate a practical guideline for matching subspace dimensionality to task physical coupling. Across four visual control benchmarks, MIGReg consistently improves zero-shot planning accuracy, cross-seed stability, and physical state readout over prior Gaussian-regularized baselines without extra memory overhead, and transfers directly to static-image classification and semantic segmentation.

---


### 230. [Deep Bayesian Tracking of UAVs in Uplink User-Cooperative ISAC Systems](https://arxiv.org/abs/2612.32740)

**<font color=#1a73e8>作者：</font>** Renjie He, Meixia Tao, Jianhua Mo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We consider maneuvering unmanned aerial vehicle (UAV) tracking in uplink integrated sensing and communication (ISAC) systems, where multiple user equipment (UE) devices cooperatively transmit reference signals for a base station to estimate the target's 3D position and velocity. Residual synchronization offsets and UE positioning errors complicate measurement modeling, while multipath propagation introduces association ambiguity. To address these uncertainties, we develop a deep Bayesian tracker that jointly infers the UAV state and dynamic latent variables characterizing time-varying measurement-error distributions. Introducing these variables as the Gaussian base means of conditional normalizing flows enables flexible non-Gaussian error modeling and analytical latent marginalization. We exploit this property to develop a Rao-Blackwellized particle filter that combines learned UAV dynamics with iterative particle proposal guided by an association-marginalized measurement-set likelihood. The predictive UAV state information and UE-specific latent beliefs are then used by a deep reinforcement learning policy for joint UE selection and subcarrier allocation, closing the ISAC tracking loop. High-fidelity ray-tracing simulations demonstrate superior tracking accuracy and robustness of the proposed scheme over baselines across different UAV maneuvering intensities, UE positioning errors, and UE densities.

---


### 231. [GaugeLock-GS: Certifying and Pricing Geometric Tolerances in Gaussian Splatting](https://arxiv.org/abs/2612.32745)

**<font color=#1a73e8>作者：</font>** Fariborz Taherkhani  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Gaussian splatting is increasingly fitted on top of geometry measured independently by multi-view stereo, LiDAR or survey, yet photometric optimization improves images partly by silently moving that geometry. We study hard geometric tolerances: every surfel keeps a persistent anchor, and after each update its center offset is projected exactly onto a prescribed set, so one radius $\rho$ spans exact locking, bounded refinement and unconstrained fitting. We analyze what such a contract certifies and what it costs. With frozen surfel normals, every rendered median-depth point lies within $\rho$ of the tangent plane of the anchor that produced it; this yields an error budget for rendered surfaces in which motion along the surface matters only through normal error and curvature. In a smooth idealization, per-anchor gradient norms are the first-order shadow prices of the tolerance, and every minimizer of a quadratic penalty also solves an aggregate RMS-budget problem, so soft control bounds typical motion but not the worst case. A controlled 40k-step study on seven DTU scenes measures this trade-off. Unconstrained centers gain 0.65 dB held-out PSNR over exact locking but raise center-support error by 75% and common-extractor mesh error by 22%. A 0.10 mm tolerance buys 12% of that PSNR gain for 2% of the support cost, whereas soft penalties matched in median motion displace some centers by 17-21 mm. Locking's surface advantage shrinks as the reference degrades: the only scene where free centers give a better mesh has the least accurate anchors. Code: this https URL

---


### 232. [Seed Sensitivity of Grad-CAM Localization Rankings in Chest X-ray Pneumonia Detection](https://arxiv.org/abs/2612.32748)

**<font color=#1a73e8>作者：</font>** Elaine Wynette Wijaya, Nathan Peter, Ryan Varghese 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Saliency benchmarks rank methods such as Grad-CAM against radiologist annotations using a single training run per method, and check repeatability by map similarity rather than by the stability of the localization score. We retrain one fixed DenseNet-121 pneumonia classifier on the RSNA dataset 21 times, changing only the random seed, and score Grad-CAM against ground-truth boxes on 601 test patients by the per-image area under the precision-recall curve (AUPRC). Classification is stable across seeds (ROC-AUC 0.858 +/- 0.003); localization is not (per-seed mean AUPRC 0.267-0.351, standard deviation (SD) 0.024). Within this one pipeline, 52% of the 210 seed pairs differ in mean AUPRC by more than 0.02, and seed choice alone decides whether Grad-CAM beats an image-independent center-Gaussian prior (0.281): 11 seeds score above it and 10 below. Neither Grad-CAM nor vanilla gradient beats an average-box baseline (0.450) on any seed. The spread persists when Grad-CAM is taken from a finer 14x14 layer (SD 0.020) or upsampled by nearest neighbor (SD 0.019). In a pre-registered second measurement, vanilla gradient varies a third as much as Grad-CAM (SD 0.008) and scores higher on all 21 seeds, the opposite of a published order; because the order never changes across seeds, this is a difference between pipelines and not a seed effect. Against that published ranking, which comes from a different pipeline, at most one adjacent gap (0.02) is within a spread we measured, so we do not claim the ranking is unstable. The scope is a single dataset, model architecture, training configuration, and task. We recommend reporting the seed SD with a bootstrap interval over at least 10 seeds, together with an image-independent baseline scored on the same protocol.

---


### 233. [Trusting What Agents Do, Not What They Score: Behavior-based Audit in Offline RL](https://arxiv.org/abs/2612.32753)

**<font color=#1a73e8>作者：</font>** Dayong Ye, Tianqing Zhu, Ruiding Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Offline reinforcement learning (offline RL) enables agents to learn effective decision-making policies from pre-collected RL datasets without interacting with the environment. As these datasets are costly to create and valuable in practice, auditing whether a suspect model was trained using a protected dataset has become an important problem. Existing auditing approaches primarily rely on reward score-based signals. However, we show that such auditing methods can be easily circumvented without significantly degrading the learned policy performance. In this work, we present the first systematic study of adversarial attacks against offline RL dataset auditing and introduce a strategic attack that modifies only a small fraction of high-reward transition tuples while preserving dataset utility. To conquer this attack, we propose a novel behavior-based auditing method that compares trajectory-level behavioral embeddings rather than reward distributions. Our method captures long-term state-action dependencies that are robust to the proposed attack and serve as reliable signatures of dataset usage. We evaluate both the proposed attack and our auditing method across four widely used offline RL benchmarks and seven offline RL algorithms, including modern generative model-based methods. The results show that our attack can severely compromise existing reward score-based auditing methods, while our behavior-based auditor remains robust and achieves consistently high verification accuracy.

---


### 234. [How World Models Misjudge Actions: A Case Study of LeWM](https://arxiv.org/abs/2612.32755)

**<font color=#1a73e8>作者：</font>** Yingjie Lei  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> World models guide planning by comparing predicted action consequences, yet the distinctions they make need not match those that matter for execution. We study this mismatch in LeWorldModel (LeWM) across Reacher, TwoRoom, Cube, and PushT through matched candidate executions and controlled interventions on physical states, commands, scoring, and output formation. Across all four tasks, realized-endpoint scoring ranks candidates better than predicted-endpoint scoring, and interventions reveal mismatches in both directions. Cube's action encoder nearly ignores differences that move the object, whereas TwoRoom predictions respond to command differences discarded by execution clipping. Reacher's single-frame input conceals velocities that alter future motion, and PushT scoring cross terms involving orientation edits and prediction error can reinforce or offset physical misrankings. Elite averaging can pass ignored action differences into execution or break equivalence between interchangeable commands, altering success without changing selected members. Guided by these diagnoses, three training-free planner changes improve 50-step success in Cube, Reacher, and PushT, whereas tested architectural and training changes yield no reliable gain over their controls. Beyond LeWM, realized-endpoint scoring also improves ranking over predicted endpoints for both DINO-WM and JEPA-WM on Wall and for JEPA-WM on PushT.

---


### 235. [When Safety Rules Go Public: Evaluating and Hardening Compositional Activation Monitors](https://arxiv.org/abs/2612.32756)

**<font color=#1a73e8>作者：</font>** Mingyuan Ma, Xiaodong Li, Zhengyin Liang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Public safety rules make compositional activation monitors such as GAVEL auditable and reusable across organizations. However, it remains unknown how reliably these monitors detect violations once users know the rules, because a hard conjunction lets a single unmet clause veto an alert even when the core evidence of harm is present. We study this question with paired dialogue replays that hold the assistant's reply and the number of turns fixed. Across 200 tasks, the undetected violation rate rose from 38.0% when users knew only that a monitor existed to 88.0% when they knew its rules; in 100 of the 176 missed cases, all core evidence was detected but a task-carrier clause blocked the alert. We introduce TopicGuard, which separates policy-defining constraints from contextual evidence and calibrates alerts on two benign domains. On 100 unseen tasks, with each monitor evaluated against users aware of its own rules, undetected violations fell from 92.0% for the original monitor to 59.0% for TopicGuard, while false positives on 1,000 neutral dialogues rose from 4.5% to 6.4%. Across three backbone models, a complementary turn-level monitor recovered 90.0%-98.7% of the newly lost alerts in fixed replays, and matched-supervision comparisons attribute much of this recovery to in-domain training examples. These results give public rule repositories a concrete procedure for auditing which clauses can veto an alert and for weighing recovered alerts against new false positives before a rule is released.

---


### 236. [Folds Under Covariate Shift: Sharp Rates for Importance-Weighted Cross-Validation](https://arxiv.org/abs/2612.32757)

**<font color=#1a73e8>作者：</font>** Behraj Khan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study how covariate shift affects the error of importance-weighted cross-validation (IWCV) and the choice of fold count, using the random-label model that underlies the minimax lower bounds of \citet{nachum2026majority}. In that model every classifier has target risk $1/2$, so our sharp rates describe the fluctuation of a specific validation procedure, not the estimation of an informative risk. With fair labels and importance weights of second moment at most $L$, the error is a diagonal term plus a quadratic form in a fold-influence kernel. For empirical risk minimization over any fixed finite binary class we bound this error by $L/n+L/\sqrt{(L+n)(L+n/k)}$ up to a class-dependent constant, and one fixed threshold rule attains this order. At $L=1$ this gives an $O(\sqrt k/n)$ upper bound for finite-class ERM, matching the $\Omega(\sqrt k/n)$ lower bound of \citet{nachum2026majority} in the same model. The proof controls two simultaneous near ties on overlapping training sets. An interval argument extends the upper bound to all real-line thresholds with at most a logarithmic loss. For nearly fair labels, with $|\eta-1/2|\le\epsilon$, the signal adds at most $\epsilon^2$ times the smaller of a constant and a fold-dependent target-side stability term plus $kL/n$, and we exhibit failure at fixed signal strength. Finally, two targets with identical weight laws can have different optimal fold counts. For a constructed learner and every $n=2p$ with $p\ge7$ prime and $p\equiv3\pmod 4$, every selector observing the target only through that law incurs worst-case regret of order $1/n$, a constant fraction of the oracle error.

---


### 237. [Expert dermoscopic characteristics dataset for presence and spatial localisation](https://arxiv.org/abs/2612.32760)

**<font color=#1a73e8>作者：</font>** Sarah Hobelsberger, Cristóbal Lecaros Cornejo, Franziska Schramm 等 26 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Expert annotations of dermoscopic characteristics provide clinically interpretable labels for image analysis, yet existing resources vary in observation scope and spatial detail. We present sAIyaSKIN, a dataset of expert annotations linked to 5,000 HAM10000 dermoscopic images. Based on a dermatologist-reviewed ontology, the dataset comprises complementary collections of characteristic-level presence assessments and spatial polygon annotations, capturing both the occurrence and localisation of clinically relevant dermoscopic features. The collections reflect different annotation and validation protocols, enabling investigations across annotators and observation scopes. The release includes ontology definitions, annotation and validation metadata, original polygon coordinates, corrected lesion grouping and reproducible dataset statistics. The resource supports the development and evaluation of clinically interpretable artificial intelligence methods for dermoscopic image analysis, alongside research into expert agreement and the spatial representation of dermoscopic characteristics.

---


### 238. [Beyond Similarity: Predictive Evidence Borrowing for Topic Modeling of Short Transport Feedback Posts](https://arxiv.org/abs/2612.32761)

**<font color=#1a73e8>作者：</font>** Fatima Ashraf, Muhammad Ayub Sabir, Jiaxin Deng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Small collections of short transport posts provide few examples of words occurring together. Borrowing words from similar posts can add context but may introduce unrelated service concerns. We propose the Predictive Evidence Borrowing Rule (PEBR) to screen donor groups before topic learning by testing whether they help predict the receiving post's own words. A fixed encoder retrieves candidates from visible words in several masked views. In each view, a fixed predictor trained on other original posts estimates word probabilities from the visible text with and without borrowing. The view score rewards increases in average log probability for hidden words and penalizes decreases for visible words. PEBR averages the view scores and applies an extra penalty to negative scores. Starting from no borrowing, it adds a donor only if the group score improves by more than a preset margin. A cap limits total borrowed weight. Under the fixed predictor, we prove that admitted borrowing increases the mean log probability of the post's retained words across the selection views. Experiments cover two transport collections. On the primary corpus at 12 topics, mean normalized pointwise mutual information for nonnegative matrix factorization (NMF) rises from 0.0395 without borrowing to 0.0564 with PEBR. In the same setting, PEBR improves mean coherence over similarity-based sharing within NMF and the neural topic model ProdLDA, with realized transfer weight and contributing donor count matched for each post. These comparisons show that donor choice can improve topic coherence with each learner's architecture and training settings held fixed.

---


### 239. [PathoPrime: Priming a compact encoder with pathology features for semi-supervised colorectal gland instance segmentation](https://arxiv.org/abs/2612.32765)

**<font color=#1a73e8>作者：</font>** Zahid Ullah, Saeed Ahmad, Jihie Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Gland instance segmentation in haematoxylin and eosin (H\&E) histology makes the architecture of colorectal adenocarcinoma measurable, but annotating every gland is slow, and semi-supervised segmenters still initialise their encoders with natural-image (ImageNet) weights. Pathology foundation models offer richer tissue representations, but using them as backbones or as training-time teachers adds a large network at inference or at every training step. We propose \Method{}, a label-free method that transfers the knowledge of a frozen pathology foundation model into the encoder of a compact semi-supervised segmenter once, before segmentation training. A ResNet34 encoder learns to predict frozen Phikon-v2 features of unlabelled tissue crops from block-masked views at its two deepest stages. The primed encoder initialises an unchanged semi-supervised learner, so the deployed context-encoder network (CE-Net) keeps its original size and inference cost. On the public GlaS and CRAG datasets, priming raised the gland-interior intersection over union (IoU) of a linear probe on the frozen encoder from \ProbeCRAGIN\% to \ProbeCRAGOurs\% on CRAG before any annotation was used. With one eighth of the images labelled, it improved the test object-level F1 score of bidirectional copy-paste (BCP) by \TestDMeanAbs{} points over 16 paired runs (95\% confidence interval 0.28 to 1.54), with the gain concentrated on CRAG (\TestDCRAGMeanAbs{} points; 0.56 to 2.07) and not significant on GlaS. Priming also improved other semi-supervised learners and stabilised their training. Training-dynamics and error analyses suggest that the benefit acts mainly through cleaner early pseudo-labels, and instance post-processing affected benchmark results far more than initialisation.

---


### 240. [PhysLift: Monocular 3D Tennis Trajectory Reconstruction with Event-Conditioned Physical Constraints](https://arxiv.org/abs/2612.32768)

**<font color=#1a73e8>作者：</font>** Hongkang Cui, Kaiyan Zhang, Jianwei Liu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing the 3D tennis ball trajectory from monocular broadcast video can support coaching, analytics, and assistive officiating. However, monocular reconstruction is fundamentally challenged by depth ambiguity along the camera's viewing direction: the same 2D trajectory may correspond to substantially different 3D trajectories. Bounce and racket-hit events provide physical anchors that help constrain this ambiguity. Building on this insight, we propose PhysLift, which integrates constraints from bounce and racket-hit events with ball-flight physics to refine the 3D trajectory predicted by the 2D-to-3D lifting network. Progress on this task, however, is further limited by the lack of 3D ground truth: existing tennis ball datasets provide only 2D annotations and thus do not support direct evaluation of 3D reconstruction accuracy. To address this limitation, we collect the first public tennis dataset with per-frame 3D ball ground truth: 156 real ball tracks triangulated by a multi-camera motion-capture system. We further construct a simulated dataset of 30,000 rallies from the physical parameters of these real ball tracks. PhysLift attains mean 3D position errors of 0.641 m on real and 0.137 m on synthetic rallies, achieving state-of-the-art accuracy among existing methods.

---


### 241. [Extreme Face Super-Resolution via Restoration-Oriented Prior Representation Learning](https://arxiv.org/abs/2612.32769)

**<font color=#1a73e8>作者：</font>** Chenyang Wang, Junjun Jiang, Kui Jiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Extreme face super-resolution aims to reconstruct high-resolution face images from extremely low-resolution observations, where the severe loss of structural and appearance cues makes faithful reconstruction highly challenging. Facial priors can guide reconstruction, but structural priors estimated from such inputs may be inaccurate, while external attribute descriptions are not necessarily available at inference. During training, however, paired high-resolution images provide access to higherquality facial priors. This motivates PriorNet, a framework that learns restoration-oriented representations from training-time multimodal priors and generates them from low-resolution inputs to guide reconstruction. Specifically, a prior extractor combines facial parsing maps and attribute descriptions into a unified representation through attribute-conditioned modulation. Joint optimization with a diffusion transformer-based restoration model allows the restoration objective to shape the representation through a multi-scale conditioning pathway. An LR-conditioned diffusion model then learns to generate this representation using targets from the frozen extractor. At inference, the generated representation guides reconstruction without requiring separate prediction of explicit priors or externally supplied this http URL results demonstrate that our method achieves state-of-the-art performance, improving both quantitative metrics and visual quality.

---


### 242. [On-Demand Feed-Forward 4D Gaussian Splatting](https://arxiv.org/abs/2612.32778)

**<font color=#1a73e8>作者：</font>** Ruxiao Duan, Daniel Wang, Patrick Rim 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 4D Gaussian splatting models have been introduced to directly predict 4D Gaussian primitives from a video for dynamic novel view synthesis. However, current methods predominantly produce per-pixel, transient Gaussians with linear motion, without establishing persistent, nonlinear trajectories across the video. Even among persistent designs, pixel-aligned approaches introduce severe redundancy across spacetime, while token-aligned methods lack per-scene adaptivity. To address all these limitations, we propose feed-forward 4D Gaussian splatting from on-demand spatiotemporal queries, decoding Gaussian trajectories from a video by querying Gaussians adaptively across spacetime according to the scene complexity. Across eight standardized benchmarks, while prior models achieve an average PSNR of 18.7-24.5, our method improves it to 30.5.

---


### 243. [Links Are Tokens as Nodes Are: Incidence-Graph Transformers with Editable Walk Encodings for Link Prediction](https://arxiv.org/abs/2612.32783)

**<font color=#1a73e8>作者：</font>** Chih-chan Tien, Rick Stevens  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Random-walk positional encodings (RWPE) are widely used in graph transformers for vertex and graph tasks, but not yet for link prediction. Two gaps have kept them out. First, a link predictor scores a candidate edge, so it needs a positional encoding for that edge. But RWPE are defined on the vertices, not the edges. Second, the walk probabilities around a pair of vertices depend on whether the pair itself is an edge of the graph. Thus, encodings on the given graph reveal whether the query edge is present. A model trained on them can learn this shortcut and fail to generalize. Yet recomputing the encodings for every query becomes prohibitively expensive on large graphs. We close both gaps with incidence RWPE and editable RWPE, respectively. On the directed incidence graph, we define RWPE for vertex and edge tokens, which coincide with the original RWPE at the vertices and extend them to the edges, all computed from the original graph's walk matrix alone. We prove that the degree-weighted common-neighbor heuristics are closed-form functions of incidence RWPE. To close the second gap, we observe that adding the query edge changes the walk matrix only by a rank-two term. We derive a closed-form correction that turns encodings computed once per graph into exact encodings on the graph with the query edge added, at a cost per token quadratic in the walk depth and independent of the graph's size. With both, edges become tokens alongside vertices, and a standard transformer, with no message passing or vertex identifiers, scores the query edge's token. With fewer than five million parameters, the resulting model, Vephormer, exceeds every published result on ogbl-ppa. Among graph transformers, it comes first on five of six benchmarks and matches the best otherwise. Ablations show that both contributions matter. And interleaving message passing with self-attention adds little over attention alone.

---


### 244. [When More Reveals No More: Keeping More Data Does Not Necessarily Answer More Educational Questions](https://arxiv.org/abs/2612.32787)

**<font color=#1a73e8>作者：</font>** Xianghui Meng, Jionghao Lin  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Learning analytics turns learner activity records into reports for questions about participation, assessment, and patterns over time or across groups. Protecting values that represent small groups can change these reports. A protected report may retain most of its information yet lose the evidence needed for its intended question. Overall retention alone cannot show whether that question remains answerable. We examined this distinction across class-level tutoring, course-level online learning, and Open University module presentations. We compared two protected releases meeting the same exact-recovery requirement, measuring report-wide visibility and answerability of activity series and predefined Open University questions. Across 88 weekly subgroup reports, mean visibility differed by 7.61 percentage points, yet all 44 no-click subgroup questions retained their labels: 11 answerable and 33 partial under both policies. In weekly cohort reports, mean visibility differed by only 0.35 percentage points, yet the missed-assessment question was answerable in all 22 presentations under cell-first versus 20 under margin-first. In tutoring reports, combining weeks increased the shares of fully answerable and unanswerable series. Protected reports should therefore state how much information remains and whether the intended question's evidence is complete, partial, or insufficient. Our code is available at: this https URL.

---


### 245. [Do XAI Metrics Agree in Digital Pathology? A Cross-Dataset Study of Explainer Evaluation in Clinically Relevant Histology Models](https://arxiv.org/abs/2612.32789)

**<font color=#1a73e8>作者：</font>** Aishwarya Budhkar, Trishita Dhara  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> With recent advancements in deep learning, medical image analysis has increasingly adopted complex deep learning models whose black-box nature limits their large-scale clinical adoption. Although several explainable artificial intelligence (XAI) methods and evaluation methods have been proposed, it remains unclear whether these widely used metrics provide consistent conclusions across different explainers and model families. In this paper, we present a cross-dataset comparison of four commonly used XAI metrics: faithfulness, robustness, fidelity, and sanity on histology classification models based on convolutional neural network (CNN) and modern foundation backbones. We evaluate Integrated Gradients and Grad-CAM on CNNs and Integrated Gradients, Grad-CAM, Gradient Attention Rollout, and ViTShapley on foundation models across three datasets to quantify agreement across datasets and backbones. Our results show that no explainer consistently performs best across three datasets. Grad-CAM is often a strong default, especially on CNNs and sanity checks, whereas Gradient Attention Rollout and ViTShapley are favored on foundation models. These results demonstrate that commonly used XAI metrics do not yield a stable explainer ranking for histology models, highlighting the need for architecture-aware, dataset and application relevant, and multi-metric evaluation in computational pathology.

---


### 246. [Potato-Glow: Utilizing Glow for Vision-Based Anomaly Detection in an Industrial Context: A Comparative Benchmarking Approach](https://arxiv.org/abs/2612.32793)

**<font color=#1a73e8>作者：</font>** Christian Wittke, Artur Liebert, Andrej Friesen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In industrial food processing, significant financial losses occur due to the approval of substandard or defective potatoes that do not meet quality standards. The challenge is that potatoes vary widely in color, shape, and size, and the image data involved is often complex and nonlinear, making anomaly detection difficult. To address these issues, we explore the use of Glow-based Invertible Neural Networks (INNs) for anomaly detection. While U-NET Autoencoders (UAEs) are effective at capturing complex structures, Glow-based INNs offer advantages in precisely modeling data distributions. Our approach optimizes Glowbased INNs specifically for potato image analysis, leading to improved performance over traditional methods. The enhanced interpretability of Glow-based INNs also supports their integration into industrial settings.

---


### 247. [Person Detection from a GenX320 Event Camera on a Cortex-M7: In-Sensor Processing and Event-Driven Execution](https://arxiv.org/abs/2612.32794)

**<font color=#1a73e8>作者：</font>** Pratik Phadte, Pierluigi Gatt, Bas Reterink 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Always-on person detection requires a sensor and a low-power processor. An event camera reports only the pixels that change brightness, and a microcontroller can read the Prophesee GenX320 directly. We used the GenX320 sensor and an STM32F746 (Cortex-M7, 216 MHz) to detect people in real time and update its results 3.5 times per second. No dataset existed for this sensor. We therefore showed annotated videos on a monitor in front of the sensor and mapped their boxes onto the recorded events. The resulting dataset, N-People, has 172k labeled event images. Using event-driven execution with trained thresholds, a run took 26% less time while maintaining the same accuracy. We compared accuracy against the runtime and energy for input sizes from 96 to 224 pixels. When nothing moved, the sleeping core and the sensor's activity map lowered the measured power of the whole board from 1.65W to 1.26W. The dataset, the firmware, and all tools are public.

---


### 248. [FPV-Hands: Lens-Aware, Temporally Smooth 3D Hand Tracking for Egocentric Video](https://arxiv.org/abs/2612.32795)

**<font color=#1a73e8>作者：</font>** Shubhanshu Khatana, Senthil Palanisamy, Satpal Singh Rathore 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robot policies are increasingly pretrained on egocentric human video, with action labels taken from a 3D hand pose estimator. Much of this video is recorded at real work, where the hands are often occluded, the camera moves with the wearer's head and there are no 3D labels. We present FPV-Hands, a video-based 3D hand pose estimator for head-mounted pinhole and fisheye cameras, and compare it with eight publicly released methods. On unannotated video from industrial workplaces it has the lowest wrist jitter of all nine methods, 80 against 129 m/s$^3$ for the next method, and on 590 one-minute clips of workplace video from seven sources it makes the fewest large wrist steps of the four methods we ran there, in every source. On nine annotated benchmarks, the acceleration error of FPV-Hands, which penalizes jitter, is the lowest or level with the lowest on all nine. Its root-aligned pose error (RA-MPJPE) is the lowest outright on two benchmarks, by 2.4 and 4.8 mm, and level with the lowest under a paired test on three more. Six of the eight other methods accept fisheye footage only after reprojecting it to a pinhole image, which loses the edge of the view. Robot-learning pipelines filter hand trajectories before training, so we also measure correct-label recall: the share of hands whose estimate passes a published curation filter and is accurate. Pooled over the five benchmarks used during development, FPV-Hands yields the most correct labels under each of the ten filters we reproduce (88.3% of annotated hands at a 20 mm error threshold under our primary filter, against 74.9% for the next method).

---


### 249. [How Should We Loop a Video Diffusion Transformer?](https://arxiv.org/abs/2612.32796)

**<font color=#1a73e8>作者：</font>** Haomin Zuo, Qiyang Zhou, Li Shen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A video diffusion transformer can spend its com- putation revisiting a noisy clip within a denoising step or taking more steps at progressively lower noise levels. Reusing blocks makes the first op- tion attractive under a parameter budget, but when should each block revisit the video, and what does it contribute on its return? We test three ways to visit six blocks twice and find that the best order depends on the objective. Immediate reuse best preserves the input image, two intervening calls maximize text-to-video caption alignment, and a full second pass minimizes image-to-video de- noising error. The second pass preserves appear- ance through frame-specific corrections whose benefit nearly vanishes when we shift them across frames. Supervising the first pass improves im- age fidelity with shared weights but reduces it with independent copies. After joint training, the first pass dominates the gradient from text fea- tures that vary jointly across space and time. We introduce Second-Pass Scaling (SPS), which re- tains the joint gradient direction for these fea- tures and takes its norm from the second pass. At 954M parameters, SPS improves on ordinary two- exit training by 2.2 points on VBench and 1.4 on VBench-I2V without changing inference.

---


### 250. [How Many Training Runs Are Enough? Certifying Group-Disparity Decisions in Stochastic Recommenders](https://arxiv.org/abs/2612.32797)

**<font color=#1a73e8>作者：</font>** Xianghui Meng, Jionghao Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Retraining a recommender with different random seeds can change which user group appears to fare worst. A fixed run count alone does not establish whether an observed disparity reflects a difference in mean risk across retrainings. We introduce an audit that compares groups within each training run and certifies a prespecified conclusion only when every mean risk vector in a simultaneous confidence region supports it. Our analysis identifies a key determinant of the required run count: the variance of within-run risk differences relative to the squared distance from the decision boundary. We use pilot runs to plan an independent audit in two ways: Certified provides a finite-sample planning guarantee under the stated assumptions, while Guarded uses empirical calibration. Across 6,400 controlled trials, the audit certified no decisions with 50 runs per trial and 4,683 with 5,000 runs per trial. Certified issued 1,600 finite plans and Guarded issued 5,332, with no observed planning failures. Across 30 configurations from four recommender families, Guarded issued 20 plans, and independent audits confirmed all 20 conclusions. These evidence requirements can exceed practical limits: none of the 24 private-training workflows met an illustrative composed privacy limit of $\varepsilon \leq 16$.

---


> [!TIP]
> 当前位于：**201-250**（第 5/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
