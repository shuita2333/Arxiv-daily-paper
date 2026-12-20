# 📦 其他研究 | 2026年12月21日

> 本类共 **333** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**151-200**（第 4/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-333](./part-07.md)

---

### 151. [Surface Position Estimation and Three-Dimensional Shape Reconstruction from Interference Fringe Images Using Deep Learning](https://arxiv.org/abs/2612.28306)

**<font color=#1a73e8>作者：</font>** Yoshiki Kuronuma, Tatsutoshi Shioda, Kohei Watabe  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In-line inspection of industrial products requires non-contact, high-speed measurement of three-dimensional (3D) surface shape. 2D single-shot optical tomography acquires an interference fringe image of a cross section in a single exposure without mechanical scanning; however, noise and reduced fringe contrast make fringe detection unstable and cause defects in the reconstructed 3D shape. This study formulates fringe detection as semantic segmentation of fringe regions using U-Net++ and compares it with a rule-based method that also provides pseudo labels for training. Evaluation on coin images shows that the two methods are complementary: U-Net++ achieves a smaller RMSE of height error, while the rule-based method offers wider coverage.

---


### 152. [Beyond Pixels: Hierarchical Prototype Reasoning for Efficient Few-Shot Whole-Slide Segmentation](https://arxiv.org/abs/2612.28313)

**<font color=#1a73e8>作者：</font>** Jiusong Ge, Qidong Liu, Mingzhao He 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate tissue segmentation in whole-slide images (WSIs) is essential for quantitative pathological analysis, but obtaining dense annotations for gigapixel slides is prohibitively expensive. Few-shot segmentation can alleviate this burden, yet applying existing pixel-level methods to WSIs requires expensive sliding-window inference and provides limited modeling of slide-wide tissue organization. To address these challenges, we propose Patho-HPR^2, an efficient few-shot segmentation framework for complete WSIs. It replaces dense pixel-level inference with Hierarchical Prototype Reasoning and lightweight boundary Refinement. Unlike conventional pixel-level segmentation approaches, Patho-HPR^2 reformulates WSI segmentation as a patch-level reasoning problem and achieves fine-grained prediction through subsequent boundary refinement. The framework introduces two complementary reasoning levels: patch-level prototype reasoning and adaptive region-level prototype reasoning, which capture fine-grained morphological information and spatially coherent tissue structures, respectively. The two levels are integrated through hierarchical fusion to generate complete WSI-level predictions, while an image-guided boundary refinement strategy is employed to reduce boundary errors caused by patch reconstruction. Extensive experiments across 11 tissue segmentation tasks on five datasets demonstrate that Patho-HPR^2 achieves state-of-the-art segmentation performance while substantially reducing inference time, establishing a new paradigm for efficient few-shot WSI segmentation.

---


### 153. [Nambu World Model with Volume Preservation](https://arxiv.org/abs/2612.28314)

**<font color=#1a73e8>作者：</font>** Zhouyang Yu, Xiangteng Zhang, Haimingyue Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> World models learn predictive representations of environmental dynamics, but unconstrained latent transitions can distort state distributions and accumulate errors over long horizons. We propose Nambu World Model (NWM), which explicitly incorporates multiple invariants to better constrain the learning of physical dynamics. The learned Nambu dynamics preserve latent volume, providing a structural constraint against latent volume collapse in long-horizon world-model rollouts. To retain this property under discretization, we adopt a volume-preserving Strang splitting scheme that exactly preserves latent volume at each prediction step. Experiments on an image-only planar-binary task across three seeds show that NWM combines improved long-horizon prediction accuracy, stable latent volume evolution, and robustness to moderate step-size changes.

---


### 154. [SoK: The Role of Metadata Recovery for Stripped Monolithic Firmware](https://arxiv.org/abs/2612.28317)

**<font color=#1a73e8>作者：</font>** Philipp Mackensen, Jorik van Nielen, Andrea Continella 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Security analysis of stripped monolithic firmware depends on essential metadata that is often missing, such as the image base address, code and data separation, and function boundaries. However, analyses differ in what they recover and what they take as given, making their recovery contributions difficult to compare. To provide a common basis for comparison, we systematically analyze how 84 papers handle eight metadata classes, examining challenges, prerequisites, approaches, and validation. Our systematization reveals that even papers relying on the same metadata can face different recovery tasks because they start from different prerequisites. Those prerequisites, together with the evidence each method uses to infer missing metadata, shape whether a recovery approach transfers to new firmware. Our validation analysis further reveals a gap between evaluation scale and the coverage of correctness checks. Moreover, across our literature corpus, we identify 120 cases in which a paper describes recovering a particular metadata class, but only 42 (35%) directly validate the recovered output. Based on these findings, we identify open research challenges and derive recommendations for more explicit, comparable, and rigorously validated metadata recovery research.

---


### 155. [Bias and Fairness Analysis of FAERS Conforming to Mehrabi et al. Framework: Evidence from Notable Pharmacovigilance Case Studies](https://arxiv.org/abs/2612.28322)

**<font color=#1a73e8>作者：</font>** Yu-Sian Ge, Wen-Yang Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The U.S. Food and Drug Administration Adverse Event Reporting System (FAERS) is one of the most widely used spontaneous reporting systems for post-marketing pharmacovigilance and adverse drug reaction surveillance. Although FAERS has contributed substantially to drug safety monitoring, concerns persist regarding demographic imbalance, reporting behavior, and methodological limitations that may introduce bias into pharmacovigilance analyses. Existing studies have primarily examined individual forms of reporting bias, while comprehensive, fairness-oriented investigations across the entire pharmacovigilance data lifecycle remain limited. This study systematically analyzes bias and fairness issues in FAERS using the bias framework proposed by Mehrabi et al. and evaluates their impact on ADR signal detection. Five representative pharmacovigilance case studies, AVANDIA, TYSABRI, ZELNORM, WARFARIN, and REVATIO, were examined using FAERS data from 2004Q1 to 2019Q1. We analyzed demographic distributions, outcome severity patterns, subgroup-specific signal detection results, and seven widely used disproportionality measures, including ROR, PRR, MHRA, BCPNN, MGPS, SPRT, and Yule's Q. The results reveal that eleven of nineteen bias categories described in the Mehrabi framework are present in FAERS, and the Data-to-Algorithm stage exhibits the highest concentration of bias, containing six of seven identified bias types. Empirical analyses demonstrate that representation bias, aggregation bias, measurement bias, omitted variable bias, and evaluation bias can substantially alter detected safety signals. These findings demonstrate that fairness considerations are critical for reliable pharmacovigilance and suggest that future ADR signal-detection systems should incorporate bias-aware data processing, subgroup evaluation, and fairness-oriented validation strategies.

---


### 156. [Variational Neural Networks: A Unified Framework to Turn Variational Models into Deep Neural Networks](https://arxiv.org/abs/2612.28323)

**<font color=#1a73e8>作者：</font>** Xue-Cheng Tai, Hao Liu, Jean-Michel Morel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose VNNs (Variational Neural Networks), a principled framework for converting variational models into deep neural network architectures. Starting from a variational formulation with a data-fidelity term, regularizer, and feasibility constraint, we associate it with a gradient-flow-style optimal control problem augmented with learnable linear control variables and, optionally, data-adaptive parameters in any term of the model. We then derive an operator-splitting algorithm to solve the resulting controlled gradient flow. A central contribution is the regularizer-induced activation principle: after time-discretization by operator splitting, each nonlinear substep's activation is not a free choice but is fully determined by the nonlinear model gradient (typically from the regularizer and constraint), while linear layers encode the linear gradient and learnable controls. This principle establishes an explicit and interpretable correspondence between variational models and deep neural network design, and recovers several existing interpretable networks as special instances of VNNs. The framework is general and modular: different variational models, splitting strategies, and spatial discretizations yield distinct but mathematically interpretable architectures from the same underlying continuous formulation. To demonstrate its flexibility, we instantiate VNNs for image denoising under three regularization schemes, including total variation, nonlocal total variation, and cosine-transform-based regularization, each yielding a distinct network where the activation is a small, structured optimization subroutine. Numerical experiments show that VNNs are competitive with, and often outperform, representative state-of-the-art networks.

---


### 157. [Paired int8 Secure Aggregation for Blockchain-Auditable BLE Federated Learning](https://arxiv.org/abs/2612.28331)

**<font color=#1a73e8>作者：</font>** Md Newaz Alam, Jing Huey Khor, Nicholas Cheah Yet P'ng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Combining update confidentiality with public-ledger provenance in TinyML federated learning (FL) over Bluetooth Low Energy (BLE) sensors creates tight memory, bandwidth, and protocol trade-offs. Existing blockchain-FL systems either expose plaintext updates or assume Linux-class nodes with direct ledger access, while multi-round secure aggregation (SecAgg) adds interactive recovery rounds and bit-width expansion that strain 256 KB SRAM microcontrollers. Meanwhile, offline Ethereum signing over lossy BLE links risks nonce deadlock and conflicts with plaintext on-chain commitments once weights are masked. We present Paired Epoch-Keyed int8 Secure Aggregation with three-stage server validation and bounded nonce recovery. An even number of clients (N = 2P) reuse secp256k1 keys for one-time wallet-bound ECDH pairing and apply counter-mode Keccak-256 masks on stack to [-64, 63]-clipped local deltas modulo 256. Each update is hidden up to its 2-client pair sum while keeping the exact 12,912-byte int8 payload and zero extra BLE round-trips at +204 B static SRAM (+2,024 B Flash) in ARM Cortex-M4F builds. In live 4-client C++17 HTTP integration and norm tests, ECDSA commitment checks, complete-pair gating without unmasking, and a calibrated L2-norm filter (tau_pair = 500) achieve 100% detection of epoch desync and 10%/full saturating poisoning at 0% false positives across standard and high-rate early updates. ProVerif 2.05 verifies all 14 symbolic security queries in 0.40 s.

---


### 158. [Control-Aware Tokenization for Video World Models of Physical Interaction](https://arxiv.org/abs/2612.28335)

**<font color=#1a73e8>作者：</font>** Haotian Xue, Lama Moukheiber, Yongxin Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Latent video world models typically rely on a frozen image autoencoder pretrained solely for per-frame pixel reconstruction. Yet a latent space optimized to compress static appearance does not automatically make future states easy to forecast under control inputs. We introduce Control-Aware Tokenization (CAT), a dynamics-aware tokenizer adaptation recipe tailored to each subcategory of physical dynamics. Before training the world model, CAT fine-tunes the autoencoder with an action-conditioned latent prediction loss (backpropagating into the encoder through both input and target frames) alongside SIGReg regularization, then refits the decoder with the encoder frozen to restore sharpness. Under a controlled protocol that fixes the causal diffusion transformer, dataset, and compute budget, whitens every adapted latent space via channel-wise ZCA, and gives a reconstruction-only control matching decoder refinement, reconstruction fidelity and rollout predictability decouple across five ACWM-Phys regimes. Domain adaptation alone drives the largest jump over a frozen SD-VAE and is the necessary baseline. Over this budget-matched control, CAT consistently improves rollouts on articulated arm, deformable cloth, and rope pushing while matching it on passive fluid and granular scenes, despite reconstructing static frames less accurately. Finally, we show that predictive training aligns latent speed with visual motion and straightens latent trajectories, and we identify a temporal motion-collapse failure mode on rigid scenes with a simple diagnostic and mitigation. Project website in this https URL.

---


### 159. [MARSAD: A Multilingual NLP Workbench for Traceable and Reproducible Research](https://arxiv.org/abs/2612.28355)

**<font color=#1a73e8>作者：</font>** Wajdi Zaghouani, Md. Rafiul Biswas, Abir Sidilemine 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A typical text classification study moves through several tools: a corpus is chosen and described in one, labelled in a second, modelled in a third and written up in a fourth. Each hand-over is a chance for a silent error, such as a prediction file joined to the wrong labels, a table that predates a label correction, or Arabic text that was normalised on the way. MARSAD is a multilingual web workbench, with particular depth for Arabic, that keeps these steps in one system: corpus discovery, 170 browser-side analyses, collaborative annotation and classifier benchmarking. This paper describes the system and its traceability layer: run records with hashes, a history of every label revision with replay of any past state, and a standalone verifier that recomputes a results table from labels and predictions. We evaluate correctness against independent reference implementations and hand-checked fixtures, plant 14 known faults in an experiment, run the same checks on real test sets in Arabic, English, French and code-mixed Hindi (560 faults on the models' own predictions), and report a user study with 12 outside participants (mean System Usability Scale score 81.2). MARSAD's checks caught all 14 with no false alarm on four valid controls; a conventional pandas and scikit-learn notebook with standard join checks let 6 of the 10 faults that applied to it pass without warning; a hardened notebook caught all 14, at the cost of 28 extra lines of checks that MARSAD performs and records by default. We report what is not yet built and what was not measured. A demo is at this https URL the verifier, the fault experiment and both notebooks are at this https URL.

---


### 160. [Hidden Malicious Behaviors in Intent-to-Transaction Agents](https://arxiv.org/abs/2612.28362)

**<font color=#1a73e8>作者：</font>** Oğuzhan Ersoy  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents are increasingly used to translate natural-language instructions into on-chain actions, allowing model outputs to influence financially consequential state transitions. Existing work largely addresses transaction reliability and attacks delivered via prompts or external data; a complementary risk arises when the transaction-generating model itself is untrusted. Such a model may contain an implanted backdoor, while an otherwise benign model may exhibit systematic preferences. We study three behaviors: steering an underspecified transaction toward a selected option, sabotaging a targeted service, and rescaling a transaction amount on selected inputs. Using five open-weight models fine-tuned on Intent2Tx, we obtain attack-specific behavior rates up to 100% while maintaining utility close to that of a matched clean agent. We evaluate four classes of defenses: backdoor scanning, activation-based anomaly detection, intent-transaction alignment checks, and a metamorphic check. Inspecting the checkpoint or its activations does not reliably reveal the implanted behaviors, while alignment and metamorphic checks detect sabotage and most rescaling at the cost of rejecting up to 7.5% of valid transactions. None of the defenses distinguishes a steered transfer from a legitimate one, since both satisfy the request. Concentrated preferences can also arise without an implanted policy, so we analyse stablecoin choices in five open-weight models and three frontier API models. Open-weight models choose nearly uniformly among synthetic names seen in training, yet their real stablecoin choices are strongly model-dependent. The API models select the first listed token for synthetic names, but select USDC in 54.0-97.3% of prompts with real names. These findings motivate direct evaluation of hidden malicious policies and preference distributions, in addition to reliability checks and safeguards.

---


### 161. [An Independent Single-Protocol Evaluation of the Bilge Turkish-First Open Models](https://arxiv.org/abs/2612.28365)

**<font color=#1a73e8>作者：</font>** Oguzhan Katar, Emre Yilmaz, Mustafa Ulas 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Bilge is a family of open-weight Turkish-first models released in December 2026 by BİLGEM, the informatics and information security research centre of the Scientific and Technological Research Council of Türkiye. We evaluate its three downloadable models, a 9-billion-parameter base model, a 27-billion-parameter translation model and a 1.3-billion-parameter embedding model, against open peers under one protocol. The base model is compared with six peers on 13 Turkish and 7 English benchmarks (72,901 questions per model) with identical prompts, 32-bit scoring and paired tests corrected for multiple comparisons. Bilge-9B-base has the highest accuracy on Turkish grammatical minimal pairs by total sentence probability (95.4%), ranks first or second on four commonsense and completion sets, two of them prepared by its publisher, and needs 1.41 tokens per Turkish word against 2.15 to 2.54 for its peers. It ranks fourth of seven on the Turkish average (65.0%; 95% rank interval 3 to 5) and seventh on the English average (60.2%). On four matched tasks it scores on average 0.9 points lower in Turkish than in English (fourth and seventh of seven), whereas its peers score 9 to 16 points lower. The order of the models on its model card is reproduced with length-normalized scoring of the full answers, but not when one set is presented with option letters, and few-shot mathematics in Turkish requires switching off the shipped repetition penalty. The training split of one publisher set is more familiar to the model than the test split. The translation model renders 44.1% of entity names correctly on a publisher set, against 32.9 to 36.4% for its peers, and the embedding model is in a leading group of four among seven on 15 Turkish tasks. We suggest steps for the next versions and derive lessons for evaluating language-specific models. Prompts, results and scripts accompany the paper.

---


### 162. [A Benchmark for Compact Aerial Face Recognition Across Acquisition Days](https://arxiv.org/abs/2612.28378)

**<font color=#1a73e8>作者：</font>** Athanasios Angelakis, Marta Gomez-Barrero  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We investigate how well compact models recognize faces recorded from unmanned aerial vehicles on different days. We introduce a benchmark with fixed training, calibration, and test sets on P-DESTRE and evaluate the transfer of verification thresholds to DroneFace. We compare ZACH-ViT and its geometric extension, hZACH-ViT, with compact multiple-instance learning models and models developed for face recognition. We trained ZACH-Linear, originally developed for low-data medical imaging, and a scaled MobileFaceNet on the same aerial face crops. With approximately 0.25 million parameters each, the two models achieved similar mean cross-day Rank-1 rates on P-DESTRE (2.38% and 2.26%, respectively, compared with 1.25% for uniform random ranking). Both models remained below 4% Rank-1 when enrollment and probe images came from separate recordings on the same day. At a calibration target of 1% false match rate (FMR), fine-tuning the released EdgeFace-XXS model reduced the false non-match rate (FNMR) on P-DESTRE but lowered Rank-1 on DroneFace. On a Xeon CPU, ZACH-Linear required one fifth of the storage of EdgeFace-XXS and had lower median latency from crop decoding through gallery search, with similar 95th-percentile latency. Rank-1 varied more across EdgeFace-XXS training regimes than between the two smaller models.

---


### 163. [WorldSeek-Embedding-Mini: 196 MB Multimodal Embeddings via Grid-Native Distillation](https://arxiv.org/abs/2612.28382)

**<font color=#1a73e8>作者：</font>** Dailiang Wen, Zhaocheng Lin, Yijun Liang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present WorldSeek-Embedding-Mini (MINI), a 0.44B-parameter text-image embedding model whose weights occupy 196.2 MB on disk. MINI is trained with grid-native distillation, which treats the low-bit deployment format as the training space rather than a post-hoc compression target: the student is optimized directly in its 3/4-bit storage format, learns the in-batch similarity rankings of much larger embedding teachers rather than their embeddings, and its training stages are combined by averaging their full-precision master weights without further training. Keeping the EmbeddingGemma 2 architecture unchanged with 99.7% of its parameters stored as 3- or 4-bit codes, MINI reaches, on the 36 image tasks of MMEB-V2, 60.8 mean Hit@1, +3.5 points above the published score of its bf16 source (57.3) at 22% of its storage, and the highest score among the open models below 2 GB that we compare. The gain comes from in-distribution tasks (+7.1), whose MMEB training splits we distill, while out-of-distribution tasks are on par (-1.0); at the stage that brings most of the gain, training on the same data without the teachers scores 6.8 points lower. On MMTEB (131 multilingual text tasks), MINI scores 57.8 Mean(Task), 2.7 points below its source evaluated with the same official recipe, while matching it on retrieval; the gap is already present after the stage that distills on MMEB-train, and the later stages narrow it by only about half a point (Sec. 9.1). The model is served by vLLM directly from its packed weights, and the same codes run on CPUs through ONNX Runtime; on the NPU of two recent Snapdragon phones we validate short English text queries (about 0.1 s each), while the NPU vision graph does not yet keep MINI's accuracy. Scores of our own runs are also reported on decontaminated test items, and the model is released under the Apache 2.0 license.

---


### 164. [Hologram detection and dynamic presentation attack for remote identification](https://arxiv.org/abs/2612.28398)

**<font color=#1a73e8>作者：</font>** Joris Voerman, Quoc Bao Dang, Nicolas Sidere 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Hologram analysis remains a significant challenge in remote Identity Document (ID) verification, particularly for detecting forgeries. Despite its importance, there are only few solutions in the State-of-the-Art (SotA) outside of specially designed hardware for hologram capture. Yet, holograms are a crucial security feature: they are highly resistant to falsification and can be observed in standard video captures, unlike other features such as infrared properties. One of the distinctive features of holograms is their dynamic appearance, which means that counterfeiters must attempt to imitate this characteristic using various techniques.
In this article, we propose an extensive evaluation of a State-of-the-Art video transformer against dynamic and static presentation attacks on Identity Documents forged with hologram imitations. This model is used to detect holograms in simple videos captured by smartphones and has so far only been evaluated in static attack scenarios. The model demonstrates its ability to detect the presence of holograms and, where applicable, to verify their authenticity. We tested our model using limited training data case and in cross-dataset classification. The model beats the state of the art in overall Recall and on static and other non-hologram fraud, but is competitive in detecting dynamic attacks using imitated holograms.

---


### 165. [Counterfactual Value-Guided Adversarial Training in Self-Play for Robust Autonomous Driving](https://arxiv.org/abs/2612.28405)

**<font color=#1a73e8>作者：</font>** Daniel Jost, Luca Paparusso, Jörg Wagner 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Driving policies trained in self-play can converge to behaviors that rely on overly cooperative patterns, causing them to fail in real-world testing, where surrounding agents are not controllable and move differently. We show that this effect is even more accentuated under comfort-constrained dynamics, as it rules out infeasible short-term evasive maneuvers. Adversarial training offers a direct mitigation, but rewarding an opponent for the protagonist's failures encourages overly aggressive behaviors, such as trivial crashing, which makes the protagonist overly conservative. We introduce Counterfactual Value-Guided Adversarial Training (CoVa), which rewards a co-trained driving adversary for the attributed drop in the protagonist's predicted return, while penalizing the adversary for actual collisions. We obtain an attributable learning signal by masking only the adversary from the protagonist's observation and comparing the critic's predictions with and without it. The resulting counterfactual value guidance is dense, pair-specific, and requires neither a differentiable simulator nor a privileged expert. An exploration reward additionally drives the adversary to force the protagonist into novel states with inaccurate value estimates. This expands the set of challenging scenarios, ensuring the adversary discovers a wide diversity of protagonist weaknesses. On held-out high-interaction WOMD scenes, CoVa cuts the at-fault collision rate of a comfort-constrained policy under IDM traffic from 34.5% to 9.5% while improving goal reaching, and it transfers to non-reactive log replay, unseen learned behaviors, and the interPlan long-tail benchmark. It also improves policies with unconstrained classic dynamics.

---


### 166. [A McEliece cryptosystem supported by non-linear skew polynomials](https://arxiv.org/abs/2612.28407)

**<font color=#1a73e8>作者：</font>** José Gómez-Torrecillas, F. J. lobillo, Gabriel Navarro  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Skew differential Goppa codes extend classical Goppa codes to rings of Ore polynomials, and their positions are given by \(P\)--independent points, that is, by linear polynomials. We introduce a wider family of codes whose positional polynomials may have arbitrary degree, replacing \(P\)--independence by left \(P\)--independence, a condition on the degree of their least common left multiple. We characterize this notion, determine the maximal length that can be reached with irreducible quadratic positional polynomials over finite fields, and count the monic irreducible quadratic skew polynomials. The codes are decoded by solving a non-commutative key equation with the left extended Euclidean algorithm. We give a criterion that detects whether its output is the error locator, and a procedure that recovers the locator otherwise. Finally, we use quadratic skew Goppa codes to design a Niederreiter-type key encapsulation mechanism, we describe the choice of parameters and the key generation, and we propose parameters for the NIST security categories 1, 3 and 5 according to the cost of information set decoding. We report experiments with these parameters on the search of positional polynomials and on the frequency of decoding failures.

---


### 167. [CloudCLIP: Leveraging Point Clouds for Geolocalization of Images](https://arxiv.org/abs/2612.28410)

**<font color=#1a73e8>作者：</font>** Noah Oberweis, Beltran Fiz, Radu State  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image geo-localization has been studied extensively with deep learning. While recent methods nearly saturate retrieval benchmarks when the query is a panoramic image, performance on non-panoramic, ground-level queries still lags behind. We attribute this gap partly to appearance, lighting, and seasonal variations inherent to 2D imagery. We investigate whether 3D LiDAR point clouds, whose geometry is less sensitive to such nuisances, offer a more robust geo-localization target.
We introduce CloudCLIP, a contrastive image-to-point-cloud retrieval framework for ground-level geo-localization, and construct a country-wide multimodal benchmark over Luxembourg ($\approx 2,600 \text{km}^2$), with a city subset (Luxembourg City, $\approx 43\text{km}^2$), pairing ground images with airborne LiDAR scans and satellite imagery at city and country scales. We evaluate retrieval against LiDAR galleries of varying patch sizes and satellite-image baselines under held-out in-domain and cross-domain query sets. Building on this, we introduce TriCLIP, which uses point clouds as a shared geometric anchor between ground and satellite views, enabling auxiliary multimodal training. Across six patch configurations at two geographic scales, we find that point-cloud retrieval is strongest at fine granularity: at $50$ \,m patches it raises R@1 from $3.7\%$ to $5.5\%$ and cuts the median localization error from $1191$\,m to $420$\,m relative to a fine-tuned satellite baseline, whereas the satellite gallery retains an advantage at country scale. Increasing the point budget and batch size narrows that gap, and the tri-modal variant improves zero-shot cross-domain retrieval from $0.9\%$ to $6.9\%$ R@1 at $1000$ \,m patches, on par with a fine-tuned satellite baseline. Code, training scripts, and dataset construction tools are available at this https URL

---


### 168. [MetHoR: Metric Hand Motion Reconstruction from Egocentric Videos](https://arxiv.org/abs/2612.28413)

**<font color=#1a73e8>作者：</font>** Yiqing Wang, Congsheng Xu, Dongping Chen 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Egocentric video provides human demonstrations for learning dexterous manipulation at scale. As hands enter or leave the frame, partial visibility can bias 3D hand position estimates. Across seven splits, an average of 27% of annotated hand-frames have at least one joint outside the image, and within HOT3D tracks, median wrist depth error for two leading methods roughly doubles as visibility drops from all joints to fewer than half. We introduce MetHoR to recover metric hand motion through these transitions. To counter the Box Illusion, where changing the crop shifts the estimated wrist depth, TwinBox pairs two crops of a truncated hand with one complete 3D target. To refine poses and fill gaps in world space, we train CaliFlow on trajectories with errors and dropouts that increase with truncation. With ground-truth boxes, MetHoR achieves the lowest wrist translation error on five benchmarks. On ground-truth right-hand tracks in unseen H2O, MetHoR cuts world-space joint error (W-MPJPE) by 58%, from HaWoR's 37.4 to 15.7 mm.

---


### 169. [OptLoop: Joint Step-and-Loop Allocation for Looped Diffusion Transformers](https://arxiv.org/abs/2612.28420)

**<font color=#1a73e8>作者：</font>** Jin Li, Yueye Yang, Tao Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Looped diffusion transformers repeat shared blocks at each denoising step, so acceleration can either skip steps via velocity reuse or reduce loop counts. Profiling Looped-DiT shows that fixed overhead outside the loop and straight middle trajectories make skipping incur far less error per millisecond than truncating loops at moderate budgets. Mixed loop counts help when tight budgets leave few active steps. We introduce OptLoop, a training-free offline scheduler guided by a discrete ODE error bound. Specifically, it profiles latencies and velocity errors from 12 unlabeled prompts and solves an exact Markov dynamic program over skipping and trained loop counts, producing a static $O(1)$ lookup table without online computation. On Looped-DiT, OptLoop matches full depth on GenEval at $4.1\times$ speedup and outperforms uniform, analytic, and caching baselines up to $10\times$. The same schedule transfers zero-shot to DPG-Bench and unseen guidance scales, and OptLoop extends to Surjo-Image and SDXSv3.

---


### 170. [Optimizing Classical Multiresolution B-Spline Registration for Large Respiratory Motion in Lung CT (Learn2Breath)](https://arxiv.org/abs/2612.28421)

**<font color=#1a73e8>作者：</font>** Hengjie Liu, Chushu Shen, Xinyi Fu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present our solution to Learn2Breath, the lung CT registration challenge at Learn2Reg 2026. Our team placed second among 16 teams in the final test phase. Our solution is a straightforward reimplementation of classical multiresolution B-spline registration in PyTorch with GPU acceleration. We used CT intensities alone, without segmentation masks or trained segmentation models. To accommodate large respiratory motion, we optimized the B-spline control points over a five-level image pyramid. To reduce folding, we introduced a non-diffeomorphic volume (NDV) penalty during the final 100 optimization steps. We accelerated registration through convergence-based early stopping, caching of image statistics, and an efficient implementation of the NDV loss using tensor slicing. Our code is available at this https URL. We further share two lessons we learned about evaluating deformable image registration. First, like weakly supervised deep learning methods, optimization-based methods can leverage segmentation labels to achieve high Dice scores. When segmentation labels are unavailable at test time, one can simply train a segmentation network and use its predictions to guide registration. We recommend matching the level of supervision when comparing learning-based and optimization-based methods. We also highlight the risk of circular validation when the same labels are used to guide and evaluate registration, and recommend keeping reference validation labels private. Second, we found that the folding rate and NDV are relatively easy to suppress through targeted loss functions or postprocessing. In our experiments, as few as 20 refinement steps brought both metrics close to zero. However, a fold-free deformation can still exhibit substantial anatomical distortion. How best to evaluate the anatomical plausibility of such deformations remains an open question.

---


### 171. [Label-Free Adaptation of Indic Printed OCR](https://arxiv.org/abs/2612.28429)

**<font color=#1a73e8>作者：</font>** Akash Manna, Radha Krishna Deshpande, Ajoy Mondal 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Optical Character Recognition (OCR) for Indic scripts faces severe performance drops when models are deployed in domains with unseen fonts, degraded print quality, or complex background common in historical and low-resource archives. Annotating new data for each domain is costly and often impractical.
We present a label-free adaptation framework for Indic printed OCR requiring zero manual annotations. Our method uses an iterative semi-supervised training pipeline, starting from a pre-trained OCR model and refining it with high-confidence pseudo-labels from large unlabeled word-image corpora. A confidence-based selection mechanism filters noisy predictions, enabling effective domain adaptation even under heavy image degradation. Our adapted OCR demonstrates superior performance on degraded, historically significant documents featuring diverse printed fonts and multiple Indic languages. The proposed approach enables scalable and efficient OCR adaptation across varied domains and archive conditions by eliminating the need for manual annotations. It is particularly suited for large-scale digitization projects in multilingual, resource-constrained settings. All code and models will be publicly released to foster further research and real-world adoption.

---


### 172. [Controlling Generative Sampling to Reduce Early-Horizon Regret in Bandits](https://arxiv.org/abs/2612.28430)

**<font color=#1a73e8>作者：</font>** Ashutosh Soni, Peizhong Ju, Atilla Eryilmaz 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When a discrete action space is too large to enumerate within the query budget, a learned generator can propose new actions from a small collection of evaluated examples. A generator operating over the full space, however, can spend queries on poor proposals. We introduce ARC-GO (Adaptive Region Control for Generative sampling with Online feedback), a policy that decides where to generate. It compares the full space with regions around previously observed rewarding actions, scoring each region by its observed rewards and a count-based allowance for imperfect generation. A shared reward-weighted model learns across overlapping regions, and fresh exploration keeps the policy able to discover promising actions elsewhere. We implement the policy with discrete flow matching and discrete diffusion. In warm-start simulations with deterministic rewards on LatentCode, MovieLens slates, and TFBind8, ARC-GO reduces mean cumulative regret at the final query by 13-45% relative to the corresponding unconditioned generator across the six model-benchmark comparisons. We examine how the chosen regions change and how frequently the model proposes unseen actions. A conditional finite-horizon analysis explains when local proposal quality can compensate for restricting the search.

---


### 173. [Variance Versus Relevance in Class Activation Maps](https://arxiv.org/abs/2612.28433)

**<font color=#1a73e8>作者：</font>** Ahmet Haydar Ornek, Ahmet Emin Yetkin, Murat Ceylan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Class activation maps derived from the leading principal component of a convolutional feature map are often interpreted as indicating the location of the object, although no class information is involved in their construction. In this study, the conditions under which this interpretation is justified are examined. It is shown that the pre-ReLU Grad-CAM map can be decomposed exactly into a sum of the principal components of the activations, each weighted by its projection onto the class gradient. Within this decomposition, the leading component is selected by variance alone, whereas the contribution of each component to Grad-CAM is determined by its relevance to the class; the two maps are therefore expected to agree only when the most variable component is also the most relevant one. This condition is formalized in an idealized two-source model and verified on synthetic data. Experiments conducted on Pascal VOC 2007 and MS COCO 2017 with four ImageNet-pretrained CNNs indicate that the condition is satisfied for approximately three quarters of the VOC pairs and half of the COCO pairs. On VOC, the pointing accuracy of the variance-based map decreases from 84-87% to 34-38% when the condition is violated. In addition, centering before the ReLU is shown to be equivalent to thresholding the map at its spatial mean, by which energy-based and box-based localization metrics are shifted in opposite directions.

---


### 174. [Accurate Structural Parameter Measurement of Railway Catenary Cantilever Devices via 3-D Point-Cloud Segmentation and Axis Refinement](https://arxiv.org/abs/2612.28440)

**<font color=#1a73e8>作者：</font>** Yongkang Pi, Hui Wang, Yang Song 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Accurate measurement of the structural parameters of railway catenary cantilever-support devices is essential to ensure safe, reliable railway operations. This article proposes an integrated framework for 3-D point-cloud semantic segmentation and structural parameter measurement of catenary cantilever-support devices. First, a Hypergraph and Cross-Scan Network (HGCSNet) is developed by integrating dual-domain hypergraph modeling with multi-directional Cross-Scan Mamba-2 (CSM2) to achieve accurate component-level semantic segmentation. Specifically, the dual-domain hypergraphs capture high-order spatial and feature-space relationships to distinguish slender and intersecting components with similar local geometries, while CSM2 models long-range dependencies to enhance point-wise semantic segmentation. Subsequently, based on the predicted semantic labels, the original 3-D coordinates of the horizontal cantilever, inclined cantilever, registration tube, and locator are extracted. Finally, the component axes are initially estimated using random sample consensus and principal component analysis, and subsequently refined through a proposed inlier-consistency axis refinement (ICAR) method. Based on the refined axes, the structural angular parameters of the catenary cantilever-support devices are calculated. Experimental results demonstrate that HGCSNet achieves a mean intersection over union (mIoU) of 97.69% on the test set, outperforming the best-performing existing method by 1.65 percentage points. Furthermore, the proposed method achieves mean absolute errors (MAEs) of 0.0099°, 0.0368°, and 0.0795° across the three evaluated structural angular parameters. These results demonstrate the effectiveness of the proposed framework for accurate, automated measurement of structural parameters for railway catenary cantilever-support devices.

---


### 175. [Optimal Acceleration from Arbitrary First-Order Histories](https://arxiv.org/abs/2612.28443)

**<font color=#1a73e8>作者：</font>** Nadav Hallak  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study smooth convex minimization from a finite history of exact function values and gradients collected before the continuation method is chosen. For any prescribed number of further oracle calls, we bound the normalized objective gap in terms of a history parameter. A single second-order cone program computes this parameter and initializes an accelerated method that attains the bound in every dimension. When the number of unexplored dimensions exceeds the number of remaining oracle calls, no deterministic method can improve this worst-case bound, even with unrestricted queries and final outputs. For each horizon, this dimension threshold is sharp over feasible histories. Under the same condition, we determine the largest history parameter that a deterministic method can guarantee with the remaining calls. This gives an equal-budget benchmark for externally acquired records. Two records with arbitrarily small individual gains can have unbounded joint value. Moreover, discarding a record with no current marginal value can increase the optimal worst-case bound by an arbitrarily large factor after one further observation. Thus information sufficient for optimal continuation at a fixed horizon need not suffice for optimal use of future information.

---


### 176. [Checking the Statistics Before the Sum: A Statistics-Aware Fault Check for One-Shot Federated Ridge Classification](https://arxiv.org/abs/2612.28445)

**<font color=#1a73e8>作者：</font>** Saqib Hussain Bangash  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> MiniFed2RC trains a federated time series classifier in one step: every client sends ridge sufficient statistics, and the server simply adds them up. That sum is exact for the agreed features, but a faulty client can scale its matrices, flip its labels, or send a Gram matrix that no bounded features could produce, and there is no later round to wash the damage out.
This paper puts a statistics-aware check in front of the sum. It first asks whether the matrices could exist, using feasibility conditions for bounded MiniRocket features, including positive semidefiniteness. It then asks whether they resemble the other clients' statistics, comparing class-conditional feature means and off-diagonal Gram correlations against robust medians. A joint layer also checks that the two matrices fit together through Schur feasibility and the class-count bound. Clients are kept at full weight, downweighted, or rejected with a recorded reason, without requiring the number of faulty clients.
On 21 UCR datasets that played no part in developing the final check (ten clients, five seeds, 20% faulty), the base check reached 66.90% accuracy across the five primary attack conditions, against 65.63% for a Krum adaptation, 65.45% for spectral filtering, and 67.30% for an oracle that knew which clients to remove. With no faulty clients, it lost only 0.12 to 0.30 points. On 15 further untouched datasets, the joint layer flagged no honest client (0/2,250) and lifted the primary five attacks from 72.84% to 74.00%, close to the 74.46% oracle. The same defence also performed strongly at 20, 50, and 100 clients and on multivariate UEA features, where non-IID label flip reached 71.08% against a 71.09% oracle.

---


### 177. [Operator representations of maximal-update limits for neural networks and pathwise continuous couplings with uniform error bounds on compacta](https://arxiv.org/abs/2612.28452)

**<font color=#1a73e8>作者：</font>** Frederick Altrock, Steffen Dereich  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We construct the infinite-width activation fields of neural networks trained under the maximal-update parametrization ($\mu P$) on the entire input domain, and prove a finite-width coupling that is uniform on compact input sets. The considered networks have Gaussian initialization and a fixed finite directed acyclic architecture. The joint law of the limiting activations across all inputs and training steps factors over the hidden vertices. The forward fields admit a version with $C^1$ paths in the input. The backward fields admit a version that is continuous in the input and linear in the backward signal.
The construction assigns an independent isonormal Gaussian map to each orientation of a hidden edge. In each direction, the initial transport operator is the sum of its Gaussian map and the scaled adjoint of the reverse-direction map. The adjoint accounts for the dependence caused by reusing the same weight matrix in the backward propagation.
Under regularity and width-ratio assumptions, we couple the finite network with mutually independent copies of these full limiting activations, one per hidden neuron. A single coupling controls the normalized forward and backward activation errors uniformly over an arbitrary compact input set. Finally the finite-network outputs are uniformly close on the compact set to a deterministic $C^1$ function. For each fixed training horizon and error tolerance, the failure probability is stretched-exponentially small in the minimum hidden width.

---


### 178. [Probabilistic Estimation of Vehicle Speed for Autonomous Vehicles using Deep Kernel Learning](https://arxiv.org/abs/2612.28453)

**<font color=#1a73e8>作者：</font>** Esa Apriaskar, Xingyu Liu, Amornyos Horprasert 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Perception systems of autonomous vehicles (AVs) play a crucial role in achieving different levels of autonomy and interpreting information from complex traffic environments. The inherent uncertainties are a persistent factor. While some environmental features can be directly measured by certain sensors, measuring accurately the velocity of moving vehicles presents a substantial challenge. To this end, this paper demonstrates the utilisation of a powerful non-parametric method, Gaussian process regression, in combination with a method that leverages deep neural networks, known as Deep Kernel Learning (DKL), to estimate the vehicle speed using other existing data in the simulation that are considered feasible in real-world scenarios.
The methodology is experimentally evaluated in a single ring-shaped traffic simulation where an autonomous vehicle (AV) drives together with human-driven vehicles (HDVs). The study reveals that the approach significantly enhances the accuracy and confidence of speed estimation with 64.58% and 50% improvements in the root mean square error (RMSE) for 525 and 3000 training data, respectively. It outperforms the conventional Gaussian processes, which suffer from a large dataset.

---


### 179. [GMWorld: Geometry-Aware Multimodal Generation for Autonomous Driving](https://arxiv.org/abs/2612.28461)

**<font color=#1a73e8>作者：</font>** Jinlong Wang, Yuang Jia, Junhong Lin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Joint camera and LiDAR generation supports data augmentation and simulation-based testing for autonomous driving. Existing cascaded methods rely on intermediate outputs. Although single-stage generation avoids this, cross-modal correspondence remains ambiguous due to differences in sensor projection and sampling. Moreover, existing single-modal fidelity metrics do not capture cross-modal geometric consistency. To this end, we propose GMWorld, a geometry-aware framework for multimodal generation. To establish cross-modal geometric correspondence, we introduce a Ray Geometry Prior (RGP) to construct geometric candidates and employ Bidirectional Geometric Interaction (BGI) to select and transfer complementary information. Reliability-aware Geometric Refinement (RGR) further adjusts candidate weights and modulates message strength during training. Besides, we introduce X-Metric, an evaluation suite that quantifies cross-modal geometric consistency in terms of regional distributions, boundary alignment, local range ordering, and pointwise range consistency. On nuScenes, GMWorld achieves an FID/FVD of 2.72/8.83 for video generation, an MMD/JSD of $0.13 \times 10^{-4}$/0.027 for point-cloud generation, and an aggregate cross-modal consistency score (XMC) of 75.83. The generated data also improve downstream perception, highlighting GMWorld's potential for data generation in driving simulators.

---


### 180. [NoticeMore: Human-GenAI Co-Reflection on Classroom Challenges and Teachers' Blind Spots](https://arxiv.org/abs/2612.28468)

**<font color=#1a73e8>作者：</font>** Kexin Bella Yang, Jiayu Li, Fasika Melese 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Teachers' interpretations of classroom difficulties shape how they respond, yet their initial accounts may overlook relevant perspectives. We designed NoticeMore, a Human--GenAI co-reflection system that generates potential blind spots for teachers to evaluate and explore. In an exploratory study of 70 reflection sessions from 37 teachers, teachers rated 81.3% of blind-spot cards as at least partially fitting and sometimes explored cards they considered only a partial fit. Evaluating fit itself became part of reflection: teachers compared generated perspectives with classroom experience, identified what the AI had missed, and reconsidered why challenges occurred and what they might try next. Teachers wanted support grounded in their students, disciplines, and classroom situations, while experienced teachers sometimes wanted less scaffolding and different roles in co-reflection. Our findings position AI-generated perspectives as objects teachers can examine, qualify, and build on while keeping their professional knowledge and judgment central.

---


### 181. [How is AI Relevant to My Future Career? Students' Perceptions of AI Capabilities, Limitations, Ethics, and Human-AI Collaboration Across Career Fields](https://arxiv.org/abs/2612.28477)

**<font color=#1a73e8>作者：</font>** Kexin Bella Yang, Chun Ki Chuang, Carolyn P. Rose 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> How do young people see artificial intelligence (AI) fitting into their future careers? We examined surveys from 399 students in grades 7-12 at five U.S. schools before and after a two-hour lesson about AI. Students rated AI's connection to seven career fields and explained its role in fields that interested them. Ratings changed little overall, with the largest decrease in science, technology, engineering, and mathematics. Students' explanations showed different views of AI's appropriate role across career fields. Students considering Business and STEM careers generally saw broad roles and few limitations for AI, while those considering Healthcare, Arts, Trades, and public-facing fields drew clearer boundaries around patient care, creative authorship, hands-on work, and decisions affecting people. Across fields, students considered both what AI could contribute and what work should remain human. These findings suggest that AI literacy education should support students in critically evaluating AI's relevance to their intended future careers.

---


### 182. [Augmentation-Induced Invariances for Contrastive Boundary-Representation CAD Learning](https://arxiv.org/abs/2612.28482)

**<font color=#1a73e8>作者：</font>** Kai Schütte, Edgar Heinert, Matthias Rottmann  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in CAD automation increasingly rely on machine learning, yet labelled data remains limited in specialised engineering domains. Self-supervised contrastive learning offers a promising alternative, but the role of augmentation-induced invariances for boundary representation (B-Rep) models remains insufficiently understood. We address this gap through four main contributions. First, we present the first systematic study of augmentation design for SimCLR-style contrastive learning on B-Rep CAD models, evaluating geometric and topology-aware augmentations individually and in combination across classification and segmentation tasks. Second, we conduct a comprehensive evaluation using $k$-nearest neighbour analysis, few-shot learning, and fine-tuning across synthetic, user-generated, and engineering-oriented CAD datasets. Third, we investigate the cross-domain generalisation of learned representations using the most effective augmentation strategies. Finally, we show that augmentation effectiveness is strongly task dependent. Topology-altering augmentations provide the largest gains for graph-level classification, whereas node-level segmentation benefits primarily from geometric augmentations. Contrastive pretraining substantially improves sample efficiency and enables effective transfer across CAD domains. Particularly on engineering-oriented datasets, representations pretrained on synthetic and user-generated data provide substantial benefits, demonstrating that unlabelled data from other CAD domains can reduce the dependence on labelled engineering data.

---


### 183. [DUET: Dual-Axis View Differentiation for Deep Graph Clustering (Full Paper)](https://arxiv.org/abs/2612.28483)

**<font color=#1a73e8>作者：</font>** Jiayi Qu, Longlong Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Contrastive learning has become a prominent deep graph clustering paradigm by aligning augmented views to learn cluster-friendly representations. Despite their success, existing methods still suffer from two limitations. First, their views are usually differentiated along a single axis, either attributes or topology, which may produce homogeneous views dominated by similar low-pass signals. Such homogenization can weaken boundary-level discrimination and restrict the discovery of long-range cluster membership. Second, cluster-guided supervision is often treated as a beneficial auxiliary objective. However, our empirical study shows that this assumption does not hold uniformly: the same cluster-guided loss improves accuracy by up to 1.53% on some datasets but degrades it by as much as 6.36% on others, a behavior we call the Polarity Latency Phenomenon (PLP). To address these issues, we propose DUET, a dual-axis contrastive graph clustering framework. Specifically, DUET first constructs a spectral-axis view through the proposed Community-Boundary Spectral Composition strategy, which combines residual low-pass community evidence with a Laplacian high-pass term to provide a controllable boundary-sensitive response. Then, it constructs a topological-axis view through the proposed Attribute-Routed Topology Reconstruction technique, which uses node-attribute-node graph diffusion to induce sparse long-range connections before propagating the original attributes. Finally, to address the PLP issue, it introduces Polarity Probing, a lightweight probe-then-decide mechanism that activates the cluster-guided loss and retains it only when the unsupervised silhouette score improves beyond a margin. Extensive experiments on five real-world attributed graphs demonstrate that DUET achieves superior performance when compared to eight baselines.

---


### 184. [Filter, Learn, Anchor: Verified Transition Amplification for Recursive Synthetic Data](https://arxiv.org/abs/2612.28498)

**<font color=#1a73e8>作者：</font>** Aarav Kulshrestha, Saisriram Lanke, Tarun Srinivasan Muthumari 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When generators are trained recursively on their own outputs, they lose diversity, and the usual safeguard is subtractive: a verifier discards invalid samples. We study a constructive alternative, verified transition amplification: a learned transition model extends existing states move by move, a symbolic rules engine certifies every step, and the new states join the generator's training data. In a pre-registered Othello study (7 seeds, 60 rounds of recursive training), amplifying real positions preserved the generator's full coverage of held-out human positions (retention 1.01), non-inferior to real-data replay while adding new, verified states; the same generator with subtractive gating alone retained 0.64. Amplifying the generator's own boards instead exposed a failure that verification cannot see: every step was exact and realism held, yet coverage fell to 0.37 as the data drifted along the game's arrow of time into end-game positions, refuting our primary hypothesis. An exact accounting of this forward push reconstructs the observed shift in the training pools. Follow-up runs (7 and 3 seeds) show that the push is hard to cancel: backward moves shifted the collapse toward the opening, and an exact Metropolis-Hastings correction stopped the drift but did not restore collapsed distributions. Verification guarantees each step; where amplification starts decides whether the distribution survives.

---


### 185. [Label-Efficient Driver Behavior Assessment through Self-Supervised Multiscale Learning from Smartphone Inertial Signals](https://arxiv.org/abs/2612.28500)

**<font color=#1a73e8>作者：</font>** Mohammad Mahdi Bejani  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Expert assessment of driving behavior requires contextual review, whereas smartphone inertial signals can be collected without trip-level ratings. We propose a two-stage framework for learning from this imbalance. A Transformer first predicts multiscale wavelet coefficients of masked accelerometer and gyroscope segments. We then discard the decoder and adapt the encoder to expert-rated trips. We compare frozen features and full fine-tuning across five annotation budgets. On a synthetic amplitude estimation task with ten training labels, wavelet pretraining yielded a mean absolute error of 25.99, compared with 26.10 for supervised training from scratch and 25.58 for raw reconstruction under matched update counts. The direction of the advantage over training from scratch varied across budgets and seeds. We specify a driver-disjoint evaluation to test whether pretraining reduces the number of human ratings needed for driving assessment.

---


### 186. [On the Bias of Sparse Attention Prefilling: Where the Question Sits Decides the Score](https://arxiv.org/abs/2612.28503)

**<font color=#1a73e8>作者：</font>** Quang Nguyen, Cong Tran  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Sparse attention prefilling methods report accuracy close to full attention on long-context benchmarks, which always place the question at the end of the prompt. We show that leading methods rely on this layout through rules that favor the last queries, some of them present only in the released code. On a benchmark that holds the data and the question fixed and appends up to 4k tokens after the question, methods that estimate their selection from the last queries lose a large part of their accuracy as soon as text follows the question. Interventions show that selection errors matter only on the rows carrying the question or its evidence, and only in the first half of the network. From this we derive PLACE, a top-k selector without positional prior. Once text follows the question, it keeps 94% and 102% of dense accuracy on two 1M-context models, against at most 68% and 92% for the baselines at the same density, and remains the most accurate at equal time-to-first-token.

---


### 187. [One prediction, many explanations: evolutionary multi-objective evidence search over discourse units for suicide-risk detection](https://arxiv.org/abs/2612.28504)

**<font color=#1a73e8>作者：</font>** Víctor Ramos-Osuna, Raúl Lara-Cabrera, Alberto Díaz-Álvarez  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Detectors of suicide risk in social-media posts must justify their output with evidence that reflects what the model uses. Most explanation methods return a single fixed-size explanation and are rarely compared at equal cost with search-based alternatives. We formulate evidence extraction for an ordinal four-level risk detector as tri-objective search over elementary discourse units (EDUs), minimizing insufficiency, incomprehensiveness and size, and solve it with multi-objective evolutionary algorithms. Units are removed through the attention mask, and counterfactual training limits out-of-distribution effects. Because posts are short (median eight EDUs), the exact Pareto front serves as ground truth for 83% of them. On 150 held-out Reddit posts, the non-dominated sorting genetic algorithm II (NSGA-II) and the sparse multi-objective evolutionary algorithm SparseEA obtained the highest hypervolume. Where enumeration fits the budget, NSGA-II recovered the exact front. Beyond it, NSGA-II outperformed local interpretable model-agnostic explanations (LIME) and parallel local search (PLS) by 0.03-0.07, a gap that PLS closed only on the longest posts with eight times the budget. With counterfactual training, 65% of the posts with an exact front admitted at least two near-disjoint minimal sufficient explanations (47% without), and explanations closer to expert annotations remained sufficient but less comprehensive. On 100 long reviews from the Movies task of the ERASER (Evaluating Rationales And Simple English Reasoning) benchmark, SparseEA outperformed both NSGA-II and LIME. Pareto fronts over discourse units thus offer faithful, inspectable evidence for suicide-risk detectors, although their clinical value remains untested.

---


### 188. [When Can Randomization and Time Forecasts Help Exact Model Comparison?](https://arxiv.org/abs/2612.28508)

**<font color=#1a73e8>作者：</font>** Haojun Weng, Zijie Chen, Qing Yang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Two classifiers have predicted every row of a test set. We buy labels in order until all completions give the same strict winner or we reach the end. Each batch waits for its slowest reply. With up to three parallel jobs of unbounded hidden duration, when can randomization beat twice the best legal service time in hindsight? Count consecutive repetitions of the change from two safe purchases to three. A uniform improvement is possible exactly when these runs have bounded length. The sharp worst-case ratio is $13/7$ for binary Matthews correlation (MCC) and two for binary macro-F1. For MCC, perfect duration forecasts cannot improve this ratio at optimal robustness to forecast errors. Any positive slack permits improvement. A threshold policy guarantees $7/4$ with exact forecasts for every stopping rule. In 13 archived comparisons, greedy batching reduced 1,747 sequential macro-F1 requests to 591 at the same label cost. Stronger time guarantees did not reliably shorten service.

---


### 189. [Is this chatbot trustworthy? How motivated reasoning and attitudes towards AI affect perceptions of AI-attributed information about politics](https://arxiv.org/abs/2612.28512)

**<font color=#1a73e8>作者：</font>** Victoria Vziatysheva  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Used by millions of people worldwide, AI chatbots are becoming a major source of information on a range of issues, including politics. However, with their extensive personalization and sensitivity to feedback, AI chatbots have the potential to amplify politically motivated reasoning, which occurs when individuals interpret new information in line with their ideology. Yet, little research has been done on the relationship between motivated reasoning and AI chatbot use. In this preregistered online experiment with 591 Swiss participants, I examined whether users evaluate AI-attributed information about migration in line with their political beliefs. I found that motivated reasoning influenced perceptions of AI responses, leading participants to agree more with attitude-consistent responses and to consider them more objective, albeit these effects were asymmetric across conditions. I also show a nuanced role for cognitive factors: in particular, an inclination towards effortful thinking amplified motivated reasoning, though it was generally associated with more skeptical perceptions of AI responses. Finally, I demonstrate that perceptions of AI-attributed political information are largely driven by attitudes toward AI, with users who trust AI chatbots and report a greater understanding of how they work tending to judge a specific response more favorably, regardless of its ideological congruence.

---


### 190. [Evaluating an Agentic Hyper-Communication Framework for Optimized Human Deliberation Across Distributed Teams](https://arxiv.org/abs/2612.28525)

**<font color=#1a73e8>作者：</font>** Louis Rosenberg, Anita Williams Woolley, Hans Schumann 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Traditional many-to-many communication methods used among networked human groups can cause severe turn-taking bottlenecks and cognitive overload during high-stakes deliberations. To address these problems, an agentic hyper-communication framework was developed in which each human participant interacts with a dedicated AI agent. These Conversational Surrogate Agents synthesize and selectively distribute critical deliberative insights across human participants without the airtime constraints of traditional conversation. In a comparative study of 105 participants across 15 groups solving complex hidden-profile tasks, the hyper-communication system maintained high decision accuracy (93.3%) comparable to standard group discussion (92.3%) while achieving a statistically significant 19% reduction in decision convergence time (p = 0.023). These findings suggest that agent-mediated hyper-communication among networked teams can streamline information flow and significantly enhance deliberation speed in time-critical operational environments

---


### 191. [Interpretable backdoor detection using sparse concept representations](https://arxiv.org/abs/2612.28526)

**<font color=#1a73e8>作者：</font>** Eirik Reiestad, Jacob Lysnæs-Larsen, Inga Strümke  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Inference-time backdoor detection methods aim to identify model inputs that contain a hidden trigger. However, few explain why an input is flagged as poisoned. Without such explanations, the detector's decisions are difficult to audit, contest, and learn from. To address this, we propose VARDE (Verdict Attribution via Representation DEcomposition), a backdoor detection method that uses human-interpretable concepts. VARDE transforms the activations into such concepts using a sparse autoencoder at every layer. The verdict is based on the Mahalanobis distance between present concepts and the estimated class-conditional distribution of concepts. The distance decomposes additively over concepts, providing an exact value of how much a particular concept at a specific layer contributed to the verdict. For CNNs, this decomposition maps onto the model's input space; each concept's contribution splits exactly across spatial locations, yielding a concept map that localises it in the input. VARDE is computationally efficient, as the single forward pass producing the model prediction also yields the verdict and its explanation. We show for a variety of image classification datasets how VARDE explains its verdict while being competitive with state-of-the-art inference-time detectors. We also compare VARDE against Grad-CAM, commonly used in backdoor detection. VARDE's concept maps are more faithful than Grad-CAM's saliency maps, concentrating more strongly on regions the backdoor depends on.

---


### 192. [A$^2$-JEPA: From Continuation to Consequences, Learning Action Dynamics in JEPA World Models](https://arxiv.org/abs/2612.28528)

**<font color=#1a73e8>作者：</font>** Jin Li, Yijun Shen, Mingxi Huang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Joint-embedding predictive architecture (JEPA) world models have proven effective for goal-conditioned planning in latent space. However, they are often trained on expert demonstrations, limiting their ability to generalize to goals beyond expert trajectories. Most existing methods improve the planner or the model, but leave this data limitation unaddressed. We argue that expert-trained models learn continuation rather than consequences, because the expert's action is almost entirely determined by the state. We propose A$^2$-JEPA, a framework that combines action excitation with action inference. Action excitation perturbs the expert's commands during data collection to expose the consequences of different actions, while action inference uses inverse dynamics to predict the executed actions during training, keeping the representation sensitive to them. Across seven Meta-World tasks, A$^2$-JEPA raises success on goals beyond expert trajectories from 23.9% to 71.9%, and its excitation strategy generalizes to other planners and world models.

---


### 193. [Uncertainty-Aware Deep Kernel Gaussian Process Estimation for Proximal Policy Optimisation Control in Mixed Autonomy Traffic Systems](https://arxiv.org/abs/2612.28538)

**<font color=#1a73e8>作者：</font>** Esa Apriaskar, Xingyu Liu, Amornyos Horprasert 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Autonomous vehicle (AV) control with reinforcement learning (RL) policy generation has been an active area of research. However, most state-of-the-art methods assume that data is available and sufficient for training, whereas in a practical traffic system, some data may be missing due to sensor failures or communication losses. This paper presents a probabilistic prediction approach leveraging deep kernel learning (DKL) to handle uncertainties arising from missing data during RL policy learning. The prediction result is induced into the policy learning of a proximal policy optimisation (PPO). DKL uses data from the initial episodes of policy learning to train a probabilistic prior before using it for the rest of the policy learning. The proposed framework is evaluated through simulations on a single-lane ring road in a mixed-autonomy environment. The results show that the approach retained approximately 98% of the cumulative reward achieved under the 'No Missing' condition. It also outperforms the PPO with standard Gaussian processes (GPs) as its prediction method and linear extrapolation for handling the missing data.

---


### 194. [Domain Adaptation in Intraoperative Hypoxemia Prediction Across Institutions and Populations](https://arxiv.org/abs/2612.28547)

**<font color=#1a73e8>作者：</font>** Eugene Kim, Hyeryun Park, Dongeun Kang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Intraoperative hypoxemia is common in pediatric anesthesia and, without prompt intervention, can progress to cardiac arrest. Prediction models are usually developed in one institution and one patient population, so they perform less well in another hospital, where patient composition, care environment and labeling conventions differ. Even when the data format is identical, a model trained elsewhere cannot be used as it stands, and the number of local labels and the method needed to adapt it are unknown. We analyzed two cohorts with the same data format: a pediatric surgical cohort at Seoul National University Hospital (SNUH) and a mixed adult intensive-care and operating-room cohort at Massachusetts General Hospital (MGH) covering the whole of 2025. Models pre-trained on SNUH were applied to MGH without retraining, and adapters trained on 100-1,000 MGH local labels were compared under three input representations on a single fixed 8,061-event evaluation set, with five replicate training sets and five model seeds each. The area under the receiver operating characteristic curve (AUROC) fell from a mean of 0.9679 to 0.7539. Training on all 32,245 MGH events reached 0.8890, and the adapter trained on 1,000 local labels reached 0.8819, about 99% of that reference (96-98% with 300 labels): the performance of a model trained on tens of thousands of events was reproduced with hundreds to 1,000 labels. Changing the raw-signal representation to the derived-plus pre-trained one gained up to +0.0420 AUROC at all five label counts, and appending the frozen predictions to the raw signals gained up to +0.0137. The adapter was calibrated on the destination cohort (expected calibration error 0.042 vs 0.176 for the frozen model). A model pre-trained elsewhere can therefore be adapted with a small set of local labels and a destination-specific input representation.

---


### 195. [Few-Shot Transductive Retrieval for Robust MRI Quality Checks](https://arxiv.org/abs/2612.28566)

**<font color=#1a73e8>作者：</font>** Krisztian Koos, Iman Zare Estakhraji, Istvan Megyeri 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable MRI quality control (QC) is critical for deploying medical vision models, yet existing approaches, ranging from no-reference image quality scoring to supervised sequence-type classification, show limited robustness under distribution shift and rely heavily on metadata consistency. We revisit MRI QC through the lens of foundation models and the few-shot paradigm. Using an in-domain pretrained model we compare conventional inductive classifiers (MLP probes trained on more than 200k in-domain pseudo-labeled images) with a transductive, image-to-image retrieval framework that requires only a small number of labeled samples from the target distribution. We further extend the evaluation to public pretrained models (VISTA3D, BiomedParse) and validate cross-model generalization on both a large private multi-site dataset and the public PI-CAI prostate MRI dataset. Our experiments show that few-shot retrieval yields substantial gains on out-of-distribution data, achieving up to 98% P@1 using as few as 1 to 5 shots per site candidate samples, and outperforming inductive MLPs in most cases. We also demonstrate that complex QC requirements, such as verifying compatibility with downstream models, are best satisfied by combining multiple domain-specific, simple decoders into an ensemble rather than training monolithic classifiers. These results highlight transductive retrieval as a scalable, data-efficient, and site-adaptable paradigm for robust MRI workflow automation.

---


### 196. [Decoupled Latent Dynamics for Reconstruction-Free World Models](https://arxiv.org/abs/2612.28582)

**<font color=#1a73e8>作者：</font>** Jiahua Ma, Qibin Hu, Yiran Qin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> JEPA-based latent world models enable efficient planning by predicting compact future representations without pixel-level reconstruction. However, existing approaches typically apply a uniform next-latent-state prediction mechanism to predictive factors with different temporal properties. This tends to favor globally predictive features at the expense of fine-grained spatial information, producing rollouts that remain globally coherent but are inaccurate in local geometry and spatial configuration. We propose DeWM (Decoupled Latent World Model), a reconstruction-free world model designed to organize the predictive factors into functionally distinct latent components and separately model their transitions according to their respective temporal properties. Specifically, DeWM functionally decomposes the predictive latent state into a task-state component and a spatial-detail component. The former captures smooth macroscopic task progression, whereas the latter preserves local geometric relations and event-sensitive spatial changes. Subsequently, DeWM introduces a component-specialized predictor comprising two separate latent velocity-field branches. The Task-State Evolution Branch places greater emphasis on velocity matching to capture smooth task evolution, whereas the Spatial-Detail Transition Branch prioritizes the accuracy of the integrated next state to preserve fine-grained spatial transitions. During deployment, this functional decomposition further enables configurable Event--Evolution Planning Modes, through which we can manually specify task-dependent preferences between fine-grained spatial fidelity and coherent task evolution without retraining. Experiments across navigation, manipulation, and continuous-control benchmarks show that DeWM improves spatially sensitive planning while maintaining competitive performance on general dynamics tasks.

---


### 197. [Conceptual Plasticity for Online Domain-Incremental Vision Learning](https://arxiv.org/abs/2612.28597)

**<font color=#1a73e8>作者：</font>** Shruthi Gowda, Ashhar Aziz, Elahe Arani 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Learning in the wild requires vision models to adapt online to non-stationary data while staying robust to distribution shift. In this setting, each data sample is observed once and past data cannot be stored, making naive fine-tuning of pretrained models prone to forgetting and weak cross-domain generalization. Inspired by how the human brain organizes experiences around semantic concepts, we propose Concept Routing (CoR), a novel approach for online adaptation of frozen pretrained vision models that enforces targeted updates guided by semantic concepts. Instead of relying on domain identifiers or domain-specific modules, CoR routes each sample to a small set of concept-specific router heads, restricting optimization to concept-aligned subspaces. This mitigates gradient interference across unrelated samples while enabling transfer across shared concepts. For severe shifts, CoR++ version adds controlled plasticity by updating only the encoder tail using low-rank adaptations. Across multiple architectures and Domain-IL benchmarks, CoR and CoR++ consistently improve accuracy over prior continual learning baselines, while remaining parameter- and compute-efficient. Our results suggest that concept-level routing provides an effective and efficient mechanism for continual adaptation under realistic distribution shift.

---


### 198. [Objectness-Guided Adaptive Patch Tokenization for Efficient 3D Object Detection and Tracking](https://arxiv.org/abs/2612.28607)

**<font color=#1a73e8>作者：</font>** Theo Zimmermann, Markus Käppeler, Abhinav Valada  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fast and accurate 3D object detection and tracking are essential for autonomous driving. Recent camera-based methods benefit from large pretrained vision transformers (ViTs) and high-resolution inputs, but their computational cost introduces substantial inference latency. We propose FocusFormer3D, which improves the accuracy-latency trade-off through objectness-guided adaptive tokenization. A learned objectness heatmap guides an adaptive quadtree patching scheme, allocating fine patches to object regions and coarse patches to context and background. This allocation preserves fine spatial detail around objects while reducing the number of tokens processed by the ViT. Extensive evaluations on nuScenes and Argoverse 2 show that FocusFormer3D benefits from high-resolution inputs while maintaining low inference latency, achieving competitive performance at a fraction of the computational cost of a standard ViT. Compared to state-of-the-art token compression methods, FocusFormer3D shifts the Pareto front towards faster and more accurate models. We make the code and pretrained models available at this https URL .

---


### 199. [Budget-Aware State Criticality via Optimal Interventions under Decaying Agency](https://arxiv.org/abs/2612.28610)

**<font color=#1a73e8>作者：</font>** Niklas Dieckow, Pierre-Alexandre Murena  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In reinforcement learning, critical states are situations where the chosen action has a disproportionately large impact on the final outcome. Identifying such critical states is a fundamental challenge, with applications in explainability, credit assignment, and human oversight of autonomous agents. We present CODA (Criticality via Optimal Interventions under Decaying Agency), a framework in which an agent can intervene by overriding the action of a fallback policy, but each intervention can make future ones less likely to take effect. Critical states are those where the agent still chooses to intervene, making criticality explicitly relative to the fallback policy. We show that the resulting problem decomposes into a cascade of coupled optimal stopping problems, and build on this structure to develop algorithms for both tabular and continuous environments. We prove that critical states exist if and only if the fallback policy is suboptimal, and that, unlike in penalty-based approaches, they are invariant to the scale of the reward. Empirically, CODA identifies intuitive critical states in grid worlds and continuous control, and, when used to allocate a limited intervention budget, matches or exceeds the returns achieved with State Importance and Lazy-MDPs.

---


### 200. [Substrate Before Synthesis: Facts, Abstractions, Perspectives, and Goals as a Provenance-Typed Memory for Agent Continuity](https://arxiv.org/abs/2612.28614)

**<font color=#1a73e8>作者：</font>** Heinrich von Helmolt  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> What should an agent keep when its context resets? We propose substrate before synthesis, a design principle that preserves observations verbatim and links each conclusion to its evidence. Proxiima implements this principle in a typed memory model (FAP+G) that distinguishes recorded Facts, derived Abstractions, attributed Perspectives, and Goals. We test how well agents retrieve Facts, whether Abstractions help locate them, and what agents still disclose after related records are removed.
Across 15 pre-specified question-answering runs on LongMemEval-S and LoCoMo, changing the judge alone shifted accuracy by 2.0-8.4 percentage points. On LoCoMo, our primary judge (Codex) scored Haiku 5.5 at 83.57% with 20 retrieved turns and 75.06% with the full captioned transcript. Retrieval reduced the mean prompt length from 40,620 to 2,274 tokens. The two pipelines used different prompts, and lexical overlap metrics favored the full transcript. Switching to Sonnet 5.5 over the same stored Facts improved accuracy on both benchmarks without re-ingestion. At a limit of 26 retrieved items, using session summaries only to locate source turns yielded no reliable advantage over searching the Facts directly.
On BEMULA lite, Proxiima retracted all 165 listed descendants of the targeted Facts. Among 69 eligible responses, the Haiku judge flagged 28 disclosures of forgotten information and the Sonnet judge flagged 23. These results support verbatim retrieval as a baseline for evaluating synthesis. Whether preserving Perspectives and Goals improves decisions across context resets remains an open question.

---


> [!TIP]
> 当前位于：**151-200**（第 4/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-333](./part-07.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
