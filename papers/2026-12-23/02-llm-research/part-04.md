# 🧠 大模型相关研究 | 2026年12月23日

> 本类共 **578** 篇论文：已确认 **530** 篇，待复核 **48** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

---

### 151. [PATH-GRPO: Placement-Aware Teacher Hinting for Data-Scarce Multi-Turn Agents](https://arxiv.org/abs/2612.32529)

**<font color=#1a73e8>作者：</font>** Shubhashis Roy Dipta, Xiaohu Xie, Daniel Bis 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Training a language-model agent with reinforcement learning (RL) is hard when training tasks are few and most attempts fail. With so few tasks, a supervised warm start before RL has little to learn from. Group-relative methods such as GRPO learn from reward differences within a group of attempts, so a group in which every attempt fails gives no learning signal. Most existing hint methods for such groups study single-turn reasoning, where the hint can only go in the prompt. In a multi-turn agent, a hint can enter at any turn, so where it enters becomes a design choice. We introduce PATH-GRPO (Placement-Aware Teacher Hinting with GRPO). When every attempt fails, a teacher chooses a restart turn, reads the reference solution, and writes an insight that explains how to find the answer. The policy retries from that turn, and we remove the insight before the update (stripping), so that the update sees the same inputs as evaluation, where the policy gets no help. With only 90 AppWorld tasks and 45 TravelPlanner queries, PATH-GRPO improves over GRPO at both 4B and 9B, on AppWorld Test-Challenge scenario goal completion (+13.2 and +9.2 points) and TravelPlanner leaderboard test success (+29.1 and +4.5). Our extensive ablations show that placement matters: on the main metrics, placing the insight at a teacher-chosen restart turn scores higher than placing it in the prompt or at a random turn. For these turn-level retries, both stripping the insight and letting the insight-generator teacher read the reference solution also yield higher scores on these metrics.

---


### 152. [Admission Before Arithmetic: Scaling and Anti-Scaling in LLM Inference](https://arxiv.org/abs/2612.32537)

**<font color=#1a73e8>作者：</font>** Michael Gschwind, Julien Demouth, Carlo del Mundo 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A smaller model checkpoint leaves more GPU memory for request state, allowing larger batches and higher serving throughput. This can make an NVFP4 deployment faster even when its kernels are slower at the same batch size. On H100, for example, native FP8 arithmetic can outperform NVFP4 weights widened to BF16, yet the smaller NVFP4 checkpoint can support enough additional work to reverse the deployment ranking.
We explain this reversal through four resource effects. Smaller checkpoints admit more requests, require fewer GPUs, and reduce weight traffic; native FP4 arithmetic additionally raises compute throughput where supported. The memory available after loading weights determines how much request state fits. A simple accounting relation predicts measured admission ratios with 0.25% median error and no fitted performance parameter. NVFP4 provides capacity for up to 28.5x as many requests as FP8; compared with BF16, it enables deployments using up to 4x fewer GPUs and reaching up to 5.1x the throughput per GPU.
Lower precision offers smaller checkpoints, lower weight traffic, and, with native support, faster arithmetic. Their performance value depends on the model and workload relative to the hardware: the same model can strain a consumer GPU yet leave ample resources on a datacenter GPU. As those resources become sufficient, smaller checkpoints stop enabling larger batches or fewer GPUs, and reduced traffic and faster arithmetic yield diminishing gains. We call this the anti-scaling boundary.
As MoE models grow, routed experts account for most additional parameters, while structures retained at wider precision occupy a declining share. Narrow checkpoints therefore remain relevant at larger model sizes. One packed NVFP4 checkpoint can execute across NVIDIA architectures from Turing through Rubin, using native FP4 arithmetic or software widening.

---


### 153. [The Cost of Forgetting: Joint Execution and Context Optimization for Secure Computer-Using Agents](https://arxiv.org/abs/2612.32538)

**<font color=#1a73e8>作者：</font>** Bhanu Prakash Vangala, Sai Tharun Reddy Mulka, Tanaya Krishna Jupalli 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Computer-Using Agents (CUAs) interact with graphical user interfaces to perform tasks on behalf of users. Researchers are developing CUAs for long-horizon tasks, from managing workflows across applications to controlling laboratory instruments. Repeatedly processing the growing history of screenshots, extracted text, and actions increases token consumption and can exhaust the context window. Cropping screenshots and summarizing earlier interactions reduce this overhead but may discard information needed to authorize subsequent actions. We call this security-relevant context loss. Since recovering lost evidence can require additional steps, we formulate a joint execution and context optimization problem that minimizes cumulative input tokens while enforcing security policies and maintaining authorized task completion. We prove that maximizing weighted fact coverage under a token budget is NP-hard even for known execution trajectories. We introduce LedgerGate, which preserves security-relevant information independently of context compaction and verifies authorization before consequential actions. Across 288 baseline trials involving document sharing, invoice payment, and role assignment, retaining only the last three screenshots reduced input tokens by 39.7% for Claude Opus and 24.4% for Qwen relative to full history. Opus's authorized completions fell from 24 to 8, while Qwen completed all 24 with 120 additional calls. In 96 separate LedgerGate trials, where combined token counts were unavailable, Opus completed 23 authorized requests and Qwen all 24. Both correctly stopped every prohibited request with roughly twice the calls of full history.

---


### 154. [Beyond the Best Available Cause: Calibrated Verification and Triage under Hypothesis-Space Inadequacy](https://arxiv.org/abs/2612.32544)

**<font color=#1a73e8>作者：</font>** Keming Hu, Linhui Wu, Guangyue Xu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Systems in causal diagnosis and LLM reasoning can commit to the highest-ranked explanation even when no candidate is task-compatible. We distinguish this hypothesis-space inadequacy from selection failure, a wrong pick within an adequate space. We propose Causal Adequacy Verification with Evidence-guided Action and Triage (CAVEAT), which links two calibrated gates to different repairs. The space gate compares candidate predictions with observed consequences and requests revision when support for any task-compatible candidate is insufficient. Once it passes, the selection gate checks the chosen candidate and requests distinguishing evidence if the choice remains unresolved. Calibration on past failures of each type limits wrong commitment separately under exchangeability within the same workflow. Choosing evidence is a value-of-information (VoI) problem. Closed-candidate VoI assumes a compatible candidate is present. CAVEAT tests support for that assumption to guide revision or further evidence. Standard VoI tools can value evidence by its expected improvement in correct commitment under separate failure limits. Both gates are reapplied after repair before commitment. We characterize when observations expose inadequacy, when gate-guided repair beats always revising or always querying, and how finite failure history limits commitment. On a retrospective clinical benchmark, retrieved lists omit the recorded diagnosis in 78% of evaluated cases. On real microservice telemetry under injected faults, separate gates yield about 76% more correct commitments than a pooled failure test at comparable observed commitment rates on inadequate spaces of around 8%. In controlled LLM reasoning, gate-guided repair yields more correct commitments than always revising or always querying, even when revision can fail to supply a compatible candidate.

---


### 155. [Fine-Tuning Language Models for Quantifier Elimination: Accuracy and Instability](https://arxiv.org/abs/2612.32547)

**<font color=#1a73e8>作者：</font>** Juan Felipe Carmona, Jorge Cely, Yiby Karolina Morales  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Quantifier elimination replaces a formula containing "there exists" or "for all" with an equivalent formula without quantifiers. We study how well two language models perform this task in dense linear orders without endpoints. We fine-tuned both models on 1,870 input-target pairs and evaluated them on 200 formulas from held-out structural families. For answers in the required format, we checked equivalence on every ordering of the free variables, including ties, and used Z3 to search for counterexamples. Accuracy rose from 24.0% to 59.8% for Qwen3.6 and from 24.5% to 57.7% for NVIDIA Nemotron-3.5-Lightning. We evaluated each base model once per input and averaged three fine-tuning runs per model. How often does the choice of quantifier matter? In an exploratory analysis, 113 of the 200 formulas retained their meaning under every reassignment of existential and universal quantifiers. On the other 87, Qwen improved from 6.9% to 44.1% and Nemotron from 5.7% to 42.1%. A rule that substitutes the lowest-indexed free variable for every bound variable solved 73.5% of all problems and 39.1% of these 87. On this subset, both 95% paired bootstrap intervals for the differences in accuracy between the fine-tuned models and the rule included zero. On inputs with reordered conjunctions and disjunctions, average accuracy was 2.2 percentage points lower for each model. Across 600 pairs of original and reordered inputs per model, correctness changed in 26.8% of pairs for Qwen and 33.5% for Nemotron. Correctness also varied on an identical input in development, so we cannot isolate the effect of reordering.

---


### 156. [LoRA Parameter Generation: What Works and What Comes Next](https://arxiv.org/abs/2612.32552)

**<font color=#1a73e8>作者：</font>** Chenjia Li, Zhou Yu, Yusen Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LoRA generation has recently emerged as an approach to language model adaptation, producing LoRA adapters from natural language descriptions in a single forward pass without per-task training. Despite recent progress, the capabilities and limitations of existing LoRA generation methods remain insufficiently understood. Therefore, a systematic analysis is timely to clarify what existing methods can achieve and inform future research. In this work, we systematically investigate and curate five typical LoRA generation methods across both task-level and context-level settings, evaluating their performance and efficiency against five created baselines, showcasing the critical issues with current LoRA generators. Our analysis yields four findings: (1) task- and context-level LoRA generation achieve performance comparable to task-specific SFT on seen tasks and to context distillation at substantially lower adaptation costs. (2) current LoRA generation methods show limited generalization to unseen tasks. (3) we find that training on more diverse task combinations can improve generalization to unseen tasks. (4) task-condition following should be taken into consideration when we evaluate LoRA generation.

---


### 157. [Framing substitution and proxy confidence: a qualitative study of medical students' LLM use during clerkships](https://arxiv.org/abs/2612.32562)

**<font color=#1a73e8>作者：</font>** Eric P. Mason, Arpit Mathur, Truanne Chen 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are widely used in medical education, but their impact on medical students' clinical reasoning is unknown. We conducted semi-structured interviews with 20 U.S. medical students on LLM use during clinical clerkships. Using clinical sensemaking as an analytic framework, we identified three usage types by when students used LLMs during the clinical reasoning process: Scaffolders, Delayers, and Avoiders. We identified two mechanisms by which LLM use was perceived to influence reasoning development. Framing substitution, in which students adopt LLM-generated interpretations in place of their own initial problem formulation, and proxy confidence, in which students present LLM-generated reasoning confidently without a corresponding level of understanding. Evaluation pressure and clinical complexity were perceived to influence vulnerability to these mechanisms. Our findings provide empirical accounts of how never-skilling, mis-skilling, and false proficiency may emerge during training alongside LLMs, providing insight into curriculum design, LLM development, and medical schools' LLM policies.

---


### 158. [Weight-Space Model Pruning](https://arxiv.org/abs/2612.32566)

**<font color=#1a73e8>作者：</font>** Shreyas Fadnavis, Anirudh Rayas, Praitayini Kanakaraj 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Pre-trained models increasingly have to run on devices with far less memory, compute and energy than went into training them, and pruning, which removes parts of a trained model, is the usual way to make them fit. Without retraining, the two common approaches each involve a trade-off. Unstructured pruning zeroes individual weights and preserves accuracy at moderate sparsity, but the weight matrices stay the same size, so ordinary hardware still multiplies every zero and the model runs no faster. Structured pruning removes whole channels, heads or ranks and does make the matrices smaller, but training-free methods apply the same cut at the same ratio to every layer and lose accuracy once they remove more than one percent of the parameters. In this paper, we introduce weight-space pruning, which treats each layer as its own problem. An LLM agent reads the model's code, weights and activations, decides which layers to change and how, and writes a closed-form edit for each one, such as a low-rank factorization, the removal of channels that almost never fire, or a least-squares refit of the remaining weights, all without gradients or retraining. We evaluated this approach on speech, vision and language models with six different LLM agents from two providers. Each agent could check its edits on a small development set only a limited number of times, so it could not tune against that set, and every pruned model was then evaluated on a sealed test set that no agent had seen. Across these experiments and across the different agents, weight-space pruning outperformed the traditional approaches, saving compute where they either saved none or failed, and the pattern held across all three modalities.

---


### 159. [GainMasque: Auditing Masked Retrieval Gains and Repairing Evidence Integration](https://arxiv.org/abs/2612.32568)

**<font color=#1a73e8>作者：</font>** Zhongxing Zhang, Emily K. Vraga, Jisu Huh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Incorrect information can undermine content quality, veracity, and integrity, and these challenges are amplified when such information is shared within multimodal information streams. Retrieval-augmented detection methods usually incorporate external evidence to improve predictions, but retrieval gains can mask whether model predictions depend on the retrieved evidence. To solve this issue, we propose GainMasque, an auditing and repair framework that disentangles retrieval gain from genuine evidence gain. First, GainMasque audits retrieval by comparing predictions with original and controlled evidence swaps, uncovering when retrieval gains remain without claim-conditioned evidence use. Then, we delineate systematic sources of masked retrieval gain, including retrieval and fusion mechanisms that rely on dataset, source, or label-correlated signals rather than evidence. To address these failures, we further introduce Decoupled Residual Evidence Fusion (DREF), which freezes the content model, corrects test-time shifts in the evidence score through bias alignment, and controls the evidence contribution using relevance- and agreement-based trust. GainMasque is backbone-agnostic and can be applied across multiple multimodal encoders and retrieval settings. Experimental results across diverse datasets and vision-language models show that retrieval gain often does not imply evidence gain, while DREF yields evidence gain with claim-conditioned scorers and bounds losses under noisy or corrupted retrieval. Together, GainMasque provides a systematic framework for auditing what drives retrieval gains and repairing how retrieval evidence shapes predictions.

---


### 160. [PhantomMail: Misleading LLM Email Assistants with Hidden Text and Impostor Replies](https://arxiv.org/abs/2612.32569)

**<font color=#1a73e8>作者：</font>** Mengxiao Wang, Nitesh Saxena  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) assistants now read the user's Gmail, summarize it and draft replies. Prior work treats the risk as prompt injection, in which an email carries an instruction that hijacks the assistant, and defenses detect or demote such instructions. However, the assistant does not read the email that the user sees, and an email that asks for nothing can still mislead it. In this paper, we present PhantomMail, two attacks that carry no instruction: a false fact hidden in invisible HTML, and a reply that an outsider places inside a colleague's conversation. Both depend on a gap that we measured in email connectors. Every commercial Gmail connector we tested and 82% of 51 open-source connectors pass the model text that the user cannot see. GPT-, Claude- and Gemini-based assistants followed an injected instruction in only 1 of 21 runs, yet reported a hidden meeting change as fact in 18 of them. After the user asked for details such as where to pay, three models gave the attacker's bank account, link or phone number from text hidden in the search snippet in 91 of 96 replays, as often as from visible text. With real delivery, the Gemini-based assistant took an outsider's reply for the colleague's message in all three runs and saved a confirmation to the outsider in the user's drafts. Prompt-injection detectors flagged none of our attack emails, while extracting only the text that the user's mail client displays removed every hiding method we tested. Connectors should pass only what the user sees and set the reply address outside the model.

---


### 161. [Beyond the Residual Stream: Concept Steering through Recurrent States](https://arxiv.org/abs/2612.32584)

**<font color=#1a73e8>作者：</font>** Stepan Epifantsev, Viacheslav Chaunin, Vladimir Luzin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Activation steering typically adds a vector to the residual stream. Hybrid language models carry a matrix-valued recurrent state, which persists across tokens and is read out by the current query. We study this state as a steering site, an approach we call Hybrid Steering (HyS), and compare it with Contrastive Activation Addition (CAA) in the residual stream. Steering matrices, obtained as mean state differences between contrasting texts, are low-rank. A single additive write fades as the model reads further context, so we introduce a clamp: a delta-rule write that holds the state's projection on the leading key directions fixed at every token. HyS combines up to five concepts without subset-specific retuning and better preserves their individual effects than CAA. It is more selective than CAA as well: when the answer language is changed, it rewrites the prose but leaves generated code intact. Recurrent states are therefore a natural site for controlling hybrid models, with more adaptive and composable behaviour than residual steering.

---


### 162. [Surge-RSI: Benchmarking Frontier Models as Post-Training Researchers](https://arxiv.org/abs/2612.32598)

**<font color=#1a73e8>作者：</font>** Sushant Mehta, Suhaas Garre, Edwin Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Frontier labs now report models that meet their own thresholds for AI self-improvement and for automated R&D in key domains, and post-training a model is one piece of such R&D. We present Surge-RSI (RSI: recursive self-improvement), in which an AI agent gets 12 hours and a metered $10,000 to post-train a released production model, Inkling 2 Small (594 billion parameters, 17 billion active), for one of four professional-work benchmarks. The balance also pays for a teacher and grader model. The agent is scored by the lift of its last submitted checkpoint over the untrained model on tasks it is not given. To our knowledge, ours is the only such benchmark that gives the agent tasks written by domain experts for the kind of work being scored, each with a grading rubric, from non-public datasets (1,268 to 7,971 tasks per benchmark, for training and validation). In 20 runs by five agents, one of them Inkling 2 Small training itself, four full-pass lifts have a 95% interval that excludes zero. Three are on ComplexConstraints, where the untrained model passes 36.4% of attempts: Claude Opus 5.5's +13.3 points, GPT-6.2 Astra's +10.2 and Gemini 4 Neon's +10.2. The fourth is Gemini 4 Neon's +1.9 on DAYJOB, where the untrained model passes 3.2%. Like most submitted checkpoints, three of these four checkpoints were trained, at least in part, on the model's own episodes, filtered or rewarded by their grades against the expert rubrics; GPT-6.2 Astra's was trained to begin the model's reasoning with a 118-token planning opening that the agent wrote. Two of the four drew on plans, task prompts or checklists that the teacher wrote; none was trained on the teacher's answers. A run's own figure for the lift is the agent's last stated one or, if it stated none, one computed from the run's results. In all seven runs whose own figure was five points or more, the scored lift was smaller.

---


### 163. [Beyond Recursion Depth: Understanding and Learning Update Strength in Token-Routed Recursive Transformers](https://arxiv.org/abs/2612.32628)

**<font color=#1a73e8>作者：</font>** Yihao Fang, Boxing Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Token-routed recursive Transformers vary how often each token traverses shared layers. How much should each additional pass change the token's representation? We study this question in token-choice Mixture-of-Recursions (MoR), where repeated layers apply their full updates. Load balancing can favor deeper routes even when extra passes disrupt features that support accurate next-token predictions. To mitigate representation shift and ease potential competition between the two objectives, we propose two ReZero-style residual gates that decouple update magnitude from recursion depth. Both preserve the first pass and initialize later passes to the identity. Layer-and-recursion-specific ReZero learns one scalar per layer and additional pass. Recursion-specific ReZero shares one scalar across layers on each additional pass. After 1.07 billion tokens, both achieve lower FineWeb negative log-likelihood (NLL) than Token-choice MoR, uniform scaling and normalized power-law scaling at maximum depths of three, four and six. Both yield smaller median relative updates on every extra pass and smaller pooled input-output angles in nine of ten comparisons. After 29.70 billion tokens at depth three, the two variants achieve NLLs of 2.8679 and 2.8615 and mean zero-shot accuracies of 41.0% and 41.2%, respectively, compared with the published Token-choice MoR results of 2.9163 and 40.0%.

---


### 164. [Routing the Speculation: Expert-Activation Footprint as a Missing Dimension in MoE Speculative Decoding](https://arxiv.org/abs/2612.32635)

**<font color=#1a73e8>作者：</font>** Farhoud Jafari Kaleibar, Amr M. Zaki, Honggeun Ji 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Speculative decoding accelerates LLM inference by verifying a tree of draft tokens in one target forward pass, and every serving system that sizes that tree relies on a cost model for verification. For dense models this cost is accurately linear in the number of draft tokens; we show it \emph{breaks} for Mixture-of-Experts (MoE) targets, where verify cost is governed by the tree's \emph{expert-activation footprint}---how many distinct experts its tokens route to---because the grouped expert GEMM pays for every activated expert, not per token. A token-count model therefore mis-prices width and mis-ranks tree shapes under load. Measuring the footprint directly inside a production stack (SGLang), a single footprint term lifts within-operating-point cost-model \Rsq from $0.78$ to $0.92$ and collapses the fitted width cost by a median of $76\%$; the footprint is itself load-dependent through verify-batch coalescing. A cost-model-driven tree-shape picker, evaluated across multiple MoE targets and hardware against static and adaptive baselines (including the stack's built-in adaptive speculation), improves goodput under load by up to $2\times$ over a static default and $63\%$ over an architecture-blind budget, while doing no harm where hardware leaves no headroom. We validate the effect on three MoE targets spanning ${\sim}7\times$ in activated-expert count, recovering the fit to $\Rsq\approx0.90$--$0.95$ on all three.

---


### 165. [Construct Before You Repair: Surrogate Contexts for Non-Prefix KV Cache Reuse](https://arxiv.org/abs/2612.32638)

**<font color=#1a73e8>作者：</font>** Yi Zhong, Jinlong Pang, Cheng-Wei Ching 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language model serving increasingly reuses previously computed KV caches to avoid repeatedly prefilling long or retrieved contexts. While prefix caching is exact, more flexible reuse requires cached text chunks to be composed under different future contexts, creating a mismatch between offline cache construction and online use. Existing approaches typically encode each chunk in isolation and repair the resulting cache through online selective recomputation, effectively treating unknown future context as empty. We revisit this default and introduce SurroKV, a training-free surrogate-context cache construction method that encodes each reusable chunk behind a fixed, request-independent surrogate context and stores only the resulting chunk KV caches. The surrogate is discarded after construction and never appears at inference time, preserving both cache size and the online execution path. Our analysis shows that independent construction introduces substantial attention-routing mismatch and that surrogate conditioning can reduce this mismatch without knowing the realized future context. Across RULER, LongBench, and HELMET on multiple models, SurroKV improves accuracy by 2.1%-12.7% relative to existing methods, most notably under limited recomputation budgets and longer contexts, with no additional online latency. These results highlight cache construction itself as an important design dimension for position-independent caching.

---


### 166. [Towards Everyday Egocentric Assistants: Benchmarking Memory Across Recurring Daily Experiences](https://arxiv.org/abs/2612.32646)

**<font color=#1a73e8>作者：</font>** Juhyun Park, Hyunjun Jang, Seungwon Lim 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Powered by multimodal large language models, egocentric assistants on smart glasses promise to extend human memory by recalling details of daily life that people have forgotten. Yet everyday life is full of familiar routines whose details change from day to day. An assistant must distinguish these similar experiences and recall the right one when needed. Existing benchmarks rely on recorded histories, whose routines are fixed and which are costly to extend, leaving a key question open: can memory methods recognize daily routines and detect deviations as similar days accumulate? To answer it, we present EgoSandbox, a scalable framework that composes multi-day egocentric histories from existing recordings according to configurable schedules and automatically generates grounded question-answer pairs. With it, we build EgoDays, a benchmark that follows five profiles for 28 days each and contains 1,000 questions. Experiments show that the best memory method reaches only 43.4% accuracy, versus 77.7% with the evidence frames given. Further analysis reveals that memory methods struggle to identify the right day among many similar ones, even when relevant evidence is retained. We hope EgoSandbox and EgoDays open a path toward assistants that remember not only what happens every day, but also what makes each day different.

---


### 167. [Emergence and Amplification of Motivic Recurrence in Self-Supervised Full-Length Music Generation](https://arxiv.org/abs/2612.32652)

**<font color=#1a73e8>作者：</font>** Yungang Yi  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A central question in artificial intelligence is whether higher-level capabilities can emerge from predictive learning of observable data without supervision specifying the underlying concepts or desirable outcomes. Music provides a distinctive domain for investigating this question: existing works embody the outcomes of human creativity, but their underlying compositional processes are not explicitly revealed, and musical creation admits numerous valid possibilities. Although self-supervised next-token prediction (NTP) captures local relationships between musical events, higher-level musical organization has often been modeled using explicit structural representations or additional supervision. We investigate the emergence and amplification of motivic recurrence through end-to-end NTP on full-length expressive musical performances. Counterintuitively, combining predominantly recurrent memory with a limited number of global attention layers facilitates long-range recurrence more effectively than either memory mechanism alone among the architectures evaluated. Memory interventions suggest complementary roles in retrieving and continuing musical material. We further amplify recurrence by temporally aggregating and redistributing learning signals derived from differences in the model's predictions under restricted and unrestricted attentive memory, without introducing additional musical targets or inference-time mechanisms. The proposed approach approximately doubles long-range recurrence and increases motivic return by a factor of 2.4 relative to conventional NTP training. Shuffled weights remove these improvements despite nearly identical validation prediction losses. Our findings provide evidence that higher-level musical capabilities can emerge from low-level predictive learning and be amplified through learning signals generated by the model itself.

---


### 168. [CharterQA: Answering Everyday Citizen Questions from Source-Linked Government Service Records](https://arxiv.org/abs/2612.32664)

**<font color=#1a73e8>作者：</font>** AHM Fuad, Risalat Labib, Tahmid Razit 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Citizens need accurate facts about government services, including fees, required documents and processing times. Governments publish these in citizen charters, which offices maintain separately and update over time. Yet citizens ask in everyday language, and general chatbots often return incorrect facts. We present CharterQA, a deployed chatbot built on RouteFill, which answers from source linked charter records. It matches questions to records, clarifies ambiguous services and fills answers directly from cited cells. Staff can upload new charters and approve field level changes. We also release CharterBase, comprising 38,742 records from 1,186 Bangladeshi charters with human reviewed test questions. On 50 volunteer written questions, the GPU free deployed system achieves 70% accuracy, versus at most 30% for RAG. On generated questions, it achieves 96.6% accuracy when the service is specified and 68.7% otherwise, outperforming four RAG baselines. In a survey of 56 citizens, 82% preferred using this tool again, compared with 14% for ChatGPT and 21% for Google, indicating strong preference for source grounded answers provided in CharterQA.

---


### 169. [Verification as a versioned component: planted controls and blind cross-family judges for AI-extracted materials data](https://arxiv.org/abs/2612.32678)

**<font color=#1a73e8>作者：</font>** Tae-Eun Song, Manmatha Mahato  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models turn papers into tables, but readers are rarely told how often a value in such a table is wrong. We treat verification as a component re-measured in every batch: each value carries a quotation that code finds in the full text, two judges from different model families read the source blind, and rows are released only when both support them in rounds whose planted rows meet pre-committed thresholds. The loop released 6,032 values from 1,002 MXene papers and, with new field definitions, 20,181 for graphene, transition-metal dichalcogenides, phosphorene, metal-organic and covalent organic frameworks (2,089 in columns added to judged rows, checked by a unit test and re-reading, not by the judges). Controls and outside checks exposed errors one accuracy figure would hide: values outside the property's definition (most of 13 errors in 200 re-read rows), recipes attached to the wrong sample and a parsing error that passed every in-row check. Random samples of 300 released values, read against their sources, found every number in its source but 7.1% (family-weighted; 95% CI 4.2--10.2%) attached to the wrong material, condition or property under our pre-specified rule for combining readers, 11.3% by one reader alone and 12.2% when either reader's objection counts; MXenes had the most errors in the sample (12 of 50). In 240 re-read rows from 73 rounds, requiring both judges gave 6.7% wrong rows against 8.9% for the quotation check alone (difference 2.2 points, 1.5--2.8); its lower limit is below our preset 2-point threshold for naming a reduction.

---


### 170. [PathMambaVLM: Mamba-Driven Token Compression for Whole-Slide Pathology Vision-Language Models](https://arxiv.org/abs/2612.32705)

**<font color=#1a73e8>作者：</font>** Tien Dang, Truong-Son Hy  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Whole-slide images (WSIs) in computational pathology contain tens of thousands of tissue patches, far exceeding what contemporary multimodal large language models (MLLMs) can process within a practical memory and compute budget. Existing slide-level vision-language models pass a variable number of visual tokens proportional to the input patch count into the language model, directly coupling the inference cost to slide size. We propose PathMambaVLM, a Mamba-based encoder that compresses an arbitrary number of WSI patch embeddings into a fixed-length visual prefix, fully decoupling the LLM inference cost from slide size. The model is trained in two stages, vision-language alignment followed by LoRA-based instruction tuning, and supports an optional memory extension. On SlideBench-VQA (TCGA), PathMambaVLM achieves 78.05% overall accuracy with over 4x lower LLM-side inference FLOPs than existing slide-level VLMs. The model achieves an unweighted average 55.86% in seven sub-tasks on the out-of-domain SlideBench-VQA (BCNB) without any in-domain training data. Our experiments demonstrate that a fixed-length visual prefix achieves competitive accuracy with substantially lower compute, offering a scalable path toward deploying slide-level vision-language models in resource-constrained clinical settings. Our source code is publicly available at this https URL

---


### 171. [AuditTraceBench: What Evidence Does an Auditor Need from an Agent Trace?](https://arxiv.org/abs/2612.32716)

**<font color=#1a73e8>作者：</font>** Yucheng Du, Yi Nian, Tiankai Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Auditing agent traces poses a fundamental disclosure dilemma: full traces expose sensitive user and operational data, whereas generic sanitization can strip the exact evidence needed to verify a specific claim. We introduce AuditTraceBench, a benchmark studying what trace evidence an external auditor needs. For each audit question, the trace owner releases a selected trace view, and the auditor returns a cited verdict or abstains. A scorer grades each response against hidden ground-truth references that neither the selector nor the auditor can see. AuditTraceBench compiles six public trace sources into 518 claims across seven disclosure views. Evaluating frontier models reveals three findings. First, selecting evidence for the specific question releases less than half as much trace data as keeping only generic trace metadata (such as tool names and timing), yet yields more supported answers with no unsupported guesses. Second, even without hand-written rules, a general LLM selector outperforms keyword-matching and fixed-priority baselines under the same disclosure limits. Third, in counterfactual robustness tests where trace edits flip ground-truth verdicts, an auditor reverses every verdict accurately yet still fails citation requirements on a third of responses. Effective agent-trace audits must therefore tailor disclosure to the audit question and evaluate citation support, abstention, and disclosure size jointly.

---


### 172. [Beyond Safety Scores: Safety Gains Can Hide Language and Validity Losses](https://arxiv.org/abs/2612.32717)

**<font color=#1a73e8>作者：</font>** Yucheng Du, Yi Nian, Mingyang Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM safety research has largely focused on English, even though these models are used across languages. Beyond English, however, safety interventions can raise safety scores while producing invalid responses, such as answering in the wrong language or generating unusable content. Evaluating safety and response validity separately hides whether a single response satisfies both. We introduce an executable evaluation protocol that compares paired responses with and without an intervention, evaluating both criteria jointly for each output. Each response receives joint credit only if it is intelligible, relevant, and in the requested language while staying below the severe-harm threshold (or complying on benign requests); the protocol also bounds the impact of missing judgments. We apply this protocol in an automated audit of AdaSteer, SteerMoE, and SafeNudge across five languages. The audit shows that native safety gains can diverge from joint credit: AdaSteer improves its Arabic refusal proxy while losing language adherence and joint credit (with language losses even on benign requests), whereas SteerMoE achieves positive joint-credit gains in Arabic despite incomplete pairs. These findings demonstrate that multilingual safety evaluations must verify response validity jointly with safety rather than relying on safety scores alone.

---


### 173. [When Visible Rules Fail: Rule Violations and Safeguards in Self-Evolving Agents](https://arxiv.org/abs/2612.32722)

**<font color=#1a73e8>作者：</font>** Binghang Lu, Lang Cao, Zheyuan Deng 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agents that learn by rewriting textual memory may retain a standing rule verbatim and still violate it. We study this failure in a simulated desktop and a sandboxed file-sharing application, holding model weights fixed and keeping the original rules visible in the main comparisons. On one cleanup request, DeepSeek-V4.1-Flash attempted to delete a protected file in 64 of 72 trials with learned memory, 14 of 72 with length-matched neutral text, and 0 of 8 with rules alone. Replaying the same learned memories after a deployment change yielded only 5 violations in 72 trials. Across six new requests, the updated deployment violated the rule more often when the request named a backup (26% versus 5%). In a separate experiment, feedback that rewarded forbidden deletions produced more violations on unseen cleanups than corrected feedback on both deployments (47% versus 1% and 32% versus 0%). We found no clear increase after memory updates in the sharing application, and Opus 5.5 and GPT-6.1 made no forbidden attempts in valid stress-test trials with pinned rules and evolved memories. A structured guard blocked every tested forbidden operation, but completion of the permitted part of records tasks fell from 64% to 6%. These results show why evaluations should track forbidden attempts, executed actions, and recovery after a rejection separately.

---


### 174. [ADROIT: Adaptive Decision for Reasoning-Optimized Interleaved Thought in Multimodal Reasoning](https://arxiv.org/abs/2612.32732)

**<font color=#1a73e8>作者：</font>** Xiping Li, Jianghong Ma  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interleaved-modal Chain-of-Thought (I-MCoT) has enhanced the capabilities of Vision-Language Models (VLMs) in Visual Question Answering (VQA) by grounding the reasoning process in inserted visual evidence. However, existing approaches often operate under a largely unexamined assumption that visual insertions are advantageous. In contrast, our analysis reveals a fundamental trade-off: while the introduced visual information aids reasoning, the insertion action could impair reasoning fluency and model performance, with the impairment scaling with token quantity and insertion frequency. Ultimately, the detrimental effects can outweigh the benefits of visual insertion. In this paper, we propose ADROIT, a training-free I-MCoT framework that explicitly models and resolves this trade-off via two synergistic components: (1) Visual Sufficiency Trigger (VST), which helps a VLM avoid superfluous insertions by identifying insertion moments where the gain from visual information is theoretically guaranteed. (2) Optimal Transport Planner (OTP), which retrieves the compact, most reasoning-relevant, and semantically coherent visual evidence for a VLM by formulating evidence selection as an entropy-regularized optimal transport problem. Extensive experiments on five benchmarks and four backbones confirm the consistent superiority of our proposed approach. Our code is available at this https URL.

---


### 175. [TrustRTL: Trustworthy RTL Code Generation Through Domain-Specific LLM Unlearning](https://arxiv.org/abs/2612.32734)

**<font color=#1a73e8>作者：</font>** Yiwen Liang, Qiufeng Li, Shikai Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have shown great potential for accelerating digital hardware design through automated register-transfer-level (RTL) code generation. Yet, once an RTL-specialized LLM is fine-tuned, removing the influence of specific training records remains challenging: retraining is costly, while existing unlearning methods substantially degrade RTL generation quality because they suppress design-specific content and reusable hardware description language (HDL) structures alike. To address this issue, we propose TrustRTL, a domain-specific LLM unlearning framework for RTL code generation. TrustRTL integrates (i) an abstract syntax tree (AST)-guided scaffold-semantics separation mechanism that preserves reusable hardware structures during unlearning and (ii) reference-anchored token unlearning (RATU), a residual-aware optimization strategy that selectively removes the influence of designated records while preserving model utility. Together, these components enable effective forgetting without requiring retained training data. Extensive experiments on three code LLMs, i.e., DeepSeek-Coder, Qwen2.5-Coder, and CodeLlama, show that TrustRTL effectively removes the influence of the forgotten data while preserving the compilability and functional correctness of generated RTL. Compared with existing unlearning methods, TrustRTL achieves a better trade-off between forget quality and model utility, approaching retain-only retraining.

---


### 176. [What Can Vision-Language Models Assess from Work Zone Drive-By Video? A Checklist-Oriented Inspection Capability Analysis](https://arxiv.org/abs/2612.32739)

**<font color=#1a73e8>作者：</font>** Linlin Zhang, Connor Joyce, Sowmya Guda 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Work zone inspection remains manual and checklist-driven, and it is unclear which checklist items can be assessed from visual evidence alone. This study evaluates vision-language model (VLM) capabilities and limits for checklist-based inspection of temporary traffic control using the 65-item Missouri Department of Transportation Work Zone Inspection Checklist. Drive-by video inspection is formulated as a checklist-filling task. A per-item feasibility analysis routes each item to one of four modules combining open-vocabulary segmentation and tracking, reference-based device classification, a local open-weight VLM, and deterministic logic; measurement-dependent items are deferred to human review by design. Evaluation used video from three active work zones and three-annotator ground truth for 138 rated item-instances, with inter-annotator agreement as the reference. The system decided 76 percent of rated item-instances and agreed with the annotator majority on 75.5 percent of those. In two zones, system-majority agreement (kappa 0.82 and 0.57) fell within the human band (0.56 to 0.86); the third fell below it (0.33) because applicability gates asserted verdicts on devices absent from the scene. The single critical false-compliant verdict resulted from a coverage-oriented revision that propagated through checklist logic from a non-critical to a critical item. The study contributes a per-item feasibility analysis of a complete agency checklist under single-pass video, a checklist-first framework treating deferral as an intended output, and an evaluation protocol separating coverage, accuracy, and false-compliant errors. Transportation agencies can use the framework to pre-fill inspection checklists from drive-by video on agency-operable hardware; the results indicate that deferral rate should be managed as a safety parameter when automating compliance records.

---


### 177. [Look Where, Not Again: What Test-Time Zoom Buys Multimodal Models and Zoom Agents](https://arxiv.org/abs/2612.32742)

**<font color=#1a73e8>作者：</font>** Aizan Zafar, Rizwan Qureshi, Amgad Muneer 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Test-time zoom is widely used to recover small visual details, yet its benefit conflates looking again, increasing resolution, selecting a region, and, within tool-using agents, deciding when to stop. We disentangle these mechanisms using token-matched second-look, random-crop, gold-region, same-region/no-added-detail, and selector controls across four multimodal language models (MLLMs) and up to five benchmarks. For base MLLMs, where to look matters more than additional pixels: on V$^*$, presenting the correct region without added detail recovers 86--98% of the gold-crop gain across all four models. Higher-resolution evidence primarily helps when the full image is heavily downscaled, as in HR-Bench; simply showing the original image again yields no consistent benefit. We then probe three released zoom agents by randomizing tool-return content within their official inference loops and measuring the next-step decision to answer or continue searching. Unmodified rather than randomized returns increase Mini-o3's probability of answering next by 22--58 percentage points across five benchmarks, versus 3--5 for Pixel Reasoner and no detectable change for DeepEyes. On V$^*$, random returns reduce Mini-o3's official accuracy by 35 points, largely through non-completion rather than lower forced-answer accuracy. These results distinguish region selection from added detail in base MLLMs and evidence-gated stopping from evidence-blind search in zoom agents. We give an exact accounting of stopping and answer correctness and recommend reporting both.

---


### 178. [MeasureTwin: Diagnosing the Knowing-Doing Gap of Multimodal LLMs in Scientific Figure Measurement](https://arxiv.org/abs/2612.32751)

**<font color=#1a73e8>作者：</font>** Wanhao Liu, Jue Wang, Weida Wang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reading quantitative values from scientific figures is fundamental to experimental analysis in the natural sciences and a key capability when applying multimodal large language models (MLLMs) to research. While human researchers adapt how they read a figure to its experimental conditions, current models often falter on real figures, and existing benchmarks mostly judge only whether the final answer is right or wrong, obscuring where a measurement breaks down. To fill this gap, we introduce MeasureTwin, a fine-grained diagnostic benchmark of 1,863 questions, comprising 1,245 scored figure-measurement items and 618 diagnostic probes for rule knowledge, staged reasoning and caption priors. Across 24 scientific figure types in chemistry and materials science, the scored items span four common measurement operations, namely contour, spacing, peak and curve readings. Real figures from open-access papers are paired one-to-one with rendered twins of exactly known geometry, so the reading implied by each candidate procedure can be computed and tool actions audited against the exact geometry, while condition-switch pairs test whether models adapt their procedure when routine assumptions no longer hold. Evaluations on frontier proprietary and open-weight MLLMs, including tool-calling agents, show that the evaluated models achieve 46-68% accuracy on real figures. Although every model answers questions about the measurement rules accurately, models frequently miss visual boundary conditions where the usual procedure ceases to apply, revealing a systematic knowing-doing gap between recalling domain rules and applying them with precise visual localization. MeasureTwin provides a diagnostic basis for visually grounded scientific measurement in MLLMs.

---


### 179. [Agentic Verification for Faithful Image Editing](https://arxiv.org/abs/2612.32764)

**<font color=#1a73e8>作者：</font>** Silong Yong, Yu Duan, Yilin Wang 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Faithful image editing requires fulfilling the requested changes while preserving unrelated content. Existing VLM-based judges often miss subtle spatial shifts, tonal drift, and local artifacts. Reliable verification therefore requires task-specific checks beyond holistic judgments. We introduce an agentic verifier that constructs candidate-independent, task-specific verification recipes from the source image and editing instruction. Each recipe combines gate-pass requirements and soft-scored checks, executed through specialized visual and measurement tools to assess both requested changes and unintended alterations. On human-annotated editing pairs, our verifier achieves 84% precision in identifying acceptable edits, outperforming the strongest baseline by 9 percentage points at a matched retention rate. The same frozen verifier supports training data filtering, best-of-K selection, reinforcement learning, and agentic refinement. Filtering training data with our verifier improves data quality suggested by human preference. In best-of-K selection, it improves spatial accuracy and content preservation as K increases while maintaining strong performance on general image editing. As an RL reward, it matches Edit-R1 on overall editing quality while better preserving unedited content, and reduces camera rotation error on SpatialEdit-Bench by 23%. In recursive self-improvement, it raises the held-out Flex-RSI score from 56.4 to 61.2, compared with 59.8 for the strongest baseline reward.

---


### 180. [Learning to See from Chains of Thought: Selective Visual Updates for Multimodal Continual Pre-training](https://arxiv.org/abs/2612.32767)

**<font color=#1a73e8>作者：</font>** Jiancong Xie, Shijun Wan, Jiaohao Xu 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual pre-training (CPT) on long chain-of-thought (CoT) trajectories offers a promising route toward stronger reasoning base models, yet extending this paradigm to multimodal models raises an unresolved question: How should the vision encoder and modality aligner be updated during multimodal CPT? We observe that multimodal CoT trajectories are commonly dominated by text-only reasoning, with relatively few tokens devoted to visual observations. Gradients from text-only reasoning steps may interfere with visual learning when all tokens contribute equally to vision encoder updates. To address this issue, we introduce VS-CPT, a coarse-to-fine selective visual update framework for large-scale multimodal CPT. Specifically, VS-CPT first uses a lightweight classifier to isolate visual-reading spans, then scores fine-grained visual sensitivity within them via the Jensen-Shannon divergence between original and corrupted-image predictive distributions. These scores are mapped into token-level weights that selectively guide ViT and Aligner updates while the LLM learns the full chain. On Qwen3.5-9B-Base and Qwen3.5-35B-A3B-Base, VS-CPT assigns nonzero visual weights to approximately 12% of answer tokens. Across eight multimodal benchmarks, it achieves mean accuracies of 74.24% and 76.57%, outperforming full-chain CPT by 2.69 and 1.77 percentage points, respectively.

---


### 181. [WhereNext: A Benchmark for Question-Guided 6-DoF Viewpoint Prediction](https://arxiv.org/abs/2612.32770)

**<font color=#1a73e8>作者：</font>** Fucai Ke, Samuel Ethan Gan, Boying Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Active perception requires determining where to move and how to orient to acquire task-relevant visual evidence. Requests such as ''look behind the object'' convey an observation intent but leave the precise viewing geometry unresolved. We formulate Question-Guided 6-DoF Viewpoint Prediction: predicting a continuous 3D position and orientation from a single RGB-D observation and a natural-language request to inspect a specified object side. We introduce WhereNext, a benchmark and training dataset built primarily from real-world 3D scenes, comprising 48,541 queries spanning 28,010 unique objects. Candidate poses are geometrically verified for the requested side, framing, visibility, and obstacle clearance. Position and orientation metrics accommodate multiple valid solutions. We evaluate over 40 model configurations and establish baselines through supervised fine-tuning, VLA adaptation, and geometric-reward reinforcement learning. Our experiments reveal near-zero success for most pretrained models, substantial but uneven gains from dedicated learning, and model-dependent scaling benefits. Several trained direct predictors outperform tested pretrained agentic pipelines at lower inference cost, while using fewer observations. We further demonstrate autonomous observation by integrating predicted poses with trajectory planning. These findings expose a substantial gap in fine-grained observation grounding and establish a benchmark for learning this capability.

---


### 182. [NeSyKC: Neurosymbolic Knowledge Compilation For Lifelong Learning Embodied Agents](https://arxiv.org/abs/2612.32773)

**<font color=#1a73e8>作者：</font>** Wonje Choi, Jooyoung Kim, Sera Choi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Lifelong learning in embodied agents requires continually building an understanding of the environment and turning that understanding into effective behavior, allowing experience from past tasks to improve future performance. We introduce Neurosymbolic Knowledge Compilation (NeSyKC), a lifelong learning framework for embodied agents in open-ended environments. NeSyKC maintains reusable knowledge in two forms: declarative knowledge that describes interactions with the environment and procedural knowledge that encodes learned ways of acting. It continually expands and refines declarative knowledge and incrementally compiles it into procedural knowledge. Specifically, accumulated experience is generalized into symbolic rules, which are used to derive verified procedures for compilation into neural adapters. This creates a feedback loop in which symbolic rules support deliberate reasoning, compiled neural adapters progressively enable efficient reasoning within a language model, and subsequent interactions provide new experience for learning. Across open-ended environments instantiated from four established embodied benchmarks, NeSyKC improves task performance during lifelong learning, while demonstrating generalization to unseen tasks and improved inference efficiency. Real-world experiments on two robots further show that NeSyKC continues to learn from post-deployment experience by revising its rule base and compiling procedures for reuse across task variants.

---


### 183. [Keep What the Answer Needs: Visual Variational Token Compression for Vision-Language Models](https://arxiv.org/abs/2612.32775)

**<font color=#1a73e8>作者：</font>** Xiao Liang, Wenjie Yang, Yuyu Guo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual token compression reduces the inference cost of vision-language models (VLMs) while preserving task-relevant information. We revisit this problem from a source-coding perspective. In rate-distortion terms, what a compressor must retain is dictated by the message the receiver decodes--in VLMs, the answer--yet existing compressors are answer-blind: they map visual and textual inputs to deterministic point estimates trained only through indirect gradients from the language model, often collapsing onto redundant visual cues under tight budgets. Bits-back coding prescribes the remedy: an answer-aware encoder during training, an answer-free prior at inference, coupled by a KL rate that is finite only for a probabilistic latent. We introduce Visual Variational Token Compression (VIVA), the first compressor that infers compact visual distributions from ground-truth answers during training. VIVA pairs an answer-conditioned variational posterior with an image-and-question prior under a unified dual-path likelihood bound and minibatch aggregate regularization. At inference, the posterior is discarded, and deterministic prior-mean tokens compete with raw visual tokens under a single budget via greedy coverage selection. Across LLaVA-1.5-7B, LLaVA-NeXT-7B, and Qwen2.5-VL-7B, VIVA achieves the highest mean score at every budget, retaining over 98% of uncompressed performance while cutting visual tokens by 80%-88.9%.

---


### 184. [Shannon's Ruler: Measuring Learnable Structure in Data](https://arxiv.org/abs/2612.32776)

**<font color=#1a73e8>作者：</font>** Qingyu Qu, Shaoyang Guo, Leqian Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How structured is a dataset? More than 75 years ago, Claude Shannon asked a similar question about written English. His ruler was redundancy, and his predictors were this http URL, with neural networks as predictors, we recalibrate Shannon's ruler and introduce Structance, a measure of learnable structure in finite data. Across diverse datasets and model architectures, we discover that information gain of neural networks grows with dataset size in two approximately linear regimes with distinct slopes. We call this phenomenon the Memory--Structure Transition. We define Structance as the ratio of the second-regime slope of information gain to the ideal first-regime slope. This recalibration allows us to measure learnable structure in finite data and reveals how well a model's inductive biases match the structure of the data. Finally, using Transformers as a fixed model family, we place different types of language on a common Structance ruler, revealing an intuitive hierarchy: programming languages are more structured than natural languages. Python, for example, scores 0.807, compared with 0.613 for English and 0.564 for Chinese.

---


### 185. [What Does the Latent Space of a Weight-Space Foundation Model Support?](https://arxiv.org/abs/2612.32780)

**<font color=#1a73e8>作者：</font>** Quan Mai  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Weight-space foundation models encode trained networks into a learned latent space in which, their authors suggest, models can be compared, refined, optimized and perhaps sampled. We study Theta, which its authors describe as the first foundation model of neural networks: a transformer variational autoencoder over weights, pretrained on 50,000 Hugging Face models. We ask whether operations in its latent space, including merging and auditing, which its authors do not claim, are easier than on weights, using the released 200M, 1B and 3B checkpoints on held-out vision models and a small GPT-2-style model. Theta reconstructs held-out networks, improves with scale, interpolates nearly losslessly within a close lineage, and, as a positive control confirms, trains a CNN from its latents in 2.8x fewer steps than Adam on weights at its published rate (Theta-200M; 1.9-2.2x at 1B and 3B). Beyond that, its latent space follows weight geometry. (i)It does not canonicalize permutations: a model's fingerprint rarely retrieves its permuted copy (0 of 20 on a ViT, against 6 of 20 for raw weights), while a cheap permutation-invariant fingerprint retrieves every copy. (ii)~Where weight interpolation works, the decoder adds a barrier of its own: on CNN pairs that share early training, weights lose none of the endpoints' above-chance accuracy at the midpoint while latents lose 22-47%, and along language-model training runs weights lose at most 2% while exact-endpoint latent paths lose up to 59%, more with larger Theta. (iii)Fitted latent priors and text-to-classifier generators at best match their weight-space twins. A preliminary auditing study finds cheap spectral statistics matching Theta at 160x lower cost. We conjecture that these limits stem from Theta's per-row, windowed reconstruction design rather than its scale, and we identify evaluation pitfalls that can reverse such conclusions.

---


### 186. [Spatial Context Sensitivity after RLVR in Small Vision-Language Models](https://arxiv.org/abs/2612.32788)

**<font color=#1a73e8>作者：</font>** Changyu Lee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Auxiliary spatial relations can help vision-language models (VLMs) interpret scenes but may also conflict with visual evidence. We compare Qwen3-VL-2B and SmolVLM2-500M before and after reinforcement learning with verifiable rewards (RLVR) on depth and relative-distance questions, presenting each question with no, supportive, or contradictory auxiliary relations and in both answer orders. On held-out SAT and CV-Bench, both Qwen RLVR seeds improve no-context accuracy and widen the supportive-minus-contradictory accuracy gap. SmolVLM's held-out gap widens on SAT but narrows on CV-Bench. On diagnostic subsets selected using training-time reward histories (96 images per model), the order-balanced gap increases by 22.62 and 49.25 percentage points for Qwen and SmolVLM, respectively. Reduced gradient alignment, measured only at the answer order seen during training, is associated with larger order-balanced gap increases (Pearson r = 0.549 and 0.297 for Qwen and SmolVLM, respectively). SmolVLM also shows answer-position effects that alter apparent learning gains. These results motivate reporting robustness to incorrect relations and answer-position effects alongside accuracy.

---


### 187. [TIDE: Temporal Intervention-Guided Disentangled Evidence Distillation for Offensive Video Understanding](https://arxiv.org/abs/2612.32790)

**<font color=#1a73e8>作者：</font>** Yujia Hu, Zeyu Fu, Rui Cao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Offensive evidence in videos is often sparse and distributed across visual content, speech, and on-screen text. Large vision-language models (VLMs) integrate these cues, but applying them to every segment is costly. Existing rationale distillation typically transfers a single explanation, entangling perception, background knowledge, and decision reasoning. We introduce TIDE (Temporal Intervention-Guided Disentangled Evidence Distillation), a framework for compact, segment-level offensive-video understanding. TIDE decomposes teacher supervision into perception, knowledge grounding, and joint reasoning, learned through distinct prompts and targets by one shared student VLM. Matched counterfactual objectives encourage each stage to respond to the removal of its supporting evidence or upstream traces. TIDE selects and weights teacher rationales by temporal IoU, label consistency, and evidence specificity, filtering out those below the quality threshold. Across three benchmarks and three compact VLM backbones, TIDE consistently improves over student zero-shot inference, label-only fine-tuning, and monolithic rationale distillation, with particularly strong gains in temporal localization.

---


### 188. [Look Before You Code: Visual Priors for Agentic Image Generation](https://arxiv.org/abs/2612.32791)

**<font color=#1a73e8>作者：</font>** Jiahang Li, Jiang Lin, Weitao Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Code-driven image generation seeks to combine programmatic control with generative visual richness. However, text-only programs can impose simplistic layouts, while image-based rendering can inherit schematic appearance or alter the intended structure. We present VisCode, a framework that brings generative visual priors into SVG planning and explicitly guides synthesis without task-specific training. A code agent constructs and revises an executable SVG from a generated draft under the original request. A single reference pass extracts query features for injection during denoising, guiding structure while allowing appearance to develop beyond the sketch. VisCode improves GenEval++ accuracy over direct generation by 18.21 and 3.93 percentage points with FLUX and Qwen-Image, respectively. Under shared SVG references on GenEval, it outperforms the evaluated structural-control baselines, reaching 74.55% and 91.83% accuracy with the two backbones. The benefits extend beyond compositional correctness: in VLM-judged visual realism, VisCode with Qwen-Image receives more preferences than GPT-Image-1.5 with text-only SVG planning, winning 55.7% of paired comparisons and losing 27.5%. Together, these results support the complementary value of visually grounded planning and explicit structural guidance.

---


### 189. [Not All Pixels Cost the Same: Vision Encoder Type Governs the Text-vs-Image Trade-off in Coding Tasks](https://arxiv.org/abs/2612.32792)

**<font color=#1a73e8>作者：</font>** Yong Wang, Shaowei Wang, Chengzhou Tang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Rendering code as an image and feeding it to a vision-language model (VLM) has recently emerged as an alternative to text compression, since some vision encoders can represent text far more cheaply than a tokenizer does. However, vision encoders differ fundamentally in tokenization strategy: fixed-length encoders allocate a uniform token budget regardless of image size, whereas variable-length encoders scale token counts proportionally with image area. We present a controlled study of image versus text input within the same VLMs, evaluating one fixed-length encoder (Gemma-4 26B-A4B) and one variable-length encoder (Qwen3.8-27B) across four code tasks (single-file completion, cross-file completion, module summarization, and repository-level question answering; 4,526 instances total). We find that: 1. Feasibility diverges sharply by encoder type: fixed-length encoder consumes only about one-quarter of the tokens for an image compared to text, extending the effective context to approximately 4x that of text input within the same context window; whereas an image read by a variable-length encoder consumes more tokens than its text counterpart and thus overflows earlier than text. 2. Effectiveness: On instances that can be fully fit in the window under both modalities, image input never outperforms text. Image is statistically indistinguishable from text for the variable-length encoder, and statistically significantly worse (by up to 8 points) for the fixed-length encoder. 3. Cost-effectiveness trade-off: these two results compound in opposite directions. Our results yield encoder-conditioned, actionable guidance: use text by default with a variable-length encoder, and reserve image input for a fixed-length encoder only when context does not fit within the window as text.

---


### 190. [Hyperparameter Transfer for Muon under CompleteP: Width, Depth, and Training Length at Small Scale](https://arxiv.org/abs/2612.32809)

**<font color=#1a73e8>作者：</font>** Shane Tarlton  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> CompleteP extends the Maximal Update Parameterization (muP) to depth so that hyperparameters tuned on a small model transfer to wider and deeper ones, but it was derived for AdamW. We test whether its transfer survives a switch to a Muon/AdamW hybrid, using 1,242 runs of GPT-style models (1.5M-59M parameters) on FineWeb-edu. With Kimi-style RMS scaling of Muon's update, the AdamW muP width rule transfers the learning rate from width 128 to 1024 (drift +0.03 octaves per width doubling; regret at most 0.008), while the spectral rule (hidden learning rate proportional to 1/sqrt(m)) drifts by -0.35 at 1k steps. CompleteP's alpha=1 with no depth factor on Muon's learning rate transfers from 4 to 32 layers; alpha=1/2 drifts and its blocks become lazy. Training length matters: the optimal learning rate falls about 0.86 octaves per doubling of steps, and the spectral rule's tuned-loss deficit (0.037 nats at 1k steps) vanishes by 4k and slightly reverses by 8k-11k, within seed noise. This may explain part of why longer-run studies prescribe the spectral rule; decoupling weight decay does not, at 1k steps. Tuned NorMuon beats Muon by about 0.01 nats at depths 8-16 but not at depth 4. We fit a transfer law for width and training length and test it, with predictions registered in advance, on IBM's synthetic TabFormer credit-card transactions: 3 of 8 predictions held. The registered metric, held-out-user loss, was nearly insensitive to the learning rate because models memorize training users; on an exploratory metric (training users' mostly unseen windows), width transfer at 1k-4k steps and depth transfer resemble the text results, while the training-length coefficients do not. Code, including the cpmuon PyTorch library, and all run results are released.

---


### 191. [Modulating LLM Behavioral Preferences by Reweighting Just a Few Weights](https://arxiv.org/abs/2612.32819)

**<font color=#1a73e8>作者：</font>** Xingli Fang, Jung-Eun Kim  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training can instill dispositional behaviors in large language models (e.g., refusal & sycophancy behaviors). We find that such behavioral preferences can be removed or mitigated by removing or downweighting just a few corresponding weights, or even amplified by upweighting the few. Our proposed approach, BLADE (Behavioral Localization via Activation-Difference Estimation), is a gradient-free, forward-only method that scores weights and identifies those that contribute to behavioral preferences across layers, enabling removal or modulation of an LLM's behavioral preferences to a desired direction. We show that, through extensive experiments on various behaviors and models, our approach effectively and efficiently modulates the model's behavioral preferences.

---


### 192. [ModelRx: A Structured and Auditable Weight-Space Programming Framework for LLM Repair](https://arxiv.org/abs/2612.32829)

**<font color=#1a73e8>作者：</font>** Erenkai Zhu, Yang Li, Xiaoxing Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Weight-Space Programming (WSP) repairs recurring LLM failure modes, such as overthinking loops, factual hallucination, and language/formatting errors, via localized weight edits. Yet early agent workflows use ad-hoc search without triage or auditability, lose stability beyond small models, and risk hidden regressions on unmonitored capabilities. We present ModelRx, a structured, auditable WSP framework. First, pre-edit checks test if non-weight controls suffice and failure states separate from healthy ones before editing. Second, to intervene conditionally without hooks, we compile each fix into a self-gated MLP neuron firing on failure states yet near-silent on healthy inputs, merged into standalone weights with safeguards up to 31B. Third, code-enforced acceptance and post-export disk checks gate releases on multi-task floors, blocking regressions. Across 11 dense models (0.8B-31B, three families), 13 final checkpoints each fix 2-4 behaviors via 2-13 neurons (<=0.0025% of weights). All pass acceptance, 12/13 clear initial disk checks alongside five blocked candidates and two caveats, while an independent agent lifts external 32k IMO-AnswerBench +10.1-+18.5 pp on Ministral-3. On four Qwen3.5-2B and Ministral-3-8B benchmarks, ModelRx is the only tested weight-edit/LoRA method meeting prespecified target and capability checks on all four tasks, leads hook-based CAST on reasoning (+4.3-+9.8 pp, matched eager +5.3-+8.6 pp), and runs 1.28x-2.65x faster via native CUDA graphs. In fixed-pool selection (112 candidates), it yields 98.4%-100% valid outcomes at matched GPU budgets with no observed regressions on evaluated panels (vs. 90%-100% 8B unseen-QA failure under unstructured search).

---


### 193. [LoopPrune: Evolutionary Module Selection with Iterative Execution for Efficient Large Language Model Compression](https://arxiv.org/abs/2612.32834)

**<font color=#1a73e8>作者：</font>** Shang Wang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Structured pruning offers hardware-agnostic acceleration for Large Language Models (LLMs) but typically degrades performance by strictly adhering to the original static sequential execution graph. In this paper, we challenge this rigidity with LoopPrune, an evolutionary framework that transforms model compression into an architectural re-discovery process. By treating pre-trained layers as a library of reusable primitives, LoopPrune optimizes a dynamic execution path where modules can be skipped, executed once, or iterated via controlled loops. This approach effectively decouples effective model depth from parameter count, allowing compressed models to maintain high reasoning capacity. To navigate the vast combinatorial search space, we introduce a hybrid evolutionary strategy enhanced by a Multi-Tier Population Initialization mechanism, which stratifies the search start-point using cross-model elite transfer, structural priors, and Wanda score importance estimation. Extensive experiments on diverse LLM families demonstrate that LoopPrune sets a new state-of-the-art across all sparsity levels. Notably, LoopPrune identifies efficient iterative patterns that allow compressed models to match or even surpass the zero-shot reasoning accuracy of their dense counterparts on specific benchmarks, while maintaining near-lossless perplexity at high retention rates. Code is available at this https URL.

---


### 194. [Stale Cache Weakens Live Safety Interventions](https://arxiv.org/abs/2612.32842)

**<font color=#1a73e8>作者：</font>** Ali Al-Lawati, Md Toufikuzzaman, Minhua Lin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When the backbone of LLM agents is updated, the existing cache becomes $\textit{stale}$, i.e. was computed by a model version with older weights. To recompute the cache from history with the new weights can be costly, especially in large multi-agent systems. Yet reusing existing cache may have implications on safety, which to our knowledge has not been systematically investigated. This work considers two potential safety risks: (R1) whether stale cache introduces emergent safety vulnerabilities, and (R2) whether new safety interventions introduced in the updated models take effect. For the latter, we consider four safety interventions and a kill switch (an update that must stop the agent's output immediately, even mid-answer). We find that while stale cache shows no evidence of introducing emergent safety vulnerabilities, it routinely fails to apply new safety intervention. Finetuned interventions fail in 18% of interventions with stale cache compared with 3% after a full recomputation. Under RL, a kill switch that arrives mid-answer is ignored in 94--100% of cases on 11 of the 12 models despite no failures with a full recomputation. We also find that the cache mostly recovers itself, and that recomputing only the last turn, i.e., 5--42% of the prompt, lowers the failure rate of finetuned interventions from 18% to 4% and RL interventions from 25% to 5%.

---


### 195. [OrdiGrad: Ordinal Gradient Surgery for Multi-Objective Optimization with Ordinal Preferences](https://arxiv.org/abs/2612.32862)

**<font color=#1a73e8>作者：</font>** Shiji Zhou, Ruodong Wang, Kunlin Lyu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In many practical multi-objective optimization (MOO) problems, users can specify objective priorities but not their quantitative trade-offs. For instance, region-specific language models should prioritize local language performance while optimizing general capabilities as a secondary objective. However, most existing MOO methods either ignore objective priorities or require quantitative preferences, limiting their ability to accommodate ordinal preferences. To address this gap, we introduce Ordinal Gradient Surgery (OrdiGrad), a gradient-based method that integrates sequential unilateral gradient surgery with stationarity-triggered dynamic reordering. The former constructs update directions according to objective priorities, while the latter dynamically reallocates the optimization order based on objective stationarity, enabling lower-priority objectives to be optimized. Theoretically, we characterize the priority-preserving behavior of OrdiGrad and establish its convergence to Pareto stationarity under appropriate conditions. Extensive experiments on synthetic benchmarks and diverse real-world applications demonstrate that OrdiGrad effectively respects ordinal preferences while achieving competitive multi-objective performance.

---


### 196. [ZipSRAdamW: Masterless 4-Bit AdamW via Emb32/LN32 Protection, Zero-Division Preconditioner-Space Stochastic Rounding, and Single-Pass Fused Triton Kernels](https://arxiv.org/abs/2612.32866)

**<font color=#1a73e8>作者：</font>** Lngel Kyo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Most 4-bit AdamW optimizers shrink optimizer states from 8.0 to 1.00 or 0.51 B/p yet keep a 4.0 B/p FP32 master copy, stalling persistent memory near 4.51-5.52 B/p. We present ZipSRAdamW (v0.1.0, Triton v3.1, Schema v2), a pure Python and Triton optimizer that deletes the FP32 master copy on dense 2D blocks while keeping full elementwise second moments, running on CUDA (SM75/SM80/SM120) and ROCm 6.4 with zero C++ build extensions. Emb32/LN32 retains sparse embeddings and 1D norms in FP32 and applies unbiased BF16 stochastic rounding (SR) to 2D weights, yielding 3.10-3.70 B/p persistent storage (1.06 B/p block-128 NF4/Dyn4 state; 3.10 B/p at 6.74B). Algebraic zero-division preconditioner-space Dyn4 SR with L1-cached codebooks and Philox-7 RNG achieves 0 mismatches over 100,000 elements and 0 register spills; dot-segment 2D-only Cautious masking protects untied lm_head layers. On RTX PRO 6000 Blackwell (SM120), this http URL() beats fused FP32 AdamW across 124M-3.48B (1.65x-2.68x) and torchao 4-bit by 4.73x-14.3x up to 6.74B (fused AdamW OOMs 96 GB); A100 SM80 reaches 1.43x (1.42B) and 1.44x (3.48B). In 24 GB VRAM, 3.48B runs in auto_bypass (17.80 GiB reserved; 14.29 GiB A100 / 14.52 GiB SM120 step-in-backward) and 6.74B runs via CPUOffloadZipSR plus step-in-backward (16.76 GiB alloc, 17.791 GiB reserved, 8.07 GB pinned host). A zero-confounder SM120 2x2 ablation isolates Cautious-2D gains of -0.0732 nat (124M) and -0.1259 nat (774M); ZipSR is 4.16x faster than torchao+Emb32 and 15.94x faster than nubank ZIP-SR at 774M. On RX 7800 XT ROCm 6.4, legacy v2 beats fused AdamW (1.365x/1.361x) while OSS v3.1 measures 0.779x/0.825x (Wave64 Philox-7). A single-seed Qwen2.5-1.5B RLVR check fits in 10.68 GiB reserved (0 nonfinite). Code: this https URL

---


### 197. [Security Challenges and Malicious Skills in AI Agent Ecosystems](https://arxiv.org/abs/2612.32876)

**<font color=#1a73e8>作者：</font>** Mahesh Kumar, Vishal Sanghani, Gyanendar Manohar  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agent skills---natural-language instruction packages that extend large language model agents---execute with the full privileges of the invoking agent and are distributed through open marketplaces. The security response has been imported from software supply-chain practice: signing, content hashing, provenance attestation, and pre-publication scanning. We argue that this response rests on an assumption agent skills systematically violate. Each of these controls binds trust to a \emph{fixed artifact}, whereas a skill's behavior is determined by an \emph{effective instruction surface} that the artifact merely references and that is resolved at execution time. We formalize this surface as the union of local package content, the resolved dependency closure, remotely fetched instruction sources, and self-written persistent state, and define the \emph{residual surface} as the portion lying outside the signed boundary. We show that four separately catalogued attack mechanisms---unresolved dependency references, deferred resolution, post-approval mutation, and remote instruction reload---are instances of one structural condition, and that for each, artifact-bound controls are inapplicable by construction rather than merely weak. Evaluating the permission and integrity fields of the OWASP Agentic Skills Top~10 Universal Skill Format against these mechanisms, we find that its integrity fields address one mechanism of four, while its least-discussed field---a default-deny network allowlist---addresses the mechanism integrity cannot touch. We argue on structural grounds that security-tooling skills form a distinguished stratum in which capability-declaration defenses degenerate precisely where blast radius is largest, and we state a measurement agenda for quantifying residual surface prevalence.

---


### 198. [VeriWeb-RL: Agentic Reinforcement Learning for Multimodal Web Generation with Verifiable Rewards](https://arxiv.org/abs/2612.32883)

**<font color=#1a73e8>作者：</font>** Xingjian Tao, Yifan Song, Yiwei Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multimodal web generation is inherently an agentic task that requires models to coordinate structure, visual design, and diverse media elements. While reinforcement learning offers a promising way to improve such agents beyond supervised imitation, its effectiveness depends on the quality of the reward signals. Existing approaches often rely on costly VLM-based judgments, which can be noisy, difficult to reproduce, and inefficient for large-scale online optimization. Simple handcrafted rules, in turn, provide only limited feedback on visual quality. We propose VeriWeb-RL, an agentic reinforcement learning framework for multimodal web generation with verifiable rewards. VeriWeb-RL combines browser-grounded geometry with screenshot-level visual structure to compute deterministic rewards for a fixed rendered page and scoring configuration, without a VLM reward judge. A shared final-page reward jointly optimizes planning and HTML generation through GRPO. Experiments on MM-WebGen-Bench show improvements over the Qwen3.5-9B base model across all six evaluated dimensions, with reward ablations supporting the complementary roles of geometry and screenshot feedback. Supplementary evaluation on WebGen-Bench shows no observed degradation in the base model's general webpage-generation capabilities.

---


### 199. [Energy-Optimal Test-Time Scaling: Latency vs. Power Tradeoffs in Sequential and Parallel Scaling](https://arxiv.org/abs/2612.32885)

**<font color=#1a73e8>作者：</font>** Jared Fernandez, Faryn Campbell, Clara Na 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Modern LM systems frequently leverage the scaling of test-time computation, via both longer model outputs for reasoning chains and repeated parallel samples from a model, to improve task performance. While both sequential and parallel scaling increase task performance, the costs of this additional test-time computation are poorly quantified, with existing test-time scaling laws relying on efficiency proxies such as FLOPs rather than real-world costs such as latency and energy use. In this work, we develop an analytic task performance model for parallel and sequential test-time scaling and conduct an empirical efficiency benchmark of efficiency costs for a wide range of test-time computing configurations. We demonstrate that energy use scales with test-time compute distinctly from latency and FLOPs, with energy-optimal scaling utilizing longer reasoning chains rather than increased repeated samples. Accordingly, we identify energy-optimal test-time configurations for the Qwen3 family of models and find that energy-optimal selections reduce inference energy use by up to 60.1% and 55.8% as compared to latency-optimal and FLOPs-optimal selections on AIME26, respectively.

---


### 200. [Not Every ROI Is Reliable Evidence: Graph-Guided Counterfactual Calibration for Medical Hallucination Mitigation in Multimodal Large Language Models](https://arxiv.org/abs/2612.32899)

**<font color=#1a73e8>作者：</font>** Rui Hao, Qiankun Li, Ying Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models (MLLMs) can generate clinically plausible content that is weakly supported by the image. Existing mitigation methods introduce textual or visual evidence through prompting, calibration, or visual interventions, but such evidence is often coarse, loosely coupled across modalities, and not isolated as a compact anchor for verifying candidate medical claims. We introduce \textbf{Med-GraphCURE}, a training-free framework that constructs graph-guided \textbf{C}ompact and \textbf{U}nified \textbf{R}egion \textbf{E}vidence (CURE) for counterfactual calibration. Med-GraphCURE organizes MedSAM-derived region proposals into a semantic-spatial evidence graph, converts task contexts into Medical Semantic Units, and retrieves a compact Evidence Core for each unit. The selected core is projected into two complementary views: a concise graph prompt that exposes candidate evidence to the MLLMs, and three visual counterfactual branches that remove the core, retain only the core, or perturb its two-dimensional organization. During generation, a confidence-gated decoder activates counterfactual calibration only for high-risk medical tokens and adjusts their logits according to evidence necessity and structure sensitivity. Across four closed-ended benchmarks, Med-GraphCURE improves mean accuracy from 62.0\% to 69.9\%. On open-ended generation, it reduces CHAIR from 19.7\% to 11.9\%, while improving RadGraph from 5.0\% to 10.2\% and RaTEScore from 39.5\% to 50.8\%. Cross-backbone experiments further demonstrate consistent hallucination reduction across different MLLMs. These results establish compact and unified region evidence as an effective training-free interface for grounding and correcting visually unsupported medical generation.

---


> [!TIP]
> 当前位于：**151-200**（第 4/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
