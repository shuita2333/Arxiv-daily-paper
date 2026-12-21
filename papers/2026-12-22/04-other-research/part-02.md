# 📦 其他研究 | 2026年12月22日

> 本类共 **288** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-288](./part-06.md)

---

### 51. [GEvol: Graph-Guided Benchmark Evolution for Terminal Agents](https://arxiv.org/abs/2612.29820)

**<font color=#1a73e8>作者：</font>** Zhenbang Du, Kejing Xia, Junyu Zhang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As terminal agents become increasingly capable, fixed benchmarks may become less effective at distinguishing their performance. Evolving existing tasks introduces new challenges while preserving their original goals and verifiers. However, task complexity depends not only on the requirements introduced, but also on how they are connected through shared resources, operations, and states. Existing evolution methods provide limited guidance for using these dependencies when combining edits. To address this, we propose GEvol, a graph-guided framework for executable task evolution. GEvol constructs grounded task graphs from public task materials to capture dependencies among resources, operations, states, and goals, while a transformation library provides executable edits. By tracing the downstream effects of candidate edits and the dependencies of new requirements, GEvol identifies shared resources and operations to guide edit composition. Selected plans are compiled into consistent task instructions, environment changes, and executable checks. Each evolved task is validated by checking whether a separate constructor can produce a solution that passes both the original and added checks. An independent feedback agent then attempts the validated task, providing execution feedback to guide additional refinement. Experiments on Terminal-Bench 1.0 and 2.1 demonstrate that GEvol generates more challenging executable tasks than existing evolution methods. Our project page is available at this https URL.

---


### 52. [ODADi: Online Detection and Attribution of Forest Disturbances](https://arxiv.org/abs/2612.29827)

**<font color=#1a73e8>作者：</font>** Yohann Perron, Damien Robert, Jonas Viehweger 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Rapidly detecting forest disturbances and identifying their causes is essential for timely and appropriate intervention. However, the scarcity of expert annotations limits the development and evaluation of models capable of performing both tasks. We introduce ODADi, the first open benchmark for joint online detection and attribution of forest disturbances, assembling 5.0M Sentinel-1 and 1.5M Sentinel-2 images into expert-annotated, multi-year time series monitoring 3777 sites across Europe for six disturbance classes. This spatio-temporal task also provides a challenging and practical testbed for geospatial foundation models (GFMs), allowing us to assess their pretrained representations through both learned and nonparametric probes. We further propose a simple recurrent monitoring pipeline that processes satellite images as they arrive and issues attributed disturbance alerts. Our best models outperform all tested baselines, detecting disturbances earlier and more accurately than near real-time detectors while also identifying their causes. The data, including exact coordinates, code, and model weights, will be available at this https URL

---


### 53. [Understanding Edge of Stability in Rank-1 Linear Models for Binary Classification](https://arxiv.org/abs/2612.29835)

**<font color=#1a73e8>作者：</font>** Raghav Kapoor, Rong Ge  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent research in deep learning optimization reveals that many neural network architectures trained using gradient descent with practical step sizes, $\eta$, exhibit an interesting phenomenon where the top eigenvalue of the Hessian of the loss function, $\lambda_1^H$, increases to and oscillates about the stability threshold, $\frac{2}{\eta}$. The two parts of the trajectory are referred to as Progressive Sharpening and Edge of Stability. The oscillation in $\lambda_1^H$ is accompanied by a non-monotonically decreasing training loss. In this work, we study the Edge of Stability phenomenon in a two-layer rank-$1$ linear model for the binary classification task with linearly separable data to minimize logistic loss. By capturing the core training dynamics of our model as a low-dimensional system, we rigorously prove that Edge of Stability behavior is not possible in the simplest one datapoint setting. With two datapoints, empirically we observe that, when the margin between the two points is small, Edge of Stability may occur. The oscillation in loss and sharpness becomes perpetual in the limit where the margin converges to 0. Using bifurcation and normal form analysis of the dynamical system in this asymptotic setting, we provide a sufficient condition under which the dynamical system exhibits perpetual oscillation in both loss and sharpness.

---


### 54. [Physics-aligned finite maps: Recasting physics-constrained generation as next-state prediction](https://arxiv.org/abs/2612.29840)

**<font color=#1a73e8>作者：</font>** Yibo Lyu, Kun Zhan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Physics-constrained generative modeling aims to generate realistic physical fields that are both distributionally accurate and physically consistent, with applications to inverse problems, conditional generation, and scientific simulation. Yet these two requirements can impose competing objectives: existing methods typically balance generative and physical losses during training or correct samples at inference, leading to trade-offs among fidelity, consistency, and computational cost. We introduce Physics-Aligned Finite Maps (PAFM), which instead factorizes target construction into distributional progression in free coordinates and physics-based completion. At every step, the sample is advanced toward the data distribution in free physical coordinates, while known physics completes this state into a feasible full field. The two objectives are therefore compatible at each teacher next-state, which serves as both the endpoint of the current transition and the starting point of the next. Physics-constrained generation is thus recast as a sequence of finite next-state predictions with sample-wise compatible teacher targets. We instantiate the prior-to-data sequence with a coarse-to-fine heat bridge, and further distill offline physical completion into a lightweight transition recovery network to suppress rollout drift without physical solves between learned transitions. Across three benchmarks, PAFM achieves low physical residuals, competitive distributional fidelity, and millisecond-scale inference, providing an effective framework for physics-constrained scientific generation.

---


### 55. [Masked Pretrained CNN for Few-Shot High-Fidelity Fluid Dynamics Prediction](https://arxiv.org/abs/2612.29844)

**<font color=#1a73e8>作者：</font>** Dichang Zhang, Zhen Wei, Aobo Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> High-fidelity fluid dynamics simulations are critical for understanding complex physical phenomena but are often prohibitively expensive to compute. Recent progress in deep learning has shown that neural networks can serve as surrogate models for such simulations, yet their accuracy typically relies on large amounts of high-fidelity training data. We propose a self-supervised framework that leverages inexpensive, domain-specific low-fidelity simulations to pretrain neural networks for downstream high-fidelity prediction. Our approach employs masked pretraining on low-fidelity data to learn representations of flow patterns, followed by fine-tuning with only a small number of high-fidelity examples. We evaluate this strategy on benchmarks including two realistic engineering problems: airfoil and wind-farm flows. With eight high-fidelity training instances, pretraining reduces whole-domain density and energy reconstruction errors in the airfoil problem by 35.19% and 35.94%, respectively. In the wind-farm problem, it reduces whole-domain velocity reconstruction error by 13.22% with only one high-fidelity training instance. Furthermore, under the architectures and training settings evaluated here, the mask-pretrained CNN outperforms the pretrained Transformer in full-field reconstruction. This advantage may reflect the benefits of convolutional inductive biases, such as locality and translational equivariance, for modeling fine-scale flow structures.

---


### 56. [Off the Record: Demystifying Multimodal Side-Channel Inference by Frontier Models](https://arxiv.org/abs/2612.29847)

**<font color=#1a73e8>作者：</font>** Yi Liu, Gelei Deng, Yutao Wu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The emergence of real-time AI assistants such as OpenAI's Skydive has raised privacy concerns about what AI can infer from everyday audio and video. Social media has been flooded with demonstrations of AI reading handwriting from pen movements, recovering typed text from keystroke sounds, and guessing phone passcodes without seeing the screen. In this technical report, we present an initial study of 90 publicly reported cases collected in the wild to understand the nature of these privacy risks and the evidence behind them. While many reported successes are based on a single trial, all the physical side channels observed in these cases have been documented in decades of security research. What makes these risks particularly concerning today is how easily they can be exploited. In some cases, a single prompt was sufficient for a general-purpose AI model to perform an analysis that previously required specialized knowledge. Our collection is publicly available at this https URL.

---


### 57. [An Efficient Fairness Analysis and Optimization-Aware Heat Stress Risk Forecasting System Using RSDML and EST-SATRON](https://arxiv.org/abs/2612.29857)

**<font color=#1a73e8>作者：</font>** Riddhi Tikoo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A physiological condition that occurs when the body can't efficiently regulate its temperature under excessive heat exposure is Heat stress; thus, its early prediction is essential. Yet, existing works didn't investigate whether the model's performance differed among children and adults, athletes and non-athletes, or individuals with varying BMI and fitness levels, causing biased risk predictions. Thus, this paper proposes a fairness analysis and optimization-aware Heat Stress Risk Forecasting (HSRF) system using Reinforcement State Diversity Maximization Learning (RSDML) and Echo State Temporal-Self-Attention Transfer-based Reservoir Optimized Network (EST-SATRON). Firstly, the heat stress data is collected, followed by pre-processing and feature extraction. Next, an OILGAT-based feature-interaction graph is constructed. Afterward, from the constructed graph, the graph attributes are extracted. Next, the extracted features from pre-processed data and the graph are provided as input to both hidden dynamic analysis using HSMEMM and demographic group formation using FCM. Subsequently, by using WSM, a PVI is computed from the grouped demographic data, followed by heat stress risk labelling using Fuzzy Rule (FR). Next, concerning the grouped demographic data, analyzed hidden dynamics outcomes, the computed PVI, and labelled data, the HSRF is performed using EST-SATRON, followed by explainability using SHADCP. Also, fairness analysis and optimization using RSDML is done appropriately. Lastly, cross-validation and testing are performed to evaluate model generalization and performance on unseen data. Thus, the proposed model forecasts heat stress risks with a lower MSE of 0.02107, surpassing existing models.

---


### 58. [Seeing Through Hands: Robust 3D Signer Face Reconstruction via Synthetic Occlusions and Visibility-Guided Temporal Attention](https://arxiv.org/abs/2612.29860)

**<font color=#1a73e8>作者：</font>** Shreya Kumar, Ronglai Zuo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Facial expressions play a vital role in sign language interpretation. Accurately reconstructing a signer's 3D face from a monocular video is therefore an important task, enabling downstream applications such as sign language generation with expressive 3D signing avatars. However, existing 3D face reconstruction methods fall short in this setting, as they are primarily designed for single images and degrade when hands occlude the face, a frequent occurrence during signing. We introduce a 3D face reconstruction method that plausibly recovers facial geometry under hand-over-face occlusions while producing temporally smooth reconstructions across video sequences. Our novel visibility-guided temporal transformer leverages per-frame visibility scores to govern cross-frame information sharing. In addition, we augment training data with synthetic occlusions to provide direct ground-truth supervision for occluded faces. Across three sign language datasets, our method outperforms state-of-the-art reconstruction baselines in temporal smoothness, particularly under heavy occlusion, while maintaining comparable landmark error and producing visibly more realistic reconstructions. Ultimately, our approach enables accurate 3D annotation of sign language data, advancing the generation of realistic signing avatars with meaningful facial expressions. Code and models will be publicly available to facilitate future research.

---


### 59. [AnyVIA: A Universal Visible-Infrared Adapter for UAV Perception](https://arxiv.org/abs/2612.29882)

**<font color=#1a73e8>作者：</font>** He Yao, Yujie Lu, Yisong Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision foundation models (VFMs) provide transferable representations. However, aerial visible-infrared (VI) perception benefits from jointly modeling the complementary cues present in visible and infrared imagery. Most VFMs are pretrained primarily on RGB data and are not explicitly optimized for such cross-spectral modeling. Pretraining a dedicated aerial VI VFM is constrained by the cost of collecting large numbers of cross-spectrally registered image pairs, while existing VI adapters are typically tied to particular encoders and tasks. We introduce AnyVIA, a 299K-parameter encoder-agnostic adapter that transforms and spatially upsamples frozen VFM features for aerial VI perception. AnyVIA is pretrained once and then reused in frozen form across heterogeneous VFMs and downstream tasks. For each modality, a Raw Guidance Encoder (RGE) derives attention queries and keys solely from the input image, while host features enter only as values. This design decouples AnyVIA's learned weights from the host feature. During pretraining, shared box prompts anchor both modalities to the same objects, while a directional consistency objective aligns refined feature directions with those of frozen host features extracted from corresponding higher-resolution crops. To provide dense supervision for cross-spectral representation learning, we further construct UAVRGBT235K, a pretraining resource for unmanned aerial vehicle (UAV) VI adaptation. It comprises 117{,}668 image pairs and 7.15 million automatically generated instance masks, substantially expanding the object-level annotations available for aerial VI pretraining. Across eight held-out UAV benchmarks spanning five perception tasks, the frozen AnyVIA yields improvements for diverse encoders. These results suggest that AnyVIA offers a scalable and reusable alternative to pretraining a dedicated VFM for aerial VI perception.

---


### 60. [Clustering based Pseudo Labeling Strategy for Class Incremental Unsupervised Domain Adaptation](https://arxiv.org/abs/2612.29888)

**<font color=#1a73e8>作者：</font>** Chorong Park, Hyunsoo Song  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Class-Incremental Unsupervised Domain Adaptation (CI-UDA) is a research area interested in adapting a model to an unlabeled target domain by leveraging labeled source domain data. Once target domain data is processed by the model, it becomes inaccessible, leading to catastrophic forgetting of previously learned classes. To address this, existing research employs prototypes to store target samples for continuous access. However, while prototypes mitigate this issue, they can also retain ineffective knowledge, hindering the learning of new classes, a problem known as `negative transfer.' Therefore, researchers in CI-UDA must balance retaining useful knowledge and improving training accuracy. We propose a novel pseudo-labeling approach called clustering-based pseudo-labeling (CPL) within the CI-UDA framework. Based on this approach, we implement a method named CPL-GMM which uses Gaussian Mixture Model (GMM) clustering. Our method is evaluated using the Office-Home-CI dataset across various transition scenarios, demonstrating its efficacy in improving overall training mean accuracy.

---


### 61. [Precision and Query Complexity in Approximate Verification](https://arxiv.org/abs/2612.29891)

**<font color=#1a73e8>作者：</font>** Rayne Holland, Jason Xue  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Interactive proofs allow a verifier to outsource computation to a untrusted prover. The verifier can confidently achieve this paradigm of asymmetry by testing the prover on random queries to an input function. Classical soundness proofs assume that these queries are answered exactly. However, in numerical applications, verifier queries are constrained to finite precision and are therefore approximations. This breaks classical soundness analysis.
The challenge for a verifier handling approximate information is that the error magnitude of an initially false claim can shrink through the execution of the protocol. To mitigate this challenge, the verifier has two courses of action. The verifier can either utilize queries with higher accuracy or ask more queries. This exact trade-off is the object of study in this work.
We study the verification of the Boolean average of a polynomial in \(n\) variables. The verifier has oracle access to the input polynomial. Oracle queries have absolute error at most \(2^{-b}\) and the oracle query domain is restricted to either the complex disk $\overline{\mathbb D} = \{z\in\C:|z|\le1\}$ or the real interval $I=[-1,1]$. For \(K\in\{I,\overline{\mathbb D}\}\) and \(1\le\lambda\le n\), we show that the least precision required for a single oracle query with perfect completeness and soundness error at most \(2^{-\lambda}\) is \[
b=\beta_K n+O(\sqrt{n\lambda}), \] where \(\beta_{\overline{\mathbb D}}=1\) and \(\beta_I=2\log_2(1+\sqrt2)\). Significantly, at soundness error \(1/3\) and precision \(b=2n\), a single oracle query suffices on the complex disk \(\D\), whereas every interactive protocol with oracles restricted to the real interval \(I\) requires exponentially many queries. More generally, for a precision deficit \(m=(n\beta_K-b)_+\), the optimal query count \(Q_K(n,b)\) satisfies \(\log(1+Q_K(n,b))=\Theta(1+m^2/n)\).

---


### 62. [TREFIN: Interpretable Financial Forecasting through Typed State Dynamics](https://arxiv.org/abs/2612.29895)

**<font color=#1a73e8>作者：</font>** Hongwei Ma, Junbin Gao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An interpretable financial forecast should expose the measurable state on which it depends. We introduce TREFIN (Typed Relational Evolution for Financial Forecasting), a probabilistic framework that links asset concepts, residual dependence, and market conditions through an observed-factor measurement procedure. Concepts and a signed residual graph evolve jointly, with distinct propagation rules for directional and risk-like quantities. Future measurements supervise the predicted states, which provide the sole information interface to an asymmetric, heavy-tailed return decoder. A system-level theorem establishes invariant state domains, distributional validity, finite-horizon error propagation, and a conditional downside-scale response. Explicit five-step bounds quantify local state and distributional sensitivity under stated perturbation and transition-defect budgets. On the 32-asset FinMultiTime panel, learned concept trajectories reduce aggregate mean absolute error relative to persistence in all 15 fold-lead comparisons. Return-score differences depend on the benchmark and period under matched validation-only mean calibration. Carrying the initial graph forward gives more accurate forecasts of the measured graph than the learned updates.

---


### 63. [CloudCover: Enforcement of Multi-Hop Network Connections in Microservice Deployments](https://arxiv.org/abs/2612.29902)

**<font color=#1a73e8>作者：</font>** Dalton A. Brucker-Hahn, Wang Feng, Shanchao Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Microservices have emerged as a strong architecture for large-scale, distributed systems in the context of cloud computing and containerization. However, the size and complexity of microservice systems have strained current access control mechanisms. Intricate dependency structures, such as multi-hop dependency chains, go uncaptured by existing access control mechanisms and leave microservice deployments open to adversarial actions and influence. This work introduces CloudCover, an access control mechanism and enforcement framework for microservices. CloudCover provides holistic, deployment-wide analysis of microservice operations and behaviors. It implements a verification-in-the-loop access control approach, mitigating multi-hop microservice threats through control-flow integrity checks. We evaluate these domain-relevant multi-hop threats and CloudCover under existing, real-world scenarios such as Istio's open-source microservice example and under theoretic and synthetic network loads of 10,000 requests per second. Our results show that CloudCover is appropriate for use in real deployments, requiring no microservice code changes by administrators.

---


### 64. [The Hub Is Not a Neutral Relay: What Commercial Matter Ecosystems Do With Administrative Authority](https://arxiv.org/abs/2612.29906)

**<font color=#1a73e8>作者：</font>** Kevin Desai  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Matter places every hub a user pairs inside the device's trust boundary: the hub holds fabric credentials and issues authenticated commands, so for a lock it can open a door. Certification tests conformance; it does not ask whether a hub should hold that power, and nothing requires a hub to give it up. We ask what commercial ecosystems do with that authority, and whether a device can keep full interoperability with the hub outside its trust boundary, at a cost acceptable on constrained silicon. The specification's interfaces answer only half of the first. A controller can read who its co-administrators are, but not what they may do: the device withholds their privilege and authentication mode. Reading the device's own storage instead, we measure two ecosystems, which differ in whether a removal is delivered at all. One defers it and applies it about forty seconds after the device is reachable again. The other holds two fabrics under separate certificate roots, only one of which its application ever names. Removed while the device was unreachable, once through each of its two removal options, it revoked neither fabric; both were still present when we last looked, at 71.8 hours. Removed while reachable, it revoked the named fabric and kept the unnamed one in all four trials. In the two trials we checked, the unnamed fabric still held full administrative privilege, though we never saw it used. Either way, the application reported the device removed. Authority also survives a complete change of Thread network, relayed by a border router belonging to a different administrator, so network isolation does not reduce privilege. We give the device a control path alongside the standard clusters rather than replacing them; a hub can delay commands on it but not forge them. It costs 20,212 bytes of flash and 3,584 bytes of RAM on an nRF52840 already 79.8% full, and about 40 ms per command.

---


### 65. [Bounding the Illusion: A Formal and Empirical Account of Precision Inflation, Reproducibility, and Robustness in Provenance-Based Intrusion Detection](https://arxiv.org/abs/2612.29907)

**<font color=#1a73e8>作者：</font>** Oussama Benreskallah, Hamida Seba, Walid-Khaled Hidouci 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Provenance-based intrusion detection systems often report precision above 0.90 on DARPA benchmarks. Many detectors identify attacks only after they have propagated through the system, so their alerts may point to nearby nodes rather than the attack node itself. Several studies therefore consider a detection correct if it falls within two hops of a ground-truth attack node. This paper investigates the impact of this evaluation convention on reported detection performance. We derive a distribution-free bound on precision inflation under two-hop matching: the inflation factor is always at least one, and is bounded above by the mean size of the two-hop neighborhood around a ground-truth attack node, divided by the detector's recall, with no assumption needed about how attack nodes are distributed in the graph. We also evaluate four intrusion detectors under both two-hop matching and strict node-level matching to quantify the difference between the two protocols in practice. We further examine the consistency and reproducibility of existing evaluation practices. We identify five labeling conventions that prevent direct comparisons across studies, and conduct an independent reproducibility audit of eight recent systems; none could be fully reproduced, and the obstacles fall into four categories. Finally, we assess detector robustness against attacks that preserve the intrusion itself while modifying its surrounding context. All tested detectors are vulnerable. These results highlight three limitations in provenance-based intrusion detection evaluation: metric inflation, limited reproducibility, and insufficient robustness. We introduce RIGOR, a checklist that makes these limitations explicit and supports more reliable comparisons across systems.

---


### 66. [Physics Informed Neural Surrogate of Henon Heiles Dynamics for QKD Assisted Pseudo-Random Number Generation and Its Application to Cross Image Encryption](https://arxiv.org/abs/2612.29908)

**<font color=#1a73e8>作者：</font>** Subhadip Rana, Arinjay Bhowmick, Abhipsa Paul 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Random numbers play a critical role in cryptography and are essential for ensuring the security of consumer multimedia data, including digital images and videos. Recently, artificial neural networks (ANNs) have been adopted for pseudo random sequence generation due to their ability to capture nonlinear dynamic. However, in ANNs, the learning process depends only on the data. Physics Informed Neural Networks (PINNs) provide a framework for incorporating physical knowledge into the learning process. This work investigates whether a learned PINN model can capture the chaotic characteristics of the Henon Heiles system to serve as a pseudo-random number generator and its application to multi image cross encryption. In this approach, we employ a PINN whose initial weights and bias are deterministically generated, which provides an additional layer of security to the proposed scheme. It is trained by minimizing the Hamiltonian equations and an energy conservation loss. After training, the learned network's phase space dynamics are numerically integrated using the fourth order Runge Kutta algorithm to generate the required pseudo random numbers for image encryption. The secret initial state and the shuffling parameters of every encryption stage are derived from a quantum key distribution (QKD) master key and a per image nonce using SHAKE256. The generated random sequence is evaluated using NIST, autocorrelation, and 0 1 tests. The encryption performance is evaluated using entropy, histogram, NPCR, UACI, correlation, PSNR and SSIM.

---


### 67. [Compiling Natural Language Governance into Executable Enforcement Systems for AI Agents](https://arxiv.org/abs/2612.29911)

**<font color=#1a73e8>作者：</font>** Sadat Shahriar, Chao Shang, Wanyu Du 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agentic autonomy must remain within organizational, safety, privacy, and operational constraints while in production. As policy decisions may depend on various surfaces of the agent environment, e.g., tool arguments, user attributes, session state, and semantic signals derived from agent inputs or outputs, natural-language instructions or direct policy-to-code translation alone are inadequate for reliable governance enforcement. We present an environment-aware framework that first constructs policy-relevant agent environments and generates natural-language governance policies over them. Given a policy and its environment, our compiler then builds the information needed for enforcement and translates the policy into executable Cedar, a formal authorization language to write policies. Across 20 domains and 12k policies, our framework achieves 98.9\% schema-valid compilation and 92.6\% closed-loop authorization accuracy and shows that reliable agent governance depends on grounding policies in the runtime environment in which they are enforced.

---


### 68. [A Cold-Start, Regime-Aware Workflow for Time-Series Decomposition](https://arxiv.org/abs/2612.29912)

**<font color=#1a73e8>作者：</font>** Rajiv Sambasivan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Finding smooth variance components in a time series is a common step in time series analysis. Analysts often assume that such trend or periodic structure exists and decompose the raw data without first verifying that assumption; a plausible component can then be retained even when the underlying variation is stochastic, with consequential effects on model selection and interpretation. This paper presents \pkg{tseda}, an exploratory workflow for a human analyst examining an unfamiliar, regularly sampled univariate series. \pkg{tseda} tells the analyst whether smooth underlying structure is supported and decomposition is warranted. If decomposition is appropriate, it proceeds with the decomposition. When the analysis indicates stochastic persistence or noise, it directs the analyst instead toward methods suited to those processes.
This paper presents a systematic evaluation of the workflow using real-world dataset assessments and simulation studies. The real-world datasets are curated benchmark inputs with expectations that are independently documented, domain-supported, or prespecified for the benchmark. The ten agreement results measure agreement with that curated benchmark, not universal process-identification accuracy or ten independently verified process truths. The simulation studies deliberately include edge cases that expose workflow vulnerabilities. The software uses reasonable default thresholds, which can be refined for a specific use case. These thresholds are not universal. Vulnerability calibration should therefore follow the same application-specific approach: it is not possible to provide universal vulnerability calibration, and users can apply the methods illustrated in this paper to characterize behavior for their intended application.

---


### 69. [ASPIRE: A Weight-Space Programming System via Generalized Schur-Complement Absorption](https://arxiv.org/abs/2612.29914)

**<font color=#1a73e8>作者：</font>** Ziyang Huang, Xuan Yang, Yubin Guo 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We propose ASPIRE, a mathematical framework for weight-space programming that uses the Schur complement to uncover and exploit functional redundancy in pretrained neural networks. Deep neural networks have long been regarded as black boxes, with their learned capabilities distributed and entangled across millions or billions of parameters. Even with full access to their weights, it remains difficult to determine where a new behavior can be written, how the corresponding weights should be modified, and how existing capabilities can be preserved. Our key insight is that even fully active neurons can be functionally redundant when their collective contribution can be reconstructed by other neurons. Building on this observation, we develop Generalized Schur-Complement Absorption (G-Schur), which quantifies the cost of vacating selected neurons and computes compensatory weight updates that minimize reconstruction error under a specified local objective. By accounting for downstream sensitivity and propagating compensation across layers, G-Schur provides a constructive mathematical approach to reorganizing dense neural networks and releasing localized programmable capacity. The vacated neurons can be removed for compression or repurposed to implement new computations. Through conditional activation and cross-layer signal routing, ASPIRE further enables the direct programming of context-dependent behaviors within existing network architectures. We demonstrate ASPIRE in 21 experiments and the results reveal a fundamental connection between compression and programming: the functional redundancy that allows a neural network to become smaller also provides the capacity to acquire new functions.

---


### 70. [Decision-Aware Bayesian Active Learning with Strictly Proper Scores](https://arxiv.org/abs/2612.29920)

**<font color=#1a73e8>作者：</font>** Lan Du, Xiangwen Yang, Jianping Gou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A label that substantially improves a probability estimate may leave the preferred action unchanged. How should a Bayesian active learner value a smaller improvement that changes the decision? We introduce DUSAL for classification with a finite set of actions and a specified utility for each action and outcome. DUSAL-Hard adds normalized Bayes value to the potential of a strictly proper score. The resulting score penalizes misreported probabilities in expectation by the sum of predictive divergence and scaled decision regret. Within the stated convex class, this identity determines the augmentation up to affine terms. Under exact Bayesian updating, the value of a label separates into expected predictive improvement and the expected value of acting on the new information. DUSAL-Soft can also distinguish updates that leave the preferred action unchanged. In controlled finite models, these mechanisms reduce decision regret and expose a trade-off with probability accuracy. On five public medical classification tasks, utility changes which labels are selected. Neither variant shows a cost reduction over the matched predictive rule, BEMPS, that survives Holm correction. Diversifying batches reduces cost for both Hard and BEMPS on three of four tasks. One of these tasks involves text, and its reconstructed split contains duplicate sentences across training and test sets. The results distinguish changes in label selection from improvements in decisions.

---


### 71. [From Discovery to Mastery: Reallocating the Replay Budget in Massively Parallel Reinforcement Learning](https://arxiv.org/abs/2612.29924)

**<font color=#1a73e8>作者：</font>** Guozheng Ma, Qi Zhao, Lu Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Massively parallel interaction makes rare successful behavior available for learning, yet discovering these behaviors does not ensure that a policy learns to reproduce them. We identify a discovery-mastery gap: policies learn to reliably reproduce discovered high-quality behaviors only after substantial delays or fail to do so within the training budget. We find that increasing the replay share of successful experience can accelerate learning and enable task success without increasing interaction or update budgets, suggesting that insufficient exposure to such experience contributes to this gap. Motivated by these findings, we propose return-guided reallocation of the replay budget (REAP), a generic sampling mechanism that mixes a base sampling distribution with one proportional to positive centered return-to-go. Its return-based scores are computed once from observed rewards when each episode ends and remain fixed as training proceeds. Across 48 control tasks, REAP enables learning on challenging sparse-reward tasks where baselines struggle and substantially improves sample efficiency on the remaining tasks.

---


### 72. [Learning Beyond the Endpoints: Benchmarking and Learning Transition-State-Informed Reaction Representations](https://arxiv.org/abs/2612.29929)

**<font color=#1a73e8>作者：</font>** Chaolong Wang, Tong Qiu, Shuquan Ye  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Representation learning is central to machine learning for chemistry, yet learning from reactant and product structures alone leaves information about the intervening transformation underexplored. We investigate how much transition-state (TS) information benefits reaction representations and how these benefits can be used when only reactant and product structures are externally supplied at deployment. We introduce Transition-State-Informed Representation Learning (TSIRL), a benchmark and learning framework for measuring the direct predictive value of reference TS structures and evaluating two endpoint-conditioned deployment strategies. The benchmark comprises four audited reaction datasets with aligned reactant, product, and TS structures, fixed partitions, and five evaluation metrics for reaction barrier prediction. We examine two ways to reuse a shared molecular encoder trained on reactants, products, and reference TS structures with barrier supervision. Encoder transfer adapts the encoder within an RP predictor; generated-TS prediction uses an existing generator to supply the TS input to the frozen RPTS predictor. Across four datasets and six encoders, direct TS access and encoder transfer both reduce mean MAE, although transfer gains are smaller and their statistical support varies. On the Grambow grouped-random and unseen-family test splits, both React-OT and TS-DFM yield lower mean MAE than encoder transfer for all six encoders. The two strategies provide different ways to exploit TS-informed learning under endpoint-conditioned deployment.

---


### 73. [AdaBAT: Scene-Adaptive Behavior-Aware Temporal-Visual Modeling for Generalizable Long-Term Viewport Prediction in 360° Videos](https://arxiv.org/abs/2612.29934)

**<font color=#1a73e8>作者：</font>** Peiyang Chen, Huadi Zhu, Dong Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-term viewport prediction is essential for improving the transmission efficiency and viewing experience of 360° video. However, existing methods rely heavily on the training scenes and degrade dramatically on new videos and datasets. Removing this reliance, in turn, typically sacrifices accuracy on seen videos. To resolve this trade-off, this paper proposes AdaBAT, a scene-adaptive and generalizable method for long-term viewport prediction. Specifically, AdaBAT learns transferable head-eye behavioral patterns and exploits scene position information only in familiar scenes. At the representation level, viewer-centric coordinates decouple behavior and content modeling from absolute scene positions. A Preference Graph Encoder and a Physics-Inspired Behavior-Modulated Visual Attention module then characterize user preferences and visual attention, respectively. At the decision level, a Content Familiarity Estimator measures content familiarity without supervision. Guided by this familiarity and the prediction horizon, an Adaptive Prediction Head fuses predictions made in relative and absolute coordinates. For unfamiliar scenes, it further determines the final output by maximizing the expected viewport overlap. Comprehensive evaluations show that AdaBAT outperforms seven representative methods in long-term accuracy under unseen-video and cross-dataset settings. Meanwhile, it maintains its accuracy on seen videos and delivers real-time inference. Ablation studies further verify the effectiveness of each module. Code is available at this https URL.

---


### 74. [Multimodal Fusion on the Boolean Lattice: From Local Context Dependence to Global Higher-Order Interactions](https://arxiv.org/abs/2612.29940)

**<font color=#1a73e8>作者：</font>** Yiwei Qu, Lingqi Zhang, Xiaorou Zheng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In multimodal fusion, a modality's marginal contribution can depend on the combination of modalities already present, which defines its context. Viewing fusion as a vector-valued set function over modality subsets shows that this context dependence is equivalent to interactions of order two or higher. We therefore develop a formulation of multimodal fusion on the Boolean lattice of modality subsets, capturing global higher-order interactions by structuring local context dependence. Building on this formulation, we introduce LatFuse, which constructs fused representations for each subset of modalities in a bottom-up manner on the Boolean lattice, using single-modality extensions as reusable units for fusion. Across four benchmarks comprising three or four modalities and spanning multiomics classification, sentiment analysis, and semantic segmentation, LatFuse outperforms the strongest baselines on all task metrics. By constructing every subset state, LatFuse can infer directly on sublattices and is more robust than the baselines under most missing-modality conditions. On synthetic tasks, LatFuse largely recovers the known interaction orders, supporting analysis of higher-order interactions.

---


### 75. [Machine Learning-Based Physics-Guided Spectral Fusion for Glacier Detection Using Landsat-8 Imagery](https://arxiv.org/abs/2612.29946)

**<font color=#1a73e8>作者：</font>** Nafisah Nubah, Rafat Hossain, Jegopsn Metallic 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monitoring glaciers in polar regions is essential for understanding cryosphere dynamics and sea-level rise. However, satellite-based glacier segmentation remains challenging because of seasonal variation, atmospheric effects, and spectral similarities between glacier ice and other land-cover types. Progress is also limited by the scarcity of large annotated datasets representing heterogeneous polar environments. We propose a physics-informed spectral-fusion method for glacier segmentation. It incorporates Autonomous Spectral Index Fusion Selection (ASFS), which evaluates candidate spectral-index combinations to identify an effective fusion for distinguishing glacier from non-glacier surfaces. On held-out Greenland spatial blocks, the method achieves 0.786 precision and 0.894 recall; its predicted glacier-positive proportion (2.73%) is close to the 2.40% ice proportion in the Greenland Ice Mapping Project (GIMP) reference. It also achieves an F1 score of 0.881 on the expert-annotated DL4GAM Alpine test set. We apply the method to Landsat 8 imagery over West Greenland to generate the Greenland Glacier Physics-Informed Pseudo-Labeled Dataset (GG-PILD). The dataset contains 40,836 patches of 256 x 256 pixels from summer and winter composites for 2015 and 2020. Each patch includes a binary glacier pseudo-label, a continuous fusion score, and a valid-data mask. To assess the annotations' utility, we train UNet and SegFormer models, which achieve F1 scores of 0.991 and 0.955, respectively, against fusion-derived labels on held-out summer patches. These results demonstrate the method's potential for large-scale automated glacier annotation and the utility of its pseudo-labels for downstream segmentation. The code is publicly available.

---


### 76. [HeLi-Loc: Heterogeneous LiDAR Global Localization for Autonomous Driving Systems](https://arxiv.org/abs/2612.29948)

**<font color=#1a73e8>作者：</font>** Ziyue Wang, Chenghao Shi, Junpeng Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> LiDAR-based localization is a fundamental capability for autonomous driving systems. End-to-end LiDAR localization methods have emerged as a promising paradigm, as they directly regress vehicle poses from raw LiDAR scans without relying on pre-built maps or extensive storage. Among these, Scene Coordinate Regression approaches have recently achieved notable success by regressing per-point world coordinates instead of predicting global poses directly, thereby effectively arrowing the domain gap and improving localization accuracy. However, despite their progress, existing SCR methods generalize poorly to heterogeneous LiDAR sensors, as they must simultaneously memorize scene structures and extract sensor-agnostic features. To address this, we propose HeLi-Loc, which, to the best of our knowledge, is the first end-to-end localization framework specifically designed for heterogeneous LiDAR generalization in autonomous driving scenarios. Our framework integrates a pre-trained heterogeneous LiDAR place recognition module into an end-to-end pipeline to perform preliminary segment-level scene classification, which, in conjunction with a heterogeneously trained local feature backbone, yields substantial improvements in cross-sensor localization performance. We further design a continuous supervision strategy for segment classification that enhances the network's robustness against classification ambiguities near segment boundaries. In addition, we introduce a dense enhancement architecture featuring a sparse-to-dense regression mechanism, which supplies rich and reliable scene point candidates for pose estimation. Extensive experiments on a heterogeneous LiDAR dataset demonstrate that our method significantly outperforms existing approaches. Notably, our method also achieves stateof-the-art performance under homogeneous settings, confirming its broad applicability.

---


### 77. [Speckle, Looks, and Coherent Nuisance: The Sample Complexity of Learning from Coherent Wireless Measurements](https://arxiv.org/abs/2612.29951)

**<font color=#1a73e8>作者：</font>** Shuntian Zheng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Millimeter-wave radar senses human pose through information that is heterogeneous across body parts, intermittent across frames, and erased by the pose itself through occlusion. An estimator trained on such data borrows the parts that it cannot measure from the training prior, and when the population changes while the sensor does not, the change reaches these parts through two channels: the shrinkage bias of the visible parts, propagated through the conditional prior, and a change of the conditional prior itself. For Gaussian priors, the propagated bias is unavoidable in the minimax sense without target data, and its minimax regret is the product of a propagation factor of order ({\sigma}2)\b{eta}J , where \b{eta}J < 2 is the lower-tail exponent of the information and {\sigma}2 the noise level, and an estimation factor of order 1/N in the number of unlabelled target observations; halving it costs either twice the target data or 3.01/\b{eta}J dB of signal-to-noise ratio. Under self-masking erasure, a further component, the price of self-masking, depends on neither. The same information profile sets the Bayes risk, which decays as {\sigma}2 min(\b{eta},mT,1) in terms of the lower tails of the pose-dependent gain and of the scintillation over T looks. Exact Bayes computations on real poses reproduce these rates, and on two public mmWave datasets trained networks apply the source conditional prior to their own visible estimates, with an excess risk that grows with the noise level at a rate comparable to that of the risk.

---


### 78. [EnactPhys: Executing Evolving Physical Processes in Video Diffusion](https://arxiv.org/abs/2612.29952)

**<font color=#1a73e8>作者：</font>** Zhaoyi Zhang, Sitong Fang, Jiayi Zhou 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Physical control in video generation requires translating user-specified parameters into corresponding motion responses. These responses arise through an evolving physical process in which parameter effects depend on the current state. Existing parameter-conditioning approaches leave this intermediate process largely implicit. Motivated by this task structure, we introduce EnactPhys, a video diffusion architecture for state-mediated physical-process execution. In our rigid-body instantiation, object states evolve through parameter-conditioned updates and inter-object interactions. We also introduce PhysDelta, a benchmark that jointly measures the accuracy and selectivity of physical control in simulation and matched real-world experiments. EnactPhys leads all four PhysDelta control metrics, improving over the strongest baseline for each metric by 15.0%--37.7%, while maintaining competitive video quality and physical plausibility. It achieves the highest Verified Score on Physics-IQ (Solid Mechanics) among the evaluated methods, and ranks first in Invariance Score and second in Dynamical Score on MORPHEUS. State intervention experiments further show that learned state transformations transfer to held-out inputs and steer generated motion toward that induced by the target parameters, while keeping the original physical parameters fixed. Project page: this https URL.

---


### 79. [Evaluating Tranquillitatis in Omega-1B: Whole-Book Prediction and Exact Recall with 2 KiB of State per Stream](https://arxiv.org/abs/2612.29956)

**<font color=#1a73e8>作者：</font>** Yide Lin, WhiteMoonsoil Omega-Lab Research Team  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We evaluate whole-book prediction and exact recall in Omega-1B, which retains 2 KiB of history per stream. Between 2 billion and 10 billion continuation targets, pooled loss fell from 2.71052 to 2.33277 bits per byte (BPB) on 100 PG-19 test books and from 2.72016 to 2.33394 on 24 screened books. Every book improved. On 1,283 reserved LAMBADA examples, exact completions rose from zero to one. The last 32 tokens sufficed for that answer. Changing a digit 4,096 tokens before a query altered the output distribution in all 144 synthetic pairs. The later model answered both versions correctly in zero pairs on its own and 112 pairs with explicit records. In a separate comparison, six models with about 2.55 million parameters each saw the same 524,288 training targets. On 192 new documents, Omega and RWKV-7 had the two lowest pooled BPB values (2.6121 and 2.6532).

---


### 80. [Canvas-VLN: From Future Plans to Execution-Grounded Memories for Vision-Language Navigation](https://arxiv.org/abs/2612.29957)

**<font color=#1a73e8>作者：</font>** Hansheng Liang, Junyuan Liang, Yakun Fang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Vision-and-Language Navigation (VLN) requires an agent to make long-horizon, closed-loop decisions in continuous environments by following natural-language instructions. Existing trajectory-based approaches typically treat trajectories as disposable action outputs, while representing historical context using sequences of raw observations or textual action chunks. Consequently, future planning and past execution experience reside in different representation spaces. We present Canvas-VLN, a unified canvas-trajectory navigation framework in which pixel trajectories serve three roles: supervision targets, online plans, and navigation memory. The model predicts a future pixel trajectory on the current navigation canvas, and a local controller executes a short prefix of the predicted trajectory. The waypoints actually traversed by the agent are then reprojected onto historical anchor images to construct a Gated Execution-Trajectory Memory. This memory adaptively commits local trajectory segments according to visibility, waypoint budget, and turning events, while explicit turn states connect consecutive historical anchors. It thereby maintains a long-horizon, execution-grounded navigation context under a fixed visual-memory budget. Canvas-VLN thus establishes a predict-execute-write-back loop, in which a predicted future trajectory becomes historical trajectory evidence after execution and subsequently informs the next planning step. Trained solely on the official R2R-CE and RxR-CE navigation demonstrations, without additional training data or DAgger augmentation, Canvas-VLN achieves a Success Rate (SR) of 53.83% on R2R-CE Val-Unseen and 60.56% on RxR-CE Val-Unseen, establishing a new state of the art on RxR-CE among methods trained exclusively on task-specific navigation data. Project page: this https URL

---


### 81. [CoWM-Forecast: A Collaborative Occupancy World Model for Dynamic 4D Scene Forecasting](https://arxiv.org/abs/2612.29959)

**<font color=#1a73e8>作者：</font>** Jingliang He, Xiongwei Zhao, Hanye Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Occupancy world models (OWMs) forecast future 3D semantic occupancy grids over time by propagating latent states from an ego vehicle's observation history. However, ego-only forecasting is fundamentally observation-bounded: occluded or out-of-range scene elements cannot be reliably predicted even when they are visible to neighboring connected automated vehicles (CAVs). To address this gap, we propose CoWM-Forecast, a collaborative occupancy world model for communication-constrained 4D occupancy forecasting. CoTokenizer compresses dense semantic occupancy grids into discrete bird's-eye-view (BEV) token maps using a codebook shared across CAVs, enabling neighboring CAVs to transmit only compact token indices. CoFormer then performs collaborative latent forecasting through a Cross-Agent Context (CAC) Encoder and a Spatio-Temporal Propagation (STP) Decoder. The CAC Encoder aggregates pose-aligned current token representations from neighboring CAVs, while the STP Decoder leverages current and historical collaborative evidence to forecast future ego-centric occupancy states. Experiments on Co3SOP and CoHFF show that CoWM-Forecast consistently outperforms both single-vehicle world models and the multi-vehicle forecasting baseline given ground-truth future ego trajectories. Compared with the state-of-the-art occupancy forecasting baseline, CoWM-Forecast achieves relative improvements of 9.17% and 12.52% in semantic mean intersection over union (mIoU) averaged across the 1-, 2-, and 3-second forecasting horizons on Co3SOP and CoHFF, respectively. At the 3-second horizon, the corresponding relative improvements are 9.86% and 13.72%, respectively.

---


### 82. [SpadeTS: Stable Pattern-Guided Delay Estimation for Multivariate Time Series Forecasting](https://arxiv.org/abs/2612.29960)

**<font color=#1a73e8>作者：</font>** Binqing Wu, Wanghui Qiu, Xinyi Fu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multivariate time series forecasting underpins applications ranging from traffic flow prediction and energy management to air quality monitoring. Accurate prediction requires modeling not only the strength of dependencies among variables, but also the delays at which these dependencies take effect. Existing methods, however, often estimate delay effects from instantaneous observations, overlooking the stable structures that govern how delays emerge and persist over time. To address this limitation, we propose \textbf{SpadeTS}, a stable pattern-guided delay estimation framework that models delay effects by explicitly incorporating inter-variable propagation structures and intra-variable periodicity. Specifically, we introduce two modules: a \textbf{Propagation Delay Graph}, which identifies sparse and pair-specific lags across variables and adaptively models their signed effects; and a \textbf{Periodic Delay Bias}, which partitions the input according to periodic structure and applies a learnable cyclic delay kernel to capture intra-variable delays from local temporal proximity and periodic recurrence. Comprehensive experiments on 10 datasets demonstrate the effectiveness of SpadeTS, showing an average MSE improvement of 10.44\% over the strongest baseline.

---


### 83. [FIRE: Adapting Referring Video Object Segmentation to Egocentric Videos via FIlter-REfine](https://arxiv.org/abs/2612.29975)

**<font color=#1a73e8>作者：</font>** Keshen Zhou, Zhuqiang Lu, Yu Luo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Referring Video Object Segmentation (RVOS) models achieve strong performance on exocentric videos but suffer substantial performance degradation in egocentric videos. We find that this degradation largely stems from distinct temporal patterns in the two settings: while target objects tend to remain continuously visible with smooth changes in appearance and position in exocentric videos, they frequently disappear and reappear with abrupt changes in egocentric videos. RVOS models tend to produce false-positive predictions when targets disappear and inaccurate segmentation masks when they reappear. Mainstream RVOS models exploit temporal information primarily through memory banks, which retain model predictions on selected frames as references to guide segmentation throughout the video. The volatile temporal patterns of egocentric videos place great demands on reference quality. To track and segment target objects amid abrupt changes across frames, we need references that not only contain reliable predictions but also provide effective guidance across substantial temporal changes. Motivated by this insight, we propose FIRE (FIlter--REfine), a framework that adapts RVOS models to egocentric videos by improving reference selection at test time. FIlter leverages target-presence information encoded in vision-language aligned features to exclude frames where the target is likely absent. REfine further identifies suitable references among the remaining candidates by evaluating bidirectional propagation consistency. With such references, RVOS models can better suppress false-positive predictions during target absence and accurately recover the target upon its reappearance, thereby substantially improving performance in egocentric scenarios.

---


### 84. [Masked Video-Action Prediction](https://arxiv.org/abs/2612.29977)

**<font color=#1a73e8>作者：</font>** Zihan Jin, Dongze Ye, Shawn Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Actions are not merely conditions of a world model; they are part of the world being modeled. Today's latent world models learn a single mapping: given the current frame and an action, predict the next frame. Inferring the action behind a transition then needs a separate inverse dynamics model, and planning needs a policy head or thousands of sampled rollouts. We introduce the Video-Action Joint Predictor (VAJP), which writes a trajectory as one interleaved sequence of frames and actions and trains a single bidirectional Transformer to fill in whatever is masked. Masking the future gives forward prediction, masking the actions gives action inference, and keeping only the start and the goal gives planning: one model, different masks. Planning thus becomes masked inference rather than search. Naive joint training, however, collapses into action blindness: the model predicts frames accurately while its predictions become insensitive to the actions. We identify two causes of this collapse and eliminate both with block-span masking and visual-only regularization. The resulting 1.15M model plans in a single 1.8 ms forward pass without CEM, and this search-free plan already beats the CEM planners of matched and larger baselines on 3D Cube (76-78% vs. at most 66%) and on a Navier-Stokes fluid task (98% vs. 74%); when more accuracy is needed, the same plan warm-starts CEM. Overall, VAJP beats a matched forward-only predictor on three of four core domains and outperforms the 17x larger DINO-WM by 11% on average. It reaches 94% under a moving camera and 100% under brightness and noise shifts, and, trained from raw pixels with the same ViT-Tiny encoder as LeWM at less than half its size, beats LeWM on both tested domains.

---


### 85. [Is It the Brain or the Scanner? Virtual Rescanning Audits AI-Based Autism Diagnosis Across Hospitals](https://arxiv.org/abs/2612.29984)

**<font color=#1a73e8>作者：</font>** Parham Shafie, John Cumby, Matthew Hamilton  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Would an AI model give the same prediction if another hospital scanned the same person? Accuracy alone cannot answer this question. We address this in three ways. First, Riemannian virtual rescanning (RVR) simulates each participant's scan at every other hospital, using parallel transport between hospitals' average connectivity matrices. Second, the Hospital Flip Rate (HFR), a label-free measure, is the percentage of participants whose prediction changes (flips) at least once. Third, RVR training gives each participant's original and virtual scans the same label to encourage consistent predictions. For autism (ABIDE I, 20 sites), baseline accuracy was 69.7%, yet 30.9% of participants had a flip. For attention-deficit/hyperactivity disorder (ADHD-200, 7 sites), accuracy was 60.5% and the HFR 35.9%. Harmonization with Maximum Independence Domain Adaptation (MIDA) reduced these rates by 43% and 90%. On ABIDE, adding RVR training lowered the HFR from 17.6% to 15.0% at equivalent accuracy, a further 15% reduction (corrected $p=0.04$) that more than halved the baseline rate. On ADHD-200, MIDA alone reduced the HFR to 3.5%, a benefit that accuracy alone did not reveal. With so few flips remaining, RVR training provided no further improvement. In simulation, virtual and ground-truth rescans agreed on flips for 94% of participant-hospital pairs.

---


### 86. [R3DBridge: Structured-Latent Bridge for 3D Restoration](https://arxiv.org/abs/2612.29992)

**<font color=#1a73e8>作者：</font>** Haorui Ji, Hongdong Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce R3DBridge, the first bridge framework over the full structured latent (SLAT) representation space, adapting a pretrained image-to-3D generator for unified 3D restoration. Generators like TRELLIS build a textured asset by sampling a structured latent from noise in two stages, first a sparse voxel structure and then a per-voxel latent. Yet we often already hold such an asset in degraded form and want to polish it rather than make a new one. Instead of regenerating the target from noise and treating the input as a side condition, R3DBridge starts from the input and transports it across both stages, each bridge initialized from the pretrained generator so its prior carries over. A degraded asset is not a valid SLAT source, so we propose several designs to build an on-manifold latent source, including a light encoder adapter, an active-voxel confidence, and a neutral code for the voxels the input never covers. Trained jointly across completion, denoising, and super-resolution, a single R3DBridge model recovers geometry and appearance jointly, outperforming both prior task-specific methods and same-backbone baselines that regenerate the target rather than transport the input.

---


### 87. [FIRE: Failure-Informed REcovery Post-Training for Real-Time Visual Combat](https://arxiv.org/abs/2612.29995)

**<font color=#1a73e8>作者：</font>** Ruilin Tang, Shaoguo Wen, Jiahuan Xu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-time visual combat exposes a mismatch between how human demonstrations are collected and where a learned policy needs supervision. Expert data are typically collected open loop and emphasize successful trajectories, leaving policy-induced failure states underrepresented. As the policy evolves, these deficiencies also shift, making additional generic demonstrations increasingly inefficient. We argue that post-training should instead close the loop between policy experience and human data acquisition, using rollout failures to determine what should be demonstrated next. We introduce FIRE: Failure-Informed REcovery Post-Training, a closed-loop framework that turns the policy's evolving failures into a curriculum for human supervision. A multimodal coach translates recurring failures into actionable recovery requests. The resulting demonstrations are organized in a recovery library and retrieved according to the encountered failure modes during subsequent supervised updates, while rollout feedback supports critic-free policy optimization and selective replay. Across seven Black Myth: Wukong bosses and two character configurations, FIRE improves normalized Boss HP Reduction over supervised fine-tuning (SFT) on all 14 boss-configuration pairs and Win Rate on 13. Under an equal additional demonstration-video budget, FIRE achieves higher final HP Reduction on all three controlled encounters than either additional successful demonstrations or Static recovery targeting only the initial SFT policy's failures. Across three training seeds, FIRE also achieves higher mean HP Reduction and Win Rate than Static recovery on Black Wind King and Black Bear Guai under both configurations. Supplementary videos are available on the project page: this https URL

---


### 88. [Spectral Perturbation based Active Learning for Tiny Object Detection](https://arxiv.org/abs/2612.29998)

**<font color=#1a73e8>作者：</font>** Shreyangshu Bera, Md Shazid Islam, Saketh Bachu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Tiny Object Detection (TOD) continues to struggle on standard benchmarks and in practice, this issue is exacerbated by the high cost and labor of annotating tiny targets. Active Learning (AL) can mitigate this labeling burden, but current methods falter in TOD because standard uncertainty metrics inspect only detected predictions, ignoring pervasive false negatives. To surface these false negatives, we probe the model's feature representations in the frequency domain. We observe that after deep convolutional encoding, the discriminative information of tiny objects is concentrated predominantly in the low-to-mid frequency band, while high-frequency components contain a greater proportion of aliased residuals. Based on this insight, we propose SALT (Spectral perturbation based Active Learning for Tiny Object Detection), which applies adaptive low-pass filtering to the feature map and compares predictions before and after filtering, revealing missed detections that emerge and fragile detections that collapse. These discrepancy signals reveal where the model's tiny-object representations are underrepresented, prioritizing those samples for annotation to maximize detection performance. SALT outperforms existing AL methods in nearly all settings across four TOD benchmarks and three detector architectures. Using 25% of the training images, SALT even performs better than models trained on complete labeled data, specifically on RareSpot with YOLOv5, as well as on VisDrone with Faster R-CNN in terms of AP50 and FCOS in terms of AP.

---


### 89. [Learning World Dynamics from Deblurring Discrepancy for Hand Trajectory Prediction](https://arxiv.org/abs/2612.30000)

**<font color=#1a73e8>作者：</font>** Junyi Ma, Haoran Yang, Guanzhong Sun 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Predicting human hand trajectories in egocentric views is crucial for mixed reality and human-robot collaboration. It enables autonomous systems to anticipate human intent and support timely interaction. However, this task remains challenging in dynamic interaction scenes, where moving objects and flexible hand adjustments introduce complex interaction dynamics. World models offer a promising way to address this challenge by modeling and predicting future world states beyond hand positions. Nonetheless, pronounced motion blur from fast hand-object motion and rapid viewpoint changes disturbs the observed interaction patterns and makes future visual states highly uncertain. In this paper, we learn world dynamics from deblurring discrepancy, a feature-level residual between blurred and deblurred visual representations. Our key insight is that motion blur manifests as visual ambiguity, but originates from structured temporal integration during image formation. The feature discrepancy induced by deblurring thus preserves motion-related cues of hands, objects, and the camera. Based on this, we propose a deblurring-discrepancy-guided framework, dubbed DynamicHand, for egocentric hand trajectory prediction (EHTP). DynamicHand extracts blur-induced motion cues from deblurring discrepancy features and predicts their future evolution to facilitate world-state modeling and hand forecasting. We further design a discrepancy-aware distillation strategy, where discrepancy strength and variation adaptively weight the transfer of teacher latents to a lightweight student model for faster inference. Extensive experiments on public datasets and our new benchmark show that DynamicHand consistently improves EHTP performance over existing baselines, demonstrating that deblurring discrepancy can serve as an effective bridge between visual restoration and world-dynamics learning in dynamic interaction scenes.

---


### 90. [Quotients Beyond Explicit Group Actions: Learning Variable Equivalence with Local Geometry](https://arxiv.org/abs/2612.30001)

**<font color=#1a73e8>作者：</font>** Tai Hyoung Rhee, Chaehyeon Song, Maani Ghaffari 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Learning equivalence classes removes redundancy by identifying different realizations that represent the same input. Existing group-based equivalence methods accommodate redundant variation through a shared transformation structure, using explicit group actions to define both the equivalence classes and their quotient geometry. This restricts the resulting equivalence to classes generated by that action, limiting task-, context-, and realization-dependent or non-geometric equivalence. We propose a novel approach to representation learning that learns a quotient map directly from observed outcomes, without requiring an explicit group action to characterize equivalence, by assigning shared coordinates to equivalent realizations. In continuous domains, the learned quotient map realizes equivalence classes as smooth level sets, with its differential and the Riemannian metric defining the tangent spaces and orthogonal decomposition, yielding a local quotient geometry. We use this geometry with flow matching to generate preferred realizations within fixed equivalence classes and to define consistent motion across changing classes. Experiments show that the learned quotient captures equivalence across both image and language domains, while articulated system experiments demonstrate generation and dynamics on the learned quotient geometry.

---


### 91. [MoDeFold: Modal-Degradation Joint Unfolding for All-in-One Medical Image Restoration](https://arxiv.org/abs/2612.30009)

**<font color=#1a73e8>作者：</font>** Ping Chen, Xiangming Wang, Yuxiang Jiang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image demosaicing reconstructs a full-color image from incomplete color measurements produced by a sensor covered with a color filter array (CFA). Most existing methods formulate demosaicing as pixel-level reconstruction and mainly rely on local textures, cross-channel correlations, and low-level image statistics. Our core insight is that reconstruction and visual understanding can be viewed as complementary views of shared scene structure: both are grounded in the same underlying physical world, and therefore the structural and physical information inferred from an image should remain consistent across the two tasks. We instantiate this idea with instance segmentation and propose \emph{SegDem}, a cross-task decoder representation transfer framework for demosaicing. SegDem first learns region- and boundary-aware representations through instance-aware structural pretraining and then transfers the decoder to RAW-conditioned reconstruction. Segmentation- and demosaicing-conditioned features are further anchored to a shared frozen DINOv2 representation space to preserve structural organization across tasks. We instantiate SegDem with convolutional, Transformer-based, and state-space backbones for unified Single- and Quad-Bayer demosaicing. Extensive experiments on synthetic, external, and challenging datasets demonstrate improvements across different architectures and CFA layouts.

---


### 92. [RipScape: A Multi-scene Rip Current Dataset with Diverse Environmental Conditions and Scene-invariant Detection](https://arxiv.org/abs/2612.30010)

**<font color=#1a73e8>作者：</font>** Shenyang Qian, Mitchell D. Harley, Imran Razzak 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Rip currents are strong and narrow offshore currents, characterized by darker water, fewer breaking waves and visually ambiguous boundaries, that pose significant hazards to swimmers, yet remain challenging to detect in real-world coastal environments. Existing deep learning approaches are limited by the lack of training data designed to capture real-world variability across both environmental conditions (e.g., waves, tides) and human-related factors (e.g., camera viewpoints). Prior datasets for rip current detection rarely account for these factors in a structured manner, limiting their ability to represent the complexity of real-world scenarios. To address this gap, we introduce RipScape, a new dataset that explicitly captures variation in environmental conditions, temporal context, and observation viewpoint. RipScape comprises 10,185 training images and 24 test videos spanning diverse coastal scenes, with rich combinations of environmental dynamics and heterogeneous viewpoints. Building on this dataset, we propose a scene-invariant rip current detector that mitigates feature variation induced by these factors and improves cross-scene generalization. Extensive experiments demonstrate that RipScape provides substantially improved diversity and realism compared to existing benchmarks, and that our method achieves stronger generalization performance across challenging real-world conditions. The RipScape dataset and code are publicly available at this https URL and this https URL.

---


### 93. [Flash4DGS: Fast and Compact 4D Gaussian Splatting for Dynamic Scene Rendering](https://arxiv.org/abs/2612.30011)

**<font color=#1a73e8>作者：</font>** Guoxi Huang, Ge Gao, Zipeng Qi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Capturing view- and time-dependent appearance with explicit Gaussian models can be costly when every primitive receives a full angular-temporal basis. Gaussians contribute unequally to rendered images, and their needs for directional and temporal variation differ. Uniform allocation therefore devotes storage and computation to capacity that may do little for reconstruction. Useful extensions are hard to identify before fitting them, because motion and residual magnitude are indirect cues, and updates to different Gaussians can interact. We introduce Flash4DGS, which activates appearance capacity only after verifying that a concrete joint update improves rendering. Starting from base color, we probe candidate four-dimensional spherical-harmonic (4DSH) bands with zero coefficients, preserving the current rendering. Cross-observation gradient agreement yields bounded coefficient updates, accepted only if they jointly lower the rendering loss on two disjoint sets of sampled observations not used to construct them. We evaluate on Neural 3D Video, MeetRoom, Technicolor light-field, and VRU Basketball. On Neural 3D Video, after the same 7k iterations on the same backbone, our method improves PSNR over Uniform 4DSH by 0.86 dB with 6.4% of non-DC coefficient rows active and 4.8x smaller models, while rendering at 1841 FPS. Code and pretrained weights are available at this https URL.

---


### 94. [StreamRefine: Learning When to Stop by Occasionally Continuing in Medical Image Translation](https://arxiv.org/abs/2612.30016)

**<font color=#1a73e8>作者：</font>** Junkai Liu, Xiyuan Wang, Anghong Du 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D medical image translation synthesizes a target modality while preserving patient anatomy. Iterative refinement can improve predictions, but useful refinement varies across modality pairs and cases, motivating learned stopping. However, when stopping also truncates training trajectories, it hides the outcomes of later refinements and removes their direct supervision. Poorly trained later refinements can then reinforce premature stopping. In this work, we propose StreamRefine, which learns when to stop without stopping refinement learning. It models translation as an autoregressive stream of 3D refinement states conditioned on the source and preceding model predictions. Our Continue-to-Check training occasionally continues beyond proposed stops. These continuations train otherwise skipped refinements and teach a lightweight head whether further refinement is still worthwhile, balancing translation improvement, anatomical drift, and computation cost. At inference, the head decides when to stop without additional checks or ground truth targets. We evaluate StreamRefine across diverse 3D medical translation tasks for translation quality, anatomy-related performance, and computational efficiency. Further analyses show that occasional continuation strengthens later refinements, contributing to translation quality gains and better stopping decisions.

---


### 95. [AnchorPoint: Approach, Verify, and Commit for Zero-Shot Goal Navigation](https://arxiv.org/abs/2612.30018)

**<font color=#1a73e8>作者：</font>** Jimmy Chiun, Taowen Liu, Yujie Xie 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In zero-shot goal navigation, incomplete observations can leave an agent uncertain whether it has found the intended target, risking premature stopping or missed goals. Resolving this uncertainty requires active information gathering through approach and re-observation to obtain sufficient evidence for goal verification. To address this ambiguity, we present AnchorPoint, a training-free framework for multimodal goal navigation that separates approach, verification, and stopping across object, image, and text goals. Our agent actively gathers evidence for verification by approaching potential goal objects and seeking further observations when the available view is inconclusive, while a tri-state verifier distinguishes confirmed matches, visible contradictions, and insufficient evidence. For image goals, depth-supported two-view consensus provides geometric confirmation and localizes the reference viewpoint. Verification outcomes remain anchored to their supporting observations, and stopping requires geometric arrival at the same verified target. An entropy-based search policy adapts frontier ranking to category-to-room distributions and guides floor transitions. In our baseline comparisons, AnchorPoint achieves the highest zero-shot SR and SPL on HM3D instance ImageNav (87.8%/39.0%) and TextNav (46.8%/20.6%), and the highest zero-shot ObjectNav SPL on HM3D v1, HM3D v2, and RoboTHOR. Ablations show that verification reduces premature stopping, directed acquisition improves completion after reaching the goal region, and adaptive search improves path efficiency. Deployment on a Unitree Go2 quadruped achieves 26 successes in 30 real-world trials across all three goal modalities.

---


### 96. [FutureBench: Temporal Generalization and Encoding Sensitivity in AI-Generated Image Detection](https://arxiv.org/abs/2612.30021)

**<font color=#1a73e8>作者：</font>** Xinghui Zhou, Heng Huang, Ming Mao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Do AI-generated image detectors remain reliable on recent uploads? A fixed DDA detector flags 3.4% of Flickr photographs uploaded in 2018 and 6.5% in 2025 as synthetic. These cohorts of 1,000 photographs each share a resolution mix but differ in cameras and content. We introduce FutureBench, a benchmark of 10,000 Flickr photographs uploaded after the latest weight release among the visual backbones we surveyed. Validation and evaluation share no uploader accounts. We pair 5,000 evaluation photographs with reconstructions from six variational autoencoders (VAEs) and compare two encodings: lossless PNG (Raw) and JPEG with matched quantization tables and chroma sampling (Aligned). All 14 detector configurations have lower mean balanced accuracy on Aligned across the six VAEs. The overall mean falls from 67.49% to 57.65%, almost entirely because detectors miss more reconstructions. Yet the Aligned ranking agrees more closely with the ranking across eight historical benchmarks (Spearman $\rho = 0.749$ vs. $0.204$ for Raw). In two text-to-image studies of 1,000 photographs each, mean balanced accuracy across detectors falls on Aligned for all nine generators. We recommend reporting both class recalls, upload dates, and encoding settings.

---


### 97. [Can JPEG Suppress Prompt Backdoors in Medical Vision-Language Classifiers?](https://arxiv.org/abs/2612.30024)

**<font color=#1a73e8>作者：</font>** Johnpaul Ogah  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Can lossy image compression weaken a backdoor while preserving accuracy on clean medical images? We test 15 combinations of vision-language classifiers and datasets in pathology and chest radiography. We test compression with the Joint Photographic Experts Group standard. We compare a baseline prompt backdoor with an adaptive variant trained to anticipate compression. For each of three runs, we record the highest tested quality at which the trigger elicits the target label on fewer than half of images from other classes. We select the median quality if all three runs qualify and the lower quality if only two do. A pair passes if at least two runs qualify and mean clean accuracy across all three at the selected quality drops by at most five percentage points from its uncompressed value. With 4:2:0 chroma subsampling, 6 of the 15 model-dataset pairs met both criteria for reducing attack success and preserving clean accuracy against the baseline backdoor. None met both when the backdoor was trained to anticipate compression. In two of the six, mean attack success still exceeds 50% at the selected quality. At the six baseline settings, mean adaptive attack success ranges from 78.7% to 100%. On the Kather colorectal tissue dataset at the highest quality, baseline attack success falls by 10.9 to 25.3 percentage points with reduced color resolution and changes by less than 0.1 percentage points with full color resolution. We select and evaluate quality on the same test images. Compression alone offers limited protection against this adaptive backdoor.

---


### 98. [Personalized Content Generation as Preference Distribution Completion](https://arxiv.org/abs/2612.30034)

**<font color=#1a73e8>作者：</font>** Zhewei Li, Zhongzheng Wang, Jun Feng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Personalized content generation is becoming increasingly important in modern generative systems. Existing approaches typically personalize provided prompts, instructions, or references; directly generating content from user behavior requires inferring preferences from limited observations. This makes it difficult to determine both what to generate and how generation probabilities should be distributed across interests. In this paper, we formulate the personalized content generation task as preference distribution completion. To this end, we develop a collaborative framework that draws on cross-user behavioral patterns to supplement sparse individual preferences. The framework combines source-distribution modeling with history-conditioned Riemannian flow matching, which together determine how probability mass is allocated in a semantic latent space. A decoder maps samples from the resulting distributions directly to content, without explicit user prompts. Experiments on short-video user interaction benchmarks, with textual descriptions as the generation targets, demonstrate the effectiveness of our approach.

---


### 99. [Optimal All-Time Approximation and Width Separation in Fixed ReLU Recurrences](https://arxiv.org/abs/2612.30035)

**<font color=#1a73e8>作者：</font>** Lei Huang, Lingyou Pang, Chenglong Ye  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Given an input on the $d$-dimensional cube once, with no tolerance or time budget, one fixed recurrent ReLU layer with an affine readout can approximate a function at every integer step $t$, including intervening steps spent computing the next estimate. At sufficient fixed width, this recurrence attains the sharp smoothness-$s$ rate $(1+t)^{-s/d}$ uniformly on Hölder balls and in $L^p$ on strictly embedded Sobolev and Besov balls; within each regime, a single initialization bias encodes the target. On strictly embedded $B^s_{q,\infty}$ balls with $q<\infty$, we identify the state growth required at the optimal rate, and we also construct individual targets that remain hard across all sufficiently large budgets. Under rowwise fixed-point rounding with $B$ fractional bits throughout, the sharp rate becomes $(1+\min\{t,B\})^{-s/d}$; for $0<s\le1$ on Hölder balls, storing the program with $B$ fractional bits and using $b$ fractional bits elsewhere ($1\le b\le B$) gives the sharp rate $(1+\min\{t,B,2^{bd}\})^{-s/d}$. Each upper bound uses one fixed network at all times, whereas the rounded lower bounds hold at each prescribed time. Conversely, for $k$-dimensional outputs and first input coordinate $u$, any recurrence of width $k+1$ converges to $(u^2,\ldots,u^{k+1})$ at only countably many points on each input line parallel to the first axis, yielding width separations from untied networks for uniform and almost-everywhere convergence.

---


### 100. [What a Deepfake Score Does Not Tell You: Same-Source Controls for Face-Forgery and Generated-Video Detectors](https://arxiv.org/abs/2612.30036)

**<font color=#1a73e8>作者：</font>** Chih-Chung Hsu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Can a detector tell whether a face has been replaced if the generator also renders the original person? We evaluate 29 released detector checkpoints on four versions of each of 136 FaceForensics++ clips. We retain the original, align and paste the face back without synthesis, and run the same generator twice, using the original person or another person as the reference. Several detectors assign higher forgery scores to the processed clips even when no pixels are synthesized. On both SimSwap and InSwapper, all 26 primary checkpoints distinguish swaps from originals more easily than they distinguish self-swaps from cross-identity swaps. All 19 primary frame-level checkpoints show the same gap on two diffusion editors, including one that regenerates the entire frame. We then vary the training target while keeping the inputs fixed. Training Xception to treat self-swaps as negatives raises the AUC for separating cross-identity swaps from self-swaps from 0.55 to 0.97 on SimSwap. Matching the processing of negative examples alone has little effect on this comparison. With class-balanced training, Xception and linear classifiers on frozen GenD-DINOv3 features also improve on InSwapper and GHOST. The effect reverses on whole-image FireRed edits. In a separate generated-video study, some detectors respond strongly to format conversion alone. These results show why detection reports should specify which changes count as forgery and evaluate each change on matched source videos.

---


> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-288](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
