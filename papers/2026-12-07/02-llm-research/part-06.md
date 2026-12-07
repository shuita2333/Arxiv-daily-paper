# 🧠 大模型相关研究 | 2026年12月07日

> 本类共 **274** 篇论文：已确认 **254** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**251-274**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-274**

---

### 251. [Not All Tokens Are Worth Seeing: The Role of Background Tokens in Object-Centric Video Reasoning](https://arxiv.org/abs/2612.06293)

**<font color=#1a73e8>作者：</font>** Saman Motamed, Minghao Chen, Luc Van Gool 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Many visual question answering (VQA) tasks on video depend on how specific objects move, change and interact, such as which one moved, what hit it, how many landed in a basket, or whether what happened was physically plausible. A person could answer such questions from a clip that shows only the objects, with everything else blanked out. Is that enough for a video language model (VLM), and if not, what else does it need to see? To address this question, we analyze object-centric reasoning in VLMs, tracing which visual tokens carry information about individual objects. For this analysis, we build two synthetic video benchmarks with training splits and exact per-object masks, one on physical plausibility, and one on causes, counterfactuals and counts. We train two state-of-the-art VLMs, Qwen3-VL-8B and InternVL3.5-8B, on the training splits of both benchmarks with a single recipe, varying only which visual tokens they see. We find that object tokens alone fall short of the full-token counterparts, but adding the halo of tokens around each object closes the gap. Our analysis shows that the vision encoder places object information in surrounding tokens, selected by position rather than image content, through their direct attention to the object. Building on these findings, we propose HaloTok, a token pruning method that uses a small trained head to predict object locations, keeps those tokens with their halo, and drops all other patches before the vision encoder. Across both synthetic benchmarks and real videos from Perception Test, HaloTok performs comparably to the full-token models for both VLMs, with no significant loss in any setting, using about half the tokens and up to twice the training speed.

---


### 252. [What Extra Euler Steps Reveal About Residual Networks: Feature Dynamics in Weight-Tied and Untied Stages](https://arxiv.org/abs/2612.06303)

**<font color=#1a73e8>作者：</font>** Jaume Ivars Grimalt  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Residual blocks compute x + f(x), the form of one explicit Euler step, but whether trained residual networks behave as integrators of an ordinary differential equation (ODE) is still debated. We probe trained networks at inference without retraining: each block is applied R times with step 1/R, which keeps the integration horizon and only refines the resolution. On ConvNeXt, Swin and ResNet, 128-fold refinement costs less than one ImageNet top-1 point, whereas changing the horizon drops accuracy to about 1% and interpolating the weights of consecutive blocks costs 8 to 23 points. A trained stage is therefore a sequence of one ODE per block, not a single ODE with weights that vary smoothly in depth. The refined path also shows how a stage transports its features. In ConvNeXt-T, the nine blocks of stage 3 write nearly orthogonal directions that no later block undoes, so the path turns sharply at every block boundary. When the nine blocks share one set of weights, the same stage becomes a single smooth flow: with 34% fewer parameters it loses 1.40 top-1 points (two runs per model under one recipe), and the frozen later layers of the same network already classify its state at 72.2% after three of the nine blocks, against 32.5% for the standard model. We focus on vision; the probe needs no retraining, and transformer language models, looped ones in particular, are the natural next test. Code: this https URL

---


### 253. [Learning to Learn Experiential Knowledge](https://arxiv.org/abs/2612.06319)

**<font color=#1a73e8>作者：</font>** Tong Chen, Teng Xiao, Mohan Cao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models remain limited at improving across a stream of tasks by learning from experience. We study experiential knowledge accumulation: converting earlier task trajectories into reusable knowledge in free-form text that improves performance on later tasks. Although memory harnesses and workflows are effective, they are insufficient alone: models often fail to abstract rules or procedures that are salient for reuse, and instead record task-specific details that do not generalize to future tasks. We therefore propose to learn the memory update policy from outcomes on later tasks, using a minimal harness that leaves the model free to decide what to retain. Our method, NoteTaker, trains a notebook model that rewrites a persistent notebook after each task, in two stages: SFT on teacher-generated notebook updates, followed by RL on short task streams, where each update receives credit only from the rewards of subsequent tasks it can influence. On 40-task streams from AppWorld, ALFWorld, and MiniGrid, with Qwen3.5-9B solving the tasks, our trained 9B notebook model raises average held-out success from 33.6 to 53.8, outperforming prior memory harnesses paired with the untrained model, as well as several much larger notebook models. These gains also transfer to held-out tools and environments, to trajectories from other task models, to streams longer than those seen in training, and to other benchmarks in most cases. Our analysis shows that our causal accumulated reward learns more efficiently than the trajectory-outcome and next-task rewards used in prior work, since knowledge often pays off several tasks later.

---


### 254. [Agentic Geometric Perception](https://arxiv.org/abs/2612.06322)

**<font color=#1a73e8>作者：</font>** Seokju Cho, Chan Hee Song, Abhishek Badki 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> AI agents enable a new paradigm of problem solving in which they dynamically compose tools, inspect intermediate results, and adapt their strategies rather than following a fixed procedure. We explore this capability in geometric perception, the recovery of 3D structure and motion from visual observations, where images and videos captured in the wild may require different sources of evidence and reasoning strategies. Existing methods, whether feed-forward, optimization-based, or their combination, follow inference procedures designed in advance, limiting their ability to handle unexpected inputs and to correct errors. We introduce Agentic Geometric Perception, a formulation in which an agent uses test-time computation to search over the inference procedure itself. We instantiate this formulation with an off-the-shelf coding agent that, given images or video, a natural language task description, and existing methods as tools, writes and executes a program tailored to each sample without task-specific training. Across 12 tasks spanning camera and object pose estimation, point tracking, and view synthesis, this minimal instantiation outperforms the strongest existing method in 15 of 16 benchmark settings, with accuracy improvements of up to 5.8x. Beyond improving accuracy, the programs constructed by the agent reveal useful combinations of information and geometric reasoning, suggesting directions for future geometric perception methods.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 255. [Scaling fMRI Foundation Models with Native-Space Data from Heterogeneous Public Studies](https://arxiv.org/abs/2612.04367)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xujin Chris Liu, Connor Lane, Hassan Muhammad 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Preparing fMRI for foundation model training usually involves computationally expensive data cleaning and alignment steps, including nonlinear deformation of brains to a shared anatomical template. We test a minimalist approach that preserves brains' native shape and greatly simplifies the preprocessing pipeline, placing more burden on the foundation model. Our pipeline prepares the median participant's data in less than 16 minutes on one CPU core, enabling us to train the first fMRI foundation model on most of OpenNeuro's eligible data: 22,373 recording hours from 837 studies and approximately 30,000 participants. We evaluate the resulting model on seven classification tasks from the Brainmarks benchmark suite. We hypothesized that native-space pretraining would trail template-space pretraining at matched data scale and that scaling to more data would close the gap. Surprisingly, the two perform roughly on par, and at a fixed training budget, more data gives modest gains. Our work is an initial step toward large-scale native-space pretraining. We release our code, training-ready data shards, and pretrained weights. Code and data: this https URL. Weights: this https URL.

---


### 256. [A Five-Era Taxonomy and Benchmark Framework for Lane Detection: From Classical Heuristics to Vision Foundation Models in Autonomous Driving](https://arxiv.org/abs/2612.04395)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Nitin Vishnoi  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> This survey paper traces the technological history of lane detection systems over the last quarter century, discussing paradigm shifts from classical computer vision methods to modern foundation models. The evolution is divided into five eras: Classical Vision-based (2000-2010), Feature + Geometry (2006-2014), CNN Segmentation (2015-2019), Anchor/Curve-based and Transformer Methods (2020-2022), and the Foundation Model generation (2023-present). Each phase is discussed based on methodological developments, pivotal contributions, performance attributes, and shortcomings. The survey synthesizes the original literature, showing how machine learning, deep learning, and scale-based pre-training have tackled robustness, generalization and real-time issues. We identify research gaps in edge cases, system integration, and suggest future directions towards cohesive perception models achieving optimal accuracy, efficiency, and interpretability.

---


### 257. [Nostos: Towards Place Permanence in Interactive World Generation](https://arxiv.org/abs/2612.04759)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Guoxi Huang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> When a user explores an interactive video world and returns to an earlier viewpoint, the surrounding scene should still be there even as characters and vehicles move on. Current streaming world models lack this place permanence: even with a full lifelong key-value (KV) cache, past tokens remain in their original camera views, so the scene drifts upon return. We present Nostos, a view-aligned projective memory for streaming video diffusion transformers (DiTs) that adds only 0.115% trainable parameters without modifying the backbone or its KV cache. At each segment, Nostos retrieves recent and long-lag past views by 3D frustum overlap, warps them into the live camera in pixel space, and re-encodes them with causal reliability cues. Simply injecting warped views would drag moving subjects back to past poses. Instead, a reader trained on causal past prefixes uses a static-surface prior and Null-slotted cross-attention to reuse static structure and keep foreground actors coherent and moving. Conditioning only the high-noise denoising steps anchors coarse 3D layout, while unconditioned low-noise steps avoid blurring fine texture under monocular warp errors. Nostos raises revisit background PSNR over native Hy-Nomas from 10.78 to 16.46 dB on third-person game loops and 8.55 to 14.46 dB in CARLA, and lifts held-out first-person endpoint PSNR from 9.72 to 13.67 dB. Across these benchmarks, it also outperforms Matrix-Game 3.5, Memorizon, and SANA-WM in revisit fidelity, even when they receive the initial frame on text-only prompts, and generalizes to single-image-initialized worlds.

---


### 258. [What to Cache for Consistent Autoregressive Video Generation](https://arxiv.org/abs/2612.04959)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yishan Huang, Xiaoxi Liang, Haonan An 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In autoregressive video generation, the historical key-value (KV) cache is crucial for long-term visual consistency, yet GPU memory and real-time constraints require it to remain bounded. Between the initial sink and recent window lies middle KV, which spans most of the history during long rollouts yet remains poorly understood, and is typically discarded or selected using online attention or similarity. Through extensive empirical analysis across diverse video generation backbones, we establish that retaining middle KV causally improves long-range consistency and reveal two key findings. (1) Attention to middle KV is broadly distributed rather than concentrated on specific historical frames or prompt-transition boundaries. (2) Middle KV serves as a continuous visual reference whose cached errors also propagate to later frames, so selecting history by similarity to the latest generated state risks reinforcing accumulated visual drift. Based on these findings, we propose SedimentKV, a training-free, content-agnostic KV-cache policy. SedimentKV maintains a bounded KV cache online during unknown-length video rollouts, preserving broad coverage of middle history while favoring earlier visual references with less accumulated drift. Extensive image-to-video and text-to-video evaluations up to 240 seconds across diverse backbones show that SedimentKV consistently improves long-horizon visual consistency while preserving visual quality, motion smoothness, and instruction following.

---


### 259. [EvoReasoner: Geometry Guided Expert Specialization for Recursive Reasoning](https://arxiv.org/abs/2612.04990)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Haowen Chen, Han Li, Junyu Zhong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recursive reasoning models extend computation by repeatedly applying shared parameters, yet a single shared transition function must serve solved inputs and unresolved hard instances alike. Adapting parameters to those unresolved instances while preserving fast early inference requires a common signal that both selects a specialist's training population and triggers that specialist on new inputs. We introduce EvoReasoner, a geometry guided expert cascade that uses recurrent classification token (CLS) representations as this shared operational interface. At an intermediate recurrent checkpoint, principal component analysis and binary K means partition CLS states into two clusters, which training correctness labels identify as success enriched and failure enriched regions. Each successor expert inherits its parent's parameters, doubles the maximum recurrent step budget, and fine tunes on the failure enriched training subset with a one sided alignment objective referenced to the parent's success enriched states. At inference, each nonterminal expert projects its intermediate CLS state onto the frozen partition to complete the instance locally or forward it to the next specialist. Across Sudoku Extreme, N-Queens, Nonogram, Maze Hard, and Graph Coloring, EvoReasoner improves exact match accuracy over standalone Tiny Recursive Model (TRM) baselines. On Sudoku Extreme, the three expert cascade reaches 95.78% exact match at 28.76 mean executed recurrent steps, improving on standalone TRM-64 by 9.45 percentage points while using 55.06% fewer steps than a flat 64 step execution. Component controls and frozen expert router comparisons isolate the contributions of subset fine tuning, geometric routing, and conditional expert retention.

---


### 260. [The Price of Generality in Time Series Foundation Models: GRAIN for Yearly Forecasting](https://arxiv.org/abs/2612.05032)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xueying Long, Che-Yu Wu, Angus Dempster 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation models are typically trained as generalists, optimised for average predictive performance across broad and heterogeneous tasks. Motivated by the classical James-Stein phenomenon, we develop a theory that explains why such models can remain suboptimal on specific domains despite strong aggregate performance. We interpret pretraining as empirical Bayes-risk minimisation under a corpus-induced task prior, and define the \emph{price of generality} as the excess risk incurred on a target domain when using a rule optimised for a broader population.
While the argument applies broadly to foundation models, it has practical relevance mostly for cases with a limited amount of information in the prompt. Consequently, we study yearly forecasting as a concrete application of this theory. Yearly series are practically important but systematically underrepresented in existing pretraining corpora, and their short histories make predictions more sensitive to prior misspecification. Following our developed theory, we introduce GRAIN, a specialist prior-data fitted network trained on simulations from a posterior-informed prior estimated from real yearly series. On the yearly subset of the GIFT-Eval, GRAIN outperforms generalist foundation models and statistical baselines without data leakage, supporting the benefit of aligning the training prior with the target task population.

---


### 261. [StableVG: Maintaining Language-Target Correspondence for Robust Remote Sensing Visual Grounding](https://arxiv.org/abs/2612.05066)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yu Wan, Zaiyan Zhang, Jie Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Remote sensing visual grounding localizes an object specified by attributes, location, or contextual relations in a natural-language description. However, imaging modalities, description detail, and observation conditions alter the evidence used to identify a target, making language-target correspondence difficult to maintain. To this end, we introduce StableVG, an adaptation framework designed to maintain this correspondence through feature adaptation and prediction constraints. The physics-inspired mixture of experts (PI-MoE) combines shared features with modality-specific cues from optical, SAR, and infrared imagery. The target-indexed memory associates localization predictions across three description levels and provides historical references for target identity. To regularize sensitivity to appearance changes, we perturb the statistics of the adapted visual features and attenuate the perturbations at locations sensitive to the target's text-conditioned score. The perturbed predictions are constrained by both clean predictions and cross-description memory, linking robustness training to the same target references used for language consistency. Meanwhile we construct TriS-RSVG (Tri-Axis Stability Benchmark for Remote Sensing Visual Grounding), a ship-focused benchmark, and evaluate StableVG in 36 settings spanning three modalities, three description levels, and clean or modality-specific degraded conditions. On GroundingDINO, StableVG updates 1.54 million parameters and achieves 41.69% mIoU, averaged equally over the 36 settings, exceeding LoRA by 11.43 percentage points. The code will be released at this https URL.

---


### 262. [Seoul World Model 2: Agentic Simulation of a Real City from Ground to Sky](https://arxiv.org/abs/2612.05086)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Geon Yeong Park, Gayoung Lee, Jungho Lee 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Simulating a hypothetical scenario in a real city requires more than rendering it: one must determine what the scenario implies at that location, and where and from what height to observe it. A flood spreading across a district is best seen from above; a tree falling onto a street, from the ground. A recent real-city world model, Seoul World Model (SWM1), renders long-range videos across Seoul from retrieved street-view images, but it leaves these decisions to user-specified text prompts and camera paths, and it observes the city only from street level. To mitigate these limitations, we present Seoul World Model 2 (SWM2), an agentic world simulator that makes these decisions from a natural-language query and observes the city from street level to aerial views. Its agentic workflow derives scenario constraints from terrain, building, and other geospatial records, and plans a camera route at the altitude the scenario calls for. It then edits the retrieved references into a simulation draft that shows the scenario's extent and progression while preserving the surrounding cityscape, and the world model synthesizes the dynamics between these states. To observe the city from above, we synthesize flight videos from sparse aerial panoramas. The world model is trained jointly on aerial and street-level videos, with camera motion normalized to a shared scale so that the same camera control applies at both altitudes. SWM2 reduces street-level FVD by 27.3% and aerial camera error by 65.9% relative to SWM1. It also achieves the best simulation performance among the evaluated video world models and video editing models.

---


### 263. [TRACE: Continual Learning for Pretrained ECG Foundation Models](https://arxiv.org/abs/2612.05106)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Wenhao Zhao, Kanglei Zhou, Yuyang Miao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Electrocardiogram (ECG) foundation models have shown strong transferability, yet real clinical deployment requires continual learning (CL) of evolving diagnostic labels, patient populations, and acquisition conditions. In this work, we study replay-free multi-label CL for pretrained ECG foundation models, where new diagnoses arrive sequentially and historical ECG records cannot be stored. Our analysis shows that this setting differs from classical vision-oriented pretrained CL: task-level prompts are too coarse for highly similar ECG diagnoses, frozen analytic classifiers provide stable but incomplete boundaries, and representation drift disrupts fine-grained waveform discrimination. Motivated by these findings, we propose Task-invariant Representation Augmentation for Continual ECG Diagnosis (TRACE). TRACE enriches frozen foundation representations with clinical morphology and lead-resolved multiscale waveform priors while maintaining a shared feature space throughout the task stream. It further introduces two analytic operating-point strategies: rank-preserving target-balanced regression for default decisions and label-wise operating-point refinement for final multi-label predictions. Experiments on a variety of ECG benchmarks and pretrained backbones show that TRACE consistently improves Macro-AUC and multi-label decision quality over representative CL baselines (e.g., improving Macro-AUC by 6.09-8.28 points on HuBERT-ECG).

---


### 264. [Mem-$\infty$: Test-time Evolving Memory Embedding Models](https://arxiv.org/abs/2612.05129)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Guibin Zhang, Chuanrui Hu, Yafeng Deng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-term memory supports foundation-model agents across sessions and tasks. Existing memory harnesses entrust memory formation, revision, retention, and recall to elaborate, hand-designed external scaffolds. We explore a scalable, end-to-end alternative with Mem-$\infty$, a family of memory embedding models (Mem-$\infty$-1B and Mem-$\infty$-4B) that perform these functions through an evolving episodic state. Mem-$\infty$ realizes impressionistic generative memory: a learned parameter updater continually accumulates incoming experience into an associative state that reshapes the memory generator's parameters through low-rank coupling. For each question, the evolving generator produces a hazy memory embedding just in time for evidence retrieval. We train Mem-$\infty$ with (i) contrastive evidence supervision and replay to learn accurate, persistent recall and (ii) embedding-space reinforcement learning to improve downstream utility. With naive RAG, Mem-$\infty$-4B achieves 95.0% accuracy on LoCoMo; with simple multi-turn agentic RAG, it reaches 77.0% on BEAM-1M, exceeding Hindsight, Zep and Mem0. Mem-$\infty$ can also empower existing memory harnesses: combining Mem-$\infty$-1B with EverOS raises its HaluMem-Medium correctness to 87.8%. These results establish test-time evolving memory embedding models as a compact foundation for accurate and efficient agentic memory. Learning memory dynamics within the model offers a scalable path to fast recall with less reliance on elaborate external workflows.

---


### 265. [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://arxiv.org/abs/2612.05429)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jintao Zhang, Kai Jiang, Jintao Chen 等 38 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present Vidu S3, a family of models for character interaction, video editing, and code-driven gaming. Each uses a large mixture-of-experts backbone and outputs 1080p video in real time on consumer GPUs. Vidu S3-Avatar generates character videos from speech, text instructions, and visual references. Users can ask characters to move, handle objects, or change clothes and backgrounds during a stream. Vidu S3-Editing edits incoming video streams, covering clothing changes, style transfer, background replacement, subject replacement, local editing, and visual effects. Vidu S3-Game turns game descriptions into playable worlds: agents write and update the game code, while a streaming video model renders low-fidelity RGB gameplay in a chosen visual style. All three models support synchronized left- and right-eye views for spatial interaction. Starting December 7, 2026, the model weights will be available on Hugging Face (this https URL) and the code on GitHub (this https URL).

---


### 266. [Benchmarking Deep and Foundation Models for Agricultural Crop Price Forecasting and Market Interventions](https://arxiv.org/abs/2612.05503)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Geetha Charan, Kodur Sai Vinay Sathvik, Manojkumar Patil 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Worldwide, prices of agricultural crops display varying levels of volatility. Especially crops like tomato and onion exhibit high levels of volatility. The prices often change sharply, making it difficult for farmers to decide when to sell and for governments to plan market interventions. We look at this global problem from an Indian perspective. We compare three groups of price-forecasting methods: conventional models, deep learning models, and time-series foundation models. The models are evaluated at five forecasting horizons, ranging from 7 to 120 days, using historical prices as their input. Overall, we find that zero-shot foundation models perform best, with Toto 2.0 showing particularly strong results. Two illustrative case studies (a) tomato prices in Kolar market in 2024 and (b) maize prices in Karnataka in 2025 clearly show how the forecasts may provide early warning of major price movements and provide valuable inputs for policy intelligence and market interventions. However, we observe that price-only models do not reliably capture the full size and timing of sudden changes. The other key contribution of this paper is to develop a data-cleaning and preparation process for daily Agricultural Produce Market Committee (APMC) prices in India, and we construct a dataset covering 10 crops and 20 crop-state combinations from 2014 to 2025. Our study establishes a benchmark for agricultural price forecasting and highlights the need to incorporate additional information, including weather, production, arrivals, trade, and other market-specific factors.

---


### 267. [CLIFO: A clinically guided foundation model for multi-level analysis of retinal optical coherence tomography](https://arxiv.org/abs/2612.05558)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** José Morano, Botond Fazekas, Taha Emre 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Optical coherence tomography (OCT) is fundamental for diagnosing retinal diseases. Manual analysis requires inspecting each B-scan of the OCT volume and integrating the findings. This process is highly laborious, limiting the full exploitation of OCT data in daily practice. While OCT foundation models (FMs) have shown great potential, they are limited either by their reliance on generic self-supervised learning (SSL), or their inability to process volumetric data. Here, we present CLIFO, a clinically guided FM for OCT. CLIFO is pretrained on a dataset with 350,000 volumes and 78,000 curated clinical reports using a two-stage process reflecting the hierarchical nature of OCT data and the clinical workflow. First, a B-scan encoder is trained by combining SSL and pseudo-label supervision. Then, a volume feature encoder learns to integrate B-scan features by predicting clinical reports. We evaluated CLIFO's representations at all levels of the OCT data hierarchy (local, B-scan, and volume) using clinically relevant tasks from 28 public datasets, including diagnosis, retrieval, change detection, and segmentation. CLIFO outperforms existing FMs for OCT and generic SSL methods across all task types, especially for volume-level diagnosis in cross-dataset scenarios and low-data regimes.

---


### 268. [See, Plan, Act: Aligning Task Progress and Action Execution in GUI Reinforcement Learning](https://arxiv.org/abs/2612.05569)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Run Liu, Jiaxin Guo, Zhongwang Lun 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) enables GUI agents to learn to complete multi-step tasks using binary task-completion rewards. However, in long-horizon GUI tasks, outcome-based GRPO can reinforce incorrect actions in successful rollouts and penalize useful steps in failed ones. Moreover, identical terminal rewards within a rollout group yield zero advantages. Although step-level process rewards provide finer feedback, auxiliary models add training overhead, and shared step advantages still assign identical credit to sound planning and faulty execution. We propose SPACE (See-Plan-Act Credit Assignment), a fine-grained credit assignment method that requires no additional evaluation models. It uses evidence from online rollouts (See) to assign credit across steps based on task progress (Plan) and calibrate action updates using visual execution feedback within each step (Act). Trained on 844 GUI tasks that we construct with executable state checks and evaluated across four interactive mobile benchmarks, SPACE stabilizes RL training at 4B and improves average task success over GRPO by 14.3 and 5.7 percentage points at 4B and 9B, respectively. At 9B, it exceeds the reported performance of all compared models across the four benchmarks. Code and training data are available at this https URL.

---


### 269. [Learning Along the Way: Student-State Supervision for Interactive Gigapixel Pathology Image Reasoning](https://arxiv.org/abs/2612.05599)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yicong Wu, Mingyuan Li, Hans Moen 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interactive reasoning over gigapixel whole-slide images (WSIs) requires agents to seek visual evidence across vast regions and make decisions through multiple interactions. Training such agents is challenging, as coordinate-based navigation requires models to jointly handle spatial localization and diagnostic reasoning, with localization errors potentially affecting subsequent decisions. Meanwhile, teacher-trajectory imitation provides limited supervision for the states students encounter. We introduce STAGER (Student-state Training with Aligned Guidance for Evidence-Grounded Reasoning), a student-state-aligned training framework that decouples spatial retrieval from agent reasoning through a frozen vision-language retriever. Rather than imitating complete teacher trajectories, STAGER provides guidance from a stronger teacher at student-visited states, followed by outcome-based reinforcement learning. Across five WSI tasks, STAGER's student-state supervision outperforms teacher-trajectory imitation on both 9B and 4B agents. With subsequent GRPO refinement, STAGER achieves up to 44.77% Macro accuracy for a 9B agent (vs. 35.25% untuned), comparable to an unadapted 35B agent (44.99%) under the same retrieval interface. Behavioral and fixed-evidence analyses further suggest that these gains extend beyond evidence selection to more effective reasoning and decision-making from visual observations.

---


### 270. [CARAT: Contrast-Aware Token-Normalized Rollout Allocation for Efficient Group-Relative Policy Optimization](https://arxiv.org/abs/2612.05757)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Caleb Nguyen, Meilin Chen, Nadia Kowalski 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Group Relative Policy Optimization (GRPO) drives modern reinforcement learning with verifiable rewards (RLVR), yet rollout generation dominates training compute while spending a large share of tokens on zero-gradient groups. Recent prompt selectors and adaptive rollout allocators reduce this waste by targeting non-degenerate prompts, but retain two structural mismatches: they price cost in rollouts rather than generated tokens---ignoring that failing reasoning traces are often $2\times$--$3\times$ longer than successful ones---and they treat group informativeness as a binary non-degeneracy event rather than a continuous gradient-contrast quantity. We introduce CARAT (Contrast-Aware Rollout Allocation per Token), a multi-wave rollout allocator built on within-group effective contrast $C(n,k)=k(n{-}k)/n$. We derive an exact closed-form Beta--Binomial decomposition of the expected marginal contrast gain into aleatoric frontier variance and an imbalance-rescue term, couple it with a concave signal-to-noise utility $U(C)=C/(C{+}\tau)$ and a lightweight dual-head conjugate predictor of outcome probabilities and conditional success/failure lengths, and dispatch variable-size rollout waves by water-filling over marginal utility per expected token. We prove that token-weighted water-filling strictly dominates unit-cost allocators by an exact factor $1+CV_w^2(\sqrt{\ell})$, and introduce a wave-causal baseline that eliminates optional-stopping gradient bias. Across four backbones (1.5B--7B) and six math benchmarks, CARAT surpasses GRPO by $+5.0$ to $+6.1$ average points and outperforms the strongest 2026 baselines (VIGOR, DUET) by $+1.6$ to $+2.1$ points at matched compute while reaching GRPO's accuracy $2.4\times$--$3.0\times$ faster.

---


### 271. [Agentic AI over Edge-Cloud Networks: Task-Centric Microservice Orchestration under Communication Constraints](https://arxiv.org/abs/2612.05769)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Xinbo Yu, Shuhang Zhang, Hongliang Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic artificial intelligence (AI) is reshaping intelligent services from single-step inference into multi-step workflows, where a high-level user intent is decomposed into a series of interdependent service requests. Since these requests differ in latency, computation, and tool-access requirements, edge--cloud cooperation is needed to combine low-latency edge execution for user interaction with cloud-side execution for stronger models and richer tools. However, as each request relies on the outputs and contextual information generated by previous requests, the amount of information to exchange grows throughout the workflow. As a result, orchestrating these dependent requests to edge--cloud interfaces may incur substantial communication overhead due to repeated transfer of accumulated workflow context. To address this challenge, we propose an edge--cloud cooperative microservice framework for agentic workflows. The framework maps interdependent service requests to heterogeneous edge and cloud microservices, while considering accumulated context transfer via cross-tier communication. Based on this framework, we formulate a reliability-oriented scheduling problem that maximizes end-to-end workflow success probability under latency and energy constraints. To solve it, we develop Agentic Reliability-aware Edge-cloud Scheduling (ARES), which optimizes a lower bound of workflow reliability and transforms the resulting formulation into a mixed-integer linear program(MILP) that can be solved to global optimality. Experiments show that ARES improves workflow reliability by at least 50\% on average relative to the baseline methods in large-scale instances, while remaining close to exhaustive search.

---


### 272. [DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation](https://arxiv.org/abs/2612.06105)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jiarui Liu, Weiyu Li, Xiao Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Agentic coding has made 3D modeling increasingly interactive, yet existing modeling agents rely primarily on procedural scripts and struggle to represent intricate free-form geometry. We present \method, a hybrid agentic 3D modeling framework that integrates native 3D generation as a first-class primitive alongside procedural modeling, linking high-level visual reasoning with geometry-aware manipulation through three components. First, a whole-to-part visual planner uses whole-object multi-view images as shared context to guide multi-view part completion. The resulting part images condition native 3D generation, promoting spatial and geometric consistency across independently generated 3D components. Second, agent-accessible geometric tools operate directly on generated meshes: contact-region alignment estimates rigid placement from rendered surface correspondences, while as-rigid-as-possible (ARAP) deformation resolves residual interpenetrations and surface mismatches. Third, an agentic orchestrator coordinates hybrid part selection, typed assembly relations, and rendered feedback, supported by dependency-aware execution and a four-step distilled native generator to curb per-part inference cost. Across a diverse benchmark, \method outperforms both 3D-code agents and recent part-level generation models in geometric quality, aesthetics, and alignment with the input image.

---


### 273. [Not Every Token Deserves Softmax](https://arxiv.org/abs/2612.06276)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Aviv Bick, Arshia Afzal, Roger Waleffe 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Softmax and linear attention sit at opposite ends of a memory tradeoff because they compare tokens with different kernels. The former uses an exponential kernel and caches every token, growing memory linearly with length; the latter uses a linear kernel, which factorizes so that the past compresses into a fixed-size recurrent state, at the cost of limited recall. In both cases the kernel is fixed, so neither adapts computation or memory to the input. We introduce Attention Routing Kernels (Ark), an architecture that chooses the kernel separately for each token, in every layer and KV group. A learned router sends each token to exactly one of two memories: tokens that need the exponential kernel stay in a KV cache, and the rest are folded into a fixed-size recurrent state. Every query reads both memories. The routing split governs cost: training combines a linear-time recurrent pass with pairwise attention over retained keys, while inference carries a fixed-size recurrent state plus the retained entries in the KV cache. Across 400M--2B parameters, Ark is competitive with Transformers and with hybrids that interleave softmax- and linear-attention layers, while storing about 90% and 25--53% less memory, respectively. Ark's smaller memory thus speeds up long-context decoding: at 64K, the 2B model is $1.8\times$ faster than a GLA hybrid and $3.8\times$ faster than FlashAttention-4. Code is available at this https URL.

---


### 274. [MINDI: The Missing Instance Dimension in Visual Foundation Models](https://arxiv.org/abs/2612.06304)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Florent Chiaroni, Ola Ahmad  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern visual foundation models have demonstrated remarkable semantic representation capabilities. Yet, their dense features often lack the instance-level discrimination needed to separate individual objects, particularly those belonging to the same category. As a result, extracting instance-level predictions from frozen backbones commonly requires sophisticated task-specific decoders.
We challenge this paradigm with MINDI, a representation-learning framework that explicitly incorporates category-agnostic instance discrimination into visual foundation models while preserving their semantic capabilities. By jointly optimizing instance discrimination and semantic knowledge distillation, MINDI learns complementary representations within a single backbone.
Extensive experiments across six diverse benchmarks (COCO, PASCAL VOC, Cityscapes, ADE20K, LVIS, and iSAID) demonstrate improved instance separability and successful transfer to unseen categories and visual domains, while retaining competitive semantic quality. MINDI-L/16 substantially improves instance ARI over the original DINOv3-L/16 by 20.7 points on LVIS novel, whose vocabulary comprises 1,124 categories, all unseen during MINDI supervision. Crucially, the resulting frozen features support effective instance segmentation through a non-parametric procedure, without a learned downstream decoder or gradient-based adaptation. This direct usability underscores the value of learning instance-discriminative structure within the backbone itself. Code will be made publicly available.

---


> [!TIP]
> 当前位于：**251-274**（第 6/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-274**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
