# 📦 其他研究 | 2026年12月14日

> 本类共 **262** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-262](./part-06.md)

---

### 51. [Finding Your Mastery Frontier: Prerequisite Graphs for Shorter Cold-Start Placement on Generated Course Ontologies](https://arxiv.org/abs/2612.15994)

**<font color=#1a73e8>作者：</font>** Cheng Arn David Goh  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Adaptive learning systems need to place learners at useful starting points without making them repeat material they already know or advancing them beyond unmet prerequisites. We study cold-start placement on generated prerequisite graphs, where the goal is to identify the set of skills currently available for study, the learner's mastery frontier, and estimate it without prior response history. Our uncertainty-minimization question selection (UMQS) method selects each question according to its expected effect on uncertainty over this entire set, allowing one answer to clarify several possible next skills. In paired simulations on three course graphs containing 25, 72, and 34 skills, UMQS reduced average questions by 35.3%, 24.1%, and 29.1% relative to selecting among skills independently, with changes below 0.1 percentage point in prerequisite-valid release precision and frontier recall. The accompanying course-generation protocol uses a bounded evidence-driven navigator that maintains revisable structural hypotheses over source documents, chooses low-cost inspections, and supports map-reduce ontology generation for corpora beyond a single model context. Verification combines programmatic structural checks with human review. The results support UMQS as a promising operating point for efficient initial placement, though our diagnostic findings are synthetic and corpus-dependent. The prototype, source, and walkthrough are available at this https URL, this https URL, and this https URL.

---


### 52. [Physiological Parameter Recovery from Few-Qubit Quantum Encodings of Biosignals](https://arxiv.org/abs/2612.16002)

**<font color=#1a73e8>作者：</font>** Deepak Bolleddu, Yan Li, Prabal Datta Barua 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Quantum machine learning models for biosignals encode signal descriptors into a few qubits, but it is unclear how accurately physiological parameters can be recovered after this step. We compared five quantum encoders across voice, electrocardiography (ECG), photoplethysmography (PPG) and electroencephalography (EEG). Synthetic signals with 33 known generating parameters enabled recovery assessment. Separate analyses evaluated prediction changes on four clinical datasets. At 12 qubits, half-range product encoding kept 85\% of raw-descriptor recovery for voice and at least 95\% for ECG, PPG and EEG. Classical principal component analysis (PCA) matched to the product-state dimension bound lost at most 6\%. Angle encoding after PCA kept 33--80\%. Halving the rotation range raised mean recovery in all four signals. Moving qubits towards the vocal-tract register increased F1 and F3 recovery by 8\% and 19\% but reduced speed-quotient and return-phase recovery by 18\% and 28\% relative to equal allocation. These directions recurred on a separately generated 1,500-item test set. In angle-PCA with fixed inputs, adding controlled-Z (CZ) gates lowered mean recovery by 5--43\% relative to no CZ under the standard readout. Adjusting the observables restored no-CZ scores. Half-range product encoding changed clinical breathiness and PPG age $R^2$ by $-0.049$ (95\% paired interval $[-0.080,-0.018]$) and $-0.064$ ($[-0.127,-0.007]$), approximately 11\% below raw scores. Angle-PCA lowered these scores by 79\% and 85\%. Encoder studies should report rotation range, qubit allocation and measured observables.

---


### 53. [Resolving Variational Antiparallel Equilibrium and Curvature Bottlenecks in Deep Biharmonic PDEs](https://arxiv.org/abs/2612.16006)

**<font color=#1a73e8>作者：</font>** Kunjian Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Training Deep Ritz neural solvers on fourth-order biharmonic partial differential equations (PDEs) stalls or diverges under severe operator ill-conditioning ($\kappa^2$ growth) and stiff boundary penalties ($\beta \in [10^4, 10^6]$). Across 729 double-precision (float64) pure-JAX runs over nine 2D and 3D linear and nonlinear biharmonic formulations under an 11.2 GiB memory-constrained scaling budget, we establish four mechanistic and algorithmic results. First, spectral diagnostics prove that Euler-Lagrange force balance forces interior and boundary gradients into an antiparallel equilibrium ($\cos \to -1$), destroying multi-task gradient surgeries (ConFIG, PCGrad) while natural-gradient preconditioning lifts secondary curvature ($\lambda_{10}$) by 3,136x over Adam. Second, we derive exact $O(\beta^{-1})$ penalty floors, transient below-floor crossover, premature VarPro collapse, and $O(d^2)$ Hard-BC corner drift. Third, combining SPRING and Woodbury/Nystrom natural gradients with overlapping subspace cycling, 256-point chunked jacrev (11.7x VRAM reduction, $O(p_{\mathrm{sub}} N_{\mathrm{tot}} r + r^3)$ scaling), and a deterministic probe tail-guard eliminates late-stage drift and lets skip-free Plain-MLP match RitzNet at 3.1x lower 3D memory. Fourth, Functional Variational ALM (F-ALM) replays frozen stage checkpoints via shifted boundary targets that leave the Gauss-Newton matrix invariant, geometrically breaking $O(\beta^{-1})$ floors alongside its static-linear single-shot SVD specialization (Frozen-ALM). On a cubic nonlinear biharmonic PDE ($\Delta^2 u + 40 u^3 = f$) where Frozen-ALM cannot apply, and under zero-teacher cold starts, Neural F-ALM outperforms baselines by 12.4x-28.9x ($p < 0.008$).

---


### 54. [DReS: Balancing Dominant and Residual Spectral Supervision for Time-Series Forecasting](https://arxiv.org/abs/2612.16007)

**<font color=#1a73e8>作者：</font>** Meng Zhaotong, Wang Enshuang, Peng Furong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate time-series forecasting is critical in decision-making domains that rely on high-quality predictions for long-term planning. For real sequences, the frequency spectrum often reveals a common structural imbalance: a few high-energy frequencies often capture major trends and periodic structures, while the remaining frequencies may contain weaker local variations and fine-grained predictive cues. Existing deep forecasting models, however, are still predominantly trained with point-wise losses such as Mean Squared Error (MSE), which offer no mechanism to distinguish frequencies and suffer from a dominant-gradient bias: high-energy components can dominate optimization and leave the residual component insufficiently optimized. To address this, we propose DReS, a frequency-aware loss function that balances dominant and residual spectral supervision. It constructs a dominant-frequency mask based on the target spectral magnitudes and uses it to losslessly decompose both the prediction and the target into dominant and residual components. The dominant component is supervised with L1 loss to bound its gradient scale, while the residual component uses MSE loss to retain sensitivity to fine details. A lightweight spectral-consistency regularizer is further introduced to stabilize global frequency alignment. Across 120 configurations, DReS lowers MSE in 103 configurations and MAE in 109, with average reductions of 4.94% and 4.48%, while enhancing low-energy residual optimization.

---


### 55. [Predicate-aware coset geometry for restricted lattice search](https://arxiv.org/abs/2612.16027)

**<font color=#1a73e8>作者：</font>** Fengxia Liu, Zixian Gong, Zhiming Zheng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We study exact lattice search under primitive integer linear predicates. A dual representer bounds the layer indices inside a ball. Integer completion then reduces bounded search to lower-rank shortest and closest vector problems. At each enumeration node, we derive the exact continuous predicate range from Gram-Schmidt data and combine it with a prefix congruence. Testing both conditions on the same value preserves complete listing and minimum search. Compatible completions preserve the certificate. With a completion column fixed, optimizing a compatible normal is an affine closest vector problem in the dual lattice. Exact-arithmetic checks validate the implementation. Paired synthetic experiments distinguish node savings from preparation and traversal costs.

---


### 56. [CultureSim: Diverse Cultural Visual Generation via Perspective Simulation](https://arxiv.org/abs/2612.16032)

**<font color=#1a73e8>作者：</font>** Tianci Wu, Xiaolin Chen, Jinxin Guo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cultural visual generation aims to generate images and videos that faithfully depict social activities in a target culture. Existing methods mainly focus on cultural faithfulness and tend to generate only the most typical form of an activity. However, the same activity often takes different forms across regions and social groups. To generate such diverse forms, we propose CultureSim, a multi-agent cultural simulation framework for diverse and faithful cultural visual generation. To support the simulation, we construct the Diverse Cultural Persona Dataset with 1,211 personas from 16 countries, where each persona is tied to a specific region and one category of cultural activities. Agents conditioned on these personas first describe the activity independently and then review the descriptions of one another, which yields a global description pool. CultureSim then identifies distinct scenes representing different forms of the activity and selects scene-specific descriptions through an optimization strategy. Finally, the selected descriptions are organized into scene graphs that capture element relationships and spatial arrangements, which are transformed into prompts for image and video generation. Extensive experiments demonstrate that CultureSim outperforms existing methods in both cultural faithfulness and generation diversity.

---


### 57. [The Answer Lies Within: Inferring Hidden Physics from a World Model's Own Jacobian](https://arxiv.org/abs/2612.16033)

**<font color=#1a73e8>作者：</font>** Chenxu Zhang, Yirui Yuan, Chenyang Zheng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Latent world models plan by predicting action outcomes, but in a new environment, physical properties such as mass and friction cannot be read from images, and predictions degrade. Existing adaptation methods can raise planning success without reliably using evidence from the current environment. We ask what a world model lacks. Analyzing trained models, we find that it lacks conditions, not laws: adjusting only the environment condition of a frozen predictor is comparable to retraining it and recovers the error reduction obtained with the true physical parameters, and the model's own local response to the condition indicates how to correct it. JaCA uses the model's Jacobian with respect to an environment latent to turn each prediction residual into a linear constraint, aggregates the constraints into a closed-form Gaussian estimate, and conditions the full nonlinear predictor on it. Training through this inference shapes the model's sensitivities for identification, without a separate context encoder or physical labels. The resulting adaptation is order-invariant and improves as evidence accumulates. Across Reacher, Two-Puck, PushT, and PointMaze, JaCA reaches mean planning success of 58.2% and 60.5% with two and four interactions, exceeding the strongest baseline by 7.9 and 9.6 points, respectively. With four interactions on Reacher, it recovers 96.6% of the prediction gain available with known physics.

---


### 58. [GitHubAD: A Full-History Test Collection for Tracing Vulnerabilities to Their Fixing Commits](https://arxiv.org/abs/2612.16034)

**<font color=#1a73e8>作者：</font>** Guanqun Yang, Jiangrui Zheng, Yingming Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Patch tracing ranks the commits of a software repository to find the commit that fixes a disclosed vulnerability, identified by its Common Vulnerabilities and Exposures (CVE) number. Security tools need this commit to decide whether a software version contains the fix, yet most GitHub security advisories do not link it. Released collections keep only fixing commits or a sample of candidates. None holds the full history of its repositories. We present GitHubAD, a test collection that freezes the default-branch history of the 2,816 repositories of 8,401 CVEs. It releases vectors for 15,394,045 commits, keyword scores, a candidate shortlist per CVE, six archived runs, and corpus audits. With these files, methods can be compared on identical inputs without cloning a repository or encoding a commit. A human label check of 218 CVE-commit pairs estimates that 92.28% of recorded fix commits fix their CVE. On all 8,401 CVEs, the state-of-the-art PatchHolmes method ranks a recorded fix first for 64.27% of CVEs, although its first-phase shortlist holds one for 93.86%. Five of the six runs also fail more often in repositories with more than 5,000 commits, the long histories that capped collections shorten. Data and code are available at this https URL.

---


### 59. [STextGrad: Stable TextGrad for Open-Ended Generation via Textual Gradient Magnitudes and Batch Gradient Accumulation](https://arxiv.org/abs/2612.16044)

**<font color=#1a73e8>作者：</font>** Bo Yang, Christopher Malon, Bing Bai 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> TextGrad casts prompt optimization as a textual analogue of stochastic gradient descent, and reports strong results under mini-batch optimization on tasks such as question answering and code generation. However, when TextGrad is applied to open-ended text generation with small batch sizes, we observe unstable optimization dynamics, particularly witnessed by the prompt length. A larger batch size may mitigate this instability, but may fail to accumulate the gradient feedback across the many examples for optimal reward. To address these issues, we propose Stable TextGrad (STextGrad), which leverages gradient magnitudes and batch gradient accumulation to prioritize the most significant textual feedback during optimization. On medical text simplification (Med-EASi) and clinical text summarization (MIMIC-CXR and MIMIC-III) with batch size 100, STextGrad outperforms vanilla TextGrad and competitive prompt optimization baselines on various metrics including SARI, F1CheXbert, and F1RadGraph, respectively.

---


### 60. [ReSwap: Do Image Editing Judges Match Changes to the Request?](https://arxiv.org/abs/2612.16052)

**<font color=#1a73e8>作者：</font>** Sihyun Kim, Sanghyun Jo, Kyungsu Kim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language judges rank and train image editors. Since a good edit makes the requested changes and no others, a judge must match each change in the output to the request. ReSwap tests this by holding the output fixed and swapping the request, which turns the same change from requested to unrequested. Preservation scores built on one open base model meet four to twelve of ReSwap's twelve conditions. The one that meets all twelve agrees with experts less often than a count of changed pixels. The failure lies in the question and the labels, not the model. Asked about one change at a time, six open models pass the tests that their own ratings fail. An 8B judge trained on a larger model's ratings inherits their response to requested changes, whereas the same model trained on labels that count changed pixels outside the located request meets all twelve conditions. So does a judge that adds per-change verdicts to this count. Two public checkpoints trained with a reward that ignores unrequested changes alter nearly twice as much outside the request as before training. A second change inside the requested object remains open. We release the benchmark and all scores.

---


### 61. [What Is a Domain Theory Worth? Data Efficiency of Rule-Compiled Networks Trained by Abductive Local Credit](https://arxiv.org/abs/2612.16069)

**<font color=#1a73e8>作者：</font>** Diego Armando Resendez Prado  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Many problems come with expert rules but few labelled examples. We ask what such rules are worth to a neural network, measured in data, parameters and computation. Rules written as AND/OR/m-of-n theories are compiled into a network whose units carry a learned certainty and a possibly non-monotone verdict. The network is trained by abductive local credit: the repair logic of symbolic theory revision assigns targets to its rule units, example by example, and each unit learns toward its target with a local delta rule. No gradient is propagated during training; the feedback weights are initialised once with a single backward pass over at most 64 examples. In ten preregistered studies and a preregistered re-analysis, on promoters, splice junctions, tic-tac-toe, the MONK problems and three UCI domain theories held out from the method's development, we separate what supplying the theory is worth from what the training adds. The rule-compiled network crossed the 80, 85 and 90% accuracy thresholds first in significantly more splits in all 18 comparisons with models trained only on data, with 1.3 to 10 times fewer labelled examples (median 5), but at 10 to 20 examples the theory itself contributes substantially: on three of five domains the theory alone beat every trained model. On the same compiled network, local credit was 7.3 points more accurate than tuned backpropagation on splice with 20 examples and 12.7 points with corrupted antecedents; tuned backpropagation was more accurate on two low-data MONK conditions. The advantage narrows as training sets grow. Stopping once the training predictions stabilise cuts computation up to tenfold. All comparisons resample fixed benchmarks; with a test corrected for the overlap between splits, none of seven selected accuracy contrasts was significant, so they describe these benchmarks rather than new samples.

---


### 62. [VISTA: Variance-Stabilized Test-Time Adaptation for Real-World Raw Image Denoising](https://arxiv.org/abs/2612.16073)

**<font color=#1a73e8>作者：</font>** Mila Xu, Xiaotong Luo, Yuan Gao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world raw image denoising is challenging due to camera-dependent and spatially varying sensor noise. Since collecting paired noisy-clean raw images is costly, self-supervised approaches have emerged as promising solutions. Existing self-supervised raw denoising methods rely on fixed noise parameters or offline calibration, limiting their generalization to unseen imaging conditions. We propose a calibration-free test-time adaptation framework named VISTA for raw denoising, which adapts noise distributions during denoising without updating the denoiser. VISTA integrates a Dual-Green PG Estimation strategy for noise parameter estimation, a VST-based Test-Time Adaptation module for image-specific noise refinement, and an Adaptive Global-Local Parameter Fusion mechanism for spatially varying noise. Experiments on the real-world raw benchmarks SIDD and DND demonstrate that VISTA achieves higher average PSNR than existing methods without additional training data. Moreover, compared with existing TTA approaches, VISTA enables more efficient adaptation by optimizing only noise parameters during inference. The source code and pre-trained models are available at this https URL

---


### 63. [ReTRY: Reusable Tree Representations Yielding Explanations across Interaction Orders and Indices](https://arxiv.org/abs/2612.16101)

**<font color=#1a73e8>作者：</font>** Ungsik Kim, Wooseung Kang, Sangmin Choi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Explaining tree ensembles often requires multiple interaction attributions across indices and orders. Each choice yields a different view and reveals structure that feature-wise scores alone cannot. To obtain such explanations, existing methods such as TreeSHAP-IQ and Quadrature-TreeSHAP must be rerun for each index and order. This approach results in redundant recomputation. To address this gap, we formalize the Compile-Query problem. In this problem, order- and index-independent computations are compiled into a reusable state. We propose ReTRY, which builds a compiled state of minimal dimension that is sufficient for queries over all cardinal interaction indices. Empirically, even including compilation, ReTRY matches the runtime of baselines on the first query and answers each later query in less than 1 microsecond.

---


### 64. [RECON: A Recover-and-Convert Network for RGBT Tiny Object Detection](https://arxiv.org/abs/2612.16106)

**<font color=#1a73e8>作者：</font>** Peiran Peng, Zhenghao Hu, Shiqi Huang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Round-the-clock wide-area surveillance often requires detecting targets only a few pixels wide under varying illumination, motivating paired visible--thermal (RGBT) sensing. On a size-stratified benchmark, pooled AP can conceal whether an improvement delivers consistent gains across size bins or merely redistributes accuracy among them. In RGBT detectors, recovering detail attenuated by downsampling and deciding how much each stream should be trusted are often coupled in a single cross-modal module, whose placement is typically inherited from architectural convention. For such tiny targets, the two roles are better addressed at different locations: recoverable evidence is concentrated in shallow, high-resolution stages, whereas modality contributions can be modeled when the streams are combined. We therefore propose RECON, a REcover-and-COnvert Network that assigns these roles to two dedicated steps. Cross-Modal Spatial-Frequency Enhancement recovers attenuated detail after every backbone stage, selecting spatial kernels per channel and spectral transforms per frequency bin under joint bimodal guidance. Modality-Aware Residual Fusion then converts the recovered evidence at each merge by jointly recalibrating channels and learning spatially varying modality contributions. Both components are introduced through zero-initialized residual paths, preserving the baseline function at initialization. RECON reaches $48.2$ AP$^{s}$ on RGBT-Tiny and achieves $57.4$ AP$_{50}$ on RGBTDronePerson. It achieves strong performance across four RGBT benchmarks, covering both tiny-object and general-scale detection scenarios.

---


### 65. [Unknown Sources, Known Ancestors: Benchmarking Hierarchical Open-Set Synthetic Image Source Attribution](https://arxiv.org/abs/2612.16110)

**<font color=#1a73e8>作者：</font>** Meiling Li, Pietro Bongini, Kai Zeng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Passive synthetic image source attribution (SIA) seeks to identify the generating source from observable forensic evidence. However, source identity is hierarchical: an unseen generator instance may still belong to a known family and generation paradigm. Existing benchmarks primarily adopt fixed-granularity labels, limiting the evaluation of what remains attributable under source novelty. To address this gap, we introduce HieraSIA-Bench, comprising 1.828 million synthetic images from 183 generator instances across 54 families and 3 generation paradigms. Our hierarchical evaluation protocol distinguishes known instances (Known), unseen instances within known families (U-L3), and unseen families within known paradigms (U-L2). We systematically evaluate classifier-based and reference-based approaches under sample-only source access, assessing valid-ancestor identification, unknown-source rejection, full-path correctness, and cross-level prediction consistency. Experiments reveal that strong known-source identification does not guarantee reliable ancestor recovery: a classifier achieving 97.14\% family-level accuracy on Known queries attains only 39.98\% on U-L3. At a 95\% known-validation acceptance target, its full-path correctness reaches only 7.81\% on U-L3 and 11.22\% on U-L2. Moreover, independently inferred reference-based predictions can be hierarchically inconsistent even when derived from shared evidence. These findings demonstrate that hierarchical attribution reliability cannot be adequately characterized by isolated identification and rejection metrics. The HieraSIA-Bench dataset is available \href{this https URL}{here}.

---


### 66. [BRAVER: Animating RGB References into Reusable RGBA Videos](https://arxiv.org/abs/2612.16112)

**<font color=#1a73e8>作者：</font>** Mingwei Li, Shuning Chang, Yi Yang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Creating reusable RGBA animations from RGB references requires preserving the intended foreground and its transparency while separating it from the surrounding background. We introduce BRAVER, to our knowledge the first unified framework for text-conditioned RGBA generation, RGB-image-guided animation, and foreground extraction from RGB videos without input mattes. We propose region-aware alpha supervision that combines opaque-core gradient regularization with Fine-grained Alpha Detail Enhancement (FADE) to suppress opacity artifacts while preserving fine boundaries and graded translucency. A pretrained video prior is adapted to this RGBA representation through shared adaptation and task modulation. Background-diverse reference training pairs composited RGB inputs with their original RGBA targets, encouraging foreground preservation across varying backgrounds without a separate output-matting stage. We curate AlphaElements, with approximately 240K videos for reconstruction training and a 60K-pair video-text subset for conditional generation. Our VAE improves reconstruction PSNR over Wan-Alpha, and BRAVER leads the evaluated baselines on most text- and image-conditioned metrics. A direct alpha evaluation on 300 text prompts finds edge defects in 2.3% of its outputs, versus 20.3% for RGB generation followed by matting, and on 500 video cases it reduces alpha MAD by 66.9% and background leakage by 65.5% over the best baseline.

---


### 67. [Understanding Neural Network Reparameterization in Geophysical Inversion from an Optimization Perspective](https://arxiv.org/abs/2612.16121)

**<font color=#1a73e8>作者：</font>** Anran Xu, Lindsey J. Heagy, Kamran Karimi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Neural network reparameterization methods, also called test-time learning (TTL) methods or implicit neural representation methods, have recently emerged as a promising approach for geophysical inversion. These methods provide implicit regularization effects, that can complement explicit regularization. Previous studies have focused on effective neural network architectures, but how these methods learn during an inversion has received little attention. Drawing on studies of implicit regularization in supervised learning, we show that the benefits of TTL come not only from the inductive bias of the network but also from the implicit bias of the optimizer. We find that the learning rate can be tuned to control smoothness of boundaries and compactness of target in inverted geophysical models. We compare sharpness values (curvature of the loss landscape at a limit) and show the catapult effect (loss increases at beginning of learning, before decreasing and converging). We find that a larger learning rate tends to cause the optimization to land in a flatter minimum and that flatter minima are associated with sharper boundaries of the recovered target. We argue that the effect of a large learning rate is associated with two-phase learning, which is a process that allows the optimization to escape a sharp region, which is observed and explained in supervised learning methods. We also find that positional encoding introduces an inductive bias that affects the convergence rate and the features recovered. We test our hypotheses using synthetic examples in three-dimensional muon tomography surveys, two-dimensional direct current resistivity surveys, and two-dimensional seismic tomography surveys.

---


### 68. [Nearly Optimal Regret for Decentralized Online Riemannian Optimization](https://arxiv.org/abs/2612.16122)

**<font color=#1a73e8>作者：</font>** Ruixu Hu, Hao Qiu, Wenying Xu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Decentralized online Riemannian optimization on Hadamard manifolds arises in decentralized learning problems with intrinsically non-Euclidean decision spaces. Existing first-order methods typically yield curvature-dependent regret bounds of order $\mathcal{O}(N^{5/4}\rho^{-1/2}\sqrt{\zeta T})$ for geodesically convex losses, where $N$ is the number of agents, $\rho$ denotes the spectral gap of the communication matrix, $T$ is the time horizon, and $\zeta$ is a curvature-dependent factor. To overcome this limitation, we propose Decentralized Manifold Implicit Online Gradient Descent (DMI-OGD), a fully decentralized algorithm that combines an implicit proximal update with weighted Fréchet mean consensus. For geodesically convex losses, DMI-OGD achieves a curvature-free regret bound of $\mathcal{O}(N^{5/4}\rho^{-1/2}\sqrt{T})$. For strongly geodesically convex losses, it achieves a regret bound of $\mathcal{O}(N^{3/2}\rho^{-1}\log T)$. To improve the network dependence, we introduce Accelerated Decentralized Manifold Follow-the-Regularized-Leader (ADM-FTRL). ADM-FTRL achieves regret bounds of $\mathcal{O}(N\rho^{-1/4}\sqrt{T\log N})$ for geodesically convex losses and $\mathcal{O}(N\rho^{-1/2}\log N\log T)$ for strongly geodesically convex losses, matching known Euclidean lower bounds up to logarithmic factors. Together, these results show that neither curvature dependence nor an additional polynomial dependence on the network parameters is intrinsic to decentralized online Riemannian optimization on Hadamard manifolds.

---


### 69. [Generative Clustering of Irregularly Sampled Time Series with Latent ODEs](https://arxiv.org/abs/2612.16129)

**<font color=#1a73e8>作者：</font>** Chao Han, Stefanos Ioannou, Felix Breach 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Clustering irregularly sampled time series is challenging due to sparse, noisy, and variable-length observations. We propose Latent Ordinary Differential Equation with Gaussian Mixture (L-ODE-GM), a generative framework that integrates continuous-time latent dynamics with a Gaussian-mixture prior for joint trajectory clustering and reconstruction. We evaluate L-ODE-GM on synthetic toy trajectories, MuJoCo locomotion dynamics, and real-world speech sequences across clustering, interpolation, and extrapolation tasks. Experimental results demonstrate improved clustering and reconstruction performance over recurrent and post-hoc clustering baselines, particularly under irregular temporal sampling. We also investigate different encoder--decoder architectures and robustness to varying sampling irregularity, observation noise, and limited observation contexts. We further demonstrate the effectiveness of cross-fold clustering stability for unsupervised cluster-number selection, providing a practical means of identifying reproducible cluster structures without ground-truth labels.

---


### 70. [MirR3R: Enabling Mirror Reflection Understanding in Feed-Forward 3D Reconstruction](https://arxiv.org/abs/2612.16139)

**<font color=#1a73e8>作者：</font>** Sk. Sabit Bin Mosaddek, Jai Nilesh Vasi, Akshat Dave  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A pixel on a mirror is not one 3D point but three: the mirror surface, the virtual object behind it, and the real object it reflects. Yet feed-forward 3D models output only one point per pixel, so they read the mirror as a portal or as a poster. We introduce MirR3R, a plug-and-play method that makes any feed-forward 3D model mirror-aware through fine-tuning with two-pass inference. The first pass reads the mirror as a portal and predicts the transmitted points behind it. With the mirror masked, the second pass reads it as a poster and predicts the mirror points. Reflecting the transmitted points across the mirror plane gives the reflected points. We build MirRooms-Syn, which procedurally places mirrors in indoor scenes for training, and MirRooms-Real, which scans each real room twice, with the mirror exposed and covered, for evaluation. Across single-view, pair-view, and multi-view models, MirR3R reduces the combined relative depth error by 60-92% on synthetic and real data, while mostly preserving performance on scenes without mirrors. Project page: this https URL

---


### 71. [SCALE3D: An Indoor Real-world Scene Dataset and Benchmark Beyond Room-scale](https://arxiv.org/abs/2612.16161)

**<font color=#1a73e8>作者：</font>** Yiming Hao, Jiewen Xiao, Jinjian Zhao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Indoor 3D scene understanding and generation have advanced rapidly, yet existing real-world datasets rarely combine whole-floor scans with structured architectural ground truth, limiting evaluation in large indoor environments. We introduce SCALE3D, a large-scale indoor dataset and benchmark pairing terrestrial laser scans with professionally constructed and precisely aligned IFC models. It contains 81 floors covering over 178,000 square meters across diverse building types, capturing real scan artifacts and large-scale spatial structures. To evaluate models under these realistic whole-floor conditions, we establish benchmarks for scan-to-CAD reconstruction, semantic and instance segmentation, and floorplan estimation. Room-scale models generalize poorly to whole floors; fine-tuning on SCALE3D improves performance. The project page is available at this https URL

---


### 72. [SEGPrompt: Structural Entropy Guided Graph Prompt Learning for Multi-Domain Pre-Training](https://arxiv.org/abs/2612.16182)

**<font color=#1a73e8>作者：</font>** Xiang Chen, Kun Yue, Shu Gui 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graph prompt learning has emerged as a parameter-efficient paradigm for knowledge transfer across diverse graph domains. While existing studies focus on designing prompt strategies to align data from source and target graphs in the representation space, they often overlook the negative transfer induced by structural redundancy and noise. To address this issue, we propose SEGPrompt, a Structural Entropy-guided Graph Prompt learning framework designed for effective and robust knowledge transfer to unseen target graphs. During the pre-training phase, SEGPrompt constructs compact hierarchical encoding trees by minimizing structural entropy. These trees serve as the backbone for generating domain-specific and level-specific prompts that align multi-domain knowledge across varying structural granularities. In the downstream adaptation phase, SEGPrompt propagates structural contexts along the target encoding tree from coarse-grained communities to fine-grained nodes, progressively deriving node-specific prompts to facilitate fine-grained transfer of hierarchical knowledge. Theoretical analysis demonstrates that this hierarchical refinement process tightens the target-domain risk bound by controlling the propagation of structural perturbations. Extensive experiments across diverse transfer settings validate the effectiveness and robustness of SEGPrompt.

---


### 73. [HydraLTV: Heterogeneous Behavior-Conditioned Diffusion for Lifetime Value Prediction in Ride-Hailing Platforms](https://arxiv.org/abs/2612.16191)

**<font color=#1a73e8>作者：</font>** Chenyu Lu, Zhihui Li, Song Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Customer lifetime value (LTV) prediction over multiple time horizons is crucial for optimizing long-term user engagement and marketing strategies. However, existing LTV solutions typically rely on a limited number of static experts and treat different horizons as independent prediction tasks. Such approaches fall short in ride-hailing platforms due to two critical challenges: (i) diverse and heterogeneous user behaviors that exhibit a severe alignment mismatch with their LTVs (where similar behaviors can result in vastly different LTVs, and vice versa), and (ii) the difficulty of jointly modeling multiple horizons whose different value scales and distributions create optimization trade-offs. To address these challenges, we propose HydraLTV, a novel heterogeneous behavior-conditioned diffusion framework for multi-horizon LTV prediction. Specifically, we design a heterogeneous context encoder that aligns intra-user cross-grained behaviors with inter-user similarities to learn unified user representations. Furthermore, we develop a hurdle-gated increment diffusion head that models multi-horizon LTV as a monotonic trajectory of non-negative increments, accurately characterizing the LTV distribution at each horizon while capturing cross-horizon dependencies. Extensive evaluation on two real-world datasets demonstrates that HydraLTV overall outperforms state-of-the-art baselines across all horizons, achieving an average reduction of 4.1% in Normalized Mean Absolute Error (NMAE) over the strongest baseline.

---


### 74. [Differentiable renewal networks for learning interpretable non-Markovian dynamics](https://arxiv.org/abs/2612.16195)

**<font color=#1a73e8>作者：</font>** Aurelien Pelissier  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurately predicting how a dynamical system evolves does not necessarily reveal its underlying mechanisms. In non-Markovian systems, where histories are often partially observed, neural ODEs and state-space models can reproduce trajectories without explicitly recovering the timing laws governing transitions. Here we show that even exact predictive compression at a fixed parameter setting can destroy parameter sensitivities, revealing a fundamental sensitivity-compression gap: latent dynamics invisible to prediction can remain indispensable for learning. To bridge this gap, we introduce differentiable renewal networks (DRNs), a continuous-time neural framework that learns waiting-time laws and their nonlinear dependence on context through flexible probabilistic clocks. Exact compilation and sensitivity-aware reduction enable scalable inference while preserving probabilistic structure. From population snapshots, DRNs recover hidden timing laws and contextual interactions, generalize to withheld contexts and support conditioning, model-based interventions and information-guided experimental design. Across diverse systems, we distinguish forms of temporal memory and validate inferred bacterial division-time distributions against held-out longitudinal measurements. Our findings establish a principle for scientific inference: dynamical representations must preserve not only predictions but also their sensitivity to underlying parameters.

---


### 75. [Do Motion Representations Actually Capture Motion?](https://arxiv.org/abs/2612.16199)

**<font color=#1a73e8>作者：</font>** Rajeev Goel, Utkarsh Nath, Utkrisht Nath 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Motion transfer extracts a subject's movement from a source video and applies it to a new subject in a different scene. However, raw video captures apparent motion, superimposing subject kinematics onto camera ego-motion and scene geometry. Existing methods derive driving signals directly from this apparent motion, either explicitly via pixel trajectories and optical flow, or implicitly through neural encoders trained with video-reconstruction objectives that incentivize memorizing camera and appearance cues. Consequently, existing methods fail to learn invariant motion representations, entangling kinematics with non-motion cues and generalizing poorly across novel subjects, viewpoints, and visual domains. To prevent this entanglement by design, we replace learned motion encoders with a parameter-free algebraic representation based on Spatial Semantic Pointers (SSPs). After subtracting estimated camera-induced optical flow to decompose video dynamics into foreground entities, camera motion, and background movement, we normalize sample coordinates within semantic body regions and bind local positions with displacements via circular convolution. These decoupled SSP streams are injected into a frozen video generator through spatially-routed low-rank adapters, preventing cross-subject leakage and enabling independent subject and camera control. Despite requiring zero learnable parameters in the motion encoder, FreeMotion is the only evaluated method to form cohesive, identity- and camera-invariant action clusters. Paired with Wan2.2-5B, FreeMotion sets a new state of the art in motion fidelity across DAVIS-30, MTBench-500, and MoveBench, reducing DAVIS-30 trajectory error by 45.1% over DisMo while improving zero-shot cross-subject transfer direction accuracy by 40.6% over DisMo and more than doubling transfer selectivity over What Moves. Project page: this https URL.

---


### 76. [EEG-Based Four-Level Fear Classification: Protocol-Dependent Performance and Variability in Few-Trial Personalization](https://arxiv.org/abs/2612.16205)

**<font color=#1a73e8>作者：</font>** Masato Sugata, Ikuko Eguchi Yairi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Although electroencephalography (EEG)-based emotion recognition can achieve high classification performance, generalization to previously unseen trials and subjects remains challenging. The effectiveness and stability of personalization based on only a few trials also remain insufficiently understood. This study evaluated five deep learning models with distinct architectures using window-wise, trial-wise, and leave-one-subject-out (LOSO) cross-validation (CV) on 144 EEG trials from 28 participants. Fear levels were defined using valence, arousal, and dominance ratings from the Database for Emotion Analysis Using Physiological Signals (DEAP). We also conducted few-trial personalization for 16 target subjects by fine-tuning LOSO models with 1-3 calibration trials, measured calibration gains on matched test sets, and examined factors associated with calibration gain across subjects and calibration/test partitions. Macro-F1 scores ranged from 0.8989 to 0.9971 under window-wise CV but declined sharply to 0.2446-0.3667 across all models under trial-wise CV. LOSO CV also yielded low subject-averaged present-class Macro-F1 scores, ranging from 0.2857 to 0.3502. For few-trial personalization, the 1D-CNN and GIN-LSTM models showed positive mean calibration gains for all three calibration sizes. However, MLP showed negative mean calibration gains for all three calibration sizes. Calibration gains also varied substantially across target subjects and calibration/test partitions. The examined EEG feature-based distances showed no consistent association with calibration gain. In contrast, calibration gain was associated with calibration-set label composition for some models. These findings underscore the importance of verifying generalization using appropriate evaluation protocols and assessing the effectiveness and stability of few-trial personalization in EEG-based emotion recognition.

---


### 77. [FlyRouter: Measured Fly Motion Circuits as Routing Priors for Video Object Detection](https://arxiv.org/abs/2612.16211)

**<font color=#1a73e8>作者：</font>** Abhineet Kumar Pandey, Ming-Ching Chang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-resolution video detectors spend most of their computation where nothing new happens, so deciding where to compute is itself a perception problem. The fly visual system faces an analogous pressure: it extracts behaviourally relevant motion with a small recurrent circuit whose wiring is known synapse by synapse. We ask whether this wiring is a useful prior beyond sparsity, recurrence and training, using a connectome-constrained model of the Drosophila motion pathway (734 free parameters) as a full-frame compound eye whose activity selects the tiles a detector processes at full resolution. We train 47 networks with one optic-flow recipe: eight seeds of the measured graph, 12 degree-preserving rewirings, 9 random graphs and 18 finer controls. Against the rewirings, the measured graph learns optic flow better (end-point error 5.24 vs. 5.36) and yields better frozen and fine-tuned routing features (+5.5, +5.2 AP) and full-frame routing on VisDrone-VID (+1.5 AUC over three router seeds, 95% CI 0.4-2.5), and its seed mean exceeds every rewired graph on all three routing measures. It also develops the most fly-like cells, and permuting spatial kernels keeps most of the gain whereas matching degree and reciprocity does not. The gain does not reach detection: detector-feature routers choose tiles better, a scratch-trained student matches the distilled one, and all learned routers lie within 0.3 AP, while budgeted tile routing keeps 95% of full-slicing AP at 45% of detector compute. Under the tested nulls and a shared training recipe, measured fly wiring is a representation-level prior, not a substitute for detector feedback.

---


### 78. [Uncertainty as an Underconstrained Axis in Lossy Compression](https://arxiv.org/abs/2612.16217)

**<font color=#1a73e8>作者：</font>** Enzo Tartaglione  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Classical rate-distortion theory minimises expected distortion at a given coding rate but does not constrain the uncertainty of the reconstructed signal at the decoder. Predictive uncertainty U is here formalised as the conditional variance of the reconstruction given the source, and shown to be an underconstrained degree of freedom of RD-optimal compression with a measurable downstream effect: at matched rate and matched injected decoder-noise variance, moving a quarter of that variance from the background to the foreground costs up to 25 mIoU points on average in downstream segmentation while pixel-space U stays within 11%, with 89% of (image, quality) pairs showing a significantly negative within-image slope of mIoU on U. A closed-form Uncertainty-Rate-Distortion surface and a single-letter converse for additive-noise channels under a Gaussian assumption with linear regression are derived. A region-importance spatial-URD functional also converts the spatial-allocation finding into a within-image predictor that generalises across two segmentation architectures, three rates, two codecs, and a different segmentation foundation model on a different dataset. Cross-task and cross-modality probes (BLIP captioning, CLIP zero-shot, NYU depth, LibriSpeech speech recognition) show that the spatial-URD prediction transfers to captioning and to speech recognition, and is weak or absent for zero-shot CLIP and monocular depth. Code and data are available at this https URL.

---


### 79. [LTD3: Long-Tailed Dataset Distillation with Diverse Experts](https://arxiv.org/abs/2612.16219)

**<font color=#1a73e8>作者：</font>** Junseok Kim, Chanyoung Ko, Jae Won Cho  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The task of dataset distillation (DD) compresses a large training set into a small synthetic set while retaining the essential information needed to train models. Most DD methods, however, are developed for balanced class distributions and struggle on long-tailed datasets. Recent long-tailed DD methods attempt to address this issue within a decoupled DD framework by using a single debiased teacher. However, a single teacher suffers from a head--tail distillation trade-off where improving tail-class supervision can weaken the information transferred from head classes. In this work, we propose Long-Tailed Dataset Distillation with Diverse Experts (LTD3), a long-tailed DD framework that uses multiple experts to provide complementary supervision for head, medium, and tail classes. Our multi-expert teacher shares its early layers and branches into specialized expert pathways at later depths. Distinct class-prior adjustments specialize the experts for different portions of the class distribution, while dedicated objectives encourage diversity in both their representations and predictions. During distillation, the feature statistics from the shared layers and all expert branches are matched, and the expert logits are aggregated to generate soft labels. Extensive experiments on long-tailed benchmarks show improvements over long-tailed DD baselines across a range of imbalance factors and synthetic-data budgets. At IF=10, our method improves top-1 accuracy over RLDD by 5.1\% on CIFAR-10-LT with IPC=10 and by 9.7\% on ImageNet-LT with IPC=20.

---


### 80. [SEEK-MATH: Engineering Long-Term Mathematical Research with Humans and AI](https://arxiv.org/abs/2612.16233)

**<font color=#1a73e8>作者：</font>** Mingshuo Liu, Xiangwei Peng, Tianhao Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents can now prove hard theorems and find new constructions, but most are built to solve a single, fixed problem. Mathematical research runs for weeks or months: attempts fail, lemmas are shared and revised, and keeping track of what is established, what was tried, and what a revision affects becomes the main difficulty. We introduce SEEK (Science Exploration Engine Kernel), which applies software engineering principles to long-term research by humans and AI agents, and SEEK-MATH, its open-source implementation for mathematics. SEEK-MATH atomizes two things. Its ontology makes each claim, definition, assumption, idea, and proof attempt a separate versioned object with typed links. A statement acts as an interface and its proof as an implementation, so a new proof leaves dependent results untouched, while a changed statement is traced to every result that uses it. Agent work is split into small steps, each on one target in a fresh session, and fixed rules choose what runs next and check each report. We apply SEEK-MATH to two projects: a human-guided classification in geometric analysis, extended four times into a 59-page manuscript, and a 32-day largely autonomous project in which agents switched routes and reused results to prove a new $\alpha$-Einstein existence theorem.

---


### 81. [Zero-Shot Multi-Agent Graph Reinforcement Learning for Distributed Active Voltage Control](https://arxiv.org/abs/2612.16236)

**<font color=#1a73e8>作者：</font>** Chijioke Eze, Antonello Monti  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-agent reinforcement learning (MARL) has emerged as a promising approach to active voltage control in distribution networks, with controllable devices (e.g. photovoltaic inverters) treated as agents that keep voltages within limits. However, existing distributed policies are trained and evaluated on one network, so each new network needs its own simulator and training. A graph policy that observes only an agent's control zone could avoid this through zero-shot transfer, since it runs on any network. Yet running on a network does not mean controlling it. Through controlled experiments, we trace transfer failures not to the networks' structure but to quantities whose scale differs between them: the observations, the action range, and the loading relative to inverter capacity. To address these failures, we propose ZeMAG, an inductive graph policy that observes each zone relative to its own references and acts at its training action range. For transfers with excessive commands, which heavier loading can cause, we add a model-free self-calibrating action gain that scales commands down using online voltage feedback and improves every such transfer in our experiments. We evaluate ZeMAG on the 33-, 141-, and 322-bus networks, with 6 to 38 agents. It matches or exceeds state-of-the-art MARL methods on its training network and transfers zero-shot in all six directions. In both directions between the 141- and 322-bus networks, the transferred policy regulates voltage as well as or better than every baseline trained on the target network.

---


### 82. [When Style Overrides Correctness: Post-Hoc Correctness Strengthening in Reward Models](https://arxiv.org/abs/2612.16238)

**<font color=#1a73e8>作者：</font>** Changhee Cho, Donghyun Yun, Seoyoung Park 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scalar reward models (RMs) compress cues, such as correctness and style, into a single score. When these cues conflict, style can override correctness, causing an incorrect but polished response to outrank a correct one. Existing post-hoc corrections often require identifying and suppressing bias-related signals, potentially disrupting useful preference information. We instead use verifiable correctness supervision to strengthen correctness without explicitly targeting individual bias features. Using controlled response variants with varying styles, we propose two post-hoc interventions requiring no access to the RM's original preference data or training pipeline. Weight-space editing uses task arithmetic to reshape the backbone while retaining the original reward head at inference; score-space correction combines the base reward with a style-regularized linear probe trained on frozen hidden representations. Across four RMs, our interventions improve conflict ranking while largely preserving broader performance, with benefits extending to Best-of-N selection and DPO. In contrast, length corrections can achieve larger conflict gains at the expense of preservation, whereas neuron suppression provides limited conflict correction. The two interventions exhibit distinct correction-preservation trade-offs: weight-space editing more consistently preserves broader performance, while score-space correction often achieves larger conflict gains. They also correct partially distinct errors, and their relative reliability is predictable to some extent from hidden representations, motivating example-adaptive composition.

---


### 83. [Learning Latent Skills for Hierarchical World Models](https://arxiv.org/abs/2612.16244)

**<font color=#1a73e8>作者：</font>** Muyang Lyu, Tianqiu Zhang, Fang Fang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Skills provide reusable behavioral templates that humans draw on to guide their behavior while adapting their movements to different contexts. Learning such skills from videos without action labels remains challenging because latent actions capture local visual transitions, while task instructions describe goals over longer time horizons. Existing approaches often require action labels or learn skills without jointly grounding them in language and action dynamics. We introduce a latent skill model that aligns a bottom-up encoder of video-derived latent action sequences with a top-down policy conditioned on instructions. This alignment jointly learns instruction-aligned latent skills and variable-length segmentation. We integrate the learned policy with a latent action world model to build $\textbf{WISH}$, a hierarchical $\textbf{W}$orld model with $\textbf{I}$nstruction-aligned latent $\textbf{S}$kills for $\textbf{H}$ierarchical generation of videos through instructions, skills, and latent actions. Experiments on human and robot manipulation datasets show that $\textbf{WISH}$ enables skill-controlled and language-conditioned generation, improves human-to-robot video transfer, and yields stronger downstream policies on held-out datasets. These results suggest that latent skills bridge language and detailed dynamics, enabling temporally extended, transferable control of world-model generation.

---


### 84. [A Lightweight Decoder-Guided Coupled Attention U-Net for Curvilinear Structure Segmentation](https://arxiv.org/abs/2612.16246)

**<font color=#1a73e8>作者：</font>** Sidi Mohamed Sid'El Moctar, Hélène Bouvrais  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Curvilinear structures such as vessels, nerves and cytoskeletal filaments are challenging to segment due to their thin, elongated shapes and substantial variations in scale and appearance. This challenge is complicated by image noise and the limited availability of annotated data. Recent convolutional, Transformer-based, diffusion, and foundation-model approaches have improved segmentation performance, but often rely on larger models or computationally demanding inference procedures. Besides, most models are specialized for specific structures (e.g., blood vessels) limiting their generalization. We present DGCA-UNet, a lightweight encoder-decoder generalist network for 2D curvilinear structure segmentation. The model combines compact residual blocks with a decoder-guided coupled attention (DGCA) module on the skip connections. DGCA leverages decoder information to estimate spatial saliency, reuses this saliency to compute channel statistics, and employs an identity-preserving gate that leaves the skip pathway unchanged at initialization. This architecture preserves multi-scale spatial information and filters relevant information, while introducing only a small parameter overhead. We evaluate DGCA-UNet on retinal blood vessel, nerve fiber, coronary artery, and microtubule images, including noisy or low-contrast fluorescence microscopy images with limited data. Across these heterogeneous datasets, DGCA-UNet achieves competitive or leading segmentation performance with only 0.245 million parameters, requiring substantially fewer parameters and less computation than larger models. Our results demonstrate that a compact attention mechanism, which is decoder-guided and couples spatial and channel attention, can effectively improve skip-feature selection across different structures and imaging conditions, providing an efficient alternative for resource-constrained biomedical image segmentation.

---


### 85. [LG-MVSNet: Local Geometry-Guided Distribution Transport for Multi-View Stereo](https://arxiv.org/abs/2612.16250)

**<font color=#1a73e8>作者：</font>** Kaiqiang Xiong, Zhaosheng Wang, Wei Shan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-view stereo (MVS) produces ambiguous depth distributions in weakly textured and view-dependent regions, even when nearby pixels provide informative matches. Local monocular geometry can connect these observations, but neighboring distributions have different depth candidates and interval widths. We present LG-MVSNet, which turns local monocular geometry into mappings for transporting multi-view matching probability mass. Its core, Local Geometry-Guided Distribution Transport (LGDT), learns neighboring hypothesis correspondences from scale-invariant monocular structure and matching confidence. It divides neighboring probability mass among overlapping target intervals, with support-aware weights and a learned gate controlling the imported evidence. Two supporting modules strengthen the matching evidence: Geometry-Conditioned Feature Enhancement (GCFE) injects local monocular and viewing geometry into features, and Cross-View Geometric Guidance (CGG) guides source aggregation with corresponding 3D hypotheses and source depth distributions. With monocular inputs and both supporting modules fixed, LGDT reduces DTU Overall error from 0.277 to 0.270 mm. The complete method achieves the lowest DTU Overall error and the highest mean Tanks\&Temples F-score among the compared methods, with 69.47 and 45.03 on the Intermediate and Advanced sets.

---


### 86. [Structure-preserving and controllable molecular editing with reward-trained diffusion bridges](https://arxiv.org/abs/2612.16251)

**<font color=#1a73e8>作者：</font>** Yuanxin Zhuang, Dazhong Shen, Yang Ji 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Chemists modify bioactive molecules to improve physicochemical properties or synthetic accessibility while retaining structural features required by the task. We introduce BridgeRL, an instruction-guided editor that progressively modifies source graphs through a discrete diffusion bridge. Source restoration allows proposed edits to be revised. Candidate rewards directly supervise only atom and bond changes, while retained structure provides context. Within a trained preference model, adjusting objective weights balances property improvement and structural retention, supporting close-analogue optimization or broader structural exploration without retraining for each preference. On single-property MolEdit-Instruct tasks, BridgeRL achieved 67.05\% success under joint property and structural requirements, compared with 44.67\% for the strongest baseline. For onvansertib scaffold replacement, BridgeRL generated nearly twice as many distinct qualifying scaffolds as TransPharmer. In lead optimization, BridgeRL produced analogues with lower mean predicted AMES mutagenicity scores than DeepBioisostere. BridgeRL supports prioritizing substituent changes and replacement cores for synthesis and testing as property needs evolve.

---


### 87. [Verifiable Criteria Evaluation in Certificate Issuance: Design and Implementation with a zkVM](https://arxiv.org/abs/2612.16254)

**<font color=#1a73e8>作者：</font>** Ryosuke Abe, Rintaro Inagaki, Shigeya Suzuki  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A digital certificate, such as a verifiable credential, represents that a certifier, as the certificate issuer, has validated a claim indicated in the certificate. However, a validator, as the certificate recipient, can verify only the certifier's signature and must trust that the certifier has validated the claim according to the certifier's policy. Existing schemes, such as Certificate Transparency and audits, track issuance or check it retrospectively, but do not confirm the validation each issuance presupposes. To address this gap, we propose a scheme that lets the validator verify, per certificate, the deterministic part of the certifier's validation. We define "validation criteria" as a part of the certifier's policy expressible as deterministic predicates, and split the validation into criteria evaluation and the remaining discretionary judgment. In the proposed scheme, the certifier embeds in the certificate commitments to the criteria and the evidence, and a zero-knowledge proof that the criteria evaluation has yielded true. The validator can verify the evaluation without seeing the evidence, which may contain the subject's private information. With the proposed scheme, the validator's trust in the certifier is reduced to policy adoption, criteria formalization, and discretionary judgment. We implemented a prototype for mortgage pre-approval and evaluated its performance.

---


### 88. [The Right Candidate, the Wrong Decision: Evidence-Calibrated Grounding](https://arxiv.org/abs/2612.16255)

**<font color=#1a73e8>作者：</font>** Wentao Yao, Jiawei Dou, Yi Chen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video temporal grounding aims to localize the temporal moment in an untrimmed video that corresponds to a natural-language query. Existing DETR-based methods commonly operate on frozen vision-language features. For highly similar actions, these static features may not retain the object, interaction, and boundary cues required for proposal decoding; thus, even a high-overlap proposal can be suppressed by a semantically similar but poorly localized candidate. We refer to this phenomenon as candidate quality-confidence mismatch. This limitation motivates end-to-end adaptation, yet directly updating encoders changes candidate representations and may destabilize DETR learning. We therefore propose THEMIS, a parameter-efficient end-to-end grounding framework. THEMIS introduces dual-modal evidence adapters alongside frozen backbones to supplement localization cues through anchored residual updates. Query-conditioned FiLM enables the adapted evidence to stably participate in candidate learning, while Query-Aware Boundary-Guided Decision Calibration (QBDC) improves backend ranking-confidence estimation. THEMIS achieves state-of-the-art results on Charades-STA and TACoS, while remaining competitive on QVHighlights.

---


### 89. [Learning to Be Biased: Controlled Bias Specialization for Debiased Image Classification](https://arxiv.org/abs/2612.16263)

**<font color=#1a73e8>作者：</font>** Divyaansh Mertia, Pratik Mazumder  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep neural networks exhibit a strong inductive bias towards simplicity, often latching onto spurious correlations such as background texture or color that act as confounding cues during prediction. This reliance is particularly acute in datasets dominated by bias-aligned samples, where such shortcuts minimize training error efficiently but severely hamper generalization to bias-conflicting instances where the correlations break down. Traditional mitigation strategies typically employ a dual-model framework where a biased model passively identifies difficult samples to guide the training of a debiased classification model. However, this passive approach often fails to fully isolate the bias, as the biased model is not explicitly penalized for learning task-relevant features. In this work, we introduce Bias Enforcement (BEN), a novel training paradigm that actively amplifies the inductive bias of the biased model to enforce a cleaner separation of features. Unlike methods that rely on rigid architectural pruning or expensive contrastive negative mining, BEN employs a Relative Bias Score (RBS) to modify the optimization trajectory of the biased model. This score dynamically upweights samples that are statistically distinguishable via spurious cues but challenging for the target task, compelling the biased model to specialize intensely in spurious patterns. By transforming the biased model into a highly specialized shortcut expert, we effectively immunize the debiased model against confounding features, allowing it to focus exclusively on invariant representations. The proposed approach seamlessly augments existing reweighting frameworks. Empirical evaluations demonstrate that BEN significantly improves the performance of state-of-the-art techniques, highlighting the untapped potential of optimizing the biased branch itself.

---


### 90. [Reference Contamination in Time-Series Anomaly Detection: Lessons from a 28,700-Meter Water Utility Deployment](https://arxiv.org/abs/2612.16283)

**<font color=#1a73e8>作者：</font>** Ebenezer Tarubinga, Young-Shin Kim, Blessing James Siwonde  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many anomaly detectors judge a reading against the same entity's recent history. When a fault persists, that history fills with the fault and the contrast disappears. We measured this reference contamination in a service that ranks household water meters for inspection in Anyang, South Korea. Of the 4,722 meters flagged by our night-flow rules, 82.3% already showed a standing condition. In a controlled experiment, injecting a standing leak into 12.5% of the per-meter forecaster's history drove its area under the receiver operating characteristic curve (AUROC) to 0.274, below chance. At 25% contamination it scored 0.500. A rule that compares persistent night flow among similar meters reached 0.956 AUROC on injected standing conditions. On injected new faults, a supervised classifier outperformed the per-meter forecaster by 0.098 AUROC. On 515 labeled public series, a level score referenced to a clean prefix outperformed a normalized residual in the longest-duration band. We added a persistent night-flow ranking alongside the combined inspection ranking. Only 17 meters appeared in both top-100 lists. In an exploratory comparison with later meter replacements, the night-flow and combined rankings had hazard ratios of 1.79 and 1.68, respectively.

---


### 91. [Shared Vision, Simple Decoding: A Strong Brain-to-Image Baseline](https://arxiv.org/abs/2612.16287)

**<font color=#1a73e8>作者：</font>** Yimeng Zhang, Jian Wang, Bing Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Decoding perceived visual stimuli from non-invasive brain recordings (e.g., EEG and MEG) via image retrieval and reconstruction has progressed rapidly. However, recent methods increasingly rely on complex, task-specific pipelines---incorporating bespoke neural encoders, intricate feature fusion, multimodal auxiliary supervision, and separately trained generative priors. Noting that a single pretrained visual backbone inherently captures hierarchical representations spanning low-level appearance to high-level semantics, we ask a fundamental question: Can the native multi-stage features of a single frozen visual backbone serve as a unified foundation for both neural retrieval and reconstruction? In this paper, we propose a minimalist framework that unifies both tasks around a single frozen visual backbone without requiring separate neural pretraining. Specifically, lightweight temporal readers map brain signals directly into the backbone's four-stage feature spaces. For retrieval, we uniformly aggregate stage-wise cosine similarities and optimize a single symmetric contrastive loss directly over the joint matching scores. For reconstruction, a compact query bridge and a spatial readout translate these features into semantic conditions and spatial latents for a frozen generator, bypassing any diffusion prior. Extensive experiments across standard EEG and MEG benchmarks show that our approach achieves state-of-the-art retrieval and reconstruction performance, establishing a clean, scalable baseline for visual brain decoding.

---


### 92. [ADFR-iSAE Framework for Advanced Persistent Threat (APT) Attack Detection](https://arxiv.org/abs/2612.16289)

**<font color=#1a73e8>作者：</font>** Gervais Hatungimana, Abdun Naser Mahmoodb, Mohammad Jabed Morshed Chowdhuryc  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Advanced Persistent Threat campaigns continue to challenge cybersecurity programs. While researchers develop machine learning models to enhance defense, recent studies have revealed several limitations, including dependence on highfidelity experimental environments [1][2], limited cross-dataset generalizability [1][2]. Overlapping attack behaviours [3]. These limitations can hinder the reliability of NIDS models when deployed in diverse or previously unseen environments, affecting their generalisation and robustness. In this paper, we address these limitations by developing a new framework that relies exclusively on generalizable behavioural features, avoiding being bound to local environments and specific applications and traffic profiles to ensure a quality baseline. The framework integrates a novel Adaptive Flow Reconstruction (ADFR) technique that transforms network packets into bi-directional flows and an Inverse Stacked Autoencoder (iSAE) Deep Learning model. The framework was evaluated in different environments to assess its generalisation capability under cross-environment conditions, achieving macro-average results of 93.89% recall, 99.96% precision, 96.83% F1-score, and 0.0007 FPR in cross-environments. These results demonstrate the robustness of the proposed framework in detecting most malicious traffic while maintaining high precision and a very low false-positive rate. Compared with CICFlowMeter-based models, the ADFR technique alone improves recall by 60.49% and F1-score by 47.24%, demonstrating its potential for network traffic analysis. In addition, demonstrate how tools used in APT stages generate overlapping signals that may affect model robustness with the default class label. So, we developed an APT dataset with additional attack domain-related attributes that categorise flows by similar signals rather than just class labels and APT-stage activities.

---


### 93. [Covariance Weighting and the Low Cross-Run Linkability of Motor EEG Decoder Scores, with Cross-Day Tests](https://arxiv.org/abs/2612.16291)

**<font color=#1a73e8>作者：</font>** Hao Xu, Anmin Gong  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A receiver that sees only the continuous outputs of a motor EEG decoder can still try to tell whether two scored trials came from the same person. We asked why such scores are much harder to link than the band-power features they are computed from, and whether this holds across recording days. In the EEG Motor Movement/Imagery Dataset (109 participants; same-person pairs from different runs), participant-macro pairing AUC was 0.906 for band power and 0.563 for a regularized Fisher score. Under an analysis protocol fixed in advance, discriminants refitted to labels shuffled within each person gave 0.558-0.591 (central 95% of 100 refits), Gaussian directions weighted by the inverse covariance gave 0.557-0.589, and unweighted ones 0.642-0.765 (1,000 each). Four-class scores behaved the same way. Task information thus had no detectable effect of its own, and we attribute the low linkability to the covariance weighting built into the discriminant estimator. The between-person share of variance along each direction, measured in training participants, tracked held-out AUC (per-fold Spearman rho 0.81-0.86). In a post hoc analysis, removing the weighting raised AUC from 0.561 to 0.774 and, once most of it was gone, lowered balanced accuracy from 54.7% to 50.3%. A tangent-space decoder with higher four-class accuracy (36.4% versus 31.5%) also released outputs far less linkable than its inputs (AUC 0.594 versus 0.996). Across two recording days, the AUC difference between band power and the score replicated in 42 OpenBMI participants (0.181; 0.128-0.234) and was attenuated in 92 M3CV participants (0.039; 0.025-0.053). In M3CV, band power linked days weakly (AUC 0.541) but trials within a session strongly (0.808; post hoc). The scalar score kept a small four-candidate selection advantage across days in OpenBMI (28.0%; chance 25%) but not in M3CV (25.4%).

---


### 94. [Your OOD Monitor Has Seen These Patients: Group Overlap Miscalibrates Deployment Monitors in Medical Imaging](https://arxiv.org/abs/2612.16298)

**<font color=#1a73e8>作者：</font>** Duc-Vinh Tran, Quyet-Thang Huynh  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Out-of-distribution (OOD) detectors and conformal monitors for medical AI raise an alarm when a score falls below a threshold, which is set to accept, say, 95% of in-distribution (ID) inputs. On new capsule-endoscopy videos, a Mahalanobis monitor whose threshold should flag 5% of ID frames flags about 37% of them. Its threshold was set on videos the model and score were fitted on. Advice to split by patient usually targets the model. The score leaks as well: a score fitted on training patients ranks them as more typical, even on a frozen foundation model. A fine-tuned backbone adds a second channel, which separates from a placebo on seven of the eight datasets (four development, four additional) where the classifier passes an accuracy gate, five after Bonferroni correction. Across eight development datasets, a Mahalanobis threshold set on seen patients flags 7-37% of ID images from new patients where each contributes many images (except foundation models on brain MRI). On ISIC 2019 the threshold flags too few. Setting the threshold on patients held out of both model and score brings median coverage to 94-96% in all 16 combinations of dataset, backbone and score. On BRACS and Cholec80, two additional datasets, it gives 95% for the models that pass an accuracy gate. A single calibration can fall well short. The 5th percentile over calibration draws is 0.61 for Camelyon17 CNNs and 0.75 for capsule CNNs, and with every video weighted equally capsule coverage is 0.91. The within-patient correlation of alarms predicts this spread to within a factor of about 1.5 when one score serves all splits. Thresholds should be set on patients unseen by both model and score, and their spread across calibration draws and patients should be reported.

---


### 95. [ForceEdit: Scaling Multi-Turn Image Editing to 1,000 Turns](https://arxiv.org/abs/2612.16323)

**<font color=#1a73e8>作者：</font>** Chia-Ming Lee, Ming-Ching Chang, Xin Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-step rectified-flow editors face a sharp stability-plasticity dilemma in multi-turn editing: chaining edits under pixel-space re-encoding compounds reconstruction and guidance drift until scenes collapse, whereas pinning every turn to the source preserves backgrounds only by reverting deletions and stalling global edits. We separate these failures into operator-level error accumulation and a state-level transport conflict, and introduce ForceEdit to address each independently. At the operator level, Debiased Self-Forcing (DSF) subtracts uniform teacher bias over unedited tokens on pixel-space self-rollouts, training a mergeable rank-16 LoRA in <1.5 GPU-hours without paired targets. At the state level, Progressive Anchor Blending (PAB) replaces growing caches with one constant-memory anchor that steers unedited flow trajectories, commits verified local edits via a guarded mask, and resets on global shifts. Across 11 open-weight editors (four families), ForceEdit outperforms filtering, rollout-tuned, KV-cached, and sparse-token baselines at flat cost, scaling preserve-heavy and consecutive active editing to 1,000 turns, composing orthogonally with sparse acceleration, and transferring zero-shot to 3D video editing (Wan2.2-5B, LTX-2.5 22B) through 100 active turns.

---


### 96. [SAR-2DGS: Resolution-Decoupled 2D Gaussian Surfel Splatting for Explicit 3D Surface Reconstruction from Multi-View SAR Images](https://arxiv.org/abs/2612.16324)

**<font color=#1a73e8>作者：</font>** Hanhong Xu, Yuqing Lin, Xiaolan Qiu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Synthetic aperture radar (SAR) provides reliable all-day, all-weather Earth observations, and reconstructing 3D target shapes from 2D SAR images is important for target interpretation. Beyond traditional coherent techniques such as SAR tomography (TomoSAR), pioneering differentiable rendering methods, including DSR and SAR-GS, have opened an effective path for multi-view SAR target reconstruction. Even so, fixed mesh connectivity restricts DSR on slender structures, whereas volumetric 3D Gaussians in SAR-GS yield discrete scatterer point clouds rather than explicit surface meshes. Because high-frequency radar echoes from target exteriors arise primarily from locally planar facets under parallel radar-ray illumination, we propose SAR-2DGS for explicit 3D surface reconstruction from multi-view SAR images. Specifically, we couple oriented planar 2D Gaussian surfels with exact radar-ray intersection and the mapping and projection algorithm (MPA) to model foreshortening, layover, and shadow occlusion, and apply orthographic depth fusion to extract closed triangle meshes. In addition, we introduce an analytic pixel-integrated Gaussian kernel to define spatial resolution independently of surfel size, matching the physical resolution mechanism of real SAR systems. Forward simulations on canonical cuboids and complex targets across resolutions verify the imaging accuracy of our renderer. On five simulated vehicle targets, SAR-2DGS reconstructs cleaner 3D meshes than both baselines, reducing average Chamfer distance by 70.3% over DSR and 30.2% over SAR-GS (to 5.80 cm) and reaching a surface F1-score of 94.79%, while running 4.3 times faster than SAR-GS. On measured MSTAR T-72 data supervised by segmented target and shadow maps, our method recovers clearer 3D target structures, including a more distinct circular turret and protruding gun barrel, than Extended-DSR and SAR-GS.

---


### 97. [HarnessWeaver: Continual Self-Improvement through Task-Conditioned Harness Composition and Model Routing](https://arxiv.org/abs/2612.16328)

**<font color=#1a73e8>作者：</font>** Xiaoqian Zhang, Jiacheng Yao, Pujun Zheng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Continual self-improvement requires agents to use accumulated experience on subsequent tasks, yet failures may arise from limited executor capability or from inadequate planning, tool use, and execution control in the harness. We introduce HarnessWeaver, a two-timescale framework for continual self-improvement through task-conditioned model routing and harness composition without training model parameters. At task time, the Weaver uses accumulated evidence to select an executor and compatible components from a typed Living Pool. Between rounds, it proposes model, harness, or joint revisions according to failure mechanisms and uses execution-based validation to admit persistent updates. On ALFWorld and Omni-MATH, pre-adaptation references distinguish first-encounter transfer to new batches from within-batch evolution on repeated tasks. HarnessWeaver raises the equal-weight macro-average first-encounter success from 31.5% for the pre-adaptation reference to 56.8% (+25.3 points), outperforming ACE with the default 9B executor (39.1%) by 17.7 points. In protocol-matched single-surface controls across both benchmarks, Full outperforms both Harness-only and Model-only on first-encounter and final-round success (58.6%/81.4% on ALFWorld and 55.0%/65.0% on Omni-MATH), while also reducing total online tokens on Omni-MATH by 65.5% and 21.9%, respectively. These results show that reusable model--harness assemblies can serve as units of adaptation that connect accumulated experience, selective revision, and subsequent execution into a continual self-improvement process.

---


### 98. [Perturbing the Path: Hard-Clock Flow Matching as a Limited-Data Regularizer](https://arxiv.org/abs/2612.16330)

**<font color=#1a73e8>作者：</font>** Hyun-Tae Choi, Kensuke Nakamura, Xiahai Zhuang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In flow matching (FM) with a shared linear interpolation schedule across spatial locations, the source latent, current state, and time uniquely determine the target velocity. When training data are scarce, this relationship may encourage the model to memorize individual training examples. Common limited-data remedies modify the data pipeline, model architecture, or optimization, but do not directly address this path-induced shortcut. We instead perturb the training path with an endpoint-preserving hard clock: each spatial position starts transport at a random hidden time, leaving the target uncertain even when the source is recognized. The method preserves the endpoints, per-location interpolation directions, squared-error loss form, architecture, and sampler. For the hard-clock path, minimizing the expected squared-error FM loss yields a velocity field that satisfies the weak continuity equation for the prescribed intermediate distributions. For the same pair of endpoints, different clock draws produce different training states and velocity targets. We hypothesize that this variation helps limit overfitting to individual examples when data are scarce, but that its benefit may shrink or reverse as the dataset grows. Across all six limited-data settings, hard-clock FM achieves lower FID and higher recall than base FM. These results show that our hard clock can improve sample quality and broaden coverage of the target distribution when training data are scarce.

---


### 99. [AIpocalypse Now? Software Adoption When AI Accelerates Vulnerability Discovery](https://arxiv.org/abs/2612.16331)

**<font color=#1a73e8>作者：</font>** Sam Flanders  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In 2026, vulnerability disclosures multiplied as AI-assisted search spread, while AI coding promised software nearly free for anyone to build; we find neither apocalypse nor paradise. In our model attackers and defenders share one discovery capability, early users' incidents produce the repairs that protect later users, and we compare environments differing only in that capability. Software in use stays safe if repair keeps pace. When fixes ship as fast as flaws are found, more capable attackers compress incidents into a component's early life and lifetime losses grow only logarithmically in capability; when rollout or fix capacity does not scale, losses grow in proportion to capability. For new components the wave arrives before any repairs exist. Above a launch cutoff nobody adopts without a sponsor, and the attack surface that can launch bottom-up shrinks in proportion to capability. A sponsor's audit bill has a finite ceiling, but many worthwhile components never launch, because hardening costs too much for small audiences or because nobody captures enough value to pay. The second reason weighs more when attacks need a target pool, a condition we derive from attackers' costs of using what they find. We calibrate from vulnerability-lifetime data and state eight predictions.

---


### 100. [When Can Pseudo Anomalies Replace Real Ones? The AnomSwap Benchmark for Visual Anomaly Detection and Localization](https://arxiv.org/abs/2612.16332)

**<font color=#1a73e8>作者：</font>** Baizhi Wang, Rui Yan, Shaohua Kevin Zhou  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real defects and lesions are costly to collect, and the value of using them to train a detector depends on the task it must perform. AnomSwap tests when pseudo anomalies can replace real anomalous examples at a fixed budget, using the same real images to evaluate every condition. Across industrial inspection, CT and endoscopy, many few-shot and multi-sample comparisons show no significant difference in either image-level detection or pixel-level localization. On some datasets, however, replacing real anomalies significantly reduces localization accuracy even when image-level detection shows no significant change. To examine why models respond differently, we also vary the examples used to train a localization head while holding its normal features fixed, and independently vary the references supplied to frozen detectors. With the normal features fixed, real anomalous examples can still improve localization over training with pseudo anomalies. In the frozen detectors tested, real test-image rankings are more sensitive to a change of normal reference than to a change of anomalous reference.

---


> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-262](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
