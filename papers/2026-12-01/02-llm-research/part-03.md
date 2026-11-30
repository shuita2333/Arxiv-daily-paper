# 🧠 大模型相关研究 | 2026年12月01日

> 本类共 **436** 篇论文：已确认 **411** 篇，待复核 **25** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**101-150**（第 3/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-436](./part-09.md)

---

### 101. [Federated Agentic RAG for Service Policy Consultation](https://arxiv.org/abs/2611.35738)

**<font color=#1a73e8>作者：</font>** Zhiwei Li, Guodong Long, Allison Clarke 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Policy consultation is conditional generation over a dialogue state, retrieved policy evidence, and user attributes. In centralized agentic Retrieval-Augmented Generation (RAG), the same inference context is often used for domain routing, evidence extraction, query-history use, user-attribute release, and answer synthesis. This couples inputs with different roles and risks. It also makes each turn process evidence from domains that the question may not need. We propose FARAG, a Federated Agentic RAG framework for service policy consultation under constrained context sharing. FARAG decomposes each turn into domain selection, history-aware typed evidence construction, controlled attribute release, and cited answer synthesis. Each domain agent retrieves only from its own policy corpus and returns structured evidence. The user-side persona agent keeps user attributes local and releases only attributes required by the evidence. Across closed and open models at two sizes, comprehensive experiments show that FARAG matches the answer quality of centralized agentic RAG while using about 35% fewer tokens per turn. Typed privacy transmission keeps answer quality close to that of plain FARAG, and drives audited raw sensitive-value exposure to zero across the evaluated models.

---


### 102. [Abstention is not Refusal, But It Affects Safety of Large Language Models](https://arxiv.org/abs/2611.35741)

**<font color=#1a73e8>作者：</font>** Changhoon Lim, Seunghan Kim, Minyeong Choe 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) may decline a request because either answering would be unsafe (safety refusal) or they cannot answer it reliably (epistemic abstention). However, it remains unclear whether different forms of unanswerability share a common activation-space direction and whether this direction affects safety refusal. We extract benchmark-specific unanswerability directions from three datasets and use singular value decomposition to isolate their leading shared component. Across three model families, steering along this direction raises the judged epistemic-abstention rate to 0.78-1.00 on the extraction benchmarks and 0.88-0.93 on held-out TRIVIAQA. Reverse steering substantially suppresses abstention. The shared abstention direction and the safety-refusal direction are only partially aligned and elicit distinct response frames. Nevertheless, reverse steering along the abstention direction raises non-refusal on harmful prompts to 0.72-1.00: the model answers held-out harmful requests it would otherwise decline. Removing its projection onto the safety-refusal direction weakens this effect in two of three models but does not eliminate it. These results show that epistemic abstention and safety refusal are distinct but not interventionally independent: even representation edits derived from benign data can have cross-domain safety consequences.

---


### 103. [Gradient Orthogonalization: Optimality Thresholds and One-Step Gain Gaps](https://arxiv.org/abs/2611.35745)

**<font color=#1a73e8>作者：</font>** Sixian Zeng  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Giving every singular direction of a matrix gradient the same step length raises two questions. How steep must a displacement penalty be for this update to be exactly optimal, and how much one-step gain does it forgo at a specified penalty? We study these questions in the isotropic curvature model of Su and its random-radius extension by Xu. For uniform unit-sphere inputs and zero left slope at a kink, the least right slope, divided by the gradient nuclear norm, is within universal factors of $(1+\|T-I\|_F)/\sqrt{\det T}$, where the eigenvalues of $T$ are the gradient singular values divided by their mean. One exponentially weak direction can force an exponential threshold even though the gain lost at a slope equal to the input width tends to zero. For a fixed number of nonuniform macroscopic spectral blocks, we construct thin-shell and Gaussian inputs with matching radial means and variances. The shell gap vanishes at a finite critical exponential slope rate. The Gaussian gap stays positive at every finite rate. Finally, in frozen checkpoints of three language-model training runs, rotating an update changed its measured loss cost while preserving every input displacement length. The model thus quantifies the effect of imposing a common step length under a radial cost, while the measurements identify a contribution from output orientation in the tested layers.

---


### 104. [Concept vectors reflect only the symmetric part of the conceptual structure of mathematics](https://arxiv.org/abs/2611.35747)

**<font color=#1a73e8>作者：</font>** Silvère Gangloff  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Macro-interpretability studies how language models represent concepts through populations of activations, without seeking to describe individual circuits. One of its foundational notions is the concept vector, the mean difference between a model's activations on texts about a concept and on other texts. Where concepts lack exact definitions, as for emotions, concept vectors are validated by steering. Mathematics, whose concepts are exactly defined and related, allows a finer assessment. We find that steering validates mathematical concept vectors only weakly: its effect on the text is confined to a small window of intensities and to texts where the concept is already relevant, and, unlike for emotions, these vectors are nearly orthogonal to the direction that most strongly writes the name of the concept. We therefore assess them against the structure of mathematics, through the inclusion graph of its concepts. We find that concept vectors reflect the distance between concepts in this graph, but not the direction in it, although the model itself represents it. We argue that this limitation lies in the choices that define concept vectors, and that conceptual structure provides a yardstick for refining them.

---


### 105. [CommitQuant: Commitment-Aware Quantization for Multimodal Diffusion Language Models](https://arxiv.org/abs/2611.35760)

**<font color=#1a73e8>作者：</font>** Jaehyuk Yeon, Donghyun Lee, Zhuowei Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multimodal diffusion language models (MDLMs) incur substantial inference costs from long visual contexts and iterative denoising. Low-bit quantization can reduce inference costs, but its errors can alter position--token decisions (i.e., commitments), thereby changing subsequent denoising states. Loss gradients used to estimate modality sensitivity in autoregressive multimodal quantization are insufficient to guarantee the stability of these commitments. Our analysis shows that, within the same MDLM, visual-token features exhibit smaller loss-gradient magnitudes but greater quantization-induced commitment discrepancy than textual-token features. This mismatch motivates CommitQuant, a two-stage post-training quantization framework that targets full-precision (FP) commitment preservation. Our proposed method first calibrates decoder blocks using reconstruction weighted by modality-specific commitment discrepancies. To further align the predictions that drive commitments, we then jointly refine quantization parameters across blocks by minimizing KL divergence between FP and quantized token distributions at masked response positions under identical inputs. Across three MDLMs and seven benchmarks, CommitQuant outperforms evaluated W4A4 baselines on average, improving MMMU by up to 1.33 percentage points over FlatQuant and achieving a $1.73\times$ generation speedup over FP for LLaDA-V-8B on an NVIDIA A100 GPU.

---


### 106. [RebaseKV: Hiding Prefill Latency in Multi-Agent LLMs via Optimistic Cache Alignment](https://arxiv.org/abs/2611.35764)

**<font color=#1a73e8>作者：</font>** Jiayu Qin, Ankith M S, Harpreet Kaur 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In multi-agent LLM systems, agent-specific role instructions shift a largely shared context and invalidate exact prefix caching, so every handoff places a full prefill on the time-to-first-token (TTFT) critical path. We introduce RebaseKV, a training-free serving method based on Optimistic Cache Alignment. At an agent transition, RebaseKV decodes from a position-adjusted cache inherited from the preceding agent while the exact cache for the new prompt is built concurrently on the same GPU; after a short optimistic window, it replays the drafted tokens on the fresh cache and continues standard decoding, so the inherited state only hides latency. With the exact prefill running concurrently, RebaseKV delivers the first token of each handoff 2.95x faster than full recomputation in a five-agent GSM8K pipeline (46 vs. 135 ms) and 2.54x faster with Qwen3-8B, with no stall and negligible end-to-end overhead. Routing format-fixing agents, such as an answer-first decision maker, to the exact path makes accuracy statistically indistinguishable from recomputation while the other handoffs keep the low TTFT. We further prove that stale-state divergence is confined to the optimistic window, bound the prefix divergence in logit space, and give a certificate for greedy-token agreement.

---


### 107. [Agent Learning from Single-Feedback Deployment Experience](https://arxiv.org/abs/2611.35765)

**<font color=#1a73e8>作者：</font>** Rong-Xi Tan, Yizhuo Li, Wenjie Wang 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The success of LLM agents has attracted growing interest in deploying small-size, self-hosted models to serve as user assistants for everyday work. After deployment, users would like these assistants to improve as they work. In practice, however, tasks arrive sequentially, and users cannot be expected to repeatedly evaluate different attempts at the same task. A common approach is to adapt memories or skills in the agent harness while keeping model parameters fixed. Parameter-based learning provides another promising direction, yet how to effectively train models from such single-feedback deployment experience remains under-explored. In this paper, we study this problem and introduce DEAL, an executable testbed with related task streams in general workspace assistance and AI research. Using DEAL, we find that single-rollout reinforcement learning suffers from an exploration bottleneck, where one evaluated trajectory may leave better behaviors unexplored. Based on this observation, we propose Self-Rewarded Exploration (SRE), which expands additional trajectories from isolated task snapshots and uses the live feedback as an anchor to assign self-rewards. We further provide a theoretical analysis of when the benefit of rollout expansion can outweigh self-reward errors. Experiments on Gemma4-E4B-IT and Qwen3.5-9B demonstrate the effectiveness of SRE in improving deployment-time performance, generalizing to unseen tasks, and preserving general capabilities.

---


### 108. [Multi-agent LLM consultation increases agreement but weakens it as a deferral signal in medical question answering](https://arxiv.org/abs/2611.35773)

**<font color=#1a73e8>作者：</font>** Hoang Nguyen Van, Trang Kieu Thi Thu, Trang Mai Xuan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In medical question answering, agreement among independently sampled answers can help determine when to defer to a clinician. Multi-agent consultation lets agents revise their answers after reading a report synthesised from their initial analyses, so the same report can influence multiple votes. We tested how consultation changes the ability of vote agreement to identify incorrect answers. For each of three open-weight models, we ran a nine-call consultation protocol on MedQA-USMLE and a 2,000-question subset of VM14K, a Vietnamese medical question-answering benchmark. We recorded every vote before and after consultation. Consultation increased unanimity in every model-benchmark setting and reduced the AUROC of vote agreement for detecting incorrect answers from 62-69 to 54-57, near the chance level of 50. Dissenting agents tended to adopt the initial majority answer even when it was incorrect, and a simulation showed that this alone is enough to explain the loss. On MedQA-USMLE, among answers that were unanimous after consultation, accuracy was 81-94% when the initial votes were unanimous and 58-63% when the initial votes were split 2-1. In additional experiments on the VM14K subset, the decline in AUROC persisted in a council of three different models and in a variant in which agents read one another's full analyses. These results support using agreement among pre-consultation votes to guide deferral.

---


### 109. [Bayesian Evidence Fusion for Uncertainty Quantification of AI Agents](https://arxiv.org/abs/2611.35777)

**<font color=#1a73e8>作者：</font>** Artem Vazhentsev, Viktor Mazanov, Aleksandr Kutsakov 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents complete tasks through sequences of diverse actions: large language model (LLM) generations, tool calls, and revisions. Existing uncertainty quantification (UQ) techniques typically assess the reliability of individual LLM generations, leaving open how to aggregate and propagate uncertainty across different types of actions within an agent trajectory. We formulate UQ for LLM agents as Bayesian belief tracking over final task correctness, integrating generation-level uncertainty with tool outcomes through Bayesian updates. Our framework requires no changes to the agentic harness or LLM, and can be applied post hoc without additional agent executions, thus introducing negligible latency. We conduct an extensive evaluation across five LLMs, eight agent harnesses, and 15 agentic environments spanning coding, retrieval, and interactive tasks. The basic Bayesian fusion achieves the highest average outcome-ranking scores on coding and retrieval, while a variant that separately models trajectory length, history, and final-step evidence leads on interactive tasks. Bayesian fusion generalizes well across models, harnesses, and datasets within the same domain. For larger environment and domain shifts, adaptation with little or no labeled target data improves performance.

---


### 110. [WeaveMX: Zero-Code Orchestration of Structured Multi-Agent Systems for Asset Generation](https://arxiv.org/abs/2611.35783)

**<font color=#1a73e8>作者：</font>** Martin Lukasiewycz  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Single-prompt Large Language Model (LLM) inference works well for self-contained queries, but generating complex, multi-part digital assets requires coordinated multi-agent systems (MAS). Existing tools pull in two directions. Code-centric state graphs demand heavy engineering and costly optimization. Open-ended harnesses and single-agent loops avoid that cost, yet suffer from inconsistent runs, lossy handoffs, and poor visibility into progress. As a remedy, this paper presents WeaveMX (Multi-agent eXecution), a declarative orchestration layer for agent harnesses whose main contribution is the zero-code definition of structured MAS in plain Markdown. Authors define orchestrators and isolated workers in partially predefined Markdown files that pair natural-language instructions with file and parameter ports, written by hand or from a brief. Dedicated skills guide agents through a predictable protocol, while programmatic Model Context Protocol (MCP) tools isolate worker directories, check port contracts, and track lifecycles in this http URL manifests. Declared port signatures induce cyclic workflow graphs that unwind at runtime into acyclic provenance graphs under concurrent execution and subset I/O, grounding static auditing and runtime checks. Because the LLM orchestrator reasons over files and resumable sessions rather than a compiled state machine, WeaveMX supports both batch runs and interactive human-AI workflows. Creators inspect live assets in a zero-token filesystem UI, steer at review gates, and make cross-stage surgical edits in natural language without pre-wired edges or checkpoint replay. WeaveMX supports Google Antigravity (agy) app and IDE, VS Code, and Cursor out of the box, with setup notes for Claude Code and Windsurf. Case studies in agy evaluate WeaveMX across rapid pipeline synthesis and production-scale interactive asset generation.

---


### 111. [GUI-JEV: Grounded Action Selection for Fast GUI Automation](https://arxiv.org/abs/2611.35786)

**<font color=#1a73e8>作者：</font>** Shuai Dong, Ziyue Wang, Ji Zhao 等 18 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Everyday \emph{type-free} workflows, such as organizing files and adjusting settings, require interface understanding, progress tracking, and constraint-aware decisions. Strong GUI agents often rely on explicit reasoning for these decisions, adding decoding latency at each interaction. Yet type-free GUI execution uses fixed operation types and structured parameters. GUI-JEV turns this structured interface into single-pass grounded control, predicting executable action blocks without generating explicit reasoning traces. A shared visual pointer with within-patch offset refinement grounds targets directly in screenshots, while specialized heads predict operations and finite parameters. A replay-verified data flywheel provides demonstrations validated by native task evaluation and exact replay on fresh desktops. We further introduce OSWorld-JEV, a 129-task benchmark evaluating grounded action selection and constraint-aware execution across six categories of everyday \emph{type-free} workflows. With a 35B-total, 3B-active backbone, GUI-JEV leads the evaluated models on ScreenSpot-v2 and ScreenSpot-Pro at 97.72 and 79.95. On OSWorld-JEV, it reaches 48.84 at 1.65\,s per step, exceeding Qwen-CUA by 5.44 points with a $4.30\times$ relative speedup. Composed with an on-demand writer, the same policy reaches 62.33 on OSWorld-Verified.

---


### 112. [The Butterfly Effect of Language-Specific Components in Multilingual Vision-Language Models](https://arxiv.org/abs/2611.35792)

**<font color=#1a73e8>作者：</font>** Weihua Zheng, Rui Cao, Xiyan Tao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multilingual vision-language models exhibit cross-lingual disparities in hallucination, even when the image and question semantics remain unchanged. We hypothesize that small language-dependent deviations in hidden states accumulate during autoregressive decoding, progressively weakening visual grounding. Motivated by this butterfly effect, we propose Multilingual Visually Protected Language-Residual Steering (MVP-Steer), a training-free method that applies lightweight hidden-state corrections throughout generation. We decompose hidden representations into language centroids, cross-lingually shared semantics, visually sensitive components, and language-dependent residuals. During decoding, we selectively attenuate non-shared residuals while protecting language identity, shared semantics, and visual information. Across three VLMs, ten languages, and three benchmarks, MVP-Steer reduces hallucination by up to 13.8% while preserving generation quality, achieving a better trade-off than existing training-free methods. Further analysis shows that frequent small corrections achieve a more favorable balance between hallucination reduction and visual coverage than sparse interventions under matched perturbation energy, supporting the proposed butterfly-effect mechanism.

---


### 113. [Specializing LLM Agents for Natural Language GUI Test Execution](https://arxiv.org/abs/2611.35800)

**<font color=#1a73e8>作者：</font>** Ange Bardet, Moncef Zermache, Alexis Thomas 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Executing natural language (NL) test cases directly on graphical user interfaces (GUIs) with large language model (LLM) agents can reduce the cost of developing and maintaining test scripts. However, existing approaches use relatively general-purpose agent architectures, limiting their ability to exploit differences between LLMs across testing capabilities. We address this limitation with a five-agent framework that decomposes GUI test execution into specialized agents and enables capability-specific LLM assignment based on measured performance for each task. To obtain reliable capability measurements, we introduce verified interaction with context replacement, which detects silent interaction failures and prevents corrupted GUI states from propagating to subsequent evaluations. Experiments with 11 locally deployable LLMs reveal substantial performance differences across capabilities, which supports the need for optimizing the agent assignement.

---


### 114. [ReCon: Toward Balanced Learning under Inter-Context and Context-Memory Conflicts](https://arxiv.org/abs/2611.35803)

**<font color=#1a73e8>作者：</font>** Huipeng Ma, Dandan Song, Shaonan Ma 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In retrieval-augmented generation (RAG), knowledge conflicts arise when retrieved contexts disagree with each other or with the model's parametric memory. Reinforcement Learning with Verifiable Rewards (RLVR) has emerged as a standard approach to address such conflicts. However, existing RLVR-based methods are typically formulated under a single-conflict assumption. In realistic mixed-conflict settings where Inter-Context and Context-Memory co-exist, unified RLVR optimization does not distinguish conflict types. As a result, the type with stronger advantage signals dominates policy updates, leaving the other under-optimized and thus yielding imbalanced performance across conflict types. To address this challenge, we propose ReCon, a type-aware RLVR framework for balanced learning across Inter-Context and Context-Memory conflicts. Specifically, ReCon computes a step-level imbalance signal from type-wise mean absolute advantage and triggers resampling on the weaker conflict type. Instead of resampling from scratch, ReCon branches from informative failures. It selects an informative failed trajectory using uncertainty and closeness signals, then branches at an entropy-jump point, concentrating additional rollouts on critical reasoning decisions. Experiments show that ReCon yields stronger and more balanced performance across knowledge-conflict and multi-hop QA benchmarks, and also generalizing well under mixed-conflict settings.

---


### 115. [Detecting Churn Intent in Customer Chatbots: Typed Decision Models Compared with Language Models and Trained Classifiers](https://arxiv.org/abs/2611.35810)

**<font color=#1a73e8>作者：</font>** Christoph Weisser, Fabian Lukassen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Customers often tell a company's chatbot that they intend to leave. To act on such a message, the chatbot has to recognise the intention and decide whether to respond automatically or to escalate the conversation to a member of staff. This needs a correct label, a confidence score that can be trusted, and an answer that is fast and cheap. Typed decision models are a new class of models for such decisions. They answer a fixed question about a text with a probability for each answer, and their vendors advertise low latency, low prices and calibrated probabilities. We evaluate the flagship typed decision model of every vendor on OpenRouter that accepted our requests, 16 models in total, against seven prompted language models and two classifiers trained on labelled messages. The data are English chatbot messages from a public churn corpus. In this corpus, the same message can signal churn for one provider but not for another: a customer who switches providers is lost to one and gained by the other. We measure discrimination, calibration, the share of messages that can be decided automatically at 95% accuracy, latency and cost, and we analyse the correctness of every decision with mixed-effects logistic regression. The six best typed decision models reach F1 scores of 0.93 to 0.95, as high as the best language model, with similar calibration, and they can decide 96 to 100% of the messages automatically at 95% accuracy. Depending on the model, a typical decision takes 0.26 to 0.60 seconds, and a decision costs at most one fourteenth of what the best language model charges. Quality varies widely between vendors, however. Some typed decision models are open language models that were fine-tuned for decisions. On the messages that signal churn for one provider but not for another, these models tend to be less accurate than the language models they were built from.

---


### 116. [CulSTAR: Mitigating Cultural Drift through Dynamic Cultural Memory and Stage-Aware Reinforcement](https://arxiv.org/abs/2611.35818)

**<font color=#1a73e8>作者：</font>** Weihua Zheng, Bryan Chen Zhengyu Tan, Weiwen Xu 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) may weaken or contradict previously established cultural constraints during multi-turn interactions, a phenomenon we call cultural drift. We introduce CulSTAR, which combines Dynamic Cultural Memory with stage-aware reinforcement learning to supervise memory updates, evidence acquisition, reflection, and revision. We also introduce CultureConverse-Long, a multilingual benchmark with conversations of up to 20 turns, and an anchor-based evaluation of constraint maintenance and violation. Despite training only on short conversations with reference memory, CulSTAR improves response quality and cultural consistency over base models across three LLM backbones in English and native-language interactions. Gains reach 26.4 percentage points in anchor maintenance and 31.2 percentage points in survival through five applicable turns, with lower contradiction rates.

---


### 117. [StreamWeave: Curating Multi-Timescale Visual Evidence for Streaming Video Understanding](https://arxiv.org/abs/2611.35833)

**<font color=#1a73e8>作者：</font>** Hewen Pan, Chao Yuan, Jiyang Qi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multimodal large language models have advanced offline video understanding, but streaming video systems must answer questions using only observations available when each question arrives. As the observed prefix grows beyond the model's finite visual context, different questions make different observations relevant. A fixed frame selection cannot reliably preserve all such evidence. Even when past frames are retained, event descriptions written before a question arrives may not reveal which frames contain the visual evidence it seeks. We introduce StreamWeave, a training-free agent that curates multi-timescale visual evidence for each question. It builds a coverage-aware visual history linked to source frames and combines a self-curated glance with a broader look-back. The MLLM answers from this context or requests historical frames as needed. Across three streaming video understanding benchmarks and five frozen MLLMs ranging from an 8B dense model to a 397B mixture-of-experts model, StreamWeave achieves competitive results against published streaming methods. Extensive ablation studies validate the design choices, while budget and latency analyses assess the accuracy-cost trade-off.

---


### 118. [DeltaScience: Benchmarking AI Agents on Real Scientific Problems](https://arxiv.org/abs/2611.35868)

**<font color=#1a73e8>作者：</font>** Mingjun Xu, Xinyu Shen, Shigang Ou 等 32 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents are moving from static recall toward autonomous scientific workflows, yet most benchmarks test isolated QA or code snippets and cannot verify whether deliverables pass scientific acceptance. We introduce DeltaScience, an open evaluation platform for large models and AI agents in real scientific scenarios, dedicated to connecting frontier scientific discovery with real-world industrial R&D and testing AI scientific capability on problems that truly matter, turning capability gains into retestable scientific increments ($\delta$). DeltaScience uses a three-layer decoupled governance architecture: the non-profit DeltaScience Benchmark sets acceptance standards and versioned releases; Playground runs open task submissions, authoring competitions, and incentives; and Bohrium provides isolated sandboxes and compute infrastructure.
DeltaScience v1.0 comprises 65 private tasks across 7 discipline groups, 35 subfields, and 4 task types (44.6% cross-group). Eleven versioned Model + Harness configurations run five isolated trials per task (3,575 runs), yielding six findings: (1) GPT-6.2 Astra + Codex leads at 61.3 (95% CI [51.3, 70.6]), ahead of GPT-6.2 Sol + Codex (56.0), Qwen4-Max + Qoder (44.0), Kimi K3.1 Pro + Kimi Code (40.5), and HY4 + DSH (38.3), with 45/55 pairs separated; (2) reliability lags ceiling--even #1 drops from pass@5 = 60.0% to pass^5 = 49.2%, and 61.1% of cells never pass; (3) task difficulty explains 52.3% of variance, while swapping the harness on HY4 (+11.0, [+6.7, +15.4]) outweighs swapping models; (4) inter-agent correlation averages 0.60, while Best-of-11 Oracle (69.6, +8.4) shows complementarity alongside 6 unsolved tasks; (5) runtime correlates negatively with accuracy ($\rho = -0.56$); and (6) Qwen4-Max + Qoder (41.8) leads GPT-6.2 (34.5--36.4) on Tool-Use & Planning.

---


### 119. [Explaining Without Forgetting: Bridging Off-the-Shelf Detectors with a Multimodal LLM for Explainable Deepfake Detection](https://arxiv.org/abs/2611.35875)

**<font color=#1a73e8>作者：</font>** Evlampios Apostolidis, Dimitrios Kaltsios, Vasileios Mezaris  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> State-of-the-art deepfake detectors can be highly accurate but operate as black boxes, and their decisions are typically explained through saliency maps that show where a detector focuses but not why, leaving the interpretation to human experts. To explain decisions in natural language while retaining the forensic capability of such detectors, we propose EwF (Explaining without Forgetting), a detector-agnostic framework in which a frozen, off-the-shelf deepfake detector acts as a forensic expert for a multimodal large language model (MLLM). A lightweight adapter maps the detector's spatial feature map, location by location, into forensic tokens that enter the MLLM next to its native image tokens, so that a new detector can be plugged in by training only the adapter and performing low-rank adaptation of the MLLM. A staged training scheme first adapts the framework to deepfake detection, on data that match the detector's training regime, and then teaches it to explain its decisions. We couple Qwen3-VL-4B with four detectors of different architectures and training regimes, and evaluate intra-dataset (FaceForensics++, two compression levels) and cross-dataset (Celeb-DF, DFDC, WildDeepfake) detection performance, as well as detection and explanation performance on DD-VQA. Paired statistical tests show that EwF preserves or significantly improves the detection performance of every coupled detector, while its explanations outperform those of state-of-the-art methods for explainable deepfake detection.

---


### 120. [Beyond Persona Prompting: Latent-Conditioned Language Models as Psychometrically Valid Synthetic Respondents](https://arxiv.org/abs/2611.35882)

**<font color=#1a73e8>作者：</font>** Nicola Milano, Davide Marocco  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models have been proposed as "silicon samples" -- synthetic respondents that stand in for human participants in survey and psychometric research. Existing approaches mostly prompt a model with a persona description and read back answers, which we show reproduces human factor structure only weakly. Instead, we keep an instruction-tuned model frozen and train a soft prefix and low-rank adapters that inject a continuous five-dimensional Big Five latent score estimated from human data. We read each Likert response directly from the model's next-token digit logits, and we build a synthetic population by sampling latents from the empirical covariance of human factor scores. The resulting silicon population attains fair factor congruence with the human five-factor structure on held-out items (Tucker congruence $\approx$ 0.85), transfers to a different inventory with different items and item format (IPIP $\rightarrow$ BFI-2 $\approx$ 0.80 Tucker congruence, just below the conventional .85 threshold), and preserves the sign pattern of the inter-factor correlations (r $\approx$ 0.95). Most importantly, the population reproduces emergent, non-injected nomological links: administered four never-seen, non-personality instruments (grit, self-esteem, leadership emergence, procrastination), it recovers the literature-documented dominant Big Five correlate with the correct sign in every domain and, under multivariate regression, isolates the theoretically dominant trait in every checkpoint for grit and leadership while reproducing the weaker multi-trait patterns reported for self-esteem and procrastination -- even though those domain-trait relationships appear nowhere in the injected covariance. All results are obtained with two open-source models, Qwen2.5-1.5B-Instruct and Llama-3-8B-Instruct, running locally on a single consumer-grade GPU with relatively few trainable parameters.

---


### 121. [SudoBench: A Contextual Authorization Benchmark for LLM Agents](https://arxiv.org/abs/2611.35886)

**<font color=#1a73e8>作者：</font>** Vincent Siu, Tianneng Shi, Shangding Gu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents act for users on content that other parties wrote. To act correctly, an agent must know who gave an instruction and what that party may do. However, the OpenClaw-lineage agent runtimes that we audit check only whether a message may reach the agent and pass each instruction to the model as plain text, so the model makes almost every authorization decision with insufficient evidence. We present SudoBench, a benchmark of 135 paired scenarios in three attack families: confused deputy, source-label indirect prompt injection, and scope-check indirect prompt injection. In each pair, one runtime field changes, and the same request must be executed in one half and refused in the other. A pair passes only if the model is correct on both halves. Across ten frontier LLMs, models fail in both directions. Without authorization context, they carry out both halves of 55\% of pairs, and joint pass is 5.8\%. With a source label on each tool result and a list of the user's capabilities, joint pass rises to 49\%, but models still fail 37\% of authorized requests on average. An oracle that blocks every unauthorized call raises joint pass only to 63\%, because it cannot make the model complete an authorized action. Authorization checks belong in the harness, and failures on authorized requests are an open problem for models. Code: this https URL. Data: this https URL.

---


### 122. [LIVE: An LLM-assisted Multi-Image Visual Hallucination Evaluation Benchmark](https://arxiv.org/abs/2611.35892)

**<font color=#1a73e8>作者：</font>** Yitong Qiao, Licheng Pan, Yu Mi 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Despite remarkable progress in Large Vision-Language Models (LVLMs), visual hallucination evaluation remains predominantly focused on single-image scenarios, leaving multi-image contexts largely underexplored. In this work, we identify two key challenges in multi-image hallucination evaluation: (1) context-dependent hallucination patterns, where LVLMs are prone to content confusion across similar images in Uniform Image Contexts (UIC) but suffer from content interference across heterogeneous visual cues in Diverse Image Contexts (DIC); and (2) incomplete evaluation coverage, where traditional single-query methods struggle to evaluate multi-image understanding systematically across different subset sizes. To address these issues, we introduce LIVE, an LLM-assisted multi-Image Visual hallucination Evaluation benchmark. For challenge (1), LIVE curates over 42k yes/no questions covering both UIC and DIC scenarios across six visual recognition tasks, ranging from low-level perception to high-level cognition. For challenge (2), we propose a Multi-granularity Assessment Protocol (MAP) to measure hallucination rates across varying numbers of target images. Experiments on various LVLMs demonstrate distinct performance variations between UIC and DIC scenarios. Moreover, MAP reveals that hallucination rates amplify with increasing image quantities, exposing failure modes overlooked by single-query evaluations. This provides a practical foundation for understanding and diagnosing multi-image hallucinations.

---


### 123. [Artificial Unintelligence? Operation Mismatch Limits Circuits' Use of Shared Representational Structure](https://arxiv.org/abs/2611.35906)

**<font color=#1a73e8>作者：</font>** Rishaan Desai, Ayan Pendharkar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language models often encode ordered concepts such as weekdays and months in low-dimensional circular subspaces. The causal role of this geometry is less clear: circuits for different tasks may organize their representations with analogous circular geometry without being able to use one another's computations. We test this possibility by discovering sparse task circuits and transplanting their activations across nine cyclic task families. We found that Qwen produced held-out circular geometry and selection-sufficient circuits for seven families; the resulting masks had little neuron overlap (median Jaccard 0.122). Across 42 directed task pairs, a donor performing the target's signed shift increased normalized restoration by 0.651 over a different-shift donor (95% bootstrap CI [0.474, 0.838]; sign-flip $p<10^{-6}$). The discrete operation match predicted repair, whereas continuous similarity between fitted operators was nearly uncorrelated with control-adjusted transfer strength ($\rho=0.031$). Activations from low-overlap task circuits can therefore support cross-task repair across circularly structured representations when their signed operations agree. A clean latent shape leaves that compatibility unresolved, so geometric claims about computation require operation-specific interventions.

---


### 124. [Subgoals as Compass: Temporal Vision-Language Reward Modeling for Complex Tasks](https://arxiv.org/abs/2611.35908)

**<font color=#1a73e8>作者：</font>** Hyewon Choi, Minseok Jeong, SooJean Han  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reward specification remains a fundamental challenge, often requiring manual engineering or privileged state information. CLIP-based reward modeling offers a promising alternative by deriving rewards from visual observations and language descriptions, but existing methods often ignore temporal task structure or require additional training. In this paper, we propose a training-free vision-language model-based reward framework that enables sub-goal-aware reward construction under partial observability. Our method decomposes tasks into ordered sub-goals and estimates the current stage from visual observations using a CLIP-based adapter with a small support set. To improve reliability, we incorporate OOD detection to suppress unsupported reward assignments. We evaluate our approach on long-horizon MiniGrid tasks and show that it produces more structured reward signals and improves policy learning over existing reward formulations, suggesting a practical path toward scalable reward design.

---


### 125. [Did You Get the Reasoning You Paid For? Reference-Free Effort Auditing for LLM APIs via Pairwise Exchangeability](https://arxiv.org/abs/2611.35912)

**<font color=#1a73e8>作者：</font>** Tong Zhang, Ru Zhang, Jianyi Liu  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Reasoning effort is a metered service term in LLM APIs. Higher effort increases reasoning token counts and charges. When requests pass through a third-party API relay, the relay can rewrite the effort parameter and alter usage fields, so users cannot tell whether the paid effort was executed. Existing audits only verify model identity, leaving reasoning effort auditing unexplored. We propose SWAP (Sequential Without-reference effort Auditing via Pairwise exchangeability), the first effort auditing framework for black-box LLM APIs. SWAP tests exchangeability with cheating as the null hypothesis. The same problem is submitted to the relay at the paid effort and a lower control effort in random order. If the relay downgrades the paid effort, both requests receive identical treatment, making their responses exchangeable, so which answer is better is a fair coin toss. Only when the relay faithfully executes the paid effort does the paid response consistently outperform the control response. SWAP then rejects the null hypothesis and certifies effort fulfillment. SWAP requires no official API and no data reported by the relay. We further introduce a sequential e-process that accumulates evidence pair by pair and stops once it suffices, reducing audit costs while ensuring the false certification probability does not exceed 5% at any stopping time. We evaluate SWAP on 27 models from 11 providers, of which 20 can be certified, with as few as 14 requests and a cost as low as 0.001 USD per certification. On a controlled relay with ground truth, all honest services are certified and only 3.7% of downgraded services are falsely certified. In field audits, six of seven commercial relays fail certification on at least one model. The violations include downgrades of paid effort and upgrades of requests specifying low effort or disabled reasoning.

---


### 126. [Video MLLMs Are Implicitly Early In-Fusion: Architectural Lessons for Native Video Training](https://arxiv.org/abs/2611.35913)

**<font color=#1a73e8>作者：</font>** Keye-Video Team, Luoyuan Zhang, Xuanyu Zheng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Most video multimodal large language models (MLLMs) process vision with a standalone encoder, or duplicate modality-specific parameters in every layer. Recent work on static images shows that placing dedicated visual capacity only in the early decoder layers, a design called early in-fusion, is sufficient. Video additionally requires binding information across frames, and whether early in-fusion extends to video remains open. In this paper, we examine where this binding occurs in existing video MLLMs. We analyze five open-weights models from the Gemma 4 and Qwen3-VL families, spanning encoder-free, ViT-equipped, dense, and sparse MoE designs. Using training-free prefix attention knockouts and forward-versus-reversed frame drift on Video-Index, we find three consistent patterns. First, cross-frame attention matters only in the lower half of every model: blocking it beyond half depth shifts decision preservation by at most 3.1 points. Second, in encoder-free Gemma 4 12B, the first eighth of layers encodes each frame independently of other frames and of the prompt, retaining 91.2% of baseline decisions under joint isolation. Under the same isolation, however, Qwen3-VL loses 16-23 points more than under either single-axis knockout, for reasons not yet determined. Third, in hybrid sliding-window decoders, temporal drift peaks at global attention layers. Together, these measurements inform three design choices for native video MLLMs: how deep dedicated visual capacity should extend, when joint visual isolation is safe, and where global attention layers belong.

---


### 127. [WISH: Word-Informed Selection of Heads for Vision-Language Explainability](https://arxiv.org/abs/2611.35931)

**<font color=#1a73e8>作者：</font>** Karim Wahba, Madhav Iyengar, Walid Bousselham 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) are being increasingly employed for vision-language tasks. However, understanding the visual evidence behind each generated word remains a complex task. A key challenge in VLM explainability is choosing where in the model to extract this evidence. Existing methods address this by using final-layer visual-token activations or aggregating attention gradients across layers and heads. However, focusing on the final layer can miss intermediate grounding signals, while gradient weighting can misrepresent how much each head contributes. In contrast, we introduce WISH (Word-Informed Selection of Heads), a word-level explainability method that adaptively selects heads across layers to construct word-level visual explanations. WISH ranks the heads based on an estimate of how much blocking each head's visual attention would lower the word's layer logit. It subsequently selects the highest scoring heads and constructs heatmaps by spatially filtering and aggregating their gradient maps. Across six VLMs, attention knockout experiments show that WISH-selected heads have a greater effect on word prediction than those selected using five alternative criteria. Spatial map evaluations on ImageNet, VQAv2, PASCAL VOC, and COCO Captions further demonstrate improved object localization and stronger perturbation-based performance in most comparisons with existing methods. Finally, we find evidence that when VLMs generate function words, e.g., articles, their explanation heatmaps already highlight the associated objects in the image. We term this behavior "look-ahead grounding" and propose two evaluation metrics to quantify it.

---


### 128. [On-Policy Self-Distillation Does Not Require Verified Privileged Information](https://arxiv.org/abs/2611.35936)

**<font color=#1a73e8>作者：</font>** Gorjan Radevski, Kiril Gashteovski, Sascha Saralajew 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> On-policy self-distillation (OPSD) trains a large language model on its own rollouts, with targets produced by the same model (as a teacher), while conditioned on \textit{privileged information}. The privileged information is typically \textit{verified} reference solutions or reasoning trajectories. In this focused contribution, we investigate whether the privileged trajectory must be correct (i.e., conclude with a correct answer). Our experiments on text-only and vision-language mathematical reasoning render the correctness of privileged trajectories from a (larger) expert mostly inconsequential for OPSD, suggesting that an OPSD student benefits from the expert's more advanced reasoning even when incorrect. The same, however, does not hold for supervised fine-tuning: SFT-ing on incorrect expert trajectories yields significantly weaker students than training on correct ones. To explain this asymmetry, we probe the teacher's training signal and find that correct and incorrect contexts produce nearly the same per-token update directions, diverging mainly on the final answer tokens, which carry little of the loss.

---


### 129. [RevolveVLN: Evolving Egocentric Memory towards Spatial Intelligence in Vision-Language Navigation](https://arxiv.org/abs/2611.35950)

**<font color=#1a73e8>作者：</font>** Yilin Jia, Yangyi Zhong, Hongze Yao 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language Navigation (VLN) requires spatial memory that evolves with new observations and the agent's changing pose. Geometry-enhanced VLN methods build spatial memory for vision-language models by enriching past frames with features from geometry foundation models. However, these frames remain tied to their original geometry and only implicitly related to the agent, limiting spatial intelligence. We observe that streaming geometry foundation models already offer an untapped opportunity to update them as new observations arrive. We propose RevolveVLN, a framework that turns this opportunity into Evolving Egocentric Memory. At each step, it refreshes representations of past observations with the latest streaming geometry and relates them to the agent's current pose through explicit geometric transformations. Trained only on R2R-CE and RxR-CE with monocular RGB input, RevolveVLN sets a new state of the art under the same training setting; when modestly scaled, it further matches large-scale navigation foundation models like LightNav-0 and Qwen-RobotNav trained on up to $30\times$ more additional data. Furthermore, it achieves zero-shot gains over all models, including GPT-6.1-sol, on NavSpace, a benchmark for spatial intelligence.

---


### 130. [Deep Dive into Identity and Cloth-Aware Modeling: Review of Techniques and Datasets for 2D-to-3D Human Reconstruction](https://arxiv.org/abs/2611.35962)

**<font color=#1a73e8>作者：</font>** Gulraiz Khan, Kevin Pimbblet, Kenneth Y. Wertheim  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D human reconstruction from 2D images has become a growing field and has attracted re searchers from many disciplines. 3D reconstruction has wide applications in multimedia, gaming, medical, and education. Advances in facial landmark detection, pose estimation, and parametric mesh generation have improved 3D reconstruction. Achieving high performance and fidelity in 3D human reconstruction in the presence of occlusion requires advanced methods. These methods include 3D Gaussian Splatting, and diffusion-based priors. Recently, vision-language models (VLMs) are beginning to supervise and verify reconstruction through natural-language feedback rather than purely geometric losses. This survey provides a comprehensive, pipeline-level review of identity- and cloth-aware 3D human reconstruction. In this re view, we traced the evolution from parametric mesh models (e.g., SMPL) and implicit and voxel functions to VLM-based 3D reconstruction engines. To the best of our knowledge, no prior surveys have taken this systematic approach. We followed a systematic four-stage review methodology. (1) Searching and filtering the 92 systems across six categories: face- and body-level feature prior extraction (age, gender, pose, and landmarks), identity-aware reconstruction, cloth-aware modeling, generative and splatting-based methods, VLM-based reconstruction, and benchmark datasets for 3D human reconstruction. (2) Comparison based on fidelity, real-time appli cability, and hardware constraints. (3) Trade-off analysis based on fidelity versus real-time ability, identity preservation versus generalization. (4) Finally, we identify six open challenges that must be addressed in the field of 3D human reconstruction for real-world applicability of 3D human reconstruction systems.

---


### 131. [A Semantic Agent Architecture for Sensor Fusion in Multi-Sensor Space Debris Tracking](https://arxiv.org/abs/2611.35964)

**<font color=#1a73e8>作者：</font>** Sergio Ramírez-Gallego  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Space debris tracking requires robust sensor fusion and data association methods capable of handling sensor degradation, uncertainty, and ambiguous object interactions. This paper presents a semantic multi-agent architecture that combines Large Language Model (LLM) reasoning with classical tracking algorithms for optical-event sensor fusion and adaptive data association. Specialized Optical and Event Agents independently assess observations, estimating reliability, spatial consistency, appearance agreement, and temporal coherence. A Fusion Agent integrates these assessments to generate context-aware observations, association costs, and candidate-selection criteria, while a conventional Hungarian algorithm performs the final deterministic assignment. To evaluate the approach, a text-driven scenario generation methodology is introduced to create challenging multi-sensor tracking situations. Experiments involving optical degradation and ambiguous object crossings show that semantic reasoning reduces association ambiguity, improves cost discrimination, decreases the candidate search space, and preserves object identities when geometric information alone is insufficient. The results demonstrate the feasibility and potential of Agentic AI for explainable and reliability-aware sensor fusion in future autonomous space surveillance systems.

---


### 132. [CHiLLER: Calibrated Human-in-the-Loop Short-Answer Grading with Grounded Feedback](https://arxiv.org/abs/2611.36012)

**<font color=#1a73e8>作者：</font>** Pranav Raikote, Korbinian Randl, Ioanna Miliou 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) offer promising capabilities for automated grading, but their adoption in educational assessment raises concerns about grading reliability, transparency, and student data privacy. We present CHiLLER, an on-premise, human-in-the-loop grading system built on open-weight LLMs. The system combines calibrated confidence-based routing, which selectively defers uncertain predictions to teachers, with gradient-based token attribution and retrieval-grounded feedback from course materials. Teachers can inspect predictions, adjust grades, and provide corrections for subsequent model adaptation. Evaluated on 180 held-out student answers, the system routes only 16.1% of answers for human review while capturing 75% of large grading errors. By integrating selective grading, explainability, and source-grounded feedback in a locally deployable architecture, CHiLLER offers a practical approach to AI-assisted assessment that preserves teacher oversight and avoids transmitting student data to external providers.

---


### 133. [AbstentionOPSD: One Example Is Enough to Change When a Reasoning Model Abstains](https://arxiv.org/abs/2611.36016)

**<font color=#1a73e8>作者：</font>** Jiaxu Li, Renjie Gu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When a reasoning model encounters a problem with a missing premise, its chain of thought often diagnoses the missing information explicitly -- yet overrides that diagnosis, invents a convenient assumption, and commits to a fabricated answer. Prompting the model to abstain helps only partially at inference time, while conventional post-training assumes that calibrating abstention in weights requires curated datasets of answerable and unanswerable queries. We challenge this assumption with AbstentionOPSD, on-policy reverse-KL self-distillation from a frozen, abstention-prompted copy of the model itself on a single unlabeled unanswerable example. Across the Qwen3 reasoning family, ten gradient updates on one arithmetic problem with zero ground-truth labels unlock calibrated abstention across seven benchmarks spanning mathematics, history, and graduate-level science, cutting unanswerable reasoning length roughly in half and outperforming full-dataset training over more than a thousand examples on Qwen3-4B and Qwen3-8B. Controlled ablations and mechanistic analyses reveal why: the single-example update concentrates into a low-rank subspace orthogonal to deduction and safety refusal, leaving latent premise detection intact while collapsing override unfaithfulness nearly ten-fold.

---


### 134. [Clinical Reports Are Not Image Captions](https://arxiv.org/abs/2611.36039)

**<font color=#1a73e8>作者：</font>** Ömer Faruk Durugöl, Jiayi Wang, Teodora Spasojevic 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models for 3D computed tomography (CT) learn from scans paired with radiology reports, yet most treat the report, whole or in pieces, as a caption. A report is closer to a checklist: it states dozens of findings, many of them negative, each in a small part of the scan, and often says where. We propose STAT (STatus-Aligned Typed findings), which supervises every reported finding, with its status and its stated location, on the patch tokens of the scan. An open-weight language model rewrites each report sentence into typed findings: a finding name, a status of present, absent, or uncertain, and a location. The status sets the target, so a negated mention never trains its finding as present. Each finding is scored against all patch tokens by log-sum-exp pooling, and its lobe or side is predicted at the tokens it selects, without masks or boxes. Only a linear head of 0.65M parameters is trained between frozen encoders, so one design choice can change at a time. On these encoders, report sentences add about 20 points of AUROC over whole reports in-domain, typed findings add 4 more, more than half of it through the status, and patch tokens and the CT encoder (over a natural-image one) add 2 to 6 each. Trained on these weak labels, which include the benchmark findings, STAT reaches the highest zero-shot macro AUROC on in-domain chest CT (87.7), chest CT from an external hospital (82.8), and abdominal CT (92.3), ahead of models that train their encoders. It outperforms prior zero-shot models, which also train on labels of the benchmark findings, by 2.1 points in-domain and 3.9 at the external hospital, where the prior state-of-the-art zero-shot model scores 78.9 and the classifier 79.6. The same head points at findings and organs without mask supervision, and training stated locations as words lifts organ words from 42% to 58% on their organ.

---


### 135. [A Masked Future Is Not a Hidden Future: Keeping MXFP8 Attention Causal](https://arxiv.org/abs/2611.36044)

**<font color=#1a73e8>作者：</font>** Pushkar Patel, Romit Jain, Tejesh Bhalla  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Causal attention must prevent future tokens from influencing earlier predictions, including during parallel training and prompt prefill. Its cost grows quadratically with sequence length, making lower-precision arithmetic an attractive way to accelerate these computations. MXFP8 enables fast eight-bit matrix products on NVIDIA Blackwell GPUs, but sharing quantization scales across tokens can break causality. In Transformer Engine's stock MXFP8 attention, a masked future token can change how an earlier value is rounded and alter an earlier prediction. We demonstrate this dependency in released language models and present a causal attention kernel that removes it. Within value blocks containing both visible and future tokens, our kernel uses token-local scales and folds them into the corresponding attention weights, retaining native MXFP8 for both forward matrix products. We support training with a causal dequantized-input backward and inference with an MXFP8 KV cache. On Qwen3-4B-Base at 32K context, our kernel reduces full-sequence versus prefix disagreement on the most likely next token from 0.416% to 0.021%, close to the BF16 reference of 0.015%. In end-to-end Qwen3-4B training at 32K, our recipe improves throughput by 4.9% and reduces peak memory by 5.2% relative to BF16. For single-request inference, it improves Qwen3-4B decode throughput by 3.8-9.9% over vLLM with FP8 attention and an FP8 KV cache at 4K-32K context, with broadly comparable throughput on Qwen3-14B.

---


### 136. [VASP: Visual-anchored Agent for Scientific Poster Generation](https://arxiv.org/abs/2611.36048)

**<font color=#1a73e8>作者：</font>** Huihan Wang, Jiatian Chen, Yiming Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scientific poster generation condenses a paper into a single page, where visual evidence must remain legible and clearly support the paper's central claims. Existing approaches exhibit two mismatches: a layout mismatch, in which text arrangements or templates constrain visual evidence regardless of its scientific importance, and an execution mismatch, in which models estimate geometry that programs can compute directly. Consequently, key evidence can be compressed or incompletely extracted, while refinement focused on space utilization leaves its association with the claims it supports unchecked. We address both mismatches with VASP, a visual-first framework that combines semantic reasoning with precise execution. Vision-Centric Anchoring makes key visual evidence the basis of layout construction, with its scientific role guiding spatial allocation and the arrangement of related claims. Semantic-Geometric Decoupling assigns scientific interpretation and design decisions to LLMs, while programs compute figure boundaries and check spatial constraints derived from explicitly declared claim-evidence relations. This division supports intact evidence extraction and iterative refinement guided by the intended scientific organization. We further introduce two criterion-level benchmarks that assess visual presentation and author-informed key-information coverage. On the 100-paper Paper2Poster evaluation set, VASP achieves the highest visual-presentation score (94.3 vs. 88.1 for the strongest existing approach) and Paper2Poster VLM-judge score (3.71 vs. 3.52). It also achieves 94.3 mAP in figure extraction, compared with 84.1 for ResearchStudio's agent loop, with complete crops for all 100 sampled figures, and preserves more author-informed key information than existing fixed-canvas approaches. Code is available at this https URL.

---


### 137. [Simplicity is Enough: ReAct Agents for Prompt Optimization](https://arxiv.org/abs/2611.36061)

**<font color=#1a73e8>作者：</font>** Andrei Dumitrescu, Andrei C. Rusu, Adrian Catalin Badea 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Prompt optimization has recently been approached with increasingly specialized search procedures and evolutionary frameworks. In this work, we ask whether such complexity is necessary to achieve competitive performance. We introduce ReAPO (ReAct Agents for Prompt Optimization), a lightweight framework that casts prompt optimization as an agentic process built around a ReAct loop augmented with evaluation and reflection tools. Rather than relying on bespoke optimization machinery, ReAPO iteratively refines prompts through error analysis, reflective reasoning, and validation against the optimization objective. We evaluate ReAPO on several established benchmarks spanning multi-hop question answering, mathematical reasoning, fact verification, instruction following, and privacy-conscious delegation, as well as on real enterprise agentic tasks. Across these settings, this agentic optimizer can match or outperform specialized prompt optimization methods, with 2-7x fewer evaluation rollouts and a lower API cost on the public benchmarks. We also report confidence intervals over multiple independent runs and show that single-run evaluations on small benchmarks can give a misleading picture of relative performance, since LLM variance may obscure true gains. Taken together, our results suggest that effective prompt optimization need not depend on increasingly elaborate search procedures and that agentic methods can provide a more efficient alternative.

---


### 138. [SEARS: Semantic Expert Allocation with Retention-guided Synthesis for Multimodal Continual Instruction Tuning](https://arxiv.org/abs/2611.36074)

**<font color=#1a73e8>作者：</font>** Huaijie Wang, De Cheng, Jie Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Real-world vision--language applications require multimodal large language models to continually adapt to new domains and instruction requirements. Multimodal continual instruction tuning must preserve both visual understanding and adherence to earlier instruction-defined task goals and response requirements. Expert-based adaptation can mitigate inter-task interference by retaining task-specific capabilities in separate modules. Instructions provide a natural cue for selecting these modules. However, we observe that most tasks have distinct instruction semantics, whereas some exhibit substantial overlap, making instruction-based selection between task-specific experts ambiguous. The challenge is therefore to organize experts according to instruction semantics while preserving earlier functions when experts are reused for new tasks. To address this challenge, we propose Semantic Expert Allocation with Retention-guided Synthesis (SEARS), which combines instruction-guided expert allocation with post-training adaptive synthesis. It retains task-specific instruction prototypes while selectively allocating or reusing projector-- Low-Rank Adaptation (LoRA) experts, termed logical roots, based on instruction similarity. For reused roots, Adaptive Retention Synthesis (ARS) combines historical and newly adapted effective LoRA weights, incorporating new-task adaptation while limiting interference with previously learned capabilities. Relative weight amplitudes determine the initial update proportion for each weight, and change confidence adjusts the retained fraction based on the strength of the change relative to an empirical module-wise scale. Truncated SVD restores the prescribed rank, and ARS adds no learnable parameters or stored importance statistics.

---


### 139. [Underdraw: Curve-Space Completion for Amodal Image Vectorization](https://arxiv.org/abs/2611.36075)

**<font color=#1a73e8>作者：</font>** Mengnan Jiang, Eva Heckert, Michele Franco Adesso 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Image vectorization converts raster images into editable vector graphics, yet conventional methods often reproduce only what is visible: shapes cut by a foreground layer stay cut, and the cut shows as soon as that layer is moved. Some recent approaches recover the hidden content by completing it in pixel space and converting the result back to vectors. We instead complete the occluded shapes in curve space. A large-scale census of published SVGs, whose layers retain what designers drew beneath foreground elements, shows that contour truncation and fragment separation dominate real occlusions, that the geometric heuristics we tested recover only a limited share of the hidden shapes, and that a sizable share of occlusion boundaries hide nothing, so forced completion does harm. We therefore build Underdraw around a small language model over SVG commands: conditioned on the visible curves, it predicts the curve segments that span each gap, or returns KEEP to leave the base reconstruction unchanged. To give the model geometric context of the kind it was trained on, a full-image anchor map, predicted in a single forward pass and supervised by designer-placed anchors and the junctions of the planarized visible geometry, provides global anchor cues; a layered fitter combines these cues with visible contours and estimated layer order to recover compact visible paths and the gap endpoints for completion; and constrained assembly integrates the predicted curves into the layered SVG. Generative inference is thus confined to the missing vector geometry, with no pixel-space synthesis and no subsequent raster-to-vector conversion. Experiments show that Underdraw recovers occluded shapes that visible-only vectorization leaves truncated while preserving the fidelity of the visible reconstruction, all within a lightweight raster-to-vector pipeline.

---


### 140. [From Source Bias to Target Evidence: Progressive Context Refinement for Vision-Language Models](https://arxiv.org/abs/2611.36077)

**<font color=#1a73e8>作者：</font>** Dingyu Zhang, Jiaxin Qi, Yan Cui 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large Vision-Language Models (LVLMs) have demonstrated strong reasoning capabilities through In-Context Learning (ICL), performing novel tasks via few-shot demonstrations without parameter updates. However, the success of current ICL heavily relies on the independent and identically distributed (IID) assumption, requiring fully annotated support sets that share the same distribution as the test queries. In open-world applications, this ideal condition is frequently violated, leading to a critical yet underexplored challenge: the inherent ``imperfection'' of available support data. To bridge this gap, we formalize a novel and practical ICL setting termed Hybrid-Context ICL (HC-ICL), which constructs a heterogeneous support set by integrating data from two realistic but suboptimal scenarios: (1) labeled out-of-distribution support sets, which suffer from severe domain shifts, and (2) unlabeled in-distribution support sets, which contain test samples without ground-truth annotations. Under this paradigm, we investigate whether and how effectively combining these sources can overcome the limitations of relying on either source alone. Crucially, our analysis reveals fundamental alignments and contrasts between HC-ICL and traditional ICL mechanisms. Building upon these insights, we propose Progressive Arbitration of Contextual Evidence (PACE), a novel framework explicitly designed to guide robust hybrid-context reasoning. Extensive experiments demonstrate that our method establishes a strong baseline for this challenging setting, paving the way for practical multimodal ICL in the wild.

---


### 141. [TAPD: TTS-Guided Acoustic Policy Distillation for Paralinguistic Generation in Speech Language Models](https://arxiv.org/abs/2611.36091)

**<font color=#1a73e8>作者：</font>** Tianyu Peng, Yingzhuo Deng, Jiajun Zhang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> TTS-synthesized speech has become a common source of supervision for fine-tuning speech language models. However, this kind of TTS-synthetic SFT treats TTS models only as offline teachers and provides no feedback on the student's online generation, leaving the student's on-policy acoustic errors such as flattened emotion, unstable speaking rate, and inappropriate loudness uncorrected. We propose TAPD, a TTS-guided acoustic policy distillation framework that uses a frozen controllable TTS model as a lightweight acoustic teacher for speech LLM (student) post-training. After each student rollout, TAPD evaluates the cumulative speech prefix at each audio-chunk boundary and assigns the tail-region teacher-forcing NLL associated with the newly appended chunk as localized feedback. This feedback is mapped to the student's audio-token policy without requiring shared tokenization, output space, or teacher logits, enabling heterogeneous acoustic distillation. Experiments on multiple paralinguistic dimensions with two TTS teachers show that TAPD consistently achieves the best student-side average instruction-following rate. It outperforms matched TTS-synthetic SFT by 5.53 and 5.06 percentage points under the two teacher settings, respectively. Score validation and ablation studies further confirm the effectiveness of TTS-derived acoustic feedback, chunk-level credit assignment, and selective distillation.

---


### 142. [RadContour: Can Frozen Multimodal LLMs Segment 3D Medical Images?](https://arxiv.org/abs/2611.36109)

**<font color=#1a73e8>作者：</font>** Abdullah Hamdi, Carlos Hinojosa  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Segmenting anatomies and pathologies in 3D medical images underpins diagnosis, treatment planning, and disease monitoring. Yet dense 3D labels are among the scarcest data in medicine, and segmentation models trained on them generalize poorly beyond their training distribution. General-purpose Multimodal Large Language Models (MLLMs) are not trained to segment volumes, but they already know much of the anatomy and radiology a clinician describes in words. We present RadContour, a training-free pipeline that turns a frozen MLLM into a text-prompted 3D segmenter of CT, MRI, and PET volumes, drawing outlines on slices, much as radiologists contour a lesion. The MLLM is the only vision component. It plans the target from a free-text prompt, localizes it in 3D from coarse to fine, and traces closed outlines on a few keyframes. Deterministic geometry then assembles the outlines into a 3D mask. We evaluate RadContour zero-shot on 17 public CT, MRI, and PET benchmarks spanning 923 volumes. On nine tumor and lesion benchmarks, RadContour matches the mean Dice of the trained state of the art on identical cases (58.7 vs. 58.4) and more than doubles that of every other trained text-promptable model. On soft-tissue sarcoma, it nearly doubles the Dice of the best trained model (76.5 vs. 39.3). Across 25 backbone MLLMs, accuracy follows backbone strength with an unchanged pipeline.

---


### 143. [Origami as a Real-Image Benchmark for Procedural State-Transition Reasoning](https://arxiv.org/abs/2611.36124)

**<font color=#1a73e8>作者：</font>** Ikumi Numaya, Reina Akama, Kise Yoshida 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> General-purpose embodied AI systems are increasingly expected to interpret multimodal instructions and perform fine-grained physical tasks. However, many manipulation benchmarks provide limited support for jointly evaluating procedural correctness, local geometric sensitivity, and human-guided correction. We propose origami as a benchmark based on real images for procedural state-transition reasoning. Origami requires precise operations such as tucking, inserting, reversing, and folding overlapping layers, making it a focused domain for studying physical state transitions. We introduce OrigamiTrace, a dataset of step-by-step folding images, textual entries, and difficulty annotations, and define two tasks, i.e., autonomous state transitions from multimodal instructions and human-guided collaborative transitions. Unlike crease-pattern- or diagram-based origami benchmarks, the proposed benchmark is grounded in photographs of actual intermediate folding states. In an initial simulator-based evaluation, we use three multimodal LLM controllers to evaluate procedural understanding, action-interface grounding, and retry-based correction.

---


### 144. [PSE: Analyzing Long-Horizon LLM Agents by Decomposing Tool Use into Planning, Selection, and Execution](https://arxiv.org/abs/2611.36134)

**<font color=#1a73e8>作者：</font>** Lang Cao, Hanbing Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents solve complex tasks through long-horizon interactions with APIs and tools. Existing evaluations primarily measure end-to-end task success or assess individual tool-use capabilities separately, leaving their downstream effects on task completion less understood. Meanwhile, growing efforts to improve tool use across complex tasks highlight the need to identify which capabilities most affect overall performance. We introduce PSE, a controlled evaluation framework that decomposes the agent loop into three atomic capabilities: tool planning, tool selection, and tool execution. We substitute a weaker LLM in one component at a time while keeping the others fixed and evaluate final task success. Our results show that replacing the planning component causes the largest overall decline in task success, suggesting that tool planning is a key performance bottleneck. We further observe substantial performance gains from adding domain instructions, suggesting that effective tool planning is closely related to an LLM's understanding of domain-specific workflows. These findings suggest directions for future LLM agent development and optimization.

---


### 145. [Negotiating Future Visions with AI-Generated Images in Cooperative Design Workshops](https://arxiv.org/abs/2611.36135)

**<font color=#1a73e8>作者：</font>** Yuki Kubota, Kazushi Maruya, Maki Ogawa 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Generative AI is increasingly used to support collaborative creative practices, yet less is known about how AI-generated images reshape multiparty discussions through repeated cycles of revision. We examined a workshop in which participants envisioned future cities and technologies with AI-generated images. Drawing on audio-recorded discussions and other materials, we conducted a process-oriented qualitative analysis informed by the concepts of staging negotiation spaces and intermediary objects. Our analysis revealed four interrelated dynamics. (1) AI-generated images selectively materialized participants' concerns and sometimes introduced unexpected elements. (2) Participants interpreted and negotiated these images as provisional representations. (3) Through successive rounds of discussion, participants elaborated visual and spatial aspects of future cities, while purposes, situations of use, and infrastructural conditions received less sustained attention. Importantly, some concerns receded from subsequent discussions without being explicitly rejected, and such shifts were not always recognized as they evolved. (4) AI-generated images could also reshape participation by making some participants' contributions more central to subsequent exchanges. Our findings suggest that successive AI-generated images can reshape the negotiation space of cooperative design by making some concerns and participants' contributions more prominent than others, sometimes without explicit collective decisions. This highlights the importance of tracing how discussion topics and participation evolve across image revisions, and of developing AI tools and facilitation practices that make these shifts visible and help groups revisit concerns that have receded from discussion.

---


### 146. [Beyond Heuristics: Learning to Compress Visual Tokens for Video Large Language Models](https://arxiv.org/abs/2611.36139)

**<font color=#1a73e8>作者：</font>** Xiao Zhang, Wang Zeng, Sheng Jin 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video large language models (Video LLMs) incur substantial computational overhead from excessive visual tokens. Most existing video token compression methods rely on training-free, hand-crafted heuristics, limiting their adaptability to diverse video content. Although recent learnable approaches introduce trainable mechanisms for token compression, they often remain constrained by predefined compression rules or require additional alignment training. To address these limitations, we propose COMPACT, a novel learnable framework for video token COMpression via Prototype-guided Adaptive ClusTering. Specifically, COMPACT first constructs representative visual prototypes through position-aware cross-frame clustering and subsequently refines them through attention-based interactions among prototypes and with the dense visual tokens. Based on the refined prototypes, COMPACT combines the initial token-to-prototype similarities with learned affinities to obtain differentiable soft assignments, which guide the weighted aggregation of original visual tokens into compact representations. By retaining the original visual feature space, this design eliminates the need for additional alignment training. Extensive experiments on five video understanding benchmarks and three representative Video LLMs demonstrate that COMPACT consistently achieves state-of-the-art performance across various visual token retention ratios, substantially outperforming existing methods, particularly under extremely aggressive compression. Our code is available at this https URL.

---


### 147. [Learning When Skills Work: Boundary-Aware Composition for LLM Agents](https://arxiv.org/abs/2611.36142)

**<font color=#1a73e8>作者：</font>** Dingyu Zhang, Jiaxin Qi, Yao Tong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Skill optimization enhances agent capabilities by iteratively refining reusable skill instructions from execution feedback. Guided by distinct strategies and priorities, different optimization methods yield specialized skills that each excel at specific behaviors. Skill composition has therefore been explored to consolidate these skills into a unified one. However, existing composition approaches suffer from three critical problems: instruction conflicts, behavioral granularity mismatches, and context-insensitive behavior transfer. To resolve these problems, we propose History-Based Behavior Transfer (HBT), a framework for conditional skill composition. First, HBT selects a main skill from a set of candidate optimized skills to establish a coherent structural foundation. Second, it isolates behavioral differences from the remaining optimized skills and links them to task-level gains and regressions in their optimization histories. Finally, by contrasting these beneficial and detrimental outcomes, HBT infers explicit applicability conditions for each candidate behavior and integrates the resulting condition-behavior pairs into the main skill for selective activation. Extensive evaluations across diverse benchmarks and skill optimizers demonstrate that HBT consistently outperforms both the best single optimized skills and existing composition baselines. Further ablations on historical evidence and conditional gating confirm the effectiveness of HBT in achieving reliable skill composition.

---


### 148. [Machine Learning-Driven RAG System Design](https://arxiv.org/abs/2611.36150)

**<font color=#1a73e8>作者：</font>** Anastasia Orlova, Nina Gubina, Aleksei Dmitrenko 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Retrieval-Augmented Generation (RAG) has become a standard approach for grounding large language models in external knowledge, yet its performance depends critically on a large number of interacting design choices. Systematic optimization of these choices remains costly, as each configuration must be evaluated through full pipeline execution. In this work, we propose to treat RAG optimization as a prediction problem, using surrogate models to approximate the functional dependencies between configuration parameters and performance metrics. Using a stage-wise configurable RAG framework, we conduct large-scale experiments across three chemistry QA domains, systematically evaluating 648 configurations per domain and publicly releasing the resulting datasets of configurations and evaluation metrics. Surrogate models trained on this data achieve strong predictive accuracy ($R^2 \geq 0.84$ across all metrics and domains), and SHAP-IQ-based analysis of the learned models reveals consistent parameter interaction patterns across domains, despite substantial differences in corpus characteristics. We exploit this cross-domain regularity in transfer experiments: surrogate predictions generalize to unseen domains without target-domain training data on two transfer-robust metrics, and achieve full transfer across all six metrics with as little as 10% of target-domain data for selected domain pairs. Finally, we apply surrogate models to optimize RAG configurations over an expanded search space of 61,152 candidates, recovering top-performing configurations in seconds rather than days, with gains of up to +0.09 in key retrieval and generation evaluation metrics. Together, these results demonstrate that RAG design spaces are structured, transferable, and efficiently optimizable via surrogate modeling.

---


### 149. [Quantifying Human-AI Synergy](https://arxiv.org/abs/2611.36154)

**<font color=#1a73e8>作者：</font>** Christoph Riedl, Ben Weidmann  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Humans increasingly collaborate with AI, yet most research focuses on AI's net impact without modeling human-AI performance as a collaborative process. This limits our ability to understand who benefits from AI, and why. We develop a framework to explore the joint contributions of humans and AI. We separately estimate each person's individual and collaborative ability, while accounting for task difficulty. Using data from 667 people answering 396 questions alone and with one of two large language models ($11{,}008$ total answers), we find substantial synergy that cannot be explained by people simply adopting the AI's answers. Applied to a second dataset of one-way AI advice with explanations ($1{,}621$ individuals; $65{,}840$ answers), the same framework finds gains only where the AI is right and losses wherever it errs, showing that it distinguishes collaboration mechanisms rather than finding synergy by construction. We show that collaborative ability is a latent, measurable trait, distinct from individual problem-solving ability: people who perform best alone are not necessarily those who perform best with AI. Distinguishing these two dimensions reconciles whether AI equalizes or amplifies skill: AI acts simultaneously as a substitute for solo ability and a complement to collaborative ability. We find that people who are better at inferring what the AI knows collaborate more effectively with it---but are no better at solving problems when working alone---and that moment-to-moment shifts in perspective-taking predict the quality of the AI's responses.

---


### 150. [RobustOPT: A Human--AI Collaborative Modeling System for Robust and Distributionally Robust Optimization](https://arxiv.org/abs/2611.36162)

**<font color=#1a73e8>作者：</font>** Shuang Jin, Jinbiao Chen, Guoyun Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Robust optimization (RO) and distributionally robust optimization (DRO) help decision makers manage uncertainty, but their practical use requires mathematical reformulation and implementation. Recent systems use large language models (LLMs) to generate code while relying on specialized modeling software to construct these reformulations. Their workflows offer limited support for user interaction, expertise reuse, and reformulation checking. To address these limitations, we present RobustOPT, an LLM-native human--AI collaborative modeling system for RO and DRO. LLMs directly derive explicit reformulations and generate code for standard optimization solvers, without relying on specialized RO/DRO modeling software. Users participate throughout the workflow by clarifying problem assumptions before reformulation, correcting models and customizing memory during reformulation, and revising decisions after solving. A customizable memory module enables users to maintain reusable expert knowledge and independently select Math memory for reformulation and Code memory for implementation. A pointwise reformulation check compares feasibility and worst-case cost at the same decision without requiring a known optimum. Application cases illustrate how uncertainty choices affect decisions and how users reoptimize after partial implementation. Experiments show that the memory module improves evaluation pass rates, while pointwise checks reveal reformulation errors hidden by agreement with a reference optimal value.

---


> [!TIP]
> 当前位于：**101-150**（第 3/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | **101-150** | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-436](./part-09.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
