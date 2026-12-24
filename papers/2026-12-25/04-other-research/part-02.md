# 📦 其他研究 | 2026年12月25日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

---

### 51. [Refuting the Noisy k-LIN Conjecture](https://arxiv.org/abs/2612.38101)

**<font color=#1a73e8>作者：</font>** Zihan Zhang, Jiaqing Zhu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We refute both the decisional and search noisy $k$-LIN conjectures of Ghosal, Hair, Jain, and Sahai (STOC 2025) over large prime fields. For any fixed $\epsilon,\delta>0$ and infinitely many $n$, we construct supports with $n$ variables and $n<m=O(n^{1+\delta})$ equations, each involving exactly $k=\Theta(\log n)$ variables. Every set of $t\le n^{\Omega(1)}$ equations involves at least $(1-o(1))kt$ distinct variables. At noise rate $(\log n)^{-1-\epsilon}$, a deterministic polynomial-time algorithm distinguishes noisy answers from uniform with negligible error for every assignment of nonzero coefficients over $\mathbb{F}_p$, where $p=n^{\Omega(1)}$. Moreover, under independent uniform nonzero coefficients, we recover the entire secret in deterministic polynomial time with high probability.

---


### 52. [Pursuing the Substance of Rigor: On Replicability, Reproducibility, and the Empirical Foundations of Visualization Research](https://arxiv.org/abs/2612.38107)

**<font color=#1a73e8>作者：</font>** Arran Zeyu Wang, Sheng Long, Matthew Kay 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Since Kosara's questioning of the soundness of visualization's scientific foundations a decade ago, researchers have paid increasing attention to reproducibility and replicability. Yet we still see few instances of replication within visualization literature and lack consensus on actionable guidelines for employing these ideas to enhance scientific integrity. This paper presents interviews with 28 experienced visualization researchers, focusing on reproducibility, replicability, and their role in promoting rigorous empirical foundations in visualization research. Although experts agree on the importance of reproducibility and replicability, their opinions on how to make these ideas more actionable deviate significantly: the means by which replicability and reproducibility promote rigorous research varies, leading to varied perspectives on the role and importance of them. We argue for embracing methods of replicability, such as radical honesty in paper writing, that prioritize the substance of rigor, like building logical chains of inference for conclusions, instead of the performance of rigor, like or replicating for replication's sake. We call for acknowledgments of epistemological pluralism when defining best practices in replication and related open practices, making varied needs of rigor an epistemic practice in research training and execution.

---


### 53. [CMACS: Concrete Microarchitecture-Aware Cache Side-Channel Analysis Framework](https://arxiv.org/abs/2612.38109)

**<font color=#1a73e8>作者：</font>** Dao Xian Ding, Christopher Ryu, Fatemeh Arkannezhad 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Cache-based side channels continue to pose a major security risk in contemporary computer systems. Identifying these information leaks involves examining how software interacts with the underlying cache hierarchy. To this end, various static and dynamic analysis tools have been created. Existing approaches, however, face a fundamental tradeoff: static methods rely on abstract cache models that offer flexibility but often miss subtle microarchitectural effects, while dynamic, hardware-in-the-loop techniques provide higher fidelity but lack scalability and configurability across diverse or emerging architectures. To address this gap, we present a microarchitecture-aware binary analysis framework for accurate and flexible cache side-channel leakage detection. Our approach systematically explores program execution paths while interfacing with a detailed, parameterizable microarchitectural model to capture fine-grained cache behaviors. This enables precise leakage analysis without sacrificing the ability to study a wide range of architectural configurations. Our work makes two key contributions. First, we provide a systematic methodology to analyze how microarchitectural features, such as cache configurations and replacement policies, impact side-channel leakage. Second, we introduce the first framework that tightly integrates detailed microarchitectural modeling into binary analysis, bridging the gap between abstract static models and rigid hardware-driven approaches. We evaluate our framework on seven OpenSSL cryptographic implementations across 12 microarchitectural configurations, demonstrating its ability to uncover nuanced leakage patterns missed by prior methods. To facilitate future research, we release our tool as open source: this https URL.

---


### 54. [NullGuard: Null-Space Embedding for Driftless Invisible Image Watermarking](https://arxiv.org/abs/2612.38113)

**<font color=#1a73e8>作者：</font>** Inzamamul Alam, Md Tanvir Islam, Juhun Lee 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent progress in text-to-image diffusion has increased the need for invisible and tamper-resilient watermarking that preserves visual fidelity and prompt alignment. Existing methods often trade off robustness, imperceptibility, or scalability, and may introduce semantic drift. We introduce NullGuard, a training-free, plug-and-play framework that embeds cryptographically keyed signals in low-sensitivity directions of pretrained diffusion Jacobians through user-specific rotations. A lightweight Gauss--Newton pivot with perceptual masking restricts perturbations to watermark-relevant components, while a calibrated keyed forward likelihood-gap test enables reliable verification. Experiments on MS-COCO and DiffusionDB show that NullGuard achieves up to 99\% detection under common attacks, including blur and JPEG compression, while maintaining PSNR $\ge$ 45 dB and strong semantic fidelity.

---


### 55. [Robust Causal Predict-Then-Optimize: Linking Short-Term and Long-Term Metrics in E-Commerce for Cost-Aware Impression Allocation](https://arxiv.org/abs/2612.38114)

**<font color=#1a73e8>作者：</font>** Keerthi Gopalakrishnan, Yiming Che, Parisa Kaghazgaran 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> E-commerce platforms allocate scarce impressions across member benefits and campaigns using short-term engagement signals, yet the business cares about long-term outcomes such as gross merchandise value (GMV) and retention. Optimizing the short-term proxy directly, or plugging correlational predictions of the long-term metric into an optimizer, systematically misallocates spend. We propose Robust Causal Predict-Then-Optimize (RC-PTO), a framework that (i) treats short-term usage as a continuous causal dose on a causal chain from impressions to usage to long-term value and estimates segment-level average dose-response functions with a cross-fitted doubly robust estimator; (ii) discretizes the dose space so that non-concave, saturating, and even harmful (fatiguing) responses enter a multiple-choice knapsack linear program whose relaxation is exact for randomized traffic-splitting policies; and (iii) propagates causal uncertainty through a hierarchical, correlation-preserving scenario generator into a mean-CVaR objective that remains a linear program and admits a distributionally robust interpretation. We prove a sparsity bound on fractional allocations, an estimation-to-regret bound that explains why local linearization fails, and a dual characterization that turns the allocation into a serving-time arbitration score. On a semi-synthetic benchmark with 8 benefits x 4 member segments, confounded logs, and structural deployment uncertainty, causal PTO raises realized long-term GMV uplift by 54% over engagement maximization and by 39% over correlational PTO. The robust layer keeps the expected uplift (83.6% vs. 83.5% of the oracle) while improving the lower tail (CVaR at 5%: +5%; shortfall probability: -64%), with larger gains under tight budgets (CVaR at 10%: +17% to +34%). Extensive ablations isolate the contribution of each component.

---


### 56. [Cross-provider Refusal of AI Agents: Lessons from Revocation in the Web PKI](https://arxiv.org/abs/2612.38116)

**<font color=#1a73e8>作者：</font>** Arjhun Swaminathan, Christian Glass, Kevin Kohler  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agent identity standards are currently being written, adopting lessons from the certificate system of the web's public key infrastructure (PKI). When a certificate on the web must be revoked, the safeguards in the web's PKI are set up so that browser vendors can withdraw trust in the certificate for their own users without the web's standards requiring them to push this out or the users asking for it. The drafts of AI agent identity standards copy the web's mechanisms and terminology but do not ensure that revocations travel between different providers, especially for an agent whose principal has lost control of it. Even if credentials issued by a third party are mandatory, an issued identity does not by itself allow a revocation to travel from one provider to the next. We posit that a refusal must carry not only an agent identifier but also the principal, the money or the company behind the agent's authorisation.

---


### 57. [SMT-Guided Low-Rank Defense Against Data Poisoning in Vertical Federated Learning](https://arxiv.org/abs/2612.38117)

**<font color=#1a73e8>作者：</font>** Qingchong Zhu, Mingyang Xue, Sirui Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Vertical federated learning (VFL) enables organi zations holding disjoint feature sets for common samples to train a joint model without exposing raw features. This feature partitioned protocol also creates a distinctive attack surface: a malicious client can poison its uploaded embeddings while preserving clean-test accuracy, implanting a backdoor in the server model. We propose SMT-LRGuard, an algorithm that detects and repairs poisoned client-sample embeddings during VFL training. Its premise is that a batch of benign embeddings has low effective rank, while the attacks considered here create sparse row outliers with components outside the benign subspace. SMT-LRGuard formulates poisoned-row selection as a bounded Boolean search problem solved with a Satisfiability Modulo Theory (SMT) solver, scores each candidate by a cardinality penalized residual singular-value tail, and repairs detected rows by Gaussian perturbation followed by projection onto the recov ered low-rank subspace. We prove exact support recovery under bounded noise and an explicit separation margin, bound subspace and repair errors, and characterize the protection provided by gradient masking. In the reported MNIST and Human Activity runs, SMT-LRGuard reduces final attack success rate from 95.89% to 43.44% and from 62.02% to 39.78%, respectively, while final cumulative poisoned-row recall reaches 93.67% and 86.93%.

---


### 58. [RhythmFlow: Adaptive and Uncertainty-Aware Remote Photoplethysmography with Flow Matching](https://arxiv.org/abs/2612.38131)

**<font color=#1a73e8>作者：</font>** Navid Hassan Zadeh, Brian MacDonald, Thi Kieu Khanh Ho 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote photoplethysmography (rPPG) recovers the blood volume pulse waveform from subtle colour and motion changes in facial video. Most deep methods regress a single waveform, yet many waveforms plausibly fit a given video, and the ground-truth label varies with measurement conditions, subject, and the body site where it is recorded. A single estimate is pulled toward their average and cannot provide confidence measurements. Recent generative work recovers this diversity, but it generates from hand-crafted facial summaries rather than the video itself, discarding the spatial detail that backbones operating directly on the video exploit. We present RhythmFlow, a conditional flow-matching formulation of rPPG. A periodic-sparse-attention video backbone transports a Gaussian sample to the pulse waveform, conditioned on two complementary views. The image plane preserves the periphery and motion context, while its UV space provides a pose-invariant facial representation. Since accuracy degrades under unseen capture conditions, we further propose a label-free test-time adaptation built on the equivariance of heart rate to temporal resampling. Predictions on rescaled copies of a clip must agree once mapped back, and their average becomes a pseudo-label. Repeated draws per clip also expose predictive uncertainty, which we calibrate into a per-window band whose width tracks reliability and flags failing windows. RhythmFlow sets the lowest heart-rate RMSE on four benchmarks and the lowest MAE on three, and leads cross-dataset MAE on all six transfers, where the adaptation reduces error further, by up to 35%. Sampling the flow takes a few steps, which keeps inference practical, and one step already suffices for heart rate.

---


### 59. [Massively Collaborative Mathematics in the AI Era: Open Communities as a Path to the Frontier](https://arxiv.org/abs/2612.38135)

**<font color=#1a73e8>作者：</font>** Our Goldbach  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI now writes formal proofs, and laboratories and single experts have proved major theorems with it. What can people prove together with AI? Our Goldbach is an open community in which anyone can take part with an AI system of their own, a proof checker alone decides which proofs to accept, and a public library lets others build on them. In its first 27 days more than 1,200 accounts took part. Our community proved the Corrádi-Kátai conjecture, open since 1969. Chen proved in 1973 that every sufficiently large even number is a prime plus a number with at most two prime factors, known as "1+2"; our community proved it for every even number from 4 on. Both proofs build on the generalized Riemann hypothesis, for which one expert had released a formal proof. For polynomials of large degree over the field with two elements, our community proved Goldbach's conjecture itself. The results reach beyond number theory: in combinatorics our community proved the Fon-Der-Flaass conjecture, in analysis it settled the uniqueness of ground states of the Thomas-Fermi-Choquard equation, and on nine further problems it improved the best known bounds. Within these 27 days it also settled seven further conjectures and open questions posed by others, among them a conjecture of 2003 on quantum walks. One member's only proof, a lemma beneath the Corrádi-Kátai theorem, now supports 580 later proofs. These results show that open communities are a path to the frontier of mathematics in the AI era, alongside laboratories and leading experts, because the work of many people becomes one achievement and whoever comes next continues from it.

---


### 60. [Geometric Regularization with Optimal Transport for Zero-Shot Cross-Lingual Question Answering](https://arxiv.org/abs/2612.38136)

**<font color=#1a73e8>作者：</font>** Vinh Q. Vo, Tin Ngo Trung, Anh Trac Duc Dinh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Zero-shot cross-lingual extractive question answering (QA) transfers answer localization from English to a target language without target-language QA labels, yet alignment methods often trade target gains for source-language forgetting or answer-boundary ambiguity. We show that global-only Optimal Transport (OT), without span-aware local projection or boundary regularization, can fall below a zero-shot baseline because excessive global pulling reduces inter-token discriminability and blurs answer boundaries. We resolve this through spatial-domain coordination, combining (i) spatial alignment via macro OT plus gamma-barycentric span projection, (ii) a domain-consistency anchor from a frozen-teacher/LoRA-student architecture that protects source-language representations, and (iii) a margin-based boundary regularizer in logit space. Evaluated on XLM-R across Vietnamese, Arabic, and Hindi, our framework improves XQuAD by an average of +5.2 EM / +7.0 F1 and MLQA by +1.1 EM / +0.6 F1 while preserving English performance across in-domain and held-out benchmarks. Across three seeds, dynamically scheduling the boundary regularizer yields no reliable advantage over keeping it constant (and is slightly less consistent on Vietnamese XQuAD), indicating that regularization matters more than its schedule. A supplementary single-seed mmBERT run exhibits a similar trend.

---


### 61. [Learning Actions from Few Demonstrations: Evidence Sufficiency, Prediction Certification, and Representational Limits](https://arxiv.org/abs/2612.38138)

**<font color=#1a73e8>作者：</font>** Yashas Hariprasad  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Learning an action from few demonstrations requires distinguishing what the observations establish from what is assumed by the learner's representation. We present a controlled symbolic framework that retains all evidence-consistent action programs, certifies target predictions when their outputs agree, and requests additional demonstrations or abstains otherwise. We compare four acquisition policies under a shared 324-program role-based grammar and derive an exact worst-case acquisition policy and an identifiability criterion for finite deterministic query pools. Across 400 synthetic tasks, with a budget of three demonstrations, target-directed EC$^2$ certifies all 16 requested predictions in 80.5\% of ordinary tasks and 55.5\% of initially aliased tasks, compared with 48.0\% and 32.5\% for global entropy. Earlier target certification reduces label use but leaves other contexts less accurately predicted. A controlled omitted-condition experiment further shows that complete agreement within a misspecified grammar can coexist with 59.55\% incorrect predictions. These results distinguish evidence sufficiency, action-model identification, and representation adequacy. The framework provides a reproducible preliminary reference for developing evidence-aware neuro-symbolic learners; its guarantees assume exact symbolic inputs, correct labels, and inclusion of the true rule in the hypothesis class.

---


### 62. [Learning Gaussian Mixture Models using PSD Density Fitting](https://arxiv.org/abs/2612.38154)

**<font color=#1a73e8>作者：</font>** Sitan Chen, Alkis Kalavasis  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the problems of density evaluation and learning to sample from a mixture of $k$ Gaussian components in $d$ dimensions with unknown means and covariances, without any separation assumptions on the underlying mixture components. We give an algorithm that learns a density evaluator from i.i.d. samples drawn from the true Gaussian mixture model (GMM) with minimum weight $\lambda_{\min}$ within accuracy $\varepsilon$ in total variation distance using \[ d^{\mathrm{poly}(1/\lambda_{\min})\log(1/\varepsilon)} \] runtime. Prior density estimation algorithms, that do not make strong assumptions on the components (like spherical covariances), have either exponential dependence on $d$ or have doubly exponential dependence on the number of components $k$ (even for constant accuracy).
Our approach combines two ingredients: First, we show that, given a list of Gaussian distributions that contains $k$ elements that coarsely estimate the true components, then for any $i \in [k]$, there is a low-degree polynomial that approximates the square-root of the density ratio between the true $i$-th component and its coarse estimate. Given this structural result, our algorithm then transforms the search for the coefficients of these polynomials into a positive semi-definite (PSD) optimization program that can be efficiently solved by maximizing a log-likelihood objective via gradient descent.
Finally, our estimated density is efficiently samplable, yielding a sampler to the unknown mixture. This gives a faster algorithm for learning to sample general GMMs, improving on prior work of Chen, Kontonis, and Shah. Our framework hence provides a unifying approach for the problems of density evaluation and learning to sample.

---


### 63. [Vivid Memories: Fine-Grained Trajectory Memory For On-Policy Agent Self-Distillation](https://arxiv.org/abs/2612.38171)

**<font color=#1a73e8>作者：</font>** Seongyun Lee, Minju Seo  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An agent can make a mistake and repair it in the same rollout, yet a shared rollout advantage gives both actions identical credit. Compressing the rollout into a skill can also obscure the circumstances that distinguish the two decisions. We introduce VIVID, which preserves the agent's own trajectories and uses individual turns twice during training. Before acting, the agent retrieves examples from successful and failed attempts in similar states. After each rollout, an offline judge labels the turns to scale their group-relative advantages without reversing their signs. At evaluation, the trained policy acts without retrieval or a judge.

---


### 64. [Introducing the Legislative and Parliamentary (L&P) Submissions Corpus](https://arxiv.org/abs/2612.38190)

**<font color=#1a73e8>作者：</font>** Sidney Wong, Grace Fortune-Kelly, Kristin Wilson 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We introduce the Legislative and Parliamentary (L&P) Submissions Corpus, comprising publicly available submissions to select committees from the New Zealand Parliament website. The corpus contains 915,655 submissions from 2008 onward, totalling 106.7 million words. We outline the corpus creation process and data quality measures. As one of the few channels for public participation in democracy, it offers a valuable resource for examining how people and organisations discuss issues of national importance, and for tracking how this mechanism has changed over time. We encourage users in adhering to the Māori Data Sovereignty Principles, the Māori Data Governance Model, and the CARE Principles for Indigenous Data Governance when using this corpus.

---


### 65. [LaWMTS: Non-Interactive Lattice Stake Certificates with Verifier-Chosen Thresholds](https://arxiv.org/abs/2612.38191)

**<font color=#1a73e8>作者：</font>** Khadijeh Bagheri, Hassan Khodaiemehr, Chen Feng  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Proof-of-stake consensus needs a certificate that validators holding a given fraction of the stake signed a block. A post-quantum replacement for aggregate BLS should let validators sign without interaction, count stake as weight, let the verifier choose the threshold, and be checkable against a short commitment to the validator registry. Lattice synchronized multi-signatures (Squirrel, Chipmunk, Lemur, Lemur+) certify only a list of keys, and the only lattice weighted threshold signature needs two signing rounds. We present LaWMTS, which keeps Lemur's non-interactive one-time signing and Lemur+'s opening proof and replaces the aggregate-key computation by a proof. The registry is committed once per epoch with Greyhound; a ring-valued sumcheck with challenges from a set of size q^8 reduces the claim about the aggregate key and the total weight W to one evaluation of the commitment, which is proved together with Lemur+'s opening in a single LaBRADOR proof with a separate norm check per part. The verifier holds only the registry commitment, does O(N alpha_w) work, and accepts for any threshold T <= W. We prove unforgeability in the ROM under MSIS and (search) MLWE: against slot-fresh forgeries in the plain public-key model, and against equivocation with registered keys and, for N=2^10, in the plain model. To do so we reduce a multi-hash variant of Lemur's Dual Hint-MLWE to MLWE, with both smoothing conditions of Peikert's convolution theorem made explicit. Our end-to-end implementation, with all components at 128-bit core-SVP and the widths of the registered-key and slot-fresh results, gives aggregates of 85-97 KiB and verification in 0.3-1.1 s for 2^10-2^15 validators.

---


### 66. [Causal Zero-Shot State Estimation for Irregular Multivariate Time Series](https://arxiv.org/abs/2612.38200)

**<font color=#1a73e8>作者：</font>** Omer Hazan, Zohar Sorek, Matan Pagi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Industrial sensor networks rarely produce synchronized, regularly sampled data. Channels report at different rates, on events or with delays, so at any moment only some sensors hold a current reading. Most forecasting models, however, expect a fully observed input on a regular grid. Mapping the readings onto a grid requires choices that change what a downstream model sees, and interpolation reads values that arrive later, which rules it out online. We propose to treat causal state estimation as an explicit intermediate task: at every event time, estimate the current value of every channel from the readings available up to that time only. Our framework is a causal estimator that embeds each reading by its value, summarizes each channel's recent readings and lets the channels exchange information through attention. Pre-trained once on a synthetic corpus of controlled and autonomous dynamical systems, it is applied to real systems without further training. To compare it with Time-Series Foundation Models (TSFMs), we recast state estimation as a forecasting problem with covariates; our estimator attains a lower mean squared error (MSE) and continuous ranked probability score (CRPS) than these models on all four public benchmark systems we evaluate, although they are orders of magnitude larger. Filling the missing history of four TSFMs with our causal estimates lowers their CRPS in 14 of 16 model-system pairs without retraining them, and a small read-out trained on the frozen estimator forecasts more accurately than every zero-shot TSFM on three of the four systems.

---


### 67. [Game-Theoretic Federated Aggregation for 6G Edge Intelligence Under Byzantine Attacks](https://arxiv.org/abs/2612.38202)

**<font color=#1a73e8>作者：</font>** Farhan Hamid, Nicolò Michelusi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this paper, we study Byzantine model-poisoning attacks in federated learning for 6G edge intelligence, where participating nodes may differ in trustworthiness. A fixed aggregation rule gives the attacker a predictable target, while a fixed attack can be countered by a tailored aggregation rule. We model this interaction as a finite zero-sum game. The defender can randomize among Krum-family aggregation rules, and the attacker can randomize among poisoning mechanisms. We estimate the game's payoffs through federated learning simulations, compute equilibrium strategies by linear programming, and evaluate their round-by-round use in sequential replay. Experiments with heterogeneous client data show that the equilibrium defense achieves higher terminal validation accuracy than Krum across all tested settings and than iterative Multi-Krum in most settings, with each fixed baseline evaluated against its most damaging tested attack. The advantage over iterative Multi-Krum grows as more clients become Byzantine and is especially pronounced when each client trains on a single class.

---


### 68. [XGC-AVQA: A Mixed-Source Benchmark and Semantic-Prior-Based Modeling for No-Reference Audio-Visual Quality Assessment](https://arxiv.org/abs/2612.38220)

**<font color=#1a73e8>作者：</font>** Chenyang Zhang, Kaixuan Tian, Yiping Duan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> With the rapid growth of online multimedia platforms and immersive media applications, Audio-Visual Quality Assessment (AVQA) has become increasingly important for optimizing user Quality of Experience (QoE). However, existing AVQA datasets are limited in content diversity and source coverage, while current AVQA methods often rely on pixel-based visual features with insufficient semantic representations. To address these limitations, we introduce XGC-AVQA, to our knowledge the first mixed-source AVQA dataset spanning Professionally Generated Content (PGC), User-Generated Content (UGC), and AI-Generated Content (AIGC). XGC-AVQA contains 85 source sequences and 1,020 distorted samples with audio, video, and overall quality annotations. We also establish systematic benchmarks using handcrafted and deep learning methods. Furthermore, we propose XGCAVNet, a semantic-prior-based AVQA model built upon pretrained CLIP and CLAP encoders. A lightweight perceptual residual calibration module supplements the pretrained semantic features with distortion-sensitive cues, while a two-stage optimization strategy learns stable quality mappings without updating the pretrained encoders. Experiments on XGC-AVQA and two existing AVQA datasets demonstrate state-of-the-art performance and strong cross-dataset generalization. The dataset and code will be made publicly available at this https URL

---


### 69. [STS-CD: Spatio-Temporal Semantic Causal Deconfounding for UAV Tracking](https://arxiv.org/abs/2612.38222)

**<font color=#1a73e8>作者：</font>** Rui Yao, Qiuli Fan, Hancheng Zhu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In Unmanned Aerial Vehicle (UAV) object tracking, similar distractors, complex backgrounds, and target appearance variations can cause models to produce semantically correct but identity-incorrect matches, leading to target switching and persistent drift. Existing methods primarily rely on visual correlations between templates and search regions for target matching, making it difficult to consistently preserve target instance identity when visual evidence is weak and similar candidates are present. This paper revisits identity confusion in UAV tracking from a causal perspective and proposes a Spatio-Temporal Semantic Causal Deconfounding framework (STS-CD). We construct a causal graph to characterize how current-frame confounders affect target identity preservation and analyze the temporal propagation of residual non-target information in historical states. Based on this analysis, we propose a Spatially Calibrated Semantic Module (SCSM), which constructs a spatially calibrated semantic mediator to reduce the influence of non-target information. We also design a Causal Decoupling Prompt Generator (CDPG) to mitigate the accumulation of residual non-target information in historical representations. Experiments on multiple UAV tracking benchmarks demonstrate that STS-CD achieves competitive performance and improves robustness to similar distractors.

---


### 70. [Gated and Higher-Rank Delta Learning](https://arxiv.org/abs/2612.38228)

**<font color=#1a73e8>作者：</font>** Steve Ta, Yifan Zhang, Shuzhen Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep Delta Learning (DDL) corrects one key-value prediction per sublayer, leaving the residual state unchanged in directions orthogonal to the key. We derive two extensions from a common weighted ridge regression objective. In Gated Delta Learning (GDL), a ridge penalty scales the entire incoming state by $\gamma_l=1-\eta_l\lambda_l$. DDL-2 jointly corrects the $r$ most recent predictions with an update of rank at most $r$. GDL-2 combines both extensions. For the resulting update, we derive a descent condition and the spectrum of the homogeneous operator. At a fixed pretraining budget, GDL-2 achieves the lowest LAMBADA perplexity when its learned window weights initially favor the current key. Initializing those weights equally gives the highest mean accuracy on BABILong QA1-QA5 with distractors. Rank-1 GDL leads on MQAR and StateBench. The trained models rely on directions that carry little energy. Across four windowed checkpoints, the leading singular component captures 95.8-98.7% of correction energy on average. Keeping only that component raises next-token loss on every tested window, even after we restore the original norm. A layer's influence can also persist as its write fades. Gating reduces the fraction of a write retained six layers later, yet skipping the source layer changes later updates by similar amounts with and without the gate.

---


### 71. [Rethinking Domain-Incremental Learning for IRSTD: A Cross-Platform Domain-Variant Channel Decorrelation Method](https://arxiv.org/abs/2612.38237)

**<font color=#1a73e8>作者：</font>** Yuji Wang, Ruojing Li, Xiangqian Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Infrared small target detection (IRSTD) methods have achieved impressive performance, but existing models often suffer from severe catastrophic forgetting and performance degradation when transferred to emerging domains (e.g., from air-based to space-based platforms). To address these challenges, we define the Cross-Platform Domain-Incremental Learning (CP-DIL) task. Unlike conventional dataset-level incremental learning, the intrinsic difficulty of CP-DIL lies in domain gaps induced by platform-inherent discrepancies---such as sensors, wavebands, and observation geometries---rather than nominal distribution shifts between benchmarks. Therefore, we propose a novel Cross-Platform Domain-Variant Channel Decorrelation method for IRSTD. Specifically, we first design a Complexity-Guided Domain-Aware Replay (CDAR) strategy. This strategy selects representative samples as historical knowledge by evaluating infrared small-target characteristics (i.e., background complexity, platform-level detection difficulty, and sample-level detection scores). Then, we introduce a Target-Aware Domain-Variant Channel Decorrelation (T-DVCD) module. This module identifies unstable channel relations by comparing platform-wise mean covariances of current and replay samples. It selectively decorrelates these relations and uses local sparse responses to reduce penalties on potentially target-sensitive channels. Furthermore, we develop IRSTD-CP, the first specialized cross-platform benchmark, containing 4,290 samples across space-, air-, and land-based environments. Experimental results demonstrate that our method effectively alleviates historical-domain forgetting and improves overall detection performance compared with existing incremental learning methods.

---


### 72. [GRACE: Generalizable Camera-Agnostic Ray Encoding for 3D Reconstruction](https://arxiv.org/abs/2612.38240)

**<font color=#1a73e8>作者：</font>** Jaehun Kim, Jungwoon Kang, Jongyoo Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 3D foundation models pretrained on perspective images rely on image-plane rotary position encoding, yet under fisheye and equirectangular projections, equal pixel offsets map to different viewing directions. In practice, they break scenes and lose consistent camera poses on wide-FoV inputs, which often lack the camera metadata needed to correct them. We present GRACE, an RGB-only framework that adapts a pretrained model to diverse camera projections. GRACE predicts a camera-local ray field from each image, and parallel adapters encode these rays alongside pixel positions in cross-view attention, without camera parameters at inference. Across pinhole, fisheye, and panoramic datasets, GRACE achieves the best results on nearly every metric of 3D reconstruction, depth, and camera pose estimation.

---


### 73. [Out-of-Distribution Generalization of Neural Operators via Active Geometry Synthesis](https://arxiv.org/abs/2612.38241)

**<font color=#1a73e8>作者：</font>** Nima Hosseini Dashtbayaz, Olga Trichtchenko, Boyu Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training neural operators for PDEs over complex geometries requires high-quality simulation datasets that are often designed by careful parameterization of a few specific shapes, yielding geometries that cover a range of physical dynamics close to those of the base shapes. Still, as seemingly small changes in the geometry can induce widely different physical dynamics, neural operators trained with such data generalize poorly to unseen geometric features that may arise in engineering and design optimization. In this work, we propose Active Geometry Synthesis (AGS), a novel geometric active learning method that improves the out-of-distribution (OOD) generalization of neural operators by synthesizing the geometries the operator is most uncertain about. Specifically, AGS equips a few base geometries with low-dimensional free-form deformations, and maximizes the predictive variance of the solution field, obtained by the Laplace approximation, with respect to the deformation control points using gradient ascent. As we demonstrate empirically, the Laplace predictive variance provides a surrogate for the operator errors over unseen shapes. As such, AGS samples diverse new geometries in regions of the geometry manifold where the physical dynamics are most challenging for the operator, expanding the coverage of the training dataset over the geometry manifold, and significantly improving the OOD generalization compared to i.i.d. uniform sampling. Meanwhile, by avoiding the manual collection and augmentation of geometries, AGS does not restrict the neural operator to a predetermined set of shapes.

---


### 74. [ReSpecMo: Retrieval Spec-Motion guided for Piano Hand Motion Generation](https://arxiv.org/abs/2612.38242)

**<font color=#1a73e8>作者：</font>** Shiyao Wu, Zhisheng Han, John Panneerselvam 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D piano hand motion generation is crucial for AI-based piano coaching, as it provides intuitive playing guidance through realistic visualization of hand gestures and finger movements. Recent audio-to-hand motion generation methods adopt diffusion-based architectures to synthesize piano hand motions conditioned on audio inputs. However, these diffusion-based methods lack temporal guidance, often producing implausible motions and exhibiting limited generalization to acoustically uncommon inputs. To tackle this challenge, we propose ReSpecMo, a novel retrieval-augmented audio-to-motion framework that integrates retrieval guidance to improve robustness and motion generalization. The framework comprises two key components: (1) Frame-level Spec-Motion Retrieval module that learns frame-level spectrogram and motion embedding space via frame-level contrastive learning, producing temporally aligned representations and enabling cross-modal retrieval between spectrograms and motion sequences, and (2) Retrieval Spec-Motion Guided Generation module that leverages the pre-trained retrieval module to construct a spectrogram-motion database, retrieves temporally aligned spec-motion features for a given audio input via spectrogram-to-motion retrieval, and integrates the retrieved features into the motion generator to provide relevant temporal guidance. Extensive experiments demonstrate that ReSpecMo consistently outperforms existing state-of-the-art methods across multiple evaluation metrics and achieves the best performance on uncommon audio inputs.

---


### 75. [TraceWeaver: Multi-Level Visual Investigation of Ethereum Arbitrage from Execution Traces](https://arxiv.org/abs/2612.38245)

**<font color=#1a73e8>作者：</font>** Junming Ren, Zitong Zeng, Zongkun Jiang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Arbitrage has become one of the most pervasive forms of Maximal Extractable Value (MEV) on Ethereum, raising growing concerns about market fairness and user welfare. Yet most existing analyses depend on verified source code or emitted events and therefore describe what a transaction ultimately transferred rather than how the strategy was actually executed, limiting analysts' ability to examine arbitrage in unverified contracts, reverted attempts, or bot-versus-bot interactions. We present TraceWeaver, a visual analytics approach that reconstructs cyclic atomic arbitrage behavior directly from opcode-level execution traces. From opcodes, stack, memory, and storage, we recover token transfers and organize their execution context without relying on source code, ABIs, or emitted events. We present this information at three coordinated levels: a token flow graph over addresses that reveals the economic outcome, a contract-level call tree that shows how the strategy is composed, and an opcode-level control flow graph that exposes the execution logic behind each step. Linking these levels lets analysts trace an economic outcome back to the specific instructions that produced it. Two case studies - a reverted arbitrage attempt and an arbitrage transaction involving a Uniswap v4 hook without verified source code on Etherscan - together with four expert interviews, show that TraceWeaver supports investigations where source code and standard event logs are unavailable, and yields traceable, evidence-backed explanations beyond mere transaction labeling.

---


### 76. [More Than Addiction: A Sociotechnical Account of Student Dependency on GenAI](https://arxiv.org/abs/2612.38248)

**<font color=#1a73e8>作者：</font>** Lingqing Wang, Yuhan Hou, Ashok Goel  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Rapid adoption of GenAI in higher education has intensified concerns about student dependency. Existing research locates dependency in the individual, overlooking the social environment. A sociotechnical view instead treats dependency as a structural and ambivalent condition of human life. To understand how dependency is formed and enacted in practice, we interviewed 20 university students who regularly used GenAI for learning. Participants described two dynamics closely intertwined with their dependency: social norms and competitive pressure made non-use costly, while sustained use seemed to erode their skills and generate new needs for GenAI. GenAI also became entangled with students' learningn practices, yielding benefits but requiring students to evaluate and repair outputs, protect learning boundaries, and trade privacy for personalization. These findings call for conceptualizing and measuring GenAI dependency in light of its social conditions, and raise ontological, epistemological, and ethical questions about what it means to be a learner in higher education.

---


### 77. [Residual Family Augmentation for Detecting Images from High-Fidelity Autoencoders](https://arxiv.org/abs/2612.38249)

**<font color=#1a73e8>作者：</font>** GeunWoo Bae, YoungJoon Yoo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> AI-generated image (AIGI) detection has advanced rapidly, yet on the newest text-to-image models even robust detectors degrade sharply. In this paper, we find that the reconstruction residuals (the difference between a photograph and its autoencoder reconstruction) of different autoencoders share one pattern and differ mainly in amplitude and spatial scale. From this property, we derive a diagnostic, the Residual Scaling Sweep, and a simple remedy. The sweep shows that most detectors trained with existing recipes respond only near the magnitude and the sign of their training residual, and they fail to keep up with recent generators, which leave particularly weak residuals at finer scales. We therefore propose Residual Family Augmentation: the residual is added back to the photograph within a bounded range of magnitudes and at both signs, all labeled fake, plus a second reconstruction pass. The detector then no longer depends on the magnitude or sign of one residual and responds across that range, including the weaker residuals of autoencoders never seen in training. Notably, we find that simply halving the patch of the pretrained backbone, which adds no parameter, restores the residual to scales the backbone retains, and the augmentation reaches its full gain only with the halved patch. Trained on a single older autoencoder, our detector leads seven public detectors by five points or more in mean balanced accuracy over eleven sets from the newest generators, while remaining competitive with the best baseline across public benchmarks. Code and data: this https URL.

---


### 78. [Anchor Frame Bridging for Coherent First-Last Frame Video Generation](https://arxiv.org/abs/2612.38254)

**<font color=#1a73e8>作者：</font>** Xuehan Hou, Meng Fan, Pengchong Qiao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> First-last frame video generation has recently gained significant attention. It enables coherent motion generation between specified first and last frames. However, this approach suffers from semantic degradation in intermediate frames, causing scene distortion and subject deformation that undermine temporal consistency. To address this issue, we introduce Anchor Frame Bridging (AFB), a novel plug-and-play method that explicitly bridges semantic continuity from boundary frames to intermediate frames, offering training-free adaptability and generalizability. By adaptively interpolating anchor frames at temporally critical locations exhibiting maximal semantic discontinuities, our approach effectively mitigates semantic drift in intermediate frames. Specifically, we propose an adaptive anchor frame selection module, which generates text-aligned candidate frames via frame order reversal and selects anchors based on semantic continuity. Subsequently, we develop anchor frame-guided generation, which leverages the selected anchor frames to guide semantic propagation across intermediate frames, ensuring consistent boundary semantics and preserving temporal coherence throughout the video sequence. The final video is synthesized using the first frame, last frame, selected anchor frames, and the text prompt. The results demonstrate that our method significantly enhances the temporal consistency and overall quality of generated videos. Specifically, when applied to the Wan2.1-I2V model, it yields improvements of 16.58% in FVD and 10.21% in PSNR.

---


### 79. [Mismatch Reveals Reliability: Robust Multi-View Learning against Test-Time View Noise](https://arxiv.org/abs/2612.38261)

**<font color=#1a73e8>作者：</font>** Changhao He, Yanglin Feng, Peng Hu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-view learning enhances predictive performance by integrating complementary information from multiple sources. However, real-world systems may encounter various forms of interference during operation, including view semantic mismatches and view quality degradation, i.e., test-time view noise. Learning to assess reliability across such disturbances is challenging because possible test-time noise cannot be exhaustively anticipated. To address this, we propose Mismatch Reveals Reliability (MRR), a framework that learns to estimate view reliability from controlled mismatches and can generalize to hybrid test-time noisy scenarios. Specifically, MRR constructs controlled correspondence perturbations by replacing selected views with observations from other labeled samples, revealing task-consistency targets through source-to-target label agreement without additional annotations. Guided by these targets, a contextual estimator learns view reliability from view-specific predictive distributions and cross-view prediction discrepancies, with distribution-matching and count losses supervising relative allocation and total mass, respectively. To regulate how strongly these estimates influence prediction, hesitation-aware adaptive fusion balances reliability-weighted and uniform aggregation using statistics of normalized reliability allocations. Our theoretical analysis establishes loss-driven reliability guarantees under correspondence perturbations and provides a local stability analysis of how the resulting reliability rankings can transfer to unseen quality degradation scenarios. Experiments on three types of multi-view benchmarks demonstrate that MRR achieves great robustness and superior performance across noisy correspondence, image corruption, text degradation, and a hybrid of them, supporting the use of controlled mismatches as a transferable source of reliability supervision.

---


### 80. [Edit-Path Cache Repair for Long-Context Editing](https://arxiv.org/abs/2612.38268)

**<font color=#1a73e8>作者：</font>** Hanling Tian, Xuehao Cui, Kaishen Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-context inference reuses a prefetched key-value (KV) cache, yet the context is often edited after the cache is built. We study edited-cache repair, which updates the cache after an in-place edit so that generation matches full recomputation. Position repair realigns the reused states with their new positions, but they still encode the pre-edit prefix. We call this failure residual causal staleness. When the edited fact is consumed far downstream, generation returns the pre-edit answer. The staleness travels along an edit path from the entry right after the edit, through the states that consume the edited fact, to the question that reads them. We show that it enters a state through attention to the edited text and reaches generation through the attention paid to that state. We propose Edit-Path Cache Repair (EPCR), a training-free method that replays the entry and then the downstream windows that the edit reaches and generation reads, in causal order. On two public multi-hop editing benchmarks, EPCR outperforms position repair and selective recomputation for insertion, deletion, and replacement, averaging 94% agreement with full recomputation on MQuAKE. It holds at 31k tokens, is the only method strong for both near and far dependencies, and updates the cache 4.4-6.6x faster than full recomputation.

---


### 81. [Testing Security Conditions for Bitcoin's Post-Quantum Migration: Spending Paths, Adoption and Residual Access](https://arxiv.org/abs/2612.38273)

**<font color=#1a73e8>作者：</font>** Nazmus Salehin Sammo  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Bitcoin's transition to post-quantum (PQ) signatures can expose coins during coexistence and strand owners when older spending paths retire. We define six consensus states with separate authorisation and continued-access conditions. In Tamarin models, a hybrid spend can disclose a curve key that still unlocks a live curve-only leaf, including in outputs built on the Waystone proposal if a wallet shares one P-521 key across both paths. In the enumerated leaf language, no fixed policy both resists a joint break of the curves and leaves a usable signing set after loss of its sole PQ credential. We replay 3,393 days of historical fees on 169.86 million outputs at height 900,000. With assumed 18 per cent dormancy, 109 virtual bytes (vB) per migrated input and a 10 per cent fee budget, 45.20 per cent of original outputs move. Outputs of exactly 546 satoshis make up 29 per cent of that population. A 25 per cent budget reaches an illustrative target of 80 per cent of value and 60 per cent of outputs on day 3,244. It misses that target when the fee record is reversed and within the 550 days of fees after the snapshot. At that crossing, only 38.252 per cent of originals can individually fund a later 2,136-vB PQ spend at 0.5 sat/vB. We also test our own experimental rules in patched Bitcoin Core on regtest. A cutoff that checked only the witness version accepted a migration into an output that could no longer be spent. A holder of the compromised legacy key registered a rival recovery claim and recovered the coins. A transaction admitted under our relaxed relay policy broke block-template construction at activation. Later test rules fixed the destination and template faults, but the ownership conflict remained. The findings apply to the stated symbolic models, adoption and fee assumptions and isolated regtest chains.

---


### 82. [LCRNet: Localized Covariance Representation Learning for EEG Decoding](https://arxiv.org/abs/2612.38277)

**<font color=#1a73e8>作者：</font>** Dan Yuan, Haozhe Zhu, Yinjie Xie 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electroencephalography (EEG) decoding remains challenging due to temporal variability and heterogeneous spatial dependencies. Covariance-based methods model EEG signals as symmetric positive definite(SPD) matrices, enabling the exploitation of second-order statistical information. However, existing SPD-based methods often fail to fully exploit localized covariance information, limiting the modeling of fine-grained temporal variations and complex intra-class distributions. To address this issue, we propose LCRNet, a localized covariance representation learning framework for EEG decoding. LCRNet partitions temporal features into overlapping segments and constructs localized SPD representations using trace-normalized learnable shrinkage covariance estimation. The local representations are then mapped into the Log-Euclidean space, where class-wise prototype learning and reliability-aware aggregation jointly perform geometry-aware classification. Experiments on two public motor imagery (MI) datasets show that LCRNet consistently outperforms representative state-of-the-art methods. The same framework also achieves competitive performance on a steady-state visual evoked potential (SSVEP) dataset, demonstrating its applicability across different EEG decoding paradigms.

---


### 83. [asEars: Designing and Evaluating the User Experience of Wearable Assistive Devices for Single-Sided Deafness](https://arxiv.org/abs/2612.38281)

**<font color=#1a73e8>作者：</font>** Ken Takaki, Etsushi Nozaki, Tomomi Kanai 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Single-sided deafness (SSD) significantly restricts social participation in hearing/speaking cultures due to the person's difficulty hearing conversations on their deaf side. Although hearing aids for SSD are effective in social situations, the acceptance rate remains low at 4%. To address this problem, we designed and developed a bone conduction-based device to be worn with eyeglasses, involving 53 individuals with SSD including two authors. We conducted a four-week diary study comparing our proposed device with traditional Contralateral Routing of Signals (CROS) hearing aids and explored the factors that might affect the acceptance rate of assistive devices for SSD. The findings indicated that our design was more acceptable for users with SSD due to its effectiveness, social acceptability, and the ability for wearers to use other devices simultaneously, such as earbuds. Based on our results, we discuss implications for designing wearable assistive devices to promote greater acceptance among the target population.

---


### 84. [HeadGaze: Natural Gaze Estimation While Walking From a Single IMU on Earbuds](https://arxiv.org/abs/2612.38292)

**<font color=#1a73e8>作者：</font>** Ken Takaki, Mitsuhiro Kamezaki, Takuya Sasatani 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Gaze provides valuable insights into people's interests and can facilitate seamless interaction with computational systems. However, capturing natural gaze during dynamic motions with compact, low-cost, low-power wearables like earbuds is challenging. While gaze estimation using IMUs has been explored, it typically requires the user to remain still or relies on additional data such as posture, limiting its use in various scenarios. In this work, we propose HeadGaze, which estimates gaze also in walking postures only from a single IMU inside an earbud with an LSTM network. We hypothesized that the acceleration caused by walking can be utilized to estimate the head orientation. To estimate gaze from head orientation, we obtained the linear head-gaze relationship coefficients. Our user study, in which participants looked freely in various postures, showed that our method estimated gaze relative to the body with an error of 12.9 degrees in the yaw direction and 10.2 degrees in the pitch direction. HeadGaze enables gaze estimation using a single IMU inside a wearable device, such as earbuds and smartglasses worn on the head, making gaze interaction techniques available on various devices. Moreover, our method essentially requires only earbuds and a smartphone for user-specific data collection without requiring special equipment such as eye trackers.

---


### 85. [Separable latent evolution DeepONet for temporal extrapolation and efficient training on fine spatial grids](https://arxiv.org/abs/2612.38293)

**<font color=#1a73e8>作者：</font>** Tej Sai Kakumanu, Somdatta Goswami  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate temporal extrapolation remains a challenge for neural operators applied to time-dependent partial differential equations (PDEs). Conventional DeepONets with a space-time trunk encounter time inputs outside the training interval, while autoregressive models accumulate errors over successive predictions. Time-integrated neural operators that advance the physical field require network evaluations over the entire grid at each integration stage. We introduce the separable latent evolution DeepONet (SLED), which learns the temporal tangent of a low-dimensional latent state. An encoder maps the initial field to this state, which is advanced using a classical integrator. A DeepONet decoder reconstructs the field from the evolving latent state and a spatial basis evaluated once and reused at all output times. In two and three dimensions, we employ a separate trunk for each spatial coordinate. We compare SLED with a conventional DeepONet on five PDEs ranging from 1D Burgers to 3D heat. Within the training interval, both models yield errors of the same order. At the extrapolation endpoint, SLED reduces the mean relative $L^2$ error by 59.2-95.7% in data-driven training and 61.8-88.5% in physics-informed or hybrid training. On the two one-dimensional problems, SLED is also more accurate in physics-informed and hybrid training, whereas TI-DeepONet attains a lower whole-trajectory error in data-driven training. In physics-informed training, SLED achieves up to a 2.4-fold speedup per training update and reduces peak GPU memory consumption by up to 92.6%. In data-driven training, the computational advantage becomes more pronounced as spatial resolution increases. We extend SLED to 3D phase-field fracture by replacing time with the prescribed displacement. On the training grid, SLED reduces the time per update and peak GPU memory by 53.1% and 98.4%, respectively.

---


### 86. [Beyond Uniform Fisher Non-Degeneracy: Exploratory Compatible Regression for Policy Optimization](https://arxiv.org/abs/2612.38297)

**<font color=#1a73e8>作者：</font>** Ankur Naskar, Naman Saxena, Swetha Ganesh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Global convergence analyses of policy gradient methods often rely on uniform Fisher non-degeneracy and strong function approximation assumptions. We show that a widely used combination of these assumptions, when imposed at every parameter, restricts the objective landscape and forces the objective to be constant when approximation error is zero. We relax these requirements by controlling average underestimation rather than mean-squared approximation error, and requiring the update estimation problem to remain well-conditioned under a separate action-sampling distribution. Based on these conditions, we modify natural policy gradient by sampling actions from a separate behavior policy when estimating updates, while retaining the current policy's state distribution and advantage function. The resulting direction can remain nonzero at suboptimal stationary points where conventional natural policy gradient stalls. For fixed problem parameters, the method reaches $\epsilon$ accuracy up to an additive approximation error using $O(\epsilon^{-2}\log^2(1/\epsilon))$ expected transitions for discounted reward with restarts and $O(\epsilon^{-2}\log^4(1/\epsilon))$ transitions for average reward on one continuing trajectory. We verify the conditions for several policy classes, including continuous-space and neural policies, and demonstrate the benefits of the modified updates in numerical experiments.

---


### 87. [HP-PLL: Hyperspherical Prototype-Based Partial-Label Learning with Geometry-Induced Concentration Supervision](https://arxiv.org/abs/2612.38300)

**<font color=#1a73e8>作者：</font>** Xiaowen Yan, Xiaohui Zhong, Kangrui Ren 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In partial label learning (PLL), each instance is associated with a candidate label set containing the unknown ground-truth label. A key challenge is ambiguity-aware control of posterior sharpness, since instances with different ambiguity levels should not be assigned posteriors with the same degree of concentration. Existing methods mainly rely on label refinement and confidence updating, but lack an explicit mechanism to regulate prediction sharpness according to candidate structure. In this work, we propose a hyperspherical prototype-based PLL framework that models candidate ambiguity from prototype geometry. We normalize features and class prototypes onto the unit hypersphere and build a von Mises-Fisher-inspired classifier with an instance-wise concentration parameter to adaptively control posterior sharpness. We further characterize candidate ambiguity through the coherence of candidate prototype directions and derive a geometry-induced concentration signal to supervise its learning. By explicitly coupling prediction sharpness with candidate geometry, the proposed method enables geometry-aware disambiguation beyond conventional label-space refinement. Experiments on real-world and synthesized benchmark datasets demonstrate stable and competitive performance, including the best results in 14 out of 15 synthesized ambiguity settings.

---


### 88. [4DCVS: Feed-Forward 4D Reconstruction of High-Speed Scenes via Complementary Vision Sensors](https://arxiv.org/abs/2612.38305)

**<font color=#1a73e8>作者：</font>** Xuezhen Wang, Yapeng Meng, Li Ma 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-speed 4D reconstruction demands high temporal resolution, yet standard cameras suffer from exposure motion blur and large inter-frame displacements, requiring both deblurring and temporal interpolation. While high-speed cameras alleviate these issues, their bandwidth and power consumption limit practical use. The Complementary Vision Sensor (CVS) addresses this by pairing a standard RGB stream with hardware-synchronized spatial difference ($SD$) and temporal difference ($TD$) signals. We present a feed-forward framework that jointly reconstructs camera poses, depth, scene motion, and dynamic 3D Gaussians from consecutive blurry RGB frames and CVS differential measurements. Our feature encoder first deblurs RGB endpoints using exposure-time $TD$ and $SD$ signals to obtain deblurred representations, and then queries them with inter-frame $SD$ streams to interpolate dense temporal tokens. To improve generalization on real captures, beyond 3D-annotated datasets, we leverage unlabeled videos regularized by pseudo-labels from foundation models and differentiable rendering. Evaluations on synthetic benchmarks and real CVS captures achieve state-of-the-art performance, outperforming both RGB reconstruction baselines and CVS-guided multi-stage pipelines across all tasks.

---


### 89. [MemReVeil: Agentic Predictive Multimodal Memory with Recursive Self-Improvement for Out-of-Sight Video Generation](https://arxiv.org/abs/2612.38307)

**<font color=#1a73e8>作者：</font>** Pin-Yen Chiu, Jiang Liu, Jun-Cheng Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models must preserve scene identity and physical state evolution even when a scene is temporarily unobserved. Current video generators often freeze or reset hidden processes, while memories of past observations do not explicitly specify how those processes should advance. We present \textbf{MemReVeil}, an \emph{agentic framework} for out-of-sight video generation that integrates \emph{predictive multimodal memory} with \emph{recursive self-improvement (RSI)}. Predictive memory extrapolates a future state from observed dynamics and encodes it as text and an end frame edited from the latest visible frame. The text specifies expected evolution; the edited frame visualizes the predicted future state while preserving scene identity. Together, they guide the video generator toward the predicted state. The RSI loop automatically optimizes the generation pipeline end to end at inference time: it evaluates generated videos, diagnoses failures, and revises prompts, state predictions, or rendered end frames. Each revised video is re-evaluated, with feedback retained across rounds. On 30 randomly sampled full-occlusion STEVO-Bench tasks evaluated with two-segment generation, MemReVeil achieves 27\% joint success, compared with 14\% for the strongest baseline and 13\% for the fine-tuned ReMind under our evaluation protocol. A user study also shows that participants prefer MemReVeil over every baseline. On a separate set of tasks with human annotations, among repaired cases with independently confirmed initial defects, its RSI resolves the diagnosed defect in 46\% of cases with automatic diagnosis and 86\% with human diagnosis.

---


### 90. [Seeing through the instrument: Online reconstruction of occluded 3D surgical scenes via tracking-guided multimodal inpainting](https://arxiv.org/abs/2612.38309)

**<font color=#1a73e8>作者：</font>** Wenzhi Yao, Ziteng Liu, Chenghong Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Surgical instruments frequently obstruct the endoscopic field of view, impairing visualization and increasing procedural risk. Joint image and depth inpainting can support the reconstruction of occluded scenes, but existing methods often require substantial computation, large datasets, or per-scene retraining. We present a tracking-guided online framework for 3D surgical scene reconstruction that combines a multi-task network for depth estimation and instrument segmentation with parallel inpainting pathways. A segmentation-prior embedded motion tracking (SPMA) module accelerates tissue deformation tracking, improving processing speed by 14.7% over the baseline. Inter-frame motion information is exploited through a piecewise affine deformation model and Poisson fusion, without bidirectional optical flow estimation. Experiments on synthetic and real endoscopic datasets show that the framework runs at 15.58 frames per second and achieves competitive image and depth inpainting performance. The method enables occlusion-free 3D scene reconstruction without per-scene retraining, supporting online surgical visualization.

---


### 91. [Verified but Not Validated: Community Recognition as an Engineering Requirement for AI in Real-World Systems](https://arxiv.org/abs/2612.38310)

**<font color=#1a73e8>作者：</font>** Sharifa Sultana, Navid B. Saleh  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI is entering real-world engineering, from water treatment and agriculture to infrastructure planning, and it is increasingly declared ready on the strength of accuracy, robustness, and data. These are verification criteria: they show that a system was built right, not that it is the right system for the people who will live with it. Engineering practice has no requirement type, validation step, or readiness criterion for community recognition, and AI is now being inserted at the very point where community meaning should enter design, as models summarize interviews and draft requirements. We examine this problem using published evidence on household water chlorination in rural Kenya, where an effective technology went largely unused until its design fit how households collect water. We then take a position: community recognition is an engineering requirement, not an ethical add-on; it must be validated before design, and AI in real-world engineering applications is ready only when it recognizes, empowers, and adapts to the community it serves, not merely when it performs well. We operationalize the position as a recognition requirement lifecycle and a relational readiness test, with templates engineers can adopt.

---


### 92. [Beyond the Bedside: Task Boundaries and Readiness Work in Hospital Robotics](https://arxiv.org/abs/2612.38316)

**<font color=#1a73e8>作者：</font>** Michael Joseph Sack, Lili Mkrtchyan, Hee Rin Lee 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Medical crash carts become prominent during emergency care, but their availability depends on work before and after bedside use. HRI studies of clinical teamwork, workplace integration, and robot maintenance establish the importance of supporting labor, largely around robots in use. We argue that a robot's task boundary tends to become the boundary of the system built around it, while the work that keeps the resource available crosses that boundary. Drawing on observations, informal conversations, and recorded interviews across two hospitals in one academic health system, we examine this work before the cart becomes robotic. We call it readiness work: the off-task work that keeps a cart available for its next use. "Off-task" is relative to the cart's bedside task; for the workers who clean and restock, this is the job. We distinguish unit availability from restoration of a particular cart, component preparation from whole-cart readiness, and inventory records from patient documentation; medication removal does not establish administration. A cart that moves, senses, and reports would become one more participant in this work. We contribute an empirical account of readiness work and design questions about a robotic cart's departure, preparation, and record-making. Beyond whether the cart completes its bedside task, evaluation should ask which work automation removes, retains, or reassigns across roles.

---


### 93. [2CWAIL: Disentangling Suboptimality from Dynamics Mismatch in Cross-Domain Imitation Learning](https://arxiv.org/abs/2612.38318)

**<font color=#1a73e8>作者：</font>** Ngoc Minh Luu, Mohammad Abdi, Minh Duong Nguyen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Imitation Learning (IL) usually assumes demonstrations that are optimal, action-labelled, and generated in the same domain as the learner. We study the setting in which all three assumptions fail at once: suboptimal, action-free demonstrations collected in a source domain whose transition dynamics differ from the learner's. Existing confidence-based methods use source-quality information to reweight imperfect demonstrations. Such information alone does not establish whether a source transition is compatible with target dynamics, motivating an additional target-compatibility signal. We propose Cross-domain Confidence Weighted Adversarial Imitation Learning (2CWAIL), a unified framework with three components: (i) a cycle-consistent latent alignment module that maps source expert observations into the target latent space without paired data; (ii) an Inverse Dynamics Model (IDM) that recovers proxy actions in the target domain, enabling imitation without expert actions; and (iii) a cross-domain confidence weighting scheme that adjusts supplied or predicted source-confidence scores using the Kullback-Leibler (KL) divergence between learned transferred and target transition models, and reweights the Generative Adversarial Imitation Learning (GAIL) objective accordingly. Extensive experiments on continuous-control benchmarks with imperfect demonstrations demonstrate that 2CWAIL consistently outperforms existing confidence-based IL methods, both within the source domain and under cross-domain transfer.

---


### 94. [SPAR-GS: Semantic Prior-Guided Representation Allocation for Satellite Gaussian Splatting](https://arxiv.org/abs/2612.38330)

**<font color=#1a73e8>作者：</font>** Devjyoti Chakraborty, Rakandhiya D. Rachmanto, Zaki Sukma 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate digital surface models (DSMs) from satellite imagery support urban modeling, disaster assessment, and large-scale mapping. However, DSMs must be recovered from sparse multi-date images affected by shadows, vegetation, low texture, and illumination variation. Under these conditions, photometric supervision is ambiguous, making Gaussian initialization and adaptive refinement difficult. In this work, we present SPAR-GS, a semantic prior-guided Gaussian splatting framework for satellite DSM reconstruction. Rather than imposing uncertain semantic and monocular priors as geometric targets, SPAR-GS uses these priors to shape the Gaussian representation and leaves final geometry to multi-view evidence. SPAR-GS is built on EOGS and learns semantic attributes within the shared Gaussian representation. It initializes Gaussians from a confidence-weighted pseudo-surface fused from multi-view Depth Anything V2 predictions. During optimization, persistent semantic boundaries determine where and how finely densification adds capacity. Across seven DFC2019 and IARPA scenes, SPAR-GS reduces mean DSM MAE from 1.64m to 1.44m (11.8%) over EOGS and improves every scene. Our ablation study confirms the contribution of each component, with refinement gains concentrated near semantic transitions, while using the same monocular prior as persistent geometric supervision degrades accuracy.

---


### 95. [ReCAP: Training-Free Video Anomaly Detection with Adaptive Normality References and Residual Calibration](https://arxiv.org/abs/2612.38336)

**<font color=#1a73e8>作者：</font>** Yuanhong Zhong, Xiang Yan, Huzhi Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video anomaly detection (VAD) aims to localize events that deviate from routine activity in a scene. Training-free detectors often use descriptions of routine activity as a reference for normality. Yet the same description may match normal frames more closely in one video and anomalous frames more closely in another. We propose ReCAP, a training-free VAD framework that adapts the normal reference and the directions used to measure departures from it. ReCAP assigns less weight to normal descriptions that respond more strongly to candidate events than to reference windows in the same video. Reference-conditioned axis projection then discounts directions along which routine activity varies widely relative to the candidate displacement. A signed quadratic term distinguishes windows with similar linear scores by comparing their departures from visually matched references. To retain contrast when an event extends into neighboring windows, ReCAP combines local context with a video-specific normal reference and restricts the resulting feature residual to the span of the category axes. Positive gains in these projections calibrate the anomaly score. ReCAP achieves a frame-level area under the receiver operating characteristic curve (AUC) of 91.27% on UCF-Crime and 94.61% on XD-Violence, with 82.12% average precision on the latter.

---


### 96. [SelfFence: Training-Free, Self-Calibrated Filtering for Mesh Extraction from Gaussian Splatting](https://arxiv.org/abs/2612.38340)

**<font color=#1a73e8>作者：</font>** Yukun Shi, Zhentao Huang, Minglun Gong  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Gaussian Splatting (GS) surface-reconstruction methods such as PGSR, 2DGS, and RaDe-GS all extract their meshes the same way: TSDF fusion of rendered depth maps, with every pixel weighted uniformly. Unreliable pixels are usually handled with a single fixed angle threshold, switched on by hand per dataset, which does not transfer: the unreliable tail of each angle distribution shifts with view, backbone, and dataset. We propose SelfFence, a training-free filter that replaces the fixed threshold with a per-image, self-calibrated rule. A pixel is dropped before TSDF integration if its depth-incidence or normal-consistency angle exceeds the median-plus-two-standard-deviations fence of that angle's per-image distribution. A geometric grazing-angle fallback takes over where the fence becomes unphysical. SelfFence is a drop-in replacement for the fixed-threshold check: it applies unchanged to any TSDF-based GS pipeline that renders per-pixel depth and normals, with no retraining and no per-dataset tuning. Applied with one fixed configuration to three architecturally distinct backbones on DTU and Tanks and Temples, it improves every backbone x dataset combination and nearly every scene. Fixed and global thresholds tuned on one combination regress at least one other. On each dataset, its best result surpasses every published method we compare. Code is available at this https URL

---


### 97. [The Big Sleep Theory: When to Sleep in the Era of AI?](https://arxiv.org/abs/2612.38354)

**<font color=#1a73e8>作者：</font>** Zhiyang Liu, Rui Zheng  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The Big Sleep Theory is a popular idea: AI is improving so fast that people should stop working hard, go to sleep, and wait for the next AI to do the work. We turn this idea into a model and test it on public data. We find that the theory is right for some work, but only for a limited time: a smart sleeper knows when to wake up. AI does become better and cheaper, with the price of a fixed capability halving every 2.5 months, but not all effort is wasted: in our cases from 2026, problem statements, verified proofs and data carried over to new models (portable work), whereas trained weights did not (tied work). To say when sleeping pays, we turn the theory into a theorem. The Big Sleep Theorem states that a team working alone should sleep until better AI has reduced its project to a threshold size, and then start. The threshold depends on how fast AI improves, how tied the work is to the model it starts on, and how costly effort is. All else equal, portable work should start sooner than tied work, because it benefits from better AI even after it starts. On 34 price histories, this rule captures 71--82\% of the best possible saving for tied work, compared with 27--47\% for a start date fixed in advance. In a race on portable work, a team that sleeps as long as it would alone loses to a rival that starts earlier, so both start early, and their extra effort can cost nearly as much as winning is worth. Our advice, at the past pace of AI, is to sleep on tied work that would take more than about seven months with today's tools, and to start now on portable work, such as data and evaluations, unless effort is costly.

---


### 98. [Joint neural operator for efficient geothermal forecasting and inference under uncertainty](https://arxiv.org/abs/2612.38372)

**<font color=#1a73e8>作者：</font>** Yulong Liu, Jonah Botvinick-Greenhouse, Yunan Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reliable geothermal development requires forecasts of heat extraction and pressure buildup under uncertain permeability, but high-fidelity multiphysics simulations make ensemble analysis costly. Here we introduce GeoUNO, a neural operator for joint temperature-pressure forecasting, inference and design under uncertainty. We evaluate GeoUNO on synthetic two-dimensional test scenarios representative of deep geothermal conditions in central New York State. Over the full 10-year trajectory, GeoUNO achieves average RMSEs of 0.336 K for temperature and 0.432 MPa for pressure. Both are the lowest among eight models trained under a common protocol. We then compare monitoring strategies in 24 reservoirs. Combining local permeability measurements with four years of temperature and pressure observations at 17 locations reduces the mean 10-year field RMSE by 97% for pressure and 45% for temperature relative to the geologic prior. Under fixed operating conditions, most of the improvement in pressure forecasts comes within the early stage of monitoring. Temperature forecasts continue to improve with longer records and depend on whether sensors sample the region cooled by injection. In a multiwell array, uncertainty-guided placement yields more accurate forecasts of cooling near the producer than space-filling placement, despite a less accurate permeability map overall.

---


### 99. [Eliciting Applicants' Perceptions of Fairness in Algorithmic Hiring](https://arxiv.org/abs/2612.38399)

**<font color=#1a73e8>作者：</font>** Jieyi Zhang, Ye Duan, Liyang Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> With the increasing adoption of algorithmic hiring systems, concerns about their fairness have grown. Efforts to enhance fairness largely take the decision-maker's perspective, designing and assessing algorithms at the system level against particular fairness metrics (e.g., statistical parity (SP) and equalized odds (EO)). Applicants, however, may perceive fairness differently. As decision subjects, they typically see only their own outcome and, at best, a few other applicants' outcomes. Their judgment of whether the decision they received was fair is therefore constructed by comparing it with those of other applicants. Drawing on social comparison theory and equity theory, we conceptualize perceived fairness as a judgment constructed through this comparison process, and develop a tool for tracing how it forms and evolves in the algorithmic hiring process.
In this tool, a simulated algorithm screens applicants' resumes and selects candidates for the next stage. Participants are instructed to play the role of job applicants and select a resume with structured attributes, after which they are informed of their hiring decisions. Other applicants' resumes and decisions are then disclosed progressively. After each round of disclosure, participants rate how fair they perceive their decision to be. A final questionnaire elicits the referents they compared themselves with and the underlying rationale. A pilot study demonstrates the feasibility of the tool. We further discuss how researchers can configure what is disclosed and how, creating different comparison conditions to study how perceived fairness forms, changes, and diverges from the fairness pursuit at the system level.

---


### 100. [AnticipSteer: Closed-Loop Anticipatory Steering of Motion Diffusion in Real Crowds](https://arxiv.org/abs/2612.38400)

**<font color=#1a73e8>作者：</font>** Lu Dong, Deep Patel, Iain Melvin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating goal-directed whole-body human motion among moving people is key to populating virtual environments and to synthesizing training data for humanoid robots, yet remains challenging: pretrained motion generators are unaware of other people, avoiding them requires anticipating where they will be, and forecasts of human motion are inevitably imperfect. Prior methods either generate whole-body motion in static scenes without people, or steer a point or a disc through a crowd and leave the arms and legs unchecked. We propose AnticipSteer, a closed-loop framework that steers a frozen motion diffusion model through real crowds without retraining it. First, a learned forecaster predicts several futures of every surrounding person, and a time-aligned whole-body collision risk over these futures guides each denoising step. Second, a receding-horizon planner re-observes, re-predicts and re-plans every second, so that only the most reliable part of each forecast is used. We also introduce a leave-one-out replay protocol on Humans in Kitchens, which removes one real walker and regenerates them among the recorded people, with every metric calibrated against the real walker. On 277 real tasks, AnticipSteer reduces body-contact frames from 10.85% for the unguided generator to 0.81%, below the 1.94% of the real walkers, and outperforms reactive crowd-navigation baselines while still reaching the goal. Our analysis further shows that closing the loop raises the forecast error the system can tolerate from about 0.4 m to 1.10 m at 3 s, turning imperfect forecasts from harmful into helpful.

---


> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
