# 🧠 大模型相关研究 | 2026年12月17日

> 本类共 **264** 篇论文：已确认 **236** 篇，待复核 **28** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**251-264**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-264**

---

### 251. [SIEVE: Scalable Interpretability & EValuation Engine](https://arxiv.org/abs/2612.24307)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jonathan F. Jao, Victoria R. Li, Yuxin Xie 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Studying, developing, and deploying large language models (LLMs) requires analyzing their behavior and internal representations. As LLMs are deployed widely, even rare model failure modes can have outsized impact, and researchers need scalable systems for LLM safety and alignment research. We present SIEVE (Scalable Interpretability \& EValuation Engine): open source infrastructure that supports diverse research workflows, ranging from red-team LLM auditing to real-time model observability. SIEVE supports foundational LLM operations at scale, including harvesting, storing, and viewing conversation rollouts, extracting internal activations associated with behaviors-of-interest, training interpretability models, and experimental cataloging and observability. On existing public research infrastructure, models are audited one at a time, so audit sweeps and internal probe training can take weeks. SIEVE makes compute budget scalable by handling the orchestration of compute so researchers don't have to. SIEVE's scheduler launches jobs by scaling them across a CPU plane, and a GPU plane serves activations from leased GPU pools behind one API. Jobs that need activations are admitted only while their model has ready GPU replicas. Datasets are frozen and content-addressed, so training jobs that fit interpretability models can be traced back to their source data. Over 84 days, our deployment of SIEVE ran over three thousand red-teaming audits and two thousand data-generation runs, training more than eight thousand model probes on 11 base models. One sweep of 1,076 audits, 437 run-hours (18 days run back to back), finished within 42.5 hours of launch. SIEVE has more than 10 active deployments, supporting an agent MCP server and a user-tested front-end web portal. Third-party researchers already use our software to accelerate LLM auditing, internal understanding, and catalog experiments.

---


### 252. [The Fidelity-Resolution Principle: When Fine-Grained Credit Helps or Hurts Reinforcement Learning](https://arxiv.org/abs/2612.24328)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Giuseppe Ettorre, Cosimo Galeone, Anna Ettorre 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning for reasoning models and agents increasingly assigns credit at fine temporal resolutions, assuming denser feedback accelerates learning. We show that this advantage depends on the fidelity of the value estimator at the resolution of credit assignment, and that no universal accuracy threshold determines when finer credit helps: errors with identical correlations to true transition values can have different structures, and the structure decides whether it helps.
In controlled MDPs, the advantage of localized credit reverses as transition-value fidelity $\rho_{\Delta V}$ decreases; at $\rho_{\Delta V}=0.05$ it is significantly worse than critic-free outcome-level training in all eight environments. Two properties of the error, not captured by correlation, govern this reversal. Persistence: errors fixed throughout training do not average away and can bias the gradient. Structure: errors shared across states the estimator treats alike nearly double the fidelity fine-grained credit needs to pay off ($\rho_{\Delta V}\approx0.39$ to $0.77$). Using the GAE parameter $\lambda$ as the resolution dial, the optimal $\lambda$ shifts toward coarser credit as fidelity decreases in all eight environments; below the crossover, even coarse credit fails to beat critic-free training.
On mathematical reasoning, a learned critic with state-value correlation 0.52 reaches a transition-value correlation of only 0.106 (95% CI [-0.004, 0.213]), a point estimate below the crossover range. Broad Monte Carlo branching needs 3.2-29.7 times as many interactions as critic-free training to reach the same performance in stochastic tabular worlds.
Credit resolution should not exceed the fidelity the estimator can support at that resolution. The admissible resolution depends not on accuracy alone, but on the structure and persistence of the error and on the method it is compared against.

---


### 253. [Modality-View Collaborative Expert Learning for Multi-Modal Aerial Person Re-Identification: A New Benchmark](https://arxiv.org/abs/2612.24352)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Fuhu Wu, Zhixing He, Xixi Wan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-modal aerial person re-identification (ReID) aims to retrieve the same pedestrian across images captured by unmanned aerial vehicles (UAVs) using complementary multi-modal information. Unlike conventional ground multi-modal ReID or single-modal aerial ReID, this task simultaneously faces modality heterogeneity caused by different imaging mechanisms and severe viewpoint variations introduced by dynamic UAV motion. However, existing methods are not designed to handle both challenges jointly. To this end, we propose the Modality-View Collaborative Expert (MVCE) network, a unified framework for multi-modal interaction and aerial viewpoint enhancement. We first design a Modality Mutual Enhancement (MME) block that enhances local fine-grained details and global context across modalities. We then propose a View-Aware Mixture of Experts (VA-MoE) module to model aerial viewpoint variations. VA-MoE applies Feature Rotation Augmentation (FRA) to simulate spatial rotations in the feature space and routes the rotated features to shared and view-specific experts. We also construct MAP1233, a large-scale benchmark dedicated to multi-modal aerial person ReID. It contains 131,628 images in spatially aligned RGB and thermal infrared (TIR) pairs, captured by a UAV with coaxial dual lenses under daytime and nighttime conditions, at different flight altitudes, and from diverse viewpoints. On MAP1233, MVCE achieves 53.1% mAP and 67.0% Rank-1 accuracy, outperforming the best ground multi-modal and UAV single-modal methods by 4.1% and 4.7% mAP, respectively.

---


### 254. [PhysFD: Synthesizing Signals from Physics for Fault Diagnosis Foundation Models](https://arxiv.org/abs/2612.24409)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zeji Li, Minxuan Hu, Linfeng He 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Driven by the surge of pre-training paradigms, time-series foundation models have achieved promising performance across different tasks and exhibited remarkable adaptability with limited samples. However, dedicated foundation model development for non-stationary industrial signals remains in a nascent stage, particularly in rotating machinery fault diagnosis, which is vital to averting unplanned downtime and ensuring operational safety. This development is fundamentally constrained by triple bottlenecks: extreme dataset imbalance stemming from isolated collection; incomplete coverage of the physical condition space due to discrete and sparse operating conditions; and low scalability caused by the destructive nature of fault data acquisition. To address these challenges, we propose PhysFD, a physics-driven foundation model for fault diagnosis. By integrating fault mechanisms with sampling across the physical condition space, we synthesize physically consistent and accurately labeled fault signals along with corresponding physics-driven formulas. This correspondence enables us to construct a large-scale paired dataset to pre-train PhysFD via cross-modal alignment. Extensive few-shot evaluations across 20 real-world datasets demonstrate that PhysFD outperforms the strongest baseline by an average of 17.2% in accuracy and 19.0% in F1 score. Additionally, pre-training on our physics-driven synthesized data yields a 6.8% improvement over real-world data under equivalent scales.

---


### 255. [ClosurePlan: Executable and Least-Privilege Action-Space Compilation for Multi-Step Tool Planning via AND-OR Precondition Closure](https://arxiv.org/abs/2612.24421)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Guanqiao Chen, Qian Lin, Guanxu Yu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Foundation-model agents plan over tool catalogs far larger than their context, so a pre-planning step must decide which actions the planner may use. Today this step ranks tools by relevance, like document retrieval, and breaks two planning invariants: a plan fails when one transitive prerequisite, such as an authentication call, is left out, and destructive operators are exposed when safer ones would serve. We treat the step as action-space compilation: choosing a token-budgeted action set that is executable and least-privilege by solving a risk-aware AND-OR precondition closure problem. We prove the problem strongly NP-hard and show that greedy closure can be arbitrarily bad. ClosurePlan solves it exactly with a lazily cut mixed-integer program, or in milliseconds with LP-certified packing that escalates to the exact solver only when its certificate is loose. Across five catalogs and seven planners, ClosurePlan admits no tool with a missing prerequisite, raises AppWorld task completion from 0.0% to 8.9-29.8%, Pareto-dominates matched greedy closure with 7.4-8.2% less high-risk exposure at non-inferior completion, and cuts prompt-injection exposure from 63.2% to 29.2%.

---


### 256. [Rethinking Semantic Segmentation Strategies for Earth Observation Foundation Models](https://arxiv.org/abs/2612.24482)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Filip Wolf, Blaž Rolih, Luka Čehovin Zajc  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Foundation models are increasingly used as pretrained backbones for dense prediction tasks in Earth observation, such as segmentation, where downstream adaptation is commonly performed by attaching large hierarchical decoders, such as UPerNet, to backbone features. While often effective, this design inherits assumptions from classical segmentation pipelines, namely that the extracted features are already well-suited to the downstream task. In this work, we show that this is not always the case across diverse Earth observation semantic segmentation tasks. We therefore revisit the downstream adaptation stage of foundation models for Earth observation segmentation and investigate whether such heavy decoder architectures are necessary. We propose a lightweight adaptation framework that augments the backbone with a detail-oriented input encoding module and an efficient segmentation head that integrates these features with pretrained foundation model representations. Compared with commonly used decoder-based approaches, the proposed design requires significantly fewer additional parameters while maintaining strong computational efficiency. Extensive experiments across seven optical and multispectral Earth observation segmentation datasets and multiple backbone architectures show that the proposed approach consistently outperforms standard UPerNet-based fine-tuning while requiring substantially less memory and compute. These results suggest that effective adaptation of foundation models for Earth observation should prioritize efficient feature upsampling and detail-oriented input encoding over increasingly complex decoder architectures. Code: this https URL.

---


### 257. [HelixLoop: Scaling Looped Transformers with Loop Transition Blocks](https://arxiv.org/abs/2612.24497)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Muhan Xiao, Shijian Li  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped Transformers scale effective depth by repeatedly applying a weight-shared stack. Even with Attention Residuals, uniform looping suffers diminishing returns after a few passes, with abrupt readout shifts at shared exits while completed blocks remain static once written. Inserting linear recurrent mixers inside shared layers lowers loss, but can severely degrade exact associative recall. We introduce HelixLoop, separating unshared prelude and coda layers around an intact standard-attention core with a lightweight Loop Transition Block at each pass exit. Alongside Attention Residuals, these updates form a read-write dual stream that uses each pass increment and trajectory summary to rescale completed blocks and refine the final block while keeping every entry individually readable. Comparing local and recurrent boundary kernels in fixed-depth training reveals a core-depth memory trade-off, as compact cores benefit from recurrent state whereas deeper cores let zero-state local updates match quality at lower latency. Across 140M and 370M pretraining, HelixLoop surpasses uniform looped baselines at comparable parameter counts, preserves 100% four-pass 2k Passkey recall, and at 370M its 36-layer local variant nearly matches the validation loss of our strongest 48-layer ARLoop-SW baseline while cutting FLOPs by 22.6%, KV cache by 25%, and optimized decode latency by 14.4%.

---


### 258. [Sage Evolve: A Self-Evolving Framework Driven by Blackbox Dynamic Observation](https://arxiv.org/abs/2612.24800)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Guangran Cheng, Youqing Fang, Xincong Hu 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Sustaining self-evolving post-training hinges less on training execution than on whether evaluation continuously surfaces genuine capability gaps, as static, exposed benchmarks saturate quickly and invite overfitting or rubric gaming. We present \projectname{} 1.0, an open-source framework built on a dual-loop architecture that pairs model optimization with dynamic capability observation. While observation continuously steers training priorities, its evaluation component, Sage Atlas, evolves independently of training feedback to prevent leakage and gaming. Specifically, Sage Atlas shifts evaluation from fixed tests to dynamic item banks, from single benchmarks to capability matrices, and from white-box exposure to black-box isolation, backed by causal consistency checks, fixed anchors, and versioned archival. On the execution side, \projectname{} turns diagnostics into iterative updates via experiment-tree memory, strict data gates, and cross-round skill distillation. Applied to a 35B-parameter MoE model (3B active), Sage-Evolve-35B-A3B outperforms multi-generation baselines, with gains transferring strongly to public benchmarks---reaching 97.8 on RULER 128K, 95.8 on MRCR v2 256K, and 84.2 on IFBench.

---


### 259. [A foundation model of visual brain activity across modalities and species](https://arxiv.org/abs/2612.24909)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Dongyang Li, Fan Ye, Liyuan Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most brain foundation models are specific to a single recording modality or species. Here we introduce NeuroPlato, a model that maps between visual stimuli and neural recordings by aligning them in a shared representation space. Our training and evaluation corpus comprises 4.4 million human and macaque trials. We jointly pretrain the neural backbone from scratch on electroencephalography, magnetoencephalography, functional magnetic resonance imaging, multi-unit activity and local field potentials. With repetition-averaged embeddings, top-1 image retrieval accuracy among 200 candidates reaches 96.3% on THINGS-EEG2 and 81.2% on THINGS-MEG. Under a common linear read-out protocol, NeuroPlato achieves the highest encoding scores among the models tested on six benchmarks. Both decoding and encoding improve as the training corpus grows. NeuroPlato also predicts neuronal responses in each of two held-out macaques from human recordings, electrode descriptors and unlabelled target responses without fitting a read-out to the target animal. An earlier version adapted to mice improves image and video decoding across five datasets, including our chronic Neuropixels recordings. Object representations align across humans and macaques. Dimensions preferentially represented in higher macaque visual areas tend to peak later in human electroencephalography and magnetoencephalography.

---


### 260. [BoRSI: Brain-Oriented Recursive Self-Improvement for Agents](https://arxiv.org/abs/2612.24958)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yanjing Yang, Lyuye Zhang, Shi Yan 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Self-improvement enables general-purpose agents to accumulate capabilities and adapt to new tasks. Yet task-specific learning can overfit feedback and interfere with prior knowledge, limiting memory generalization. To address this problem, we design BoRSI (Brain-oriented Recursive Self-Improvement), a cognitive agent motivated by complementary learning systems and sleep-related memory consolidation. Rapid hippocampal encoding and integration into cortical knowledge motivate preserving individual evidence while consolidating shared relations. BoRSI organizes this process through episodic, long-term, and working memory. Within long-term memory, Abstraction links diagnosed episodes into generalizable experience anchors with explicit roles, relations, and applicability boundaries. Reverse Grounding binds these roles to current entities and reconstructs task-specific Chain-of-Thought Action. Independent verification updates the evidence supporting or restricting subsequent reuse. This architecture couples experience consolidation with action reconstruction throughout self-improvement. BoRSI achieves leading performance across three standard benchmarks and one long-horizon software-engineering benchmark, resolving 83.93% of held-out DeepSWE tasks and completing 94.64% of AppWorld computer-use tasks. The results support experience reuse through this brain-inspired organization of agent memory.

---


### 261. [AnchorOpt: Structured Runtime Optimization in Agent Harnesses](https://arxiv.org/abs/2612.25069)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Wei Sun, Tenzin Gyaltsen, Ruofeng Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agent harnesses govern consequential runtime decisions around language models, including tool invocation, persistent-state modification, and error recovery. Optimizing these decisions jointly is challenging: intervention placement determines what can be observed and executed, signals and policies must be designed together, and local modifications interact through downstream trajectories. We introduce AnchorOpt, a structured runtime optimization framework that decomposes this coupled runtime-control problem into tractable local decisions within a fixed agent loop. First, backward localization identifies consequential decisions from residual failures, while runtime boundaries constrain observable signals and feasible interventions. Second, the optimizer searches for local policies under available signals and expands the signal representation when search stalls. Third, accepted controllers are installed sequentially, with residuals re-mined and candidates evaluated against the evolving incumbent by their downstream task value. The resulting controllers have explicit runtime activation and execution semantics. Experiments on BFCL Agent Memory and AppWorld demonstrate improvements across multiple host models and environments. We further show that local runtime optimization can complement global prompt optimization, yielding additional gains when composed with GEPA. Finally, we evaluate optimization and deployment costs, cross-host transfer, repeated-execution reliability, and constraint-mitigation trade-offs.

---


### 262. [Theta: A Foundation Model of Neural Networks](https://arxiv.org/abs/2612.25075)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Boris Knyazev, Urban Lutz, Damian Falk 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Today's neural networks learn from text, images, or code. We introduce Theta, a foundation model that learns from neural networks themselves by encoding and decoding their weights directly. Theta is a family of transformer autoencoders (200M, 1B, and 3B parameters), each pretrained without labels on 170B weight tokens from 50,000 open-weight models, which we curate from a pool of more than 3.2 million models on Hugging Face. It compresses the weights of an arbitrary network 2x into a smooth, differentiable latent space and decodes latents back into functional weights. Although Theta is only pretrained with a reconstruction objective, it shows several capabilities out of the box: (i) Embedding, (ii) Reconstruction and refinement, and (iii) Latent optimization. Larger Theta models are better on most tasks, and at equal compute a larger model helps more than more training tokens.

---


### 263. [NeoGFM: A Prior-Fitted Graph Foundation Model for Node and Link Tasks](https://arxiv.org/abs/2612.25112)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Borun Shi, Alfred Clemedtson  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Graphs naturally represent a variety of real-world connected data. Many graph problems map to predictive tasks on nodes and edges. Classical algorithmic methods and supervised machine learning models such as graph neural networks have been used to solve such problems. However, they often underperform, are bottlenecked by expressiveness, or require significant end-user expertise. Recent advances in prior-data fitted networks on tabular data have revolutionized classification and regression on this similar modality. In this paper, we introduce NeoGFM. It is a transformer-based model with neighbour attention trained on synthetic graph prior that support node and link tasks. We introduce a general graph prior generating scheme that creates diverse graphs with complex interactions between node features, targets and topology. We benchmark on 41 real-world datasets using comprehensive evaluation protocols, against classical methods, graph neural networks and other graph foundation models. NeoGFM consistently ranks among the top, while having faster inference and lower memory overhead. We provide detailed analysis of our prior, architecture and training process. All code and weights are open-sourced.

---


### 264. [SafeUMM: Safety Alignment of Unified Multimodal Models with Learned Refinement and Utility-Aware Rewards](https://arxiv.org/abs/2612.25141)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Viet Nguyen, Chi Tran, Anh Nguyen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified multimodal models (UMMs) integrate multimodal understanding and image generation within a single model, but improving safety across both capabilities while preserving utility remains challenging. Our analysis shows that directly optimizing both tasks with GRPO and safety rewards improves understanding safety but does not improve image safety, whereas zero-shot prompt rewriting improves image safety but weakens generation quality on benign prompts. We propose SafeUMM, a safety alignment framework for UMMs that combines learned prompt refinement with utility-aware reward design. SafeUMM uses the model's understanding ability to rewrite harmful generation requests into safer alternatives before image synthesis, while leaving benign requests unchanged. To guide this process, we design rewards that balance safety with helpfulness, preservation of benign intent, and image faithfulness. These rewards discourage the model from achieving safety by discarding useful content. Understanding, refinement, and generation are jointly optimized with GRPO using separate advantages for each branch. Experiments on Janus-Pro and BAGEL show that SafeUMM improves safety in both understanding and generation while largely preserving their general capabilities.

---


> [!TIP]
> 当前位于：**251-264**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-264**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
