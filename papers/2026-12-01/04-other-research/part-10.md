# 📦 其他研究 | 2026年12月01日

> 本类共 **485** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**451-485**（第 10/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-485**

---

### 451. [SEGUE: Visual Signal as Exclusive Guidance for One-Shot Transition Effect Generation](https://arxiv.org/abs/2611.37712)

**<font color=#1a73e8>作者：</font>** Emir Kisa, Victor Escorcia, Junho Kim 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> One-Shot Transition Effect Generation (TEG) aims to bridge two video clips using a transition effect provided in a reference clip. However, existing methods learn a text shortcut: they rely heavily on prompts with detailed effect descriptions, and the visual transition signal loses its weight. We present SEGUE, a framework designed to read the transition strictly from the visual demonstration via two key mechanisms: i) Visual reference isolation during training, pairing inputs with effect-free neutral prompts and applying a one-way attention mask that keeps the reference independent of the target; and ii) Null-reference guidance at inference, which defines the unconditional path as a dissolve of the reference endpoints to isolate and amplify the visual transition effect. SEGUE flexibly supports endpoints that are video clips, static images, or absent, unifying two-sided TEG and single-sided visual effect transfer within a single model. We also introduce the SEGUE-Benchmark, a cross-paired dataset of 1,692 transition classes and 56,368 training pairs spanning creative presets, parametric procedural transitions, and visual effects. On held-out effects, SEGUE outperforms baselines adapted to TEG and previous visual effect transfer methods even without a detailed effect description in the prompt, serving as the first open-source framework for one-shot TEG.

---


### 452. [Every Model Has Its Moment: Multi-Diffusion Hypothesis Sharing for Real-World Image Super-Resolution](https://arxiv.org/abs/2611.37728)

**<font color=#1a73e8>作者：</font>** Zhong Ji, Yiliang Zhao, Jingren Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world image super-resolution (Real-ISR) systems commit to one diffusion restorer, though available restorers bring distinct priors and fail on different inputs. We inspect sampling trajectories: under a shared LQ-relative score, DiffBIR, SeeSR, DiT4SR, and DP2O-FLUX trade the lead as denoising proceeds, changing leader at least once on 16 of 20 sampled RealSR_512 images, so the best estimate is a moving target, not a fixed model. However, combining them so their strengths offset is difficult: their latent parameterizations, schedules, and state-transition rules preclude direct state exchange, so prior systems compare final outputs or chain restorers. Capturing it requires progress-aligned comparison and injection that leaves each recipient's native dynamics intact. SyncShare meets both without training. Branches pause on a normalized-progress grid, ranking RGB hypotheses by relative gain over bicubic LR across four no-reference metrics. A loser receives only the displacement to the winner in its own encoder space, so agreement transfers nothing, and its native sampler resumes. Each branch keeps its own continuation beside at most one injected alternative, so the pool cannot converge onto one trajectory. On four real-world benchmarks, SyncShare leads on CLIPIQA+, MUSIQ, MANIQA, and held-out TOPIQ-NR, lifting DP2O-FLUX on RealLR200 from 0.7334/0.5824 to 0.7738/0.6269 in CLIPIQA+/MANIQA. Ablations place the gain in the protocol, not in pooling: dual-path relative injection outperforms final-stage sharing. Needing neither retraining nor a shared latent space, it extends to newly released restorers, turning a frozen pool into one stronger model.

---


### 453. [Disagreeing for All the Wrong Reasons](https://arxiv.org/abs/2611.37730)

**<font color=#1a73e8>作者：</font>** Carlos Bernardino, Joao Tiago Aparicio  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reviewers can inspect only a small fraction of a classifier's decisions, so a useful uncertainty score must bring its errors to the front of the queue. An ensemble offers two signals for this task, the entropy of its mean prediction and disagreement among its members. We compare them with the classifier's labels held fixed. In a two-regime Gaussian logit model, member scatter can help identify errors when its variance differs between regimes. The main result bounds the change in conditional error probability attributable to scatter by a quantity proportional to the inverse of ensemble size. More members can therefore make the regime easier to distinguish while reducing the extra error information it provides. This result concerns classification by the mean logit. Separately, simulations using mean probabilities cover ensembles of 3 to 50 members, five scatter ratios and 200 repeated studies per setting. At a 10\% review budget, disagreement alone captures 13 to 65 percentage points fewer errors than entropy. A score derived from the mean-logit posterior gains at most 3.7 points; it is a comparator, not an optimal bound for the simulated classifier. These findings explain one reason why a clearer disagreement signal need not produce a better review queue.

---


### 454. [What an RL agent relearns, retains and overlooks when its world is patched](https://arxiv.org/abs/2611.37737)

**<font color=#1a73e8>作者：</font>** Ding Wang, Xingyu Guo, Junru Jin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) agents are trained in one version of a world and deployed in the next, yet how a policy absorbs a real change is rarely measured, because real changes cannot be undone. In a game under active development they can be: every update (patch) is a documented list of rule edits, each of which can be reverted. Here we present SpireZero, a small agent that learns Slay the Spire 2 from its own play on the released game code, and follow it through real updates. SpireZero wins 73% of games at the highest difficulty, matching an independent, more heavily engineered agent. Small learning steps keep it improving over billions of decisions without loss of plasticity. One update, traced to a single card, was repaired within hours without loss of earlier skill; another, spread over 40 cards, only slowly. Both agents share one limit: abandoned options are rarely found again, and strategies that need several cards together are rarely found at all.

---


### 455. [SeenRef: How Reference Choice Distorts Few-Shot Style-Adaptation Scores](https://arxiv.org/abs/2611.37741)

**<font color=#1a73e8>作者：</font>** Jiwoo Jung, Daecheol An  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Few-shot style adaptation is evaluated by asking an authorship verifier how close a system's output is to reference texts by the target author, and the score is read as closeness to that author. We show that the score depends on which texts serve as the reference: when they are the system's own examples, as in the three protocols we read, it is not a reliable measure of closeness to the author. On a Korean and English benchmark where the author's own text is known, a reference that the adapter was trained on places its output closer to the author than unseen references do, and on LUAR above the author. Memorisation alone does not explain this: an adapter that reproduces its training texts in 1.7% of cases has the same estimated inflation as one that does so in 95.5%, and the inflation persists, somewhat reduced, when shared spans are masked. Two simple remedies fall short. Early stopping makes the inflation of the default adapter undetectable but degrades its outputs, and scoring against the author's own text with the same verifier confounds style with shared wording. We introduce SeenRef, which rescores outputs against several unseen texts by the author and reports the difference. With two simple filters, the same score selects outputs closer to the author's text. We detect no inflation with a larger training set or in a scaled-down rerun of AuthorMix.

---


### 456. [Learning Patient Representations from Partial Observations through Reconstruction and Latent Prediction](https://arxiv.org/abs/2611.37749)

**<font color=#1a73e8>作者：</font>** Max Krähenmann, Andrea Agostini, Simon Böhi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Intensive-care records only provide partial observations of a patient: measurements are sparse, irregular and noisy, and their choice and timing follow clinical practices that vary across clinicians and hospitals. Moreover, clinical risk and diagnosis predictions are most useful early on in a stay, and labels for these tasks are scarce and costly to acquire, as many require expert review. Self-supervised pretraining can learn the structure of large unlabelled cohorts and yield reusable representations, but its dominant objectives, masked reconstruction and forecasting, operate in input space: they supervise the representation only through errors on individual measured values, which incentivizes retaining low-level detail instead of semantics. We introduce GLIMPSE (Global Latent Inference and Masked Prediction for Sparse EHR), a sparse masked autoencoder that encodes only observed measurements and adds a latent prediction objective whose target lies largely outside its context: it predicts the representation of a whole stay from a glimpse of it. On two adult and one paediatric cohort, GLIMPSE learns better representations than state-of-the-art self-supervised encoders for mortality, length-of-stay and diagnosis prediction, and its advantage over these encoders grows when labels are scarce and holds when observations are limited.

---


### 457. [AtomEx: Atomic Explanations of Vision Transformers with Integer Scorecards](https://arxiv.org/abs/2611.37752)

**<font color=#1a73e8>作者：</font>** Magdalena Trędowicz, Łukasz Struski, Arkadiusz Lewicki 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A visual explanation should make its components understandable and give a simple rule for combining them. Heat maps show where the relevant evidence lies, but not how it combines into a decision. We introduce AtomEx, a method that explains the class decision of a frozen vision transformer using recurring spatial components and an integer scorecard. A component earns points when its area exceeds its threshold, and the image is accepted when the total reaches the required score. AtomEx learns the components from the classifier's own tokens and decisions, without a segmentation model or part annotations. To learn the components, we use a monotone surrogate that reads only their maps, together with total variation on a 56 x 56 lattice, which favors smaller and less fragmented components. The scorecard is then fitted on the frozen components. Across twenty randomly sampled ImageNet classes, these positive-evidence cards achieve 98.4% balanced fidelity to the teacher, versus 98.9% for the surrogate; 58 of 60 cards use four to six components. Two-sided cards can additionally represent evidence against the class. The components often correspond to recognizable parts and localize evidence competitively with most attribution methods, although LeGrad is more precise. AtomEx thus turns a visual explanation into an explicit procedure: identify the components, compare their areas with the thresholds, and add up the points. Project page: this https URL.

---


### 458. [Generative Energy-Based Modeling of Binary Data with Hypernetworks](https://arxiv.org/abs/2611.37755)

**<font color=#1a73e8>作者：</font>** Nicolas Armando Cabrera Carpio, Antonio Paes, Gabriel Pedro Lima Moyses Fernandes 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Binary image codes provide a common space in which to learn an energy for generation and inference. We introduce HyperIsing, a model in which a hypernetwork computes spin fields and couplings from the configuration being scored. This dependence allows for effective interactions beyond fixed pairs. We train the energy by ranking data codes against corrupted alternatives and, for labeled data, by comparing the energies assigned to candidate classes. On MNIST, the same fitted energy supports classification, class-conditional generation, joint image restoration and label inference. With the decoder and the number of latent proposals held fixed, search based on observed-pixel fidelity alone gives lower reconstruction error; joint inference returns a class estimate alongside the image. For unconditional cat-image generation, the method with the lowest feature likelihood divergence changes with the reference: pixel diffusion ranks first against original images, whereas HyperIsing ranks first against autoencoder reconstructions at settings selected on the evaluated grid. These results distinguish matching the distribution of decoded data from matching the original image distribution.

---


### 459. [Universality of certifiably 1-Lipschitz ReLU networks](https://arxiv.org/abs/2611.37762)

**<font color=#1a73e8>作者：</font>** Alexis Goujon  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Computing the Lipschitz constant of a neural network is NP-hard and intractable at practical network sizes. Certifiably 1-Lipschitz ReLU networks are therefore typically trained under a tractable layer-wise certificate: every weight matrix is constrained to have norm at most one. Experiments and negative representation results suggested that this sufficient condition is overly restrictive, motivating other activations and architectures under the same layer-wise paradigm to improve performance. Yet none of these is known to be universal for vector-valued maps with Euclidean norms. We prove that, in fact, plain ReLU networks under this constraint are dense, uniformly on compact sets, in the 1-Lipschitz maps R^d -> R^m, for all d and m. Our proof has been formally verified in Lean 4 with Mathlib.

---


### 460. [Staged Contrastive Pretraining of Heterogeneous Pathology Cohorts: Aligning H&E with IHC, Transcriptomics, and Proteomics](https://arxiv.org/abs/2611.37768)

**<font color=#1a73e8>作者：</font>** Olaide N. Oyelade, Hui Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate HER2 assessment guides breast cancer therapy, yet most deep learning approaches rely on a single stain or modality and a single cohort. The motivation of the study is driven by the need to understand the implications of both transcriptomics and proteomics data in informing multimodal contrastive learning of heterogeneous pathology. In addition, we seek to know if staged pairing of multimodal data can improve HER2 scoring since HER2-low matters clinically and H&E-only scoring is hard. We aim to leverage this multimodal contrastive learning to improve tumor classification, HER2 scoring, and typing of expressed protein. We present a multimodal self-supervised pretraining framework that learns a shared representation from paired H&E and IHC images, transcriptomics, and proteomics. Because no public dataset provides all four modalities for the same patients, we pretrain on three complementary sources: ACROBAT (H&E-IHC), TCGA-BRCA (H&E-RNA), and CPTAC-BRCA (H&E-protein), in a staged learning approach through warm starts with incremental modality pairing. A presence-masked loss handles modalities that are missing from each sample, so partially paired data can be used without imputation. Our contribution is the combination of cross-source, missing-modality-aware multimodal pretraining with pathology-specific downstream tasks, not a new contrastive objective.

---


### 461. [Beyond a single frame: multi-frame reflection removal](https://arxiv.org/abs/2611.37792)

**<font color=#1a73e8>作者：</font>** Yu Chen, Xi Tong, Jinlei Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-frame reflection removal (MFRR) offers a promising research direction by exploiting complementary information across different viewpoints. However, it remains underexplored due to the scarcity of training data, complex cross-frame dependencies, and interference from local motion. In this paper, we attempt to address these issues. First of all, we introduce MulVi, the pioneering dataset specifically designed for MFRR, consisting of a training set generated through 3D scene-based rendering and real-world benchmarks for comprehensive evaluation. Building upon MulVi, we propose MFRR-DiT, an end-to-end Diffusion Transformer framework that formulates MFRR as a multi-image-conditioned generation task, enabling cross-view information aggregation without explicit geometric alignment. To better exploit the anchor-centric nature of MFRR, we develop Anchor-Centric Attention (ACA), which regulates cross-frame interactions to facilitate complementary information aggregation while mitigating interference from local motion. Furthermore, we introduce a test-time frame sampler that accommodates a variable number of candidate frames and selects informative and complementary auxiliary observations. Extensive experiments demonstrate that MFRR-DiT outperforms existing reflection removal methods on challenging real-world benchmarks.

---


### 462. [Generating Graphs for a Reason: Explanation-Conditioned Adapters for Discrete Flow Matching](https://arxiv.org/abs/2611.37801)

**<font color=#1a73e8>作者：</font>** Jonas Teufel, Clemens Binz, Pascal Friederich  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative models based on discrete flow matching can now efficiently produce molecular graphs for a specified target property. The properties of a graph often result from particular structural motifs within it. However, since different motifs can lead to the same property value, conditioning on the value alone offers no control over which of them a generated graph contains. For predictive models, such motifs can be identified using methods from explainable artificial intelligence (XAI), a field that aims to explain why a model makes a given prediction. In this work, we use the explanations of a self-explaining graph neural network to inform the generation, so that a graph can be requested not only for a target property value but also for the structural concept through which it reaches that value. For this purpose, we propose an adapter-based approach, in which a pretrained discrete flow matching model is kept frozen and receives the property and the concept through separate trainable adapters. New conditions can thereby be added to the same pretrained generator at the cost of training one adapter each. To satisfy both conditions at once, we additionally apply Feynman-Kac steering, which discards unpromising candidates during generation. On a synthetic dataset with known structure-property relationships, the adapters and steering together raise the share of generated graphs that satisfy both conditions from 4% for the unconditional base model to 54%. We believe that our approach extends the role of explanations from interpreting predictive models to controlling generative ones, making it possible to generate graphs that exhibit a target property for a known structural reason.

---


### 463. [Curvature-Matched Exploration: High-Probability $\widetilde{O}(\sqrt{dT})$ Regret for Adversarial Linear Bandits on the Euclidean Ball](https://arxiv.org/abs/2611.37836)

**<font color=#1a73e8>作者：</font>** Jack J. Mayo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study adversarial linear bandits on the $d$-dimensional Euclidean unit ball with exact scalar feedback, giving an algorithm attaining $\widetilde{O}(\sqrt{dT})$ anytime regret against every nonanticipating adaptive adversary, with high probability, and using $O(d)$ time and memory per round. By matching the second moment of the exploratory distribution to the inverse Hessian of the spherical log-barrier, the variance of each comparator's estimated loss difference can be explicitly controlled through its squared distance from the leader. Then, by occasionally contracting the accumulated estimate, the algorithm can earn credit proportional to that same squared distance in the regret bound. Uniform control over the ball then follows through a martingale dilation argument, avoiding the $\sqrt{d}$ naive covering introduces when controlling estimator deviation. A second-order bound in the cumulative local squared losses and a term associated with radial drift also falls naturally out of the same analysis. On aligned losses bounded away from zero, the algorithm incurs $\widetilde{\Theta}(T^{1/3})$ regret at fixed dimension and confidence; conversely, we show that any nonanticipating learner guaranteeing regret at most an additive term plus a multiple of the square root of the cumulative local squared losses at confidence $1-1/(16T)$ requires the additive term or squared multiplier to grow as $\Omega(T^{1/4})$.

---


### 464. [Learning Privately from Graphs: Privacy Amplification via Structured Subsampling](https://arxiv.org/abs/2611.37840)

**<font color=#1a73e8>作者：</font>** Amit Saha, Kevin Jacob, Pan Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Privacy-preserving machine learning on graphs is characterized by a unique privacy-utility trade-off: to make accurate predictions, models must aggregate information across neighborhoods of multiple nodes, but this aggregation allows private features and relations to propagate throughout the graph. This trade-off has precluded the effective use of differentially private stochastic gradient descent (DP-SGD), since a single node is likely to influence many gradients in a batch. We address this gap by studying privacy amplification under structured subsampling schemes, which combine neighborhood sampling and random edge-dropping to limit per-node contributions and thus amplify privacy guarantees. By characterizing the privacy loss of our mechanism under composition of multiple training steps, we enable the use of arbitrary graph learning architectures for privacy-preserving learning on graphs while attaining state-of-the-art performance in graph learning tasks. More broadly, our results extend privacy amplification beyond the independent-record setting, offering a foundation for enhancing the privacy guarantees of differentially private graph learning.

---


### 465. [AMBI: Anytime Model-Based $π$-Improvement](https://arxiv.org/abs/2611.37844)

**<font color=#1a73e8>作者：</font>** Richard Gao, Shane Parr, George Konidaris  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model-based reinforcement learning (RL) enables additional computation at decision time to improve policies before executing them. Traditionally, this policy improvement is facilitated by an online planning algorithm that interacts with the model. Using the learned policy as a prior, the planning algorithm specializes it to the decision at the current state. In continuous control, this pattern has demonstrated the potential for improved sample efficiency and better performance that scales with compute. At the same time, this model that enables online planning can also generate simulated experience for updating the agent's policy or value function via model-free RL. To this end, we introduce Anytime Model-Based $\pi$-Improvement (AMBI), a model-based RL algorithm for continuous control that uses model-free RL for policy improvement at decision time. Specifically, AMBI treats each decision as a reinforcement learning problem rooted at the current state. At each decision, AMBI initializes a local actor and critic from policy and value function priors, updates both on imagined experience from the current state using actor-critic updates, and selects an action with the refined actor. Using actor-critic refinement in place of trajectory optimization, AMBI is competitive with TD-MPC2 on several high-dimensional continuous-control tasks. We also show that AMBI's performance increases smoothly as a function of compute spent during decision time.

---


### 466. [Intrinsic Layers: Unifying Amodal Layering and Intrinsic Decomposition for Object Editing and Cross-Scene Reinsertion](https://arxiv.org/abs/2611.37846)

**<font color=#1a73e8>作者：</font>** Rui Chen, Yue Gong, Xiang Li 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Extracting editable object assets from a single image requires completing occluded regions, disentangling intrinsic properties, and removing object-induced background effects. Existing layering methods retain environment-dependent appearance, while inverse rendering typically estimates visible-surface attributes without completing occluded object regions. To address these limitations, we introduce IntrinsicPairs, a Blender-rendered dataset pairing object-present and object-absent scenes with amodal intrinsic annotations. We propose IntrinsicLayers, a shared diffusion Transformer with material query conditioning that jointly recovers foreground, background, and complete intrinsic layers, including attributes of occluded object regions. The companion IntrinsicInsert model synthesizes edited assets in target backgrounds and is frozen to provide insertion-response supervision during extraction training. It handles transparent and emissive object interactions without explicit target-scene geometry or lighting, which conventional rendering of 2.5D assets typically requires. Experiments demonstrate physically plausible amodal foreground completion, object removal, and intrinsic decomposition for material editing and cross-scene reinsertion.
Project page: this https URL

---


### 467. [Privacy Amplification by Shuffling via Random Allocation among Clones](https://arxiv.org/abs/2611.37850)

**<font color=#1a73e8>作者：</font>** Vitaly Feldman, Moshe Shenfeld  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Shuffling is the batch sampling scheme used in most practical implementations of differentially private stochastic gradient descent (DP-SGD). Privacy amplification by shuffling is also the basis of the shuffle model of differential privacy, which is deployed in industry. Yet the privacy analysis of shuffling lags behind that of Poisson subsampling, the scheme assumed in the standard analysis of DP-SGD. For Gaussian noise addition, the known bounds for shuffling lose a factor of $\sqrt{\ln(n/\delta)}$ in $\varepsilon$ relative to Poisson subsampling, and no numerically accurate accountant is available.
In this work we give a new general analysis of shuffling based on a reduction to $1$-out-of-$m$ random allocation, a sampling scheme for which nearly tight and efficiently computable privacy bounds were recently established. Here $m\approx e^{-\varepsilon_0}n$, where $n$ is the number of shuffled elements and $\varepsilon_0$ is the privacy parameter of each step for $\delta_0\approx\delta/n$. For the Gaussian mechanism with noise scale $\sigma=\Omega(\sqrt{\ln(n/\delta)})$ and $\ln(n/\delta)=O(\sqrt n)$, the reduction gives the asymptotically optimal $\varepsilon=O\bigl(\sqrt{\ln(1/\delta)}/(\sigma\sqrt n)\bigr)$. Further, as the noise level grows, the bound approaches that of random allocation up to a factor $1+o(1)$, provided that $\delta$ decays sufficiently fast. The reduction also gives a dominating privacy loss distribution for shuffling, which composes across multiple passes with independent permutations and yields an accurate privacy accountant. At moderate and high noise the resulting bounds are close to those of random allocation. For the low-noise regime, where shuffling is substantially less private, we establish tighter lower bounds on an explicit shuffled Gaussian instance and show that our upper bounds closely track them.

---


### 468. [MineNetTrace: A trajectory inference approach and Sentinel-2 benchmark for global mine monitoring](https://arxiv.org/abs/2611.37858)

**<font color=#1a73e8>作者：</font>** Weikang Yu, Vincent Nwazelibe, Sam Thiele 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote mine monitoring requires consistent and accurate mapping of mine extent from long time series of satellite images. This is difficult for conventional bitemporal change detection, which compares two images at a time. Here, we introduce TRACE-Net, a change detection approach that considers the full time-series trajectory of each pixel to infer when it was mined or converted to mine-related infrastructure. We demonstrate TRACE-Net on MineNetTrace, a new global benchmark dataset of 25 mines with 205 Sentinel-2 acquisitions, six-class masks of the first and last acquisition of each mine and harmonised mine production records. For eight test mines, the trajectory inference makes the maps temporally consistent without lowering the accuracy at the annotated dates: one-year false changes fall nearly fourteenfold and the pixel flip rate falls from 3.1% to 0.6%. The mapped one-year change is close to the ground truth. The same inference also raises the change accuracy and lowers the flip rate of other published semantic change detection architectures without retraining. On the EuroMineNet benchmark, TRACE-Net doubles the one-year change F1, and two masks per site train a network about as accurate as ten annual masks do. The mapped area increments are consistent with reported production across mines. This supports deriving annual maps of mine components with networks trained on sites annotated at only two dates.

---


### 469. [CiPAL: Scaling Probabilistic Learning Under Algebraic Constraints](https://arxiv.org/abs/2611.37861)

**<font color=#1a73e8>作者：</font>** Leander Kurscheidt, Antonio Vergari  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Machine learning models often treat predictions as unconstrained points, although real outputs must satisfy semantic constraints: trajectories should avoid obstacles, physical quantities obey laws, and engineering designs must be feasible. To represent predictive uncertainty while respecting constraints, probabilistic algebraic layers compositionally combines unconstrained probabilistic predictions with domain-specific algebraic constraints, restricting their support to outputs that satisfy these constraints. However, exact normalization becomes inefficient as dimensionality grows. To overcome this limitation, we design a new family of plug-and-play differentiable prediction layers, CiPAL, that exploit structure common in real-world constrained problems: constraints often involve only subsets of variables; their feasibility boundaries are usually spatially localized; as well as data, requiring to deal with constraints in an adaptive way. We showcase CiPAL on real-world applications in trajectory prediction and optical engineering, where it outperforms existing methods in both log-likelihood and point-prediction metrics, while guaranteeing the satisfaction of the constraints.

---


### 470. [Evaluating the Diagnostic Contribution of Learned Myocardial Motion Beyond Volumetric Indices in Cine MRI](https://arxiv.org/abs/2611.37871)

**<font color=#1a73e8>作者：</font>** Chou Mo, Shiyi Wang, Ruochen Sun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent deep learning models for cardiac diagnosis from cine MRI encode myocardial motion and measure its benefit by classification accuracy on the ACDC benchmark. However, ACDC defines its diagnostic classes by thresholds on ejection fraction (EF), ventricular volume, and wall thickness, and among the disease classes, only infarction also requires abnormal myocardial contraction. Therefore, a motion representation can improve ACDC accuracy only by adding label information that these indices do not capture. We test this with DyMRL (which combines diffeomorphic registration, a learned motion encoder, a selective state-space model with optional cardiac-phase conditioning, and eight clinical indices) against a clinical-only model on the same folds and seeds, with last-epoch evaluation and paired tests. Clinical indices alone reach 92.5% four-class accuracy. Across two motion encoders and two phase-conditioning mechanisms, no configuration with learned motion exceeds this (joint fusion 82.5-85.0%, late fusion 87.9-91.7%, motion alone 50.0-61.2%). For infarction versus dilated cardiomyopathy, pre-specified regional strain features add +2.5 points [0.0, +7.5], which is not statistically significant (p=1.00), and correlate with EF (Spearman |rho| up to 0.78). Selecting the epoch by held-out-fold accuracy picks an epoch before the registration network is trained in 11-13 of 15 folds (3-class, with clinical indices), so high accuracy need not come from learned motion. Therefore, accuracy on volumetrically defined labels cannot separate the contribution of motion from that of the indices.

---


### 471. [Argus: From Rasterized-Camera Self-Play to Real-Camera Driving](https://arxiv.org/abs/2611.37876)

**<font color=#1a73e8>作者：</font>** Yuan Yin, Elias Ramzi, Tuan-Hung Vu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-play reinforcement learning (RL) in simulation lets driving scale with compute rather than with logged human data, but learning from scratch takes billions of steps, so observations must be cheap to render. Rasterized camera views show what driving mostly depends on, the road, lanes, road users, and traffic lights, at a fraction of the cost of realistic images, and through a pretrained image encoder such as DINOv3, a real camera image resembles its raster. We present Argus, a camera policy that inherits all of its driving skills from Argus-Raster, a raster policy trained by self-play, interleaved toward the end of its training with single-agent PPO in logged scenes. Only its pretrained image encoder is aligned: it learns to match Argus-Raster's features on a raster twin of the scene, drawn from the perception labels that driving datasets provide. Its driving comes from 5M hours of RL in simulation, so Argus needs little camera data. Aligned on only 2.2 hours of reconstructed camera views of driving scenes, it already beats the best camera planner on AlpaSim PAI, a model trained on 1,800 hours of driving. Aligned on 25 hours of such views, Argus outperforms in closed loop on AlpaSim and HUGSIM every camera policy we compare with, learned by imitation or transferred from self-play, by 5.8 points on PAI and 4.9 on nuPlan, and Argus+, with a larger image backbone, is ahead of every planner it is compared with on AlpaSim, HUGSIM, NavSafe-$\infty$, and Odyssey, with 87.3 on PAI. Project page: this https URL

---


### 472. [Spatial But Not Temporal Reward Sparsity Drives Slow Policy Learning](https://arxiv.org/abs/2611.37882)

**<font color=#1a73e8>作者：</font>** John J. Vastola, Kanaka Rajan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A primary difference between reinforcement and supervised learning is that rewards are generally sparse in both space and time: few actions yield high reward (spatial sparsity), and rewards may only be provided after temporally extended sequences of actions (temporal sparsity). How these factors impact policy learning dynamics is undertheorized, especially because it is difficult to design a theoretical setting interesting enough to capture relevant phenomenology, but simple enough to treat analytically. In this paper, we propose and analytically solve a minimal model of learning to pursue a moving target which naturally incorporates both spatial and temporal reward sparsity. We show mathematically that spatial sparsity can produce exponential slowdowns in learning, and that temporal sparsity is comparatively benign, only yielding a comparatively short additional phase of pursuit trajectory refinement. We also show that the presence of highly variable environmental state features can---without complex function approximators---produce an implicit curriculum effect which makes learning from sparse rewards polynomially rather than exponentially slow. We provide a wealth of relevant calculations, whose utility is in part that they sharpen our intuitions about reward sparsity.

---


### 473. [Exploring the Potential of Multi-objective Optimization for Single-task Model Learning](https://arxiv.org/abs/2611.37884)

**<font color=#1a73e8>作者：</font>** Rasa Khosrowshahli, Brendan Park, Aws Al Jumaily 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Single-task neural networks are often trained on a weighted sum of several criteria. Generative models balance reconstruction against latent regularization, self-supervised segmentation combines spatial and biological constraints, and reinforcement learning rewards aggregate several properties of one output. Even cross-entropy decomposes into class-conditional risks. The weighted sum of objectives reduces the objective-wise gradients to a single vector, so an update that minimizes the total objectives can maximize at least one of objectives. In this paper, we study when established multi-objective optimization methods that aggregate objective-wise gradients improve on fixed linear scalarization (LS) in single-task learning. We express four applications in a common Jacobian notation and state a first-order condition under which an LS step increases an individual loss. We then compare LS with MGDA and its normalized variants, AMTL, UPGrad, and smooth Tchebycheff scalarization on long-tailed classification with up to 100 class-wise objectives, self-supervised cell segmentation with six losses, variational and vector-quantized autoencoders with two to five objectives, and molecular lead optimization with three rewards. Objective-wise optimization improved selected outcomes such as normalized MGDA reduced VAE reconstruction FID on CelebA from 79.0 to 46.6, and multi-objective reinforcement learning raised the share of molecules meeting all three property criteria from 23.5% to 54.1%. The gains depended strongly on the decomposition, normalization, and aggregation method. Class-balanced decomposition with LS accounted for most classification gains, and UPGrad improved a five-objective VQ-VAE but degraded the three-objective base model. Measured runtime overhead ranged from 2% to 64% over the corresponding scalarized baselines. We derive practical guidance on when this added cost is justified.

---


### 474. [InstanceRecon: Instance-Decomposed Scene Reconstruction from Sparse Views](https://arxiv.org/abs/2611.37891)

**<font color=#1a73e8>作者：</font>** Katharina Schmid, Nicolas von Lützow, Jozef Hladký 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce a new approach to instance-decomposed 3D scene reconstruction from sparse multi-view RGB images, producing indoor scenes whose objects are individually complete, editable, and high-fidelity. Rather than reconstructing objects independently and composing them afterward, we formulate scene reconstruction as the joint generation of N volumes in a shared coordinate frame. We distribute instances across volumes via proximity-weighted graph coloring with soft constraints: touching objects are placed in different volumes, and where no valid coloring exists, only the least-close contacts share one. Each volume thus contains a variable number of spatially separated objects, keeping $N$ small and independent of scene complexity, while each object can be extracted as a complete 3D entity. We lift a strong object-level 3D generative prior to this representation and jointly infer object geometry and spatial arrangement with a single scene-level model, guided by per-volume geometry conditioning. This joint formulation improves reconstruction quality over compositional approaches, while the volume-based representation scales to scenes with an arbitrarily large number of objects.

---


### 475. [AnyStitch: Generative Large Parallax Image Stitching](https://arxiv.org/abs/2611.37898)

**<font color=#1a73e8>作者：</font>** Zixuan Chen, Lingen Li, Junhao Zhuang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Wide field-of-view panorama stitching is important for computational photography and immersive visual applications, but often faces some challenges like severe geometric disparities. The typical "warp-and-blend" stitching technique only works with limited parallax and fails on large-parallax scenes, due to its inherent restriction to 2D geometric transformations that cannot resolve underlying 3D structures. To break this limitation, we present AnyStitch, a generative framework that can merge multiple reference images with large parallax into a seamless panorama. Unlike previous methods, we formulate the stitching problem as a reference-based image generation process, which naturally avoids stitching artifacts. Specifically, we propose a Hierarchical Projected Rotary Positional Encoding (HPRoPE) based on a 3D feed-forward model to establish accurate geometric relationships between the inputs and the panoramic canvas while preserving fidelity. Given that the resolution of the generated image varies with the number of inputs, we design a spatial autoregressive generation strategy to generate visually coherent panoramas at flexible resolutions. Finally, to enable the supervised fine-tuning of the proposed model, we construct a paired dataset utilizing 3D Gaussian Splatting (3DGS) scenes. Experiments demonstrate that AnyStitch can seamlessly stitch a variable number of inputs (like 22 views in teaser) with large camera motion, support flexible control of target view and projection type, and handle simple dynamic scenes. Project page: this https URL.

---


### 476. [Structure-Constrained Optimal Transport for Pulmonary Vessel Point Cloud Registration in Longitudinal Chest CT](https://arxiv.org/abs/2611.37901)

**<font color=#1a73e8>作者：</font>** Chou Mo, Yunzheng Zhu, Luoting Zhuang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deformable registration of longitudinal chest CT is essential for tracking pulmonary nodules and assessing disease progression, where the pulmonary vessels provide a dense, physiologically meaningful set of correspondences for recovering respiratory motion. Optimal transport (OT) frames deformable registration as a distribution-matching problem, establishing correspondence between two point sets through a transport plan, and thus offers an alternative to intensity- and learning-based registration. We adopt a training-free Iterative OT formulation that aligns vessel centerline point clouds through a smooth polynomial warp, alternating between an OT correspondence step and a warp-fitting step. However, when different vascular structures, such as pulmonary arteries and veins, are registered as a single combined point cloud, the OT plan suffers from anatomically invalid cross-structure correspondence that degrades the fitted deformation. To address this, we propose a structure-constrained correspondence approach. At each iteration, we solve a separate OT within each anatomical structure, while fitting a single shared deformation jointly to all structures. On 308 intra-patient pairs from 207 National Lung Screening Trial subjects, the method significantly reduces nodule target registration error (TRE) at both point budgets (p<0.001). At a budget of 1000 points, it lowers nodule TRE from 2.73 to 2.49 mm (8.8%), raises lung Dice from 0.9516 to 0.9537 and vessel Dice from 0.7426 to 0.7497, and converges in fewer iterations (42.2 to 27.9) while reducing fit time from 1.46 to 0.93 seconds. By restricting the transport to anatomically valid, smaller subproblems, the method is more accurate and faster than the combined baseline at equal point budget.

---


### 477. [Sat3D-Bench: Benchmarking Large-Scale 3D Scene Generation from a Single Satellite Image](https://arxiv.org/abs/2611.37929)

**<font color=#1a73e8>作者：</font>** Congyi Fan, Dezhi Zhu, Youtian Lin 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating a large-scale 3D urban scene from a single satellite image requires preserving scene-wide layout, surface appearance, and relative vertical structure. Visual plausibility alone does not establish fidelity to the corresponding environment, motivating evaluation against paired 3D references. We introduce Sat3D-Bench, a benchmark comprising 550 high-quality pairs of satellite images and textured 3D urban scenes curated from approximately 56K candidate 3D scenes. The selected scenes span 29 cities across five continents, with scene extents ranging from 100 to 1,000 m. Predictions and references are independently normalized and evaluated using fixed-view renderings, complete mesh surfaces, and relative-elevation maps. Eleven metrics are organized into appearance quality and geometry fidelity, covering visual quality, reference appearance agreement, surface distance, matching and coverage, input--shape alignment, and relative elevation. We systematically evaluate 22 generation methods to characterize their ability to recover large-scale urban scenes in terms of appearance, surface completeness, and relative vertical structure. Sat3D-Bench establishes a common foundation for method comparison and capability diagnosis, supporting research on single-image 3D generation for complex urban environments. Project page: \href{this https URL}{Sat3D-Bench}.

---


### 478. [A Quantum Duality for Grokking Transformers](https://arxiv.org/abs/2611.37934)

**<font color=#1a73e8>作者：</font>** Yu-An Chen, Henry Liao, Jerry Yao-Chieh Hu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We present a quantum duality for Transformers, and use it to study Grokking. This duality originates from the exact correspondence between the kernel formulation of Transformers and coherent-state representation of bosonic quantum dynamical systems. We highlight its usefulness through a quantum-chaos-style analysis of Grokking in Transformer training dynamics. In particular, we introduce $\underline{E}$qual-$\underline{T}$ime-$\underline{O}$rdered $\underline{C}$orrelator (ETOC) to characterize the memorization-generalization transitions in Grokking. Our key insight is - ETOC predicts and locates Grokking during training, with key-key changes $\textit{right before}$ Grokking and query-key changes $\textit{right after}$ Grokking. This provides precise characterizations and effective detections of Grokking in real time. Numerical results on modular addition and multiplication tasks corroborate with our theory.

---


### 479. [What Can a Time Series of Loss, Weight Norm, or Neuron Activation Reveal About a Neural Network?](https://arxiv.org/abs/2611.37938)

**<font color=#1a73e8>作者：</font>** Nickolay Karlov, Alexey Kravatskiy  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> It is easy to record the loss or weight norm at each step of neural network training. Can one such time series reveal what is changing inside the network? For a scalar quantity $x$ recorded over time, we form delay vectors from samples taken at fixed time lags. We estimate the local intrinsic dimension of their distribution with the MacKay-Ghahramani (MG) variant of the Levina-Bickel estimator, which pools log ratios of nearest-neighbor distances across the delay vectors. We call this estimate the MG of $x$. After a recurrent network learns periodic motion, MG from the activation time series of one hidden neuron is close to one, as expected for a periodic orbit. In ResNet-18, freezing the feature extractor lowers the MG of the weight norm and concentrates weight updates in fewer directions. In a text variational autoencoder, the MG of reconstruction loss on fixed sentences is lower under settings where the decoder relies less on the latent code. We also use MG to select among candidate encoders trained on unlabeled MNIST digits with SimCLR, SimSiam, BYOL, and VICReg. For each frozen encoder, we fit a logistic regression classifier to predict digit labels from its features. In initial experiments, the MG of the gradient norm late in training correlated positively with classifier accuracy across encoders. When we selected the encoder with the highest MG of the gradient norm in each held-out run, its test accuracy averaged only 0.41 percentage points below the maximum for that set of encoders.

---


### 480. [Bowerbird: Evolving and Internalizing Behavioral Strategies for Long-Horizon Visual Coding](https://arxiv.org/abs/2611.37943)

**<font color=#1a73e8>作者：</font>** Hai-Long Sun, Chenglei Wang, Jingdong Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal agents can now develop websites from reference screenshots through long-horizon workflows of perception, coding, and verification. Existing methods typically train agents through supervised fine-tuning (SFT) on trajectories selected by final task outcomes, or reinforcement learning (RL) with trajectory-level rewards. However, even successful trajectories can contain redundant actions, regressions, or inadequate verification. Outcome-level supervision provides limited feedback on which intermediate steps to reinforce and which to correct. In this paper, we propose Bowerbird, a framework that combines step-level evaluation, feedback-guided strategy evolution, and strategy internalization. Specifically, step-level evaluation provides dense progress feedback by rewarding newly passed functional and visual checks, penalizing regressions, and accounting for turn and token costs. Using this feedback, strategy evolution develops a self-evolving behavioral playbook without updating model parameters, retaining only revisions that improve validation performance. Strategy internalization supplies the evolved playbook as privileged input during SFT, followed by RL with dense step rewards and no playbook. At inference, the agent requires no additional strategy guidance. Across challenging visual coding tasks, Bowerbird improves the overall score over outcome-based training by 18.8%, while reducing token usage and interaction turns by 31.8% and 32.2%, respectively. It also achieves state-of-the-art results among models below 500B parameters and even matches closed-source models.

---


### 481. [Jojo4D: Bundle Adjustment Strikes Back in Dynamic Scenes](https://arxiv.org/abs/2611.37946)

**<font color=#1a73e8>作者：</font>** Johannes Weidenfeller, Frano Rajič, Dante Boeri 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Accurate 4D reconstruction from a few cameras offers a flexible way to reconstruct dynamic scenes for spatial measurement and robotic interaction. Cameras may be stationary, moving, or mixed, with unknown calibration, making joint recovery of camera parameters and evolving scene geometry in a shared coordinate frame essential. Recent feed-forward models make dense reconstruction from dynamic multi-camera video increasingly accessible, but plausible predictions alone do not ensure geometric consistency. Optimization-based methods further refine dynamic multi-camera reconstructions, yet substantial errors remain in camera estimation and scene geometry. We introduce Jojo4D, a robust framework for reconstructing dynamic scenes from as few as two synchronized, uncalibrated cameras. Starting from feed-forward estimates, Jojo4D jointly refines camera intrinsics, poses, and sparse geometry through robust bundle adjustment on tracks built from dense matches. These tracks exploit complementary constraints: synchronized views constrain static and moving surfaces alike, while stationary points connect observations across time. With the refined cameras fixed, we triangulate reliable anchors and align feed-forward point maps to them, extending reconstruction into regions without reliable matches. To assess both camera recovery and dense reconstruction, we establish a unified benchmark under a common protocol across seven real and synthetic datasets with varying camera counts and motion. Jojo4D substantially reduces camera estimation errors and delivers higher average dense-reconstruction F1 scores than feed-forward and optimization-based baselines. Project page available at this https URL.

---


### 482. [Native Position Reindexing for Sparse Attention](https://arxiv.org/abs/2611.37952)

**<font color=#1a73e8>作者：</font>** Lei Zhu, Zexuan Qiu, Zhiwei Li 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Sparse attention typically inherits positional encodings designed for dense attention, despite changing each query's context. Although sparse attention bounds the number of attended keys, these encodings retain large original-sequence distances poorly covered or unseen during training. We argue that positional distances should instead be co-designed with sparse attention, letting long-range interactions share positional representations with short-range ones. To realize this co-design, we make position reindexing native to sparse-attention training: each query's selected tokens receive consecutive positions in their original order during both training and inference, limiting relative distances to the attention budget rather than the full sequence length. Unlike inference-time reindexing in StreamingLLM, native training lets the model adapt to these query-dependent positions rather than merely tolerate them. Applying this rule to rotary position encoding (RoPE) yields ReIndexing RoPE (RiRoPE). A challenge is that query-dependent rotations hinder reuse of rotated keys, erasing the efficiency gains of sparse attention; we address it with structure-aware rotation reuse and fused kernels that preserve tensor-core matrix multiplication without materializing per-pair rotated keys. With matched OLMo-3-7B continued pretraining, RiRoPE outperforms a sparse-attention baseline using RoPE with YaRN at 64K by 6.14 RULER points ($74.10 \to 80.24$) and 4.40 HELMET points ($42.97 \to 47.37$). At 512K---eight times the training length---it retains about 90\% of its 64K RULER score without further training or positional retuning. Native training also outperforms inference-only switching by 21.24 RULER points at 256K. Our work motivates co-designing positional encodings with sparse attention, reframing sparsity not merely as a computational constraint but as an opportunity for better long-context modeling.

---


### 483. [TrackCast: Forecasting Object Motion as Full-Surface 3D Point Tracks](https://arxiv.org/abs/2611.37954)

**<font color=#1a73e8>作者：</font>** Jacob Lin, Simon Weber, Ronald Clark  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Anticipating how objects move is a fundamental capability of visual intelligence. Point tracks describe this motion independently of appearance, but most point-track forecasters either predict 2D trajectories of in-view pixels or lift those pixels to 3D with per-pixel depths. They track pixels, not objects, and therefore forecast only the visible part of an object's surface. We introduce the task of full-surface 3D point-track forecasting: predicting the future 3D tracks of every point on an object's surface, seen and unseen, from a short history of frames. These tracks cover the whole object, so they can be expressed in an object-centric canonical space. To leverage this, we present TrackCast, a flow-matching diffusion transformer that takes the tracks reconstructed from the context frames and forecasts every track jointly in the canonical space, which captures the object's deformation, and in world space, which captures its global motion. It can be conditioned on how much the object moves in world space and deforms in canonical space. Since no real-world dataset provides such tracks for training, we build an automatic pipeline that extracts them from in-the-wild videos, and release AiM-Track, over 7k full-surface track sequences of animals. On three animal datasets and on robotic manipulation of deformable objects, TrackCast forecasts deformation more accurately than state-of-the-art 3D forecasters trained on the same full-surface tracks.

---


### 484. [4EVER: Efficient and Exact Rendering for Volumetric Video with 4D Ellipsoids](https://arxiv.org/abs/2611.37956)

**<font color=#1a73e8>作者：</font>** Florian Hahlbohm, Linus Franke, Vladislav Golyanik 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic scene reconstruction methods based on 4D Gaussians suffer from popping, aliasing, and flickering because they inherit the rasterizer approximations of 3D Gaussian Splatting (3DGS). They project primitives instead of integrating them along the ray, blend them in a per-view global order, and sample them without regard to the pixel footprint or the frame rate. Exact Volumetric Ellipsoid Rendering (EVER) removes the first two approximations for static scenes, but it requires a ray tracer, and its hard-edged primitives represent fire and smoke poorly. We present 4EVER, which builds on the observation that exact rendering is affordable in a rasterizer if it is limited to where it matters. First, to render every frame exactly, we represent the scene with 4D ellipsoids, whose temporal slices are 3D ellipsoids, and give them soft Epanechnikov edges and anti-aliasing in space and time. Second, to render in real time, our rasterizer integrates the nearest primitives of every pixel exactly, including their overlap, and blends the remainder in a per-tile depth order, and we regularize our models to concentrate the opacity in the nearest primitives. Third, to capture fast motion, we initialize moving content densely with velocities and give every primitive its own optimizer clock, so that short-lived primitives do not fade out between their observations. On established benchmarks, 4EVER reduces mean squared error over prior art by more than 10% on average, both on full frames and in moving regions. Complemented by a controlled comparison with 4D Gaussians and a WebGL viewer for mobile devices, 4EVER makes exact rendering practical for volumetric video.

---


### 485. [MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses](https://arxiv.org/abs/2611.37957)

**<font color=#1a73e8>作者：</font>** Sohee Yang, Selcuk Gun, Nora Kassner 等 28 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As agents improve, users delegate increasingly complex tasks involving sequences of tool calls across multiple services. These requests are often incomplete or constrained, requiring agents to ask for clarification or follow instructions that change how they ordinarily use tools and communicate. Moreover, users often make requests through end-user harnesses, such as Hermes and OpenClaw, which change how models act. Therefore, a tool-use benchmark for such tasks must use realistic service interfaces, support multi-turn user interaction, assess instruction-based behavioral steering, and compare models across harnesses. Trustworthy evaluation also requires distinguishing agent failures from errors introduced by the infrastructure, harness integrations, user simulators, or verifiers. We present MultiVerse, a benchmark for cross-service delegation that simulates 35 real-world services with 809 tools in a self-contained sandbox. Its tasks include behavioral instructions and multi-turn settings that test whether agents seek missing information from a reticent user simulator. We compare nine proprietary and three open-weight models on the same tasks under one bare harness (a simple loop) and four end-user harnesses. The strongest model-harness pair achieves a mean success rate of 70.0%, compared with 52.4% with an open-weight model. Instruction-following weaknesses differ across constraints and models. Agents struggle to obtain user-held information: in the multi-turn setting, 29.5% of attempts end without the agent consulting the user for information needed to solve the task. No harness is consistently best. On average, end-user harnesses perform nearly identically to the bare harness, despite large gains and losses for particular model-harness-setting combinations. MultiVerse enables the community to reliably test agent improvements in the various aspects that matter in real-world tool use.

---


> [!TIP]
> 当前位于：**451-485**（第 10/10 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-485**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
