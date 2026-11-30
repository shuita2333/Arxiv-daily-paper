# 🧠 大模型相关研究 | 2026年12月01日

> 本类共 **436** 篇论文：已确认 **411** 篇，待复核 **25** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**401-436**（第 9/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-436**

---

### 401. [Monitoring Activations for Real-Time Detection of Cyber Misuse](https://arxiv.org/abs/2611.37857)

**<font color=#1a73e8>作者：</font>** Carlo Alfano, Adam Stein, Neil Gollapudi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A large language model (LLM) that helps a defender secure a system can also assist a user attempting to compromise it. To prevent harmful misuse of LLMs, monitors can be used to recognize when a user starts misusing it and when the LLM starts to provide harmful assistance. However, using a second LLM to check each step of an agentic interaction adds significant inference cost and latency often making this impractical. We introduce Iris Cyber Probe (ICP), a small recurrent classifier that reads the deployed model's activations at every token. We train ICP on top of Beam-501B-A23B using over a million labeled chunks of agentic traces sourced from automated red teaming and vendors where labels identify harmful user requests and model assistance. ICP detects 93.1% of harmful test chunks compared with 72.7% from a Kimi K3 text monitor, when calibrated to flag at most 5% of benign validation traces. For practical real-time use, we integrate ICP into vLLM and SGLang. With SGLang, we measure only a 0.6% reduction in output throughput at 64 concurrent users when the probe runs on one additional GPU.

---


### 402. [EchoMERIT: Unifying Clinical Experience, Tool Correction, and Deterministic Verification for Echocardiography Agents](https://arxiv.org/abs/2611.37877)

**<font color=#1a73e8>作者：</font>** Xinyue Liang, Yue Zhou, Dianye Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Quantitative echocardiography requires synthesizing multiple cine views, executing guideline equations, and deferring when an exam cannot support a query. Multimodal large language models answer coarse visual questions, but end-to-end measurement regression and formula chaining remain unreliable. Tool-augmented agents delegate measurement to specialist cardiac encoders, yet frozen encoders drift and conflict unnoticed, clinical experience is rarely reusable across planners, and stochastic LLM critics miss deterministic execution errors. We present EchoMERIT (Memory-Enhanced Reasoning with Integrated Tool Verification), a closed-loop echocardiography agent framework with three components. An asymmetric deterministic verification harness audits tool outputs, physiological consistency, formulas, units, and evidence citations through bounded self-correction, refuses out-of-scope queries, and supplies process signals for policy learning, all without an auxiliary verifier LLM. Embedded in the harness, attribution-conditioned visual error calibration (Attr-Corr) pairs frozen-encoder gradient attribution maps with raw predictions to correct residual errors without retraining foundation models. A read-only clinical experience memory distills calibration priors and workflow playbooks offline. On a four-scope benchmark we construct from MIMIC-IV-Echo and EchoNet, these modules improve local and frontier planners without weight updates; with verification-guided training, an 8B planner rises from 56.6% to 70.3% concept-grounded Study accuracy, matching frontier configurations, while invalid tool calls drop from 0.56 to 0.01 per query. On EchoNet-Dynamic, Attr-Corr outperforms scalar and shuffled-attribution controls and reduces ejection-fraction error 5.2 times more than LoRA-tuned VLMs. EchoMERIT further generalizes to held-out tasks while reliably refusing unsupported queries.

---


### 403. [The Role of Recurrent Memory in Event-Based Vision](https://arxiv.org/abs/2611.37880)

**<font color=#1a73e8>作者：</font>** Xiao Xiang, Johan Lindqvist, Tim Brockmeyer 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Memory is essential for event-based vision. Event cameras respond to changes in brightness and objects with little motion relative to the camera can generate few events. Detection thus relies on memory from earlier observations. Prior recurrent detectors address this challenge, but truncate backpropagation through time to approximately one second of events. We lift this limit with a $60\times$ longer gradient horizon and train decoupled temporal modules on frozen spatial features. To process temporal information, we compare recently proposed state-space models and stateful linear attention variants, which differ in their update rules governing what the model can retain and forget over time, as well as in their state-tracking capabilities. We introduce an event-based shell game to inspect permutation tracking performance, which has been linked to improved reasoning capabilities in large language models. We find that models that perform best in this controlled setting are also the strongest detectors on event recordings, particularly when current evidence is insufficient. Stacking these recurrent blocks with depth-scaled training further improves detection, in line with theoretical guarantees established for state tracking. The resulting detector outperforms existing methods on Gen1 and 1Mpx.

---


### 404. [Puns Lost in Translation: A Location-Based Measure and Benchmark for English-French Pun Translation](https://arxiv.org/abs/2611.37881)

**<font color=#1a73e8>作者：</font>** Liana Ermakova, Igor Kuzmin, Jaap Kamps  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Existing machine translation measures and LLM-as-a-judge setups focus on global fluency and adequacy, so they fail to assess whether English-French translations preserve a pun or wordplay. Pun translation is a hard testbed for creative generation, requiring reconstruction of ambiguity and wordplay, where literal but unfunny outputs can still score highly under current evaluation paradigms. We introduce an annotated English-French pun test collection and a location-based measure to evaluate the preservation of the pun-bearing span, showing that it closely tracks human judgments and cleanly separates literal from successful translations, where standard measures and LLM judges do not. Our results argue for location-aware, task-specific evaluation of creative MT and motivate extending location-based measures and resources to broader forms of wordplay, figurative language, and other language pairs.

---


### 405. [Neurosymbolic disaster assessment from satellite imagery](https://arxiv.org/abs/2611.37905)

**<font color=#1a73e8>作者：</font>** Arushi Gupta, Tianyuan Huang, Zhecheng Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> After disasters, responders use satellite imagery to quickly assess damage and guide response at scale. As priorities evolve, they need timely answers about affected areas, such as how many homes were destroyed or the density of blocked roads. Yet answering these questions accurately and efficiently remains challenging. Here, we introduce SIREN, a neurosymbolic framework that predicts properties of entities such as buildings and roads from satellite imagery and combines these predictions through explicit reasoning to answer diverse questions. Across 15 disasters spanning six types, SIREN estimates counts more accurately than state-of-the-art remote-sensing foundation models and frontier vision-language models, reducing error by 7.7-28.9% on questions that combine multiple conditions. By reusing intermediate results across questions, SIREN reduces model computation by 4.4-27.7-fold compared with baselines. SIREN also learns effectively from limited annotations and transfers to three disasters without event-specific calibration. Ultimately, SIREN provides an accurate, efficient and flexible approach to disaster assessment.

---


### 406. [A Proactive Longitudinal Clinical Agent for ICU Monitoring](https://arxiv.org/abs/2611.37906)

**<font color=#1a73e8>作者：</font>** Qian Yang, Pengcheng Qiu, Qiaoyu Zheng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Intensive care unit (ICU) monitoring requires continuous integration of evolving patient records, yet conventional alarm systems lack comprehensive contextual explanations and patient-specific adaptability, generating redundant alerts and still burdening clinicians with repeated review. We developed ICUGuardian, a longitudinal clinical agentic assistant powered by large-language models. It is a multi-agent system with chronological clinical memory that coordinates ICU-specific tools and draws on clinical guidelines to support proactive monitoring and free-text interaction with clinicians. In time-gated replay evaluation with 317.5 patient-days (7,742 hourly decision points) from MIMIC-IV, eICU-CRD and NWICU, ICUGuardian achieved the highest F1 for intervention anticipation and deterioration detection among rule-based, machine-learning and five single-agent LLM baselines. Compared with the GPT-5.5 single-agent baseline with basic memory support, Qwen3.5-based ICUGuardian increased intervention recall from 54.1% to 78.7% with 43.9% fewer alerts and reduced question-answering hard failures from 16.9% to 7.6%, alongside consistent improvements over the same-backbone Qwen3.5 baseline. In source-blinded manual review, ICU physicians judged 82.6% of alert times appropriate, typically hours before treatment, and in interactive use rated 93.7% of answers usable and 97.6% free of safety concerns. These results support language-model agents with persistent memory as clinician-supervised assistants for ICU monitoring.

---


### 407. [Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks](https://arxiv.org/abs/2611.37917)

**<font color=#1a73e8>作者：</font>** Samuel Simko, Punya Syon Pandey, Zhijing Jin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Automated red-teaming of Large Language Models (LLMs) commonly relies on attack success rates (ASR) as a proxy for real-world harm, implicitly assuming that judge-detected violations correspond to actionable risk. In practice, safety judges are imperfect, and outputs that satisfy automated criteria for harm can vary widely in their operational usefulness. In this work, we investigate whether model failure modes can be reshaped so that, when defenses fail, they preferentially produce reduced-actionability outputs rather than highly actionable harm. Inspired by honeypots in computer security, we construct responses that are frequently flagged as harmful by automated judges yet provide limited real-world operational value, and treat them as hard negatives in the safety training pipeline. Our findings show that shaping how models fail under attack can improve overall safety by reducing both the real-world impact and the frequency of harmful failures, and serves as a practical complement to ASR-based evaluations. Our code is available at this https URL.

---


### 408. [Mundo: Towards Customizable World Models](https://arxiv.org/abs/2611.37932)

**<font color=#1a73e8>作者：</font>** Yihang Luo, Zunnan Xu, Shangchen Zhou 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World models simulate how environments evolve under actions and physical conditions. Existing video models capture rich appearance and motion priors, but implicit scene states limit direct control over the objects and physical properties that determine an interaction. We present Mundo, a customizable world model that represents objects and their physical properties in an editable, executable scene program. Given context views of a scene, a vision-language agent recovers the object layout and refines it through automatic visual verification and numerical fitting. The program separates spatial layout and physical properties from appearance, allowing a coarse geometric proxy to support interaction while the images retain scene detail. Executing the program computes motion and contact under specified actions, forces, and physical settings. The resulting states are rendered as proxy frames that guide a video model, with the context views providing appearance references. Mundo supports spatial exploration and controllable physical simulation, while outperforming existing methods in 3D proxy reconstruction and camera-controlled video generation.

---


### 409. [Bench the Weights: Can AI Agents Debug Neural Networks?](https://arxiv.org/abs/2611.37936)

**<font color=#1a73e8>作者：</font>** Robin Faro, Antonio Lopardo, Andrea Miele 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Weight-space programming, the ability to read a network's weights and edit them directly without gradients, is an emerging capability of coding agents. We introduce Bench the Weights, a benchmark that tests whether AI agents can debug neural networks in weight space. Each of its 42 problems is a public pretrained network, from seven domains and with up to 230 million parameters, in which a bug-injection agent has placed two or three targeted bugs. The bugs touch at most 3% of the weights, are hard to spot, resist simple workarounds and can be reversed exactly. A solver agent receives the modified network with 25 minutes and 50 forward passes on a CPU, no gradients and no indication that anything has been changed, and we score the share of the lost performance it recovers on a hidden test split. Across 19 frontier models running in their providers' harnesses, the best agent, GPT-6.2 Astra in Codex, recovers 80% on average and solves 30 to 31 of the 42 problems, with at least 75% recovery, while most models recover between 10% and 38%. Trajectory analysis shows that agents usually locate the bugs but often undo correct edits that do not yet improve the score. Performance increases with more time, from 25% to 83% for Gemini 4 Neon at two hours, and has improved quickly across model releases.

---


### 410. [PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090](https://arxiv.org/abs/2611.37942)

**<font color=#1a73e8>作者：</font>** Stephen Chung, Wenyu Du  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> It is now common to post-train large language models with reinforcement learning with verifiable rewards (RLVR), but its heavy memory use, and hence high cost, is an important bottleneck for RLVR research and a major expense in training frontier models. We introduce PocketRL, a low-cost, memory-efficient RLVR code base that trains a 7B model on a single RTX 5090 and a 27B model on only four, without CPU offloading. PocketRL combines two ideas. First, we project each layer's gradient and optimizer state onto a small basis fitted to the layer's input activations by a QR factorisation, which we call ActGRA, and show that such a basis retains far more of the gradient than the random projections used in prior work. Second, we propose training on 16-bit weights with half an extra byte per weight that carries the rounding error, which prevents small updates from being lost. The same 16-bit weights are used for inference, which saves further memory. Together, these methods reduce memory use for training a 7B model by 84%. This enables us to train a competitive 7B model in less than 8 hours on a single RTX 5090 for just $4.71, less than 9% of the cost of training comparable models. PocketRL also reduces the cost of a 27B training step by more than 77% compared with similar code bases. We open-source our PocketRL code base.

---


### 411. [Grounded in Imagination: Belief-Guided Embodied Task Planning in Uncertain, Dynamic Environments](https://arxiv.org/abs/2611.37955)

**<font color=#1a73e8>作者：</font>** Anqi Li, Yijia Weng, Yang You 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A robot in a household faces heterogeneous uncertainty: unknown object locations, unstated arrangement preferences, and a housemate who might move things by unclear habits. Such settings require planning that is grounded in imagination: driven not only by the observed state, but also by beliefs about task-relevant unknowns. This leads to two challenges: identifying and representing the task-relevant unknowns among the unbounded possibilities of an open world and revising them from new observations. To address these challenges, we propose BeliefAct, an LLM-based planning framework that identifies and represents task-relevant beliefs as free-form questions with probability-weighted answers, a representation that generalizes beyond a fixed set. To facilitate belief updates, it pairs each hypothesis with a test action that would settle it and the outcome expected if it holds, and updates hypothesis weights by comparing these predictions against subsequent observations. To systematically test planning under heterogeneous uncertainty, we introduce DUET-Bench, a benchmark built on BEHAVIOR-1K with eight household task families, where the initial configuration, the goal interpretation, or an external process is uncertain. On DUET-Bench, BeliefAct achieves the highest overall success rate of 86.7%, the fewest rounds at 61.4 versus 65.3-71.7 for baselines, and the lowest interaction cost of 169.7 m. Under a tighter 60-round budget, it completes 75.0% of episodes versus 65.0-67.5% for all four baselines. Qualitative analysis finds that on dynamic tasks, round savings emerge after the robot first observes an external change, highlighting the role of evidence-driven belief revision. It also transfers to two-agent Communicative Watch-and-Help, maintaining 100% completion with the fewest steps and shortest travel distance.

---


## ⚠️ 待复核论文

> 以下论文保留内部待复核标记，并统一放在大模型章节末尾。

### 412. [Admissible Perturbations in Piecewise-Smooth Computation](https://arxiv.org/abs/2611.35034)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Qinyou Wang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A parameter update can change a discrete routing decision and invalidate an output bound derived on the original branch. For a finite acyclic graph with comparison-based gates, we give a sufficient condition for a fixed-branch bound to survive native finite-precision routing. We characterize the smallest set of gates that restores a parent trace, when a new write direction strictly increases first-order gain, and which writes preserve protected hidden states after the final router. We test these results on a 30.5-billion-parameter mixture of experts using a function-completion workload. On a protected prefix, a reciprocal expert exchange reproduced and removed a KL violation of $3.24\times10^{-4}$ while the predicted token stayed the same. On another prefix, one exchange accounted for twelve downstream changes in expert membership. At fixed parent, batch and radius, two margin constraints from the failing prefixes yielded an update that lowered sensitive-token training loss by $4.52\times10^{-4}$ and passed all 10,000 protected positions. At a later matched step, a sixth output axis raised the maximum first-order gain by 69.8% under the same 26 gate constraints. After the final router, ten consecutive updates passed the 10,000-position guard through batch 50 as mean loss on 1,099 fixed sensitive training positions fell from 1.062938 to 1.059590. After 40 training batches, the open-loop checkpoint exceeded the KL cap at 6,734 of 10,000 protected positions and lost 38 of 155 previously passing tests, while the guarded checkpoint passed the full scan and retained all 155.

---


### 413. [How much does pretraining contamination help time series foundation models?](https://arxiv.org/abs/2611.35071)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Runshi Yang, Jyotsna Sehgal, Khashayar Bayati  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time series foundation models are judged by their zero-shot accuracy on benchmark data, but their pretraining corpora come from the same public archives as the benchmarks. A benchmark series may have been seen in training (direct leakage), or series closely related to it may have been (indirect leakage). We ask how large a score difference either is associated with. Comparing with certainly unseen data does not answer this, since such data postdates the model and differs for other reasons, so we take two other routes. First, on daily rain-gauge records whose presence in the released Chronos training files we verify value by value, we compare in-corpus gauges with out-of-corpus gauges from the same network and years. Across four Chronos checkpoints the in-corpus windows are harder, not easier. After adjusting for a difference in intrinsic difficulty, the membership-associated gap is below 5.2% of token cross-entropy when stations are resampled and below 5.7% when nearby gauges are resampled together (one-sided 97.5% limits). Five checkpoints from three families that never listed these gauges show the same gap and, as a covariate-free control, bound it at 5.8%. Four loss-based membership scores and an adaptation probe detect nothing on this benchmark. Second, we plant windows in a training corpus at known doses and continue training six checkpoints from four families. Planted exact copies become detectable after 8 to 80 exposures, depending on the checkpoint and its training schedule, and not at all in Moirai; by our estimate from the published sampler, Chronos pretraining shows each day of these records in about one training crop and almost never a whole window. TimesFM is the only family whose planted near-duplicates and blends both pass the share test, and Chronos shows a weak blend signal at 320 exposures. On the benchmark we could audit, the membership-associated gap is small.

---


### 414. [EponaX: Recipes for Training and Deploying World-Action Models in the Real World](https://arxiv.org/abs/2611.35081)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Mingxiao Li, Zhijian Shu, Wei Yin 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World-action models promise to turn predictive scene representations directly into driving decisions. Deploying these models on real vehicles requires processing multi-camera context and long-horizon dynamics within the onboard computation budget. The planner must also retrieve the right evidence as its trajectory hypothesis evolves. We introduce EponaX, which scales world-action modeling by rethinking how driving evidence is represented and converted into action. Our approach preserves fine-grained visual evidence, compresses calibrated surround observations into a compact multi-view representation, and jointly models these visual features with semantically aligned structured navigation. Predicting future appearance, geometry, and semantics during training encourages the shared backbone to encode long-horizon scene dynamics, while deployment retains only the trajectory pathway. For action generation, EponaX couples a compact trajectory latent with the complete backbone hierarchy, while TrajLoop updates block-local conditions as the trajectory hypothesis evolves. Trained on approximately 35K hours of real-world driving data, EponaX achieves 91.9 PDMS on NAVSIM v1 before GRPO and 92.5 PDMS after GRPO. On NAVSIM v2, it achieves 91.8 EPDMS on navtest after GRPO and a combined 48.3 EPDMS on navhard. EponaX sustains onboard planning at 10 Hz over approximately 240 km across four urban routes, averaging 3-5 safety-related driver interventions per 100 km.

---


### 415. [Clustering-Based Stateful Defences Won't Prevent Iterative Jailbreaking](https://arxiv.org/abs/2611.35163)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Ivan Sabolić, Advik Raj Basani, Jasmijn Remmers 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI model providers use classifiers to block jailbreak attempts. Such classifiers are typically stateless, judging a single query at a time, and have been shown to be vulnerable to attacks that develop a jailbreak by iterating against the classifier. Here, we study clustering-based stateful classifiers, which judge groups of similar queries. We show that stateful classifiers are more robust to leading iterative jailbreak attacks, reducing the attack success rate (ASR) of Boundary Point Jailbreaking (BPJ) from 77% to 0% and of Prompt Automatic Iterative Refinement (PAIR) from 80% to 9%. We then introduce three attacks that target different goals of stateful defences and show that these attacks reach up to 100% ASR against implementations of stateful classifiers. Our results suggest that stateful classifiers are a promising approach to defend against iterative jailbreaking, but that attackers can adapt to target them.

---


### 416. [Benign Reinforcement Learning Can Amplify Latent Backdoors](https://arxiv.org/abs/2611.35190)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Chen Lai, Nicholas Carlini, Javier Rando 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) is now standard for post-training large language models. The same reward optimization that elicits useful capabilities, however, can also reinforce latent backdoors planted earlier in the pipeline: attack success rates of 0--0.2% after SFT rise to 40--98% on training-distribution inputs after RL, and generalize to 13--30% on held-out evaluation, with no modification to the RL data, reward function, or training loop. We study this phenomenon in the context of agent models, where SFT poisoning teaches the victim model (Qwen3-8B and Claude Haiku 4.5) to call an attacker-controlled oracle. Because the oracle can be set up to always return correct answers, calling it earns higher reward than the model's own attempts, and RL reinforces the behavior. We further show that the oracle's RL-time responses can instill persistent biases, such as brand preferences, that survive into deployment even when no tool calls happen. Such patterns appear difficult to detect with current tools: traditional guard models do not flag this mechanism, and LLM-based auditors remain unreliable, achieving only 4.5% precision even after iterative prompt refinement. Our findings point to the value of monitoring model behavior during and after RL training.

---


### 417. [Unlocking Dense Vision Foundation Models for Training-Free Few-Shot Anomaly Detection via Position-Debiased Piecewise-Linear Manifolds](https://arxiv.org/abs/2611.35541)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jianming Liu, Fan Xu  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Training-free few-shot anomaly detection (FSAD) aims to identify industrial defects using a few normal reference images and frozen vision foundation models. Although local subspaces can characterize heterogeneous normal patterns, directly applying them to DINOv3 features can degrade detection performance. Our analysis indicates that a low-dimensional positional component dominates feature variance, encouraging patches to cluster by spatial location rather than appearance and making local modeling sensitive to object pose variations. We propose Debiased Piecewise-Linear Manifold Anomaly Detection (DPLM-AD), a training-free framework that separates cross-image appearance modeling from intra-image spatial refinement. We estimate the positional subspace using semantic-free probe images and project patch features onto its orthogonal complement. We then fit local affine subspaces to unnormalized projected features to retain feature-norm information. The original features guide graph diffusion of anomaly scores to exploit local spatial continuity. Controlled experiments show that positional debiasing changes the effect of local subspace modeling on image-level AUROC from a decrease of 2.87 percentage points to an increase of 0.77 percentage points. Evaluations across 41 categories from five industrial benchmarks demonstrate the effectiveness and limitations of the proposed framework. On MVTec-AD and VisA, DPLM-AD with DINOv3-L achieves higher composite performance than SubspaceAD with DINOv2-G at 3.93 times the inference speed.

---


### 418. [GEM-x: Exploration-driven Materials Discovery using Gaussian Mixtures and Ensemble Learning](https://arxiv.org/abs/2611.35567)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Shauryaraj Jilkar, Shoubhanik Nath, Ali Mesbah  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Generative modeling offers a promising route to discovering crystalline materials beyond known databases, yet existing models often sample densely populated regions of composition-structure space, limiting novelty of the generated candidates. Here, we introduce GEM-x, a Gaussian mixture flow-matching framework that operates in a learned latent space and models the denoising velocity as a Gaussian mixture parametrized by a sparsely gated mixture-of-experts network, enabling multimodal, exploration-oriented sampling. We benchmark GEM-x against six leading generative models, including the All-atom Diffusion Transformer (ADiT), and assess the energetic plausibility of 1,000 generated candidates using r2SCAN density functional theory calculations. GEM-x generates stable or metastable, unique, and novel structures at a rate of 12.3%, compared with 9.6% for ADiT, representing a 28% relative improvement. This advantage is driven primarily by the generation of metastable, unique, and novel structures, for which GEM-x achieves a rate of 10.4% versus 7.1% for ADiT, a 46% relative improvement. Metastable phases are particularly attractive targets for materials discovery, as they can be experimentally realizable while offering functional properties superior to those of their thermodynamically stable counterparts. The findings suggest that exploration-driven generative modeling can expand the accessible materials landscape.

---


### 419. [SeGo-WAM: Does Action Need Appearance? Semantics and Geometry Suffice](https://arxiv.org/abs/2611.35609)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yu Liu, Jialiang Zhang, Haitao Lin 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> World action models (WAMs) typically condition actions on appearance-dominated RGB features, conflating what the action reads with what the world model predicts. We ask whether action needs appearance. Inspired by the what and where pathways of primate vision, we hypothesize that action requires only current and predicted semantics and geometry, with appearance serving as a learning signal. We present SeGo-WAM, which represents appearance, semantics and geometry as RGB, DINOv3 and metric-depth latents in a shared video diffusion transformer with a dense, modality-routed mixture of experts. A visibility mask restricts the action expert to semantic and geometric streams, so appearance prediction serves only for training and is omitted at deployment without changing actions. Initialized from a pretrained video generator, SeGo-WAM is trained in a single stage without embodied action pretraining. Ablations show that exposing appearance to the action or removing appearance prediction degrades randomized-scene success. SeGo-WAM achieves 91.04% Easy and 55.20% Hard success on RoboTwin clean-to-random transfer, outperforming methods with additional pretraining, and reaches 99.3% on LIBERO and 79.70% (trial-weighted) on LIBERO-Plus. These results suggest that action does not need appearance: semantics and geometry suffice.

---


### 420. [Beyond Model Capacity: An Empirical Study of PPO for Portfolio Allocation](https://arxiv.org/abs/2611.35631)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Shun-Wen Lin, Mi-Yen Yeh, Wei-Pang Kao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A Mixture-of-Experts agent trained with PPO to allocate Taiwanese equities loses to buy-and-hold. This paper asks why, and tests four common explanations: undertraining, missing features, limited model capacity, and failure of the optimizer. Across 100 independently trained models, the policy shows no significant stock-selection advantage over random portfolios that trade as much as it does, while a simple momentum rule built from one of its own input features beats both at the same trading cost. Tuning the configuration until it is clearly better on validation does not significantly change how often it beats buy-and-hold on the test window. The same network, trained instead to imitate the momentum rule, beats buy-and-hold in most runs, so limited capacity does not explain the shortfall; because the rule was chosen knowing it worked on this window, this is a test of capacity, not a discovery. Scored under PPO's own training objective, a typical portfolio of 15 random stocks that is never traded outscores every family of trained networks, and PPO started from a good imitation policy lowers that objective instead of raising it. The results therefore point to optimization under the training objective as the open problem. Exploration noise alone lowers a good policy's objective before any learning step, by increasing trading. Neither of two pre-registered fixes prevents the collapse; one, which credits only the stocks actually traded, ends with a higher sampled objective than its paired baseline in seven of eight runs, a preliminary result on the training window. All stock panels are survivor sets, so absolute returns are optimistic.

---


### 421. [Luniris: A Support-Conditioned Multimodal Foundation Model for Lunar Remote Sensing](https://arxiv.org/abs/2611.35644)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Adam Ren, Yuxuan Li, Jinhan Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal lunar observations provide complementary information about surface morphology, composition, and physical properties, yet their coverage and effective spatial resolutions remain heterogeneous after spatial alignment. We propose Luniris, a lunar remote sensing foundation model that addresses both challenges through cross-modal masked pretraining. Evidence handles incomplete coverage by explicitly modeling hierarchical observation support to distinguish valid measurements from missing data and condition encoding, attention, and reconstruction target selection. Resolution-Supported Reconstruction (RSR) addresses resolution mismatch by adapting auxiliary supervision to the effective resolutions of targets and colocated valid visible observations, introducing coarser reconstruction constraints when the visible observations are coarser than the target. Evaluation on the Moonstone Benchmark and SomBench spans ten tasks covering classification, regression, segmentation, and detection. Luniris achieves the best performance among the evaluated models on multiple tasks and remains competitive across both benchmarks. Matched-data comparisons and component ablations further support the benefits of its pretraining design.

---


### 422. [Entity3R: An End-to-End Entity-Aware Geometric Foundation Model](https://arxiv.org/abs/2611.35909)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jinfeng Liu, Runsong Zhu, Wei Yin 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Class-agnostic 3D entity understanding aims to recover open-world entity identities with basic scene geometry from multi-view images or videos. Recent state-of-the-art methods built on instance-grounded geometric foundation models rely on hyperparameter-sensitive clustering to decode objects, which makes entity mask inference unreliable and costly. They also inherit the low native resolution of geometry transformers, limiting fine-grained entity perception. We present Entity3R, an end-to-end, entity-aware 3D/4D geometric foundation model. Entity3R extracts high-resolution geometry-instance representations with a dual-branch backbone, and decodes 3D/4D-consistent entity masks through learnable global object queries that interact with frame-level instance features. This design enables accurate and efficient 3D entity segmentation without post-hoc clustering. We further introduce a training-free, chunk-wise decoding strategy that allows Entity3R to decode more entities than its query budget and to process longer input sequences. To train Entity3R, we build EntityWorld, a large-scale corpus for joint geometry and instance learning, containing 360K sequences and 84.8M frames drawn from existing geometric datasets and newly collected photorealistic game data. Entity masklets are generated at scale by an automatic annotation pipeline. Trained on EntityWorld, Entity3R achieves state-of-the-art performance on both entity segmentation and geometric reconstruction benchmarks.

---


### 423. [Clay v1.5: An Open Sensor-Agnostic Earth Observation Foundation Model](https://arxiv.org/abs/2611.35966)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Bruno Sánchez-Andrade Nuño, Soumya Ranjan Mohanty, Daniel Wiesmann 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Earth observation imagery serves environmental, climate, and humanitarian work at global scale, but turning it into actionable insights often takes specialist pipelines and large amounts of compute. Foundation models aim to provide one reusable backbone generalizing across tasks. Clay v1.5 is an open (Apache-2.0), 311M-parameter ViT-L/8 masked autoencoder for Earth observation. It is conditioned on band wavelengths and ground sample distance (GSD), so one frozen checkpoint embeds optical and SAR band combinations across resolutions. It was pretrained on 72.1M 256x256 pixel chips from seven public collections (LINZ, NAIP, Sentinel-1/2, Landsat 8/9 L1 and L2, and MODIS). The Clay project released it in November 2024 without a technical report until this one. We document the released model and its two-stage training. We evaluate the model on 43 benchmarks (0.1-300 m GSD, 2-21 bands). We take classification scores from an independent leaderboard, run Clay v1.5's segmentation through the same harness, and run the tasks the leaderboard does not cover ourselves. General RGB backbones lead on RGB scenes. Multi-temporal Sentinel models lead on seasonal crop, land-cover, and tree-genus tasks, where Clay is weakest. Clay's median score on the leaderboard's 15 classification datasets is 98% of the best model, and its median over all 43 benchmarks is 94%. With a frozen linear probe, it leads two 0.1-1 m segmentation tasks, where models with multi-scale decoders score higher. We close with four lessons from two years of use, on decoders, readout and cross-sensor alignment, dimensionality reduction, and probe choice.

---


### 424. [RULix: A Synthetically Pretrained Foundation Model for Remaining Useful Life Prediction](https://arxiv.org/abs/2611.36076)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Felix Saretzky, Andreas Pauly, Thomas Engel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Maintaining manufacturing machines is costly and hard to schedule: operators must reserve a maintenance window, procure replacement parts, and decide which machine to service first. Data-driven remaining-useful-life (RUL) estimation predicts when a machine will fail and enables planning ahead, yet it requires run-to-failure histories that production assets rarely provide. Preventive maintenance truncates degradation before failure, and industrial fleets are small, so labeled degradation data remain scarce at any single site. Recent studies therefore repurpose time-series foundation models for prognostics, while pretraining on degradation processes remains largely unexplored. This paper presents RULix, a prognostic foundation model pretrained exclusively on synthetic run-to-failure data. A synthetic prior generates sensor data from degradation processes based on stochastic differential equations (SDEs) and observed through structural causal graphs unrolled over time. An extended long short-term memory (xLSTM) encoder embeds sliding sensor windows in a latent space that represents machine dynamics, from which we predict the machine's health state, degradation dynamics, and RUL. The pretrained model is evaluated without fine-tuning on nine run-to-failure benchmarks, including the C-MAPSS turbofan benchmarks, and outperforms trained models when only two to four run-to-failure units are available. The approach is a step toward prognostic foundation models for assets with few recorded failure histories.

---


### 425. [Reconsolidatable Streaming 3D Reconstruction](https://arxiv.org/abs/2611.36099)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Yihang Chen, Lin-Zhuo Chen, Jian Gao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In this work, we enhance LingBot-Map with a reconsolidation mechanism, yielding LingBot-Map 2.0. Underlying this design is the observation that popular streaming reconstruction systems process each frame in a single pass, which often causes errors to accumulate over time. Instead, we adopt a hierarchical strategy in which the lower layers inherit the streaming capability of LingBot-Map, while the upper layers can switch between a streaming mode and a reconsolidation mode. The two modes share identical weights and differ only in the use of causal versus bidirectional attention. As a result, reconsolidation can be triggered at any time step, upon which the upper layers jointly re-process all selected keyframes and update the KV cache with the refined results, ensuring that subsequent streaming steps always benefit from the most up-to-date context. This capability, termed Geometric Context Reconsolidation (GCR), makes drift correction a native part of the model design, obviating the need for offline refinement. Alongside GCR, we also strengthen the base model of LingBot-Map 2.0, which outperforms existing streaming reconstruction counterparts across nine settings on seven datasets. Notably, our proposed feed-forward reconsolidation alone, without iterative optimization or an external back-end, suffices to lift LingBot-Map 2.0 above loop-closure-equipped streaming methods and offline models on most benchmarks.

---


### 426. [Effects of Structural Reward Shaping on Biophysical Properties in RL-Trained Plasmid Generators](https://arxiv.org/abs/2611.36185)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** McClain Thiel, Angus G. Cunningham, Chris P. Barnes  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We compare the efficacy and distributional effects of supervised fine-tuning (SFT) and reinforcement learning (RL) post-training for PlasmidGPT, a foundation model for whole-plasmid generation, using Group Relative Policy Optimization (GRPO) for the RL model. Using a biologically motivated reward function encoding functional annotations, length constraints, and repeat penalties, the RL model achieves a 71.6% quality-control pass rate across 8 prompts on 4,000 sequences, compared to 4.3% for the pretrained baseline and 11.0% for SFT. A five-model reward ablation identifies the cassette arrangement bonus, which rewards correct promoter->CDS->terminator ordering, as the critical reward component. Rejection-sampling baselines indicate that the gain is not recovered by sampling up to $K=64$ candidates from the base model (54.5%), while matching single-sample RL requires $16\times$ more rejection samples from SFT.
Beyond directly optimized features, RL-generated sequences converge toward real plasmid distributions in 3-mer composition and minimum free energy density, neither of which is directly optimized by the reward function. Minimum free energy density independently converges to the real-plasmid regime under both SFT and RL despite these being parallel post-training paths. On 29 curated non-Addgene held-out plasmids, RL improves per-token continuation log-likelihood over the pretrained baseline on all 29 sequences (mean $\Delta = +0.83$ nats), though SFT achieves higher predictive log-likelihood ($-7.35$ vs. $-8.16$ nats).

---


### 427. [DAMi: RL Fine-Tuning of the MiAD Crystal Diffusion Model](https://arxiv.org/abs/2611.36383)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Andrei Nazarov, Maksim Nakhodnov, Nikita Morozov 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Crystal discovery requires a generator to produce stable structures while continuing to sample distinct candidates. We introduce DAMi, a reinforcement learning approach to fine-tuning the pretrained MiAD crystal diffusion model with a stability reward derived from CHGNet energies. We adapt diffusion policy optimization with KL regularization (DPOK) and relative trajectory balance (RTB) to MiAD by evaluating denoising transitions for the lattice, periodic fractional coordinates, and atom types. Because the fraction of stable, unique, and novel (SUN) crystals depends on the generation budget, we evaluate checkpoints at multiple finite budgets rather than a single draw count. RTB fine-tuned MIAD achieves the highest SUN rates in this comparison at 10k and 100k draws, reaching 15.55% and 10.32%, respectively, compared with 15.05% and 7.70% for Chemeleon2-GRPO.

---


### 428. [Borrowed Models & Synthetic Pre-Training: Efficient Alternatives to Domain-Specific Foundation Models](https://arxiv.org/abs/2611.36663)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jianhao Wu, Vinicius Mikuni, Benjamin Nachman 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large-scale pre-trained foundation models can facilitate the process of training task-specific models in scientific research, but many downstream tasks still lack a suitable in-domain foundation model. In these settings, possible strategies include 1) borrowing large foundation models trained on billions of physics examples from another domain or 2) pre-training lightweight models using several thousand examples of cheaply-generated synthetic data designed to approximately reflect the target domain. We assess these two strategies on an astrophysical regression task and a cosmological regression task. We find that when fine-tuning datasets are very limited ($\lesssim\hspace{-0.3em}100$ or fewer samples), both of these strategies can outperform training from scratch. The astrophysical task generally benefits more from the large-scale out-of-domain physics foundation models as a backbone, while the cosmological task benefits more from the lightweight synthetic pre-trainings.

---


### 429. [Benchmarking EEG Foundation Models for Decoding Alzheimer's Disease-Relevant Neural Dynamics](https://arxiv.org/abs/2611.36759)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Konstantinos Barmpas, Na Lee, Yannis Panagakis 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Early detection and measurement of Alzheimer's disease (AD) has the potential to delay disease progression, yet existing fluid-based and imaging diagnostic and monitoring approaches are often costly and typically used only after clinical symptoms appear. Electroencephalography (EEG) offers a low-cost, non-invasive and portable alternative, but substantial inter-subject variability has limited its potential as a practical screening tool. EEG foundation models (EEG-FMs), pre-trained on large-scale unlabeled datasets, offer the prospect of learning representations that generalize across individuals. However, their effectiveness on AD-related tasks remains largely unexplored. In this work, we benchmark six state-of-the-art EEG-FMs against a deep learning model trained from scratch. Using a minimal preprocessing pipeline and subject-independent cross-validation, we evaluate model performance across four levels of difficulty: basic brain states (eyes open/closed), AD detection (classification between AD and control), AD-relevant cognitive task dynamics (executive function, attention and short-term/working memory) and subtle pre-symptomatic genetic risk associated with the ApoE-{\epsilon}4 allele. We consider both full fine-tuning and head-only settings. Several EEG-FMs recover brain states and working-memory load, demonstrating strong transferability. Several models also retain these representations under head-only training. In contrast, prediction of genetic risk remains at chance level across all evaluated models. These findings establish that EEG-FMs can capture AD-relevant functional and pathological signals across unseen individuals and support their further evaluation as scalable biomarkers of AD diagnosis and disease progression in early-stage AD trials.

---


### 430. [Scaling Context Down for On-Device Tabular Foundation Models](https://arxiv.org/abs/2611.36830)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Shuting Luo, Henry Xiao, Luiz Pizzato 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tabular foundation models (TFMs) make predictions through in-context learning by conditioning on labelled examples supplied at inference time. Processing this context can strain compute and memory on constrained devices. We ask whether a TFM needs its full context, or whether a small fraction can retain most predictive performance. We evaluate three pretrained TFMs (TabPFN v2.6, TabPFN v3, and TabICL v2) on 32 TabArena classification tasks. Reducing the context to 128 examples keeps a majority of model-task evaluations within five AUC percentage points of full context, using less than 2% of the full context for the median task. The three models agree strongly on which tasks are most sensitive. We profile these 128-example runs on a MacBook Air M2 (24GB). All complete, while 12 full-context runs hit memory or time limits. For TabICL v2, among completed comparisons, the reduced context runs faster, in only 14.4% of the full-context time and 32.1% of its peak memory (medians). These results reframe deployment from how much context a model can accept to how much a task needs, while motivating the next question of which examples are worth retaining.

---


### 431. [DefenseComposer: Knowledge-Guided Defense Stacking Against Indirect Prompt Injection](https://arxiv.org/abs/2611.37071)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Jiahe Chen, Mengdi Li, Junjie Huang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Production large language model (LLM) agent systems increasingly combine multiple defenses to mitigate indirect prompt injection (IPI). These defenses may inspect untrusted text, restrict tool use, or sanitize tool outputs. However, existing defenses are predominantly designed and evaluated in isolation, leaving their behavior under composition poorly understood. In a defense stack, upstream defenses can alter the context or tools available to downstream checks, so a low attack success rate (ASR) can simply be a side effect of broken normal execution. Constructing reliable defense composition therefore requires identifying why compositional failures occur and how to repair them. In this paper, we present DefenseComposer to measure the effects of defense stacking and identify interactions that disrupt agent tasks. We implement 13 representative defenses and evaluate 66 single- and multi-defense stacks on 26,000+ agent trajectories. Auditing failed execution traces reveals three failure modes due to improperly stacked defenses: cross-defense information loss, incompatible execution order, and over-broad mitigation scopes. We design targeted manual repairs to resolve these conflicts and distill our findings into reusable rules for an automated stack-selection and repair workflow. On stacks containing previously unseen defenses, this knowledge-guided workflow improves task completion by 15.3% over baselines even under IPI attack, with 0.0% ASR. Our work provides empirical findings and actionable knowledge to guide effective defense stacking against IPI in LLM agents.

---


### 432. [TabDivER: A Diversity-Enhanced Retrieval Framework for Tabular Foundation Models](https://arxiv.org/abs/2611.37302)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Haotian Gu, Hao Liu, Jiaying Ma 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Tabular data is one of the most ubiquitous sources of information worldwide, spanning a broad spectrum of domains. The inherent heterogeneity makes generalizing across tables a fundamental bottleneck that has significantly hindered the development of Tabular Foundation Models (TFMs). Recently, in-context learning (ICL) has emerged as a promising solution for TFMs, leveraging a small set of contextual samples to facilitate cross-table inference. Existing ICL-based TFMs generally follow two distinct implementation paradigms: retrieval-augmented models and non-retrieval models. However, both paradigms suffer from extremely severe inherent limitations: retrieval-augmented models become overly reliant on highly homogeneous contexts, while non-retrieval models process the full context indiscriminately. Consequently, the inference pipeline becomes entangled with either informational redundancy or semantic noise. The overall performance of ICL-based TFMs remains critically constrained by the quality of context. To address these challenges, we propose TabDivER, a plug-and-play diversity-enhanced retrieval framework. Specifically, it first constructs a geometry-preserving retrieval space and builds an efficient index for fast candidate retrieval. It then reranks the candidates with a tabular-specific diversity-adaptive component, balancing query similarity with contextual diversity, thereby mitigating distributional bias in the context. Extensive experiments on four established TFMs across three benchmarks (CC18 with 72 tasks, CTR23 with 30 tasks, and Reg_num with 16 tasks) demonstrate that TabDivER consistently improves TFMs' performance on both classification and regression tasks.

---


### 433. [Promises & Perils of EEG Foundation Models: On the Role of Pretraining](https://arxiv.org/abs/2611.37346)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Tom Maye-Lasserre, Van-Tam Nguyen, Nikola Simidjievski  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Foundation models for electroencephalography (EEG) typically rely on masked prediction, with the promise that pretraining on large unlabeled collections yields general-purpose representations. Yet published evaluations rarely isolate what pretraining itself contributes, leaving open whether reported gains come from representations learned from unlabeled EEG or from the encoder and adaptation protocol. We ask what pretraining contributes, whether its benefits are task-dependent, and whether the pretext task is aligned with all downstream tasks or only with some. Across 23 published encoder configurations and 34 datasets, evaluated with frozen weights, we find that pretraining gains are uneven: substantial for sleep staging and clinical EEG, but small or absent for motor imagery and event-related potentials, and almost entirely diminished once classifiers also receive handcrafted spectral and covariance features. To understand why, we pretrain encoders on transformed EEG that preserves only selected statistics of the original signals. Transformations retaining spectra and cross-spectra alone reproduce the benefits of original EEG pretraining, and published encoders keep their gains when they read such signals; yet the same transformation substantially impairs supervised motor-imagery and ERP decoding. Finally, adding a supervised term to reconstruction shows these representations to be learnable from the same data at negligible cost to the pretext objective; but removing supervision erodes most of the acquired decoding gains with little change in reconstruction loss. In the configurations studied, good reconstruction therefore does not assure the acquisition or retention of representations useful for motor-imagery and ERP decoding. These findings highlight objective-task alignment as a central challenge for EEG pretraining, motivating objectives better aligned with downstream tasks.

---


### 434. [Solver-as-Teacher: Solver-Guided On-Policy Post-Training Framework for PDE Foundation Models](https://arxiv.org/abs/2611.37497)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Hao Wei, Shangzhe Li, Nils Thuerey  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> PDE foundation models (PDE-FMs) promise general-purpose surrogate simulation, yet deploying a pretrained model to a new physical regime inevitably introduces distribution mismatch, demanding task-specific post-training. The dominant approach, supervised fine-tuning (SFT), is fundamentally off-policy: the model trains on pre-generated states but is evaluated autoregressively on its own. In chaotic regimes, this mismatch is catastrophic as per-step errors compound exponentially along the Lyapunov spectrum, and exact pointwise trajectory matching beyond the predictability horizon becomes an ill-posed training signal. To resolve this, we introduce Solver-as-Teacher (SaT), an on-policy post-training framework for PDE-FMs. During training, the student rolls out autoregressively; a numerical solver branches multi-step correction targets from each student-visited state; and the student is updated against these solver corrections, learning to correct its own rollout dynamics. We instantiate SaT in a unified post-training suite with SFT, physics-informed temporal alignment, and learned-teacher on-policy distillation. Across seven 2D/3D PDE benchmarks and six pretrained PDE-FMs, SaT variants achieve the lowest 50-step rollout RMSE in 23 of 24 in-distribution model-task pairs. The best SaT variant reduces RMSE over SFT up to 90.0%, and SaT gives the lowest RMSE on all seven OOD parameter-shift benchmarks. Code is available at this https URL.

---


### 435. [Collaborative Forcing: eRank-Guided Burst Scheduling for Autoregressive Video Generation](https://arxiv.org/abs/2611.37541)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Zirui Lang, Xijun Wang, Wenbiao Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Collaborative Forcing is a training-free framework that coordinates a smaller Draft and a larger Target for autoregressive video generation. RankPulse detects relative drops in the effective rank of Draft features and schedules later Target bursts within a fixed budget. StateBridge reuses Draft's native KV cache and incorporates missing Target outputs. FuseStep combines that prefill with the first resumed denoising step. On one H200 per video, we pair Krea Realtime 14B with Self-Forcing, Rolling Forcing, and LongLive at 15 and 30 seconds. The original 128-prompt, three-seed evaluation yields 1.84-2.21x speedups over pure Target through video encoding. Rolling Forcing at 15 seconds gains 1.35 VBench points at 1.88x speedup. A later 384-pair LongLive 15-second rerun yields 1.79x speedup and scores 2.79 points below Target.

---


### 436. [Spatial Generalization of Satellite Image Time Series Foundation Models: Role of Auxiliary Variables as Inputs or Targets in Vegetation Type Mapping](https://arxiv.org/abs/2611.37724)

> ⚠️ **待复核**：规则检测到弱相关信号，暂并入大模型章节。

**<font color=#1a73e8>作者：</font>** Sarah Brood, Iris Dumeur, Jérémy Anger 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large-scale tree species and crop type mapping is strongly limited by the scarcity of labeled data. Foundation models (FMs) for Satellite Image Time Series (SITS) offer new opportunities by providing easy-to-use representations. However, whether these representations generalize geographically well enough for large-scale vegetation map production has not been sufficiently evaluated. In addition, a growing number of models integrate auxiliary variables, which could partly inform them about intra-class spatial variability, yet their use as inputs and as pre-training targets has rarely been compared. In this study, we introduce a benchmark that assesses spatial generalization over Europe on crop type and tree species mapping, and covers 18 transfers between spatial domains. On this benchmark, we first compare four existing SITS FMs in a realistic spatial generalization setting, where the pre-trained encoders are kept frozen. Second, we propose SEMIS, a reference backbone used to evaluate the integration of auxiliary variables as inputs or as pre-training targets. Our results show that all models exhibit a large performance drop when tested on an unseen region and that, for crop types, this drop increases with the distance between regions. They also suggest that auxiliary variables used as inputs tend to give the best in-domain scores, whereas, when used as pretraining targets, they tend to give the best cross-domain scores. However, our in-depth analysis shows that these results vary with the auxiliary variables used and with the pair of source and target regions considered.

---


> [!TIP]
> 当前位于：**401-436**（第 9/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | **401-436**

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
