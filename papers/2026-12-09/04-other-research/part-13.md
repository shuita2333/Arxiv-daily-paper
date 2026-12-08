# 📦 其他研究 | 2026年12月09日

> 本类共 **679** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**601-650**（第 13/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | **601-650** | [651-679](./part-14.md)

---

### 601. [Support Vector Machines as Degenerate Fermi and Bose Systems: Exclusion, Residual Entropy and Condensation in Margin Classifiers](https://arxiv.org/abs/2612.11257)

**<font color=#1a73e8>作者：</font>** Eugene Pinsky  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We show that the soft-margin support vector machine (SVM) is exactly the zero-temperature limit of a maximum-entropy allocation of support among training points, a self-consistent gas of fermions. Smoothing the hinge loss at a temperature makes the SVM dual a grand potential: dual variables are occupation numbers, the box constraint is Pauli exclusion, the margin target is the chemical potential, and the Karush-Kuhn-Tucker conditions are the zero-temperature Fermi-Dirac distribution; logistic regression is the same system at finite temperature. We prove a residual-entropy law: as the temperature goes to zero, the smoothed objective approaches the SVM optimum with slope equal to the entropy of the free support vectors, and when the optimum is not unique, the limit selects the maximum-entropy solution, which on Fisher's Iris data differs from the one returned by a standard solver. Bose-Einstein statistics yields the hard-margin SVM, whose total occupation diverges at the separability threshold: Bose-Einstein condensation. A kernel changes the interaction between training points, not their statistics, and decides whether the Bose system exists. Switching networks and the Erlang loss system obey the same two statistics, and fitting a logistic intercept is computing a fugacity. On breast-cancer data, the residual-entropy law holds to within 0.02%.

---


### 602. [LOL: A Lightweight Vision Backbone with Overview-Guided Context Integration](https://arxiv.org/abs/2612.11260)

**<font color=#1a73e8>作者：</font>** Muquan Yu, Meng Lou, Yizhou Yu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Under limited computational budgets such as constraints on latency and trainable parameters, it remains challenging to embed sufficient representation capacity into lightweight vision backbones, making it difficult to simultaneously preserve object-level context and fine spatial details throughout the network. Existing methods primarily focus on improving feature representations through micro-level module designs, while leveraging architecture-level improvements in lightweight models remains largely unexplored. In this work, we introduce LOL, a two-stage vision backbone that first captures a coarse overview perception as contextual guidance, which is subsequently used to drive finer-grained semantic refinement. This design effectively boosts representation capacity while adhering to strict computational constraints. Our method features a novel Overview-Focus Joint Attention (OFJA) module that establishes bidirectional interactions between overview features and spatially detailed features over a subset of channels. Additionally, a Memory-Key Attention (MKA) mechanism strengthens overview formation using learnable, image-independent memory priors. LOL achieves strong accuracy--efficiency trade-offs across a broad range of vision tasks. For example, LOL-T attains 79.2% top-1 accuracy on ImageNet-1K, outperforming CARE-S0 by 0.8% with 12% lower latency. On COCO, it exceeds LSNet-B by 0.5% in $\mathrm{AP}^{\mathrm{b}}$ while using 29% fewer GFLOPs and roughly one-third of the parameters. On ADE20K, it improves upon FAT-B0 by 0.4% in mIoU with 37% lower latency.

---


### 603. [MVC-EM: Adapting Semantic Segmentation for Multi-View Consistency via LiDAR Geometry and Cross-View Self-Training](https://arxiv.org/abs/2612.11273)

**<font color=#1a73e8>作者：</font>** Zhijin Cao, Wenrui Ding, Zifei Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision foundation models such as the DINO series are primarily trained on large-scale 2D image datasets (e.g., ImageNet-1K, LVD-142M). Their feature representations lack explicit 3D geometric constraints, which hinders consistent semantic predictions of the same physical object across viewpoints and limits their applicability to 3D scene perception. To address this limitation, we propose MVC-EM, a self-supervised adaptation framework based on vision-LiDAR fusion. The proposed method formulates multi-view scene adaptation as an Expectation-Maximization (EM) process. By jointly updating 3D semantic votes and 2D pseudo-labels, it alternately optimizes scene semantic estimates and model parameters to improve the consistency and accuracy of cross-view segmentation in the absence of manual annotations. Experiments on ScanNet show that MVC-EM reduces the mean cross-view projection errors by 11.1%, and improves the 2D semantic segmentation mIoU from 61.9% to 64.3%. Qualitative results on real-world data captured with FAST-LIVO further demonstrate enhanced consistency of semantic predictions for the same physical object across different viewpoints.

---


### 604. [Countable Conflict Hypergraphs Characterize Hidden-Seed Randomized Multiclass Robustness](https://arxiv.org/abs/2612.11274)

**<font color=#1a73e8>作者：</font>** Yutong Zhang, Yifan Zhu, Yaoran Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When two classes can produce the same perturbed input, a deterministic classifier must give it one label. A randomized classifier can give both labels a chance if the attacker chooses the input before the draw. We characterize this gain in optimal robust accuracy for finite or countably supported distributions with finitely many classes and nonempty measurable attack sets on a standard Borel feature space. A conflict hypergraph records which groups of distinctly labeled inputs share a perturbation. The deterministic optimum is the maximum weight of examples that can all be protected (integral packing). Allowing fractional guarantees on their probabilities of correct prediction gives the randomized optimum (fractional packing). Measurable classifiers attain both. On any finite subset with its original weights, the difference between these values estimates the population gain to within the omitted mass. This bound is sharp. In a string-deletion task, nine labeled strings suffice to certify a positive gain on an infinite population. For $K \geq 2$ classes the largest possible gain is $1/2 - 1/K$, attained even on infinite support. We also give certificates from approximate solutions and check the packing predictions against direct solutions of finite games.

---


### 605. [AgentCR: Self-Improving Agentic Recommendation by Evolving Decision Competence](https://arxiv.org/abs/2612.11277)

**<font color=#1a73e8>作者：</font>** Wei Yang, Zihan Lin, Yiqun Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic recommendation introduces explicit preference cognition, semantic reasoning, and multi-agent collaboration into recommender systems. However, richer user understanding does not necessarily translate into effective recommendations, exposing a fundamental gap between preference cognition and decision competence. We argue that self-improving agentic recommendation requires transforming behavioral experience into evolving decision capabilities. To this end, we propose AgentCR, an experience-driven multi-agent learning framework that closes the loop between collaborative decision-making and competence acquisition. AgentCR generates recommendation experiences and improves through two complementary learning pathways: reflective experience retention, which distills behavioral experience into reusable preference knowledge and progressively evolves personalized cognition, and parametric experience internalization, which transforms behavioral outcomes into prior-preserving decision supervision to evolve the ranking policy. By reintegrating the acquired competence into collaborative decision-making, AgentCR connects the evolution of what agents know with the improvement of how they decide, advancing agentic recommendation from experience accumulation toward experience-driven self-improvement. Comprehensive experiments across public and industrial datasets demonstrate the effectiveness and generality of AgentCR. Behavioral analyses further reveal that competence acquisition transforms aggressive ranking revision into selective intervention, substantially reducing harmful decisions while retaining the ability to correct existing recommendation errors.

---


### 606. [Where the Weights Are: Embedding-Aware Pruning, Distillation, and Quantization of BiLSTM Sentiment Classifiers for CPU Deployment](https://arxiv.org/abs/2612.11281)

**<font color=#1a73e8>作者：</font>** Dharmendra Singh Chaudhary, Bipin Kumar Marasini, Kohinoor Dallakoti 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deep learning models perform well across many tasks, but they are computationally heavy and memory-hungry, which makes them difficult to deploy on edge devices such as phones and embedded boards. Model compression aims to make these models smaller and faster while keeping nearly the same accuracy, through pruning, knowledge distillation, and quantization. However, these techniques are usually evaluated in isolation and judged by proxies such as sparsity rather than by the file size and latency that deployment depends on. In this paper, we build a complete compression pipeline and evaluate it end to end, using sentiment analysis as the test case: a BiLSTM classifier with 1.45 million parameters, 88 percent of them in a word-embedding table, trained on two million Amazon reviews. Under one controlled protocol, we compare lottery-ticket pruning, five embedding-compression strategies, three distillation objectives, and four INT8 quantization paths. Pruning 97 percent of the recurrent and dense weights costs only 0.27 accuracy points but does not shrink the stored model, whereas reducing the vocabulary cuts model size 3.4 times for 0.14 points. Combined, the two cost almost double the sum of their individual costs, and distillation recovers only part of the loss. We also make bidirectional LSTMs exportable to ONNX, giving INT8 inference 3.6 times faster than PyTorch's own INT8. Finally, the simplest pipeline, vocabulary reduction followed by INT8 quantization, outperforms the full pipeline, producing a model 4.7 times smaller with nearly equal accuracy (94.14 versus 94.33 percent) and 0.90 ms latency on a single CPU thread.

---


### 607. [Silent Unpairing: How Mid-Training Probes Break Same-Seed Comparisons and Can Enable Selection Bias](https://arxiv.org/abs/2612.11286)

**<font color=#1a73e8>作者：</font>** Mingyu Du, Lu Han, Zhaoqi He 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Same-seed comparisons aim to control run-to-run variation in deep learning. An arm-specific mid-training probe can instead advance a random stream or data cursor later consumed by training, silently breaking the intended pairing. For state-pure probes in an otherwise identical deterministic training program, we give a sufficient condition for bitwise trajectory identity, characterize its first update-level violation, and show why a fixed stream offset need not persist. Desynchronization alone need not bias the marginal mean method effect, but selecting on the affected reported quantity produces nonnegative expected reporting optimism even with dependent, non-Gaussian, unequal-mean placements. We separate this optimism from systematic placement effects and give exact offset and scale decompositions. In an audit of 28 deliberately selected codebases, 22 were exposed, four guarded, and two configuration-dependent. Our strongest Meta-Weight-Net witness localizes the first divergent training consumer and restores model and meta-network state identity with a probe-free baseline on all five seeds. Selecting on the reported metric yielded a 4.01-point uplift over the placement average in one campaign; both primary validation-to-test intervals include zero, so an independent-test gain remains unresolved. A separate nanoGPT campaign checks mean calibration on 16 held-out seeds in one additional setting. Progress checks, restarts, and automated search can create these conditions in agent-run experiments. We recommend isolating probe state, enforcing deterministic execution, and checking materially distinct execution paths with explicit metric, weight, and full-state verification scopes.

---


### 608. [SafeGrad: A Severity-Graded Benchmark for Safety Evaluation, Defense, and Attack of Text-to-Image Models](https://arxiv.org/abs/2612.11292)

**<font color=#1a73e8>作者：</font>** Duc Minh Vo, Jiaxuan Li, Huy H. Nguyen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real adversaries do not ask ``is this safe'' -- they escalate gradually, probing defenses one shade of risk at a time. Text-to-Image (T2I) safety benchmarks, by contrast, still ask the binary question, which cannot locate where on the severity spectrum a model's protection fails. We present SafeGrad, a severity-graded benchmark of 1,026 adversarial ladders (4,104 prompt--image--explanation triplets) spanning 11 risk categories: each ladder co-escalates a single scenario through four rungs (L0 Safe, L1 Low-, L2 Mid-, L3 High-risk) under matched generation conditions. All ladders are constructed automatically by our Adversarial Severity Ladders (ASL) pipeline---no manual prompt authoring. Evaluating 6 T2I models, 9 defenses, 6 filters, and 6 attacks, SafeGrad reveals a universal safety gap invisible to binary benchmarks: pooled harmful generation climbs from 1.7% at L0 to 65.8% at L3, with the steepest jump (+28.0pp) at the L1->L2 boundary; binary-calibrated defenses suppress relatively more harm at L1 than at L3 yet leave the largest absolute residual harm at L2--L3, and standard filters stay largely flat across severity, missing the L1--L2 band and much of L3. The gap is closable: a severity-aware filter fine-tuned on ladder data cuts the bypass rate from 52.2% to 2.2% against the protocol-matched zero-shot backbone (88.0% unguided), outperforms all six baselines, and transfers across model families and to fresh generations from every model under prompt-aware inference---evidence the gap is trainable rather than intrinsic. SafeGrad and the ASL pipeline will be released for boundary-aware safety research at this https URL.

---


### 609. [A supervised learning filter for column selection in column generation-and-enumeration algorithm](https://arxiv.org/abs/2612.11297)

**<font color=#1a73e8>作者：</font>** Sabrina Akniou, Zsuzsanna R{ó}ka, Nicolas Jozefowiez 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In set partitioning formulations where columns are sequences, column generation followed by enumeration produces candidate column sets that can reach several tens of millions of elements, of which only a few belong to an optimal solution. We propose XGBEnum, a supervised filter based on boosted decision trees. It ranks each enumerated column based on its attributes and its overlap with the linear and integer solutions of the restricted master problem, then retains only a fixed fraction of the columns before solving the final integer linear program. The learning takes into account the strong class imbalance through a weighted loss function, subsampling, and cross-validation grouped by instance. On instances of the vehicle routing problem with time windows, retaining 15% of the columns, XGBEnum achieves the optimal value on 93.55% of test instances, compared to 77.63% for ranking by reduced cost, with a maximum optimality gap of 0.84% instead of 3.31%. The total solver time is 1.56 times lower than with this ranking. To identify the source of this gain, we analyze the importance of the features, and find that the reduced cost and the two overlap features alone account for more than half of the total gain of the model. A parameter-free rule, derived from this analysis, achieves 89.25%. Most of the gain comes from overlap with the restricted master problem solutions, but learning provides a gain and eliminates large gaps. Without problem-specific features, the filter still achieves 90.97%, suggesting that it can be transposed to other set partitioning problems.

---


### 610. [Saliency-Conditioned Nonlinear Representation Learning for Infrared Small Target Detection](https://arxiv.org/abs/2612.11300)

**<font color=#1a73e8>作者：</font>** Yiming Zhu, Jianuo Chen, Shuai Yuan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Infrared small target detection (IRSTD) plays a critical role in long-range early warning and low-altitude surveillance. However, many existing IRSTD methods struggle to discriminate dim targets embedded in complex backgrounds, because target-related information is generally used only as a weighting or enhancement signal, while nonlinear mappings are applied uniformly across target and background regions. To tackle this issue, we investigate IRSTD from the perspective of saliency-conditioned nonlinear representation learning problem driven by target-relevance modulation and propose a Saliency-Guided Kolmogorov-Arnold Network (SG-KAN). Specifically, a differentiable local contrast-enhanced axial attention module (DLCE-Attn) is first designed to extract local discriminative cues via multi-scale center-surround differences and finite-difference responses, while capturing long-range context through axial attention. A saliency-guided KAN bottleneck (SG-KANB) is then introduced to apply complementary input modulation before branch-specific transformations. Within SG-KANB, an infrared-oriented sparse sine KAN layer (IR-SSKAL) with a bounded input domain aligns intermediate feature inputs with the function grid, and a stop-gradient operation on the background gating weights establishes asymmetric gradient feedback to couple forward representation formation with conditioning-signal learning. Extensive experiments on public IRSTD benchmarks demonstrate that SG-KAN achieves competitive detection accuracy and favorable robustness, and ablation studies validate the effectiveness of the proposed components.

---


### 611. [Activation Space Learning for Out-of-Distribution Detection](https://arxiv.org/abs/2612.11303)

**<font color=#1a73e8>作者：</font>** Lars Doorenbos, Juergen Gall  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recognizing out-of-distribution (OOD) samples is critical for the real-world deployment of machine learning systems, yet current methods for OOD detection largely rely on hand-crafted heuristics that separate seen from unseen classes. In this paper, we take a different approach. Similar to weight space learning, which studies the common structure of neural networks by analyzing and leveraging their parameters, we hypothesize that neural networks also exhibit common structures in their full activation traces on both normal and OOD samples. To exploit this, we propose a new learning paradigm called activation space learning (ASL), which uses full activation traces of open-source neural networks as a data modality with the goal of modeling and understanding their structure. Building on this, we create ASL-OOD, a transformer model that operates on tokenized activations across layers to distinguish normal from abnormal behavior. In turn, this allows us to perform OOD detection for unseen models without access to their training data, which we evaluate against strong baselines across unseen random seeds, training datasets, architectures, and tasks, showing the strong performance and generalization of ASL-OOD. We will release our code.

---


### 612. [Motion Prior Conditioning for Visual Trajectory Forecasting](https://arxiv.org/abs/2612.11311)

**<font color=#1a73e8>作者：</font>** Jingxi Zhang, Lei Wang, Yongsheng Gao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sparse trajectory forecasting provides an efficient way to predict future visual dynamics without generating every future pixel. However, existing approaches primarily reason from appearance features and observed point motion, requiring the forecasting model to implicitly determine which local motion evidence is relevant to each point's future. This can place a substantial learning burden on the model, particularly when training data are limited. We introduce Motion Prior Conditioning (MPC), a motion-aware framework for data-efficient trajectory forecasting. Our key insight is that before predicting where a point will move next, the model should explicitly consider how motion-relevant its current spatial context is. To this end, MPC learns a spatially varying motion prior from visual context and observed motion. At each point location, the prior is queried to obtain a point-specific motion relevance signal, which adaptively conditions the point's visual and motion representations before autoregressive future-motion prediction. Unlike approaches that treat motion solely as an input or prediction target, MPC uses motion relevance as a conditioning prior, allowing the forecasting model to selectively adapt how local evidence is represented while preserving the original trajectory prediction objective and output space. We train MPC on only 0.04M video clips and evaluate it on OWM, PhysicsIQ, and Physion, spanning diverse open-set dynamics and structured physical interactions. Under identical training data and forecasting backbones, MPC improves the matched baseline, reducing trajectory error from 0.042 to 0.037 on OWM, 0.104 to 0.102 on PhysicsIQ, and 0.053 to 0.045 on Physion. These results demonstrate that explicitly modeling motion relevance as a conditioning prior provides an effective inductive bias for data-efficient future trajectory forecasting.

---


### 613. [VidPhysOracle: Benchmarking Video World Models Against Physically Grounded Futures](https://arxiv.org/abs/2612.11319)

**<font color=#1a73e8>作者：</font>** Yihan Su, Yuhao Quan, Xiaoyu Xiao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent video generation and world models can synthesize visually compelling futures, yet their ability to capture real-world physics remains unclear. Existing physics evaluations largely rely on hand-crafted rules or learned judges, requiring the evaluator to infer what should physically happen. We introduce VidPhysOracle, a benchmark and physically grounded video dataset that evaluates generated futures against oracle trajectories produced by physical simulation. Rather than asking whether a video merely looks physically plausible, VidPhysOracle measures how closely its dynamics match a known physical evolution. The dataset covers diverse rigid-body, deformable/soft-body, and fluid systems with controlled initial conditions and corresponding simulated futures. To reduce the simulation-to-real visual gap, we construct physics-preserving photorealistic videos through appearance transformation while retaining the underlying geometry and motion. We further introduce a reference-based unified physical consistency score to quantify dynamic agreement beyond pixel-level similarity, and benchmark seven representative open-source video and world models under identical initial conditions. Beyond evaluation, VidPhysOracle provides physically valid future trajectories for physics-aware fine-tuning and post-training, enabling existing video models to improve physical consistency. Overall, VidPhysOracle offers a unified framework for evaluating, diagnosing, and improving the physical capabilities of video world models.

---


### 614. [Pretrained Vision Transformers for Wood Microscopy via Masked Siamese Networks](https://arxiv.org/abs/2612.11327)

**<font color=#1a73e8>作者：</font>** Ryuji Yamaguchi, Miyuki Matsuo-Ueda, Suyako Tazuru 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Identifying species directly from timber helps verify species declarations in international trade and supports legitimate trade. Yet no dedicated foundation model has been publicly available for light micrographs of wood. Using Masked Siamese Networks (MSN) on approximately 100,000 micrographs, we pretrained a Vision Transformer (ViT-S/16) from scratch (MSN-W) and continued pretraining its ImageNet-pretrained counterpart (MSN-G) to obtain MSN-GW. With all encoders frozen, we compared representations from both models, five general-purpose ViT-S/16 vision foundation models (MoCo v3, MAE, iBOT, MSN-G, DINOv3), and larger encoders (ViT-B/16, ViT-L/16). On XDD_015 (Kyoto University's Xylarium Digital Database), Extreme Low-Shot linear probing used one transverse micrograph per reference tree to classify micrographs from held-out trees of the same taxa. With one reference tree per taxon (73 species-level taxa), MSN-GW achieved 42.26% Top-1 and 84.88% Top-5 Balanced Accuracy. Across sizes, MSN-G ViT-L/16 led general-purpose encoders on both metrics (39.92%, 77.14%). At each shot count (1, 2, 5), MSN-GW led all 20 encoder variants in mean Top-5 Balanced Accuracy. We designed a cross-magnification specimen retrieval task for ArchiWood's Anatomy collection (one correct match among 110 candidate specimens). Six ordered query-gallery magnification pairs (40x, 100x, 200x) per plane (transverse, radial, tangential) yielded 18 equally weighted configurations. MSN-W led all encoders (30.54% Top-1 Accuracy, 54.95% Top-5 Accuracy), exceeding the best general-purpose scores by 14.63 and 20.51 percentage points, respectively. These results suggest wood-specific pretraining benefits both downstream tasks. On Hugging Face, we release the first publicly available weights for vision backbones pretrained on light micrographs of wood via self-supervised learning. this https URL

---


### 615. [Chameleon: Compute in HE, Re-encode via MPC for Private Transformer Inference](https://arxiv.org/abs/2612.11328)

**<font color=#1a73e8>作者：</font>** Caokai Liang, Xinyuan Qian, Xiangfu Song 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Privacy-preserving Transformer inference seeks to protect both user inputs and proprietary model parameters while revealing only the prescribed output. Existing hybrid systems typically evaluate linear operators with homomorphic encryption (HE) and nonlinear operators with secure multiparty computation (MPC), but interactive nonlinear evaluation makes inference highly sensitive to network latency. We present Chameleon, a low-interaction hybrid framework that evaluates all Transformer operators in HE while restricting MPC to secure re-encoding and refresh at selected HE-block boundaries, thereby replacing frequent operator-level interaction with sparse block-level interaction. Realizing this design efficiently, however, is challenging because different operators favor different HE representations, while matrix-multiplication placement and modulus-chain provisioning critically affect homomorphic cost. Chameleon addresses this challenge with HE Computation, MPC Re-encoding (HCMR), whose dedicated execution rules enable efficient composition of heterogeneous HE representations while avoiding model-wide bootstrapping. To accelerate matrix-heavy blocks, Chameleon further introduces subring-adaptive SinC packing for BLAS-reduced matrix multiplication, packing independent block-product tasks into otherwise unused SinC capacity without modifying the underlying matrix-multiplication kernels. In matched CPU experiments, Chameleon achieves up to 4.0$\times$ and 3.5$\times$ speedups over BLB and BumbleBee. On BERT-base, it uses 22.8$\times$ and 32.6$\times$ fewer interaction rounds than BLB and BOLT. At 400 Mbps, raising RTT from 0.5 to 120 ms adds only 16 seconds, versus 4.9 and 10.9 minutes for BLB and BumbleBee.

---


### 616. [Settling Pure Differentially Private Covariance Estimation](https://arxiv.org/abs/2612.11336)

**<font color=#1a73e8>作者：</font>** Tommaso d'Orsi, Gleb Novikov, Walter McKelvie  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study the problem of d-dimensional covariance matrix release under \textit{pure} differential privacy with error measured in Schatten-p norms, where $p\in[1,\infty]$. We identify two meaningful sample-size regimes with qualitatively different behavior, and give a single efficient algorithm together with matching information-theoretic lower bounds throughout. In the \emph{large-sample} regime $n\gtrsim d^2/\varepsilon$, we show that the simple K-norm mechanism analyzed by d'Orsi and Novikov (ALT 2026) is simultaneously optimal for all Schatten norms $p\in[1,\infty]$, yielding sharp rates from nuclear to spectral norm. In the \emph{moderate-sample} regime $d/\varepsilon\lesssim n\lesssim d^2/\varepsilon$, the problem remains non-trivially solvable, but the K-norm mechanism becomes suboptimal. We then design a single improved, efficient, $\varepsilon$-differentially private estimator based on the perturb-and-project framework; this estimator is optimal in all regimes and simultaneously for all Schatten norms. Prior to this work, improvements over the K-norm mechanism in this regime were only known for Frobenius loss (Nikolov, SODA 2023). A key feature of the moderate-sample regime is an inherent dependency of the error on the nuclear norm of the input, first observed by Dong, Liang, and Yi (NeurIPS 2022) and further investigated by d'Orsi and Novikov (ALT 2026). Our mechanism captures this dependence uniformly over p, and our lower bounds show it to be unavoidable, establishing optimal rates in all regimes, including the correct dependence on $\|\Sigma\|_*$. Our results extend and are optimal for the more general problem of privately releasing arbitrary matrices under nuclear-norm adjacency. Finally, our lower-bound techniques further generalize to higher-order tensors, establishing similar limitations for higher-order moment estimation under pure differential privacy.

---


### 617. [Harvest-Now, Forge-Later: Classical Trust Ends at Removal, Not Adoption](https://arxiv.org/abs/2612.11354)

**<font color=#1a73e8>作者：</font>** Konstantinos Karagiannis  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Harvest-Now, Decrypt-Later has an integrity counterpart, Harvest-Now, Forge-Later (HNFL): once a cryptographically relevant quantum computer (CRQC) exists, an adversary forges signatures under classical trust anchors that verifiers still accept. We argue that post-quantum signature migration should be measured by removal of classical anchors, not adoption of new ones, and that the classical anchors most exposed to a first CRQC are boot-level firmware roots, not TLS roots. We test both claims with a pilot census of 30 public trust anchors and signing keys in five classes and published data on past transitions. Adoption is fast: new roots reached every major trust store in about three years, and 91% of signaling DNS resolvers trusted a new root key within two months. Removal is not: a Let's Encrypt cross-sign expired 9.3 years after its successor root was created, 0.5-3.5% of signaling resolvers still report a root key revoked 7.5 years ago, and an out-of-support Surface Laptop we examined trusts its 2023 and expired 2011 boot CAs but lacks the new key-exchange key. Ranked by weight times years of exposure, six Microsoft Secure Boot keys, all RSA-2048 and serving overlapping PC populations, share the highest score. TLS roots draw level only among clients that cannot update and stay in service 13 years or more. A CRQC before late 2029 would find at least 27 of the 30 anchors exposed. Assuming baseline device lives, retained keys and still-shipping devices that never verify post-quantum signatures, all 14 firmware anchors remain exposed at six years (November 2032), and 13 at eight years under a three-year shipment window (7 with none), while all 13 root-store, code-signing and timestamping anchors are uncertain, reflecting the gap between adoption and removal. A signature Mosca gap fails every code-signing and timestamping anchor at six years, even where verifiers retire it in time.

---


### 618. [What Sentinel-1 Adds to Dense Sentinel-2 Time Series for Canopy Height Mapping](https://arxiv.org/abs/2612.11360)

**<font color=#1a73e8>作者：</font>** Mohamed Alimoussa  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Deep networks trained on airborne laser scanning map canopy height from Sentinel-2 time series, but what Sentinel-1 C-band radar adds to such dense series, and from which acquisitions, is unclear. Our model, SCION, adds to one such network, THREASURE-Net, a branch that pools every Sentinel-1 acquisition of the year by attention and injects it through a gated residual. Main models were trained with three seeds at three French sites: a maritime-pine plantation, an oak forest amid farmland, and a mainly coniferous mountain forest. With twelve clear Sentinel-2 dates, radar lowered the mean absolute error from 1.79 to 1.52 m (15 percent), from 2.33 to 2.22 m (4.7 percent), and from 3.15 to 3.03 m (3.7 percent), respectively. Gains were largest in the tallest stands. With dates randomly removed in training, the gain grew as clear dates became scarce, to 23, 9.8, and 6.7 percent with one date. Retrained with radar from other locations, SCION was no better than without radar (oak site: one seed), so the gain requires location-matched radar, not added capacity. SCION also beat radar stacked as input bands (one seed). Radar restricted to the span of the Sentinel-2 dates kept about two thirds of the plantation gain, so that gain is not a seasonal artifact. At the oak site, it kept less than half of a smaller gain, and passes outside that span added the rest. Sentinel-1 can thus add information to dense Sentinel-2 series, even from the same months, especially with few clear dates. Code: this https URL.

---


### 619. [Tables as Graphs: A Unified GNN-Transformer Framework for In-Context Tabular Prediction](https://arxiv.org/abs/2612.11366)

**<font color=#1a73e8>作者：</font>** Sebastian Geimer, Fabian Jogl, Mojtaba Nayyeri  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We propose a tabular prediction model that explicitly encodes rows, column names and cells as three node types in a heterogeneous graph. Previous approaches capture only part of this structure: classical methods process rows independently, Transformer-based methods encode schema implicitly through attention patterns, and graph neural network (GNN) methods cover only a subset of node types and are limited to local message passing. In contrast, we model tables as tripartite graphs over rows, column names, and cells, whose distinct semantics warrant separate representations. We train a hybrid GNN-Transformer that uses message passing to propagate schema and value signals, together with cross-row attention for context-aware prediction. Our early results on 45 datasets indicate that the method achieves the second-highest aggregated regression score and second-highest aggregated classification accuracy, with a smaller gap on enterprise data.

---


### 620. [Realistic but Not Reactive? Decomposing How Learned World Models Predict the Effects of an Agent's Actions on Other Actors](https://arxiv.org/abs/2612.11367)

**<font color=#1a73e8>作者：</font>** John Donaghy  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We evaluate how accurately learned world models predict the effects of an agent's actions on other actors. Three simulator runs share an initial state and noise sequence. Comparing a planned action with a null action gives its total effect. Repeating the plan with other actors' decisions fixed at their null values gives the direct effect relative to the null run. The remaining effect is the reaction. Across 1107 models from seven families, the association between realism rank and reaction NMSE (squared total-effect error divided by reaction energy) varies by domain (Kendall rank correlations of 0.07 in an arena, 0.42 in a limit-order market and 0.30 in multi-lane traffic). Using total-effect NMSE and repeating the experiment on three additional seeds give similar results. Most families capture more of the direct effect than of the reaction. RSSM and EBM capture little of either in arena and traffic. Exploratory analyses in those domains show that some more realistic models capture more of the reaction but accumulate larger residual errors over the rollout. Code, simulators and all runs are available at this https URL.

---


### 621. [FootAnchor: Gait-Grounded Metric Scale Refinement for Online 3D Mesh Recovery](https://arxiv.org/abs/2612.11369)

**<font color=#1a73e8>作者：</font>** Ti Wang, Xiaohang Yu, Mackenzie Weygandt Mathis  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Online, world-grounded human mesh recovery (HMR) from monocular video needs a metric camera trajectory, yet the online state of the art, OnlineHMR, fixes the SLAM scale at initialization, so early errors persist. We observe that gait provides a scale reference such that during stance, the heel and forefoot are briefly stationary, so the foot's predicted metric motion relative to the camera must cancel the camera's displacement. We introduce FootAnchor, a training-free module that turns this constraint into closed-form scale estimates over short causal windows and fuses them online, without rerunning depth or revising past outputs. To provide temporally coherent body and foot geometry, we further develop MotionAdapter, which refines per-frame poses using pose-conditioned image features and compact recurrent part states with constant memory. On EMDB-2, FootAnchor reduces world-frame joint error by 31% and trajectory error by 41%, with consistent gains across pipelines, cameras, and quadrupeds. Our full method outperforms OnlineHMR on 3DPW, EMDB-1, and EMDB-2. The code is available at this https URL.

---


### 622. [SitCom: Scaling Egocentric Multi-Party Spoken Dialogue for Situated Communication Assistance](https://arxiv.org/abs/2612.11378)

**<font color=#1a73e8>作者：</font>** Heeseung Yun, Sehun Lee, Tony Woo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multi-party spoken communication pervades daily life, yet even attentive participants routinely lose track of who said what, miss a turn, or struggle to recall something said minutes earlier. As always-on wearables become commonplace, an assistant that listens alongside the user could ease this everyday friction. We introduce Situated Communication Assistance: on-demand support for users immersed in ongoing multi-party conversations, grounded in the same egocentric acoustic scenes they perceive. We identify three core abilities in realizing this capability: producing a Rich Situated Transcription (RST) of who said what, when, and where; comprehending the conversation holistically; and answering user queries while the conversation is unfolding. To address the persistent data scarcity in this regime, we build SitCom, a multi-party spoken dialogue corpus more than an order of magnitude larger than the largest prior multi-party corpus, pairing 15.8k hours of synthesized data with 144 hours of real recordings, standardized under a unified RST schema. The synthesis pipeline generates group-structured scripts with persona-grounded speech and behaviors, and renders them in 3D scenes through a directional simulator with head-and-torso radiation. Using this corpus, we construct SitCom-Bench, a fully human-validated question answering benchmark of 4.2k items spanning seven comprehension and four in-the-moment query subtypes. Experiments show that combining synthetic and real data improves aggregate diarization and self-identification, and that in-the-moment querying remains hard even for frontier models, pointing to it as an open challenge distinct from post-hoc comprehension.

---


### 623. [Tracing Predicted-Noise Changes for Diffusion Data Attribution](https://arxiv.org/abs/2612.11381)

**<font color=#1a73e8>作者：</font>** Yang Tan, Kushagra Gupta, Jingqi Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion models have become widely used for generative tasks, raising concerns about the copyright and licensing of their training data and motivating the need for efficient data attribution methods to trace their outputs back to individual training samples. Although methods based on representative set statistics, curvature approximations, and unlearning have been explored for diffusion models, methods that can score individual training samples independently remain less explored. Existing methods that trace training samples' contributions across saved checkpoints, such as TracInCP, provide a simple framework for this purpose by accumulating first-order estimates of each sample's influence along the training process. However, existing TracInCP implementations for diffusion models use training loss as the counterfactual target, which can obscure changes in noise-prediction behavior when different predictions yield similar loss values. Prior work in other attribution frameworks suggests that noise-prediction behavior is a more suitable target, but requires Hessian approximations and reference-set statistics. Building on this insight, we introduce Predicted-noise INfluence Tracing (PINT), which extends TracInCP to attribute changes in predicted noise while retaining sample-wise separability and avoiding Hessian inversion. Across a synthetic dataset constructed to illustrate how training loss can obscure changes in the denoising trajectory and multiple public datasets, PINT outperforms the evaluated baselines in Linear Datamodeling Score and counterfactual top-$K$ removal experiments.

---


### 624. [Just Point Transformers](https://arxiv.org/abs/2612.11389)

**<font color=#1a73e8>作者：</font>** Peng-Shuai Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Point cloud Transformers achieve strong performance but often rely on specialized spatial data structures, sparse convolutions, and multiscale backbones. We present Just Point Transformers (JPT), a flat Transformer backbone with fixed spatial resolution and channel width, built from standard attention and tensor operations. We aggregate local geometry with progressive patch projections and use cross-attention to reduce the number of tokens processed by the Transformer. A single z-order serialization supports both patch projection and attention, while axial 3D rotary positional encoding captures relative geometry without sparse convolutions. We evaluate JPT on indoor and outdoor benchmarks for semantic segmentation, instance segmentation, and object detection. JPT achieves state-of-the-art segmentation performance on larger datasets with tens of thousands of training samples, including Waymo, nuScenes, and Structured3D. It remains competitive on smaller datasets with around 1k training samples, such as ScanNet and ScanNet200. These results demonstrate that a simple 3D Transformer can deliver strong performance across diverse point cloud understanding tasks. Our code and models are available at this https URL.

---


### 625. [Dual-distance optimization for geographically and temporally neural network weighted regression in surface-ocean pCO2 prediction](https://arxiv.org/abs/2612.11400)

**<font color=#1a73e8>作者：</font>** Rencai Xu, Changqing Lu, Pei Nie  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate reconstruction of surface-ocean partial pressure of carbon dioxide ($p\mathrm{CO}_2$) is important for estimating air-sea $\mathrm{CO}_2$ exchange. With limited and unevenly distributed observations, local prediction requires appropriate weights for the available observations. Geographically and temporally neural network weighted regression (GTNNWR) learns weights from spatial and temporal information, then uses them to adjust regression coefficients. However, geographic distance and elapsed time do not explicitly describe seasonal or environmental similarity. To improve prediction, this study incorporates seasonal periodicity and environmental similarity into distance calculations to develop the dual-distance optimization model DDO-GTNNWR. Temporal dissimilarity combines seasonal phase with elapsed time, while spatial dissimilarity combines geographic distance with covariate dissimilarity. The model learns combination coefficients from target features, allowing the relative contributions of these components to vary across targets. Tests used North Pacific surface-ocean $p\mathrm{CO}_2$ observations under spatial and random holdout. Mean root mean squared error and mean absolute error were lower than those of all four baselines under both schemes. Under spatial holdout, mean absolute error was 9.7% lower than that of GTNNWR. The approach also has potential for modeling and predicting geographic processes with seasonal variation and spatial heterogeneity.

---


### 626. [Parallelised Inference in the Event Calculus](https://arxiv.org/abs/2612.11401)

**<font color=#1a73e8>作者：</font>** Periklis Mantenoglou, Efthimis Tsilionis, Alexander Artikis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The Event Calculus (EC) is a logical formalism for modelling time-evolving domains and reasoning about the values of time-varying properties ('fluents') based on symbolic input events. A central component of EC is the law of inertia, which propagates fluent values through time and is traditionally evaluated sequentially, yielding linear complexity in the length of the timeline. We reformulate inertia evaluation as an all-prefix-sums computation, which the parallel-scan algorithm solves in logarithmic time, significantly improving the efficiency of EC frameworks. We show that this reformulation generalises to tensor-based and probabilistic EC variants, and prove that, in each case, the results of parallel-scan coincide with those of the original inertia axiom. A reproducible empirical evaluation demonstrates that our approach yields orders-of-magnitude speedups over sequential reasoning.

---


### 627. [ExoMend: Plug-in Residual Correction for Irregular Time Series Forecasting with Exogenous Variables](https://arxiv.org/abs/2612.11406)

**<font color=#1a73e8>作者：</font>** Shusen Ma, Wanying Li, Yangchun Xie 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Exogenous variables can help predict a target, but can they also help correct a forecast that already uses them? We study this question in irregular time series and propose ExoMend, a plug-in adapter for frozen forecasters. Its first stage predicts forecast errors from deviations between the forecast and past target values, together with recent exogenous observations. To account for irregular sampling, we group queries by the time since the last target measurement and the fraction of exogenous variables observed since then. A group-relative loss balances overall error reduction against increases in error relative to the frozen forecaster within each group. An optional second stage uses recent averages of exogenous variables to predict the first stage's out-of-fold residuals. Across seven forecasters and four datasets, ExoMend reduces test mean squared error (MSE) in all 28 pairs when averaged over five seeds. The mean reduction across pairs is 8.32%. A correction using only the forecast and target history at inference achieves an 8.26% average reduction.

---


### 628. [VLX-Decide: A System One Model for Multimodal Agents across Digital and Physical Environments](https://arxiv.org/abs/2612.11416)

**<font color=#1a73e8>作者：</font>** Tiancheng Zhao, Peng Liu, Yibo Ma 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multimodal agents operating in digital and physical environments must repeatedly choose among alternatives grounded in the current observation, from interface elements on a screen to feasible robot trajectories. We introduce VLX-Decide, a System 1 decision model that maps an instruction and multimodal context to a probability distribution over supplied candidates in a single forward pass. VLX-Decide introduces a Mixture of Readouts (MoR) that combines answer-code prediction with a learned gate for matching the query to each candidate's representation. We train 2B and 27B models using recursive self-improvement (RSI), with recurring evaluation errors guiding successive training runs. In a controlled three-seed text study, MoR improves in-domain accuracy by 1.0 percentage point overall and by 4.1 points on questions with ten or more candidates. Over successive RSI rounds, the 2B model improves from 35.3 to 64.5 on the public Decision Index text track. We also introduce the Multimodal Agent Decision Index (MADI), a held-out benchmark of 4,400 image and video decisions spanning six grounded capabilities. VLX-Decide-27B leads all 29 baselines across all six capabilities, achieving a MADI score of 85.9. VLX-Decide-2B scores 80.4, exceeding the strongest baseline, a 27B model, by 9.2 points.

---


### 629. [PhysConSR: Learning Fast Differentiable Physically-Informed Continuous Medical Super-Resolution via 2D Gaussians](https://arxiv.org/abs/2612.11417)

**<font color=#1a73e8>作者：</font>** Zhifeng Wang, Long Peng, Xingyue Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Magnetic resonance imaging (MRI) is crucial for clinical diagnosis. However, scan time and hardware constraints often result in low-resolution or anisotropic acquisitions, limiting the detection of fine anatomical structures and subtle lesions. Existing super-resolution methods are designed for fixed magnification factors, thereby limiting their ability to support arbitrary-scale image reconstruction. Implicit neural representations partially relax this constraint but often require high inference costs and lack explicit physical priors. We propose PhysConSR, a physics-inspired medical image super-resolution framework that directly generates high-resolution MRI images at arbitrary scales without retraining 2D Gaussian representations. A physics-guided Gaussian covariance bank models anisotropic MRI priors informed by k-space statistics. Adaptive continuous Gaussian refinement with covariance weighting and signal-driven spatial adjustment enables flexible and accurate arbitrary-scale reconstruction. Extensive experiments across diverse anatomical MRI datasets demonstrate high-quality and efficient arbitrary-scale MRI super-resolution, outperforming state-of-the-art methods.

---


### 630. [Graph-Based Deep Learning for Compressive Behavior of 3D-Printed Concrete Columns across Layers](https://arxiv.org/abs/2612.11428)

**<font color=#1a73e8>作者：</font>** Haoyou Zhang, Baolin Wan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Extrusion-based three-dimensional concrete printing enables automated, formwork-free fabrication, but anisotropy and weak interlayer bonding complicate reliable prediction of the mechanical behavior of 3D-printed concrete (3DPC). This study developed a framework employing two parallel approaches, the finite element method (FEM) and physics-informed neural networks (PINNs), to simulate the compressive response of 3DPC. An open-source FEM formulation incorporating node-to-surface contact mechanics and the Mazars damage model was first established and validated against an experimentally tested 3DPC column, yielding a 19.5% underestimation of load capacity and displacement errors within 7.7%. PINNs were then adopted to embed governing mechanical laws directly into learning, improving physical consistency and interpretability over purely data-driven prediction. Two architectures, a multilayer perceptron (MLP) and a novel residual graph neural network (GNN), were evaluated against the FEM results. The GNN achieved a lower displacement root mean square error of 0.002 mm than the MLP (0.003 mm) while requiring fewer trainable parameters (90 vs. 141). Benign generalization analysis indicated that graph convolution reduced the required signal-to-noise ratio by approximately 1.4x, thereby enabling the model to extract the true signal in the presence of greater noise. Explainability analyses further showed that the $z$-coordinate dominated compressive-response prediction, while tangential coordinates governed interlayer behavior, and subgraph visualization revealed physically consistent stress and deformation pathways. The results show that coupling physics constraints with graph learning enhances both accuracy and interpretability, providing a pathway toward reliable structural design in 3DPC construction.

---


### 631. [Collaboration without Representation Alignment: Sparse Prediction Topology Learning for Vertical Graph Views](https://arxiv.org/abs/2612.11455)

**<font color=#1a73e8>作者：</font>** Yin-Kuan Liang, Yan Gao, Yang Long  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> AI models increasingly operate as distributed components with different architectures and internal representations. Vertical Federated Graph Learning (VFGL) provides a concrete setting: parties hold private graph views over aligned entities, while existing methods commonly collaborate through intermediate representations. This can be restrictive when independently trained predictors lack compatible latent interfaces. We instead enable collaboration through task-compatible output distributions while keeping internal representations local. Prediction space determines what can be shared, whereas topology determines which predictors participate and where their predictions can flow. We formulate this problem as sparse peer-to-peer topology learning and propose Topology-Adaptive Decentralized Vertical Federated Graph Learning (TA-DVFG). Using held-out validation predictions, an active party evaluates feasible graph extensions by post-consensus deployment performance. At inference, parties exchange class distributions only over selected links and perform reliability-aware consensus. On ACM Hard, TA-DVFG reaches 85.54% mean accuracy using 5.2 selected links, compared with 75.52% for the 105-link Full Mesh. Results across controlled HGB settings and heterogeneous MovieLens predictors further demonstrate a favorable communication--performance trade-off. Direct subset selection remains a lower-cost alternative for active-only aggregation. Peer exchange improves local predictions relative to disabling messages, although direct broadcast and recipient-specific mixtures can yield higher local or joint utility. These results characterize sparse prediction topology as a deployment mechanism for heterogeneous vertical graph-view predictors.

---


### 632. [LECAT: Latent Error Correction for Atmospheric Turbulence Video Restoration](https://arxiv.org/abs/2612.11457)

**<font color=#1a73e8>作者：</font>** Pratyush Uppuluri, Naman Saxena, Shubhankar Jape 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Atmospheric turbulence causes local warping, blur, and frame-to-frame instability that can persist in restored video. We introduce Latent Error Correction for Atmospheric Turbulence (LECAT), a module that adjusts the features a video restoration model passes to its decoder. The same decoder reconstructs the video from both the original and the adjusted features. The model computes a weighted average of the two reconstructions, predicting a separate weight for each pixel. We train LECAT and the restoration model together and keep their parameters fixed at test time. Across nine comparisons spanning three restoration models and three datasets (ATSyn, TSRWGAN, and TMT), models trained with LECAT improve peak signal-to-noise ratio significantly in eight comparisons, by up to +0.41 dB, over the same models trained separately without LECAT. On a subset of ATSyn videos, both models tested for temporal stability show less jitter in tracked points and less frame-to-frame variation in optical flow. The LECAT module is lightweight, adding 0.21 million parameters to MambaTM, a 2.95% increase.

---


### 633. [ACUC-FM: Anchored Contextual UtilityCalibrated Flow Matching for Multi-Agent Interactive Trajectory Prediction](https://arxiv.org/abs/2612.11458)

**<font color=#1a73e8>作者：</font>** Yanping Wu, Edmond S. L Ho, Dezong Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Human-robot interaction and collective behavior understanding draw on multi-agent trajectory prediction in applications such as robot navigation among pedestrians and sports motion analysis. To capture uncertainty in motion prediction, flow matching offers a generative framework for modeling multiple plausible trajectories conditioned on interaction context. However, a key limitation remains: existing models mainly minimize the overall prediction error without explicitly assessing whether neighboring-agent context reduces or increases the task error, leaving beneficial and harmful contextual effects neither distinguished nor constrained. To address this limitation, we propose ACUC-FM, an anchored contextual utility calibration framework for context-conditioned flow matching in multi-agent trajectory prediction. Keeping the base condition fixed, ACUC-FM constructs paired factual and counterfactual predictions at matched flow states and times to characterize context-induced responses in the velocity field. An exponential moving average anchor compares its task-level prediction errors with and without context across multiple prediction horizons to estimate contextual utility and distinguish beneficial, neutral, and harmful effects. Based on these estimates, we formulate a utility calibration objective to preserve beneficial gains and suppress harmful responses while imposing no additional calibration constraints on neutral effects. Calibration is applied only during training, without requiring additional utility estimation or calibration steps at inference. Extensive experiments on three benchmarks demonstrate that ACUC-FM achieves competitive performance without additional calibration overhead at inference.

---


### 634. [Counting repetitions in continuous strength workouts from one inertial sensor](https://arxiv.org/abs/2612.11464)

**<font color=#1a73e8>作者：</font>** Dimitri Werwein  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> A workout log can report plausible repetition counts while omitting sets or inventing exercise during rest. We evaluate Heavymatic--a strictly local, offline two-stage inertial recognition system using one wrist or forearm sensor--against trivial, classical, matched deep neural sequence (Dilated-TCN+BiGRU) and published dataset baselines across seven public evaluation cohorts (six datasets) totaling 4,560 countable sets from 215 weight-unseen participants (plus a 53-clip personal sanity set, 4,613 sets total): MM-Fit, two participant-disjoint RecoFit splits, BigThree100, Soro CrossFit, accelerometer-only uLift and a zero-touch frozen hold-out (VU Amsterdam Barbell). Using one unified default entry point, Heavymatic outperforms a matched 3-seed raw-waveform 1D-CNN+BiGRU counter with strictly positive participant-clustered 95% CIs on every 6-axis public cohort on default detected or external windows (+4.5 to +37.7 pp within one). Separating retrospective post-diagnostic refinement from frozen transfer, Heavymatic beats the original uLift counter on identical accelerometer-only windows after refinement (93.7% vs. 90.0% +/-1; 84.6% vs. 51.3% exact; 87.6% / 79.1% frozen first-touch), and on the untouched 12.5 Hz VU Barbell hold-out frozen Heavymatic achieves 81.8% +/-1 (vs. 44.2% neural, 41.6% boosted regression, 87.0% RecoFit-style peaks). Yet unattended complete-session pass rates remain low across all continuous paradigms--8/37 for Heavymatic and 7/37 for a matched BiGRU-TCN segmenter on 6-axis sessions, and 0/158 for both Heavymatic and our replay of the published uLift pipeline on accelerometer-only sessions--establishing full-session boundary and pause fidelity, not isolated counting, as the primary unsolved frontier.

---


### 635. [One Round or Two? Stateful Threshold Hash-Based Signatures from Symmetric Primitives](https://arxiv.org/abs/2612.11465)

**<font color=#1a73e8>作者：</font>** Anis Bkakria  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> We study the cost of one-round stateful threshold hash-based signing with native verification. In a classical black-box model with repeatable public combination, suppose the randomizer is fixed at setup and locally unpredictable. With polynomial online query budgets and negligible errors, one round requires preprocessing to cover almost all prescribed digest inputs in expectation. This rules out polynomial preprocessing for exponentially large message domains.
Our two schemes use symmetric primitives. SC-HBS achieves one-round signing with a public randomizer. To isolate incomplete responses across digests, we prove a distance-amplified joint-rank theorem for context-dependent masked shares. Authenticated selective encoding lets trustees derive openings from short personal seeds. SC-HBS-R2 uses a hidden prescribed randomizer and gates a second phase on a same-message certificate. In the ideal authorization model, we determine the exact maximum number of messages still certifiable across alternative continuations at first randomizer exposure. This yields a quadratic-query canonical-output bound for fixed capacity and exposure-list size. SC-HBS-R2 attains restricted two-round optimality with polynomial preprocessing.
Each scheme uses a shared leaf pool and provides quorum-independent, publicly verifiable contributions. We prove adaptive canonical-output unforgeability in the addressed quantum random-oracle model under finite trusted preprocessing, durable authorization and high-threshold corruption restrictions. Our LMS implementations use a 32-byte personal seed per trustee, plus authorization and provisioning state. For 30-of-40 signing (1,024 leaves), median local signing with resident trustees takes less than 100 ms in both schemes. Native signature size is unchanged; both schemes require substantial public preprocessing and more communication than some baselines.

---


### 636. [From Cyber Compromise to Enterprise Consequence: An Integrative Review and Research Agenda for Cyberattack Impact Forecasting](https://arxiv.org/abs/2612.11468)

**<font color=#1a73e8>作者：</font>** Sahibjot Chandla, Tahereh Hasani  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Cyberattacks can disrupt organizational functions, damage stakeholder relationships and impose losses on organizations whose own systems remain uncompromised. Technical severity alone is therefore an inadequate basis for anticipating enterprise harm. This systematic integrative review examines 231 primary studies published between January 2015 and August 2026 to explain how technical compromise develops into organizational and cross-organizational consequences. The synthesis identifies functional dependence, criticality and substitutability as conditions that shape the translation of compromise into harm. Response and recovery capabilities may modify the magnitude and duration of consequences. Confidentiality breaches can affect stakeholders without prolonged operational disruption, while organizational dependencies may transmit disruption independently of malicious activity. We integrate these mechanisms into a process framework that distinguishes technical restoration from functional recovery and adaptation. The framework also separates retrospective assessment and scenario analysis from forecasting and decision support. Credible forecasting requires a defined outcome and horizon, information available at prediction time, explicit treatment of uncertainty and validation against the specified consequence. The review identifies priorities for linking technical evidence to organizational outcomes and evaluating forecast-informed decisions. The framework is conceptual; its complete set of pathways remains to be empirically validated.

---


### 637. [Suppressed Visual Representations Resurge via Knowledge Internalization in Multimodal Reinforcement Learning](https://arxiv.org/abs/2612.11472)

**<font color=#1a73e8>作者：</font>** Yanping Wu, Zhihao Lin, Lin Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual modality suppression poses a significant challenge in multimodal reinforcement learning. Images carry rich scene information, yet their representations often develop more slowly than those learned from low-dimensional structured inputs and therefore receive progressively lower attention during fusion. Existing methods mitigate this imbalance through training schedules, gradient modulation, representation-level constraints, and modality dropout, but the training dynamics that progressively suppress visual learning remain insufficiently understood. We identify a self-reinforcing loop consistent with this suppression: attention weights directly scale visual-encoder gradients, so lower visual attention can weaken parameter updates and slow representation learning, while the resulting representations may receive still lower attention, potentially driving visual-encoder gradients into dormancy. To break this loop, we propose Visual Resurgence, which casts task-relevant knowledge from the early-dominant structured modality as an auxiliary prediction target for a perceptual pathway that does not access the dominant modality. The resulting prediction error supplies gate-bypassing gradients, while dominant-modality masking and ranking supervision promote attention reallocation toward vision, thereby preventing visual-gradient dormancy and sustaining visual-encoder learning. Highway-driving experiments show that our method sustains visual-encoder gradients, restores visual attention, and improves reward without gradient monitoring or rescaling. When both the dominant structured input and the external safety shield are removed at deployment, our method degrades more gracefully than the baseline, suggesting that its perceptual representations retain task-relevant knowledge.

---


### 638. [Optimal-Value Estimation in Linear Bandits: Geometry, Randomization, and Adaptivity](https://arxiv.org/abs/2612.11476)

**<font color=#1a73e8>作者：</font>** Amirhossein Meisami  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In a linear bandit with a known action set $X\subset\mathbb{R}^d$ and Gaussian noise, how many samples are needed to estimate the optimal value $\max_{x\in X}\langle x,\theta\rangle$ to accuracy $\varepsilon$, without finding an optimal action? Maiti, Xu and Jamieson (2026) showed that $O(d\log(1/\delta)/\varepsilon^2)$ samples suffice on the Euclidean ball, a factor of $d$ fewer than identifying an $\varepsilon$-optimal action, and asked whether this holds for every action set. It does not. On the hypercube $\{\pm1/\sqrt d\}^d$ the minimax sample complexity at fixed confidence is $\Theta(d^2/(\varepsilon^2\log d))$, and so is that of every full-dimensional affine image of the cube, including $\{0,1\}^d$; the saving over identification is a factor of $d$ on the ball, $\log d$ on the cube and a constant on the cross-polytope. Because every vertex of the cube puts weight $1/\sqrt d$ on every coordinate, an adaptive learner learns about any single coordinate no faster than a non-adaptive one, so the moment-matching priors of Cai and Low (2011) apply; a projection lemma extends the bound to affine images. On the cube a deterministic design fixed in advance attains the rate. On the ball, by contrast, such a design needs $\Theta(d^{3/2}/\varepsilon^2)$ samples, a randomized design fixed in advance $\Theta(d\log d/\varepsilon^2)$, and an adaptive learner $\Theta(d/\varepsilon^2)$; the logarithmic factor is the cost of preparing for every scale of $\|\theta\|_2$ at once, and becomes $1+\log\min\{d,(R/\varepsilon)^2\}$ when $\|\theta\|_2\le R$ is known with $R\ge6\varepsilon$. For the cube we also settle the joint dependence on $(\varepsilon,\delta)$ outside a narrow range of very small $\delta$, and we give bounds for every action set.

---


### 639. [Placing the Bottleneck: Spatial Latent Scene Representations for World Models](https://arxiv.org/abs/2612.11483)

**<font color=#1a73e8>作者：</font>** Maciej Lewandowski, Michael Pearce, Tsun-Yi Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reliable models of the physical world must preserve geometric structure as they predict scenes across viewpoints. In novel view synthesis, highway architectures preserve observation-derived features and their camera provenance, achieving strong reconstruction quality at the cost of decoder-visible context that grows with the number of observations. Fixed bottlenecks compress observations into a bounded, reusable scene memory, often at the cost of reconstruction quality. We investigate how much of this gap arises from limited capacity and how much from losing the geometric relation between memory and renderer. In a scaled-down SVSM architecture, a fixed bottleneck still trails the highway by 1.5 dB even with the same number of tokens. We propose a spatially placed bottleneck variant of SceneTok that assigns each latent slot to a 3D region. A shared, parameter-free relation between patch-centre rays and latent cells guides both writes to memory and reads for rendering. On CLEVR-TR, spatial placement improves mean-scene PSNR by 3.04 dB with 500 scene tokens. Masking geometry-selected groups of cells produces localized changes in the rendered scene. On MultiShapeNet, spatial placement improves PSNR by 0.70 to 1.08 dB across six matched combinations of model scale and memory capacity. These results suggest that compact scene memories benefit from both capacity and a stable geometric relation to the renderer.

---


### 640. [Adaptive Continuum-Armed Bandits under Hölder Gap Drift](https://arxiv.org/abs/2612.11488)

**<font color=#1a73e8>作者：</font>** Faiz Akhtar, Monosij Roy, Sujit Gujar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Non-stationary bandit algorithms often assume arbitrary distributional changes, which can yield overly conservative regret bounds that scale with the number of environmental shifts. We study a structured continuum-armed bandit setting that combines Lipschitz spatial smoothness with a Hölder gap environment (Suk, 2025), in which the suboptimality gap of every fixed arm evolves smoothly over normalized time. For every $0 < \beta < 2$, we show that the Multi-Depth Bin Elimination (MDBE) algorithm (Nguyen et al., 2025), without knowing $\beta$ or $\lambda$, achieves $\widetilde{O}_\beta\big(T^{2/3} + T^{\frac{2\beta+1}{3\beta+1}} \lambda^{\frac{1}{3\beta+1}}\big)$ dynamic regret. A matching lower bound establishes minimax optimality in this regime up to logarithmic factors. For every fixed $\beta \ge 2$, we further prove the higher-order guarantee $\widetilde{O}_\beta\big(T^{2/3} + T^{5/7}(1+\lambda)^{1/7}\big)$. For $\beta \ge 2$, this MDBE guarantee saturates at quadratic temporal regularity; whether the minimax rate itself exhibits such saturation remains open.

---


### 641. [CyclePair-EF: Cardiac Cycle-Aware Prototype Reasoning over Ventricular Volume Changes for Left Ventricular Ejection Fraction Estimation](https://arxiv.org/abs/2612.11489)

**<font color=#1a73e8>作者：</font>** Yinhao Wu, Chu Chen, Sheng Zhou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Left ventricular ejection fraction (LVEF) is determined by the relative reduction in ventricular volume from end diastole to end systole, requiring both coherent cardiac-cycle evidence and accurate modeling of ventricular volume change. Existing video-based methods commonly predict LVEF directly from fixed-length clips, while unanchored sampling may inadequately capture the contraction-relaxation process and scalar regression provides limited support for scale-aware case comparison. To address these limitations, we propose CyclePair-EF, which estimates LVEF over residual-volume ratios by combining Cardiac Cycle View Construction (CCVC) and Ventricular Volume-Conditioned Prototype Pair Regression (VPPR). CCVC estimates a cardiac period from complementary appearance and motion signals and uses recurrent motion landmarks to position fixed-length cycle views, preserving coherent contraction-relaxation evidence. Based on the resulting cycle representations, VPPR constructs real-case prototype pairs from training data with comparable end-diastolic volumes but different residual-volume ratios, derives local predictions through pairwise interpolation, and aggregates them using volume-conditioned soft routing based on feature similarity and ventricular-scale consistency. Experiments on EchoNet-Dynamic and EchoNet-Pediatric demonstrate that CyclePair-EF achieves state-of-the-art performance while providing interpretable predictions through ventricular-scale-compatible prototype pairs. Our code is available at this https URL.

---


### 642. [Non-Myopic Multi-Fidelity Bayesian Optimization via Direct Regret Optimization](https://arxiv.org/abs/2612.11493)

**<font color=#1a73e8>作者：</font>** Yuru Cui, Yuxin Chen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-fidelity Bayesian optimization combines cheap, approximate evaluations of an expensive black-box function with costly, accurate ones. Most multi-fidelity methods are myopic, and choose each query with a fixed acquisition function. We propose MF-DRO, which extends the non-myopic single-fidelity method Direct Regret Optimization (DRO) to multiple fidelities, learning both the fidelity and the location of the next query. In each loop, MF-DRO simulates trajectories that switch between fidelities on an ensemble of Kennedy-O'Hagan Gaussian processes, and trains a decision transformer with a fidelity head and a location head on these trajectories. The simulations are generated by rules (teachers) of different strength, from a max-value entropy acquisition to a uniformly random rule. Each trajectory is labeled by the information it provides about the optimum as the return. The transformer, conditioned on a high target return, proposes several real queries per loop, and the length of this sequence adapts to the reliability of the surrogate's predictions. All training data are simulated, so the budget is spent only on the queries the transformer proposes. MF-DRO is among the best methods on every benchmark, across synthetic problems of 2 to 10 dimensions with two and four fidelities and a materials band-gap screen.

---


### 643. [Decomposing Language Priors and Visual Contributions in 3DQA: Where Do Answers Come From?](https://arxiv.org/abs/2612.11495)

**<font color=#1a73e8>作者：</font>** Haodi Weng, Jingyao Zheng, Lik-Hang Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Aggregate accuracy in 3D question answering (3DQA) obscures how models use language and visual inputs. We separate evidence at three scopes. At the dataset level, independent of any model, a coarse lexical prior reaches 14.2 refined exact match on Real-3DQA, a filtered subset of SQA3D, close to the 15.7 of a learned text-only classifier. Yet the prior answers 153 questions that the classifier misses, showing why benchmark screening should examine which questions each baseline answers correctly. Within one model, we introduce ATOM, whose language, point-only, image-only, and joint-input branches contribute additively to each answer logit, and screen these readouts for collapse, prior alignment, and agreement with human judgments. Among ATOM's visual branches, removing the joint-input branch produces the largest observed accuracy loss, including when branch sizes are matched. Across ATOM, DSPNet, and Chat-Scene, fully replacing image-stream features with noise reduces accuracy more than fully replacing point-stream features. This intervention measures sensitivity to the two input streams within the SQA3D benchmark family.

---


### 644. [A Unified Merge Calculus for Learning-Rate Scaling on Neural Computation Graphs](https://arxiv.org/abs/2612.11518)

**<font color=#1a73e8>作者：</font>** Haosong Zhang, Shenxi Wu, Zhiyuan Che 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning-rate selection is one of the most consequential and repeatedly tuned decisions in modern deep learning, and the ability to transfer it quickly across widths, depths, and architectures can substantially reduce the cost of scaling new models. Existing transfer laws explain width through maximal-update parameterization and depth through depth-based scaling laws, but many modern architectures are better described as neural computation graphs with heterogeneous merge rules rather than by depth alone. We develop a unified merge calculus for learning-rate scaling on such graphs. Its central object is a graph-aware complexity coefficient that combines local merge semantics with global path structure and induces a $-1/2$ power law for the target learning-rate scale. We further show that depth alone is generally insufficient once merge semantics vary across architecture families. We validate the framework on controlled graph families and lightweight representative architectures covering uniform sum, residual-aware sum, concat, weighted fusion, and hybrid designs. Across these settings, the resulting graph coefficients organize optimal learning rates more effectively than depth alone and support practical learning-rate transfer.

---


### 645. [Learning from Relative Difficulty: Reducing the Sample-Noise Confound in Diffusion Models](https://arxiv.org/abs/2612.11542)

**<font color=#1a73e8>作者：</font>** Aryan Das, Surjo Dey, Koushik Biswas 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion and flow matching models are trained using an absolute objective, where each sample's prediction is compared with its own regression target and the batch loss is the average of these errors. However, this objective does not capture how difficult one sample is relative to another. In diffusion training, the error also depends on the sampled noise level, so a high loss may reflect a challenging noise condition rather than a difficult sample. We find that, under matched noise conditions, relative differences in prompt or sample difficulty provide a clearer and more fine-grained training signal. Motivated by this observation, we introduce Relative Pairwise Bradley-Terry (RPBT), which adds a relative pairwise loss to the standard objective. We randomly pair samples within each minibatch, assigning both samples the same timestep but independent noise. For each pair, we compute the difference between their flow matching errors and normalize it by their average. The lower-error sample serves as a detached reference, while a Bradley-Terry-inspired logistic comparison emphasizes pairs with similar errors and gradually saturates as their gap grows, preventing large differences from dominating training. A single mixing coefficient balances the absolute and relative terms. Since RPBT operates directly on per-sample scalar losses, it can be applied to different prediction targets, architectures, and timestep-weighting schemes without changing the model or training pipeline. The proposed method adds only O(n) overhead and requires no additional forward passes. Experiments across 3 models and 5 datasets show that RPBT consistently improves FID, CLIP score and LPIPS over standard absolute-loss training.

---


### 646. [SpyCraft: Learning Image Retouching Agents through Asymmetric-Information Self-Play](https://arxiv.org/abs/2612.11545)

**<font color=#1a73e8>作者：</font>** Yujiang Pu, Zhixin Shu, Jing Shi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image retouching agents edit photographs through executable operations in professional software, yet improving their policies remains challenging without expert demonstrations or reference edits. Self-play offers a promising way for agents to improve through competition without such supervision, yet simply letting independently generated rollouts compete may leave their shared failure modes unresolved. We introduce SpyCraft, an asymmetric-information self-play framework built around multi-round editing trajectories. Multiple crafters independently edit the same image over multiple rounds, while a spy observes one crafter's actions and intermediate renders to generate a competing edit from the original image in a single round. A visual arbiter evaluates their final edits and provides relative feedback through role-dependent rewards: the spy aims to outperform the crafter it observes, while crafters compete against their peers and the spy. Both roles are jointly optimized within a shared policy, enabling co-evolution through competition. Experiments on two benchmarks demonstrate more faithful execution of fine-grained instructions and fewer insufficient edits compared with the baseline. Further analyses highlight the importance of trajectory-informed competition and show that these gains are achieved without substantially increasing editing rounds.

---


### 647. [Surface-Structured Deformation Graphs for Dynamic 3D Gaussian Splatting in Colonoscopy](https://arxiv.org/abs/2612.11546)

**<font color=#1a73e8>作者：</font>** Van Bang Nguyen, Duc Manh Do, Xiem HoangVan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic three-dimensional (3D) reconstruction from colonoscopy video can support mucosal coverage assessment, retrospective review, and navigation. This is difficult because the wall deforms and folds within a narrow lumen. Existing dynamic 3D Gaussian Splatting methods predict deformation per Gaussian and regularize it over Euclidean neighborhoods, which is costly and couples opposite walls. We present ColonGraph, a dynamic Gaussian Splatting method that shares tissue motion along the colon surface through a sparse deformation graph. It links Gaussians by surface orientation and shared node support and lifts these links to a geodesic control-node graph. A shared network predicts motion at these nodes, message passing coordinates them, and learned blending transfers it to the Gaussians. Adaptive local nodes and bounded residuals recover fine deformation, and a time-conditioned appearance branch absorbs moving-light color changes. On DynamicColon, C3VDv2, and EndoMapper, ColonGraph achieved the highest peak signal-to-noise ratio and structural similarity and reduced the DynamicColon Chamfer distance by 76\% relative to ColonSplat, the strongest baseline. It also trained in less than half the time of ColonSplat, rendered at 72 frames per second on average, and used 1.76~GiB of peak training memory. These results show that sharing motion through a sparse surface-aware graph can improve rendering and geometric accuracy without the cost of per-Gaussian deformation fields. The code and video are available at this https URL

---


### 648. [AI Safety: How Would We Know? Optimization, Evidence, and Assurance](https://arxiv.org/abs/2612.11547)

**<font color=#1a73e8>作者：</font>** Zachary Robertson  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> How do we know if an AI system is actually safe: not just in principle or a benchmark, but under deployment and optimization pressure? This book explores this question from the point of view of assurance: developing and assessing arguments for safety claims under explicit assumptions. This often involves composing empirical observations and analysis into valid claims. It begins with model behavior as the unit of analysis, then progressively expands that boundary to agent policies, interaction processes, and the institutional ecosystem. It examines what types of assurance are required as optimization pressure in increasingly capable systems exploits misspecification, incomplete evaluation, feedback processes, and institutional structure. It asks what evidence would support an assurance claim, what makes an evaluation valid, and whether governance structures allow people and forums to demand evidence, challenge decisions, and hold institutions accountable.

---


### 649. [Decentralized Planning-Coordination Refinement via Exploration of Temporary Constraint Violations](https://arxiv.org/abs/2612.11549)

**<font color=#1a73e8>作者：</font>** Chuhao Qin, Srijoni Majumdar, Evangelos Pournaras  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> From factory scheduling to robot fleets, many AI systems rely on autonomous agents that pursue individual preferences while competing for limited resources. Their success depends not only on how well agents coordinate, but also on the alternatives they generate before coordination begins. Poor alternatives can force inefficient outcomes or make feasible coordination impossible, regardless of the coordination method used. We introduce Compass, an innovative decentralized planning-coordination refinement framework that addresses this overlooked limitation. Agents first optimize their selections from alternatives derived from an earlier optimization process, ensuring that a high-performing feasible solution remains available. Coordination outcomes then guide agents to refine their alternatives and improve subsequent selections. Furthermore, Compass improves decentralized coordination approaches by permitting temporary constraint violations during exploration, preventing the refinement cycle from repeatedly reverting to its current feasible reference. Experiments on scheduling and routing problems show that the novel interplay of iterative refinement and temporary constraint violations produces significant performance improvements. The results further suggest a general direction for multi-objective, multi-agent optimization in which planning and coordination jointly evolve the decision spaces.

---


### 650. [It Speaks Like Me, but Can It Speak for Me? Curating Mimetic Agents for Delegated Workplace Communication](https://arxiv.org/abs/2612.11555)

**<font color=#1a73e8>作者：</font>** Portia Wang, Dan Marshall, Amy Karlson 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI agents are increasingly able to emulate individuals, offering new ways to communicate with others and reflect on oneself. Realizing this vision hinges on understanding how people perceive mimetic agents built to represent them: whether they feel accurately represented, sense the agent as an extension of themselves, and are willing to be represented by it. In this work, we explored how users come to perceive their mimetic agents through auditing hypothetical social responses generated by their agents. We conducted a within-subjects study (N=34) in which participants curated mimetic agents built from their workplace data, either by editing the agent profile or providing feedback on agent-generated messages. Both approaches increased perceived speech accuracy, while curation through message-level feedback yielded higher alignment than profile editing and was rated easier to use. Relative to pre-curation, acceptance increased significantly less than perceived speech accuracy under either approach, suggesting that making an agent sound like oneself is distinct from being willing to be represented by it. Situation type also mattered: participants were least comfortable delegating conflict and self-advocacy situations. We also report an exploratory questionnaire on mimetic agent perception and outline implications for building agents that users can recognize as representations of themselves.

---


> [!TIP]
> 当前位于：**601-650**（第 13/14 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-600](./part-12.md) | **601-650** | [651-679](./part-14.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
