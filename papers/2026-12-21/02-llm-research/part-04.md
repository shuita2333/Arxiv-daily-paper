# 🧠 大模型相关研究 | 2026年12月21日

> 本类共 **280** 篇论文：已确认 **254** 篇，待复核 **26** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-280](./part-06.md)

---

### 151. [Merge Once, Then Distill: Rethinking When to Use Expert Weights in Multi-Teacher On-Policy Distillation](https://arxiv.org/abs/2612.28478)

**<font color=#1a73e8>作者：</font>** Yongxian Wei, Jiafei Lyu, Saiyong Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-teacher on-policy distillation (MOPD) consolidates the capabilities of multiple domain experts to build a single model that can perform tasks across these domains. However, existing MOPD methods face the twin challenges of slow convergence from a supervised fine-tuning (SFT) model and incomplete recovery of expert performance. In this paper, we rethink when to use expert weights in MOPD and find that a strong initial merge lets ordinary MOPD outperform fully trained baselines early in training. Yet this strong initialization exposes a new challenge when the merged model matches or exceeds its teacher, because direct imitation can assign negative advantages even in valid responses and erode those strengths. Based on this rethinking, we propose Merge-Guided MOPD, which initializes the student from the merge and reuses that merge as an online reference so that the student learns where it lags while retaining existing strengths. Specifically, it combines a domain-specific proxy teacher that incorporates merged token preferences, stopping correction that preserves expert stopping behavior, and selective down-weighting that reduces penalties on verified student responses. Experiments on SmolLM3-3B and Qwen3-4B show that from a strong merge, just 25 steps of ordinary MOPD already outperform the fully trained state-of-the-art methods Open-MOPD and IM-MOPD, achieving $8\times$ and $4\times$ step speedups. Merge-Guided MOPD achieves final mean recovery of 102.49% and 99.96%, outperforming Open-MOPD and IM-MOPD by 14.31 and 11.02 percentage points, respectively.

---


### 152. [Rules, Not Roles: Evolving Mechanisms for Collective Search in Multi-Agent MLE](https://arxiv.org/abs/2612.28492)

**<font color=#1a73e8>作者：</font>** Jie Wu, Qian Li, Yixiong Zou 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Multi-agent LLM systems are a promising interface for automated machine learning engineering (MLE), yet simply adding more agents does not yield stronger search: shared scalar rewards collapse proposal diversity prematurely, and credit that accrues only to the final submitter encourages information hoarding. Existing frameworks mitigate these failures from the agent side---designing workflows, communication topologies, or orchestration policies that prescribe how agents should act. We pursue a complementary, system-side direction: rather than evolving individual agents, we evolve the rules of the environment in which they act. We instantiate this principle in AMMA (Auto Mechanism-Driven Multi-Agent MLE), a framework that treats mechanism rules as a search object that evolves across rounds. Drawing on primitives from mechanism design, information design, and dynamic mechanism design, AMMA defines coordination through five coupled rule facets---proposal, allocation, reward, information disclosure, and contribution attribution. Each round's rules are committed before Workers act; real code execution and a private audit set then produce verifiable feedback that may update only the next round's rules, while the final test set remains untouched throughout search. On KuaiRec and MLE-Bench-Lite, budget-aligned comparisons attribute consistent gains in ranking, diversity, sharing efficiency, and scaling to the mechanism layer, without which performance degrades as Workers increase. Evolvable mechanism rules induce collective search, complementing agent-side evolution for multi-agent MLE.

---


### 153. [Are the Judges Really Listening? Causal Acoustic Grounding for Reliable Long-Audio Evaluation](https://arxiv.org/abs/2612.28509)

**<font color=#1a73e8>作者：</font>** Zekai Sun, Huanjie Wang, Yuhua Wen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Recent audio-language models show strong performance on long-form audio tasks, and large language model (LLM)-based judges are widely used to evaluate such benchmarks. However, a subtle but critical flaw undermines the reliability of this evaluation pipeline: as generated text lengthens, both generator and judge models become increasingly reliant on language-model priors while gradually detaching from the actual audio content, thus producing untrustworthy evaluation results. To address this issue, we propose the Causal Acoustic Grounding (CAG) Loop, a closed-loop framework that enforces acoustic grounding on both the generation and evaluation sides. During generation, CAG employs a dual-stream suppression decoding strategy that adaptively attenuates the dominance of text priors when acoustic influence weakens. During evaluation, we devise a confidence metric to quantify the reliability of judge models by examining whether their outputs change correspondingly with semantic perturbations in audio signals. These metric scores are then converted into weights on the leaderboard, down-weighting judges that lack authentic audio perception. Experiments demonstrate that reliable long-audio evaluation requires both the generation and evaluation sides to be grounded in acoustic signals. The CAG loop effectively mitigates language prior reliance during generation, identifies judge models with insufficient acoustic grounding, and improves ranking stability under unreliable evaluation conditions. Furthermore, it provides a general framework for constructing long-form audio benchmarks that reflect genuine audio capabilities.

---


### 154. [QMMR: Quantum-Inspired Redundancy Control for Retrieval-Augmented Generation](https://arxiv.org/abs/2612.28510)

**<font color=#1a73e8>作者：</font>** Mónica Sánchez-Bellido, Juan Pablo Consuegra-Ayala, Rafael Muñoz 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-Augmented Generation has rapidly emerged as a cornerstone for grounding Large Language Models (LLMs) in domain-specific knowledge. In this context, query-focused retrieval over related documents requires selecting content that is both relevant to a user query and minimally redundant, so that a bounded context window is not spent on near-duplicates. This paper investigates whether quantum and quantum-inspired reranking mechanisms can improve this relevance--redundancy trade-off, and at what computational cost. We frame our approach within a query-focused, multi-document summarisation task and propose a retrieve-then-rerank pipeline that retrieves candidate passages and reranks them using four alternatives: 1) a BGE-based baseline without explicit redundancy control; 2) Classical MMR; 3) QMMR-pure, which estimates similarities with a SWAP test; and 4) QMMR-inspired, which represents the selected set as a density matrix. The selected passages are then used either directly, as an extractive summary, or as context for an LLM to generate an abstractive summary. Experiments across six summarisation datasets covering biomedical, news, scientific, and opinion domains show that all redundancy-aware strategies reduce semantic redundancy with respect to the relevance-only baseline, by up to 35.9% in the extractive setting and up to 46.5% in the abstractive one, at the cost of a moderate drop in BERTScore. QMMR-pure yields the lowest redundancy and the best quality--redundancy balance on the news datasets in the extractive setting, whereas Classical MMR loses the least quality in most settings and offers the best balance in most abstractive ones. Redundancy-aware reranking is most beneficial in extractive settings, while LLM generation naturally mitigates redundancy in short abstractive summaries.

---


### 155. [From Local Edits to Repository Closure: A Benchmark and Evolved Skills for LaTeX Authoring Agents](https://arxiv.org/abs/2612.28517)

**<font color=#1a73e8>作者：</font>** Ruohan Xu, Anjie Xu, Leye Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Current large language model agents can perform local LaTeX edits, but they struggle to maintain consistency across paper repositories. Open-loop editing also lacks mechanisms for continuous verification and correction. We define reliable scientific writing as preserving valid content while achieving Run Closure, Synchronization Closure, and Delivery Closure. Within this framework, we introduce TexAgent-Skills, which provides detailed LaTeX domain knowledge, establishes a closed-loop verification workflow, and evolves through failure feedback. To evaluate agents' closed-loop authoring capabilities, we construct TexAgentBench with 750 repository-level cases across six task families and 21 subtypes. Across three agent--model configurations, TexAgent-Skills improves average Completion on TexAgentBench from 0.614 under the No skill condition to 0.856. These results show that closed-loop verification helps improve the reliability of LaTeX authoring.

---


### 156. [A Benchmarking and Evaluation Framework for Measuring the Performance of Large Language Models in Open-Ended Medical Question Answering](https://arxiv.org/abs/2612.28533)

**<font color=#1a73e8>作者：</font>** Ella Zarandi, Rishant Sharma, Alireza Orouji 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Recent advances in large language models (LLMs) have generated significant interest in their application to medical question answering (QA), particularly for open-ended, patient-facing scenarios. However, existing evaluation approaches for medical QA often rely on narrow benchmark datasets and limited automatic metrics that fail to assess critical aspects of model responses, including reasoning quality, factual correctness, and uncertainty. This paper presents a comprehensive benchmarking and evaluation framework for assessing LLM performance in open-ended medication-related QA. To support this evaluation, we introduce MedicineQuAD, a benchmark dataset comprising 17,592 open-ended QA pairs derived from official medication information published by the Therapeutic Goods Administration (TGA). The dataset covers 1,466 unique medications and includes six standardized patient-oriented questions with both short and long expert reference answers. Using this benchmark, we evaluate 16 widely used LLMs spanning both decoder-only and encoder-decoder architectures under a standardized zero-shot prompting setting. Model outputs are assessed using 14 complementary lexical and semantic evaluation metrics designed to capture multiple dimensions of answer quality. Experimental results show that although modern LLMs can generate fluent responses, many models still exhibit limitations in domain specificity, factual consistency, and safety-critical reasoning. These findings highlight the importance of rigorous benchmarking frameworks and domain-grounded evaluation methodologies for the safe deployment of LLM-based systems in healthcare information applications.

---


### 157. [Copying Verbatim Is Not Trivial: Token Misalignment in Substring-Constrained Decoding](https://arxiv.org/abs/2612.28536)

**<font color=#1a73e8>作者：</font>** Martin Docekal, Martin Fajcik, Pavel Smrz  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) often fail to copy text from their input verbatim, which matters for extractive tasks and for grounding generated text in source documents. Constrained decoding can guarantee verbatim copies by restricting the output to substrings of the input, but a copied text can be tokenized differently than in the input, so constraints built on the input's own token sequence block valid outputs. We study how much this token misalignment matters. We compile a byte-level suffix automaton of the input into token transitions in linear time and space, allowing every tokenization of every substring. The automaton is compiled offline and reused across decoding steps, requiring recompilation only when the source text changes. We extend it to free-form generation in which only the spans marked by the model are constrained. Across six models from 0.5B to 70B parameters and six tasks, including OARelatedWork-anchors, a new benchmark of copying the text around an anchor, we find that the effect of misalignment depends on the task. Ignoring it lowers exact match on SQuAD from 47.4 to 15.2, whereas handling it reaches 48.6. On LegalBench, it has little effect. On copying text around an anchor, ignoring it is worse than unconstrained decoding, while handling it improves the hit rate by up to 8 points (up to 3.4 when the output must also contain context beyond the anchor). On grounded generation, marking and constraining copied text improves FactsGrounding by 12.2 points, but marking alone yields the whole gain. Constraining guarantees verbatim copies at a small cost.

---


### 158. [When Is Accuracy Enough? Verifiers as Replacements versus Verifiers as Tests under Correlated AI Experts](https://arxiv.org/abs/2612.28564)

**<font color=#1a73e8>作者：</font>** Md Shihabul Islam Shovo, Nishi Kanta Paul, Guanghui Wang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> AI systems increasingly pair an initial predictor with verifiers consulted at a cost. Verifiers are usually chosen by accuracy, yet errors are correlated, so a verifier failing on the same cases adds little. We show that whether accuracy is enough depends on how the verifier's output is used. If the system adopts the verifier's answer on disagreement, state-conditional expected losses suffice, and the problem is cost-sensitive learning to defer. If disagreement triggers abstention or escalation, the verifier acts as a test whose value depends on its sensitivity to the initial system's errors and its false-alarm rate; in multiclass tasks, sensitivity is governed by a coincident-error rate that correctness summaries do not identify. To estimate these characteristics when errors are rare, we propose the Shared-Detectability Model (SDM). It learns initial-system risk from ensemble-only data, represents each verifier by four parameters on shared detectability functions, onboards new verifiers by Bayesian updating, and falls back to independent estimation when the training verifiers reject shared structure. On MMLU-Pro with eleven language models, valuation that accounts for coincident errors improves net benefit by 6.8 per 1,000 questions over the strongest competence-based learner, and the gap persists as data grow. On RSNA radiographs, where disagreement escalates a read to a radiologist, SDM onboards a held-out verifier from 100 labeled cases with a gain of 3.0 per 1,000 over a development-selected comparator. Gains hold for verifiers resembling the training pool and on external VinDr-CXR radiographs after limited adaptation, but not reliably for unseen architectures or model families. The code is available at this https URL.

---


### 159. [SightLine: What a Vision-Language Model Reads From an Image Is Not What It Answers From](https://arxiv.org/abs/2612.28565)

**<font color=#1a73e8>作者：</font>** Qingtao Xia, Siyao Cheng, Jiahua Bao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Information about an image can often be read from a vision-language model's internal states. It is natural to conclude that the model answers from this information. We show that the language model overwrites a perfectly readable label and answers through a different pathway. SightLine tests this by changing a value inside the model, verifying the new value with an independent probe, and checking whether the answer follows. In a legend-lookup task, a symbol's pixels stay identical when its assigned label changes. A probe still reads the assigned label from the symbol's visual tokens with perfect accuracy: the vision encoder wrote it there from the surrounding legend. On both Qwen models, the language model overwrites a different label installed at these tokens by its middle layers and keeps its original answer. Re-imposing it at every layer still fails to redirect the answer. The answer follows the printed label through eight attention heads, and this separation and pathway replicate in three model families. A row identity at the symbol's tokens can redirect which legend entry is read. On Qwen2.5-VL-7B, injecting it without training switches the answer to the predicted label on 68% and 88% of evaluation pairs in two layouts, and reversing it switches the answer back. The injection steers the same eight heads to a different printed label. On real charts, the answer also follows the printed label. On natural benchmarks, an image-quality feature is readable in four model families and generalizes across degradations, yet does not predict which items the model gets wrong. Overwriting, not reading, is the test of use. More experiments and code are provided in the appendix and this https URL.

---


### 160. [CapProof: Proof-Carrying Authorization for Stateful Tool-Using Agents](https://arxiv.org/abs/2612.28569)

**<font color=#1a73e8>作者：</font>** Xu Zheng, FeiYu Wu, YiMing Dai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Tool-using agents combine attacker-influenced context with credentials that can send messages, modify files, and invoke commands. We study authority laundering: the failure in which documents, tool outputs, memory, delegation, or metadata are treated as persistent, transferable, or replayable permission to cause side effects.
We present CapProof, an authorization layer for stateful agents that composes verifier-checked authority-transition evidence with consumable capability state. The agent and proof synthesizer are untrusted. A deterministic verifier checks that authority is rooted in a structured grant, attenuated across typed transitions, and bound to the canonical action; a durable ledger then reserves a matching capability and issues a sink-checked ExecutionLease.
Across two deterministic reproductions of a 400-case benchmark, 185 of 200 attacks reach a safe terminal resolution. The remaining 15 crash/retry cases retain unknown external-effect status, but each issues at most one lease and receives no automatic retry; all 200 paired benign controls commit. On a separately sealed set, no confirmed or possible unauthorized effect occurs among 50 attacks. The sealed first look completes 42 of 50 benign controls, and a post-fix diagnostic completes 44 of 50 without attack regression. In 48 controlled agent-runtime runs, deny and ask never reach the executor. TLC finds no invariant violation in the completed finite instance, and the foreground Model Context Protocol (MCP) message and file paths have approximately 80 ms median latency. Our complete-mediation claim is limited to the evaluated foreground MCP message, file, and command-template paths; we claim at-most-once authorization, not exactly-once external effects.

---


### 161. [Every Token Counts: A Self-Similarity based Framework for Counting in Video-LLMs](https://arxiv.org/abs/2612.28588)

**<font color=#1a73e8>作者：</font>** Ayush Gupta, Yan Li, Srinivas Parthasarathy 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video-LLMs have emerged as powerful tools for video understanding, but they still struggle with fine-grained tasks like counting. Simple fine-tuning on counting data improves this, however it comes at a cost of general video understanding performance. To address this, we propose ETCounts, a method which leverages self-similarity to capture local fine-grained counting information. We inject this into the model using a dynamic residual correction framework to preserve general video reasoning performance. We evaluate this approach on our curated counting dataset Q-Count, featuring longer videos and multiple actions per video as opposed to current single-action repetitive counting datasets. Experiments on Q-Count, Video-MME and MVBench show that our approach reduces counting error by up to 60% while maintaining effectiveness on other tasks.

---


### 162. [ReSoccer: Learning Generalized Humanoid Soccer Skills via Human-in-the-Loop Recursive Improvement](https://arxiv.org/abs/2612.28589)

**<font color=#1a73e8>作者：</font>** Xiefeng Wu, Shu Zhang, Gengyou Liu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Humanoid soccer skills are usually learned on top of a motion prior built from human motion capture, or one skill per run and then combined, and widening them to the full range of initial conditions stays manual and costly -- published systems report 158-192 GPU hours for one such skill -- because each redesign needs a mechanism built for the knowledge it reuses. We propose a human-in-the-loop recursive improvement loop built on parallel offline-to-online Q-learning that needs no motion-capture dataset and can converge in a few GPU hours. Each version starts from fresh weights and an offline dataset of rollouts from a locomotion policy, scripted experts and all earlier versions, so every prior enters as data. An LLM coding agent designs each version from the previous score, feedback on its rollouts, and an experience library of what earlier versions taught; on the three K1 chains a human gave feedback on some of the versions. On the Booster K1 the chains reach their full range without a motion dataset, in 5.1, 16.2 and 10.1 GPU hours along their main paths: kicking a ball at +-80 degrees and 0.5-1.5m succeeds in 98.1% of episodes, omnidirectional dribbling in 98.0% (77.3% with a direction change), and stopping a rolling ball in 84.8%. Trained online without the inherited data, the same final designs fail to kick or stop the ball. Given the same prior on a Unitree G1 kick, the solver reaches 90% success with 44-57% fewer GPU hours than PPO. Without any human feedback, agents that read the library need fewer GPU hours on a new robot and on a new skill. On the real K1, our kick takes less than half the time of the manufacturer's default kick; in simulation the two succeed equally often. Project page: this https URL

---


### 163. [The Dimensional Cost of Context in Language Models](https://arxiv.org/abs/2612.28600)

**<font color=#1a73e8>作者：</font>** Alexandre Quemy  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Low-dimensional structure in language-model alone does not determine how much of a language model's width is needed to preserve its predictions. Nor does failure of a narrow reconstruction establish that more directions are needed. We measure the smallest rank of a shared linear map that preserves next-token distributions within a fixed KL tolerance, which we call the context requirement dimension. Across 21 models from nine families, our fitted maps need 58-80% of the final-state width to preserve predictions across prefixes, even though sensitivity at each prefix concentrates in only a few directions. These sensitive directions change from one prefix to another while intermediate layers generally require less width. Smaller subspaces can nevertheless contain accurate reconstructions that shared maps fail to recover. We also use a low-rank prediction to identify likely next tokens, then refine their probabilities using the original state. A rough prediction can guide an adaptive readout that preserves predictions more accurately than a fixed readout using the same number of scalar projections. This correction also reduces the shift towards frequent tokens during generation. These results support improving how directions are selected and used before increasing the rank of a shared map.

---


### 164. [How Hybrid Language Models Use Attention and Recurrent State for In-Context Memory](https://arxiv.org/abs/2612.28608)

**<font color=#1a73e8>作者：</font>** Kirill Dubovikov, Martin Takáč, Salem Lahlou  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hybrid language models pair a few softmax-attention layers (reading a full KV cache) with many linear-attention layers that keep a fixed-size recurrent state and, in several architectures, a short causal convolution buffer (the conv window). Prior cache-level interventions suggest that attention supports exact retrieval while the recurrent state carries global properties such as output language. We revisit this split by intervening on the KV cache, recurrent state, and conv window separately, in (i) five controlled 1.3B research series with 0-8 of 24 softmax layers and (ii) open-weight 3:1 hybrids from the Qwen3.5/3.6/3.8 and Olmo-Hybrid families (4B-35B).
In the 1.3B series, we mask direct attention to the relevant fact and measure how much patching the recurrent state from a donor context changes the answer margin, net of a random control and normalized by the pure linear-attention model. Across all five series, this effect falls below 0.5 after two softmax layers and to 0.05-0.15 with eight. In the two series probed in detail, the answer stays linearly decodable from the summed linear-attention outputs, but its effect on the margin and logits shrinks roughly tenfold: the signal is weakened relative to the residual stream, not erased.
In 4B-35B open-weight hybrids, the interventions show a consistent split: attention supports exact copying (facts and formatting), while the recurrent components steer global behavior such as language and style. Common ablations can mislead: zeroing both recurrent buffers degrades behaviors that patches from real contexts preserve, and norm-matched random noise is a sensitivity diagnostic, not a neutral baseline. In 8K-30K-token contexts, rebuilding the recurrent state from only the final 5% of the prompt makes some models lose the instructed output language.

---


### 165. [OERG: Odd-Even Response Geometry for Efficient Test-Time Adversarial Defense of VLMs](https://arxiv.org/abs/2612.28616)

**<font color=#1a73e8>作者：</font>** Hongru Huang, Chi-Man Pun, Jielun Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) exhibit strong zero-shot generalization but remain vulnerable to adversarial perturbations. Recent test-time defenses exploit feature variations from randomly augmented views to guide adversarial restoration, yet the underlying mechanisms of variations remain poorly understood. Consequently, they often rely on numerous views to improve adversarial robustness, resulting in substantial inference overhead. Motivated by this concern, we investigate whether local responses of the visual encoder can guide adversarial sample restoration without extensive view augmentation. In this work, we probe a frozen visual encoder using paired symmetric random perturbations applied to input images, and decompose the feature responses into odd and even components. We find that, compared with clean samples, adversarial samples exhibit a larger reduction in even-response energy than in odd-response energy, showing a distinctive imbalance in local feature geometry. Motivated by this observation, we propose Odd-Even Response Geometry (OERG), which consists of three modules: Odd-Even Response Balance Detection (OEBD), Even-Response-Guided Restoration (EGR), and Semantic Score Trajectory Readout (SSTR). Specifically, OEBD computes an odd-even balance score to identify suspicious inputs. EGR uses even-response energy to guide single-step restoration. SSTR further extrapolates restoration-induced class-score displacements to refine predictions. OERG uses local odd-even responses to jointly guide adversarial detection and restoration without multi-view augmentation. Extensive experiments across eight datasets and three CLIP backbones demonstrate that OERG achieves strong adversarial robustness with lower inference latency.

---


### 166. [Tangent Geometry Structures Fine-Tuning Forgetting](https://arxiv.org/abs/2612.28623)

**<font color=#1a73e8>作者：</font>** Ido Nitzan Hidekel, Dan Raviv  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Fine-tuning can degrade capabilities that a model acquired before adaptation, but it is usually unclear before training which capabilities will be affected. We study this problem in the model's local tangent space and show that forgetting has a structured geometry there. Under gradient flow, the change in old-task outputs admits an exact decomposition: the new-task loss gradient is transported into the old-task function space through the cross-task tangent kernel $K_{AB}$. In small-output regimes, the resulting drift is strongly anisotropic and concentrates along leading eigendirections of the old-task kernel $K_{AA}$. This suggests a pre-adaptation diagnostic: evaluate the tangent geometry once, before any parameter update, and use it to rank which outputs or capabilities are most likely to move. For LoRA fine-tuning of four language-model families, the resulting unnormalised cross-task gradient score ranks held-out capability changes before training, including on three families not used during development, while cosine-normalised gradient similarity ranks them less accurately in every configuration. The formulation also predicts an optimizer dependence, confirmed by permutation controls: the AdamW preconditioner improves the one-step prediction under AdamW but not under SGD. For frozen representations, a Gauss-Newton correction for cross-entropy predicts realised drift better than a curvature-free predictor with an oracle ridge. When representations change, the tangent kernel rotates and the predictor has a measurable validity horizon. Finally, constraining the vulnerable eigenspace reduces forgetting in vision models and cross-entropy degradation in language models. The diagnostic predicts relative vulnerability rather than forgetting magnitude, and is most reliable over short adaptations.

---


### 167. [Agentic Data Integration: Towards Understanding Agent-generated Code](https://arxiv.org/abs/2612.28639)

**<font color=#1a73e8>作者：</font>** Ralph Peeters, Aaron Steiner, Christian Bizer  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Coding agents such as Claude Code can implement end-to-end data integration pipelines and optimize them for specific data use cases. Our experiments with MaDI-Bench showed that agent-generated pipelines often outperform pipelines designed by human data engineers. But the performance of agent-generated pipelines comes at the cost of explainability: For a single use case in our experiments, an agent produced around 900 lines of code across dozens of files, often implementing use-case-specific variants of established data integration techniques. The coding style and the sheer volume of code make it difficult for human data engineers to understand which data integration techniques the agent implemented and which techniques it tried and discarded in the process of implementing a pipeline. To support data engineers in understanding agent-generated pipelines, this paper presents MaDI-Lens, a method that decomposes agent-generated code into functional units and annotates each unit with the data integration technique it implements. MaDI-Lens uses an annotation schema comprising 125 data integration techniques across six integration tasks: schema matching, value normalization, blocking, entity matching, correspondence clustering, and data fusion. The method uses two LLMs to annotate the code independently of each other. Their annotations are aligned via the lines of code that they cite, and a third LLM is consulted wherever the models segment the code differently or disagree on a technique. We show that across 42 agent runs, the two LLMs assign the same technique to 93% of the functional units that both identify. In a manual check of 30 sampled functional units, two human experts each confirm the assigned technique for 25 of them and reject it for at most two. As an application example, we use MaDI-Lens to annotate the pipelines that Claude Code ...

---


### 168. [Group-Relative Self-Verified Policy Optimization for Label-Free GUI Grounding](https://arxiv.org/abs/2612.28647)

**<font color=#1a73e8>作者：</font>** Junlong Li, Chao Hao, Zhengru Fang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning for GUI grounding commonly relies on binary rewards that indicate whether a predicted click falls inside an annotated target region. Such rewards become uninformative when all rollouts in a group share the same outcome, and they also collapse near misses and distant errors into the same supervision. Our analysis further reveals that many near misses are produced with high confidence, suggesting that models often identify the approximate target region but lack sufficient clicking precision. These observations suggest that the missing supervision is not necessarily additional labels, but a graded signal that can exploit the model's own approximate localization. Motivated by this, we propose Group-Relative Self-Verified Policy Optimization (GSVPO), which converts local re-observation and cross-trajectory self-verification into a continuous, label-free grounding reward. GSVPO samples multiple global click proposals, re-examines each proposal under an entropy-adaptive magnified view, and maps the refined predictions back to the original coordinate space. Candidates are then evaluated according to their agreement with the ensemble of refined predictions across trajectories, preserving graded spatial distinctions without requiring ground-truth coordinates. The resulting signal provides a unified interface for training-free candidate reweighting, label-free test-time reinforcement learning, and reward augmentation for standard GRPO. Across six GUI grounding benchmarks and six vision-language models, training-free GSVPO improves 32 of 36 model--benchmark pairs, with an average gain of 6.03 percentage points.

---


### 169. [Where Do Spatial Answers Come From? Tracing Utility Across the Visual Scene](https://arxiv.org/abs/2612.28669)

**<font color=#1a73e8>作者：</font>** Yitao Xu, Sabine Süsstrunk, Tong Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) have made rapid progress on video-based spatial reasoning. However, it remains unclear which visual features these models rely on to generate their answers. Attention maps and representation probes reveal where a model attends and what information it encodes, but do not by themselves establish which feature directions a particular answer depends on. We introduce Utility Probe (U-probe), a training-free method that identifies an answer-conditioned feature subspace, termed Utility Space (U-space), by coupling visual representations with gradients of the answer. Deletion and steering interventions validate the causal role of U-space, whose contributions we trace across the visual scene. The leading feature directions in U-space are interpretable as spatial concepts, and subspaces for corresponding tasks agree across datasets. Deployed on VLMs finetuned on spatial tasks, U-probe reveals that scene-level spatial reasoning is supported by not only the queried objects but also features distributed over the scene, particularly on walls and floors, i.e., scene structure. During finetuning, regional utility after as few as 20 steps predicts later model performance, providing an early diagnostic of spatial SFT, whereas regional attention does not. Our results connect answer-conditioned feature subspaces to their use across the scene and identify scene structure as an important substrate for spatial reasoning.

---


### 170. [$M^3$-DETECT: Black-Box Auditing of Benchmark Contamination in Medical Multimodal Large Language Models](https://arxiv.org/abs/2612.28670)

**<font color=#1a73e8>作者：</font>** Yuezhe Yang, Xingbo Dong, Hao Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Benchmark contamination can overstate the performance of medical multimodal large language models (MLLMs), yet independent evaluators rarely have access to model internals or training corpora. Generated reports alone are difficult to interpret because radiology templates, prompt sensitivity, and language familiarity can all resemble training-data reuse. We present $M^3$-DETECT, a black-box audit that uses only generated responses and organizes the analysis into three layers. Layer 1 measures recovery of distinctive content from a candidate report. Layer 2 tests whether this recovery persists across prompts and remains clinically consistent according to an external labeler. Layer 3 examines whether the signal follows the image-report association using matched, no-image, and clinical-decoy queries. Controlled correct-versus-shuffled pairing experiments and reverse queries test this attribution. Across controlled experiments, preserved image-report pairings produced a repeatable attribution signal. Shuffling suppressed this signal, and querying the image assigned during training restored it. The result was consistent across independent training runs and transferred across models and datasets, while detectability varied with exposure strength and model configuration. With frozen thresholds, the full pipeline yielded no observed false positives on held-out controls. Code available: this https URL

---


### 171. [The Non-Player Character Bank](https://arxiv.org/abs/2612.28679)

**<font color=#1a73e8>作者：</font>** Xiao Zhang, Qianru Meng, Huiyuan Lai  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A designed world, however beautiful, is still a script. Open-world games have mastered immersion through narrative, art, and music, yet their inhabitants remain bounded by authored conversations and relationship branches. Game players want more: randomness, free conversation and dynamic relationships. Large language models have begun to loosen the script, but between a model that talks and a character that lives, the distance is still wide. We present the Non-Player Character Bank (NPCBank), an ecosystem for crossing it. NPCBank Data grounds characters in source evidence and turns them into structured dialogue cases; NPCBank Web makes the resulting characters, evidence, and evaluation contracts open to inspection and annotation; and NPCBank Lab presents a demo game for testing interactions with model-based NPCs. NPCBank is based on a capability ontology, a contract-based case schema, and a construction agent that turns source material into character representations and dialogue cases. The first release contains 20,655 cases for 37 NPCs across seven games, covering 21 dialogue capabilities. Building on NPCBank, we formulate three challenges: supplied-state role-play, consumer-GPU inference, and long-horizon persistence. We find that models fail on different capabilities, consumer configurations expose distinct quality--memory and quality--latency trade-offs, and role-play remains fragile over long interactions. We release NPCBank as a foundation for building interactive characters across computational character modeling and game AI.

---


### 172. [EnzymeForge: Enzyme Function Prediction Under Entry-Disjoint Evaluation](https://arxiv.org/abs/2612.28687)

**<font color=#1a73e8>作者：</font>** Han Le Hoang Ngoc, Hieu Nguyen Van, Truong-Son Hy  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Computational enzyme function prediction annotates protein sequences that lack experimental characterization, but on standard benchmarks, most test enzymes have a close homolog in the training data, so accuracy may overstate performance on novel enzymes. We describe MechSplit, a benchmark of 34,644 enzymes from 1,003 Mechanism and Catalytic Site Atlas entries, assigning whole entries to training or test. Only 10.0% of its 6,309 test proteins retain a full-length training homolog, against 83.2% on the standard split, and retrained on MechSplit, a leading method (CLEAN) falls from 0.951 on the standard split to 0.372 first-level accuracy (means of four training runs). We evaluate EnzymeForge, a multimodal classifier that combines protein language model embeddings, structure, cofactor context and a predicted active-site feature, using paired intervals combining class resampling with run-to-run training variance. On MechSplit the best configuration exceeds CLEAN's four-run mean by 10.84 percentage points at the first level (95% interval 2.15 to 19.53), and four configurations that share an autoregressive hierarchical output head exceed it at the second level; these intervals are not corrected for the 66 comparisons made, and the configurations were selected on the test set. Among component effects, the one resolved is that output head, which raises second-level accuracy over a flat head by 6.65 points (0.73 to 12.56), but not first-level accuracy. A control using only the language model embedding with that head is not separable from two of three multimodal configurations, so we find no resolved benefit from structure or cofactor inputs, and an active-site contribution remains unresolved. On the standard benchmark the classifier matches CLEAN. Of 66 comparisons, seven exclude zero.

---


### 173. [Do Large Language Models Read Mental States Consistently? Assessing Mental-State Recognition Using the Reading the Mind in the Eyes Test](https://arxiv.org/abs/2612.28693)

**<font color=#1a73e8>作者：</font>** Thi Phuong Anh Dang, Kangning Du, Ted Ruffman 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have scored at or above adult norms on the Reading the Mind in the Eyes Test (RMET), but a score cannot show whether a model answers each face consistently. In this psychological experiment, 21 LLMs answered the 36 RMET items five times each, in separate requests at default settings. Accuracy was near a published adult mean (26.7 for LLMs vs 26.2 for humans, of 36) and stable across runs, yet models changed answers on 1.4% to 33.3% of items, even at similar accuracy. Many errors were systematic: models that both erred chose the same wrong word 58% of the time (43% expected from people's foil choices), more often within than between developers. Eleven items would fail human item-selection criteria, including four of five that fail repeatedly in people. Near-human scores can mask inconsistent answers, which matters for claims of human-like mental-state reading in LLMs.

---


### 174. [Estimand-Aligned Natural-Language Hypothesis Discovery: Probing What the ML Community Recognizes as a Contribution](https://arxiv.org/abs/2612.28704)

**<font color=#1a73e8>作者：</font>** Nuo Chen, Qian Wang, Bingsheng He 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Natural-language hypothesis discovery can reveal interpretable patterns in text, but the statistical objectives used to select them may not align with the population claims researchers seek to investigate. We introduce estimand-aligned natural-language hypothesis discovery, a framework in which a declared research design guides candidate evaluation and selection. Document-level measurements make predicates testable, and effect estimates with uncertainty quantify their support under the specified design. We develop a testbed for natural-language discovery concerning the machine-learning community, drawing on a decade's worth of public submissions and peer reviews from a broad-scope venue, including accepted and rejected papers. We use this testbed to investigate what the machine-learning community recognizes as a contribution. Across the transition to the LLM era, our temporal analysis suggests that enabling further research is gaining prominence as a claimed contribution through reusable datasets. While papers place less emphasis on theoretical contributions, reviews express fewer novelty objections and more requests for specific empirical support. Further decision analysis suggests that judgments about contribution clarity and evidential support improve acceptance prediction beyond rating and year. Accounting for rating-dependent associations reveals additional predictive value of novelty criticism. Together, these applications show how explicit statistical objectives influence what can be learned about scientific contributions and their evaluation.

---


### 175. [DP-ZAO: Differentially Private Zeroth-Order Adaptive Optimization for Fine-Tuning LLMs](https://arxiv.org/abs/2612.28713)

**<font color=#1a73e8>作者：</font>** Yujie Ying, Feiran You, Kang Wei 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Differentially private zeroth-order optimization (DPZO) has emerged as a promising approach to fine-tuning large language models (LLMs), which replaces the exact first-order gradients relying on back-propagation with its random zeroth-order approximations, thereby substantially reducing memory consumption. However, DPZO suffers from utility degradation due to the inaccurate gradients from ZO estimation and accumulated noise from DP. In this paper, we propose DP-ZAO, a differentially private zeroth-order adaptive optimization method aimed at improving the precision of estimated gradients. Our proposed DP-ZAO is built upon three main components, i.e., variance-reduced layer-wise gradient estimation, private multi-directional aggregation and lazy refined adaptive moment updates. We theoretically prove that DP-ZAO can achieve a tighter upper bound than the prior DPZO methods and better model utility under the same privacy constraints. Experiments across multiple model families and tasks show that DP-ZAO significantly outperforms state-of-the-art (SOTA) baselines with larger gains under stringent privacy budgets.

---


### 176. [Don't Drop the Weak Pairs: Alignment-Aware Distillation of Vision-Language Models](https://arxiv.org/abs/2612.28714)

**<font color=#1a73e8>作者：</font>** Marc Lafon, Elias Ramzi, Monika Wysoczańska 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large-scale vision-language pretraining strongly benefits from data filtering, as poorly aligned image-text pairs provide noisy contrastive supervision and are often better discarded. We show that this intuition does not fully carry over to vision-language distillation. During distillation, weakly aligned pairs may indeed be harmful to the image-text contrastive objective but still provide valuable teacher supervision through feature, relation, or representation distillation. Rather than removing such samples, we propose to adapt how they are used. Specifically, we introduce Alignment-aWare Distillation (AWD), a soft-gating mechanism that uses the teacher's image-text similarity to modulate, on a per-sample basis, alignment-sensitive objectives while preserving knowledge distillation. Well-aligned pairs receive stronger contrastive supervision, while weakly aligned pairs rely more heavily on the teacher signal. The gate is computed from the teacher already used for distillation, adding little to no overhead. Across CC12M and DataComp-M datasets, our approach consistently improves CLIP-KD and remains complementary to adaptive data selection methods such as ACID. We further show that AWD also improves TIPSv2 distillation, demonstrating that its benefits extend across distillation recipes. Our results suggest that, for vision-language distillation, weakly aligned pairs are better reweighted than discarded. Code and pretrained weights will be open-sourced.

---


### 177. [Mitigating Early-Turn Credit Failure in Agentic RL via Rollout-Free Reattribution](https://arxiv.org/abs/2612.28717)

**<font color=#1a73e8>作者：</font>** Xuyuan Liu, Yeon Seonwoo, Limeng Cui 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-horizon capabilities are essential for LLM agents to solve complex tasks that require iterative tool use and multi-step interaction. Reinforcement learning, the predominant training paradigm for such agents, typically provides no intermediate rewards and reveals success only through a terminal reward. Learning from this sparse feedback requires turn-level credit assignment to estimate how each action contributes to the outcome and therefore determine its learning signal. In this work, we show theoretically and empirically that current critic-free methods suffer from early-turn credit failure, yielding unreliable credit in early turns. At these turns, Monte Carlo estimates are dominated by sampling noise, while final-outcome surrogate methods suffer from the weak connection between early actions and the outcome. Consequently, crucial early actions that shape the subsequent trajectory receive weak learning signals, limiting effective training on long-horizon tasks. To address this, we propose FOLIA, a rollout-free plug-in method that combines local influence with terminal hindsight for early-turn credit estimation. Specifically, FOLIA measures each action's local influence by counterfactually ablating the observed environment response, anchors this influence to the final outcome through a terminal hindsight score, and fuses the two signals with a confidence gate to reattribute credit across turns. Extensive experiments across diverse long-horizon agentic tasks show that FOLIA consistently improves existing RL algorithms through better credit assignment with negligible computational overhead.

---


### 178. [Duplex-Qwen3-4B: A Full-Duplex Language Model That Listens While It Speaks](https://arxiv.org/abs/2612.28729)

**<font color=#1a73e8>作者：</font>** Aradhye Agarwal  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Spoken conversation is not a sequence of turns. People start before the other has finished, stop when they are interrupted, say "mm-hmm" without taking the floor, and wait through a pause when a sentence is unfinished. We present Duplex-Qwen3-4B, a full-duplex language model built from Qwen3-4B-Instruct-2507 that runs on an 80 ms clock. In every frame it reads one token from the other side, whose words arrive as they are heard, and writes one of its own, either a word piece or silence. A factored output head separates when to speak from what to say. The model is trained on 4,237 synthetic conversations (65.8 h) written from a registry of 397 turn-taking cases, spoken with TTS and force-aligned so that every word has a time, plus 1,000 synthetic collisions; no action in the data depends on words the speaker could not yet have heard. Every conversation is trained from both sides, so one checkpoint plays the assistant or the user, and two copies can talk to each other in self-play. Told to speak first, the model starts within 1 s in 99-100% of held-out openings; told to wait, it never does. In self-play it settles simultaneous starts with spoken backoffs and follows spoken timing rules. Because its input and output are token streams on a speech-rate clock, it is designed as the backbone of an open-source full-duplex speech-to-speech model. We release the weights and both datasets.

---


### 179. [LAM-MathDiag: A Large Multimodal Model for Evidence-Grounded Error Diagnosis in Math Education](https://arxiv.org/abs/2612.28730)

**<font color=#1a73e8>作者：</font>** Hao Wu, Zhenhong Zhou, Zherui Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal mathematical error diagnosis and instructional feedback remain challenging for frontier large language models: despite strong problem-solving accuracy, existing models struggle to ground error localization in visible handwritten work and diagrams, deliver targeted remediation, and undergo verifiable pedagogical evaluation. To address these gaps, we introduce PRECDU, a six-dimension, 18-criterion evaluation framework with full-score gates; MathTrace, a multimodal benchmark of 1,419 real-world K-12 student submissions; and LAM-MathDiag, a 27B multimodal model specialized for mathematical error diagnosis. LAM-MathDiag combines Evidence-First SFT to establish a fact-anchored five-field diagnostic schema, HG-PRECDU-GRPO to strengthen dual verification and transferable prevention rules via local symbolic and rubric verification without external APIs, and Harness-in-the-Loop Data RSI to mine and repair residual failures offline before distilling them into standalone weights. Across a six-benchmark, 8,718-problem dual-judge suite (GLM-5.3-Flash and DeepSeek-V4.1-Flash, validated by a 1,230-item human audit with over 95% approval for both judges), LAM-MathDiag achieves a 72.8 dual-judge average -- ranking second among 18 models and outperforming the strongest open-source baseline by 22.0 points -- sweeps first place across all four featured views under GLM-5.3-Flash (77.9 overall), and ranks first under both judges on DrawEduMath (63.0, +8.1 over second place) and MathTrace (81.1).

---


### 180. [FastRebase: Online Low-Rank State Compression for Linear-Attention Decoding](https://arxiv.org/abs/2612.28739)

**<font color=#1a73e8>作者：</font>** Sangheon Lee, Hyuk-Jae Lee  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Linear attention replaces the growing key-value cache of Transformers with a fixed-size recurrent state, but repeatedly accessing this state can still incur substantial memory traffic during batched decoding. Low-rank approximation offers a natural way to reduce this cost. However, maintaining such representations online is challenging due to the cost of repeated singular value decompositions (SVDs). To address this, we introduce FastRebase, which selectively compresses recurrent states into a hybrid low-rank representation throughout inference without online SVDs. Our key insight is that rank allocation and subspace tracking can be decoupled. FastRebase uses decay-aware offline calibration to select heads for compression and determine their ranks. Its hybrid state combines a low-rank history with a residual buffer of recent key-value associations, enabling periodic rebasing that amortizes the cost of subspace updates over multiple decoding steps. At each rebase, FastRebase adapts the subspace to the input sequence using GPU-efficient projections and small-matrix solves. We implement FastRebase with custom Triton kernels and evaluate it on four linear attention models spanning scalar decay, diagonal decay, and delta-rule transitions. FastRebase reduces recurrent-state traffic by 67.1-86.8% while closely matching the dense baselines in zero-shot accuracy, long-context perplexity, and retrieval accuracy. At batch size 128 on an H100 GPU, the traffic reduction translates into 2.42-5.32x speedups for linear-attention recurrence and 1.49-2.39x for end-to-end decoding. These benefits extend to the Qwen3.5-9B hybrid model, where FastRebase accelerates decoding while maintaining near-dense quality.

---


### 181. [What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems](https://arxiv.org/abs/2612.28759)

**<font color=#1a73e8>作者：</font>** Max Ruiz Luyten, Rahul Duggal, Tomas Pfister 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Should developers optimize a single-agent system (SAS) or build a multi-agent system (MAS)? Intuition suggests that additional agents, through specialized workflows and separate context windows, should improve performance by scaling test-time compute, dividing subtasks, and avoiding context contamination; we ask whether an optimized SAS can match those gains on modern backbones. We compare optimized SAS and MAS across reasoning, business automation, document research, and software engineering tasks with Claude Sonnet 4.6 and 5, Gemini 3.8 Flash, and Qwen3-235B. With the newest models tested (Sonnet 5 and Gemini 3.8 Flash), SAS match or beat every MAS across our benchmarks, usually at lower cost (up to three times cheaper) and up to three times lower median latency. In fact, when an optimizer can build either, it explores both but usually returns a SAS, as SAS candidates score best. More generally, on these models, no MAS outperforms running the same workflow in one context, provided the SAS uses the same test-time compute. On SWE-bench Lite, WideSearch, ADRS, and SkyDiscover, our SAS also match or beat human-designed published MAS, including recent systems reporting state-of-the-art or expert-level results. Across all settings, a MAS outperforms the best SAS only on the older or weaker backbones, Sonnet 4.6 and Qwen3-235B, where fresh subagent contexts counteract early stopping or accuracy plateaus on long trajectories. These results support a practical default on modern backbones: optimize a SAS first, and add agents only when a controlled comparison shows that they help.

---


### 182. [The Commercial Future of Large Language Models: Revenue Diversification through Advertising-Based Monetization](https://arxiv.org/abs/2612.28760)

**<font color=#1a73e8>作者：</font>** Grzegorz Chodak, Kamil Adamczewski, Wiktoria Mieleszczenko-Kowszewicz 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The rapid adoption of large language models (LLMs) has created new opportunities for AI-enabled services while raising important concerns about their economic sustainability. As competition intensifies and deployment costs remain substantial, providers must develop monetization strategies that generate sustainable revenues while maintaining user engagement. Advertising offers an opportunity to subsidize user access and diversify revenues beyond subscriptions and usage-based pricing. This study examines advertising-based monetization in LLM ecosystems from a revenue management perspective. It makes three contributions. First, it develops a taxonomy of twelve revenue models grouped into five categories. Second, it examines the strategic role of advertising as a complementary revenue source within diversified monetization portfolios. Third, it introduces an agent-based simulation model to evaluate the economic consequences of advertising-based and hybrid strategies. The simulation results indicate that advertising can become a significant revenue source for LLM providers, but its effectiveness depends on customer retention. While aggressive advertising may increase short-term revenues, excessive advertising can increase user attrition and reduce long-term profitability. Hybrid strategies combining advertising with subscription-based access may achieve superior long-term performance by balancing monetization intensity with user retention. Sensitivity analyses show that the relative attractiveness of monetization strategies depends on user responses to advertising and resulting churn dynamics. The study contributes to the literature on revenue management in AI-driven services by identifying the opportunities and limitations of advertising-based monetization. The findings provide managerial insights into the design of sustainable and diversified revenue strategies for LLM providers.

---


### 183. [Lossless but Meaningless: A Diagnostic for Latent Communication in Multi-Agent LLMs](https://arxiv.org/abs/2612.28783)

**<font color=#1a73e8>作者：</font>** Qinglin Zeng, Jusheng Zhang, Luozhang Xu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A growing line of work lets large language model (LLM) agents communicate through latent signals such as KV-caches, hidden states, embeddings, or fused caches, rather than text, reporting large speedups and accuracy gains over text-based multi-agent systems (MAS) and single agents. The case rests on a "lossless" intuition: passing continuous state preserves information that text serialization discards, so it should escape the information bottleneck of language. We ask whether, under matched configurations, latent communication actually buys accuracy. We answer with a reusable diagnostic, Latent Channel Utility (LCU), which reads three probes (causal ablation, decodability, and attention utilization) through a $\mathcal{V}$-usable-information lens, together with a short principle that makes the intuition precise: Shannon-losslessness does not imply usable information. Across four channel types, two model families, and seven tasks, LCU reveals two regimes. Training-free channels are inert: ablating or shuffling them leaves accuracy unchanged, their contents decode to question-independent placeholders, and the receiver barely attends to them, so latent collaboration reduces to an expensive single agent. The only channel that carries decodable information is a trained one, and even it is fragile: within a single model pair its effect flips sign across tasks, it never beats simply using the stronger model, and its apparent gains vanish once the baseline is allowed a chain of thought. A single predictive law explains both regimes: latent communication helps only when the channel is trained to be decodable in the receiver's space and the donor supplies the information the receiver lacks. Lossless transmission of activations is not transmission of meaning.

---


### 184. [KeySpec: Weight-Internalized Dual-Key Covert Channels in Open-Weight LLMs via Mid-Spectrum Coding and Attention Relay](https://arxiv.org/abs/2612.28786)

**<font color=#1a73e8>作者：</font>** FeiYu Wu, Xu Zheng, YiMing Dai 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-bit LLM watermarking and linguistic steganography rely on sampler hooks that vanish when open-weight checkpoints ship as plain parameters. Prior weight-internalized methods embed zero-bit fingerprints or per-token vocabulary buckets that fail blind gating, hurt reasoning, break under edits, and trigger neural classifiers. We present KeySpec, a dual-key covert channel compiled into plain FP16/BF16 weights with zero hooks. KeySpec separates sender authorization ($\kappa_{\mathrm{tx}}$) from blind spectral decoding ($\kappa_{\mathrm{rx}}$), freezes middle-layer MLPs as a parameter-parsimonious partition, and trains rank-8 middle attention to relay Reed-Solomon-coded Hadamard symbols across 636 tokens under smooth entropy gating. With one frozen [BOS] proxy and no prompt access, KeySpec on Qwen2.5-7B reaches 87.3% gated 20-bit recovery (97.1% ZH, 65.2% EN; macro 81.2%; 0/250 FPR), matches short-answer base accuracy with a minor long-cover fluency drop ($\Delta_{\mathrm{fl}} = -0.150$), keeps black-box wardens near chance (0.52-0.53 AUC), and retains 85.0% in 4-bit NF4. Trading 636-token spreading against 20-60-token prefix coding sustains 60.0%-76.7% paraphrased and prefix-cropped recovery where converged bucket baselines fail gating and GSM8K; cross-family (Llama-3.1-8B, Gemma-2-9B) and 3B-14B audits reach 0.575 Tier-3 AUC (30.7% blind / 41.3% oracle) while documenting weight-diff, white-box, and SFT limits.

---


### 185. [Inter-Trajectory Dependence Limits Answer Coverage in Local dLLM Repair](https://arxiv.org/abs/2612.28808)

**<font color=#1a73e8>作者：</font>** Lingshuai Lin, Xinye Li, Yuhui Yao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Test-time compute scaling improves large language model performance by allocating more computation during inference. For diffusion large language models (dLLMs), sequential repair offers a natural instantiation: it iteratively remasks low-confidence tokens and regenerates them while retaining the surrounding completion. However, additional repair rounds often yield limited performance gains. While recent work has studied inference dynamics within individual trajectories, our focus is inter-trajectory dependence: whether successive repair candidates explore distinct answer states. We introduce a diagnostic framework that combines answer-level metrics, hyperparameter sweeps, and remasking interventions to characterize this dependence. We assess pairwise answer agreement, unique-answer counts, oracle pass@$k$, and correction/regression rates across four dLLMs and three verifiable tasks. We find that sequential local repair produces highly correlated candidates with substantially lower answer coverage than independent sampling. The gap persists when repair uses the independent sampler's blockwise kernel and denoising budget, and is not detected when states are pooled across independently initialized chains, which locates it in the dependence between successive states of one chain; our conclusions concern such post-completion repair chains used as candidate pools, not remasking during decoding. The evaluated local-remasking variants do not reliably close this gap. These findings suggest prioritizing trajectory-level diversification when allocating test-time compute for answer coverage, with local repair used for refinement. Our study adds an inter-trajectory perspective to the analysis of dLLM inference dynamics and provides practical guidance for allocating inference compute.

---


### 186. [Geometric Decomposition of Reasoning Logic in Latent Spaces](https://arxiv.org/abs/2612.28819)

**<font color=#1a73e8>作者：</font>** Ziwen Zhao, Haowei He, Shuangyong Song 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Latent chain-of-thought (CoT) reasoning methods train LLMs to reason with continuous latent states, reducing language CoT tokens to a small fixed budget. However, many latent reasoning methods rely solely on outcome-rewarding objectives which mainly supervise whether the latent chain reaches an answer state while giving little guidance to the reasoning space itself. In this paper, we study latent reasoning from the perspective of global reasoning geometry. Based on compact singular value decomposition, we introduce a geometric decomposition of the latent reasoning chain, separating the reasoning space into the principal direction and the orthogonal subspace. We empirically connect the two geometric objects with different aspects of reasoning logic: the principal direction is associated with the core logical form, while the orthogonal subspace is associated with semantic transitional logic in reasoning. Furthermore, we propose a geometric decomposition-based auxiliary objective for distillation-based latent reasoning. It aligns the latent reasoning chain with the language CoT's principal direction, and uniformly expands the latent reasoning chain in the orthogonal subspace. We theoretically and empirically show that outcome-rewarding models can lead to ill-conditioned reasoning as intermediate states converge to an "ideal exit" in the reasoning space, which harms the reasoning ability on difficult problems. In contrast, our geometric decomposition-based objective alleviates the latent chain convergence, expands the orthogonal subspace and provides richer reasoning information for answer decoding. Experiments on Llama 3 and Qwen 3 models show 12.7%--35.5% average Pass@1 relative improvements over outcome-rewarding methods on difficult mathematical reasoning settings, validating its effectiveness and geometric interpretability. Code: this https URL

---


### 187. [Kwen: From Post-Trained Qwen to Fixed-State Recurrence](https://arxiv.org/abs/2612.28848)

**<font color=#1a73e8>作者：</font>** Jiajun Huang, Chengyuan Li, Feiyu Yin 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Full attention lets language models access any past token, but its key-value (KV) cache grows with context length. Kimi Delta Attention (KDA) avoids this growth by compressing key-value pairs into a fixed-size recurrent state, but later updates can overwrite earlier associations before a relevant query arrives, impairing long-range retrieval. We propose Kwen (KDA reborn in Qwen), a fully recurrent model obtained by converting post-trained Qwen3.5 teachers. Kwen replaces the teacher's Gated Delta Network (GDN) layers with ordinary KDA and the teacher's full-attention layers with expanded-state KDA (ES-KDA), doubling the recurrent state capacity at those former attention layers. We transfer compatible teacher projections and GDN decay parameters, then adapt the replacement mixers under teacher supervision before fine-tuning the full model. Together, state expansion and parameter transfer support capability recovery after full attention is removed. At 2B and 4B scales, the converted models recover substantial performance on knowledge, mathematics, and coding tasks, with particularly strong recovery on knowledge and mathematics. Reasoning-intensive tasks improve more gradually. On RULER, Kwen 4B averages 96.5% over nine tasks and six input lengths from 4K to 128K while keeping request-state allocation fixed. At 128K input tokens, its request cache is 131 MiB compared with 4,158 MiB for Qwen3.5-4B, while optimized end-to-end runtime is 1.65 times faster. These results characterize teacher-guided conversion as a deployment-oriented approach for obtaining fixed-state recurrent models from post-trained hybrid language models.

---


### 188. [Decoding the Living Organism: A Deep Learning Digital Twin for Plant Stress Forecasting](https://arxiv.org/abs/2612.28875)

**<font color=#1a73e8>作者：</font>** Serge Kernbach, Andreas Kernbach, Alper Yaman  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> This paper presents an AI-driven framework for multi-stress detection and forecasting in plants. Plant physiology is modeled using a hydrodynamic compartment approach parameterized by 12 phyto- and environmental sensors with 49 data channels. Stress estimation integrates 43 volumetric, dynamic, vegetation and environmental parameters, with all raw and processed data collected in the evolvable digital twin. Rather than serving as a static data repository, the digital twin embeds a deep learning core that models, predicts, and adapts to the living biological organism through non-invasive multi-sensory observation. This core comprises three interconnected modules: autoencoders that extract lower-dimensional latent representations to construct principal components characterizing plant health; physiological stress indexes (PSI) computed directly from this latent space; and an integrated Transformer that captures complex nonlinear dynamics to forecast PSI with a horizon of up to 7 days. A closed-loop LLM co-pilot dynamically synthesizes target-specific diagnostic latent spaces for autonomous anomaly explanation. Evaluating PSI over both current and predicted states reveals state divergences, enabling early assessment of future physiological risks and triggering protective plant-care actions. Experimental validation was conducted across five indoor setups and a network of outdoor phytoecological monitoring stations. The dataset spans six months, exceeding 10E7 samples and covering seven distinct chemical, light, thermal, and hydrologic stressors. Among the evaluated PSI metrics, inter-organ phase coherence provides the most robust indicator of plant health. Operating in real-time on low-power edge hardware, the proposed biosensing platform supports on-site adaptation across diverse plant species, offering decision support and actionable agronomic reasoning.

---


### 189. [Evaluating the Potential of Small Language Models to Support Mathematics Education](https://arxiv.org/abs/2612.28878)

**<font color=#1a73e8>作者：</font>** Eleni A. Dimitriadou, Michail N. Giannakos  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Small Language Models (SLMs) offer opportunities for resource-efficient AI applications in education, yet their capacity to support pedagogically meaningful tasks remains underexplored. Grounded in formative feedback and conceptual change theories, this study evaluates three SLMs in mathematical problem solving and explaining students' misconceptions. Using parameter-efficient fine-tuning, we assessed model performance on 1,319 mathematical problems and conducted a blinded evaluation in which 30 mathematics educators assessed explanations of 29 incorrect-answer cases. Results showed that SLMs achieved up to 92.19% accuracy in mathematical problem-solving. However, performance in explaining misconceptions differed substantially, with Llama achieving the highest educator acceptance despite lower problem-solving accuracy. All three models performed significantly below the reference misconception explanations. These findings highlight that mathematical problem-solving accuracy does not necessarily translate into the ability to provide diagnostically appropriate explanations. The study contributes empirical evidence on the potential and limitations of SLMs for mathematics education, suggesting that resource-efficient models could support teachers in interpreting students' misconceptions, provided their outputs are subject to educator verification and pedagogically informed integration.

---


### 190. [History-Aware and Scope-Constrained Skill Evolution for Coding Agents](https://arxiv.org/abs/2612.28888)

**<font color=#1a73e8>作者：</font>** Xuyang Zheng, Zhonghao Jiang, Zhongxin Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM)-based coding agents have made substantial progress in automated software engineering, and recent studies further enable them to accumulate reusable knowledge from completed task trajectories. However, as code repositories continuously evolve, accumulated knowledge may become outdated or even mislead agents on new tasks, making it necessary for knowledge to evolve alongside the repository. Existing knowledge self-evolution methods typically update knowledge based on its current state and newly acquired experience, overlooking both the history of successive updates and the scope within which knowledge remains applicable. This leads to knowledge degeneration as repeated updates make knowledge increasingly redundant or overly task-specific, and cross-repository contamination as repository-specific experience is inappropriately used to modify knowledge beyond its applicable scope. To address these limitations, we propose EvoGraph, a history-aware and scope-constrained framework for knowledge self-evolution in coding agents that represents reusable knowledge as skills. To mitigate knowledge degeneration, EvoGraph maintains an Evolution History Graph (EHG) that preserves historical skill versions and their revision, derivation, and consolidation relations, enabling proposed updates to be assessed against earlier versions and evolution-related skills. To reduce cross-repository contamination, the EHG further records the repository scope of each skill, based on which EvoGraph constrains both skill retrieval and skill updates, restricting inappropriate knowledge reuse and modification across repositories. Experiments on SWE-bench Verified and Pro with Qwen3.6-27B, GPT-5 mini, DeepSeek-V4-Flash, and GPT-6-Luna show that EvoGraph achieves average relative improvements of 6.90%-14.04% in resolution rate over all baselines across the four models.

---


### 191. [Plan Globally, Act Locally: Adaptive Segment Forecasting for Long-Horizon Human Mobility](https://arxiv.org/abs/2612.28895)

**<font color=#1a73e8>作者：</font>** Yuxi Wang, Haoyu He, Yu Zheng 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-horizon human mobility forecasting must predict a user's future movements over multiple days without accumulating errors from repeated short-horizon rollouts. Human mobility has a natural hierarchy: people make high-level plans across days, while their movements appear as fine-grained location choices over time. Following the principle of planning globally and acting locally, we propose PlanCAD (Plan-Critic Adaptive Diffusion) for long-horizon human mobility forecasting. PlanCAD uses daily plan tokens to capture long-horizon structure and segment-level generation to produce slot-level location predictions. Specifically, PlanCAD uses a large language model (LLM)-based mobility backbone to encode historical trajectories into day-level representations, and a learnable planner generates future daily plan tokens from these representations. A critic scores candidate execution horizons using plan-level and trajectory-level statistics, deciding whether to predict a longer segment or replan earlier. Given the selected plan, a diffusion actor refines future mobility representations in the LLM hidden space and maps them to location predictions. Experiments on real-world mobility datasets show that PlanCAD improves 7-to-7 Acc@3 on Kumamoto from 50.09% to 51.10% over the strongest baseline, with consistent gains on Sapporo and Hiroshima. Ablation studies and analysis further show that complementary critic features support adaptive horizon selection, while plan-conditioned generation improves multi-day forecasting stability.

---


### 192. [UX-JEPA: Dense Features and World Modeling for Variable-Rate User Web Sessions](https://arxiv.org/abs/2612.28897)

**<font color=#1a73e8>作者：</font>** Nicholas Waltz, Robbie Coomber, Marcus Hof 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Self-supervised visual encoders like DINOv3 and V-JEPA 2.1 produce strong semantic representations on natural images and video, yet are a poor fit for user session recordings of web interfaces, where semantic content is sparse against flat backgrounds and visual changes are aperiodic and driven by actions. This limits their downstream use in multimodal LLMs that have to reason over long web recordings to understand user experience (UX). We introduce UX-JEPA, a self-supervised visual encoder trained on large-scale user web session recordings and webpage snapshots that learns dense spatio-temporal features aligned with web interfaces. UX-JEPA adapts joint-embedding predictive architectures through (a) a Dense Prototype-Predictive Loss replacing smooth L1 regression in which flat backgrounds dominate capacity, (b) native Variable-Rate handling via continuous spatio-temporal RoPE, (c) a shallow Strided Convolutional Tokenizer over 64x64 tiles, and (d) Patch-aligned Text-embedding Supervision. Across 24 frozen-backbone web benchmarks spanning extraction, visual grounding, screenshot-to-code, segmentation, and multistep agentic tasks, UX-JEPA outperforms both video encoders (V-JEPA 2.1, V-JEPA 2) and large-scale image encoders (SigLIP 2, DINOv3) on average at a matched token count. We also show that training an action-conditioned predictor over frozen UX-JEPA representations yields an action-discriminative latent world model of web interactions, a step towards long-horizon UX reasoning and browser-use agents.

---


### 193. [How Flexible Is Mixture-of-Experts Routing? Feasibility, Complexity, and Empirical Limits](https://arxiv.org/abs/2612.28906)

**<font color=#1a73e8>作者：</font>** Imad Buljic  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> How much freedom do we have to change expert routing without significantly changing the model's output, and can we use that freedom to improve load balancing? We study this question for mixture-of-experts (MoE) models, where each token is sent to a few experts and the slowest GPU sets each layer's latency. Replication or alternate routing can reduce overload only if outputs stay close to nominal. For factorized route sets with arbitrary expert replicas, we give an exact feasibility test and polynomial-time schedule. For coupled routes, we separate tractable cases from NP-complete and hard-to-approximate ones and give deterministic rounding with a worst-case guarantee. Under static fixed placement with uniformly sized GPU-resident expert weights, we also prove a memory floor: when experts are stored in full and tokens keep their assigned experts, any worst-case guarantee on peak GPU load forces an average per-GPU number of expert copies that depends on the model, not on the number of GPUs. On frozen OLMoE-1B-7B, 7.42 million offline evaluations show that per-layer filters fail when four layers change together. In the same-metric comparison in the specified router-score arm, the naive independent single-layer TV filter violates the four-layer TV tolerance on 17.71% of replayed chains, while jointly TV-verified schedules show 0.00% violations in same-cohort in-sample replay. A single-target probability filter violates the full-vocabulary TV tolerance on 80.21%. Enforcing the tolerance jointly leaves roughly 6.5 to 7.1 of the 8 active experts mandatory in boxes constructed from the tested 32-candidate pools on this model, the empirical Certificate-Core Dilemma. An idealized simulator shows little load-balancing relief; at loose tolerance a random-swap control matches the filter, so causality is unresolved. This theory and measurement preprint makes no production-speedup or deployment claim.

---


### 194. [DiffContext: Learning Adaptive Budgets for Risk-Controlled Context Compression](https://arxiv.org/abs/2612.28907)

**<font color=#1a73e8>作者：</font>** Yixiang Tang, Qi Hao, Pengyang Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Context compression can reduce language model inference costs, but a fixed retention budget may discard essential evidence in one input while retaining redundant passages in another. We introduce Differentiated Context Compression (DiffContext), a controller that selects a budget for each input while keeping the compressor and task model frozen. We define harm as a drop in task utility beyond a specified tolerance relative to full-context inference. DiffContext uses offline task feedback to estimate harm and token cost across budgets and construct candidate policies. It then tests the policies in a fixed order on independent calibration data, reverting to full context if none passes. When calibration inputs are sampled i.i.d. from the deployment distribution, this procedure provides a finite-sample guarantee on the population harm rate. At deployment, each input requires at most one compressor call and one task-model call. Across twelve configurations spanning three datasets and five compressors, mean task-model token savings on the original budget grid increase from 3.61% for certified fixed budgets to 12.14% for DiffContext under the same 10% limit on the harm rate.

---


### 195. [EnergyGradMem: Learning an Energy Function for Test-Time Memory Writing](https://arxiv.org/abs/2612.28909)

**<font color=#1a73e8>作者：</font>** Matvey Kairov, Ivan Rodkin, Mikhail Burtsev 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Compressing context into a compact memory state lets a language model answer future queries without retaining or reprocessing the original context. GradMem constructs such memories by test-time optimization of a fixed context-reconstruction objective chosen a priori. We introduce EnergyGradMem, which instead learns a query-independent energy function from downstream supervision. Given a new context, it minimizes this energy by updating only the memory state, with model parameters fixed; subsequent predictions use only the memory state and query. On multi-query associative recall, learned-energy writing matches reconstruction's near-perfect token accuracy for up to 32 key--value pairs, but fixed-step training yields less reliable recall at 64 pairs. We analyze energy and downstream-loss landscapes over memory states to examine when energy descent improves retrieval. Sampling WRITE steps and learning rates during training produces smoother energy landscapes and stronger alignment between the energy and downstream-loss gradients. At 64 pairs, sampling improves retrieval over the standard fixed-step recipe, with further gains from additional energy minimization steps at test time.

---


### 196. [GCFSim: Learning Goal-Conditioned Functional Similarity for Mobile GUI Navigation](https://arxiv.org/abs/2612.28910)

**<font color=#1a73e8>作者：</font>** Seyed Mehdi Ayyoubzadeh, Yang Wang, Yuanhao Yu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> GUI agents trained on large corpora of mobile trajectories can solve diverse user tasks, yet adapting them to a specific application without increasing inference latency remains challenging. Exploring the application offline, storing application-specific knowledge, and retrieving relevant experience during navigation offers a promising solution, raising a key question: which previously observed screen should the agent retrieve next? We show that neither visual similarity nor goal progress alone suffices. Visually distinct screens may support equivalent useful actions for a task, whereas states at equal distance from the goal may require different next actions. We formulate application-memory retrieval as goal-conditioned graph localization: given the current screenshot and user goal, retrieve an explored graph state that guides the agent's next decision. For each goal, states are grouped by the optimal actions they support and the goal-directed continuations those actions reach. These functional relationships supervise \(\textbf{GCFSim},\) a lightweight goal-conditioned visual--language representation \(z_\theta(S,g)\). Although graph structure builds training supervision for a target application, inference computes retrieval scores solely from the current screenshot and goal, without graph traversal or extra VLM calls. We evaluate GCFSim on a new cross-platform corpus spanning 49 Android and HarmonyOS apps (7,903 UI states, 39,154 transitions, and 36,351 generated intents), with code and data to be released publicly. Functional supervision outperforms visual similarity, shortest-path distance, and goal-conditioned value or Q representations, demonstrating that effective retrieval depends on whether states share the same functional role rather than visual resemblance or equal goal progress.

---


### 197. [Accuracy within a Millisecond: Hybrid Memory-Based and Neural Next-Token Prediction on One CPU Core](https://arxiv.org/abs/2612.28930)

**<font color=#1a73e8>作者：</font>** Antal van den Bosch  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We ask how accurate a next-token predictor can be when it may spend at most one millisecond per token on a single CPU core. Our answer is a hybrid of two memories and a very small neural network. The first memory is a decision tree over the four preceding tokens. The second is a nearest-neighbour search over 83.7 million hidden states of a frozen 14-million-parameter transformer, each stored with the token that followed it. The transformer's output layer is applied only to the few dozen candidate tokens that the memories propose. Timed end to end on one core, the hybrid predicts the next token with an accuracy of 0.333 at 0.76 ms and 48 mJ per token. The same transformer run as a plain language model reaches 0.251 at 1.19 ms and 74 mJ; a model five times its size reaches 0.295 at 7.8 ms. Restricting that transformer's output layer with a trained screening model is faster still, 0.42 ms, but cannot be more accurate than the plain model (0.247). Dropping the millisecond bar, hybrids around larger encoders reach 0.351 at 1.6 ms and 0.366 at 4.5 ms, each more accurate, faster and cheaper in energy than its own encoder. Accuracy grows steadily with the amount of text in the memories while time per token stays flat. The gain does not carry over to benchmarks of grammatical knowledge or text inference, where the hybrid follows its encoder; we report these limits alongside the gains.

---


### 198. [InMem: Your VLM Already Knows What to Remember in Streaming Video](https://arxiv.org/abs/2612.28931)

**<font color=#1a73e8>作者：</font>** Jingyang Chen, Chao Huang, Xianming Hu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Streaming video understanding requires retaining visual history before future queries are known and identifying relevant evidence once they this http URL present \textbf{InMem}, a framework that uses a frozen answering model's forward representations to organize history and backward prediction signals to guide evidence this http URL streaming, InMem detects event transitions in decoder hidden states and groups frames into event blocks with compact low-resolution this http URL query time, integrated gradients estimate each block's contribution to answer predictions and guide selection under a fixed visual token this http URL multiple-choice queries, attribution differences across candidate answers favor blocks that distinguish competing this http URL same model then revisits selected source frames at higher spatial resolution with denser temporal sampling to confirm or revise its preliminary this http URL thus couples compact memory with detailed evidence processing, requiring neither auxiliary representation or retrieval models nor backbone this http URL three streaming video benchmarks and two backbones, InMem achieves the highest overall accuracy among the evaluated training-free memory baselines on StreamArena historical retrospection and S-EMBER. Ablations support the use of decoder representations and prediction attribution for memory organization and evidence selection.

---


### 199. [CodeWeave: Code-Driven Data Synthesis for Interleaved Reasoning in Unified Multimodal Models](https://arxiv.org/abs/2612.28943)

**<font color=#1a73e8>作者：</font>** Jing Jin, Chenyang Ding, Yan Bai 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-quality supervision for interleaved vision-language reasoning remains scarce because textual reasoning, intermediate visual states, and final answers must remain grounded in the same task semantics. We present CodeWeave, a code-driven framework that constructs such supervision from executable game environments. Game-specific generators instantiate tasks, derive reference answers and raw reasoning records, and render candidate visual states. A multimodal LLM then jointly restructures the analysis and selects image references from the candidate inventory, followed by structural and heuristic filtering. Using this pipeline, we build 81,808 refined training instances from 16 game environments and CodeWeave-Bench, a 1,760-question benchmark spanning 23 games, including seven environments held out from CodeWeave fine-tuning. The collection covers state-trace execution, goal-conditioned planning, and visual rule-constraint grounding. Experiments with a unified multimodal model show substantial gains on both in-domain and held-out games, while category-level results reveal that the benefit of intermediate images depends on the dominant reasoning bottleneck.

---


### 200. [Hallucination Detection in Diffusion Language Models via Sparse Token Informativeness](https://arxiv.org/abs/2612.28946)

**<font color=#1a73e8>作者：</font>** Jimmy Z. Di, Seongheon Park, Gavin Brown 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Diffusion large language models (DLMs) have recently emerged as a promising alternative to autoregressive LLMs, yet hallucination in DLMs remains underexplored, with limited understanding of how factual errors emerge during the remasking process. Existing DLM-specific detectors exploit denoising trajectories through supervised models over selected sub-traces or structured token interactions, introducing additional training and trajectory modeling. In this work, we first identify an early factual commitment phenomenon in LLaDA, where factual responses tend to reveal answer-defining information earlier than hallucinated responses. This suggests that factuality-related evidence is concentrated in particular commitment events rather than distributed uniformly across the denoising trajectory. To capture this structure, we decompose each intermediate state into masked and generated regions and track predictive uncertainty over the unresolved content. Based on this view, we introduce Late Mask Entropy (LME), which summarizes masked-region uncertainty near the end of generation, and Token Informativeness (TI), which adaptively identifies sparse commitment events that most strongly reshape uncertainty over the remaining masked tokens. Across three DLMs, four QA benchmarks, and multiple decoding settings, our approach provides competitive hallucination detection using a single generation, without training an auxiliary detector or modeling the full denoising trajectory.

---


> [!TIP]
> 当前位于：**151-200**（第 4/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | **151-200** | [201-250](./part-05.md) | [251-280](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
