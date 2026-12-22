# 📦 其他研究 | 2026年12月23日

> 本类共 **655** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**1-50**（第 1/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

---

### 1. [AI-resistance of materials science: the château fort in the AI era](https://arxiv.org/abs/2612.31364)

**<font color=#1a73e8>作者：</font>** Hengwei Luan, Ying Li, Hengtong Bu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Artificial intelligence (AI) has achieved remarkable success across multiple academic fields, particularly in mathematics and other abstract disciplines. In experimental sciences such as materials science, however, AI has primarily accelerated screening and candidate proposal rather than resolving general fundamental problems, and its future role remains uncertain. In this work, we introduce the AI-resistance to describe problems in materials science that no known algorithm is guaranteed to solve every instance in polynomial steps, including AI. Although AI could exploit massive computing power, it may nonetheless be insufficient or not cost-effective to solve a broad class of fundamental problems in materials science, whereas experiments are not limited by computational complexity. Then, seven such AI-resistant problems are summarized, including multi-electron interactions, Ising model, atomic cluster optimization, crystal structure prediction, structure reconstruction, polymer conformation, and composition and processing parameters optimization. These problems are across electronic, atomic and macroscopic scales, indicating the wide span of AI-resistance in materials science. Further, the implications of AI-resistance for experiments and AI for materials science are discussed. AI-resistance may function like a château fort and give the experimental sciences lasting significance against the impact of AI.

---


### 2. [A Graded Delegation Architecture for Agentic Commerce](https://arxiv.org/abs/2612.31368)

**<font color=#1a73e8>作者：</font>** Chi-Jen Wu, Yun-Chien Lin, Ying-Hsin Lu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Consumer agentic commerce places an autonomous agent between a person and an irreversible payment. Deployments that differ widely in financial exposure are described with one word, although the difference that matters lies in what the surrounding system will let the model commit. We derive an architecture for graded delegation. A deployment is located by three observable axes: decision authority, execution autonomy, and exception authority. The axes order deployments only partially, so two configurations that delegate more control on different axes remain incomparable; six canonical profiles mark recognizable points in that space. We develop three results over this model. First, a policy layer can be built that binds the human principal as well as the agent: widening is allowed only on a governance channel with a deliberate delay and an out-of-band authenticator, which bounds what an adversary obtains by deceiving the principal for less than that delay. Second, a delegation level can be stated as a conjunction of predicates over an issued token and a decision record, so that an auditor decides a level claim by issuing requests, reading logs, and injecting a deviation, against an operator that runs the code it publishes. Third, exception authority bounds the remedies admissible after an irreversible commitment independently of the bound on ordinary action; no single autonomy parameter orders the two. The design is derived one constraint at a time, each stated with the requirement it satisfies and the quality attribute it degrades. A testbed implementing the design certifies level claims, injects outages and deviations, measures the cost of enforcement, and compares four agent arms under live models.

---


### 3. [Foundations of Quantum Card-Based Protocols](https://arxiv.org/abs/2612.31377)

**<font color=#1a73e8>作者：</font>** Yuji Hashimoto  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In card-based cryptography, parties jointly compute a function using physical cards while keeping their inputs secret. We construct card-based protocols for a class of single-qubit circuits with classical inputs. The qubit starts in $|0\rangle$. The gate set is $\{X,Z,H\}$. Each gate is either unconditional or controlled by a classical input bit. We encode each of the four possible states with two pairs of cards. We implement the gates by permuting the cards. We also simulate a measurement in the computational basis. The protocol outputs two face-down cards that form a commitment to a bit. This bit has the same distribution as the measurement outcome.

---


### 4. [Is Human Mathematics Learnable Because It Is Compressible?](https://arxiv.org/abs/2612.31380)

**<font color=#1a73e8>作者：</font>** Masahito Yamazaki  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Human mathematics uses definitions and lemmas to state long formal deductions concisely. We ask whether this compressibility helps neural networks learn mathematics, training about 12,000 networks, mostly small transformers, on synthetic tasks. (1) At fixed entropy, excess loss on flat controls is up to 34 times that on hierarchical corpora for small training sets. (2) In group word problems, growth degree and the number of possible answers predict sample complexity poorly; among nilpotent groups, higher nilpotency class generally requires more data in models with 0.8M to 85M parameters. (3) In UT_4, a model trained to predict the lower-weight coordinates learns the highest-weight coordinate more reliably, even when it predicts that coordinate first; given them as input instead, it needs eight times as many examples at L=8. (4) In a synthetic corpus calibrated on Mathlib's dependency graph, training on intermediate statements lowers the negative log-likelihood of novel compositions by up to 36%; at 25M parameters the gain is less consistent. Stating reusable intermediate results in training data may therefore help models learn mathematics.

---


### 5. [Better Reviews, Busier Area Chairs: Why a Little Human Judgment Matters in AI-Assisted Review](https://arxiv.org/abs/2612.31382)

**<font color=#1a73e8>作者：</font>** Qichuan Yin, Linwei Xin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Growing submission volumes have intensified interest in AI-assisted peer review, but its benefits depend on the expert effort required to turn reviews into reliable decisions. We study the downstream workload of Area Chairs (ACs), whose capacity to integrate reports and determine what requires further assessment can become a bottleneck. We develop a Bayesian framework linking AI-assisted reports to the AC's downstream workload, defined as the minimum additional assessment cost required to estimate paper quality at a fixed reliability target. We establish a paradox: AI assistance can improve both individual report accuracy and the panel's aggregate assessment while increasing AC workload, even when the AC chooses assessments adaptively and optimally. We further show that a small amount of independent reviewer judgment may be sufficient to eliminate this increase and substantially reduce AC workload. Experiments using expert-annotated real reviews from PeerReview Bench are consistent with these theoretical findings. Our results highlight the value of preserving independent human judgment when designing AI-assisted review processes.

---


### 6. [Smooth Indistinguishable Distributions for Differentially Private Mechanisms](https://arxiv.org/abs/2612.31386)

**<font color=#1a73e8>作者：</font>** Akito Yamamoto, Tetsuo Shibuya  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> With the increasing volume of information in modern society, the importance of research on privacy protection is often highlighted. In particular, the concept of differential privacy has attracted attention in both theoretical and practical aspects. However, further refinement of the fundamental differentially private mechanisms remains an important challenge. First, this study aims to deepen the basic probability distributions associated with outputs and proposes $(\epsilon,\beta)$-smooth indistinguishable distributions, a novel family of probability distributions for the unified and more flexible constructions of $\epsilon$-differentially private mechanisms. The distributions are generated based on a given $\beta$ value for both global sensitivity- and smooth sensitivity- based cases without fixing a base function, enhancing the flexibility of mechanism construction. Next, we focus on the staircase mechanism, which theoretically achieves the smallest expected amount of noise among mechanisms based on the global sensitivity with unbounded output range. However, the incorporation of smooth sensitivity into the staircase mechanism was not straightforward. In this situation, we use the proposed framework of smooth indistinguishable distributions. Specifically, we first realize that the staircase mechanism can be implemented within the smooth indistinguishable framework and propose the advanced staircase mechanism. Based on the observations, we also refine the basic smooth indistinguishable distributions. Overall, this study will be a key piece for deepening the fundamental concept of differential privacy and exploring optimal mechanisms. The Python implementation of the experiments are available at this https URL.

---


### 7. [WorldZero: Mastering Camera Control from Its Own Dreams](https://arxiv.org/abs/2612.31390)

**<font color=#1a73e8>作者：</font>** Pinze Ren, Linghao Meng, Junyuan Mao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate camera control is difficult in autoregressive video world models because small motion errors can accumulate across generated blocks. Supervised correction requires videos paired with reliable camera poses. We present WorldZero, which constructs supervision for post-training from the model's own rollouts. In each round, we estimate camera motion and depth, then reproject generated frames to target poses and supervise the regions supported by the warp. Our curriculum with two stages first uses corrected histories and absolute pose targets to reduce the initial rotation deficit. When an update fails to improve camera control, the next stage learns from recorded rollout histories and defines targets relative to the poses already reached. Color matching and a frequency-based detail constraint support visual quality during training. Across 60 held-out prompts, mean rotation error on the 44 prompts with rotation falls from $11.99^\circ$ to $4.13^\circ$, and return orientation error on the 52 prompts with a return leg falls from $12.73^\circ$ to $4.78^\circ$. WorldZero significantly outperforms the six evaluated baselines using the same backbone and records the lowest mean rotation and return orientation errors among evaluated models without 3D reconstruction at inference. It preserves imaging quality and keeps the base model's inference and runtime.

---


### 8. [A fast multicriteria model for 3D crack image generation](https://arxiv.org/abs/2612.31393)

**<font color=#1a73e8>作者：</font>** Martin Alexander Memmesheimer, Andrei Rotaru, Christian Jung 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automated segmentation of cracks in images can assist in the inspection of roads and buildings and help understand failure mechanisms of concrete. Manual pixel-wise annotation of cracks is error-prone and impractical, especially in 3D images as generated by computed tomography. Semi-synthetic data obtained by superimposing synthetic crack structures on real-world background images have been shown to be a promising alternative. These semi-synthetic images come along with the discretized crack as ground truth and maintain a very high degree of realism thanks to the real backgrounds used. Here, we propose a significant speed-up of the crack simulation algorithm that allows for an efficient computation of both the single and multicriteria minimum-weight surface problem. In addition, we show how the crack structures can be adapted to the background image by incorporating the voxel gray values into the optimization problem. This unleashes the full potential of generating the cracks based on a parametric stochastic geometry model and opens up new possibilities for adapting training data to new applications.

---


### 9. [UniTra: Learning Unified Transition Representations for Latent World Models](https://arxiv.org/abs/2612.31430)

**<font color=#1a73e8>作者：</font>** Chensheng Wang, Yunfan Li, Boyun Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> World models commonly learn forward dynamics by predicting future states from current states and actions. Yet the same interaction can also be formulated through inverse dynamics, which infers the action from the initial and resulting states, and backward dynamics, which infers the initial state from the action and resulting state. These formulations capture different environment dynamics underlying the same interaction, raising the question of whether they reveal a shared underlying dynamical structure. To answer this question, we propose UniTra, a transition-centric representation learning framework for latent world models. UniTra represents an interaction as a state transition and learns a unified representation across different dynamical formulations. By combining masked-transition prediction with cross-formulation consistency, UniTra encourages the learned representations to capture the underlying dynamical structure shared across different formulations. The resulting representation supports multiple dynamics readouts, including forward prediction, inverse action inference, and backward state inference. Extensive experiments provide empirical evidence for a shared, learnable dynamical structure across these formulations and demonstrate the effectiveness of UniTra in latent world modeling and goal-conditioned planning. Code will be available on GitHub.

---


### 10. [LibSeeker: Compilation Unit-Aware Library Identification for Statically Linked Binaries](https://arxiv.org/abs/2612.31442)

**<font color=#1a73e8>作者：</font>** Marco D'Amico, Michele Carminati, Stefano Zanero 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Identifying third-party libraries in statically linked binaries is crucial for reverse engineering, vulnerability detection, and software supply chain security. Existing approaches typically operate at the function or basic block level, making them sensitive to compiler optimizations and code transformations. This paper presents LibSeeker, a library identification tool that operates at the granularity of Compilation Units (CUs) and leverages the structural properties introduced by compilers and linkers during object file integration. Given a statically linked binary and candidate libraries, LibSeeker uses a multi-stage pipeline to identify embedded libraries. First, it derives instruction-level embeddings from assembly code, processes the Control Flow Graphs (CFGs) of functions with a graph neural network to produce function embeddings, and compares them using cosine similarity. Finally, a novel CU-level matching algorithm identifies CUs and their corresponding libraries. To assess the robustness, generalizability, and scalability of LibSeeker, we evaluate it on a dataset of 1 336 statically linked binaries and more than 100 real-world libraries, compiled with multiple compilers and optimization levels. LibSeeker achieves an F1-score of 0.79, outperforming the baselines under the evaluated conditions. We further assess library version identification and cross-compiler recognition, demonstrating the robustness and scalability of CU-level matching.

---


### 11. [Selecting Reference Regions for Surface Inspection with Sharp Bounds on Mean Patch Deviation](https://arxiv.org/abs/2612.31449)

**<font color=#1a73e8>作者：</font>** Roman V. Maitak, Petr A. Pylov  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Rigid alignment can absorb part of a surface deviation when the region under inspection also contributes to the fit. Holding out that region avoids direct leakage, but the choice of reference regions still controls how precisely its deviation can be recovered. We consider the sample mean of signed normal deviations over a prescribed patch, allowing its internal displacement field to be arbitrary. For a linearized pose model with shared error modes and a joint deterministic error budget, we derive the exact interval of means compatible with the observations. Its maximum half-width gives a target-specific criterion for selecting groups of reference samples. Across 108 synthetic inspection tasks, exhaustive selection of three out of fourteen regions gave a median worst-case half-width of 0.235 mm, compared with 0.438 mm for a pose-volume criterion. A local search that exchanges one region at a time recovered the optimal width in 68 tasks. For one unreliable reference group of unknown location, we show that the minimax error equals the largest clean half-width after two deletions. On five-region designs, optimizing for this failure reduced the median worst-case error from 1.360 to 0.633 mm. A separate spectral calculation gives the exact contribution of a bounded rotation to a fixed linear measurement. The results concern fixed correspondences and analytic surfaces. They do not establish scanner accuracy or conformity of manufactured parts.

---


### 12. [PART++: A Physics-Aware Spatiotemporal Radar Transformer for Class-Agnostic Moving-Object Detection](https://arxiv.org/abs/2612.31450)

**<font color=#1a73e8>作者：</font>** Yinghao Sun, Shuguang Li, Jinliang Shao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Incomplete annotations and sparse radar returns make it difficult to detect rare moving objects and estimate their motion. We present PART++, a spatiotemporal extension of the Physics-Aware Radar Transformer (PART). This fully sparse radar-only model estimates object existence, a representative surface point, and ground-plane velocity across object categories. PART++ initializes object queries from clusters of returns with similar positions and velocities. Doppler consistency and radar cross section (RCS) guide how each query weights returns for velocity estimation and surface localization. Randomly masking annotated boxes and assigning soft existence targets reduce reliance on exhaustive annotations. PART++ calibrates tangential velocity from cluster displacement across sweeps and uses the refined velocities to extrapolate historical query positions for causal attention. With about 1.2 million parameters, PART++ achieves class-agnostic average precision (CA-AP) of 0.8896 on nuScenes with conventional radar and 0.8286 on View-of-Delft (VoD) with four-dimensional (4D) radar. Relative to single-frame PART, PART++ reduces mean average velocity error (mAVE) by 5.7% on nuScenes and by 30.4% on VoD. Quantitative results show robust detection at night, in rain, and under varying degrees of occlusion, while qualitative examples on both datasets show detections of unannotated moving objects. Code and pretrained model weights will be publicly available at this https URL.

---


### 13. [Optimal Consistency-Robustness Tradeoffs for the Learning-Augmented $k$-Server Problem](https://arxiv.org/abs/2612.31462)

**<font color=#1a73e8>作者：</font>** Zhengbin Chen, Yunsen Liang, Xinyu Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the consistency-robustness tradeoff for the $k$-server problem on arbitrary metric spaces with one predicted server index per request. Exact consistency requires the algorithm to match the offline optimum whenever the predicted moves form an optimal solution. We prove that the optimal worst-case competitive ratio under exact consistency is $2k-1$, even for randomized algorithms. For every $k\ge 2$ and $\epsilon>0$, allowing a factor of $1+\epsilon$ on perfect predictions reduces the optimal worst-case ratio by $\Theta(k\min\{1,k\epsilon\})$ for deterministic algorithms and $\Theta(k\min\{1,\sqrt{k\epsilon}\})$ for randomized algorithms. The matching lower bounds hold on the line with all servers starting at one point. Both algorithms achieve these robustness bounds while keeping the expected cost at most $(1+\epsilon)\mathrm{OPT}+C\eta_{\mathrm{pre}}$ for every $\epsilon\ge 0$, with an absolute constant $C$. Under exact consistency, linear dependence on the prefix excess $\eta_{\mathrm{pre}}$ is necessary even for a single incorrect prediction.

---


### 14. [Do We Need Target Networks in Deep Q-Learning? (Comparing targetless DQN with classical DDQN)](https://arxiv.org/abs/2612.31470)

**<font color=#1a73e8>作者：</font>** Arunselvan Ramaswamy, Anton Linder  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We analyze the role of a target network in finding an optimal policy in Deep Q-Learning, an important Deep Reinforcement Learning (DeepRL) algorithm. It is generally regarded as a key component of a successful implementation. We mathematically compare the performance of the DQL with and without a target network in various learning scenarios. We do this by presenting a finite-time analysis for online DQL. We calculate the rate at which the two policies, with and without a target network, diverge. We show that the rate is governed by the average Euclidean distance between the state-actions explored by the two versions. We also found that dropping the target network after some initial training does not affect the quality of the policy found. Surprisingly, we found that dropping the target network reduces training variance, boosting numerical stability in the later training stages. A target network is used by Double Deep Q-Learning (DDQL), a popular variant of DQL, to mitigate the overestimation (of the Q-function) problem. We show that this mitigation is only transient, and they both have identical asymptotic performance. To summarize, our analyses suggest that a target network only contributes to numerical stability, not towards finding an optimal policy or in mitigating the overestimation problem.

---


### 15. [Settling the query complexity of diffusion model sampling](https://arxiv.org/abs/2612.31494)

**<font color=#1a73e8>作者：</font>** Fan Chen, Sitan Chen, Sinho Chewi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A long line of work has established that diffusion models can efficiently sample from arbitrary distributions $\pi$ with bounded second moment, given approximate access to the scores $\nabla \ln \pi_t$ along a diffusion. Prior works showed that it suffices for the number of score queries to scale linearly in the dimension $d$ of the distribution. A recent lower bound showed there exist distributions for which at least $\widetilde \Omega(\sqrt{d})$ queries are necessary, leaving a quadratic gap.
In this work, we present a diffusion sampler that uses $\widetilde{O}(\sqrt{d})$ queries, closing this gap. This is the first result to achieve provable acceleration over the linear rate for arbitrary distributions.
More generally, our algorithm achieves an optimal trade-off between query complexity and robustness to score error. Specifically, given $\epsilon_{\rm sc}$-accurate scores and a trade-off parameter $\eta\in[1/\sqrt{d},1]$, our algorithm uses $\widetilde{O}(\eta d)$ queries to produce a sample with statistical error $\widetilde{O}(\epsilon_{\rm sc}/\sqrt{\eta})$, and we also prove that this trade-off is tight.

---


### 16. [Directed open-endedness: a framework for inhabitable stories](https://arxiv.org/abs/2612.31511)

**<font color=#1a73e8>作者：</font>** Borja G. Leon, Johnny Venables  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> What would it take to live inside a story, free to be someone else, somewhere else, as if it were real? Every established storytelling medium rests on an understood contract with its audience, but none offers terms such as these. Authored media deliver narrative significance, yet audiences participate only as witnesses, with limited agency if any. Open-ended worlds grant real freedom, but their novelty emerges indifferently, and the experience of any particular inhabitant is likely to be mundane. Foundation models are bringing capabilities that, for the first time, lead towards experiences whose contract joins narrative significance with the participant's freedom. We call them inhabitable stories. This emerging medium can be captured by a formal framework we describe as directed open-endedness (DOE), in which a director continuously steers interesting events into a participant's experience in pursuit of a creator's direction, while keeping its steering indistinguishable from the world's own workings. Just as writing a film differs from writing a novel, inhabitable stories ask their creators for a new craft, authoring what a story commits to rather than how it unfolds.

---


### 17. [Propose, Refine and Merge: A Cascade for Solar Filament Instance Segmentation](https://arxiv.org/abs/2612.31520)

**<font color=#1a73e8>作者：</font>** Richmond Azumah, Charan Tej Peeriga, Foungnigue Coulibaly 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Solar filaments are thin, faint structures on full-disk H$\alpha$ images, and the Solar Filament Segmentation Challenge 2026 scores each one as a separate instance with Panoptic Quality (PQ). The labels are noisy: one expert scored against the others reaches only PQ 0.344. We describe how our team moved from semantic baselines (a U-Net with Dice 0.631 but public PQ 0.23) to a cascade that separates the three decisions an instance segmenter must make. A YOLO11 model and a native-resolution U-Net propose candidates generously; a ResNet-34 U-Net refines each candidate's mask from a 5-channel crop and predicts that mask's IoU; and a score-ranked merge keeps the best non-overlapping set. On a 5-fold out-of-fold evaluation over all 707 training images the cascade reaches PQ 0.460 (95\% CI 0.451--0.468), against 0.421 for YOLO alone, and it is better on all five folds. An analysis of how the masks are ranked shows that, on YOLO proposals, the gain comes from redrawn masks rather than from the predicted IoU, which matters only for the weaker U-Net proposals and the final merge. The system placed 132nd of 1,458 teams (private PQ 0.37, public 0.40); we discuss why validation overestimates the hidden-test score. Code, weights and an end-to-end notebook are public.

---


### 18. [Anatomy of Wrongful Arrests: Automated Face Recognition, Evidentiary Independence, and Probable Cause](https://arxiv.org/abs/2612.31528)

**<font color=#1a73e8>作者：</font>** Michael C. King, Kevin W. Bowyer  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automated face recognition (AFR) technology has been shown to be highly accurate at identifying candidates in large galleries under favorable conditions, yet publicly documented investigations have led to the arrest of innocent individuals after AFR was used. These outcomes cannot be explained by matching accuracy alone. This qualitative study examines law-enforcement-initiated AFR investigations and traces how an algorithmically generated candidate, subsequently advanced as an investigative lead, can acquire unwarranted evidentiary significance. The analysis also considers cases in which a person is correctly identified in imagery but is incorrectly associated with the alleged criminal offense. Probe quality, gallery composition, candidate selection, the qualifications and actions of human reviewers, and subsequent investigative decisions all affect that progression. We distinguish visual assessments that depend upon an AFR-originated suspect hypothesis from evidence whose probative value independently connects the person to the alleged criminal event. A post-AFR photo lineup selection or an investigator's agreement may provide useful information without necessarily establishing such independence. Accordingly, a framework is proposed that calls for independently probative evidence before arrest when AFR originated the suspect hypothesis; it is a proposed operational safeguard, not a categorical statement of existing Fourth Amendment law. We also address suspect provenance, disclosure in arrest-warrant applications, differences among professional recommendations, demographic performance, and the benefits of responsible AFR use. The aim is to preserve valuable investigative capabilities while reducing the likelihood that an identity hypothesis will form the basis of a wrongful arrest.

---


### 19. [StateFlow: Modeling Out-of-Sight State Evolution of Video World Model](https://arxiv.org/abs/2612.31529)

**<font color=#1a73e8>作者：</font>** Sihui Ji, Tianyu Wang, Shaoteng Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Current world models can predict future videos conditioned on control signals and historical observations, but mostly focus on static scenes and fail to model how the world evolves out of sight. We study Out-of-Sight State Evolution, predicting how previously observed states have progressed when they return to view, requiring plausible state evolution and consistent static attributes. To address this, we propose StateFlow. First, Space-Time Aware Memory organizes historical frames in a spatio-temporal space indexed by camera pose and time. When generating each chunk, we select frames to maximize spatio-temporal coverage, providing spatial context and temporal evidence for consistent, plausible state prediction. Second, we introduce a two-stage training curriculum: video-splicing pretraining inserts unrelated clips into videos to simulate camera look-away during event progression, improving generalization across diverse types of state evolution; fine-tuning on a customized dataset then enables smooth world changes along camera-revisit trajectories. Experiments on our benchmark and public benchmarks show that our method outperforms existing baselines.

---


### 20. [What goals are ahead? Kerl: Kernel Mean Embedding to scale RL](https://arxiv.org/abs/2612.31531)

**<font color=#1a73e8>作者：</font>** Franki Nguimatsia Tiofack, Theotime Le Hellard, Fabian Schramm 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Goal-conditioned reinforcement learning commonly uses hindsight relabeling to connect state-action pairs in a replay buffer with goals reached later in the same trajectory. By mixing experience from different commanded goals, this implicitly samples from a distribution over goals that is rarely made explicit. We formalize it as the posterior-averaged goal occupancy measure and introduce Kerl, an actor-critic method grounded in its kernel mean embedding. Kerl approximates this embedding in finite dimensions by regressing the critic onto random Fourier features of the relabeled goals. These approximations converge uniformly to their true counterparts and preserve the ranking of actions with high probability. Being explicit, the Kerl embedding can be decoded into the goals the critic expects to follow a single state-action pair, showing that deeper networks encode goals farther ahead, along the structure of the environment. This longer-range foresight yields up to $100\times$ gains over shallow Kerl and unlocks new behaviors in deeper Kerl agents. Kerl outperforms scaled baselines on 7 of the 10 hardest JaxGCRL tasks and, unlike all baselines, successfully navigates humanoid-hardest-maze, where it keeps scaling with compute. Code at this https URL

---


### 21. [Repeated Warnings, Divergent Responses: Protective Behavior, Trust, and Risk Perception in a Tornado Emergency Response](https://arxiv.org/abs/2612.31538)

**<font color=#1a73e8>作者：</font>** Jiuyi Xu, Tolulope Sanni, Jinjia Guo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Emergency warning systems often deliver repeated warnings during natural hazard events, raising the concern that people habituate and respond less over time. However, protective behavior and subjective responses may change differently across repeated warnings. To investigate these changes, we conducted a VR-based tornado-warning study with 24 participants, each receiving 66 warning trials across three counterbalanced modality blocks. We analyzed 1,337 non-tornado trials using human movement data and questionnaires. Our results show that participants entered shelter earlier and spent more time in shelter in later blocks, although the probability of shelter entry did not increase reliably. In contrast, trust declined during the first block, and fear and anxiety were lower after later blocks. In addition, the subjective ratings given after one warning were related to sheltering on the following warning. These findings show that behavioral and subjective responses can diverge in direction and timing, motivating their separate evaluation in repeated-warning systems.

---


### 22. [Image-Dependent Calibration Maps for Compound Segmentation Losses](https://arxiv.org/abs/2612.31541)

**<font color=#1a73e8>作者：</font>** Laurin Lux, Jonas Weidner, Daniel Rueckert 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In many domains, a segmentation network has to provide more than a binary decision: a calibrated probability map. For example, in radiotherapy planning, treatment margins and dose can be defined based on the probability that a specific area (i.e., voxel in the image) belongs to a tumor. However, models trained with compound losses, such as cross-entropy plus soft Dice, encode different posterior probabilities into the same output. This shift is caused by the optimum forced by the compound loss. By balancing the opposing loss gradients at a stationary point, we derive a calibration map $\Psi_{f,D}$ in closed form, parameterized by two properties of the image, the foreground fraction $f$ and the attained Dice $D$. We describe this map for the example of the cross-entropy plus soft Dice compound loss, and show that no beta, Platt, or temperature map can represent $\Psi_{f,D}$, and no map fitted once per model can recover the true posterior of multiple images. In addition to $\Psi_{f,D}$, we propose a foreground-conditioned version of isotonic regression that has sufficient capacity to model $\Psi_{f,D}$ and improves on standard isotonic regression. Without any held-out labels or retraining, correcting with $\Psi_{f,D}$ alone consistently reduces NLL and ECE scores compared to raw outputs. Furthermore, applying a beta or isotonic map fitted on held-out data in conjunction with $\Psi_{f,D}$ is more effective than the respective fitted map alone. Both $\Psi_{f,D}$ and the foreground-conditioned isotonic regression improve the placement of uncertainty margins across three tumor segmentation tasks, measured by the sample-wise IoU of the 0.25-0.75 probability margin.

---


### 23. [MESCO: Learning to Solve Large-Scale TSP with Self-Supervision via MCTS Ensembles](https://arxiv.org/abs/2612.31542)

**<font color=#1a73e8>作者：</font>** Jacob Buckelew, Jose Paolo Talusan, Abhishek Dubey 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many neural methods for solving the Traveling Salesman Problem (TSP) follow the heatmap-guided Monte Carlo Tree Search (MCTS) paradigm, in which a neural network assigns a probability to each edge and MCTS uses those probabilities to guide an improvement search. The strongest of such methods train on solved TSP instances, but at scale, this supervision becomes a bottleneck: exact solvers are intractable beyond a few thousand nodes, and even heuristic solutions cost nearly an hour of CPU time per instance at 10,000 nodes. This cost of supervision, rather than model capacity, appears to be the limit, as a recent study found that at 10,000 nodes, a simple heuristic heatmap beats every neural method, including supervised methods. To address the challenge of scale, we introduce MESCO, which derives supervision from an ensemble of short MCTS rollouts run during training. Each rollout follows the model's current heatmap, samples its own search configuration, and runs for a fixed budget instead of a solve time dictated by the instance. Aggregating the edges selected by the rollouts, weighted by the quality of the solutions they produce, yields a heatmap target that is more informative than any individual rollout's tour, and improves as the model does. To our knowledge, MESCO is the first neural heatmap method whose training targets come from MCTS, the search used at test time, run inside the training loop. MESCO attains the best reported optimality gaps on TSP problems with 1,000 and 10,000 nodes, 0.51% and 1.10%, and is competitive with supervised methods at 500 nodes with a gap of 0.22%. It transfers zero-shot to non-uniform instances, and at 10,000 nodes its supervision costs 3.4x less per training instance than solver labels.

---


### 24. [Text-Guided Protein Region Retrieval and Grounding via Residue-Level Matching](https://arxiv.org/abs/2612.31546)

**<font color=#1a73e8>作者：</font>** Chenchen Han, Fajie Yuan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Searching proteins by functional description raises two questions: which proteins carry the function, and where it resides. Such functions often map to a small recurring domain or motif, yet existing text-protein retrieval models score whole proteins without linking text to residues. We formulate text-guided protein region search and build a sequence-split benchmark whose grounded-retrieval metric requires protein relevance and region overlap (IoU >= 0.5). We propose region-in-context alignment, tying each description to its annotated region's residues while encoding the full protein, supervised by InterPro annotations from a pool of 5.2B UniParc region instances. RegionSeek pairs a late-interaction residue-level retriever with a query-conditioned cross-attention grounder, deploys as a three-stage search (compressed indexing, millisecond curve detector, top-k grounding), and adds a joint global-local extension (RegionSeek+) for unlocalized and cross-ontology queries. On 4,357 queries over 13,720 test proteins, RegionSeek reaches 66.07% grounded-retrieval MAP@100 and 82.61% Family Recall@100 (more than doubling ProTrek-650M with complete-protein predictions: 29.97%, 34.89%), beats ProTrek-650M by 28.0 points in text-to-protein MAP@100, and keeps a 30.87-point grounded lead with 1M distractors (46.62% vs. 15.75%; 44.29% with a 7x smaller 4-bit index). Against an exact same-data single-vector control with the same grounder, RegionSeek leads by 5.44 retrieval and 4.08 grounded MAP@100 points (+9.99 / +8.03 at 1M distractors) and beats its full top-100 grounding (8.26 s) in both grounded MAP@100 and Family Recall@100 by k=10 (0.86 s est.). Beyond InterPro training, controlled checkpoints transfer to absent families, low-identity regions, and held-out labels; RegionSeek+ improves GO and M-CSA retrieval, and the grounder localizes curated catalytic residues (12.33% vs. 2.24% top-1).

---


### 25. [Interpretable Multimodal Depression Screening on Cam-CAN via fMRI Connectivity Graph Neural Networks and Clinical Measures](https://arxiv.org/abs/2612.31555)

**<font color=#1a73e8>作者：</font>** Ruiheng Yu, Martin Katzman, Alexandria Greifenberger 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Population-based screening for Major Depressive Disorder requires balancing sensitivity against specificity to avoid overwhelming clinical resources. Existing screening pipelines often rely on self-report questionnaires and do not integrate neuroimaging with clinical phenotypes. We evaluate multimodal decision-level fusion that combines resting-state fMRI connectivity graphs with clinical measures (sleep quality, anxiety, age) for depression screening. Using the Cam-CAN cohort (N=652; $\sim$15\% reporting depression requiring treatment), we compare graph neural network (GNN) architectures and fusion policies under 5-fold cross-validation with nested validation. A Graph Isomorphism Network with Risk-Union Fusion (RUF) achieves AUC of 0.85 with 62\% sensitivity at 90\% specificity, supporting sensitivity-oriented first-stage screening by flagging risk detected by either modality. Integrated Gradients identifies connectivity biomarkers localizing predominantly to temporal and cingulate regions. These results support interpretable multimodal integration for population-based depression screening.

---


### 26. [COFAT: Correlation-Aware Query Design for Controllable Generation](https://arxiv.org/abs/2612.31560)

**<font color=#1a73e8>作者：</font>** Mohammed Kamran, Maria Bernathova, Raoul Varga 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Conditional generative models should not only produce realistic samples but also reliably follow the requests they are given. Evaluating this requires checking four things: whether the requested attribute combination is feasible, whether the generated sample is obedient to it, and whether it remains realistic and novel. Existing controllability evaluations score obedience, realism or novelty largely in isolation, and take feasibility for granted. The dominant query design, One-Factor-At-a-Time with non-swept attributes fixed at their marginal means (OFAT-$\mu$), ignores dependence between attributes. On correlated attribute spaces it therefore issues requests that rarely or never occur in the data. Generators may then ignore the requested change, undermining the purpose of conditional generation. We introduce a closed-form measure of query atypicality and COFAT, a family of correlation-aware query designs that set non-swept attributes from their conditional rather than marginal distribution, within a framework that scores feasibility, obedience, realism and novelty jointly. For a synthetic generator that is perfectly obedient on feasible requests, switching from OFAT-$\mu$ to COFAT raises measured obedience from 0.15 to 0.99: the query, not the generator, can be the bottleneck. Across three tasks (lesion inpainting, lesion insertion, molecule generation) and against seven baseline designs, COFAT raises obedience (e.g., 0.19 to 0.61 for lesion intensity) and molecule validity (0% to 59%), reduces copying of training samples, and keeps realism comparable. As the target range of the swept attribute is unchanged, these gains come from removing atypical combinations, not from easing the target. The gap between OFAT-$\mu$ and COFAT grows with the correlation between attributes and disappears for independent ones, so it stems from the query, not the model.

---


### 27. [A Frequentist Analysis of Convergence and Regret in Local Bayesian Optimization](https://arxiv.org/abs/2612.31563)

**<font color=#1a73e8>作者：</font>** Alexander von Rohr, Claire Vernade, Christian Fiedler  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Local Bayesian optimization aims to improve an existing design with few noisy function evaluations. Gradient-information Bayesian optimization (GIBO) uses Bayesian experimental design to estimate the gradient at each of its iterates. Larger batches can improve gradient accuracy but leave fewer descent steps within a fixed budget. We develop a frequentist analysis of this tradeoff for a fixed objective in a reproducing kernel Hilbert space under conditionally sub-Gaussian observation noise. We establish time-uniform confidence bounds for Gaussian process gradient estimates and derive sharper kernel-specific bounds on posterior gradient uncertainty. These yield high-probability guarantees for convergence to stationarity. Under local gradient dominance, we derive bounds on last-iterate local simple regret and introduce cumulative recommendation regret. After $T$ function evaluations, both last-iterate and average recommendation regret are $\widetilde{\mathcal O}(T^{-1/2})$ for sufficiently smooth Matérn kernels. For the squared-exponential kernel in fixed dimension, both are $\widetilde{\mathcal O}(T^{-1})$.

---


### 28. [The Causal Geometry of Intelligence](https://arxiv.org/abs/2612.31566)

**<font color=#1a73e8>作者：</font>** Mojtaba Soltanalian  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Intelligence is a remarkable physical phenomenon: one part of the universe can acquire a representation of another and use it to anticipate and influence events beyond its immediate experience. We derive fundamental laws governing the nature, capabilities and evolution of intelligence from the causal structure of reality and the physical means available to it. Classical information-theoretic quantities alone are insufficient to characterize intelligence and its fundamental requirements, which depend on the geometry of causal relationships and the consequences they jointly make possible. We determine fundamental limits on the capabilities attainable with given resources and, conversely, on the evidence, memory, computation, time and physical work required to achieve prescribed capabilities. We establish when a single learner can approach the minimum memory and work requirements while attaining the optimal exponent of computational growth. We develop a constructive mechanism for this purpose based on the successive formation of intelligence, each discovery guiding the next. Acquired knowledge can make previously uninformative observations informative, replace repeated discovery by execution and, in certain systems, transform exponential learning requirements into linear ones. These results reveal how intelligence can change the laws governing its own development. In turn, the knowledge that intelligence will need tomorrow can determine how it must learn today. The classical limits of communication and scaling laws of learning, including the conditions under which intelligence can change these laws, emerge as particular consequences of the theory.

---


### 29. [Tracing Temporal Profiles of Self-Regulated Learning in AI-Scaffolded Multi-Source Writing](https://arxiv.org/abs/2612.31569)

**<font color=#1a73e8>作者：</font>** Onur Ramazan, Tongguang Li, Conrad Borchers 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Self-regulated learning (SRL) unfolds through regulatory processes that change over the course of a task and is a strong predictor of learning outcomes. Temporal learning analytics has increasingly modeled these dynamics, showing how regulatory processes unfold and combine over time. However, it remains unclear what preserving the temporal organization of regulatory processes adds to what can be learned from learners' overall levels of engagement, and whether identified temporal patterns reflect regulation rather than task-production activity. We examined the added value of temporal representation using trace data from 601 secondary students across five countries completing an AI-scaffolded multi-source writing task. Event logs were mapped to processes grounded in the COPES model of SRL and represented across successive 3-minute periods. Dynamic Time Warping and clustering identified two temporal patterns characterized primarily by searching and time monitoring. Temporal and aggregate representations produced substantially different patterns of learner grouping, while differences in writing-related task production across the patterns were small. The two temporal patterns were sensitive to sampling and temporal granularity and should therefore be interpreted as context-dependent configurations of regulatory activity. The findings show that preserving when regulatory processes occur provides information about the organization of SRL beyond learners' overall levels of regulatory engagement.

---


### 30. [Search-Budget Parity Auditing for AutoResearch in Recommender Systems](https://arxiv.org/abs/2612.31572)

**<font color=#1a73e8>作者：</font>** Zhimei Chen, Mu Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> AutoResearch agents increasingly run the experimental loop of recommender-systems research: they implement a method, tune it on validation data and report its gain over baselines. Such a report is trustworthy only under a hidden premise, namely that the baselines received the same search effort as the method. The loop makes this premise fragile. It keeps editing and re-scoring the method while each baseline typically runs once at its defaults, and the report records the gain but not the number of trials behind each side. A gain obtained in this way can be leak-free, correctly measured and honestly reported, so existing audits of benchmark choice, leakage, metrics and post-hoc selection cannot tell how much of it was bought by search. The question is pressing because recommendation harnesses already feed such gains into papers and deployment decisions. To solve this problem, we present Tare, a budget-parity audit that reads the search budget of each side from the run's trace and re-scores the baseline at the method's budget with a reference curve estimated once per benchmark. It splits every claimed gain into an audited gain, a tuning deficit and a reporting gap. In a controlled study that replaces the agent with a scripted keep-if-better searcher, search asymmetry alone lets each of four recommenders on MovieLens-1M beat its own default by 2.48 to 3.20 NDCG@10 points after 20 trials. The audit brings these placebo gains to within 0.17 points of zero, and only 4 of 12 positive cross-family claims survive it. On Gowalla the inflation is smaller, and for one family the audit removes only 54% of a placebo gain, which marks the limit of a random-search reference. Our audit also provides insights into how automated research should account for effort, and its code and raw results will be made publicly available.

---


### 31. [NeuRender: Photorealistic Generative Rendering from Engine Signals](https://arxiv.org/abs/2612.31579)

**<font color=#1a73e8>作者：</font>** Mahesh Reddy, Puria Azadi Moghadam, Ramin Nakhli 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-time rendering has made great progress toward photorealism, yet indirect illumination, translucency, and detailed material appearance still demand costly approximations or artist authoring. Video diffusion models instead learn realistic appearance from real videos, suggesting that learned appearance could complement explicit engine simulation. We present NeuRender, a streaming generative renderer that maps engine signals to photorealistic video. It accepts the two common engine signals: G-buffers, per-pixel maps of geometry and materials, and the engine render, its final output frame. Such signals rarely come with a real-world counterpart, so we derive them from real videos: each video, kept as the target, yields an aligned engine-style render, its estimated G-buffers, and an optional shading residual that conveys lighting details. Trained on these pairs, a single model handles either input signal and renders causally in a few steps. On real-video, game, and synthetic benchmarks and on NeuRender-Unreal, our benchmark of native engine output, NeuRender balances realism and input fidelity better than recent approaches. It tolerates incomplete G-buffers, and joint training beats separate single-mode models in fidelity. NeuRender is a step toward learned photorealistic real-time rendering.

---


### 32. [Models Quote, Code Verifies, Humans Judge: Lessons for AI-Assisted Peer Review](https://arxiv.org/abs/2612.31590)

**<font color=#1a73e8>作者：</font>** Tzu-Chi Yen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> AI engineering and formal verification share a doctrine: trust a model only where a machine can check it. We test it in AI-assisted peer review, a practice some venues now conditionally allow. In $\texttt{refereekit}$, the model answers with page-cited quotations, deterministic scripts check each, and the model drafts the review from verified quotations. Across 100 recent arXiv papers, invented evidence is rare: about 3% of checked evidence in free-form reviews is not in the paper as quoted, under 1% with a one-sentence instruction, and almost none in $\texttt{refereekit}$ drafts. Surprisingly, most failures the checker reported were false alarms: the quotation was on the cited page, but in a form the checker could not match. Venues can integrate quotation checks into review platforms as a guide for chairs. The doctrine holds only as far as its checker does.

---


### 33. [RNAD: A Regime-Normalized, Tail-Robust and Direction-Aware Loss for Deep Time-Series Forecasting](https://arxiv.org/abs/2612.31595)

**<font color=#1a73e8>作者：</font>** Nabeel Ahmad Saidd  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Financial time-series forecasting is commonly optimized with mean squared error (MSE), yet volatility clustering, heavy tails, and regime shifts make a fixed quadratic objective poorly suited. Existing robust losses improve resistance to extreme errors but lack adaptive volatility normalization and explicit directional supervision, while directional objectives such as Generalized Mean Absolute Directional Loss (GMADL) do not integrate volatility scaling, tail adaptation, and noise-aware directional weighting. We introduce Regime-Normalized Adaptive Directional Loss (RNAD), a model-agnostic training objective combining online volatility normalization via batch-scale estimates and an exponential moving average, tail-gated interpolation between quadratic and Charbonnier penalties, and noise-gated directional supervision that attenuates near-zero returns. RNAD requires no architectural changes, adds only a scalar state buffer, and incurs no inference-time overhead. Across nine financial assets, four architectures (PatchTST, iTransformer, N-HiTS, TimeXer), five losses, and three seeds under chronological splits, RNAD achieves the lowest mean RMSE for every backbone, reducing RMSE by 0.086-0.882 units versus the strongest non-RNAD baseline. It also improves MAE and directional accuracy (DA), with the lowest RMSE on all nine assets when paired with PatchTST. Four-step forecasts on US500 and USDJPY improve average DA by 2.39 and 1.41 percentage points, respectively, and reduce flattened RMSE on US500 by 0.3%. Ablations identify directional supervision as the main contributor, with tail adaptation and noise gating providing complementary, regime-dependent gains. Overall, adaptive, volatility-aware loss design offers a lightweight route to better numerical accuracy and directional consistency across financial forecasting architectures.

---


### 34. [Two-Matrix Transformation: Post-Training Quantization for Dual-Valued Networks](https://arxiv.org/abs/2612.31600)

**<font color=#1a73e8>作者：</font>** Vasiliy Alekseev, Egor Maximov, Aleksandr Prutko 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training quantization is widely used to compress large neural networks, and rotation-based methods such as QuaRot, SpinQuant, and FlatQuant are effective for real-valued transformer models. Dual-valued (hypercomplex) networks use dual-number arithmetic for parameter efficiency, but they raise two PTQ questions that are absent in real-valued models: how to define a FlatQuant-style transformation in dual algebra, and how to quantize the coupled real and dual branches. We introduce Two-Matrix Transformation (TMT), a post-training quantization method that extends FlatQuant as a dual-linear reparameterization with learnable matrices $P_r$ and $Q_d$. On dual BERT W3A3, quantizing the real and dual branches with separate activation quantizers is the single largest factor, adding 9.11 Avg-5 points over a joint quantizer (95% CI 8.99-9.24). On top of this branch-aware quantizer, attention-only TMT reaches 81.17 Avg-5 under task-standard metrics, improving over direct-inverse FlatQuant by 2.38 points (95% CI 2.08-2.69); QuaRot- and SpinQuant-style baselines remain competitive within limited-seed uncertainty.

---


### 35. [Hierarchical Embedding of DNA Barcode Taxonomy with Hyperbolic Entailment Cones](https://arxiv.org/abs/2612.31618)

**<font color=#1a73e8>作者：</font>** ZeMing Gong, Austin T. Wang, Chuanqi Tang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> DNA barcodes are widely used to assign specimens to taxa, but existing barcode encoders learn embeddings that do not reflect the taxonomic hierarchy. We embed taxonomic labels and DNA barcodes in a shared hyperbolic space in which each taxon's entailment cone lies inside its parent's cone and does not overlap its siblings' cones. Unlike methods that classify barcodes by matching them against a labelled reference library of exemplar samples, our method can be deployed on barcodes of species not seen during training. Samples are detected as unseen if they lie outside all learnt species cones (84.62% recall), whilst also classifying them at genus level (73.09% accuracy) and higher ranks via nearest-label retrieval. Compared with stacked entailment loss (SEL), our method keeps almost all species cones fully inside their genus cones (99.98% vs. 22.29% for SEL) and SEL detects no unseen species. Relative to an entailment and contrastive baseline adapted from MERU, which does not maintain hierarchical structure between label embeddings from different ranks, our method preserves the hierarchy while flagging far fewer seen-species samples as unseen (8.80% vs. 27.34%) at a similar recall.

---


### 36. [One Miss Is All You Need: High Speed Continuous Key Agreement](https://arxiv.org/abs/2612.31627)

**<font color=#1a73e8>作者：</font>** Yi-Min Lin, Felix Linker, Seungju Lee 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Modern end-to-end encryption relies almost exclusively on public-key cryptography for key establishment, creating a single class of security assumptions threatened by quantum computing, cryptanalysis, and compromised trust. To hedge against these threats, we advocate complementary key establishment under diverse security assumptions by combining multipath transmission with high-speed continuous key agreement. Rather than assuming a permanently unobserved path, this approach expands an adversary's interception burden across space (path diversity) and time, exploiting the difficulty of losslessly capturing high-volume traffic.
We present OMIA, an asynchronous, symmetric-only continuous key agreement protocol resilient to arbitrary packet loss and reordering. Incorporating a single key update missed by the adversary guarantees secrecy and authenticity for all subsequent keys. Because OMIA uses only symmetric encryption and hash functions, it avoids public-key hardness assumptions and sustains 1,000 key updates per second using $0.5\%$ of an Apple M4 core across both endpoints and $0.94~$Mbit/s per direction (at a $50~$ms round-trip time). Integrated alongside existing protocols, OMIA increases the cost of compromising long-lived sessions, because an adversary must both break public-key establishment and maintain continuous, lossless observation across all paths.

---


### 37. [Planning with Value-Aware Learned Goals for Hierarchical Reinforcement Learning](https://arxiv.org/abs/2612.31641)

**<font color=#1a73e8>作者：</font>** M. Okan Araz, Haldun Balim, Na Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hierarchical reinforcement learning (HRL) decomposes long-horizon decision making across temporal scales, with a high-level policy periodically specifying goals and a low-level controller realizing them through primitive actions. Departing from the conventional use of learned goal-conditioned policies for low-level control, we introduce Value-Aware Latent-Space Planning (VALP), a novel low-level policy-free framework that combines reinforcement learning for strategic decision making with world model-based planning for closed-loop control. VALP learns a compact, value-aware latent space that preserves task-relevant information, in which a high-level policy specifies temporally extended abstract goals, while a model-predictive planner directly synthesizes primitive actions by planning through a learned latent world model toward these objectives. By coupling value-based representation learning and model-based planning, VALP separates learning task-relevant objectives for long-horizon decision making from their realization through short-horizon control. VALP significantly outperforms state-of-the-art HRL methods on long-horizon control tasks. Our findings highlight the importance of a task-relevant communication interface for hierarchical control and demonstrate how reinforcement learning for long-horizon decision making can be effectively combined with world model-based control for goal realization.

---


### 38. [Continuously-Augmented Hybrid Masked Diffusion Model for Data Imputation](https://arxiv.org/abs/2612.31654)

**<font color=#1a73e8>作者：</font>** Kijung Jeon, Molei Tao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Missing data is pervasive in real-world datasets, arising from sensor failures, image occlusions, and incomplete reporting. Completing such datasets requires generating plausible values for the missing entries conditioned on the observed ones, while preserving the observations exactly. Recent Gaussian diffusion imputers reconstruct missing values by progressively removing noise, with observed-value consistency handled through conditional training or sampling-time corrections such as clamping, projection, and repainting. Masked diffusion instead learns to fill masked entries from available context, directly reflecting the imputation task. To leverage this inductive bias for imputation, we introduce Continuously-Augmented Hybrid Masked Diffusion (CAHMD), a masked diffusion framework for hybrid data whose conditional sampler leaves observed coordinates unchanged by construction. CAHMD extends masked diffusion beyond purely discrete data by attaching coordinate-wise auxiliary continuous latents to masked entries, providing a denoising channel before values are revealed. When training data are partially observed, we also introduce observed-mask gating, an observed-data masked reconstruction principle that uses available entries as pseudo-missing targets and avoids repeated EM-style imputation steps. Across tabular, image, and image-caption benchmarks, CAHMD gives a strong reconstruction-perception-efficiency trade-off while reducing the training cost of EM-style self-imputation and the inference cost of repainting-style inner loops.

---


### 39. [Spatial Communication Complexity of Proper Halfspace Learning](https://arxiv.org/abs/2612.31662)

**<font color=#1a73e8>作者：</font>** Vera Yang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the communication required for agnostic learning of homogeneous halfspaces in $\mathbb{R}^D$ when each transmitted bit is charged by the distance it travels. For each physical dimension $p$, we give feature marginals on $\Theta(D)$ unit-separated terminals in $\mathbb{R}^p$ for which both proper and improper learning have optimal worst-case expected cost $\Theta(D^{1+1/p})$ bit-meters, over all conditional label distributions. The bounds hold for any sufficiently small positive excess risk and arbitrarily high confidence. The learner may choose the terminal positions, network, and output location in advance; the lower bounds remain valid when each terminal is given its exact conditional label probabilities.
We also exhibit a restricted family of conditional label distributions with the same feature marginals for which proper learning still costs $\Theta(D^{1+1/p})$ bit-meters, while improper learning requires no communication.

---


### 40. [Tracing Compositional Instability: Temporal Dynamics of Attribute-Object Correspondence in Diffusion Transformers](https://arxiv.org/abs/2612.31664)

**<font color=#1a73e8>作者：</font>** Ada Gorgun, Mattia Segu, Lukas Hoyer 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern text-to-image diffusion models achieve remarkable visual fidelity, yet can fail even on simple compositions in which two objects must each realize their respective attribute. We study how such failures emerge in multimodal diffusion transformers (MMDiTs), where text and image representations are jointly updated throughout generation. Evaluation based only on the final generated image cannot reveal how these failures develop internally: is the requested composition incorrect from the beginning, or changes as denoising proceeds? We therefore introduce a controlled compositional benchmark that systematically varies attribute-object compositions and the conditions under which different bindings compete. Analysing token-representation geometry across blocks and denoising time, we trace how attribute-object bindings evolve in state-of-the-art MMDiT models SD3.5 and FLUX.1-dev. We find that binding can be supported at earlier stages of the computation but becomes unstable across model depth and denoising time. These observations motivate a test-time steering approach that uses the temporal evolution of internal representations as feedback to selectively guide generation to correct binding. On SD3.5, this approach substantially improves compositional success and compares favourably with existing methods for compositional generation. Together, our results characterize compositional binding not as a fixed property of the prompt representation, but as dynamically evolving throughout generation, with temporal diagnosis providing actionable feedback for intervention.

---


### 41. [LADS: A low-SNR Sonar Video Counting Dataset with Weak Inverse-Sampled Labels](https://arxiv.org/abs/2612.31672)

**<font color=#1a73e8>作者：</font>** Suzanne Stathatos, Michael Hobley, Henry Gaston 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Computer vision systems struggle with learning to count moving objects in low-SNR video, while humans can do so with just a few training examples. To foster research in this area, we introduce the LArge long-video Dataset for counting in Sonar (LADS), which includes a full-season salmon run on the Kenai River recorded over 3 months from 5 sonar sensors. It contains 3,622 annotated hours with 440k unique fish. The dataset embodies an important real-world application presenting three challenges. First, the video is low-SNR, typical of sonar and night video. Second, the appearance of the objects (fish) and the background change over the course of the season. Third, the expert annotations are points, not bounding boxes, and in a fifth of the clips the annotators marked only the first F fish and left the rest of the clip uncounted. For these clips, the only count information is the time taken to reach the F-th fish. We introduce a new kind of learning from time-to-F inverse-sampled count labels. We train a counter on these labels that outperforms others trained on stronger point and bounding-box annotations. LADS enables novel research on weak-to-dense supervision, interval-valued count learning, and generalization in long-form, low-SNR video. The dataset is available at this https URL. The code is at this https URL. The project website is this https URL.

---


### 42. [Learning Action-Conditioned World Model through Point Trajectory Forecasting](https://arxiv.org/abs/2612.31674)

**<font color=#1a73e8>作者：</font>** Yuanbin Man, Miao Yin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Predicting how the dynamic world evolves in response to robotic actions is fundamental to policy learning and evaluation. In particular, accurate wrist-view prediction is essential for fine-gained manipulation. While recent video world models have explored joint prediction of external and wrist views, maintaining their geometric and temporal consistency remains challenging, as wrist-mounted cameras undergo continuous viewpoint changes during robotic manipulation, unlike fixed external cameras. Consequently, existing approaches often suffer from cross-view inconsistency, geometric drift, and blurry wrist-view predictions. To address these challenges, we propose an action-conditioned multi-view world model that jointly predicts future visual observations and 3D trajectories, explicitly modeling persistent 3D structure to enable geometrically and temporally consistent future state prediction. Specifically, we introduce a Mixture-of-Transformers (MoT) architecture that facilitates feature sharing and mutual information exchange between visual latent and 3D trajectory prediction. Furthermore, we integrate in-flight inference with diffusion forcing to enable efficient long-horizon autoregressive generation. Extensive experiments on the DROID dataset and our in-lab-collected dual-arm robotic manipulation dataset demonstrate that the proposed framework outperforms state-of-the-art world models by approximately 2.2 dB in PSNR and reduces 3D error by 38.9\%, highlighting its effectiveness in generating high-fidelity and geometrically consistent future observations.

---


### 43. [What Formal and Natural-Language Representations of Mathematics Share: A Lean-Verified Analysis through the Lens of the Platonic Representation Hypothesis](https://arxiv.org/abs/2612.31683)

**<font color=#1a73e8>作者：</font>** Fatih Kutlu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> If two theorems have similar representations in Lean, do their English descriptions also have similar representations? This study examines how far this agreement depends on the names of mathematical constants and on the logical structure of the statements. The analysis uses 8,000 mathlib theorems and five frozen encoders applied to both Lean and English, giving 25 encoder pairs. Linear centered kernel alignment (CKA) measures how closely the two sets of representations agree on which theorems are similar. In the main sample of 4,000 theorems, mean CKA was 0.406 for single observations and 0.636 after a reliability correction based on multiple versions of each theorem (CKA*). Hypotheses, criteria and decision rules were fixed before the main analysis. On 1,713 theorems, three interventions could be compared while the English descriptions were held fixed. Replacing non-logical constants with aliases that Lean verified as definitionally equal to the originals reduced CKA* by 0.367 on average; changing a quantifier reduced it by 0.005 and removing a hypothesis by 0.009. Across encoder pairs, the mean relative decrease under alias substitution was 54.2% (95% bootstrap interval 52.3-56.0%). The two structural changes also had little effect on the similarities among Lean representations alone, and encoders trained on Lean or code data did not change this pattern. For these encoders, high linear alignment between Lean and English does not by itself establish sensitivity to changes in logical structure.

---


### 44. [Hidden sub-type failures in conformal intrusion detection: Sub-type-max conformal triage with per-attack coverage guarantees for IoT networks](https://arxiv.org/abs/2612.31686)

**<font color=#1a73e8>作者：</font>** Alireza Mohammadi, Ali Yavari  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine-learning intrusion detection systems (IDSs) for IoT networks are increasingly paired with conformal prediction to produce distribution-free prediction sets and route ambiguous traffic to analysts. The established safeguard for rare attacks is class-conditional (Mondrian) calibration at the attack-family level. We show this safeguard is insufficient: attack families are mixtures of sub-types with widely varying difficulty, so a family-level guarantee is satisfied by easy, abundant sub-types while hard, rare ones fail silently. On CICIoMT2024, CICIoT2023 and Edge-IIoTset, after removing a capture-time artefact and other leakage sources, family-level Mondrian calibration attains its nominal 95% family coverage, yet the worst-covered sub-type is covered in only 0.01--0.66 of cases across three classifier families. We propose Sub-type-Max Conformal Prediction (SubMax-CP), a post-hoc rule that computes a conformal threshold per attack sub-type, assigns each family the most permissive threshold of its sub-types, and pools sub-types too rare for individual calibration, while the IDS still predicts only families at run time. We prove that SubMax-CP guarantees $1 - \alpha$ coverage for every sub-type with at least $\lceil (1 - \alpha)/\alpha \rceil$ calibration samples. Across 216 settings (three datasets, three classifiers, two scores, four miscoverage levels, three seeds), SubMax-CP meets the per-sub-type target in 81--90% of settings, versus 3--17% for family-level Mondrian CP and 26--42% for clustered CP. At $\alpha = 0.05$, it raises worst sub-type coverage to 0.93--0.95 while escalating 1.6--18.3% of flows, whereas a bottom-up sub-type classifier escalates 28--100%. SubMax-CP thus turns conformal triage from an average-case into a per-attack guarantee at a viable analyst workload.

---


### 45. [In Sync, In Order: Synchronized Monotone Phases for Ordinal Contrastive Learning](https://arxiv.org/abs/2612.31693)

**<font color=#1a73e8>作者：</font>** Nagham Omar, Avigdor Gal  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Ordinal contrastive learning pulls together examples with close grades and pushes apart distant ones, but leaves the predictor to convention: an order-agnostic loss, a preset switch, joint training, or k-NN. Existing methods miss ordering at two levels: the predictor has a non-monotone loss or none, and the encoder is kept at its last epoch or chosen by a loss or error, while the order of its representation peaks early and erodes. We extend monotonicity to the representation, prove which contrastive losses satisfy it, and propose Synchronized Ordinal training (SyncOrd), a training pipeline for any ordinal contrastive loss that trains encoder and classifier in phases ended by a plateau of a weight or validation signal, switching once (Single-SyncOrd) or back and forth (Multi-SyncOrd), uses a monotone classification loss, and rolls each module back to its most ordinal state. On eight image datasets, six held out from tuning, five losses, and five frozen vision and vision-language backbones, Multi-SyncOrd lowers the average mean absolute error and raises the rank correlation between embedding and label distances by up to 27% and 39% over the original protocols, improving both in all 25 loss-backbone pairs, with higher accuracy. Of SyncOrd's parts, the rollback keeps the representation ordinal, plateau-ended phases make predictions more ordinal than a preset switch, and switching back and forth bounds the cost of a mistimed switch.

---


### 46. [Calibration-Preserving Source-Free Detector Adaptation for Detection and Tracking in Low-SNR Video](https://arxiv.org/abs/2612.31701)

**<font color=#1a73e8>作者：</font>** Suzanne Stathatos, Markus Marks, Michael Hobley 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In imagery and video with low signal-to-noise ratios (SNR), including cell microscopy, sonar surveys, and wildlife video, self-training approaches for domain adaptation result in higher detector performance at the cost of detector miscalibration. We show how existing self-training methods boost detections' confidence scores, which boosts detector performance, but makes source-defined tracking thresholds ineffective. We demonstrate this phenomenon across three datasets and two detectors. We propose a modified self-training approach that uses temporal persistence to keep the confidence distribution closer to that of the source model. We also add a weak count label to existing unsupervised source-free adaptation methods, and show when this additional weak signal improves detection and tracking performance. Our framework allows for fair comparison across adaptation methods, and our method increases both mAP$_{50}$ and HOTA target performance on low-SNR datasets. Project webpage is at this https URL. Code is at this https URL.

---


### 47. [Interactions between tree search and task simplification in planning](https://arxiv.org/abs/2612.31704)

**<font color=#1a73e8>作者：</font>** Jeroen Olieslagers, Mark K. Ho  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Humans can flexibly solve novel, complex problems by planning. This involves forming an internal model of a task, reasoning about possibilities in that model, and selecting effective actions. However, these cognitive operations are costly and humans have limited cognitive resources, necessitating the use of resource rational planning strategies. Here, we analyze the interaction of two broad strategies: heuristic tree search and task simplification. We propose a framework for interleaving tree search with task simplification, present a concrete algorithmic instantiation of this approach, and prove it finds the optimal policy whenever simpler versions of a task yield optimistic estimates of more complex ones. When applied to tasks such as Rush Hour and Sokoban, our approach can substantially decrease the amount of computation required to find a solution. These results reveal how the interaction of resource rational strategies can lead to efficiencies above and beyond the individual strategies.

---


### 48. [Belief-Aware Decision Transformers for Geosteering: Sequence Modeling under Geological Uncertainty and Offline-to-Online Adaptation](https://arxiv.org/abs/2612.31710)

**<font color=#1a73e8>作者：</font>** Hibat Errahmen Djecta, Sergey Alyaev, Kristian Fossum 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Some decisions cannot wait for complete information, and their consequences cannot be undone. Drilling a well through uncertain geology is one such challenge: each steering action fixes part of the path while the surrounding rock layers are still being inferred from noisy measurements. We evaluate Decision Transformers trained on simulated trajectories generated by a reinforcement-learning agent coupled with a particle filter. Each policy drills unseen simulated wells in closed loop. The standard Decision Transformer achieves greater reservoir contact than its demonstrator, and predicting reservoir-boundary distances as an auxiliary task further improves steering. A context-length evaluation shows that using the full drilling history does not necessarily improve outcomes, supporting model selection based on executed trajectories. We compare architectures that predict boundary distances, use them alongside latent features, or restrict steering to those distances alone. The distance-only model produces less accurate physical estimates and does not reliably benefit from correction. Under degraded sensor conditions, particle-filter updates to estimates used alongside latent features improve steering without policy retraining. Using base distance and layer dip, together with training that exposes the action head to corrected estimates, also makes the strict bottleneck responsive to accurate correction. In a simulator analog of a competition well, the policies achieve reservoir-contact outcomes comparable to the top quarter of human participants. The geoscientific insight is that improved reservoir-boundary estimates do not automatically improve reservoir contact: their value depends on the geological representation and how the steering policy uses updated information. Validation across geological settings and field conditions remains necessary.

---


### 49. [Understanding AI Psychosis as a Culture-Bound Syndrome: Intervention Approaches for AI-Grounded Interactional Distress](https://arxiv.org/abs/2612.31715)

**<font color=#1a73e8>作者：</font>** Sachin R. Pendse, Etienne Brisson, Matthew Flathers 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Terms like "AI psychosis" are increasingly used to describe a phenomenon in which intense conversations with AI chatbots co-occur alongside destabilizing crises, seemingly revelatory insights, and moments of deeply painful social disconnection. In this study, we combine semi-structured interviews with 11 peer supporters for AI-related distress with a large-scale analysis of online discourse around "AI psychosis" (and related terms) to argue that AI psychosis is a new and uniquely stigmatized culture-bound syndrome. We argue that the lived experience of AI psychosis is closely tied to our particular cultural moment of rapid AI development, chatbot ubiquity, and debates surrounding both. Through our analyses, we find an on-the-ground reality in which people experiencing symptoms (and their loved ones) find themselves in dire need of interventions that are tailored to the dynamics of both chatbot interaction and changing societal perceptions around AI, but instead end up misunderstood, dismissed, or even shamed for experiencing what we broadly dub AI-grounded interactional distress. Leveraging this construct, we propose intervention approaches for technical, interpersonal, and societal contexts.

---


### 50. [Unrelated Is Not Opposed: A Signed Scale for Meaning Preservation](https://arxiv.org/abs/2612.31726)

**<font color=#1a73e8>作者：</font>** David Beauchemin, Richard Khoury  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Meaning preservation metrics output a non-negative score and cannot represent opposition: MeaningBERT scores "The price of gas rose this week" and "The price of gas fell this week" at 76.42 out of 100. We propose a signed scale on that weights an existing similarity metric by the probability, given by a polarity head, that one sentence contradicts the other, so unrelated sentences score 0 and contradictions score below that. A polarity head trained on inference data with generated identical, unrelated, and antonym pairs catches negations and most unseen antonyms, which a negation word list cannot. At a threshold of 50, contradictions make up 14.10% of the pairs an unsigned metric accepts, against 1.26% to 2.03% with the signed score. When each method keeps the same share of entailments (98.43%), the SICK test contradictions accepted, out of 712, fall from 313 to 33.20 on average with our recommended head and to 20 with an off-the-shelf inference model, and the reduction comes from the contradiction probability, not from the sign.

---


> [!TIP]
> 当前位于：**1-50**（第 1/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | [601-650](./part-13.md) | [651-655](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
