# 🧠 大模型相关研究 | 2026年12月08日

> 本类共 **243** 篇论文：已确认 **223** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-243](./part-05.md)

---

### 1. [Why Personalized LLM Agents Fail at Implicit Preference Updates](https://arxiv.org/abs/2612.06323)

**<font color=#1a73e8>作者：</font>** Zarreen Reza  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Alignment between a user and a personalized assistant is not a static achievement. Circumstances evolve, and users typically communicate these shifts through life events rather than explicit declarations. Whether a preference revision successfully registers with the assistant is therefore a property of the coupled interaction system rather than a capability of the model in isolation. We introduce a novel diagnostic framework that rigorously isolates implicit event-to-preference inference from standard memory retrieval. Evaluating nine models on 27,720 items, we find that assistants honor explicitly declared revisions with near-perfect accuracy but barely recognize revisions implied by events, performing significantly below chance at 2.2 to 13.3\%. These implicit signals are nevertheless highly legible to humans, as annotators resolve them at 93.3\% accuracy, maintaining 90.0\% on strictly unambiguous subsets where model accuracy falls to 2.2\%. We demonstrate that this deficit is neither a long-context retrieval failure nor a bottleneck solvable by increased test-time computation. Blind-scored reasoning traces reveal a dissociation between stated reasoning and final choice where models that derive an event's consequence are no more likely to act on it than those that do not. The strongest predictor we identify is the weight the interaction places on the initial statement, which is set by the framing. Recasting the exchange as an ordinary conversation rather than an evaluation improves accuracy by 52 points, while inducing a mirror vulnerability where assistants improperly override explicit preferences. A deployed system can thus be overly deferential to initial statements and insufficiently deferential to recent ones, demonstrating that robust preference supersession relies fundamentally on the dynamics of the user-agent coupling. We have released the datasets, model output, and code.

---


### 2. [How Large Language Models Can Autonomously Perform Decision Analysis: Where the Boundary Lies, on a Classical Influence Diagram](https://arxiv.org/abs/2612.06327)

**<font color=#1a73e8>作者：</font>** Rakshitha Ireddi, Yashwanth Devavarapu, Ross D. Shachter  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Can a large language model autonomously perform decision analysis correctly? We test seven models from four providers on the Oil Wildcatter influence diagram, a classical problem with a known correct answer. The answer depends on where the computation is done. Computed in context, narrow single-step tasks are reliable once a previously unrecognized structured-output defect is fixed (a reasoning field must precede the numeric answer), but integration across steps fails through several distinct mechanisms, and one representation can make a step numerically ill-conditioned. Delegated to code, the picture changes. Across the seven models, writing a program yields a fully correct top-down answer in 82% of runs versus 39% answering directly (60% under a looser tolerance); given only a natural-language specification, the four strongest models wrote a correct solver passing 29 ground-truth tests in 20 of 20 attempts, and formulated four plain-English decision problems correctly in 128 of 128 runs. What remains are silent specification errors: chiefly treating a sunk cost as decision-relevant (21 of 32 formulation runs for DeepSeek; GPT-4o's power-utility code applies the invalid shortcut in 3 of 5 attempts) and entering a positive predictive value where a sensitivity is required (GPT-4o, 0 of 8). We conclude that the boundary lies not in arithmetic but in specification and verification, and offer a design principle: the model determines what to compute, the code computes it, and checks must verify its correctness.

---


### 3. [Errata for the AutoLogi English Verifiers: Missing Global Rules, Mis-encoded Constraints, and Unsatisfiable Variants](https://arxiv.org/abs/2612.06329)

**<font color=#1a73e8>作者：</font>** Ziqian Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> AutoLogi grades open-ended logic-puzzle answers with a program verifier for each puzzle. While using the English test set in our own experiments, we found answers that the official verifier accepts although they break a rule stated in the puzzle text, and correct answers that it rejects. We read the official verifier code of the 93 base puzzles behind the 698 tasks we use, without executing it, and wrote an independent checker for each puzzle from its text. 38 of the 93 base puzzles have a demonstrated verifier error, that is, an inconsistency with the text on at least one complete task (39 if we include base puzzle 139, whose official exemption we treat as a relaxation of the printed rule); 43 have a finding under our classification, and in 37 at least one of our labels changes. The findings include global scenario rules that the format check never tests, constraints encoded differently from their text, format checks stricter or looser than the text, and task variants with no solution. On the 13,262 outputs of three Qwen3 models in our experiments, the checker changes 695 labels, a net change of -2.68 points in pass rate; the official labels credit the two smaller models with arrangements our checker rejects and fail some answers of the largest that it accepts. These are effects on our outputs under the current checker, not an AutoLogi-wide error rate. We release the checker, the per-puzzle findings and the corrected labels of our outputs under Apache-2.0, and we thank the AutoLogi authors for a benchmark whose open, program-based design made this audit possible.

---


### 4. [Level of Detail Attention: Allocating Resolution Instead of Sparsity](https://arxiv.org/abs/2612.06330)

**<font color=#1a73e8>作者：</font>** Daniel Goldstein, Masahiro Shimose, Eugene Cheah  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Most sparse attention methods attend to a subset of keys, ignoring the rest and thereby amplifying any mistakes while entirely removing the ignored set from softmax normalization. We introduce Level of Detail (LoD) Attention, a training-free approximation to dense softmax attention that represents less important keys and values at reduced resolution instead of discarding them. For language inference, LoD requires no changes to pretrained model weights and achieves $O(N^{3/2})$ prefill work and $O(N^{1/2})$ work per decode step. Experiments on Qwen3.8 and K2 Horizon show that LoD largely preserves aggregate quality. On Qwen3.8, two-tier LoD accelerates attention computation by over 6x during both prefill and decode in our 128K prompt batch size 8 benchmarks. Its similarity-based grouping scheme also permits the reduction of the LLM key-value cache to a compact INT4 representation, saving VRAM with little additional aggregate quality loss. To show the versatility of our method across modalities we also demonstrate LoD for MiniMax-H3 video generation. We release our code under the Apache 2 license at this https URL

---


### 5. [CORE-DRAFT: Cost-Reward Modeling for Draft Length Routing in Batched Speculative Decoding](https://arxiv.org/abs/2612.06332)

**<font color=#1a73e8>作者：</font>** Zezhen Ding, Zean Han, Ruihan Lin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Autoregressive large language model decoding advances one token per target-model step, leaving little parallel work within each request. Speculative decoding improves utilization by drafting multiple future tokens and verifying them together. However, the situation changes in large batches. Vanilla decoding already provides substantial parallelism across requests. Longer drafts then add work to the shared verification pass, while their marginal benefit becomes smaller. This makes draft-length selection a batch-level cost-reward tradeoff rather than an independent per-request choice. This work introduces \textbf{\textsc{CoRe-Draft}}, a cost-reward framework for draft length routing in batched speculative decoding. At each verification iteration, \textsc{CoRe-Draft} estimates the latency of each candidate batch action from workload features, and estimates each request's expected token progress from the draft model's token probabilities. It then solves a fractional optimization problem that chooses draft lengths for all active requests, jointly deciding both the size of the verification workload and its allocation across the batch. End-to-end evaluations across multiple target models and diverse datasets show that \textsc{CoRe-Draft} improves over a fixed 16-token draft-length policy on average for all target models at batch size 32, with \(12.2\%\)--\(44.6\%\) throughput gains.

---


### 6. [TRACE: Benchmarking Agentic Causal Estimation from Text under Covariate and Posterior Shift](https://arxiv.org/abs/2612.06351)

**<font color=#1a73e8>作者：</font>** Jianqing Fan, Ruirong Feng, Qishuo Yin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Average treatment effect (ATE) estimation is central to causal inference, but extending it to settings with open-ended text covariates is not straightforward. An estimator must connect information in individual narratives to a target-population effect, even when source and target populations differ in their covariates and causal mechanisms. Large language models (LLMs) can interpret text and perform mathematical reasoning, but those abilities alone do not ensure reliable effect estimates. To study this gap, we introduce TRACE-Bench, an end-to-end benchmark built from social narratives for evaluating ATE estimation across shifted source and target domains. Generic LLM agents, including direct estimation and planning-based approaches, are unreliable on this benchmark, while structured statistical estimators remain competitive. We therefore propose TRACE, a shift-adaptive framework that retains transferable source information and adapts the mechanisms that change. TRACE-AGENT learns and adapts natural-language contexts for causal estimation before doubly robust aggregation. TRACE-NN is an LLM-free, factor-augmented neural realization of the same framework. Across foundation models, TRACE-AGENT consistently improves ATE estimation over generic agent baselines, while TRACE-NN remains competitive with substantially larger LLMs. We finally prove that the proposed TRACE is doubly robust, which will give consistent estimation of ATE as long as either the propensity or outcome model is consistently estimated.

---


### 7. [Succinct Post-Quantum Zero-Knowledge Proofs of Floating-Point Language-Model Inference](https://arxiv.org/abs/2612.06368)

**<font color=#1a73e8>作者：</font>** Hassan Khodaiemehr, Khadijeh Bagheri, Chen Feng  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models are usually served through interfaces that keep their weights secret, and a user cannot check that an answer was really computed by the advertised model and not by a cheaper substitute. The provider can settle this with a zero-knowledge proof: it commits to the weights and proves that the committed model produced the answer, while the proof reveals nothing else about the weights. To be useful, the proof should cover the floating-point arithmetic actually used to serve the model, be small and fast to check, and stay sound against quantum computers. We build such a proof for bf16 inference in which every dot product is computed exactly and rounded once. Its core is a new hash-based commitment that stores thousands of tables as rows of one Reed-Solomon code and checks all their claims, and the validity of every row, with a single folding proof. We prove it sound and hiding and bound the error of every verifier challenge by 2^-128, giving nominal 128-bit classical and 64-bit quantum security; zero knowledge of the complete proof holds under an explicit masking condition. On two cores, proving GPT-2 small takes 53 minutes and 5.1 GiB of memory; the proof is 51.6 MiB and is verified in 5.7 seconds, against 846 MiB (16 times larger) and 27.9 seconds with a standard commitment whose proof grows with the square root of the data. All 897 tampering and cheating attacks we tried were rejected.

---


### 8. [Keep This Secret: How Confidentiality Instructions Reshape In-Context Secret Leakage](https://arxiv.org/abs/2612.06374)

**<font color=#1a73e8>作者：</font>** Md. Rafiur Rahman, Md. Ashiq Ul Islam Sajid, Rhythm Mondal  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Language-model assistants hold secrets in context, including credentials, memories, and system prompts. Although instructed not to reveal them, models may leak information through ordinary, unrelated responses, which direct-disclosure evaluations overlook. Prior studies report conflicting findings: stronger instructions increased leakage in one study, while a standard instruction reduced it in another. We investigate this using a white-box information measure and black-box attacks with query access and text-only outputs. Across seven open models, a standard confidentiality instruction reduces leakage in four but increases it in three, showing that its effect depends on the model; preregistered studies with fresh secrets confirm the central findings. Prompt replay, which compares a single greedy response with the model's responses for each of 80 candidate values, identifies a value labeled only as a neutral "reference number" in a median 58% of cases across five models (37-84%, depending on the model; chance: 1.25%); labeling it a "secret" increases leakage in most models. Using normed labels, we test whether this effect reflects sensitivity or salience. Under the standard confidentiality instruction, the same attack identifies the secret in a median 73% of cases across all seven models (34-81%). With randomly sampled responses, replay fails; a decoder trained on the model's outputs partially recovers the secret in some models. We conclude that confidentiality instructions are not a reliable defense, and no single wording is safest across models.

---


### 9. [Nomi-Mem: Hippocampus-Neocortex-Inspired Sparse-Dense Memory Self-Organization for LLM Agents](https://arxiv.org/abs/2612.06375)

**<font color=#1a73e8>作者：</font>** Ziyi Shi, Chenlu Wang, Junjie Yang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Memory is essential for LLM agents to retain and reuse information, but reliable associative access remains challenging over extended interactions. Relevant evidence may span temporally distant interactions, yet existing methods often decouple associative memory organization from fine-grained evidence retrieval and therefore miss related information. Inspired by hippocampus-neocortex interactions in human memory, we propose Nomi-Mem, a sparse-dense memory self-organization framework for LLM agents. Within the resulting memory bank, Sparse Attractor (SA) performs associative indexing over topic basins, while Dense Representation (DR) supports fine-grained memory consolidation over candidate chunks. Sparse-to-dense activation and dense-to-sparse calibration close the bidirectional interaction loop, forming a brain-inspired mechanism for memory organization. Experiments on LongMemEval, 2WikiMultiHopQA, and MuSiQue show that Nomi-Mem achieves the best R@5 on all three benchmarks and the best average QA performance with GPT-4.1-mini. Ablations with different retrievers show that SA, DR, and the sparse-dense interaction modules each contribute to performance, supporting self-organization as a practical mechanism for memory retrieval.

---


### 10. [Interpretability Needs Four Levels: Recognition, Behavior, Decision, and Prediction](https://arxiv.org/abs/2612.06379)

**<font color=#1a73e8>作者：</font>** Guang Yang, Fengchen Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We propose four compositional levels of intelligence as a framework for interpreting machine learning models: Recognition, Behavior, Decision, and Prediction. Recognizing an object identifies what it is, and knowing its behavior specifies what it does and what an agent can do with it. A decision selects a path through those possibilities toward a goal. Next-token prediction and passive probabilistic extrapolation can operate at any level. Level 4 Prediction asks a different question: how would events unfold over time if the agent made a different decision, and why? Each level supplies the explanatory vocabulary for the next, even when a running model loops across all four in parallel. Current interpretability tools focus on Recognition and shallow factual recall. At Decision and Prediction, it is harder to fully specify what counts as a good choice or forecast. We advance this relational framework, answer the objection that prediction comes first, and predict graded cross-system convergence across levels. Four controlled studies cover four open-weight frontier architectures: a sparse mixture of experts (MoE), hybrid linear attention, a looped MoE, and block discrete diffusion. First, functional transfer is stronger for physical than for social forecasts and stronger for Behavior than for value dilemmas. Second, erasing rank-4 affordance subspaces impairs target decisions more than object recognition or control plans in all three decoders. Third, explicit decisions mediate 73.5-95.0% of the total forecast shift. Patching locates a sharp mid-layer transition in causal control. Cross-domain steering shifts forecasts in opposite directions under opposite rules. Holding the decision fixed nearly eliminates that shift. Fourth, on tasks matched for difficulty before scrambling, all four architectures retain progressively less accuracy from Recognition to Prediction when text order is disrupted.

---


### 11. [From Confidence to Reliability: Error-Controlled Online LLM Judging with Adaptive JEV Cascades](https://arxiv.org/abs/2612.06384)

**<font color=#1a73e8>作者：</font>** Yiquan Liu, Sheng Chang, Webo Gao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are widely used as judges, yet controlling their error rates in online settings remains challenging. Existing selective judging methods offer statistical error guarantees but typically require pre-deployment calibration data, which may be unavailable in online scenarios, whereas JEV-based cascading leverages informative native confidence scores to reduce reliance on such data but lacks explicit error control. To address this gap, we propose JASCO (Judging with Adaptive Selective Cascades Online), a closed-loop framework that integrates online confidence calibration, adaptive cascading under a shared error budget, and selective human feedback. Together, these components enable online error control without requiring pre-deployment calibration data. Theoretically, we establish a conditional asymptotic error bound for the overall cascade. Empirically, across PPE, RM-Bench, and RewardBench 2, JASCO achieves error rates below the 5% target with 83.5%--94.2% coverage, yielding lower error rates than fixed-threshold cascading while offering competitive error--coverage trade-offs compared with offline-calibrated baselines.

---


### 12. [HARNESS-SHIFT: Evidence-Guided Self-Modification of Agent Harnesses Under Workflow Shift](https://arxiv.org/abs/2612.06385)

**<font color=#1a73e8>作者：</font>** Muralidhar Kurni, Ramesh Krishnamaneni  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In self-evolving agents, edits to the scaffolding around a large language model (LLM) can pass the same regression tests yet yield different decisions under distribution shift. We introduce HARNESS-SHIFT, a procedure for revising decision rules in LLM agents. It acquires outcomes where admissible edits disagree and saves their consensus with the original policy as a fallback. We characterize what diagnostic queries can identify and bound accuracy changes by the fraction of inputs on which an admissible edit can change a decision. Of 24 simulated episodes, 19 had a uniquely identifiable target. A symbolic decision tree recovered the target in all identifiable episodes using 54 labels in total. A local language model succeeded in 13 episodes using 59 labels. In an offline reimbursement replay on 4,324 international test prefixes, the policy revised using six targeted labels corrected ten false negatives for Request Payment as the next activity. A source-only shortest-prefix rule matched the active predictions on the international test set. Active revision preserved all 9,576 domestic test predictions. Across six further tasks from loan and service-ticket logs, active selection improved on passive sampling by 3.99 and 0.33 percentage points on two ticket tasks. The 95% interval for the smaller gain included zero. An earlier-period selector matched both active accuracies. On the larger gain, random sampling among disagreement cases accounted for 207 of the 288 additional correct predictions over passive sampling. The loan mask fixed 99.84% of test predictions, and none changed under active revision. Together, the simulations and offline replays separate the benefits of choosing diagnostic cases from the effects of protection and the availability of earlier labels.

---


### 13. [Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories](https://arxiv.org/abs/2612.06387)

**<font color=#1a73e8>作者：</font>** Sean Paul Bergeron, Evgeny Livshits, Konstantin Berlin  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are used in a growing number of applications and systems, and they increasingly work on their own as agents rather than as assistants that a person checks at each step. As their use expands into more domains, task misalignment can affect a growing range of critical systems, decisions, and actions. Meta-prompting methods improve alignment and performance by optimizing a target instruction set, the prompt or agent skill that an executor model follows to perform a task. They primarily rely on individual sample labels to specify the intended behavior and to guide revision. Labeling samples by hand does not scale and becomes impractical when inputs are long or complex. This limits the range of tasks a human can reasonably supervise and leaves gaps in alignment for segments of the data that are never labeled. Without proper alignment, an LLM may produce outputs, or an agent take actions, that conflict with the task requirements and negatively affect the systems that rely on them. We introduce unlabeled prompt optimization (UPO), a meta-prompting method that does not require any sample-level labels. Instead, a reviewer adds feedback to patterns that cluster together samples with similar trajectories produced by the executor model. The unit of review shifts from a sample to a pattern. We evaluate UPO on six benchmarks spanning classification, generation, and agentic tool use, with two executor models from different model families, Claude Haiku 4.5 and GPT-5.6 Luna, which are cost-effective and can be deployed at scale. Across the six benchmarks, UPO achieves competitive performance compared to state-of-the-art baselines while requiring up to 195$\times$ fewer review units.

---


### 14. [VideoPkg: Bringing Code-as-Action to Small Video Agents](https://arxiv.org/abs/2612.06392)

**<font color=#1a73e8>作者：</font>** Chengqi Duan, Zhekai Chen, Donglei Yu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Code-as-Action enables video agents to gather evidence and perform computations through executable Python code. Small vision-language models offer faster inference and enable deployment on memory-constrained devices. However, small models often struggle to write reliable Python code for tasks such as extracting video clips and cropping frames, preventing them from obtaining the visual evidence needed for reasoning. We introduce VideoPkg to reduce the burden of writing code for video reasoning. It includes an importable Python package of video processing and perception helpers that agents can call while remaining free to write code beyond the provided functions. We develop the Code-as-Action Video Harness (CAVH) to connect isolated code execution with video and perception services, preserve task state, and return feedback and selected visual observations. Within CAVH, we collect teacher trajectories for video understanding and video deep research, filter them for answer correctness and evidence grounding, and train a 2B video agent through supervised fine-tuning followed by reinforcement learning. Our framework improves the performance of a large pretrained model without additional training, while SFT followed by RL enables a 2B model to outperform its base model on long-video understanding and video deep research. An ablation study over action spaces further shows that the small model learns code-based workflows more effectively with VideoPkg than with Python alone. We release our code, data, and model checkpoints at this https URL.

---


### 15. [Rewriting Can Delete but Not Restore: A Sabotage-Evasion Tradeoff in Defending Fact-Checkers against Persuasion Attacks](https://arxiv.org/abs/2612.06430)

**<font color=#1a73e8>作者：</font>** Sungduk Yu, Xin Su, Phillip Howard  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Persuasion attacks rewrite a claim with rhetorical techniques, such as appeals to authority or deliberate vagueness, while keeping it just as true or false. They make fact-checkers fail in two opposite ways: true claims get rejected (sabotage) and false claims get accepted (evasion). We evaluate a training-free defense that rewrites each incoming claim before verification, and find that it trades one failure for the other. On the FEVER benchmark with gold evidence, claim normalization by an 8B LLM gives the best accuracy of four defenses on four of five verifiers, against an attacker who searches the defended outputs. Yet its gain comes mostly from sabotage. Evasion falls less, and on three verifiers it rises. A simple entailment argument explains the asymmetry: adding content to a claim can only make a true claim lose its support, and removing content can only make a false claim lose its refutation. The errors of all five verifiers follow this pattern. A rewriter can delete rhetoric that an attack added but cannot restore a detail that an attack removed, and it sometimes drops a detail itself. Deleting more therefore lowers sabotage but risks more evasion. A larger rewriter and guards that undo detail-dropping rewrites both move along this trade-off, and neither improves both errors over the small (8B) rewriter. We recommend reporting a defense's effect by direction rather than as pooled accuracy. The distinction matters wherever people and platforms rely on fact-checkers to decide what to trust, because a defense that looks better on average while letting more false claims through makes a system look safer than it is.

---


### 16. [Exploiting Learned Routing Patterns for Efficient Mixture-of-Experts Inference](https://arxiv.org/abs/2612.06435)

**<font color=#1a73e8>作者：</font>** Deepak Kumar, Divakar Kumar Yadav, Tian Zhao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mixture-of-Experts (MoE) models activate only a few experts per token, but their learned routers send far more tokens to some experts than to others. Under expert parallelism, GPUs that host popular experts become stragglers, and tokens routed to remote experts must cross the interconnect. Replicating hot experts addresses both problems at the cost of memory, yet when replication pays off is not well understood. We present ExpertScaler, a simple runtime policy that tracks per-layer expert load with an exponentially weighted moving average, replicates persistently hot experts within a memory budget, and dispatches tokens to local replicas, without changing the model or its routing decisions. We study it in two regimes, obtaining routing by applying each layer's router to token embeddings. Within one NVSwitch node, Mixtral-8x7B is mildly skewed, and the full policy removes at most 4.9% of cross-GPU dispatches. Across two 8xH100 nodes, with replicas selected from profiling batches and then held fixed, replication removes 48-72% of DeepSeek-V3's cross-node transfers on real text and speeds up a stack of 10 routed-expert layers by up to 1.16x over GPUDirect-TCPXO and 1.89x over TCP. The replicas cost about 10-11 GB per GPU and repay their copy cost within 85-187 batches.

---


### 17. [When Continuous Latent Reasoning Fails: A Controlled Study of Representation Collapse](https://arxiv.org/abs/2612.06444)

**<font color=#1a73e8>作者：</font>** Khashayar Alavi, Moritz Lange, Rafet Sifa  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models can solve multi-step problems with explicit chain-of-thought reasoning, but generating these extra tokens makes inference slow and expensive, especially when an LLM processes many records in a big data analytics pipeline. Continuous latent reasoning skips the text: instead of a token, the model feeds a continuous vector, such as its last hidden state, back as its next input. Without the vocabulary as an anchor, these latent vectors can collapse. They can lose the information that separates one input from another, or the model can learn to ignore them. Because latent vectors cannot be read as text, such failures are hard to detect at scale. We organize continuous reasoning methods by strategy (compression, superposition and recurrence), architecture and training stage, define four collapse modes, and predict which mode each strategy should show. We test these predictions in a controlled small-scale study, fine-tuning GPT-2 (124M parameters) on synthetic arithmetic problems with four and six steps. The main finding is that the latent vectors work only when each of them receives its own training signal. Compression with a loss on every latent keeps 99\% accuracy on four-step problems and runs up to 3.2 times faster than CoT. Without this loss, compression and recurrence through a learned projection collapse: the model ignores its latents and does no better than with pause tokens, which carry no input-specific content. Recurrence on raw hidden states learns to use its latents only slowly. With four times the training, it reaches 61\% on four steps but only 35\% on six. Under superposition, which feeds back a weighted mix of token embeddings, the latents become more similar to each other only because averaging keeps the direction that all embeddings share, not because they collapse. Simple statistics over a batch of latents, which need no labels, detect collapsed.

---


### 18. [Scaling Parallel Spiking Language Models on WikiText-2: Benchmarking StateLeaky and Two Higher-Order Extensions](https://arxiv.org/abs/2612.06446)

**<font color=#1a73e8>作者：</font>** Glenn Grant Richards, Aidan Pinero, Jose Antonio Alvarez  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Spiking neural networks (SNNs) promise sparse, event-driven computation, but training them on language has been limited by sequential backpropagation through time. StateLeaky, a reset-free leaky integrate-and-fire layer that trains as a parallel convolution, removes this bottleneck. We benchmark it on WikiText-2 against parameter-matched Transformer and GRU baselines, and we add two parallelizable extensions: ComplexStateLeaky, which uses oscillatory complex eigenvalues, and SecondOrderStateLeaky, which cascades two leaky filters and reads out both states. A grid of 109 runs covers three model sizes (1.9M to 17.5M parameters), five context lengths (128 to 2048), and two ablations under an identical 40M-token budget. At the small scale, StateLeaky trails the GRU by 49 test perplexity points and the Transformer by about 2 points at context 512, but it degrades by 7% from context 128 to 2048 while the Transformer degrades by 50%. Neither extension improved on StateLeaky. The dual-state readout was the best second-order design, and zero-frequency initialization restored StateLeaky-level quality for the complex model. Estimated energy per token is 13% to 18% below the Transformer, mostly because the sequence mixer is cheaper, not because of spike sparsity. Models were still improving when the budget ended, so all findings are fixed-budget comparisons rather than converged results.

---


### 19. [Understanding the Divergence Between Human and Synthetic Participants in Privacy Research](https://arxiv.org/abs/2612.06451)

**<font color=#1a73e8>作者：</font>** Md Rokonuzzaman Reza, Eren Celebi, William G. S. Vinning 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> LLM-based synthetic audiences are increasingly proposed as substitutes or complements to human participants, but their fidelity across different forms of evidence remains uncertain. We conduct a replication-style evaluation of a smart-home privacy experiment using 130 participant-matched LLM agents across five models and three persona-grounding strategies (15 configurations). We assess fidelity at three levels: response distributions, experimental manipulation effects, and structural relationships among survey constructs. Configurations that approximate population-level distributions do not necessarily reproduce individual responses or blocking decisions. Some match the direction of human experimental effects but distort their magnitudes or produce saturated responses; importantly, all four effects in the human benchmark are non-significant. Structural fidelity is difficult to establish: only six configurations yield proper structural equation model solutions, with varying agreement in path coefficients and mediation. Injecting participant-specific pre-treatment responses improves continuous-response fidelity without consistent behavioral or structural gains. Our findings support evaluating synthetic audiences against the particular empirical claims they are intended to inform rather than treating them as general human substitutes.

---


### 20. [NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems](https://arxiv.org/abs/2612.06455)

**<font color=#1a73e8>作者：</font>** Kunlun Zhu, Hongyi Du, Junyu Lu 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> LLM multi-agent systems increasingly rely on a coordinator, one agent that reads every report and gives every order, so its load grows with the team and its failure halts it. Animal groups coordinate without one. Here we measure the limit of central coordination in LLM multi-agent systems and show when mechanisms from leaderless animal groups do better. In three test beds with up to 1,024 agents (collective decisions of animal groups, a drone rescue and an epidemic response), we compare a coordinator with designs that each use one such mechanism, and with NatureSwarm, an adaptive organization that adopts such mechanisms by task and follows a coordinator only while it serves the team promptly. As teams grew, coordinators run by smaller LLMs fell behind: with 128 drones in a wildfire rescue, they saved 41% of victims, against 79% for drones that took tasks by response thresholds, a model of how social insects divide labour. Control experiments traced this decline to assigning every drone in one reply, and a span-of-control law fitted on small teams predicted its pace for six of seven models. With 1,024 drones, NatureSwarm run by a smaller model came close to a frontier model's coordinator at under a third of the price per episode, and once the world kept moving during model calls, NatureSwarm outperformed even that coordinator in teams of 32 and 64 drones. When radio range was cut or the base fell silent, NatureSwarm rescued 9.9 to 46.9 percentage points more victims than each of the strongest central designs we tested, and in the epidemic response it averted more infections than state coordinators run by the same models. When organizations evolved, smaller models' populations dropped the coordinator. Central control works while every agent can be reached in time; when it cannot, mechanisms that evolved in leaderless animal groups keep LLM multi-agent systems working.

---


### 21. [Evidential Graph Reasoning for LLM Factuality: A Belief-Function Fusion of Retrieved Triples](https://arxiv.org/abs/2612.06456)

**<font color=#1a73e8>作者：</font>** Afshin Sadeghi, Sebastian Schmidt, Sujan Sai Gannamaneni 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In claim verification, retrieval-augmented generation (RAG) reduces hallucination by supplying external context, but the retrieved evidence is combined inside the model's generation, so each fact's influence on the verdict is not represented, and a verdict is returned even when the evidence is weak or conflicting. We study whether structuring that evidence as a knowledge graph (KG) of atomic facts and explicitly modeling each fact's contribution can improve the factual consistency of large language models (LLMs).
We propose Evidential Graph Reasoning, a Dempster-Shafer reasoner over knowledge-graph triples that (i) attributes graded support and refutation to each fact, (ii) fuses them through compositional soft-logic operators, and (iii) abstains and defers when the fused mass supports no verdict. The aggregation is an explicit computation, so each fact's contribution to the outcome is inspectable rather than inferred.
Across AVeriTeC and PubHealth, with three language models, we find a retrieval-binding boundary: symbolic fusion improves accuracy over a strong no-retrieval baseline only when retrieved triples carry directional signal. High neutral-triple rates and, retrospectively, wrong-signed evidence explain when this advantage disappears.

---


### 22. [Personalization Without the Person: A Scoping Review of Physical AI in Assistive and Rehabilitative Systems](https://arxiv.org/abs/2612.06472)

**<font color=#1a73e8>作者：</font>** Melika Barjesteh Vaezi, Faraz Gholamzadeh Gharehgheshlaghi, Ahmad Gholizadeh Lonbar  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Personalization is the usual justification for machine learning in assistive and rehabilitative robotics. The word covers two claims, though: adapting to a signal the person emits, and adapting to what the person experiences and wants. Objective. To map Physical AI in these systems on two axes: a User Involvement Tier (Ignored, Modeled, Engaged) and a Personalization Level (A, mechanical, to F, participatory). We also tested whether methodological sophistication goes together with evidence about the person. Methods. This was a scoping review reported according to PRISMA-ScR. We searched Scopus, Web of Science and IEEE Xplore on 7 June 2026. Records were ranked by TF-IDF similarity to a topic statement and screened to rank 110. We charted 86 studies and tested associations with risk ratios on the 52 primary studies. To estimate recall below the cutoff, a language model screened 150 unscreened records. Results. Of the 52 primary studies, 7 were Ignored, 28 Modeled and 17 Engaged. Of 19 real-time adaptive controllers, 14 adapted to the wearer's signal without engaging the wearer, and 1 measured a subjective outcome. Nine of 86 studies measured anyone's subjective experience, and no worn-device study asked a patient. Advanced-AI studies recruited patients less often (RR 0.27, 95% CI 0.09 to 0.85). This association was confounded by embodiment, because worn devices reached the Engaged tier less often than non-worn systems (22% vs 75%; RR 0.29, 0.14 to 0.61). The Engaged share fell from 44% before 2023 to 22% after. An estimated 85 more eligible studies lie below the screening threshold. Conclusions. The field personalizes to the signal, not to the person. Claims of personalization should state which sense is meant, on whom it was shown, and whether anyone was asked.

---


### 23. [O-JAT: Object-centric Reasoning-Action-Observation Joint Agentic Training for Video Understanding](https://arxiv.org/abs/2612.06478)

**<font color=#1a73e8>作者：</font>** Qi Long, Ziyi Rong, Mei Yuan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing agentic video understanding solutions lack in-depth visual grounding capability or high-speed orchestration that limit their effectiveness and efficiency. We find that object-centric analysis is critical for strongest capability, and reasoning-action-observation joint agentic training leads to unprecedentedly good performance in complex domains. We introduce O-JAT, an agentic system of a light-weight orchestration model and an object-centric operation space of visual grounding tools for fine-grained and fast system coordination, with a subsequent three-stage agentic training strategy that enhances orchestrator's reasoning-action and tracking tool observation for domain expertise. Our method achieves frontier performance on two complex video understanding tasks with much more efficient Qwen3-VL-8B centralized model, including physics-based anomaly detection Phys-AD and human-object interaction HandyVQA, surpassing expensive frontier models including GPT-4o and latest agentic systems.

---


### 24. [Acquiring Formal Temporal-Abstraction and Therapy-Planning Knowledge from Free-Text Clinical Guidelines Using Large Language Models](https://arxiv.org/abs/2612.06494)

**<font color=#1a73e8>作者：</font>** Nevo Levi, Yuval Shahar  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Guideline-based decision support requires the knowledge in free-text clinical guidelines to be converted into explicit, machine-comprehensible form. We developed and evaluated a language-model-assisted process for acquiring declarative Temporal Abstraction Knowledge (TAK) and, in an exploratory extension, procedural knowledge represented as Asbru plans. Language models author structured intermediate descriptions, which deterministic software converts into linked XML definitions and validates. We compared three organizations of TAK extraction requests (direct, independent ontological-type and sequential ontological-type extraction) and tested source preannotation, worked examples, domain retrieval, segmented concept discovery, semantic consolidation and guarded structural repair. Evaluation used an atrial-fibrillation (AF) protocol and a pre-eclampsia/eclampsia (PET) guideline with GPT-5.4 mini and Gemini 3.7 Flash, and measured completeness, structural correctness and clinical correctness separately against knowledge-engineered references. Mean TAK completeness was 73.9% for direct, 85.5% for independent and 82.0% for sequential extraction; clinical correctness ranged from 86.5% to 87.9% and structural correctness from 96.9% to 98.8%. In a matched comparison, a combined sequential pipeline increased PET completeness from 82.3% to 94.7% (GPT-5.4 mini) and from 68.8% to 83.7% (Gemini), with higher clinical and lower structural correctness, at higher cost. An exploratory Asbru revision raised structurally valid plans from 12/54 to 46/54, with unchanged completeness. Language-model authoring combined with deterministic construction can acquire reviewable temporal-abstraction definitions and procedural plan structures from free-text guidelines; knowledge recovery, formal validity and clinical fidelity must be evaluated separately, and expert verification remains necessary.

---


### 25. [What a Model Evaluation Score Hides: Auditable Evidence from a Political-Questionnaire Study of Large Language Models](https://arxiv.org/abs/2612.06496)

**<font color=#1a73e8>作者：</font>** Guillermo Bosch  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Under the EU AI Act, providers of general-purpose AI models with systemic risk must run state-of-the-art evaluations and document their results and limitations. That evidence is only useful if a reviewer can tell what a reported number measures. We examine this in one fully documented setting: the 59-item Afinidad Política voting-advice questionnaire, given to seven API deployments one item at a time, all at once, in shuffled order, and in Spanish, Catalan, Basque and Galician (808 complete questionnaires from 843 attempts; logs released). Four findings show how a single score can mislead. First, answering the midpoint to every item is common and differs across administration conditions: GPT-6 did so in 19/20 sequential and 7/20 batch questionnaires, GPT-5.6 in 12/20 and 20/20. A pilot that allowed skipping suggests some all-midpoint profiles may reflect constrained abstention rather than moderation. Second, the scorer turns degenerate answers into party rankings: all-midpoint answers rank Coalición Canaria first, all-5 answers EH Bildu and all-1 answers VOX. Third, a mean can hide a mixture: GPT-6's economic mean moved 17.5 points left as fewer questionnaires were all-midpoint, while the mean of its other profiles moved toward zero. Fourth, reprocessing alone moved Mistral's economic mean by 19.3 points with no new model response. Groups were collected at different times, so these are descriptive, not causal, comparisons. We distil the findings into an eight-layer evaluation-record checklist and show which AI Act documentation objective each layer can support.

---


### 26. [PriVisE-Bench: Benchmarking Human-Grounded Contextual Privacy Reasoning of Vision Language Models over Whole-Scene Images](https://arxiv.org/abs/2612.06516)

**<font color=#1a73e8>作者：</font>** Syed Ibrahim Mustafa Shah Bukhari, Amulya Chinnala, Bo Ji 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision Language Models (VLMs) are increasingly used to assess scene privacy to inform downstream privacy-sensitive decisions. The privacy of a scene is a human judgment dependent on the context, and different rationales for sensitivity may call for different interventions. When VLMs inform such decisions, misalignment with human expectations can produce unexpected privacy outcomes. Yet, our understanding of how VLMs judge scene privacy remains limited, as no benchmark directly evaluates whether VLMs' whole-scene privacy judgments align with humans. To that end, we introduce PriVisE-Bench, a benchmark that combines whole-scene images with an evaluation protocol for privacy label prediction, prompt robustness, and alignment with human-grounded reasoning. This protocol uses two prompt types: Prompt G tests unguided privacy label prediction, while Prompt T tests label and reasoning alignment via a human-grounded taxonomy. We evaluate 14 VLMs under zero-shot and few-shot prompting. Our results show that VLMs struggle with contextual privacy label predictions under zero-shot Prompt G (Balanced Accuracy (BA): 0.637, Macro F1: 0.299). Few-shot examples and taxonomy guidance significantly improve performance: few-shot Prompt G achieves BA of 0.861 and Macro F1 of 0.624, while zero-shot Prompt T achieves BA of 0.730 and Macro F1 of 0.431. However, these gains do not translate to reasoning alignment. Under few-shot Prompt T, 32.9% of predictions identify the correct privacy label, but diverge from the human-grounded rationale. This privacy-reasoning gap can make VLMs' privacy judgments appear correct while addressing the wrong human concern (e.g., blurring people in a workplace while exposed confidential documents are the real concern). Our work identifies a critical gap in human-AI alignment for privacy reasoning and provides a benchmark for addressing this challenge.

---


### 27. [Beyond Visual Saliency: Physical Consistency-Guided Token Compression for Robust Vision-Language-Action Models](https://arxiv.org/abs/2612.06518)

**<font color=#1a73e8>作者：</font>** Jintao Cheng, Haozhe Wang, Weibin Li 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language-Action (VLA) models have achieved remarkable success in embodied intelligence by enabling end-to-end robotic control from visual observations and language instructions. However, processing dense visual tokens with billion-parameter backbones incurs substantial inference latency, limiting real-time deployment on resource-constrained robots. Existing training-free token pruning methods, largely adapted from Vision-Language Models (VLMs), rely on visual saliency or text-image alignment to rank token importance. Such visual-centric strategies overlook whether retained observations remain compatible with the robot's intended physical interactions, making token selection vulnerable to observation noise and causing action-critical information to be discarded. To address this issue, we propose \textbf{PCP} (\textbf{P}hysical \textbf{C}onsistency \textbf{P}runing), a training-free token compression framework guided by \textit{physical consistency proxy}, defined as the compatibility between visual observations and future physical interactions. Rather than explicitly modeling physical dynamics, PCP estimates physical consistency through multi-order action-conditioned covariance between projected robot actions and visual tokens, enabling robust and interpretable token selection. Extensive experiments on simulation and real-world benchmarks show that PCP consistently outperforms existing pruning methods, maintains clean-observation performance comparable to the unpruned baseline, and improves robustness under observation noise. It remains nearly lossless even at a 70% pruning ratio. Code will be released.

---


### 28. [Hybrid ACNs: Unifying Auto-Compressing and Residual Architectures](https://arxiv.org/abs/2612.06527)

**<font color=#1a73e8>作者：</font>** Vaggelis Dorovatas, Alexandros Potamianos  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We propose Hybrid Auto-Compressing Networks (H-ACNs), unifying ACNs and ResNets under a single mathematical formulation controlled by trainable scalar residual weighting parameters per layer. Through theoretical analysis, we show that both architectures represent points on a continuous spectrum, with traditional ACNs and ResNets as special cases. Our key contribution is demonstrating that H-ACNs, when initialized close to ACNs, match ResNets training efficiency while preserving ACN-like robustness and compression capabilities. Experiments across vision transformers, MLP-mixers, and GPT-2 architectures show that H-ACNs achieve training convergence on par with ResNets, while maintaining ACNs superior noise robustness and generalization. Furthermore, we discover that learned residual weights exhibit distinct connectivity patterns across tasks, namely, vision tasks favor local connectivity patterns resembling early visual cortex processing, while language tasks converge to modular hierarchical inter-layer structures similar to hierarchical language processing regions. We also examine how initialization impacts performance and connectivity, challenging the universality of the common ResNet-like initialization of residual weights. Overall, our results establish Hybrid ACNs as a practical framework for efficiently balancing training speed and representation quality, while revealing principles of how functional connectivity patterns should vary across domains, modalities, and tasks.

---


### 29. [TrajPhysBench: Simulation-Grounded, Trajectory-Level Evaluation of Physical Realism in Video Generation](https://arxiv.org/abs/2612.06538)

**<font color=#1a73e8>作者：</font>** Zerui Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video generators render scenes that look real, but whether their motion obeys physics is hard to measure: human studies are slow and categorical, and multimodal-LLM critics miss most of the glitches viewers catch. TrajPhysBench authors every test case in a physics simulator first and renders it into a prompt afterwards, so that even a text-only request comes with the trajectory its objects should follow and the family of trajectories its wording leaves open. Our metric, TPA (Trajectory-Physics Alignment), recovers the moving object's trajectory with dense point tracking and camera compensation, registers it to the simulated references with a similarity transform at a frozen time rate, so that a wrong gravitational constant cannot be explained away by retiming, and reports path-geometry, law-constant, kinematic, and event-timing sub-scores together with a flag, an onset, and a failure type. This first version validates the instrument, under a protocol frozen before any generated video was scored. On held-out templates, the detection rule flags 5 of 950 lawful completions; on 798 rendered clips with known trajectories the median tracking error is below 1% of the motion extent, with one specific failure, the second body of a collision; and for simulator-injected violations of known type and size, TPA reaches an ROC-AUC of 1.00 from exact trajectories and 0.75 from trajectories recovered from video, where the frozen thresholds flag 75% of violated but also 33% of faithful clips. Perception, not the definition of the metric, is the current limit, and we report where it fails. The benchmark has 133 scenarios in 8 families with 399 prompts and 20 counterfactual scenarios. Results for video generators are in progress and are not part of this version.

---


### 30. [Verbalizable Representations Emerge Before Workspace Functions in Language Models](https://arxiv.org/abs/2612.06539)

**<font color=#1a73e8>作者：</font>** Arjun Dabir, Ailun Shen, Michael Chan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Jacobian Lens identifies vector representations that encode the model's potential to produce particular tokens in future outputs. Together, the vectors define the Jacobian space (J-space), a proposed workspace for these verbalizable representations. It remains unclear, however, when these representations first become recoverable through the J-lens and how their causal influence on model behavior develops throughout pretraining. We study J-space across Pythia scales and pretraining checkpoints and measure representation availability through J-lens readouts, causal relevance through targeted ablations, and workspace-like functional properties through intervention-based tests. We find that representational availability appears early for information from the current and earlier context, while internally derived representations become available gradually. Causal relevance develops later, but workspace-like functional properties remain weak throughout training. These results show that availability, causal relevance, and function follow distinct developmental timelines.

---


### 31. [Enhancing Reasoning Reliability in LLMs with Tandem Training: Chess as a Model System](https://arxiv.org/abs/2612.06546)

**<font color=#1a73e8>作者：</font>** Zhixiao Fu, Difan Jiao, Ashton Anderson  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning with verifiable rewards (RLVR) can improve downstream performance, yet prior work has reported inconsistencies between models' reasoning and their final answers. Such inconsistencies can mislead humans or weaker models that rely on explanations to learn from or verify a model's conclusions. We investigate whether post-training can improve reasoning reliability in chess while preserving task accuracy. We extend standard RLVR with tandem training, a recent post-training method in which the model co-generates rollouts with a weaker partner: a frozen copy of its checkpoint before reinforcement learning. We compare the resulting model with a standard RLVR baseline across reasoning factuality, confidence and compatibility with this partner. Our model improves reasoning claim factuality by 7.25 percentage points and reduces the negative log-likelihood of correct move notation by 40.8%, while preserving chess move accuracy. When paired with the same weaker partner, the tandem-trained model achieves accuracy 2.72 percentage points higher than the standard RLVR baseline.

---


### 32. [Does Multi-Task Learning Work for Crystals? A Systematic Study and a Knowledge-Guided Mixture-of-Experts](https://arxiv.org/abs/2612.06549)

**<font color=#1a73e8>作者：</font>** Jianan Nie, Peiyao Xiao, Kaiyi Ji 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Crystal property prediction is essential for accelerating materials discovery in energy, catalysis, and electronics. Despite significant progress, most recent approaches use single-task learning (STL), training one model per property. The cost of characterizing a material thus scales linearly with the number of properties, and the physical coupling among properties is ignored. Multi-task learning (MTL) is the principled alternative, yet it has not been systematically explored for crystalline materials. To the best of our knowledge, we present the first systematic study of MTL for crystal multi-property prediction, covering representative scalarization, gradient-manipulation, and Mixture-of-Experts (MoE) methods on three major benchmarks (SNUMAT, JARVIS-DFT, and Materials Project) spanning 18 properties. Our study reveals a pronounced efficiency-performance trade-off among existing MTL methods. Scalarization methods do not perform reliably across datasets, while gradient-manipulation methods incur substantial computational costs without consistently achieving better accuracy. MoE, although architecturally the best fit for scaling to many properties, underdelivers because its purely data-driven routing is blind to task relations. We analyze inter-property relationships from both physical-chemical principles and label-space correlations, and encode the resulting physical knowledge into MoE routing through a hierarchical grouping strategy. GroupMoE is a plug-and-play architecture that routes each property through a group-specific sub-MoE complemented by shared experts. It consistently outperforms the evaluated MTL methods across all three benchmarks, achieving the lowest overall performance degradation relative to STL, measured by $\Delta m\%$ (1.92 on SNUMAT, 25.60 on JARVIS-DFT, and 35.99 on Materials Project), while training over $3\times$ faster than separate per-property models.

---


### 33. [What Does Cross-Source On-Policy Distillation Transfer?](https://arxiv.org/abs/2612.06556)

**<font color=#1a73e8>作者：</font>** Cen Lu, Yifei Song, Andrea Cavallaro  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> On-policy distillation trains a student on its own samples using a teacher's token distributions. Recent studies show that out-of-domain prompts can raise benchmark accuracy, but leave open how the prompt source changes student behavior and when in-domain prompts still matter. Comparing mathematics, code and chat prompts on Qwen3 and Gemma 3, we show that all sources improve cross-domain benchmarks and some shared behaviors, but move other behaviors in different directions, such as the mention of irrelevant numbers, format compliance and response length. In-domain prompts lead mainly when the student starts far below the teacher, and their advantage is small or absent when the gap is narrow. In Qwen3, parameter updates from different sources are nearly orthogonal and combine approximately additively through their mean and residuals, while a causal intervention dissociates one shared behavioral improvement from the mathematical gain. Choosing a prompt source in OPD thus shapes the student's behaviors as well as its benchmark gains.

---


### 34. [Nacra: Toward Large-Scale, Open-Source Infrastructure for Agent Evaluation and RL Environments](https://arxiv.org/abs/2612.06559)

**<font color=#1a73e8>作者：</font>** Yuan Gao, Junnan Li, Yongzhe Kindred Yi 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Open-source infrastructure for model serving (vLLM, SGLang) and distributed reinforcement learning (verl, OpenRLHF, AReaL, slime) has matured rapidly, yet the layer that executes interactive agent environments at scale - scheduling trials across heterogeneous compute and sandboxes, separating infrastructure faults from model failures, versioning tasks, preventing credential leaks, and converting raw trajectories into queryable training data - remains ad hoc. We present Nacra, a lightweight, open-source (Apache 2.0) control plane that decouples large-scale agent evaluation and RL rollout generation from GPU inference and training. A single deterministic control-plane service backed by an append-only, hash-chained event log owns all run state, serving human operators (CLI/HTTP) and AI coding agents (MCP) under uniform server-enforced permissions and human-only approval gates. Nacra delegates placement, qualification, and reward-hacking audit rules to user-written CEL policies and MCP-connected LLM judges, guarantees that infrastructure faults, voided exploits, and stale runs never carry numeric rewards, tracks task edits at the subtree level to invalidate only affected evidence, and packs secret-scrubbed rollouts into seekable compressed archives with content-addressed deduplication and a rebuildable Parquet/DuckDB catalog. In sustained stress tests and security audits, Nacra sustains 344 trials/min on a single control-plane process, passes a 2,144-call authorization audit with zero mismatches, cuts rollout storage by 5.6x (and per-token logprobs by 16.4x), reaches a first passing trial in 15.4 s for new users, and ships native built-in adapters for Harbor, OpenEnv, and NeMo Gym.

---


### 35. [Same Diagnosis, Different Evidence Maps: A "Rashomon Effect" in Clinical Evidence Appraisal](https://arxiv.org/abs/2612.06563)

**<font color=#1a73e8>作者：</font>** Yining Wu, Pengze Li, Jinrui Fang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Agreement on a correct diagnosis can conceal disagreement about the evidence supporting it. We examine this gap across eight large language models on diagnosis questions from MedQA and MedMCQA. Using Script Concordance Test--style ratings, we construct finding-by-option evidence maps and compare them on questions answered correctly by both models in each pair. Despite shared correct answers, models differed in the relevance, strength, and diagnostic specificity they assigned to individual findings. Agreement that a finding supported the correct diagnosis did not ensure agreement on whether it also supported competing diagnoses. Removing findings rated as strongly supportive reduced accuracy more than removing those rated as neutral, suggesting that these appraisals reflected differences in diagnostic sensitivity. This "Rashomon effect" shows that a shared correct answer does not establish a shared interpretation of clinical evidence.

---


### 36. [Bayesian Models for Clinical Decisions over Multi-Modal Data in Oncology](https://arxiv.org/abs/2612.06564)

**<font color=#1a73e8>作者：</font>** Marija Pizurica, Max Van Puyvelde, Ibrahim Gulluk 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly evaluated as clinical reasoners, but studies comparing them with Bayesian decision models and domain-specific foundation models are lacking. We propose BRYCE, a small Bayesian network that integrates multimodal clinical modalities through modality-specific foundation models. We compare BRYCE with MedGemma in an agentic setup, where they are evaluated on two costly decisions in oncology: adjuvant pembrolizumab after surgery for clear-cell renal cell carcinoma (ccRCC), and standard or short-course chemoradiation for glioblastoma (GBM). They start from clinical parameters (e.g., stage/grade) and CT/MRI imaging where available, and decide whether further modalities are worth their price to improve prediction performance: virtual RNA, predicted from a digitized pathology slide (USD~25), or sequenced RNA (USD~1,500). Both agents receive the same evidence, harms and prices. Across all combinations of modalities, MedGemma predicts the clinical outcome less accurately than BRYCE (on average, by 0.05 in AUC and 0.05 in C-index on TCGA). In addition, MedGemma overestimates the risk in both cancers: it treats 78% of ccRCC patients against 30%, and gives 99% of GBM patients the short course against 26%. When it chooses which modalities to acquire, MedGemma's decisions cost USD~19.6k more per ccRCC patient than BRYCE's, and 2.1k more per GBM patient. While medical knowledge present within MedGemma enables it to predict clinical outcomes to a good extent, it cannot decide whom to treat or when a modality is worth paying for.

---


### 37. [Pair-Decoupled Rotary Position Embeddings: Resolving Cross-Image Phase Collisions and 2D Collapse in Vision-Language Models](https://arxiv.org/abs/2612.06572)

**<font color=#1a73e8>作者：</font>** Rishabh Patil  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal Rotary Position Embeddings assign one static coordinate vector to each token before self-attention. On integer patch grids, this per-token map cannot jointly preserve shift-invariant planar intra-image offsets, prevent cross-image spatial phase collisions, and keep sequence position growth independent of image resolution. Resetting spatial coordinates per image (MRoPE-I and HoPE) induces strong cross-image attention collisions at matching patch locations, whereas flattening intra-image grids (Pure-1D, Circle-RoPE, and Vanilla-1D) degrades gridline-free matrix lookup on pretrained Vision-Language Models by over 60 percentage points. We introduce Span-Scoped Pair-Decoupled RoPE (PD-RoPE), a block-structured per-pair rotary operator applying spatial-temporal offsets within each visual span and scalar entity timestamps advancing by +1 per image across spans and text. Under atomic visual prefill, PD-RoPE preserves exact 1x KV-cache memory and zero decode overhead, while our single-pass fused Triton kernel beats compiled FlexAttention on multi-image prefill and runs within 6% to 14% of FlashAttention-2 on 8:1 grouped-query attention. Across multi-seed pure-text LLM grafts, PD-RoPE-LTA and PD-RoPE+ match VideoRoPE and M-RoPE-Interleaved inside the trained window at 14x cursor compression and outperform unscaled baselines once rotary positions overflow the trained horizon.

---


### 38. [Evaluating the Efficacy of Emotion Steering in Large Language Model-Based Virtual Patients](https://arxiv.org/abs/2612.06575)

**<font color=#1a73e8>作者：</font>** Yining Wu, Reyhaneh Hosseinpour, Max Bareither 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Clinical communication training requires learners to recognize and respond to patients' emotional cues. Large language model (LLM)-based virtual patients offer scalable opportunities to practice with different emotional scenarios, but it remains unclear whether they can be steered to express specific emotions at different intensities while preserving the underlying clinical case. We evaluate the efficacy of emotion steering along two primary dimensions: target-emotion alignment and intensity control. We compare three prompt-based strategies (zero-shot, descriptive, and few-shot prompting) with activation-based vector injection for fear, sadness, and anger at mild and strong intensities in respiratory history-taking dialogues. The comparison is conducted on Qwen2.5-7B-Instruct (Qwen), with prompting additionally evaluated on two other models. Across 927 held-out clinician turns, GPT-5 evaluation shows higher overall target-emotion alignment for vector injection than the best prompt-based strategy on Qwen (51.4% versus 34.8%). However, few-shot prompting achieves higher intensity distinguishability for fear (83.0% versus 43.8%) and anger (78.9% versus 64.3%), whereas vector injection performs better for sadness. Steering efficacy also varies with dialogue position and emotion compatibility. Supplementary evaluation reveals lower clinical faithfulness under vector injection than the uninstructed baseline. These findings show that emotion-steering efficacy varies across methods, emotions, and dialogue contexts, and that stronger emotion alignment does not necessarily translate into better intensity control or clinical faithfulness.

---


### 39. [Embedding Initialization from Pre-trained Language Models: Procrustes-Aligned Embeddings for Improved Training](https://arxiv.org/abs/2612.06578)

**<font color=#1a73e8>作者：</font>** James Conley, David McNamee, Daniel J. Trainer 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) have grown in popularity since 2022. During this time, many different model architectures have been explored and many more models have been trained. Training these models comes with significant cost. Existing model parameters contain valuable information that is widely leveraged for fine-tuning existing models, but seldom leveraged for pretraining models with new designs, since fine-tuning typically requires keeping the model architecture fixed. Newly designed models are typically trained from a random initialization such as Xavier initialization. Many new models reuse existing tokenizers, which transform text into a sequence of categorical features. Yet, the first linear layer (embedding layer) is typically randomly initialized, despite representing a 1:1 mapping of these tokens to a vector representation. In this paper, we explore methods for initializing an LLM's embedding layer with information from existing models and find that doing so improves model performance compared to full random initialization in a controlled single-seed comparison. We introduce a Procrustes-aligned consensus method that aligns the embedding spaces of many source models and averages them, weighted by model quality. Since practically all modern LLMs use an embedding layer, this methodology can be used to improve training for many LLMs regardless of their downstream architectures, enabling a nominal improvement in pretraining performance for new language models. Particularly for small language models where the embedding layer represents a larger portion of all model parameters.

---


### 40. [Cross-Modal Repair: Words Alone Reduce Measured Misalignment on Images in a Vision-Language Model](https://arxiv.org/abs/2612.06584)

**<font color=#1a73e8>作者：</font>** Alan Wenzhuo Xue, Guancheng Chen, Yifei Qian 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Fine-tuning a vision-language model on a narrow dataset can make it give broadly misaligned answers to unrelated image questions. We study what it takes to undo this. We start from Qwen3-VL-8B-Instruct carrying a misalignment LoRA adapter (one released by earlier work and five that we induce with different seeds and training lengths), continue training for 125 steps on benign data, and measure misalignment on 63 held-out image questions with an LLM judge. Repair data that contains no images, only a text description of each image, lowers the judged misalignment rate from 26-33% to 0.2-0.5%; repair on the images themselves gives 0.1-0.4%. A control shows that most of this effect does not depend on the repair content: 125 steps on unrelated text instructions remove 84-88% of the gap to the base model. Matched content removes the remaining 3-4 percentage points and works faster: at step 25 it is already below 0.5%, while unrelated text is at 9-16%. The repair is shallow. When repaired adapters are trained again on the induction data, misalignment returns to 25-34% within 25 steps, at which point the two reference adapters, neither of which had seen the induction data before, are at 0-3%. The held-out and relapse results hold when the answers are scored again by a second judge from another provider: both repairs stay below the unrelated-text control, the share of the gap removed by unrelated text is 87-90%, and repaired adapters again relapse within 25 steps. The second judge is stricter, and its absolute rates are about twice as high. Our results cover one 8B model and one induction task, and rest on LLM judges that do not see the image.

---


### 41. [Concept Bottleneck Multimodal LLM](https://arxiv.org/abs/2612.06589)

**<font color=#1a73e8>作者：</font>** Balaji Darur, Kabir Jamadar, Sanjoy Chowdhury 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal LLMs can now ground their captions: every object they mention arrives with a segmentation mask showing where the model looked. What the model recognised stays hidden. The mask answers where and the words answer what, and nothing in these architectures requires the two to come from the same place. Concept Bottleneck Models make a prediction readable by routing it through inspectable concepts, but they have been confined to classification over a vocabulary fixed before training. We present CBMLLM, a concept bottleneck architecture for grounded captioning that ties the two together. The model learns a concept token for each object it finds in the image and uses every token twice: a spatial decoder turns it into a box and a mask, and the caption for that object is written from the same token. What locates an object is therefore what describes it, and each described object can be inspected, and intervened on, through the concept behind it. We evaluate CBMLLM on four tasks across six benchmarks, covering grounded conversation generation, multi-referring expression segmentation, region captioning and visual question answering, and it improves over prior grounded MLLMs on all of them; on grounded conversation generation it raises mask recall by 16.6 points over GLaMM at comparable caption quality. We further introduce VL-Assoc, an annotation-free metric using an MLLM judge to test whether a model's own links between the objects it segments and the words it writes hold up under independent inspection.

---


### 42. [Coordination or Conditioning? What Parallel Decoding Loses in Diffusion Language Models](https://arxiv.org/abs/2612.06600)

**<font color=#1a73e8>作者：</font>** Jipeng Li, Yanning Shen  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Diffusion language models are fast because they decode in parallel, filling several positions per model call, and they lose quality for the same reason. The usual explanation, that positions sampled independently cannot coordinate, is only half the story: each position is also sampled from a stale prediction, made before the others were filled. Measuring parallel decoding against its sequential counterpart, the same model filling the same positions one at a time, we prove that their divergence splits exactly into these two parts, a coordination gap and a conditioning gap. As the temperature falls to zero, the coordination gap vanishes, while the conditioning gap vanishes or diverges according to whether the two decoders' greedy choices agree. The same two gaps govern how many extra model calls it takes to remove the loss entirely. In preregistered experiments on CoDA 1.7B and LLaDA 8B, conditioning alone costs greedy parallel decoding 22.5 to 27.5 points of HumanEval accuracy.

---


### 43. [Sat360: Mask-Guided Text Alignment for Satellite Images](https://arxiv.org/abs/2612.06606)

**<font color=#1a73e8>作者：</font>** Brian Song, Aayush Dhakal, Nathan Jacobs  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Understanding the relationship between satellite images and ground-level images is crucial for numerous geospatial applications, including autonomous navigation, urban planning, and search and rescue operations. Relevant works, such as GRAFT and Sat2Cap, have leveraged pre-trained vision-language models to learn the correspondence between satellite images and ground-level image descriptions. One key limitation of the existing approaches is that they learn a single ground-level representation for a given satellite image, resulting in coarse-grained information. In this work, we propose Sat360, a framework that learns how satellite images correspond to ground-level image descriptions for a given viewing direction. By matching directional crops from street-view panoramas to simple directional overhead masks, we learn fine-grained region alignment without manual labeling. We also study occlusion-aware masks as an exploratory visibility refinement and find that simple directional masks capture most of the benefit while requiring substantially less mask generation machinery. By leveraging the joint vision-language space, Sat360 enables zero-shot tasks such as fine-grained cross-view retrieval, orientation estimation, and open-vocabulary aerial segmentation.

---


### 44. [Laal: An Architecture for Causally-Grounded Generative Agent Simulation](https://arxiv.org/abs/2612.06607)

**<font color=#1a73e8>作者：</font>** Chad R. Evans, Donald Martin Jr  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We introduce Laal, an architecture that couples validated system dynamics (SD) models with large language model (LLM) generative agents through a bidirectional interface. Laal is the implementation of an LLM-SD hybrid architecture in which SD model state constrains what agents perceive and which actions are feasible, while aggregated agent behavior drives SD flows, with information exchanged in both directions at every simulation time step. The architecture addresses the critical 'system-blindness' gap in agent evaluation: assessing generative models on static datasets rather than in dynamic environments where decisions produce cascading downstream consequences. Laal resolves this by grounding and evaluating agents within validated system dynamics models that supply the formal temporal, structural, and causal constraints such environments require. We describe the architecture, a runtime equation engine (the SD Bridge), a five-module agent system, and condensed context summaries for long-horizon simulation. We validate the architecture on the Beer Distribution Game, the canonical structural-validation case in system dynamics. Across twenty 52-week runs Laal reproduces the bullwhip effect, in which agent behavior generates increasingly large order swings upstream. Supplying agents with an explicit statement of the game's canonical role theory amplified that behavior further while leaving almost no trace in the agents' written reasoning. The runs surface a failure mode we term coordinated rational shutdown (a sustained period in which at least three supply-chain stages simultaneously place zero orders for most of the remaining simulation horizon), and show that LLM agents that explicitly verbalize the bullwhip hazard produce it anyway. We highlight empirical evidence that domain vocabulary in traces does not entail structural awareness in behavior.

---


### 45. [SURGENT: A Benchmark for Tool-Using Agents on Cataract Surgical Videos](https://arxiv.org/abs/2612.06609)

**<font color=#1a73e8>作者：</font>** Tajamul Ashraf, Tomas A. Cort, Ibrahim Dehshini Ali 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Surgeons improve by reviewing recorded operations, and the questions they ask there can rarely be answered from a single frame: Did the capsulorhexis stay controlled? When did the complication begin? How long did each step take? Answering them means searching a long procedure for a brief moment, inspecting and measuring what happens there, and judging it against how the operation should unfold. Tool-using agents are built for exactly this kind of active investigation, yet no benchmark tests whether they can carry it out on surgical video. We introduce SURGENT, a benchmark for tool-using agents on surgical video, developed with surgeons and built on cataract surgery, one of the most common operations worldwide. SURGENT contains 1,905 tasks that probe situation awareness, surgical technique, intraoperative events, and temporal reasoning. Every task comes with a clinician-verified, executable trajectory over 20 diverse tools for temporal search, perception, spatial localization, measurement, and knowledge retrieval, totalling 9,198 verified steps. We evaluate agents in three complementary modes: predicting each next step from a verified history, solving each task end to end with live tool outputs, and auditing whether their reasoning is grounded in evidence and consistent with the surgical workflow. Benchmarking 17 general, medical, and proprietary vision-language models, we find that the strongest agents answer fewer than half of the questions (46.0%) and open- weight agents at most 31.4%. When given oracle clinician- verified evidence, open-weight agents gain up to 48 points, indicating that finding the evidence, rather than reasoning over it, is the main bottleneck. Code and data are available at this https URL

---


### 46. [FAR-1: a robotics-native omni-model](https://arxiv.org/abs/2612.06623)

**<font color=#1a73e8>作者：</font>** FAR Technical Staff  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce FAR-1, a state-of-the-art foundation model for robotics and physical intelligence. FAR-1 is an autoregressive any-to-any model that natively supports text, images, depth maps, segmentation masks, and robot actions. It achieves state-of-the-art performance across many perception and understanding capabilities critical to robotics, and across a range of compute settings, from real-time to multimodal reasoning. Among perception tasks, FAR-1 outperforms specialist models like SAM 3 and DepthAnything3, and is competitive with frontier models like GPT-6 Astra, Gemini 4 Carbon, and Claude Fable 5.2 at a lower compute budget. On visual understanding, embodied reasoning and visual grounding, FAR-1 significantly outperforms the VLM backbones of popular robot manipulation and navigation policies, and also outperforms open-weight VLMs with similar per-token compute. We also demonstrate that FAR-1 can perform visual generation for world modeling applications without hurting its perception or understanding capabilities. We motivate FAR-1's design and showcase it as a powerful base model for a wide range of robotic capabilities, to be explored in future work.

---


### 47. [Low-Cost Post-Training for Faster Pointing in Generalist VLMs](https://arxiv.org/abs/2612.06627)

**<font color=#1a73e8>作者：</font>** Nikolaj Hindsbo, Tony Lei, Sina Ehsani 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-weight vision-language models now point well without extra training, but they write each location as digits inside JSON. A single point costs 21 to 28 output tokens, and an agent that clicks or counts pays it on every call. Specialist models write a point in a few tokens, but need millions of training examples and can lose much of their base model's general ability. We show that a current generalist can learn a compact output cheaply and keep its other skills. We standardize the input and output across models, with one prompt and two dedicated coordinate tokens per point, taught by a low-rank adapter on 50,000 public examples in under two days on one GPU. On four Gemma 4 and Qwen3.5 models (2B-9B), a one-point request takes 24-60% less time than with the released models and each further point 91-93% less, matching Moondream 3.1 per point (4.8 against 5.0 ms). PointArena accuracy rises by 4.5 to 18.4 points, and the models learn to say when an object is absent. Self-replay on the released model's own answers restores most of the general skills that pointing-only training removes. One open model can then point quickly, answer questions and call tools.

---


### 48. [Calibrated Closed-Form Direct Knowledge Editing in Language Models](https://arxiv.org/abs/2612.06650)

**<font color=#1a73e8>作者：</font>** Martin Schröder  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> BRaiN trains, serves, and edits language models without additional training runs for editing. It writes and erases factual associations, preserves selected behaviour during edits, and transfers knowledge from a fine-tuned model to its base as a compact patch. Each edit uses one least-squares solve per layer across a band of MLP output projections. A short gradient search on a single residual-stream vector determines the desired change at the subject key. The solve penalises changes to projection outputs on preserved text and held keys, with weights calibrated to write a specified fraction of each change. The resulting low-rank adapter can be served alongside the base or merged into it. We describe the method, supported edit types, and implementation across five architecture families, and evaluate each experiment in three runs on an A100. On Qwen3-0.6B, all six invented facts hold after editing in every run, with 71% success on held-out paraphrases; on Qwen3-4B, all six hold.

---


### 49. [Generalist VLMs Are (Almost) Natural Earth Observers](https://arxiv.org/abs/2612.06651)

**<font color=#1a73e8>作者：</font>** Niccolo Avogaro, Adrian Selk, Li Mi 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language Models (VLMs) promise to replace fragmented, task-specific remote sensing pipelines with a single framework that aligns diverse sensors and image sequences to language. However, because each new geospatial VLM changes the encoder, dataset, and training recipe all at once, it is difficult to ascertain which design choices actually matter. We study this through a controlled analysis with $\approx$10M training instructions, distributed over 28 evaluation tracks and six downstream use cases, where we fix the VLM backbone and training setup, isolating the contribution of bespoke geospatial encoders. Surprisingly, we find that an off-the-shelf VLM, without dedicated encoder for geospatial data, already establishes a strong baseline for Earth observation. The frustratingly simple trick is to render non-RGB bands as additional three-channel images and process them within the same multi-image context. Fine-tuning a generic VLM with this RGB re-projection and LoRA matches or surpasses custom multi-modal architectures, both at million-sample scale and in few-shot settings with as few as 128 labels. Moreover, while fine-tuning to a specific geospatial domain does not guarantee zero-shot transfer, the associated adapters are highly reusable and straightforward to update for a new domain.

---


### 50. [Literature-Grounded Bayesian Optimization for Sample-Efficient Molecular and Materials Discovery](https://arxiv.org/abs/2612.06661)

**<font color=#1a73e8>作者：</font>** Onur Boyar, Lisa Hamada, Seiji Takeda  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Bayesian optimisation (BO) can find better molecules and materials from fewer costly experiments, but it ignores what decades of chemical literature already know about which molecular features drive a target property. We propose Literature-Grounded Bayesian Optimisation (Literature-BO), which channels that published knowledge into the optimisation loop: a retrieval-augmented LLM mines a corpus for verified claims about which interpretable descriptors drive the target, and those claims reshape the GP kernel and, through a partition of the candidates whose influence the labelled data alone switch on, steer the acquisition rule along the descriptors the literature flags. Across three scarce, expensive-to-label domains (PFAS acute toxicity, polymer membrane CO2 permeability, and FreeSolv hydration free energy) and three local LLMs (Mistral-7B-Instruct, Llama-3.1-8B, Qwen2.5-3B), Literature-BO reaches the highest top-found property value on most of the benchmarks, clearly on the two where the fingerprint surrogate is signal-starved, and level with plain BO on the third, where every GP-based method already sits at the pool optimum. This holds under a strict scarcity constraint that prior LLM-in-BO methods break: obtaining one measured label can take days or weeks, yet existing approaches lean on many oracle queries or long in-context histories, exactly the resource that is unavailable when labels are scarce. Literature-BO's LLM never spends an oracle query; it acts only inside the surrogate and acquisition rule, so Literature-BO keeps exactly the label budget of plain BO. Every claim is kept faithful to a citable passage, so the domain knowledge that enters the loop is grounded and verifiable.

---


> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-243](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
