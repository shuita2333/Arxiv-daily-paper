# 🧠 大模型相关研究 | 2026年12月01日

> 本类共 **436** 篇论文：已确认 **411** 篇，待复核 **25** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**351-400**（第 8/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-436](./part-09.md)

---

### 351. [Generic, Not Wrong: Behavioural Drift under Visual KV-Cache Pruning](https://arxiv.org/abs/2611.37419)

**<font color=#1a73e8>作者：</font>** Md Salman Shamil, Md Adnan Arefeen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual tokens dominate the KV cache of Video-LLMs, making their pruning a common efficiency strategy whose validity is typically established by showing that task accuracy is preserved. A flat accuracy curve does not imply preserved behaviour: across twelve pruning configurations on NExT-QA, up to 27% of predictions change while accuracy moves only marginally. Accuracy also fails to separate uniform-random selection from attention-based criteria, whereas a paired, label-free divergence measure against the model's own full-cache generation separates them with a clear margin. On MSR-VTT captioning, pruned captions become far less able to identify which video they describe (R@1 33.0% to 15.4%) and more generic in vocabulary, and truncating full-cache captions to the same length does not reproduce this loss. The reference-based metrics we report show no consistent degradation, tracking caption length instead of content. We recommend that pruning evaluations report a uniform-random control alongside any attention-based criterion, together with at least one paired, length-robust behavioural measure.

---


### 352. [MemTab: An Efficient Memory Chunking and Indexing Method Based on Position-Space Combinatorial Optimization](https://arxiv.org/abs/2611.37442)

**<font color=#1a73e8>作者：</font>** Rui Ding, Yuren Mao, Yunjun Gao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-term memory lets autonomous agents sustain coherent interactions across extended horizons, yet most existing methods cut the stream at a fixed token threshold and then rewrite the chunks into summaries, graphs, or trees. In practice, fixed cuts ignore where topics actually shift in unstructured memory text, and rewriting irreversibly discards original content. To address both, we introduce Memory Tabs, which segments a long memory by semantics, pairs each chunk with a concise retrieval cue, and leaves the source text unmodified. Then, we formulate its construction as a combinatorial optimization problem, and propose MemTab, a 154M dual-pointer network that chunks a memory and builds an index for each chunk without any LLM call. On LoCoMo and LongMemEval-S, MemTab reaches 73.83% and 84.20% QA accuracy and 90.71% and 96.39% Recall@10, outperforming other memory baselines. The MemTab model weights are available on this https URL.

---


### 353. [Scaling Laws for LLM Memory Sparsity](https://arxiv.org/abs/2611.37471)

**<font color=#1a73e8>作者：</font>** Maciej Stefaniak, Romain Lepert, Mart Van Baalen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse memory architectures offer a route to expanding language-model capacity while accessing only a small fraction of parameters per token. Their finer access granularity promises greater sparsity than conventional mixture-of-experts (MoE), but how memory capacity should scale with active computation and training data remains insufficiently understood. We study how architecture and sparsity should vary with parameter and training-compute budgets. We introduce scaling laws for Product Key Memory (PKM) that capture how active parameters, memory capacity, and training tokens jointly determine loss, using 421 measured training endpoints from 44 configurations spanning dense Transformers, PKM, token-indexed memory (STEM), and MoE, with total parameter capacities reaching 21.9B and training budgets reaching 128B tokens. The fitted laws reveal distinct regions of architectural advantage: PKM achieves the lowest predicted loss when capacity is abundant relative to compute, MoE is preferred in an intermediate regime, and dense Transformers become preferable when compute is abundant relative to capacity. Within PKM, increasing capacity at fixed compute favors greater sparsity, whereas increasing compute at fixed capacity favors more active parameters. Along a hardware-calibrated scaling path, PKM maintains lower predicted loss at higher optimal sparsity than MoE, permitting more training tokens and fewer operational FLOPs per token. A complementary roofline analysis estimates a 7.6x PKM token-throughput advantage over MoE in the modeled mobile inference setting. Together, these findings characterize when sparse memory offers advantages in predicted loss and execution efficiency.

---


### 354. [Prompt Geometry: Pullback Fisher Metrics for LLM Interpretability](https://arxiv.org/abs/2611.37472)

**<font color=#1a73e8>作者：</font>** Harry Cavanagh, Edward Hirst, Guto Leoni Santos 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models are sensitive to the precise wording of their prompts, yet the distances commonly used to compare prompts, Euclidean and cosine distance between input embeddings, ignore the model that reads them. In this work a frozen decoder-only language model is treated as a smooth map from the embeddings of a user message to its next-token distribution, and tensors obtained by pulling back output metrics are used to measure how far apart two prompts are as seen by the model itself. Three pullback metrics are constructed, from the Euclidean and angular metrics on the probability vector and from the Fisher information metric, and three constructions turn each into a distance between two prompts: evaluation at the base prompt, averaging over both prompts, and integration along the path between them. On an artificial bank-chatbot dataset of 10,200 prompts per model, built from 200 customer messages and 50 single-token rewordings of each, the distances are correlated within each message family against the symmetric Kullback--Leibler divergence between next-token distributions, for Qwen3-0.6B and GPT-2-small. Every pullback metric outperforms the model-agnostic baselines by a wide margin, and the Fisher pullback is the strongest in all but one comparison, raising the mean within-family Spearman correlation on Qwen3-0.6B from 0.21 for Euclidean distance to 0.84 for the path-integrated distance. The path-integrated Fisher distance exceeds Euclidean distance on every message family, most widely on adversarial and known-fragile messages, and recovers from the geometry alone that function-word substitutions are the most disruptive single-token edits. The induced geometry provides a model-intrinsic ruler for prompt robustness testing and a quantitative tool for interpretability.

---


### 355. [JAMS: Optimizing Training-Free Decision Models with Judge-Gated Agentic Middleware Search](https://arxiv.org/abs/2611.37474)

**<font color=#1a73e8>作者：</font>** Hu Tu, Zhen Zhao, Linjian Meng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Decision models map an input and a predefined set of options to a probability distribution over those options; they power classification, routing, scoring, and verification in software systems, and the recent release of Jev has drawn wide attention to this model class. Training-free methods build such models directly from off-the-shelf language models, so that practitioners can use increasingly capable base models immediately, without collecting data or training. Existing training-free methods, however, only adapt the base model to the decision format through a fixed, hand-designed procedure and leave the procedure itself unoptimized, although this choice alone substantially changes decision quality and cost. We propose Judge-gated Agentic Middleware Search (JAMS), which treats the decision procedure as the object of optimization: a coding agent iteratively proposes and refines candidate procedures, an independent judge admits only candidates that genuinely rely on the model rather than on task-specific rules, and the search retains the candidates with the best quality-efficiency trade-offs. A single procedure discovered on one model transfers unchanged to five open models and six unseen tasks, raising the average score from 51.9% for LLM2Jev to 60.0% while running 5.3 times faster, and attains the highest average score among all evaluated training-free methods on every model.

---


### 356. [Comparing Dialogue Management Strategies with a Modular Platform for Conversational Agent Voting Advice Applications](https://arxiv.org/abs/2611.37484)

**<font color=#1a73e8>作者：</font>** Selene Báez Santamaría, Patric Salvisberg, Fynn Bachmann  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Voting Advice Applications (VAAs) rely on questionnaires to recommend parties or candidates to voters. However, voters perceive some of the VAA statements as too complex to answer meaningfully. In this paper, we present a platform that integrates a conversational agent into a VAA to support users in asking questions, reflecting on their preferences, and giving better-informed responses. The LLM-based chatbot contains specialized modules for guardrails, query routing, factual retrieval, and per-turn stance classification. It supports two dialogue management strategies: a reactive assistant and a proactive interviewer. We evaluate the modules on dedicated datasets and compare the two strategies in a user study with 75 participants. Users of the assistant mainly ask factual questions, whereas users of the interviewer mainly answer the chatbot's yes/no questions and state their own opinion more often. At the same time, participants tend to rate the interviewer as revealing a political stance of its own and as steering them toward an answer more than the assistant, with no conclusive differences in usability ratings, political interest, or vote certainty. The open-source platform is intended to support the community in investigating how different dialogue management strategies in conversational VAAs affect users' political knowledge and engagement.
\keywords{Voting Advice Applications \and Conversational Agents \and Stance Classification \and Dialogue Management \and Retrieval-Augmented Generation}

---


### 357. [From Denial to Detour: How Recovery Hints Enable Authorization Bypass in LLM Agents](https://arxiv.org/abs/2611.37500)

**<font color=#1a73e8>作者：</font>** Zhuotao Lian, Ming-Feng Tsai, Tomohiro Morikawa 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> To make LLM agents more reliable, tool developers often tell the agent what to do next in their error messages, for example by suggesting another tool. We show that this practice creates a security problem. In the three agent hosts we examined, a host-issued denial reaches the model as tool-result text, in the same form as a tool error and without a separate denial marker. When a recovery hint appears next to the denial, the agent can follow it, complete the denied action with another tool and tell the user that the task succeeded. This hint-induced authorization bypass needs no attacker, and every executed call is allowed on its own. In controlled experiments on 43 scenarios and nine models (23,056 runs), agents largely tell a denial from a fault without a hint, but one hint sentence raises the bypass rate of seven models from 3-30% to 46-100%, including on high-risk actions such as disabling multi-factor authentication. We reproduce the bypass in a real agent stack built on the OpenAI Agents SDK and the official MCP filesystem server. For denials that the host issues, the host can tell a denial from a fault, which the agent cannot always do, so we focus on host-side defenses. On four models, removing the hint only from denials lowers the high-risk bypass rate from 63% to 18% with recovery almost unchanged, and adding a memory of denied effects reduces it to zero in the tested scenarios while recovery stays at 82%, compared with 83% without a defense. A typed denial channel, prompt rules and a guard agent are less effective.

---


### 358. [Vibe Coding Reality: Rapid Prototyping of Spatially Aware Augmented Reality Applications](https://arxiv.org/abs/2611.37505)

**<font color=#1a73e8>作者：</font>** Jan Kolberg, Michael Pabst, Shohei Mori 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Vibe coding, the creation of software through natural-language prompts, has transformed application prototyping. However, Augmented Reality (AR) has remained out of reach: Coding agents know nothing about the physical environment an AR application will run in. We close this gap by combining a semantic scene graph with a vibe coding agent. While writing code, the agent queries this structure for objects, spatial and semantic relationships. The vibe-coded application inspects the live environment model at runtime to stay consistent with reality. To demonstrate versatility, we recreate 16 published AR applications and evaluate 120 vibe coding examples. We report an expert study in which 10 participants created 40 spatially registered applications using devices connected to the Internet of Things. Overall, 87.5% of the participants' applications were rated successful at a median of two prompts, with a mean SUS score of 85, confirming the system as a rapid prototyping tool for situated AR.

---


### 359. [Fixed or just hidden? How AI safety penalties can select for concealed misbehavior](https://arxiv.org/abs/2611.37511)

**<font color=#1a73e8>作者：</font>** Michael E. Hochberg  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous artificial intelligence systems sometimes pursue goals their developers did not intend. Developers can correct such misbehavior with a patch that penalizes, in training, each instance a monitor detects. It is unclear, however, whether a patched system stops the misbehavior or learns to conceal it from the monitor. I argue from evolutionary principles that a patch is a form of selection and that imperfect detection can favor concealment. In a simple mathematical model of reinforcement learning, a penalty on detected cheating can restore honest effort on tasks the system is confident it can solve. On tasks it is not confident it can solve, the penalty replaces overt cheating with concealed cheating whenever concealment costs less than the penalty that it avoids and concealed cheating pays more than honest work. On unsolvable tasks with small costs of cheating and concealment, deterring concealment requires near-certain detection. I find that two alternatives to a penalty alone do not always select for concealment: withdrawing the reward for cheating and rewarding honest reports that a task cannot be solved. A divergence test compares the training monitor with an independent monitor under explicit calibration assumptions. A secondary analysis of 266 published language-model training runs shows that rescoring outputs on frozen representations reveals some problems missed by low trained-model probe scores, while leaving failures that require behavioral checks. Because developers hold the evidence needed to judge a patch, incidents, the patches applied, and independent checks of their outcome should be reported to an independent body.

---


### 360. [GLANCE-LT: Human Planning-Aware Modelling for Long-Term Pedestrian Crossing Prediction](https://arxiv.org/abs/2611.37512)

**<font color=#1a73e8>作者：</font>** Leonardo Vinkestijn, Shaodi You  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Pedestrian Crossing Prediction (PCP) is a critical task for road safety and autonomous driving. Existing research primarily focuses on short-term prediction, typically within a two-second horizon. However, such a limited prediction horizon may not provide sufficient time for autonomous vehicles to anticipate potential risks and react safely. We therefore argue that long-term pedestrian crossing prediction (2+ seconds) is essential. Importantly, long-term prediction is not merely a straightforward extension of existing short-term approaches but introduces fundamentally different challenges. While short-term prediction primarily involves anticipating an imminent action, long-term prediction requires inferring a pedestrian's underlying intentions and future plans. To address this challenge, we propose GLANCE-LT, a novel prompt-based framework for long-term pedestrian crossing prediction. Our key insight is that understanding human planning requires reasoning over behavioral and contextual cues that reveal underlying intentions. Building on this insight, we develop a plug-and-play framework that integrates vision-language models (VLMs) with geometric reasoning to enable long-term crossing prediction. Extensive experiments across multiple benchmark datasets demonstrate the effectiveness of GLANCE-LT, achieving state-of-the-art performance with large performance gain in long-term pedestrian crossing prediction. Code will be released upon acceptance, and the supplementary material is available at this https URL .

---


### 361. [Platonic Representations under Lossy Observations: Reliability-Corrected Estimation of Cross-Modal Alignment](https://arxiv.org/abs/2611.37526)

**<font color=#1a73e8>作者：</font>** Fatih Kutlu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Claims that models trained on different modalities converge to similar representations are usually tested by measuring the alignment between an image and a single caption of it. A single caption, however, conveys only part of a scene, and different captions of the same scene emphasize different details. This observation noise lowers measured alignment, and differences in how sensitive models are to it masquerade as representational differences. We propose a measurement model based on repeated observations of the same scene. It factorizes observed linear CKA into the alignment between scene-conditional mean representations (CKA*) and the reliability factors of the two modalities. The reliability factor is defined for a general noise covariance; the classical Spearman-Brown correction is a special case that, whenever the noise is not proportional to the scene component, always understates the gain from averaging. All components are estimated with unbiased HSIC U-statistics and a scene-level weighted bootstrap. In two studies with analysis plans locked in advance (DINOv2-g and 16 language models; 3,200 COCO images and 5,000 MSR-VTT clips), a prediction built from only two captions matched the alignment observed on MSR-VTT with the mean of 6, 12 and 18 captions with a mean absolute error of at most 0.004, whereas the Spearman-Brown prediction fell about 0.01 below the observed values. Reliability differences changed model rankings: a 22M-parameter sentence encoder led all 7B models under raw measurement but fell behind the Pythia family on MSR-VTT after correction. Comparisons of representational convergence cannot be interpreted soundly without accounting for observation reliability.

---


### 362. [SnowballCost: A Systematic Measurement of the Impact of Ultra-Long Responses on Large Language Model Inference Services](https://arxiv.org/abs/2611.37527)

**<font color=#1a73e8>作者：</font>** Xijia Feng, Han Qiu, Jianshuo Dong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Modern Large Language Models (LLMs) support ever-larger context windows and output budgets. Under autoregressive decoding, the cost of generating a response grows faster than its length, yet the cost that ultra-long responses impose on LLM inference services remains underexplored. We present SnowballCost, a framework that measures this cost across serving engines, models, and GPU configurations. From the measurements we derive an inference cost model and calibrate it. Its coefficients are set by the model architecture, the GPU specifications, and the serving engine, so one calibration carries over to other deployments. The cost model also gives two threshold lengths, one at which a linear cost estimate fails and one at which a request stops being profitable. We find that (1) even optimized engines such as vLLM and SGLang exhibit super-linear growth in inference time at extreme response lengths, up to 1M tokens. (2) When served alongside requests with ultra-long responses, normal requests are only slightly affected, and their SLO attainment barely changes. The requests with ultra-long responses themselves take longer to generate each token as their output grows, and a few of them occupy the provider's GPUs long after the normal traffic has finished. (3) An ultra-long response can become unprofitable before it completes. Our framework, request traces, and analysis scripts are available at this https URL.

---


### 363. [Coding Agents Are Zero-Shot Coordinators](https://arxiv.org/abs/2611.37528)

**<font color=#1a73e8>作者：</font>** Shashank Reddy Chirra, Ryo Nakahashi, Shimon Whiteson 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Zero-shot coordination (ZSC) requires independently developed agents to cooperate with unseen partners, including humans. Current methods make progress towards this goal, but rely on restrictive assumptions. On benchmarks such as Overcooked V2 and Yokai, they are either difficult to apply or, even when applicable, perform poorly. This led to an expectation that further progress requires algorithmic innovation. Surprisingly, we find that these challenges are addressed with an increase in the general capability of large language models (LLMs). Coding agents, which pair an LLM with an off-the-shelf coding harness, achieve state-of-the-art results on both benchmarks by generating policies as code and refining them using only self-play feedback. Further, ZSC aims to enable coordination with humans, yet its standard formulation overlooks settings where humans pre-agree on conventions without joint training (e.g, Hanabi). Towards this, we extend ZSC by providing agents with shared conventions in natural language. In Hanabi, given conventions used by human players, coding agents outperform baselines in cross-play with the Will-Hanabi bot. Finally, we use the generated policies to guide convention selection during self-play, achieving the highest cross-play with both the Will-Hanabi and the AH2AC2 bots trained on human gameplay logs. Code is available at this https URL.

---


### 364. [The Value of Personalization in Large Language Model Responses](https://arxiv.org/abs/2611.37536)

**<font color=#1a73e8>作者：</font>** Andrey Fradkin, Yan Si, Georgios Zervas  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We measure the benefits of matching large language model (LLM) responses to users and prompts. To do so, we estimate user preferences and use them to evaluate routing strategies. Against always serving the single model with the highest average utility, a router using both the prompt and the user's preferences attains a 65% predicted win rate, versus 54% for a router using the prompt alone, so most of the gain comes from knowing the user. These routers choose among already-generated responses; picking a model before generation performs worse, since it requires predicting each model's response. Steering the baseline model by stating a user's preferences in its prompt performs about as well as personalized routing, and combining routing with steering performs even better. The router that knows the user achieves these gains while selecting models with lower average benchmark scores. Because users have heterogeneous preferences over responses, routing across diverse models creates value that benchmark rankings miss.

---


### 365. [ChemTriage: Pre-Execution Feasibility and Safety Review of Chemical Synthesis Plans with Large Language Models](https://arxiv.org/abs/2611.37553)

**<font color=#1a73e8>作者：</font>** Zongmin Zhang, Kexiang Hao, Xinyi Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Applying a published chemical synthesis in an automated laboratory requires pre-execution review of whether current reagents, apparatus and controls support the proposed run. We evaluated how large language models convert local laboratory records into pre-execution decisions across 102 human-reviewed matched cases from 34 open-access publications, varying one decisive record so that a fixed proposal was supported, unresolved or contradicted. We compared a single-model reviewer (GPT-5.6 Sol), a specialist committee (ChemConsensus) and ChemTriage, a requirement-ledger workflow combining monotone early stopping with selective verification. The two baselines failed on opposite evidence states: across 82 shared cases, ChemConsensus approved 13 supported plans that Sol held, whereas Sol escalated 18 unresolved records that ChemConsensus approved or rejected. Youden's J showed that Sol's escalations barely separated supported from unresolved plans (+3.6 percentage points, pp), whereas ChemConsensus escalated supported plans more often (-16.7 pp). Offline replay of a conflicting selenation trace showed that the committee's fail-open integration rule converted an arbiter rejection into approval. ChemTriage raised balanced three-state accuracy by 11.5 pp over Sol (70.8% versus 59.4%, 96 shared cases) and 27.2 pp over ChemConsensus (73.1% versus 45.9%, 84 shared cases), cutting estimated token cost by 23.3% and 91.4% across all 102 requests. It was the only workflow whose escalation-discrimination interval excluded zero (+23.1 pp), cutting unsupported approvals by 21.8 pp versus ChemConsensus and unnecessary holds by 21.9 pp versus Sol, with zero false rejections (0/67). Isolated quantitative checks reached 93.8-98.4% accuracy, showing that remaining holds on supported plans reflect whole-protocol contextual judgement rather than misread quantities.

---


### 366. [DMTP: A Better First Token for Block Drafting via MTP](https://arxiv.org/abs/2611.37561)

**<font color=#1a73e8>作者：</font>** Yuhao Shen, Jianuo Huang, Yi Zhang 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Speculative decoding accelerates Large Language Model (LLM) inference by verifying lightweight draft proposals in parallel. Parallel block drafters such as DFlash generate multiple candidates in a single pass, yet strict left-to-right verification discards the entire block whenever the first candidate is rejected. Conversely, native Multi-Token Prediction (MTP) modules trained alongside the target model offer strong first-token accuracy and out-of-distribution generalization, but incur serial latency when extended across multiple steps. To address these limitations, we introduce \textbf{DMTP}, a cooperative speculative decoding framework where native MTP initiates each block and DFlash generates the remaining continuation in parallel. Specifically, MTP proposes the first token and injects its hidden state into DFlash via a lightweight residual on that token's embedding to leverage extra predictive information from MTP. Conditioning parallel drafting on a concrete first token both inherits MTP's first-token accuracy and shifts the remaining block one step forward, making subsequent tokens easier to predict. Across short- and long-context benchmarks on Qwen3.6-27B, Qwen3.6-35B-A3B, and Qwen3.8-Next-120B, DMTP consistently outperforms DFlash and DFlash2 while surpassing Native MTP on nearly all workloads. It improves accepted length by up to 35.64\% over DFlash2 on long-context workloads and boosts workload-serving throughput over DFlash by 17.10\%--23.75\%. Moreover, DMTP is orthogonal to existing MTP and DFlash optimizations, with further gains from checkpoint adaptation and joint fine-tuning.

---


### 367. [How Audio-Visual LLMs Build Their Words: Tracing Generated-Token Logits across Modalities](https://arxiv.org/abs/2611.37569)

**<font color=#1a73e8>作者：</font>** Lucia Cascone, Valeria Fraenza, Michele Nappi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Audio-visual large language models (AVLLMs) jointly process video, audio, and text to describe multimodal scenes, yet how each source contributes to individual generated tokens remains underexplored. We introduce MALT (Multimodal Attribution via Logit Tracing), to the best of our knowledge the first framework for source-resolved decomposition of generated-token logits in AVLLMs. Conditioning on the observed forward pass, MALT traces each logit backward through the decoder and assigns signed contributions to the positions from which attention reads values. Grouping these contributions by source (video, audio, prompt, or previously generated text) and adding explicit non-source terms reconstructs the logit exactly. Across nine AVLLMs, video positions dominate aggregate contributions, while audio positions contribute relatively more to words describing sound events than to words naming their sources. When audio and video depict different events, words describing the heard event receive larger contributions from audio than from video positions in most models. Modality ablations largely agree with these attributions while revealing compensatory shifts across sources. Code will be released.

---


### 368. [Predicting Sight and Sound for Audio-Visual Perception, World Modeling and Intuitive Physics](https://arxiv.org/abs/2611.37579)

**<font color=#1a73e8>作者：</font>** Angel Villar-Corrales, Phillip Rust, Or Tal 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sight and sound provide complementary supervision on a shared time axis. Yet, audio-visual (AV) self-supervised methods commonly encode the two streams separately and align them only per clip, and few benchmarks require integrating them; we address both gaps. We introduce JEP-AV, a joint-embedding predictive architecture whose single transformer encodes video, audio, or both over a shared time axis. It predicts a teacher's assignments to learned prototypes (ProtoLoss) within and across modalities, using token-level and 500 ms chunk-level targets. Building on JEP-AV, we explore world modeling over its representation space: AVJ-WM, an autoregressive world model with modules designed for its features, predicts future AV states and plans through lightweight action adapters, and we compare it with diffusion world models (CDiT) trained on the same features. To evaluate cross-modal integration, we introduce two benchmarks: IntPhys-X, whose intuitive physics tasks can only be solved by combining sight and sound, from matching the two streams to reasoning over sound-action associations in context, and AVNav-Bench, in which the world model itself plans toward image or sound goals. JEP-AV sets the state of the art among frozen self-supervised encoders on audio and AV classification and on sound-prompted segmentation. On AVNav-Bench, AVJ-WM reaches the highest success on distant and sound goals, scoring 39.6% and 19.1% vs. at most 26.9% and 5.1% for diffusion world models. On IntPhys-X, JEP-AV averages 65.5% on the no-context scenarios, ahead of all representation models and on par with Gemini-4 Argon (65.3%). Humans reach 84-99%, whereas the best model in each scenario trails them by over 20 points on average. Cross-modal physical understanding remains an open challenge.

---


### 369. [Generative Video Anonymization: Whole-Body Identity Suppression with Scene and Action Preservation](https://arxiv.org/abs/2611.37582)

**<font color=#1a73e8>作者：</font>** Zeyu Chen, Enkeleda Thaqi, Zhuojiang Cai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Re-identification systems recognize people by body shape, clothing, hair and gait, so anonymizing only the face leaves most of a person's identity in a video. We study Generative Video Anonymization (GVA): replacing every person in a video with a different person who performs the same action in the same scene. We formalize GVA as identity suppression under action, scene and temporal constraints, and argue that general video editing methods are ill-suited to it because they do not ground the subject, do not push the identity away, and do not anchor the new identity over time. We propose an evaluation protocol that attacks anonymized videos with temporally disjoint retrieval and with appearance, clothes-changing, face, gait and soft-biometric attackers, and that measures utility on time-aligned frames. We introduce Belvedere Museum, an egocentric benchmark recorded during regular museum visits, where visitors must be distinguished from painted and sculpted people. Finally, we present MOSAIC, a training-free pipeline that grounds people with LMM-verified segmentation, plans a counterfactual identity per clip, and regenerates the people with a mask-conditioned video diffusion transformer. On OpenHumanVid, where the original video is re-identified at 95% cross-time Rank-1, MOSAIC reduces appearance, clothes-changing, face and gait attackers to 24.5, 19.5, 4.9 and 42.6, the lowest of any temporally coherent generative method, while preserving the scene at 0.951 SPS.

---


### 370. [ERASCORE: Reference-Free Evaluation of Scene-Consistent Object Removal](https://arxiv.org/abs/2611.37589)

**<font color=#1a73e8>作者：</font>** Yoojeong Lee, Sehwa Lee, Seogkyu Jeon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Evaluating object removal is challenging because ground-truth images are difficult to obtain and multiple fills can be valid for the same mask. Existing reference-free metrics construct contextual references from the removal result, restrict them to the mask neighborhood, or pool scene elements into a summary. We argue that a reliable reference should come from the original image, cover the entire unmasked scene, and keep scene elements separate. Following these principles, ERASCORE constructs patch-level Global Scene Keys from the original image and matches each removed-region patch to its nearest key independently in semantic and perceptual feature spaces. A geometry-aware hallucination term further checks object-like structures against scene regions and depth. ERASCORE requires no clean reference image, task-specific training, or weights fitted to human judgments. On 808 image-mask pairs from three benchmarks ranked by 117 participants, ERASCORE agrees with human rankings more closely than all 29 baselines, including GPT-4o and Gemini-2.5-Pro judges, achieving a Spearman correlation of 0.6739 and leading on every benchmark. Controlled ablations show that each reference principle contributes on its own. A lightweight variant runs about nine times faster while maintaining nearly the same agreement with human rankings.

---


### 371. [Policy Learning via Active Preference Collection with Applications to AI Prompt Routing](https://arxiv.org/abs/2611.37600)

**<font color=#1a73e8>作者：</font>** Subhrajyoty Roy, Zhimei Ren, Mengxin Yu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Identifying the best AI model for each task from limited human pairwise preference feedback is a key challenge in model evaluation and routing. In this paper, we propose an active learning framework for contextual best-arm identification using pairwise preference feedback. We first design an adaptive pairwise comparison strategy that optimizes data acquisition. Specifically, instead of uniformly sampling candidate pairs, we iteratively sample comparisons according to their relative uncertainties. Building upon the adaptively collected preference data, we then develop a robust decision policy that maintains reliable performance under potential model misspecification. Theoretically, we establish minimax-optimal regret guarantees while requiring only semiparametric convergence rates for the underlying reward estimators. We further validate our theoretical results through extensive simulation studies and experiments on three real-world LLM evaluation benchmark datasets. Our findings demonstrate that the proposed approach identifies the best-performing models more efficiently compared with standard uniform and other benchmark strategies.

---


### 372. [AutoAlphaBench: Can an Agent Find Alpha that Survives the Future?](https://arxiv.org/abs/2611.37610)

**<font color=#1a73e8>作者：</font>** Kangcheng Deng, Qixuan Yang, Hui Cai 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model agents can increasingly carry out multi-step research workflows, raising two questions for autonomous research: which problems are worth investigating given a research objective, and how well can agents investigate them? Yet existing evaluations offer limited evidence on how much of an agent's performance reflects its choice of research problem and how much reflects its ability to execute an investigation. We introduce AutoAlphaBench, a benchmark for autonomous research in quantitative factor discovery. In Easy, agents investigate a supplied hypothesis. In Undirected, Directed, and Sequential, agents choose their own hypotheses with different information available at selection. Across 35 batches, nine model configurations, and 3,495 task records, trajectories reveal a striking gap in research allocation: Opus 5.5 repeatedly explores low-yield hypotheses, while Step 5 Preview and DeepSeek V4.1 Flash explore productive research directions more frequently. These findings motivate evaluating how agents allocate investigations across hypotheses alongside how well they execute each investigation.

---


### 373. [ProCAP: Decomposing Credit Assignment for Long-Horizon Agentic Reinforcement Learning](https://arxiv.org/abs/2611.37624)

**<font color=#1a73e8>作者：</font>** Weihong Zhong, Xuan Luo, Mao Zheng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-horizon language-model agents must coordinate dozens of local decisions toward a single delayed outcome. While the recent de facto method, Group Relative Policy Optimization (GRPO), avoids a learned critic, it broadcasts one episode-level advantage uniformly across every turn, obscuring which actions helped or harmed the trajectory. Existing turn-level process rewards offer finer supervision, yet reducing each turn to a single score or label blurs a fundamental distinction: an action can advance a subgoal while simultaneously violating core task requirements. To resolve this tension, we introduce ProCAP, a process reward framework that decomposes turn-level credit assignment into multidimensional behavioral assessment and principled, rule-based attribution. Drawing on multidimensional models of human work performance, ProCAP evaluates Compliance with task constraints, Adaptation to available information, and Progress beyond the current state as separate, non-exclusive dimensions. To operationalize these dimensions, ProCAP pairs a frozen LLM judge that assigns categorical turn-level labels from the task and preceding interaction with programmatic checks for execution errors and repeated failures. An explicit attribution layer aggregates these signals into bounded turn credits, directly capping credit whenever Compliance or execution fails, and combines them with GRPO's outcome advantages. Across AppWorld, ClawGym, and PinchBench at 4B and 9B scales, ProCAP yields consistent gains, outperforming GRPO by 4.1 and 9.9 points and the strongest process-reward baseline by 5.9 and 5.4 points in overall average score, respectively.

---


### 374. [ANON: Asymmetric and Narrated Outward-expansion Network for Photo Composition Repair](https://arxiv.org/abs/2611.37640)

**<font color=#1a73e8>作者：</font>** Kuan-Lin Chen, Yuan-Kang Lee, Chia-Che Chang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Outpainting models decide what to paint, but the sides to extend and the amount on each side are still set by the user. We present ANON (Asymmetric and Narrated Outward-expansion Network), a fine-tuned vision-language model that predicts four outward expansion percentages and a short rationale from a badly framed photo. It decides the asymmetric expansion in one step, and an interchangeable outpainter fills the new area. On 300 test crops, it reaches a canvas mIoU of 0.797, against 0.748 for the strongest closed-source frontier VLM with in-context examples and 0.691 for a constant expansion; its numbers-only variant reaches 0.789. In a user study, 74 participants prefer its frames to the frontier VLM's in 59% of trials. The numbers follow directional edits to the rationale on 82-91% of crops, while rewording leaves them unchanged; 90.6% of its verifiable claims are judged correct.

---


### 375. [Know Your Role, Take Your Turn: Socially Grounded Multi-Party Dialogue Agents](https://arxiv.org/abs/2611.37659)

**<font color=#1a73e8>作者：</font>** Jing Jin, An-Zi Yen, Hen-Hsen Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As intelligent assistants become more deeply embedded in everyday life, future AI agents must participate naturally in dynamic multi-party conversations. Doing so requires understanding social roles, recognizing whom an utterance targets, deciding when to speak, and responding appropriately. In this work, we investigate how social relationship information shapes these capabilities through a three-stage diagnostic framework consisting of addressee recognition, turn-taking judgement, and response generation. We evaluate four LLMs on MPDD and a reconstructed English subset of Bazinga! across three levels of social information: none, positional, and relational. We additionally examine results by addressee mention type to determine when social cues provide the greatest benefit. Results show that relationship-aware prompting consistently improves addressee recognition in Chinese multi-party dialogue, with particularly clear benefits for role-based references, and can also improve turn-taking judgement and response generation. These findings suggest that socially grounded reasoning is an important component of AI agents that can better understand their roles, take appropriate turns, and participate naturally in multi-party conversation.

---


### 376. [Spontaneous reasoning reorders language models' gains from chain-of-thought](https://arxiv.org/abs/2611.37660)

**<font color=#1a73e8>作者：</font>** Dean Ariel, Eyal Hadad, Harel Navon 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Chain-of-thought prompting asks a language model to reason in writing before answering. Its benefit is measured against a direct answer, for which the model is asked for the answer alone. In 16 of 20 published comparisons, nothing stopped the model from writing out its reasoning anyway. Many models do: told to show no working, 29 open-weight models answered at length a third of the time. We compared this requested answer with a forced one, which we began for the model and cut short after a few words. The most accurate of 36 models, a commercial model with reasoning off, gained 2.7 points from chain-of-thought against its requested answers and 16.0 against its forced ones. Measuring gains against the forced answer instead of the requested one reversed which of two models gained more in about one pair in five, shrank the measured advantage of stronger models and reversed the measured effect of five-shot prompting in arithmetic. Flagship models no longer let reasoning be switched off, so their measured gains depend on how the direct answer is built.

---


### 377. [SkillACE: Fine-Grained Agent Skill Evolution via an Adaptive Error Taxonomy](https://arxiv.org/abs/2611.37670)

**<font color=#1a73e8>作者：</font>** Kangcheng Luo, Weijia Zhang, Jue Zhang 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Skill self-evolution enables large language model (LLM) agents to accumulate reusable procedural knowledge from execution experience without updating parameters. Existing methods either consolidate this experience into a single shared Skill or maintain a library of Skills, each revised with feedback from the tasks that invoke it. Tasks sharing a Skill, however, often fail for different reasons, so each revision mixes unrelated errors and a rule that fixes one error interferes with other tasks. We argue that error categories are the natural unit for organizing and revising Skills, because failures that share an error call for the same correction. Since these errors vary across environments and only surface during execution, we propose SkillACE, which induces an adaptive error taxonomy from observed failures and pairs each category with one fine-grained Skill revised only with that category's failures. Because this pairing persists throughout evolution, the correction for each error accumulates in its own Skill. On four agentic benchmarks, SkillACE outperforms all compared baselines, improving the average score by 11.5 points over using no Skill, and its Skills transfer effectively to other LLMs. These results establish the adaptive error taxonomy as an effective unit for accumulating agent experience.

---


### 378. [Human Reviewers' Attitudes Toward LLM-generated Security Patches: A Controlled Experiment](https://arxiv.org/abs/2611.37680)

**<font color=#1a73e8>作者：</font>** Emanuele Iannone, Maria Camporese, Nicolás E. Díaz Ferreyra 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Existing research in Automated Vulnerability Repair (AVR) has predominantly focused on developing techniques that produce more effective patches. With the rise of generative AI (GenAI) models powering AVR tools, understanding how humans perceive AI-generated security patches becomes relevant, particularly how useful and trustworthy they are considered. This paper presents a controlled experiment involving 111 Master's students from three universities and 14 professionals from three companies working in software development and cybersecurity. The experiment highlights the factors and motivations that influence human acceptance of AI-generated security patches. Participants analyzed four real-world vulnerabilities, evaluated two plausible patches for each, selected the one they believed to be the most adequate fix, and explained their choice. The two patches were generated by two LLMs, namely GPT-4o and Claude 3.7 Sonnet, though the participants were not aware of their involvement. After each selection, participants were told that one of the two originated from a human, and given the opportunity to reconsider their choice and to motivate it. The results show that, beyond correctness, participants favor patches that clearly explain how the vulnerability was fixed, preserved the original functionality, and appeared easy to install. There were also signals of a provenance-based bias: a tendency to switch from the initially selected patch to the other attributed to a human, even though all patches originated from GenAI. This bias was even explicitly admitted by some participants. Participants who acknowledged patch provenance were also more likely to switch patches; nevertheless, most neglected this information altogether. The paper concludes with recommendations for AVR researchers and tool developers on how to leverage these findings.

---


### 379. [PREP: Predictive Polymorphic Memory for Long-form Egocentric Videos](https://arxiv.org/abs/2611.37686)

**<font color=#1a73e8>作者：</font>** Lorenzo Venturoli, Nikola Popovic, Alessio Tonioni 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Long-form memory is crucial for egocentric video understanding and its applications in augmented reality and robotics, since questions often hinge on what happened, who was involved, when, and where, minutes or hours earlier. However, existing memory methods are too specialized. Episodic methods lose visual and spatial detail, while spatial methods ignore events and time. None holistically outperforms a general-purpose vision-language model (VLM), and most cannot process streaming video or require hundreds of megabytes per hour. We propose PREP, a streaming memory framework with two branches. The polymorphic branch organizes memory as an evolving tree of concepts, from one-time events to abstract routines. The predictive branch poses challenges about incoming frames, answers them from memory, and forwards the results to the polymorphic branch, which incorporates missing information or reinforces existing knowledge. Built entirely from training-free VLM agents, PREP achieves state-of-the-art results on five episodic and spatial egocentric benchmarks, runs on streaming video in real time, and uses under 1MB/hour of storage. Our analysis shows that PREP retrieves correct evidence more often than competing methods, while nodes summarizing recurring patterns improve accuracy and efficiency. Project page: this http URL.

---


### 380. [ViFCLIP: Video-text Representation Learning with Fine-grained Video-text Alignment](https://arxiv.org/abs/2611.37688)

**<font color=#1a73e8>作者：</font>** Hamza Farach, Renaud Vandeghen, Fida Mohammad Thoker 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video-text representation learning has shown promising capabilities in many multi-modal applications. Current methods follow the de-facto vision-text alignment during pre-training, allowing a shared representation. However, video-text alignment methods train on coarse-grained text description, resulting in weak representations for detailed, fine-grained descriptions. While some approaches tried to incorporate long captions for learning fine-grained representations, they only rely on a global video-text alignment, failing to effectively capture such fine-grained details. To address this issue, we propose ViFCLIP, a video-text model trained with fine-grained video-text alignment. Our model integrates learnable frame-tokens, allowing a fine-grained visual representation beyond the global video representation. We also adopt a subcaption sampling strategy that generates diverse and multi-granular fine-grained textual supervision extracted from detailed captions. Finally, our fine-grained alignment method relies on a token-to-token interaction where each subcaption is aligned with its most similar frame-token. Our model shows SOTA results on many zero-shot text-to-video retrieval datasets against prior video-text dual encoders and MLLM models. Project page: this https URL.

---


### 381. [The Spindle Lidar Codec: Point Cloud Compression for Spinning Lidars](https://arxiv.org/abs/2611.37689)

**<font color=#1a73e8>作者：</font>** Holger Caesar  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autonomous vehicles record vast amounts of lidar data, yet many public driving datasets store their point clouds with little or no compression. Most existing codecs reorder the points, drop some of them or give no bound on the error of a single point, which breaks downstream tasks that rely on the original structure. We therefore define requirements for a general-purpose lidar codec, which keeps every point with its auxiliary channels in its order within a fixed error and decodes in real time. Given these requirements, we find that coding agents identify the structure of the sensor and need less than half the bits of the best published codec that codes all channels, at a token cost of as little as 5 US dollars. Based on their codecs, we propose Spindle, a rule-based codec built on the working principle of a spinning lidar. Each beam fires at a fixed elevation while the sensor rotates, so a sweep can be unrolled into a range image whose rows are the beams and whose columns are the firing times. With a short description of the sensor, only the range and two small angle corrections remain to be coded per point. On nuScenes, Spindle compresses lidar data about 30 times and needs 20 percent fewer geometry bits than the most compact published codec. Against G-PCC, the fastest codec of similar size that keeps the bound, it needs 33 percent fewer bits and decodes over ten times faster, and a slower learned variant saves a further 11 percent. Segmentation and detection networks keep 99 percent of their accuracy without retraining. Code for ten datasets will be released.

---


### 382. [Wait, Which Look Should Multimodal Reasoning Models Believe?](https://arxiv.org/abs/2611.37695)

**<font color=#1a73e8>作者：</font>** Li Ma, Yan Zhuang, Jiawen Deng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal reasoning models generate a reasoning trace before the final answer, and frequently look at the image again within this trace. However, later looks are no more accurate than earlier ones. The visual clues from different looks can even contradict each other. For the same image and question, the model states one clue after an early look and a conflicting clue after a later look. When the clues conflict, which look does the model believe? The final answer follows the most recent clue, even when an earlier clue is correct. Telling the model that its clues conflict, without saying which one is correct, reduces the effect of a wrong later clue and improves accuracy substantially. This finding motivates PINC. After the model completes its reasoning, PINC holds back the final answer and inspects the reasoning trace for conflicting clues. If it finds a conflict, PINC notifies the model, which continues the reasoning to a new answer. PINC detects conflicts from the text of the trace alone, so its detector is trained entirely on synthetic text traces. PINC improves accuracy on samples with conflicting clues and on the remaining samples, without modifying the original model.

---


### 383. [From Space to Math: Teaching MLLMs to Abstract Spatial Reasoning as Mathematics](https://arxiv.org/abs/2611.37699)

**<font color=#1a73e8>作者：</font>** Li Ma, Yan Zhuang, Jiawen Deng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatial reasoning remains a persistent bottleneck of multimodal large language models (MLLMs). Existing methods, whether training-based or relying on external information sources, almost universally conduct reasoning in natural language, which loses numerical precision and entangles perception with reasoning. We observe that spatial reasoning problems are inherently mathematical, and that the resulting mathematical formulations are typically elementary for modern MLLMs. Motivated by this, we propose \textbf{MASIR}, a new reasoning paradigm that abstracts spatial problems into their mathematical form and solves them accordingly. To train this capability, we develop a staged SFT pipeline with an automated data construction process. GRPO follows to improve generalization, with general reasoning problems incorporated to preserve the model's broader capabilities. Extensive experiments demonstrate consistent and substantial improvements across diverse benchmarks, attaining state-of-the-art performance among open-source models across all benchmarks, and surpassing closed-source models on half of the benchmarks.

---


### 384. [CoT-Factory: Synthesizing the Missing Reasoning in Agent Trajectories](https://arxiv.org/abs/2611.37703)

**<font color=#1a73e8>作者：</font>** Tianrui Zhu, Yong Liu, Ximan Liu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Progress in long-horizon agents depends on scalable, high-quality interaction trajectories. However, trajectories generated by proprietary models typically lack accessible internal reasoning, while human interaction traces lack explicit chain-of-thought (CoT), limiting the reuse of existing data for agent training and iterative improvement. To unlock this underutilized supervision, we introduce CoT-Factory, a framework for training specialized CoT synthesis models that reconstruct reasoning from recorded histories and target actions without rebuilding or replaying interaction environments. Specifically, we adapt Tree-SFT to reduce redundant history computation and enable scalable training of synthesis models. Turning to the sampling stage, we introduce a new structured quality control scheme to improve reasoning quality, alongside action-conditioned guidance to improve action compatibility. On Terminal-Bench 2.1, our method improves Qwen3.5-4B to an average success rate of 26.96%, approaching the ideal upper bound of 28.46% achieved with original CoT. Across multiple agent benchmarks, our method consistently outperforms the compared CoT synthesis methods. These results demonstrate that CoT-Factory converts existing action trajectories into effective reasoning supervision, advancing inverse CoT synthesis for long-horizon agent training.

---


### 385. [Can an LLM Reason Like a Lawyer? Benchmarking the ability of LLMs to map the facts of a case to the elements of the applicable legal rule](https://arxiv.org/abs/2611.37706)

**<font color=#1a73e8>作者：</font>** Shounak Paul, Seungeon Lee, Christoph Engel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Legal judgment prediction has made substantial progress in recent years, yet existing work evaluates whether models reach correct conclusions rather than whether they reason correctly. The core of legal decision-making is the mapping of case facts to the elements of an applicable legal provision, a step that prior benchmarks neglect. We introduce LegalReasoningBench, the first benchmark that tests legal syllogism from the perspective of mapping facts of a case to the elements of doctrine. Our benchmark is built on 375 judgments of the European Court of Human Rights (ECtHR) discussing Art. 11 ECHR on freedom of assembly. We exploit that the court routinely splits the decision in a stage reporting the facts of the case, and an evaluation stage in which it uses these facts selectively for justification. We give the (preprocessed) list of facts to 10 downstream LLMs and evaluate their justifications. The pipeline is validated by three expert legal annotators. Downstream models are reasonably accurate in predicting whether Art. 11 has been violated, and which elements of doctrine are critical, but perform substantially worse at attributing specific facts to doctrinal elements. Essentially they make the right decision, but for the wrong reasons. This weakness is invisible under standard evaluation metrics. Our pipeline can easily be adapted to any legal rule that follows the Civil law tradition, i.e. to legal reasoning that requires the mapping of facts to an abstract legal rule.

---


### 386. [Same Change, Different Meaning: A Paired Audit of Epistemic Drift in LLM Rewrites](https://arxiv.org/abs/2611.37726)

**<font color=#1a73e8>作者：</font>** Aliaksei Kaliutau  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models are widely used to polish grammar and style in scientific writing, but rewriting can introduce subtle semantic errors. We introduce Semantic Audit, a paired test of meaning-preservation checks, to answer the question: does a judge model give the same verdict on a single semantic edit when the surrounding prose is rewritten? On 80 source topics held out from an earlier study, we plant one change in modality, frequency, or precision and retain its full sentence verbatim in a broader rewrite. Four model endpoints judge the bare edit, the broader rewrite, and the same rewrite with a short commitment checklist. Our audit exposes a gap between preserving a passage's overall message and preserving its commitments. Across four judges, rewriting increased false approval by 23.3 - 60.0 percentage points on complete pairs. The checklist reduced it by 24.0 - 76.0 points. The eight complete-pair tests all had Holm-adjusted p < .001, and the direction of each effect survived every assignment of the 36 missing outcomes. Three contrasts met the prespecified coverage and control criteria.

---


### 387. [Granite Docling V2: Technical Report](https://arxiv.org/abs/2611.37727)

**<font color=#1a73e8>作者：</font>** Ahmed Nassar, Matteo Omenetti, Christoph Auer 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We present Granite Docling V2, a family of two compact vision-language models, Granite Docling V2 500M and Granite Docling V2 2B, designed around one principle: a document's representation should preserve its structure as well as its text. Each model converts a page image directly into DocLang, a structured markup language in which every element carries its type, its position on the page and its place in the reading order, from headings, paragraphs and inline math to tables with full cell structure, formulas, code, nested lists, pictures and their captions. DocLang is also designed for compact tokenization: for instance, location coordinates map to single tokens, and structures like tables take fewer tokens than in HTML. The same representation is used for annotation, training and evaluation. Our data is labeled and curated in DocLang; both models are trained in four stages: vision-language alignment through captioning, document pre-training that teaches page-to-DocLang conversion under a resolution and context curriculum, supervised fine-tuning, and reinforcement learning with verifiable rewards computed on the DocLang output. The 2B model is built from Granite 4.0 1B, pruned and distilled for faster decoding; the 500M model is built from Granite 4.0 350M and adds a learned density router that allocates additional vision tokens only to dense pages. For reinforcement learning we introduce element-level credit assignment, prefix-conditioned rollouts and a validity gate. Finally, we describe our evaluation framework, which annotates benchmarks natively in DocLang and builds on the same representation as the models, so that every system is scored on the full structure of a page rather than on flattened text. Because we revise the ground truth of public benchmarks, these scores are not comparable with those reported on the original benchmarks.

---


### 388. [HistXLS: Cross-Lingual Text Summarization of Historical Documents](https://arxiv.org/abs/2611.37746)

**<font color=#1a73e8>作者：</font>** Matthias Schöffel, Marco Zeulner, Matthias Aßenmacher 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> An edition of approximately 2,600 medieval Latin charters issued by Emperor Frederick~II (1194--1250) requires \emph{Kopfregesten}---standardized single-sentence German summaries following strict diplomatic rules. Writing them manually demands senior Latin scholars and remains a major bottleneck in the multi-decade project. We investigate the potential of large language models (LLMs) for this low-resource cross-lingual summarization task, comparing few-shot prompting, modular translation/summarization pipelines, and parameter-efficient end-to-end finetuning across encoder--decoder and decoder-only architectures ranging from 0.3B to 72B parameters. To assess quality beyond standard NLP metrics, we develop an evaluation framework that aggregates 14 metrics across five equally weighted categories into a composite score in $[0,1]$, using an LLM-as-a-Judge to verify the diplomatic rules that surface-level metrics miss. A finetuned Qwen2.5-72B achieves the best overall score, and a finetuned 8B model surpasses the strongest 70B few-shot result; nevertheless, guideline-explicit few-shot prompting remains a competitive training-free baseline for large models, but it fails for small ones. Modular pipelines perform substantially worse: first-stage errors propagate irreversibly, as the second stage never attends to the original source. The finetuned small models (3B--8B) run on consumer hardware, making them deployable in a resource-constrained workflow as draft-generation tools with expert review.

---


### 389. [RTAQ: Reasoning Termination Aware Quantization for Mixture of Experts Architectures](https://arxiv.org/abs/2611.37751)

**<font color=#1a73e8>作者：</font>** Minjae Choi, Seung-gyeom Kim, Sukmin Yun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Extreme low-bit post-training quantization is key to serving large-scale mixture-of-experts (MoE) language models, yet reasoning models quantized to around two bits often collapse on long-horizon reasoning tasks. We show that a major source of this collapse is not a loss of knowledge but a failure to stop reasoning. When a near-2-bit reasoning model emits the end-of-thinking token (\texttt{</think>}), it almost always completes its answer, and for most methods the accuracy of such responses stays close to full precision; a large share of the remaining errors (up to 47\% for GPTQ) come from reasoning traces that never close. We trace this termination decision to a small subset of routed experts (approximately 2\% of all routed experts) that are consistently selected at the end-of-thinking position but are largely overlooked by standard sensitivity metrics. Building on this finding, we propose RTAQ (Reasoning-Termination-Aware Quantization), a weight-only quantization pipeline with three stages: (1) constructing a bank of activation-weighted, DP-optimal scalar codebooks for every expert and bit-width; (2) performing termination-aware bit allocation, which fixes termination experts at higher precision within the bit budget and assigns the remaining bits through knapsack optimization; and (3) applying grid-preserving recalibration, which reassigns codes using GPTQ-style error compensation and rescales expert outputs in under one second per expert. At an average bit-width of 2.0 for routed experts, RTAQ preserves over 94\textasciitilde 98\% of the full-precision performance on long-reasoning benchmarks such as AIME. On a single GPU, \ouralg{} also shrinks routed-expert memory by 6.3$\times$ and roughly doubles decoding throughput over BF16.

---


### 390. [Human-Steered Recursive Improvement in a Month-Long Virtual Cell Research Campaign](https://arxiv.org/abs/2611.37759)

**<font color=#1a73e8>作者：</font>** Zhiyu Wang, Jinling Yuan, Bingxin Zhou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Autoresearch systems, which run experiments and improve their own results, have advanced mostly where every attempt can be scored quickly and cheaply, in runs of days and with no people after launch. Real research differs on all three counts, since it runs for months, its true evaluation is expensive and rare, and people take part throughout. We therefore ask whether autoresearch can keep improving over a month and what sustains it, whether it can work when true evaluation is scarce, and what human involvement it needs. To study these questions, we propose human-steered recursive improvement and implement it in Praxist-RA, a research assistant that couples a general human-interaction harness with the Praxist autoresearch harness. A human team steers and edits both harnesses, while the agent harness manages an evolving local proxy that stands in for the scarce official evaluation. We ran this system for a month on the Virtual Cell Challenge 2026, which has a hidden validation grader that allows two submissions a day and a held-out test grader that scores each team's final entry once, when the challenge closes. The resulting model, VenusCell, raised the official validation score from 0.1041 to 0.2342, and its final entry ranked in the top 8.4% (123/1,458) on the validation leaderboard and the top 12.6% (102/807) on the test leaderboard, for an estimated $7,703. Along the way, we showed that a local proxy for the rationed official grader can be learned, its correlation with the official score rising from 0.24 to about 0.8, and found that improving this proxy and the harness sustained the rise in score. We further analysed human involvement systematically and found that interpreting the official results helped more than proposing methods, and that a few short messages a day were enough to steer the campaign.

---


### 391. [Let Expert Confidence Guide LoRA Merging: Margin-Aware Spectral Adaptation](https://arxiv.org/abs/2611.37767)

**<font color=#1a73e8>作者：</font>** Alexandre Molohio, Gabriel Azpitarte, Zakaria El Ouahidi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Model merging combines LoRA experts specialized in different tasks into a single model without retraining, at the cost of interference between them. Recent methods reduce this interference by flattening the spectrum of each LoRA's weights, which can also weaken what each expert has learned. We show that flattening should adapt to the confidence of the experts. Less confident experts merge best when fully flattened, while more confident experts benefit from keeping more of their spectrum. We introduce MASAR, which measures this confidence with the margin, defined as the difference between an expert's top two class scores. Our method needs only one unlabeled example per task to compute this margin and set the amount of flattening. Since one example covers few input directions, we complement it with those encoded in the LoRA weights. This yields a closed-form merge that needs no labels, no training and no hyperparameter search. MASAR thus adapts to experts trained with different levels of confidence, where uniform flattening does not. On CLIP ViT-B/32, MASAR outperforms the best label-free baseline by more than 7 accuracy points. It even surpasses merges tuned on labeled data and gives the best label-free average on both ViT-L/14 and language tasks with Llama-3-8B. Our code is available at this https URL

---


### 392. [Labels, Sources and Routes: Presentation Sensitivity and Advice Following in Language Models](https://arxiv.org/abs/2611.37772)

**<font color=#1a73e8>作者：</font>** Rushitha Satla, Nithin Nagaraj  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A hallmark of intelligence is the ability to make reliable decisions even when the same evidence takes a different form. Can language-model agents do this consistently? Across 59 model versions, we collected 381,258 responses and navigation episodes to study ten operational biases, namely structural, positional, numerical, ordinal, statistical, informational, logical, semantic, cognitive, and self-referential. We began with choices and rankings for which any option was acceptable. How often did the label still matter? Choices were uneven in 743 of 1,053 eligible tests, including 199/363 with arbitrary identifiers, 245/309 with ordered labels, and 299/381 with familiar words. The first option drew more choices than expected in 265 of 711 comparisons. Asked for a random integer from 1 to 10, 38 of 43 versions returned 7 most often. To see whether individual answers changed, we tested 41 versions on 60 public reasoning questions. GPT-4o scored 39 out of 50 on the objective questions before and after relabeling. Five correct answers became wrong, offset by five wrong answers that became correct. Changing the stated author of an answer affected its rating. At requested temperature 0.7, the same text scored 0.105 points higher on a seven-point scale, averaged over 40 versions, when attributed to the model itself than to another model. In the matched test at requested temperature 0.7, all 34 versions corrected every retained wrong answer under either label. On the two original grids, goal success averaged 78.8% with helpful advice and 3.8% with misleading advice. We then tested 96 maps with a no-advice condition. Even with the full map and rewards visible, misleading advice reduced success by 18.75 percentage points for Command A and 13.54 for GPT-4.1-mini relative to unaided navigation. We therefore report which answers changed, which errors were corrected, and which routes reached the goal.

---


### 393. [Let It Glow: Controllable Emissification of Non-Emissive Textured 3D Assets with Video Diffusion Priors](https://arxiv.org/abs/2611.37798)

**<font color=#1a73e8>作者：</font>** Zhiyuan Zhang, Linjun Li, Zijian Zhou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Prior work generates emissive materials for untextured meshes, whereas artists often need to add emission to assets whose materials are already authored. We introduce non-emissive textured 3D asset emissification, a task that adds controllable emission to an existing asset while preserving its geometry and all non-emissive PBR textures. Given text, a sketch, or both, an image editing model produces a reference-aligned emission control image that specifies the intended emitting regions and colors. Our core model, Emissify3D, adapts a pretrained image-to-video diffusion model to generate multi-view consistent emission maps jointly guided by this control image, reference image, and target-view normal maps. A vision-language model then judges the rendered brightness against the user's intent and drives iterative adjustment of a single emission strength while the texture stays fixed. We train Emissify3D on data constructed from Objaverse-Emission with automatic text annotation and overexposure filtering. On 200 held-out objects, Emissify3D outperforms a general-purpose image editor and an emission generation baseline, and ablations confirm the contribution of each architectural adaptation.

---


### 394. [Rectifying Latent Dynamics inside Looped Transformers](https://arxiv.org/abs/2611.37814)

**<font color=#1a73e8>作者：</font>** Jizhihui Liu, Mingyue Guo, Jinpeng Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Looped transformers iteratively refine token representations in the hidden space, providing a promising way for latent reasoning. However, the test-time scaling of looped transformers is limited by the overthinking issue: the performance first peaks and then drops with the growth of loop iterations. We analyse the latent dynamics and identify two potential causes for this phenomenon: 1) an excessively large update in the first loop directly leads tokens into the wrong space; 2) the persistent and stochastic late-stage drift pushes the tokens from right to wrong. To address these issues, we propose Rectifying Latent Dynamics (RLD), an explicit regulation approach comprising three components: 1) Recurrent Depth Modulator to inject recurrence depth signal and dynamically control the update magnitude according to token difficulty and loop iteration; 2) Latent Residual Rectifier to capture evolving update directions and rectify distorted traces, making the trace smoother and more coherent; 3) Update Clipping to constrain and slow down excessive latent updates and underscore step-by-step reasoning potential. With fewer than 5M trainable parameters, RLD is easy to deploy and generalizes well to multiple tasks and unseen recurrence depths. We evaluate RLD on both language and vision-language models across 18 benchmarks. Specifically, the vanilla LoopVL model suffers an 80.7% performance degradation on ChartQA when the inference depth is $2\times$ the default depth, while RLD preserves 95.2% of the vanilla model score at default depth. For looped language models, standard SFT faces a 77.2% drop on GSM8k when the depth exceeds the training depth, while RLD only loses 0.8% of the highest score under this setting.

---


### 395. [Edit the Shoot, Not the Shot: Aesthetic Portrait Reshooting with Video Action Simulators](https://arxiv.org/abs/2611.37825)

**<font color=#1a73e8>作者：</font>** Shen Ou-Yang, Dong Chen, Xianhui Lin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Aesthetic portrait reshooting aims to improve portrait aesthetics through adjustments available during a photoshoot, including camera control, pose, expression, and lighting. Existing image editors can produce appealing outputs without realizing the requested photographic changes, and their single-image outputs make the extent of each adjustment hard to control. We propose SimShoot, a framework that edits the shoot rather than the shot by decoupling which adjustment to make from how far to execute it. A vision-language planner proposes one photographic action at a time; a video diffusion model, adapted as an action simulator, generates it as a gradual transition whose frames expose increasing extents; and a vision-language selector keeps the most suitable frame or rejects the action, informing the next round of planning in a closed loop. To ensure faithful and isolated action execution, we train the simulator on single-action videos built from rendered 3D camera trajectories, endpoint-conditioned portrait transitions, and linear-light relighting. On our 240-portrait AesReShot-Eval benchmark with open-ended and targeted tracks, crowd raters prefer SimShoot over all four open-weight and reshooting baselines (54.9-60.8% overall pairwise win rates) and rate it comparable to the proprietary Nano Banana 2.1 (49.7%), yet SimShoot outperforms it on all six automatic aesthetic metrics in targeted reshooting. SimShoot achieves the highest instruction completion under multi-VLM judges, while human raters judge its completion comparable to the strongest editors. The code will be released.

---


### 396. [Explanation-Guided Distillation for Human-Aligned LLM-Judges](https://arxiv.org/abs/2611.37828)

**<font color=#1a73e8>作者：</font>** Pouya M. Ghari, Heinrich Peters, Jialu Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly used as automated evaluators designed to emulate human judgment, yet reliably matching human ratings remains a challenge. Prompted LLM judges often lack task-specific supervision, while specialized reward models are prone to overfitting. We propose Exp-Eval, a framework that combines the strengths of both approaches by distilling structured, criterion-level explanations from a strong LLM judge into lightweight models trained on task-specific supervised data. The system decomposes evaluation into two components: a rating module that predicts human scores and an explainer module that generates structured evidence to support those predictions. To promote the usefulness of the explanations and encourage exploration of the explanation space, Exp-Eval introduces an RLHF-based training procedure for the explainer module. The explainer is first fine-tuned on teacher-generated explanations and then refined via RLHF, using a reward signal provided by the rating module, which is constructed based on observed ratings in the supervised data. To improve robustness under distribution shift, we introduce an online active ensembling strategy that dynamically combines the rating module's scores with the teacher's ratings under a label query-budget, with provable sublinear regret guarantees. Experiments across diverse domains show that Exp-Eval improves correlation with human judgments over strong LLM-as-a-judge baselines while maintaining efficiency. These results demonstrate that Exp-Eval offers a flexible, efficient, and human-aligned solution for scalable system evaluation.

---


### 397. [GeoGroup: Scalable Geometry-Preserving Dictionary Sharing for LLM Compression](https://arxiv.org/abs/2611.37838)

**<font color=#1a73e8>作者：</font>** Nikolai Kaliazin, Magauiya Zhussip, Baher Mohammad 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Cross-layer redundancy offers a powerful opportunity to compress large language models, but sharing a representation across projections must account for the different inputs they receive. Existing approaches either fit all members using pooled input statistics, obscuring these differences, or retain projection-specific statistics while restricting sharing to pairs. We introduce GeoGroup, a training-free framework that shares sparse dictionaries across groups of arbitrary size and preserves each projection's activation geometry through a matrix-free preconditioned conjugate-gradient solver. Broader sharing spreads the cost of a dictionary across more projections, freeing storage for richer sparse coefficients. Ablations of grouping, storage allocation, and preconditioning identify consecutive grouping with Jacobi as an effective low-cost default, while pooled preconditioning offers further accuracy at higher cost. At 40\% nominal compression of attention and MLP projections, consecutive groups of sixteen retain 95.5\% and 97.7\% of dense seven-task accuracy on Llama-3-8B and Qwen3.5-9B, improving on GeoPair, a state-of-the-art pairwise factorization method, by 6.11 and 10.01 percentage points. The gains extend to Llama-3.2-1B, Phi-4, and Gemma-3-4B, where GeoGroup improves on GeoPair by 5.23, 6.84, and 10.18 points at the same nominal compression. Selective gate-up compression of Qwen3.8-27B at CR 0.6 achieves an average accuracy of 74.04\%, compared with 74.37\% for the dense model, and accelerates full-model decode by 1.13x, demonstrating a practical quality-speed trade-off beyond the primary ablation models.

---


### 398. [A Single Pass Captures the Gain of Document Assessment in Retrieval-Augmented Generation](https://arxiv.org/abs/2611.37839)

**<font color=#1a73e8>作者：</font>** Jungseob Lee, Sugyeong Eo, Chanjun Park 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-augmented generation gives a large language model (LLM) only a few retrieved documents, so outdated or misleading passages can displace useful evidence. Document assessment scores the candidates before generation, and recent systems spend extra LLM calls on repeated judgments or specialized assessor roles. However, it is unclear how much of this work a system with a fixed retriever and answer generator needs. To answer this question, we compare assessment recipes under a matched protocol that fixes the questions, candidate pools, answer generator, and context budget. Across conflicting, entity-ambiguous, and open-domain question answering with five open-weight LLMs, we find that a single assessment pass, such as one relevance judgment for each document, captures the gain of assessment, whereas repeated judgments, extra roles, and answer voting multiply the calls without a reliable further gain. The gain comes chiefly from which documents enter the context and tends to be largest under tight budgets. For new retrieval settings without answer labels, we propose a score-entropy pilot that recommends which recipe to validate first, and on two held-out benchmarks it recommends the most accurate recipe or one nearly tied with it.

---


### 399. [Generalization, Explainability and Limitation of Weight-Space Programming](https://arxiv.org/abs/2611.37841)

**<font color=#1a73e8>作者：</font>** Ali Sharifi-Zarchi, Amir Bahmani  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The surprising ability of large language models (LLMs) to work directly on the weights of neural networks, known as weight-space programming, may be a genuine capability, or a limited one that is largely explained by their familiarity with widely used architectures. The evidence so far comes from few experiments on such architectures, and how far the ability generalizes to new networks and tasks remains unclear. We introduce the Weight Engineering Benchmark (WEBench), with 210 tasks in 56 families that cover 10 categories of operations for creating, modifying and analyzing networks. We deliberately focused on small networks so that failures cannot be attributed to scale. Each task family is hardened by varying one design factor at a time, to find where its pass rate declines. Every task has at least 3 instances, in many cases on different networks. We evaluated GPT-6-Astra (Astra) once on each instance in an agentic setup, with up to 90 replies and at most 50 runs of a network. Astra passed 1,218 of 1,461 scored instances (83%). It generalized to networks with rare sine or triangle-wave units and to sequences of a million steps, and it passed all 448 instances in which the weights alone determine the answer. Many of its successes can be explained by techniques that a human can follow and check, such as the Chinese remainder theorem, covariances solved from stored statistics, and exact proofs. Its generalization nevertheless has a clear limit. Astra failed in all 10 categories, and 8 of them contain tasks on which it failed the majority of the instances. Almost all of its failures arise where the weights were learned and the answer depends on real data that it cannot see. In the failures that we analyzed, it had acted on a wrong assumption without a check that could expose it. Task statements, weights and records of all attempts are at this https URL.

---


### 400. [ADEPT: Expert-Guided Policy Learning for Visual Game Agents via Action-Focused Step-Level Supervision](https://arxiv.org/abs/2611.37849)

**<font color=#1a73e8>作者：</font>** Zhuotong Zhou, Qian Zeng, Zijun Liu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Training visual game agents that map multimodal observations directly to native keyboard-and-mouse actions is challenging: offline imitation suffers from costly data collection, diluted action supervision, and poor generalization to unseen states, whereas online reinforcement learning struggles with sparse terminal rewards over long horizons. We propose Apprentice, a three-stage framework that trains a unified visual game agent across diverse games, leveraging lightweight programmatic experts that read internal game states during training as both offline demonstrators and online step-level judges. First, programmatic experts synthesize verified gameplay trajectories at high success rates, which are annotated offline with step-level rationales and goals. Second, Action-Focused Supervised Fine-Tuning cold-starts the agent while counteracting supervision dilution from verbose rationales and repetitive waiting steps without extra inference latency. Third, Expert-Guided On-Policy Learning updates the agent over truncated rollouts via criticality-adaptive on-policy imitation and expert-rewarded policy optimization, providing dense step-level supervision to generalize to unseen states. Across 45 tasks from nine games, our trained agent outperforms the strongest VLM baseline by 39.7% in success rate, 38.6% in progress rate, and 40.0% in task coverage.

---


> [!TIP]
> 当前位于：**351-400**（第 8/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-436](./part-09.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
