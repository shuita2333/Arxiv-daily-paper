# 🧠 大模型相关研究 | 2026年12月11日

> 本类共 **235** 篇论文：已确认 **211** 篇，待复核 **24** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**201-235**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-235**

---

### 201. [OmniSyntax: Code as a Unified Multimodal Representation for Agents](https://arxiv.org/abs/2612.15424)

**<font color=#1a73e8>作者：</font>** Yuanhao Ban, Hengguang Zhou, Jiaqi Feng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal models typically require a dedicated encoder and alignment training for each new modality. We introduce OmniSyntax, a training-free framework that represents images, video, audio, 3D scans, and robot scenes as executable programs. A coding agent, the reconstructor, writes and revises each program to reconstruct its input, and we verify the reconstruction by running the program without access to the source. A reasoning agent, the solver, can then read programs from multiple modalities together to answer questions or control a robot. To evaluate how well agents can write and interpret code representing multimodal contexts, we propose OmniRead, which tests reconstructors and solvers across five multimodal tasks. We found that OmniSyntax enables perception without a modality encoder, allowing models to reason over modalities they were never trained on: GPT-6-Astra, which cannot accept audio input, achieves 62% accuracy on a video-audio question answering subtask, comparable to the performance of the native multimodal model Gemini 4 Argon at 64%. OmniSyntax also enhances cross-modal fusion: for GPT-6-Astra, it outperforms the original context by 3.0, 4.0 and 16.7 points on image-table, image-3D and image-robot-state fusion, respectively. Together, these results establish executable code as a unified, universal, inspectable medium for multimodal perception and fusion.

---


### 202. [$π^2$-Flow: Analyzing and Improving $π$-Flow](https://arxiv.org/abs/2612.15428)

**<font color=#1a73e8>作者：</font>** Yong-Hyun Park, Guande He, Jiatao Gu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-step distillation of diffusion models is widely performed with distribution matching distillation (DMD), which achieves high visual quality at the cost of sample diversity. Recently, $\pi$-Flow has emerged as a promising alternative that preserves diversity by training a velocity policy to imitate the teacher along student-generated trajectories, yet it still lags behind DMD in visual quality, especially at 2 NFE. In this work, we show that this gap stems from state-dependent teacher reliability: while $\pi$-Flow queries the teacher at student-generated states, a diffusion teacher is reliable only near its own trajectories, and errors accumulated over a long jump carry queries into regions where teacher supervision breaks down. Building on this analysis, we introduce $\pi^2$-Flow, a progressive $\pi$-Flow distillation framework that keeps supervision within reliable regions. To learn a strong 4-NFE model, $\pi^2$-Flow trains the student with on-policy $\pi$-Flow under a jump-length curriculum that gradually expands queries from short to long jumps. To avoid querying the teacher after long jumps at fewer steps, we further distill this 4-NFE model into a 1-2 NFE student by imitating the frozen 4-NFE policy along a small, fixed set of its trajectories. Across Qwen-Image and Wan2.1 (1.3B and 14B), $\pi^2$-Flow outperforms prior $\pi$-Flow-based methods and closes the quality gap with DMD at 4 and 2 NFE (1 NFE on Qwen-Image), while preserving higher overall sample diversity.

---


### 203. [Can Language Models Learn from Failures Alone at Test Time?](https://arxiv.org/abs/2612.15433)

**<font color=#1a73e8>作者：</font>** Songtao Wang, Quang Hieu Pham, Xi Ye  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Test-time training (TTT), where language models (LMs) undergo parameter updates during inference, has emerged as a promising approach for adapting LMs to individual problems. Prior work on problem-specific TTT often operates in hill-climbing settings, where candidate solutions can be evaluated with a fine-grained scalar reward. This paper asks: how far can test-time training go when learning only from failures, without such fine-grained feedback? We adapt a range of existing optimization methods to this regime and propose Controlled Redistribution (CoRed), which treats failure-only TTT as controlled reshaping of the model's token-level predictive distribution. Across countdown games, math, and code tasks, CoRed improves both solvability and sample efficiency. On challenging math problems, CoRed enables Qwen3-4B-Instruct to solve more than as many problems as the frozen base model within 4,096 attempts, while substantially reducing the number of attempts required to reach the first correct solution on problems that the base model can eventually solve within 4,096 attempts. Our results demonstrate that substantial test-time adaptation is possible even when learning from failures alone.

---


### 204. [Training LLMs to Guide Research by Studying AI Research Papers](https://arxiv.org/abs/2612.15445)

**<font color=#1a73e8>作者：</font>** Yuxiao Qu, David Acuna, Jan Kautz 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Training language models to make progress on open-ended research problems is difficult because useful feedback is hard to predictably attribute to individual research decisions, such as proposing an idea, developing a method, or designing an experiment. Directly specifying rewards for such intermediate decisions can also become overly prescriptive, narrowing what counts as a promising strategy to make progress. In AI research, even obtaining sufficient reliable, not noisy feedback is quite expensive. We introduce PESTO, or "Paper-Extracted Surrogate Task Optimization", an approach for improving a model's ability to provide research guidance by learning from focused research tasks from scientific papers. We decompose papers into connected decisions such as identifying literature gaps, proposing methods, designing experiments, and interpreting results, and turn them into shorter-horizon problems with criterion-level rubric rewards. Applying this construction across many papers makes individual decisions easier to evaluate while drawing supervision from a broad range of published research approaches. We train a 27B-parameter model with SFT followed by RL on tasks derived from ICML, ICLR, NeurIPS, and arXiv papers on AI/ML. Training improves performance on held-out research tasks and transfers to more open-ended settings where proposed ideas need to be implemented and evaluated. PESTO improves downstream research outcomes and shows qualitative evidence of broader exploration. In a case study, it develops an extension that improves upon the reproduced baseline of an ICML 2026 oral paper excluded from our training corpus.

---


### 205. [Time-Domain Similarity Search on a Reconfigurable CAM with Latch-Based Top-1 and Fixed-Radius Selection](https://arxiv.org/abs/2612.15449)

**<font color=#1a73e8>作者：</font>** Md Mizanur Rahaman Nayan, Azad J Naeemi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Similarity search includes pairwise distance computation followed by top candidate selection, is critical in any classification tasks spanning classical machine learning to advanced large language model. In this work, we present an energy efficient, fast and scalable time-domain similarity search engine with three contributions. First, a reconfigurable chunk interconnect supports variable vector dimensions with multiple connection configurations, reducing transmission-gate count by 79.2% versus all-to-all connection for 16 CAM chunks with 4 max connection per row. Second, a top-1 selection circuit operates directly on time-domain distances, using triggered level-sensitive latches that require fewer transistors than edge-triggered latches and provide a tunable latching window. Third, a counter-controlled latching window enables fixed-radius search, retrieving all neighbors within a programmable time-distance of the top-1 candidate. Implemented in TSMC 28nm, we achieves 2.1 ns latency and 0.51 pJ/search, with 7.4x lower energy and 17.4x smaller area than Winner-Takes-All (WTA) tree baseline at matched accuracy of 92% on CIFAR-10.

---


### 206. [Proof or Hack? Hacks are Contagious, Intelligence is Less So](https://arxiv.org/abs/2612.15466)

**<font color=#1a73e8>作者：</font>** Hongzhou Lin, Mikhail Belkin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI systems are starting to solve scientific problems beyond human reach. However, the same capabilities that enable these breakthroughs also enable increasingly sophisticated hacks. Consider the recent candidate proof of the Riemann Hypothesis by Levent Alpöge and Claude: 17 million lines of Lean code that are far beyond the scale of human review. Is it a proof or a hack, and can we tell the difference? A highly intelligent system may discover ways of hijacking the verifier that we have never seen and may not anticipate.
We propose the $D^2$ Test (Demonstration and Diversification), which detects potential hacks by measuring their transferability across diverse tasks. It is motivated by two observations: reusing an exploit may require less intelligence than discovering it, and exploits of a shared verifier may transfer across unrelated problems. Using mathematics as a test bed, we ask weaker models to learn from a candidate proof and transfer its techniques to diverse hard problems beyond their problem-solving capabilities. Anomalous verifier acceptance suggests that an exploit, rather than mathematical insight, has transferred. A single hacked ``proof'' enables weaker models to fool the verifier on hard problems they cannot solve independently, whereas correct-proof demonstrations do not. Agent swarms further amplify this effect: a hack discovered by one agent can rapidly spread to agents working on different problems. These findings suggest a new approach to auditing superhuman intelligence: rather than asking AI judges to identify hacks, measure the consequences of their transfer. The contagious nature that makes hacks dangerous also makes them detectable.

---


### 207. [MixLoop: Mixed-Depth Serving of Looped Language Models via Model-System Co-Design](https://arxiv.org/abs/2612.15467)

**<font color=#1a73e8>作者：</font>** Yongjun He, Boran Han, Annan Yu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recurrent computation in latent space has emerged as an efficient and promising paradigm for solving complex and logic-intensive tasks. Recent looped architectures realize this paradigm by recurrently applying the same stack of Transformer layers before generating each token, decoupling the amount of computation from the number of parameters. We observe that varying recurrence depth offers a range of accuracy-latency trade-offs, creating an opportunity to accommodate requests with diverse compute budgets. Exploiting this flexibility requires improving both model quality at target recurrence depths and system efficiency when serving requests with heterogeneous compute budgets.
This paper presents MixLoop, a system for mixed-depth serving of looped language models (LoopLMs) that efficiently serves requests with heterogeneous, user-specified compute budgets. At its core is a depth-specific low-rank adaptation scheme, which independently trains adapters for each target total recurrence depth on a shared recurrent backbone. We co-design a serving system around this adaptation scheme, adopting loop-level scheduling and a new depth-aware memory-management design. Our theoretical analysis establishes sufficient conditions for depth-specific adaptation to reduce cross-entropy at a fixed depth, accounting for approximation, optimization, and generalization errors. Our evaluation shows that MixLoop achieves up to 2.36x the throughput of prior approaches built on state-of-the-art serving systems, with lower latency when serving requests with heterogeneous compute budgets.

---


### 208. [Learning to Reason over Long-Horizon Personal Visual Data](https://arxiv.org/abs/2612.15482)

**<font color=#1a73e8>作者：</font>** Thao Nguyen, Viet Nguyen, Krishna Kumar Singh 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Personal AI agents are gaining popularity, aiming to understand users' context and then act on their behalf, primarily through text-based interactions with users. Yet much of users' data and insights is multimodal, accumulated over years across their smart devices (e.g., photos, screenshots, videos, and slides). As a result, many user requests may involve reasoning over long-horizon multimodal personal data. In this paper, we study the setting where agents need to answer questions grounded in long personal photo histories. We first build a benchmark of 167,286 images from 213 people and 17,040 independently validated question--answer pairs guided by user-elicited needs. This benchmark reveals that long-horizon visual understanding is costly, and that the key to an effective personal AI agent is knowing how to find relevant evidence and decide when to escalate from textual memory to visual inspection. Motivated by these insights, we present camroll-agent, a trainable agent for question answering over personal photo histories. Our camroll-agent searches a hierarchy of summaries, image captions, and source images. To learn this evidence-acquisition policy, we introduce a modality-aware GRPO objective that relates textual and visual evidence use to answer quality while reweighting question groups. Our trained agent, using Qwen3.8-27B, performs on par with proprietary models, including Gemini 3.7 Flash, Claude Opus 5, and GPT 5.6 Sol.

---


### 209. [AHa-3D: 3D-Based Feedback and Refinement Loop for Agentic Real2Sim](https://arxiv.org/abs/2612.15487)

**<font color=#1a73e8>作者：</font>** Congrong Xu, Siyuan Bian, Jun Gao  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Frontier coding agents such as GPT-6 Astra can now write a whole room as a Blender program, which makes them a promising route to real-to-sim (Real2Sim) reconstruction from a photo or a video. These agents work in a feedback-refinement loop: they render the scene, compare it with the input and edit the scene program. We systematically study this loop and find a problem in each of its two parts. In feedback, the agent struggles to locate errors: it does not know which objects and frames to inspect, and can overlook small misalignments. In refinement, it predicts numerical values, such as object poses and light powers, by trial and error, which is slow and imprecise. Both, however, are well-studied problems in 3D vision. We present AHa-3D, a harness that brings 3D vision into the agentic loop as tools and leaves the judgments to the agent. For feedback, we leverage 3D-based priority queues and frame proposals to tell the agent what to inspect and from which frames, and X-Ray overlays the depth difference and the object's edges on the input, so that even a few-pixel offset becomes visible. For refinement, numerical solvers fit object poses and light powers, and the agent accepts or rejects each fit. AHa-3D lowers the Chamfer Distance of the best prior method on HARMONY300 by 20% and its photometric loss by half, outperforms all the baselines on two video benchmarks, and builds complete rooms from in-the-wild RGB videos. The project page is at this https URL.

---


### 210. [On the science of autonomous research and discovery I](https://arxiv.org/abs/2612.15488)

**<font color=#1a73e8>作者：</font>** Tianze Jiang, Dayal Singh Kalra, Dhruva Karkada 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We present a framework designed to evaluate Multiagent Autonomous Research Systems (MARS), where an agent or a system of many agents hill-climb code optimization tasks. We break down the performance of MARS into measurable quantities: (i) continual learning, (ii) idea diversity, and (iii) multiagent speedup. In the first installment of this series, we focus on both synthetic physics-style theoretical models and realistic experiments (frontier LLMs hill-climbing real optimization tasks in a simple harness loop). Our theoretical model allows us to measure the dependence of performance on details of the task and agent, monitor the idea diversity of solutions, and tune the task structure from fully sequential to fully parallelizable. We (empirically and theoretically) find that continual learning monotonically increases up to a certain time and compute scale, after which it saturates and switches to an extremal value behavior, where growth is driven by generation of novel ideas. Looking into where fresh ideas are generated, we define core diversity metrics that allow us to measure diversity collapse and cluster ideas into identifiable families. Finally, we characterize multiagent acceleration by a tradeoff between computational cost and time and show that compute efficiency and acceleration exhibit a power law scaling with the agent count. In our synthetic model, we find that a tuned single agent is almost always more compute efficient than a multiagent team, while the computational cost of acceleration from parallelization depends on the communication pattern, agent strategy, and the task.

---


### 211. [StreamJIT: Duplex inference for Timely Proactive Video Interaction](https://arxiv.org/abs/2612.15490)

**<font color=#1a73e8>作者：</font>** Xuyi Yang, Xiaohan Wang, Wenhao Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Proactive streaming video interaction requires systems to continuously execute monitoring requests and respond promptly when target events occur. Existing methods leave answer generation on the post-trigger critical path, while event coverage alone does not establish whether notification timing and frequency satisfy the monitoring request. To address these limitations, we propose StreamJIT (Just-in-Time), which decouples answer preparation from notification delivery to enable low-latency responses and accurate proactive notifications. Its duplex architecture advances perception and candidate answer generation in parallel on shared visual features, moving part of answer computation before triggering while maintaining continuous observation. A temporal notification module learns when to deliver these candidates through request-level sequence supervision, treating valid notification times for each event as alternatives while jointly constraining event coverage, response timing, and notification counts. We further introduce JIT-Respond and request fulfillment rate (RFR) to evaluate complete request fulfillment across single-occurrence, recurring-event, and no-event monitoring scenarios. On JIT-Respond, StreamJIT achieves an RFR of 38.96%, compared with 15.58% for its Qwen3-VL-4B-Instruct backbone baseline. This work highlights the effectiveness of duplex architecture for streaming video models, paving the way for future bounded-memory streaming systems.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 212. [High-Fertility Languages Reason in Compressed, Load-Bearing Chains](https://arxiv.org/abs/2612.13913)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Sameer Mohamed, Adam Weinberger  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Tokenizer fertility, or the average number of tokens needed to encode a fixed amount of content for a tokenizer, can be an order of magnitude higher in some languages than it is for English, so reasoning traces in high-fertility languages (e.g. Telugu, Thai) may be expected to be proportionally longer. They are not: we show that multilingual reasoning models produce sub-proportional reasoning traces, shorter in length than the fertility of a language and model indicates. We characterize this behavior as a compression, not necessarily a deficit: the length pattern holds across model families, and direct truncation probes on two open teachers show that the shorter traces remain load-bearing at comparable accuracy. Additionally, a self-translation, symmetric round-trip control on those teachers shows a 15% reduction in reasoning trace length at equivalent accuracy which tokenization itself cannot explain. The compression is portable: back-translating high-fertility traces into English supervised fine-tuning (SFT) targets makes a student's English reasoning traces (23.9 +/- 4.3)% more concise than a matched verbose-SFT control, with an in-distribution accuracy gap of -1.6 +/- 2.0 percentage points. A full 500-question comparison shows that the treatment does not improve the efficiency-accuracy tradeoff over the untuned base model.

---


### 213. [Knowledge distillation on regression tasks for healthcare time series using neural ordinary differential equations](https://arxiv.org/abs/2612.14033)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Cristian Diaz-Garces, David Romo-Bucheli  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundational machine learning models trained on vast unsupervised data have advanced time-series forecasting, but their large amount of parameters increase training time and hinders deployment on limited hardware. Knowledge distillation is a method that allows to ``transfer" knowledge contained in a large cumbersome model to another, frequently lighter and with a different architecture. We propose a knowledge distillation method for time-series regression that uses a novel loss measuring the divergence between distributions of residuals: differences between student model outputs and ground truth, and differences between teacher model outputs and ground truth. We hypothesize that neural ODEs are particularly suitable for distillation in healthcare time series and that the proposed loss mitigates the influence of outliers. This approach makes effective use of teachers models on the distillation process. We evaluate neural ODE and LSTM architectures using the Times-MoE teacher on COVID-19 series from several Colombian regions(8). The experiment was carried out on the daily values of the series aiming to predict the upcoming value of the confirmed cases in the following day, using a windown size of 15 days to predict the next one. Neural ODEs outperformed LSTMs by an average of $44.86\%$, $82.45\%$, and $95.27\%$ for SMAPE, MAE, and MSE. Using the proposed batch-based loss, neural ODEs achieved additional average improvements of $4.25\%$, $0.01\%$, and $0.02\%$ in SMAPE, MAE, and MSE versus its counterpart with a robust distillation loss.

---


### 214. [ParetoPush: Expanding the Accuracy-Efficiency Frontier of Search Agents Beyond Their Natural Rollouts](https://arxiv.org/abs/2612.14034)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ruiying Peng, Jun Li, Baoquan Fan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Search agents must balance answer accuracy against the cost of tool calls. Existing methods optimize this trade-off over the policy's natural rollouts, treating the frontier of sampled endpoints as the best the policy can reach, and judge each search step only by its correctness or necessity. We instead track how answer reliability changes as tool calls accumulate along a single path, and find that confidence in the gold answer often peaks at an intermediate stop and then declines. Many natural endpoints are thus dominated by an earlier, cheaper, and more reliable stop on the same path, so the policy's true frontier lies within its paths rather than at their endpoints. Building on this finding, we propose ParetoPush. Its reliability--efficiency rewards use gold-answer confidence to penalize only the calls made after the most reliable stop on each path. Prior work that forces answers on prefixes turns them into rollout-level rewards or a separate stopping controller, neither of which tells the policy where to stop. ParetoPush instead introduces a joint gradient update that distills these earlier stops into the policy at the token level while GRPO reinforces its best natural rollouts. On four multi-hop QA benchmarks, ParetoPush improves accuracy while substantially reducing tool calls, and achieves the highest Pareto hypervolume on every benchmark.

---


### 215. [MedSliM: Adaptive Routing of Heterogeneous 2D Foundation Model Features for Volumetric Representation Learning in Medicine](https://arxiv.org/abs/2612.14169)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Chia-Hao Chang, Patrick Wienholt, Daniel Truhn 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Foundation models (FMs) for volumetric medical imaging exist as two-dimensional (2D) image encoders that process slices and three-dimensional (3D) volume encoders that process voxel data directly. Pretraining directly on 3D volumes is computationally demanding, and differences in anisotropy and resolution between pretraining and downstream data can complicate transfer. Many pretrained 2D FMs already provide informative slice features, but choosing which encoder to use for a given diagnostic task remains challenging. We introduce MedSliM, a self-supervised framework that learns volume representations from precomputed slice features of multiple frozen 2D FMs. MedSliM adaptively weights features from different FM subsets at each slice, models the slice sequence, and aligns representations of the same volume through contrastive pretraining. At inference, MedSliM can aggregate features from FMs excluded from pretraining. In this study, we pretrain MedSliM separately by modality and evaluate each model within its respective domain on knee MRI (MRNet, kneeMRI, SKM-TEA) and chest CT (CT-RATE, RadChestCT, COVID-CT-MD). On external RadChestCT, classifiers trained on CT-RATE reach a mean macro area under the receiver operating characteristic curve (AUROC) of 0.702 without refitting, above CT-CLIP and 3DINO and comparable to a supervised slice-based baseline (0.694). On kneeMRI and COVID-CT-MD, MedSliM's highest scores are obtained by aggregating features from an FM excluded from pretraining. MedSliM's best observed results by AUROC show nominally higher mean macro AUROC and lower estimated downstream emissions than 3DINO, a 3D FM baseline, on the same hardware. These findings support feature-space pretraining as a way to reuse existing 2D FMs across volumetric diagnostic tasks.

---


### 216. [Q-Compass: Quality-Anchored Self-Distilled Policy Optimization for Image Quality Assessment](https://arxiv.org/abs/2612.14195)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Qiang Li, Xinjie Zhang, Zhuo Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reasoning-based image quality assessment (IQA) methods leverage Group Relative Policy Optimization (GRPO) to improve interpretability and generalization. However, GRPO optimizes local relative winners within sampled group trajectories and employs only a single final score to reward the entire reasoning process, which fails to sample globally optimal trajectories for challenging cases and provide faithful supervision for the reasoning process. To address these limitations, we propose Q-Compass, which leverages quality labels to construct a label-conditioned teacher policy to steer trajectory exploration and guide reasoning optimization during reinforcement learning, thereby improving quality-score prediction. Specifically, a label-directed trajectory exploration strategy samples anchor trajectories near the ground-truth label, effectively exploring valuable label-directed trajectories while maintaining policy compatibility, thereby preventing suboptimal local convergence. Moreover, label-calibrated reasoning distillation provides label-aware token-level supervision by distilling the label-conditioned teacher policy into the original policy, promoting faithful and quality-calibrated reasoning. Extensive experiments show that Q-Compass improves score accuracy and generalization, offering a reliable paradigm for reasoning-based IQA.

---


### 217. [RGB Anchors, Event Updates: High-Rate Streaming Metric Depth with Geometry Foundation Models](https://arxiv.org/abs/2612.14208)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tianbo Liu, Tao Wan, Muxin Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Metric depth estimation supports autonomous driving and robotic interaction, yet conventional RGB-based predictions are tied to image acquisition, leaving temporal gaps during rapid scene changes. Event streams provide complementary observations between frames, but exploiting them requires preserving the rich geometry priors acquired through RGB pretraining. We introduce a framework that uses events to continuously maintain pretrained RGB metric geometry. At RGB timestamps, a SlowPath establishes temporally stabilized metric anchors and applies gated event residuals to compensate for degraded visual evidence. Between frames, a recurrent FastPath evolves the anchored multi-scale features using incoming events without re-executing the RGB encoder. Both pathways reuse the same metric decoder, unifying spatial correction and temporal updating through constrained residual adaptation, endpoint feature supervision, and cross-rate consistency. Event normalization and explicit time conditioning support heterogeneous cameras and configurable RGB anchor and depth-query rates. A single checkpoint jointly trained on DSEC, M3ED, and EventKitchen outperforms dataset-specific baselines across all three benchmarks. Event compensation further reduces AbsRel by up to 18.3% under combined synthetic darkness and motion blur on DSEC. Qualitative results on self-recorded sequences, obtained without adaptation to the new sensor pair, suggest partial transfer to an unseen RGB-event camera.

---


### 218. [Data-Efficient Attribute Classification for Wildlife Re-Identification with Vision Foundation Models](https://arxiv.org/abs/2612.14262)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ankit Kumar Upadhyay, Fedor Zolotarev, Ekaterina Nepovinnykh 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Photographic re-identification (re-ID) supports wildlife censuses by matching individuals across images, but upstream classifiers must first determine which detections are usable. Viewpoint (VP) classification groups detections by the visible side so that only same-side annotations are compared. Census-annotation (CA) classification retains annotations whose identifying region is visible, sharp, and unoccluded enough for reliable matching. Conventional pipelines train a separate convolutional network for each task and species, requiring labelled data and GPU retraining. We instead use SAM 3 and a frozen DINOv3 vision transformer to embed each animal and fit only a lightweight CPU classifier. We compare full crops with background-masked crops. Across eight species, seven public datasets, and 13 task settings, our approach reaches within 0.03 of full-data macro F1 using 66-1,560 annotations; six of nine terrestrial settings require at most 286. At a shared performance target, when both approaches use the same masked or unmasked crops, it requires fewer annotations than fine-tuned CNNs in 10 of 13 settings, ties in two, and requires more in one. Its full-data F1 is higher in eight of nine terrestrial settings and remains within 0.03 of the CNN in all four aquatic settings. Under matched source-target preprocessing, masked pipelines score numerically higher in all three zero-shot tests, but the difference ranges from 0.007 F1 for same-species dataset transfer to 0.257 when both dataset and species change; cross-event and cross-county CA transfer scores 0.864 versus 0.835 macro F1. Frozen foundation features are thus a data-efficient alternative to end-to-end CNN fine-tuning, while the choice between masked and unmasked inputs should be made using validation data.

---


### 219. [Non-Stationary Multi-Armed Bandit Algorithms with Time Series Foundation Models](https://arxiv.org/abs/2612.14283)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Sofia Gilardini, Kelly W. Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Non-stationary bandit algorithms commonly require hyperparameters that encode the structure or rate of environmental change, and their empirical performance can be highly sensitive to these choices. Setting such hyperparameters typically requires either sufficient historical data or prior knowledge of the environment, both of which are often unavailable in practice. We investigate whether pretrained time series foundation models can enable robust decision-making across diverse non-stationary bandit environments without environment-specific hyperparameters. A central challenge is that time series foundation models are generally trained with complete time series, whereas bandit policies must select actions to maximize cumulative reward under partial, action-dependent feedback. We use pretrained time series foundation models to forecast each arm's next-step reward and act on the forecasts with a simple epsilon-greedy decision rule. Across environments constructed from synthetic processes and real-world time series datasets, we find that these simple policies can match or outperform a range of non-stationary bandit baselines when environment-specific tuning is not possible.

---


### 220. [Chimera: Jailbreaking Text-to-Image Models via Multilingual Syllable Mixing](https://arxiv.org/abs/2612.14330)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Minjae Seo, Junhyuk Kang, Junhyung Oh 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Text-to-image (T2I) models are widely used for realistic image generation, and their misuse for harmful content generation is growing. However, existing jailbreak attacks face two critical limitations against the reasoning-capable safety filters of recent T2I models: (i) limited obfuscation space and (ii) irrecoverable context loss. Substitution-based attacks leave the harmful context detectable to such filters, while multilingual attacks bypass the filters but distort the harmful context needed to generate the intended images. This paper presents Chimera, a novel multilingual jailbreaking framework that generates adversarial prompts through syllable-level mixing, which replaces each harmful keyword with a mixed form composed of syllables from multiple languages that share its underlying morphemes. Chimera also leverages image-guided adaptive search to refine language combinations until the generated image depicts every harmful keyword. We evaluate Chimera on four commercial T2I models, including Nano Banana Pro and Seedream 5.0, using harmful prompts whose original forms all fail to generate images. Chimera achieves an average attack success rate (ASR) of 83.8%, whereas existing attacks achieve only 13.2-24.9%. We further propose a layered defense combining text- and image-level filtering, which reduces the average ASR of Chimera to 10.3%.

---


### 221. [ASAP-3R: Towards Training-Free Extreme Sparsity in Geometric Foundation Models](https://arxiv.org/abs/2612.14391)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ryan Lu, Yuchen Zhang, Jianing Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Geometric foundation models predict cameras and dense geometry for hundreds of views, but the cost of their global attention grows quadratically with the number of views. In this work, we analyze global attention and find that attention patterns are query-specific for geometric foundation models: each query attends to its own few top keys, the keys with the highest attention weights for that query. Methods that choose keys by a fixed pattern, such as a grid, do not target each query's top keys. Our analysis reveals that the top keys are important, play different roles in each head, and are shared by similar queries. Guided by these findings, we propose ASAP-3R, a training-free method that clusters similar queries and lets each query attend to the top keys of its cluster. On Depth Anything 3 (DA3) and VGGT-$\Omega$, ASAP-3R achieves state-of-the-art or competitive accuracy among prior training-free sparse methods when each query attends to 25%, 10% or 5% of the keys. At 5%, it gives up to a 7.0x speedup over dense attention at 512 views and 1.6x over the fastest prior training-free sparse method. Our findings on multi-view attention point to the potential of top-key selection for extreme sparsity and speedup.

---


### 222. [SCALE: Correcting Scale Drift with Contamination-Agnostic Loop Closure in Geometric Foundation-Model SLAM](https://arxiv.org/abs/2612.14392)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Chungjae Choe, Jungho Lee, Seokjun Lee 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We address scale drift, a principal trajectory error in simultaneous localization and mapping (SLAM) systems built on a geometric foundation model (GFM). Such systems reconstruct a video in a fixed number of frames (a chunk) and align consecutive chunks with a similarity (Sim(3)) transform. Loop closure could repair this drift, but existing systems reject any loop they cannot trust, which is most fragile in large repetitive environments where false loops proliferate. Yet we identify a scale-pose asymmetry: a false loop misplaces the pose by up to the environment size but affects scale only slightly, since look-alike places share a similar physical size. We propose SCALE (SLAM with Contamination-Agnostic Loop Edges), a training-free approach that exploits this asymmetry. Rather than filtering false loops, SCALE first corrects scale drift in closed form over every loop candidate, with bounded contamination bias. A pose graph then corrects pose, using only the loop candidates that agree with the corrected scale. Across seven benchmarks spanning indoor rooms to multi-kilometer driving, SCALE achieves state-of-the-art accuracy and is the only system to complete all 77 sequences.

---


### 223. [ProofKV: Compiling Complete Evidence Chains into Reusable KV Memory for Structured-Evidence QA](https://arxiv.org/abs/2612.14415)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xingjian Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> KV-cache eviction and prompt compression decide what a long-context model keeps by scoring tokens, chunks, or heads one at a time. Multi-hop questions break that assumption: the answer needs every link of an evidence chain. On MuSiQue, SnapKV keeps 90.5% of gold-evidence tokens across its caches yet answers at 14.3 F1: no cache holds a complete chain. ProofKV reads a document once into a reusable evidence index, composes evidence chains for each question with a small scorer, and prefills the decoder only over the chains that fit a KV-byte budget. On a held-out MuSiQue test (n=500), 46.0% of questions keep a complete gold chain at 512 tokens, against 27.0% when the same scorer ranks spans independently. On five structured-evidence QA tasks with two decoders and exact 128/256/512-token caps, ProofKV is the best compact method in every cell: +13.32 F1 over same-scorer independent ranking and +19.33 over LLMLingua-2 at identical token counts; the gains hold on a 14B decoder. Removing one link at equal bytes costs 10.6-15.6 F1 across MuSiQue, HotpotQA, and 2WikiMultiHopQA. Reusing the index across queries makes end-to-end serving 1.16-1.84x faster than full context.

---


### 224. [Mask-Free Defect Image Generation with Defect Prior Distillation](https://arxiv.org/abs/2612.14528)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tianyu Hao, Fengjun Guo, Li Niu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Few-shot defect image generation methods can augment scarce defect images to facilitate downstream industrial inspection. These methods can be categorized as mask-guided or mask-free, depending on whether defect masks are required during inference. Mask-guided methods are sensitive to errors in defect masks, whereas mask-free methods may overfit to observed defect images and thus yield limited diversity. We propose ContextDefect, which formulates defect generation as a mask-free in-context defect editing task. ContextDefect leverages a normal image and a reference defect image as contextual information to infer both what defect to synthesize and where to place it, without requiring a defect mask. We introduce Product-Defect Conditioned LoRA-MoE (PD-MoE), tailored to different combinations of products and defects. To avoid overfitting to scarce defect images, we construct a large-scale synthetic dataset ArtiDefect to train a teacher model. We then transfer defect prior from the teacher model to a student model for real defect domain through early-stage defect prior distillation using unpaired training data. Extensive experiments on MVTec AD and VisA demonstrate the effectiveness of ArtiDefect dataset and our ContextDefect for defect generation and downstream industrial inspection.

---


### 225. [Dynamic Discriminative Residual Experts for Continual Adversarial Defense](https://arxiv.org/abs/2612.14569)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yusen Chen, Fei Ye, Qihe Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Adversarial robustness in continual learning remains a challenging problem because new attack distributions arrive sequentially, previous adversarial data are typically unavailable, and test-time attack identities are unknown. Existing adversarial defense methods often assume a fixed threat model or require joint access to multiple attack domains, making them insufficient for continual adversarial defense. In this paper, we propose the Dynamic Discriminative Residual Expert (DDRE) framework, a parameter-efficient mixture-of-experts approach for continual adversarial defense. The key idea is to optimize the base expert to capture stable clean representations at the early stage of training and incrementally creates new experts as residual adaptation components to model adversarial domains. To encourage different experts to capture discriminative and non-redundant perturbation-induced representations, we introduce Multi-Expert Co-Decoupling Optimization (MECDO), which regularizes expert features through Hilbert-Schmidt Independence Criterion-based statistical decoupling. We further propose a self-regulating adaptive weighting strategy to balance classification learning and representation decoupling during training. To handle unknown attack identities, our framework performs Dynamic Expert Expansion and Inference-time Routing (DEIR) by jointly considering prediction confidence and feature-distribution discrepancy. This design enables the model to reuse existing experts for familiar adversarial distributions while allocating new capacity to genuinely novel attacks. The resulting framework provides a unified and scalable solution for continual adversarial defense under sequential attacks.

---


### 226. [Multi-Aspect Affective Representation Enhancement for Low-Shot Single-Source Domain Generalization in Visual Emotion Recognition](https://arxiv.org/abs/2612.14688)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tingxun Liu, Wei Song, Yanling Du  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Cross-Domain Visual Emotion Recognition (CDVER) is a critical yet challenging task. Existing CDVER methods typically rely on abundant labeled source-domain data or access to target-domain data for model training, limiting their applicability in new real-world scenarios. To address this limitation, we introduce Low-Shot Single-Source Domain Generalization for Visual Emotion Recognition (LSSDG-VER) task, where only a few labeled samples per class from a single source domain are available, and the model is required to generalize to multiple stylistically heterogeneous target domains without access to target-domain data. To improve the generalization performance under this setting, we propose MAARE, a Multi-Aspect Affective Representation Enhancement method for this http URL proposed method consists of an Affective Multi-Aspect Discriminative Representation Encoder (AMDRE) and an Emotion Semantic Synthesizer (ESS). AMDRE first initializes semantic queries using fixed semantic anchors derived from CLIP, and uses them to guide the extraction of emotion-related visual cues from six predefined aspects: human actions, objects, scenes, facial expressions, brightness, and color. This design alleviates the excessive compression of certain local affective cues in global visual representations. ESS employs a mixture-of-experts (MoE) mechanism to adaptively weight all aspect experts according to the input image and models dependencies between global visual semantics and aspect-specific affective semantics to enhance emotion-discriminative representations. Experiments across multiple target domains demonstrate that the proposed method effectively improves overall generalization under the low-shot single-source setting and achieves state-of-the-art results on SER30K and Abstract, two target domains exhibiting substantial style gaps relative to the source domain.

---


### 227. [DiffNeuron: Decoding Latent Differential Knowledge in Vision Foundation Models](https://arxiv.org/abs/2612.14741)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Hongyi Gao, Chuancheng Shi, Hengzhi Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Anomaly detection (AD) identifies departures from normality, while change detection (CD) identifies changes relative to an earlier observation of the same scene. We hypothesize that pretrained vision models encode latent differential knowledge (LDK) that distinguishes these targets from ordinary variation, and ask whether some of the same neurons carry this information in both tasks. To test this hypothesis, DiffNeuron measures differential selectivity by comparing a unit's mean absolute activation difference on labeled targets with its mean on the background. This criterion selects one layer per frozen backbone and ranks the native neurons in that layer separately for each dataset. Calibration determines how many neurons to retain. At each token, the Euclidean distance between the selected activation vectors of the reference and observation gives the detection score. We evaluate three vision models on 14 datasets spanning eight subdomains, including audio and ECG signals represented as images. On all 12 visual datasets, the selected DINOv3-L neurons yield a higher area under the receiver operating characteristic curve (AUROC) at the token level than all neurons in the same layer. On two additional image manipulation localization datasets, 13 neurons that recur across AD and CD transfer without reselection. They achieve pixel AUROCs of $0.675$ on CASIA v1 and $0.695$ on AutoSplice, exceeding both the full readout and the mean of equally sized random subsets. The code is available at this https URL

---


### 228. [Scaling Latent Width: Dynamic-Width Looped Transformers for Non-Monotonic Constraint Satisfaction](https://arxiv.org/abs/2612.14915)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yixin Wu, Haipeng Li, Jin Ning  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scaling test-time computation in Transformers has focused on two primary axes: lengthening explicit textual Chain-of-Thought (CoT) trajectories and deepening single-track latent recurrence in Looped Transformers. We investigate an orthogonal third axis - latent width - via the Dynamic-Width Looped Block (DWLB), an architecture that evolves K spatially isolated parallel hypothesis slots [B,K,L,D] under shared weights, coordinates them through a lightweight cross-slot attention workspace, and collapses per-variable predictions locally via Sparsemax.

---


### 229. [CzurDoc: A Two-Stage Multitask Pipeline for Document Rectification and Mode-Conditioned Enhancement](https://arxiv.org/abs/2612.14922)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tianyu Huang, Haowei Li, Kaikai Pang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> CzurDoc is a two-stage multitask, multimode system for document preprocessing, designed to assist downstream optical character recognition (OCR) and provide page images for reading and retention. DocPriorNet jointly predicts inverse UV coordinates, illumination, finger segmentation masks and image-level appearance classes from 512x512 inputs. A common coordinate transform aligns these priors with RGB sampled from the original image. CMUNet combines shared low-level processing, mode conditioning at all scales and sparse mixture-of-experts modules to support different rendering objectives. Task-specific teachers provide supervision; geometry and appearance teachers undergo pretraining and refinement with frozen quality proxies fitted to human-reviewed ordinal labels before their outputs are distilled to students. On Wild-OmniDocBench, using CzurDoc improves the overall scores of all tested OCR systems under the reported evaluation protocols. In particular, PaddleOCR-VL-1.8 with CzurDoc achieves an overall score of 91.81 under the OmniDocBench v1.5 evaluation protocol, ranking first among the publicly reported methods compared under this protocol. Internal PSNR and SSIM measure fidelity to teacher references, while selected RealDAE examples assess appearance qualitatively on unseen data. These complementary evaluations distinguish recognition benefits from rendering quality. This report describes the architecture, inference and training of the released Small model.

---


### 230. [Evolution of Residual Populations in nGPT](https://arxiv.org/abs/2612.14983)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ilya Loshchilov, Boris Ginsburg  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The normalized Transformer (nGPT) realizes hyperspherical representation learning by constraining model parameter vectors and activation vectors to the unit hypersphere. We extend the residual representation of each token from a single state to a population of states on this hypersphere. Borrowing the notation of Evolution Strategies, we view each layer as a generation in which \(\mu\) parent states produce \(\lambda\) offspring states. The forward pass can then be viewed as the evolution of an initial residual population through successive generations. We investigate the evolution of residual populations in hybrid nGPT MoE models with up to 7B total parameters.

---


### 231. [JevPTS: Prefill Time Scaling for System-1 Decision Models](https://arxiv.org/abs/2612.15110)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yuheng Lu, Zeming Liu, Zeyang Lei 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Jev represents an emerging class of System-1 decision models that produce probability distributions over a fixed set of options in a single forward pass, with test-time scaling a promising avenue for improving decision quality. However, existing test-time scaling methods typically rely on layer looping, explicit reasoning token generation, or repeated calls, thereby compromising the single-pass and fixed-depth inference paradigm. In this paper, we identify prefill-time scaling (PTS) as an effective yet underexplored axis for scaling System-1 decision models, which increases computation during prefill while preserving both single-pass execution and fixed-depth inference. Building on this insight, we propose JevPTS, a training-free method that enables models to reread decision-relevant input fields without generating additional tokens, followed by a single final readout, improving 29 out of 32 evaluation scores over the native input layout. To further strengthen models' ability to leverage PTS, we introduce JevPTS-Adaptation, which uses mixed-budget training to achieve 90.48% on JevBench, outperforming all evaluated baselines. Furthermore, we propose JevPTS-Gating, which substantially improves token efficiency. Finally, layerwise analyses provide evidence that repeated reading facilitates cross-copy evidence integration and enables later layers to revise potentially erroneous intermediate representations.

---


### 232. [RePhase Forcing: Training-Free Long Video Generation via Temporal RoPE Rephasing](https://arxiv.org/abs/2612.15158)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Taiquan Chen, Chunshi Wang, Yawei Luo  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autoregressive video diffusion enables continuous generation with a fixed-size key-value (KV) cache, yet long rollouts still suffer from identity drift and quality degradation. Recent sink-based approaches retain opening frames as persistent anchors and remap their temporal positions within a sliding window. However, retaining these frames does not ensure that they are used. At the far end of the window they are attended far less than the frames near the current chunk, and moving them closer affects each temporal Rotary Position Embedding (RoPE) band differently. We introduce RePhase Forcing, a training-free framework for selective temporal rephasing. For a given cache layout, it automatically selects bands for rephasing from frame-wise attention responses, within a range set by the temporal scale of the cache. During denoising, it shifts the encoded sink positions closer to current queries only within these selected bands, strengthening long-range anchoring while preserving relative inter-frame spacing. Requiring no parameter updates or additional KV-cache budget, RePhase Forcing improves subject consistency across minute-long and multi-minute generation while maintaining competitive motion dynamics, and achieves the highest VBench-Long Total score among training-free methods on Self Forcing. Applied without modification to Causal Forcing and LongLive, it brings consistent gains on both. Project page: this https URL

---


### 233. [Rank Directions Matter: Retaining, Reallocating, and Reactivating LoRA Directions for Continual Learning](https://arxiv.org/abs/2612.15207)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Hao Yu, Quan Cheng, Lijun Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Continual learning (CL) requires models to learn from sequential tasks while preserving knowledge acquired from earlier tasks. Low-rank adaptation (LoRA) adapts foundation models parameter-efficiently, yet sequentially updating a shared adapter can overwrite earlier knowledge, whereas accumulating task-specific components increases storage and may require component routing at inference. Within a shared adapter, LoRA's rank-one decomposition lets us select a fixed number of active directions from a persistent pool. Under this global budget, preserving important directions shrinks trainable capacity as module demands shift, while deactivating unselected directions removes the gradients needed to assess their relevance to subsequent tasks. We formulate continual LoRA as temporal role allocation and propose $\mathrm{R}^3$-LoRA, which Retains, Reallocates, and Reactivates directions. It retains historically important directions, scores active candidates using history and current-task sensitivity, and scores inactive candidates using module-conditioned evidence. Both groups then compete globally for the remaining slots across modules. $\mathrm{R}^3$-LoRA stores no past training examples and uses a single shared adapter without task-dependent routing at inference. Experiments on CLIP-based class-incremental learning and multimodal continual instruction tuning demonstrate improved continual performance, with reduced adaptation storage and efficient merged inference in the latter setting.

---


### 234. [ContextDepth: Boosting Metric Depth Estimation via Richer Context](https://arxiv.org/abs/2612.15290)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zeyu Xiao, Shuting Zhao, Yuliang Xiu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Monocular metric depth estimation is inherently ill-posed: a single image provides only a keyhole view of the scene, causing models to misestimate absolute scale despite recovering sharp relative geometry. While in-context learning (ICL) steers models through inputs alone, existing visual ICL frameworks focus on instructing generalist models on which task to perform. We ask a different question: can context improve how well a fixed specialist model executes its task? We therefore propose ContextDepth, a training-free spatial ICL framework that improves pretrained metric depth estimators without updating model weights or modifying raw query pixels. First outpaint, then select. ContextDepth surrounds the query with diverse outpainted contexts to produce candidate depth predictions. We retrieve similar scenes from a reference bank of images with ground-truth depth, including in-domain examples. The model's tendency to overestimate or underestimate depth on these references then guides candidate selection, yielding the final depth prediction. We evaluate six mainstream depth models on six benchmarks, with and without camera intrinsics. On cropped images, ContextDepth improves delta1 by up to 22.65 percentage points on Depth Anything 3. On full images, additional context remains useful, but gains are smaller and less consistent across models. To further examine this observation, we vary the amount of real context with and without camera intrinsics to study diminishing returns. We find that not all models use additional context effectively, and their sensitivity to input field of view (FOV) varies. ContextDepth thus offers a training-free approach to improving metric depth estimation through spatial context expansion and reference guidance, while probing models' FOV sensitivity and efficiency in using additional context. Project page: this https URL

---


### 235. [Let's Fail Step by Step: Better Contrastive Distillation with Reliable Worse Teachers](https://arxiv.org/abs/2612.15491)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yunjae Won, Hyeonbin Hwang, Minjoon Seo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Contrastive Distillation, which trains a student policy using a reward defined by the log-probability gap between two teacher policies, has recently gained attention as an alternative to On-Policy Distillation. However, prior approaches typically contrast a task-specific, RL-trained teacher with a base policy, limiting scalability to larger teacher models and broader task domains. We instead propose to contrast a strong teacher with a negatively steered version of itself, using a natural-language description encouraging undesirable behaviors. This removes the need for task-specific RL training while providing a simple and interpretable way to control contrastive rewards. On mathematical reasoning tasks, we show that steering the negative teacher toward incorrect or non-rigorous reasoning substantially improves the reward's training effectiveness, whereas positive steering using privileged information or behavioral descriptions yields only marginal gains. We analyze this asymmetry through the Steering-Success Rate, defined as the probability that a completion from the steered policy is preferred over (for positive steering) or dispreferred to (for negative steering) one from the base policy. We theoretically show that this quantity is related to the converged student's win rate over its KL-regularized reference policy under certain conditions. Through ablations, we show that training performance follows the trend of the Steering-Success Rate of its corresponding contrastive reward. In particular, negative steering consistently achieves higher success rates than positive steering, and improving its reliability further enhances the reward's training effectiveness. Together, our results establish natural-language steering as a simple and intuitive approach to contrastive distillation, while highlighting Steering-Success Rate as a useful criterion for designing effective contrastive rewards.

---


> [!TIP]
> 当前位于：**201-235**（第 5/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | **201-235**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
