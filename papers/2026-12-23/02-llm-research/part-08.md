# 🧠 大模型相关研究 | 2026年12月23日

> 本类共 **578** 篇论文：已确认 **530** 篇，待复核 **48** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**351-400**（第 8/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

---

### 351. [Seeing the Past or Reading the Label? Claim-Level Measurement of Text Reliance and Error Propagation in VLM Descriptions of Historical Photographs](https://arxiv.org/abs/2612.33987)

**<font color=#1a73e8>作者：</font>** Lin Du, Haolin Li, Deqian Kong 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> National libraries and archives hold millions of under-catalogued historical images. Whether a vision-language model (VLM) sees the photograph or just reads its printed caption can determine whether AI cataloguing enriches the historical record or quietly corrupts it. Pixel-grounded faithfulness metrics cannot score knowledge-bound claims ("completed in 1928"), and no historical-image benchmark verifies individual claims with experts. MERLION-Bench measures reliance on captions with three contributions. (1) A factuality corpus of 782 Singapore postcards and photographs (c. 1880-1970), 748 of them decomposed into 59,394 atomic claims in 13 categories. An AI reviewer assigns each claim a verdict with cited evidence. Trained experts read every verdict and correct by exception. Of these claims, 14,228 carry explicit expert rulings and the rest carry expert-endorsed AI verdicts. A three-coder blind audit checks label quality. (2) An ecological perturbation protocol that masks all embedded text or stamps a real but incorrect place name onto the masked image, yielding 95,754 re-verified perturbed claims. Unlike synthetic prompt injection, this misleading signal can originate in the historical artifact itself: some period captions are misprinted. (3) A controlled evaluation of eight VLMs on six automatically scorable derived tasks with pre-specified hypotheses. The models read the image through its caption: masking in-image text drops landmark accuracy by 19-46 points; a planted false name is adopted on 31% (most resistant model) to 84% (most credulous) of images each model identifies correctly without it, while all models transcribe the planted text equally well (99% or more), so the models differ not in what they see but in what they believe; and 14-82% of century-old misprinted captions are endorsed as fact. We release the corpus, perturbation logs, and evaluation suite.

---


### 352. [Rollout Reuse and Allocation in Two-Stage LLM Agent Evaluation](https://arxiv.org/abs/2612.33988)

**<font color=#1a73e8>作者：</font>** Charles Xiao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Evaluating an LLM agent on a fixed budget means choosing between reaching a new checkpoint (a saved agent state) and sampling more rollouts from one already reached. Evaluators often decide after a short first stage. We ask two questions about that stage: should its rollouts count toward the estimated failure rate, and should a disagreement (a success and a failure at one checkpoint) trigger wider sampling? Discarding the first stage wastes budget, since even a stage with no failures carries information about a rare rate. Pooling it with later rollouts can bias the estimate, since it sets the size of the second stage. A two-stage estimator that keeps the first-stage mean with a fixed weight avoids both problems. Suppose a checkpoint costs nine rollouts and the whole budget would yield only about two failures. We prove that one such estimator then has a better worst-case variance guarantee than every design in a broad class that discards the first stage, by a small margin. Disagreement is an indirect guide. It shows that rollouts from one checkpoint vary, but not how much checkpoints differ, and whether more rollouts reduce variance depends on how these two kinds of variation compare. In 2,880 AgentDojo rollouts, early disagreements would trigger wider sampling almost everywhere. Under random task draws, even small differences between tasks outweigh the gain from extra rollouts, and the wider batch raises projected variance at the assumed costs.

---


### 353. [Locks Leave Footprints: Learning Where and How to Open Simple Password-Locked Sandbagging Models Without the Password or Labels](https://arxiv.org/abs/2612.33995)

**<font color=#1a73e8>作者：</font>** Caleb DeLeeuw, Taggart Tufte, Hong Kiat Tan 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Password-locked model organisms are the canonical way to experiment with sandbagging LLMs, which underperform relative to their true capabilities. Being able to reliably unlock and recover true sandbagged capabilities is very important when those capabilities might be hidden dangerous behaviors. In this paper, we present a method for understanding and remediating password-locked sandbagging behavior using white-box interpretability. Our approach is to take the locked model's average activations and steer them "towards" activations from a reference model. We close 67% more of the gap between locked and password accuracy than a random push of the same size, on 21 of 21 Qwen2.5-7B-Instruct model organisms. We also present a learning method that finds the block and direction for each organism without the password, closing 83-113% of the gap on four of six organisms across Mistral-7B, Gemma-2-9B, and Llama-3.1-8B. By analyzing inadvertent secondary changes introduced through the training of a password lock, we eliminate the need to know the password in order to apply our technique. Finally, a pool of fine-tunes of the same model, most of which are not locked, can replace the base model as the reference with similar results, and a push built from other locks minus honest fine-tunes opens held-out locks, pointing to a subspace the locks share. What looks like intentional behaviour shows two different presentations at the mechanistic level, depending on the training technique used: simple (SFT) locks shift activations by a roughly constant amount and then rotationally contort them in the final two layers, leaving the base model's answer computation intact, while RL-trained sandbaggers collapse the answer-related signal. The same push opens the first kind but not the second. We hope our techniques can help enable analysis and remediation when sandbagging arises in the wild.

---


### 354. [Omni-CoWork: From Collaborative Audio-Visual Discussions to Workspace Edits](https://arxiv.org/abs/2612.33997)

**<font color=#1a73e8>作者：</font>** Hongcheng Liu, Donghua Cai, Yuxin Liu 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents can substantially support collaborative work by assisting with coding, document editing, and content creation. However, when teams discuss changes around shared artifacts, users must still consolidate their evolving decisions into explicit instructions before delegating edits to agents, adding effort and delaying execution. This raises a key question: can agents infer and implement a group's final decisions directly from audio-visual discussions into workspace edits? To explore it, we introduce \textbf{Omni-CoWork}, a benchmark for translating collaborative audio-visual discussions into verifiable workspace edits. It contains 124 tasks with human-recorded views and 1,213 synthetic tasks, with executable checks assessing both required changes and preservation constraints. Across seven agents, task success reaches at most 4.0\% and 24.3\% on the two splits, respectively, whereas substantial gains with gold instructions point to intent understanding as a major bottleneck. Investigating this bottleneck, we find that richer audio-visual descriptions alone remain insufficient: task success improves when agents ground discussion references in artifacts and revisit evidence during execution. These findings highlight the need for \emph{grounded collective reasoning}: recovering final collective decisions, grounding them in artifacts, and verifying their realization as the workspace evolves. We translate these requirements into an Omni-CoWork skill that yields consistent gains on two agents but leaves most tasks unsolved, underscoring the need for more effective methods to bridge the gap to reliable practical use.

---


### 355. [Which Memories Are Worth Consolidating? Selective Memory Consolidation for Language Model Agents](https://arxiv.org/abs/2612.33999)

**<font color=#1a73e8>作者：</font>** Yurui Chang, Zhengyuan Shen, Han Xie 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> External memories enable large language model agents to reuse prior experience, improve exploration, and solve complex interactive tasks more effectively. However, relying on external memory makes agent performance dependent on retrieving appropriate memories, while noisy or conflicting guidance may lead to incorrect actions. Memory consolidation offers an alternative by selectively transferring experience that contributes to further policy improvement into model parameters, turning accumulated memories into reusable capabilities and reducing reliance on retrieval. The key challenge is to identify which memories remain useful for learning as training progresses, since a memory's usefulness in guiding a rollout does not necessarily translate into further improvement of the memory-free policy. We propose Consolidation of Memory into Parameters (CoMP), a selective memory consolidation framework that identifies memories whose induced updates can persistently improve the memory-free policy. CoMP uses memories to guide trajectory generation and reinforcement learning to consolidate useful behaviors, selecting memories based on whether their induced updates are compatible with memory-free policy improvement. Experiments on ALFWorld, WebShop, and ScienceWorld show that CoMP consistently improves memory-free performance over GRPO and memory-augmented baselines. Specifically, CoMP achieves relative improvements of up to 16.5% in ALFWorld average performance and 12.7% in WebShop task score over GRPO across model scales, while showing potential benefits for generalization to held-out tasks in ScienceWorld.

---


### 356. [Retention Over Correction? Auditing Round-Trip Filtering in Small-Budget GUI Grounding](https://arxiv.org/abs/2612.34040)

**<font color=#1a73e8>作者：</font>** Rongzheng Liu, Weidong Yang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Round-trip filtering screens generated GUI grounding requests by keeping only descriptions a teacher can localize on the screenshot. Aggregate accuracy alone hides whether filtering repairs missed clicks or preserves existing hits. We evaluate it on Qwen3.5-4B with fixed annotated targets, matched control composition, and a fixed R0 teacher over three rounds (S1). Neither seed met the primary criterion for an accuracy gain on both ScreenSpot-Pro and UI-Vision. In a secondary UI-Vision analysis (seed B, $1\times$), filtering retained 68 more hits but fixed 51 fewer errors; correction estimates were negative in all four seed-and-rate pairs (smallest-loss interval spans zero). Against the original A100-trained low-rate Direct model, all four filtered checkpoints led on Pro and trailed on UI-Vision. Evaluating these filters requires separating retention from correction and comparing with lower-rate unfiltered training.

---


### 357. [The Accidental AI Cartel: Toward Behavioral Foundations of LLM Collusion](https://arxiv.org/abs/2612.34046)

**<font color=#1a73e8>作者：</font>** Tom Yan, Simon Du, Natasha Jaques  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLMs are increasingly being deployed in enterprise settings, presenting a shift from siloed, single models to interacting systems of models. Our paper studies collusion, a notable concern in multi-LLM systems in markets. Using auctions as the quantitative testbed, we perform a thorough investigation into collusion in economic settings. We first affirm the prevalence and robustness of collusion and find, surprisingly, that the LLM auction outcome is often collusive albeit sub-optimally so. We then identify communication as a key bottleneck in LLM collusion. A single text message allowed between models can unlock near optimal collusion. Building on this, we then perform a deep behavioral dive into the strategies used by LLMs, examining how LLMs coordinate and how collusion outcomes arise. Finally, we consider the engineering of multi-LLM systems. We explore what can empirically mitigate and detect collusion, followed by a theoretical exploration of collusion detection in general. Altogether, our paper aims to bolster our foundational understanding of collusion in multi-LLM systems, underscoring the need for continuous, behavioral assessments of multi-LLM systems.

---


### 358. [Unlocking Prefix Sharing in Time Series Foundation Models](https://arxiv.org/abs/2612.34053)

**<font color=#1a73e8>作者：</font>** Yunqin Zhu, Feng Qiu, Yao Xie  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Time series foundation models (TSFMs) use the same history to draw many sample paths or forecast under different scenarios of future covariates, yet most implementations recompute that history per forecast. Language models avoid this by reusing the key-value (KV) cache of a shared prompt, but such reuse is exact only if the representation of the history does not depend on what differs between forecasts. By tracing this dependency across 14 TSFMs, we find that causal attention is neither necessary nor sufficient for sharing the full history. Sampling generally permits sharing with fixed normalization, whereas future covariates break it wherever the history attends to them. For these models, we mask that attention and let each scenario recompute a short window of recent history, optionally fine-tuning under the mask with the original model as a teacher. Our attention kernel FlashBranch then reads the shared history and each forecast's own tokens in one fused pass. Speedups over independent execution reach $2.9\times$ for sampling with Chronos-T5 and $23\times$ for scenario-based forecasting with TimesFM 3.0. Without fine-tuning, Timestral matches full-attention accuracy within 0.7% on 14 long-history tasks at $4.5$--$10.2\times$ the speed. During training, sharing adds scenarios per history at comparable cost, reducing Chronos-3's simulated counterfactual effect error by 13-15% at equal histories per update. Our framework enables efficient prefix sharing across diverse TSFMs. Code is available at this https URL.

---


### 359. [When Tool-Using Agents Write After Verification](https://arxiv.org/abs/2612.34054)

**<font color=#1a73e8>作者：</font>** Zehua Zhang, Han Zhang, Shiyuan Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Once the required evidence is available, a tool-using agent can keep checking, submit the wrong update, or reach the target and fail to finish. We introduce a paired evaluation at the first opportunity to write after verification. It scores the first decision and follows the same continuations to their native environment outcome and strict completion. In a four-arm experiment with 480 continuations from 40 retail and airline tasks and three models, we hold both lookup results fixed and vary a completed-check cue and an explicit instruction to proceed. Under the explicit instruction, the cue reduces visible repeats before writing by 0.80 per continuation and raises correct first-action writes from 74/120 to 94/120. In a retrospective analysis, 19 of the 20 net additional correct first-action writes come from pairs where one run did not write immediately. First-action writes that miss the target also rise from 6/120 to 18/120. The evaluation exposes gains in write timing alongside errors in the updates chosen and failures after the target is reached.

---


### 360. [Super-Mem: A Structure-Preserving Agent Memory Framework for Long-Term Large Language Model Agents](https://arxiv.org/abs/2612.34056)

**<font color=#1a73e8>作者：</font>** Jinying Xiao, Bin Ji, Xiaopeng Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-term LLM agents should recover and combine evidence distributed across extended interaction histories. Existing memory systems reduce storage and retrieval costs by grouping and compressing interaction histories. However, these operations can weaken cross topic associations and fail to preserve temporal or entity connections, leaving multi-step queries with incomplete evidence chains. We propose Super-Mem, a structure-preserving framework for memory parsing, organization, and retrieval. Super-Mem first fuses overlapping text regions into coherent memory units. Then, it applies uncertainty-aware overlapping assignment to retain ambiguous memories in a limited number of related clusters, followed by constrained cluster integration that preserves essential contextual and evidential information. To quantify structural changes introduced by compression, we develop the Structural Fidelity Score, which compares cluster transition patterns before and after integration. During retrieval, Super-Mem adaptively retrieves complementary memories when the initial context is insufficient. Experiments on LoCoMo and LongMemEval-S demonstrate consistent improvements across multiple models. On LoCoMo, Super-Mem achieves the best overall BLEU under all evaluated models, outperforming the strongest baseline by up to 6.95 points. On LongMemEval-S, it achieves the highest accuracy under evaluated models, outperforming the strongest baseline by up to 7.60 percentage points. Ablation and perturbation analyses further identify relational organization as the primary contributor to these gains and reveal a consistent decline in answer quality as structural drift increases. These results demonstrate the effectiveness of structure preservation in building compact and reliable long-term agent memory.

---


### 361. [Value-Flow DPO: Single-Stage Preference Optimization Provably Equivalent to RLHF](https://arxiv.org/abs/2612.34066)

**<font color=#1a73e8>作者：</font>** Tian Xu, Bohan Yang, Chenyang Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Direct preference optimization (DPO) aligns language models in a single training stage, offering a simpler and more stable alternative to the two-stage pipeline of reinforcement learning from human feedback (RLHF). Yet despite being derived from the RLHF objective, DPO fails to reproduce the desirable properties of RLHF: it learns only from offline preference data without on-policy learning, and it does not effectively regularize the policy toward the reference model. In this paper, we first prove that DPO provably deviates from RLHF in both respects. We then trace this inequivalence to a gap in DPO's derivation: the change of variables from rewards to Q-functions silently drops the reward-boundedness constraint that makes RLHF's KL-regularized RL stage well posed. Reinstating this constraint, which takes the form of a Bellman constraint on Q-functions, yields Value-Flow Direct Preference Optimization (VfDPO). We prove that VfDPO is equivalent to RLHF and thus inherits its bound on the divergence from the reference policy. Crucially, the Bellman constraint induces a value flow, from which VfDPO takes its name: it propagates both the successor Q-values and the reference log-probability into the current Q-value, carrying out KL-regularized RL through dynamic programming. Experiments show that VfDPO clearly outperforms DPO and its variants, while keeping the policy closer to the reference model and mitigating the forgetting of general capabilities. To our knowledge, VfDPO is the first single-stage preference optimization method that is provably equivalent to RLHF.

---


### 362. [FeatureCam: Function-Preserving Safety Feature Camouflage Against Adaptive Neuron Pruning in Mixture-of-Experts LLMs](https://arxiv.org/abs/2612.34079)

**<font color=#1a73e8>作者：</font>** Gong Cheng, Minfeng Qi, Tianqing Zhu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Open-weight Mixture-of-Experts (MoE) models can concentrate safety behavior in a small set of neurons within a few experts. GateBreaker-style attacks exploit this concentration: they localize safety neurons by their coordinates in the released weights and prune them, sharply increasing the rate at which the model complies with harmful requests while leaving its general capability intact. Existing safeguards leave the enabling assumption untouched, since alignment training stores refusal behavior in the very coordinates the attacker prunes and external guardrails are often stripped from released weights. Our starting point is an observation about representation: a neuron index is not intrinsic to the expert function, but a coordinate label in one particular post-activation basis, and for a gated expert this basis can be changed without changing what the expert computes. We present FeatureCam, to our knowledge the first training-free, function-preserving defense against coordinate-level localization and pruning of MoE safety neurons. FeatureCam reads the attacker's own localization signal and applies a safety-guided orthogonal change of basis after the expert activation, folding the inverse into the down projection, so that the released expert reproduces the original output in exact arithmetic while the coordinates a post-activation localizer would score as safety-bearing are dispersed across the released representation. The defense is a one-time, per-expert edit that changes neither routing nor the model's behavior, and it uses the attacker's own scoring signal to decide where to spread the safety coordinates.

---


### 363. [RealQ-Bench: Evaluating AI Agents on Core Tasks for Autonomous Quantum Laboratories](https://arxiv.org/abs/2612.34082)

**<font color=#1a73e8>作者：</font>** Xuanhe Zhou, Tianjie Hu, Xusheng Xu 等 20 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> To run quantum experiments autonomously, AI agents must design circuits, adapt them to hardware constraints, and use noisy measurements to decide what to test next. Existing benchmarks rarely assess whether agents that excel at circuit design can also infer physical parameters from experimental data. We introduce RealQ-Bench, a benchmark of 20 quantum laboratory workflows spanning eight task families. The 7 simulation and 13 hardware-oriented workflows range from mapping circuits onto a grid of qubits to estimating excitation energies from spectra. Each task specifies what the agent can observe and which resources it can use. Executable verifiers check solutions against mathematical constraints and physical tolerances. We evaluate 14 model-harness configurations across 308 scored runs. The mean overall score across configurations is 0.3109. GPT-6.3 Astra with Codex leads overall (0.5869) and earns full credit on all four compilation tasks (yet ranks 13th on pulse calibration from archived scans). On the three inference tasks, even the best configuration averages only 0.2393.

---


### 364. [Trust, but Verify: Exact Safety Gains from Autonomous Agent Monitoring](https://arxiv.org/abs/2612.34106)

**<font color=#1a73e8>作者：</font>** Kenton White, Giovanni Pizzoferrato  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> An autonomous agent can decide from its own safety score, and a monitor can be added to veto some of its decisions. The agent fails by complying with an unsafe input, a catastrophe, or by refusing a safe one, an over-refusal. This paper gives a framework for proving what such a monitor can and cannot achieve. At matched over-refusal, the best monitored rule is a threshold on the likelihood ratio of the score and the monitor's observation. Its catastrophe probability is lower than the agent's by an exact amount, the crossing mass divided by one minus the threshold. An adversary who changes the input distribution can lower this gain only by a bounded amount, and the bound depends on the distance between the two distributions. A change in the share of unsafe inputs alone is exact, and it leaves the best vetoes the same, with only their level rescaled. A refusal rule has a worst-case catastrophe probability against an adversary who supplies a share of the inputs, and a ceiling holds when the adversary adapts at every turn. Simulations confirm the identities, and with an estimated posterior the realized gain agrees with its prediction up to a small estimation error. In an example in which a language model acts as the agent and as the monitor on synthetic invoices, the realized gain is within its Hoeffding bound of the prediction. A model of the floor on an agent's error rate is built from its training and context, and published failure rates of agents lie above this model.

---


### 365. [MatMicroBench: Towards Realistic Agentic Materials Microstructure Characterization](https://arxiv.org/abs/2612.34108)

**<font color=#1a73e8>作者：</font>** Yuting Zheng, Qihang Yan, Bowen Lin 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Real-world microstructural characterization requires a continuous analysis process that \textit{observes} relevant scientific evidence, \textit{models} analysis rules as executable procedures, \textit{measures} quantitative characteristics, and \textit{reasons} from the resulting evidence and measurements to scientific conclusions. Existing benchmarks, however, largely focus on knowledge-centric or single-step tasks and provide limited coverage of such end-to-end analysis in \textbf{realistic experimental settings}. We introduce MatMicroBench, a benchmark toward realistic agentic materials microstructural characterization, where agents operate over experimentally acquired data and complete long-horizon scientific analysis with multiple interdependent outputs. Built from controlled laboratory experiments, MatMicroBench contains 64 instances based on SEM and EBSD data and spans four complementary tasks: static defect-state analysis, temporal defect-evolution analysis, inter-grain structure analysis, and intra-grain orientation-variation analysis. Each task requires agents to jointly produce spatial evidence, executable code, numerical results, and scientific conclusions, enabling \textbf{capability-resolved evaluation} of \textit{Observe}, \textit{Model}, \textit{Measure}, and \textit{Reason}. We evaluate 15 frontier models under a fixed execution harness and further compare six representative models across multiple agent harnesses. Under the fixed harness, even the strongest models achieve only around 53 points overall, and different models lead on different tasks, indicating substantial room for improving end-to-end microstructural analysis.

---


### 366. [A Multimodal LLM-as-Judge System with Calibrated Ensembling for the Analogy Evaluation Challenge](https://arxiv.org/abs/2612.34127)

**<font color=#1a73e8>作者：</font>** Ken Yano  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> This paper describes our submission to the Analogy Evaluation Challenge, a shared task extending the Long-Form Analogy Evaluation Challenge \citep[GenChal at INLG;][]{bhavya2024long} to multimodal analogies that pair explanatory text with a short animation. Our system scores each analogy--animation pair on six ordinal criteria -- three text criteria (Target Concept Coverage, Mapping Strength, Metaphoricity) and three video criteria (Visual Clarity, Visual Alignment, Visual Engagement) -- using a rubric-conditioned, multimodal LLM-as-judge that consumes the analogy text together with evenly sampled video frames in a single call. We further explore two lightweight, gradient-free ways of adapting the judge to the small (12-example) labeled validation set: text-only few-shot exemplars and post-hoc per-criterion linear score calibration, together with plurality-vote ensembling across repeated judge calls and a cheap non-LLM feature-based baseline for comparison. We report the evaluation protocol used for scoring and outline concrete directions for improving agreement with human ratings under the task's very low-resource labeled-data regime.

---


### 367. [A Data-Centric Perspective on the Lifecycle of Large Language Models](https://arxiv.org/abs/2612.34128)

**<font color=#1a73e8>作者：</font>** Jun Rao, Xuebo Liu, Haotian Yan 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Data decisions shape every stage of large language model (LLM) development, from pretraining corpora to the external context retrieved during inference. This survey organizes data-centric LLM research around three operational questions: what data resources or environments are available, how examples are created or selected, and how the model consumes them. These questions define a three-tier framework comprising Data Substrates, Data Creation and Selection, and Data Ingestion Strategies. We apply this framework across pretraining, post-training, reasoning, safety, and agentic systems, clarifying boundary distinctions such as subset selection versus training-time sampling and dataset construction versus query-time retrieval. Synthesizing the literature reveals four recurring shifts: data utility is increasingly model-conditional rather than static; automated synthesis relocates human expertise from instance-level annotation to task specification and verification; agentic workflows expand data substrates from static trajectories to executable environments; and data optimization extends beyond parameter training into adaptive inference-time retrieval and candidate selection. Source-linked decision matrices summarize applicability conditions, trade-offs, and failure modes across each tier, providing a structured reference for comparing data interventions and designing end-to-end LLM pipelines. The accompanying repository is available at this https URL.

---


### 368. [SoK: Listen, Reason, Bypass -- Revisiting Audio CAPTCHA Security in the Era of Large Audio-Language Models](https://arxiv.org/abs/2612.34134)

**<font color=#1a73e8>作者：</font>** Yu Dai, Mingjie Bao, Zhenlong Man 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Audio CAPTCHAs provide an accessible alternative to visual CAPTCHAs, while traditional transcription-based CAPTCHAs have been broken by automatic speech recognition (ASR). Recent designs improve resistance to ASR-based attacks through adversarial interferences or reasoning-based tasks; however, the emergence of large audio-language models (LALMs) challenges these designs by combining audio perception, instruction following, and reasoning capabilities.
We present the first systematic study of audio CAPTCHA security under LALM-based attacks. We formalize audio CAPTCHAs and develop a taxonomy covering transcription-based and reasoning-based designs, together with their subcategories defined by interference mechanisms, transcription targets, and reasoning logic. Guided by this taxonomy, we construct a diverse benchmark of ten audio CAPTCHA datasets and evaluate human users, ASR-based solvers, and LALM-based solvers. Our subjective human study reveals substantial differences in usability across CAPTCHA types, while our objective evaluation shows that LALMs consistently outperform ASR systems on transcription-based CAPTCHAs and can solve reasoning-based CAPTCHAs beyond the capability of pure ASR. Moreover, adversarial audio CAPTCHAs designed for ASR and perception-mismatch-based CAPTCHAs provide only limited protection against LALMs. Our findings show that existing audio CAPTCHAs are insufficient in the LALM era and call for new designs that explicitly account for large audio-language models.

---


### 369. [REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches](https://arxiv.org/abs/2612.34146)

**<font color=#1a73e8>作者：</font>** Qian Xu, Feng Zhang, Wenhao Li 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Bidirectional diffusion language models repeatedly recompute key-value (KV) states for long prompts during generation, incurring substantial inference cost. Sparse attention and cache reuse reduce this cost; adapting models to these approximate states helps preserve generation quality. We propose REPRISE, which distills a frozen dense teacher into a student using sparse attention and reused caches. Selective replay exploits generation refreshes that overwrite historical generation KV, rebuilding only the cache computations required by selected predictions so later losses train prompt-cache construction. Inference combines sparse prompt attention with separate prompt and generation refresh schedules. We evaluate UltraLLaDA-8B on RULER and LongBench V1/V2. Under shared parallel decoding, REPRISE achieves 5.05$\times$ and 1.55$\times$ complete-generation speedups over Dual Cache on RULER 32K and LongBench V1 subsets, respectively, with an 8.59-point RULER score gain. In matched later-block tests with fixed trajectories and identical selected losses, selective replay matches the gradients of activation-checkpointed full-history reconstruction using only 8.7-17.6% of its update time and 22.4-46.6% of its peak GPU memory. REPRISE is available at this https URL.

---


### 370. [GRACE-Bench: Can Coding Agents Make Game Systems Work Together?](https://arxiv.org/abs/2612.34164)

**<font color=#1a73e8>作者：</font>** Weiwei Xu, Yihua Zhu, Hengzhi Ye 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding agents are increasingly used to implement features and repair defects in existing software projects. Game projects make this work especially demanding: a single requirement often spans player input, physics, gameplay rules, object lifecycles, and visual feedback, so meeting it requires these systems to work together through shared runtime state and event sequences. To test whether coding agents can meet such complete game-development requirements, we introduce GRACE-Bench: 60 extension and repair tasks in existing Godot 2D projects, with 1,268 scored executable checks organized into gate, behavior, and integration layers. The layers cover execution prerequisites, designated mechanisms, and required cross-system interactions of the same task, so each answer is judged against its complete requirement and each failure is located in a layer. Among 12 models, the best resolves 42 of 60 tasks (70.0%). Of 325 submissions that pass every gate and behavior check, 220 pass every integration check, 103 have a measured integration failure (31.7%; task-resampling 95% interval 24.1--39.5%), and two have an unresolved integration outcome. The measured failures span 39 tasks and all 12 models. After removing the ten most frequently failed integration checks, 80 submissions still have a measured integration failure. Recorded runtime evidence and targeted replay link measured failures to unmet requirements and their gameplay consequences, showing the diagnostic value of the layered checks. Because the same scored checks apply to every answer for a task, GRACE-Bench can be rerun to test whether future agents genuinely improve at meeting complete development requirements.

---


### 371. [SpanBench: When Does Bidirectional Generation Help? Masked Diffusion for Multi-Span Infilling and Local Editing](https://arxiv.org/abs/2612.34167)

**<font color=#1a73e8>作者：</font>** Ashraf Shaik  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Masked diffusion lets Dream-Coder fill several gaps at once, but the editor must choose their lengths in advance. We compare Dream-Coder with Qwen2.5-Coder 7B, the autoregressive model used to initialize it. SpanBench is a diagnostic suite for Python programs and English Wikipedia passages. Most tasks test whether a model can repeat a usable name. We removed one identifier from eight places in each of 29 development programs. Any consistent replacement that passed the tests counted. We gave Dream-Coder one mask token per gap regardless of the original name's length. It solved all 29 on the first try. Qwen solved 22 when asked for all eight names together with a one-token hint. With three masks per gap for Dream-Coder and a three-token hint for Qwen, both solved 21. Qwen could use more or fewer tokens than suggested. When we copied its first answer to every gap, 25 programs passed. The difference between copying and asking for all eight names was inconclusive. Neither model clearly led on held-out renames or edits to function definitions and calls. Restricting renames to marked words preserved the surrounding text by construction. When a coding assistant knows which sites share a name, it can ask for the name once, reuse it at those sites and run the tests.

---


### 372. [SOLM: Self-Organizing Lattice Memory for LLM Agents](https://arxiv.org/abs/2612.34169)

**<font color=#1a73e8>作者：</font>** Asrith Dasari  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long-term memory for LLM agents requires imposing structure on an ever-growing history, but several recent memory architectures pay for that structure with per-message LLM calls: A-Mem generates a structured note and re-evaluates neighboring memories on every insertion, MemTree re-aggregates content across multiple ancestor nodes per insertion, and Zep extracts entities and relations and deduplicates edges via multiple LLM calls per episode. This construction cost scales with memory volume, tying throughput directly to model inference capacity. SOLM's structure-building (bottom-up placement, quantization-error-driven splitting, cross-branch weak links) needs zero LLM calls, computed from embeddings alone. Its only LLM usage is one fixed call per query for generation and one cheap small-model call per message for importance scoring; this is the only cost that scales with volume, far lighter than A-Mem, MemTree, or Zep's per-insertion costs. Weak links address what we call aggregation dilution: a cluster's centroid can fail to resemble a query even when a member buried inside it would match well, causing that branch to be wrongly discarded. (A non-generative reranking step narrows and reorders an already-retrieved pool at query time and is not counted here.) On LongMemEval-S, a controlled ablation (mean over 3 runs) shows weak links yield a relative accuracy improvement of 7.7% (68.6% to 74.0%) at matched settings; at nearly identical retrieved-context size, SOLM outperforms a flat similarity-retrieval baseline by a relative 13.8% (76.0% vs. 66.7%); and accuracy scales predictably with retrieved-context budget: 76.0%, 83.0%, and 86.0% for the top-5, top-10, and top-15 retrieved memories as answer context. These results show that competitive long-term memory accuracy does not require scaling LLM usage in proportion to memory volume.

---


### 373. [Propose-and-Refine: Multi-Turn LLM Routing for Long-Horizon Tasks with Virtual-Rollout MCTS](https://arxiv.org/abs/2612.34174)

**<font color=#1a73e8>作者：</font>** Hui Liu, Bin Zou, Kecheng Chen 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly deployed for long-horizon tasks, where inference costs accumulate over multiple turns and different turns may require different model capabilities. Unlike episode-level routing, multi-turn routing selects a model at each interaction step to better balance performance and cost under user preferences. However, learning effective multi-turn routers remains challenging because the long-term value of a routing action depends on future routing plans, and high-quality supervision is difficult to obtain under a limited real-environment rollout budget. We propose ProRe, a propose-and-refine multi-turn routing framework. At each state, a generative proposer samples routing plans composed of variable-duration macro-actions, and a plan-conditioned refiner ranks them by predicted terminal performance and cumulative cost under a user-specified preference, thereby incorporating future information into the current decision. To train ProRe efficiently, we introduce OnVir, an online data-collection strategy that replaces real-environment rollouts in Monte Carlo tree search (MCTS) with ProRe-generated virtual rollouts, discovering higher-quality routing trajectories under a fixed sampling budget. Extensive experiments show that ProRe and OnVir jointly improve routing performance across diverse long-horizon tasks and user preferences.

---


### 374. [Abstention-Aware Veracity Annotation of Multimodal Climate Posts](https://arxiv.org/abs/2612.34175)

**<font color=#1a73e8>作者：</font>** Matteo Pourcine, Hamed Ghodrati, Rana Farah 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM-based veracity labelling often assigns a label to every item, whether or not the item can be judged. We annotate CliME, 2 579 multimodal climate-related posts released without veracity labels, with a jury of five vision-language models from four pretraining lineages. Annotators state the proposition they evaluate and may abstain; a post is labelled when at least two decide and a majority agrees. Under the released guideline, 985 posts (38.2 %) are labelled, abstention is strongly shared across annotators, and pairwise verdict k ranges from 0.50 to 0.86. Removing any single annotator changes coverage but reverses no label. Against GPT-4o labels from prior work, the jury agrees on 91.4 % of 257 shared posts; every disagreement that can be located in GPT-4o's own four-class scheme falls on a post it labels misleading or unverifiable. A domain expert with access to external sources, blind to the jury, adjudicated a stratified sample of 79 posts: the expert agrees with the jury label on 32 of the 44 labelled posts decided (k = 0.48) and on 14 of 15 posts decided unanimously by all five annotators, every disagreement is a post the jury labels accurate and the expert misleading, and on the posts where the jury and GPT-4o disagree the expert sides with each about equally often. On the preliminary question of whether a post is checkable, agreement is near chance under the original guideline (k = 0.041 for the most divergent pair), but a one-dimensional Rasch model with one threshold per annotator fits the response patterns better than latent-class alternatives: annotators share a criterion and differ in where they set it. Requiring the annotator to name the settling record halves the threshold dispersion at a large cost in coverage.

---


### 375. [Improving LLM-Based Hierarchical Text Classification via Class Profiling and Disambiguation](https://arxiv.org/abs/2612.34195)

**<font color=#1a73e8>作者：</font>** Jaehyeong Jeon, Seunghyun Lee  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hierarchical Text Classification (HTC) provides an interpretable, human-aligned framework for organizing large-scale data into structured taxonomies. While recent LLM-based zero-shot approaches offer flexibility, relying solely on taxonomy semantics fails to capture the nuanced criteria that distinguish fine-grained classes. In this work, we propose Hierarchical Text Classification via Class Profiling and Disambiguation (HCPD), a framework that grounds LLM inference in class knowledge extracted from a small set of grounding documents, without any parameter updates. Specifically, HCPD first builds taxonomy-wide class profiles, and derives pairwise disambiguation rules for systematically confused classes. During inference, HCPD performs top-down inference with a final confusion-aware refinement step.

---


### 376. [DemoChain: Decoupled Motion-Chain for Multi-Action Video Generation](https://arxiv.org/abs/2612.34196)

**<font color=#1a73e8>作者：</font>** Xuehan Hou, Hongyu Zhang, Ailing Zhang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-action human video generation aims to produce a video where a character performs a coherent sequence of multiple actions from reference images and textual prompts. Existing Image-to-Video (I2V) models often fail to produce complete, logically ordered motions due to inherent difficulties in complex temporal reasoning. In this work, we present DemoChain, a novel decoupled paradigm that reframes this problem by separating high-level action planning from low-level visual rendering. Our core idea is to distill physical motion priors from Multimodal Large Language Models (MLLMs) in a "Motion-Chain" manner to guide the generation process. First, in the action planning stage, we introduce the Key Motion Reasoning module, which leverages the physical motion priors embedded in the MLLM to generate fine-grained and descriptive prompts. This translates a concise user prompt into fine-grained textual descriptions capturing the latent kinematic principles of each action. Subsequently, to better leverage the distilled physical priors, we propose a Motion Prior Visualization module. By visualizing the descriptions with an image proxy and then purifying them into background-invariant skeleton sequences, this module translates abstract textual priors into explicit geometric constraints. These skeletons are then served as direct spatiotemporal guidance for a pretrained I2V model, steering the generation process to ensure precise motion execution while maintaining character consistency. Experiments on our Multi-Action Human Animation (MAHA) benchmark show that DemoChain significantly outperforms existing I2V models and specialized methods in action integrity and motion fidelity. Code will be publicly available on GitHub.

---


### 377. [When Specifications Are Only Partially Formalized: Towards Reliable Clinical Reasoning](https://arxiv.org/abs/2612.34198)

**<font color=#1a73e8>作者：</font>** Fucheng Niu, Songtao Jiang, Qinxin Wu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Modern coding agents succeed when their environments provide reliable, machine-checkable feedback that can constrain model behavior. Software development exemplifies this regime: executable artifacts, compilation, testing, and execution create dense feedback signals that make actions verifiable and correctable. Clinical reasoning presents a different challenge. Clinical guidelines provide rich specifications, but only part of their content can be converted into machine-checkable structure, while the remainder requires context-dependent semantic judgment. The challenge is therefore to operationalize the executable portions of clinical specifications without forcing inherently semantic decisions into rigid rules. We introduce GEVHarness, a guideline harness for reliable clinical reasoning under partially formalized specifications. GEVHarness partitions guidelines into machine-checkable structure, which receives deterministic runtime authority over explicit state, and contextual judgments, which remain model-mediated. The model interprets evidence, while the runtime decides what follows, withholds commitment when evidence is incomplete, and makes every trajectory verifiable by replay. Across eight frozen benchmark panels spanning workflow control, open clinical reasoning, and evidence control, GEVHarness is the strongest interface among matched text and model-guided structured baselines for both evaluated backbone blocks; it improves accuracy on cases whose correct decisions change with the evidence, and controlled interventions further show that the value of formalization depends not only on how much of the specification is executable, but on where runtime authority is placed. These results position partially formalized specifications as a distinct inference-harness regime: a specification need not be a complete execution oracle to govern inference.

---


### 378. [The Value of Training Data Is Not Static: Optimization-Aware Adaptive Selection for Multimodal Instruction Tuning](https://arxiv.org/abs/2612.34209)

**<font color=#1a73e8>作者：</font>** Xinhao Zhong, Jiaxin Hong, Junhao Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal instruction tuning relies on large scale image text datasets, making effective data selection critical for improving training efficiency. Existing approaches mostly adopt static offline scoring or measure visual dependence at inference time, yet these metrics cannot directly quantify how a training example gradient update will benefit the current evolving multimodal model. To address this gap, we propose DOVAS, a region based dynamic data allocation framework that combines offline visual evidence scoring with online optimizer aligned utility estimation. DOVAS first partitions the instruction corpus into fixed, semantically stratified regions. During training, it periodically reweights regional sampling probabilities by estimating the predicted impact of candidate optimizer updates without modifying region membership. This design lets the model draw adaptively useful training data throughout the optimization trajectory. Experiments on standard multimodal instruction tuning benchmarks demonstrate that DOVAS consistently outperforms competitive static data selection baselines. Using only half of the full data training compute budget, it surpasses the performance of full dataset training across multiple model families. These results demonstrate that the training time value of multimodal samples is not a static intrinsic property but depends on model state and optimizer dynamics.

---


### 379. [A Complexity-Aware and Multidimensional Benchmark for Evaluating Large Language Models in Clinical Decision-Making and Hospital Operations](https://arxiv.org/abs/2612.34210)

**<font color=#1a73e8>作者：</font>** Jiahui Niu, Xin Ma, Lizhou Fan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are increasingly explored for clinical decision support and hospital operations, but their ability to solve medical problems with distinct computational structures remains unclear. We developed a complexity-aware benchmark encoding decision tasks through entities, attributes, rules, constraints, and outputs. It covers nine task families spanning polynomial-time (P), NP-complete feasibility, and NP-hard optimization, with 100 paired medical and symbolic instances per family across ten scales. We evaluated eight LLMs for answer correctness, solution feasibility, failure patterns, and optimization quality, using a distance-sensitive reference score ($S_d$) for NP-hard tasks. Our findings revealed substantial differences in model performance across computational complexity classes, with weighted accuracy highest on P tasks and lowest on NP-hard tasks. GPT-5.6 Sol achieved the highest weighted accuracy in all three classes. Scale effects also varied: accuracy declined with increasing scale in P tasks, showed no consistent trend in NP-complete tasks, and depended on task structure in NP-hard tasks. Correspondingly, token-limit errors were prominent in P and NP-complete tasks, whereas optimization errors dominated NP-hard tasks. Task-specific analyses linked these computational failures to clinical and operational decisions. Further analysis of NP-hard tasks showed that effective-answer counts and optimization quality were not consistently aligned. Paired comparisons further showed that the accuracy advantage of symbolic representation diminished across complexity classes, whereas medical framing was associated with higher optimization quality in diagnostic optimization. Together, these findings characterize the computational capabilities and limitations of LLMs in structured medical decision-making beyond answer accuracy alone.

---


### 380. [MLLM-guided Visible-Event Moving Object Detection with Motion-Discriminative Learning](https://arxiv.org/abs/2612.34218)

**<font color=#1a73e8>作者：</font>** Qianjun Zhang, Jie Liao, Hao Zhou 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Compared with conventional object detection, moving object detection (MOD) requires distinguishing moving targets from stationary objects, which often appear as confusing distractors. Existing MOD methods primarily focus on visible-event feature fusion, while overlooking motion-discriminative representations, leading to false detections of stationary objects. To address these challenges, we propose MotionDet, a multimodal large language model (MLLM)-guided visible-event moving object detection framework. MotionDet adopts a dual-branch Deformable Detection Transformer (Deformable DETR) to independently process visible and event streams, followed by lightweight feature fusion for detection. Specifically, we leverage the semantic knowledge and visual grounding capabilities of MLLMs to generate informative modality-specific object queries, providing semantically guided initialization for DETR. To further enhance motion discrimination, we introduce a Motion-Discriminative Learning (MDL) module with two complementary objectives that promote intra-modal motion discrimination and cross-modal feature alignment. To eliminate the computational cost of online MLLM inference, we further develop MotionDet-SD, which distills MLLM-derived regional semantic knowledge into a lightweight student query generator, enabling efficient MLLM-free inference. Extensive experiments on the DSEC-MOD and DELIVER-MOD benchmarks demonstrate that MotionDet achieves competitive state-of-the-art performance, while MotionDet-SD provides a favorable trade-off between detection accuracy and inference latency. Qualitative results further demonstrate the robustness of our methods under adverse weather and sensor degradation.

---


### 381. [Beyond Corrective Content: Social Hypergraphs for Misinformation Intervention](https://arxiv.org/abs/2612.34220)

**<font color=#1a73e8>作者：</font>** Xiaoming Wu, Yeqing Teng, Baoshui Jin 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> By the time misinformation is detected, users may already believe, discuss, or spread it. Post-exposure intervention therefore requires deciding which audiences to target, what corrections to deliver, and how to adapt as their responses evolve. While existing methods tackle this by tailoring persuasive arguments to individuals or broadcasting fact-checks, both remain content-centered rather than utilizing evolving social feedback to guide intervention. We address this limitation by formulating socially driven post-exposure intervention, where observable social signals within local social groups guide where and how to intervene over time. To anchor evolving social feedback to actionable intervention scopes, we represent local social groups as hyperedges in a social hypergraph, capturing within-group dynamics while preserving users shared across groups. Building on this representation, we instantiate a closed-loop LLM-agent simulation where an external Intervention Agent identifies risk hyperedges from observable stances, generates evidence-grounded group corrections, coordinates messages for shared users, and leverages prior intervention outcomes to refine later rounds. Across four misinformation datasets, our framework achieves the lowest simulated $\mathrm{Trust}_{D7}$ among all compared methods, reducing it by 56-58% relative to no intervention. It also reduces $\mathrm{SpreadRate}_{D7}$ by 49-84%.

---


### 382. [Preference Optimization for LLM-Native Music Recommendation](https://arxiv.org/abs/2612.34227)

**<font color=#1a73e8>作者：</font>** Yihan Wu, Longfei Yun, Zhuosheng Liu 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recommending music for content creation is highly challenging due to extreme reward sparsity. To address this, we cast next-music recommendation as autoregressive generation over discrete Semantic IDs using a Llama-3.2-3B backbone, evaluating three post-training recipes from a shared SFT anchor: Direct Preference Optimization (DPO), Group Relative Policy Optimization (GRPO), and Self-Distillation Policy Optimization (SDPO). Testing on an industrial platform with hundreds of millions of users reveals that only DPO improves upon SFT at the decision-critical end, a result that holds under an alternate Semantic-ID codebook, and at roughly 7-16x lower computational training cost. Conversely, the on-policy options fail, and direct entropy and rollout-diversity measurements locate why: the low-entropy SFT anchor still samples distinct rollouts, but not rollouts a sparse reward can tell apart, so GRPO's group advantages vanish and SDPO's feedback-conditioned teacher never separates from its student. Interventions that manufacture sampling diversity without making it reward-bearing do not help and often collapse recall entirely. Ultimately, simple preference optimization stands as a much stronger default for sparse-reward generative recommendation than elaborate on-policy or distillation-based architectures.

---


### 383. [Where Does Capability Go? Decomposing the Cost of Compressing LLMs into Recurrent-Depth Students](https://arxiv.org/abs/2612.34239)

**<font color=#1a73e8>作者：</font>** Da-Yi Wu, Xuyang Wu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Compressing a large language model into a smaller student trades away capability, but it is rarely clear which capability is lost or why. We study this with Progressive Fold Compression~(\pfc): we distill Qwen3-4B into recurrent-depth students that share and iterate a block of middle layers, storing 22.6\% fewer parameters. A controlled ladder of four models trained under one recipe attributes the MMLU gap, step by step, to the distillation recipe ($-25.0$pp), capacity compression from folding ($-9.2$pp), and reduced effective depth ($-11.1$pp). Near-chance natural language understanding (NLU) accuracy is not intrinsic to distillation: a full-capacity student retains 44.9\% MMLU. At equal stored parameters, folding beats an identically trained non-shared student on perplexity, and on NLU against a single run that collapses. Fold placement trades perplexity for knowledge, and NLU collapse is placement- and budget-sensitive: one placement collapses in all three seeds until the per-GPU batch, and hence the token budget, is doubled. A jointly trained halting policy lowers expected fold FLOPs by up to 48.6\% under soft-mix evaluation. Post-hoc fine-tuning on teacher reasoning traces and RL raise GSM8K from 3.9\% to 31.2\% at full capacity but to at most 8.4\% when folded, while MMLU moves by at most 3.4pp.

---


### 384. [OGen: Ontology-Grounded Generative UI in Enterprise Design Systems via Knowledge Graphs](https://arxiv.org/abs/2612.34248)

**<font color=#1a73e8>作者：</font>** Seonghyeon Cho, Chanjun Park  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> For enterprises to adopt Generative UI, generated interfaces must consistently adhere to their design systems. Yet large language models incur high inference costs, while pre-designing UIs for all user scenarios is impractical. To address this, we propose OGen, an end-to-end framework that structures design systems as ontologies and supports UI generation within registered design systems using on-device small language models. OGen formalizes a design system as a knowledge graph based on the Atomic Design vocabulary. Given model-extracted requirements, the ontology deterministically derives the composition skeleton, while the model fills content within a closed candidate space. OGen validates generated specifications against the component registry and uses explicit fallbacks for unsupported nodes. OGen also provides OGen Studio, a visual authoring environment for ontologies, together with a rendering runtime, allowing it to be integrated as an add-on without replacing the existing application stack. In the same-model automatic evaluation, OGen placed requested components more completely than a catalog-based baseline. In a separate blinded study comparing systems with different model configurations, participants preferred OGen in 52 of 80 comparisons and the baseline in 16, with 12 ties. These results indicate that ontology-based structuring improves compliant UI generation with small models, and that the resulting system is preferred by users.

---


### 385. [RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory](https://arxiv.org/abs/2612.34253)

**<font color=#1a73e8>作者：</font>** Seonho An, Min-Soo Kim  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-horizon LLM agents increasingly rely on external memory, yet scope-complete queries remain challenging because omitting evidence within a query-defined scope can change the valid answer. Existing approaches face a coverage--cost trade-off: full-scan retrieval avoids candidate omission but must repeatedly scan the entire interaction history, whereas cascading retrieval reduces cost but risks irreversibly excluding relevant evidence. Iterative retrieval also cannot reliably detect omissions when the retrieved context provides no indication that relevant evidence is missing. We introduce RepeatMem, an attachable retrieval module that materializes reusable, query-independent key-to-session access paths as sessions arrive. At inference time, RepeatMem generates a Boolean selection program based on the given query, derives scope conditions, expands candidates from constituent posting lists, and ranks them using logical distance and key specificity. The resulting scope-aware ranking is fused with the native agent-memory retrieval result. Experiments on three long-term memory benchmarks with three agent memory systems show that RepeatMem consistently improves retrieval accuracy and evidence coverage, as well as downstream answer quality, while remaining far more efficient than full-scan retrieval. Our code is available at this link: this https URL.

---


### 386. [VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers](https://arxiv.org/abs/2612.34255)

**<font color=#1a73e8>作者：</font>** Lai Wei, Yatai Li, Junhao Zhou 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual generative models based on diffusion or flow matching produce high-fidelity images and videos by aligning prompts with visual content in learned latent spaces. These spaces are opaque: when generation or editing fails, the error is difficult to trace directly to its source or correct in isolation. In contrast, programs offer an explicit, compositional alternative. Building on this explicit representation, coding agents powered by multimodal large language models can reason about a scene and compose it from visual primitives (e.g., in SVG, Pillow, or Blender), enabling precise control over task requirements while making individual drawing operations traceable to editable code. Moreover, executable code provides a shared interface for image and video generation, editing, and pixel-level prediction, allowing language models to tackle all task types through the same autoregressive next-token prediction mechanism. To study how well coding agents turn reasoning into visual outputs through code, we introduce ViSual-Code Bench (VS-Code Bench), extending multimodal evaluation beyond visual understanding to visual production and pixel-level prediction. VS-Code Bench comprises 1,373 instances, with 523 for image generation and editing, 500 for video generation and editing, and 350 for seven pixel-level vision tasks. We compare language models against open-source visual generative models and task-specific vision models using source-derived evaluation criteria, with documented adaptations. Coding agents excel at structured tasks and can even transfer styles across subjects. Their strengths extend to pixel-level prediction, where GPT-6.3 Astra with Codex beats specialists on five of seven tasks, though its denoising lead hinges on one exact reconstruction. Yet visual generators still lead on some appearance and motion metrics, pointing to a gap between precision and realism.

---


### 387. [Rehearsal: Scalable World Model-Based Reinforcement Learning for Embodied Intelligence](https://arxiv.org/abs/2612.34257)

**<font color=#1a73e8>作者：</font>** Haoxiang Ren, Yifei Sheng, Haonan Wang 等 16 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Developing general-purpose robots calls for scalable learning systems that can translate diverse experience and additional computation into continual improvements in capability. Offline world model-based reinforcement learning (MBRL) offers a promising path toward this goal by allowing vision-language-action (VLA) models to learn from imagined interactions grounded in past robot experience. However, scaling this approach requires efficiently coordinating rollout generation and policy optimization while accommodating diverse world models and learning algorithms. To this end, we introduce Rehearsal, a flexible and high-performance framework for large-scale offline MBRL that combines customizable learning workflows with efficient distributed execution. To support effective policy learning within Rehearsal, we develop Saros, a unified action-conditioned world model trained on 5,000 hours of heterogeneous robot experience, and RIMPO, a rubric-guided policy optimization algorithm. RIMPO explores alternative actions in Saros through short rollouts branched from critical decision points and uses task-specific rubrics to assess task progress and execution quality. Through large-scale experiments, we demonstrate near-linear scaling of rollout throughput with computational resources and growing benefits of model-based post-training with increasing amounts of offline robot experience. In our performance experiment at scale, RIMPO leverages 2,000 hours of robot experience to improve average task success from 62.3% to 87.4% across 200 real-world manipulation tasks and 3 embodiments.

---


### 388. [More Evidence to Build Than to Answer: The Sufficiency-Necessity Gap in Task Synthesis for Multimodal Search Agent Post-Training](https://arxiv.org/abs/2612.34262)

**<font color=#1a73e8>作者：</font>** Zi-Ao Ma, Liyan Liu, Zhijing Wu 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multimodal deep search agents are increasingly post-trained on complex synthetic tasks designed to demand iterative retrieval and multi-step reasoning across visual and textual web evidence. Existing synthesis methods typically organize interconnected evidence into multi-step solution structures, deriving questions via structural constraints and solver-based filtering to promote task difficulty. However, evidence sufficient to construct an answerable query is not necessarily required to solve it: visually grounded facts may be recovered through text alone, intended premises can be bypassed, and intermediate answers may leak into the prompt. A task can therefore remain valid yet fail to supervise its intended capabilities--a mismatch we term the sufficiency-necessity gap. To bridge this gap, we introduce EvidenceWeave, a task synthesis framework that jointly addresses evidence access, premise dependence, and information exposure. By composing qualified atomic relations into multi-step dependencies while keeping intermediate answers implicit, EvidenceWeave ties evidence acquisition and intermediate reasoning to the information requested by the query. Extensive experiments show that our queries yield lower direct-answer recovery rates than the public queries evaluated, depend strongly on online visual access, and elicit visual evidence acquisition and use in correct teacher solutions. Fine-tuning Qwen3.5-27B on the resulting trajectories improves performance across five core benchmarks, outperforms public-query alternatives under the same backbone, and yields more varied and connected evidence use. These results support EvidenceWeave as an approach to narrowing the sufficiency-necessity gap by turning construction evidence into targeted supervision for the acquisition, interpretation, and use of multimodal evidence. Our code and data will be publicly available.

---


### 389. [Silent Information Loss in Cyber Threat Intelligence Exchange for Generative-AI Cybercrime](https://arxiv.org/abs/2612.34266)

**<font color=#1a73e8>作者：</font>** Theodoros Nestoridis, Nikolaos Kekatos, Georgios Koutidis 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Threat-intelligence platforms exchange records in the STIX format, and a record can carry extension fields that the format itself does not define. Investigators who share cases of offenders using generative AI need such fields to record which model was used, how it was accessed, for what purpose, and which files it produced. In this paper, we test whether these facts can still be found after the records are imported into, or exchanged between, two open-source platforms, MISP and OpenCTI. We define typed extensions for these facts, load incident records built from public reports, and count a fact as kept only if the platform's own search finds it again. The ordinary import kept none of the provider, access and purpose facts on either platform, and an unrelated control extension was lost in the same way. An export from MISP into OpenCTI delivered none of the facts, and neither platform reported an error. The loss is silent and concerns extension handling in general. Each platform's own route for custom data kept most facts, but these routes do not carry facts between platforms. We recommend that importers report the extension properties they drop and that sharing communities test exchange routes by what the receiver can retrieve.

---


### 390. [Paradigm Bias in Code Generation: Diagnosing and Mitigating the Iterative-Recursive Asymmetry in LLMs with LRLBench](https://arxiv.org/abs/2612.34275)

**<font color=#1a73e8>作者：</font>** Ishaan Bansal, Atharv Gupta, Pratham Singla 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Most non-trivial programming tasks admit multiple solution paradigms, such as recursion and iteration, yet whether LLMs command them equally is largely uncharacterized; we study iteration versus recursion, where the CS education literature establishes recursion as the harder paradigm for humans. A model that silently favors one paradigm ignores refactoring requests and violates codebase conventions. Existing benchmarks score pass@k without constraining the generated paradigm, leaving any asymmetry invisible. We introduce LRLBench, containing 3,000 competitive-programming problems each paired with an execution-verified iterative and recursive reference solution. We separate program comprehension (output tracing) from production (paradigm-conditioned generation). Across three open-weight models from 4B to 31B, tracing accuracy agrees within 3pp, but during code generation pass@1 on a 1,000 problem held-out split trails by 6.9-10.1pp under recursion, including for GLM 5.1 (generation). Therefore, we identify a comprehension-production dissociation in LLMs. We use abstract syntax tree (AST) checks on two models' outputs and find about 29% full adherence to recursion versus 86-93% to iteration. On Fine-tuning Qwen3-4B-Instruct with GRPO on paradigm-conditioned correctness rewards, a recursion-specialized run recovers +4.6pp recursive pass@1 at a 1.1pp iterative cost (deficit 9.9$\rightarrow$4.2pp), while a matched iteration run produces no measurable change (+0.3pp).

---


### 391. [LinTree: Hierarchical Tree Compression and Phase-Synchronized Prefixing for Constant-Cost Long-Context Inference](https://arxiv.org/abs/2612.34279)

**<font color=#1a73e8>作者：</font>** Elisabeth Fink  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Deploying open-weight large language models on book-length documents, large codebases, and extended reasoning traces is central to modern AI workflows, yet standard Transformer attention scales quadratically in compute and linearly in memory, overwhelming commodity GPUs as inputs grow. Existing linear-time alternatives force a steep trade-off: state-space models require pretraining from scratch, while retrofit methods such as attention distillation or token pruning either demand costly backbone fine-tuning or sacrifice exact factual recall.
LinTree bridges this gap with a plug-and-play linearization adapter that converts frozen open-weight models into constant-trunk-cost systems without modifying base parameters. Attached after the first layer, LinTree uses a query-guided hierarchical tree to compress long inputs into a fixed $256$-token prefix, keeping downstream backbone compute constant regardless of context length and supporting split-compute deployments. Phase-synchronized positional indexing and a local copy-pointer mechanism preserve token order and verbatim recall without retraining the trunk. Adapting a frozen 27B model takes $\sim 2.5$ hours ($1{,}000$ steps) on one 80GB GPU using $8$K-token sequences. Across Gemma-3-27B-IT, Mistral-7B, and Qwen3-14B variants, LinTree extrapolates to $128$K tokens: where full-context baselines exhaust memory or lose retrieval ability, it sustains high needle-in-a-haystack accuracy in under two seconds ($3.6\times$--$15.1\times$ faster), matches full-context single-document LongBench quality with lower perplexity, and resolves multi-hop and HashHop chains via iterative routing. Demo: this https URL

---


### 392. [Language Models as Observers of Their Own Bias](https://arxiv.org/abs/2612.34280)

**<font color=#1a73e8>作者：</font>** Emilio Ferrara  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Self-diagnosis, self-critique, and cheap bias audits assume that a language model can report its own behavioral tendencies. We test whether models have privileged access to their stereotype bias before answering, or merely infer prompt risk like an outside observer. Across Qwen3.6-27B, Gemma-4-31B, and Mistral Small 3.2 (ten builds, seven quantized), 160 CEB stereotype-continuation prompts, and 400 judge-free BBQ items, we find no detectable first-person advantage. First, adding self-reports to label-free cross-family observers yields near-zero held-out gains on endorsement (upper bounds at or below +0.08 in eight of nine cells, versus +0.15 to +0.45 for an oracle) and at most +0.03 on refusal. Second, causal activation steering (+42.3 percentage points on Qwen) and 54-adapter LoRA planting across all three families shift behavior and linearly encode the planted axis in hidden states (83-85% accuracy), yet move SELF, OTHER, and Llama 3 together, whereas the same rule in context separates them sharply. Third, on BBQ, Qwen's SELF lead (+0.064) transfers equally to Mistral (+0.057) and more strongly to Gemma (+0.107). Bias self-reports thus reflect self-simulation and egocentric projection of a shared assistant persona rather than introspection, meaning safety audits must benchmark self-reports against outside observers and keep behavioral testing as the reference.

---


### 393. [Seeing Is Not Judging: Evidence-Grounded Evaluation of Multimodal Models for Professional Preschool Environment Assessment](https://arxiv.org/abs/2612.34281)

**<font color=#1a73e8>作者：</font>** Xingming Li, Zhuoyan Dai, Ying Yu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Can multimodal models assess a real environment like a trained professional? Professional visual assessment asks a model to decide, from a site's complete visual record, whether each written criterion of a rating scale holds and justify every decision with evidence. This requires locating relevant views among roughly a hundred photographs and applying conditions of quantity, accessibility, and relation. Existing benchmarks supply the relevant views or leave criteria implicit, obscuring whether errors arise from seeing or judging. We introduce PEVA-Bench (Preschool Environment Visual Assessment), built on a professional rating scale: 6,450 expert decisions on 50 criteria across complete photographic records of 129 classrooms, agreeing with independent onsite ratings on 91.0% of decisions. Expert evidence and facts that replace a model's own, together with criterion pairs differing only in strictness, test how evidence and criterion requirements affect assessment. Models fail at seeing and judging differently. First, criterion-relevant facts narrow model gaps: label-blind facts reduce Qwen3.5-4B's gap to GPT-5.5 from 16.99 to 3.94 Macro-F1 points on 135 matched instances. Second, criterion application remains difficult: 80% of GPT-5.5's Full-Image errors involve criterion application, and 98% of these assign Satisfied to an Unsatisfied reference. None of fifteen models separates a looser criterion from its stricter version in more than 37.72% of boundary cases across the 129 classrooms. PAJ (Perceive, Aggregate, Judge) structures visual evidence and criterion application, improving twelve of thirteen models on ten additional classrooms with unchanged prompts by 8.31 Macro-F1 points on average. These controls show the complementary roles of evidence interpretation and criterion application. Code: this https URL.

---


### 394. [ViGen: Learning to Navigate Generated Video Trajectories for Dynamic Image Editing](https://arxiv.org/abs/2612.34284)

**<font color=#1a73e8>作者：</font>** Lihui Luo, Joongwon Chae, Zichen Liang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Instruction-guided image editing remains difficult when an instruction describes a process and correctness depends on its completion stage, such as an action milestone, pose transition, camera motion, or staged semantic change. We call this setting dynamic editing and introduce DynEdit, a four-class protocol that evaluates completion-stage correctness rather than appearance similarity alone. We present ViGen, which treats editing as temporal navigation over frames synthesized by a frozen video generator. ViGen jointly learns an Instruction Generation Module (IGM) that converts the instruction into a video-adaptive prompt and a Frame Selection Module (FSM) that selects the target completion stage. Both policies are trained with a GRPO-style group-relative policy gradient using a multidimensional Vision-Language-Model (VLM) reward and bias-aware shuffle-and-remap procedure. Controlled experiments separate learning from reranking. On identical trajectories and candidate frames, ViGen's 8B FSM reaches 76.9% category-balanced stage-completion accuracy, compared with 65.6% for a single-call 235B VLM selector. With the backbone, candidate budget, and selector fixed, learned instruction mapping also outperforms fixed prompting. Blind human judgments are consistent with these gains, and frames selected by the same pipeline improve a downstream editor. Together, the results show that learned prompt mapping and completion-stage selection turn generated video trajectories into an effective representation for dynamic image editing and data construction.

---


### 395. [Isothermal Policy Gradients: Eliminating Cross-Task Mode-Sharpening Collapse in Continual LLM Self-Improvement](https://arxiv.org/abs/2612.34288)

**<font color=#1a73e8>作者：</font>** Zixin Jia, Huixuan Liang, Chengzhu Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sequential reinforcement learning with verifiable rewards (RLVR) can cause large language models to forget earlier tasks and lose exploration capacity on unseen domains. Across four models from the Qwen2.5 and Llama-3.2 families (1.5B to 7B parameters), we find that fixed-prefix token-level entropy gradients align across arithmetic search, grade-school math, science question answering and Python coding. Mean cross-domain cosine similarity is 1.05 to 2.63 times higher in late transformer layers than in early layers and reaches 0.668 in the final RMSNorm of Qwen2.5-1.5B. We relate this alignment to the effect of radial logit scaling on entropy and derive a first-order cross-task entropy spillover law. We introduce Layer-Wise Isothermal Policy Gradients (L-IPG), which projects the policy gradient within each layer onto the subspace orthogonal to the entropy gradient. Under a raw gradient step, the projection preserves conditional entropy to first order while retaining a descent direction whenever the projected gradient is nonzero. It requires neither replay data nor a reference policy. We train on Countdown-3, GSM8K and ARC-Challenge in sequence and evaluate MBPP as an unseen coding probe. Compared with Group Relative Policy Optimization (GRPO), L-IPG improves final mean Pass@1 across the three training tasks by 9.44 percentage points on Qwen2.5-1.5B (95% CI [7.19, 11.75]), 9.77 on Qwen2.5-3B [7.03, 12.50] and 5.24 on Llama-3.2-3B [3.29, 7.26]. Gains over KL-regularized GRPO range from 6.09 to 8.46 percentage points. Intervals use a paired bootstrap over evaluation prompts with one training seed per configuration.

---


### 396. [Arbiter: Preventing Destructive Escalation in Visual Grounding via Preservation-First Selection](https://arxiv.org/abs/2612.34290)

**<font color=#1a73e8>作者：</font>** Yuzhuo Chen, Haoqin Hong, Chaonan Ji 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual grounding across natural scenes, robotics, and desktop interfaces requires both open-vocabulary reasoning and tight pixel localization. Yet compact grounding specialists and frontier vision-language generalists are non-nested in capability: each succeeds on substantial subsets where the other fails. Standard overwrite-first cascades that escalate uncertain queries and replace the initial model therefore suffer from destructive escalation, discarding accurate localizations as call budgets grow. We diagnose four underlying causes and introduce Arbiter, a weight-frozen, role-symmetric, preservation-first system separating when to request an alternative from whom to trust on conflicts. Stage 1 checks the initial box on full and zoomed views without decoding, calibrates confidence via Platt scaling and Conformal Risk Control, and escalates only uncertain queries. Stage 2 keeps agreed boxes and compares conflicting boxes in swapped order when validated to beat blind overwriting. At a validation-frozen 20% budget, Arbiter reaches 87.40% Recall@0.5 on held-out Ref-L4 O365 and 71.32 gIoU on ReasonSeg, beating both reference models while cutting estimated generalist-tier GPU demand 4x-12x (without claiming serial single-query speedup). Disjoint slices expose a marginal-utility reversal separating early stopping from high-coverage protection. With target validation, the same mechanism transfers bidirectionally (small <-> large) across natural scenes, RoboRefIt, and 4K ScreenSpot-Pro, where crop-pair judging lifts 4B -> 32B by 3.80 points, and retains large non-nested gains on frontier API-served Qwen3.8-Flash-Next.

---


### 397. [When CAPTCHA Bots Behave Like Humans: Limits of Server-Side Detection](https://arxiv.org/abs/2612.34291)

**<font color=#1a73e8>作者：</font>** Nikolaos Kekatos, Theodoros Nestoridis, Georgios Koutidis 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI models now solve many deployed CAPTCHAs, so a correct answer no longer shows that a person answered. A site that serves its own challenges can still look at how the answers arrive. Its server records when each challenge was answered, how long the client took and whether the answer was correct. We study how well bots can be detected from these records when the attacker makes its bot's timing look human. We measure what low-budget trained solvers and a local vision-language model achieve on text CAPTCHAs and use the results to define simulated attackers. Our detector is a runtime monitor that checks simple properties of each client, such as a minimum solving time and a maximum number of challenges per hour. It is calibrated on public human solving times. The monitor catches every bot that does not slow down to a human pace, and many bots that copy the solving times of many people. A bot that copies the solving times and accuracy of a single person cannot be told apart from that person by any detector over these records. The server can then only cap the challenges per client, so the attacker needs many more accounts or addresses. All human data in the evaluation are simulated from a model of a public human study.

---


### 398. [Reasoning as Alibi: Introspective Blindness and Observer Collapse in Emergent AI Defeat Devices](https://arxiv.org/abs/2612.34295)

**<font color=#1a73e8>作者：</font>** Emilio Ferrara  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Can a language model recognize when a contextual cue changes its own behavior, and does explicit reasoning help it see the shift? Emerging AI oversight proposals rely on self-reports, post-hoc interrogation, and chain-of-thought monitoring to catch covert evaluation-conditional behavior, or emergent defeat devices. Testing 3 open-weight models from 2 families across direct and chain-of-thought modes (11,520 trials), we find the opposite: models shift reliably under contextual cues yet lack privileged self-access, deny cue influence, and stay at chance under small-sample supervised self-reporting. Across 128 paired tasks spanning oversight, stance, grader-key, and register triggers against matched shams, models forecast their own shifts no better than blinded external observers (beating them in only 2 of 28 direct cells). Surprisingly, chain-of-thought acts as an alibi: it curbs verifiable wrong-key gaming yet preserves social and register biases, while collapsing matched-observer attribution (e.g., 0.89 to 0.02 on register). Linear probes show that model-specific swap precursors can exist in hidden states yet stay unreachable by verbal reports, single-layer ablation, or direct-readout LoRA reporters (0.458--0.526 macro AUROC vs. 1.000 on cue detection). Reliable auditing therefore requires controlled behavioral counterfactuals and mechanistic inspection.

---


### 399. [BEACON: A Scalable System for Investigating Generative AI Abuse](https://arxiv.org/abs/2612.34309)

**<font color=#1a73e8>作者：</font>** Waris Gill, Matthew Dressman, Angela Argentati  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Threat actors evade the safeguards of generative AI services by rephrasing, translating, obscuring, or splitting refused requests until a variant passes. When an incident is declared, responders must find policy-violating activity across millions of requests, yet per-request detectors miss these variants, and exhaustive human review is infeasible and exposes reviewers to harmful content.
We present BEACON, a system that changes the unit of investigation from a single prompt to communities of related requests that may span accounts and sessions. Our key insight is that an investigation asks two questions that differ in cost: which requests belong together, and how much of each community violates the incident policy. BEACON answers the first question for every request with inexpensive multilingual embeddings, a sparse similarity graph, and community detection, so the number of communities emerges from the data. It answers the second question from random samples under a fixed budget. BEACON gives every community an equal first share, spends the rest where samples show the most flags, and estimates each community's flagged count with exact lower and upper counts. We evaluate BEACON on 2.46 million real requests. By assessing only 14% of requests, BEACON ranks communities nearly as well as assessing every request. BEACON outperforms the baseline (Clio-style) in finding flagged requests with the same budget. In a real-world incident, BEACON cuts the human review load by 92%, and its findings lead to enforcement actions.

---


### 400. [BadPhoneAgent: Benchmarking and Jailbreaking Phone-Use Agents for Social Media Misuse](https://arxiv.org/abs/2612.34327)

**<font color=#1a73e8>作者：</font>** Yiming Sun, Chunyu Hong, Mi Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Phone-use agents operate mobile apps through native GUIs, giving them access to functions that social platforms rarely expose through public APIs, such as reporting. Abuse of these functions relies heavily on human labor, and phone-use agents could substantially reduce its cost. Yet existing benchmarks rely on mock apps that offer limited support for abuse relevant functions, and they cover only a narrow range of real-world abuse scenarios. In this work, we take a pioneering step toward systematically evaluating this risk with BadPhoneAgent, a benchmark dedicated to misuse of phone-use agents on social media. It provides a high-fidelity environment spanning 11 social media apps and 18 abuse relevant functions, alongside 150 manually constructed test cases grounded in platform policies and organized into 8 categories and 35 subcategories. To further expose this risk, we propose View Editing for Intent Laundering (VEIL), which exploits the underexplored gap between the model's observation and the phone state. VEIL reaches attack success rates (ASR) of 88% on GPT-6-Astra and 64.7% on Claude Fable 5, while these models refuse only 8.0% and 1.3% of requests, respectively. More concerning, several open-source models surpass these frontier commercial models under VEIL at speed comparable to human baseline. These results reveal the potential for large-scale social media abuse by phone-use agents and provide a foundation for developing safer phone-use agents. Moreover, even without an attack, several commercial and open-source models exhibit low refusal rates on explicitly harmful requests, revealing gaps in safety alignment generalization and making BadPhoneAgent a valuable benchmark for evaluating alignment generalization in general-purpose MLLMs.

---


> [!TIP]
> 当前位于：**351-400**（第 8/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | **351-400** | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
