# 🧠 大模型相关研究 | 2026年12月23日

> 本类共 **578** 篇论文：已确认 **530** 篇，待复核 **48** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**551-578**（第 12/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | **551-578**

---

### 551. [Code2Anything: Agent Harness and World Model Co-Evolution](https://arxiv.org/abs/2612.32888)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ziyang Xu, Wei Wu, Zeyu Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When observations diverge from predictions, an agent must determine what to revise in its world model or in the procedures that govern how it observes and acts. In Code2Anything, we examine how executable world models and agent harnesses co-evolve through successive rounds of interaction and revision. Executable code can predict state transitions, construct environments, and generate observations. Agent harnesses use these capabilities to plan actions, execute them, and collect feedback. Retained changes to the world model guide later actions, while retained changes to the harness shape the evidence used to test and revise the model. We compare systems by what they revise, from world models and policies to harnesses and improvement procedures, and by how they retain those changes in external memory, learned parameters, or executable code. Reusing a skill brings a learned solution to a new task, while revising the procedure that produced it changes how the agent learns from later experience. Predicted transitions can be checked against independent observations, constructed environments against behavioral specifications, and retained procedures through their performance on later tasks. Whether changing how the harness collects evidence improves subsequent model revisions and decisions remains open. Comparing joint revision with model-only and harness-only updates on the same tasks under matched budgets would clarify the benefit of updating both. A longer-term question is whether recursive self-improvement can sustain this co-evolution across tasks as agents learn to revise the very procedures they use to propose and test changes to their world models and harnesses.

---


### 552. [Complementing morphometric learning with a frozen MRI foundation model for brain age estimation](https://arxiv.org/abs/2612.32929)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Abd Ur Rehman, Muhammad Umar Farooq, Azka Rehman 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Brain age estimated from structural magnetic resonance imaging (sMRI) is a candidate biomarker of brain health in ageing and neurodegenerative disease. Morphometric models are anatomically interpretable, but their reliance on predefined regions limits their attainable accuracy, which has motivated more advanced deep learning approaches. Foundation models (FMs) represent the latest of these advances, yet how to utilize them effectively for brain age estimation remains largely unexplored. We propose a hybrid framework that averages the predictions of a multi-layer perceptron (MLP) trained on morphometric measurements and a ridge regression model fitted to embeddings from a frozen FM pretrained on sMRI (3D-Neuro-SimCLR). On held-out healthy participants of the multi-site OpenBHB dataset, the proposed framework achieved a mean absolute error of 2.816 years, significantly outperforming both the morphometric-only (3.054 years) and best single-FM (3.382 years) pipelines. In comparisons with four other FMs and ten alternative morphometric regressors, this pairing gave the lowest error: the MLP outperformed every other morphometric regressor, and 3D-Neuro-SimCLR improved it the most. The results highlight the potential of hybrid approaches in which frozen FMs complement interpretable morphometric models.

---


### 553. [Subject Identity as a Shortcut: Rethinking Self-Supervised Pretraining for EEG Foundation Models](https://arxiv.org/abs/2612.32939)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ziyuan Zhang, Xu Zhang, Yang Zheng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electroencephalography foundation models (EEG-FMs) promise to learn transferable neural representations from unlabeled corpora, yet whether self-supervised pretraining achieves this remains unclear. We audit frozen representations of five released EEG-FMs across five canonical brain--computer interface (BCI) benchmarks using linear probing, variance decomposition, $\textit{t}$-SNE, and representational similarity analysis. A consistent pattern emerges: pretraining strengthens subject identity information without comparable gains in task-related information, revealing $\textit{subject identity shortcuts}$ as a shared failure mode of prevailing EEG self-supervised paradigms. To identify the underlying mechanisms, we pretrain MAE-style and MoCo-style EEG-FMs on a multi-source corpus. Masked reconstruction preferentially exploits subject-related spatial structure over temporal context, whereas contrastive learning leverages subject differences for positive-pair consistency and separation from predominantly cross-subject negatives. Consistent with strong identity encoding, linear probes on frozen EEG-FMs match or outperform fully trained EEG baselines on cross-session biometric identification. Euclidean-aligned targets fail to suppress this shortcut in MAE, whereas same-subject negatives reduce it in MoCo without reliable task gains. These results motivate EEG-specific objectives that explicitly learn transferable task-related representations.

---


### 554. [RADAR-Fuse: Beyond Ensemble Consensus via Disagreement-Aware Fusion of Pathology Foundation Models](https://arxiv.org/abs/2612.32954)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yekai Shen, Yuqian Wang, Zishun Liao 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pathology foundation models (PFMs) learn different representations of the same tissue, offering complementary information for whole-slide prediction. Output averaging leaves local differences between expert responses implicit, while heterogeneous feature spaces hinder patch-level feature fusion. We propose Reliability-Aware Disagreement for Aligned Routing and Fusion (RADAR-Fuse), a patch-level multi-PFM fusion framework. Prototype-guided semantic alignment matches cross-model prototypes and uses their intersecting patches as shared semantic anchors, establishing a common space for local feature fusion. A soft router jointly leverages aligned embeddings, local predictive disagreement, and WSI-level expert reliability context to assign patch-specific expert contributions. A unified multiple instance learning predictor then aggregates the fused patch representations into a slide-level prediction. We evaluate RADAR-Fuse on ten TCGA classification tasks, the EBRAINS official split, and six survival prediction tasks. It improves balanced accuracy over output ensembling on eight of ten TCGA tasks, achieves a 1.27-percentage-point gain on EBRAINS, and increases mean C-index from 0.640 to 0.661 across six survival tasks. Matched ablations support the benefits of semantic alignment and the joint use of reliability and disagreement. More broadly, our work highlights a general paradigm in computational pathology: aligning shared semantics while exploiting reliable local disagreement to enable adaptive collaboration among heterogeneous PFMs.

---


### 555. [From Failures to Evolution: Behavioral Rubrics for Self-Evolving Agent Harnesses](https://arxiv.org/abs/2612.33053)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ruishan Fang, Xin Ye, Huaisheng Zhu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents increasingly rely on external agent harnesses that manage context, tools, and execution strategies beyond the underlying model. Automated harness evolution offers a practical path toward recursive self-improvement (RSI) for self-evolving agents, continually enhancing agent capabilities without updating model parameters. Although existing approaches leverage execution evidence and structured feedback to iteratively modify agent systems, they typically lack an intermediate behavioral specification that separates what the agent should do from how the harness realizes it. Such a specification should capture desired behaviors, applicable contexts, and boundary constraints while remaining independent of specific harness implementations. We propose rubric-guided harness evolution (RHE), which introduces behavioral rubrics as an implementation-agnostic interface between execution evidence and harness modifications. By decoupling behavioral objectives from concrete harness realizations across prompts, memory, tools, and middleware, a single rubric can guide diverse implementations of the same behavioral requirement. A hierarchical experience memory further preserves the provenance among execution evidence, behavioral rubrics, and historical realizations, enabling continual reuse across evolution iterations. We evaluate RHE on SWE-bench Verified and AppWorld across three backbone models, where it consistently outperforms existing harness-evolution and experience-based self-improvement methods. Cross-environment transfer experiments further show that behavioral rubrics discovered on SWE-bench Verified transfer effectively to AppWorld, demonstrating that behavioral rubrics enable generalizable harness evolution for self-evolving agents beyond trajectory-specific optimization.

---


### 556. [Beyond OOD: Evaluating Large Foundation Models via Out-of-World Distribution](https://arxiv.org/abs/2612.33194)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Guanyu Chen, Anqi Chen, Tianrun Xu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large Foundation Models (LFMs) have shown strong performance across diverse tasks, yet it remains unclear whether such performance reflects genuine cross-distribution generalization or interpolation over web-scale pretraining data. Conventional out-of-distribution (OOD) evaluation is ineffective, since the boundaries of LFM pretraining corpora are opaque and data contamination is difficult to rule out. We construct counter-world rules that conflict with regular-world input--output semantics, introduce them through limited source fine-tuning, and evaluate transfer to a target domain with a different input distribution under the same rules. This leads to Out-of-World Distribution (OOWD), an OOD-like evaluation framework that approximates conventional OOD testing through a controlled extension of the pretrained model's training experience. We instantiate OOWD across diverse generalization settings, including symbolic-to-verbal mathematical, program-to-natural-language, cross-style visual, and text-to-image transfer. Across these settings, we find that LFMs consistently transfer counter-world rules from the source domain to unseen target domains, whereas small models fail despite also fitting the source-domain data. Mechanistic analyses associate transfer with deeper layers and sparse causally relevant components. We further convert the principle into algorithmic design, OOWDAlign, for improving the generalization of scratch models.

---


### 557. [LoRASweep: Selective Post-Revocation Backdoor Recovery for Federated LoRA under Secure Aggregation](https://arxiv.org/abs/2612.33203)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Shuai Wang, Youliang Tian, Zuan Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> In federated low-rank adaptation (LoRA) of LLMs, norm-bounded backdoors can persist after revocation under sum-only secure aggregation (SecAgg). Fifteen honest rounds after revocation at round 5, FLoRA's mean attack success rate (ASR) remains 58.07% on Phi-3.5-mini-3.8B and 98.70% on OpenChat-3.5-7B despite exact-product aggregation. Swapping $0$ and $\Delta_*$ between two silos of weight $p$ preserves the sum, implying worst-case expected Frobenius error $\geq\frac{p}{2}\|\Delta_*\|_F$ for single-round fixed-weight deletion before truncation. If compromise onset is unknown, rollback may restore poison or erase recent skills.
LoRASweep pairs stratified $\log\det$ replay of private labeled data with sum-only anisotropic decay under a factor-Gram norm bound. Replay keeps rare skills visible in aggregate updates. The server uses their exponential moving average to attenuate unsupported directions at fixed rank. Low-rank sketches accelerate server-side maintenance relative to dense SVD without extra SecAgg rounds. We derive conditional bounds on recovery, subspace error, and triggered-loss deviation. Training-time maintenance yields 0/128 ASR on 1.5B--7B models and improves 5-shot MMLU over FLoRA by 0.10--0.79 percentage points. After revocation, LoRASweep reduces residuals and perplexity debt on Phi-3.5 versus matched-speed isotropic decay. Across two AG News compromise windows, it improves early new-class accuracy and reduces trigger exposure versus uniform decay at matched residual reduction. Relative to round-10 rollback, it raises worst-case early accuracy (34.1% vs. 28.7%) and lowers worst-case final ASR (6.3% vs. 8.5%) at higher cumulative risk. On OpenChat-7B (99.5% mean initial ASR), LoRASweep and LoRASweep-U first met ASR and perplexity thresholds after 4.3 and 4.0 rounds on average, respectively. ASR did not rebound over five rounds without maintenance or replay.

---


### 558. [EQUIP: Towards a Diffusion Foundation Model for PDEs under Partial Observations](https://arxiv.org/abs/2612.33358)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Davide Gallon, Philippe von Wurstemberger  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion models can solve partial differential equation (PDE) problems in which only partial observations are available, but they are typically trained for one fixed equation. We introduce EQUIP, a latent diffusion model which is trained on a whole class of PDEs and receives a symbolic representation of the equation as conditioning input. To the best of our knowledge, EQUIP is the first generative model for PDEs whose conditioning input describes the equation itself, thus bringing the approach of equation-conditioned foundation models from operator learning to diffusion models. EQUIP jointly generates PDE solutions and their input functions (e.g., source terms) and imposes the observations and the PDE at sampling time, so that the same model can be applied to forward and inverse problems without retraining. We test a single EQUIP model on six families of linear and nonlinear stationary PDEs with sparse observations. On the forward and inverse problems for these families EQUIP is more accurate than physics-informed neural networks, the only established method of comparable generality, in 10 of 12 cases and by a clear margin in all inverse problems. In addition, on the Poisson and Helmholtz benchmarks it achieves lower errors in the inverse problem than all existing diffusion models from the literature which are trained specifically for one of these equations.

---


### 559. [DINOv3.AVS: Aligning then Adapting DINOv3 with Modality-Customized Experts for Audio-Visual Segmentation](https://arxiv.org/abs/2612.33359)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Miao Zhang, Tianrui Hui, Shaofei Huang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Audio-Visual Segmentation (AVS) aims to identify and delineate sounding objects in video frames according to the input audio. Although DINOv3 provides strong dense visual representations, directly adapting it with pixel-level segmentation supervision leaves its features weakly conditioned on sound and learns audio-visual correspondence only indirectly. We propose this http URL, a progressive framework for adapting DINOv3 to AVS. First, we introduce a Modality-Customized Mixture-of-Experts (MCMoE) adapter that separates visual prior preservation, audio conditioning, and cross-modal interaction into visual, audio, and synergistic expert pathways. Their complementary outputs convert the original audio-agnostic DINOv3 visual features into audio-conditioned multimodal representations. Second, we design an Align-then-Adapt (ATA) strategy to decouple object-level correspondence learning from pixel-level segmentation adaptation. Its foreground alignment stage explicitly aligns sounding-region representations with matched audio using foreground contrastive and audio-conditioned margin objectives, followed by segmentation-oriented adaptation under dense AVS supervision. Extensive experiments on the AVSBench and VPO datasets show that our this http URL achieves state-of-the-art performance.

---


### 560. [ViFlow-KV: Visual-Flow Guided KV Eviction For Multimodal Reasoning](https://arxiv.org/abs/2612.33367)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Hengbo Xu, Shengjie Jin, Yujie Guo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-horizon multimodal reasoning combines dense visual inputs with growing textual trajectories, making KV cache memory a major inference bottleneck. However, existing KV cache eviction methods treat visual input and textual reasoning states separately, overlooking their evolving interactions. Our analysis reveals an evolving visual flow: as reasoning progresses, attention to original visual states declines, while visual evidence is progressively embedded into generated textual states serving as carriers for subsequent reasoning. These textual carriers provide an additional pathway for accessing visual evidence, receiving substantially greater attention when the same evidence is reactivated. Building on this insight, we propose ViFlow-KV, a training-free KV eviction framework for multimodal reasoning. At each eviction step, ViFlow-KV dynamically reallocates each KV head's budget to capture temporal shifts in modality demand, while incorporating visual-anchor signals to estimate the importance of both visual and textual states. As a result, ViFlow-KV can maintain access to critical visual evidence by retaining fewer original visual states while preserving their textual carriers. Extensive experiments show that ViFlow-KV consistently outperforms existing methods, retaining full attention performance with a 2k token budget matching the visual input, while achieving up to $3.74\times$ throughput speedup. Our project is available at this https URL.

---


### 561. [Shorter Answers Do Not Imply Less Generation: A Channel-Separated Analysis of Prompt-Level Cost Controls](https://arxiv.org/abs/2612.33786)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Siyi Li, Xinyu Qin, Hanjun Luo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When practitioners add directives like be brief or no step-by-step reasoning to a reasoning-model prompt, the returned answer gets shorter, but the model also produces a reasoning trace that is billed yet invisible to the prompt author. We ask whether a shorter answer actually implies less total generation. Recording the two channels separately across 19 prompt constraints and 432,000 calls, and calibrating every ratio against a null built from repeated executions of the unchanged prompt, we find a systematic dissociation in which 8 of 19 constraints shorten the answer without reducing the reasoning trace, and 5 increase it. The sharpest case is no step-by-step reasoning, which cuts the answer to 0.38 of baseline while raising total generation to 1.17. Instructions that explicitly name the computation are no better, splitting evenly between reducing and increasing the channel they address. On replayed episodes of a deployed agentic summariser, 8 of 19 constraints raise generation per query, and 9 end above break-even once retries are charged. Answer length is not a valid proxy for generation cost on reasoning models.

---


### 562. [A foundation model for label-efficient analysis of ocular surface images](https://arxiv.org/abs/2612.33899)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Meilu Zhu, Zhiwei Wang, Yuxing Li 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Ocular surface diseases are diagnosed from heterogeneous images, but labelled data are scarce and most ophthalmic foundation models target the retina. We continued the self-supervised pretraining of DINOv3 on 123,703 ocular surface images from seven imaging domains and compared the resulting model, OSDFM, with 11 other foundation models on 23 tasks. With frozen features, OSDFM ranks first among 12 models in linear probing and frozen segmentation. With 10% of the training labels, fine-tuned OSDFM reaches a mean area under the receiver operating characteristic curve of 0.805 versus 0.726 for DINOv3, and its frozen features retain 91% of their discriminative performance under severe image degradation (DINOv3, 79%). In a reader study with six ophthalmologists, keratitis diagnostic accuracy is 57% with and 46% without model assistance. Here, we show that OSDFM enables label-efficient and robust analysis of ocular surface images, matches the strongest models after full fine-tuning and assists ophthalmologists.

---


### 563. [KiroLean: Lean-Checked Contracts for Context, Memory, and Tool Use in Agent Harnesses](https://arxiv.org/abs/2612.33911)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yaroslav Kharkov, Ferhat Erata, Behrooz Omidvar-Tehrani 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic harnesses can be modeled as interacting extended state machines that assemble context, maintain persistent memory, and coordinate tools and concurrent tasks. Coupled through events and shared state, these components determine what a model observes and which actions take effect. Checking their correctness contracts requires reasoning about subtle edge cases that can elude unit tests. We present KiroLean, a workflow in which coding agents construct executable Lean models, attempt proofs, and connect model results to implementations through differential testing and counterexample replay. Applied to open-source KiroCrew, the workflow exposes correctness failures in context management, concurrent execution, and tool-use enforcement. Proofs establish scoped guarantees for ownership, tool permissions, persistence, and cancellation, while counterexamples flag potential implementation bugs. The analysis resulted in merged harness fixes, demonstrating a practical path from formal Lean contracts to harness repair in production. Our work suggests that model proofs and reproduced counterexamples can provide checkable evidence about harness properties and guide verification-driven harness improvement.

---


### 564. [Distilling World Understanding from Video Generators for Robot Control](https://arxiv.org/abs/2612.34092)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zhijing Cheng, Xuancheng Zhang, Jizhe Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video generation models have shown promising results in robot control through future scene generation supported by their implicit understanding of the physical world. However, generating realistic textures does not guarantee an accurate representation of physical properties such as depth and motion, which are important for robot control. To leverage Knowledge for Robot control from the implicit Understanding in video Generators, we propose KRUG, a two-stage framework based on generation as understanding. To activate this implicit world understanding, we apply multimodal instruction tuning to a pretrained video generator using a small amount of multimodal data, yielding a single World Understanding Expert that generates depth, surface normals, segmentation masks, or optical flow conditioned on modality-specific instructions. The challenge is to transfer this understanding to a student policy that uses RGB as its only visual input. We introduce World-to-Action Distillation (W2AD), which uses the expert as a frozen teacher and aligns features retrieved from the teacher and student using the same action queries to guide action prediction. For model training, we construct a multimodal embodied AI dataset by annotating RGB videos from nine sources, with 600,000 training clips and over 1,200 hours counted across available modalities. KRUG achieves strong performance on RoboTwin 2.0 and advances the state of the art on DexJoCo with an average success rate of 60.4%.

---


### 565. [Perceiving Before Cognizing: Agentic Visual Enhancement for Robust Document Parsing](https://arxiv.org/abs/2612.34107)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Boming Chen, Yuanqi Shao, Zining Wang 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern document parsing models perform well on clean images but remain vulnerable to real-world visual degradations, motivating input enhancement to improve robustness across parsers. Yet document-dependent enhancement effects and potentially erroneous tool choices call for adaptive policies that can reassess intermediate results and explore alternative paths. We propose Perceiving Before Cognizing, which defines visual enhancement before parsing as an independently learnable interactive decision-making task, using parsing utility to guide optimization and improve the accessibility of task-relevant visual evidence. We introduce the AgenticDoc framework to support the reuse of this enhancement capability across parsers. To support policy learning for this task, we introduce Action-to-Token On-Policy Distillation (A2T-OPD), which bridges the gap between action-level teacher supervision and token-level generative policy learning. AgenticDoc improves all 13 evaluated parsers on Wild-OmniDocBench by 7.15 on average, including an average gain of 7.44 across nine parsers not used for training feedback. Overall performance on OmniDocBench v1.6 documents is preserved, with an average score change of +0.41. On PureDocBench, average gains across ten parsers reach 2.48 across the three scenarios.

---


### 566. [O-Machine: Asynchronous Agent Harnesses for Persistent Intelligence](https://arxiv.org/abs/2612.34304)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xiaohang Nie, Zhengxi Yu, Youling Xiang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As agents take on longer tasks, limited human attention favors a single persistent interface for conversation, external triggers, and background work. A new message may ask an unrelated question or revise a task already underway. A sequential ReAct loop delays the question, while eager execution can make the revision arrive too late. We introduce O-Machine, an asynchronous harness that lets a single agent run multiple tasks concurrently. It runs speculative trajectories on shared snapshots, coalesces revisions while effects remain revocable, and checks semantic commutativity before commit. Across AppWorld with InterventionBench, Gaia2, and 2,000 simulated worlds spanning 8K to 1M initial tokens, O-Machine cuts quick-request latency by a factor of 11 to 18 and session API cost by 38% to 55% relative to queueing. It reduces cost by 16% to 49% relative to buffered strict optimistic concurrency control. In simulation, the mean commit violation rate is 0.14%, with zero uncommitted action leaks.

---


### 567. [REPLAIER: Investigation of Cross-platform Isolation and Monitoring Mechanisms for AI Agents](https://arxiv.org/abs/2612.34437)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Fabio Aliberti, Utkarsh Gupta, Lara Magdalena Lazier 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI agents execute code, commands, and API calls chosen by an LLM. Prompt injection or hallucination can steer the LLM's decisions toward malicious actions. Existing defenses are limited: guardrails are probabilistic, and monitoring models can be prompt-injected. Sandboxes limit the tool's capability and reach, but their isolation mechanisms are static and cannot distinguish benign from malicious operations. Runtime system-call and network tracing, by contrast, expose real-time tool behavior. This can serve as an audit log and enable the harness to intercept the tool in case of suspicious behavior. Tracers differ in what they can observe, their trust assumptions, and overhead, while the isolation mechanism decides whether and how a tracer can run. We study every supported combination of five isolation mechanisms and four system-call tracers to identify combinations suitable for deployment. We observe that running agent workloads is not only non-deterministic, preventing one-to-one comparison, but also costly, which inhibits large datasets and repetitive runs. We build REPLAIER, which replays recorded agent runs without LLM inference to measure each combination's cost, and a discrete-event simulator that projects this cost onto a cluster of agents. Our simulation shows the price of these combinations for a single-host and a scale-out agent deployment scenario.

---


### 568. [What Can Be Built with Grid Foundation Models? Early Ideas from the GridFM Challenge](https://arxiv.org/abs/2612.34488)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Alban Puech, Carmine Delle Femine, Leire Garin Atxaga 等 23 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> What can be built with grid foundation models beyond emulating classical power-flow solvers? The 2026 GridFM Challenge invited the community to explore this question using GENCO and the OpenGridFM framework, attracting 36 open-source submissions. We summarize the breadth of these entries and examine five early application workflows spanning planning, operations, distribution grids, inverse problems, and markets, highlighting the potential advantages of each approach over classical methods and the evidence still needed to establish them.

---


### 569. [Tabular Foundation Models for Time Series Segmentation: A Case Study in Subsurface Stratification](https://arxiv.org/abs/2612.34534)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Elina Syrri, Tom Van Haren, Jessa Bekker 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tabular foundation models (TFMs) predict labels for unseen instances without task-specific training, by using labelled rows as context. Beyond tabular data, TFMs have been extended successfully to time series forecasting and classification, but their application to segmentation remains underexplored. Segmentation requires two properties that TFMs do not provide out of the box: temporal information, because they treat rows as an unordered set, and label persistence, because they predict each row independently. We propose a neurosymbolic TFM approach that includes both properties at inference time. Window features give each row information from its neighbouring steps, and a symbolic decoder enforces label persistence on the TFM predictions. We evaluate the approach on subsurface stratification, the geological task of identifying layers from signals measured over depth. By substituting depth for time, stratification is formulated as a time series segmentation task. On synthetic and real data, our approach outperforms or matches segmentation models, despite only using simple domain knowledge. Our insight suggests that imposing symbolic structure at inference time is enough to turn TFMs into competitive segmenters, a route that may extend to other segmentation tasks.

---


### 570. [The deepest stage of masked-autoencoder 3D U-Nets is dead or bypassed: implications for medical image foundation models](https://arxiv.org/abs/2612.34598)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ricky Walsh, Aditya Rastogi, Constantin Ulrich Harsy 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Masked-autoencoder (MAE) pretraining underlies many state-of-the-art medical image foundation models. In a survey of 50 public 3D foundation models, we found that six have a dead deepest encoder stage, i.e., the weights received no effective gradient during pretraining and only shrank under weight decay. All six are CNNs pretrained with plain U-Net skip connections and an SGD recipe, and five of them are MAEs. In controlled pretraining runs on brain MRI, we found that the stage died only with both SGD and plain skips; with AdamW, mask-token skips or no skips, it trained. We examined the effect on three segmentation and three classification tasks, and found no evidence that dead deep stages affected downstream performance after full fine-tuning. However, the scale of the pretrained deep weights affected how much the weights moved under different fine-tuning recipes -- AdamW fine-tuning overwrote small SGD-pretrained weights, whereas SGD fine-tuning left large AdamW-pretrained deep weights almost unchanged. Moreover, linear probes using the output of the dead deepest stage of the nnFoundation CNN performed no better than probes on a randomly initialised encoder (mean AUROC 0.59 vs. 0.60), whereas probes on its earlier stages were among the best of all tested models (AUROC 0.75). We recommend checking pretrained encoders for dead stages, probing from earlier stages where one is found, and taking the pretrained weight scale into account when choosing a fine-tuning optimiser recipe.

---


### 571. [Discretize First, Propagate Later: Revisiting Text-Free Multi-Domain Graph Foundation Models](https://arxiv.org/abs/2612.34730)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xiang Chen, Zhiwen Tang, Jiahui Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-domain graph pre-training is essential for developing graph foundation models (GFMs) capable of cross-domain generalization. Previous works primarily focus on designing adaptation strategies to mitigate distribution shifts across graph domains, but overlook the sensitivity of feature transformation layers in the shared graph neural network (GNN) encoder to inconsistent coordinate semantics, as well as the generalization potential of graph propagation. To investigate these issues, we revisit the standard text-free GFM pipeline of feature alignment, graph encoding, and pre-training objectives. We find that (i) feature dimensional alignment alone cannot guarantee consistent coordinate semantics across domains; (ii) a neighboring subgraph discrimination objective can induce two-hop structural affinity without encoder-side propagation; and (iii) removing propagation layers during source pre-training improves transfer performance. Motivated by these insights, we propose DISPEL, a GFM based on the Discretize First, Propagate Later strategy. Specifically, DISPEL maps continuous multi-domain graph features into discrete tokens via vector quantization to establish a unified binary interface across diverse domains, and defers GNN propagation to downstream target-graph adaptation without explicit message passing during pre-training. Theoretical analysis shows that this asymmetric encoder design effectively controls the propagation of source graph structural perturbations, thereby tightening the target-domain risk bound. Extensive experiments demonstrate that DISPEL consistently outperforms state-of-the-art GFM baselines across diverse few-shot tasks with favorable scalability. The code is available at this https URL.

---


### 572. [AgriVFMBench: Are Vision Foundation Models Ready for Agricultural Robots in the Field?](https://arxiv.org/abs/2612.35027)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Vasileios Tzouras, Paraskevas Pegios, Lazaros Nalpantidis  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Agricultural robots need perception that works in the field, runs onboard with limited compute and energy, and learns from few labels. General-purpose vision foundation models (VFMs) transfer well, and agricultural VFMs have recently emerged, but each is evaluated under its own protocol and rarely on embedded hardware. We introduce AgriVFMBench, an open benchmark of five in-field tasks on nine datasets from ground robots, unmanned aerial vehicles (UAVs), and handheld and fixed cameras. We evaluate 17 backbones spanning general-purpose VFMs, agricultural VFMs, and ImageNet-pretrained models under a common protocol that addresses the perception and deployment requirements of agricultural robots. Our results show that general-purpose VFMs remain strong candidates for agricultural perception, although their suitability depends on the task and deployment constraints. Compact models such as ConvNeXt-T offer a favourable accuracy-efficiency trade-off for onboard deployment. Based on our findings, we provide practical guidelines for backbone selection and identify directions for future agricultural VFMs development. We release the benchmark for future research on agricultural VFMs at this https URL.

---


### 573. [What Matters When Distilling a Chest X-Ray Foundation Model into an Efficient Student? A Controlled Study under Teacher-Familiar and Teacher-Unseen Cohorts](https://arxiv.org/abs/2612.35144)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Muhammad Awais Tariq, Tehseen Zia, Iqrar Abbas  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Distilling domain-pretrained Vision Transformers into compact backbones offers a practical path to efficient chest X-ray (CXR) deployment, yet what actually drives cross-hospital generalization remains unclear. We conduct a controlled empirical study of RAD-DINO ViT-B/14 distillation on CheXpert-small across six evaluation panels: unseen VinDr-CXR and teacher-familiar NIH, MIMIC-CXR (validation, manual, automatic), and BRAX. Under matched foundations and 6-epoch budgets, we compare clean distillation (Clean-KD), patient-bank Fourier amplitude mixing with view-matched teacher targets (PB-FKD), and three-seed control experiments (No-KD, Photometric Jitter, Fourier + Clean Teacher, Random-Donor FDA), alongside ResNet-50 KD and native $518^2$ teacher evaluation. Clean-KD gained 4.08 percentage points of mean VinDr AP over No-KD. View-matched teacher targets improved mean AUROC over clean teacher targets on all six panels. PB-FKD had small, endpoint-specific effects relative to Clean-KD on both tested backbones. Photometric jitter exceeded PB-FKD on both NIH endpoints.

---


### 574. [Portable In-Context Sets for Tabular Foundation Models via Derivative-Free Evolutionary Prototype Generation](https://arxiv.org/abs/2612.35368)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Oroel Ipas, Guillermo Gomez-Trenado, Rocío Romero-Zaliz 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tabular foundation models use labeled examples as context, with the computational cost of standard attention growing quadratically with context size. Smaller contexts can reduce inference costs, and at a fixed size, synthetic examples may preserve predictive performance better than selected training instances. Prior work has relied on predictor gradients or model-specific context representations, leaving open whether class probabilities suffice to learn a compact synthetic context in the original feature space. We introduce PICS (Portable In-Context Sets), a derivative-free dataset distillation method that uses differential evolution to optimize the feature values of synthetic examples. PICS scores each candidate by comparing the frozen predictor's class probabilities under that context with the teacher's out-of-fold probabilities for every training instance, with additional supervision from observed labels. PICS builds a single global context in the original feature space that can be reused unchanged across compatible models. At a 1% context budget, PICS with TabPFN retains an average of 93.3% of the full-context ROC AUC across all 38 classification datasets in TabArena v0.1. This trend holds across models, with transferred contexts retaining an average of 90.1% of the target models' full-context AUC over nine source-target pairs. Our runtime analysis shows that reusing a context for batched inference can offset its construction cost relative to sequential query-specific nearest-neighbor retrieval. Code, configurations, and results are available at this https URL.

---


### 575. [Judging the Thinking Pattern Enables Self-Distillation on Hard Reasoning Tasks](https://arxiv.org/abs/2612.35406)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jingwu Tang, Xingzhi Guo, Chen Henry Wu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Self-distillation has emerged as a strong alternative to reinforcement learning with verifiable rewards (RLVR). A self-teacher with privileged information (e.g., a reference solution) provides dense token-level supervision on hard problems where RLVR rarely receives positive reward. In practice, however, on-policy self-distillation (on-policy SD) often fails on long chain-of-thought tasks such as mathematical reasoning. Privileged information induces a distribution gap -- the teacher reasons very differently than the student, causing the student's reasoning to collapse. Prior methods constrain the teacher with token-level similarity rewards, which are easily reward-hacked and fail to semantically preserve thinking patterns of the student. To address this challenge, we introduce Jupiter, where we use the frozen base model as a judge to reward traces that reason faithfully and match the student's own thinking pattern. Jupiter teachers produce traces that reliably improve the student's reasoning performance without reasoning collapse. On hard reasoning problems where RLVR receives little reward signal (e.g., problems the model cannot get correct in 64 attempts), students trained from Jupiter surpass GRPO, whereas on-policy SD and existing pedagogical-teacher methods cause reasoning collapse. Notably, we find that once the self-teacher is trained in the right way, on-policy SD is not required to learn from this teacher -- supervised fine-tuning (SFT) on teacher traces becomes a strong default. Furthermore, on-policy distillation from the SFT student back into the original model mitigates the slight distribution shift SFT introduces and can outperform SFT alone on out-of-distribution benchmarks, including hard problems from a domain it was not trained on.

---


### 576. [SyncStream: Implicit Two-View Video Streaming](https://arxiv.org/abs/2612.35477)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Edward Bartrum, Wonbong Jang, Iasonas Kokkinos 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce SyncStream, an implicit few-step model that streams synchronised two-view video: two views of one dynamic scene, generated jointly in four denoising steps per chunk, with the first frames ready in about a second. One network streams both text-to-two-view generation and video re-angling, which existing streaming methods treat separately. It reconstructs no scene geometry at inference: a 3D network is used only in training, to reward the relative pose of the generated views. Training combines DMD distillation from a bidirectional two-view teacher with GRPO on the relative pose reward. With fixed cameras, the student has lower pose error than its teacher and produces an 81-frame two-view video 24x faster, and the reward, although defined on the first frame only, improves pose accuracy over the whole video. On text-to-multi-view generation, SyncStream is more pose-accurate than the reconstruction-based MV-Forcing at two and a half times its steady-state frame rate, also on videos twice its training length. For video re-angling, SyncStream is fully auto-regressive, is not conditioned on future source-view frames, and has the lowest camera error and processing time of the compared implicit methods.

---


### 577. [One Object, Many Forms: Equivariant Object Representations in Vision Foundation Models via Post-Training](https://arxiv.org/abs/2612.35491)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Syed Mohammed Danish, Rishubh Parihar, R. Venkatesh Babu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision foundation models trained via self-supervised learning learn powerful semantic representations, yet their robustness to spatial and contextual changes in objects remains poorly understood. In this work, we study foundation model equivariance under object identity-preserving transformations (IP transformations) - operations that alter an object's 3D position, orientation, background, or scene composition. To systematically evaluate this, we introduce ObjectIP-Bench, a diverse benchmark of paired images capturing controlled IP transformations. Evaluating state-of-the-art DINO and V-JEPA models reveals that existing features drift significantly under moderate-to-large transformations, such as pose changes and scene clutter. To bridge this gap, we propose a fine-tuning approach with dual, complementary objectives: a local feature-matching loss to enforce dense correspondence consistency and a global consistency loss to ensure that pooled object representations remain invariant under transformations. Despite being trained on synthetic data, our fine-tuned models exhibit strong object equivariance and yield substantial gains across downstream tasks benchmarked on real datasets, including video object tracking, correspondence estimation, and personalized representation learning.

---


### 578. [TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models](https://arxiv.org/abs/2612.35525)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yufeng Yuan, Shuaiting Li, Jiahao Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Causal world models enable interactive video generation under camera and action control, yet their Diffusion Transformer (DiT) backbones incur prohibitive memory footprints and strict latency bottlenecks. While weight-activation quantization effectively alleviates both costs in bi-directional video diffusion models, directly applying it to causal world models causes severe visual degradation over long-horizon rollouts. We trace this temporal drift to causal context propagation: key/value (K/V) projections commit each video chunk into the KV cache once, which is then repeatedly queried by subsequent chunks across multiple denoising steps while continuous latent rollouts progressively compound errors forward. Relying on local, chunk-independent reconstruction objectives, standard quantizers and uniform low-rank compensation overlook this cross-chunk propagation structure, reconstructing all channels equally. To address this, we propose TRACER (Temporal Response-Aware Calibration for Error Reduction), a post-quantization K/V calibration method guided by causal attention sensitivity. Specifically, TRACER quantifies how strongly future chunks' attention outputs respond to perturbations in each cached channel, leveraging this sensitivity to allocate a finite low-rank budget toward the most impactful error directions. Guided by causal attention sensitivity, the low-rank correction branch is calibrated in closed form against full-precision targets on self-generated quantized trajectories via two-pass recollection. Experiments across four world models and four quantizers show that TRACER consistently improves visual quality and visual plausibility. Under W4A8, TRACER reduces end-to-end latency by up to 30.7% and peak memory by 59.0% over BF16.

---


> [!TIP]
> 当前位于：**551-578**（第 12/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | **551-578**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
