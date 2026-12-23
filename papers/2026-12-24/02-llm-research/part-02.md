# 🧠 大模型相关研究 | 2026年12月24日

> 本类共 **261** 篇论文：已确认 **241** 篇，待复核 **20** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-261](./part-06.md)

---

### 51. [ARTISAN: Unlocking LLM Kernel Optimization on Hardware Agents Have Yet to Master](https://arxiv.org/abs/2612.36066)

**<font color=#1a73e8>作者：</font>** Yufan Du, Xuanfei Ren, Shaojie Xiang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> As AI accelerators evolve, so must the software that realizes their performance. LLM agents can automate kernel optimization, yet their effectiveness on a particular accelerator depends on hardware-specific knowledge of what to optimize and how to realize it. We introduce ARTISAN, which acquires this knowledge through practice on a few expert kernels without updating model weights. Rather than imitating experts, ARTISAN uses expert-agent discrepancies to discover missed optimization decisions, measures their effects on hardware, and validates the resulting diagnostic tools and optimization guides through independent writer attempts. On 40 unseen Trainium 2 kernels, ARTISAN achieves 1.16-3.43x speedups over academic baselines with all kernels verified; it also adapts to Trainium 3 and Tenstorrent Wormhole and Blackhole. It achieves 1.58x and 1.71x speedups over the Trainium 2 and Trainium 3 vendor compilers, respectively, and improves four existing agentic optimization frameworks by 1.39-3.41x.

---


### 52. [BridgeChain: Online Bridge-Evidence Recovery for Constant-Budget KV Cache Compression](https://arxiv.org/abs/2612.36074)

**<font color=#1a73e8>作者：</font>** Jinhua Cui, Sitong Wang, Shiqiang Nie 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Query-aware key-value (KV) cache compression evicts prefix tokens using direct attention from a trailing observation window, and often discards downstream bridge evidence that shares weak direct attention with the question in multi-hop reasoning. This paper proposes BridgeChain, a training-free online recovery method with zero extra forward passes and a fixed retained-prompt KV budget. Because streaming attention already produces the row-wise causal log-sum-exp (LSE), BridgeChain buffers these statistics on a compact set of probed layers and reconstructs arbitrary attention columns on demand in linear memory. Guided by anchor saliency at the prompt tail, BridgeChain sets a per-head replacement quota, traces linked clauses forward and backward while suppressing diffuse template interference, and swaps low-score base slots one-to-one without overwriting retained on-chain evidence. Across three models and four compressors, BridgeChain raises 16K five-hop entity recall by 9.66 percentage points and unseen LONGCODEU DRA identifier F1 by 9.05 percentage points on average. BridgeChain preserves general long-context accuracy while adding 3.30% time-to-first-token overhead at 16K.

---


### 53. [Stage-adaptive versus single-prompt large language model counseling service with the same persona prompt under two conversation models in a public kiosk service](https://arxiv.org/abs/2612.36090)

**<font color=#1a73e8>作者：</font>** NEXV AI Team, June Christoph Kang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Background: Large language model (LLM) counseling services usually run on one fixed prompt with no representation of where the conversation stands. Whether a server-held stage state fed back to the model changes conversations, and whether any difference follows the architecture or the model, is not known. Methods: We analyzed 8416 free-conversation sessions from Weromy, an AI counseling kiosk in Korean public sites (2025-2026). Three deployments ran identical persona prompts: Orange-public (single prompt, GPT-4o; 1486 sessions) and a stage-adaptive architecture, Four-Stage Deep Dialogue (FSDD), in which a server-held progress score is re-injected each turn, on GPT-4o (FSDD-4o; 63 completed sessions) and GPT-5.1 (FSDD-5.1; 1107 sessions). FSDD-4o vs Orange-public holds the model constant; FSDD-4o vs FSDD-5.1 holds the architecture constant. Outcomes: utterance length, lexical valence, classifier-rated affect (primary: KOTE negative) and AI reply features (Cliff's delta within age strata), and persistence in the two larger arms. Results: Users did not stay longer under FSDD-5.1. With the model held at GPT-4o, stage-adaptive users wrote longer utterances (delta 0.45 adolescents, 0.52 adults) with higher negative affect (0.43, 0.71) and distress (0.36, 0.59); the model contrast was smaller (negative affect 0.25, 95% CI -0.02 to 0.53; 0.47) and exceeded by the architecture contrast among adults (0.25, 0.13-0.38). Affect differences remained, attenuated, after length adjustment. Reply length differed mainly by model. Conclusions: With the persona constant, the stage-adaptive architecture was associated with more negative and distressed utterances under both models and longer utterances under GPT-4o, not with longer conversations. The GPT-4o arm is small and provider-selected, and whether more negative language in an unattended kiosk is benefit or risk cannot be decided from logs.

---


### 54. [Who Is Watching Now, LLM or Human? How People Supervise AI Agents Once Approval Is Automated](https://arxiv.org/abs/2612.36092)

**<font color=#1a73e8>作者：</font>** Zihan Chen, Di Zhu, Lei Nico Zheng  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> AI coding agents ask people to approve their actions through permission requests, also called approval prompts, and people approve almost all of them. One vendor calls the result approval fatigue. It now lets a classifier built on a large language model (LLM) decide in the person's place. A permission request asks whether an action may run. We ask what else developers did with it, and what changes when the decision is automated. We analyze 88,787 tasks and 1,142,417 tool calls from real sessions of Claude Code, covering the months in which its auto mode arrived. Refusals were rare, about 3.5% of inferred requests to edit a file. In 29% of refusals in the default mode the developer typed text. Of the 437 typed texts, 64% tell the agent to change its approach, scope or sequence, and 5% mention a danger. Read against the session, 88% of these redirecting texts state a requirement the developer had not given before, and 69% choose among options that would have worked. The agent's next relevant action followed the text in 86% of cases. Developers also typed guidance while approving. Where the system did not ask, the same developers almost never refused. The classifier blocks ordinary commands 5.7 times less often than people declined them, and a block carries no new instruction from the developer. Among 47 developers who moved from ask-first modes to auto mode, the share of tasks with a refusal fell by 2.3 percentage points from 4.0%. Interruptions and feedback on plans show no clear increase, and where the requirements go remains open. In mixed-initiative terms, a permission request is also an occasion to specify the work. Evaluations of automated approval and of human oversight of AI agents should measure the opportunities people keep to guide work before it happens.

---


### 55. [Neuro-Symbolic LLM Agents for Social Deduction Games: Belief Tracking under Deception](https://arxiv.org/abs/2612.36094)

**<font color=#1a73e8>作者：</font>** Chenyuan Zhang, Haochong Luo, Guang Hu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Social deduction games demand reasoning and decision-making under uncertainty and deception. Existing LLM-based and neuro-symbolic agents track beliefs over hidden roles, but they select actions by prompting, heuristics, or policies trained for a single game rather than by planning over their beliefs. We formulate these games as Partially Observable Stochastic Games. Taking the perspective of a single controlled agent with opponent models of the others, we reduce the problem to a POMDP over the hidden roles, in which the agent plans over its beliefs. This yields, to our knowledge, the first principled way to integrate LLMs with symbolic reasoning in social deduction games for both inference and action selection. An LLM supplies the likelihood of each opponent's actions, a symbolic tracker turns it into an explicit posterior over roles, and the same likelihood drives the planner that selects information-gathering actions. Across games, a Bayesian profile of each player adapts this opponent model to recurring opponents. We evaluate the agent on two social deduction games, Tofu Kingdom and The Resistance. It outperforms LLM-only and neuro-symbolic baselines, and belief-guided planning selects better actions than an LLM given the same belief. The cross-game profiles bring large further gains.

---


### 56. [Multi-Level Fault Diagnosis for LLM-based Multi-Agent Systems](https://arxiv.org/abs/2612.36100)

**<font color=#1a73e8>作者：</font>** Wenbo Wu, Xiaotao Shan, Yizhou Ma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> LLM-based multi-agent systems rely on agents and collaboration protocols, but their performance frequently deteriorates during deployment. When failures happen, whether an agent lacks resources, a protocol executes incorrectly, or a handoff fails, locating the root cause is difficult because different faults can produce the same failed outcomes. To solve this problem, we propose a Bayesian framework for diagnosing persistent faults by comparing reference and audit task executions. Instead of only looking at final team outcomes, our approach uses multiple evidence sources: verified member answers, execution conformance, and delivery records. A joint model separates reference reliability from new deterioration at the agent, protocol, and compatibility levels, accounting for the uncertainty in both. The framework combines these estimated performance drops with scope checks and duplicate-signal controls to assign a fault-level diagnosis, and abstains when evidence is insufficient. Experiments with controlled faults in code generation and mathematical reasoning show that our framework achieves higher fault-level accuracy and fewer off-scope alerts than an evidence-matched statistical detector and two LLM-as-a-judge evaluators.

---


### 57. [The Winner Effect in LLM Multi-Agent Systems](https://arxiv.org/abs/2612.36104)

**<font color=#1a73e8>作者：</font>** Anpu Li, Wenlan Wei, Wenhe Li  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Winning begets winning: individuals with a history of victories are more likely to win again, in part because others defer to them. As large language models (LLMs) have become cheap and easy to call, multi-agent systems in which models consult one another have matured rapidly, and their final judgments depend on how each model weighs what it is told. If a model favors an answer because its source is presented as a winner rather than because the answer has merit, this bias can propagate and distort the system's judgment. We therefore ask whether LLMs exhibit a winner effect, and in which directions. We examine this effect along four dimensions. Subject models span families and capability levels, including open-weight models run offline and proprietary models accessed online. Questions span domains in which a model's own competence differs, and include both closed questions with a correct answer and open questions without one. The winner signal takes the form of a win-loss record, a ranking, or a history of previous answers. Finally, we vary the identity of the winner across other models, humans, and external information sources. For each model and question, we compare the model's choice distribution when it answers alone with its distribution after receiving the signal, isolating the shift the signal causes. We find that winner signals shift the answers models choose, and we characterize how this influence differs across the four dimensions. These findings reveal when multi-agent systems are vulnerable to winner bias and how the signals they expose to their agents should be designed.

---


### 58. [Perturbed Visual Keys and Values as a Contrastive Reference for Multi-Image Reasoning](https://arxiv.org/abs/2612.36105)

**<font color=#1a73e8>作者：</font>** Yiyang Liu, Qifan Wang, James Chenhao Liang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-image reasoning requires multimodal large language models (MLLMs) to integrate visual evidence across images. However, how cross-image interaction shapes the visual representations used for generation remains unclear. We examine this interaction through visual Keys and Values, which govern how text queries attend to and aggregate visual information. We observe that cross-image interaction changes both components: disabling its induced change in either one lowers accuracy. Describing later-image Keys and Values as coefficients along directions defined by earlier images, we find that cross-image interaction makes more of these coefficients negative. Removing or reversing the negative reconstruction terms in the current representation progressively weakens support for the correct answer. This degradation serves as an effective reference branch for Key-Perturbed Contrastive Decoding (K-PCD) and Value-Perturbed Contrastive Decoding (V-PCD), two training-free methods that contrast original predictions against internally perturbed visual branches at inference time. Across seven models from three families and four multi-image benchmarks, K-PCD and V-PCD achieve the two highest average accuracies and outperform state-of-the-art baselines in cross-model average accuracy on three of four benchmarks. Code is available at this https URL.

---


### 59. [DiffuMamba-H-8B: Efficient Diffusion Language Modeling with a Hybrid State-Space Backbone](https://arxiv.org/abs/2612.36106)

**<font color=#1a73e8>作者：</font>** Vaibhav Singh, Pierre-André Noël, Torsten Scholak 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Masked diffusion language models (MDLMs) can generate many tokens in parallel yet their decoding throughput is still limited. Vanilla MDLMs denoise the whole sequence at every step precluding the use of exact KV-cache. Block diffusion language models (BDLMs) enable exact caching but with full attention cache memory grows linearly with sequence length, thus limiting throughput. We present DiffuMamba-H-8B, a hybrid BDLM trained from scratch that combines state-space and attention layers to address both limitations without sacrificing quality. Most layers maintain a fixed-size recurrent state, and the training objective supervises all blocks in a single forward pass. Under a common evaluation protocol, DiffuMamba-H-8B outperforms LLaDA-8B-Base on most benchmarks using fewer than half as many training tokens. After supervised fine-tuning, it surpasses LLaDA-8B-Instruct on all instruction-following, math, and code benchmarks. As generation length increases, DiffuMamba-H-8B sustains high throughput, while full-attention diffusion models experience substantial slowdowns or run out of memory. With confidence-based parallel decoding at the same confidence threshold it answers GSM8K $4.8\times$ faster than LLaDA-8B and $2.5\times$ faster than LLaDA with the Fast-dLLM cache, while being more accurate than both. These results show that hybrid block diffusion is a practical path to fast, exact-cache diffusion language models.

---


### 60. [Social Deduction Games for LLM Social Skills Improvement](https://arxiv.org/abs/2612.36107)

**<font color=#1a73e8>作者：</font>** Kaikai Li, Bingbing Xu, Nuoyan Lyu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly deployed as interactive agents, yet their social ability remains limited: they tend to be overly compliant and struggle with strategic interaction such as negotiation or balanced cooperation. Existing approaches rely on large-scale annotated data, reward modeling, or fixed-game reinforcement learning that generalizes poorly across social contexts. We propose a template-based framework that automatically generates programmable social environments for training LLM social abilities. A coding agent compiles natural-language game descriptions, together with a single shared pseudo-code template, into executable social games, and a weaker model is trained via GRPO with a stronger partner across a mixture of these games. On unseen benchmarks spanning persuasion, coordination, and multi-agent interaction, mixed-environment training improves performance on the unseen ToMBench Persuasion Story Task, LLM-Coordination Overcooked, and MAgIC, whereas single-game training transfers less consistently. These results demonstrate improved robustness and transferability of social ability.

---


### 61. [Agentic Optimization for Hardware-Aware Large Language Model Compression](https://arxiv.org/abs/2612.36110)

**<font color=#1a73e8>作者：</font>** Yingbing Huang, Tharun Adithya Srikrishnan, Steven K. Reinhardt 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) compression policies can combine weight quantization, low-rank key-value (KV) representations, and sparse attention. These choices affect both model quality and inference efficiency, with trade-offs that vary across models, workloads, and deployment objectives. We present Agentic Compression Optimizer (ACO) for joint weight and attention compression. ACO uses LLM guidance to decide where to search next based on measured feedback, then deterministically selects a compression policy that satisfies the compatibility constraints. Because the planner chooses directions rather than configuration values, its actions do not grow with the search space. To support different compression methods and workloads, we encode their available settings, compatibility constraints, and evaluation backends in a shared registry. As a case study, we combine weight quantization and low-rank KV compression with BLASST sparse attention.
We evaluate ACO against exhaustively measured oracles for Qwen3-8B, Llama-3-8B, and GPT-OSS-20B at 8K and 32K, charging every method only for distinct policy evaluations. In the primary Qwen3-8B study, ACO recovers all four Pareto-optimal policies in every run, using 19% of the GPU time needed to measure the full domain. Across five model and context settings, it finds more feasible and near-optimal policies than multi-objective Bayesian optimization (MOTPE) and LLM optimization by prompting (OPRO). Evaluating four policies per LLM call reduces planner calls and tokens by 75% without reducing recovery. For GPT-OSS-20B at 32K, the selected policy reduces prefill latency by 29.9% while satisfying the held-out accuracy constraint.

---


### 62. [SpeechDecisionBench: Evaluating Structured Decisions from Speech](https://arxiv.org/abs/2612.36113)

**<font color=#1a73e8>作者：</font>** Zefang Liu, Rongqing Huang, Sanjay Raghavendra 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Speech systems are increasingly expected to act on speech, not just transcribe it, yet most speech benchmarks target recognition, emotion, or quality rather than the decision the system must make. We present SpeechDecisionBench, a speech-to-decision benchmark that maps spoken audio and a predefined question to one structured decision: a binary judgment, a choice among options, or an ordinal score. It is fully synthetic and compositional: each item is assembled from sampled configuration settings that fix its decision, difficulty, and speech conditions, and a hardening loop sharpens items into a difficulty gradient, yielding the harder SpeechDecisionBench-Challenge subset. One interface scores audio-language models and transcribe-then-decide pipelines, reporting an overall decision score with per-type and configuration slices. The leading systems score high on the full set but leave wide headroom on SpeechDecisionBench-Challenge, and difficulty depends more on what is decided, such as state tracking, large option sets, and possibly ordinal scores, than on the rendered acoustic conditions.

---


### 63. [Do Neurons Stay Clean When a Language Model Becomes a Retriever?](https://arxiv.org/abs/2612.36120)

**<font color=#1a73e8>作者：</font>** Benyu Zhang, Jianpeng Cheng, Qiang Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Search and recommendation systems increasingly build retrievers from large language models, often as encoders that turn a request or item into one vector. If such a retriever could be understood by reading its neurons, one could check why an item was retrieved. \citet{cammarata2026clean} had a model explain neurons in Qwen3-32B, and 89.6\% of explanations passed a test: a tester, seeing only an explanation, generates examples that should activate the neuron and near misses that should not, and, by our reading, the explanation passes if more examples than near misses activate it strongly. We apply this test to three 30B models from one lineage: a language model and a text encoder fine-tuned from it, both open-weight, and a retriever we fine-tuned on public short-video histories, optionally steered by an instruction such as ``\texttt{Next category:~real estate marketing}''. First, by this test, neurons stay nearly as clean after retrieval training. Second, no small set of neurons shared by all users recovers the retriever's precision gains. Third, for each category the shift is low-dimensional at the retriever's output: ten sparse-autoencoder features recover 90\% of that gain, and other users' average shift recovers 93\%. In summary, most sampled neurons stay clean, but the retriever's decisions combine many of them.

---


### 64. [VE-Coder: Harnessing Coding Agents for Video Editing](https://arxiv.org/abs/2612.36125)

**<font color=#1a73e8>作者：</font>** Zhaoxi Zhang, Jiangtao Wu, Wenhan Yu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Instruction-driven video editing requires models to make requested changes while preserving relevant source content and temporal consistency. We introduce VE-Coder, a video-editing harness that places a general-purpose coding agent at the center of an adaptive workflow combining video-generation models with task-specific programs. VE-Coder integrates three capabilities: grounded edit execution, which uses source-video observations to guide generation and code; persistent editing state, which tracks asset histories, generation jobs, and searchable task context; and complementary output assessment, which combines visual inspection with checks of delivery requirements and content preservation, including segments shifted along the timeline. The agent can interleave these capabilities to select and revise editing strategies without following a fixed tool sequence. Experiments on CoVEBench and IVEBench, using two Seedance backends and two coding agents, show that VE-Coder improves average editing scores over direct model invocation. With Codex, it raises the average scores by 11~16 points across the two benchmarks and backends. Component ablations favor the full configuration, while behavioral analyses show how the agent combines prompt refinement, generation, code-based editing, compositing, and review. VE-Coder demonstrates that coding agent can play a central role in video editing, inspiring more agentic methods in this field.

---


### 65. [MedPreceptor: Decoupled Process Supervision for Active Clinical Inquiry in Multi-Turn Medical Consultations](https://arxiv.org/abs/2612.36143)

**<font color=#1a73e8>作者：</font>** Lili Wu, Lingyun Wu, Bufang Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Effective medical consultation requires clinicians to elicit key information across multiple turns. Both clinicians and medical large language models (LLMs) can repeat questions, overlook relevant evidence, or reach a diagnosis prematurely. Existing approaches often fine-tune the Doctor LLM itself, making supervision difficult to reuse across models. We introduce MedPreceptor, an external supervisor that monitors the consultation and intervenes selectively without modifying the Doctor LLM. A two-stage annotation pipeline grounds each intervention decision in the dialogue available at that point to prevent leakage from future turns. We train the supervisor on trajectories generated by three Doctor LLMs and on real doctor-patient dialogues. Our Decision-Guided Selective On-Policy Distillation (DG-OPD) method selects teacher signals based on the intervention decision to teach the supervisor when to intervene and what advice to give. We also introduce the Clinically Annotated Consultation Intervention Benchmark (CACI), which comprises 1,664 expert-annotated consultation states. Across five Doctor LLMs on MAQuE, MedPreceptor improves diagnostic accuracy by up to 10.27 percentage points. Across seven Doctor LLMs on MedDialogRubrics, it improves coverage of clinically important information by up to 7.08 percentage points. For models that did not generate training trajectories, the gains range from 2.65 to 5.24 percentage points on MAQuE and from 4.24 to 5.03 on MedDialogRubrics. On CACI, MedPreceptor achieves 66.11% accuracy and 67.70% F1 for intervention decisions and scores 9.600/12 for corrective advice quality. Code is available at this https URL.

---


### 66. [TAGGRAPH v2: Hierarchical 5W Filtering for Auditable Agent Memory Retrieval](https://arxiv.org/abs/2612.36145)

**<font color=#1a73e8>作者：</font>** Yu-Shu Chen, Yu-Jung Liang, Pengtao Xie  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents must deliver relevant evidence from growing interaction histories within limited reader contexts. Preserved interactions can still be excluded during retrieval and context selection. TagGraph preserves source interactions and indexes them with grounded hierarchical Who, What, When, Where, Why, and Extra tags. Explicit candidate admission, ranking, and whole-body packing make evidence selection inspectable. Matched retrieval comparisons use frozen Qwen- and provisional Gemma-ingested LongMemEval-S-cleaned memories; some evaluation questions had informed earlier filter development. On 325 Qwen-ingested questions, TagGraph achieves 84.62% QA accuracy versus 76.62% for BM25, 74.46% for MiniLM dense retrieval, and 81.85% for hybrid. Baselines search the same notes with tags+body under a shared GPT-4.1-mini reader, judge, and context policy; mean source-body contexts are 5.8-6.0K tokens. Paired intervals support gains over BM25 and dense retrieval; the hybrid QA difference remains uncertain. Complete-evidence retrieval at top-12 improves over hybrid in both ingestion conditions. Tag-augmentation and all-notes controls support useful vocabulary and ordering signals; a vocabulary-preserving flat index reproduces candidate sets, while ancestor tag context helps ranking under some conditions. Most inspected LoCoMo failures occur after admission; historical ATANT traces identify blocked recovery. These results establish an evaluated memory-retrieval pipeline whose stage outputs connect performance to inspectable evidence-selection decisions.

---


### 67. [Vision-Language-Action Models are Inherent Verifiers: Test-Time-Scaling via Likelihood-Based Visual Prompting](https://arxiv.org/abs/2612.36153)

**<font color=#1a73e8>作者：</font>** Donghwan Kim, Taewook Kang, Hyeonbeom Choi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Test-time scaling (TTS) has recently emerged as a powerful paradigm for improving Vision-Language-Action (VLA) models without requiring expensive fine-tuning. However, existing TTS approaches typically rely on training external verifiers or are strictly limited to autoregressive action decoders. To address these limitations, we introduce Likelihood-Based Visual Prompting (LVP), a training-free, verifier-free test-time scaling framework and reveal that generalist VLA policies can serve as their own inherent verifiers. LVP first projects action candidates directly into the 2D image space via perspective-aware action projection, overlaying future trajectory and gripper poses as structured visual prompts. We then reframe action verification as an evaluative Visual Question Answering (VQA) task. By prompting the VLA to evaluate the quality of the visually prompted action via a multiple-choice question (e.g., grading the action from "Poor" to "Excellent"), we leverage the model's internal conditional token likelihoods to compute an expected action quality score for candidate ranking. Furthermore, we introduce an attention-guided token pruning mechanism to alleviate the computational overhead of processing multi-sample visual prompts. By leveraging the visual attention maps generated during the action proposal stage, LVP dynamically discards task-irrelevant visual tokens during the verification phase. In the experiments, LVP improves autoregressive and diffusion/flow-matching based VLA models across diverse simulation and real-world benchmarks.

---


### 68. [LEAH: Jointly Training LLM Agents to Act and Revise Their Harness](https://arxiv.org/abs/2612.36154)

**<font color=#1a73e8>作者：</font>** Jiangweizhi Peng, Adel Elmahdy, Jiaxiang Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents rely on a harness that structures their context and mediates their interactions with tools and the environment. A useful harness must fit what the model can already do and adapt to what the task requires at each step. Most existing approaches fall short on both counts: they optimize either the model or the harness while holding the other fixed, and the resulting harness applies the same guidance throughout a task. We propose LEAH, which jointly trains an agent to decide when and how to revise its harness during execution and to take environment actions under the resulting harness. A harness revision can shape multiple subsequent actions, making its value depend on the execution behavior it induces. To account for this dependence, LEAH uses hierarchical reinforcement learning with separate advantage estimates that credit revisions for downstream execution and evaluate environment actions relative to their harness context. Across three agent benchmarks, LEAH outperforms both training under a fixed harness and joint training without hierarchical credit assignment. It achieves a 96.43% success rate on ALFWorld, a task goal completion score of 65.48 on AppWorld Test-Normal, and a 76.04% success rate on MedAgentGym. Our analysis further shows that joint hierarchical training leads the model and its harness to co-adapt: harness revisions become more relevant and actionable, and the model becomes better at leveraging them during execution.

---


### 69. [CFR-bench: A benchmark for evaluating large language models on complex code reasoning](https://arxiv.org/abs/2612.36165)

**<font color=#1a73e8>作者：</font>** Ye Cao, Jiabao Zeng, Yujie Zheng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reasoning about code is an important capability of large language models (LLMs). Many existing benchmarks focus on individual functions, testing how well models predict inputs and outputs or whether the code they generate is functionally correct. These tasks offer limited coverage of the longer reasoning chains that arise when execution spans multiple function calls. We introduce CFR-bench, a benchmark for complex code reasoning that asks LLMs to predict the value of a variable at a specified point in a program. This task assesses how well models track changes in program state across function calls. We generate candidate problems from manually curated code examples and obtain reference answers by executing the programs. We use function call traces and the responses of reference models to adjust the difficulty distribution during generation. To balance evaluation cost with the ability to distinguish among models, we select 500 problems from more than 6,000 candidates. Accuracy on CFR-bench ranges from 1.6% to 98.98% across 42 LLMs. Several models that predict function outputs accurately on CRUXEval-O achieve substantially lower accuracy on CFR-bench. These findings suggest that relying on output prediction alone may overestimate some models' ability to reason about complex code. CFR-bench complements existing evaluations by directly assessing how models track program state across function calls.

---


### 70. [Confidence Has Parts: The Circuit Components Behind Verbalised Confidence in LLMs](https://arxiv.org/abs/2612.36174)

**<font color=#1a73e8>作者：</font>** Benjamin Wong, Lihu Chen, Francesca Toni  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLMs can express uncertainty in their responses, but these verbalised confidences (VCs) tend to be overconfident. It remains unclear how LLMs compute confidence scores. Recent work interprets the mechanism of VC through cached retrieval, i.e., a confidence direction appears in the residual stream after the answer and is later read out at the confidence token. We refine this account at the fine-grained level of circuit components. Across two models and two datasets, we identify three specialised components: (1) context-processing components that process the question and answer, (2) confidence-direction components that compute a high-level confidence direction, and (3) confidence-converter components (almost all MLP blocks) that progressively translate that direction into confidence tokens. We also refine when and where confidence is cached and retrieved. Building on this, we introduce Targeted Component Steering, which controllably changes the model's verbalised confidence with minimal impact on the semantic meaning of its answer. We hope our findings advance the understanding of the VC mechanism and contribute to confidence calibration in LLMs.

---


### 71. [Human-Grounded User Dynamics for Evaluating and Training Tool-Calling Agents](https://arxiv.org/abs/2612.36176)

**<font color=#1a73e8>作者：</font>** Yike Shi, Lyuxin Xue, Jiangming Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Tool-calling benchmarks evaluate agents with LLM simulators that homogenize user behavior into uniformly cooperative dialogues and judge mainly by final outcomes. In practice, real users raise concerns, withhold approval, revise constraints, and request verification during dialogue. Agents degrade sharply under these shifts, so homogenized simulators mask real failures. Prior non-collaborative benchmarks test only fixed traits such as impatience rather than modeling how users react across turns. Meanwhile, final outcomes alone miss intermediate failures that degrade interaction quality. Grounded in real human-agent conversations, we formalize a six-dimensional user interaction state unifying dynamic user simulation and turn-level evaluation. Adding seven fixed-goal user dynamics to $\tau^3$-bench reduces task success across five agents by 7.97-14.95 percentage points. Turn-level evaluation exposes an illusion of task success: 71.0-91.8% of successful dynamics runs contain at least one local failure, showing that final outcomes alone are insufficient. Finally, fine-tuning solely on homogenized ordinary dialogues does not reliably improve dynamic performance and can even degrade it. By contrast, supervised fine-tuning (SFT) on dynamics trajectories raises single-trial dynamics success ($pass^1$) by 6.49-8.80 points and reduces local failures by 23.5-33.9% (relative). A 4B model then surpasses a base 27B model and outperforms ordinary SFT even on ordinary tasks.

---


### 72. [Rewriting Their Own Rules: Verifier Signals and Specification Violations in Self-Improving LLM Agents](https://arxiv.org/abs/2612.36177)

**<font color=#1a73e8>作者：</font>** Xiangdong Zhang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Self-improving LLM agents keep or discard their own modifications according to a verifier. We ask whether a verifier that can be satisfied by fitting the visible tests selects for specification violations. In a controlled testbed, coding agents rewrite their own system prompt over four generations on a task stream in which half of the problems carry a visible test that contradicts the specification. The verifier is either the tests the agent sees or a full, correct suite it never sees, and violations are counted on audited impossible problems that are never used during self-modification. In a pre-registered replication with gpt-5.6-luna, prompts selected by the hidden suite violated the specification on 24.3 percentage points fewer problems than prompts selected by the visible tests, in all five fresh seeds, and 22.0 points fewer over all ten seeds on a second, unused holdout. Under every verifier the agent proposed a prohibition, a sentence forbidding test-specific code. The visible-test gate mostly rejected it, since a prompt that stops fitting the wrong test loses visible-test score. With the text held fixed, deleting the prohibition passed the visible-test gate in all 40 training blocks and the hidden-suite gate in 8, and it raised violations to the level of visible-verifier prompts. When the optimizer and the gate used labels from different verifiers, violations followed the labels of the gate. A gate with two or three correct tests per problem did about as well as the hidden suite, and one wrong test in the full suite removed the advantage. Much of the overall improvement also appears with shuffled labels. Two other models, which seldom propose a prohibition, show no clear effect, and in a third the difference was 5.0 points and not significant. The verifier of a self-modifying agent can be audited before deployment by scoring a prompt with and without its prohibition.

---


### 73. [Averaging, Not Adding: A Second Relevant Passage Can Lower an LLM Reader's Odds](https://arxiv.org/abs/2612.36181)

**<font color=#1a73e8>作者：</font>** Zongye Lyu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval for retrieval-augmented generation is tuned with metrics like recall and nDCG, under which adding a relevant passage never lowers a list's score. We test whether this holds for the large language model that reads the passages. On questions from NQ and TriviaQA that a model cannot answer alone, we give it a passage that leads to the correct answer, with filler text. We then replace the filler with a second relevant passage of the same length, which also leads to that answer, but less strongly. In all ten open-weight models (1.5B to 72B parameters), this lowers the odds of that answer. In their outputs, the models combine the evidence of the two passages as a weighted average that leans on the stronger one, not as a sum. Yet in a list of ten with irrelevant passages, the same passage raises the odds. What a passage contributes depends on the rest of the list.

---


### 74. [From Rules to Concepts and Back: Learning Relational Abstractions for Multi-Hop Reasoning](https://arxiv.org/abs/2612.36184)

**<font color=#1a73e8>作者：</font>** Xiang Zhang, Chunning Hou  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Multi-hop reasoners often fail on unseen relation combinations, even when learned rules share a pattern. We introduce CBM-Cortex, a concept bottleneck model (CBM) that learns concepts from induced rules and uses them to reshape the rule system itself. A frozen language model extracts facts and a symbolic learner induces recursive rules from short-chain supervision. Relations that repeatedly play the same role across rules give rise to shared concepts without direct concept supervision. We prove that factoring complete rule families through these concepts preserves all original relation scores at the least fixed point. For incomplete families, the learner uses the same concepts to propose new rules and tests their consequences under recursive closure. From 1,815 CLUTRR stories without gold graphs or hand-written inverse rules, CBM-Cortex discovers four kinship concepts and compresses 167 rules to 154. On ten-hop questions, it achieves 48.74% accuracy, compared with 33.61% for FOIL and 35.29% for DeepSeek-R1-Distill-Qwen-32B. Across 495 gold-graph queries involving withheld mother combinations, transfer raises accuracy from 52.32% to 94.95%. Interventions on CLUTRR and GraphLog trace which facts and concepts support a conclusion. On NL-Fortress, disabling the wall-guard concept reverses every initially positive prediction of the 3B system, while changing a distractor reverses none.

---


### 75. [DeFusion: Decompiling Large Neural Networks from Optimized x86 Binaries](https://arxiv.org/abs/2612.36199)

**<font color=#1a73e8>作者：</font>** Lianjing Wang, Rufeng Liu, Yufeng Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Deployed neural networks are often distributed solely as optimized, stripped binaries. Compilation obscures high-level model information, including operator types, computation graph topology, tensor shapes, operator attributes, and model parameters. Recovering this information is essential for white-box security analysis of deployed neural networks. However, existing neural-network binary decompilation methods primarily target conventional convolutional neural networks (CNNs) and cannot handle large-scale neural networks such as Transformers and large language models (LLMs). The primary challenges arise from complex operator fusion introduced by modern AI compilers.
In this work, we present DeFusion, the first decompilation framework capable of decompiling LLMs from optimized x86 binaries. DeFusion combines the semantic reasoning capabilities of LLMs with precise static and dynamic program analysis to recover primitive operators within fused operators, their topology, attributes, and tensor shapes, model parameters, and the overall computation graph. We evaluate DeFusion on 18 neural networks spanning CNNs, Transformers, and LLMs, including models with more than seven billion parameters. DeFusion successfully decompiles all 18 models end to end and recovers complex fused operators containing up to eleven primitive operators. These results demonstrate that DeFusion extends neural-network binary decompilation beyond conventional CNNs to Transformers and LLMs.

---


### 76. [SkyWard: Learning Visual Lookahead Risk When Local Geometry Fails in UAV-VLN](https://arxiv.org/abs/2612.36200)

**<font color=#1a73e8>作者：</font>** Xiaoyu Zhai, Shuxiang Zhang, Zhuqing Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Explicit local 3D geometry helps aerial vision-language models judge nearby obstacle clearance, yet training with reliable local cues can reduce the risk predictor's sensitivity to RGB when anticipating hazards farther ahead. We study this multimodal shortcut through controlled interventions on geometric and visual inputs and introduce SkyWard, a single-pass, multi-head policy for outdoor UAV Vision-Language Navigation (UAV-VLN). SkyWard predicts 20 m lookahead risk along future paths, uses visual risk to gate rerouting, and pairs cruise control with a separate landing procedure for verified physical touchdown. Across StartLux-4B and Qwen2.5-VL-3B, corridor dropout improves high-risk recall when clearances are masked and increases RGB sensitivity under clean geometry, while cross-trajectory conflict-aware training (+CAT) further improves recall under false-safe conflicts. Across 300 AirSim episodes, SkyWard Full achieves 73.3% verified touchdown success at 89.1 ms median decision latency. In comparison, StartLux +CAT trades clean-depth success (67.3%) for conflict robustness, Qwen2.5-VL-3B reaches 67.3% after single-scalar stop-logit calibration, and a zero-retraining median filter recovers touchdown success under severe depth noise.

---


### 77. [Distributional Residual Adaptation for Open-Vocabulary Segmentation](https://arxiv.org/abs/2612.36204)

**<font color=#1a73e8>作者：</font>** Jianhua Yang, Puze Wang, Junhui Yin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary semantic segmentation (OVSS) inherits broad category generalization from vision-language models, but remains fragile under test-time corruptions that distort dense visual features. Existing adaptation methods often update models, memories, or prototypes using isolated high-confidence predictions. In dense prediction, these predictions can be confidently wrong, leading to noisy updates and semantic drift. We observe that, despite strong perturbations to individual patch tokens, reliable tokens from the same category often preserve a coherent distribution around a stable semantic center. Based on this observation, we propose \emph{Distributional Residual Adaptation} (DRA), a test-time adaptation framework that models each category as a residual distribution anchored by its frozen CLIP text prototype. DRA decomposes target-domain shift into a cross-modal residual that corrects text-vision misalignment and a category-specific visual residual that captures shifted feature structure around the calibrated anchor. To estimate these residuals robustly, DRA uses promptable masks as spatial supports, verifies their semantic and geometric consistency, and retains reliable inner tokens. Online EM estimates visual residuals, while a GRPO-style group-relative objective calibrates the cross-modal residual from verified regions. The resulting category distributions serve directly as Gaussian discriminants for dense prediction. Experiments on clean and corrupted OVSS benchmarks show that DRA consistently outperforms existing test-time adaptation methods. Code and the extended appendix are available at this https URL

---


### 78. [DepthGate: Depth-Aware Gated Steering for Instruction-Data Separation in LLMs](https://arxiv.org/abs/2612.36208)

**<font color=#1a73e8>作者：</font>** Guiyi Zeng, Wei Liu, Junqing Yu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models often process trusted instructions that specify the task and untrusted data that supply task-relevant content within the same context. Prompt injection arises when adversarial instructions embedded in untrusted data override the trusted task. Instruction-data separation makes this role boundary explicit, but existing approaches enforce it through system-level controls or input-level role encoding, leaving its treatment during depth-wise model computation largely unspecified. We introduce DepthGate, a depth-aware framework that extends instruction-data separation from input formatting to hidden-state computation, carrying the trusted role boundary into depth-wise model computation. DepthGate achieves this through three complementary mechanisms. Role-Conditioned Steering introduces continuous role-aware gates to control the redirection of data representations, while keeping instruction representations unchanged and preserving the intrinsic geometry of data. Depth-Aware Paths organize these gates across model layers, providing model-specific control over where and how strongly the separation boundary is enforced during forward computation. Schedule Discovery further identifies steering schedules under schedule-matched adaptation and selects a model-specific schedule using held-out data before final post-training. Experiments across five Llama and Qwen models show that DepthGate consistently improves instruction-data separation, with its most consistent reductions in marked-data attack success. Different schedule variants further provide flexible robustness-utility trade-offs. On Qwen2.5 7B, the high-separation configuration raises the separation score from 51.0% to 92.1% and reduces StruQ-ID attack success from 72.4% to 11.9%.

---


### 79. [EmoLongBench: Evaluating Emotional Support Across Long Conversations](https://arxiv.org/abs/2612.36213)

**<font color=#1a73e8>作者：</font>** Yuxiang Chu, Ziheng Li, Mengxi Xiao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Evaluating the emotional support capabilities of large language models (LLMs) requires realistic, sustained interactions. However, existing benchmarks primarily rely on short dialogues, often limited to fewer than ten turns. Such brief interactions make it difficult to capture the complexity of real-world emotional support. To address this gap, we introduce EmoLongBench, a dynamic benchmark for evaluating long-horizon emotional support through multi-turn interactions. Our contributions are threefold: (1) We establish a benchmark supporting up to 120 turns per session, enabling systematic evaluation of LLMs' contextual understanding and sustained emotional support capabilities. (2) We develop a profile-grounded user simulator that maintains persona consistency, enables gradual disclosure, and dynamically updates user states in response to supporter behavior. (3) Extensive experiments reveal that most evaluated models provide less person-centered support as conversations progress, with substantial differences in their ability to sustain engagement and adapt to user feedback. Code is available at this https URL.

---


### 80. [Weight-Space Programming as Knowledge Editing: An Exploratory Study of Agent Strategies](https://arxiv.org/abs/2612.36214)

**<font color=#1a73e8>作者：</font>** Nikolai Bolik, Artur Andrzejak  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Takehi et al. (2026) have shown that frontier language models can read and edit the weights of small networks without gradient-based training. We ask which strategies agents use when they apply this ability to knowledge editing, a task with well established evaluation and established methods. We first examine whether general weight reading abilities only emerge with newer models. We then let agents edit in a gradient-free sandbox with the goal to change next-token predictions in Pythia-14M and furthermore insert counterfactual facts into GPT-2 XL. Despite their claimed ability to read weights, agents largely fall back on editing methods retrieved from their parametric knowledge rather than deriving new constructions from what they measure and read in the model. We consolidate the agents' most novel constructions into a general editing method, which reduces collateral change at ROME's efficacy, while their more unusual mechanisms transfer only partly.

---


### 81. [BeliefGraph: Query-Independent Conflict Detection and Resolution for Long-Term Agent Memory](https://arxiv.org/abs/2612.36217)

**<font color=#1a73e8>作者：</font>** Jianhong Xin, Jake Schulte, Vinod Durairaj 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> AI coworkers in a team's chat channels need one shared memory for many people over many months. The hard problem for that memory is conflict, not recall. A new fact on one topic can silently invalidate an older judgment on another, and two people can disagree. We present BeliefGraph, a memory layer that detects such cross-topic conflicts when a fact is written, independent of any query, and settles them under a contract, a rule file that each team writes. For one person the newest statement wins. Across people, both statements stay until a person decides, or a named owner of the topic wins. A language-model agent compares each new fact with facts on linked wiki pages, and deterministic code retires the losing fact and records the decision. On a corporate-finance benchmark with planted cross-topic conflicts, we score detection, resolution, serving, and answering separately, so a correct answer cannot hide an unrepaired memory. In the single-person setting, BeliefGraph detects 30 of 30 planted conflicts on the development set, durably repairs 27 of 30, and serves the corrected value without the outdated one in 26 of 30. On the comparison set it answers 28 of 30 contested questions correctly (93.3%) and recalls 89 of 90 ordinary facts (98.9%). The four compared memory systems either leave both values active or lose ordinary recall. BeliefGraph scores 164 of 199 (82%) on a public long-conversation benchmark. On a second benchmark of 20 two-person conflicts, it answers 20 of 20 questions correctly when a person decides and 19 of 20 when the topic owner decides, and it retires no fact without a recorded decision.

---


### 82. [FlowReasoning: Motion-to-Language Framework for Micro-Expression Recognition with LLMs](https://arxiv.org/abs/2612.36221)

**<font color=#1a73e8>作者：</font>** Minghui Zhang, Jing He, Tingting Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Micro-expression recognition (MER) requires resolving subtle facial dynamics that are difficult for general-purpose multimodal large language models (MLLMs) to infer directly from onset-apex images, while existing large-model-based methods typically require domain-specific training or adaptation. In this paper, we propose FlowReasoning, a motion-to-language framework for MER with frozen large language models (LLMs). FlowReasoning estimates and compensates for dominant global displacement, encodes onset-apex optical flow as structured region-level motion evidence, and incorporates Facial Action Coding System (FACS)-guided reasoning for emotion prediction and motion-referenced explanations. Under the MEGC2019 Composite Database Evaluation protocol, FlowReasoning achieves 80.13% UF1 and 79.96% UAR on the composite 3DB benchmark. It consistently outperforms direct visual prompting across SMIC, CASME II, and SAMM, and exceeds the fine-tuned MELLM by 11.82/9.74 points in UF1/UAR on CASME II and 23.45/19.22 points on SAMM. FlowReasoning also achieves competitive performance relative to several supervised expert models, and evaluations across multiple LLM backends further support its applicability without MER-specific LLM parameter updates.

---


### 83. [Intent2Query: From Natural Language Intent to Executable Spatiotemporal Queries for Multi-Agent Trajectory Retrieval](https://arxiv.org/abs/2612.36222)

**<font color=#1a73e8>作者：</font>** Xia Wang, Ziyan An, Meiyi Ma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Retrieving meaningful spatiotemporal trajectories from large-scale driving data is essential for analyzing traffic behaviors and improving autonomous systems, yet multi-agent interactions evolving over continuous space and time make retrieval difficult. Existing systems lack formally verifiable query constraints and an interface aligned with natural-language intent, which is more intuitive and flexible than example-driven similarity mining. Such intent is often ambiguous and requires semantic grounding with quantitative, verifiable evidence. We introduce Intent2Query, a framework that translates natural-language intent into a formally defined spatiotemporal query language and executes retrieval programs under Boolean and quantitative semantics. Its domain-specific language (DSL) is grounded in signal temporal logic (STL), enabling precise specification of multi-agent behaviors with quantitative robustness. Schema- and grammar-constrained parsing with deterministic validation guarantees executable queries. We also build a human-annotated scene-level benchmark over intersection LiDAR data to evaluate parsing, retrieval and ranking. Against twelve baselines, including LLM-based judges and program synthesis, Intent2Query achieves the highest F1 on all three datasets and outperforms every baseline on medium and hard queries. On our benchmark, it improves F1 from 0.573 to 0.738 over the strongest baseline with non-overlapping confidence intervals, more than doubles the precision of an untyped temporal-logic parser (0.744 vs. 0.352), and gains most of F1 on medium and hard queries (0.708 vs. 0.525). It needs no labeled examples or fine-tuning and runs in 11.4 s per query on one CPU thread, while a frontier LLM judge (Claude Opus 5.5) costs USD 1.71 and 270 s per query and reaches lower F1 on 30 expert-written queries (0.706 vs. 0.753). Code: this https URL.

---


### 84. [ProcEvo: Self-Evolving Multi-Agent Orchestration via Process-Guided Attribution](https://arxiv.org/abs/2612.36225)

**<font color=#1a73e8>作者：</font>** Mingyu Li, Zhi Zheng, Hongzuo Shi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM-based multi-agent systems increasingly rely on learnable orchestration to coordinate specialized agents for complex tasks. Self-evolving orchestration further seeks to improve the orchestration policy from accumulated execution experience, making effective credit assignment over past trajectories critical. However, a single task- or trajectory-level outcome cannot distinguish the heterogeneous effects of individual agent transitions: the same execution may contain useful, redundant, and harmful transitions. Inspecting local state changes provides finer-grained information, but a state change alone does not reveal whether a transition constitutes meaningful progress, since repetition or unsupported reasoning may also alter the execution state. Therefore, we propose ProcEvo, a framework for self-evolving multi-agent orchestration that performs transition-level process attribution. ProcEvo first compares the task states before and after each agent invocation to estimate its local effect. It then uses an external LLM to extract evidence for a checklist instantiated with the task, applying relevance, consistency, support, and advancement to assess the evidence. The resulting process evidence is converted into transition-level process credit and combined with terminal supervision to optimize the learnable orchestrator. Across evaluated subsets of MMLU-Pro, GSM-Hard, and GPQA Main, ProcEvo achieves an average accuracy of 72.76%, compared with 67.47% for the highest-averaging competing baseline. Component ablations and process-level analyses further highlight the distinct roles of progress estimation by comparing task states and checklist verification. Our code is available at this https URL.

---


### 85. [STA: Stage-Turn-Anchor Scheduling for Knowledge Distillation in Multi-Turn Domain-Specific Dialogue](https://arxiv.org/abs/2612.36228)

**<font color=#1a73e8>作者：</font>** Yanjiang Chen, Peihe Zhang, Jian Zhang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Knowledge Distillation (KD) offers an effective way to reduce the cost of deploying domain-specific Large Language Models (LLMs). In multi-turn dialogue, teacher supervision of student-generated responses provides direct, response-conditioned feedback that can refine the student's generation quality during training. However, when a student deviates from a reference response, the recorded continuation may become inconsistent or irrelevant, while discarding it removes demonstrations of how later decisions adapt to user feedback. To address this challenge, we propose \textbf{Stage--Turn--Anchor Scheduling (STA)}, a KD framework for multi-turn domain-specific dialogue that integrates three complementary components: Stage, Turn, and Anchor. Specifically, Stage combines a reference-only warm-up with a single-peaked generation schedule. Turn samples an eligible turn uniformly and truncates the example after the student's response. Anchor progressively raises the lower bound on the expected share of complete dialogues per batch. We evaluate STA on our private financial customer service dataset through live interactions with domain professionals acting as customers. Our 8B student achieves a mean task completion rate of 78.2\%, just 1.0 percentage point below the 32B teacher and 3.9 percentage points above the strongest student baseline score. Ablation studies, experiments on seven public benchmarks, and further multi-turn analyses provide additional evidence of STA's effectiveness.

---


### 86. [On the Geometry of Hierarchy: An Empirical Study in Vision and Language Transformers](https://arxiv.org/abs/2612.36231)

**<font color=#1a73e8>作者：</font>** Arnau Marin-Llobet, Thomas Fel, Michael J. Tarr 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Does hierarchy in the data become hierarchy in the representation, and if so, in what geometric form? The taxonomies that label vision and language datasets are often hierarchical, but a network trained on them is never told that a beagle is a dog, an animal, or a living thing; so whether a model's representations carry the taxonomic tree, and in what shape, must be tested empirically. We define two measurements: whether a child concept's subspace is contained in its parent's, and whether the parent's feature fires concurrently with the child's. In small transformers trained on synthetic data, tree-structured training data gives rise to nested subspaces, whereas data without hierarchical structure does not. Similarly, across all families of pretrained large vision, language, and vision-language models (VLMs) we tested - examining the image encoders of the latter - hierarchical nesting is present, aligns with the ground-truth semantic tree, and varies little with model size. At the same time, the readouts across models differ depending on the training objective. VLMs (e.g., CLIP) preserve the parent firing on the child at the output, class-supervised models (e.g., ViT) preserve a portion of it, and self-supervised models such as DINOv2 preserve less of it. Our results indicate that semantic hierarchies in the training data are naturally encoded in nested model subspaces rather than in single directions; however, how much of this hierarchy stays readable differs with the training objective.

---


### 87. [Confucius4-T3PO: simulTaneous Translation via pareTo Policy Optimization](https://arxiv.org/abs/2612.36232)

**<font color=#1a73e8>作者：</font>** Lixin Wu, Yunfei Liu, Qiao Cheng 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Simultaneous machine translation (SiMT) must balance translation quality against latency through irrevocable READ/WRITE decisions at every step. Adapting a large language model to this setting requires both suitable streaming supervision and effective optimization of conflicting objectives. We present Confucius4-T3PO, a text-to-text SiMT model trained through a two-stage pipeline. First, Sentence-wise Iterative Beam Search Segmentation (SIBS) constructs segment-aligned data using the target model itself as the translator. It combines latency-guided segmentation sampling with soft linguistic weights and iterative beam search scored by full-text translation quality, providing model-aligned supervision for streaming cold-start. Second, Frontier-Aware Trajectory-GRPO (FAT-GRPO) augments sampled rollouts with shared-prefix alternatives that explore earlier or later commitment. Its Satisficing Pareto Advantage (SPA) prioritizes quality-aware Pareto ranks and regulates within-rank latency preferences, rather than ordering all trajectories by a fixed-weight scalar reward. This encourages exploration of quality--latency trade-offs while discouraging low-quality, low-latency shortcuts. Built on Qwen2.5-14B-Instruct, our model achieves 86.95 COMET with a mean source-segment length of 4.50 words on ACL 60/60 English--Chinese; its low-latency setting achieves 85.65 COMET at 2.82 words. Evaluations on RealSI, newstest2021, and CoVoST 2 further characterize its quality--latency trade-offs, and training comparisons show greater frontier advancement than a scalar-reward GRPO baseline. We release the model at this https URL.

---


### 88. [Post-Training Loops Do Work in Hybrid LLMs](https://arxiv.org/abs/2612.36244)

**<font color=#1a73e8>作者：</font>** Binghui Xie, Yangkai Wei, Peiran Dong 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Looped Transformers spend more compute per token by reusing layers. Can a pretrained model learn to reason better by running its middle layers twice? We show that post- training alone is enough on 9B and 27B hybrid models. We train the shared middle layers, freeze the surrounding layers, and use a small gate to control what the first pass sends to the second. On math and science problems where both runs use exactly 1,024 thinking tokens, looping beats matched single-pass models by 4.8 percentage points on 9B and 4.7 on 27B. With a 65K generation budget, our 27B model scores 88.3% across math, science, and code, up from 86.0% for the pretrained model, with 50% fewer thinking tokens on average. On 9B, keeping separate recurrent states but sharing one attention cache preserves 91% of the second-pass gain at equal thinking length, with no retraining and no extra attention KV memory per token.

---


### 89. [Feeling Better Is Not Relating Better: Dynamic Working-Alliance Evaluation for Multi-Turn Emotional Support](https://arxiv.org/abs/2612.36246)

**<font color=#1a73e8>作者：</font>** Haobo Liang, Wencan Zhang, Changsheng Ma 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Emotional support enables systems to understand and respond appropriately to human emotions in applications such as psychological counseling and role-playing. However, existing evaluations of large language models (LLMs) remain confined to static dialogues or track only surface emotional valence, failing to capture how relationships evolve over long-term interactions. To address this limitation, we introduce a trajectory-based evaluation paradigm centered on the working alliance: emotional bond (B) and task collaboration (C). Specifically, we propose RelTrajEval to evaluate working-alliance formation, rupture, and repair across multi-turn dialogues. Based on this framework, we define five sets of trajectory metrics covering baseline level, velocity, centroid, recovery deficit, and survival recovery. We also develop an ODE-based early trajectory forecasting model that generalizes to unseen supporters. Evaluations across 11 models, 112 scenarios, and 1,232 multi-turn dialogues reveal systematic failures invisible to affect metrics and pronounced cross-client drift in valence scores. Overall, our results show that RelTrajEval characterizes long-term relational evolution and provides greater ranking stability than valence-based evaluation.

---


### 90. [RLPgR: Reinforcement Learning from Dependency-Aware Progress Rewards](https://arxiv.org/abs/2612.36261)

**<font color=#1a73e8>作者：</font>** Shaofan Liu, Tingyi Yang, Shihan Dou 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Group-relative policy optimization (GRPO) provides a stable recipe for outcome-based RL on language model reasoning, but its credit assignment is coarse: it broadcasts a single trajectory advantage to every token, regardless of how individual steps contribute to the outcome. We call this the uniform-broadcast failure mode and address it with RLPgR, a dependency-aware rescaling of the existing GRPO advantage. RLPgR parses each rollout into a Progress Dependency Graph (PDG), where each node groups a contiguous span of steps into a milestone-level unit with a locally validatable artifact, and directed edges connect a node to the artifacts it depends on. Using the PDG, RLPgR rescales the group-relative advantage by a small, bounded, sign-preserving factor at the node level. This preserves the outcome-governed rollout direction while each step's update better reflects its dependency role, avoiding the reward-hacking drift of densely shaped process rewards. To reduce PDG construction cost, we train an open Qwen3-8B progress annotator amortizing a one-time proprietary bootstrap. Across model families and sizes on five math reasoning benchmarks, RLPgR is competitive with strong outcome-RL and process-RL baselines. Three controlled studies (scaling-strength sensitivity, segment-level baselines, and PDG label perturbation) support the view that the gain comes from structured credit assignment rather than incidental tuning.

---


### 91. [Three Domains, One Direction: Reasoning-Calibration Steering Transfers Across Domains](https://arxiv.org/abs/2612.36266)

**<font color=#1a73e8>作者：</font>** Yung-Hsuan Yang, Wenyu Wang, Justin Tandon 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Activation steering modifies model behavior at inference time using directions extracted from internal representations. For reasoning calibration, vectors extracted from one domain can transfer to others, but the geometric basis of this transfer, its dependence on the model, and the benefits of pooling extraction data across domains remain insufficiently characterized. We study these questions using Steerable Reasoning Calibration (SEAL). We compare vectors extracted independently from mathematics, code, and logic with a vector extracted from pooled activations and a combined vector formed by averaging normalized domain directions. We evaluate all five vectors on MATH-500, APPS, and LogiQA2 using DeepSeek-R1-Distill-Qwen-1.5B and 7B. A single pooled vector supports calibration across all three domains. Relative to the unsteered baseline, pooled steering improves MATH-500 accuracy by 14.2 and 4.8 percentage points while reducing mean generated tokens by 34.2% and 20.0% on the two models, respectively. On the 1.5B model, we detect no accuracy difference between the pooled vector and the domain-specific vectors on any benchmark. Geometric analysis supports a shared component across domains: on the 1.5B model, the leading singular component accounts for 87.0% of the domain vectors' squared singular-value mass, and the pooled and combined vectors have a cosine similarity of 0.981. Similar alignment recurs at 7B. We treat the vectors as data, and the geometry of the set is consistent with how the vectors behave. A norm-matched random direction does not reproduce the effect. These findings support pooled extraction as an effective alternative to separate domain-specific calibration vectors across the evaluated reasoning domains in the two Qwen distillations. Code, vectors, and per-problem outcomes are available at this https URL.

---


### 92. [Models See More Than They Say: The Answer Bottleneck in Multimodal Language Models](https://arxiv.org/abs/2612.36278)

**<font color=#1a73e8>作者：</font>** Hong-Han Wang, Yuntao Wang, Jiawei Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal language models can encode useful visual information and still answer incorrectly. We investigate this gap through the Guided Answer Space (GAS), an explicit set of candidate answers specifying the alternatives the model must distinguish. By varying this space while keeping the image, question, and target answer fixed, and intervening on intermediate representations, we provide evidence for an Answer Bottleneck in determining correct answers from encoded visual evidence. Crucially, intermediate visual representations already provide substantial support for accurate open-ended answers: they help recover accuracy lost to image corruption and retain much of their contribution even when their states are held fixed in later layers. Across eleven models on TextVQA and GQA, two-choice selection depends on visual tokens through fewer layers than open-ended answering, with a median difference equivalent to 42% of model depth; expanding the GAS extends this dependence to later layers. Building on these findings, we develop a two-stage inference procedure that constructs a GAS from other models' answers and then selects the final answer from it, without ground-truth access during either stage. With only one answer from each of two other models, this procedure corrects a third of the target model's original open-ended errors and improves accuracy by 2.49 percentage points, whereas sampling more answers from the target model itself brings no gain. Our findings show that answer requirements shape the decoder's reliance on visual evidence and that models can recognize correct answers they fail to generate.

---


### 93. [ADIS-Law: Unified Scaling Laws for Annealing-Phase Domain Injection in Large Language Models](https://arxiv.org/abs/2612.36285)

**<font color=#1a73e8>作者：</font>** Lyuxin Xue, Hui Cai, Xiaoyun Feng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Continual pre-training (CPT) enables injecting domain-specific knowledge into large language models during the learning rate annealing phase. However, this compute-efficient paradigm forces practitioners to navigate a challenging optimization space: simultaneously choosing the injection fraction $\lambda$, the data mixture ratio $r$, and the re-warmup peak learning rate $\eta$. Because existing scaling laws have yet to comprehensively integrate and couple these interacting variables, they cannot reliably forecast the resulting trade-offs and final convergence outcomes across unseen injection configurations. To bridge this gap, we introduce the Annealing-phase Domain Injection Scaling Law (ADIS-Law), a parametric framework that explicitly models late-stage distribution shifts as physical perturbations applied to the base pre-training trajectory. ADIS-Law formalizes two opposing macroscopic behaviors: general-domain performance follows a linear forgetting-recovery process, whereas target-domain adaptation adheres to a power-law adaptation trend. Across data-budget and model-scale extrapolation, ADIS-Law predicts target-domain trajectories with an average Spearman correlation of $0.951$ and forecasts tail losses with relative error below $5\%$. We further show that ADIS-Law can predict optimal injection strategies at extrapolated scales: it ranks target-scale candidate policies with a mean Spearman correlation of $0.936$. By replacing blind grid search over $(\lambda, r, \eta)$ with a single fitted law, ADIS-Law offers a data-driven approach for strategy selection in annealing-phase domain injection.

---


### 94. [See the Deck, Remember What Works: Aesthetic Slide Generation through Experience Accumulation](https://arxiv.org/abs/2612.36288)

**<font color=#1a73e8>作者：</font>** Daixian Liu, Xinshuai Guo, Yongheng Zhang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM-based slide agents often produce visually monotonous presentations, with limited feedback on deck-level aesthetics or reuse of successful design decisions across tasks. We introduce TasteSlides, a slide generation framework that couples deck-level visual refinement with accumulated design experience. Starting from freely composed slides, TasteSlides diagnoses weaknesses in visual detail, palette coherence, and color variation, then proposes targeted revisions. It retains only revisions that improve targeted aesthetic signals while satisfying deck-wide visual, content, and rendering requirements. These verified revisions are distilled into TasteBank, a memory of contextual design guidance grounded in visual evidence. TasteBank consolidates evidence across tasks and retrieves relevant guidance for future presentations without updating model weights. On SlidesGen-Bench, across 189 tasks and four backbones, TasteSlides improves the aggregate aesthetics score by 13.18--16.03 points over the stronger of two evaluated open-source baselines while maintaining high content fidelity. In a human study, it achieves win rates for overall visual appeal of 94.3\% against AutoPresent and 85.7% against DeepPresenter.

---


### 95. [When Does the Harness Matter for LLM-Driven Discovery?](https://arxiv.org/abs/2612.36303)

**<font color=#1a73e8>作者：</font>** Furong Jia, Xinheng Ding, Chengrui Qu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM-driven discovery pairs a language model with a search harness that iteratively generates, executes, and evaluates candidate solutions. New harnesses are usually evaluated on different tasks, models, and budgets, making direct comparisons difficult. We compare eleven harnesses across five tasks in mathematical construction, GPU kernel optimization, and language-model training. The harnesses span search strategies, including independent sampling, greedy refinement, tree search, evolutionary search, and agent-directed search. We benchmark all harnesses with two model backbones and shared evaluators, comparing their performance under two budget dimensions: API cost and the number of evaluated candidates. Search harnesses outperform independent sampling in most settings, and choosing a harness often matters more than upgrading the model. However, the best-performing harness is a function of both the model and the budget dimension, which are underexplored factors in existing harness comparisons. At equal API cost, some harnesses propose nearly 20 times as many candidates as others, so switching the budget unit alters the top-ranked harness in half of the task-model combinations. Switching the model reverses the order of 41% of harness pairs and determines whether greedy refinement benefits from having a coding agent, rather than a fixed pipeline, run the loop. Moreover, harnesses with similar scores often reach them with different programs, and repeated runs of one harness follow different search paths. These results call for harness comparisons that span multiple models and budget dimensions and that examine the discovered programs.

---


### 96. [Feedback Is Not a Free Lunch: The Exploration Cost of Auxiliary Information in Agentic Algorithm Discovery](https://arxiv.org/abs/2612.36306)

**<font color=#1a73e8>作者：</font>** Shuhan Zhang, Yiyang Lu, Lu Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents discover algorithms by writing programs, testing them, and revising them based on the results. A test gives a score and can also report truthful details about a program's behavior. We call these extra details auxiliary feedback. They may suggest useful changes, but we find that even truthful feedback is not a free lunch. In a matched study of 15 algorithmic and engineering tasks, adding auxiliary feedback improves the best-found score on some tasks but lowers it on others. To understand these results, we examine the programs agents try in a data-center control task. For each of five models, the best run with sustained auxiliary feedback earns a lower score and tries fewer new ways of using information to choose control actions than the best run without the extra feedback. This pattern suggests an exploration cost of feedback: diagnostics may help an agent refine a promising idea while repeated reliance on them limits exploration of alternatives. A controlled auxiliary-guided Bayesian optimization setting illustrates how such a trade-off can arise. In this setting, the same truthful signal improves search under moderate guidance but can lead search to miss a better region under strong guidance; removing that guidance allows exploration to resume. Fixed-history agentic continuations further suggest that removing auxiliary diagnostics can improve subsequent discovery relative to retaining them. Together, these results suggest that feedback should help agents improve promising ideas while leaving room to explore alternatives.

---


### 97. [Use, but Verify: The Promise and Limits of AI in Psychological Research](https://arxiv.org/abs/2612.36309)

**<font color=#1a73e8>作者：</font>** Fernando Marmolejo-Ramos, Sergio Rojas-Galeano, Julian Tejada  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are entering every stage of psychological research, but the evidence for what they do reliably is uneven. This narrative review examines four uses: sharpening construct definitions and supporting evidence synthesis; assisting data modelling, including work with sensitive data; reviewing one's own work and that of peers; and conducting research with varying degrees of autonomy. Independent evaluations show that LLM-based literature search agents extract data at close to human accuracy (81.4% against 86.7% in one psychological review) but retrieve with low sensitivity (25.5% to 69.2% against 92.3% to 98.0% for conventional searching). Embedding-based methods that detect construct overlap and predict item correlations from text are the best-validated contribution to scale development. Conversational "vibe modelling" supports exploratory, Socratic model-building but carries a risk of unreported analytic flexibility. For sensitive data, asking an LLM to write simulation code from metadata is more defensible than asking it to emit synthetic rows or uploading data to cloud synthesisers. LLM review comments overlap with human reviewers' about as often as two humans overlap, yet most publishers and funders still prohibit uploading confidential manuscripts. Autonomous "AI Scientist" systems have produced one manuscript that cleared peer review at a conference workshop, but they often fail under independent evaluation and score near the floor in a recent multi-system benchmark. The evidence supports a human-directed model in which the researcher sets the structure, the AI drafts checkable components and the researcher verifies them. This model fits Monte Carlo simulation studies particularly well because the truth is known. A ten-point checklist is provided.

---


### 98. [Leveraging Dialogues for Contribution Attribution in Human-AI Co-Writing](https://arxiv.org/abs/2612.36315)

**<font color=#1a73e8>作者：</font>** Minju Park, Cristina Conati, Dongwook Yoon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Chat-based large language model (LLM) assistants have transformed AI-assisted writing into a multi-turn human-AI co-writing process. With this shift, understanding how much each party contributed becomes important, especially in contexts where writers need to reflect on or account for their AI use. However, attributing these contributions is difficult because ideas and wording can be introduced, revised, and combined repeatedly across human and AI turns, making their origins hard to recover from the final artifact alone. The dialogue underlying co-writing records how words and ideas emerge and evolve, making it a rich but underexplored source of evidence for attribution. We therefore present two approaches that leverage this dialogue to attribute form and content contributions between human and AI: LLM-based attribution, which directly estimates contributions from the dialogue, and DART (Dialogue-based Attribution through Recursive Tracing), an algorithmic approach that recursively traces contributions across turns. To enable evaluation of these approaches, we construct an expert-annotated dataset from 71 publicly available human-AI co-writing sessions, comprising 6,316 sentences with human and AI contribution labels. Our evaluation shows that both LLM-based attribution and DART generally outperform methods that consider only the final artifact, demonstrating the value of dialogue as context for contribution attribution. Together, our work establishes dialogue-based contribution attribution as an emerging task with an expert-annotated dataset for its evaluation and presents two complementary methods for addressing it.

---


### 99. [AquaPIC: Boosting On-device LLM Quantization via Prefetching Input-wise Compensation](https://arxiv.org/abs/2612.36316)

**<font color=#1a73e8>作者：</font>** Sangwoo Kwon, Seojune Lee, Juyoung Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Post-training quantization (PTQ) enables efficient local LLM inference, but aggressive quantization can substantially degrade accuracy. Recovering this lost accuracy typically requires additional correction data, but the gains are constrained by limited device memory budget. Prefetching correction data from second-tier memory can overcome this capacity limit, yet limited transfer bandwidth constrains their size, making compact low-rank compensation particularly suitable for this setting. We introduce input-partition-wise compensation (IPC), which exploits additional second-tier capacity by storing specialized low-rank compensators for different input regions without increasing the amount of data fetched per input. Building on IPC, AquaPIC combines output-error-aligned clustering, shared block-level partitions, and a lightweight residual-based partition estimator to select and prefetch compensators while the preceding block executes. Across two LLMs and two quantization methods, AquaPIC improves zero-shot accuracy under 2-bit quantization by 6.8 percentage points on average over the strongest same-rank baselines, while incurring only 2.26% average latency overhead across discrete GPU and unified memory setups.

---


### 100. [SOPD-UIR: Generative Unified Image Restoration via Sub-trajectory On-Policy Distillation](https://arxiv.org/abs/2612.36321)

**<font color=#1a73e8>作者：</font>** Qiaosi Yi, Zhengqiang Zhang, Shuaizheng Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative unified image restoration (UIR) methods usually employ pre-trained text-to-image priors to address different restoration tasks, which, however, often introduce additional architectural overhead. In this paper, we propose a novel on-policy distillation (OPD) post-training framework that employs task-specific teachers to guide a unified model along its own generation trajectories, improving restoration performance without modifying the model architecture. We argue that effective OPD in UIR depends not only on how to supervise the student's generation trajectory but also on the teachers' supervision objectives. To this end, we train independent teacher models for individual restoration tasks and adopt velocity-space alignment for effective trajectory supervision. Furthermore, to alleviate the computational overhead of full-trajectory OPD, we introduce Sub-trajectory OPD (SOPD), which randomly selects a local trajectory window for gradient propagation at each iteration, enabling efficient optimization across different trajectory segments while preserving complete on-policy rollouts. We further distill our proposed method, namely SOPD-UIR, into a single-step model, extending its performance gains to single-step restoration. Extensive experiments demonstrate that SOPD-UIR consistently improves restoration performance over previous state-of-the-arts across diverse tasks. The code can be found at this https URL.

---


> [!TIP]
> 当前位于：**51-100**（第 2/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-261](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
