# 📦 其他研究 | 2026年12月15日

> 本类共 **286** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-286](./part-06.md)

---

### 201. [How Much Annotation Does Automatic Road Condition Scoring Need? A Compact Action-Camera Dataset and Kilometer-Level Validation of the Brazilian Maintenance Condition Index](https://arxiv.org/abs/2612.18544)

**<font color=#1a73e8>作者：</font>** Régis Désiré Philippe De Bel, Paulo Eduardo Palma Baptista, Rheno Batista Tormin Filho 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Brazil's federal highway agency rates every kilometer of its paved network with the Maintenance Condition Index (ICM), which can now be surveyed with roof-mounted action cameras. We ask how much annotated imagery an automatic system needs to reproduce the kilometer-level pavement component of the index. We built a compact dataset from action-camera surveys of one concession highway, split by recording. We trained pothole and patch detectors and a crack segmentation model on nested subsets of 500 to 34,316 images. We chose the training-set size using a rule fixed in advance. Following road-damage challenge solutions, the detector fuses two YOLO26 models and a detection transformer. Detections are counted per kilometer with a geometric counting band, and the index is compared with manual annotation on 41 held-out kilometers. Detection accuracy rose by about five AP50 points per doubling of the training set up to 8,000 images and then gained little (mean mAP50 over three seeds 0.642 with 8,000 images, 0.651 with all 34,316); crack segmentation stopped improving at about 2,000 images (mask AP50 near 0.50). The ensemble reached mAP50 0.678, compared with 0.637 for the best single model (95 The study quantifies the annotation effort needed for an agency index and validates the index per kilometer rather than per image. A few thousand annotated frames from an agency's own surveys are enough to train a system that pre-fills ICM surveys for the human review the 2025 resolution foresees. The selected training subset and the test set are publicly released.

---


### 202. [A Galois-Inspired Box Geometry for Ordered Semantic Relation](https://arxiv.org/abs/2612.18548)

**<font color=#1a73e8>作者：</font>** Michael Thomas, Supratik Mukhopadhyay, Chris Alvin  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present a framework for learning approximate Galois connections between natural language and a complete lattice of axis-aligned boxes. The abstraction function $\alpha_\theta$ maps sentences to boxes where containment models entailment and joins compose meanings. The concretization function $\gamma_\phi$ reconstructs embeddings from box representations, enabling round-trip fidelity evaluation. We prove that bounded Galois consistency loss implies an approximate Galois connection, conditional on surrogate calibration, and verify this bound empirically. On HyperLex, our model achieves 91-93% directionality accuracy (correctly identifying the hypernym in graded pairs) across GloVe, Word2Vec, and SBERT, exceeding the best asymmetric projection baseline by 12 percentage points and demonstrating that asymmetric containment geometry is learned consistently across encoders. On SNLI, our model outperforms published box methods on binary F1 (0.498 versus 0.445 for Order Embeddings and 0.085 for Probabilistic Box Embeddings on identical data), and neutral recall reaches 65.6% versus 24.0% for cosine similarity, validating that box partial overlap captures a geometric property inaccessible to symmetric representations. On real-data join consistency, training with a join loss achieves 100% join containment on both WordNet and SNLI while preserving NLI accuracy. Round-trip concretization achieves cosine fidelity 0.42-0.50, substantially above chance (Cohen's $d \geq 1.4$) though below an autoencoder baseline (0.64), reflecting the information bottleneck of the 128-dimensional box space. The learned lattice achieves 99.3% transitive consistency on in-domain nouns; under noun$\to$verb domain shift (43.9% violation rate, 1,114 violations in 2,538 pairs), inference-time coordinate descent fully corrects all 1,114 violations with zero new violations introduced, without retraining.

---


### 203. [AntiUAV3D: A Large-Scale Benchmark for Monocular 3D UAV Detection in the Wild](https://arxiv.org/abs/2612.18553)

**<font color=#1a73e8>作者：</font>** Shuai Tang, Muye Li, Jiale Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In-the-wild monocular 3D UAV detection jointly estimates the category, 3D location, size, and pose of objects, providing a rapid and low-cost solution for anti-UAV perception in 3D space. However, existing anti-UAV datasets primarily focus on 2D detection and tracking, while available 3D annotations remain limited in scale and scene diversity, restricting detector training and unified evaluation. To address this issue, we introduce AntiUAV3D, a large-scale monocular 3D UAV detection benchmark comprising 154,480 real-world frames and 600,000 simulated frames with accurate 3D bounding boxes. It covers diverse UAV categories, distances, scales, orientations, backgrounds, illumination, and weather conditions. We further benchmark representative state-of-the-art monocular 3D detectors on AntiUAV3D, revealing the difficulty of accurate depth estimation for small, distant, and arbitrarily oriented UAVs. To tackle this challenge, we propose MonoUAV3D, a geometry-guided detector with a rotation-aware depth module. The module estimates the camera-vertical physical height from predicted 3D size and roll-pitch orientation, computes geometric depth through perspective projection, and predicts a residual correction using local object features and geometric-depth uncertainty. On the AntiUAV3D-real test set, MonoUAV3D improves 3D AP by 9.83 points and reduces localization error by 1.91m compared with the latest method, demonstrating the advance of our method.

---


### 204. [Deployment-Oriented Uncertainty Quantification Should be Designed Around the Human-AI-UQ Interaction and its Downstream Consequences](https://arxiv.org/abs/2612.18563)

**<font color=#1a73e8>作者：</font>** Ciaran Bench  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> In this brief note, we highlight two often overlooked methodological weaknesses (among several) that limit the practical utility of commonly used uncertainty quantification (UQ) techniques in machine learning. One is that, while UQ aims to provide some indication of the trustworthiness of a model's predictions, popular methods are not typically developed in a manner that considers the consequences of using uncertainties in a decision-making process. The other is that UQ methods make use of statistically correlated feature associations in training data, where careful consideration of the generalisability/stability of all relevant associations is not always considered in UQ evaluation practice. In many deployment contexts, error in uncertainty matters to the extent that it changes downstream outcomes; from this reference point, we distinguish between miscalibration/poor reliability that is decision-irrelevant in a particular workflow and that which amplifies decision costs. We emphasise that uncertainty is interpreted and acted upon in a decision-making process to choose an action whose consequences may be asymmetric with respect to other possible prediction-action pairs. We advise that strategies for performing UQ should therefore start from a formal account of the full human-AI-UQ decision process, and work backwards to determine adequate design choices for minimising decision-relevant miscalibration/poor reliability. It should also involve the more careful characterisation of feature associations that underpin uncertainty estimation to provide a means to better characterise the ability for methods to generalise to previously unseen examples.

---


### 205. [Beyond Arithmetic Averaging: Comparator-Aware Evaluation of Adaptive Routing for Wearable Heart-Rate Estimation](https://arxiv.org/abs/2612.18566)

**<font color=#1a73e8>作者：</font>** Jaden Moon, Yu Yvonne Wu, Andrew T. Campbell  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When a wearable heart-rate router outperforms arithmetic averaging, that comparison alone cannot show whether segment-wise selection adds value beyond a stronger fixed estimator. We present a comparator-aware offline evaluation protocol comparing five procedures on labeled held-out segments: the arithmetic-mean baseline, fixed learned bilateral fusion, the audited lower-quantile router, a training-selected policy, and a label-informed oracle. We apply it to the Multi-posture Asymmetry-aware Intelligent Bilateral Observation (MAIBO) dataset: 57,797 bilateral photoplethysmography segments from 1,086 participant identifiers. Mean absolute error is averaged within participant-posture cells, across participants within posture, and equally across lying, sitting, and standing. The audited router improved on averaging, but fixed fusion achieved a slightly larger reduction (0.254 versus 0.239 beats per minute). The training-selected policy had 0.135 beats per minute lower error than the audited router in the primary comparison; its 0.120-beat-per-minute advantage over fixed fusion was post hoc and remains exploratory. In a separate known-truth simulation, simultaneous intervals reduced incorrect supported conclusions but produced more unresolved outputs and lower detection of adverse synthetic conditions than marginal intervals. Thus, a weak baseline can over-credit one router, while failure of that router does not rule out useful adaptive selection. Claims that adaptive complexity adds value should require comparison with a prespecified fixed alternative and a policy selected using development participants under the same held-out estimand, followed by independent confirmation.

---


### 206. [Certified Frame Pruning for CTC-Based Speech and Text Recognition](https://arxiv.org/abs/2612.18572)

**<font color=#1a73e8>作者：</font>** Kang Liu, Suyan Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In speech and text recognition with connectionist temporal classification (CTC), a decoder may read the same frame probabilities repeatedly to search for different keywords or score words from different lexicons. We study which frames can be removed while preserving these decisions. For any set of retained frames, we prove that the edit Wasserstein-1 distance between the full and compressed transcript distributions equals the decrease in expected transcript length. This identity yields a dynamic program that retains the fewest frames under a distortion budget and a fast greedy alternative whose distortion can be computed exactly. We give conditions that certify keyword decisions and lexicon winners, and bound the change in the normalized lexicon distribution. Across speech and scene text benchmarks, greedy selection removes over half the frames in aggregate and closely matches the optimal frame counts. With selective fallback or frame restoration, all evaluated keyword and lexicon decisions agree with full-frame decoding.

---


### 207. [Coordinating RL Agents through Scalable Inference-Time Search](https://arxiv.org/abs/2612.18577)

**<font color=#1a73e8>作者：</font>** Daniel Rajaonarivonivelomanantsoa, Oussama Hidaoui, Refiloe Shabe 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-Agent Reinforcement Learning (MARL) is a powerful approach to large-scale systems control, such as power grids and traffic networks, where dozens to hundreds of agents must coordinate effectively. Furthermore, such systems often operate in digital or simulated settings, which allows for inference-time search to significantly improve upon zero-shot performance. A current leading approach in this setting is COMPASS, which builds a continuous family of policies conditioned on latent vectors that can be efficiently searched at test time, but requires all agents to share a single latent vector, limiting the space of reachable joint policies. We introduce ATLAS, a simple extension in which each agent conditions on its own latent vector while still optimising a joint objective. This expands the searchable policy space at negligible computational cost and requires no additional training. ATLAS consistently sets a new state-of-the-art on a benchmark of 14 scenarios across three environments, scaling to teams of up to 200 agents, widely out of distribution. Crucially, its lead sharpens with team size and compute, reaching up to a 45% performance gain at scale.

---


### 208. [Reading the Chat Room: Classifying Intents within an Irish Casual Football Community for Use in Automated Admin](https://arxiv.org/abs/2612.18583)

**<font color=#1a73e8>作者：</font>** Seán Healy, James Weir  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Casual football is organised in WhatsApp groups, where admins must read every reply to ascertain who is playing. We deploy a system that interprets messages and records sign-ups and withdrawals automatically, without asking players to install an RSVP app or to follow prescriptive protocols. Hiberno-English complicates the NLP approach: replies often lack a plain yes or no, and senders readily express uncertainty or merely imply their RSVP. A hierarchical stack of tree ensembles over linguistic and non-linguistic features, with a fine-tuned 2B-parameter decision model as one input, reaches 0.855 macro F1 on seven-way intent classification. At 95% precision it fully automates 70% of sign-ups and 86% of withdrawals; less certain messages are clarified by a chatbot. We argue that automation thresholds should be derived from time saved rather than arbitrary precision targets, and we derive this cutoff from two measurable durations. The system has served a 170-member group since 26 November 2026.

---


### 209. [Characterizing Native-Language Variation in Learner English Representations](https://arxiv.org/abs/2612.18590)

**<font color=#1a73e8>作者：</font>** Haein Jeon  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Learner English varies systematically with the writer's first language (L1). Native Language Identification has shown that this variation supports accurate L1 prediction, but classification accuracy alone does not tell us how the variation appears inside a model's representations, or how much of it reduces to surface lexical cues. We ask a representation-level question instead: is L1-associated variation linearly recoverable from frozen pretrained encoders, and how much of it survives controls on corpus, topic, and surface form? We probe five encoders on essays from Write & Improve 2024 and EFCAMDAT, two learner corpora with different corpus designs. Across both corpora, all five encoders recover L1-associated information above control baselines and show consistent positive margins over a word unigram-bigram TF-IDF baseline. Monolingual and multilingual encoders perform comparably, with no consistent advantage for multilingual pretraining. Holding out writing prompts and using grammatically corrected essays each lower performance without removing the signal. In Write & Improve, stronger L1 separability is associated with specific error categories in specific L1 groups, in ways consistent with known English-L1 structural contrasts, linking representation-level separability to interpretable patterns in learner production.

---


### 210. [Privacy and Release Size in Synthetic Data: Optimal Disclosure Power](https://arxiv.org/abs/2612.18601)

**<font color=#1a73e8>作者：</font>** Ruiming Min, Xiaotong Shen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern AI generators can share synthetic versions of sensitive datasets without exposing real records. Yet, publishing more synthetic data makes it easier for attackers to tell whether a specific record was in the training set. Existing defenses like differential privacy typically respond by injecting more noise during training, degrading data quality without revealing whether a smaller, cleaner release would already be safe. We introduce a new privacy criterion for synthetic data releases and estimate the largest release that satisfies it. The criterion caps optimal disclosure power, the highest probability of detecting membership from the release alone at a fixed false-positive limit. For noisy stochastic gradient descent, we estimate release capacity, the largest size meeting this cap across specified replacements. Under regularity and scaling conditions, power at that size, treated as fixed, is bounded by the cap plus a vanishing error. Capacity grows quadratically with training sample size if effective training time stays bounded and replacing one record substantially changes training gradients. At matched estimated caps, sizing gave higher mean performance on two of three benchmarks. Classifiers trained on equal-sized synthetic releases averaged 74.3% accuracy on real MNIST versus 56.6% with more noise during generator training.

---


### 211. [Regional Language and Artificial Intelligence in the Era of Digital Transformation: Position Paper on the Future of Regional Language Research](https://arxiv.org/abs/2612.18607)

**<font color=#1a73e8>作者：</font>** Network for Regional Language, Artificial Intelligence, Hans Boas 等 36 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> For research on regional languages, the rapid development of AI technology in recent years offers significant innovative potential. At the same time, the discipline carries a particular responsibility when it comes to representing regional language in the digital sphere. The digital transformation confronts the field with three overarching development goals: (1) harnessing the potential of AI, (2) depicting cultural diversity, and (3) shaping digital transformation responsibly. This position paper defines these developmental goals and, through an assessment of the current situation, outlines the prerequisites and conditions currently in place for the use of AI-based methods in the field. The resulting challenges and desiderata lead to central guidelines that support these goals. Finally, concrete recommendations present measures for advancing research on regional languages.

---


### 212. [Decoding JEPAs in Ultrasound Imaging](https://arxiv.org/abs/2612.18609)

**<font color=#1a73e8>作者：</font>** Marina Crespo-Aguirre, Simon Böhi, Paul Fischer 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Ultrasound (US) is a routinely acquired imaging modality in clinical practice, due to its low cost, portability and non-invasive nature. However, US-based clinical decision-making relies on fine-grained visual features that can be degraded by speckle and acquisition-dependent artifacts (i.e. depth attenuation, acoustic shadowing, and blur). Masked Autoencoders (MAEs) learn robust representations from only a few image patches, but rely solely on pixel-based reconstruction, learning redundant low-level features and remaining sensitive to pixel-level noise. In contrast, Joint Embedding Predictive Architectures (JEPAs) learn higher-level representations by predicting directly in the latent space, but overlook low-level spatial details, limiting the encoder's ability to capture subtle visual patterns crucial for accurate diagnosis. We propose DecJEPA, a Decoded-JEPA pretraining framework that combines latent-space prediction with pixel-level reconstruction, enhancing attention to fine-grained visual information while retaining the benefits of latent-based learning. Moreover, we extend pretraining with a spectral-masking data augmentation strategy that injects robustness and generalization into the encoder. By aligning the representations of corrupted regions with high-quality target regions, we enhance the encoder's ability to decode structure from noise. On external datasets, our method achieves the strongest overall performance among methods of similar architecture size, and remains competitive with larger state-of-the-art baselines. Under simulated acquisition artifacts, our approach achieves the highest overall performance, with the largest gains under severe corruptions. These findings highlight the potential of combining pixel-level reconstruction and latent-space prediction to improve the discriminative capabilities and corruption robustness of ultrasound image representations.

---


### 213. [DECODE: Decoupling Unpredictable Content from Drift in Self-Distillation for Long Autoregressive Video Generation](https://arxiv.org/abs/2612.18615)

**<font color=#1a73e8>作者：</font>** Xiaoxi Liang, Yishan Huang, Jiasheng Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autoregressive (AR) video generation, with its streaming and interactive nature, has become a key building block for world models, game engines, and virtual companions, but suffers from severe drift as errors accumulate over long rollouts. Recently, methods based on on-policy self-distillation (OPSD) have been introduced to address this problem, as they provide denser supervision over longer windows than Forcing-based methods. However, existing OPSD-based methods either suffer from severe degradation or achieve only limited gains. In this work, we first find that the drift co-occurs with natural motion, and the resulting unpredictable content degrades the output under the regression loss of OPSD. To this end, we propose DECODE, a novel self-distillation framework that decouples the unpredictable content from the drift on both the data and the training sides. On the data side, we propose Drift Grafting, which adds the difference between the student's online rollout and the real video onto the clean history, preserving the real content while carrying the student's own drift. To further avoid the unpredictable high-frequency details superimposed by grafting, on the training side, we propose Target Projection Supervision, which makes the teacher supervise the student only in the low-frequency band. Besides, we introduce a Content-root Anchor to keep the opening clean. We conduct extensive experiments and demonstrate that DECODE surpasses current state-of-the-art self-distillation methods on VBench-Long and additional drift-sensitive metrics.

---


### 214. [A Meta Framework for Passive Learning](https://arxiv.org/abs/2612.18617)

**<font color=#1a73e8>作者：</font>** Jan Corazza, Daniil Kaminskyi, Martin Zimmermann 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Passive learning, a type of grammatical inference, plays a prominent role in artificial intelligence, with applications ranging from synthesizing Linear Temporal Logic specifications for explainable AI to inferring deterministic finite automata that capture temporally extended reward signals in reinforcement learning. Although algorithms for learning these models were largely developed in isolation and differ substantially, we show that they share a common foundation: they reduce passive learning to a series of Boolean satisfiability (SAT) problems of a common shape. Building on this observation, we develop a unified meta framework for passive learning that converts any algorithm for a model's word problem (i.e., whether a model accepts or rejects a given input) into a SAT-based passive learning algorithm. In addition, this construction lets us relate the computational complexity of a model's word problem directly to an upper bound on its passive learning problem. To illustrate its usefulness, we show that our framework recovers known SAT encodings for DFAs, LTL formulas, and context-free grammars, and that it extends to probabilistic finite automata.

---


### 215. [AI-Augmented Human Collaboration: A Field Experiment in Meeting Intentionality](https://arxiv.org/abs/2612.18618)

**<font color=#1a73e8>作者：</font>** Lev Tankelevitch, Emily Doherty, Martin Grayson 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> As AI accelerates knowledge-work production, human work increasingly centers on coordination, prioritization, and judgment. Meetings are critical to this work, but unclear goals, misaligned expectations, and undefined success criteria often undermine their effectiveness. AI systems for meetings primarily automate logistics and documentation rather than augmenting the human reasoning and intentionality required for effective collaboration. We investigate whether AI-assisted prospective reflection can support people in clarifying and articulating meeting purpose, success criteria, and anticipated challenges. In a randomized field experiment with 156 participants across 624 workplace meetings, interacting with an AI system that facilitates prospective reflection improved goal clarity, understanding of success criteria, and preparedness relative to a control group that completed an AI-assisted checklist of meeting logistics. Downstream, evidence for increased preparatory action was mixed, and other outcomes were null. Content analysis of conversations and thematic analysis of feedback reveal dimensions for designing AI systems that can augment human coordination and judgment. These findings position AI-assisted prospective reflection as a promising direction for preparing individuals for more intentional collaboration.

---


### 216. [A Modular Framework for Disruption-Aware Infrastructure Maintenance Planning: Endogenous Project Formation, Counterfactual Service Loss, and Evidence from Copenhagen](https://arxiv.org/abs/2612.18619)

**<font color=#1a73e8>作者：</font>** Duc Trung Hoang, Gonzalo de León, Dimitrios Papageorgiou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Maintenance planning for networked infrastructure is often separated into two decisions: identifying assets in poor condition and deciding which interventions fit the available budget. This separation overlooks a practical consequence of maintenance: taking an asset out of service can alter flows throughout the network and impose losses on its users. We formulate a modular data-to-decision framework that links asset-condition observations, endogenous formation of implementable projects, counterfactual service-flow analysis, and budgeted portfolio selection. The framework is general at the level of interfaces. Its condition, intervention, flow, and loss modules are deliberately domain-specific, while the project-generation and portfolio-selection logic is retained across applications. The empirical specialization uses pavement measurements and an OpenStreetMap road graph in the Copenhagen area. Candidate workzones are generated from condition-derived hotspots, and their service consequences are estimated from multi-origin--destination rerouting under simulated closures. Accounting for disruption changes the preferred portfolio under the same budget. Across 30 independent OD samples, the three most disruptive projects retain their ranks in every replicate, while the automatically scaled disruption-aware model selects the same low-disruption project in 29 runs. The results show not only that service disruption can affect maintenance priorities, but also the budget and preference regimes in which the decision changes. The Copenhagen application establishes the usefulness of the architecture for a road network; transfer to other infrastructures requires replacement and validation of the corresponding physical service model.

---


### 217. [ZOLTRAAK-SC: Adversarial Robustness of ML-Based Detection of Malicious Smart Contracts](https://arxiv.org/abs/2612.18628)

**<font color=#1a73e8>作者：</font>** Samy Bettaieb, Charles-Henry Bertrand Van Ouytsel, Simon Queyrut 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Millions of contracts are deployed on Ethereum every month, and some are malicious by design, e.g., to support rug pulls, phishing, or Ponzi schemes. They must be detected before users interact with them, and from their deployed bytecode. Machine learning (ML)-based detectors can do so quickly and inexpensively, yet their robustness to adversarial evasion attacks remains poorly documented.
We present ZOLTRAAK-SC, an adversarial evaluation framework for ML-based detectors of malicious smart contracts. ZOLTRAAK-SC combines twelve behavior-preserving EVM bytecode transforms with four optimization strategies that seek evasion while respecting blockchain constraints such as the contract-size limit. The strategies operate in an opaque-box setting, guided only by the detector's output.
We evaluate six state-of-the-art detectors on five classification tasks (two for phishing, one each for rug pulls, Ponzi schemes, and honeypots), as well as the LookAhead pipeline (FSE'25). ZOLTRAAK-SC evades every detector on over 90% of contracts on four of the five tasks, and on 83-86% for Ponzi schemes, within a few tens of queries on average. Replaying historical transactions confirms that adversarial samples preserve the behavior of the original contracts, at a limited extra gas cost. Finally, we evaluate adversarial training and bytecode normalization prior to detection as defenses: we show some detectors become more robust, while others remain fragile.

---


### 218. [musicspace: Interactive Visualization of Music Recommendation Embedding Spaces](https://arxiv.org/abs/2612.18630)

**<font color=#1a73e8>作者：</font>** Shober Akbari, Sebastian Kleber, Jonas Konzack 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Music streaming platforms like Spotify rely on complex recommendation algorithms that operate in high-dimensional embedding spaces, often creating a black box effect in which neither listeners nor artists can see how tracks are surfaced, ranked, or suppressed. This opacity allows platforms to quietly abuse these algorithms, as the years-long controversy over commissioned ghost artists and the alleged Perfect Fit Content program on Spotify shows, sustainably breaking users' trust in these systems. This paper presents musicspace, an attempt at restoring that trust by letting users directly interact with these abstract embedding spaces. Rather than a ranked feed of opaque suggestions, users are given a navigable map of the full musical embeddings, making regions that ranked systems tend to leave unseen, seen, turning algorithmic recommendation into an interactive, transparent experience explorable on their own terms.

---


### 219. [Can We Linearize Transformers without Training? An Analysis of Random Feature Approximation for Attention Maps](https://arxiv.org/abs/2612.18631)

**<font color=#1a73e8>作者：</font>** Hikari Otsuka, Daiki Chijiwa, Daichi Fujiki 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Linearizing causal softmax attention using random features (RFs) is a promising approach for reducing the computational and memory costs that grow with sequence length in autoregressive models. Since RF approximation replaces the exponential kernel with an inner product of random feature maps without modifying pretrained model parameters, it can in principle enable training-free attention linearization. Nevertheless, existing RF-based linearization methods have struggled to preserve pretrained model performance without additional training. To understand this gap, we theoretically analyze the limitations of approximating the exponential kernel in softmax attention with RFs. We prove that unbiased RF-based linearization suffers from unavoidable kernel-approximation errors that grow exponentially, even under practical input configurations. Furthermore, we empirically validate our theoretical results and investigate how kernel-approximation errors affect downstream task performance in training-free linearization. We find that a small number of unbiased RF-based kernel approximations with large errors can substantially contribute to downstream performance degradation.

---


### 220. [SQuARe: Robust Study-Level Radiology Models from Any Frozen Volume Encoder](https://arxiv.org/abs/2612.18634)

**<font color=#1a73e8>作者：</font>** Lucien Auriol-Delpla, Baptiste Callard, Julien Khlaut 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A radiologist reads all volumes of an MRI or CT study before reporting its findings, such as a tumour or an infarct. However, most medical foundation encoders process a single volume. Extending them to whole studies is hard: the volumes of a clinical study are unregistered and vary in number, their sequences are often missing or mislabelled, and many ways of combining the volumes assume otherwise. While some models pretrained on whole studies encode all volumes jointly, doing so is costly in compute, both in training and at inference. We introduce SQuARe (Study QUery Attentive REadout), a readout that requires neither these assumptions nor joint encoding. A small set of learned queries cross-attends to the tokens of all volumes, each encoded separately, and turns any frozen single-volume encoder into a study-level finding classifier, with no pretraining on whole studies. Across eight encoders, SQuARe outperforms the alternatives on 11 of 13 encoder-dataset pairs, and stays on par or better with missing sequences or few training studies. On brain MRI, SQuARe raises macro AUC over 37 findings from 79.5 with one volume to 89.3 with all patch tokens, above every other readout and even above the study embedding of the same encoder, itself pretrained on whole studies (86.3). SQuARe's gradient-weighted attention highlights the volumes and regions behind each prediction: on expert-segmented lesions, its peak lies inside the lesion in 76% of studies, against 64% for the best alternative. Weights will be released upon acceptance.

---


### 221. [GUTooth: 3D Teeth Segmentation via Geometric Unwrapping](https://arxiv.org/abs/2612.18635)

**<font color=#1a73e8>作者：</font>** Wangyang Xu, Xin Qiao, Chenyou Wan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate 3D tooth segmentation can support orthodontic assessment and digital treatment planning. However, balancing full-arch context, fine boundary details, and computational cost remains challenging for direct 3D and multi-view methods. To address these challenges, we propose GUTooth, which combines single-image prediction with supervision on the original dental surface. Specifically, we introduce Boundary-Relaxed Geometric Encoding (BRGE) to construct a low-distortion normal map of the full arch together with original-surface correspondences. The resulting correspondences further support instance matching and mask supervision at sampled original vertices, reducing the influence of local compression on training. Built on SAM2, the network automatically predicts tooth instances and identities from the normal map. Experiments show that GUTooth outperforms the evaluated methods on Teeth3DS and transfers effectively to 3D-IOSSeg without target-dataset training.

---


### 222. [A Two-Axis Evaluation Metric for Trustworthiness in Sparse Autoencoders for Mechanistic Interpretability](https://arxiv.org/abs/2612.18644)

**<font color=#1a73e8>作者：</font>** Bill Kay, Bhaskarjit Sarmah, Stefano Pasquali  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Sparse autoencoders (SAEs) supply \emph{reason-codes}: the justifications an agentic system attaches to an automated decision, which in regulated settings a model-risk analyst must validate. Current U.S.\ model-risk guidance asks for \emph{interpretability measures} in validation and concedes that a deployer may never receive the vendor's code, data, or methodology. We make two axes of reason-code trustworthiness operational and \emph{source-free}, needing no ground-truth feature dictionary. Axis~1 asks whether an input is \emph{in scope} for the SAE, read from label-free per-input reconstruction metrics. Axis~2 asks whether the surfaced explanation carries the concept that drove the decision: we introduce the \emph{recovery-gap}, the drop in decodability from the full latent code to the surfaced top-$k$, measured on matched pairs differing only in the concept. Auditing a deployed financial tool-selection agent and a public SAE suite, we show the checks are non-redundant: reconstruction is computed on the full code and never inspects the surfaced subset, so encoding fidelity does not constrain selection fidelity. That the blindness bites is an existence result, shown on a single concept: its reconstruction is indistinguishable from the in-distribution reference ($\Delta$ rel\_err $0.0009$, $95\%$ CI $[-0.004,+0.006]$, against a scale reaching $4.12$ off-manifold), yet its four-latent surfaced set decodes it no better than four random latents would. Of five concepts admitted by a pre-registered floor criterion, the check fires on one. Every effect we report carries a confidence interval and, where applicable, a permutation test, and every number regenerates from a tagged baseline. Our axes abut two of the three axes of prior work, which requires supervised feature dictionaries; the third is a distinct requirement we scope rather than claim.

---


### 223. [TREK: Benchmarking Reaction-Level Transition-State Ensemble Recovery](https://arxiv.org/abs/2612.18647)

**<font color=#1a73e8>作者：</font>** Yaotian Yang, Jiangjie Qiu, Zhiyao Luo 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate transition-state generation for a known reactant-product pair does not establish recovery of the alternatives associated with a reaction. Measuring this broader capability requires a benchmark whose unit is the reaction and whose output is a set. We introduce TREK (Transition-state Recovery for Ensemble Kinetics), a benchmark for budgeted TS-ensemble recovery from complete retained reactant and product conformer sets. Constructed from 10,073 Transition1x reactions via GOAT-inspired endpoint exploration, same-level GFN2-xTB source control, and 0.10 Å re-clustering, TREK organizes 1,666 reactions and 19,812 candidate endpoint pairs around 5,793 reference targets: 1,666 original source TSs plus 4,127 newly discovered geometry families. Two controlled tasks distinguish known-pair single-proposal generation from reaction-level recovery with target-blind pair selection and a shared budget. Pair-aware one-to-one matching measures reference recovery, while stagewise decomposition attributes gaps to selection, capacity, and geometry/diversity. Across five generators, leading models achieve 82.8-88.7% known-pair hit rates on source-test reactions at 0.50 Å, alongside 52.5-61.0% complete-set recovery. Selection and geometry/diversity dominate over slot capacity, and candidate deduplication separates single-shot precision from effective exploration. Even the five-model union leaves 352 reactions incompletely recovered despite hitting every reaction at least once. Frozen ORCA/B97-3c and bidirectional IRC audits over 287 reference candidates and 83 stratified model guesses further distinguish structural matching from full-chain physical refinement. The TREK dataset is publicly available at this https URL.

---


### 224. [Risk-Budgeted Action Posterior Matching for Semi-Supervised 3D Medical Image Segmentation](https://arxiv.org/abs/2612.18657)

**<font color=#1a73e8>作者：</font>** Dechen Hao, Jinfu Yang, Shiyu Yan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Three-dimensional medical image segmentation is an important topic in computer-aided diagnosis. However, using unlabeled data effectively with limited annotations remains challenging, particularly for sparse foreground structures and weak boundaries. Existing semi-supervised segmentation methods often assess pseudo-label quality using confidence scores or uncertainty estimates. These scalar criteria provide limited guidance on the different costs of omission and false inclusion. In this paper, we propose Risk-Budgeted Action Posterior Matching (RBAPM), which formulates unlabeled supervision as a class-conditional action decision problem. RBAPM estimates class-conditional action error statistics from labeled data and applies action-specific calibration to the false-inclusion and omission risks. It then infers an action-aware class posterior under a risk budget constraint, using the calibrated false-inclusion estimate to construct the inclusion cost. This mechanism assigns appropriate posterior mass to sparse foreground structures and weak boundaries while suppressing unreliable predictions. We further propose class-balanced posterior matching to supervise the student with the inferred posterior. Voxel weights account for risk estimation uncertainty and reliability, while class balancing reduces the influence of the background and large foreground structures. Experiments on multiple 3D medical image segmentation datasets under different annotation settings show that RBAPM effectively leverages unlabeled data and outperforms the evaluated semi-supervised methods.

---


### 225. [Missing Modality Is Not Vital: Bidirectional Shared-Coordinate Imputation for Robust RGB-IR Detection](https://arxiv.org/abs/2612.18659)

**<font color=#1a73e8>作者：</font>** Chao Dong, Xi Xu, Song-Liang Pan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Conventional RGB-IR detectors benefit from complementary cross-modal information but often degrade dramatically when either modality is missing at inference. To recover a compatible representation pair within a unified detector, we propose Sparse-Coordinate Alignment and Imputation (SCAI). At each fusion scale, RGB and infrared features are encoded using a shared dictionary, producing a coefficient-mass pair for each modality. When both modalities are available, Shared-Dictionary Alignment Fusion (SDAF) fuses the observed pairs through a unified operator. When either modality is missing, Bidirectional Gated Cross-Modal Imputation (BiGCMI) recovers the absent pair from the available modality by predicting its coefficient code and adaptively calibrating the mass. The recovered pair is then fed into the same fusion process, allowing a single detector to handle Complete, Missing-IR, and Missing-RGB inputs without image reconstruction or condition-specific models. Experiments on four public benchmarks show that SCAI remains robust when either modality is missing and approaches dedicated unimodal detectors while preserving strong performance with complete inputs.

---


### 226. [Towards reliable label-free performance estimation under distribution shift](https://arxiv.org/abs/2612.18660)

**<font color=#1a73e8>作者：</font>** Tim Flühmann, Alceu Bissoto, Trung-Dung Hoang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Monitoring the performance of medical image classifiers after deployment is essential for their safe use, but ground-truth labels are rarely available at the required scale. Confidence-based performance estimators address this problem using only the outputs of the deployed model. However, most of them estimate accuracy alone, several are restricted to binary classification, and all of them rely on a relationship between confidence and correctness which may break under distribution shifts. This work presents a framework for label-free estimation of clinically relevant performance metrics under distribution shift that addresses all three limitations above. We extend two confidence-based estimators to the multi-class confusion matrix, which enables label-free estimation of clinically relevant metrics such as precision and recall. We further introduce post-hoc calibration methods tailored to confusion-matrix estimation, which match the calibrated probabilities to the distribution of true labels within each predicted class. We evaluated the estimators under prevalence and acquisition shifts in binary chest-radiograph classification and three-class diabetic-retinopathy grading. Under both shifts, all estimators were systematically biased regardless of the calibration method, and accurate aggregate estimates could conceal large class-specific errors. Shift-aware mitigation, namely prior correction under prevalence shift and subgroup-specific calibration under acquisition shift, recovered accurate estimates of both aggregate and class-specific metrics across the evaluated shifts when combined with the proposed calibrators, whereas substantial errors remained with standard calibration. While requiring additional information at deployment time, these shift-aware strategies are necessary to achieve reliable label-free estimates of clinically relevant metrics under distribution shift.

---


### 227. [From Diffusion to Real Time: A Character-Agnostic Recipe for Distilling Audio-Driven Talking-Head Video into Small Autoregressive Avatars](https://arxiv.org/abs/2612.18661)

**<font color=#1a73e8>作者：</font>** Andrija Petrović, Miloš Milićević, Emilija Stevanović 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Audio-driven video diffusion models such as InfiniteTalk produce convincing talking-head video, but they need several GPU-seconds for every second of output and cannot drive an interactive avatar. We present a recipe that distils a few hours of a teacher's renders of one character into a 6.6M-parameter autoregressive step model that generates the full 416x720 frame from speech alone, at about 13x real time on a single GPU and with dozens of concurrent real-time streams per GPU after TensorRT compilation. The recipe is identical for every character and needs no landmarks, no 3D model and no per-character tuning: an autoencoder at 5 latents per second whose encoder sees a five-frame window, head stabilisation, an L1 step model trained free-running, a mouth expert trained with lip-sync and perceptual losses that never re-enters the history, and a reference decoder trained adversarially against discriminators on frozen DINOv3 features. We evaluate on six characters (two studio presenters, two photorealistic synthetic people, a stylised CGI character and an anime character) and compare with open-source lip-sync and talking-head methods. On the four characters trained with the full recipe, lip-sync confidence exceeds the teacher's on every character, and the reference decoder raises facial detail from 0.60 to 0.87 of the teacher's while halving FID. The face-detector-based methods we compare with cannot process the anime character without manual help, whereas the recipe applies unchanged. We also trace uneven motion of the student to dropping teacher frames and encoding keyframes only, and show that a five-frame encoder window at the native 25 fps makes the mouth motion as even as the teacher's. Code and an end-to-end training pipeline accompany the paper.

---


### 228. [Photometric Stereo Prior Boosted Sparse Multi-View Stereo](https://arxiv.org/abs/2612.18683)

**<font color=#1a73e8>作者：</font>** Jilong Zhang, Songyun Yang, Yufei Han 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sparse multi-view stereo (MVS) often suffers from severe artifacts due to the limited number of viewpoints. In contrast, multi-view photometric stereo (MVPS) can recover detailed surface geometry under sparse views by exploiting illumination variations, but its reliance on multi-illumination inputs limits practical use. This paper bridges these two paradigms by converting an MVS input into an MVPS-compatible setting via virtual illumination, enabling photometric stereo priors to enhance sparse-view reconstruction. The proposed two-stage framework first estimates surface bidirectional reflectance distribution function parameters from sparse-view images using an inverse neural rendering module. Based on these estimates, a multi-illumination rendering module synthesizes images under varying lighting conditions, which are processed by a pretrained photometric stereo network to infer detail-rich normal maps. These normals are then used to refine surface material properties and fine-scale geometry. Experiments on synthetic datasets show that the proposed method achieves competitive reconstruction accuracy and obtains the best CD on most tested objects, while real-world qualitative results indicate improved fine-detail preservation compared with the base sparse-view inverse-rendering solution. Code is available at this https URL.

---


### 229. [Mosaic4D: Ray-Anchored 4D Mesh Generation](https://arxiv.org/abs/2612.18685)

**<font color=#1a73e8>作者：</font>** Robin Borth, Matthias Nießner  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating high-quality 4D meshes from video, a key step toward building dynamic virtual worlds, requires a precise correspondence between each frame's image evidence and the generated geometry. Existing 4D generators generate the whole sequence in one canonical box, which costs resolution and quality under large translations and deformations. We introduce Mosaic4D, which generates every frame in its own tight box anchored on the frame's camera rays and solves for the placement of all boxes jointly, so the geometry always projects exactly onto its pixels while the frames exchange information implicitly in latent space. By design, this per-frame conditioning avoids inconsistent feature aggregation, remains valid under deformation, and enables single-image, multi-view and dynamic generation in one unified architecture. We further propose a novel box token from which the model resolves each frame's relative scale, which moves the box along its rays and recovers the object's relative depth; at test time, a ray-anchored box optimization places a tight box around the object. Mosaic4D generates high-quality 4D meshes and sets the state of the art on ActionBench and on our new, more challenging Mosaic4DBench with large deformations. Anchored in the input camera, Mosaic4D also generates 4D scenes by decomposing a single video into its static part and moving objects.

---


### 230. [FluxLoRA: Flux-Limited Dynamical Low-Rank Adaptation under Noisy Pseudo-Labels](https://arxiv.org/abs/2612.18687)

**<font color=#1a73e8>作者：</font>** Hongyang He, Xinyuan Song, Daizong Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pseudo-label errors can affect both the values and the subspaces of low-rank updates of vision foundation models in semi-supervised learning. To alleviate this, we propose FluxLoRA, which treats per-sample gradients as a matrix-valued field in the compact adaptation core. A feature graph and labeled gradient anchors guide nonlinear diffusion, while a separate reliability gate attenuates the residual directions that change the adaptation subspaces. The resulting update is evolved on a low-rank matrix manifold. We establish conditional properties of the diffusion solution and instantaneous residual control, without assuming recovery of clean gradients. We evaluate FluxLoRA on six VTAB tasks with two label budgets each, as well as CIFAR-10 and CIFAR-100 under limited-label settings. On VTAB, the reported V-PET integrations reach average accuracies of 67.1\% with CLIP and 69.4\% with DINOv3, exceeding the strongest baseline averages in our comparison by 6.1 and 4.8 percentage points, respectively. FluxLoRA also improves accuracy on standard image classification benchmarks, including CIFAR-10 and CIFAR-100.

---


### 231. [Artificial Intelligence for Decision Support in Command and Control Systems](https://arxiv.org/abs/2612.18688)

**<font color=#1a73e8>作者：</font>** Johan Schubert, Joel Brynielsson, Mattias Nilsson 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence (AI) is the intelligent behavior displayed by machines. In everyday terms, the term AI is used when machines mimic the cognitive functions that people associate with learning and problem solving. The key issues within AI include reasoning, planning, and learning. In military applications, AI becomes increasingly important in systems used at different military levels, from the combat level to tactical and operational levels. This development has led to decision support systems being used at the battalion and brigade levels. Based on empirical data gathered through structured user-centered activities involving military personnel, this study investigates how AI may be used in command and control systems. We study its use in the intelligence and operations processes. We discuss how AI methods can be used for decision support for processes that provide a common operational picture, use threat analysis to predict enemy actions, and analyze own forces' alternative actions before execution. We conclude that the benefit of AI for the armed forces is that it can deliver critical system support when time is limited or when the number of choices is too large for people to be able to analyze all alternatives. We believe that the side that successfully implements AI in its command and control system can become the best and fastest at analyzing information and as a result can make quicker decisions and gain an operational advantage over its opponent.

---


### 232. [Efficient Online Decision Trees with Rademacher Bounds](https://arxiv.org/abs/2612.18695)

**<font color=#1a73e8>作者：</font>** Kirsten Köbschall, Sebastian Buschjäger, Sascha Mücke 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Decision trees provide an efficient and interpretable approach to non-stationary data streams, but maintaining accuracy under tight time constraints remains challenging. Existing streaming methods rely mostly on heuristic impurity measures and the Hoeffding inequality to trigger splits, ignoring model size and thereby producing excessively deep trees with slow runtime performance. We propose Online Rademacher Trees (ORT), a streaming algorithm that integrates a data-dependent estimate of the Rademacher complexity of binary decision trees into the split decision process. At each arrival of a new instance, ORT evaluates a split by computing an upper bound on the expected generalization error that combines an estimator of (i) the empirical error and (ii) the Rademacher complexity of the tree after the split. A split is performed only when the bound decreases, providing a principled, complexity-aware criterion for structural growth that is motivated by improved generalization guarantees. Experiments on 18 data streams show that ORT matches baseline accuracy when tree size is unconstrained and achieves the best accuracy per node under explicit size budgets, making it particularly suitable when memory, latency, or interpretability requirements constrain tree growth. ORT statistically outperforms Hoeffding splitting on 10 streams while reducing the number of nodes by a factor of 2.83.

---


### 233. [Token-Level Evidential Support Is Linearly Decodable from the Residual Stream](https://arxiv.org/abs/2612.18702)

**<font color=#1a73e8>作者：</font>** Bill Kay, Bhaskarjit Sarmah, Stefano Pasquali  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We replace hallucination detection with a relaxation decidable by construction: for each generated token, was its evidence present in the context, and does the model's internal state reflect that? Each item is a two-part question about a 10-K filing, with the supporting sentence for one part replaced by a length-matched sentence from another filing. The label is exact because we delete it ourselves, and because both parts are answered in one generation, the two classes share prompt, document, question and output. A linear probe on mid-network activations ranks the supported part's tokens above the withheld part's at $0.862$ AUC ($[0.841, 0.882]$ over $493$ answers; pre-set bar $0.70$).
It also localizes: its per-token score recovers the supported part's tokens at an intersection over union of $0.545$, against $0.461$ for next-token entropy, and leads entropy by $0.164$ AUC per token and $0.088$ per part.
Three pre-declared controls and a random-init placebo come out at chance, and two positive controls come out high. One leak is real: a bag-of-words classifier on the answer text separates conditions across answers at $71.8\%$, so the answer-level gate is benchmarked against it. Within one answer the contrast is not recoverable from the generated tokens, and the main result rests on that control.
The probe reads support, not accuracy: answers with evidence present but a wrong value look like correct supported ones. This matters most on long documents, where the model stops flagging the problem itself: padding the document from $300$ to $3{,}200$ tokens cuts its refusal rate from $57.3\%$ to $9.3\%$, while the depth of the signal does not move, refuting a registered hypothesis.
The probe gives a ranking within an answer, not a calibrated score, and a pre-registered locality test failed. All results come from one $4.2$B-parameter model, with the headline replicated on one other.

---


### 234. [Tractable Probabilistic Datalog Using Low-Rank Tensor Factorizations](https://arxiv.org/abs/2612.18704)

**<font color=#1a73e8>作者：</font>** Rik Adriaensen, Jaron Maene, Luc De Raedt  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Probabilistic logic programs offer a principled framework for formal reasoning on probabilistic relations. However, inference corresponds to weighted model counting, which is $\#P$-hard, restricting these programs to small relations. We describe low-rank probabilistic Datalog (LoRaLog), a tractable fragment of probabilistic Datalog that models relations with low-rank Boolean tensor factorizations rather than materializing them fully. We show that inference in a LoRaLog program requires a circuit only linear in the domain size, tightening and extending the previously known polynomial bound of TractOR on rank-$1$ factorizations. We then formalize three limitations of this fragment: (1) the complexity bound remains exponential in the factorization rank, (2) not all logically inequivalent formulas remain distinguishable, and (3) a low-rank program can express only a restricted set of marginal probabilities. We prove that an ensemble of LoRaLog programs combined with a noisy-or improves the first and third limitations compared to the average of rank-$1$ factorizations proposed by TractOR, which only improve the first. Finally, we present experiments on large probabilistic relations that support our theoretical tractability and expressivity results.

---


### 235. [Interactive Exploration of Ornaments on Pre-Columbian Pottery in Augmented Reality](https://arxiv.org/abs/2612.18723)

**<font color=#1a73e8>作者：</font>** Florian Wachter, Stefan Lengauer  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Through technological advancements Virtual Reality and Augmented Reality have been established as popular tools for engaging and immersive setups in both online exhibitions and conventional museums. They allow visitors a direct and immersive interaction with fragile exhibits which are usually only viewable through safety glass. We design and implement a concept which combines an Augmented Reality application with a real world interface in the form of an overview poster. This poster, showing a collection of cultural heritage artifacts organized by their their respective similarities acts as the main interface for object selection and navigation. As we rely on a setup with a Head Mounted Display, the user's hand are free to directly interact with the objects in an intuitive fashion. We reason that this hybrid of an haptic interface paired with purely virtual objects allows for an engaging and immersive exploration process suitable for both novice museum visitors and domain experts. This hypothesis is put to the test through a respective prototype implementation operating on a faceted dataset of Pre-Columbian pottery. Preliminary feedback from pilot testers was predominantly positive and indicates the potential of the setup.

---


### 236. [Faithful Observation-Grounded 3D Mesh Generation via Latent Forcing](https://arxiv.org/abs/2612.18731)

**<font color=#1a73e8>作者：</font>** Jonghoon Lee, Seong Hyeon Park, Byungwoo Jeon 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent 3D mesh generators produce visually compelling assets, yet faithfully reconstructing specific objects from real-world observations remains challenging. A practical mesh generation framework must jointly preserve observed 3D geometry and pixel-aligned appearance from one or more views while plausibly completing unseen regions. However, these observations often serve only as coarse conditioning signals, allowing generated geometry and appearance to deviate from the input. Moreover, existing 3D mesh benchmarks provide limited coverage of realistic scenes and challenging observation conditions needed to assess reconstruction faithfulness in real-world scenarios. To address these gaps, we introduce FORGE3D (Faithful Observation-Grounded 3D Mesh Generation), an observation-faithful mesh generation pipeline, and FORGE3DBench, a benchmark for evaluating observation faithfulness under realistic multi-view conditions. FORGE3D directly encodes geometric and visual observations into the generative latent space through geometry and appearance latent forcing, initializing generation from observed evidence. Applied to a pretrained generator, latent forcing already improves geometric fidelity without additional training, and finetuning with correspondence-aware multi-view attention further improves appearance. FORGE3DBench features more than 300 unique assets across 20 simulated backgrounds with 24 camera viewpoints, encompassing varied object placements, lighting conditions, and occlusions. Across three benchmarks, FORGE3D achieves state-of-the-art multi-view reconstruction performance in both geometry and appearance and improves downstream 6D pose estimation.

---


### 237. [Beyond Multiple Proxies: Bivariate Latent Causal Discovery from Mixed Data](https://arxiv.org/abs/2612.18746)

**<font color=#1a73e8>作者：</font>** Yan Zeng, Zhiqiang Lai, Keli Zhou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Identifying the causal direction between continuous latent variables from purely observational data is a fundamental challenge, particularly in the regime of bivariate mixed data where conventional multi-proxy identifiability conditions collapse. In this paper, we theoretically establish that under non-injective causal mechanisms, the directional asymmetry of the latent generative process leaves a persistent, identifiable footprint in the observed joint distribution, despite the information loss caused by ordinal discrete mappings. In particular, we first propose a bivariate CAusal Latent Mixed Model (CALM). Grounded in the principles of directional dependence, we then develop a novel, nonparametric causal discovery framework. With the derived observable rank representations alongside interval-based error corrections, our CALM approach robustly quantifies and bounds the directional asymmetry without relying on intractable latent density estimation. Extensive experiments on synthetic datasets and real-world benchmarks demonstrate that our method recovers underlying latent causal structures with high accuracy, significantly outperforming SOTA baselines.

---


### 238. [MechAudit: Mechanistic Auditing of Gender Bias in AI-assisted Asylum Adjudication using Sparse Autoencoders](https://arxiv.org/abs/2612.18756)

**<font color=#1a73e8>作者：</font>** Strahinja Klem, Stergios Aidinlis, Noura Al Moubayed  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The integration of automated processing systems into asylum adjudication introduces severe risks of embedding historical prejudices within algorithmic "black boxes". Whilst existing mitigation strategies attempt to mask protected characteristics, they frequently fail to disentangle highly non-linear biases from predictive outcomes, leaving vulnerable applicants at risk of procedural harm. To overcome the auditing limitations of current methods, we introduce Mechanistic Interpretability to AI-assisted administrative adjudication. By applying Batch Top-K Sparse Autoencoders to a BERT model applied on the Asylex corpus of refugee status determinations, we extract highly interpretable representations of the model's internal reasoning. This deep decomposition allows us to construct a targeted vector, known as a steering vector, capable of isolating and inverting gender signals on-the-fly, known as steering. On borderline cases where gender disproportionately influences outcomes, our feature-steering intervention successfully alters gender predictions whilst preserving significantly higher task accuracy than counterfactual baselines. Building on these interventions, we define the Gender-Neutrality Window, the probability range between original and steered predictions. It functions as an automated, auditable metric that clearly flags boundary-crossing predictions requiring mandatory human review. Ultimately, this framework bridges the gap between theoretical AI regulation and practical application, offering a concrete mechanism for statutory compliance and continuous bias monitoring under frameworks such as the EU AI Act.

---


### 239. [Hybrid AI Content Produces a Confidence Accuracy Inversion](https://arxiv.org/abs/2612.18759)

**<font color=#1a73e8>作者：</font>** Omer Eldadi, Gershon Tenenbaum, Nancy J. Cooke 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence generates visual content indistinguishable from authentic material, yet public concern centers on fully fabricated media. We tested whether hybrid content, authentic material with one AI-replaced face, is harder to detect than wholly fabricated content and whether it distorts metacognition. 554 participants classified 27 images and videos (14,958 decisions) as real, entirely AI-generated, or hybrid. Hybrid content was the least detectable: the odds of a correct judgement were less than half those for real content (OR = 0.47). Critically, hybrid content inverted metacognition: type-2 sensitivity fell below chance (AUROC = 0.37); confidence was inversely related to accuracy. Because AI-generated content elicited comparably low accuracy yet preserved metacognition, low accuracy cannot explain the inversion. Partial authenticity, not artificiality, creates a uniquely deceptive metacognitive blind spot.

---


### 240. [Where to Look for Reflection in Writing Tasks: Challenges and Perspectives from a Study on Interactive Story Authoring for Mental Health](https://arxiv.org/abs/2612.18766)

**<font color=#1a73e8>作者：</font>** Sarah Anne Brown  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> My work seeks to investigate the design of interactive digital narrative (IDN) authoring tools to facilitate a process of narrative restructuring and reflection in college students. In this position paper, I discuss two attempts made after a recent study to assess the degree of reflection students experienced when creating nonlinear stories to reflect on a stressful event, and the subsequent challenges that arose in analysis. I propose that reflection during creative tasks, as a deeply internal cognitive process, may best be assessed through the use of proxies tied to the creative activity itself, and discuss what that might look like in the context of narrative restructuring and reflection within an IDN authoring tool. The question I raise for discussion during the RiCE workshop is thus: can engagement with a creative task and its effects on the individual serve as useful proxies for the degree of reflection?

---


### 241. [Failure of Correlation Filters in Selecting Contributing Features](https://arxiv.org/abs/2612.18768)

**<font color=#1a73e8>作者：</font>** Vishwa Vikas  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many practitioners select features by thresholding their correlation with the target. However, a feature may sometimes not cross the threshold even when, after the data is split into partitions (groups), each partition has a correlation above the threshold. This could make us ignore a feature that plays a role in estimating the target. The pooled correlation can even take the opposite sign of every partition. This paper derives a condition for when this happens and experiments with 17 real datasets: 8 features change sign when the partitions are pooled, at every threshold tested, and adding the partition label to a linear model lowers the test error by 1.2 to 3.4 times.

---


### 242. [RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement](https://arxiv.org/abs/2612.18769)

**<font color=#1a73e8>作者：</font>** Lucian Gu, Hugo Liu, Phoenix Yang 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Whether an artificial intelligence (AI) system can learn from its own research experience to become a stronger researcher, and ultimately accelerate its own improvement, is one of the defining open problems of the field. As frontier agents begin executing long-horizon machine learning and scientific workflows, turning self-improvement (SI) and recursive self-improvement (RSI) from speculation into empirical science has become a central challenge. Yet existing evaluations leave a major blind spot: autonomous research benchmarks freeze the agent and grade only a single task outcome, whereas agent self-evolution benchmarks rely on short, simplified tasks that neither reflect real research complexity nor test whether gains transfer or compound. We introduce RSI-Compass, an open, extensible evaluation framework and benchmark suite for measuring autonomous research, self-improvement, and recursive self-improvement under leakage-free controls. Evaluating six frontier research systems and three distinct self-evolution paradigms uncovers three main findings: (i) no single frontier system dominates across AI systems and scientific discovery; (ii) outer-loop self-improvement reliably boosts long-horizon research, enabling a mid-tier agent to rival or surpass stronger static frontier systems; yet (iii) naive evolution is brittle, as aggressive updates trigger negative transfer when target models scale up and harness gains attenuate across environments. Built to be plug-and-play and algorithm-agnostic, RSI-Compass provides open tasks, verifiable containers, and a live leaderboard for researchers building and benchmarking the next generation of self-improving agents. Code: this https URL

---


### 243. [Resolvent-Preconditioned Conformal Prediction for DeepONet Surrogates of Stochastic Partial Differential Equations under Distribution Shift](https://arxiv.org/abs/2612.18771)

**<font color=#1a73e8>作者：</font>** Huy Hoang Le, Kim-Anh Nguyen, Guang Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We propose a physics-residual conformal prediction framework for Deep Operator Network (DeepONet) surrogates of stochastic partial differential equations under distribution shift. Data-driven conformal wrappers lose coverage when shifted errors exceed training-range cutoffs, whereas raw residuals amplify high-frequency oscillations and mix forcing with bias. Assuming known forcing metadata, we precondition equation residuals with a constant-coefficient Poisson resolvent via the discrete sine transform, integrating twice spatially to track solution error in energy space without out-of-distribution solution labels at deployment. Pairing this resolvent with a moment-decoupled DeepONet and last-layer Laplace variance separates aleatoric scatter from epistemic error without ensembles, while optional weak-form Galerkin updates refine sparse-sensor predictions. We prove two-sided energy equivalence for elliptic diffusion, bound reconstruction and nonlinear perturbations, and establish finite-width bands, finite-sample marginal validity for unweighted exchangeable calibration, and drift-dependent bounds for similarity-weighted calibration under explicit assumptions. Across elliptic, cubic, two-dimensional, geological (20-seed confidence intervals), and 5-seed parabolic benchmarks, the proposed DeepONet configurations maintain near-nominal to conservative field-level coverage where standard conformal baselines collapse. On one-dimensional linear diffusion, they achieve up to 3.5-fold lower Winkler scores than coverage-compliant baselines. Five-seed ablations also identify limits under extreme sensor aliasing, forcing misspecification, and aggressive posterior contraction.

---


### 244. [ALARMS: A Cognitive Multi-Agent Framework for Human-AI Symbiosis in Surveillance Decision-Making](https://arxiv.org/abs/2612.18773)

**<font color=#1a73e8>作者：</font>** Dominique Verdejo, Eunika Mercier Laurent, Bernard Riera  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Despite cognitive limits in surveillance (vigilance decrement, signalnoise overload), current AI prioritizes automation over symbiosis, exacerbating deskilling, automation bias, and out-of-the-loop effects in high-stakes monitoring environments. Grounded in psychological modeling, we propose ALARMS (Analysis, Locutor, Anticipation, Risk Manager, Simulation)-a modular multiagent framework mapping Endsley's Situational Awareness (SA) levels and IDA macrocognition to specialized agents, while also drawing on Signal Detection Theory (SDT) and vigilance research. Each agent is formally mapped to a specific cognitive function: situation reconstruction (Analysis-SA Levels 1-2), cognitive mirroring and natural-language explanation (Locutor-SA Level 2), weak-signal and absence-of-normality detection (Anticipation-SA Level 3), probabilistic risk and decision support (Risk Manager-IDA decision stage), and scenario-based operator training (Simulation). Human-AI collaboration is operationalized through an explicit six-step interaction cycle and four measurable collaboration quality dimensions (SA gain, workload, trust calibration, task performance). ALARMS augments operators via cognitive mirroring, preventing deskilling and automation bias. Three domain scenarios (urban/transport, cybersecurity SOC, industrial SCADA) demonstrate the framework's humancentric design principles and serve as evaluation vehicles, with projected reductions in false-alarm rates (up to 40%), vigilance-sustained performance improvements (15-20% per training session), and significant reductions in detection latency and diagnosis error rate. These results suggest that cognitively grounded multi-agent architectures can shift surveillance AI from opaque oracle to symbiotic partner, preserving operator agency and long-term expertise. .

---


### 245. [Causal Effect Identifiability in Linear Structural Causal Models with Cycles](https://arxiv.org/abs/2612.18781)

**<font color=#1a73e8>作者：</font>** Arefe Boushehrian, Saber Salehkaleybar, Negar Kiyavash  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the identifiability of direct causal effects from observational data in linear structural causal models with directed cycles. Whereas most existing identifiability results focus on acyclic models, this work addresses the cyclic setting. We first consider fully observed models with independent, non-Gaussian exogenous noises. We establish necessary and sufficient graphical conditions for global identifiability and provide a complete characterization of the direct causal effects that remain identifiable when the full model is not. We then extend our analysis to models with latent variables. We derive sufficient conditions for generic identifiability and characterize the identifiable direct causal effects. Finally, for Gaussian models, we show that even a single directed cycle generically results in non-identifiability. In particular, outside a measure-zero parameter set, infinitely many distinct edge-weight assignments with the same graph structure induce the same observational distribution under suitable choices of the noise variances.

---


### 246. [A Transformer-Based Architecture for Reinforcement Learning in Tales of Tribute](https://arxiv.org/abs/2612.18784)

**<font color=#1a73e8>作者：</font>** Dominik Budzki, Jakub Kowalski  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Collectible Card Games (CCGs) are challenging environments for Artificial Intelligence due to hidden information, stochastic card draws, large action spaces, and long-term strategic dependencies. This paper presents the reinforcement learning agent for CCG that employs a transformer-based architecture to reason over embedded representations of game states and legal actions. Our experimental domain is Scripts of Tribute, a computational framework used in the Tales of Tribute AI Competition, organized annually with the IEEE Conference on Games. Experimental results show that our agent outperforms previously published purely neural-network-based agent for this game, and achieves competitive performance against strong search-based agents. This indicates that transformer-based reinforcement learning is a promising direction for Tales of Tribute and similar CCG environments.

---


### 247. [What Can Machine Learning Learn About Bitcoin's Next-Day Direction?](https://arxiv.org/abs/2612.18797)

**<font color=#1a73e8>作者：</font>** Wirachapong Suwanphibun, Shivesh Prakash, Xin Yang Soo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We forecast the sign of Bitcoin's next-24-hour return every hour, using 25 causal price, volatility and order-flow features from Binance spot data. We compare 20 supervised learners from eight families: penalised logistic regression, discriminant analysis, nearest neighbours, linear and kernel SVMs, a single tree, bagged and boosted trees, multilayer perceptrons and a GRU. We also include AR, Kalman-filter, $k$-means and momentum baselines. Every model is tuned with the same budget inside a purged quarterly walk-forward over 2019--2022 (development). The frozen protocol is then run once on 2023--2026 (final out-of-sample). Directional skill is small and fragile. Pooled test AUCs lie between 0.49 and 0.54, accuracy is at most 52%, and no model beats a constant forecast in log loss. The best development model, an RBF SVM (AUC 0.539), falls to 0.503 out of sample. Flexible learners reach in-sample AUCs of 0.7--1.0 yet do no better than a ridge logit or a one-variable momentum rule. Diagnostics locate the problem. Out-of-sample AUC is flat in model complexity once trees are averaged, and validation blocks are too noisy for hyperparameter search to help. Most remaining error comes from a drifting share of up-days that no model forecasts. A weak within-quarter ranking signal is nevertheless real: ridge and extra-trees AUCs each exceed 0.5 in 28 of 32 quarters. An expanding training window raises out-of-sample AUC by 0.02--0.03 by fixing the level. The same features predict 1- and 4-hour direction much better (AUC 0.54--0.56, above 0.5 in every quarter), so the learners work and the 24-hour signal is faint. Funding-rate, ETH and open-interest data add nothing. Features from a neural change-point detector trained on simulated breaks add nothing either, as inputs or inside a meta-labeling gate, where they perform like five columns of random noise.

---


### 248. [Compact Crack Skeletal Graph Vectorization via Learned Structural-Node Localization for Engineering Analysis](https://arxiv.org/abs/2612.18799)

**<font color=#1a73e8>作者：</font>** Qingyu Xian, Weiqin Jiao, Liao Jian  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Crack masks provide useful pixel-level evidence for infrastructure inspection but do not explicitly encode geometry and topology for downstream engineering analysis. Existing graph-based workflows extract crack skeletons and convert them into graphs, but these graphs often inherit skeleton-pixel density, causing node redundancy and increased processing and storage costs. Heuristic simplification reduces this redundancy, but its compactness-fidelity balance requires careful parameter tuning. To address these limitations, we propose a learning-based framework for compact crack skeletal graph vectorization by formulating structural-node localization as learned sparse-structure prediction. A Mamba-based multi-branch network jointly predicts a crack mask, a skeleton mask, and a structural-node heatmap. The latter two are integrated through deterministic construction to produce compact vectorized skeletal graphs. The graphs are enriched with topological attributes and engineering measurements to form persistent, queryable records. On the CrackSeg9k benchmark, our method reduces node count by about 92-94% relative to representative dense graph baselines while achieving the lowest Chamfer distance and relative length and width errors with high topological fidelity. The graph records reduce record-generation time by 39.4% and storage by 91.8% relative to the strongest competing results. Controlled comparisons show reduced sensitivity to manually tuned simplification parameters. AutoCAD and QGIS demonstrations further show that the graph records support attribute inspection, severity assessment and visualization, and object querying. Overall, this work shifts crack graph construction from heuristic simplification toward learning-based structural abstraction and bridges visual crack perception with interoperable engineering analysis workflows.

---


### 249. [Exact-Geometry Retrieval of Mechanical Parts from B-rep CAD Files](https://arxiv.org/abs/2612.18809)

**<font color=#1a73e8>作者：</font>** Vidit Bhatnagar, Jayanta Basak, Debashis Guha  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When a part's exact geometry is not available, because the file is a mesh, or the user has a photograph, a screenshot or a 3D scan, a CAD library can only be searched by how parts look. We ask how far open image encoders go at this without any training, using a benchmark with known answers built on a 400-part library and on public real data. The retrieval method is deliberately simple and close to OSCAR's: render every library part, embed the renders with a frozen encoder and rank parts by their best-matching view; the contribution is the benchmark and what it shows. Unseen views drawn like the library reach the top five 93--97\% of the time (chance 1.25%), but pictures from another renderer only 38--63%, and the gap is mostly a viewpoint gap: edge-on views, which the library never shows, score 17--37\%. Rendering the library from 30 angles in two styles adds 15--22 points for unseen angles, yet a renderer that drew none of the library still costs 25 points on rotated parts. Pictures carry no scale, so size has to come from CAD facts: a rough size of the part lifts pictures from unseen angles to 97\% top five. Without training, 92% of real T-LESS objects find their part in the top five among the dataset's 30 parts (chance 16.7%) and 81--84% among 430 parts; 84\% do when an open-vocabulary detector boxes them in cluttered photographs; 90\% of real Topex photographs find their part, and 29 of 30 real 3D scans do once a size measured on the scan narrows the library, a feasibility test on 30 objects. Saying ``no close match'' remains open: SigLIP~2's top score separates absent parts at an AUROC of 0.90, a learned combination 0.94, and fusing encoders by rank drops it to 0.77. Every number is traceable to a stored run, with paired tests for the main comparisons.

---


### 250. [Finding CAD Parts from Pictures: A Training-Free Benchmark of Open Image Encoders](https://arxiv.org/abs/2612.18818)

**<font color=#1a73e8>作者：</font>** Vidit Bhatnagar, Jayanta Basak, Debashis Guha  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When a part's exact geometry is not available, because the file is a mesh, or the user has a photograph, a screenshot or a 3D scan, a CAD library can only be searched by how parts look. We ask how far open image encoders go at this without any training, using a benchmark with known answers built on a 400-part library and on public real data. The retrieval method is deliberately simple and close to OSCAR's: render every library part, embed the renders with a frozen encoder and rank parts by their best-matching view; the contribution is the benchmark and what it shows. Unseen views drawn like the library reach the top five 93-97% of the time (chance 1.25%), but pictures from another renderer only 38-63%, and the gap is mostly a viewpoint gap: edge-on views, which the library never shows, score 17-37%. Rendering the library from 30 angles in two styles adds 15-22 points for unseen angles, yet a renderer that drew none of the library still costs 25 points on rotated parts. Pictures carry no scale, so size has to come from CAD facts: a rough size of the part lifts pictures from unseen angles to 97% top five. Without training, 92% of real T-LESS objects find their part in the top five among the dataset's 30 parts (chance 16.7%) and 81-84% among 430 parts; 84% do when an open-vocabulary detector boxes them in cluttered photographs; 90% of real Topex photographs find their part, and 29 of 30 real 3D scans do once a size measured on the scan narrows the library, a feasibility test on 30 objects. Saying ``no close match'' remains open: SigLIP~2's top score separates absent parts at an AUROC of 0.90, a learned combination 0.94, and fusing encoders by rank drops it to 0.77. Every number is traceable to a stored run, with paired tests for the main comparisons.

---


> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-286](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
