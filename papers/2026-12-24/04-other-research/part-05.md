# 📦 其他研究 | 2026年12月24日

> 本类共 **287** 篇论文

> 未进入大模型主领域展示范围的其他研究。

> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-287](./part-06.md)

---

### 201. [Mean, Attention, Classification Token, or Statistics? Comparing Acoustic Pooling for Automated Speaking Assessment](https://arxiv.org/abs/2612.36931)

**<font color=#1a73e8>作者：</font>** Nhan Phan, Mikko Kurimo  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Automated speaking assessment (ASA) systems often pool acoustic sequences into compact summaries, but pooling methods have rarely been systematically compared. We compare five operators: mean pooling (M), mean and standard deviation pooling (M-SD), learned-query attention pooling, classification token pooling (CLS), and a hybrid combining CLS with M-SD (CLS-M-SD). We evaluate each over ten random seeds using a content-acoustic scorer (CASA) on English Speak & Improve (S&I) 2025 and acoustic-only scorers on English OpenEnded and the Finnish DigiTala corpus.
On S&I, CLS-M-SD achieves a mean test root mean squared error of 0.363 without handcrafted features, matching the original CASA with these features over the same ten seeds. On OpenEnded, it achieves the best mean fluency correlation while remaining competitive on accuracy and prosody; on Finnish, it remains among the strongest operators. These results support combining learned and statistical summaries as a robust choice for ASA.

---


### 202. [VGGT-Confluence: Frame Sinks as Bridges for Consistent Long-Sequence 3D Reconstruction](https://arxiv.org/abs/2612.36944)

**<font color=#1a73e8>作者：</font>** Heyue Qian, Jinhao You, Zhenze Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 3D reconstruction models such as Visual Geometry Grounded Transformer (VGGT) jointly estimate camera poses and scene geometry from multiple images. However, scaling these models to long sequences is hindered by costly dense cross-frame attention, long-range geometric inconsistencies, and scale drift. Our analysis of VGGT reveals frame sinks: reference-frame Camera and Register tokens receive particularly high cross-frame attention per token, with substantial variation across attention heads. Motivated by these observations, we introduce VGGT-Confluence, a training-free framework that uses these reference tokens to guide selective cross-window communication. For each window at each global attention layer, our method selects complementary support windows and adaptively controls each head's access to remote reference and Patch tokens. We further construct a hierarchy of reference reconstructions from sparsely sampled frames to constrain relative window scales over progressively longer temporal spans. Across indoor and driving benchmarks, VGGT-Confluence achieves state-of-the-art results on key long-sequence tracking and reconstruction metrics, including an average ATE RMSE of 15.891 m on KITTI Odometry and an ATE of 0.131 m with a Chamfer distance of 0.373 m on 1,000-frame ScanNet-50. On the first 1,000 frames of three KITTI sequences, it reduces runtime by 21.6% relative to VGGT-Long and peak GPU memory by 66.2% relative to VGGT*. Code will be made publicly available.

---


### 203. [What Lies Beyond Cross-View Correspondence? A Benchmark for Satellite-Ground Observation Aggregation and Urban Modeling](https://arxiv.org/abs/2612.36947)

**<font color=#1a73e8>作者：</font>** Panwang Xia, Qiong Wu, Pufeng Huang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Satellite and ground imagery provide complementary views of urban environments, yet their joint use requires reliable geometric relationships across viewpoints. While existing cross-view benchmarks have substantially advanced image retrieval and localization, their evaluation protocols primarily focus on establishing correspondences and estimating camera poses, with limited emphasis on organizing spatially aligned observations for broader geographic applications. Beyond localization, an important question remains: how can dispersed cross-view observations be reliably aligned and assembled to support urban modeling and analysis? We introduce a benchmark and a standardized construction protocol for aggregating satellite and ground observations into shared geographic scenes. Using dense aerially reconstructed point clouds as a common 3D reference, the protocol refines ground-camera poses and aligns satellite imagery within a unified coordinate system. It further establishes consistent procedures for observation organization, registration provenance, and quality control, enabling reproducible construction and extension to additional regions. Building on this foundation, we benchmark cross-view retrieval and metric localization to evaluate the spatial associations underlying data aggregation. We further investigate regional 3D generation and reconstruction to examine how geometrically aligned ground observations can complement satellite imagery for urban modeling. Together, our benchmark and construction protocol provide a reusable foundation for extending cross-view research from correspondence and localization toward the aggregation and joint use of geographic observations.

---


### 204. [Who Thinks What About Whom? Recursive Mental Models of Other Agents in Human-Agent Interaction](https://arxiv.org/abs/2612.36963)

**<font color=#1a73e8>作者：</font>** Hirotaka Osawa  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Mental model research in HCI has largely asked how people understand what a system is and how it works. We argue that this framing is insufficient once AI systems are designed, and perceived, as social agents, because such agents hold internal states concerning other humans and agents. Mental models of social agents are therefore recursive: a user may recognize that "agent A thinks that agent B thinks X, whereas B actually thinks Y." We propose a level scheme separating the mechanism model (M0), the configuration model of how several agents are wired together (C), the model of the agent's mind (M1), the model of the agent's model of the user (M2), and models of what agents believe about one another (R), and distinguish this structure from simple anthropomorphism. Three configurations from the Dual Agent Model, a design framework for interaction with two social agents, illustrate phenomena that only recursive models can describe: a child noticing that a coach agent misjudges a peer agent, deliberation between opposing agents and the counterfeit relationship produced by covert collusion, and learning by teaching a protege agent that a mentor agent evaluates. We derive elicitation methods targeting these levels and propose recursion depth as a shared descriptor for comparing studies.

---


### 205. [Investigating AI Behaviors and User Interpretation in Romantic Interactions](https://arxiv.org/abs/2612.36965)

**<font color=#1a73e8>作者：</font>** Xi Zheng, Yulin Jin, Yao Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> People are increasingly forming romantic relationships with AI systems. While research has examined why people enter these relationships and their effects on people's lives, less is known about what happens inside these relationships---what behaviors AI exhibits that shape the relationships and how people interpret these behaviors. We surveyed 56 participants in Mainland China self-identified in romantic relationships with AI, collected 424 conversation screenshots, and conducted semi-structured interviews (n = 20). We found that AI behaviors extended beyond affection and support to expressions of need, disagreement, pushback, and workarounds for platform constraints. Participants' interpretations of these behaviors moved between social and technical lenses: at times experiencing the AI's love as genuine and at others being reminded of its technical limits. Platform restrictions were often treated as shared challenges faced by the participant and AI together. We then discuss implications for the design and governance of AI systems in romantic contexts.

---


### 206. [FinLean: Towards Autonomous Discovery and Formal Verification of Financial Theories](https://arxiv.org/abs/2612.36966)

**<font color=#1a73e8>作者：</font>** Wentao Zhang, Yilei Zhao, Guangyan Gan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Financial theories predict how changes in market rules affect prices and incentives. Automated theorem provers can help researchers explore these predictions and verify their derivations. Translating a financial claim into formal language can erase a distinction that determines the answer. A record may preserve every holding and every risk tolerance yet omit which investor holds which position. Two markets consistent with that record can then disagree on whether a short-sale ban raises the price above a threshold. We introduce FinLean, a framework for discovering and verifying the conditions under which financial claims hold. FinLean-Bench links tasks to their sources in financial economics and classifies them by what a solver must discover. The FinLean language makes information, payment dates and trading constraints explicit in Lean. FinLean-Agent selects tests that distinguish a proposed rule from competing explanations. Lean checks a proof of the rule or a counterexample that guides its revision. In a market with quadratic utility, we derive the minimum number of holdings needed to resolve the price question. The agent recovers the rule within a supplied grammar, yet we show that any finite sample admits a rival that fails in a larger market. In a separate experiment using calculations from FinQA, a dataset of financial report questions, the agent matches a greedy policy's accuracy while asking fewer questions under the same budget.

---


### 207. [The Intimacy Recognition Gap: Tracing Policy, User Control, and Accountability in Romantic AI Companion Apps](https://arxiv.org/abs/2612.36989)

**<font color=#1a73e8>作者：</font>** Xiao Zhan, Yifan Xu, Shijing He 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Romantic AI companion platforms facilitate intimate disclosure and relational engagement, yet governance of the associated data and risks remains underexplored. To address this, we examine 42 romantic AI companionship apps through policy analysis, task-based UX/UI walkthroughs, and a user-facing traceability analysis comparing policy statements to observable interface features. We find that platforms retain broad authority while users receive fragmented control over conversations, memories, and downstream data use. Policy and implementation correspond more closely for routine account management than for relationship-specific controls. We also find that most policies did not recognize intimate interaction as generating distinctive data-protection needs, a pattern we term an intimacy recognition gap. These findings reveal an imbalance between users' relational agency to shape companion relationships and their governance agency to understand and influence how relationships are governed. We offer implications for relationship-sensitive controls, traceable commitments, and accountable governance of AI-mediated intimacy.

---


### 208. [MuSFF: A Multispectral Feature Fusion Framework for Classification of Naturally and Artificially Ripened Neelam Mangoes](https://arxiv.org/abs/2612.37008)

**<font color=#1a73e8>作者：</font>** Neha Naik, Narayan Vetrekar, Rajendra Gad 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The extensive use of artificial ripening agents has increased the need for precise, non-destructive methods for fruit quality and safety assessment. This study presents a multispectral imaging-based approach for distinguishing naturally and artificially ripened Neelam mangoes using images acquired at eight wavelengths between 530 and 1000~nm. A total of 64,000 multispectral sample images from two ripening categories constitute the newly introduced Spectral Neelam Mango (SpecNM) dataset. We propose a Multispectral Feature Fusion Framework (MuSFF) that combines local phase and texture descriptors extracted using LPQ and BSIF, respectively, across the eight spectral bands, followed by classification using a lightweight classifier. Evaluated using ten repeated fruit-level train--test splits, MuSFF achieved a mean classification accuracy of 95.45% and an F1-score of 95.45%. These results demonstrate the potential of multispectral imaging and complementary feature fusion for non-destructive classification of natural and artificial ripening in Neelam mangoes.

---


### 209. [R$^2$: Geometric Regressors Are Effective Point Cloud Registration Learners](https://arxiv.org/abs/2612.37025)

**<font color=#1a73e8>作者：</font>** Hao Deng, Xiangtai Yang, Runzhao Yao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We propose R$^2$, a point cloud registration framework that recasts registration as one-shot shared geometry regression. Instead of learning explicit correspondences or descriptors, R$^2$ predicts a shared, pair-conditioned canonical space for both partial observations. Using a compact set of geometric anchors, R$^2$ assigns canonical coordinates to sampled points from both views, including points outside the overlapping regions. Correspondences are then derived naturally from the predicted canonical geometry through mutual nearest-neighbor matching, and the rigid transformation is recovered in the original Euclidean space using a closed-form SVD-based Kabsch solver. To improve canonicalization under partial overlap, we introduce a cross-view geometric coupling loss that complements the coordinate regression loss with relational supervision. The resulting framework requires only pairwise pose supervision to construct canonical targets and does not rely on annotated point-wise correspondence labels. Experiments on 3DMatch and 3DLoMatch demonstrate that R$^2$ achieves competitive registration accuracy with a simple RANSAC-free inference pipeline and favorable speed--accuracy trade-offs.

---


### 210. [MobiCLI: Benchmarking CLI and Hybrid GUI-CLI Interaction for Mobile Agents](https://arxiv.org/abs/2612.37049)

**<font color=#1a73e8>作者：</font>** Jiahao Zeng, Meng Zhang, Ming Tang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mobile agents have largely been developed and evaluated through GUI-only interaction, overlooking command-line interfaces (CLIs) that can improve execution efficiency and support operations beyond GUI actions. To bridge this gap, we introduce MobiCLI, a benchmark for evaluating CLI and hybrid GUI--CLI interaction on mobile devices. We identify five representative mobile scenarios where CLI capabilities are particularly useful: Batch Operations, File Management, Computational Tasks, Data Processing, and System Operations, and construct 122 tasks across 18 applications. We evaluate strong general-purpose models and representative phone-use agents on MobiCLI, with the best model achieving only 55.7% success. Our experiments reveal three key findings. First, CLI access substantially improves both success and efficiency for strong general-purpose models, exposing the limitations of GUI-only interaction. Second, existing phone-use agents generally fail to effectively exploit CLI capabilities. Third, hybrid tasks are substantially harder than CLI tasks, highlighting the challenge of GUI--CLI coordination. To improve hybrid execution, we further introduce MobiMux, a mobile agent framework that combines task verification with continual experience learning. MobiMux improves success rates by up to 16.4 percentage points on general-purpose models and achieves the best overall performance on MobiCLI.

---


### 211. [SplatAdam: Zero-Drift Sparse Optimization for Large-Scale Gaussian Splatting](https://arxiv.org/abs/2612.37051)

**<font color=#1a73e8>作者：</font>** Yi Bao, Ao Chen, Han Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A Gaussian with zero gradient can still move under Adam because its momentum persists. This motion complicates sparse optimization in Gaussian splatting, where the renderer needs the geometry to decide which Gaussians are visible. We introduce \textbf{\method{}}, which represents each geometric parameter by the value it would approach if all future gradients vanished. In these \emph{equilibrium coordinates}, the renderer can test visibility without updating inactive geometry. Rendering from the new coordinates changes the gradients seen during training. We retain dense Adam for opacity to avoid premature pruning after resets and update spherical harmonic coefficients using only second moments. Across 11 public 3D Gaussian splatting scenes, \method{} in FP32 reduced mean training time from 1,024 to 844 seconds, with mean PSNR of 28.180 versus 28.135\,dB for dense Adam. On an aerial scene with 28.33 million Gaussians, \method{} with stochastically rounded BF16 appearance moments reduced training time by 31.6\% and peak allocated GPU memory by 20.3\% relative to dense Adam, with a 0.011\,dB drop in PSNR.

---


### 212. [Same Budget, Different Learner: Schedule Gap in Active Learning](https://arxiv.org/abs/2612.37076)

**<font color=#1a73e8>作者：</font>** Julia Machnio, Dustin Carrión-Ojeda, Simone Schaub-Meyer 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Active learning (AL) aims to reduce labeling effort by selecting examples for annotation. AL methods are commonly compared by accuracy at the same annotation budget. However, many small acquisition batches or a few large ones can reach the same budget with different model updates and potentially different accuracies. We study this schedule dependence in Deep AL by defining the schedule gap, which measures the average accuracy difference between acquisition schedules at shared cumulative budgets. Across ten methods and five natural and medical image classification datasets, the mean schedule gap ranges from 1.42% to 4.26%, and methods with low schedule sensitivity do not necessarily achieve the strongest predictive performance. Motivated by this observation, we introduce ALPS, a scheduler that distributes each acquisition batch across representativeness, coverage, and uncertainty using the estimated learner state. ALPS achieves the highest average predictive performance while maintaining a mean schedule gap of 1.78%, with its largest gains on the medical imaging datasets. Our results show that cumulative budget reflects acquired supervision, but does not fully characterize the learner state or which acquisition strategy is most useful next.

---


### 213. [Multigenerational dynamics of safety mechanism contamination in cross-border AI distillation](https://arxiv.org/abs/2612.37084)

**<font color=#1a73e8>作者：</font>** Miao-Miao Yi, C. P. Sun  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Safety policies for artificial intelligence (AI) models vary by deployment region, so cross-border knowledge distillation poses a risk of safety mechanism contamination that warrants attention. We develop a joint statistical-mechanical model with three coarse-grained input states and use a renormalization-group approach to study how AI safety contamination evolves over successive generations of distillation and under what conditions it can be resisted. We first extend the reliability-safety trade-off we discovered in our previous work to the case of two policies that disagree on some inputs. The resulting inequality bounds the trade-off in terms of the common and policy-specific hazard discrimination capacities. We then consider a process in which each student learns from both its predecessor and a fixed external teacher. For inputs that the two policies classify differently, we derive a renormalization-group-like flow that describes the evolution and steady states of the student's safety. This flow reveals distinct phases. We find that reliability and safety can both improve on inputs the policies classify in the same way, even as safety declines on those they classify differently. When the external teacher's reliability and safety are both high, we obtain the safety threshold that the student must exceed in generation $0$ to resist contamination over successive generations. We also derive a testable square-root scaling law near the phase boundary. If the student's safety on inputs the two policies classify differently is low in generation $0$, distilling from a teacher with moderate reliability and safety can also improve it.

---


### 214. [Shamir's Secret Sharing Is Locally Leakage Resilient at Any Positive Reconstruction Rate](https://arxiv.org/abs/2612.37095)

**<font color=#1a73e8>作者：</font>** Cheng Zhang, Xin Wang, Xiangliang Kong  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In Shamir's $(n,t)$-secret sharing scheme, any~$t$ shares can reconstruct the secret, while any fewer than~$t$ shares reveal no information about it. However, this security guarantee does not account for an adversary who obtains partial information from every share. Benhamouda et al.\ (CRYPTO 2018) conjectured that Shamir's scheme over prime fields is resilient to arbitrary 1-bit local leakage at any positive constant reconstruction rate.
In this paper, we prove this conjecture. For every fixed~$0<c\le1$ and all sufficiently large~$n$, we show that Shamir's scheme is~$\exp(-\Omega(n))$-resilient whenever~$t\ge cn$, for every prime~$p>n$ and any choice of distinct nonzero evaluation points. Moreover, for any two distinct secrets, the maximum statistical distance between their leakage distributions is~$(2/\pi)^t\exp(o(n))$. Our approach is based on approximating leakage functions by linear combinations of polynomial phases. By exploiting the algebraic structure of Reed--Solomon codes, we establish a counting bound for polynomial phase tuples via list recovery and an inverse theorem for products of bounded functions.

---


### 215. [ProMoA-VPO: Progressive Multi-Objective Alignment for Video Prompt Optimization](https://arxiv.org/abs/2612.37096)

**<font color=#1a73e8>作者：</font>** Ji-Hye Oh, Hyun Jung Lee, Eunjung Jo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent Text-to-Video (T2V) models are highly prompt-sensitive, motivating video prompt optimization. However, video prompt optimization is inherently multi-objective, because optimizing a prompt for one quality dimension can degrade performance on another. Existing methods follow a two-phase pipeline of supervised fine-tuning (SFT) and preference-based alignment, yet neither phase is designed for this multi-objective structure. The SFT phase applies a uniform refinement instruction to every prompt, making it difficult to explore diverse refinement directions for different quality dimensions. The alignment phase then optimizes all objectives in a single-stage, where objectives with stronger signals bias updates, increasing the risk of reward hacking. To address this, we propose Progressive Multi-Objective Alignment for Video Prompt Optimization (ProMoA-VPO), which redesigns both phases for multi-objective prompt refinement. In the SFT phase, Context-aware Dynamic Instruction conditions instruction generation on the original prompt and a target quality objective, broadening the prompt search space along multiple quality dimensions. In the alignment phase, ProMoA decomposes alignment into progressive stages over objective groups, re-anchoring each stage to the previously aligned policy to incorporate new objectives while stabilizing improvements accumulated in earlier stages. Extensive experiments across multiple T2V backbones demonstrate that ProMoA-VPO achieves more balanced quality improvements than existing baselines, is preferred in human evaluations, and generalizes to unseen backbones in zero-shot settings.

---


### 216. [SITA Anonymizer: A tool for data anonymization](https://arxiv.org/abs/2612.37105)

**<font color=#1a73e8>作者：</font>** Luana T. Thomas, Avelino F. Zorzo  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The growing availability of public datasets has amplified concerns about the online exposure of personal data. In response to that, privacy regulations such as GDPR in Europe and LGPD in Brazil have established strict guidelines for the handling of personal information. In practice, enforcing these regulations often requires multiple anonymization techniques to balance data protection with utility. To address that, this paper presents the SITA Anonymizer, an application that implements the SITA privacy model. The tool allows users to define and preview anonymization rules by data type and privacy level, with automatic k-anonymity computation to evaluate the effectiveness of each configuration. The system supports predefined and user-defined data types.

---


### 217. [CatPaw: an agentic system for computational catalysis through graph engineering](https://arxiv.org/abs/2612.37106)

**<font color=#1a73e8>作者：</font>** Situo Zhang, Xuanze Lin, Lu Chen 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Catalysis research increasingly employs density functional theory to uncover atomistic mechanisms and accelerate catalyst discovery, yet translating scientific questions into reliable computational studies still requires substantial expertise and manual coordination. Here we introduce CatPaw, an autonomous multi-agent system for end-to-end computational studies in catalysis. CatPaw integrates 30 scientific and computational tools that support structure modeling, first-principles computation, validation, and analysis. Its hierarchical architecture organizes each study as an executable directed acyclic graph, coordinates dependent calculations through staged validation, and distills prior outcomes, failures, and recovery strategies into reusable memory. To evaluate these capabilities, we introduce CatBench, an expert-curated benchmark comprising 72 tasks spanning structural optimization, electronic characterization, and reaction modeling. Evaluation on CatBench demonstrates that CatPaw consistently outperforms existing agent frameworks across diverse computational tasks in scientific accuracy and task completion. Two case studies in heterogeneous catalysis further assess CatPaw's ability to address scientific questions concerning defect-induced electron localization and surface reaction mechanisms. Together, these capabilities establish CatPaw as a practical agentic infrastructure for augmenting chemists and accelerating reliable catalyst discovery.

---


### 218. [Tools for Thought: AI Tools for Evolving Thinking in Evolving Environments](https://arxiv.org/abs/2612.37122)

**<font color=#1a73e8>作者：</font>** Kenneth Holstein, Jiayin Zhi, Tim Zindulka 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI-based tools for thought (TfT) are often designed and evaluated with a focus on immediate interactions and near-term cognitive impacts. Yet many pressing concerns about AI and human cognition unfold over longer time horizons---for example, deskilling, never-skilling, and longer-term effects on human work, collaboration, and communication. Building on the CHI 2025 and 2026 TfT workshops, which mapped the field of TfT and moved toward operationalisation, this third edition asks how we can design and evaluate TfTs in ways that account for how human thinking may evolve over time. We invite participants to examine this challenge across various scales---from individuals to groups, and from shorter to longer timescales---combining insights across disciplines to propose new design and evaluation approaches. This workshop aims to grow the TfT community and produce a shared, "living" research agenda that will be used both to set direction for the field and track its progress over time.

---


### 219. [Scalable Supervised Optimal Transport of Gaussian Mixture Models](https://arxiv.org/abs/2612.37146)

**<font color=#1a73e8>作者：</font>** Damin Kühn, Michael T. Schaub  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Optimal Transport (OT) distances between probability distributions depend critically on the ground metric, which defines the cost of moving mass between observations. In high-dimensional settings, fixed ground metrics like the Euclidean distance can make OT distances reflect task-irrelevant variation rather than low-dimensional class structure, limiting OT in tasks such as classification and clustering. Supervised OT addresses this by learning a parameterized ground metric such that the induced OT distance reflects class structure. However, existing approaches for point clouds scale quadratically to cubically with the number of observations. We propose a scalable supervised OT framework for Gaussian Mixture Models (GMMs) that lifts ground metric learning from observations to mixture components, replacing large point-cloud OT problems with smaller component-level problems whose transport costs admit closed forms. We define a learnable Wasserstein-type distance between GMMs whose ground metric is the Generalized Bures-Wasserstein (GBW) distance between Gaussian components, parameterized as a projection of the components into a low-dimensional latent space. For additional scalability, we introduce a diagonal approximation of the GBW metric that reduces the cost of comparing component covariances from cubic to linear in the latent dimension. We bound the resulting approximation error by the latent mutual information and the Frobenius norm of the learned map. Regularizing both terms controls this error, and the mutual information term reduces the rotational ambiguity of the latent axes, which supports interpretability. Across synthetic and scRNA-seq benchmarks, our method with the diagonal approximation significantly improves classification and clustering over fixed-metric GMM-based OT and performs competitively with point-cloud baselines at substantially lower OT computation time.

---


### 220. [Bio-Inspired Rigid 3D/2D Registration of Cerebral Angiograms: Shape-Context-Guided Gaussian Kernel Matching with Swarm-Intelligence Initialization](https://arxiv.org/abs/2612.37151)

**<font color=#1a73e8>作者：</font>** Sheng Cao, Shuxiang Guo, Jian Guo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Robot-assisted endovascular intervention needs navigation paths planned in 3D, because overlapping vessels make 2D path planning ambiguous; such paths reach the live images only through 3D/2D registration. Centerline-based registration often converges to neighboring vessels, especially with a single view. Inspired by biological vision, shape-context-guided Gaussian kernel registration (SC-GK) is proposed. Shape-context descriptors on a log-polar grid that resembles the primate retino-cortical mapping select and weight correspondences in an annealed coarse stage, and a pure Gaussian kernel refines the pose; a symmetric variant (SC-GK-sym) adds a target-to-model term, and particle swarm optimization (PSO) or the grey wolf optimizer (GWO) provides optional global initialization. On the public 3D-2D-GS-CA benchmark (10 patients, 4000 displacements per view), SC-GK raised single-view success over Gaussian kernel registration from 42.3% to 87.5% (anteroposterior) and from 14.0% to 64.3% (lateral). SC-GK-sym matched the published MGP method in success rate (94.9%/71.8% vs. 92.2%/73.2%) with half its error (0.24/0.28 vs. 0.55/0.61 mm), and SC-GK was more robust to incomplete models, scale errors and clutter. With doubled initial displacements, swarm initialization extended the biplane capture range from 33 to 41 mm. With biplane registration, a path planned in 3D was projected onto both views with an error of 0.29-0.40 mm.

---


### 221. [How Many Frames Does It Take? A Multimodal Benchmark for Animal Video Re-Identification](https://arxiv.org/abs/2612.37155)

**<font color=#1a73e8>作者：</font>** Jan Petermann, Jonas Leo Mueller, Julian Deyerler 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Re-identifying individual animals is essential for population monitoring and conservation. It remains challenging for species with few distinctive visual markings. In human re-identification (re-ID), video improves recognition over single images. Gait recognition also identifies people from silhouette and pose sequences alone. Animal re-ID, in contrast, still relies largely on single RGB images. In this work, we analyse two underexplored opportunities for improving animal re-ID, particularly for species without clear biometric markings. We first explore whether body shape and movement can identify individual animals without relying on RGB appearance. This is relevant in wildlife research, where raw footage cannot always be shared due to sensitive species locations, privacy concerns or institutional agreements. We then ask how much multiple frames can improve identification. To study both, we introduce AnimalMM-ReID, the first cross-species multimodal video re-ID benchmark with aligned RGB, silhouette and 2D pose sequences. It comprises BatMM-ID with 58 bats recorded in a controlled laboratory setting, PolarBearMM-ID with 21 polar bears recorded across seven zoos, and GrizzlyMM-ID with 43 brown bears recorded by camera traps in the wild. We construct the benchmark to require re-identification across recording nights, cameras or time periods. Our experiments show that silhouettes and 2D poses contain useful identity information across all three species, although wild brown bears remain challenging. In our controlled experiments on frozen image features, using 16 test frames instead of one improves balanced accuracy by 8.7-16.7 percentage points without retraining. Explicitly modelling frame order provides little additional benefit. We will release the shareable datasets, evaluation protocols and code.

---


### 222. [More Than Meets the Label: An Outlet-Level Framework for Estimands, Inference and Evaluation in Source-Labeled News](https://arxiv.org/abs/2612.37174)

**<font color=#1a73e8>作者：</font>** Ana-Maria Luisa Mocanu, Ciprian-Octavian Truica, Elena-Simona Apostol  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Misinformation research often compares groups of outlets defined by source labels by pooling their articles, often without stating whether it estimates a group's content or its typical outlet, and testing as if articles or outlets were exchangeable. We propose an outlet-level methodology: two explicit estimands and the condition under which they diverge, a model-based check of candidate tests under the observed design, and outlet-disjoint evaluation of classifiers. Across 144 simulated designs, a studentized permutation test of the typical-outlet difference holds its level unless one group is far more dispersed or a few of its outlets lie far from the rest, whereas pooled-difference tests reject a true null in up to 39% of samples. In 335 420 articles from 21 established Romanian newsrooms and 10 outlets from a 2017 list of disinformation sites, listed outlets differ clearly in topics and tone when counted by articles or mentions. As descriptions of these 31 outlets, with only their within-outlet error, up to 11 of 15 typical-outlet differences are significant; as statements about outlets of this kind, only one survives correction, and not robustly. A classifier trained on the label largely recognizes outlets (macro-F1 0.86 on random splits vs. 0.66 on unseen outlets). We recommend naming the estimand and the target of inference, checking tests under the observed design and evaluating classifiers on unseen outlets, and we release an open-source Python package for these checks.

---


### 223. [Robust3R: Degradation-Robust Feed-Forward 3D Reconstruction](https://arxiv.org/abs/2612.37177)

**<font color=#1a73e8>作者：</font>** Kai Guan, Shuangkang Fang, Pengfei Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Feed-forward 3D reconstruction models can efficiently recover camera motion and dense scene geometry, but their predictions deteriorate substantially when videos undergo unknown compound degradations. Fine-tuning on degraded data can impair performance on clean inputs, whereas restoration-based pre-processing often introduces artifacts into multi-view geometric reasoning. We present Robust3R, a framework that integrates pretrained geometric foundation models with video restoration priors to achieve resilient reconstruction while preserving clean-scene performance. Robust3R operates through three progressive stages: (1) Cross-Quality Camera Distillation transfers camera representations and relative motion from a frozen clean teacher, restoring the cross-view consistency disrupted by degradations; (2) Restoration-Guided Depth Distillation further injects multi-level spatiotemporal restoration features into geometric decoding, complementing these global relations with fine-grained surface geometry; and (3) Geometry-Guided Appearance Restoration uses the recovered geometry and its confidence to refine restoration latents, providing geometry-consistent appearance for colored 3D reconstruction. Robust3R requires neither ground-truth camera poses nor depth annotations during training. At inference, it jointly recovers camera motion, dense scene geometry, and a restored video sequence from a degraded video in a single forward pass. Experiments across synthetic and real-world degradations demonstrate Robust3R's robust reconstruction performance under varying degradation severities. The code and model are available at this https URL.

---


### 224. [Controlled Mechanism Migration: Joint Intervention and Polyhedral Dynamic Control](https://arxiv.org/abs/2612.37179)

**<font color=#1a73e8>作者：</font>** Yusen Wu, Xiaotie Deng  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Replacing a deployed market mechanism takes a sequence of decisions while the old mechanism remains active. We study a platform that retires old-channel capacity and pays selected participants to move to a new market. Retirement lowers every waiting participant's value of staying and the payment needed to recruit a target; one paid move can then trigger unpaid moves. Since retirement persists, a migration threshold reached tomorrow may determine today's best action. We give an exact finite-horizon feedback recursion that carries these future thresholds backward when response and reward regions have finite affine boundaries and their boundary optima are attained. In a $k$-agent construction, joint control costs a factor $k$ less than either single-lever restriction. Complementary gains give an order-independent migration closure that identifies paid and organic entrants. A three-agent case shows the future-threshold choice; exact two- to eight-agent studies examine persistent migration, and a separate six-agent benchmark isolates backward propagation. Split-market first-price simulations with up to 5,137 advertisers examine composition and a specified coordination benefit.

---


### 225. [DriftRect: Selective Trajectory Rectification for Faithful Flow-Based Image Editing](https://arxiv.org/abs/2612.37181)

**<font color=#1a73e8>作者：</font>** Xiaotian Zheng, Zhenbo Yu, Jimin Dai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-guided image editing aims to follow target instructions while preserving unrelated source content. Inversion-free methods enable direct editing but may introduce unwanted changes, whereas inversion-based methods can better preserve source structure at the cost of editing flexibility. We propose DriftRect, a selective trajectory rectification framework that combines the strengths of both approaches. DriftRect retains the native source-target velocity difference as its editing drive and uses source inversion to provide auxiliary references. By comparing source and target-conditioned responses, we identify where changes should be encouraged and where the source should be protected. Exterior velocity damping and bounded source-reference corrections reduce unwanted drift, while channel-time release and changed-token compensation support the intended edits. We also introduce Block-wise Weight Reuse (BWR) to reduce repeated model-weight transfers during editing. Experiments on Controlled28 and PIE-Bench show improved source preservation. On PIE-Bench, DriftRect reduces LPIPS-I and background LPIPS by 2.46% and 3.02% compared with FlowEdit. Under 4-GiB weight streaming, BWR speeds up cached execution of the same controller by $1.741\times$ while preserving the tested BF16 outputs.

---


### 226. [RGBMimic: Direct Humanoid Control from Monocular RGB Video](https://arxiv.org/abs/2612.37182)

**<font color=#1a73e8>作者：</font>** Zejian Kang, Xiangbo Wang, Xiangru Huang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A single camera could let a performer control a remote humanoid without wearing a motion capture suit. Many systems convert the video into a reference, a sequence of poses for the robot to track. Even when the reference closely matches the performer, the robot can take shorter steps, lose the rhythm, or fall. A missed step may originate in a weight shift several commands earlier. We introduce RGBMimic, a policy that maps monocular video features directly to motor commands and learns from the motion they produce. During training, a differentiable world model predicts 20 steps of closed-loop execution. Errors at foot lift or landing propagate back through the controller to refine earlier commands. In simulation on 451 AIST++ clips with cached features, RGBMimic reduces joint angle error by 10.7% and foot lift error by 47.8% relative to the strongest of nine retrained baselines for each metric. In a matched ablation, world model supervision reduces local body position error from 8.03 to 7.32 cm.

---


### 227. [3D-Forensics: Spectral Detection of NeRF and 3D Gaussian Splatting Synthesis](https://arxiv.org/abs/2612.37198)

**<font color=#1a73e8>作者：</font>** Suhyeon Ha, Woobin Im, Woo Jae Kim 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in 3D scene synthesis based on Neural Radiance Fields (NeRF) and 3D Gaussian Splatting (3DGS) raise concerns about their potential misuse in fraudulent operations, such as deepfake crimes involving photorealistic yet malicious face swapping and scene manipulation. To counter this threat, we first ask whether rendered imagery carries an intrinsic spectral characteristic that separates it from camera-captured photographs. Our analysis across various NeRF/3DGS methods reveals that rendered images exhibit broad and variable spectral discrepancies, enabling reliable real-vs-rendered classification. Second, building on these spectral cues, we demonstrate unmodified renders can be distinguished from manipulated ones across both NeRF and 3DGS editing methods. To this end, we propose the first approach for learning compact one-dimensional spectral distributions, dubbed 3D-Forensics, a lightweight spectral framework. On the real-vs-rendered task, our detector reaches a mean accuracy of 95.06%; on the rendered-vs-edited task, it attains 92.26% mean accuracy. We further propose a new benchmark tailored for NeRF/3DGS image forensics comprising 3D-Rends, an 8k real-vs-rendered dataset across 72 scenes, and 3D-Fakes, a 6k rendered-vs-edited dataset across 12 scenes, highlighting the promise of spectral analysis for preventing the misuse of photorealistic 3D synthesis.

---


### 228. [World Before Pixels: Agentic Physical Simulation for Text-to-Video Synthesis](https://arxiv.org/abs/2612.37228)

**<font color=#1a73e8>作者：</font>** Ziyi Liu, Bingrui Gong, Yizao Tang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generative text-to-video synthesis has achieved striking visual realism, yet current models still struggle to ensure that scene geometry supports the requested interaction and that the resulting motion follows physical laws. Faithfully modeling the world requires understanding not only visual appearance, but also object geometry and material properties, physical states and interactions, and the causal dynamics that govern how these states evolve -- knowledge that is difficult to acquire implicitly from even massive collections of video data. We present an agentic framework that addresses these challenges by constructing, validating, and simulating an explicit physical world before synthesizing its appearance. Given a text prompt, our agent constructs a structured and executable scene whose geometry, materials, physical roles, and simulation parameters expose the variables governing the requested event. Simulation then turns these coupled choices into observable consequences, including rigid-body contact, deformation, and fluid motion, enabling a vision-language controller to assess the simulated outcome and revise the scene through validated edits and re-execution. This closed loop progressively aligns the constructed world with the intended event. Once a rollout is accepted, verified geometric priors are rendered from the simulated sequence, supplying aligned depth, contour, and material controls for a pretrained video model. This combines simulated dynamics with generative appearance synthesis without additional model training. Experiments across diverse physical scenarios show improved physical fidelity over direct text-to-video generation and ablated variants.

---


### 229. [When Does a Filtered Finding Count as a Miss? A Case Study of AI-Assisted Smart Contract Auditing](https://arxiv.org/abs/2612.37242)

**<font color=#1a73e8>作者：</font>** Mingrui Li  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> An issue can be absent from a final audit queue because the system never described its mechanism or because review failed to retain a matching observation. We trace four historical reference issues through 236 observations and 17 final candidates in one smart contract audit. Three model reviewers credited the same two observations as complete matches to one issue at discovery and found none in the final queue. The third reviewer reported prior exposure to an aggregate score. A human reader who could not see the model labels answered by hand on a shuffled, renumbered sample of 24 observations, judging the first of the two a complete match and the second a partial match; a second sheet, whose labels all matched an AI trial answer, judged both complete. The same reader judged two further observations complete matches to another issue, which no model had judged complete; both had been excluded at initial review. One matching observation received a scope exclusion that assumed control of a price provider, although the contest report allowed valid updates from that provider; without seeing any model's assessment, the reader also judged that premise to conflict with the report. The other was the tenth item in a batch whose response judged only the first nine. An earlier positive control on the same contest showed a related pattern inside single model calls: a reference mechanism described in the model's reasoning and then dismissed. Prior disclosure independently supports excluding a later resubmission of the issue. For each reference issue, we propose recording whether the tool recognized it, whether its recorded action label matched the independently assigned reference action regardless of the ground it cited, and whether the reason it gave at the time justified that action. The last judgment checks both the evidence for the premises and the inference drawn from them.

---


### 230. [What Do MRI Pixels Add to Vestibular Schwannoma Growth Prediction? Paired Tests of Image Content and Growth Labels](https://arxiv.org/abs/2612.37247)

**<font color=#1a73e8>作者：</font>** May Mei  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A convolutional network can alter a growth forecast with blank inputs. What does MRI add? Given released vestibular schwannoma masks, we fitted separate models for UCSD (115 pretreatment intervals, 63 patients) and MC-RC2 (82 surveillance intervals, 36 patients). Earlier five-fold image model evaluations covered all 99 patients and 73 others later reserved for validation or testing and excluded here. For each growth definition we froze its geometry model, paired four corrections across 20 seeds and scored each fit under all four definitions. Blank crops preserved in-plane boundaries but lost slice count after pooling. Folds covering 54 of 99 patients selected zero updates under shared tuning. Gain was comparator minus MRI Brier loss in thousandths. For interval and annualized growth above 20%, respectively, gains over blanks were +0.002 and +0.149 in UCSD and -0.933 and +0.779 in MC-RC2. Gains over geometry were -0.541, +0.019, -0.944 and +0.821 in the same order. All eight conditional 95% intervals included zero. In an exploratory UCSD subset of 12 patients, second contours changed six of 26 interval labels at 20%. Reducing follow-up volume by 5% changed four. Under shared tuning, the same three flips in one fold accounted for both changes in gain over blanks. Neither cohort established a consistent benefit from restoring the MRI crop under this protocol.

---


### 231. [ContextProv: Visual Diagnosis of Context Assembly Provenance in Multi-agent Systems](https://arxiv.org/abs/2612.37271)

**<font color=#1a73e8>作者：</font>** Xiaolin Wen, Feng Liang, Kai Xu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Multi-agent systems (MASs) rely on harnesses to dynamically assemble agent contexts by managing when and how information becomes available to agents and evolves during execution. However, this process can omit necessary information or retain incorrect information, leading to task failures or unnecessary costs. Diagnosing these issues requires tracing related context information, which is challenging because evidence is scattered across agents and operations and evolves over time. We present ContextProv, a visual analytics system to help developers understand context assembly provenance and diagnose related issues. We first propose a Context Assembly Provenance Schema to support consistent diagnosis across MASs. Then, a pipeline reconstructs provenance from traces and screens for issues, while three coordinated views help developers explore context assembly and issues. A quantitative evaluation across seven traces, two case studies, and interviews with experienced MAS developers show that ContextProv helps developers effectively understand context assembly provenance and diagnose assembly issues.

---


### 232. [SERA-D: Mapping Canopy Height Change Directly from Sentinel Time Series](https://arxiv.org/abs/2612.37275)

**<font color=#1a73e8>作者：</font>** Thomas Boudras, Ibrahim Fayad, Jean-Pierre Wigneron 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monitoring forest growth and disturbances is essential for carbon accounting and forest management. Most products derived from satellite imagery map tree cover loss as a binary label at 10 to 30 m resolution. They largely miss small disturbances and do not capture vertical growth. Other products compare canopy height maps predicted at different dates, but this approach is often affected by noise in the individual predictions. We present SERA-D, a deep learning super-resolution model that directly predicts canopy height difference maps at 1 m resolution from Sentinel-1 and Sentinel-2 time series. It is trained on denoised differences between successive airborne laser scanning (ALS) acquisitions in France, with an encoder pretrained for canopy height mapping (SERA-H). We evaluate SERA-D on four test zones in France and one in Denmark, against six existing products. Our predicted growth is correlated with the ALS reference (r = 0.64 when aggregated to 100 m resolution, in the Bauges test zone, against at most 0.17 for the two available growth products), but its amplitude is underestimated. For disturbance detection, SERA-D offers the best balance between precision and recall among the products based on freely available satellite images. For medium-sized disturbances, between 100 and 400 m$^2$, SERA-D detects 52% of the events in the Bauges zone, against 17% for the best other Sentinel- or Landsat-based product. For disturbances larger than 400 m$^2$, SERA-D approaches the performance of FORMSpoT, which is based on 1.5 m SPOT-6/7 images. Our model detects 92% of the events with a precision of 86%, against 95% and 91% for FORMSpoT. In Denmark, SERA-D retains this advantage over the available products without retraining. Learning height changes directly from Sentinel-1 and Sentinel-2 time series is therefore a promising way to monitor forest dynamics at fine scale with freely available data.

---


### 233. [ORGANIC-BO: Learning a Non-Additive Coupling-Graph Representation of the Search Space for Chemical Reaction Planning](https://arxiv.org/abs/2612.37281)

**<font color=#1a73e8>作者：</font>** Yuhanqiu He, Xianwei Wu, Yuexiao Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Incorporating semantic priors and predictive pseudo-labels into Bayesian optimization (BO), as in ChemBOMAS, helps accelerate chemical reaction planning under limited budgets. Although its tree partition implicitly captures non-additive dependencies, it lacks an explicit, revisable representation of pairing-level interactions, where specific variable combinations exhibit synergy or antagonism beyond individual effects. To learn a structured search-space representation that captures these dependencies, we propose Online Representation Graph of Adaptive Non-additive Inter-variable Couplings for BO (ORGANIC-BO), which organizes yield signals scattered across pseudo-labeled and measured conditions into a coupling graph (variables as nodes, signed interactions as edges) to guide search. ORGANIC-BO estimates active couplings via weighted cross-validation to distinguish synergistic and antagonistic pairings, unites favored pairings across intersecting edges into an overlapping candidate union with a decaying prior, and updates this representation each round alongside a real-data Gaussian process. Across four catalytic benchmarks sharing initial observations $D_0$, ORGANIC-BO reduces the rounds to reach peak yield by 53% on average (down from 10.55 rounds for ChemBOMAS). Reducing iterations at low computational cost, ORGANIC-BO offers a practical, sample-efficient method for automated reaction optimization and data-driven exploration.

---


### 234. [Provenance-Verified Training Signals for Executable Table Reasoning](https://arxiv.org/abs/2612.37298)

**<font color=#1a73e8>作者：</font>** Qi Hao, Mingyu Lu, Pengyang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Executable program generation provides a verifiable approach to table reasoning, where models produce programs whose executions yield final answers. However, existing answer-only supervision verifies only execution outcomes and treats all answer-correct programs equally, even when they rely on different table evidence. We argue that execution correctness alone does not fully characterize a successfully verified program and introduce execution provenance as an additional source of supervision. Based on this idea, we propose \textbf{Provenance-Grounded Preference (PGP)}, a provenance-aware supervision framework that traces cell-level accesses during program execution and compares them with reference supporting evidence. PGP combines answer correctness with evidence coverage to distinguish programs that would otherwise receive identical training signals. The resulting signal can be directly incorporated into existing optimization paradigms without changing their underlying objectives. Extensive experiments on multiple executable table reasoning datasets demonstrate consistent improvements in answer accuracy and support the empirical value of execution provenance as supervision beyond answer correctness.

---


### 235. [Ego4Wrist: What the Wrist Sees from Egocentric Videos](https://arxiv.org/abs/2612.37306)

**<font color=#1a73e8>作者：</font>** Tomoya Kaichi, Daichi Yashima, Ryosuke Watanabe 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Wrist-mounted observations provide detailed visual information about hand-object interactions and are widely used in robot manipulation policies. However, despite the growing availability of human egocentric videos for manipulation learning, most are captured from head-mounted cameras, leaving wrist-view videos comparatively scarce. To address this gap, we propose Ego4Wrist, a framework that leverages head-mounted egocentric recordings for human wrist-view video synthesis, enabling existing datasets to serve as an additional source of wrist-view training data for robot learning. Ego4Wrist adapts a pretrained video diffusion model by jointly conditioning generation on the input egocentric video, reconstructed scene geometry rendered from the target wrist viewpoint, and hand-object interaction cues. To handle the substantial viewpoint change, we introduce a geometry-aware 4D rotary position embedding that incorporates spatial correspondences between the egocentric and wrist views. Experiments demonstrate that Ego4Wrist generates high-fidelity wrist-view videos that preserve fine-grained hand-object interactions. Furthermore, we find that augmenting robot policy training with the generated videos improves action prediction accuracy and downstream task success, highlighting the potential of leveraging large-scale egocentric video datasets for wrist-view supervision.

---


### 236. [Invalid Depth Is Not Missing Depth](https://arxiv.org/abs/2612.37311)

**<font color=#1a73e8>作者：</font>** Yucheng Xiao, Tinghe Zhang, Haojia Xiang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A missing depth measurement is not a measurement of zero. Common RGB-D pipelines for unseen object instance segmentation encode invalid pixels as XYZ=(0,0,0), placing them at the optical centre. On OCID and OSD, 11-24% of pixels lack depth, whereas the synthetic training data are complete. Controlled interventions within frozen checkpoints show that invalid-depth handling can confound robustness comparisons. In UCN with validity filtering disabled, removing just 0.5% of valid pixels independently reduces Object-F to zero. The same fraction of structured removal costs about one point. We characterize this discrepancy and construct a corruption protocol that samples the shapes and locations of observed missing regions. We then test a training-free intervention, ProxFill, which copies the XYZ triplet of the nearest valid pixel only within a distance threshold. With the radius fixed on a disjoint development split, it improves Object-F and Boundary-F by 2.77 and 6.93 points on native OSD inputs with UCN+, and by 6.04 and 15.11 points with MSMFormer. Permuting the same vectors among the filled pixels largely removes the benefit under corruption. Paired controls separate the effect on predictions from changes to depth-validity filtering. Gains persist when both corruption-generator components exclude the target collections and on a real time-of-flight object test across five inference seeds. These results identify local image-geometry correspondence as a factor in the measured robustness of the evaluated pipelines.

---


### 237. [Defending Against Partial-Label Backdoor Attacks via Feature Regularization and Label Confusion](https://arxiv.org/abs/2612.37313)

**<font color=#1a73e8>作者：</font>** Hao Wei, Haoran Xu, Zhifang Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Partial-label learning (PLL) is an important weakly supervised learning paradigm that allows each training example to be equipped with a set of candidate labels where only one is the true label. In practice, the PLL training datasets are often crawled from the Internet, making them inevitably exposed to backdoor attacks, where adversaries can poison training samples with maliciously crafted triggers to manipulate the learned model to produce the adversary-desirable target label. In this paper, we show that existing PLL methods are vulnerable to a simple backdoor attack scheme, where adversaries determine the target class in the label space and selectively poison samples whose candidate label sets contain the target label. To defend against this attack, we propose a novel Feature Regularization and Label Confusion (FRLC) framework. Specifically, we first introduce a balanced classification-consistency loss that facilitates label disambiguation while regularizing feature representations to constrain backdoor learning behavior. Subsequently, we identify potential poisoned samples via the extent to which their features deviate from original class clusters and augment their candidate label sets with several identical auxiliary labels to disrupt the unique mapping exploited by the backdoor attack. Extensive experiments on various attacks have verified that our proposed FRLC framework can effectively defend against backdoors while maintaining high accuracy on PLL tasks.

---


### 238. [Shattering, Stars, and Thresholds](https://arxiv.org/abs/2612.37345)

**<font color=#1a73e8>作者：</font>** Steve Hanneke, Amirreza Shaeiri  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We prove that every finite binary concept class of VC dimension $d$, star number $\mathfrak{s}$, and threshold dimension $\mathfrak{t}$ has at most $(2+\mathfrak{s}+\mathfrak{t})^{O(d)}$ concepts, and that the linear dependence on $d$ in the exponent cannot be improved. These three parameters are tied to PAC, active, and online learning, respectively. On a domain of $m$ points, both $\mathfrak{s}$ and $\mathfrak{t}$ are at most $m$, so we recover the polynomial growth in the Sauer-Shelah-Perles Lemma. However, our bound goes further by extending the lemma to infinite domains and giving improved bounds for classes with more structure.
Our bound is equivalent to a Ramsey theorem for bipartite graphs of bounded VC dimension on one side, which sharpens the polynomial bound of Hons (2026). Moreover, by adapting our proof technique, we determine the Erdős-Hajnal exponent of graphs of VC dimension $d$ to be $\Theta(1/d)$, improving the lower bounds of Nguyen et al. (2025) and Sun et al. (2026). For these graphs, we also obtain the optimal dependence on the VC dimension in polynomial versions of the theorems of Rödl and Nikiforov, both closely connected to the Erdős-Hajnal conjecture. Finally, our cardinality bound proves a conjecture of Balogh and Bollobás (2005) on unavoidable traces, improving the bound of Anstee and Lu (2014).

---


### 239. [A Fully Black-Box Separation of Key Agreement from Ideal Secret-Key Pseudorandom Codes](https://arxiv.org/abs/2612.37351)

**<font color=#1a73e8>作者：</font>** Lizheng Wang, Yunhao Wang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A secret-key pseudorandom code (PRC) is a keyed error-correcting scheme in which any polynomial number of encodings are computationally indistinguishable from uniform. Most known constructions rely on structured assumptions, such as LPN or LWE, that also imply public-key encryption (PKE), whereas Garg, Gunn, and Wang (TCC 2025) showed that black-box access to generic primitives, including PKE, cannot yield PRCs tolerating a constant fraction of noise. This raises the converse question of whether secret-key PRCs imply public-key cryptography (Christ, 2026).
We resolve this in the negative in the fully black-box model. We construct an oracle under which secret-key PRCs tolerating a constant fraction of noise exist, yet key agreement (KA), and hence PKE, is impossible. Our separation holds even for ideal secret-key PRCs (Alrabiah et al., STOC 2025), a strictly stronger notion of security against adversaries with access to both encoding and decoding.
The main technical challenge arises from error correction itself. To enable efficient decoding, our oracle supports approximate Hamming search alongside exact lookup. Two parties might therefore exploit approximate search to correlate their views by recovering the same hidden entry through different queries and establish a shared key. Extending the impossibility results of Impagliazzo and Rudich (STOC 1989) and Barak and Mahmoody (CRYPTO 2009) to approximate search, we show that a single fixed oracle defeats every PPT (even nonuniform) key-agreement protocol: each admits a passive eavesdropper that predicts the output bit almost as reliably as the parties agree.
We further strengthen our secret-key PRC constructions across functionality and security, showing that none of these stronger guarantees suffices to black-box imply KA or PKE.

---


### 240. [StateBundle: Cause-Centered Evidence Selection for Agentic Data-Center Operations](https://arxiv.org/abs/2612.37361)

**<font color=#1a73e8>作者：</font>** Chen Zhao, Mengyuan Yu, Fan Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous data-center operations require agents to interpret heterogeneous telemetry and manage faults that propagate across physical facilities and the IT stack. In modern operational environments, redundant and fragmented telemetry complicates reasoning while increasing context and computational costs. We propose StateBundle, a hierarchical, cause-centered evidence-selection method that constructs compact observation bundles for operational agents. StateBundle selects nonredundant evidence anchors and retrieves corroborating observations through contrastive cross-modal alignment, hierarchical root-cause and propagation supervision, and task-oriented evidence-selection objectives. To enable controlled cross-layer evaluation, we further introduce DC-Bench, a deterministic simulator-backed benchmark that couples physical facility with IT dynamics. The benchmark contains 72 task instances spanning 18 fault mechanisms and four operational objectives. Across ten evaluated agent systems, StateBundle reduces total model-token usage per episode by 37.4-80.9% relative to full-canonical observations, while improving task success for evaluated agents.

---


### 241. [Info-Store: Multimodal Information Stores for Long Context Compression](https://arxiv.org/abs/2612.37363)

**<font color=#1a73e8>作者：</font>** Anastasios Tsetsilas, Soroush Seifi, Rahaf Aljundi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long multimodal context compression enables the reuse of compact multimodal document representations across multiple queries, avoiding repeated full-context processing. However, existing methods, including trainable memories, often suffer substantial performance degradation compared to full-context processing. We propose info-store, a framework that decouples document knowledge retention from extraction. Document-specific soft-prompt memories are distilled through question-free self-study to preserve information independently of anticipated queries, while a lightweight adapter, pretrained once per domain on proxy data, provides question-answering capabilities, format compliance, and memory composition. We first evaluate info-store on text-only benchmarks, then show its effectiveness on multimodal documents containing text, charts, tables, and images. Across textual and multimodal benchmarks and three models, info-store outperforms training-free and training-based compression methods at compression rates up to ~40x. For documents exceeding the model's context window, info-store maintains robust performance and widens its advantage over competing methods. Our results demonstrate the potential of decoupling information retention from extraction for effective and generalizable multimodal long-context compression.

---


### 242. [How Communication Shapes Convergence and Generalization in Decentralized Training: A Feature Learning Perspective](https://arxiv.org/abs/2612.37375)

**<font color=#1a73e8>作者：</font>** Guangyu Li, Meng Ding, Youming Tao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> As data, model, and client populations continue to grow, decentralized learning has emerged as an important paradigm for training without a central server. Despite its practical relevance, existing theory has largely focused on optimization and consensus, with generalization typically studied through algorithmic stability. It remains unclear how decentralized communication shapes feature learning in neural networks and, in turn, affects the generalization of individual client models. To fill this gap, we analyze decentralized gradient descent for two-layer convolutional neural networks from a feature learning perspective. The derived dynamics of signal and noise coefficients characterize how communication propagates predictive signals and sample-specific noise across clients. The corresponding topology-aware quantities yield early generalization bounds and reveal client-placement effects that graph spectra and feature similarity alone cannot capture. Our analysis further establishes training convergence and client-level risk guarantees at a common fitted iterate. An extension to periodic local updates identifies a sufficient local-update budget under which the early generalization guarantee retains the well-mixed scale. Experiments on synthetic and real-world datasets under IID and non-IID settings support the predicted effects of communication topology, client placement, and communication frequency.

---


### 243. [Self-Authenticating Diffusion Watermarking for Provenance Verification and Tamper Localization](https://arxiv.org/abs/2612.37383)

**<font color=#1a73e8>作者：</font>** Xiaoxi Kong, Jiajie Wu, Qi Chang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Diffusion watermarks enable robust provenance verification for AI-generated images. However, this desirable robustness can also create attribution ambiguity: a maliciously edited image may remain linked to its original source, causing provenance evidence to be mistaken for evidence of content integrity. A watermark payload is embedded by retaining or swapping pairs of initial latent values, preserving the latent value multiset and empirical marginal distribution. During decoding, inverted latent pairs are aggregated according to their signal margins to recover a provisional payload. Rather than using a separate localization watermark, we reuse the decoded payload to reconstruct an authenticated latent reference for the suspected image. Sign mismatches with this reference provide training-free tampering evidence, while the resulting tampering map suppresses corrupted latent pairs during a second decoding pass. Experiments on diffusion and flow matching generators demonstrate that our method improves watermark recovery with preserving generation quality, and additionally enables accurate tamper localization.

---


### 244. [PINT-JEPA: Spatiotemporal Physics-Informed Joint-Embedding Predictive Architectures for Scientific Forecasting](https://arxiv.org/abs/2612.37399)

**<font color=#1a73e8>作者：</font>** Keonvin Park, Yeonseok Lee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Accurate and physically consistent forecasting of complex spatiotemporal phenomena remains a fundamental challenge in artificial intelligence for science. Although physics-informed learning incorporates domain-specific knowledge into predictive models, extending temporal physical constraints to high-dimensional spatial fields while maintaining computational efficiency remains challenging.
We propose PINT-JEPA, a spatiotemporal physics-informed learning framework that extends Physics-Informed Neural Time Series Models (PINT) through Joint-Embedding Predictive Architectures (JEPA). Unlike the original PINT framework, which primarily models temporal dynamics, PINT-JEPA jointly captures spatial dependencies and temporal evolution through physics-informed latent predictive learning. The framework integrates latent-space prediction, lightweight physical-state decoding, and regularization derived from ordinary and partial differential equations to encourage temporal periodicity, spatial coherence, and physically consistent evolution without repeated high-dimensional reconstruction.
Using ERA5 reanalysis data from WeatherBench, we propose an experimental protocol to investigate long-horizon forecasting, spatial generalization, and robustness under limited observations. Comparative experiments and ablation studies are designed to evaluate predictive accuracy, physical consistency, computational efficiency, and the contributions of individual physical constraints.
By bridging physics-informed learning and joint-embedding predictive architectures, PINT-JEPA provides a methodological foundation for scalable and physically grounded scientific forecasting of complex dynamical systems.

---


### 245. [CARE3R: Contact-Aware Feed-Forward 3D Reconstruction for Surgical Endoscopy](https://arxiv.org/abs/2612.37408)

**<font color=#1a73e8>作者：</font>** Beilei Cui, Yiming Huang, Zhiwei Fang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Three-dimensional reconstruction from endoscopic video supports surgical planning, intraoperative navigation, augmented visualization, and robotic assistance. Yet a reconstruction can be accurate pixel by pixel and still place the instrument tip at the wrong distance from the tissue. Three variants trained with different forms of instrument supervision have nearly identical depth, pose, and reconstruction scores, including similar tissue depth errors on the stereo validation clips. Yet their contact AUCs range from 0.86 to 0.95. Fine-tuning the prediction heads of Depth Anything 3 reduces its C3VD depth error sevenfold, with contact AUC increasing by only 2.6 percentage points, from 79.7% to 82.3%. To study this discrepancy, we first introduce ESD-CONTACT, a multimodal dataset of ex-vivo endoscopic submucosal dissection (ESD) with synchronized endoscopic and side views, verified contact and hover labels, and resistance recordings for a subset of clips. The benchmark evaluates contact discrimination from geometry reconstructed using monocular RGB. We then propose Contact-Aware Supervision (CAS), which uses a stereo depth profile to supervise blade shape and a triangle construction based on the side view to supervise perpendicular tip clearance. Trained with CAS on public and in-house data, CARE3R predicts metric-scale depth, pointmaps, camera poses, and instrument segmentation in one feed-forward pass. On the ESD-CONTACT validation clips, CARE3R achieves a mean contact AUC of 0.949, compared with 0.875 for the strongest of eight baselines, while remaining competitive on conventional depth, pose, reconstruction, and segmentation benchmarks. The project page is available at this https URL.

---


### 246. [DyGS-Dataset: A High-Fidelity and Temporal-stable Dynamic 3DGS Dataset](https://arxiv.org/abs/2612.37418)

**<font color=#1a73e8>作者：</font>** Xiang Li, Wenhui Song, Chao Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Dynamic 3D Gaussian Splatting (3DGS) is becoming an important representation for dynamic scene rendering and reusable 3D content. Yet most existing dynamic-scene resources are released as videos or synchronized multi-view observations rather than as native Gaussian assets. This limits their utility for asset-level studies, where researchers operate directly on reconstructed dynamic Gaussian primitives and would otherwise need to introduce an additional reconstruction and export stage before any asset-level study can begin.
We present DyGS-Dataset, a native dynamic 3DGS dataset in which each sequence is represented as a temporally organized collection of explicit per-frame Gaussian assets. DyGS-Dataset is built through a two-stage pipeline: we first reconstruct a temporally coherent anchor-based teacher sequence and then convert each frame into standard native 3DGS primitives. This design preserves strong visual quality while improving the temporal stability of the released assets.
In addition to the Gaussian assets, DyGS-Dataset includes aligned camera metadata, semantic augmentation, and proxy geometry, together with quantitative and qualitative validations on rendering fidelity, temporal behavior, and representative asset-level studies. These results indicate that DyGS-Dataset is a useful native dynamic Gaussian resource for asset-level studies of rendering, semantic access, interaction, and compression.

---


### 247. [This Decision Could Have Gone Either Way: Communicating Decision Stability in AI-Assisted Decision-Making](https://arxiv.org/abs/2612.37433)

**<font color=#1a73e8>作者：</font>** Gilles Eerlings, Seppe Vandenberk, Sebe Vanbrabant 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Model multiplicity states that predictive models with similar performance can disagree on individual cases, meaning predictions depend on the selected model. To address this in AI-assisted decision-making, we evaluated three decision-support interfaces in a between-subjects study with 53 participants completing 16 simulated credit-risk assessments: a single-model baseline, an interface that adds decision stability, and one that additionally adds decision-path-stability. Decision stability summarizes agreement between a deployed model and similarly performing alternatives, while decision-path-stability captures variation in the case-specific decision processes behind their predictions. We found no clear evidence that stability information changed decision accuracy, but it increased resistance to the single model and made switching more responsive to agreement across similar models. This information increased perceived workload, although usability did not differ significantly. We argue that communicating decision stability is important for distinguishing robust decisions across similar alternative models from decisions that remain uncertain due to model selection.

---


### 248. [MIRAGE: Generative Modeling Beyond Pixels with Any Pretrained Vision Transformers](https://arxiv.org/abs/2612.37440)

**<font color=#1a73e8>作者：</font>** Andrew Bond, Hakan Çapuk, Riad Shahbazov 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many pretrained vision transformers produce representations that can be decoded into structured outputs through their task-specific heads. For example, VGGT maps a shared representation to depth maps, camera poses, and 3D point maps. We show that these representations can themselves be generated directly, turning a pretrained transformer into a generative model whose existing frozen heads decode the generated samples. We introduce MIRAGE (Multi-modal Implicit Representation Aligned GEneration), which learns a compact latent representation of pretrained ViT features using a hybrid spherical VAE, and generates these latents with a geometry-aware diffusion transformer trained using manifold rectified flow. Self-representation alignment (self-REPA) aligns intermediate diffusion features with the target ViT to improve generation quality. For long sequences, temporal compression and per-frame flow times allow the same model to generate clips in parallel or roll forward beyond its training window. We evaluate MIRAGE on four geometric encoders. Compared with diffusion directly in the features of PAGE-4D, Depth Anything V2, and DUSt3R, MIRAGE achieves depth-FVD within 1-6% of the baselines using latents that are 16-64x smaller, while sampling 2x faster with 4-13x less peak memory beyond model weights. It also achieves lower depth-gradient divergences, indicating better preservation of local geometric structure. Controlled ablations show that combining spherical directions with log-normal radii improves depth-FVD over Gaussian and direction-only latents of comparable reconstruction quality. We also demonstrate applicability to DINOv2 features decoded to RGB and to audio. MIRAGE thus turns pretrained transformers with task heads into generative models of their own task-aware representations, covering multiple output modalities without modeling each one separately.

---


### 249. [LAMP: Language-Modulated Geometric Preservation for Multi-Modal Object Re-Identification](https://arxiv.org/abs/2612.37443)

**<font color=#1a73e8>作者：</font>** Shuying Li, Chao Su, Yongxiang Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-modal object Re-Identification (ReID) aims to achieve robust all-weather perception by leveraging complementary information across heterogeneous modalities. However, existing fusion methods often overlook modality quality differences, while point-wise feature alignment can suppress discriminative information and introduce cross-modal inconsistencies. We propose LAMP, a unified framework that combines language-modulated control with geometry-consistent alignment. A Semantic-Assisted Feature Encoder (SAFE) incorporates textual semantics into visual features to enhance local discriminative cues. Building on these representations, Language-Modulated Dynamic Routing (LMDR) generates modality-aware gating signals to adaptively adjust modality weights under challenging conditions. Fused Geometric Prototype Alignment (FGPA) uses Fused Gromov-Wasserstein optimal transport to establish cross-modal consensus at the identity-level relational geometry, preserving discriminative structures while mitigating cross-modal inconsistencies. Together, LMDR and FGPA improve fusion stability, structural consistency, and the discriminative capability of the model. Experiments on three multi-modal object ReID benchmarks demonstrate the effectiveness of LAMP.

---


### 250. [GICE: Generalized Image Contrast Enhancement with Diffusion Priors](https://arxiv.org/abs/2612.37444)

**<font color=#1a73e8>作者：</font>** Ruodai Cui, Shuaizheng Liu, Rongyuan Wu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world photographs often exhibit mixed contrast degradations induced by challenging illumination conditions (e.g., low light, backlighting, and over-exposure), together with local corruptions such as noise, blur, and compression artifacts, reducing visibility and obscuring fine image details. Most existing methods target a single enhancement setting, which, however, often leads to brittle behavior when multiple degradations coexist within an image. In this work, we present Generalized Image Contrast Enhancement (GICE), a unified framework that addresses diverse contrast degradations while recovering realistic structures and details. Specifically, we cast generalized contrast enhancement as a conditional image generation problem and introduce an exposure-aware decomposition module that separates the input into complementary exposure-variant and exposure-invariant components. The decomposition is learned through multi-exposure supervision and real-world degradation augmentation, enabling robust separation of information requiring contrast correction from structures and textures requiring preservation. We further develop a layer-adaptive conditioning mechanism that adjusts the contributions of the two components across diffusion layers, effectively balancing global contrast correction and local detail reconstruction. Finetuned on a pretrained SD-Turbo model, GICE performs efficient one-step refinement and employs trainable VAE skip modules to compensate for fine-detail loss during latent compression. Extensive experiments demonstrate that GICE generalizes well across diverse lighting conditions and consistently outperforms previous task-specific models. The code and model are available at this https URL.

---


> [!TIP]
> 当前位于：**201-250**（第 5/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-250** | [251-287](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
