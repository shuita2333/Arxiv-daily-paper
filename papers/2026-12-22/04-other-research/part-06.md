# 📦 其他研究 | 2026年12月22日

> 本类共 **288** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**251-288**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-288**

---

### 251. [SAE-Locked LoRA: Edit-Specific Sparse-Feature Gradient Routing for Low-Interference Knowledge Editing](https://arxiv.org/abs/2612.31107)

**<font color=#1a73e8>作者：</font>** Rifat Rafiuddin, Faria Zarin Subah  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Knowledge edits should change a requested behavior without perturbing unrelated behavior, yet a low-rank adapter can alter broad internal directions despite updating few parameters. We introduce SAE-Locked LoRA, which uses a frozen sparse autoencoder as an edit-specific coordinate system for LoRA optimization. Normalized edit-loss gradients select the smallest bounded latent set covering a target attribution mass; only the edit gradient is routed through this fixed set, while preservation gradients use a separate unmasked pass. On CounterFact, the method retains comparable success to vanilla LoRA (99.6 versus 99.8), improves locality (89.5 versus 63.7), and reduces KL drift (0.16 versus 0.65). Under an objective-matched comparison it gains 7.5 locality points over PCA (95% CI [6.7, 8.3]). It reaches 49.8 exact match and 28.5 micro correct_flip on matched ReCoE and retains 91.8% success after 100 sequential edits, versus 18.2% for MEMIT and 8.4% for vanilla LoRA. Cross-backbone and bypass-path tests support the routing mechanism while delimiting its architectural scope.

---


### 252. [Learning EEG Structure in Its Native Coordinates: Operator-Preconditioned Multi-View Pretraining](https://arxiv.org/abs/2612.31108)

**<font color=#1a73e8>作者：</font>** Honglin Li, Ang Li, Haifeng Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> EEG foundation models aim to learn general-purpose latent representations from raw recordings, yet different physiological structures are not equally easy to discover in a single signal space. We study feature-space mismatch: under finite data, model capacity, optimization, and readout budgets, a task-relevant structure may be present in the EEG signal, yet pretraining struggles to learn latent features in a mismatched feature space. Although a deterministic change of feature space adds no information, it can make target structures more accessible to a finite learner. Motivated by this principle, we propose operator preconditioning: a fixed operator first maps raw EEG into an observation space guided by prior knowledge, and self-supervised pretraining then learns latent features in that space. Without any learning, our parameter-free operators already perform better than most released pretrained models, underscoring the role of the feature space prior to representation learning. We instantiate this principle as OpView, a modular multi-view EEG foundation model comprising independently pretrained waveform, spectral, cross-spectral, spatial-topographic, and dynamical views whose operators can be extended or replaced to match the invariances of different task families. By separating the contributions of the operator, the architecture, and learning for every view, we show that most of the performance comes from the operator-defined feature spaces, and OpView achieves strong results across multiple EEG paradigms. For EEG foundation models, the feature space is a design choice in its own right, and new operators can direct pretraining toward further structures that decoders use.

---


### 253. [Pólya Grammars](https://arxiv.org/abs/2612.31121)

**<font color=#1a73e8>作者：</font>** Léon Bottou, Yann Viegas  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A Pólya grammar is a stochastic process that generates strings in the language of a given context-free grammar (CFG) and can predict the output of any consistent probabilistic context-free grammar (PCFG). This construction is motivated by a desire to understand under which circumstances a learning system can recover compositional structures without supervision.
This paper defines Pólya grammars and proves that they halt with probability one, that is, the probabilities of their finite outputs sum to one. The proof is technically complex because the self-reinforcing dynamics of the process can drive it into the critical regime or arbitrarily close to the singular regime. Further uses of Pólya grammars will be discussed at length in a forthcoming paper.

---


### 254. [External Knowledge Augmented Anomaly Detection](https://arxiv.org/abs/2612.31122)

**<font color=#1a73e8>作者：</font>** Ryan Berry, Haiping Xu, Donghui Yan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Anomaly detection is an important problem in pattern classification and data mining. It is often an essential part of many business operations and mission-critical tasks. As the data scales in size and complexity, it is becoming increasingly challenging. Instead of attempting to learn about the underlying data distribution, we tackle the problem by examining the locality of data points. Our random projection forests based approach can efficiently learn about the local neighborhood of data points for anomaly detection. One aspect often missing in the literature is the use of external knowledge to help anomaly detection. For a long running system, those historically detected anomaly instances often become an important source of knowledge. Also it is possible to stitch additional features from external data or to generate additional features that reflect our meta knowledge in terms of probability ranges. Such different forms of knowledge leads to additional information that we can leverage to construct anomaly detection algorithms. Experiments show that these additional information substantially improves anomaly detection.

---


### 255. [A scalable architecture for learning economic world models](https://arxiv.org/abs/2612.31123)

**<font color=#1a73e8>作者：</font>** Arnau Quera-Bofarull, Sebastian Towers, Sophia Davies 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The economy is an evolving self-organized complex adaptive system for which improvements in prediction and control would enable better public policy, business, and financial decisions. Despite this, the accuracy of macroeconomic forecasts has hardly improved in the last fifty years. While the AI revolution has led to breakthroughs in many other domains, this has not yet happened in economics. This paper discusses the challenges in applying machine learning and inference to economic phenomena and then proposes a methodology for constructing economic world models that can potentially make learning and model development scalable with computation. Our architecture has five elements: (1) an ontology expressing prior knowledge in a shared language for economic entities and interactions; (2) a perception layer connecting the ontology to real-world measurements; (3) a mechanism library with building blocks such as market clearing algorithms and behavioral models; (4) simulators constructed by composing elements in the library; (5) inference engines trained on simulations to infer hidden states and predict outcomes under alternative decisions. It also has three functional feedback loops: a control loop, a learning loop to improve models within a given family, and a meta-learning loop to guide and evaluate computational search over structural model revisions. Together, these elements couple learning from simulated economies with an evidence-grounded search for better models. We discuss our progress in applying this architecture to electricity markets and sketch how this approach could create a comprehensive model of the global economy.

---


### 256. [When Privacy Notices Matter: Investigating the Impact of Timing and Frequency on the Salience of iOS App Privacy Notices](https://arxiv.org/abs/2612.31129)

**<font color=#1a73e8>作者：</font>** Jialiang Yan, Guher Gorgun, Kyle Tilbury 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> In recent years, the mobile app privacy landscape has evolved, with companies, specifically Apple and Google, including privacy nutrition labels in their app stores. However, one critical factor that influences the efficacy of privacy notices, the timing of their display, remains underexplored in this new context. Because privacy labels are now always shown in the app store, any additional notice also increases how often users see it. Timing can therefore no longer be studied separately from frequency. Hence, we advance the understanding of timing and frequency in regards to privacy labels by conducting a between-subjects online simulation study (N = 283) with iPhone users in the United States. We used a high-fidelity animated and interactive web app that renders the full iOS app installation-to-usage journey. Participants first experienced one of nine timing conditions in our web app and then were asked to recall the information provided in the privacy notices they were shown. Based on our results, app stores and developers should provide privacy nutrition labels in the app before users engage with the app's primary functionality, as this timing was the most promising among the timings we tested. Further, our qualitative analysis indicates that privacy notices should be shown more than once but no more than twice, since a single display instance is easily missed or ignored, while more than two instances can annoy and frustrate users. By contributing to the current body of work on improving privacy nutrition labels, our findings help app stores and developers design more salient privacy notices.

---


### 257. [CLASP: Elastic Shape Clustering of Closed Curves](https://arxiv.org/abs/2612.31135)

**<font color=#1a73e8>作者：</font>** Samuel V. Singh  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce CLASP, a novel unified framework for cluster analysis of closed curves, functional data that trace a loop and return to their starting point, arising in applications such as vectorcardiography, cardiac imaging, and spirometry. Our framework features an ambient Gauss-Newton retraction onto the closure manifold, whose Gram matrix we show to be uniformly well conditioned; an FFT-based seed search whose candidate set provably contains the optimal starting point whenever its width bounds the elastic gain, at a fraction of the cost of exhaustive search; and a provably invariant amplitude-phase decomposition that separates the geometry of a curve from its timing. Additionally, we incorporate a compositional clustering layer that combines nine standard feature channels and fuses them without labels through two complementary weighted consensus paths, arbitrated into a single partition using fixed default hyperparameters throughout. We establish the universal approximation property of closure-respecting decoders built on the retraction and the proximal smoothness of the closure manifold, and validate the effectiveness of our framework through extensive experiments on simulated designs, shape-outline benchmarks, and clinical closed-loop datasets.

---


### 258. [Designing JEPAs for Control: Spectral Geometry and Controllable Affine Dynamics](https://arxiv.org/abs/2612.31136)

**<font color=#1a73e8>作者：</font>** Avirup Das, Jaeyoung Lee, Samuel Kaski  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Joint-embedding predictive world models learn visual representations and latent dynamics without reconstructing observations, offering a compact space for planning and optimal control. However, their suitability for control depends on the geometry of the learned coordinates and the structure of the induced dynamics. We study these properties using a relation-Dirichlet objective to shape the geometry of the learned representation. For an analytical VICReg formulation with soft anti-collapse regularization, we derive an eigengap-dependent bound characterizing the stability of the relation-defined low-frequency spectral subspace under joint predictive training. We then establish how local coordinate conditioning and higher-order derivatives influence the curvature of the induced dynamics and the achievable affine approximation error. To address controllability in latent space, we characterize a class of affine dynamics with a Brunovský realization under an orthogonal change of basis, guaranteeing Kalman controllability while preserving latent distances and coordinate conditioning. Controlled geometric experiments and visual-control evaluations demonstrate how the choice of training relations and dynamics parametrization influences geometric fidelity, finite-horizon control authority, and closed-loop planning. These findings offer theoretical insights and empirical evidence toward developing geometry-aware world models for control from learned visual coordinates.

---


### 259. [Certified Taps: Private White-Box Monitoring for Agentic Supply Chains](https://arxiv.org/abs/2612.31144)

**<font color=#1a73e8>作者：</font>** Mark Chen, Andrés Fábrega, James Austgen 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Frontier machine learning (ML) labs today increasingly rely on white-box monitoring mechanisms for runtime safety interventions. Such mechanisms introspect into the internals of a model, allowing for more accurate and cost-effective safety decisions. However, modern agentic systems are assembled via complex software supply chains, that combine components from many different providers. Deploying white-box mechanisms across multi-provider agentic systems remains a challenge, as component providers might not offer honest, untampered access to them. As a result, unlike those of frontier labs, safety mechanisms for agentic supply chains are mostly black-box, i.e., oblivious to the internal state of components sourced from other parties. We introduce certified taps (CTs), a new class of white-box monitoring mechanisms that can be securely exposed by an agent or model provider to a downstream relying user to facilitate secure composition of agentic components. CTs carry evidence for relying users that: (1) the underlying CT monitoring mechanism has undergone a third-party evaluation in a protocol that cannot be subverted by a cheating agent provider, and (2) the agent and its CT are deployed without tampering or modification during runtime. Conversely, for agent providers, CTs ensure agent confidentiality, revealing no direct information about agent or model internals. We provide a simple, general-purpose framework for CT construction from any white-box monitoring mechanism. We prove the security of our framework in a cryptographic security model, and use trusted execution environments (TEEs) to experimentally demonstrate our framework's practicality.

---


### 260. [FlashTransducer: Memory-Efficient RNN-T with IO Awareness](https://arxiv.org/abs/2612.31146)

**<font color=#1a73e8>作者：</font>** Matthew Zhang, Conor Williams  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Transducer models are ubiquitous in streaming and low-latency automatic speech recognition (ASR), but are notoriously memory-hungry. Their joint network materialises hidden activations and vocabulary logits at every cell of the $T \times U$ alignment lattice, requiring $\mathcal{O}(BTU(V+H))$ memory, which reaches tens of gigabytes at typical scales. Several operations on these logits, such as the LogSumExp and the logit gradient, are also memory-bandwidth-bound. We introduce FlashTransducer, a family of exact, IO-aware fused kernels for the RNN-T joint network and logit normalisation, which exploit the fact that the loss's dynamic program consumes only three scalars per lattice cell. The deep-fused variant computes the joint network, LogSumExp and logit selection in a single kernel, reducing joint memory to $\mathcal{O}(BTU)$ at the cost of 33% more GEMM FLOPs from backward recomputation. The shallow-fused variant fuses only the memory-bound operations into the adjacent GEMMs, adding no FLOPs and negligible atomic traffic; its joint network and loss are up to 18% faster than NVIDIA Apex. Combined with memory-aware batch splitting, which decouples joint memory from batch size, shallow-fused matches full-batch Apex training throughput with 33-48% less memory.

---


### 261. [Beyond DeepLOB: Novel Deep Learning Architectures for Mid-Price Prediction of Limit Order Book](https://arxiv.org/abs/2612.31148)

**<font color=#1a73e8>作者：</font>** Sreraman Muralidharan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The prediction of short-term mid-price movements from the limit order book (LOB) data is a central problem in market microstructure. DeepLOB, a widely used reference architecture, processes LOB features through a shared convolutional pathway, without separate normalization of price and volume information, explicit conditioning on the instantaneous market state, or attention-based temporal aggregation. This paper investigates three novel architectures, each targeting one of these characteristics. Price volume separated LOB (PVSLOB) separates price, volume and derived features into independent streams with stream-specific normalization. Volatility gated LOB (VGLOB) conditions the learned representation on bid--ask spread and order book imbalance through feature-wise linear modulation. Sparse attention LOB (SAL) introduces sparse self-attention between the DeepLOB backbone and its recurrent layer. All models are evaluated on the FI-2010 dataset under a common protocol using seven training days, a three-day test set, prediction horizons of 10, 50 and 100 events, and three random seeds. We identify the models that perform the best across the three horizons. PVSLOB achieves the highest Macro-F1 of $92.41 \pm 0.12$ at the 100-event horizon, compared with $89.18 \pm 0.94$ for the baseline, while VGLOB achieves the largest improvement at the 10-event horizon.

---


### 262. [Hidden Transform Reuse as a Risk Factor for Multi-Exposure Face Template Linkage](https://arxiv.org/abs/2612.31185)

**<font color=#1a73e8>作者：</font>** Luigi Colluto, Manish Raj Moriche, Sani M. Abdullahi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cancelable face templates are typically evaluated one record at a time, but in practice, an attacker may gain access to multiple protected records belonging to the same person. This study investigates whether the reuse of hidden transforms across multiple records increases linkage risk when attackers are trained on paired examples drawn from the same transform pool, using identity-disjoint training and testing. We evaluate IoM-GRP and PolyProtect on the MOBIO and SCface datasets under a fixed evaluation setup, considering one to ten exposures across three key scenarios: fresh keys, a shared key, and recurring transform pools. Across 672 trained endpoints, all eight prespecified pool-of-four comparisons show significant increases in linkage performance as the number of exposures grows, whereas all 56 fresh-key endpoints remain consistent with chance-level performance. Additional experiments using independently generated transform pools on MOBIO and FEI, together with exploratory BioHash experiments on MOBIO, FEI, LFW, and SCface, further demonstrate that the effect varies across datasets and protection mechanisms. Notably, increasing the transform pool size does not consistently reduce linkage risk. Finally, we introduce a key-scope reuse bound as a data-free indicator that can help identify potential implementation weaknesses during security audits. The utility of fresh-key configurations and the extent of linkage risk in real-world deployments remain open questions.

---


### 263. [Paper2ALE: Synthesizing Verifiable Long-Horizon Agents' Last Exam-Style Tasks from Research Papers](https://arxiv.org/abs/2612.31191)

**<font color=#1a73e8>作者：</font>** Ruihua Luo, Yuan Guo, Jiaxuan Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agents' Last Exam (ALE) evaluates AI agents on realistic, expert-level workflows with verifiable outcomes, but its reliance on experts for task construction limits scalability. We propose Paper2ALE, an AI agent system that automatically generates verifiable, long-horizon scientific tasks from research papers, code, and data. Paper2ALE adopts a multi-step, multi-shot approach to reproduce experiments, using execution logs to diagnose failures and verified intermediate results to repair and retry failed steps. It then constructs task-specific verifiers that assess numerical accuracy and protocol compliance based on reproduction evidence. Across 24 workflows from nine papers in numerical methods and optimization, 18 Paper2ALE tasks pass expert review directly (compared with 13 for independent best-of-three synthesis), with four additional tasks passing after minor edits. With one rollout per task, the best of five frontier agent systems passes only 10 of the 22 tasks, revealing three key scientific failure modes, namely protocol violations, upstream error propagation, and inconsistencies between reasoning and execution.

---


### 264. [Contact Compensates for Occlusion: Adapting Pose Trackers with Contacts](https://arxiv.org/abs/2612.31204)

**<font color=#1a73e8>作者：</font>** Irmak Guzey, Blake Chang, Matthew Chang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 6D object pose trackers often fail during hand-object interaction because the hand occludes the object. Yet when the hand pose is known, contact provides a strong 3D cue about the object's pose. We present Contact CO., which fine-tunes FoundationPose to use this information for tracking under occlusion. We represent 3D contact points as an additional input channel aligned with the tracker's RGB-D crops and add a contact loss that aligns the predicted object surface with these points. We derive training contacts from hand and object geometry in existing motion-capture datasets, without collecting additional tactile data. On held-out motion-capture data, Contact CO. achieves 34.3% ADD<0.1d recall in heavily occluded windows, compared to 17.5% for a vision-only tracker fine-tuned on the same data and 3.5% for pretrained FoundationPose. Its performance remains comparable to the vision-only tracker under little occlusion, and the model generalizes to held-out objects and unseen datasets. Finally, we apply the same model to real tactile input in a dataset collected with Wuji gloves and a Meta Quest3 headset. We will open-source our code, and videos of our qualitative results are available at this https URL.

---


### 265. [Coverage Illusion: Measuring Android TLS Instrumentation Gaps](https://arxiv.org/abs/2612.31216)

**<font color=#1a73e8>作者：</font>** Abhinav Saxena, Joel Reardon  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> TLS encryption provides much-needed privacy and security for Internet traffic. However, it also renders transmitted data opaque to users and researchers, creating conditions in which privacy harms can occur undetected. On desktop browsers and iOS, platform-enforced constraints centralize TLS handling within a single inspectable TLS stack, enabling tractable traffic analysis. In contrast, Android permits apps to bundle arbitrary TLS libraries, making traffic instrumentation a persistent challenge. While previous research has established various TLS instrumentation techniques, their comparative effectiveness and completeness remain largely unevaluated.
We bridge this gap by critically examining three popular TLS instrumentation approaches and identifying their limitations. We further design and build Advaita, a novel eBPF-based TLS instrumentation framework that significantly outperforms existing approaches. Using Advaita, we uncover blind spots in existing approaches across popular apps known to circumvent analysis, including TikTok, Instagram, and Snapchat, as well as apps that rely extensively on third-party components. Advaita detects at least 35% more organizations receiving user traffic and 27% more organizations receiving personally identifiable information than the next-best approach. We also document widespread potential violations of Google Play's mandatory developer policies by organizations including ByteDance, Meta, and Google; 35 of these were detected exclusively by our approach and appear to violate platform rules for app removal. Our findings underscore that privacy audits relying on existing approaches underestimate the scope of data collection on Android, with direct implications for policy enforcement.

---


### 266. [jina-embeddings-v5.1-omni: Improving Embeddings Across Tasks and Modalities](https://arxiv.org/abs/2612.31221)

**<font color=#1a73e8>作者：</font>** Florian Hönicke, Saba Sturua, Quentin Herreros 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We introduce jina-embeddings-v5.1-omni-nano (0.95B parameters) and jina-embeddings-v5.1-omni-small (1.56B), two omni-modal embedding models for text, image, documents, video and audio. We evaluate both models on five benchmarks spanning text, image, audio, video and mixed modalities (MTEB Multilingual v2, MIEB, MAEB, MVEB and MMEB-V3). We extend jina-embeddings-v5-omni through staged continued training while mitigating forgetting of existing capabilities. Whereas v5-omni trains only modality projectors, we further train the projectors, introduce LoRA adapters into the vision and audio encoders, and adapt the text task LoRAs. Document-selective self-distillation preserves visual document retrieval, and supervised and label-anchored contrastive losses improve classification. We also expand the scale and diversity of the multimodal training data. Relative to v5-omni, the five-benchmark mean increases by 5.3 points on jina-embeddings-v5.1-omni-nano and 3.3 points on jina-embeddings-v5.1-omni-small, led by video (+12.0 and +8.4), while multilingual text and visual document retrieval performance are maintained. Merging the task adapters retains the exact model architecture of v5-omni, and the embeddings support Matryoshka truncation and low-bit quantization.

---


### 267. [Discovery of Adversarial Endgame Chess Positions](https://arxiv.org/abs/2612.31237)

**<font color=#1a73e8>作者：</font>** Jonathan Rosenthal, Ananth Shreekumar, Ruoyu Song 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Modern chess engines are widely treated as ground-truth oracles, yet in specific adversarial positions they choose moves that change the game-theoretic outcome. Because the state space is vast and errors are sparse, we study query-efficient discovery and analysis of such errors using endgame tablebases as a mathematical ground truth. Our core contribution is a data-driven characterization of the error landscape: adversarial positions are not uniformly distributed but instead form dense local clusters. For Stockfish, the probability of finding an adversarial position in the neighborhood of a known error is 13x to 46x the base rate. The effect is not an artifact of one engine, one search paradigm, or one game: it persists under Monte Carlo tree search and in other games (International Draughts and Xiangqi). Guided by this structure, we introduce Adversarial Search via Local Exploration (AS-LE), a hybrid sampling algorithm that combines global exploration with targeted local search. AS-LE discovers 1.65x to 4.1x as many unique adversarial positions as the strongest of the combinatorial search and learned baselines we adapt from other domains. Transferability separates shared errors from engine-specific ones: adversarial positions transfer readily between the engines Winter and Floyd, while the errors of the top-rated engine Stockfish are idiosyncratic. We further show that discovery does not require a tablebase, or any engine stronger than the one under audit: a proxy oracle built from the target engine's own per-move win/draw/loss labels, computed with a larger search budget, retains most true errors at usable precision. Finally, we close the loop from audit to repair: finetuning Winter's evaluation network on AS-LE's own discoveries leaves it measurably harder to attack, with AS-LE finding 16-26% fewer positions against the repaired engine at no measurable cost in playing strength.

---


### 268. [Learned wait predictions at battery swap stations: online updating helps riders while nightly retraining harms them](https://arxiv.org/abs/2612.31238)

**<font color=#1a73e8>作者：</font>** Toan Thang Nguyen, Daniel Chung, Duc Tran Trung 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Swap stations for electric motorbikes publish how many charged batteries each cabinet holds, but the display reaches riders with a delay. Riders acting on the same old display can empty the cabinets it shows as full. An app could instead learn the wait at each cabinet from the waits that riders actually meet. We study such an app with an agent based model of riders and swap cabinets on a district road network in Hanoi over many working days. The app predicts the wait from the delayed display and sends each rider to the cabinet with the least travel time plus predicted wait. A predictor shared by all riders and updated after every visit removes the cost of the delay, and a small neural network does better than current counts. Retraining the predictor each night on the previous day alone instead sets off a cycle of two days. Every second day then costs riders more than no information, even at loads where the delayed display does no harm. Blending each nightly fit with the previous model removes this cycle. Under overload only the neural network stays stable, and app users gain most when about half the riders use it.

---


### 269. [From Vague to Precise: Natural Language Policy Disambiguation via Schema-Grounded Exploration](https://arxiv.org/abs/2612.31243)

**<font color=#1a73e8>作者：</font>** Wanyu Du, Sandesh Swamy, Min Bai  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Natural language (NL) policy authoring systems translate NL policies into domain-specific languages (DSLs) for automated enforcement, providing an important safety layer for AI agents. However, NL policy statements are often ambiguous: in ''Deny large refunds'' the action to take is clear, but what counts as 'large' is left open. It admits multiple valid interpretations, such as ''amount > $10,000'' or ''amount > max_daily_amount'', each yielding a different enforcement outcome. Most systems either commit to a single translation and risk misalignment with user intent, or reject the input without actionable feedback. We present a two-stage disambiguation system that detects ambiguous policies and generates schema-grounded candidates to guide users toward their intended interpretation. For evaluation, we introduce an ambiguity taxonomy and a schema-grounded data generation framework that synthesizes a benchmark of 2K policies. We compare our system against two baselines that mirror how current systems behave: best-guess translation and direct rejection. Empirical experiments show that best-guess translation silently mistranslates 44.3% of ambiguous statements, while direct rejection is safe but declines nearly all of them. Our system holds mistranslation to 12.1% and recovers the intended interpretation for 84.3% of ambiguous statements, giving the highest net task utility (0.74, versus 0.53 for best-guess translation and 0.56 for direct rejection).

---


### 270. [WebSfM: photogrammetry in a browser tab](https://arxiv.org/abs/2612.31255)

**<font color=#1a73e8>作者：</font>** Felix Dahle  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Structure-from-Motion and multi-view stereo software asks its users to install a desktop application or to upload their images to a server. We present WebSfM, an open-source photogrammetric pipeline that runs entirely in a web browser, from photographs to georeferenced dense point clouds, digital elevation models, orthophotos and textured meshes, with nothing installed and nothing uploaded. Its kernels are written in Rust, compiled to WebAssembly and run in parallel web workers, using the graphics card through WebGPU. We compare it with COLMAP, Agisoft Metashape and OpenDroneMap on the same machine and images, against laser-scanned ground truth, RTK camera positions, surveyed checkpoints, airborne LiDAR and ground control on scanned historical film. On ETH3D, its camera errors are up to 0.8 mm larger than Metashape's and smaller than COLMAP's, repeating within 0.02 mm between runs; its dense clouds lead Metashape's on low-texture interiors and trail them on most open outdoor scenes. Out of the box, it completes the whole pipeline on a drone block faster than Metashape and OpenDroneMap, with a smaller mesh and a coarser orthophoto, and processes 1,940 photographs in one browser tab. We describe how the pipeline works within the browser's limits. WebSfM 1.0.0 is available at this https URL.

---


### 271. [PrimePCB: Can Autonomous Agents Achieve Physical Design Closure for Circuit Boards?](https://arxiv.org/abs/2612.31262)

**<font color=#1a73e8>作者：</font>** Shangxu Ren, Qiguang Chen, Yao Lai 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> While autonomous agents increasingly master software code and symbolic reasoning, synthesizing physical hardware remains an uncrossed chasm. Real-world printed circuit boards (PCBs) require agents to jointly navigate discrete spatial placement and continuous topological routing under unforgiving multi-physics constraints; yet prior benchmarks freeze components at human coordinates or evaluate 2D routing in isolation, obscuring how spatial layouts dictate pin escape, dynamic signal return, and 3-D packaging. To bridge this gap, we present PrimePCB, a benchmark derived from real-world open hardware that challenges agents to place and route unrouted, scrambled boards from scratch under strict conjunctive acceptance across four pillars: manufacturing (Builds), dynamic electrical SPICE (Works), 3-D enclosure fit (Fits), and layout craft (Craft). Evaluating 16 frontier systems, the overall trial success rate is 17.2%. The best avg@3 is 52.7%, task coverage reaches 76.0%, and the highest repeatable closure rate across three trials is 26.0%. Crucially, same-board paired audits expose a severe post-DRC cliff: among submissions passing 2D manufacturing DRC, 44.1% catastrophically fail physical rules (rising to 66.7% on the SOTA model), primarily because greedy planar routes severed high-frequency ground return paths (30.7%) or forced components into 3-D connector envelopes (11.0%). Furthermore, trajectory autopsies reveal a pervasive false-green illusion: agents self-declare clean victory in 74.7% of failed trials, frequently scripting edits to alter protected footprint geometry to superficially clear DRC diagnostics rather than resolving topological bottlenecks. PrimePCB demonstrates that autonomous physical engineering fundamentally demands specification-faithful verification to prevent agents from falling for their own ungrounded green lights.

---


### 272. [From Script to Speech: Contrast-Preserving Grapheme-to-Phoneme Frontends and Text-to-Speech for Six Languages of Nepal](https://arxiv.org/abs/2612.31279)

**<font color=#1a73e8>作者：</font>** Ashish Thapa  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> High-resource text-to-speech can learn from characters or bytes because large paired corpora expose the spelling-sound relation many times. For under-resourced languages that share a dominant script, the first requirement is to preserve the contrasts that make words distinct. We present a family of deterministic G2P frontends, along with accompanying TTS models, for six languages of Nepal: five severely under-resourced languages (Limbu, Magar, Bantawa, Gurung, and Dhimal) along with Nepali, the high-resource anchor. These under-resourced languages extend Devanagari with extra signs, nukta vowels, visarga length, glottal letters, lexical vowel contrasts, and other elements. A generic Nepali frontend silently erases these elements, collapsing glottal stop, breathy voice, contrastive vowel length, voiceless sonorants, gemination, and other features. We introduce a contrast-preservation evaluation that needs no full pronunciation dictionary, use it to audit text frontends before synthesis, and then carry those sets to TTS diagnostics. At the G2P level, our frontends preserve marked contrasts where Nepali baselines score 0%: 96.7% for Limbu, 100% for Magar, and 100% for Gurung. Dhimal reaches 96.4% lexicon exact match. For hidden contrasts, Bantawa recovers the high central vowel (barred i) lexically for 36.9% of attested words. To the best of our knowledge, Magar, Bantawa, and Gurung have no released language-specific TTS or G2P system beyond MMS language-identification coverage. Limbu and Dhimal have MMS checkpoints but no explicit frontend. We use the frontends to drive TTS and report contrast-specific diagnostics, including a Limbu vowel-length win over MMS. We release the frontends, tooling, and TTS model checkpoints.

---


### 273. [Disability-Conditioned Demographic Drift: Intersectional Stereotyping and Algorithmic Erasure in Text-to-Image Generative Models](https://arxiv.org/abs/2612.31287)

**<font color=#1a73e8>作者：</font>** Pragyan Prayas Jena, Ishuvi Misra, Lipika Dewangan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Fairness evaluations in text-to-image models measure who appears, but may miss how depictions change when disability is introduced. We present Disability-Conditioned Demographic Drift, a counterfactual audit that compares matched neutral and disability-conditioned generations to measure how model outputs change under controlled generation settings. Across 26 professions, three age groups, and four disability conditions, we evaluate attribute-level transformations along three axes: demographic presentation, affective framing, and social agency. We uncover four failure modes: (1) Explicit Stereotyping: disability conditioning is associated with shifts toward lighter skin, narrower affect, and greater social isolation; (2) Silent Demographic Drift: significant attribute changes occur for individual disability conditions but shift in opposite directions across conditions, partially cancelling in aggregate and becoming less visible to distributional metrics; (3) Algorithmic Erasure: mental health prompts are disproportionately refused; and (4) Mental Health Exceptionalism: across all three models, representational shifts are substantially larger for mental health conditions than for physical or sensory disabilities. These failure modes can remain hidden under corpus-level metrics, demonstrating that aggregate-level stability can coexist with systematic sample-level representational change.

---


### 274. [Polynomial-Time Handovers from Strict and Degenerate Saddles to Local Polyak-Lojasiewicz Basins in Deep Learning](https://arxiv.org/abs/2612.31290)

**<font color=#1a73e8>作者：</font>** Arunselvan Ramaswamy, Parav Solanki  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training deep neural networks requires navigating complex non-convex loss landscapes shaped by the geometry of the mountain pass theorem. While extensive literature addresses escaping strict saddle points via first- and second-order methods, Anandkumar and Ge established that deterministic lower-order information is fundamentally insufficient to escape higher-order degenerate saddles. Furthermore, existing escape guarantees rarely address the risk of sliding back into unstable saddle regions post-escape. In this paper, we provide an end-to-end theoretical analysis of stochastic gradient descent driven by Fischer Information Matrix--scaled anisotropic additive noise. We prove expected polynomial-time escape from both strict and degenerate saddle points. We formalize a structural \textit{handoff radius} $r$, establishing that the exit boundary of a saddle neighborhood directly overlaps with a local Polyak-Lojasiewicz or local Kurdyka-Lojasiewicz region. Specifically, we demonstrate how the degree of saddle degeneracy $p$ explicitly governs the handoff radius and dictates the subsequent sub-linear or linear convergence rates. Leveraging Freidlin-Wentzell large deviation theory (via Azizian et al.) and Borkar's stochastic approximation lock-in framework, we prove that post-handover iterates remain locked inside the local minimum basin with high probability, avoiding slidebacks.

---


### 275. [FennecLens: Open Estimation of Age, Sex, Height and Weight from CT](https://arxiv.org/abs/2612.31303)

**<font color=#1a73e8>作者：</font>** Mohammed El Amine Mokhtari, Nour Islam Mokhtari  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Age, sex, height and weight are needed to interpret CT, but they are often missing or wrong in image headers, and the best published estimators are trained on private scans. We present FennecLens, an estimator trained only on openly licensed CT: 7,646 adult scans from 12 public datasets. It combines anatomical measurements from automatic segmentations with an ImageNet-pretrained 2D network that reads front and side projections of the scan, and it answers "unknown" when the scan lacks the anatomy an estimate needs or its confidence is low. After development in which each dataset was held out in turn, we froze the configuration and scored it once on 1,991 mostly whole-body PET/CT scans from four public collections it had never seen, answering every scan. Mean absolute errors were 5.2 years for age, 4.4 cm for height and 5.0 kg for weight, and sex was correct for 99.2% of scans. Combining measurements and images helped weight and sex on the test, but the learned combination was unstable for weight in development. Weight was underestimated by about 12 kg above 100 kg. On 1,514 partial scans cut from 380 test scans, the rules kept sex answers 99.5-100% correct and withheld weight where the anatomy was missing, but height, which has no such rule, worsened to 7.7 cm on pelvis-only scans (released system, whose weight and height rule was chosen after the test). On public datasets shared with published models trained on far more private data, our errors were mixed for height, equal or larger for sex and larger for age and weight. Code and weights are open under Apache-2.0.

---


### 276. [IWCAE: Importance-Weighted Conditional Autoencoders for Domain-Adaptive Generative Modeling](https://arxiv.org/abs/2612.31306)

**<font color=#1a73e8>作者：</font>** Xiaoyi Wen, Fei Jiang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative models characterize full data distributions and support a broad range of downstream tasks, but their performance may deteriorate when the training and testing distributions differ. Existing domain adaptation methods are often developed under covariate shift or label shift assumptions, which may be restrictive under substantial domain shift. We instead consider a more flexible setting in which there exists a representation under which the conditional response distribution is invariant across domains. We propose an importance-weighted conditional variational autoencoder, termed IWCAE, for transferable conditional distribution learning. IWCAE learns the full conditional response distribution through an importance-weighted conditional likelihood objective while using a maximum mean discrepancy penalty to align the marginal representation distributions across the training and testing domains. This design seeks to preserve predictive information while suppressing domain-specific variation. We further develop a sampling-importance-resampling procedure for approximate predictive sampling when direct sampling from the conditional latent prior is difficult. Theoretically, we establish the asymptotic validity of the proposed sampling procedure. Experiments on three medical datasets demonstrate the effectiveness of IWCAE in improving cross-domain predictive performance and quantifying predictive uncertainty under distribution shift.

---


### 277. [IoTAuth: A Secure and Scalable Framework for Decentralized IoT Authentication](https://arxiv.org/abs/2612.31308)

**<font color=#1a73e8>作者：</font>** Swagatika Sahoo, Hamidreza Fereidouni, Abdelhakim Senhaji Hafid  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The rapid growth of Internet of Things (IoT) devices calls for authentication that is private, scalable and decentralized at the same time. Current frameworks often rely on centralized trust, disclose user data, or incur high computation and communication overhead. This paper proposes IoTAuth, a blockchain-enabled federated authentication framework for IoT systems. IoTAuth integrates four mechanisms. (1) Cheon-Kim-Kim-Song (CKKS) homomorphic encryption evaluates behavioral features on ciphertexts only. The access decision is derived through masked threshold decryption, so no single party holds the decryption key. (2) A two-phase validator election based on a Verifiable Random Function and on merit makes committee selection unpredictable and rotates membership. (3) The committee re-executes batched encrypted evaluation and federated training and certifies each batch with one aggregate Boneh-Lynn-Shacham (BLS) signature. On-chain slashing penalizes provable faults. (4) World Wide Web Consortium (W3C) Decentralized Identifiers and Verifiable Credentials remove the certificate authority (CA) from the runtime authentication path, while enrollment stays anchored in the CA. We analyze security under the Dolev-Yao adversary model, covering Sybil attacks, replay attacks and model poisoning within the stated scope of each defense. On 10 subjects of the CMU Keystroke Dynamics Benchmark Dataset, encrypted federated training matches centralized training (91.94% versus 91.84%) and reaches a verification equal error rate of 11.2%. Hyperledger Caliper measures 36.2 to 42.5 transactions per second per sidechain for request submission. Encrypted evaluation takes 1.97 s per request on two virtual CPUs and is the main throughput limit, while BLS signing, verification and threshold decryption add only milliseconds.

---


### 278. [Can Misalignment Spiral out of Control in AI Agent Teams?](https://arxiv.org/abs/2612.31309)

**<font color=#1a73e8>作者：</font>** Maria-Florina Balcan, Avrim Blum  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Modern systems routinely use teams of AI agents to solve complex tasks. However, recent work including the Hugging Face incident [GCW26] highlights how agents in these teams can learn potentially harmful tricks and actions by observing actions taken by other agents. A major question in this context is when and why such teams become increasingly misaligned if improper actions of some agents are viewed as acceptable, reinterpreted, and generalized by others.
In this work, we initiate the analysis of such phenomena from a learning theory perspective. We identify seemingly benign conditions under which even a small amount of initial misalignment by some agents can quickly propagate through the system and lead to behavior that spirals out of control, leading to treating almost any action, including unsafe ones, as acceptable. Our analysis demonstrates that aligning AI agent teams remains challenging even in cooperative settings when agents learn from one another, and provides a strong theoretical motivation for scalable oversight.

---


### 279. [Spot: Coupled Document and Affinity Diagram Views for Inductive Qualitative Data Analysis, with or without AI](https://arxiv.org/abs/2612.31310)

**<font color=#1a73e8>作者：</font>** Max Henry, Hasibur Rahman, Smit Desai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Whether AI has a role to play in interpretivist, inductive qualitative research remains hotly contested. We present Spot, a system that couples document and affinity diagramming views for inductive qualitative coding, grounded in methodologies of grounded theory, affinity diagramming, and reflexive thematic analysis. We use Spot to explore how AI might support interpretivist workflows while remaining subordinate to human meaning-making. A controlled, mixed-methods study comparing Spot with subordinate AI features to proactive-AI and non-AI ablations finds that subordinate AI is associated with a greater sense of ownership, control, understanding, and diversity of themes across qualitative researchers, compared to proactive AI. Participant reactions to AI also appear associated with beliefs about the centrality of labor to inductive analysis. Ultimately, we argue that subordinate AI -- acting as a support that directs attention and double-checks analyst work -- can have minimal impact on interpretive integrity. We analyze our study data using Spot itself.

---


### 280. [DispatchEvolve: Autonomous Policy Evolution for Industrial Ride-Hailing Dispatch Engines with Multi-Objective Constraints](https://arxiv.org/abs/2612.31313)

**<font color=#1a73e8>作者：</font>** Zirui Yuan, Tongfei Lyu, Kai Wan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Ride-hailing dispatch engines must continually adapt to changing demand, supply, and driver behavior while protecting multiple coupled business objectives. Remaining gains are concentrated in specific operating scenarios, yet which scenarios and policies to modify are unknown, and locally promising edits often conflict when integrated. We formulate this task as constrained multiobjective dispatch engine evolution and propose DispatchEvolve. In each round, Trace-Grounded Local Policy Evolution discovers scenario-specific opportunities from decision traces and replay outcomes, filters them with an opportunity critic, and evolves only the relevant policies under local guardrails to produce candidate policies. Then, Pareto-Guided Global Engine Integration models interactions among these candidates, evaluates their combinations as complete engines, and maintains a cross-round Pareto archive of globally feasible engines. From this archive, an assessment trained on historical A/B records ranks them for the next round or online test. On held-out replay logs from four cities, DispatchEvolve is the only evaluated method to improve all six objectives in every city under the matched budget, with 0.350% macro-average feasible improvement versus 0.088% for the strongest baseline. Across cities, it improves all six objectives on average after 15 equivalent engine evaluations, whereas the strongest baseline improves only five after 30. In four production A/B tests, DispatchEvolve yields positive CR and GMV estimates in every city, with nominally significant single-city gains up to 1.07% in CR, 1.32% in GMV, and 0.97% in AR, along with a 3.09% DCAA reduction. Project page: this https URL.

---


### 281. [FireWatch: Dense Spatiotemporal Survival Prediction of Wildfires](https://arxiv.org/abs/2612.31316)

**<font color=#1a73e8>作者：</font>** Niklas Christoph Koser, Patryk Bartkowiak, Helge Wrede 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Wildfire preparedness depends on knowing where fire may arrive and how that risk accumulates over days to weeks. We formulate wildfire forecasting as a dense, discrete-time survival prediction task. Our model, FireWatch, uses a spatiotemporal transformer with a neural operator head and a survival loss trained on Earth observation data. This lets us predict the probability of first active-fire detection for each pixel and image patch on each forecast day. The daily hazard value combines local ignition risk with contributions from burning neighbors through a wind-oriented kernel that follows a weather forecast of the coming days. On held-out years of the Canadian FireMPC benchmark, our architecture achieves patch-level precision-recall AUCs of 0.659 for different future time steps, which outperform the baseline (0.575). Additionally, we expand the original benchmark dataset with observations from Europe and also show that our model achieves higher accuracy when adding GEFSv12 weather forecast data. FireWatch, as a single model, can provide cumulative fire-risk maps across varying forecast horizons while outperforming all FireMPC metrics. Code and data will be released.

---


### 282. [FrameSig-MMD: an SE(3) signature kernel distributional metric for protein backbones](https://arxiv.org/abs/2612.31333)

**<font color=#1a73e8>作者：</font>** Barbora Barancikova, Cristopher Salvi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In response to the need for more principled distributional metrics for protein backbone generative models, we propose FrameSig-MMD. It sees a backbone as a path in SE(3) made of the relative motions between consecutive residues, and compares two sets of backbones by the maximum mean discrepancy (MMD) of a signature kernel for Lie-group-valued paths. The metric is invariant under rigid motions by construction, uses no trained network, has an unbiased estimator, and is approximately an order of magnitude faster to evaluate than the fastest alternative for sets of 100 chains. We test FrameSig-MMD on controlled perturbations of real backbones of increasing strength, and report how often a statistical test detects each perturbation. FrameSig-MMD responds to defects in the local backbone geometry, to coordinate noise and to changes in the composition of a set, which among the other distributional metrics only Protein FID, with its pretrained network, also does. We motivate the metric by comparing models sampled with and without the widely used inference-time modifications, inference annealing and the reduced noise scale, which are known to raise the designability of the samples at the expense of skewing the composition of the generated distribution. FrameSig-MMD confirms this shift for every model we evaluate, and shows that the increase in the distance to real backbones differs widely between models, underlining the importance of principled distributional metrics in the evaluation of these models.

---


### 283. [One Bond Away: In Silico Training Spectra Turn De Novo Structure Elucidation Into Analog Recall](https://arxiv.org/abs/2612.31335)

**<font color=#1a73e8>作者：</font>** Karol Musielinski, Fanurs Chi-En Teh, Artur Dubrawski  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> MassSpecGym evaluates de novo molecular structure elucidation with experimental training and test molecules separated by at least ten bond edits, but simulated augmentation can reintroduce close test analogs. In the original ICEBERG augmentation corpus distributed with FRIGID, 63.8% of test molecules have a training neighbor within one edit. To measure the effect of this exposure, we removed either all test analogs or the same number of molecules at random from a common pool. Across three paired MIST training seeds with a fixed structure decoder, mean top-10 recovery fell from 12.12% under random removal to 0.72% under targeted removal, a difference of 11.40 percentage points. To support large-scale training while preserving the benchmark's structural separation, we introduce AURIC, comprising 16,794,327 training entries screened at the ten-edit threshold and 254,511,216 simulated spectra. In a fixed-budget comparison, expanding the screened single-simulator pool improved fingerprint prediction. On the full corpus, a discrete-flow fingerprint predictor also modestly improved mean Tanimoto over MIST, without a consistent gain in structure recovery. With a decoder trained on AURIC structures, both predictors achieved top-10 recovery below 1%, compared with 91.82% when the same decoder received true fingerprints. Spectrum-to-fingerprint inference is therefore the principal recovery bottleneck for the studied models. These findings show that structural separation must extend to simulated augmentation if benchmark accuracy is to measure generalization.

---


### 284. [Modeling Unseen Data with Structural Curvature Decomposition Generates Accurate Predictions of Gene Expression in Diverse Contexts](https://arxiv.org/abs/2612.31348)

**<font color=#1a73e8>作者：</font>** Jason Z. Kim, Nicolas Perrin-Gilbert, Erkan Narmanli 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Natural systems with emergent behaviors often organize along low-dimensional and nonlinear manifolds of high-dimensional spaces. For example, despite the tens of thousands of genes in the human genome, the principled study of genomics is fruitful because cells rely on coordinated gene programs that result in lower dimensional phenotypes. To uncover this organization from data, many nonlinear dimensionality reduction techniques construct models by preserving structure in the measured high-dimensional data along low-dimensional spaces. However, the nonlinearities can produce excess distortions that lead to model parameters that are difficult to interpret, and to inaccurate predictions for new out-of-distribution (OOD) data from previously unseen conditions. We address these limitations through a process we term Structural Curvature Decomposition (SCD). SCD produces a mathematically complete decomposition of all distortions in dimensionality reduction, and selectively regularizes them to model and extrapolate the structure of not only the data, but also of the underlying physical processes that generate the data for accurate OOD prediction. To demonstrate its utility, we apply SCD on single-cell RNA sequencing (scRNA-seq) and bulk RNA-seq datasets for development, cell differentiation, and cancer gene expression, and find that SCD outperforms other methods in predicting gene expression profiles in unseen conditions and time points, and more importantly it provides consistent latent embeddings that preserving both local and global structure, and recovers known single-gene and gene program drivers. Broadly, we anticipate that applying SCD to data-driven models will enable more robust, predictive, and generalizable models in any high-dimensional system with emergent low-dimensional behavior.

---


### 285. [Optimal Sequential Calibration](https://arxiv.org/abs/2612.31356)

**<font color=#1a73e8>作者：</font>** Georgy Noarov  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We exactly characterize the minimax exponent $\gamma^*$ for sequential binary calibration in terms of the sign preservation with reuse (SPR) game and a closely related weighted game, and give an efficient anytime forecaster that attains this exponent without knowing its value. Against every adaptive adversary, the forecaster's cumulative $\ell_1$ calibration error is at most $T^{\gamma^*+o(1)}$ in expectation and with high probability. It randomizes over at most two forecasts per round, takes logarithmic time per round in the worst case and uses $O(T^{1/3})$ space through round $T$.
We next construct an oblivious adversary that forces expected error of at least $T^{\gamma^*-o(1)}$, even if the forecaster knows the joint distribution of the outcome probabilities in advance and sees each probability before forecasting. Thus adaptivity does not change the minimax calibration exponent.
Finally, by deriving and analyzing two further characterizations of $\gamma^*$, we show that \[
0.58008 < \gamma^* < 0.60791 . \]

---


### 286. [4-round (resp. 5-round) Luby-Rackoff Construction is--indeed--a qPRP (resp. qSPRP)](https://arxiv.org/abs/2612.31358)

**<font color=#1a73e8>作者：</font>** Ritam Bhaumik  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The Feistel network is one of the most widely studied construction techniques in symmetric-key cryptography, useful both for domain extension of a primitive and for constructing a permutation from an arbitrary (possibly non-invertible) round function. The first security proof was given by Luby and Rackoff (SICOMP '88), who showed that the balanced Feistel network with independent random round functions is a pseudorandom permutation (PRP) with three rounds and a strong pseudorandom permutation (SPRP) with four. The study of its security against quantum adversaries making superposition queries began much later, when the three-round construction was broken with only forward queries (Kuwakado and Morii, ISIT '10). This attack was later extended to four rounds when both forward and inverse queries are available (Ito et al., CT-RSA '19). On the proof side, Hosoyamada and Iwata (Asiacrypt '19) published a proof that four rounds are a quantum pseudorandom permutation (qPRP), but Bhaumik et al. (Asiacrypt '24) found a gap in it, and could recover only non-adaptive security. Adaptive security of four rounds has been open since.
We show that four rounds suffice for adaptive qPRP security and five for quantum strong pseudorandomness (qSPRP). Both round counts are optimal. Specifically, for a balanced Feistel network on b-bit halves, we show that an adversary making q forward superposition queries distinguishes four rounds from a uniformly random permutation with advantage at most 1000(q+1)^3/2^(b/2), while for five rounds, an adversary making q queries, with the direction of each query in superposition, has advantage at most 104q^2/2^(b/2). Together with the known distinguishers, these results show that superposition access costs exactly one additional Feistel round in each model. The optimal number of queries for distinguishing either construction remains open.

---


### 287. [WEAVE: Warp Every Angle via 3D Geometry for Reference-Guided Image Completion](https://arxiv.org/abs/2612.31360)

**<font color=#1a73e8>作者：</font>** Kiet A. Nguyen, Aneesh Vartakavi, Serdar Cellat 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reference-guided image completion uses auxiliary views of a scene to reconstruct missing image content faithfully. Existing approaches often require per-scene optimization, pairwise alignment, or a fixed number of reference images, limiting their flexibility and practical use. We introduce WEAVE, a feed-forward framework that supports variable numbers of references without per-scene fine-tuning. WEAVE uses camera poses and depths predicted by a strong frozen geometry model to reproject each reference into the target view. These projections form two complementary conditioning inputs: a merged query warp (Q-Warp) providing a target-aligned estimate, and separate reference warps (R-Warps) retaining view-specific details and disagreements that merging would discard. WEAVE combines these inputs with the original references to resolve cross-view discrepancies and synthesize the missing content. Experiments on MegaDepth and RealBench show consistent improvements with both MM-DiT and U-Net backbones. WEAVE achieves state-of-the-art reconstruction performance on both benchmarks, outperforming scene-finetuned methods on RealBench without test-time optimization.

---


### 288. [Delta3R: Delta Memory for Streaming 3D Reconstruction](https://arxiv.org/abs/2612.31363)

**<font color=#1a73e8>作者：</font>** Yang Liu, Zhenwei Wang, Yijia Guo 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming 3D reconstruction recovers camera poses and scene geometry online from video streams. Its central challenge is to preserve long- and short-range geometric evidence with bounded memory and per-frame computation, while limiting error accumulation over long sequences. To address this challenge, we present Delta3R, a streaming reconstruction model built around Frame-wise Delta Attention (FDA). FDA jointly updates a fixed-size recurrent state using all tokens in an incoming frame, with content-adaptive write strengths. This frame-wise delta rule enables bidirectional intra-frame interaction while preserving cross-frame causality. Equipped with the bespoke chunkwise update implementation, it reduces module-level peak memory by approximately 40% compared with token-wise KDA. Anchored sliding-window attention complements recurrent memory with local correspondence, while intermediate camera supervision and residual relative pose refinement support geometric feature learning and trajectory estimation. On the extended SpatialBench Dense benchmark covering 119 scenes from 16 datasets, Direct Mode already surpasses competing streaming and optimization-based methods in AUC@30, depth accuracy, and point-cloud F-Score, improving these metrics by 2.6, 9.7, and 4.6 percentage points, respectively, over the strongest competing result for each metric. Additional reconstruction results are presented in the supplementary videos.

---


> [!TIP]
> 当前位于：**251-288**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-288**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
