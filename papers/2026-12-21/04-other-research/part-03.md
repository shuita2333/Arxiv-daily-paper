# 📦 其他研究 | 2026年12月21日

> 本类共 **333** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**101-150**（第 3/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-333](./part-07.md)

---

### 101. [Latent Diffusion with a Detail Prior for Continuous Remote Sensing Super-Resolution](https://arxiv.org/abs/2612.27968)

**<font color=#1a73e8>作者：</font>** Yunan Liu, Yueming Hu, Man Wu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continuous super-resolution reconstructs a remote sensing image on a user-selected grid, where narrow gaps and repeated boundaries may occupy only a few pixels in the observation. A latent diffusion model can generate plausible detail at these scales, but the interpolated input provides little guidance about where individual edges should fall. We propose high-frequency prior-guided latent diffusion (HFPLD), which uses one learned detail prior to guide both latent generation and image reconstruction. A neural operator first predicts an image on the target grid from the low-resolution observation, and a lightweight adapter encodes this prediction to condition four reverse diffusion steps. The reconstruction branch receives the same prior on the input grid and combines its features with the decoded latent at the requested scale. Trained on AID and applied directly to DOTA and DIOR, HFPLD achieves the lowest learned perceptual image patch similarity (LPIPS) in all 24 dataset and scale combinations and the lowest Fréchet inception distance (FID) in 20 among the continuous methods evaluated. At eightfold magnification on AID, it reduces FID from 69.08 to 52.25 and LPIPS from 0.408 to 0.359 relative to the latent diffusion baseline LDCSR.

---


### 102. [Omnidirectional Terrain Classification for Single-Camera Mobile Robots Using Panoramas From a LiDAR-Conditioned Diffusion Model](https://arxiv.org/abs/2612.27969)

**<font color=#1a73e8>作者：</font>** HyunSeo Jang, MinHyoung Jeoung, YoungEun Song  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Terrain-aware mobile robots need the ground class on all sides, yet many carry only one front camera and a 360$^\circ$ light detection and ranging (LiDAR) sensor, so ground color and texture are observed only ahead. We infer the missing appearance and use it only where the LiDAR sensor measures the ground. A diffusion model conditioned on the current front image and LiDAR scan generates a 360$^\circ$ panorama that keeps the measured front pixels. A frozen segmentation model segments the panorama, and its class probabilities are sampled only at LiDAR ground points and pooled into 1-m cells, so the generated image adds no spatial measurements. A gradient-boosting classifier fuses these features with LiDAR geometry, bird's-eye-view features, and front-view semantics. We evaluated the method on one ShanghaiTech Mapping Robot traversal, in which 64.5% of the labeled ground cells lie outside the front-camera view. Over a matched baseline without generated features, out-of-view F1 against automatic labels on a test subset rose from 57.8 to 67.7 for sidewalk and from 51.4 to 63.6 for road, and macro-F1 rose from 44.2 to 49.6. A population-weighted human-judgment estimate of out-of-view accuracy rose from 67.3% to 76.2%.

---


### 103. [Data-Free Backdoor Attack against Split Learning](https://arxiv.org/abs/2612.27974)

**<font color=#1a73e8>作者：</font>** Xuewen Zhang, Yinbo Yu, Xuan Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Split learning enables privacy-preserving collaborative training by partitioning a neural network between clients holding private data and a computationally powerful server. However, this architecture also introduces server-side backdoor threats. Existing attacks typically rely on auxiliary data assumed to follow a distribution similar to that of the clients' private data. This assumption is often impractical, as a malicious server may have no prior knowledge of the private distribution, while domain mismatch can substantially degrade attack effectiveness. To address this limitation, we propose Black-Box Latent-Shift Analysis for Data-Free Backdoor Exploitation (BLADE), a data-free server-side backdoor attack against split learning. BLADE queries the trained client model as a black-box encoder and analyzes the returned smashed features to estimate the latent effect induced by an input-space trigger. It then distills this effect into a compact trigger signature and embeds a corresponding backdoor path into the server-side model through class-distributed latent poisoning. This enables a stable association between the trigger and an attacker-specified target class without accessing auxiliary samples or client model parameters. Under the default ResNet-18 and checkerboard trigger setting, BLADE achieves 100% attack success rate (ASR) on CIFAR-10, CIFAR-100, PathMNIST, and GTSRB, as well as 99.79% on Tiny ImageNet, while largely preserving clean accuracy. Notably, with as few as four black-box queries, it still achieves 100% ASR on CIFAR-10 with a clean-accuracy decrease of less than one percentage point. These results reveal a previously underexplored security risk in split learning and demonstrate that a malicious server can still perform backdoor attacks even in the absence of any data.

---


### 104. [Advantage-Guided Query Policy Optimization for Incremental Vision-Language Object Detection](https://arxiv.org/abs/2612.27992)

**<font color=#1a73e8>作者：</font>** Huaijie Wang, De Cheng, Lingfeng He 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Incremental Vision-Language Object Detection (IVLOD) requires adapting a pre-trained open-vocabulary detector to sequential downstream tasks without accessing historical data, while learning new objects, mitigating catastrophic forgetting, and preserving inherited zero-shot generalization. Existing IVLOD methods mainly rely on parameter-efficient adaptation or modular updates, but largely overlook the discrete query selection process in GroundingDINO, which determines which visual tokens are forwarded to the decoder and supervised during training. Before current-task adaptation, the pre-update query policy is expected to retain more previous-task information, while directly optimizing deterministic Top-$N_q$ queries on current-task data may shift the query distribution toward the new task and cause forgetting. Inspired by the local KL-proximal property of on-policy reinforcement learning, we propose \textbf{A}dvantage-guided \textbf{Q}uery \textbf{P}olicy \textbf{O}ptimization (\textbf{AQPO}), a plug-in training strategy that reformulates query selection as an on-policy discrete optimization problem. AQPO samples multiple query subsets from the detector-induced query policy with sequential probability decay, evaluates each subset by Hungarian-matched detection quality, and updates the query policy using group-relative advantages. This process can be interpreted as a soft local KL-proximal reweighting from the pre-update policy to the post-update policy, encouraging the adapted query policy to stay close to the original one and thereby helping preserve previous-task information to reduce forgetting. Meanwhile, advantage-guided reweighting reinforces detection-beneficial query subsets, largely maintaining current-task adaptation. Extensive experiments on multiple GroundingDINO-based IVLOD baselines demonstrate that AQPO improves overall performance.

---


### 105. [MICA: Multi-resolution Inference via Curvature-adaptive Scheduling and Entropy-aware Attention](https://arxiv.org/abs/2612.27995)

**<font color=#1a73e8>作者：</font>** Huimin Liu, Weibo Zhao, Lansong Diao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion Transformer (DiT) architectures have demonstrated strong performance in video generation. However, the quadratic complexity of self-attention, coupled with iterative flow matching solvers, imposes prohibitive inference latency. Existing paradigms incur substantial computational redundancy: they perform static full-resolution processing across all layers and follow heuristic noise schedules, failing to exploit the highly non-uniform spatiotemporal information density of the generative ODE. Temporally, trajectory curvature provides an indicator of local integration difficulty. Spatially, layer-wise attention entropy characterizes the concentration of token interactions. Motivated by these observations, we propose \method, a multi-resolution acceleration framework integrating Curvature-Adaptive Scheduling (CAS) and Entropy-Aware Sparse Linear Attention (EA-SLA). CAS uses curvature profiles to guide resolution-stage partitioning and integration-step allocation, while EA-SLA retains dense attention in selected high-entropy layers and applies sparse linear attention to the remaining layers. For 720p generation on a single NVIDIA H20 GPU, \method achieves speedups of up to $12.42\times$ on Wan2.1-14B and $7.53\times$ on LingBot-1.3B, while keeping VBench scores within 1.79 and 0.94 points of dense inference, respectively.

---


### 106. [Do Wide Neural Networks Prefer the Same Training Data?](https://arxiv.org/abs/2612.28017)

**<font color=#1a73e8>作者：</font>** Fan Zhou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study how neural-network width affects which training datasets perform better. Our main experiments compare equal-size, class-matched random subsets of Fashion-MNIST, Covertype, and CIFAR-10 drawn from a common training pool for each task. Across dense, convolutional, and transformer architectures, models exhibit approximately stable dataset preferences at large widths, with noisier estimates for transformers. The same pattern holds for ResNet-18 trained with data augmentation on CIFAR-10. After averaging over training runs, wide models agree on which subsets increase confidence in the correct label for individual test examples. Among random Fashion-MNIST and Covertype subsets, architecture changes disrupt dataset rankings most on average and width changes among already-wide models disrupt them least. Optimizer changes disrupt rankings more than local hyperparameter changes on Covertype; the two have similar effects on Fashion-MNIST. Across 20 fixed pruned subsets per task, changing between wide models of the same architecture preserves most accuracy preferences, yet two subsets can each outperform all 100 random draws and still reverse order when width, architecture, or optimizer changes. Variance decompositions over training runs and disjoint evaluation blocks quantify how reliably these rankings can be measured. Together, the results show that dataset preferences stabilize across large widths within a fixed training procedure while remaining sensitive to training recipe and data construction.

---


### 107. [COMET: Compositional Memory for Temporally Consistent World Models](https://arxiv.org/abs/2612.28018)

**<font color=#1a73e8>作者：</font>** Jing Gao, Wei Wang, Xuecheng Nie 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive exploration with video world models has recently attracted considerable attention, yet maintaining spatial consistency over long horizons remains challenging, especially when revisiting previously explored scenes. We propose COMET, a compositional memory framework for spatially consistent world generation. By integrating spatial structure across historical observations, COMET constructs compositional memories that represent different spatial components of the scene. Conditioned on the target camera and action sequence, our method predicts target-view memories and incorporates them into the DiT backbone through memory attention. Guidance from these compositional memories enables the model to balance the contributions of different spatial regions, thereby maintaining both local detail fidelity and global spatial consistency across short-term generation and long-term revisits. Experiments on Minecraft demonstrate the effectiveness of our framework, while additional evaluations on real-world scenes further highlight its generalization across different scene domains.

---


### 108. [Scalable Topological Clustering through the Lens of Persistent Distributions](https://arxiv.org/abs/2612.28022)

**<font color=#1a73e8>作者：</font>** Kaifeng Zhang, Kai Ming Ting  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Topological clustering partitions a point cloud into distinct sets, each corresponding to a topological structure like a loop or high-dimensional void. This requires point representations to encode the multiscale structures found by persistent homology (PH). Existing methods rely on post-PH Hodge Laplacian computations, introducing high time complexity due to massive simplex spaces and high structural complexity of point cloud.
To overcome this computational bottleneck, we propose Persistent Cycle Support Representation (PCSR), a simple and scalable framework that reformulates topological clustering through a distributional perspective. Instead of relying on computationally heavy Hodge Laplacian operators in simplex space, PCSR reuses the representative cycles naturally produced during PH reduction and models them as persistent distributions over their supporting vertices. By leveraging a shared distributional kernel, PCSR computes all point-to-structure responses in the input space via a straightforward matrix multiplication and yields expressive point representations. Evaluations show that PCSR achieves comparable clustering performance to existing methods while offering improvements in post-PH runtime and memory usage.

---


### 109. [See as I Move, Move as I See: World Modeling with Human Motion](https://arxiv.org/abs/2612.28024)

**<font color=#1a73e8>作者：</font>** Jungbin Cho, Minsu Kim, Yiming Huang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Human motion and egocentric vision are inherently coupled, allowing humans to anticipate what they see from how they move, and infer how they move from what they see. Yet existing approaches largely model these two directions separately, overlooking their reciprocal dependencies. In this paper, we introduce SeeMo, a human motion world model that unifies motion-conditioned future video generation (See as I Move) and 3D motion reconstruction from egocentric video (Move as I See). Our key insight is that these complementary capabilities can emerge by learning only how independently pretrained video and motion generators interact, without jointly retraining them. To this end, we propose Visuomotor Bridges (VMBs), a bidirectional conditioning mechanism that connects frozen generators through joint attention, allowing either modality to serve as a condition or generation target while mutually exchanging information. Furthermore, VMB exploits temporal correspondence through Temporally Local Grouped (TLG) Attention, improving both performance and computational efficiency. By keeping both generators frozen, SeeMo preserves their pretrained generative priors and retains their original conditioning capabilities, enabling flexible inference pipelines such as text-guided motion reconstruction without additional training. Extensive experiments show that SeeMo achieves 6.6% lower PA-MPJPE than the strongest GT camera conditioned baseline without requiring camera trajectories, while reducing motion conditioned video FVD by 28.9% compared with EgoControl.

---


### 110. [A Benchmark for Detecting AI-Generated Text-Rich Images in High-Stakes Applications](https://arxiv.org/abs/2612.28031)

**<font color=#1a73e8>作者：</font>** Wenpeng Mu, Xianglong Wu, Haolin Huang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Advances in image generation enable the fabrication of convincing text-rich materials, such as contracts, transaction records, and credentials, creating opportunities for misuse in high-stakes applications. However, general-purpose image detection benchmarks provide limited coverage of these materials, leaving detector reliability in high-stakes text-rich settings insufficiently characterized. To support systematic evaluation and detector development in these settings, we introduce HiTRI (High-Stakes Text-Rich Images), a large-scale benchmark containing 388k+ images: 280k+ generated images and 108k+ real images collected from public sources. HiTRI covers six application categories to capture diverse high-stakes use cases. The generated subset spans 14 models and versions, covering open-weight and proprietary systems and multiple releases within selected families, enabling evaluation across diverse generation systems and model releases. We combine OCR-assisted screening and manual review with annotations of discrepancies between prompted and rendered text, and establish explicit partitions for detector training and evaluation. Experiments with nine representative detectors reveal both a substantial transfer gap and the value of target-domain training: detectors trained on a general-purpose dataset achieve at most 62.9\% average accuracy on HiTRI, whereas training on HiTRI enables eight methods to reach at least 94.4\%. Robustness tests reveal method-dependent sensitivity to compression, resizing, and blur, informing detector selection for text-rich images circulated online. HiTRI complements existing benchmarks with curated training data and systematic evaluation protocols for developing more reliable detection in high-stakes text-rich applications. The HiTRI dataset is publicly available on \href{this https URL}{ModelScope}.

---


### 111. [The Matched-Outcome Paradox: Minimax Topologies for Credit Assignment in Verifiable RL](https://arxiv.org/abs/2612.28033)

**<font color=#1a73e8>作者：</font>** Guhan Chen, Zixiong Yu, Bohan Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In reinforcement learning with verifiable rewards, a pool of training tasks is often judged by the statistics of its correctness outcomes. We show that the success rate, the reward variance, and the fraction of sampled groups with mixed outcomes do not determine how fast policy gradient learns. In a selector model, a task of order $h$ consists of $h$ primitives, each requiring a choice among $d$ candidates; it succeeds with certainty when all choices are correct and otherwise succeeds by chance with a fixed probability. At uniform initialization, for every fixed task order $h$, the three outcome statistics converge to limits independent of $h$, while the population gradient flow takes time $\Theta(d^h)$. What matters is how many primitives of a task are still unknown when it is trained. For a family of equality tasks, we define the reward-leap order $k$, the largest number of new primitives introduced at any stage under the best ordering, and prove that $d^k$ is the optimal rate over all adaptive allocations of a unit training budget, attained up to constant factors by a predetermined schedule. For pairwise tasks on a graph $G$ without isolated vertices, with $r$ primitives in $c(G)$ connected components, the optimal time is $\Theta(c(G)d^2+(r-2c(G))d)$. Finite-batch REINFORCE simulations match these predictions without fitted parameters; this agreement also holds for general verifiers and under a group-relative baseline. A one-layer Transformer trained from scratch shows the same effects.

---


### 112. [Ageval: Composable and Durable Framework for Evaluating Long-Running Agents](https://arxiv.org/abs/2612.28044)

**<font color=#1a73e8>作者：</font>** Junhao Zhuo, Yuchen Yan, Luhao Zhu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As single-task agent runtimes stretch over hours, evaluation frameworks must support comparisons across models, harnesses, and environments under fixed tasks and grading criteria while persisting execution state to handle interruptions and enable process reuse. However, existing frameworks often couple interaction control flow to a specific harness or execution backend and retain only task-level outcomes, lacking synchronized persistence of interaction history and environment state. We propose ageval, a composable and durable framework for evaluating long-running agents. For the coupling between control flow and execution backends, ageval separates task logic, harnesses, execution environments, and model configurations via programmable task scripts and declarative plugin slots, validates component contracts and locks configurations before execution, and isolates reference materials during solving. For the lack of synchronized persistence of interaction history and environment state, ageval pairs activity logs with file snapshots as runtime infrastructure supporting upper-layer interruption recovery, same-progress branching, and terminal-action replay, alongside an open-source Hub for tracing results and evidence. Experiments with seven frontier models across five benchmark categories show that model rankings and resource efficiency diverge markedly by task type, and archived trajectories reveal distinct dominant failure causes across models. On self-built long-horizon tasks with injected faults, interruption-recovery comparisons confirm the completion and cost gains of this infrastructure: at a 10% request fault rate, completion reaches 75.6% versus 33.3% and 37.8% for two from-scratch rerun baselines, and under fixed crash depths, paired token usage drops by 14.6%-42.8%.

---


### 113. [Better Than a Perfect Match? When Soft-DTW Divergences Reward Distortion](https://arxiv.org/abs/2612.28056)

**<font color=#1a73e8>作者：</font>** Yechan Cho, Jaeson Jang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Soft-DTW divergences were introduced to tolerate temporal misalignment while ensuring that exact matches receive the lowest loss. Here, we show that both the ordinary and sharp divergences can instead reward distorted predictions under the standard squared Euclidean cost. Using simple, strictly increasing signals with only ten time points each, we demonstrate two distinct failures: an exact match can be a strict local minimum yet be outperformed by a different signal, or it can be a saddle point where arbitrarily small distortions reduce both losses. We further generalize these constructions to longer sequences. Among finite, symmetric, nonnegative ground costs vanishing at equality, we show that no nonzero temperature-independent smooth cost on the real line guarantees ordinary divergence nonnegativity across all temperatures, whereas a temperature-matched logarithmic correction restores this guarantee. For the sharp divergence, even at a fixed temperature, every nonzero length-independent cost in this class fails on sufficiently long signals. In model classes admitting certain shared linear readout updates from an exact fit, minimizing expected alignment loss prevents vanishing reconstruction error even with noiseless labels. Exploratory neural network experiments show that reconstruction accuracy can deteriorate as training loss continues to decrease.

---


### 114. [GenLoop: Adaptive Looped Diffusion Transformer for Video Generation](https://arxiv.org/abs/2612.28061)

**<font color=#1a73e8>作者：</font>** Shuyao Shang, Qiushi Yang, Zihao Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Denoising difficulty in video generation varies substantially across steps, yet existing methods typically rely on uniform per-step computation or rigid stage-wise switching, limiting the flexibility of computation allocation. To address this limitation, we propose GenLoop, a Looped Video DiT framework that dynamically allocates computational depth according to the evolving generation state. We first construct a multi-exit Looped Video DiT and train it with Progressive Multi-Exit Distillation (PMD) to enable reliable denoising at different loop depths. We then formulate loop-depth allocation as a sequential decision-making problem and introduce an autoregressive routing policy conditioned on the current generation state and denoising history. To optimize this policy, we define a trajectory-level utility that balances generation quality and computational cost, and develop a two-stage optimization strategy consisting of offline Utility-Weighted Regression (UWR) followed by online Utility-Guided Policy Optimization (UGPO). Extensive experiments on VBench and VBench 2.0 demonstrate that GenLoop outperforms larger video generation models while substantially reducing latency compared with full-depth looping at comparable generation quality.

---


### 115. [EduAgent: A Visual Feedback Agent for Teaching Python to Novices](https://arxiv.org/abs/2612.28067)

**<font color=#1a73e8>作者：</font>** Jinyu Cai, Xinling Du, Guang Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> We implemented EduAgent, an educational agent that teaches Python to beginners and supports their self-directed learning, and conducted a pilot study to explore learners' interaction experiences and identify improvements needed for the current prototype. Teaching large-scale programming courses with 700+ students is challenging, as teaching staff cannot answer every question immediately. AI agents can provide scalable, on-demand support, but general-purpose tools may give answers too readily, limiting active reasoning and problem-solving. This motivates educational agents to scale support while preserving learner autonomy and providing pedagogically grounded guidance. We first conducted a formative study with 40 participants to understand how students use AI for programming and what they expect from an educational agent, identifying needs for guided tutoring, structured knowledge grounding, and visual learning feedback. We then developed EduAgent, an agent for Python novices to support self-directed learning in teaching activities such as tutorials, and evaluated it in a pilot study with 6 undergraduates. Our ultimate goal is to deploy EduAgent on campus to support large-scale introductory Python teaching.

---


### 116. [The Architecture Was Doing the Work: Why NLI Debiasing Results Do Not Generalise](https://arxiv.org/abs/2612.28077)

**<font color=#1a73e8>作者：</font>** Prabhjot Singh  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> NLI debiasing research evaluates interventions on single architectures and datasets, leaving a critical assumption untested: do improvements reflect method quality or model capacity? We run 44 controlled experiments: eleven debiasing strategies across two architecturally distinct models (ELECTRA-small, RoBERTa-base) and two corpora (SNLI, MNLI), under identical conditions with Wilson 95% confidence intervals throughout. On ELECTRA-small, which achieves 87.4% in-domain accuracy, debiasing fails completely: all ten debiasing interventions fall within the baseline confidence interval on HANS (CoV = 0.75%). On RoBERTa-base, methods show genuine sensitivity (CoV = 10.76%, approximately 14$\times$ higher), yet the median intervention trends toward degrading OOD accuracy on SNLI, short of conventional significance (Wilcoxon $p=0.065$), and method rankings across corpora are anti-correlated for ELECTRA (Spearman $\rho=-0.42$) but stable for RoBERTa ($\rho=0.75$). Contrastive augmentation swings 5.6pp across corpora (+3.59pp MNLI, -2.02pp SNLI). The positive robustness-accuracy correlation on RoBERTa ($r=0.848$) inverts the assumed tradeoff: methods that improve HANS also preserve in-domain accuracy, while aggressive debiasers collapse both. The ELECTRA failure is not a pipeline artefact; the same codebase produces real gains on RoBERTa. It is a capacity failure: debiasing presupposes representational capacity that small architectures lack, a precondition the literature neither states nor tests.

---


### 117. [Connecting the Points: Trajectory-Constrained Inference for Event-Based Tiny Object Detection](https://arxiv.org/abs/2612.28083)

**<font color=#1a73e8>作者：</font>** Wuzhou Quan, Fulong Cai, Liqun Cao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Event-based tiny object detection is challenged by sparse, intermittent target responses amid overwhelming background activity. Existing methods incorporate motion and structural relationships into learned representations or training objectives, but final recognition typically relies on predicted classification scores. Weak target events may consequently remain undetected despite their compatibility with coherent target trajectories. We present TraCE (Trajectory-Centric Evidence Modeling), which addresses this ambiguity by making trajectory geometry an explicit part of event assignment. Its key principle is to separate the events that define a trajectory from those that may be assigned to it. Motion-Constrained History Retrieval (MCHR) uses motion-guided backtracing to retrieve historical features and aggregates them chronologically to enhance current event representations. A history-enhanced head proposes recovery candidates, while only events on which it confidently agrees with a reference head serve as trajectory anchors. Trajectory-Constrained Decoding (TCD) links these anchors into local trajectories, assigns geometrically consistent candidates to them, and suppresses spurious fragments through spatiotemporal filtering. Candidates can thus enter the final detection without shaping the trajectories that admit them. On EV-UAV, TraCE achieves 89.61% IoU, exceeding the best competing method by 10.59 percentage points. When trained on EV-UAV's original test set (24 sequences) and evaluated on its original training set (99 sequences), TraCE achieves 77.86% IoU, outperforming the next-best method by 21.87 percentage points. These results suggest that event-based tiny object detection benefits from our trajectory-centric formulation. Code will be released.

---


### 118. [Evaluating Semantic Reliability of Text-to-Image Diffusion Models via Compact Adversarial Triggers](https://arxiv.org/abs/2612.28092)

**<font color=#1a73e8>作者：</font>** Roie Kazoom, Ofer Hadar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image diffusion models can generate visually convincing images while failing to preserve the semantic intent of their prompts. We study how robust this semantic alignment is to extremely short textual perturbations. We introduce a training-free black-box framework that discovers compact prompt triggers through a tree-structured search over the text-conditioning space. Instead of accessing gradients, model weights, or relying on long adversarial instructions, the method expands candidate strings and retains those that induce the strongest semantic deviation in generated images. The resulting triggers are short and often human-uninterpretable, yet can substantially disrupt prompt-image consistency while leaving the original prompt unchanged. We evaluate these failures using vision-language alignment, image-classification feedback, cross-model transfer, and independent external evaluators. Our results show that compact discrete perturbations can expose strong semantic fragility in text-to-image generation, motivating evaluation protocols that consider not only perceptual quality and natural prompt variation, but also the robustness of semantic prompt adherence.

---


### 119. [End-to-End Driving via Decoupled Camera-LiDAR World Modeling](https://arxiv.org/abs/2612.28093)

**<font color=#1a73e8>作者：</font>** Mengxu Ma  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Even with 3D LiDAR, end-to-end driving models can fail when minor 2D visual cues such as brake lights are obscured. Across 118 unseen traffic queues, dimming only the lead brake lights (0.24% of front-camera pixels) drops camera-LiDAR planning scores (PDMS) by 13.6 to 36.8 points despite untouched LiDAR and intact current-frame detection. Single-frame LiDAR lacks velocity cues and pushes training onto brake lights, while tight fusion lets those 2D cues override 3D geometry in future scene representations. We propose ClearDrive, which decouples camera-LiDAR world modeling into a training-time dynamic occupancy head over a 4-frame shared-BEV planner (removed at inference) and an isolated camera-free 4-frame LiDAR branch that holds stationary obstacles fixed across visual degradation. On NAVSIM (ResNet-34), ClearDrive reaches 89.68 PDMS with 36.8% fewer collisions than WoTE and ranks first across unfiltered city driving logs (85.54 PDMS). Across dimmed brake lights, naturally unlit queues, camera blackout, and rain-snow noise, ClearDrive consistently outperforms strong fusion, diffusion, reinforcement learning, and world-model baselines.

---


### 120. [DECIDE Benchmark: Decision Evaluation in Calls](https://arxiv.org/abs/2612.28106)

**<font color=#1a73e8>作者：</font>** Harsh Pare, Naman Jain, Jayakrishna Sahit Patnala 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Voice AI call systems are rapidly transforming from scripted interactive voice response menus to smarter systems that can hold human-like conversations. They are getting widely adopted in customer-facing settings like banking, finance and healthcare. A majority of voice AI systems work on a cascaded architecture, where an automatic speech recognition (ASR) model transcribes the speech to text, and the downstream decisions are made using the transcribed text. The agent never makes use of the audio signals directly, thereby losing out on prosodic and other acoustic cues. The current LALMs can process these audio signals, but are way too expensive in terms of both cost and latency, which are of utmost importance in a voice AI setting. Audio decision models offer a more efficient and cheaper way to integrate acoustic signals directly in a voice AI system. We introduce DECIDE, a benchmark for evaluating audio decision models on grounded tasks with real-world complexity. We used 570 production AI-human call recordings to create 4867 questions covering tasks like business intent, intent routing, tool selection, turn-taking and voice properties. These questions are based on clips with durations ranging from 3 seconds to 25 seconds, extracted from these AI-human call recordings.

---


### 121. [A Few Experts Suffice: Near-Optimal (Private) Online Learning with Limited Subscriptions](https://arxiv.org/abs/2612.28113)

**<font color=#1a73e8>作者：</font>** Hilal Asi, Vitaly Feldman, Satyen Kale 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Online prediction with expert advice is a fundamental problem in sequential decision making and machine learning. Over $T$ rounds with $N$ experts, standard algorithms such as multiplicative weights achieve the optimal regret $O(\sqrt{T\log N})$ relative to the best expert in hindsight. We ask: how many distinct experts must a learner use to achieve near-optimal regret? The learner observes the performance of all experts but may follow only those it has subscribed to, switching freely among them. Since each switch adds at most one new expert, classical results on limited switching imply that $\widetilde{O}(\sqrt{T})$ subscriptions suffice against an oblivious adversary.
We show that far fewer subscriptions suffice. We give an efficient algorithm that achieves regret $\widetilde{O}(\sqrt{T})$ against any oblivious adversary while subscribing to only polylogarithmically many experts, even though near-optimal regret requires polynomially many switches. We complement this with a lower bound showing that $\Omega(\log N)$ subscriptions are necessary even for sublinear regret.
As an application, we determine the optimal regret for differentially private online prediction against oblivious adversaries, up to polylogarithmic factors. We obtain an $\varepsilon$-differentially private algorithm with expected regret $\widetilde{O}(\sqrt{T}+1/\varepsilon)$, matching a lower bound that holds even for stochastic losses under approximate differential privacy. Thus, for private online prediction, oblivious adversaries are no harder than stochastic ones, even under pure differential privacy. We also achieve the same regret bound for differentially private online convex optimization in every fixed dimension, resolving its optimal rate up to polylogarithmic factors.

---


### 122. [Not All Features Need Fusion: Rethinking Physical Complementarity in RGB-T Object Detection](https://arxiv.org/abs/2612.28114)

**<font color=#1a73e8>作者：</font>** Duanni Meng, Xinhui Huang, Maoxun Yuan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> RGB-T Object Detection has been extensively researched due to its broad applications, yet remains challenging under severe illumination variations. However, existing methods usually treat visible and infrared modalities as generic images without distinguishing distinct roles of underlying physical factors, resulting in illumination interference and insufficient cross-modal material complementarity. To address this, we propose Phy-Adapter, a physics-guided infrared-dominant fusion framework that selectively incorporates complementary visible material cues into a pretrained infrared foundation model. Specifically, a Visible Spatial Prior (VSP) module extracts illumination-balanced reflectance features while utilizing illumination as a spatial reliability prior to suppress low-light noise. Furthermore, a Material-correlated Emissivity Refiner (MER) separates temperature- and emissivity-related features through auxiliary thermal-radiation proxy reconstruction, and then selectively complements emissivity-related details with visible reflectance cues while preserving well-represented temperature information. Rather than emphasizing precise recovery of physical quantities, we integrate physical imaging principles to inspire the design of feature enhancement and cross-modal fusion pathways. Together, VSP and MER constitute a lightweight Phy-Adapter that preserves pretrained infrared knowledge while enabling targeted material complementation. Extensive experiments on FLIR, LLVIP, and RGBT-Tiny demonstrate the effectiveness of Phy-Adapter, particularly for tiny object detection.

---


### 123. [SeaRaV: A Maritime Radar-Vision Benchmark and a Radar-Centric Fusion Framework for Vessel Detection](https://arxiv.org/abs/2612.28132)

**<font color=#1a73e8>作者：</font>** Kun Zuo, Shihong Liu, Ziao Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Maritime radar-vision object detection combines marine navigation radar and visual cameras for wide-area perception. However, large-scale datasets with explicit object-level correspondences remain scarce. Joint vessel detection and association across heterogeneous modalities and views also remain challenging. To address these issues, this paper introduces SeaRaV, a maritime radar-vision benchmark, and proposes a geometry-guided radar-centric fusion framework. SeaRaV provides 22,744 unique synchronized samples collected in simulation and 151,854 object-level radar-vision correspondences. It covers diverse maritime scenes and observation conditions, with vessels at varying distances and scales. The framework initializes shared queries from radar observations and uses radar-camera geometry to integrate corresponding visual features. Paired annotations jointly supervise each shared query to predict corresponding vessel boxes in both modalities. Comprehensive experiments on SeaRaV and real-world datasets demonstrate the value of the benchmark and the effectiveness of the proposed framework.

---


### 124. [TeDiff: Test-Time Diffusion for Open-Set 2D-3D Cross-Modal Retrieval](https://arxiv.org/abs/2612.28135)

**<font color=#1a73e8>作者：</font>** Xianhe Li, Jie Yu, Wenjie Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Conventional 2D-3D cross-modal retrieval is under the closed-set setting, aiming to learn discriminative cross-modal representations for known, predefined categories. The learned correspondences, however, often generalize poorly to unseen categories in open-world scenarios. In this paper, we first introduce a novel open-set 2D-3D cross-modal retrieval task. Then, we propose a simple but effective framework termed Test-Time Diffusion (TeDiff) for this task. We demonstrate that by utilizing local neighborhood structures within the unseen gallery at test time, TeDiff effectively mitigates the semantic shift from seen to unseen categories. It works by constructing a similarity-aware neighborhood graph over unseen gallery features and performing feature diffusion, thereby strengthening informative local relations while reducing the influence of unreliable connections. With the diffused gallery, we further refine each query representation by aggregating the diffused features of its most relevant cross-modal neighbors, thereby improving the consistency between query and gallery. To bridge the modality gap, we further fuse point cloud geometric representations with visual features extracted from projected depth views for better alignment with 2D representations. Finally, we curate three benchmarks (i.e., OS-MN10-CMR, OS-MN40-CMR, and OS-ABO21-CMR) and conduct extensive evaluations. By re-implementing 12 competitive cross-modal methods as baselines, we show that TeDiff greatly surpasses all counterparts. Remarkably, we achieve substantial mAP gains of 24.36% and 25.54% over the best-performing counterpart on OS-MN10-CMR and OS-MN40-CMR, respectively.

---


### 125. [Multi-Class Fault Diagnosis of Hydraulic Rock Drills](https://arxiv.org/abs/2612.28137)

**<font color=#1a73e8>作者：</font>** Yun Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This report presents a fault diagnosis system for hydraulic rock drills, addressing the 11-class classification task on the PHM 2022 Conference Data Challenge. A gradient-boosted tree classifier using only the 30 most informative hand-crafted features achieves a mean leave-one-individual-out accuracy of 96.78%. To mitigate the domain shift between machines, we add two lightweight stages: a reference-based calibration that aligns each test machine's healthy baseline using the 20 healthy reference cycles provided by the benchmark, and two pair-specific MMD-regularized classifiers targeting the dominant F6/F7 and NF/F4 confusion pairs. These stages raise the accuracy to 99.02% and reduce errors associated with the four dominant misclassification directions by 82%. With Optuna-tuned base hyper-parameters the full system reaches 99.17%. Beyond average accuracy, the proposed approach reduces cross-machine variability from 1.50 to 0.58 percentage points and improves the worst-performing machine from 94.28% to 99.03%. These results demonstrate that compact feature engineering, lightweight distribution adaptation, and targeted specialist classifiers can provide accurate, stable, and interpretable cross-machine fault diagnosis without requiring a complex deep neural architecture.

---


### 126. [Seek Before Fusion: Adaptive Thermal Retrieval for Unaligned RGB-T Salient Object Detection](https://arxiv.org/abs/2612.28143)

**<font color=#1a73e8>作者：</font>** Kunpeng Wang, Shuo Zhang, Qiao Lin Ye  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unaligned RGB-Thermal (RGB-T) salient object detection aims to integrate original visible and thermal infrared image pairs for accurate detection without manual registration. Existing methods mainly follow a correspondence-centric paradigm, establishing modality correspondence through explicit geometric transformation or implicit feature correlation. Although alleviating spatial inconsistency, they rarely investigate the discriminative contribution of thermal cues beyond RGB representations, thus restricting the practical gains of multi-modal fusion. To address this issue, we introduce a seek-before-fusion paradigm that retrieves task-relevant thermal evidence and then injects it into the RGB modality. Nevertheless, identifying the thermal information that resolves saliency ambiguity for RGB features remains non-trivial. To this end, we propose an Adaptive Thermal Retrieval (ATR) framework consisting of two components: 1) a thermal support retrieval module, which retrieves saliency-relevant supports from the entire thermal token space under foreground-background semantic guidance distilled from RGB, thereby decoupling support acquisition from spatial correspondence; 2) a support-guided enhancement module, which formulates support injection as a mixture of foreground, background, and null experts, factorized into an expert router inferred from RGB features and an injection router driven by the support discriminative contrast, allowing unreliable thermal cues to degrade smoothly to zero injection. In this way, ATR exploits task-relevant complementarity while suppressing interference from redundant or misleading thermal information. Extensive experiments on six representative benchmarks demonstrate the effectiveness of the proposed framework.

---


### 127. [One Flow, Two Tasks: Direct Classification from Class-Structured Flow Matching](https://arxiv.org/abs/2612.28154)

**<font color=#1a73e8>作者：</font>** Mshari Alsirhni, Senjian An, Ling Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> For linear interpolation, the least-squares velocity target at the data endpoint is the image minus the conditional mean of the source given that image. Under independent sampling, this mean is constant. We use class-dependent source coupling to turn this identity into a classification mechanism. A label-independent velocity network is paired with fixed Gaussian source components whose means form a regular simplex. Labels determine the class-specific source centres and endpoint targets, but are not inputs to the network. Subtracting the optimal endpoint prediction from an image yields the posterior-weighted mean of the class centres. The regular-simplex geometry allows class posterior probabilities to be recovered from this conditional mean, leading to a classifier that requires only one velocity evaluation, without a multi-step inverse ODE solve or an additional learned classification head. Since continuous time sampling assigns zero probability to the endpoint, we supplement the flow-matching loss with an explicit endpoint loss. The endpoint loss encourages the velocity-based prediction to approach the corresponding class centre, while the flow-matching loss trains the same velocity field for image generation. Experiments on MNIST and CIFAR-10 yield classification accuracies of $99.08\%$ and $83.20\%$, respectively, together with FID scores of 5.24 (FID-10K) and 28.98 (Clean-FID-50K), demonstrating the capability of a single velocity network to perform both image classification and generation.

---


### 128. [Aero3R: Geo-Visibility-Aware Context Construction for Reliable Large-Scale UAV Reconstruction](https://arxiv.org/abs/2612.28162)

**<font color=#1a73e8>作者：</font>** Wenjie Wang, Wenbo Zhang, Yunzhi Zhuge 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent feed-forward visual geometry models provide a promising alternative for efficient reconstruction from large-scale collections of uncalibrated UAV images. However, existing scaling strategies mainly focus on reducing the computational cost of global multi-view reasoning or decomposing image collections into smaller subsets, while ensuring the geometric coherence of the resulting inference contexts remains challenging, especially for complex UAV scenarios. To address this issue, we propose Aero3R, a geo-visibility-aware context construction framework for scalable UAV reconstruction. Aero3R estimates geo-visibility relationships among unordered UAV observations by jointly exploiting geographic priors and visual evidence, and organizes them into coherent, capacity-bounded inference contexts. These contexts are independently reconstructed using frozen feed-forward geometry models and subsequently integrated through shared observations for global assembly. Without modifying the underlying reconstruction backbone or requiring additional training, Aero3R enables scalable inference while improving the geometric consistency of local reconstructions. Extensive experiments on three UAV reconstruction benchmarks demonstrate that Aero3R consistently improves reconstruction quality across different feed-forward geometry backbones and enables scalable reconstruction of large image collections.

---


### 129. [View-aware Semi-supervised Multi-task Learning Framework for Fetal Cardiac Ultrasound](https://arxiv.org/abs/2612.28165)

**<font color=#1a73e8>作者：</font>** Qiujin Wang, Wenzheng Huang, Jiachen Yuan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fetal cardiac ultrasound interpretation is particularly challenging for semi-supervised learning due to small, low-contrast structures, substantial variation in fetal pose, acoustic shadowing, and the scarcity of labeled data. We present a View-Aware Semi-supervised Multi-Task(VAST) framework for fetal cardiac ultrasound segmentation and classification. VAST consists of three components: view-conditioned anatomical masking (C1), semi-supervised consistency learning (C2), and parameter-efficient encoder adaptation (C3). C1 uses conditional binary masking to restrict the prediction losses, reducing anatomically implausible pseudo-labels. C2 uses confident predictions from weakly augmented images as pseudo-labels for strongly augmented images. C3 applies low-rank adaptation (LoRA) to the query and value projections of the shifted-window (Swin) U-Net Transformer (UNETR) encoder. We evaluated VAST on an internal split of the Fetus dataset and performed qualitative external assessment on Congenital Anomaly Recognition with Diagnostic Images and Unified Medical Records (CARDIUM). In a three-seed progressive ablation, complete VAST achieved mean Dice similarity coefficient (DSC), normalized surface Dice (NSD), and macro-averaged F1 score (Macro-F1) values of 79.59%, 57.16%, and 0.3598, compared with 70.88%, 49.49%, and 0.1993 for the supervised baseline. Training-time view masking yielded the largest segmentation gain. The full model achieved the highest mean Macro-F1. LoRA did not provide an additional mean-metric gain in this progressive setting. These findings characterize the segmentation-classification trade-offs of view-aware joint learning on the internal validation split.

---


### 130. [A Comparative Study of Geminate Duration in Arabic: Mandarin Speakers' Production Patterns](https://arxiv.org/abs/2612.28169)

**<font color=#1a73e8>作者：</font>** Chih-Han Lin  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This study provides an investigation of Mandarin speakers' pronunciation patterns in Arabic, specifically in geminate duration. Geminate consonants play a crucial role in Arabic, as they convey significant differences in meaning. Research shows that geminate consonants in Arabic are typically twice the duration of singletons (Trigui et al., 2010), with this length serving as the primary feature distinguishing them. This durational contrast is essential in Arabic phonology but presents challenges for Mandarin speakers, who primarily rely on tonal rather than durational cues for meaning differentiation. Additionally, gemination often influences vowel length, typically shortening the preceding vowel or lengthening the following one (Ferrat & Guerti, 2017; Trigui et al., 2010). The results of this study reveal that Mandarin speakers do not replicate the same durational patterns as Arabic native speakers in either consonant or vowel production. Specifically, Mandarin speakers produce singletons with longer durations compared to those of native Arabic speakers. These findings highlight cross-linguistic challenges in speech production and have important implications for the phonetic instruction of Arabic for Mandarin-speaking learners.

---


### 131. [WeLA: Everything as Evidence for Local Personal Agents](https://arxiv.org/abs/2612.28175)

**<font color=#1a73e8>作者：</font>** Zhiqiang Yuan, Jinzhe Liu, Liwei Yang 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-term personal data offers rich opportunities for personalized assistance, yet trustworthy local analysis remains difficult: relevant evidence is scattered across heterogeneous sources and timelines, while on-device agents operate with bounded context and memory. Existing retrieval, memory, and context-management methods offer complementary mechanisms, yet jointly supporting record-level provenance, prior-evidence recovery, and cross-source coverage under on-device constraints remains underexplored. We propose WeLA, an evidence-grounded on-device agent for personal world understanding, formulated as a Verifiable Evidence Bottleneck: under a bounded active context, the agent must expose sufficient evidence for current reasoning while preserving complete task evidence for later verification and recovery. WeLA combines WeLA-H, an evidence runtime that registers observations in an addressable evidence ledger and uses a built-in evidence-role classifier on the shared backbone to inform evidence admission, activation, recycling, and recovery, with WeLA-R, an outcome-gated trajectory reward where answer quality sets the ceiling and citation and retrieval quality determine retained credit, trained alongside a separate classification loss for the evidence-role classifier. We further construct WeTrace, a synthetic personal-world dataset of 238 personal worlds, 657K life events, 785K records across five sources, and 38K closed-evidence tasks, 66% requiring multiple sources. Under limited context budgets, WeLA-H achieves the highest Macro Evidence F1 among competing context-management harnesses; on evaluated backbone models, WeLA delivers an average relative improvement of 26.8% across six metrics covering answer quality and evidence grounding. The data and models will be available after internal approval.

---


### 132. [Seeing Around Occlusions: Steering Video Diffusion with Geometric Anchors for Training-Free Stereo Video Synthesis](https://arxiv.org/abs/2612.28176)

**<font color=#1a73e8>作者：</font>** Yu Jiang, Xiaoyan Li, Chaofeng Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite the remarkable success of video diffusion models in high-fidelity generation, synthesizing stereo video remains challenging due to the demand of cross-view consistency. Existing methods struggle with structural distortions from naive warping or require computationally prohibitive fine-tuning of video foundation models. In this paper, we present Geometry-guided Stereo Video Synthesis (GeoSVS), a novel, training-free framework that elegantly synergizes explicit geometric constraints with the robust implicit priors of pre-trained video diffusion models. To overcome the limitations of standard 3D warping, our framework introduces two core innovations. First, Cross-Frame Geometry-Guided Sampling (CFGS) accurately reconstructs disoccluded areas by aggregating reliable pixels across frames, providing a physically grounded geometric reference. Second, an Intra-Step Latent Refinement stage employs Dual-Path Latent Alignment (DLA) to seamlessly harmonize these structural anchors with the diffusion model's latent space. By integrating precise geometric guidance, GeoSVS produces stereoscopically accurate videos with highly stable, temporally coherent textures. In addition, we present a new benchmark dataset that supports more reliable full-reference evaluation than existing no-reference benchmarks with diverse domains and controllable disparity settings. Extensive experiments on this benchmark demonstrate that our approach consistently outperforms existing baselines in both perceptual quality and cross-view consistency. The code is available at this https URL.

---


### 133. [Graft: Scaling Gaussian Splatting Training through Gradient Factorization](https://arxiv.org/abs/2612.28181)

**<font color=#1a73e8>作者：</font>** Sungju Kim, Seongtae Bang, Minho Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Host offloading enables 3D Gaussian Splatting (3DGS) training beyond GPU memory capacity by storing appearance parameters (81% of all Gaussian parameters) and their optimizer states in host memory. However, full-gradient transfers and coarse-grained synchronization leave the GPU compute-idle for 79.8% and 48.8% of a training step in GS-Scale (batch size 1) and CLM (batch size 8), respectively, on a 28.2M-Gaussian scene. We present Graft, a host-offloading system that aligns gradient representation and scheduling with the per-primitive dependencies of sparse 3DGS training. Graft reduces each per-view appearance gradient from 48 to 6 FP32 values and fuses gradient reconstruction with host optimizer updates to reduce host memory traffic. It further overlaps host updates with backward computation and first-use appearance restoration with the subsequent forward pass. Across six scenes with up to 39.4M Gaussians, Graft achieves geometric-mean throughput speedups of 3.27x over GS-Scale and 1.87x over CLM at matched batch sizes, without stale updates or changes to optimizer semantics, while maintaining comparable GPU memory usage and rendering quality.

---


### 134. [SkyVGGT:Joint Metric 3D Reconstruction from Aerial Images and Satellite Maps](https://arxiv.org/abs/2612.28188)

**<font color=#1a73e8>作者：</font>** Jingfeng Wang, Ganchao Liu, Zikang Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Joint urban reconstruction from aerial images and satellite maps requires surface geometry and consistent placement in a common metric frame. Ground alignment in terrain-corrected maps leaves height-dependent building displacement, complicating association across imaging geometries. We present SkyVGGT and its paired benchmark, AeroSat3D. Building on Sat3D satellite observations and labels, we register separately acquired rendered aerial views, their cameras and surfaces at 1,838 locations in four cities. SkyVGGT adapts early features separately to each modality, shares later geometric reasoning, and connects perspective aerial geometry to a height-displacement satellite surface through a fitted bridge. Satellite ground sampling distance supplies physical scale. We evaluate shape, placement and metric accuracy with 1/2/4/6 aerial views on the Seattle test set. Across 881 real satellite observations with two aerial inputs, SkyVGGT reduces satellite-shape and common metric errors by 58.7% and 26.9% relative to direct point-cloud regression with the same backbone and training budget. Common metric error is 22.1% lower than independent expert reconstruction followed by predicted-correspondence registration. View-count, real-observation and controlled-projection studies characterize how cross-modal benefits depend on input evidence and visible surfaces. We will soon make the SkyVGGT inference code, model weights, and AeroSat3D dataset publicly available.

---


### 135. [Mechanism or Memorisation? Stress-Testing Relational Generalisation in Drug-Target Interaction Prediction](https://arxiv.org/abs/2612.28193)

**<font color=#1a73e8>作者：</font>** Favour O. Igwezeke, Mary A. Adewunmi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Drug-target interaction (DTI) models are often evaluated on held-out interactions for which the drug and target have each appeared elsewhere during training. Such warm-start evaluation establishes that the exact edge is unseen, but not whether the relationship is supported by analogous training interactions. We introduce relational support, a training-relative evaluation approach that distinguishes familiarity with individual drugs and targets from familiarity with their relationships. Using 1,584,215 positive interactions derived from BindingDB, we construct a positive-edge holdout containing 80,094 warm/warm interactions with valid molecular and protein similarity representations. We quantify marginal drug and target familiarity, same-endpoint support, and cross-endpoint relational support using chirality-aware molecular fingerprints and full-length protein sequence identity. We evaluate three DTI representation families (MoLFormer+ESM-2, ChemBERTa+ESM-2, and Morgan fingerprints+ESM-2) under an identical supervised prediction head that never receives relational-support quantities as input. Across all three families, matched average precision was higher for high- than low-relational-support positives: Core-4 $SRG_X$ ranged from +0.0064 to +0.0099, with all model-level 95% bootstrap confidence intervals above zero. Higher $R_X$ was associated with lower adjusted positive-pair loss ($\beta_X = -0.0863$ to $-0.1933$). High-confidence false negatives were rare (7-22 of 8,010 top-confidence positives per seed) but sharply localised, with mean $R_X$ 0.363-0.369 lower than for high-confidence correct predictions. Thus, near-ceiling warm-start ranking can coexist with a small, systematically structured error tail in relationally unsupported regions. In DTI screening, relationship-level support may help identify familiar pairs needing additional validation before experimental prioritisation.

---


### 136. [Query-Structured Diffusion for Irregular Multivariate Time Series Forecasting](https://arxiv.org/abs/2612.28196)

**<font color=#1a73e8>作者：</font>** Haokai Wang, Chang Fang, Wangqiu Zhou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Probabilistic forecasting of irregular multivariate time series (IMTS) is crucial in healthcare and climate science, while most existing methods are designed for deterministic prediction and remain limited in modeling predictive uncertainty. Diffusion models provide a natural generative framework, but existing regular-grid or latent-space formulations may distort irregular temporal structure, introduce redundant grid locations, or make forecasts dependent on latent reconstruction quality. Direct query-value diffusion instead preserves physical time intervals and keeps generated samples aligned with future queries. However, this formulation presents two challenges: incorporating irregular time gaps and variable structure into the forward noising process and reducing prediction discrepancies during joint reverse generation. To address these challenges, we propose Query-Structured Diffusion (QSDiff), a probabilistic diffusion framework operating directly in the raw irregular future query-value space. Specifically, Scale-Aware Continuous Noise correlates perturbations based on physical time gaps and variable structure, with the correlation scale adapted across diffusion stages. Query-Subset Consistency Regularization uses the denoised prediction from the full query set as a reference to align predictions from randomly sampled query subsets at shared queries, promoting consistent predictions during joint reverse generation. Extensive experiments on multiple real-world datasets demonstrate that QSDiff achieves overall state-of-the-art performance in both deterministic and probabilistic forecasting. Our code is available at this https URL.

---


### 137. [Reliable Model Selection for Positive-Unlabeled Learning, Under Label Bias and Class Imbalance](https://arxiv.org/abs/2612.28197)

**<font color=#1a73e8>作者：</font>** Elias Zavitsanos, Konstantinos Bougiatiotis, Andreas Sideras\textsuperscript 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model selection in Positive-Unlabeled (PU) learning requires evaluating classifiers on a validation set where only a subset of positive examples are labeled and all negatives are unobserved. This area of research is highly unaddressed, especially in challenging settings with label bias and severe class imbalance. Standard measures are unreliable in such settings because they make the following unrealistic assumptions: (a) treat unlabeled examples as negatives, (b) assume that positives are labeled uniformly at random, or (c) ignore the class imbalance in the data. In this work, we introduce \emph{Proxy Average Precision} (\PAP{}), an inverse-probability-weighted (IPW) adaptation of Average Precision that corrects for label bias under realistic Selected At Random (SAR) assumptions. We first demonstrate on a synthetic dataset that standard Average Precision and other measures suggested in the literature do not distinguish a well-calibrated model from a biased one under SAR, while $\PAP$ does. Further, real-world experiments across twelve benchmark datasets, different hidden-positive ratios, and using ten different classifiers, confirm that $\PAP$ more reliably identifies the best-performing classifier than competing measures.

---


### 138. [Localized Probabilistic Conformal Prediction in the Space of Shapley Profiles](https://arxiv.org/abs/2612.28204)

**<font color=#1a73e8>作者：</font>** Vincent Lemaire, Fabrice Clérot  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This paper presents an exploratory study: localizing the calibration of probabilistic conformal prediction in the space of Shapley explanatory profiles rather than in the raw covariate space. The probabilities estimated by the classifier define the nonconformity score, while Shapley contributions are used to measure proximity between observations and to select or weight calibration data. Three procedures localized in this explanatory space are evaluated on eighteen datasets: calibration over fixed K-medoids regions with a local guarantee conditional on the training data, an adaptive $k$-nearest-neighbor neighborhood, and continuous weighting with an exponential kernel. They are compared with global calibration, class-conditional calibration, and an exponential kernel built on the variables prepared by Khiops. Across the eighteen datasets, the global method is a robust and compact reference (smallest average set size, highest singleton rate, and coverage close to the target), particularly hard to outperform on already well-separated datasets. The localized approaches reduce the average coverage deficit and improve singleton accuracy, at the cost of generally larger prediction sets and a lower singleton rate. Finally, the comparison of the two exponential kernels shows that the Shapley geometry strengthens coverage and limits empty sets compared with supervised preprocessing of the variables alone, whereas the latter retains a slight advantage in compactness.

---


### 139. [Measuring the Network Cost of Post-Quantum Signatures in Bitcoin Core](https://arxiv.org/abs/2612.28210)

**<font color=#1a73e8>作者：</font>** Vincent Cautaerts, Kevin Bogner, Varesh Mishra 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Post-quantum public keys and signatures are many times larger than those of ECDSA, yet, to our knowledge, their effect on Bitcoin's network has not been measured with Bitcoin Core on a geographically distributed network. We integrate HAWK-512, a lattice-based signature scheme, into Bitcoin Core as a new witness output type, and validate it on a regtest network. We compare HAWK-512 with ECDSA on a private 1000-node Bitcoin network deployed across 26 AWS regions, with an empirically motivated topology and a 30-block test run per scheme. Full HAWK-512 blocks hold 0.275 times as many transactions as full ECDSA blocks and are 2.10 times as large, as Bitcoin's weight accounting predicts, which lowers capacity at the ten-minute block target from 11.9 to 3.3 transactions per second. The per-transaction connection time was similar for both schemes (0.88 times), so block connection time scales with the number of transactions per block. The ECDSA transaction injection rate was too low to keep its blocks full, so block propagation could not be compared at equal fill, and with few blocks per scheme it is not possible to determine whether HAWK-512 blocks propagate more slowly. Block capacity is the largest cost we measured in this testbed. HAWK was withdrawn from NIST's standardisation process in July 2026 after a key-recovery attack, so we report it as a measured case rather than a recommendation.

---


### 140. [Koopman-Guided Diffusion for Probabilistic Time Series Forecasting](https://arxiv.org/abs/2612.28221)

**<font color=#1a73e8>作者：</font>** Haokai Wang, Chang Fang, Wangqiu Zhou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While diffusion models have achieved impressive success in probabilistic time series forecasting, directly applying conventional noise injection may disrupt the continuity inherent in temporal data. Fundamentally, such additive Gaussian perturbations may sever the underlying dynamic continuity, generating intermediate states that are misaligned with the system's inherent evolution and making the recovery of valid sequential evolution exceptionally difficult. To resolve this misalignment, we introduce Koopman-Guided Diffusion (KoopDiff), a novel framework that restricts the generative process within an evolution-aligned subspace. Grounded in Koopman operator theory, our method lifts the diffusion dynamics into a coherent subspace where complex temporal dependencies are approximately linearized. Specifically, we establish this dynamically stable subspace by optimizing a Dynamical Subspace Alignment (DSA) objective, with analytical Koopman predictions serving as a Dynamical Prior to guide generative trajectories. Both theoretical analysis and a case study demonstrate that this formulation aligns the propagated noise with the dominant transition directions of the system, effectively maintaining dynamic continuity throughout the generative process. Extensive experiments on eight datasets show that KoopDiff achieves state-of-the-art forecasting performance while substantially enhancing inference efficiency. Our code is available at this https URL.

---


### 141. [PLD-Tooth: Prior-Guided Latent Diffusion for 3D Tooth Reconstruction from Panoramic Radiograph and Crown](https://arxiv.org/abs/2612.28237)

**<font color=#1a73e8>作者：</font>** Yaqian Liang, Baidong Zhao, Shaofeng Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reconstructing accurate 3D tooth geometry from panoramic radiographs is clinically important yet highly challenging, as panoramic imaging provides ambiguous 2D projections with severe overlap and limited depth information. Existing methods typically learn a direct mapping from panoramic radiographs to 3D tooth shapes, making it difficult to recover anatomically plausible tooth geometries from such ambiguous observations. To address this challenge, we propose \textbf{PLD-Tooth}, a prior-guided latent diffusion framework for 3D tooth reconstruction conditioned on panoramic radiographs and 3D crown geometry. Specifically, a Point Transformer-based variational autoencoder is first trained to learn a compact latent space of complete tooth shapes. A conditional latent diffusion model is then optimized within the learned latent space to generate patient-specific tooth representations, thereby decoupling anatomical prior learning from conditional reconstruction. Two parallel cross-attention branches independently incorporate radiographic and crown features into the denoising process to guide the generation of a patient-specific tooth latent representation. The generated latent is subsequently decoded into the complete 3D tooth. Extensive experiments on a constructed single-tooth dataset and a clinical full-mouth dataset demonstrate that PLD-Tooth achieves the lowest Chamfer Distance and the best F1 and AUC scores, while producing more anatomically faithful tooth geometries.

---


### 142. [Spherical Prototype-Guided Graph Clustering with Hard-Node Awareness](https://arxiv.org/abs/2612.28242)

**<font color=#1a73e8>作者：</font>** Jimei Li, Faqiang Zeng, Qianqian Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep graph clustering aims to partition attributed graphs into semantically meaningful clusters without supervision. Real-world graphs contain many hard nodes whose cluster assignments are ambiguous near cluster boundaries within a single view or unstable across views. Existing methods often use similarity or confidence to guide hard-node weighting or augmentation, with limited distinction between boundary ambiguity and cross-view instability. We propose SPHA, a spherical prototype-guided, hard-node-aware graph clustering method. SPHA uses cluster prototypes on the unit hypersphere as a shared geometric reference. It quantifies boundary ambiguity by the difference between a node's angular distances to its two nearest prototypes and measures cross-view assignment instability using the Jensen-Shannon divergence between the node's soft assignment distributions in the two views. SPHA dynamically adjusts attribute perturbations based on boundary ambiguity and high-confidence cross-view assignment conflicts and refines hard-node representations through prototype-assisted attention. It also incorporates prototype-induced soft co-clustering relations into the contrastive objective as an auxiliary positive term and downweights auxiliary relations involving nodes with unstable assignments across views. Experiments on six real-world datasets show that SPHA achieves the best results in most dataset-metric comparisons.

---


### 143. [Rollout Endpoint Supervision for Image and Video Generation with Flow Matching](https://arxiv.org/abs/2612.28260)

**<font color=#1a73e8>作者：</font>** Zhihan Gao, Jiaqing Hu, Yaowu Hu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> During sampling, an error in the predicted velocity changes the latent used for the next prediction. We fine-tune flow-matching models with an endpoint loss alongside the standard pointwise velocity loss. During training, we select one interval of a base sampling schedule and split it near its midpoint in noise strength. The model takes two Euler substeps within that interval, using the first update to predict the velocity for the second. We compare the resulting endpoint with the analytical endpoint from the same clean sample and noise realization. We recompute the first prediction during backpropagation. At inference, we use the original sampler and keep the number of velocity evaluations fixed for each step budget. We vary dimension-wise dispersion weighting independently. Across four image models evaluated at 8, 12, 16, and 20 Euler steps on 200 training-set prompts, rollout training lowers Clean-FID in all 16 model-budget pairs with either reduction. The gain averages 6.03 points across the two error-reduction schemes. Averaged over pointwise and rollout training, dispersion weighting lowers Clean-FID in 12 of 16 pairs, by 0.53 points on average across all 16. We evaluate two video models on 100 fixed prompt and first-frame pairs. On Wan2.2-TI2V-5B, both rollout configurations improve consistency, smoothness, and aesthetics relative to standard flow matching at every budget while reducing motion intensity. On LTX-2, dispersion-weighted rollout improves background consistency at every budget while reducing motion smoothness. With one training seed per configuration, these comparisons leave open how much timestep sampling, intermediate-state exposure, endpoint supervision, and training computation each contribute to the gains.

---


### 144. [Benchmarking design-of-experiments guidance in physics-grounded engineering simulations](https://arxiv.org/abs/2612.28262)

**<font color=#1a73e8>作者：</font>** Binglin Wang, Shaoxiong Cai, Junbo Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Engineering practitioners use design-of-experiments guidance to select surrogate models, allocate simulation budgets and estimate failure probabilities. Yet guidance derived from analytical test functions may not capture the response structures and failure boundaries of engineering systems. We introduce DOE-Benchmark to examine where this guidance holds and where case-specific checks are needed. DOE-Benchmark compares 20 sampling-surrogate combinations across 34 deterministic, low-order simulators in six engineering domains. It assesses ranking transfer, budget adequacy and failure-probability calibration. At a budget of ten training samples per input dimension (10d), method rankings agree within the matched analytical-physical panel, with a Spearman correlation of 0.914. Budget adequacy varies across response-feature groups: based on point estimates, three of the seven groups have at least half of the methods meeting the prespecified accuracy target at this budget. Thus, 10d provides a starting point for budget assessment, with subsequent sample sizes guided by the accuracy achieved on each case. Failure-probability estimates show positive average bias, although this pattern is sensitive to case composition and does not establish a general bias across cases. These findings distinguish relative method performance from the accuracy needed for engineering decisions. The case library, reusable implementations and documented analyses provide a basis for choosing candidate design-model combinations and checking their accuracy, data requirements and calibration on the intended application.

---


### 145. [Demystifying Black-box Models with Symbolic Metamodels](https://arxiv.org/abs/2612.28269)

**<font color=#1a73e8>作者：</font>** Ahmed M. Alaa, Mihaela van der Schaar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Understanding the predictions of a machine learning model can be as crucial as the model's accuracy in many application domains. However, the black-box nature of most highly-accurate (complex) models is a major hindrance to their interpretability. To address this issue, we introduce the symbolic metamodeling framework --- a general methodology for interpreting predictions by converting black-box models into white-box functions that are understandable to human subjects. A symbolic metamodel is a model of a model, i.e., a surrogate model of a trained (machine learning) model expressed through a succinct symbolic expression that comprises familiar mathematical functions and can be subjected to symbolic manipulation. We parameterize metamodels using Meijer G-functions --- a class of complex-valued contour integrals that depend on real-valued parameters, and whose solutions reduce to familiar algebraic, analytic and closed-form functions for different parameter settings. This parameterization enables efficient optimization of metamodels via gradient descent, and allows discovering the functional forms learned by a model with minimal a priori assumptions. We show that symbolic metamodeling provides a generalized framework for model interpretation --- many common forms of model explanation can be analytically derived from a symbolic metamodel.

---


### 146. [IIT Patna at "ICPR 2026 Competition on Beyond Visible Spectrum: AI for Agriculture 2026"](https://arxiv.org/abs/2612.28273)

**<font color=#1a73e8>作者：</font>** Soumyajyoti Mohanta, Sasmit Shashwat, Shresth Kasyap 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The competition "Beyond Visible Spectrum: AI for Agriculture 2026" focused on leveraging multimodal and multispectral remote sensing data for automated crop disease recognition. We participated in both competition tasks with three independent solution frameworks, two for Task 1 and one for Task 2. Task 1, "Automated Multimodal Crop Disease Diagnosis from Multimodal Remote Sensing Imagery," involved crop disease recognition from co-registered RGB, multispectral, and hyperspectral UAV imagery. Two of our submitted solutions, represented by the teams 21XA Soumyajyoti Mohanta and IITP_CV_1, achieved 1st and 3rd positions, respectively, on the final Task 1 leaderboard. These solutions explored complementary strategies, including temperature-calibrated multimodal ensemble fusion with physical modeling and optimal transport, and multimodal deep representation learning with hard-voting ensembles. Task 2, "Boosting Automatic Crop Diseases Classification Using Sentinel Satellite Data and Self-Supervised Learning," addressed crop disease classification from multispectral Sentinel satellite imagery. Our third solution, submitted by IITP CV TEAM 9, employed a hierarchical classification framework based on a pretrained Swin Transformer, combining a parent classifier with specialized child classifiers to address fine-grained class confusion, and achieved 10th position on the final Task 2 leaderboard. This report provides a concise overview of the three approaches, their underlying methodologies, and their competition results, highlighting the effectiveness of multimodal fusion, spectral representation learning, ensemble methods, and hierarchical classification for agricultural disease recognition.

---


### 147. [Rule-based decision support for empiric antibiotic prescribing: a proof-of-concept study of explicit recommendation boundaries](https://arxiv.org/abs/2612.28283)

**<font color=#1a73e8>作者：</font>** Francisco J. Gárate, Paloma Chausa, Judit López Luque 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Translating antibiotic prescribing guidelines into automated decision support requires defining when recommendations should be issued or withheld. This study examined explicit recommendation boundaries for computational verification of prescribing policies before clinical implementation. A rule-based system with six guideline-informed policies and five antibiotics was developed for initial empiric treatment of adults with complicated urinary tract infection, including acute pyelonephritis. Thirty-six synthetic scenarios were evaluated across four configurations: a baseline allowing non-recommendation, forced recommendation and two alternative policies addressing concurrent risk of extended-spectrum beta-lactamase (ESBL)-producing organisms and Pseudomonas infection. We assessed recommendation coverage, concordance with predefined reference regimens and adherence to prescribing restrictions. The baseline recommended antibiotics in 27/36 scenarios (75.0%) and withheld recommendations in nine: five rule gaps, two predefined policy conflicts and two scope exclusions. Concordance was 25/27 (92.6%). Forced recommendation increased coverage to 36/36, with concordance of 29/34 evaluable cases (85.3%), but produced two out-of-scope recommendations. Both alternative policies increased coverage to 29/36 (80.6%), with concordance of 26/29 (89.7%), changing only the two targeted scenarios. No configuration recommended a carbapenem without the predefined ESBL risk factor. Explicit recommendation boundaries can support reproducible computational verification of prescribing policies. These findings are limited to a fixed synthetic verification suite with reference regimens that were not independently validated. Clinical appropriateness, safety and usefulness remain to be established.

---


### 148. [DIALOG DeID: Role and Privacy Aware Transcription for Clinical Interviews Beyond WER](https://arxiv.org/abs/2612.28286)

**<font color=#1a73e8>作者：</font>** Guilherme C. Oliveira, Dominic Dwyer, Stephanie Fong 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Clinical risk interviews depend on who said what and on meaning-critical cues such as negation, modality/uncertainty, and time. We present DIALOG-DeID, a configurable pipeline for long-form clinical dialogue that integrates ASR, diarization, automatic role mapping (clinician vs. interviewee), and transcript de-identification within a unified segment representation. We propose an evaluation recipe beyond WER by combining (i) speaker-attributed WER (sWER) to capture misattribution, and (ii) Qualifier/Temporal Preservation (QTP-F1), an auditable lexical cue metric targeting negation, modality/uncertainty, and temporal anchors. On PSYCHS-Bench, the best aggregate WER was 13.3$\pm$1.4 while role-attributed sWER remained 33.1$\pm$6.7; semantic audit found cue drops in 20-24% of snippets and hard negation flips in 2-4%, motivating meaning-aware evaluation for privacy-constrained clinical ASR. Code: this https URL.

---


### 149. [TSpot: A Simple Ensemble Sets the One-Frame State of the Art in Tennis Event Spotting](https://arxiv.org/abs/2612.28294)

**<font color=#1a73e8>作者：</font>** Kaijun Lin, Qijie Feng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present TSpot, a precise event spotter for broadcast tennis that reaches 97.30 test mAP@1 on the E2E-Spot tennis benchmark, the highest 1-frame accuracy of any model we could run. TSpot averages the per-frame probabilities of five RegNet-Y spotters with gate-shift temporal mixing and a BiGRU head, then applies soft-NMS; it needs no extra data, crops or pose input. Published results on this benchmark come from different copies of the videos and carry no uncertainty: they reach 97.45, but on our frames the same released checkpoints score 96.87-97.05. We therefore verify the claim directly. We re-run the official weights of E2E-Spot, T-DEED (small and large) and AdaSpot-b on the same frames, score every model with one evaluation function, and compare clip by clip with a paired bootstrap whose every test-set inspection was registered in advance and corrected for. TSpot is significantly above every re-run model at 1-frame tolerance, including AdaSpot-b (+0.25 mAP@1, Bonferroni-corrected 98.33% CI [+0.05, +0.48]), and it is also significantly above AdaSpot-b at 2 and 4 frames. The lead belongs to the ensemble: each of its five members, used alone, is significantly below AdaSpot-b at 1 frame. AdaSpot-b remains significantly better at the exact frame (by at least 2.66 mAP@0) and uses at least 25x less compute. A per-class analysis locates that gap in far-court swings, where AdaSpot's high-resolution crops matter. We also report every validation-gated attempt to close the single-model and exact-frame gaps, including out-of-fold self-distillation, which matches the ensemble's exact-frame accuracy with one model; none passed its pre-registered gate. Prediction files, bootstrap code and the registration log are available from the authors on request.

---


### 150. [Mid-level visual statistics, not semantic embeddings, are the right target for EEG image retrieval](https://arxiv.org/abs/2612.28299)

**<font color=#1a73e8>作者：</font>** Jaime Delgado Saa, Graeme Moffat, Trent McConaghy  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Decoding which image a person is viewing from their EEG is normally posed as aligning the neural response to the embedding of a pretrained vision model, almost always a semantic one such as CLIP. The encoder architecture has received considerable attention; the choice of alignment target, which determines what the encoder is asked to predict, has received much less. We compare ten image representations under a single pipeline in which the brain encoder, the data, the split, the objective and the evaluation are held fixed and only the representation varies. Across two datasets and thirty participants, recorded in different laboratories and with different equipment, representations of mid-level visual structure outperform semantic embeddings by a wide margin. The same pattern holds within one network, where only depth changes: successive stages of an ImageNet-trained ResNet50 improve up to the third and then collapse at the fourth and most semantic stage, which falls below every earlier stage and below CLIP. We also replace the usual contrastive objective with one adapted to repeated trials, treating the repeats of an image as simultaneous positives of a single response, and train on single trials rather than on their average. A representation combining oriented energy, texture statistics and local appearance measurements reaches 87.5% Top-1 in 200-way zero-shot identification on THINGS-EEG2 and 13.8% on Alljoined-1.6M, in both cases above the best published results, against 35.2% for CLIP ViT-bigG/14 measured through the same pipeline. Our results show that a representation combining mid-level visual features, rather than one built around semantics, together with a loss function fitted to the structure of the task, produces a substantial improvement in the ability to retrieve images from EEG.

---


> [!TIP]
> 当前位于：**101-150**（第 3/7 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-333](./part-07.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
