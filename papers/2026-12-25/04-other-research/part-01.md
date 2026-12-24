# 📦 其他研究 | 2026年12月25日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

---

### 1. [PULSE: Real-Time Flagging of Patch-Induced Stop-Sign Misses in Autonomous Vehicles](https://arxiv.org/abs/2612.37756)

**<font color=#1a73e8>作者：</font>** Tahmid Hasan Sakib, Abhijeet Solanki, Syed Rafay Hasan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Autonomous vehicles rely on camera-based object detectors to find stop signs, and a printed adversarial patch can hide a sign from the detector for long enough that the vehicle does not stop. Defenses that remove the patch are too slow to run on every frame of an embedded computer, so recent work runs them only when a low-cost trigger suspects an attack. We show that a fixed trigger does not transfer reliably across object detectors. It raises false alarms in 93% of clean runs with one detector and flags at most 5% of patched runs with four others. We therefore propose PULSE, a trigger calibrated using clean runs from the detector in use. PULSE uses these runs to model normal detector behavior. At runtime, it accumulates missed detections and frame-to-frame changes in confidence to flag abnormal missed detections of the sign. It needs no attack data and no additional neural network, and it costs 23 microseconds per frame. On five object detectors in the CARLA simulator, PULSE keeps the false alarms at or below 5%. After calibration at three new signs, the PULSE fallback reduces stop-line violations from 42% to 25%, while a simpler rule calibrated on the same clean runs leaves 40%. On a small-scale vehicle (QCar2), the vehicle stopped at all 20 black- and white-patched signs in 10 runs with the fallback on, while all three black-patch runs with the fallback off failed. Our patches cover part of the sign or were optimized for another detector, and the thresholds must be fitted again for each detector, site and session.

---


### 2. [Emergence of a minimal world model in model-free agents -- shaped by the body it helps regulate](https://arxiv.org/abs/2612.37772)

**<font color=#1a73e8>作者：</font>** Mathis Immertreu, Achim Schilling, Thomas Kinfe 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Animals remember where they found water and return when thirsty. Such behaviour requires integrating information about the external world and the body's internal state. Whether model-free reinforcement learning agents spontaneously develop such interacting representations remains largely unexplored. We probed and edited the recurrent state of agents trained to survive in a partially observable multi-agent environment under a homeostatic reward. The state encoded the agent's bodily condition, position, recent path and out-of-view resources. Removing the encoded path disrupted forward movement, while rotating it redirected movement. Weakening the representation of a familiar water source reduced the likelihood of drinking there next. Conversely, perceived thirst accelerated returns to remembered water, and perceived need increased the persistence of spatial memories even under identical external observations. Model-free reinforcement learning can thus give rise to a minimal world model that supports bodily regulation and is itself shaped by the needs it helps satisfy.

---


### 3. [EverMem: Online Updating and Evolving World States for Long Video Generation](https://arxiv.org/abs/2612.37775)

**<font color=#1a73e8>作者：</font>** Yukai Shi, Xiaohang Zhan, Soo Ye Kim 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-video generation requires a persistent world state, meaning that previously realized changes should be preserved, while ongoing dynamic processes should evolve even when they are not observed. However, maintaining both behaviors is challenging. Previous memory schemes such as keyframe memories entangle subject states within historical observations, while global references lack updates from generated outcomes. In this paper, we introduce EverMem, an online world-state memory framework that integrates observed changes and off-screen evolution for multi-shot long-video generation. Specifically, a graph memory organizes visual references and textual states for characters and scenes, along with their relationships. It is updated online after each new clip is generated, selectively refreshing or retaining these states. Meanwhile, agent-guided auxiliary video rollouts advance the off-screen world while it remains unobserved. Subsequent clips are then conditioned on world states that incorporate both visible states and off-screen evolution. To evaluate this behavior across repeated scene visits, we further introduce Revisit-Bench, comprising 64 narratives and 768 shots. Extensive experiments demonstrate improved cross-scene consistency and state maintenance over other baselines.

---


### 4. [Painter's GS: Progressive Residual Learning for Gaussian Splatting](https://arxiv.org/abs/2612.37777)

**<font color=#1a73e8>作者：</font>** Jongyoon Kim, Hyunbae Kim, Jungdam Won  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) has become a widely adopted framework for novel view synthesis, offering real-time rendering with high reconstruction quality. However, a single set of Gaussians often leaves residual errors in view-dependent appearance, fine details, and the global brightness and color of the image. We present Painter's GS, a multi-layer framework that builds on any Gaussian splatting method and progressively reconstructs scenes from coarse structure to fine details. Inspired by the Painter's Algorithm, our method keeps each layer as a separate set of Gaussians. Each layer is rendered in its own pass and composited in image space, so a new layer is not occluded by the preceding layers and can focus on their residual errors. To effectively learn these residuals, we introduce an MLP-based color correction module with a zero-centered sigmoid activation and an error-driven Gaussian initialization strategy. Extensive experiments across multiple benchmarks demonstrate that our framework consistently improves diverse Gaussian splatting backbones without additional training iterations, establishing state-of-the-art performance.

---


### 5. [When Decodable Grid States Fail to Compose](https://arxiv.org/abs/2612.37803)

**<font color=#1a73e8>作者：</font>** Zhiyuan Tao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can a model compute the right intermediate result and still fail to use it? Models often struggle to combine operations they have learned individually. We investigate where these failures arise in Transformers that execute sequences of operations on synthetic grids. On previously unseen pairs of familiar operations, the model's own output head recovers the correct intermediate grid in 98.2% of trials, yet final accuracy is only 43.5%. We freeze the model and feed its intermediate prediction back through the original input encoder. This simple intervention raises final accuracy to 81.9%, close to what the model achieves when given the correct intermediate grid. In separate training experiments, we find that learning to transform continuous hidden states also improves composition without requiring explicit intermediate predictions. Our findings reveal a gap between the information a model can decode from its intermediate states and its ability to use that information in subsequent computation.

---


### 6. [A Tell Is Not a Cartel: When Informative Prices Look Like Algorithmic Collusion](https://arxiv.org/abs/2612.37828)

**<font color=#1a73e8>作者：</font>** Rohan Pandey, Shree Murthy  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When one pricing algorithm knows more about demand than its rival, its prices can reveal what it knows. It is tempting to conclude that the algorithms coordinate by signalling: the rival's price becomes informative about demand, and profits fall when the signal is scrambled. We test this account with deep reinforcement learners in a continuous-time logit duopoly. We first prove that competitive prices pass through at most one fifth of a demand shift, while joint-monopoly prices pass through at least twice as much as competitive ones, and that short-sighted competitors leave the same informational traces as signalling firms. We then train zero-patience twins, which cannot collude by construction. They show more information in the uninformed firm's price than patient learners ($0.78$ against $0.45$ nats) and broadly similar losses under scrambling, while earning less than competitive profits. Replacing only the price the rival sees, and not the price customers pay, changes the collusion index of finished policies by about $0.02$ or less in our baseline markets. The profit advantage of one-sided information is itself fragile: it is significant at all five noise levels in our main grid, but falls from $0.29$ to $0.04$ when one of them is repeated on fresh seeds, and it never reliably exceeds that of shared information. A placebo signal leaves open whether information matters during learning. On their own, informative prices are not evidence of collusion, and tests for signalling need a control that cannot collude.

---


### 7. [Fine-tuning versus fusion for adapting SAM 3 to plant segmentation with few labelled images: a controlled comparison on six datasets](https://arxiv.org/abs/2612.37845)

**<font color=#1a73e8>作者：</font>** Mehran Tarif, Fatemeh Moradi, Marcello Militello 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A segmentation model for a new crop often has few labelled images. With SAM 3, a foundation model that segments concepts from text prompts, two routes are open: fine-tune SAM 3 on the labelled images, or keep it frozen and average its output with the output of a small network trained on them. We compared the two routes on five public datasets of crops, vegetation and flowers, on which the fusion was developed, and on a new top-view greenhouse dataset of ranunculus, labelled by correcting automatically generated masks, with 1 to 50 labelled images and five random draws each. Accuracy was the intersection over union (IoU) on held-out images. Fine-tuning was repeated three times, and a difference counted as robust only if it held in every run. Neither route was better everywhere: of 28 dataset and support-size combinations, 13 robustly favoured fine-tuning and 9 favoured fusion, including all support sizes on the greenhouse data (without a post-hoc safeguard, 14 and 8; resampling draws too, 12 and 7). Fusion gained over its two parts mainly when the small network was about as accurate as zero-shot SAM 3. Combining the fine-tuned SAM 3 with the small network was often better than either route (secondary, single run). A rule that picks a route by cross-validation on the labelled images was, on average, not worse than always fine-tuning and better than always fusing, but not better than fine-tuning. The findings concern binary plant and flower segmentation. The dataset, code and per-image IoU values are released.

---


### 8. [PAVE: Prompt-Aligned Video Exploration via Training-Free Inpainting-to-Video World Model](https://arxiv.org/abs/2612.37847)

**<font color=#1a73e8>作者：</font>** Cheng Yang, Chen Shi, Li Jiang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating explorable photorealistic worlds that faithfully follow text instructions while remaining consistent over long camera trajectories is essential for interactive world generation. Explicit 3D methods coupled with inpainting offer strong geometric grounding, camera control, and control over newly synthesized content, but often accumulate rendering artifacts and appearance inconsistencies as the world expands. Video diffusion models produce realistic and temporally coherent transitions, yet provide limited control over the content and spatial layout of newly revealed regions. We formulate multi-segment text-guided world generation and present PAVE, a training-free framework that bridges text-guided image inpainting and a frozen video world model through virtual 3D anchors. For each camera-motion segment, an inpainting model synthesizes prompt-specified content in a coverage-guided target view. We align the completed view with the current reconstruction, lift newly authored regions into a posed RGB-D virtual anchor, and reproject the anchor along the trajectory to guide video generation. For long-horizon exploration, generated observations are incrementally registered into a persistent global 3D map, complementing the video model's native short-range memory with a reusable world representation for subsequent generation and revisitation. On the photorealistic split of WorldScore-Static, PAVE raises Object Control from 53.50 to 88.12 over the same video backbone. In 81 multi-segment rollouts with static objects, PAVE improves insertion and retention at the cost of lower photographic consistency. Tracking individual objects shows a larger advantage over FantasyWorld during continued exploration than on return visits.

---


### 9. [OAPC: Structured Multi-Agent Coordination for Scalable Cooperative Edge Caching](https://arxiv.org/abs/2612.37849)

**<font color=#1a73e8>作者：</font>** Chao Liang, Ning Yang, Yibo Liu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Cooperative edge cache replacement is difficult to scale because growing content catalogs expand local replacement choices, while overlapping coverage couples the decisions of multiple base stations. Modeling each cache-enabled base station as a decision-making agent, this paper presents Overlap-Aware Parallel Caching (OAPC), a structured policy for scalable multi-agent cache replacement. A shared agent--file encoder combines cache availability with demand observations over multiple time windows to inform future-oriented decisions. File-wise attention aggregates information across overlapping agents to account for complementary and redundant content. A parallel conditional pointer decoder generates feasible replacement actions without enumerating joint choices, supporting low-latency inference. Experiments on eight benchmark scenarios show that OAPC achieves the highest or near-highest cooperative cache hit rate across all tested settings. At large scale, it improves the hit rate over the strongest baseline in each scenario by 3.45--4.24 percentage points and achieves lower inference latency than these baselines. Joint decisions remain within single-digit milliseconds across the large-scale benchmarks. In addition, extensive zero-shot experiments demonstrate that the frozen OAPC policy maintains competitive performance across a broad range of unseen network and demand configurations, without requiring any retraining.

---


### 10. [Order or Not: TabPFN in Mixed-Variable Bayesian Optimization for Engineering Design](https://arxiv.org/abs/2612.37870)

**<font color=#1a73e8>作者：</font>** Christophe Hatterer, Rosen Ting-Ying Yu, Faez Ahmed  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Bayesian optimization (BO) uses surrogate models to reduce the number of expensive evaluations in engineering design. These problems combine continuous geometry with ordered catalog levels or unordered material and component choices, but the benefit of pretrained tabular surrogates in these mixed spaces remains unclear. We compare frozen TabPFN and Gaussian process (GP) surrogates across 13 configurations on 33 analytical benchmarks: 8 ordinal engineering, 4 new categorical engineering and 21 synthetic problems. The categorical engineering constructions add material, cross-section or head-type choices to established design formulations. Each configuration is evaluated with 10 seeds and 200 sequential evaluations after initialization, using plain, trust-region or HEBO search. We assess the recorded benchmark penalty responses through shared empirical targets, paired final responses and problem-level uncertainty. Under plain search, TabPFN reaches the ordinal engineering target in 43 of 80 runs, compared with 25 for GP, and finishes with a lower response in 50 paired runs, versus 6 GP wins and 24 ties. Within HEBO, the corresponding target counts are 62 and 50, although the advantage depends on target construction and problem composition. On categorical engineering, each HEBO configuration improves the final response over its plain counterpart in 38 of 40 runs, while the surrogate preference remains unresolved. These results identify where TabPFN helps on the tested suite and show why surrogate choice must be assessed together with the search configuration. The benchmark constructions and evaluation protocol support further mixed-variable engineering comparisons.

---


### 11. [Neural Cellular Automata for Combinatorial Optimization](https://arxiv.org/abs/2612.37874)

**<font color=#1a73e8>作者：</font>** Idriss Malek, Abdessalam Ed-dib  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Popular heuristics for solving combinatorial optimization problems on graphs, such as greedy descent, simulated annealing, and Langevin-based samplers, often rely on local search and sampling methods. These methods use hand-designed rules to explore the space of feasible solutions. In contrast, neural solvers learn a distribution over the space of feasible solutions, with the goal of assigning more mass to low-energy samples. However, they do not consistently outperform strong sampling methods and can show a significant decrease in performance on unfamiliar graph families. In this work, we investigate whether a learned neural local rule can compete with both traditional heuristics and neural solvers while also transferring to unseen graph families. We introduce Neural Cellular Automata for Combinatorial Optimization (NCA-CO), in which each variable updates its state based on its neighbors' states using a small neural network shared across the graph. To train this neural rule without labels, we optimize the expected objective value at the end of a multi-step rollout, allowing worsening moves that contribute to a lower final energy. Across seven benchmarks, NCA-CO achieves the best or joint-best result in 20 of 21 time-matched comparisons with the baselines. The learned rule also transfers better to unseen graph families than other neural solvers. Code and pretrained models: this https URL

---


### 12. [MathStack-DE: A Natural-Language and Symbolic Mathematics Corpus with Executable Grading](https://arxiv.org/abs/2612.37875)

**<font color=#1a73e8>作者：</font>** Fahad Deshmukh, Lucy Weggler  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Most mathematical-reasoning benchmarks pair a static question with one reference answer. Computer-aided assessment encodes more: randomized parameters give one question many versions, typed answer fields restrict what can be submitted, and question-specific rules, not a single key, decide equivalence, partial credit, and feedback. Flattening this structure discards the grading contract. We introduce MathStack-DE, a corpus of 2,403 German questions covering university mathematics and numerics courses. Its 1,604 STACK questions, written for computer-aided assessment, retain their executable templates; 1,603 have typed answer fields, teacher answers, and Potential Response Trees, so responses can be graded by replaying the authored contract. Of these 1,603, 45.9% structurally encode logic beyond one all-or-nothing algebraic-equivalence test per answer field, and 152 explicitly encode partial-credit scores. It adds a 271-concept vocabulary, supervised baselines, and 252 generated worked solutions that passed release criteria. Corpus-scale model-generated labels reach 65.8% design-weighted micro-F1 on the 140-question probability sample of a blind 200-question expert reference annotated by the vocabulary author. Across four instances of 60 randomized questions, five model profiles attain STACK full-credit rates of 77.5-95.0%; under the prespecified output format, two similarly scoring profiles differ in their mixtures of gradable non-full-credit responses and invalid outputs.

---


### 13. [COCO-HITL: Benchmarking Multi-Label Annotation Workflows and Iterative Learning under Instance-Dependent Noise](https://arxiv.org/abs/2612.37877)

**<font color=#1a73e8>作者：</font>** Michał Choiński, Marc Oliu, Arnau Barrera 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human-in-the-loop (HITL) annotation workflows underpin large-scale dataset construction, evolving datasets through repeated cycles of progressive labeling and correction. Yet existing noisy-label benchmarks are largely static, single-round snapshots, leaving this dynamic process (how a model and its training set co-evolve as labels are progressively added and corrected) largely unbenchmarked. This limits research on real-world HITL systems where models evolve alongside continuously improving datasets. We present COCO-HITL, a framework for simulating multi-label annotation workflows with error correction, in which every image carries aligned clean, noisy, and corrected labels at each round. To model more realistic noise, we introduce four empirically motivated error mechanisms (semantic similarity-based confusion, contextual hallucination, multi-factor instance-dependent omission, and predictive-confidence factors) that correlate injected errors with intrinsic visual, spatial, and semantic object properties. We release several benchmark datasets spanning noise severity levels (low, moderate, high), iteration schedules, and multiple rounds of labeling and correction. Baseline experiments in multi-label image classification show how this structured, instance-dependent noise interacts with iterative training and diverges from unstructured random noise, and ablations over the correction policy and error-generating mechanisms characterize how each shapes label quality and error persistence over iterations. COCO-HITL thus supports two complementary uses: benchmarking HITL process design (detection, flagging, and correction policies) via its configurable framework, and benchmarking iterative learning, such as warm-starting and noise-robust retraining, on its released datasets.

---


### 14. [Rethinking Abstraction in AI](https://arxiv.org/abs/2612.37879)

**<font color=#1a73e8>作者：</font>** Filip Ilievski, Zeynep G. Saribatur, Claus-Christian Carbon 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As AI systems, especially foundation models, become societally impactful agents, understanding their abilities and shortcomings becomes increasingly important. Today's statistical AI often learns patterns that fail to generalize to novel contexts, prompting renewed interest in abstraction. We argue that abstraction remains a key challenge for AI meant to empower users reliably, and that progress requires critically examining what abstraction entails. Specifically, four aspects that current AI leaves implicit should become explicit objects of modeling and evaluation: the levels at which abstraction operates, the purpose that selects among them, the ambiguity that keeps alternative interpretations open, and the interaction through which abstractions are revised. We view abstraction as a process of representational reorganization in which levels are constructed and invoked in context. Its purposes range from generalization and problem solving to explanation, communication, and creative exploration, and each goal shapes what an abstraction must preserve. Ambiguity plays a productive role, signaling where an abstraction can be further reified or contextualized. Finally, abstraction is abductive: it proposes, tests, and revises hypotheses about what matters, and interaction with others supplies the surprises and challenges that drive this revision. These observations point to a vision for AI that abstracts, requiring taxonomies of abstraction levels, new evaluation approaches, and methods that abstract productively in human-AI collaboration.

---


### 15. [Motion Boundary Detection with Pooled Global Context: Early Exit and Continual Learning on CompMo](https://arxiv.org/abs/2612.37880)

**<font color=#1a73e8>作者：</font>** Andreas Hirnsperger, Bertram Taetz  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study TA-HRM, a fast-slow architecture with pooled global attention for detecting semantic boundaries in 3D motion. On CompMo, a fixed one-cycle exit was fastest on the same multidepth-supervised backbone and nearly matched the best deployable test F1@5 in both full-sequence and final-stage continual evaluation. Neither the learned halt-continue head nor a confidence rule showed a clear F1 gain over one cycle in paired test-sequence resampling. With frozen weights and the same decoder, overlapping attention windows improved the local Transformer from 0.8096 to 0.8162 IID F1@5 and raised recall near the original window edges, at about 31% higher forward latency. In shared-output domain-incremental evaluation, the window midpoint alone achieved 0.400 macro-F1@5, highlighting a positional prior in the annotation-defined task.

---


### 16. [Reparameterizing Hybrid Markov Logic Networks to handle Covariate-Shift in Representations](https://arxiv.org/abs/2612.37893)

**<font color=#1a73e8>作者：</font>** Anup Shakya, Abisha Thapa Magar, Somdeb Sarkhel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We utilize Hybrid Markov Logic Networks (HMLNs) to combine embeddings learned from a Deep Neural Network (DNN) with symbolic relational knowledge. Since a DNN may not always learn optimal embeddings, we develop a mixture model to reduce variance in the HMLN parameterization. Further, we perform inference in our model that is robust to covariate shifts that may occur in the DNN embeddings by reparameterizing the HMLN. We evaluate our approach on Graph Neural Networks and show that our approach outperforms state-of-the-art methods that combine relational knowledge with DNN embeddings when we introduce covariate shifts in the embeddings. Further, we demonstrate the utility of our approach in inferring latent student knowledge in a cognitive model called Deep Knowledge Tracing.

---


### 17. [Anytime Non-Line-of-Sight Radar Imaging with Complex-Valued Selective State-Space Models](https://arxiv.org/abs/2612.37912)

**<font color=#1a73e8>作者：</font>** Jinhyeok Park, Han Cho, Apurba Prasad Padhy 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Radar penetrates optically opaque materials, making it attractive for through-obstruction perception in time-critical settings. But radar resolution scales with aperture, so high-resolution reconstruction is slow, needing a large accumulated aperture or minutes of offline optimization. We argue that what time-critical settings need is a usable reconstruction first, from as few frames and as low latency as possible. Therefore, we recast non-line-of-sight radar imaging as a streaming, anytime task by leveraging a state-space model (SSM) that processes per-frame measurements sequentially and emits a surface estimate as data arrives. The SSM architecture gives agility: our model saturates its own quality from $2\%$ of the aperture at millisecond processing latency, an end-to-end time under a minute against tens of minutes for the offline state of the art. A complex-valued transition $A{=}-\exp(a){+}j\omega$ gives fidelity. On $44$ real occluded objects, we reach quality competitive with the offline state of the art ($0.70$ vs.\ $0.73$ F-score) at over an order of magnitude lower end-to-end time.

---


### 18. [A two-level quantile-gap loss on sample pairs: training face recognition with one photo per identity](https://arxiv.org/abs/2612.37919)

**<font color=#1a73e8>作者：</font>** Fu Dai  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Face recognition training corpora typically contain many images per identity, whereas operational enrollment often provides a single photograph. Consequently, single-image identities only provide different-identity pairs, and the utility of such datasets for verification is not obvious, especially when evaluated at very low false match rates.
The paper is composed of two parts:
1. We present a training procedure for classification-based learning on single-photo identities, which treats each identity as a class and initializes its classifier weight vector with the pretrained embedding of its single photo. 2. We propose an auxiliary loss, **QGap**, added to a margin-based softmax objective, which compares the current minibatch with a memory of embeddings from recent minibatches. The loss decreases the mean of the highest different-identity similarities at two target operating points, while increasing the mean of the lowest similarities between image embeddings and the weight vectors of their own classes.
On public datasets, we show that the addition of 200,000 single-photo identities to a multi-image dataset for training reduces the same-identity rejection rate at a false match rate of $10^{-6}$ from 11.11% to 10.65% using the softmax objective alone, and to 9.67% using the QGap loss. With duplicate training labels merged, QGap outperforms a tuned method that uses the same embedding memory at false match rates from $10^{-4}$ to $10^{-7}$ on two held-out identity sets, by 0.29 points at $10^{-6}$ and 0.17 at $10^{-7}$. This holds for fine-tuned ResNet models, and across further settings neither method is consistently better at $10^{-7}$.

---


### 19. [DreamJEPA: Scaling Observation Fidelity from Traffic Maps to Cameras](https://arxiv.org/abs/2612.37926)

**<font color=#1a73e8>作者：</font>** Mats Ole Kurz, Raphael Schwinger, Sven Tomforde  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning a sufficient representation is a key ingredient of successful world modelling. Such a representation encodes the information that downstream tasks need and can omit detail that these tasks do not need. Joint-embedding predictive architectures (JEPAs) are a promising approach to learning such representations. They predict the embeddings of future observations instead of reconstructing the observations, so their encoder does not need to keep detail that does not help this prediction. In this work, we investigate to what extent reconstruction-free representation learning focuses on the information relevant for world modelling when the observations change from privileged 2D map renderings to camera images of 3D driving scenes. For this comparison, we introduce DreamJEPA, a DreamerV3 agent that replaces the pixel decoder with a JEPA objective, a Sketched Isotropic Gaussian Regularization (SIGReg) term, and a floor on the spread of the encoder output to learn sufficient representations for world modelling, with one configuration for all benchmarks. On 15 CarDreamer driving tasks, DreamJEPA outperforms DreamerV3 on camera observations, with an interquartile mean success rate of 68.7% against 47.3%, while it falls behind on the simpler bird's-eye-view maps (77.3% against 88.5%). With the same configuration, DreamJEPA is competitive with DreamerV3 and R2-Dreamer on the 26 Atari 100k games (interquartile mean human-normalized score 0.41 against 0.34 and 0.47).

---


### 20. [Do Foundation Encoders Reduce Annotation Needed for Organelle Segmentation in Volume EM?](https://arxiv.org/abs/2612.37928)

**<font color=#1a73e8>作者：</font>** Zewen Zhuo, Alejandra Sierra, Jussi Tohka  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Volume electron microscopy (vEM) resolves organelles across whole cells but requires extensive slice-level segmentation. Although foundation encoders may reduce annotation requirements, previous EM studies focused mainly on mitochondria, used either full annotations or untrained models with sparse prompts, and lacked comparisons with networks trained from scratch on identical data. We address these gaps by comparing the ViT-Large encoders of DINOv3, SAM and {\mu}SAM, frozen or adapted with low-rank adaptation (LoRA), with nnU-Net trained from scratch for segmenting mitochondria, insulin granules and the Golgi apparatus in FIB-SEM volumes of pancreatic \b{eta} cells. We trained all models without augmentation on the same 5%, 25% or 100% of the training slices. Mitochondria were segmented well with 5% of the slices, and the models differed mainly on the Golgi. Frozen encoders performed worse than nnU-Net at 5% and 25%. LoRA-adapted DINOv3 matched nnU-Net at 5% with much less variation across seeds, and at 25% it came close to nnU-Net trained on all slices. Code and all slice subsets will be available at this https URL upon acceptance.

---


### 21. [Adaptive Semantic Event Chains for Manipulation Understanding: Task-Guided Relational and Temporal Refinement](https://arxiv.org/abs/2612.37933)

**<font color=#1a73e8>作者：</font>** Fatemeh Ziaeetabar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event-based relational representations of manipulation trade descriptive detail against the cost of evidence acquisition. Fixed event partitions can conceal task-relevant motion changes, whereas exhaustive enrichment evaluates relations regardless of their utility. We introduce Adaptive-eSEC, a neuro-symbolic framework coupling selective evidence acquisition with event refinement. From an enriched semantic event chain (eSEC)-inspired core, a learned estimator predicts the signed task-loss reduction from querying a supplementary relation on an entity pair and event, separating relational gain from the incremental gain of attempting a temporal split. A symbolic operator admits boundaries supported by acquired evidence, retains a fixed vocabulary, and distinguishes unqueried from unknown evidence. Across five training seeds on the H2O and EPIC-KITCHENS-100 validation splits, mean action Macro-F1 increases by 4.95 and 3.12 percentage points (pp) over Core, respectively. Scores are 0.26 and 0.14 pp below exhaustive relational--temporal enrichment while attempting 23.4\% and 24.8\% of its supplementary entries. On EPIC-KITCHENS-100, action anticipation improves mean class-averaged Recall@5 by 2.62 pp over Core. Conservative, model-conditional seed-level 95\% interval envelopes remain positive for both recognition contrasts against Core; smaller policy contrasts and noninferiority to exhaustive enrichment remain unresolved. Common-state interventions and same-ledger replay examine contextual utility and boundary placement. The findings support selective relational abstraction on the evaluated splits, with increased inference latency; participant-level generalization remains unestablished.

---


### 22. [SLICE: Portable Intermittent Neural Inference with Application-Controlled Persistence](https://arxiv.org/abs/2612.37948)

**<font color=#1a73e8>作者：</font>** Bobby Labonite, Gonzalo Hartstein, Sepehr Tabrizchi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Energy-harvesting sensor nodes need neural inference that is efficient and survives power failures. Embedded frameworks like TensorFlow Lite Micro (TFLM) run quantized models efficiently but cannot resume an interrupted inference. Existing intermittent frameworks often couple persistence with computation, increasing NVM traffic, energy overhead, and memory wear while limiting hardware portability. We observe that stop and recovery points need not coincide. We present SLICE, a portable inference framework that separates where computation can stop, what must be preserved there, and when the application preserves it. An efficient int8 engine with static model deployment and hardware-accelerated kernels executes a model in resumable work units behind an explicit cursor; a separate library saves only the live state at a unit boundary on demand and restores it after power returns; and a new platform needs only an NVM backend and, optionally, accelerated kernels. On an FRAM-based MSP430FR5994, SLICE runs 5.9-14.3x faster than a CPU-based TFLM port and 1.16-4.58x faster than Lupe's default checkpoint-enabled build, supports CNNs with up to 2.4x as many weights as evaluated intermittent frameworks and 11% more than TFLM, and accommodates ResNet-8, which none of the evaluated baselines can fit at -O2. On an MRAM-based Ambiq Apollo4, it runs 1.58x faster than TFLM with CMSIS-NN kernels. With SRAM activations under injected power failures (one checkpoint per inference), it writes 88-116x fewer NVM words than Lupe and 322-3,409x fewer than TAILS, HAWAII, and SONIC, and with failure warnings, writes stay proportional to failures with almost no repeated work. On the Apollo4, a SLICE-based camera pipeline preserves acquisition progress across two physical power failures and completes inference.

---


### 23. [A Parsing Benchmark's Scorer Is a Measuring Instrument: OmniParseBench](https://arxiv.org/abs/2612.37952)

**<font color=#1a73e8>作者：</font>** Hunter Heidenreich, Vikas Paruchuri, Paul Scemama  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Public document-parsing benchmarks disagree: two of them order a pair of parsers the same way 58% of the time on average, and they differ in how they score outputs. Edit distance can charge more for rewriting a correct table from HTML to Markdown than for a wrong price, model judges change between versions, and reference answers contain errors as large as the gaps between systems. We treat the scorer as a measuring instrument whose behavior should be specified and tested. OmniParseBench (OPB v1.1) grades parsers with 57,697 pass/fail tests on 4,532 pages in 100 languages, across text, tables and layout; each test checks one claim under a declared matching rule and records where its answer came from. The scorer contains no model: content that renders alike reads alike, and numbers are never edited. Metamorphic relations, checked on generated inputs and on a sample of the released tests, cover rewrites the scorer must ignore and errors it must catch. Among the 54 systems with a headline score, 13 of 53 gaps between adjacent systems are statistically resolved (Holm-corrected).

---


### 24. [From Open-World Ontologies to Runtime Assurance Contracts: An Event-Sourced Knowledge Graph Architecture](https://arxiv.org/abs/2612.37956)

**<font color=#1a73e8>作者：</font>** Serhii Zabolotnii  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Moving from file exchange at BIM Stage 2 to Digital Twin Construction at ISO 19650 Stage 3 requires machine-interpretable schemas and enforceable decision rules. Modular construction ontologies rarely reach live site control due to four mismatches: monolithic ifcOWL reasoning latency; OWL's Open-World Assumption (OWA), which treats missing BIM properties and uninspected hidden works as non-violations; in-place updates that erase 4D history and push payment trust toward blockchains; and missing version-bound revocation after engineering design changes. We pair the four-layer TRACE framework with three-valued Runtime Assurance Contracts (RAC) in an event-sourced architecture, TRACE-aec-kg. A single Competency-Question-driven schema aligned with BOT, DiCon, QUDT, PROV-O, and a federated procurement namespace (pkg:) compiles into an operational property graph, an ISO 19650 Stage 3 OWL/SHACL/SKOS bundle, and an Apache Ossie OLAP model. Six non-compensatory gates evaluate requests over {PASS, VIOLATION, UNDETERMINED}, blocking silent pass-through and expiring approvals across bounded topological DesignChange cascades. Across 20 probes on an IFC4 facility (Site Alpha), executed baselines authorize 10/14 unsafe or incomplete cases under OWL OWA, 12/14 under weighted scoring, 14/14 under structural SHACL shapes alone, and 6/14 under unversioned binary SHACL with 15 SPARQL rules; RAC authorizes none, matches 19/20 target verdicts (ETC_REPLAY = 1.000), and limits DC-2026-01 to 4/11 elements (held-out IfcEditBench: recall 0.693, precision 0.428, median 18). On a fixed-horizon (H = 365 days) Prozorro benchmark (n = 3,095, sealed test n = 831, 4.45% positives), an auxiliary zero-token score (L2a) can prioritize human review but feeds no gate; its ranking (ROC-AUC = 0.921) is comparable to budget alone (0.918). Entity resolution makes 0/344 false contractor merges on the federated n = 179 slice.

---


### 25. [Ordering Matters: Domain Sequence Outweighs Methods Choice in Continual Object Detection](https://arxiv.org/abs/2612.37957)

**<font color=#1a73e8>作者：</font>** Daniela Duarte, Hugo Proença  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual learning for object detection is studied almost exclusively in the class-incremental setting, while deployment usually fixes the set of categories and varies the acquisition conditions instead. In that domain-incremental setting, the sequence in which the domains are learned is a free parameter, and what it is worth has not been measured. To quantify it, we introduce PalletShift, a rendered dataset of five domains of pallet-handling scenes annotated with a single class. Under the naive protocol, the order of the domains moves $\mathrm{mAP}_{50}$ by up to $0.271$, more than switching from that protocol to EWC or LwF, and the effect shrinks as the method forgets less. Because the domain sequence can be optimized in advance, we propose a greedy heuristic that selects a near-optimal ordering in $n^{2}$ trainings instead of the $\Theta(n!)$ an exhaustive search requires.

---


### 26. [Context-Demand-Aware Control for N-gram Transformers](https://arxiv.org/abs/2612.37972)

**<font color=#1a73e8>作者：</font>** Wuyang Zhang, Que Anh Pham, Sonal Dattraj Doiphode 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> N-gram embeddings encode local context before attention, but using them only as input features leaves their potential to guide later computation unexplored. We introduce context-demand-aware control for N-gram Transformers, repurposing the N-gram branch as a token-level runtime control signal. A learned certainty score coordinates attention-output gating and embedding recall along depth with attention span and locality bias along the sequence. A shared predictive-reactive controller updates this score using layerwise attention statistics. At 1.3B parameters, the full model reduces held-out perplexity from 13.79 to 12.75 across three seeds, a 7.5% improvement at 3.1% training-time overhead, and it also lowers bits per byte on public WikiText-103. At 350M, the four actuators driven by learned constants keep 68% of the gain, reading per-token certainty adds 24%, and its refinement the remaining 8%. A context-removal probe links low certainty to greater dependence on distant context, also under joint controls for frequency, local surprisal, difficulty, position, and document, and in a backbone trained without the controller. Matched-data comparisons and signal-replacement ablations further separate the control signal's contribution from the enriched input representation. Single-seed results at 2.8B and 3.93B support the observed ordering. At 1.3B, optional certainty-driven skipping yields a measured 10.7% speedup for a 0.16 PPL increase and keeps 90% of the downstream accuracy gain on five tasks. These results support using an existing N-gram branch to coordinate computation, within the evaluated N-gram architectures and language-modeling setting.

---


### 27. [Talking with Cars: Situational Companionship in Pedestrian-Autonomous Vehicle Interaction](https://arxiv.org/abs/2612.37975)

**<font color=#1a73e8>作者：</font>** André Clérigo, Maximilian Schrapel, Gonçalo Silva 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Autonomous Vehicles (AVs) normally communicate with pedestrians through vehicle motion or external displays. Road interactions, however, are reciprocal as people may want to initiate requests and look for acknowledgments. We proposed Talking with Cars as an optional way for pedestrians to ask an approaching vehicle to stop and see its response. An Augmented Reality (AR) headset captures speech and displays vehicle state. Vehicle-to-Everything (V2X) messages carried over ITS-G5 relay the request to a physical vehicle, which retains control of the maneuver. Twenty participants encountered a physical autonomous vehicle on a restricted outdoor road under three conditions. They wore the headset without feedback, with an AR approach warning, and with the same warning plus a spoken stop request and visual acknowledgment of yielding. Participants reported lower self-perceived workload with approach information than with the headset alone. Compared with the headset alone, the request condition yielded higher perceived safety. Exploratory questionnaire results also indicated that participants found the vehicle easier to understand and predict. Neither measure differed significantly between the request condition and the warning alone. We develop situational companionship as a design lens for reciprocal road interaction while retaining vehicle maneuver authority.

---


### 28. [Glass-Box Your Compaction: Explaining and Controlling AgentWorking Memory with Graph Edits](https://arxiv.org/abs/2612.37982)

**<font color=#1a73e8>作者：</font>** Bofeng Cao, Ruqi Yang, Jiatong Yan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Existing context compaction methods for agents remove or reorganize interaction histories to reduce computational cost while preserving task success as far as possible. However, these methods are primarily evaluated by context length and task success rates, without explicitly describing information retention, removal, and merging. This limits our ability to explain compaction outcomes and control information selection. We represent histories as graphs to control compaction and trace what different methods retain, remove, merge, or rewrite. A risk model trained on teacher-selected edits chooses which nodes to delete or merge at each step. Varying the stopping point lets us compare cost and task success across memory-retention ratios. In our pilot, summarization produced shorter working memories than observation masking. On 38 matched BFCL test questions, learned graph-editing policies used 33\%--39\% fewer cumulative executor tokens than the full-history baseline (Identity). The object-centric policy matched Identity's 25 successes, and the state-centric policy achieved 27.

---


### 29. [Automatic Head-to-MRI Registration for TMS Neuronavigation from Multi-view RGB-D](https://arxiv.org/abs/2612.37986)

**<font color=#1a73e8>作者：</font>** Jiaming Zhang, Boxun Hu, Rishik Puli 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Neuronavigation is an image-guided technique that uses three-dimensional anatomical information, typically derived from an individual's MRI, to localize brain regions and guide procedures with spatial precision. A critical step is co-registration, which aligns the individual's physical head with the MRI-derived anatomical model. In navigated and robotic transcranial magnetic stimulation (TMS), this process typically requires an operator to manually identify and digitize predefined anatomical landmarks and scalp surface points using a tracked stylus, a time-consuming procedure that can account for up to 30 % of the session. Here we propose an automated, contactless co-registration workflow based on multi-view RGB-D: calibrated cameras capture the head surface, detected facial landmarks provide initial alignment, and a robust multi-scale iterative closest point (ICP) algorithm registers the head surface to the MRI-derived skin mesh, without operator intervention or skin contact. Following registration, a tracked optical head marker helps to maintain the spatial alignment, as in conventional neuronavigation. Validation using a phantom mounted on a linear stage demonstrated displacement recovery accuracy within 1.7 mm and 1.2 degrees. In simulations, the mean TMS target localization error was 1.4 mm for the proposed method, compared with 2.4 mm for purely markerless tracking, increasing to 3.8 mm for the latter under partial head occlusion. These findings support the feasibility of automated, contactless MRI-to-head co-registration for improving the efficiency and accuracy of neuronavigated procedures.

---


### 30. [Higher-order Lie group solvers for protein backbone generative models](https://arxiv.org/abs/2612.37989)

**<font color=#1a73e8>作者：</font>** Barbora Barancikova, Cristopher Salvi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Samples from flow matching models of protein backbones are obtained by evaluating a large network repeatedly along the solution of an ODE on a Lie group. In Euclidean diffusion and flow matching models, higher-order solvers are widely used to reduce the number of network evaluations. Motivated by this, we study higher-order Lie group solvers for pretrained backbone models, namely Runge-Kutta-Munthe-Kaas methods, two new exponential versions of them, and Lie group Adams-Bashforth methods. We measure the per-sample convergence of these solvers on five pretrained models. A higher-order solver is however only useful in practice if it also reaches the distribution of converged samples with fewer function evaluations, which we measure with FrameSig-MMD. We study each solver on the ODE as trained and under inference annealing of the rotations, the inference-time modification which these models currently need to reach a competitive designability, at the cost of skewing the sampled distribution towards fewer and more regular backbone shapes. On the ODE as trained, the best of the Adams-Bashforth and exponential methods match converged samples in distribution with typically several times fewer evaluations than first-order Lie-Euler steps on the same ODE. Under inference annealing, the ODE is harder to integrate accurately for every method, and the advantage is smaller on most models. Multistep and exponential Lie group solvers therefore bring a sampling speed-up similar to the one observed for Euclidean diffusion models, though it is likely to be most beneficial upon the natural reduction or elimination of inference-time modifications as backbone models improve.

---


### 31. [CoopRefine: Point-Guided Box Refinement for Communication-Efficient Cooperative Perception](https://arxiv.org/abs/2612.37990)

**<font color=#1a73e8>作者：</font>** Junhao Wang, Enshu Wang, Hongfei Xue 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cooperative perception shares complementary observations across viewpoints to mitigate occlusions and blind spots. However, feature extraction and fusion can obscure fine-grained geometric details in point clouds, leaving the positions, dimensions, and orientations of initial bounding boxes imprecise. To address this problem, we propose CoopRefine, a communication-efficient cooperative perception framework that transmits compressed cooperative point clouds and uses the same ego and cooperative point clouds for scene-level initial detection and subsequent object-level box refinement at the receiver. In the first stage, Ego-Guided Spatiotemporal Evidence Enhancement (EG-SEE) combines historical feature fusion with ego-guided residual enhancement to improve the bird's-eye view (BEV) features shared by initial detection and refinement. In the second stage, our core module, Source-Aware Cross-Level Box Refinement (SCBR), uses receiver-generated initial boxes to guide separate re-encoding of local ego and cooperative points. It combines the resulting fine-grained local geometric features with the enhanced BEV features and explicit geometric descriptors to refine box localization without additional communication. Experiments on OPV2V, DAIR-V2X, and V2XSet demonstrate that CoopRefine achieves state-of-the-art BEV AP@0.7 and a superior accuracy--communication trade-off.

---


### 32. [Learning When to Stop: A Convergence-Predictor Cascade with Cold-Start Exits for Industrial Active Learning](https://arxiv.org/abs/2612.37991)

**<font color=#1a73e8>作者：</font>** Akshay Koul, Sugumar Murugesan, Xiaoyu Chu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Industrial text-classification fleets are built and maintained through an active-learning loop that solicits human labels until a stopping rule declares the model converged. The deployed rule, a windowed entropy-stability rule, cannot fire until several labeling iterations have elapsed, so every session pays a fixed labeling cost even when the model is stable from the outset. We replace this rule with a learned per-iteration convergence predictor, trained offline on logged sessions with hindsight pseudo-labels, combined with a survival-style evidence accumulator and a plateau fallback. The resulting three-stage cascade can stop at any iteration, including iteration 0, and is strictly additive: in deployment it can only stop a session earlier than the existing rule, never later. Evaluated retrospectively on 351 logged sessions, the cascade cuts per-session human labeling effort by an expected 66% while keeping both false-stop risk and downstream-metric risk within tolerance, and it makes cold-start exits that no windowed rule can make. In an incremental deployment in our classifier-authoring pipeline, covering more than 100 classifiers so far, the cascade has reduced labeling effort by 79%.

---


### 33. [Tensor Geometry of Shared Representations: Information, Realizability, and Learning](https://arxiv.org/abs/2612.37997)

**<font color=#1a73e8>作者：</font>** Zhongpai Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How much accuracy do tasks lose when they must use the same representation? We measure this cost by comparing the best joint prediction with what each task can achieve on its own. Consider two lists of $d$ independent standard normal variables. One task asks for the table of all products between the lists and the other for its transpose. Either task alone needs one factor per row and one per column. Together they must agree on how to arrange the cells, but each fits its own coefficients. We allow each task to add up to $d^{\alpha+o(1)}$ weighted output patterns and $d^{\omega+o(1)}$ tables of row and column products. If $(\max\{\alpha-1,0\})^2+\omega^2<1$, the smallest average squared error approaches half the error of predicting zero. Solving one task and ignoring the other already achieves this limit. On or above the boundary, exact prediction is possible within these exponents. Both results hold for real coefficients and for integer coefficients with modular corrections. We derive error bounds under limits on observations, memory and training. A separate example shows how a finite test for Gaussian features can miss a cost of sharing. Finally, for systems of linear equations, we give sharp bounds on how far the joint error can vary when smaller experiments agree and how much a decision based on those experiments can cost.

---


### 34. [Learning Embodied Spatial Hearing in Physically Faithful Acoustic Worlds](https://arxiv.org/abs/2612.38003)

**<font color=#1a73e8>作者：</font>** Zhiqi Ai, Han Cheng, Xi Xuan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatial hearing enables embodied agents to recognize what is sounding, localize where sounds come from, and associate sources across viewpoints. However, acquiring realistic, spatially synchronized audio--visual data at scale remains challenging. Real-world collection is costly, while acoustic simulators face a fidelity--speed trade-off: geometric methods neglect low-frequency wave physics, whereas hybrid wave--geometric solvers are prohibitively slow for large-scale generation. In this paper, we introduce PhysHear, centered on PhysHear-Sim, a hybrid acoustic simulator that accelerates wave simulation via spatial-basis propagation and doorway coupling, integrating with Isaac Sim to generate synchronized audio, visual, and pose data. Building on this, PhysHear-Bench spans two tracks: multi-source perception with paired FOA audio and $360^\circ$ views, and multi-speaker perception. We further introduce PhysHear-Omni, which augments an omni-modal backbone with an FOA encoder and audio-visual alignment on synthetic data. Experiments show that existing models still struggle with spatial grounding and relational reasoning, whereas PhysHear-Omni improves performance on both tracks. The project page and code are available at this https URL.

---


### 35. [Can a Contract Extraction System Match or Exceed Frontier Models' Scores at a Small Fraction of the Cost? A Benchmark on Brazilian Portuguese Contracts and Amendments](https://arxiv.org/abs/2612.38005)

**<font color=#1a73e8>作者：</font>** Wendell dos Santos Souza  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Contrix achieved the highest weighted score (90.19%) and the lowest estimated inference cost (USD 0.20) among four systems extracting structured information from Brazilian Portuguese contracts. The three frontier model configurations scored 89.13-89.81% at USD 1.88-4.29 for the same workload. At the reported token rates, Contrix cost 89.6-95.4% less. It also led on strict field accuracy, with 87.73% against 86.52-87.12%.
The Contrix Contract Benchmark evaluates 44 fields in each of 30 synthetic contracts, including 20 with amendments. Contrix, a specialized system using open-weight models, ranked first in both gradings of the same responses. Its weighted score remained highest after excluding the six families represented in eight tuning cases. Developers also evaluated changes on the full set. The paired family intervals include zero, so the observed lead does not establish statistical superiority. The comparison shows that a specialized workflow can achieve competitive scores at substantially lower inference cost on this task.

---


### 36. [Provably Safe Policy Optimisation: Formal Safety Guarantees for Greedy Policy Deployment without Test-Time Shielding](https://arxiv.org/abs/2612.38014)

**<font color=#1a73e8>作者：</font>** Maksim Anisimov, Matthew Wicker, Francesco Belardinelli  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In safety-critical tasks, reinforcement learning (RL) agents must achieve a trade-off between reward maximisation and safety at test time. Lagrangian and constrained policy optimisation approaches are aimed at solving this problem but do not provide a formal guarantee of safe deployment. Shielding methods override the policy's unsafe action proposals at exploration and deployment and provide a provable safety guarantee. The learned policy itself may be unsafe, so shielding is essential at test time and incurs the cost of extra latency. We introduce Provably Safe Policy Optimisation (PSPO), a framework that provides a formal guarantee that the learned policy is safe at greedy deployment without test-time shielding. The method uses a shield only during training in order to guarantee safe exploration and safe policy updates. The core idea of PSPO is to internalise the shield in the policy parameters, which in turn provides a safety certificate for the policy. Across six safe RL benchmarks, PSPO is the only method that does not rely on a test-time shield while providing a formal safety guarantee and competitive total reward. Also, our method provides lower test-time latency than shielding methods since it does not rely on a shield during deployment.

---


### 37. [Reusable-Input Two-Round MPC with Input-Succinct Communication from LWE](https://arxiv.org/abs/2612.38018)

**<font color=#1a73e8>作者：</font>** Damiano Abram, Agni Datta  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We study reusable simultaneous-message and succinct secure computation (reusable SMS) in the multiparty setting, where one server holds a long input and each of $n$ clients holds a short input. The parties encode their inputs once and then evaluate many polynomial-size computations over the same inputs, with input communication essentially independent of the server's input length. We make two contributions.
- Bounded-depth circuits. First, assuming the hardness of Learning With Errors (LWE) with a subexponential modulus-to-noise ratio, we construct a reusable $(n+1)$-party SMS protocol for Boolean circuits of bounded depth without indistinguishability obfuscation. Its reusable input round communicates the clients' inputs essentially at rate one, up to an additive overhead polynomial in the security parameter, the circuit depth, and the number of parties, and its output communication is linear in the output length up to a polynomial factor.
- Unbounded-depth circuits. Second, under a variant of circular LWE, we remove the depth bound, so that one reusable input transcript supports polynomial-size circuits of any depth and the input communication no longer depends on the depth. Both constructions achieve static semi-honest simulation security under honestly generated keys, with public output reconstruction, and use ideal authenticated private channels only to exchange one seed per pair of parties.
To the best of our knowledge, these are the first multiparty reusable SMS protocols with essentially optimal input-succinct communication from lattice assumptions without indistinguishability obfuscation.

---


### 38. [Into the Graph-Verse: 2n/3-Bit Preimage Resistance of the XOR Combiner of HAIFA-Like Hash Functions](https://arxiv.org/abs/2612.38046)

**<font color=#1a73e8>作者：</font>** Mustafa Khairallah  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In their seminal work in Eurocrypt 2015, Leurent and Wang showed that XORing two Merkle-Damgård (MD) hash functions weakens their preimage resistance. They showed an attack with complexity $\widetilde{O}(2^{5n/6})$ compression function queries. Since then, many improvements have been proposed, with the best known attack achieving complexity $\widetilde{O}(2^{3n/5})$. On the other hand, the best known proof for this construction comes from Hoch and Shamir in 2008 with a birthday bound.
Interestingly, out of the proposed attacks, only the original Leurent and Wang attack applies to the HAIFA construction. HAIFA is a strengthened version of MD, where each compression function call also takes the size of the message processed up to that call. This makes the best known attack of complexity $\widetilde{O}(2^{5n/6})$, while the best known bound is the birthday indifferentiability bound. The gap between these two remained open.
In this work, we study the problem in the ideal compression function and ideal cipher models. We prove that no attack on the preimage resistance of the XOR of two HAIFA hash functions exists with complexity lower than $O(2^{2n/3})$. This narrows the gap to the best known attack, and separates HAIFA from MD from the perspective of the XOR combiner.

---


### 39. [AveViM: Multi-View Virtual Logit Matching for Out-of-Distribution Detection in Uranium Ore Concentrate Analysis](https://arxiv.org/abs/2612.38049)

**<font color=#1a73e8>作者：</font>** Jakob Johnson, Tolga Tasdizen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning classifiers can identify the processing history of uranium ore concentrates from scanning electron microscopy (SEM) images with high accuracy, but in nuclear forensics a confident prediction is only useful if the model can recognize when a sample falls outside its experience, and morphological shifts typical of nuclear materials make this detection especially difficult. We apply Virtual-logit Matching (ViM), which combines class-specific logit information with feature-space deviations from the principal subspace of in-distribution data, to models trained to identify five $\mathrm{U}_{3}\mathrm{O}_{8}$ precipitation routes. Evaluated on nuclear materials specific benchmarks spanning near-, moderate, and far-OOD shifts, ViM outperforms the prior k-NN density estimation approach across all dataset groups. We also introduce AveViM, a multi-view extension that aggregates virtual logits across multiple SEM magnifications of the same sample. On the hardest near-OOD shifts, AveViM raises AUROC to 95.0, compared with 91.6 for single-view ViM and 84.9 for k-NN. These results show that pairing class-boundary awareness with subspace-based feature analysis yields more reliable OOD detection, a key step toward trustworthy machine learning in nuclear forensics.

---


### 40. [Uniqueness of shallow Kolmogorov-Arnold networks: sparse nodes, few inputs, and exact reconstruction](https://arxiv.org/abs/2612.38050)

**<font color=#1a73e8>作者：</font>** Marco Fronzi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A shallow Kolmogorov-Arnold network (KAN) with $m$ hidden nodes computes $F(x)=\sum_{q=1}^m \Phi_q(\sum_{p=1}^n \phi_{q,p}(x_p))$. Its functions can be read as a law only if $F$ fixes them up to the natural gauge. For $n\ge 2m$ this holds under two non-degeneracy conditions, and $2m$ is sharp (earlier work, revised; proved here). New results: (1) Under non-degeneracy conditions, uniqueness for sparse nodes (few inputs each) from one pair of input blocks. (2) Two nodes, three inputs, under non-degeneracy conditions: uniqueness (proofs: Supplement) if one outer function is not an exponential polynomial, or if both are exponential plus a nonzero linear term and the network avoids an explicit family (computer-assisted). Exact witnesses: outer-function and family conditions are needed. (3) With the hypotheses of (1), on exact data, an eigenvalue problem, closed formulas and one-dimensional integrals return the network up to gauge from $F(x^0)$, first and off-diagonal second derivatives at two points $x^0,x^1$ and along the $n$ coordinate lines through $x^0$, and the gradient along a path from $x^0$ to each point where the outer functions are evaluated.

---


### 41. [Beyond the Update Boundary: Explanation Reproducibility in Clinical Time-Series Models](https://arxiv.org/abs/2612.38057)

**<font color=#1a73e8>作者：</font>** Fatema Ferdous Tamanna, K. M. Merajul Arefin, Md Abdul Masud  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Regulators ask developers to declare in advance how clinical models will be updated; after an update, explanations should change where the data changed, not with the random seed. For a two-stream ICU model (LSTM over hourly physiology, MLP over treatment context) updated over three eras of an audited MIMIC-IV cohort, with its physiological encoder frozen (a declared update boundary) or fine-tuned, we measure agreement of Integrated-Gradients attributions between seeds of the same update. Physiological seed agreement falls monotonically with the learning rate, from Spearman $\rho$ = 0.95-0.97 at the smallest of four rates to 0.68-0.74 (frozen) and 0.42-0.53 (fine-tuned) at the largest, also at a fixed training length, while final-era AUROC varies by at most 0.02. At the largest rate, one seed's top physiological channel lies outside another's top three for 5-27% of patients. Agreement with the source model also falls; comparing it with seed agreement separates systematic drift from seed noise. Freezing raises physiological agreement mainly at larger rates but, under early stopping, lowers treatment-stream agreement; at each strategy's own five-seed-selected rate, full fine-tuning is at least as reproducible. Structure, not freezing, gives a guarantee: when the frozen stream enters the output as a separately rescaled score, its attribution ranking is preserved exactly, at a cost of at most 0.011 AUROC. We recommend reporting seed agreement for every stream alongside accuracy, declaring the learning rate and training length, and building invariance into the architecture where needed.

---


### 42. [AgentBridged Sandbox: Multi-Agent Isolation for Secure AI Workflows](https://arxiv.org/abs/2612.38059)

**<font color=#1a73e8>作者：</font>** Leo de Castro, Yue Guo, Harish Karthikeyan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Containerization constrains where an AI agent executes but does not, by itself, prevent misuse of files, credentials, or network access legitimately available within its environment. Recent reporting on coordinated AI-agent activity involving Hugging Face highlights the need to consider risks arising not only from individual agents, but also from interactions among agents. This paper presents AgentBridged Sandbox, an implemented and evaluated multi-agent architecture designed to limit sensitive-data disclosure across workflows involving external services. The design separates work between a private agent, which can access confidential data but has no external connectivity, and a public agent, which can communicate externally but cannot access that data. External services include the internet, proprietary AI models, Model Context Protocol (MCP) servers, other agents, and external clients. Information passes between agents only through screened, structured templates and controlled communication paths. AgentBridged Sandbox applies kernel-enforced isolation to constrain agent access. It shares the single-agent confinement objective of NVIDIA OpenShell, a concurrent and independently developed system, but addresses a different scope: OpenShell confines individual agents and does not provide AgentBridged Sandbox's multi-agent isolation and controlled inter-agent information flows. AgentBridged Sandbox separates confidential data processing from externally connected tasks and controls information flows among agents and to external services. We describe the architecture and its security boundaries, and report test evaluations of the implementation.

---


### 43. [Accumulated Expectations Improve Intelligent Agent Adaptation in Dynamic Environments](https://arxiv.org/abs/2612.38067)

**<font color=#1a73e8>作者：</font>** Paola Rizzo, Hector Munoz Avila, David W. Aha  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Intelligent agents that adapt to dynamic environments need to (1) verify that the actual effects of their actions are consistent with their expected effects (generated during planning) and (2) change their execution schedules, actions, plans or goals if discrepancies arise among the expected and actual effects. In this paper we introduce accumulated expectations, which are a new type of expectations that maintain a history of the assumed effects of an agent's executed actions to enhance its adaptation abilities. We formally define accumulated expectations, contrast them with other forms of expectations that have previously been studied, and test them in dynamic simulation environments using both a single agent task domain (maritime search and rescue) and a multiagent task domain (aerial survey). In our evaluations, we found that agents that use accumulated expectations significantly outperform agents that do not use them. More specifically, for the maritime search and rescue domain, using accumulated expectations reduces the negative impact of a dynamic element on performance, and for the aerial survey domain, it improves performance through positive interactions among the agents' behaviors.

---


### 44. [Public-Key Cryptography in $\mathsf{AC}^0$ against $\mathsf{AC}^0$ from Circuit Lower Bounds](https://arxiv.org/abs/2612.38071)

**<font color=#1a73e8>作者：</font>** Agni Datta  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Can public-key encryption be computed by constant-depth circuits, the class AC0, and still be secure against every constant-depth adversary, with no computational assumption at all? Degwekar, Vaikuntanathan, and Vasudevan (CRYPTO 2016) built pseudorandom generators, secret-key encryption and collision-resistant hash functions in this unconditional AC0 setting, and they asked whether public-key encryption is possible there as well. We answer their question affirmatively, and our schemes are the first public-key primitives of any kind with this unconditional guarantee.
Our schemes are perfectly correct and IND-CPA-secure against every nonuniform AC0 adversary, while their key generation, encryption and decryption are all AC0 circuits. In our main scheme, the public key is a tuple of permutations whose product fixes a point, and the secret key is the path of that point through the permutations. This scheme is also lossy and key-private, with pseudorandom ciphertexts, and from its keys we obtain oblivious transfer and secure two-party computation of NC0 functions, again in AC0 and without assumptions.
Behind these results lies a new average-case circuit lower bound for the problem of deciding whether a product of $k$ permutations of $w$ points fixes a given point. For every $k=w^{o(1)}$ that tends to infinity, circuits of polynomial size and constant depth tell a uniform tuple whose product fixes the point from a uniform tuple whose product moves it with advantage at most $w^{-\Omega(k)}$, and an attack that guesses the secret path shows that this bound is tight up to the constant in the exponent. Moreover, the same argument extends from paths to hosts made of randomly placed disjoint copies of any connected graph of bounded degree, where it hides the parity of random vertex labels on the copy through a given vertex, and this gives a second scheme based on incidence matrices.

---


### 45. [Characterizing task-dependent reservoir performance with Koopman-based descriptors](https://arxiv.org/abs/2612.38073)

**<font color=#1a73e8>作者：</font>** Yamato Sakurai, Jun Ohkubo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reservoir computing requires sufficiently rich dynamics, but increasing dynamical complexity does not necessarily improve performance. Quantifying task-relevant complexity is therefore important for understanding and comparing different reservoirs. We propose two complementary descriptors derived using kernel extended dynamic mode decomposition with a Nyström approximation: angular-frequency entropy $H_{\omega}$, measuring frequency diversity in the approximate spectrum, and retained rank $r_{\mathrm{ret}}$, measuring the effective dimension of the resolved kernel feature space. We investigate their relationships with performance through numerical parameter sweeps of a mixed echo state network and an optoelectronic oscillator reservoir model on Mackey--Glass, Lorenz, Rössler, and tenth-order nonlinear autoregressive moving-average (NARMA10) tasks. We find that high-performing reservoirs exhibit characteristic, task-dependent combinations of effective feature dimension and temporal-frequency diversity. Across both reservoir models, good performance is associated with task-specific ranges of these descriptors, rather than with a general trend toward higher rank or greater frequency diversity.

---


### 46. [RF-SENSE: Passive RF Sensing for Dismount Localization in Occluded Environments](https://arxiv.org/abs/2612.38082)

**<font color=#1a73e8>作者：</font>** Shafi Ullah Khan, Madan Baduwal, Vini Chaudhary 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sensing supports situational awareness by revealing the location and movement of personnel in mission-critical defense and security operations. Electro-optical and infrared sensors provide detailed observations, but vegetation, structures, and canopies can interrupt visual tracking. Transmissions carried by dismounts offer a complementary radio-frequency (RF) sensing opportunity. Conventional time-difference-of-arrival (TDoA) localization uses delays measured across passive receivers, yet multipath, timing errors, and ambiguous correlation peaks can degrade its position estimates. We propose a causal multitask Transformer that combines observations from three passive RF receivers and captures temporal dependencies in their spectral features. A shared encoder supports two tasks: inferring dismount motion state and directly estimating ground-plane position. Evaluation on the ESCAPE II multiple-dismount data yields 94.14% balanced accuracy for motion inference and median localization errors of 0.74, 0.38, 4.88, and 3.58 m for dismounts 1, 2, 3, and 5, respectively. We compare localization against a quality-gated TDoA baseline and project RF estimates into camera frames for diagnostic visualization.

---


### 47. [Self-Distillation for Multi-Objective Alignment](https://arxiv.org/abs/2612.38087)

**<font color=#1a73e8>作者：</font>** Yisheng Zhong, Sijia Liu, Zhuangdi Zhu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation model (FM) alignment is inherently a multi-objective optimization problem that requires balancing competing goals, such as suppressing undesirable behaviors while complying with legitimate requests. Existing solutions typically optimize weighted combinations of objective-specific losses or reconcile conflicting gradients, but often require extensive hyperparameter tuning and may favor certain sub-objectives. We identify a central need for effective multi-objective alignment: characterizing an ideal posterior distribution of each alignment objective that provides richer supervision while reducing negative transfer. Motivated by FMs' few-shot learning ability to produce steerable predictive distributions, we propose a divide and conquer strategy that constructs objective-specific supervision from the target model itself. Specifically, the model is conditioned on goal-specific instructions, which generates self-supervised teacher distribution that better characterizes the target distribution yet mitigates the distributional divergence across alignment goals. We evaluate our method in two settings where goal conflicts are especially pronounced: unlearning and safety alignment. Comprehensive evaluations show that our method achieves the strongest overall balance among competing objectives without sacrificing performance on individual learning objectives.

---


### 48. [The Limits of PCA for Interpreting Binary Human Preferences](https://arxiv.org/abs/2612.38089)

**<font color=#1a73e8>作者：</font>** Carl-Leander Henneking  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Binary preference labels reveal which response won, but not why. We test whether applying principal component analysis (PCA) to representation differences of two reward models identifies human preference factors such as clarity or safety. Reproducing Decomposed Reward Models, we find that weighting top PCA components from a few labeled response pairs improves prediction on the Reasonable Preference Reversal dataset, but flipping or randomizing which response won barely changes the principal components. In a synthetic setting, PCA recovers the subspace spanned by known factors but mixes individual factors when they have similar variance or correlate. On real preference data, the same principal component best predicts most factors. Even supervised predictors combining multiple components fail when factor labels disagree, and single-factor response rewrites shift predictions for other factors, too. Our results show that PCA helps predict human preferences, but identifying distinct preference factors requires explicit factor supervision beyond binary comparisons.

---


### 49. [TASK: Scalable Task-Aware Training Set Selection with Kernels](https://arxiv.org/abs/2612.38090)

**<font color=#1a73e8>作者：</font>** Youhui Ye, Liang Shi, Lanxin Xiang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large-scale datasets often contain many redundant or noisy samples, making training data selection important. We propose Task-aware Selection with Kernels (TASK), a scalable framework that selects training cases using kernel similarities. TASK learns selection weights through a kernel-based objective that balances sample representativeness and diversity across the candidate pool. To improve scalability, TASK builds a low-rank kernel approximation from a small set of landmark cases, yielding linear time complexity under a fixed landmark budget. The learned weights guide stochastic sampling of a training subset. Experiments across diverse downstream tasks and data modalities show that TASK consistently ranks in the top two on most metrics at various budgets, improves coverage of rare and underrepresented classes, and scales to candidate pools of more than $10^{8}$ samples while reducing selection time by orders of magnitude. The TASK Python package and source code will be publicly released.

---


### 50. [BEYOND: A Dataset for Seven Layers of Human Interaction Understanding beyond Action Recognition](https://arxiv.org/abs/2612.38095)

**<font color=#1a73e8>作者：</font>** Bishoy Galoaa, Oliver Fritsche, Shahid Kamal 等 22 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recognizing human actions does not necessarily reveal their intentions, consequences, or how people respond to mistakes. We introduce BEYOND, a multimodal dataset connecting seven layers of human interaction understanding beyond action recognition: intention evidence, motor activity, physical interaction, object-state change, procedural outcome, feedback, and correction. BEYOND contains 86 two-person sessions (13.84 interaction hours; 67.2 view-hours), with synchronized egocentric and exocentric video, audio, gaze, motion, and wrist neuromuscular signals, alongside 31,126 audited annotations across eight label types. We introduce BEYOND-MISTAKE to evaluate mistake anticipation, early detection, first-response identification, and correction completion. On history-matched questions, humans achieve 78.2% balanced accuracy near annotated onset, while 12 evaluated models show limited detection accuracy despite modest confidence ranking signals; anticipation remains near chance. Adding per-person voice activity improves first-response identification by 17.8 balanced-accuracy points on held-out sessions.

---


> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
