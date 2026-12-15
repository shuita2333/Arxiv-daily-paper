# 📦 其他研究 | 2026年12月16日

> 本类共 **595** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**301-350**（第 7/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

---

### 301. [SenZea: Decoding wearable physiological signatures of health deterioration in the elderly](https://arxiv.org/abs/2612.20929)

**<font color=#1a73e8>作者：</font>** Petar Šolić, Nevenka Dimitrova, Lira Nikolovska 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Health deterioration in the elderly is often accompanied by subtle changes in physiological and behavioural patterns that vary across individuals. Here we present SenZea, an AI-driven wearable monitoring platform that identifies such changes relative to individual physiological baselines. Across two monitoring campaigns involving 31 nursing-home residents with a median age of 84 years, approximately 140,000 physiological measurements were collected. Analysis revealed coordinated changes in heart rate, wrist temperature and physical activity associated with reported health deterioration. By combining personalized physiological modelling with temporal evidence accumulation, SenZea distinguishes sustained deviations, achieving an F1 score of 0.836 for healthy-state classification across four evaluated participants and 0.673 for sick classifications, respectively. SenZea integrates this approach into an operational wearable monitoring platform, enabling personalized health surveillance based on everyday physiological observations rather than population-defined thresholds or disease-specific indicators.

---


### 302. [Milliseconds Matter: Pushing YOLO to the Limit for Real-time Object Detection](https://arxiv.org/abs/2612.20960)

**<font color=#1a73e8>作者：</font>** Çağlayan Can Çakırgöz, Sefa Burak Okcu, Cevahir Çığla  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This study focuses on optimizing object detection networks for real-time performance in edge devices, specifically targeting the YOLO family (YOLOv5, YOLOv8, and YOLOv10). Our experiments were structured into three key stages: pre-processing, model execution, and post-processing. Notable improvements include manipulations of resize and activation functions, along with transferring max-class score and index evaluations from the CPU to the NPU. These optimizations significantly accelerate the object detection process with minimal accuracy trade-offs, enhancing real-time performance, and making the system more suitable for low-latency applications, such as security and intelligent transportation systems.

---


### 303. [High-Speed Human Reconstruction with Events and Frames](https://arxiv.org/abs/2612.20969)

**<font color=#1a73e8>作者：</font>** Samuel Francis Wallace, Roberto Pellerito, Davide Scaramuzza  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Classical 3D reconstruction of faces and bodies is fundamentally limited by standard camera frame rates. During rapid motions, such as a quick head turn, a kick, or a blink, critical information is lost in the blind time between frames, causing severe temporal aliasing. We present Event-based Human Reconstruction (EHR), which reconstructs 3D faces and bodies at high temporal resolution by combining an RGB camera with an event camera. EHR propagates RGB keypoints using an event-based neural point tracker, fits parametric models to the tracks, and refines the meshes via a novel mesh-derived contrast-maximization objective. EHR reduces head mesh error by 14\% compared with event-based frame synthesis and 44\% compared with linear interpolation. On human body reconstruction, it reduces joint error by 15\% compared with reconstruction without events and 20\% compared with the best events-only method achieving a new state of the art. To address the scarcity of event-based evaluation data, we introduce EventHead and eNeRSemble, two novel datasets featuring synchronized event streams and RGB images. Code and dataset are available here this https URL

---


### 304. [DiCa: Displacement-Guided Caching for Multimodal Flow Editing](https://arxiv.org/abs/2612.20972)

**<font color=#1a73e8>作者：</font>** Yubo Dong, Xu Jingran, Liang Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training-free flow editing modifies images, videos, and 3D assets from human instructions without model finetuning. Despite its flexibility, simultaneously evaluating coupled source and target trajectories requires substantial computational overhead. While generation-oriented refresh methods do not explicitly account for the relative evolution of these trajectories, we introduce DiCa (Displacement-Guided Caching), which is built upon the principle of relative displacement anchoring. Specifically, DiCa prioritizes tokens by their net editing-state displacement since the most recent full refresh. At partial-refresh steps, sharing top-K displacement indices across branches concentrates computation on actively edited regions and minimizes the residual displacement energy of unrefreshed tokens. Moreover, DiCa requires no attention-map extraction, integrating into diverse caching hosts with low extra overhead. Experiments across image, video, and 3D editing benchmarks show that DiCa consistently reduces latent and perceptual errors from uncached outputs when integrated with ToCa, DuCa, RAS and BiGain, and transfers to other flow editing methods.

---


### 305. [Causal Discovery with Metadata-Informed Latent Types](https://arxiv.org/abs/2612.20973)

**<font color=#1a73e8>作者：</font>** Philippe Brouillard, Alexandre Drouin, Dhanya Sridhar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Causal discovery seeks to recover causal structure from data but the underlying graph is typically identifiable only up to its Markov equivalence class. Yet real-world systems often exhibit redundancy, where groups of variables share similar causal roles. We introduce a Bayesian causal discovery framework that leverages variable-level metadata to infer latent types and constrain causal interactions across variables. We model causal graphs as type-consistent DAGs and propose t-DiBS, a fully differentiable method that jointly learns variable types, graph structure, and metadata representations. Our approach enables principled uncertainty quantification and integrates expressive neural models for metadata. We provide theoretical results showing that, under structured assumptions, metadata combined with typing can improve identifiability beyond classical limits. Empirically, we demonstrate improved performance over standard causal discovery methods on synthetic and pseudo-real datasets, with detailed analysis demonstrating the benefit of joint type and structure learning. These results establish metadata-driven typing as a principled approach to identifiable causal discovery.

---


### 306. [Intelligent Driver Monitoring During Automation Supervision: Driver-Specific Gaze Modeling and Probabilistic Deviation Detection](https://arxiv.org/abs/2612.20986)

**<font color=#1a73e8>作者：</font>** Jaeyoon Kim, Junmin Wang  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> An intelligent driver monitoring system (DMS) is instrumental for safe human--automation collaboration in automated driving systems (ADS). However, conventional gaze-based monitoring often relies on common heuristics that are insensitive to individual driver differences and driving context. Furthermore, fixed gaze criteria do not explicitly account for distinct driving context-related variation with departures from an individual's nominal gaze behavior. This paper presents a personalizable, uncertainty-aware framework for supervisory gaze modeling and probabilistic deviation detection in vehicle lane-keeping automation. Driver-specific gaze indicators are combined into an observed gaze behavior model, while a physically grounded function of road curvature and vehicle speed provides a contextualized nominal gaze baseline. Bootstrap ensembles quantify predictive means and uncertainties, which are propagated to a probabilistic deviation between both models. The proposed detector calculates probabilities for positive and negative deviations, and the nominal band, incorporates a context-dependent prior, and accumulates detection evidence using probability-ratio-based scoring. Human-in-the-loop driving simulator experiments with 12 drivers evaluate the framework across multiple scenarios. The proposed method detected deviations in all externally induced events, with few false-positive results in nominal driving. Furthermore, matched comparisons show favorable aggregate detection and false-alarm performance, while component ablations characterize the effects of the individual detector components. These results support personalized, context-aware detection of supervisory gaze deviations as a basis for an intelligent DMS.

---


### 307. [Spatially-Grounded Long Video Generation with Self Geometry Forcing](https://arxiv.org/abs/2612.21014)

**<font color=#1a73e8>作者：</font>** Chenguo Lin, Panwang Pan, Bowen Xue 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent video generative models can produce photorealistic short clips, but struggle with long-horizon generation under dynamic camera control, often suffering from viewpoint drift, geometric inconsistency, and error accumulation. We propose Joint Appearance-Geometry Diffusion Transformer (JAG), a spatially-grounded causal video diffusion model that explicitly integrates 3D perception for long and consistent video generation. It adopts a novel dual-branch causal architecture that jointly models visual appearance and scene geometry. Building upon this formulation, we introduce Self Geometry Forcing, a geometry-aware distillation scheme that conditions current generation on self-predicted geometric structures as persistent long-term memory and imposes self-verified geometric rewards on intermediate rollouts, effectively mitigating error accumulation over long horizons. Extensive experiments show that JAG can generate long videos with superior coherent appearance and geometry at constant per-frame computation, improving long-horizon controllability, geometric consistency, and visual fidelity over previous state-of-the-art methods.

---


### 308. [APREC: Adaptive Preservation with Residual Evidence-Grounded Correction for Event-Centric Multi-Document Summarization under Imperfect Supervision](https://arxiv.org/abs/2612.21019)

**<font color=#1a73e8>作者：</font>** Mengna Zhu, Yan Yu, Zhenyu Song 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Event-centric multi-document summarization integrates facts scattered across news reports into comprehensive, concise, and source-grounded summaries, facilitating rapid understanding of complex events and supporting timely responses. Since manual annotation at scale is costly, some benchmarks attempt to construct data automatically, although the quality and utility of such data as supervision remain insufficiently examined. We therefore conduct a bidirectional audit of atomic event facts and identify substantial misalignment between source documents and reference summaries. The audit reveals systematic unsupported claims and omissions of salient information, which may make models trained directly on these references prone to reproducing the same deficiencies. To retain the scalability of automatic supervision while mitigating its limitations, we propose an evidence-grounded iterative correction framework, APREC, for event-centric multi-document summarization task under imperfect supervision. It first selects reliable training pairs using audit-derived criteria to obtain an adapted draft generator. During inference, it constructs a traceable evidence bank that links atomic facts to source spans, identifies unsupported claims and residual evidence, and applies constrained revisions while preserving verified content. A deterministic acceptance mechanism retains only revisions that improve source support or information coverage without introducing excessive changes. Experiments on the task-specific benchmark EventSum show that our framework consistently improves both text quality and event information coverage, with particularly strong gains of nearly 50% in causal and temporal recall compared with the baselines. Further analysis confirms the effectiveness of the core components of our method.

---


### 309. [ReGen: Agentic Video World Modeling with Synergized Reasoning and Generation](https://arxiv.org/abs/2612.21024)

**<font color=#1a73e8>作者：</font>** Chenguo Lin, Yu Tang, Weiqiao Zheng 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models aim to simulate environmental dynamics under interaction. However, most existing approaches entangle transition reasoning with pixel-level generation within a single model, thereby limiting narrative continuity and long-horizon coherence. We reformulate video world modeling as an agentic process that synergizes reasoning and generation, and present ReGen, which couples a streaming vision-language planner with a causal diffusion generator. At each step, the planner infers a structured action-state specification from history, while the generator realizes it as the next video segment. The planner further verifies the outcome and decides to continue, end, or re-generate, forming a closed-loop sense-plan-act-verify pipeline. To support this formulation, we carefully construct a large-scale action-grounded video dataset with over 2M segments that instantiates the planner-generator interface, and introduce action-grounded reward alignment that turns the action specification into an enforced reward and mitigates semantic drift across segments. Experiments show that ReGen improves long-horizon narrative coherence over prior work, supporting autonomous long-horizon rollouts without step-by-step user intervention.

---


### 310. [When Does Data Mixing Superscale?](https://arxiv.org/abs/2612.21025)

**<font color=#1a73e8>作者：</font>** Tzu-Bin Chen, Judah Goldfeder, Maojiang Su 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study when and how data mixing saves data budget, i.e., \textit{superscaling} - less mixed data gives a better learning limit than single-source data. We characterize the gains and limits of superscaling through Gaussian linear regression. (i) We show sources with identical standalone learning curves give different mixing gains when their task-relevant information overlaps differently. (ii) We show poor source combinations slow averaged learning under random acquisition, despite faster learning for almost every fixed set. Adding independent sources removes this slowdown, while even optimal reallocation of existing sources does not. (iii) We show even zero-density gaps in complementarity prevent the optimal mixed minimax scaling, and establish sharp conditions for attaining it. We extend all these results to self-supervised learning. Numerical experiments corroborate our theory.

---


### 311. [DGTE: Depth-Aware Geometry Learning for Self-Supervised Taxonomy Expansion](https://arxiv.org/abs/2612.21028)

**<font color=#1a73e8>作者：</font>** Pankaj, Parth Malik, Dhruv Kumar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The taxonomy expansion task aims to automatically integrate new concepts into an existing seed taxonomy by identifying their most appropriate parent concepts. Existing methods primarily rank candidate parents using semantic similarity learned from concept representations. Although recent geometric approaches better capture semantic uncertainty and model hierarchical relations through their geometric representations, they do not explicitly learn the relative hierarchical depth between concepts or incorporate it directly into the parent-child compatibility score. To address this limitation, we propose \textbf{DGTE}, a depth-aware geometric taxonomy expansion framework that introduces a learnable hierarchical depth head to transform semantic compatibility into an explicit parent-child compatibility score. We instantiate DGTE in two complementary geometric spaces: \textbf{DGTE-Hyperbolic}, which learns adaptive hyperbolic cone geometry together with hierarchical depth, and \textbf{DGTE-Quantum}, which combines quantum fidelity with the proposed depth head to jointly model semantic similarity and hierarchical structure. Extensive experiments on five benchmark datasets demonstrate the effectiveness of DGTE. In particular, DGTE-Quantum improves average Accuracy over the best quantum and Gaussian baselines by \textbf{32.63\%} and \textbf{31.18\%}, respectively.

---


### 312. [StyleMV: Towards High-Quality Stylized Multi-View Image Generation](https://arxiv.org/abs/2612.21038)

**<font color=#1a73e8>作者：</font>** Yibo Zhang, Boyang Sheng, Tianyu Dong 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Stylized multi-view image generation supports digital content creation, yet its development is constrained by the lack of large-scale, high-quality stylized multi-view training data. Existing multi-view generation methods mainly rely on real images or renderings of 3D assets with limited artistic diversity, restricting their stylistic expressiveness. Our key insight is that multi-view data and multimodal generative models offer complementary sources of knowledge: the former provide consistent content and viewpoint structure, while the latter contribute broad artistic priors. To turn this complementarity into reliable training supervision, we propose StyleMV-Filter, which detects structural misalignment and content leakage through multimodal reasoning and viewpoint irregularity through a dedicated scorer. Using this pipeline, we construct StyleMV-300K, a large-scale synthetic dataset with over 303K high-quality stylized multi-view images covering 85 fine-grained style categories and 5,114 objects. We further propose StyleMV, a unified framework supporting both text-guided and image-text-guided generation, with a perceptual supervision signal derived from corresponding raw multi-view images. We also establish StyleMV-Bench, a unified benchmark that evaluates both tasks under matched content and style coverage spanning diverse object categories and artistic styles. Extensive experiments show that StyleMV generates high-quality, consistent multi-view images with rich stylistic expression. Code and data is at this https URL.

---


### 313. [MELP: Multi-encoder fusion with linear projections for cross-lingual and gender-constrained face-voice association](https://arxiv.org/abs/2612.21048)

**<font color=#1a73e8>作者：</font>** Md. Nayeem, Md. Shakhoyat Rahman Shujon, Sheikh Md. Galib Mahim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The Face-voice Association across LAnguages and Gender (FLAG) 2027 challenge tests whether face-voice association models rely on gender or language cues instead of speaker identity. Its test set has unseen speakers, an unheard language (Bengali), and gender-constrained trials. Our system, MELP (Multi-Encoder fusion with Linear Projections), projects complementary frozen face and voice embeddings into a shared 256-d space via two linear towers trained on public multilingual data. We train with a same-gender contrastive loss and batches of similar same-gender speakers to focus the model on speakers of the same gender. MELP reaches 13.82% mean equal error rate (EER) on the official evaluation set (baseline 35.32%) and ranks first. Our code and models are available at this https URL.

---


### 314. [JEPO: Preference Optimization for the Latent Ranking of Joint-Embedding Predictive Architectures](https://arxiv.org/abs/2612.21055)

**<font color=#1a73e8>作者：</font>** Bao Duong, Kyle Luong, Zhepei Wei 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Preference optimization has become central to aligning language and multimodal models, but its objectives assume the system scores candidate responses by token-level likelihood. Joint-Embedding Predictive Architecture for Vision-Language (VL-JEPA) instead ranks candidates by the cosine similarity of a predicted embedding to each response, so likelihood-based methods such as DPO do not apply to this ranker directly. Its contrastive pretraining and supervised finetuning give this ranker semantic relevance and question-answering but not preference, so a plausible yet incorrect or unaligned response can rank as highly as a correct one. We introduce Joint-Embedding Preference Optimization (JEPO), a preference optimization method for this latent-ranking setting. It scores each candidate response by the cosine similarity between the predicted embedding and the frozen Y-Encoder's embedding of the response, and applies a margin-based preference loss that trains the predictor to pull the predicted embedding closer to the chosen response than to the rejected one. Relative to the supervised finetuned reference, JEPO improves preference ordering from 58.5 to 66.6 on average across three alignment scenarios spanning hallucination, helpfulness, and safety, while preserving downstream visual-task performance (grounding, VQA). Our analyses show that JEPO is robust to the loss-shape design choice (logistic vs. hinge), and that grounding is preserved not by the choice of loss but by freezing the Y-Encoder, which stops candidate drift, together with an InfoNCE anchor, which stops predictor collapse. Failure modes documented for token-space preference optimization reappear here, which suggests they are not specific to token likelihood.

---


### 315. [CoReGen: Coupled Planning and Hierarchical Revision for Physically Interactive Building-Scale Scene Generation](https://arxiv.org/abs/2612.21056)

**<font color=#1a73e8>作者：</font>** Junyi Yao, Mingxuan Zhao, Pufan Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating building-scale scenes for embodied simulation requires architectural geometry and object arrangements that support the same activities. Existing pipelines often fix the building geometry before floor planning and furnishing, leaving some interaction conflicts unresolved even after objects are rearranged. We propose CoReGen, a language-driven agentic framework that generates physically interactive multi-floor scenes through two complementary mechanisms. With coupled planning, we derive 2D room layouts from shared 3D geometry and use room requirements to revise that geometry across floors. With adaptive hierarchical revision, we use geometric checks and physical simulation to decide which objects, rooms, or architectural components to modify while preserving unaffected parts of the scene. CoReGen leads the human evaluation in realism, requirement satisfaction, and aesthetic quality, receiving 83% of overall preferences. Compared with Codex, it reduces generation time and token consumption per object by about 90%. We also introduce CoReWorld, a dataset of approximately 1,000 interactive buildings with 12,000 rooms and one million object instances, spanning diverse building uses, spatial configurations, and interior arrangements.

---


### 316. [Before the Fall: Large-Scale Prediction of Bankruptcy and Default from Heterogeneous Data](https://arxiv.org/abs/2612.21061)

**<font color=#1a73e8>作者：</font>** Loris Cino, Stefano Piersanti, Aris Anagnostopoulos  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In this study, we develop a machine learning framework to forecast both bankruptcy and default one year ahead. We use data on Italian firms from heterogeneous sources, including balance-sheet variables, financial ratios, granular credit information, and firm-level attributes over the period 2010-2024. In doing so, we construct a large-scale dataset of over 5.3 million firm-year observations. To the best of our knowledge, the dataset of our study has the richest set of predictors used in this domain to date. A primary objective of this work is to determine the optimal types of data required to predict each financial distress event. Our results show that bankruptcy prediction relies heavily on balance-sheet information, whereas default is better predicted using credit-related data. Nevertheless, integrating all data significantly improves model performance for both tasks. We evaluate a wide range of models, including machine learning algorithms, AutoML frameworks (e.g., AutoGluon), neural networks specifically tailored for tabular data (e.g., RealMLP), and tabular foundation models (e.g., TabPFN). CatBoost emerges as a robust and highly reliable solution, being only slightly outperformed by AutoGluon. Crucially, although high ROC-AUC scores (0.9188 for bankruptcy; 0.9464 for default) suggest strong performance, class-imbalance-sensitive metrics like PR-AUC (0.1839 and 0.4079, respectively) reveal substantial room for improvement. A SHAP-based explainable AI analysis provides deeper interpretability, revealing distinct feature-importance patterns and task-specific drivers that reflect the intrinsic differences of each task. Finally, we compare our models against the probability of default, a score currently employed by banks, demonstrating that our approach non-redundant signals that can substantially enhance existing risk-assessment practices.

---


### 317. [When Do Bitcoin Holders Rotate Their Keys? Evidence from Wallet Vulnerability Disclosures, 2013-2026](https://arxiv.org/abs/2612.21075)

**<font color=#1a73e8>作者：</font>** Saurabh Kumar, Marisha Sahay  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Bitcoin holders keep long-term savings in cold storage: offline keys rarely spent. When a wallet key-generation flaw is disclosed, patching software does not protect existing weak keys; holders must move coins on chain, and multisignature vaults require several signers. Prior studies count weak keys and stolen coins, not the holders who rotated theirs. Because Bitcoin transactions do not label wallets, we compare dormant spends matching each exposed script type and creation window against matched unexposed controls through block 978,255 (30 November 2026). Placebo dates check each estimate. Holders moved quickly when coins were being stolen, and not detectably otherwise. After the 2013 Android random-number alert, single-output sweeps of vulnerable-era keys rose 3.177-fold in Week 1 relative to matched payments. After the 2026 Coldcard drain, spends of vulnerable-era single-key outputs rose 4.349-fold; their 30-day excess was 114,003.48 BTC, half moved by day 3 while attackers took most stolen coins on day 0. Counting transactions, 2-of-3 and 3-of-5 native-SegWit (P2WSH) vaults moved later, by day 5 to 6, and larger vaults later still; no multisignature output was drained. Randstorm, a broad 2023 flaw without known theft, moved no dormant outputs above our 56% detection floor, nor did narrow or patched 2023 disclosures. Only a small, concentrated bump in P2WSH upgrades after Ledger Recover survives multiple-testing correction. Multisignature buys days of safety, but under active theft day-0 losses dominate; incident timelines and wallet tools must close that multi-day gap.

---


### 318. [Beyond Cash: Financial Primitives from Signature-Capable Quantum Money](https://arxiv.org/abs/2612.21078)

**<font color=#1a73e8>作者：</font>** Fabrizio Genovese  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Quantum money buys exactly one thing, and buys it outright: cash that cannot be copied, handed over peer-to-peer with no ledger and nobody's permission. That is a real achievement. It is also a small part of finance. You cannot make change with it, you cannot put it anywhere safer than your pocket, and every note you spend tells the next person where it has been. All three defects have the same repair. Divisibility, settlement against a classical ledger, issuance under a quantum-memory budget and fungibility reduce to one property: a banknote that can sign exactly one message. We call a scheme with that property a proper bill scheme, and parametrise it by adversary class, verification model and verification budget: the physics underneath will change, and the constructions on top should not have to. Over any proper scheme we build splitting from Merkle sum trees, in two flavours. A proportional split is a will: it moves shares of whatever the note turns out to be worth. An absolute split is a cheque: it moves a fixed amount and sends the change to a remainder leaf. One conservation law covers graphs built from either kind or both. The two are not interchangeable, and the reason is an attack on the accounts rather than on the crypto: money can arrive at a note long after that note was spent, and under shares a payee owed five units quietly collects a cut of every later windfall. Under amounts they do not. We also give deferred minting, at a peak quantum memory of one token; checkpointing onto a smart contract; and provenance-hiding transfers.

---


### 319. [Hash-Gated One-Time Memories and Publicly Verifiable Quantum Money without Trusted Hardware](https://arxiv.org/abs/2612.21079)

**<font color=#1a73e8>作者：</font>** Fabrizio Genovese  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Conjugate-coding one-time memories (OTMs) give the most hardware-frugal public-key quantum money known. The holder only has to prepare and measure single qubits in two bases, which is what QKD equipment already does. Besides practical availability of quantum memories, the weak point from a theoretical standpoint is the gate that decides whether an opening is legitimate: so far, that gate has been a piece of trusted silicon shipped alongside every banknote. In this work we define hash-gated OTMs, where the gate is a published pair of salted iterated hashes plus a secret basis assignment drawn from a public candidate set of size tau. Opening becomes a classical computation anyone can perform and, crucially, anyone can check. This removes the dependency on trusted hardware; the price to pay is an explicit bounded-coherence assumption: an adversary who can evaluate the gate coherently breaks the scheme by gentle measurement. This makes our scheme practical only against noisy, not fully fault tolerant quantum computers, a fact we openly acknowledge.

---


### 320. [Neural Certificate Distillation](https://arxiv.org/abs/2612.21096)

**<font color=#1a73e8>作者：</font>** William Bailkoski, Filip Cano, Mirco Giacobbe 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Certificates reduce the formal verification of global temporal properties of dynamical systems to local conditions on single functions: barrier certificates prove safety properties; ranking certificates prove liveness properties. Barrier and ranking certificates are learned using function templates, such as neural networks. The richer the template, the greater its capacity to discover a candidate certificate, but this expressivity trades learnability for verifiability, making formal verification expensive. In this paper, we resolve this tension by decoupling learning from verification through certificate distillation: a learning algorithm first discovers a candidate; this is then distilled into a representation that can be verified more efficiently and, upon success, returned as the final certificate. We instantiate our method in the distillation of piecewise-linear certificates over simplicial meshes from learned neural certificates. This decomposes verification into many independent, efficient checks that unlike the traditional methods need no Lipschitz assumptions and whose failures locate exactly the regions to refine. Our evaluation shows that certificate distillation outperforms traditional neural certificate learning.

---


### 321. [LiRA-Merge: Online Model Merging for Test-Time Modality Rebalancing in LiDAR-RADAR 3D Detection](https://arxiv.org/abs/2612.21097)

**<font color=#1a73e8>作者：</font>** Wooseong Jeong, Yujeong Chae, Kuk-Jin Yoon  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> LiDAR-RADAR 3D detectors typically learn a fixed fusion strategy, yet deployment conditions can substantially alter sensor reliability. Adverse weather changes the relative usefulness of LiDAR and RADAR while both remain available, whereas sensor failure can remove one modality entirely. Existing online test-time adaptation (TTA) and model-merging methods can mitigate distribution shifts but often remain vulnerable to adverse weather and complete modality loss. We introduce LiRA-Merge, which performs online TTA by merging source-derived task vectors that encode different modality-reliance patterns. Rather than freely updating detector parameters, LiRA-Merge restricts adaptation to the directions spanned by these modality-reliance task vectors in the cross-modal interaction and detection-head layers and optimizes only their merging weights using entropy minimization. LiRA-Merge further routes batch-normalization statistics and coefficient initialization according to the available sensors. This structured update rebalances LiDAR-RADAR reliance online while reducing the instability and computational cost of unconstrained parameter-space adaptation. We evaluate clear-to-adverse weather shifts on K-RADAR and complete LiDAR or RADAR loss across K-RADAR, View of Delft, and nuScenes. Across these settings, LiRA-Merge achieves strong performance under adverse conditions while maintaining robustness to missing modalities. It also operates efficiently in an online setting, requiring substantially less time than competing methods.

---


### 322. [Nearly Optimal Online PCA with Linear Memory](https://arxiv.org/abs/2612.21107)

**<font color=#1a73e8>作者：</font>** Gon Buzaglo, Dan Garber, Elad Hazan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study online principal component analysis against an oblivious adversary, with memory linear in the dimension. Optimal $O(\sqrt{T\log n})$ regret has so far required storing an $n\times n$ matrix. In contrast, Oja's algorithm requires storing only a single vector, but is known to fail with a fixed step size. We show that Oja's algorithm with a single random step size, drawn once at initialization from a heavy-tailed distribution, achieves $O(\sqrt{T\log n\log T})$ expected regret, and we extend this result to high probability and to online $k$-PCA. This is the first nearly optimal regret guarantee for online PCA with linear memory, at no extra computational cost. The analysis extends the regret potential to complex step sizes and applies Jensen's formula.

---


### 323. [StereoHOI: Metric 3D Hand-Object Interaction Recovery from Egocentric Stereo Videos](https://arxiv.org/abs/2612.21135)

**<font color=#1a73e8>作者：</font>** Qiwei Wang, Xiangting Meng, Xingxing Zuo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing 3D hand-object interaction (HOI) in physical metric space is important for skill learning in embodied AI and robotic manipulation. Existing HOI recovery approaches mostly rely on RGB observations from monocular images or video streams, where the lack of binocular metric scale makes physical hand-object alignment challenging, often necessitating expensive test-time optimization. While stereo cameras provide binocular disparity cues to resolve metric scale, most existing stereo networks focus primarily on dense surface depth estimation, which cannot directly predict hand keypoints or infer their corresponding metric depths. In this work, we explore stereo vision for recovering 3D hand-object interaction and present StereoHOI. Rather than recovering metric hand scale through additional fitting to stereo depth estimates, StereoHOI directly recovers metric hands by fusing monocular hand priors extracted from a frozen hand foundation model within an alternating cross-view attention framework. By encoding the monocular hand priors and camera parameters into conditioned special tokens, StereoHOI implicitly captures binocular disparity cues to predict metric wrist translations and pose residuals. Building on these hands, a template-free video pipeline combines binocular SLAM, stereo-scaled object reconstruction, and parallel spatiotemporal hand and 6D object optimization. This enables placing hands and metric object meshes into a shared metric coordinate frame, simplifying hand-object alignment and supporting video-based interaction recovery. Code will be released; project page: this https URL.

---


### 324. [DMF: Dual-Dynamics Modeling for Online 3D Human Reaction Generation](https://arxiv.org/abs/2612.21138)

**<font color=#1a73e8>作者：</font>** Yuan Zhou, Luanyuan Dai, Jinxing Zhou 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online 3D human reaction generation aims to synthesize a person's reaction to a partner on the fly, where efficiency is as critical as quality. Existing methods usually cast it as a plain conditional generation problem, predicting the reactor's next pose from the combined past motions of the actor and the reactor. We argue, however, that these two motions play distinct roles in shaping the reaction: i) intrinsic dynamics -- the reactor's own motion carries strong temporal dependencies, in that each pose is correlated with its recent history; and ii) extrinsic dynamics -- the actor's motion acts as an external stimulus that determines how the reactor responds and may alter the motion of the reactor. We observe that collapsing them into an entangled conditioning signal prevents full exploitation of either and worsens the quality-efficiency trade-off. Thus, we propose reformulating the task as dual-dynamics modeling and introduce Dual-dynamics MeanFlow (DMF). It decomposes reaction generation into two simpler sub-problems, each solved by a dedicated flow: i) a self-driven flow generates a base motion from the reactor's own history, thereby capturing the intrinsic dynamics; and ii) a partner-driven flow aims to model the extrinsic dynamics and refine the base into the final reaction. This divide-and-conquer design allows DMF to reduce computation without sacrificing quality, e.g., achieving competitive FID against the recent ARMFlow on InterHuman and InterX with more than $3\times$ FLOPs reduction and $2\times$ speedup. Code is available at this https URL.

---


### 325. [OrthoCities: A Cross-City Aerial Benchmark and Height-Consistent Point Diffusion for Metric Roof Reconstruction](https://arxiv.org/abs/2612.21146)

**<font color=#1a73e8>作者：</font>** Youssef Korny, Han-Gyeol Kim, Changhyun Lee 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monocular reconstruction of metric LoD2 roofs is vital for urban digital twins, yet it lacks multi-city benchmarks and faces a vertical scale gap between building elevation (meters) and roof relief (decimeters). We introduce OrthoCities, a cross-city benchmark that pairs centimeter nadir orthophotos with registered metric LoD2 roof surfaces for 487,332 buildings in 12 cities across 5 countries, standardized from heterogeneous municipal sources into a common metric frame. It defines region-disjoint splits, an unseen-city protocol, and decoupled metrics for height, surface shape, facet orientation and realism, and evaluates four adapted depth regressors and a point diffusion baseline. We further propose OrthoDiT, a height-consistent point diffusion model: a height-supervised upsampler places the roof at its metric elevation, while a point denoiser generates the relief above an eave datum and learns the upsampler's heights through a height-consistency loss. OrthoDiT reaches a height error comparable to depth foundation models (0.66 m), the best F1@25 cm (0.705) and orientation error (3.3°), and an order-of-magnitude lower KID, preserving the sharp facets that regressors smooth away. Controlled experiments suggest that geographic diversity improves generalization to unseen cities more than additional samples at a fixed budget, and a small experiment that OrthoDiT, being generative, can be extended to tasks such as roof completion or potentially denoising. Data, benchmark, and code will be released.

---


### 326. [When to Make, Take, or Wait: A Level 3 Research Design for Fixed-Income Market Making and Short-Horizon Risk Taking](https://arxiv.org/abs/2612.21155)

**<font color=#1a73e8>作者：</font>** Yunfan Zhao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A short-horizon price forecast leaves a trading desk with three choices: post a limit order, trade immediately at someone else's price, or wait. We propose a paired experiment in U.S. Treasury futures to measure whether individual order events improve that decision relative to aggregate depth. Cash Treasuries provide a rates counterpart, and spot foreign exchange and commodities motivate transfer tests. In a controlled simulation, observing queue state adds 0.0129 ticks per opportunity under the specified low-delay inputs, after entry fees and before exit, hedging, funding and inventory costs. A duration-based calculation using 11,592 corporate-bond fund holdings illustrates residual curve risk after a parallel-rate hedge. Public FX and futures samples demonstrate feed ingestion and expose limits to identifying passive fills. Historical strategy profitability remains unmeasured.

---


### 327. [TransFont: Learning Transparent Typography from a Single Example with Controllable Boundary Stylization](https://arxiv.org/abs/2612.21156)

**<font color=#1a73e8>作者：</font>** Wuyang Luo, Yiwei Qu, Su Yang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing artistic typography generation methods are primarily designed for RGB image synthesis, overlooking transparency and thus limiting their applicability in real-world graphic design. Without an alpha channel, the generated results cannot be seamlessly composited onto arbitrary backgrounds or faithfully represent semi-transparent artistic materials, such as bubbles, liquids, and flames. However, this task remains challenging due to the extreme scarcity of high-quality RGBA assets, the difficulty of jointly generating appearance and transparency aligned with arbitrary shapes, and the need to model expressive yet controllable boundary variations. To address these challenges, we propose TransFont, a novel framework for learning transparent typography from a single example with controllable boundary stylization. Specifically, we first introduce a single-exemplar data expansion pipeline that automatically constructs style-consistent RGBA training samples from a single transparent asset, enabling style learning under extremely limited data availability. We then develop a unified appearance-transparency generation framework that jointly models RGB appearance and alpha transparency within a unified latent representation, producing structurally aligned RGBA outputs conditioned on arbitrary shape masks. Furthermore, we introduce a controllable boundary deformation scheme equipped with a Boundary Stylization Guidance (BSG) mechanism, which learns material-aware boundary variations and enables continuous control over boundary stylization strength. Extensive experiments demonstrate that TransFont effectively learns reusable transparent typography styles from a single RGBA material, generating high-quality and style-consistent RGBA assets with flexible control over boundary deformation.

---


### 328. [Entropic Deconvolution](https://arxiv.org/abs/2612.21179)

**<font color=#1a73e8>作者：</font>** Argimiro Arratia, Henryk Gzyl  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present a deconvolution method for signals and images that does not rely on the discrete Fourier transform. Signal and noise are confined to boxes and are recovered jointly as the minimizer of a separable Fermi--Dirac entropy subject to the exact data constraint $Ax+e=y$. The solution is given explicitly in terms of a Lagrange multiplier obtained from an unconstrained minimization problem, and lies inside the constraint box when the problem is consistent. To second order, the method coincides with Tikhonov regularization, with the regularization parameter determined by the widths of the boxes, and it is a convergent regularization method under a suitable parameter choice. Since $A$ need not be diagonalized, the method applies unchanged to non-periodic boundaries, space-variant blur and incomplete data. Comparisons with five classical methods show that it is most effective when many components lie at the bounds, for band-limited and incomplete data, and for bounded noise.

---


### 329. [Physics-Informed Transformer for Cross-Turbine Wind Power Forecasting: Enhancing Generalisability through Embedded Physical Constraints](https://arxiv.org/abs/2612.21183)

**<font color=#1a73e8>作者：</font>** Mohammad Abdul Baseer, James Mandy, Prashant Kumar 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurately forecasting wind power remains challenging, particularly for models that do not incorporate physical constraints. This study introduces a Physics-Informed Transformer Neural Network for Wind (PIT-Wind) that embeds the fundamental wind power equation into a Deep Learning (DL) framework through a data-driven power coefficient (Cp) in the loss function. Physical consistency is evaluated using the ideal gas relationship between pressure and temperature to assess whether predicted power, wind speed and air density align with expected physical behaviour. To assess generalisability, the model is trained on one turbine and tested on an independent turbine. PIT-Wind outperforms a standard Transformer, achieving an average Mean Absolute Error (MAE) of 283.396, Mean Square Error (MSE) of 159435, Root Mean Square Error (RMSE) of 395.482, Pearson R of 0.718, Fac2 of 0.530 and R-squared (R2) of 0.472 across a 6-hour prediction horizon. Statistical tests (Kruskal-Wallis, p = 7.182e-17; Wilcoxon, p-value below 0.001) confirm significant performance differences. Interpretability analysis using SHapley Additive exPlanations (SHAP) identifies wind speed, rotor speed and ambient temperature as the dominant predictors, consistent with physical principles. The Shapiro-Wilk test indicates non-normal residual distributions for both models, highlighting the complexity of multi-step forecasting. Computational efficiency and uncertainty quantification using 95% confidence and prediction intervals (CIs and PIs) further support model trustworthiness and robustness. The proposed PIT-Wind delivers more accurate, interpretable and physically consistent wind power forecasts for reliable grid integration.

---


### 330. [The UDV Card Deck: A Collaborative Design Framework to Facilitate Urban Visualization Conversations](https://arxiv.org/abs/2612.21189)

**<font color=#1a73e8>作者：</font>** Damla Çay, Till Nagel, Sebastian Meier  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> This article presents the urban data visualization (UDV) card deck, a tool designed to facilitate reflective discussions and inform the collaborative design process of urban data visualization. The UDV card deck was developed to bridge the gap between theoretical knowledge and practice in workshop settings, fostering inclusive and reflective approaches to visualization design. Drawing from urban visualization design literature and the results from a series of expert workshops, these cards summarize key considerations when designing urban data visualizations. The card deck guides different activities in an engaging, collaborative, and structured format, promoting inclusion of diverse urban actors. We introduce the card deck and its goals, demonstrate its use in four case studies, and discuss our findings. Feedback from workshop participants indicates that the urban data visualization card deck can serve as a supportive and reflective tool for urban data visualization researchers, designers, and practitioners.

---


### 331. [SurgForecast: Motion-Aware Adaptation of Video Priors for 3D Surgical Instrument Forecasting](https://arxiv.org/abs/2612.21190)

**<font color=#1a73e8>作者：</font>** Adway Kanhere, S. Swaroop Vedula, Shameema Sikder 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Surgical decision-making is a process in which surgeons make several judgments driven by their intended objectives for a specific patient during surgery. Such judgments involve predicting which action follows and where each instrument will move. Existing surgical anticipation methods primarily predict future action categories or instrument motion in the image plane, rather than explicit 3D point trajectories. In this work, we explore predicting future 3D instrument motion directly from monocular surgical videos using motion forecasting and dense point maps. Our key insight is that video generation models already provide strong geometric priors for learning how objects move during interactions but are not trained for surgical data. To this end, we introduce SurgForesightTrack, a collection of dense 3D point tracks and scene geometry curated from approximately 300 hours of laparoscopic and cataract surgery videos. We then present \method, a motion-aware adaptation of a pretrained 3D motion forecaster that leverages geometric and motion priors learned from general-domain videos. \method formulates forecasting relative to the last observed instrument position and introduces displacement-dependent supervision to address the tendency of conventional regression objectives to underestimate motion. On motion-rich windows, \method achieves the lowest reported 3D trajectory errors on MultiBypass140 and Cataract-1K. On two unseen datasets, HeiChole and CATARACTS, it reduces 2D average displacement error over LoRA-adapted MotionForesight by $3.1\%$ and $17.4\%$, respectively, without further adaptation. Our ablations show that motion-aware supervision improves motion recovery without increasing endpoint error. Our code and model will be made available at this https URL

---


### 332. [Distilling Small Query Planners for Catalog Search: What Should the Training Data Contain?](https://arxiv.org/abs/2612.21192)

**<font color=#1a73e8>作者：</font>** Tamas Madl, Stephanie Gross, Brigitte Krenn  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Catalog search needs natural-language requests translated into executable queries in a proprietary query language, and operators often prefer a small planner they can host themselves. We distill teacher queries into 9B and 27B planners for a commercial accommodation catalog and test the frozen training recipes on a sealed test set of 400 new requests with source-backed labels. Distillation raises exact result-set accuracy by 9.4 percentage points (95\,\% CI $[6.0, 12.8]$) at 9B and 6.1 $[3.6, 8.7]$ at 27B, and per-request F1 by 13.2 and 9.3 points. The improvement at 9B remains significant after adjusting for multiple comparisons in a pre-registered test, is consistent across three training seeds and holds after an expert-adjudicated label audit. The 27B student is within half a point of a frontier API model, and the 9B student needs 3.75$\times$ fewer GPU-seconds per request than the 27B student; a ternary 27B student matches the 16-bit one with 6.9\,GiB of weights. We then ask what the training data should contain and how distillation combines with deterministic rewrite rules. Training queries that spell out catalog-specific alternatives do not help by themselves: the student copies, for example, the expanded location alternatives but omits the conditions that restrict them. Deleting them before the rewrite rules recovers most of its losses and makes it the most accurate 27B student. Adding the alternatives with deterministic rules at serving time instead complements distillation, widening the lead of the 9B student over its base by a further 4.6 points $[2.1, 7.2]$.

---


### 333. [GenMarketBench: A Leakage-Safe Benchmark for Evaluating Generative Market Models under Unseen Crises](https://arxiv.org/abs/2612.21195)

**<font color=#1a73e8>作者：</font>** Shin-Sheng Chiou, Kei Hin Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Two market generators can have similar errors on their median forecasts yet assign very different probabilities to a crash. We introduce GenMarketBench, a benchmark that evaluates conditional return paths under a common calendar split. It measures interval coverage, path quality, stylized facts, and crisis recovery on 3,015 US equities over 2000-2026, with train-only scaling. The 2008 crisis is masked during training, while 2020 and 2022 are forward tests. Equity-trained checkpoints transfer to ETFs and cryptocurrencies. A separate stress test refits models on 2,007 stocks drawn from a 25,306-stock CRSP universe that includes delisted firms. Across five models, mean absolute error differs by at most 1.4% (0.13% among diffusions), yet absolute 80% coverage error ranges from 1.7 to 80.0 percentage points. At full equity scale, pooled excess kurtosis approaches $1.8 \times 10^{5}$ across models, while empirical 80% coverage still distinguishes Student-t from Gaussian forward noise (0.747 vs. 0.722). In the CRSP bankruptcy-labeled group, their 1% terminal value-at-risk breach rates are 4.14% and 5.06%, respectively. Both exceed the nominal rate.

---


### 334. [ChemRxnKG: Semantic Data Management for Historical and Sparse Chemical Reaction Data](https://arxiv.org/abs/2612.21202)

**<font color=#1a73e8>作者：</font>** Quynh D. Tran, Holly L. Schreiber, Meredith A. Francis 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Open-source chemical reaction data for predicting yield, synthesis pathways, and potential precursors is sparse, imbalanced, and heterogeneous, making replication of results more difficult and creating challenges to using data in artificial intelligence and machine learning (AI/ML) applications. There is a critical need to build linked data for chemical reactions with complete context at scale. A semantic data management (SDM) framework using ontologies, knowledge graphs, the Resource Description Framework (RDF), and OWL 2 Web Ontology Language was developed to generate RDF linked data as JSON-LDs for chemical reactions. The mds:ChemRxn ontology, a subdomain ontology developed within the Materials Data Science Ontology (MDS-Onto) framework, was built as a semantic model to describe chemical reaction processes and the relevant inputs, outputs, and analyses at the macroscopic level. A chemical reaction knowledge graph (ChemRxnKG) containing historical chemical reaction data represented as graph data obtained from The Open Reaction Database (ORD) was mapped to terms in mds:ChemRxn ontology and transformed into RDF triple statements constructed for efficient learning and reasoning. The ChemRxnKG is a knowledge representation of chemical reactions with enrich metadata and context for organizing and understanding reaction data and results. The ChemRxnKG contains chemical reaction linked data that can be queried using the SPARQL query language to extract desired reactions for downstream AI/ML graph learning tasks. rxn-rdf-converter, an open-source Python package, was developed to re-structure and transform chemical reactions from the Open Reaction Database (ORD) Protobuf schema into RDF triples. A case study using linked reaction data from ChemRxnKG with a graph neural network to predict reaction yield is presented.

---


### 335. [Examining Temporality in Self-Regulated Writing Relative to Learners' Own Pace](https://arxiv.org/abs/2612.21212)

**<font color=#1a73e8>作者：</font>** Conrad Borchers, Onur Ramazan, Tongguang Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Passage-of-time measures in learning analytics typically summarize how long learners engage in an activity. Such measures collapse within-session temporal variation, leaving unclear whether periods of unusually fast or slow activity are isolated or persist across an unfolding writing process. To address this limitation, we proposed writer-relative pace, a learner-relative representation of passage of time based on episode duration relative to the learner's typical pace. We examined 3,360 writing episodes from 407 learners, identified from trace data using writing-process labels grounded in self-regulated learning theory. Log episode duration was standardized within learner, and observed episode sequences were compared with within-session random-order benchmarks. We then tested whether similar pace tended to persist across nearby episodes after accounting for ordered writing-process patterns and session position. Adjacent episodes and episodes two positions apart were significantly closer in writer-relative pace than expected under random ordering (8.3% and 6.6%, respectively). Both effects remained significant after adjustment, with weaker evidence at longer lags. These findings extend passage-of-time analytics from accumulated duration toward short-term variation in individual writing pace. The short temporal horizon also suggests that adaptive systems should consider recent deviations in a learner's pace together with process and performance evidence, beyond total time-on-task or one slow episode.

---


### 336. [Same-Meaning Marker Redraws and Image Transformations in Mammography Classifiers: An Exploratory Paired Audit on CBIS-DDSM](https://arxiv.org/abs/2612.21220)

**<font color=#1a73e8>作者：</font>** Md Mehedi Hasan, Nayeem Hasan, Khondker Fariha Hossain  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Mammography classifiers receive the whole image, including burned-in laterality and view markers, yet a score change after editing a marker cannot be attributed without a control for the edit itself. We report two exploratory audits on CBIS-DDSM. In a held-out marker audit, a frozen scratch-trained ResNet-18 (Scratch) scored original images, same-meaning marker redraws, and background (off-tissue) sham edits matched in aggregate pixel change. Only 78 of 349 test participants were eligible (56 non-malignant, 22 malignant), below the planned 171. The implementation-defined signed redraw-minus-sham mean was $+0.73$ percentage points (pp) of predicted malignancy probability (95\% bootstrap CI $-0.32$ to $+1.90$). In a post hoc analysis, the redraw moved scores from the original by 2.626\pp\ more than the sham did (95\% CI 1.816 to 3.582). In a separate, reused validation cohort ($N=244$), Scratch and a SimSiam-pretrained, fine-tuned ResNet-18 (SimSiam-FT) scored original, CLAHE, padded-canvas $0^\circ$, and $\pm5^\circ$ images. Padding and resizing alone moved scores by 14.24\pp\ (Scratch) and 17.54\pp\ (SimSiam-FT). Against original images, Scratch AUROC changed by $-0.093$ at $-5^\circ$ (95\% CI $-0.156$ to $-0.028$) and $-0.089$ at $+5^\circ$ ($-0.147$ to $-0.029$); against padded $0^\circ$, every rotation interval included zero. Between-checkpoint AUROC intervals for CLAHE and both rotations included zero. The results describe these edits, checkpoints, and references; they do not establish a marker-specific effect, robustness, or clinical utility.

---


### 337. [VP-PINNs: Variable-Projection Physics-Informed Neural Networks for Inverse Problems](https://arxiv.org/abs/2612.21223)

**<font color=#1a73e8>作者：</font>** Jaeseung Kim, Dongyeon Lee, Hwijae Son  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physics-informed neural networks (PINNs) typically solve PDE inverse problems by jointly optimizing neural representations of the solution and an unknown physical quantity. This coupling allows errors in the two variables to compensate for one another, so a small training loss need not imply accurate inverse recovery. We propose VP-PINNs, a variable-projection framework that represents the target function in a fixed basis and computes its coefficients at each iteration through an exact regularized least-squares or nonnegative least-squares solve. The linear inverse variables are thereby eliminated, leaving only the state-network parameters in the nonlinear optimization. Across four inverse PDE benchmarks, VP-PINNs achieve the lowest target-function errors and the best alignment between low training loss and accurate recovery. The full paper, including the appendix, and code are available at this https URL

---


### 338. [Bayesian Optimisation: Which Constraints Matter?](https://arxiv.org/abs/2612.21232)

**<font color=#1a73e8>作者：</font>** Juan Ungredda, Xietao Wang Lin, Max Butler 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Bayesian optimisation has proven to be a powerful approach for expensive global black-box optimisation problems. Various approaches exist that can also handle black-box constraints. While most such algorithms assume that the objective and all constraints are evaluated jointly, in many real-world problems constraints can be evaluated independently, differ substantially in cost, and may not all be active at the optimum. We address this setting by introducing decoupled constrained Knowledge Gradient (dcKG), a principled acquisition framework that extends the constrained Knowledge Gradient to the expected information gain of evaluating individual constraints or the objective. Empirical evaluations on a range of analytical benchmarks and practical problems from engineering and machine learning domains demonstrate that our approach outperforms or is competitive with existing coupled as well as decoupled baselines, particularly in problems with redundant constraints or heterogeneous evaluation costs.

---


### 339. [A Bayesian-Neural Small Area Estimation Framework for Food Crisis Forecasting with High-Frequency Household Surveys](https://arxiv.org/abs/2612.21233)

**<font color=#1a73e8>作者：</font>** William Ogallo, Kevin Mo, Duccio Piovani 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> High-frequency household phone surveys promise timely early warning of food crises, but at the district (Admin-2) level they are sparse and unrepresentative. With the World Food Programme (WFP), we forecast Admin-2 crisis prevalence three months ahead with a Beta-Binomial likelihood and flag deteriorations whose projected change exceeds an operational threshold. We propose BYM-N, a Bayesian-neural model combining BYM2 spatial priors, a domain-informed neural encoder, a small-area anchor that borrows surveyed neighbors' current crisis levels, and a crisis-weighted under-prediction penalty. Across 957 Admin-2 locations in Cameroon, Nigeria, and Yemen, BYM-N achieves the highest median-trigger F1 (43.3%) and a lower missed population than any non-BYM comparator. Relative to a historical baseline, it misses about 9.3M fewer food-insecure people per average holdout month (95% CI 8.3-10.5M, a retrospective proxy rather than people reached), at the cost of more alerts and over-prediction. BayesNF matches it on average precision. BYM-N's accuracy holds for districts withheld from model fitting, and sharing neighbors' current levels, unlike static spatial effects, improves risk ranking. BYM-N is being developed for prospective integration into WFP's early warning systems.

---


### 340. [SensitiveSplat: Feed-Forward Controllable 3D Gaussian Splatting via Rendering Sensitivity and Self Distillation](https://arxiv.org/abs/2612.21270)

**<font color=#1a73e8>作者：</font>** Badrinath Singhal, Srihari K G, Ankit Dhiman 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 3D Gaussian reconstruction has shown remarkable success by enabling rapid scene reconstruction through the direct prediction of fixed number of Gaussian primitives. Yet the resulting representations scale with the number of input views rather than the underlying scene complexity, producing redundant Gaussians in dense-view settings and unnecessarily increasing memory, storage, and rendering costs. Existing approaches mitigate this through post hoc pruning, but require costly per-scene optimization or rely on heuristic importance measures that fail to capture each Gaussian's true contribution to rendering. We introduce SensitiveSplat, a controllable feed-forward 3D Gaussian framework that enables continuous adjustment of the primitive budget without per-scene optimization. Our key contribution is a Rendering Sensitivity Score (RSS), a rendering-aware importance measure that identifies low-contributing Gaussians for principled pruning, while a self-distillation strategy preserves geometric and visual fidelity in the compact representation. Across multiple datasets and pruning levels, SensitiveSplat achieves state-of-the-art reconstruction quality, outperforming prior methods by up to 3 dB PSNR while delivering a 2.4 times rendering speedup. Moreover, RSS serves as a general-purpose ranking signal that improves existing feed-forward backbones without retraining.

---


### 341. [Trust-Aware Recommenders in Multi-Armed Bandits](https://arxiv.org/abs/2612.21285)

**<font color=#1a73e8>作者：</font>** Lee Cohen, Connie Hong, Sigal Oren  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many settings involve repeated interaction between a human and an AI agent, in which the AI recommends actions and the human decides whether to follow them. Prior work has studied how the AI should adapt its recommendations to the human's learning process. We focus on another central component of this interaction: trust. We introduce a multi-armed bandit model in which a human follows recommendations with a probability determined by their trust, which evolves according to the outcomes of past recommendations. We show that trust-blind versions of UCB, MOSS, and Thompson Sampling recommenders can cause trust to collapse with positive probability, leading to linear regret. We then introduce a trust-aware policy that temporarily aligns with the human's preferred action when trust is low. We derive a general regret upper bound in terms of the behavior of the base recommender and show that, for UCB, MOSS, and Thompson Sampling, the trust-aware policy retains the standard dependence on the time horizon.

---


### 342. [CC-GS: Low-Memory 3D Gaussian Splatting Training via CPU-GPU Block-Wise Context Compositing](https://arxiv.org/abs/2612.21286)

**<font color=#1a73e8>作者：</font>** Jian Xu, Siyi Wu, Yi Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training a single 3D Gaussian Splatting (3DGS) scene routinely requires tens of gigabytes of GPU memory, exceeding the budgets of many laptops and edge devices. Existing low-memory approaches mainly rely on block-wise training or frustum-culling-based host offloading. Because 3DGS renders each image through depth-ordered alpha compositing over all visible Gaussians, training spatial blocks independently sacrifices full-image loss supervision. Host offloading preserves this supervision by jointly rendering the visible Gaussians, but GPU memory usage still scales with the size of the visible set and can exceed the available memory for dense scenes or wide-coverage views. We propose CC-GS, a low-memory block-wise 3DGS training framework based on CPU-GPU block-wise context compositing, featuring three key designs. First, CC-GS partitions Gaussians into capacity-bounded blocks and represents non-optimized visible blocks with cached per-pixel color and residual transmittance. Depth is used only for ordering. This enables full-image loss supervision while processing one block at a time. Second, CC-GS processes each training view in two passes. A lightweight pass caches the compositing context, and a differentiable pass updates individual blocks. Third, CC-GS overlaps block gathering, host-device transfers, rendering, backpropagation, gradient offloading, and CPU-side updates through an asynchronous CPU-GPU pipeline. Experiments on standard 3DGS benchmarks show that CC-GS keeps the measured peak GPU memory below 2 GB for all evaluated scenes while matching the rendering quality of standard 3DGS. Compared with standard 3DGS, CC-GS incurs at most a $1.54\times$ dataset-level training slowdown.

---


### 343. [Looped Transformers Share One Feature Space and Repair Removed Features](https://arxiv.org/abs/2612.21288)

**<font color=#1a73e8>作者：</font>** Anqi Li, Zhixuan Ge, Jiarong Qian 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped transformers run the same block of layers several times, and pretrained looped models now exist for text (Ouro) and proteins (recAMPLIFY). Sparse autoencoders (SAEs), which split activations into interpretable features, are usually trained separately for each layer and tested by removing a feature at one layer. In a looped model the same layers run at every iteration, which raises two questions: do the iterations need separate SAEs, and does a removed feature stay removed? Comparing Ouro-1.4B and recAMPLIFY-1m with comparable non-looped transformers, we find that the answer to both is no. First, all iterations share one feature space, so a single SAE covers them all, unlike the layers of a non-looped transformer. Second, the next iteration largely writes a removed feature back. Only 23% of what a concept removal takes away is still missing after it in Ouro and 14% in recAMPLIFY, against 83% and 98% in the non-looped models. This loop repair is done by the MLPs of the looped block, since most of a removal stays missing when their outputs are held at unperturbed values. Because of this repair, removing a feature at all four iterations hurts predictions 3.4 times (Ouro) and 4.2 times (recAMPLIFY) as much as the four single removals add up to. Practically, detectors built from a few features of the protein model anticipate 1,138 Swiss-Prot annotations added since 2020, and copying annotations from related proteins misses 80% of them. A looped model is thus best read with one SAE for all iterations and feature removals at every iteration.

---


### 344. [Contrastive Representation Learning and Semantic State Substitution for Improved Out-of-Sample Performance and Explainability in Portfolio Reinforcement Learning](https://arxiv.org/abs/2612.21306)

**<font color=#1a73e8>作者：</font>** Jun-Hyeok Ha, Dongil Kim, Bogeon Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning policies are optimized from finite experience, making reliable and consistent inference difficult in poorly covered states. We propose a novel inference framework combining contrastive representation learning with semantic state substitution and evaluate it on portfolio allocation. We introduce an inference-oriented representation learning framework that jointly aligns semantic similarity, latent-space geometry, and the reuse of training experience. We introduce a dual encoder for macroeconomic states and macroeconomically conditioned asset states. CORT-based contrastive learning brings semantically similar states closer and separates dissimilar states. At inference, the same similarity functions select eligible training states as substitute inputs, enabling stable reuse without policy retraining. In portfolio allocation experiments over 2020-2026 with 12 policy seeds, our framework improves cumulative return by 36.26%, Sharpe by 21.15%, and Sortino by 21.90%, and reduces maximum drawdown (MDD) by 7.72% relative to Soft Actor-Critic with contrastively trained encoders alone. The interaction between contrastive learning and retrieval is significant for Sharpe, Sortino, and MDD after multiple-testing correction. Contrastive learning reduces mean normalized input distance by 15.17% and mean endpoint action total variation (TV) by 6.14%. At an asset similarity floor of 0.85, replacing only economic representations reduces cross-seed action TV by 42.0% on substitution days with fixed holdings. An additional evaluation over 2025-2026 shows improved mean performance and reduced cross-seed performance dispersion. Our method also provides reference-grounded explanations via the retrieved training states, selection criteria, and resulting action changes, highlighting the value of representations designed for stable, interpretable experience reuse at inference.

---


### 345. [Macro, a virtual cell model for predicting perturbation responses across cellular contexts](https://arxiv.org/abs/2612.21315)

**<font color=#1a73e8>作者：</font>** Youcheng Li, Zijie Liu, Guandu Wu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A gene knockdown can leave a recognizable transcriptional signature across cell lines even when different downstream genes respond. Predicting which of these changes will persist in a new cellular context is a central challenge for virtual cells. We developed Macro, a virtual cell model that combines measured responses to the same perturbation in other cell lines with gene-level predictions informed by the recipient cell line's basal expression profile. A separate step calibrates response magnitude. We evaluated Macro using seven screens comprising approximately 10.68 million cells across six human cell lines. On 1,357 Jurkat targets, the gap in perturbation discrimination between models trained on HCT116 alone and on five cell lines narrowed by 93% when both had access to the same prior measurements. Across 310 knockdowns in Jurkat and K562, 47,681 target-readout gene pairs reached the effect threshold in at least one line. Of these, 86.4% reached it in only one line, whereas 0.26% reached it in both lines with opposite signs. Across four equally weighted held-out cell lines, Macro ranked first among nine methods in direction fidelity, significant-gene reach and normalized mean absolute error. On 121 HepG2 targets, multi-source Macro achieved higher direction fidelity than direct transfer from K562 (0.6163 versus 0.3884) but lower perturbation discrimination. In a separate comparison with the measured response fixed for each target, amplitude calibration improved the composite score. Adding the learned prediction under matched calibration yielded no clear additional gain. Distinguishing perturbation identity from downstream effects may help prioritize which responses to verify in disease-relevant cells when evaluating therapeutic targets.

---


### 346. [Quadratic lower bounds for recursive teaching, no-clash teaching and stable sample compression](https://arxiv.org/abs/2612.21318)

**<font color=#1a73e8>作者：</font>** Fabricio Benevides, Arthur da Cunha, Allen Ibiapina 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> For every sufficiently large integer $d$ we construct a finite binary concept class of VC dimension $d$ in which every concept has the same teaching dimension $r$, where $c\,d^2 \le r \le C\,d^2$ for absolute constants $c, C > 0$, and whose recursive and no-clash teaching dimensions are also equal to $r$. This gives a negative answer to the question of Simon and Zilles on the linearity of recursive teaching dimension in the VC dimension, and to the question of Kirkpatrick, Simon and Zilles whether the no-clash teaching dimension is bounded by the VC dimension. Together with the quadratic upper bound of Hu, Wu, Li and Wang, it determines the largest possible minimum, recursive and no-clash teaching dimensions at VC dimension $d$ up to a constant factor. Every stable labeled sample compression scheme for the class has size at least $r$, even with improper reconstruction and side information, while the smallest unlabeled sample compression scheme for the class has size exactly $d$. This preliminary version states the results without proofs. The main theorem and its quantitative refinement have been formalized and checked in Lean 4, and the formal proofs are publicly available. A human-readable exposition of the proofs is in preparation.

---


### 347. [From Pixels to Structure: Compact State-Space Memory for Video World Models](https://arxiv.org/abs/2612.21326)

**<font color=#1a73e8>作者：</font>** Qinwei Ma, Meiqi Gu, Jingzhe Shi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video world models predicting agent views should have effective memory of the space. Past image views offer abundant visual evidence for the world but each capturing only a partial view, requiring the world model to extract the underlying shared environment: its layout, appearance, and geometry: these are naturally compacted. However, existing DiT-based world models might be limited by transformer algorithm capacity, with no prior designed for such compact nature. A question comes: can these models be augmented with light and compressed representations that offer extracted and useful information about the environment? We introduce state-space memory to learn such an accumulated representation implicitly and use it to condition a diffusion world model alongside visual context. Context frames provide detailed visual evidence, while state-space memory learns to represent the underlying environment structure shared across views. We evaluate our approach across video world modeling settings and observe improved generation quality. These findings point toward video world models that learn to remember the shared world behind their observations, motivating memory representations grounded in the underlying structure of visual experience.

---


### 348. [Auditing Scanner Effects in Multimodal MRI-Based Cognitive Prediction in Parkinson's Disease](https://arxiv.org/abs/2612.21332)

**<font color=#1a73e8>作者：</font>** Jagan Mohan Reddy Dwarampudi, Karthik Reddy Mettu, Md Mostafijur Rahman 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We investigated whether structural MRI improves estimates of baseline cognitive performance beyond clinical measures in Parkinson's disease, where differences in acquisition and patient populations may confound predictive gains. Using data from 1,158 participants, we evaluated 210 non-cognitive clinical predictors, regional brain volumes, fractal dimensions, and representations from five pretrained MRI encoders. Clinical-only prediction achieved $R^2=0.090$. Adding MRI through late fusion yielded an uncertain gain ($\Delta R^2=0.012$, 95\% CI $[-0.003,0.028]$), whereas adding scanner indicators yielded a supported gain ($\Delta R^2=0.013$, 95\% CI $[0.006,0.020]$). On unseen scanner groups, late fusion underperformed clinical-only prediction ($\Delta R^2=-0.039$, 95\% CI $[-0.067,-0.013]$). MedGemma features identified scanner groups with 97.8\% balanced accuracy (chance, 16.7\%). After CovBat, MedicalNet retained 69.0\% nonlinear scanner predictability despite near-chance linear performance. Adversarial training reduced fused scanner predictability (56.6\% to 26.9\%) but increased imaging scanner predictability (63.1\% to 68.1\%). Adversarial training reduced $R^2$ from 0.089 to $-0.144$, with checkpoint-selection constraints alone numerically reproducing 77\% of this loss. Unlike checkpoint-selection constraints, adversarial training reduced prediction sensitivity to MRI removal (mean absolute prediction change: 0.141 to 0.058). Training-time masking yielded descriptive improvements under missing MRI representations. Our study provides a controlled evaluation framework for auditing incremental MRI utility, scanner predictability, and model reliance on MRI, highlighting the importance of acquisition-group holdout and matched checkpoint-selection protocols in multimodal learning.

---


### 349. ["What We See Are Just Data": Interpretive Misalignment in Compulsory, High-Stakes Continuous Sensing](https://arxiv.org/abs/2612.21335)

**<font color=#1a73e8>作者：</font>** Yibo Meng, Shuai Ma, Bingyi Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Continuous sensing systems increasingly mediate high-stakes institutional decisions, yet how the resulting digital traces are interpreted across differently positioned stakeholders remains underexamined. While ubiquitous computing research traditionally prioritizes sensor precision, real-world reliability equally depends on how human actors translate ambiguous traces into consequential judgments. This study presents a dual-sided socio-technical analysis of electronic monitoring (EM) in China's community corrections system. Drawing on 38 semi-structured interviews with 26 monitored individuals and 12 supervising officers engaging with shared monitoring infrastructures (e.g., GPS ankle monitors, smart wristbands, and mobile check-in apps), we uncover a structural divergence in meaning-making that we term interpretive misalignment. First, monitored individuals engage in backward reasoning--retroactively inferring opaque system rules from sanction outcomes and actively probing spatial, temporal, and device boundaries under uncertainty. Second, supervising officers reconstruct behavior from fragmented traces via contextual heuristics and invisible interpretive tolerance. Because officers' discretionary buffering remains uncommunicated through the interface, monitored individuals perceive the system as mechanically rigid, driving conservative over-compliance, strategic adaptation, disengagement, and evidentiary conflict. Synthesizing these dynamics, we propose a two-layer accuracy heuristic that couples sensing accuracy with interpretive accuracy, and outline design directions for interpretive legibility and bidirectional interpretability that support uncertainty-aware displays, contextual evidence translation, and accountable institutional review.

---


### 350. [Hypothesis Misalignment in ML Data-Use Auditing: When Statistical Guarantees Fail to Control False Accusations](https://arxiv.org/abs/2612.21343)

**<font color=#1a73e8>作者：</font>** Zonghao Huang, Shaheer Abbasi, Michael K. Reiter  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Detection results from data-use auditing methods can be used to support claims that a machine learning (ML) model was trained on particular data in copyright, licensing, and regulatory settings. Many existing methods formulate data-use detection as a statistical hypothesis test and report quantities such as $p$-values or $e$-values. These quantities provide statistical guarantees: for example, they can be thresholded to control the probability of incorrectly rejecting the tested null hypothesis. However, we show that such guarantees do not necessarily control the probability of falsely accusing an innocent model owner of having used a particular dataset in training. As a result, statistically significant detection results may create a false sense of evidentiary reliability. The root cause is a mismatch between the hypothesis tested by an auditing method and the underlying data-use hypothesis of interest. In particular, many methods test a surrogate hypothesis, such as the absence of certain model behavioral signals, rather than whether the audited data were actually used during training. We formalize this mismatch as hypothesis misalignment and derive an exact characterization of how hypothesis alignment governs the transfer of a statistical guarantee to a false-detection guarantee. We further show that hypothesis misalignment enables false-claim attacks, in which a statistically valid rejection of a surrogate null hypothesis is converted into a false inference of data use. Finally, we empirically demonstrate false-claim attacks against representative data-use auditing methods that lack hypothesis alignment.

---


> [!TIP]
> 当前位于：**301-350**（第 7/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-595](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
