# 🧠 大模型相关研究 | 2026年12月21日

> 本类共 **280** 篇论文：已确认 **254** 篇，待复核 **26** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**251-280**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-280**

---

### 251. [Joint Discrete Diffusion](https://arxiv.org/abs/2612.29437)

**<font color=#1a73e8>作者：</font>** Andreas Bjerregaard, Ole Winther  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Discrete diffusion language models can generate many tokens in parallel, but typically sample each token independently within a step. Quality breaks down drastically at low step counts, motivating tractable models of the joint token distribution. We introduce joint discrete diffusion (JoDD), which adds a small linear-chain conditional random field (CRF) head to a frozen diffusion backbone to model the joint distribution over missing tokens with exact full-vocabulary normalization, marginalization, and sampling. Two ideas make this work in practice: a low-rank contextual parameterization of the pairwise transitions that adds little overhead, and a reveal-all objective that scores all missing tokens at once. Standard small-reveal ELBO training rarely reveals neighboring tokens together and therefore weakly supervises token dependence; reveal-all training removes this bottleneck and lets a single head work on any denoising budget. Across four frozen backbones (iLLaDA, Dream, MDLM, and Duo), a single $\sim$100k-parameter head outperforms native decoding in half the steps ($1.9\times$ throughput) and matched token entropy. From human text-arena evaluations on iLLaDA, reviewers strongly prefer JoDD over both a $1.7\times$ slower finetuned model and other joint approaches. Finally, a single cross-domain shared head extends these gains to math and code, matching finetuned accuracy roughly $1.2\times$ faster --- tasks where sampling multiple tokens per step is inherently difficult.

---


### 252. [DriveMirror: Benchmarking Executable Driving Scene Construction from Video and Language](https://arxiv.org/abs/2612.29442)

**<font color=#1a73e8>作者：</font>** Xin Zhou, Zongchuang Zhao, Zhibo Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Coding agents can build 3D scenes through executable programs, but their ability to construct dynamic driving scenes from visual and textual inputs has not been systematically evaluated. Unlike static objects or rooms, driving scenes require separating ego and participant motion, preserving traffic interactions, and keeping motion plausible beyond the camera view. We therefore introduce DriveMirror, a benchmark for constructing executable Blender scenes from complex real-world driving clips. Two tasks separate replication from imagination. Video-to-code (V2C) provides a front-camera video, while image-and-text-to-code (IT2C) provides the first frame, a detailed description, and the future ego trajectory. Each agent builds its scene from scratch and is scored by time-windowed fidelity rubrics, bird's-eye-view plausibility rubrics, and reference measures of geometry, appearance, and V2C ego trajectory. Across 15 frontier agents, fidelity rubric pass rates peak at 59.4% in V2C and 71.0% in IT2C, and plausibility at 40.0% and 53.7%. Metric 3D understanding and whole-scene consistency emerge as key bottlenecks for current foundation models. Closed-loop policy tests and fine-tuning further show that edited scenes can serve as controllable testbeds and targeted training data for driving policies. We hope DriveMirror will foster coding agents capable of rebuilding the physical world as executable scenes.

---


### 253. [What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models](https://arxiv.org/abs/2612.29446)

**<font color=#1a73e8>作者：</font>** Ritesh Thawkar, Sara Ghaboura, Omkar Thawakar 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In the self-evolving paradigm of large multimodal models, a Proposer and a Solver derived from a shared backbone cooperate in a closed training loop: the Proposer generates questions from visual input, and the Solver's most frequent answer serves as a self-defined "golden label". This avoids human labels but raises a fundamental question: how is self-evolution steered, and can its self-rewarding signal be trusted? We identify two failure modes: Proposer bias, where question rewards favor invalid or unhelpful tasks, and Solver bias, where agreement-based supervision reinforces shared errors as self-generated ground truth. Across seven checkpoints on POPE and HallusionBench, unanimous errors account for 14.5% to 76.7% of wrong majority answers, while entropy-targeted question rewards can further increase invalid questions. We propose a grounded learning curriculum that separates what to trust from what to learn. A frozen detector grounds candidate questions in visual evidence and constructs supported answer sets in place of Solver consensus. The Solver learns from the full supported set, while the Proposer earns credit only when matched trial updates yield greater Solver progress on separate probe images. No task-specific QA labels, teacher model, or answer judge are used, preserving the self-evolving setting while grounding its signals in visual evidence. On eleven standard benchmarks, our curriculum raises Qwen3.5-9B's average accuracy from 75.58% to 78.61%, with the largest gains on CV-Bench (+4.85) and MMBench (+4.80), and consistently improves Qwen2.5-VL-7B (+2.88) and Qwen3-VL-8B (+2.60). Evidence-grounded targets drive most of the gain, outperforming majority-vote targets by 2.43 points, while a learned Proposer adds a consistent 1.30-point gain over a frozen one.

---


### 254. [RankGPO: Efficient Reward Alignment for Video Flow Models via Listwise Ranking](https://arxiv.org/abs/2612.29448)

**<font color=#1a73e8>作者：</font>** Connor Dunlop, Pinar Yanardag  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Group Relative Policy Optimization (GRPO) has driven remarkable progress in aligning large language models, but extending it to video diffusion models remains a severe bottleneck. The most efficient video samplers are flow-matching models built on deterministic ODE-based generative processes, and this determinism fundamentally conflicts with the stochastic sampling that GRPO's policy-gradient framework requires. Existing work bridges the gap through ODE-to-SDE conversion, transforming the deterministic ODE into an equivalent SDE to inject the noise GRPO needs, but the resulting samplers are inefficient and converge slowly. We propose a groupwise policy optimization algorithm that directly learns from the relative ranking among samples drawn from the same prompt. Intuitively, the model is trained to rank: samples favored by the reward model should incur lower flow-matching velocity prediction error, and a cross-entropy between the reward-induced and model-induced ranking distributions over each group provides a smooth, differentiable objective that enforces this. Since the method does not need stochastic policy-gradient rollouts, it preserves the efficient deterministic ODE sampler throughout training, leading to substantially faster convergence. On video generation benchmarks, this approach requires far fewer GPU-hours than SDE-based GRPO baselines while achieving superior performance on both in-domain and out-of-domain metrics.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 255. [Training-Free Label Ranking with Tabular Foundation Models](https://arxiv.org/abs/2612.27505)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Goran Oreški  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Label ranking predicts, for each instance, a ranking of a fixed set of labels. Its methods have been refined for more than fifteen years on a standard benchmark, from pairwise decomposition and instance-based learning to forests, boosting and ensembles of distance-based trees. We show that a tabular foundation model, TabPFN, used without any training or tuning as the base learner of the two classic reductions, pairwise comparison and label-wise regression, ranks ahead of these methods. Compared with the published results under their own protocol, it achieves the best average rank in all four Friedman tests of our study, with complete training rankings and with 30% and 60% of the training labels removed, and it is significantly better than every method reported on all 21 datasets of the benchmark. In the same reduction, its advantage over gradient boosting grows as supervision becomes sparser, from 0.026 in Kendall's tau with complete rankings to 0.048 with 60% of the labels removed, and with a tenth of the training rows its lead is about twice as large as with all of them. The advantage holds against gradient boosting tuned on the training rows, and a second foundation model, TabICLv2, performs on par with TabPFN. TabPFN's pairwise probabilities have the lowest Brier score, and additions specific to label ranking, such as pooling all comparisons in one model, completing incomplete rankings or fine-tuning on the task, add little to its in-context learning. We release the code and a table of published results checked against the original papers.

---


### 256. [ULoC: A Sparse Foundation Model for the Unified Ladder of Causation](https://arxiv.org/abs/2612.27545)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Max Pagels  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Practitioners are typically interested in answering three types of questions from tabular data: what will happen given what we have observed (association), what will happen if we intervene by changing the value of a variable (intervention), and what would have happened to an individual had some different set of choices been taken (counterfactuals).
We present ULoC (Unified Ladder of Causation), a prior-data fitted network trained on synthetic structural causal models and public datasets. ULoC supports causal graph discovery, observational prediction, interventions, fusion of observational and experimental data, and individual counterfactuals in a single pretrained network. The architecture combines sparse row attention with induced column attention to process wide and tall tables, an important real-world consideration.

---


### 257. [Inference Scaling](https://arxiv.org/abs/2612.27736)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xiangyu Chang, Min Zhao, Zichun Ye 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Test-time scaling allocates extra compute at inference to improve complex-task performance. Yet naively scaling parallel samples or response length does not guarantee better outputs: feedback often arrives only after a full response finishes, whereas key decisions occur early in generation. Effective scaling must therefore pair compute allocation with efficient search and sampling: search directs where compute goes, sampling filters candidates via reward signals, and verification granularity matches search structure. Inspired by how reinforcement learning (RL) shapes preferences from multi-sample rewards, we propose Inference Scaling, a training-free algorithm applying multi-sample feedback directly to the current problem with frozen weights, approximating the RL target without value networks. It organizes generation into stages: each stage explores candidate prefixes in parallel, scores prefixes via base completions to prune weak branches mid-way, and retains one scored complete response, avoiding rediscovering strong continuations from scratch. Relying solely on whole-response scores, it works uniformly with verifiers, reward models, and internal signals. Theoretically, retaining a complete response prevents multi-stage drift, yielding a stage-independent finite-sample guarantee and clarifying how width and staging affect error. In practice, shared prefixes enable parallel execution and adaptive early stopping for long responses. Across multiple open models (1.5B-35B) and seven math, coding, and science benchmarks, Inference Scaling outperforms test-time scaling baselines such as Best-of-N, Beam Search, and Suffix MH in accuracy and compute efficiency, matches or exceeds same-start RL models without weight updates, gains up to 18.3 percentage points on competition math via internal signals alone, and shortens long reasoning chains without length penalties.

---


### 258. [Bridging Temporal Priors and Spatial Dependencies for Urban Computing: Graph Adaptation of Time-Series Foundation Models](https://arxiv.org/abs/2612.27840)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jinghong Xu, Shengdong Du, Xiuwen Yi 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In urban computing, recent spatio-temporal foundation models (STFMs) have demonstrated strong transferability and forecasting capabilities in both zero-shot and few-shot settings. However, these models typically require large-scale spatio-temporal pre-training and substantial computational resources. Moreover, spatial dependencies are often highly domain-specific, making it difficult for a pre-trained spatio-temporal backbone to generalize across heterogeneous spatial structures. To address these limitations, we propose Graft, a framework that integrates lightweight graph adaptation into frozen time-series foundation models (TSFMs), extending them to downstream spatio-temporal forecasting without modifying the foundation backbone. Specifically, Graft extracts latent forecast tokens from the frozen TSFM while constructing temporally aligned relational graph tokens from historical observations, node attributes, and target-domain graph structures. The graph tokens are projected into the forecast-token space and adaptively integrated with the forecast tokens through gated temporal-graph fusion. We further develop a causal-mediated graph adapter (CMGA) that models hierarchical graph dependencies and dynamically injects graph-structured corrections into the temporal representations. Experiments on seven spatio-temporal forecasting benchmarks show that Graft achieves competitive few-shot forecasting performance, while substantially reducing GPU memory consumption compared with full TSFM fine-tuning. Additional experiments on multivariate time-series anomaly detection further demonstrate the applicability of the proposed graph adaptation design to inter-variable dependency graphs.

---


### 259. [The Supervision Ladder for Tabular Foundation Models](https://arxiv.org/abs/2612.28081)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tobias Maringgele  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Simulators that generate pretraining tables for tabular foundation models can supervise with probabilities that average over hidden variables, such as latent features or the mechanism that generated the table, instead of hard labels. We organize these targets into a supervision ladder, from the hard label to the posterior predictive distribution, and show how to climb it with few samples by reusing the simulator's own draw. Because training averages gradients over many query rows, a target that is less noisy for every row can still make the averaged gradient noisier. This cannot happen when every row's target keeps the full model input and averages over the same simulator variables, but rowwise posterior predictive targets can raise the variance by up to a factor $(q+1)^2/(4q)$ for $q$ queries. On a discrete prior, richer targets cut the updates needed by up to $5.9\times$ before accounting for their cost. Yet on 1,000-row tables a rowwise target reduced per-query gradient variance by 22% while raising table-gradient variance by 57-61%, and gains did not consistently transfer to 38 real datasets.

---


### 260. [Privacy-Preserving Token Adaptation for Geometric Foundation Models](https://arxiv.org/abs/2612.28099)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yunpeng Zhou, Hsin-Ying Lee, Meng Tang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Geometric foundation models are emerging models that infer 3D geometry from images and have many applications. For example, augmented and virtual reality systems rely on camera pose and scene reconstruction to place virtual content. In cloud-based visual localization, devices such as AI glass send encoder tokens to a server for cross-view aggregation and inference. To our knowledge, we give the first systematic study that source-image appearance can be reconstructed via e.g., CNN-based and diffusion-based attacks from per-image tokens and cross-view tokens for multiple foundation models. We propose simple yet effective token adaptation consisting of latent-space token quantization and alignment to decouple geometry from appearance for each image independently before cross-view attention. In stage 1, we learn latent-space token quantization using geometric supervision and an adversarial objective that deteriorates image reconstruction in inversion attack. In stage 2, we fix latent-space quantization and train an alignment module using only geometric supervision. Our evaluation spans three models and four datasets with primary focus on privacy-preserving visual localization and natural extension to depth estimation, point maps, dense correspondence, and multiview geometry. For Pi3 on DL3DV, our method retains 96.6% of the pose AUC@20 obtained with the original model, while reconstruction PSNR drops from 21.28 to 15.04dB under inversion attacks. Our general framework also achieves better utility-privacy trade-off for other geometric tasks compared to baseline methods on privacy-preserving.

---


### 261. [BehaveFL: Behavior-Aware Safety Aggregation for Federated LoRA Fine-Tuning at the Edge](https://arxiv.org/abs/2612.28163)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Senmao Qi, Ziqing Lu, Yifei Zou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Federated fine-tuning with Low-Rank Adaptation (LoRA) enables edge clients to collaboratively adapt large language models without sharing private data, but malicious clients can upload poisoned adapters that weaken global safety alignment. Existing defenses either inspect updates in parameter space, where poisoned and benign updates may overlap under Non-IID heterogeneity and adaptive attacks, or repair safety only after aggregation. We propose BehaveFL, a behavior-aware safety aggregation mechanism that evaluates each adapter by the safety shift it induces before aggregation. Using paired safety probes, BehaveFL measures whether an update increases the model's preference for harmful compliance over safe refusal and rejects high-risk updates. To scale screening, we use a first-order Taylor approximation that computes one shared safety gradient per round and scores all updates via lightweight inner products. We bound the approximation error and give sufficient conditions for ordering preservation and correct filtering. Across two LLMs, IID and Non-IID data, and three poisoning attacks, BehaveFL reduces attack success rate (ASR) from $92.2\%$ under FedAvg to $2.8\%$ while maintaining task accuracy. The first-order approximation closely matches exact per-client behavioral screening, with differences of at most $1.0$ percentage point in ASR and $1.1$ percentage points in task accuracy, while achieving up to $29.1\times$ speedup.

---


### 262. [Assessing Cross-Cohort Generalization of Medical Foundation Models for MRI-based Alzheimer's Disease Classification](https://arxiv.org/abs/2612.28298)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Kaouther Mouheb, Gennady V. Roshchupkin, Racha Badreddine 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Foundation models (FMs) are trained to learn generalizable features that can be adapted to downstream tasks with limited labeled data. However, their features may encode cohort-specific information that could bias downstream classifiers toward the cohort used for adaptation. We investigated whether the separability of the adaptation and target cohorts in the FM feature space is associated with cross-cohort performance in Alzheimer's disease (AD) classification. We used 3095 T1-weighted MRI scans from six dementia cohorts, and six medical FMs (SAM-Med3D, BrainIAC, 3DINO, Medical-SAM2, Curia-2 and nnFoundation). Cohort separability was quantified as the area under the ROC curve (AUC) of a linear probe distinguishing the participants of two cohorts. Generalization was quantified as the AUC of a linear probe classifying AD versus cognitively normal (CN) participants, adapted on one cohort and tested on the others. A linear mixed-effects model was used to quantify the relationship between cohort separability and generalization. The cohorts were highly separable in the FM feature space (mean AUC 0.83), and AD classification AUC decreased by an average of 0.09 on unseen cohorts. Higher separability was associated with lower external AUC ($\beta$ = -0.21, 95% CI [-0.29, -0.13], p < 0.001). This association held for all FMs, and remained significant after adjusting for demographic and acquisition differences ($\beta$ = -0.16, p = 0.001). We conclude that feature-level cohort separability could serve as an indicator of when an FM requires additional adaptation before deployment in new clinical settings.

---


### 263. [GFM-UIB: Unlearning for Graph Foundation Models via Information Bottleneck](https://arxiv.org/abs/2612.28435)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Junhua Shi, Qingyun Sun, Haonan Yuan 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While Graph Foundation Models (GFMs) have achieved notable progress recently, their lack of forgetting capabilities restricts deployment in privacy-sensitive applications. Information Bottleneck (IB) is naturally suited to unlearning: suppressing information specific to the forget set as irrelevant while preserving information relevant to the retain set. Motivated by this, we propose GFM-UIB, a framework for Graph Foundation Model Unlearning via Information Bottleneck. We propose an unlearning information bottleneck objective, which characterizes the trade-off between forgetting and utility preservation. To formalize forgetting, GFM-UIB minimizes the mutual information between the deleted data and the model representations, and constructs a contrastive proxy objective to provably control this mutual information, thereby providing a guarantee for reducing residual information leakage. To preserve utility, we retain the mutual information between the representations and the remaining data by anchoring the remaining nodes via knowledge distillation to prevent disruption of the representation space. To achieve efficient unlearning, we update only low-rank adapters in the affected domains, avoiding modification of the shared backbone. Extensive experiments on 7 datasets show that GFM-UIB outperforms 5 state-of-the-art graph unlearning baselines in both unlearning effectiveness and downstream utility preservation.

---


### 264. [RTLStrategist: Task-Adaptive and Revisable Workflow Strategies for Multi-Agent RTL Generation](https://arxiv.org/abs/2612.28436)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Shukai Liu, Yu Zhou, Qimin Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Generating register-transfer-level (RTL) code requires more than syntactic correctness: circuits must preserve their interfaces and satisfy width and signedness, reset, cycle-level timing, protocol, and storage semantics. EDA-grounded agents use simulation, synthesis, and formal feedback to repair RTL, but reliability also depends on workflows that determine circuit representations, evidence acquisition, and semantic repair targets. Misalignment between task requirements and predefined workflows can yield non-diagnostic evidence, redundant tool invocations, or misdirected repair actions. We present RTLStrategist, which makes workflow design task-adaptive and revisable in response to execution feedback. A compact Strategy Planner predicts and revises a typed RTL Strategy Sketch encoding semantic risks, evidence utility, resources, constraints, and workflow family. A higher-capacity Workflow Realizer maps each strategy to a typed WorkflowSpec that orchestrates specialized agents and EDA tools under budget constraints. Upon execution failure, EDA evidence guides either bounded inner-loop RTL repair under the current workflow or outer-loop replanning that revises the strategy and regenerates the WorkflowSpec. Supervised fine-tuning (SFT) learns schema-valid initial strategies and feedback-conditioned revisions, while Group Relative Policy Optimization with Controlled Field Attribution (GRPO-CFA) combines group-relative sketch credit with field-localized advantages derived from matched single-field executions. Across three RTL benchmarks, RTLStrategist establishes a new state of the art among the evaluated agentic RTL systems, achieving a macro-average Pass@1 of 84.11% and outperforming the best-performing external MAS baseline by 10.16 percentage points. On VerilogEval-v2-ext, RTLStrategist achieves 94.58% Pass@1 while using 60.4% fewer raw model tokens than that baseline.

---


### 265. [RoboForcing: Streaming Action-Conditioned World Models across Embodiments](https://arxiv.org/abs/2612.28590)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Runjia Qian, Yunhan Zhou, Fan Wu 等 23 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Action-conditioned video world models offer a promising approach to simulating physical interactions for embodied AI. To support applications such as policy learning, evaluation, and planning, these models need to learn from diverse sources of physical interactions, faithfully follow commanded actions, and efficiently generate future observations. However, learning from diverse sources is challenging due to differences in their action spaces and camera configurations. We propose RoboForcing, a streaming action-conditioned video world model trained jointly on human and robot interaction videos. We represent both human and robot actions as 2D trajectories by projecting hand and gripper keypoints onto the image plane using per-frame camera poses. We train a mixture-of-experts (MoE) diffusion transformer with 30B total parameters and 2.9B active parameters per token on 7,227 hours of videos. To enable efficient streaming generation, we combine block-causal training with consistency distillation, and further optimize the generator on its own rollouts using a higher-fidelity bidirectional model as the target distribution. We evaluate video prediction across human and robot interactions and measure action controllability on an egocentric human video benchmark. Across 99 held-out cases spanning human and robot interactions, our distilled 4-step generator outperforms its 40-step causal teacher by a median of 0.45 dB in PSNR. On our benchmark for egocentric human video generation, RoboForcing outperforms Cosmos3 Nano and Super, reducing the median hand keypoint error by 67.4% and 69.4%, respectively.

---


### 266. [SnookerBench: From Visual Perception to Physical Prediction](https://arxiv.org/abs/2612.28594)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zongze Du, Tianhua Gong, Jiuhe Shu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Broadcast sports footage links visual observations to action outcomes, but camera cuts and occlusions complicate stroke-level supervision. We present SnookerBench, which converts snooker broadcasts into pre-strike observations and event-annotated reference routes through camera recognition, stroke alignment, and trajectory reconstruction. The stroke data contain 6,398 training examples and 256 evaluation examples, accompanied by a single-match camera-classification study. The benchmark distinguishes planning target and position choices from predicting motion paths and physical consistency, while diagnosing models through joint route responses. Evaluation of current models shows that precise start localization coexists with substantial stopping-position error, with a best model stopping MAE of 118.19 pixels. Thinking-enabled chain-of-thought SFT of a 27B model improves first-contact reference agreement but leaves substantial stopping error, motivating separate assessment of target-contact planning and whole-route physical prediction.

---


### 267. [MolToken: Scaling a Molecular Foundation Model with Unified Graph Tokenization across Chemical and Biological Space](https://arxiv.org/abs/2612.28622)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Shanyuan Cui, Zeyuan Guo, Enmao Diao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A central goal of molecular foundation modeling is to jointly model chemical and biological space. However, existing molecular foundation models often retain class-specific representations and encoding schemes even in joint modeling, while scaling behavior under a unified chemical representation remains underexplored. We introduce MolToken, a molecular foundation model with unified graph tokenization across chemical and biological space. MolToken maps small molecules, peptides, proteins, DNA, and RNA into a unified atom-level graph space. Strictly reversible Frequency Dual Depth First Search (FDDFS) serialization and Byte Pair Encoding (BPE) yield a unified vocabulary for joint pre-training with a single autoregressive Transformer. BPE reduces the total length of FDDFS sequences by a factor of approximately 71.8, making atom-level modeling more tractable. We systematically compare joint and single-domain pre-training across model sizes and data scales. Within the evaluated range, compute-optimal model and data scales follow power laws, while optimal loss decreases approximately linearly with log compute. Out-of-sample experiments support loss prediction at substantially larger compute. Cross-domain comparisons reveal domain-dependent benefits and trade-offs of joint training and suggest that single-domain scaling cannot substitute for cross-domain data coverage. Downstream fine-tuning further demonstrates the adaptability of the unified pretrained backbone to molecular generation and design.

---


### 268. [On-the-fly Knowledge Distillation of Vision Foundation Models on Ultra-low-power MCUs](https://arxiv.org/abs/2612.28663)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Elia Cereda, Daniele Palossi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Small vision models running on the sub-100 mW microcontroller units (MCUs) of gram-scale robots generalize poorly, so their accuracy often drops under domain shift. On-device fine-tuning can mitigate domain shift, but requires a supervisory signal during the in-field mission. We propose on-device knowledge distillation, where a 23.77 M-param DINOv3 vision transformer (ViT) teacher, running at 1.07 Hz, generates pseudo-labels to fine-tune a 98 k-param convolutional neural network student, running at 140.6 Hz, both on the same ultra-low-power GWT GAP9 MCU. We quantize DINOv3 to INT8 with per-token scaling (97% cosine similarity to FP32) and extend GAP9's deployment tools for student training. On the real-world PencilNet gate detection dataset for drone racing, distillation improves the student by 11.64 percentage points on average (joint accuracy 46.21% to 57.85%), on par with ground-truth fine-tuning (58.14%), for an on-device cost of 29.8 min and 148.27 J.

---


### 269. [A Foundation Model for Small-Molecule Annotation from Tandem Mass Spectra](https://arxiv.org/abs/2612.28738)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xujun Che, Xiuxia Du, Depeng Xu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tandem mass spectrometry (MS/MS) is the main route to small-molecule identification in untargeted studies, yet most spectra remain unannotated, and each step of annotation (spectral library search, molecular formula, structure retrieval, structure generation and spectrum prediction) relies on a separate model. Here we present MS2FM, a foundation model that writes a spectrum, its molecular formula, a molecular fingerprint and the molecular structure as aligned tracks of one token sequence. A single Transformer performs each task by reading some tracks and writing another, specialized by small task adapters. Trained without spectra of test molecules or their close analogs, MS2FM ranks the correct structure first for 45.1% of MassSpecGym test spectra when the formula is known, and for 60.3% when candidates are selected by mass with its own formula annotation as a prior. At 90% precision it annotates 19.4% of the test spectra. Without a candidate list it generates the correct structure for 8.2% of spectra, and when part of the structure is known, as for a metabolite of a known drug, for 16-69% of molecules, and for 36-61% in the settings tested without the molecular formula. Formula annotation built on its spectral embeddings is correct for 68.1% of spectra with measured precursor masses. At each step except spectrum prediction, MS2FM is more accurate than the strongest compared method evaluated on the same test spectra, so a single model can cover the whole annotation chain.

---


### 270. [The Evolution of Foundation Models for Power Systems: From Cross-Domain Foundation Models to Grid-Native Intelligence](https://arxiv.org/abs/2612.28845)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Saleh Sadeghi Gougheri, Wei Sun  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation models (FMs) introduce a paradigm shift from task-specific learning toward reusable representations that can be adapted across tasks, domains, and operating conditions. This survey provides a comprehensive review of the evolution of FMs from cross-domain learning to grid-native intelligence. The first part establishes the technical foundations of modern FMs, covering input representations, embeddings, backbone architectures, pretraining, fine-tuning, and inference-time adaptation. The second part examines their application and specialization in power systems, organizing power- and energy-domain studies into five categories: general language and multimodal FMs, general time-series FMs, energy-domain FMs, grid foundation models, and FM-enabled systems. The reviewed models are analyzed in terms of their architectures, data representations, training strategies, capabilities, and limitations. Drawing on 183 references, including 68 FM-related studies in power and energy systems, the survey introduces a structured evidence-grading framework to assess the transferability, generalization, and operational validation of representative models. The findings indicate that forecasting and steady-state network analysis are the most developed applications, while real-time control, inverter-dominated dynamics, protection, restoration, planning, and integrated cyber-physical reasoning remain underexplored. Cross-task generalization, physical feasibility, and operational validation also remain significant challenges. Finally, this survey presents an evaluation framework and a research roadmap toward multimodal, topology-aware, physics-grounded, and trustworthy grid-native intelligence.

---


### 271. [Towards a Universal Optical Foundation Model for Earth Observation](https://arxiv.org/abs/2612.28858)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xuyang Li, Danfeng Hong, Chenyu Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Optical remote sensing foundation models are expected to serve as reusable backbones across diverse sensors and spatial resolutions, yet most remain tied to a fixed channel layout and tokenization scale. Transferring them to heterogeneous optical imagery typically requires channel dropping, input-layer reinitialization, or separate model variants. To address this interface-level bottleneck, we propose Any-Optical-Model (AOM), a unified foundation model designed for joint spectral--scale compatibility. \rev{AOM introduces a spectrum-independent tokenizer that applies shared single-band patch projection with explicit band-identity encoding, enabling a single backbone to accept arbitrary band subsets without architectural modification. To support varying resolutions and compute budgets, AOM employs multi-scale adaptive patch embedding to adapt a bank of pretrained patch kernels to target patch sizes via pseudoinverse kernel resizing.} During pretraining, AOM couples channel-wise masked reconstruction with in-batch cross-scale semantic alignment to preserve band-sensitive local structure while stabilizing global semantics across token granularities. Extensive experiments across 13 multi-sensor segmentation and classification benchmarks under partial fine-tuning, linear probing, and full fine-tuning show that AOM ranks first on 11 tasks, including gains of +4.53 mIoU overall on Geo-Bench and +10.9 mIoU on cross-sensor SPARCS segmentation, while maintaining consistent robustness under missing bands and varying patch sizes.

---


### 272. [APEX: Accuracy Projection from Verifier-Labeled Experience for Offline RLVR](https://arxiv.org/abs/2612.28864)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Junbin Qiu, Yao Shu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards (RLVR) is often presented as online KL-regularized policy improvement, while practical offline pipelines cache responses and reuse verifier labels. After logging, the learner cannot explore beyond reference support, so those labels can only justify a reference-supported policy. Reward-weighted and rejection-sampling SFT convert verifier labels into imitation weights or filters, but they do not isolate the policy target induced by binary-verifier RLVR. We identify that target as the accuracy-optimal reference projection, which is the zero-temperature limit of KL-regularized RLVR and, equivalently, the minimum-KL reference-supported policy with unit verifier accuracy. This projection formulates offline RLVR as a Bernoulli density-ratio problem in which correct responses support the projected policy and incorrect responses identify reference mass to remove. APEX (Accuracy Projection from Verifier-Labeled Experience) fits the KL reward-policy coordinate on logged reference rollouts with a binary correctness likelihood. Our analysis establishes population policy consistency, an exact accuracy-gap identity, a finite-sample bound scaling as $1/[Nq(1-q)]$ for group size $N$ and correct-response fraction $q$, and a bias-variance explanation for weighted and rejection-sampling SFT baselines. Ratio-stratified GSM8K studies and BigMath fine-tuning support this analysis, with the largest APEX gains occurring in rollout groups that contain both correct-response support and incorrect-response labels. Beyond mathematical reasoning, APEX also outperforms offline baselines and online GRPO on Search-R1 multi-turn search and question answering.

---


### 273. [DIC: Decoupling GPU-Initiated Communication from RNIC Control Interfaces](https://arxiv.org/abs/2612.28874)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yi Liu, Shukun Li, Zhongliang Zhou 等 24 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In Mixture-of-Experts (MoE) inference, GPU kernels determine the destination and size of each transfer at run time. Two common software paths use host proxy threads or GPU threads to build work-queue entries (WQEs) for a remote direct memory access (RDMA) network interface card (RNIC). The former relies on host proxy threads; the latter brings RNIC-specific memory registration keys, queue state, and WQE formats into GPU code.
We present DIC, which decouples GPU-initiated communication from the RNIC's control interface. The initiator publishes a 64-byte Communication Offloading Request Descriptor (CORD) in its own memory, specifying memory handles, offsets, a length, and an optional synchronization action. A NIC-local executor translates each CORD into one or two WQEs and submits them to the existing RDMA engine. It uses the host send queue as backing storage for the WQE cache and tracks request completion with compact metadata.
We implement DIC on a 400 Gb/s FPGA RNIC and evaluate it on up to 16 H20 GPUs. With two GPUs on the same node, each using its own RNIC, mean round-trip latency for a 4-byte put+signal is 20.3 microseconds with DIC versus 26.4 microseconds with the RNIC vendor's port of IBGDA. With NVLink disabled, DIC's combine latency is close to IBGDA's in DeepEP's low-latency mode at EP8 and EP16. At 8-32 tokens per rank, DIC's dispatch latency is about 5-10% lower than IBGDA's. At 128 tokens per rank, it is 12.7% higher at EP8 and 6.7% higher at EP16. On the normal path, DIC requires no host proxy thread to handle submission or completion for each request.

---


### 274. [Forecasting a Gannon: Does a Time-Series Foundation Model Know a Superstorm When It Sees One?](https://arxiv.org/abs/2612.28912)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jayabrata Bhaduri  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time-series foundation models are used zero-shot on many kinds of data, but it is unclear whether their forecast scenarios are useful for rare, extreme geophysical events. We test TimesFM 3.0, with TimesFM 2.5 as a secondary arm, on hourly Dst, the ring-current index used to define geomagnetic storms. Given the first 13 hours after the onset of a severe storm and 512 hours of context, each model generated 1,000 scenario paths for the next 168 hours (the recovery phase) by one-step ancestral sampling from its decile forecasts. We compared them with a mean-reverting jump-diffusion and a historical-analog bootstrap, using a 0-dimensional persistence fingerprint (P1), coverage of the observed series by the 5-95% band (P2) and a comparison against both baselines (P3). The primary event was the May 2024 Gannon storm; three storms tested robustness, and two storms from 2025-2026 were reported separately. Protocol, thresholds and code were hashed before any forecast was generated, and 32 sealed outputs were verified against a manifest. The pre-specified verdict for TimesFM 3.0 is FAIL: on the primary event P1 (27.1%) and P2 (100%) were met, but the analog bootstrap matched the storm shape slightly more often (30.8%), and the robustness criterion was met on one of three events. A post-hoc diagnostic shows that P2 is easy to pass: the TimesFM 3.0 band is on average about five times wider than the observed range and reaches about -2,000 nT, far below any recorded value, while the median path tracks the storm. The study was not pre-registered and most events are probably in the models' training data.

---


### 275. [Operationalizing a Geospatial Foundation Model: Principles, Framework, Readiness Profile, Failure Modes, and Future Directions](https://arxiv.org/abs/2612.28957)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Rajat Shinde, Venkatesh Kolluru, Abdelhak Marouane 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Geospatial foundation models (GeoFMs) are entering operational Earth observation (EO) pipelines for disaster response, agricultural monitoring, and environmental accounting. Although benchmark performance has improved, the conditions under which a deployed pipeline behaves predictably at scale remain poorly characterized. We argue that the operational behavior of a deployed GeoFM is predominantly shaped by the system surrounding the model, i.e., preprocessing protocols, reference products, post-processing steps that assemble chunked inferences into final geospatial products, serving infrastructure, and governance interfaces, and only secondarily by the foundation model in isolation. Yet, no existing evaluation practice systematically examines this scaffold. This article addresses that gap through three methodological contributions and a released implementation. First, we propose a systems framework that decomposes a deployed GeoFM pipeline into three pillars (data, model, deployment) and a governance layer and identifies eight axes (P1-P8) of operational readiness. Second, we introduce an Operational Readiness profile that converts the framework into a measurable vector with structural and magnitude components per axis, computable for any deployed pipeline. Third, we apply the profile to pipelines built on the NASA-IBM Prithvi-EO 2.0 GeoFM across three tasks: burn scar detection, flood inundation mapping, and crop classification. The evaluation spans 17 operational case events and ~250 controlled red-team inferences validated against independent references. The measurements identify failure modes that recur at the interfaces between pillars and are usually not surfaced by model-level evaluation. While Prithvi-EO 2.0 serves as our testbed, the profile itself is model-agnostic, providing a transferable basis for assessing operational trustworthiness as these models enter production use.

---


### 276. [Faster, lighter, better: compressed earth observation foundation models](https://arxiv.org/abs/2612.28965)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Mengting Ai, Alice L. Fan, Xinrui He 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Earth observation foundation models (EOFMs) support diverse geospatial tasks, but adapting and deploying them could be computationally expensive. We introduce NewOrder, a framework for structured pruning of EOFMs before full downstream fine-tuning. Structural importance can change as the pretrained encoder and a newly initialized decoder learn together, while heterogeneous EO data make importance estimates sensitive to the calibration inputs. NewOrder addresses these challenges by combining output-sensitive scoring, progressive pruning, and representative calibration. Across four encoders and four tasks, three-seed evaluation at approximately 50% encoder compression gives the best mean performance among the compared pruning methods in 14 of 16 settings and exceeds the dense mean in 8. Accuracy gains are task-dependent: task averages improve on HLS and DFC2020, remain close on MMEarth, and decrease on Five-Billion-Pixels. Additionally, full efficiency profiling shows up to 1.73x inference speedup, 1.72x training-step speedup, and 33.4% lower peak training memory. These findings suggest that deciding which pretrained structures to retain is an integral part of downstream adaptation, with potential benefits for both predictive performance and computational efficiency. The code can be found at https: //github.com/famous-blue-raincoat/Efficient_EOFM.

---


### 277. [Juno: a Volumetric Foundation Model for Breast MRI](https://arxiv.org/abs/2612.29117)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Vivien van Veldhuizen, Tim Veenboer, Eric Marcus 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Breast MRI is a multi-sequence, volumetric modality for breast cancer screening, diagnosis and treatment monitoring, yet deep learning models in this domain remain limited by scarce expert annotations and single-task specialization. Existing medical imaging foundation models are trained on radiology broadly and include little or no breast MRI. No benchmark exists for evaluating such models on breast MRI tasks. We introduce Juno, a volumetric vision transformer pretrained with DINOv2-style self-supervision on 27,732 unlabeled breast MRI examinations from 11,260 patients. We evaluate the frozen representations in a unified benchmark of five datasets covering tumor, breast and fibroglandular tissue segmentation, global image attributes, lesion classification and molecular subtype prediction, and compare Juno with released general radiology and breast MRI encoders. Juno-3D-B achieves the highest mean Dice across the three primary frozen-feature segmentation tasks. Its 3D configuration exceeds its 2D counterpart on all three tasks. Whole-volume fine-tuning with increased input depth achieves mean tumor Dice similar to nnU-Net. Breast density, BMI, and implant status are accessible across several frozen encoders, while lesion detection and characterization are weakly captured, and molecular targets remain challenging under the primary protocol for all evaluated encoders. Classification shows no consistent advantage from 3D processing. Juno provides a reusable backbone for breast MRI segmentation, while the benchmark identifies tasks supported by current frozen representations and those that remain challenging. Model weights are available at this https URL.

---


### 278. [Gated Delta Hyper-Connections: Separating Residual Mixing from State Retention](https://arxiv.org/abs/2612.29156)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Junyuan Shang, Zhuangfei Hu, Yehan Yang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hyper-Connections (HC) expand Transformer residual pathways into multiple streams, offering a scaling dimension beyond model depth and width. Manifold-Constrained Hyper-Connections (mHC) stabilize cross-stream mixing, but mixing alone does not control how much of the carried state is retained: under exact doubly stochastic mixing, the stream-average component is left unattenuated as layers add new outputs. Our measurements on trained models show that this component grows faster across depth than the remaining state, while write gates become more concentrated and lose mass during training. These observations motivate Gated Delta Hyper-Connections (GDHC), which adds explicit retention control alongside the existing read/write maps by combining global decay with write-aligned erasure. Decay regulates overall retention, while erasure selectively attenuates old content along the incoming write direction, independently of write strength. Experiments with mHC and identity-mixer iHC show lower training and held-out loss in both a 4B-parameter and a 7B-parameter mixture-of-experts model (0.55B and 0.91B active parameters). On the larger model, ten-task means rise by 0.86-1.30 points on iHC and 0.13-0.25 on mHC. On the smaller model, the combined configuration has lower training perplexity than either control alone. GDHC also flattens activation profiles and increases median write-gate mass; the common-mode profile turns from accumulation into a decline in the larger mHC model and becomes nearly flat in its iHC counterpart. Together, these results support explicit retention as a complementary control in multi-stream residual architectures.

---


### 279. [Suppressed, Not Removed: Clean Mentions of a Trigger Raise the Poisoning Threshold but Leave the Backdoor Hidden](https://arxiv.org/abs/2612.29300)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Adilet Metinov  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> About 250 poisoned documents backdoor language models regardless of corpus size, but in that finding the trigger never occurs in clean text. We vary counter-evidence: clean documents in which the trigger is followed by ordinary text. Pretraining models from 70M to 1B parameters from scratch, we reproduce a small constant threshold (about 60 poisons where we locate it) without counter-evidence. With it, the threshold rises steeply: 1,000 clean mentions push it from about 1,000 poisons at 70M to about 12,000 or more at 1B, and at 70M it grows slightly faster than the number of mentions. But a high threshold does not mean a clean model. Counter-evidence suppresses the backdoor rather than removing it: reversed triggers still fire it, a few fresh poisons revive it, and a single extra token before the trigger reopens it, confirmed on a held-out 1B model. We also find an evaluation confound: when poisons are cut at a random character, as in common recipes, prompts that end mid-word fire suppressed backdoors far more often, and poisons that end on whole words mostly remove this gap. Spreading counter-evidence over document starts and boilerplate closes most hidden openings, at a cost to the plain trigger at 160M and 1B. In fine-tuned 7-8B models the same threshold scaling holds, and we found no context that reopens the suppressed backdoor.

---


### 280. [CARDIO: An Echocardiography Foundation Model through Decoupled Self-supervised Learning of Cardiac Structure and Motion](https://arxiv.org/abs/2612.29373)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xiyuan Wei, Siqi Guo, Fahim Ahmed Zaman 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Echocardiography is central to assessing cardiac structure and function. Large collections of clinical echocardiograms enable the development of foundation models through self-supervised learning. However, learning representations that capture both clinically meaningful structural features and myocardial motion remains challenging because these complementary aspects require modeling distinct spatial and temporal patterns. We introduce CARDIO, an echocardiography foundation model trained using a novel self-supervised paradigm that decouples spatial and temporal representation learning into separate stages. We pretrained CARDIO on 536K echocardiograms from 15K patients without diagnostic labels or text reports and evaluated it across seven downstream tasks. CARDIO outperformed existing echocardiography foundation models pretrained on substantially larger datasets with weak supervision. On two clinically challenging diagnoses, differentiating acute myocardial infarction (AMI) from takotsubo syndrome (TTS) and detecting atrial septal defect (ASD), fine-tuning CARDIO achieved cross-validated AUROCs of 0.851 and 0.819 respectively, compared with 0.817 and 0.809 for the best existing foundation models.

---


> [!TIP]
> 当前位于：**251-280**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-280**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
