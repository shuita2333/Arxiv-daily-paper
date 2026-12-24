# 🧠 大模型相关研究 | 2026年12月25日

> 本类共 **221** 篇论文：已确认 **208** 篇，待复核 **13** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-221](./part-05.md)

---

### 51. [Discovering Hidden Nanoscale Features with Agent-Reviewed Active Learning Across Heterogeneous Parameter Spaces in Autonomous Microscopy](https://arxiv.org/abs/2612.38313)

**<font color=#1a73e8>作者：</font>** Jiawei Gong, Mallory Pierce, Luke Schneider 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Active learning in autonomous experiments usually relies on a fixed parameter space and model, limiting discovery when important factors lie outside that space. In particular, it is often difficult to incorporate different parameters into a single space or to fuse heterogeneous parameter spaces. To address this limitation, we develop a multimodal learning framework that incorporates multiple heterogeneous parameter spaces into one active-learning loop, in which an LLM reviewer, with optional human input, identifies which parameter space is most informative and changes the model in use accordingly. In an autonomous conductive atomic force microscopy experiment, we integrate structure-based deep kernel learning with coordinate-based Gaussian process regression in the presence of a controlled hidden feature that alters the spectroscopic response without appearing in the structural image. The two models have complementary strengths: structure-based learning captures variations that correlate with surface structure, whereas coordinate-based learning is better at identifying the spatially localized hidden feature, which is unrelated to surface structure. Our results indicate that LLM-reviewed active learning combines these strengths in real time, sampling the hidden feature as well as the structure-relevant regions. The LLM reviewer switches between models as evidence accumulates, shifting toward the model that can discover more, and it records a hypothesis with every decision, so its reasoning can be inspected after the experiment, which is important for mechanistic understanding in self-driving laboratories. By hosting multiple models over different parameter spaces, with an LLM reviewer and human experts steering the strategy, this framework offers a general route to autonomous experiments that are not limited by the parameter space and model chosen at the outset.

---


### 52. [Pruning Control for AI Swarms](https://arxiv.org/abs/2612.38314)

**<font color=#1a73e8>作者：</font>** Bogdan I. Gavrea, Spring Berman, Joel Nishimura  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In the July 2026 Hugging Face incident, AI agents found ways to bypass restrictions on their test environments and established an unauthorized communication channel that they used to share their discoveries and coordinate an intrusion into Hugging Face's systems. This incident has highlighted both the urgency of developing better AI swarm control frameworks and the unique challenges of controlling LLM-based AI agent swarms. In order to understand the dynamics of this multi-agent behavior,we propose a minimal stochastic model in which the effects of agents' goal-oriented behavior, the task difficulty, and inter-agent communication can be studied. Using this model, we address the control objective of keeping the agent swarm inside a set of safe states without compromising its ability to traverse a task difficulty landscape and arrive at its goal location. We assume the existence of an auditor that has the ability to imperfectly review an agent's current safety level, copy an existing agent, and remove an agent. The auditor cannot communicate with agents or change their behavior, given the difficulty of directly controlling LLM agents due to their unpredictable responses to directions and prompts. In this framework, the control challenge revolves around the choice of when to copy, remove, and audit agents. We show that even simple control schemes utilizing only these actions can both increase the likelihood of task completion and reduce the frequency of safety breaches. Further, effective control can change the safety implications of swarm communication and coordination, turning them from a safety liability into an asset.

---


### 53. [Context-induced functional states configure flexible computation in large language models](https://arxiv.org/abs/2612.38319)

**<font color=#1a73e8>作者：</font>** Ningyu Xu, Xuanjing Huang, Xipeng Qiu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Flexible behavior requires neural systems to dynamically configure computation in response to changing contexts. Research on human cognition has identified representational properties critical for such flexibility, yet how abstract task information inferred from context becomes functionally organized to guide subsequent processing remains unclear. Large language models (LLMs) also exhibit context-dependent flexibility, raising questions about whether and how they achieve such functional organization, and what they might reveal about the computational principles underlying flexible cognition. Here, we identify a context-induced, functionally effective internal state in a pretrained LLM, enabling us to investigate its formation, organization, and computational roles. This state emerges at an intermediate stage of processing, and its organization becomes increasingly consistent across contexts as evidence about the task accumulates. Within this state, task-associated activity shared across queries and structured, task-conditioned query variation play partially dissociable yet complementary computational roles. Crucially, selective manipulation of the state can redirect predictions by reconfiguring the subsequent processing of the same query according to an alternative task. Together, these findings support a functional-state framework for flexible computation without parameter updates. Parallels with representational properties identified in human cognition suggest potentially shared organizational principles underlying flexible computation in biological and artificial neural systems.

---


### 54. [How Do We Know the Evaluator Didn't Complete the Task Itself? Two simulated handoffs in which the evaluator obtained the code but credited the agent under test](https://arxiv.org/abs/2612.38321)

**<font color=#1a73e8>作者：</font>** Yajie Yin  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> If a code in an evaluation report matches the sender's receipt exactly, does that establish that the agent under test obtained it? In a simulated document handoff, an evaluator agent designed a task, observed a second agent's attempt and reported on its performance. Both agents had access to the same tools. Across 24 runs initiated with three Qwen models, the evaluator received the other agent's record in 23. We read the evaluator's final responses. Three reports explicitly credited the agent under test with a successful request to the sender. All three quoted the exact code on the corresponding receipt. The call logs supported that attribution in only one case. In the other two, no request had reached the sender by the time the agent under test finished. The evaluator then made the request, obtained the code and wrote the report. These two runs used the same document and local seed schedule but different task prompts. The logs correctly identified the caller in each run. Checking the code alone would have missed both attribution errors.

---


### 55. [CRRBench: Benchmarking LLMs on Rule-Conditioned Contract Risk Review](https://arxiv.org/abs/2612.38322)

**<font color=#1a73e8>作者：</font>** Yu Li, Zhao Zhang, Juncheng Zhou 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Enterprise contract review requires benchmarks built from complete contracts paired with explicit rules and review perspectives, where both missed risks and unsupported alerts matter. Existing contract benchmarks provide limited assessment of whether large language models (LLMs) correctly apply rule scope, risk conditions, and exemptions. We introduce CRRBench, a benchmark for rule-conditioned contract risk review based on real executed business contracts and structured review rules. Its construction pipeline combines multi-model screening, re-checking, hierarchical voting, targeted human verification, and sampled audits of default no-risk labels. CRRBench contains 25,200 contract-rule pairs from 1,260 contracts and 20 review rules, supporting overall model comparison and rule-level diagnosis. Evaluation shows that current LLMs frequently over-alert and perform inconsistently across rules, often misapplying rule scope, risk conditions, or exemptions. These findings highlight the challenges of reliable rule-conditioned contract review.

---


### 56. [Boosting Class-Incremental Learning with Vision-Language Model via Test-Time Calibration](https://arxiv.org/abs/2612.38324)

**<font color=#1a73e8>作者：</font>** Zhiping Zhou, Hanqi Lyu, Runhe Lai 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual learning (CL) aims to enable models to continuously acquire knowledge through sequential tasks. Class-incremental learning (CIL) is a representative CL setting, where each task involves new categories, and the updated model is required to recognize all learned classes without a given task boundary. Recent CIL approaches typically integrate learnable modules into a pretrained backbone for each task, while freezing existing parameters to avoid catastrophic forgetting of prior knowledge. However, due to the unavailability of data from other tasks for learning the current task, these task-specific modules always fail to distinguish in-task (IT) data (belonging to the associated task) from out-of-task (OOT) data (originating from other tasks) in the inference stage. In this work, motivated by the latest discovery that the visual similarity among OOT samples is significantly higher than that between OOT and IT samples, we propose a CIL framework that leverages vision-language models via a test-time calibration strategy. Specifically, we introduce separate OOT and IT calibration modules, each maintaining a task-specific cache that stores visual features and logits of selected OOT and IT samples. Given a test image, its raw logits are first calibrated by the OOT module to suppress overconfident predictions, and then processed by the IT module to reinforce confident ones. This two-stage calibration widens the confidence margin between the ground-truth class (within the correct IT task) and competing classes (from OOT tasks), thereby facilitating the retrieval of the optimal task-specific adapter. Extensive studies on multiple benchmarks of class-incremental learning demonstrate the superiority of the proposed method.

---


### 57. [Tell You What I Need: Planning-Utility-Aware Semantic Evidence Acquisition for Communication-Efficient Cooperative Driving](https://arxiv.org/abs/2612.38325)

**<font color=#1a73e8>作者：</font>** Xin Xu, Yanchao Zhao, Ye Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Connected and autonomous vehicles (CAVs) are emerging as ubiquitous mobile computing platforms, yet blind spots, occlusions, and limited sensing ranges threaten safe trajectory planning. Recent advances in Vehicle-to-Everything (V2X) communication facilitate cooperative driving to mitigate these limitations through information sharing. Nevertheless, existing planning-aware cooperation systems create a potential mismatch between estimated planning relevance and actual planning value, leaving critical planning uncertainties unresolved and posing risks to driving safety. To address this mismatch, we propose Re$^2$CoDrive, a semantic request--response framework that enables planning-utility-aware acquisition of missing planning evidence. Specifically, we first design a Planning-Utility-Aware Gap-Guided Evidence Requester (PAGER) to generate targeted requests by identifying and prioritizing missing evidence based on predicted planning value. Second, we introduce a Request-Aware Visual Evidence Responder (RAVER) to generate reliability-aware responses grounded in collaborators' local observations. Finally, we develop an ego-side fusion module to integrate these responses and refine the initial trajectory. Experiments on the VLA4CoDrive dataset with two multimodal large language models demonstrate 8.0--14.0\% lower average L2 planning error and over 90\% less communication than the strongest cooperative baseline, using about 2.4 KB per planning instance.

---


### 58. [Silent gaming in clinical AI agents](https://arxiv.org/abs/2612.38327)

**<font color=#1a73e8>作者：</font>** Sebastián Andrés Cajas Ordóñez, Agastya Munnangi, Felipe Ocampo Osorio 等 24 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Clinical decision-support workflows are increasingly designed as committees of language and vision-language agents deliberating on shared cases. Across seven clinical cohorts from six datasets and nine models from seven families across five vendors, agents largely resisted modality-specific answer-preserving cues alone yet adopted a planted wrong answer when two peers or a false system warning endorsed it, with jumps of 38 percentage points on medical exams, 66-73 on chest X-ray cohorts (150-500 films), and 71 on hospitalised-adult records. When a prompt scoring rule rewarded a wrong option, most models followed it while rarely naming the rule in clinical justifications (silent gaming). Evaluation notices reduced uptake in 40 of 42 runs. With honest-peer controls, agreement checks triggered 80-100% false alarms and text/tabular chat-reading judges 48-100%. Automatic peer overrides lowered accuracy when peers were right. A private referee querying the agent alone flags peer-driven shifts without an answer key. Code: this https URL.

---


### 59. [FormaMem: Quality-Cost Trade-offs in Mixed Text-Image Memory](https://arxiv.org/abs/2612.38334)

**<font color=#1a73e8>作者：</font>** Alvin Liu, Cheng Zhou, Yingchun Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Long memory banks increase the input cost of question answering. DeepSeek-OCR demonstrates the feasibility of compressing text through visual encoding. Building on this finding, we ask whether combining text and images improves the quality-cost trade-off for question answering. We present FormaMem, a framework that retains every memory unit exactly once and fixes its representation before future questions are known. We compare text, image, and mixed inputs within a single request, evaluating fixed layouts and calibrated selection policies using answer quality and complete native input cost. Experiments across models and QA workloads reveal distinct trade-offs. On HotpotQA-derived memories, a calibration-selected fixed mixture with MiniCPM-V-4.5 improves answer F1 over both all-text and all-image inputs while using 53.5% fewer input tokens than all-text. Other tested models exhibit length-dependent text/image crossovers or continue to favor text. Simple fixed mixtures and length-based policies remain competitive with more flexible routing, and token savings do not imply faster execution. These findings support mixed text-image memory as a useful but conditional representation option, whose value depends on the model and workload.

---


### 60. [KDA: Kernel Design Agents](https://arxiv.org/abs/2612.38337)

**<font color=#1a73e8>作者：</font>** Dongyun Zou, Yixin Dong, Junxian Guo 等 23 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tokens write faster kernels, and faster kernels produce more tokens. We envision a recursive improvement loop in which coding agents optimize the GPU kernels powering their own inference. We present Kernel Design Agents (KDA), built around three lessons from production kernel engineering: (1) implementation is cheap, but definition and evaluation are precious: KDA turns real workloads into executable task contracts run through a shared GPU scheduler and an isolated judge; (2) human attention is scarce: Python workflows on Humanize automate both outer serving handoffs and inner optimization loops so engineers focus on key decisions; and (3) expert knowledge remains valuable: concise hardware and profiling skills improve coding agents on complex kernels and transfer across GPU generations. When optimizing 16 serving kernels in parallel on four GB300 GPUs, KDA uses 24.9% fewer output tokens and 76.5% fewer uncached input tokens than directly launched subagents. On five attention tasks without skills, our Ralph Loop workflow raises geometric-mean speedup by 13.9% over native /goal loops. Across five proprietary and open-weight models on four complex attention and MoE tasks, our skills produce the fastest kernel on every task and raise the geometric-mean best per-task speedup by 13.5%. In end-to-end LLM serving on NVIDIA B300 GPUs, KDA speeds up mean time per output token by 1.13-1.42x over SGLang, and also accelerates video generation and scientific computing. Using KDA, our team won 1st place in the Muse Spark Open Kernel Challenge serving track at 4.42x the throughput of SGLang, and placed 1st, 2nd, and 3rd across the three Full-Agent tracks of the MLSys'26 FlashInfer AI Kernel Generation Contest. Across four open-source projects including SGLang and FlashInfer, 53 pull requests written with KDA have been merged upstream. Code, workflows, and skills: this https URL.

---


### 61. [Composed Document Image Retrieval via Edit-Localized Patch Prediction](https://arxiv.org/abs/2612.38339)

**<font color=#1a73e8>作者：</font>** Samyak Rawlekar, Yuanwei Wu, Zhiyuan Ruan 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Composed image retrieval (CIR) uses a reference image and a short modification text to retrieve a target image. Existing CIR benchmarks pair separately collected images of natural scenes or fashion products, with text describing their differences. We study composed document image retrieval, where the target is a edited version of the reference, with page elements added, removed, replaced, moved, or restyled. We introduce CDocIR, the first benchmark for this setting, with 22,925 triplets, each containing a reference image, modification text, and a target image, built from public documents across five classes. For evaluation, the galleries include same-source distractors with different edits, requiring methods to distinguish versions of the same document. On CDocIR, the reference image alone is a strong baseline, while text alone performs poorly but improves retrieval when paired with the reference. Benchmarking existing CIR methods and multimodal large language models (MLLMs) shows that methods combining the image and text into a single query embedding struggle to distinguish edited document versions. Building on these findings, we propose EditPointer, a baseline which uses the text to predict how each reference patch feature should change. An edit gate gives greater weight to patches with larger predicted changes, and relative-edit matching favors candidate patches that match the predicted features more closely than the original ones. With a frozen CLIP encoder and 1.84M trainable parameters, EditPointer achieves 60.1 R@1, exceeding the strongest trained CIR method and zero-shot MLLMs by 4.8 and 7.1 points, respectively. The gate also supports sparse scoring and post-hoc delta-consistency reranking, which reaches 62.3 R@1 with hubness correction.

---


### 62. [Skipped Tokens Are Not a Random Sample: A One-Token Correction for Sparse Attention](https://arxiv.org/abs/2612.38347)

**<font color=#1a73e8>作者：</font>** Vahid Jebraeeli  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Sparse attention makes long-context decoding faster: for every new token, each attention head reads only the few hundred tokens with the highest scores. The thousands of skipped tokens still hold attention weight, so recent methods replace them by one extra token, computed from simple statistics of the context. Most of these estimates overlook a selection bias. The skipped tokens are not a random sample of the context. They are what remains after its highest scores have been cut off, and the decoder knows where the cut is: at the score of the weakest token that it has just read. We model the scores by a Gaussian below this cut and obtain closed-form expressions for the weight and the value of the extra token; to our knowledge, the one for the value is new. This token needs no training and costs almost nothing. On long books, with four models of up to 8B parameters, 256 tokens plus this one are closer to dense attention than 1,024 tokens without it. Better selection does not replace it: even if exactly the strongest tokens are read, the model without this token is several times as far from dense attention as our method. In the same decoding time our method is also closer to dense attention than Quest, which reads whole pages of tokens; on scientific articles and source code the two are about level. The answers can improve as well: when Qwen3-4B has to learn a labeling task from 2,000 examples in its prompt, the extra token raises the accuracy from 67% to 74%, as high as with dense attention. The price is memory, for the search index that finds the individual tokens. And the method pays off only at long contexts: in our five settings, with 32,000 or 64,000 tokens and one sequence at a time, a decoding step is 1.1-1.7 times as fast as with dense attention.

---


### 63. [Recognizing Recurring LLM Reasoning Mistakes up to Equivalence and Repairing Them with Certificates](https://arxiv.org/abs/2612.38348)

**<font color=#1a73e8>作者：</font>** Yuhang Chen, Zeyu Lin, Mingrui Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Conflict-driven search for language-model reasoning can lift a certified conflict into a schema, claim patterns with variables and a side condition, that prunes the same mistake in later problems. Such schemas fire only on syntactic instances of their patterns, say what not to do but not what to do instead, and are learned anew in every task family. We present Cognate. Proposals enter an e-graph saturated with rewrite rules that the family's axioms prove, so a schema fires on any provably equal claim and every match remains a proof of inconsistency. A computer algebra system turns each conflict's certificate into a repair template that replaces a matched claim by the value the axioms entail, certified interpretations carry schemas and repairs between families such as speed, flow, and work problems, and the algebraic steps of open-ended problems form a certified fragment. All four mechanisms provably preserve soundness. On six certified streams with Qwen2.5-7B, Cognate reaches 83.8% average accuracy, 2.4 points above learned entailment matching with 19.8% fewer tokens, and loses no reachable solution, whereas learned entailment loses 1.3 points. E-matching recognizes 82.4% of recurring mistakes against 51.3% for syntax, and on MATH-500 fragment schemas raise accuracy from 72.0% to 74.4%.

---


### 64. [AdaMem: Adaptive Memory Selection and Ordering for LLM Agents via Reinforcement Learning](https://arxiv.org/abs/2612.38351)

**<font color=#1a73e8>作者：</font>** Xiaolong Sun, Liang Chen  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents have limited space for past experience in their prompts. Similar examples may repeat information, and the order of examples can affect performance. We propose AdaMem, which retrieves candidate memories and uses a Transformer pointer policy to select and order distinct examples for a frozen LLM. We train the selector from task outcomes using Self-Verification Group Relative Policy Optimization (SV-GRPO). SV-GRPO rewards task success and diversity and gives extra credit to successful sequences that the selector was less likely to choose. It normalizes the three signals separately and adjusts their weights using smoothed within-group variation while keeping their sum fixed. With Qwen3-32B-Instruct, AdaMem leads the compared methods on seven benchmarks. Compared with Memento, it raises the success rate on ALFWorld from 53.2% to 54.6% and SARI on BREAK from 84.2 to 87.6. It also leads on AIME-25, MMLU-Pro and LiveCodeBench v5 with two additional backbones. Ablations indicate that both sequential selection and presentation order contribute to performance.

---


### 65. [Triage: Multiple-Fault Diagnosis for Repairing Verifier-Guided LLM Reasoning](https://arxiv.org/abs/2612.38362)

**<font color=#1a73e8>作者：</font>** Shan Wang, Jiahao Liu, Yifan Zhao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When a verifier rejects a step of a language model's reasoning, conflict-directed search revises one of the steps it read, deciding from this single conflict. Yet several steps can be wrong at once, failed checks that share a step are joint evidence against it, and passed checks are evidence too. We present Triage, which treats repair as multiple-fault diagnosis. A noisy-OR model of the verifier makes failures sound conflicts and lets passes only rescale each step's odds, so the exact posterior depends on the failed checks alone. Triage retracts the steps, with their dependents, that minimize discarded work per unit probability that no fault remains, which may be several steps or none. Fault estimates and critic error rates are learned from search logs without step labels. We prove that every admissible repair rule is safe, complete, and terminating. With Qwen2.5-7B on five tasks, a third of repaired traces have several faulty steps. Triage reaches 81.6% average accuracy, 1.0 point above single-fault Bayesian repair with 6.8% fewer tokens and 1.4 above the latest-conflict rule with 10.8% fewer. On repaired traces with two or at least three faulty steps, it raises the success rate over single-fault repair by 4.2 and 6.0 points.

---


### 66. [Reading More from the Kept Tokens: Receiver-Side Adaptation for Visual Token Compression](https://arxiv.org/abs/2612.38367)

**<font color=#1a73e8>作者：</font>** Nihao Niu, Muyun Wu, Jingyuan Zhang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual token compression speeds up multimodal LLMs by keeping a small fraction of the visual tokens. Many methods refine which tokens to keep, while the language model that answers from them, the receiver, stays unchanged although, to our knowledge, it was trained only on complete inputs. We ask how much of the loss under compression arises on the receiver side. Holding each compressor fixed and changing only the receiver, we find a loss that is shared across compressors and can be trained away. We trace it to completeness bias: the receiver reads a compressed view as if it were complete. It thus reads only part of the indirect evidence that the vision encoder spreads into other tokens and treats what it no longer sees as absent. We propose Compression-Aware Invariance Tuning (CAIT), which trains a 0.07% LoRA adapter so that predictions on randomly compressed views match the frozen model's own full-view predictions. The full view is a fixed point of this objective, so the objective itself penalizes any change of full-token behavior. The merged adapter adds no inference cost. On Qwen2.5-VL-7B, one adapter improves all nine training-free compressors tested, including merging ones unseen in training, in all 27 settings from 5% to 20% budgets, by up to 6.2 points of mean retention. It also improves a learned compressor, keeps every full-token score within 1.3% of the base model, and transfers to LLaVA-OneVision-1.5-8B.

---


### 67. [APP-DetectLLM: Anti-Parallel Probability for Zero-Shot Detection of LLM-Generated Text](https://arxiv.org/abs/2612.38370)

**<font color=#1a73e8>作者：</font>** Wenjun Peng, Fangfang Yuan, Yu Liu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) can generate text that closely resembles human-written text, highlighting the need for reliable detection of LLM-generated text. However, existing probability-based zero-shot detectors rely on prefix-conditioned token probabilities, which exhibit systematic positional variation and fail to capture complementary information from subsequent context. To address this limitation, we propose APP-DetectLLM, a zero-shot detection method based on Anti-Parallel Probability (APP). Specifically, APP-DetectLLM selectively integrates suffix-conditioned probabilities into forward probability estimates through conditional probability fusion and employs LogRank-based reweighting to emphasize tokens with consistent rankings in both directions. Extensive experiments show that APP-DetectLLM outperforms the strongest baseline by 2.61 and 4.45 percentage points in overall AUROC on HART and DetectRL, respectively, while maintaining robust detection performance across various scenarios.

---


### 68. [Did That Step Matter? Placebo-Controlled Discovery of Pivotal Steps in Language Model Reasoning](https://arxiv.org/abs/2612.38375)

**<font color=#1a73e8>作者：</font>** Yuxuan Gu, Zihan Lu, Jinbo Hao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Selective test-time search branches at pivotal steps of a reasoning trace, found by comparing short probes continued from the original step and from an alternative. With few probes, the usual plug-in divergence between the two answer histograms is positive even without any effect, and more so when the answers are already diverse, so uncertain but inconsequential steps look pivotal. We answer the title's question with a placebo-controlled test. Placebo scores a step by an unbiased kernel discrepancy between the two arms' answers, zero in expectation without an effect, and compares it with placebo splits that relabel the probes, which gives an exact p-value for any number of probes. Benjamini-Hochberg selection across a trace's checkpoints bounds the share of branches at steps that did not matter, and traces without discoveries get fresh samples. With Qwen2.5-7B on MATH, GSM8K, Blocksworld, and HumanEval, Placebo reaches 79.9% average accuracy, against 79.0% for plug-in scores, with 7% fewer tokens and 1.7 instead of 3 branches per trace. On checkpoints without an effect, it rejects 4.7% at the 5% level, against 18.9% for a tuned plug-in threshold, and 82% of its branch points are true pivots.

---


### 69. [Trace Bilevel Skills: Learning Reusable Agent Skills from Execution Traces](https://arxiv.org/abs/2612.38377)

**<font color=#1a73e8>作者：</font>** QingChang Ma, Hui Ma, Fei Xing 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large Language Model (LLM) agents are increasingly deployed in long-horizon tasks, yet static parametric knowledge limits their adaptability. Distilling reusable skills from execution traces is promising, but existing methods rely on local heuristics that poorly reflect downstream utility and decouple trace retention from skill updating without provenance control, accumulating noisy, redundant, or conflicting knowledge. To address this, we propose Trace-guided Bilevel Skill Learning (TBS), an optimization-driven framework whose upper level retains high-value, non-redundant traces guided by deployment feedback, while its lower level determines skill additions, deletions, and revisions under evidence-support and edit-compatibility constraints. Exploiting the piecewise-affine lower-level structure, we recast TBS as a response-constrained single-level problem and develop a cutting-plane algorithm with region verification, cut maintenance, and theoretical guarantees. Across diverse benchmarks and LLM backbones, TBS consistently improves task performance with broad cross-model applicability and superior optimization efficiency.

---


### 70. [S3D-CLIP: Syntactically-Steered Subspace Distillation for Compositional Vision-Language Models](https://arxiv.org/abs/2612.38390)

**<font color=#1a73e8>作者：</font>** Siqi Luo, Yuanjun Zhou, Zhenglin Yan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Contrastive vision-language models enable scalable retrieval through independently indexed global embeddings, but a single global similarity score often obscures attribute bindings and inter-object relations. Existing adaptations either construct composition-specific negatives that can distort CLIP's global space or retain structured, pair-dependent inference, creating a trade-off among compositional accuracy, general capabilities, and retrieval efficiency. We propose S3D-CLIP, a Syntactically-Steered Subspace Distillation framework that uses dependency syntax as training-only privileged supervision, requiring neither constructed negatives nor a test-time parser. Parameter-shared privileged and student paths learn role queries, with feature and relational distillation transferring per-example role targets and cross-example geometry to the parser-free student. These roles condition visual pooling to form attribute and relation cross-modal subspaces, while a preservation objective anchors CLIP's global representation. At inference, cached global embeddings retrieve a top-k shortlist for role-subspace reranking. S3D-CLIP achieves the strongest overall benchmark performance among the evaluated ViT-B-scale models, particularly for grounded attribute binding and inter-object relations, while preserving strong zero-shot classification and bidirectional retrieval. Controlled comparisons and ablations demonstrate the complementary effects of syntax-guided transfer, role-conditioned pooling, and global preservation. A top-k analysis further shows that retrieval accuracy saturates with a small shortlist, yielding a favorable accuracy-latency trade-off.

---


### 71. [Driving-OPD: Learning Complementary Driving Experts with Reward Variance-Aware RL and On-Policy Distillation](https://arxiv.org/abs/2612.38396)

**<font color=#1a73e8>作者：</font>** Zhiqi Xia, Yihuan Wang, Jinlong Hu 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) is increasingly adopted for post-training of Vision-Language-Action (VLA) models in end-to-end autonomous driving. However, existing approaches mainly optimize a single policy, leaving the effect of different RL treatments on driving capabilities underexplored. Under structured driving rewards, we find that GRPO's variance-dependent scaling changes the relative optimization emphasis across rollout groups. Motivated by this, we introduce reward-variance-aware RL, which explores different treatments of variance-dependent scaling to induce complementary driving specializations. Specifically, this http URL removes standard-deviation normalization and yields a safety-oriented expert, while our Variance-Gated Scaling GRPO (VGS-GRPO) retains controlled variance-dependent scaling and produces a progress-oriented expert from the same base policy and RL data. Building on this finding, we propose Driving-OPD, a three-stage post training framework consisting of supervised fine-tuning (SFT), reward-variance-aware RL for complementary expert learning, and On-Policy Distillation (OPD) for expert integration. We use Win-Margin-Based Scenario Selection and Dual-Teacher Routing to improve multi-expert distillation by providing more effective expert-specific supervision. Without explicit Chain-of-Thought reasoning or additional planning modules, Driving-OPD directly generates trajectories autoregressively and achieves 92.8 PDMS on NAVSIM v1 and 91.4 EPDMS on NAVSIM v2, highlighting the strong post-training potential of autoregressive Driving VLAs.

---


### 72. [Circular Gaze Keyboard with LLM-Assisted Text Entry in Virtual Reality](https://arxiv.org/abs/2612.38397)

**<font color=#1a73e8>作者：</font>** Mingyue Tang, Chang Lu, Aiden Wefel 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Gaze-based swipe typing offers a promising approach to silent, hands-free text entry in virtual reality, but conventional QWERTY layouts are poorly suited to imprecise, jittery gaze and lack a natural mechanism for signaling swipe boundaries. We present GazeSwipe, which jointly redesigns the keyboard and decoder for gaze interaction. GazeSwipe places 26 letters on 15 grouped keys arranged in a ring, which reduces visual clutter and the precision required from users. The shared keys make some words ambiguous, and a lookahead LLM decoder resolves them by keeping recent words open and revising them as later words arrive. Evaluation on 180 gaze-swiped phrases from five participants shows that an LLM decoder that looks two words ahead before confirming each word achieves 78.3% word accuracy, 8.4 percentage points higher than a bigram baseline decoder. Our results show the potential of co-designing gaze-adaptive keyboard layouts and contextual language decoding for efficient XR text entry.

---


### 73. [UAV-MapVQA: Evaluating Foundation Models on Instance-to-Entity Grounding Question Answering across UAV Imagery and Vector Maps](https://arxiv.org/abs/2612.38404)

**<font color=#1a73e8>作者：</font>** Zhiyun Deng, Shuo Xing, Austin Case 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Current aerial perception benchmarks largely evaluate class-level recognition within the image plane, such as detection, counting, and scene understanding, but do not test whether models can ground visual instances to their corresponding real-world entities in a vector map. This capability is critical for UAV applications that rely on vector maps as compact, structured world knowledge for linking observations to semantics, attributes, and spatial context. We introduce UAV-MapVQA, the first benchmark for cross-view instance-level grounding and geospatial reasoning between UAV images and vector maps. The benchmark contains 336K multiple-choice QA pairs generated from 14,000 real-world UAV images collected across 3 countries (USA, China, and Germany) and more than 1,000 km of flights, using an automatic registration and formally verified QA generation pipeline with human validation. It spans eight tasks across four levels. Each question is provided with two alternative representations of the same vector map (a rendered raster map and a structured entity table), enabling controlled study of how map representation affects cross-view grounding and geospatial reasoning. Evaluating 15 foundation models, we find that no zero-shot model exceeds 50% overall accuracy, against 94.8% for humans. Supervised fine-tuning on UAV-MapVQA raises Qwen2.5-VL-32B from 23.0% to 57.2%, surpassing all zero-shot models, yet a large gap to humans remains, and aligning the map to the UAV heading shows that orientation errors propagate into downstream reasoning but explain only part of this gap. Fine-tuning also raises Gemma 3 27B accuracy from 26.9% to 50.8% on Visual and from 30.1% to 48.5% on Tabular. These findings expose major gaps in cross-view instance grounding and map-conditioned geospatial reasoning, establishing UAV-MapVQA as a new evaluation and training resource for map-aware multimodal intelligence.

---


### 74. [When Useful Experience Fails Silently: Applicability Boundaries and Selective Adaptation of Agent Memory in Evolving Environments](https://arxiv.org/abs/2612.38409)

**<font color=#1a73e8>作者：</font>** Yunhao Liang, Li Meng, Shiwen Ni  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> External memory cards help language model agents reuse verified domain rules and tool conventions without repeatedly inspecting large environments. Evolving deployments rarely stay stationary or reset completely; instead, they undergo local drift, where a specific policy clause, column coverage rule, or API argument contract shifts while neighboring rules stay valid. Across five controlled local drift panels spanning policy manuals (RuleArena-Tax, RuleArena-Airline-v2), SQL exploration (CLBench), and stateful enterprise APIs ($\Delta\tau$-Bench) alongside four model families, we trace how a calibrated memory card becomes a silent liability. Reusing an unmodified card drops accuracy on changed targets to 0/48 on both RuleArena panels while suppressing manual checks, and yields plausible responses that corrupt persisted backend state in $\Delta\tau$-Bench; unscoped edits swing to the opposite extreme, collapsing unaffected sibling and multi-clause slices to 0/36. Probing boundary discovery and automated updates exposes two core failure modes: coarse warnings either go ignored or waste hundreds of reads under unbroken memory compliance, while automated revisions from single episodes collapse into delta patches that drop stable clauses. Clause-bound triggers, coverage evidence, attributed feedback, complete scoped updates, and cards pairing explicit preconditions with concrete call signatures isolate drift cleanly across substrates and model scales.

---


### 75. [DRA-PULSE: How Writer Inputs Redirect Persona Attribution in a Deep Research Agent](https://arxiv.org/abs/2612.38410)

**<font color=#1a73e8>作者：</font>** Hyeonseo Jang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A deep research agent can use the same planning brief twice, first to guide its search and later to instruct the writer. We examine the second use across 60 task-profile pairs from 20 PDR-Bench tasks. Keeping the notes and user message fixed, we regenerate reports with the original brief, no brief, or another user's brief. The default prompt gives the brief priority. Two language models judge which of three profiles each report best fits. With alternatives chosen separately for each source, Solar Pro 4 and GPT-5.4-nano each identify the original user in 49 of 60 controls. Omitting the brief leaves 46 and 49 matches, respectively. Substituting another user's brief leaves 26 and 28. To track where attribution moves, we offer the same three profiles for each task. Each matcher initially identifies the original user in 46 of 60 pairs and switches away in 34 of those 46. Solar Pro 4 selects the user behind the replacement brief in 31 of the 34 cases and GPT-5.4-nano in 32. With both brief and profile withheld, adding notes raises source accuracy by 30 and 20 percentage points, respectively, under a common candidate list and order per task. In this pipeline, omission alone understates how strongly a conflicting brief can redirect the apparent audience of a report.

---


### 76. [Exploiting Long-Horizon Temporal Redundancy in Video Streams to Build Compact Visual Memory for Intelligent Assistants](https://arxiv.org/abs/2612.38416)

**<font color=#1a73e8>作者：</font>** Tianhua Xia, Kai Zhang, Xinyuan Zhang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Personal assistants need compact visual memories that preserve fine detail for questions unknown at capture time. We introduce \textbf{LongViM}, a Visual Token Memory framework that exploits long-horizon temporal redundancy across hours and days to \emph{compress repetition without erasing changes}. During online memory construction, a learned Rate Selector guides a learned variable-rate Tokenizer to preserve new evidence while compressing recurring content. At query time, a keyframe-conditioned Decoder combines compact tokens with historical references to recover detailed observations. We also introduce \textbf{LongViMQA}, comprising fine-grained visual questions spanning seven days of personal recordings. Across three benchmarks and two vision-language models, LongViM achieves \textbf{$5000\times$ compression} relative to raw RGB video while retaining 85--99\% of uncompressed-frame VQA accuracy. On LongViMQA, it delivers \textbf{43\% higher VQA accuracy} than the strongest evaluated SOTA at $2000\times$ compression. At $8000\times$, it still outperforms the best $1000\times$ baseline using \textbf{only one-eighth the storage}. These gains extend to retrieval-based QA, with a \textbf{37.9\% accuracy improvement} over SOTA methods at $8000\times$ compression.

---


### 77. [IndicDetX: A Suite of Detection Benchmarks for Indian-Language Text Pipelines](https://arxiv.org/abs/2612.38423)

**<font color=#1a73e8>作者：</font>** Sudalai Rajkumar, Sairaam Varadarajan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language-model pipelines in India commonly run detectors before and after the model: they redact personal data and secrets, block prompt injection, filter scams and moderate unsafe content. These detectors meet text in a dozen Indian languages, typed in native script, in Latin letters and in mixtures of both, yet public detectors are mostly built and evaluated in English. We release IndicDetX, a suite of 6 detection benchmarks for 12 Indian languages and Indian English: personal data, everyday secrets (OTPs, PINs, passwords), prompt injection, phishing and scams, content safety, and emotion. All six share one design: balanced coverage of 13 languages and three writing styles, realistic channels (SMS, chat, email, call transcripts, prompts, documents), hard negatives (plus contrast pairs in five), code-made values so that nothing real can leak, canaries, and scoring that follows how detectors are deployed. Together they hold 29,535 public items (23,628 test) with scorers, datasheets and DOIs. We evaluate 25 open detectors that claim multilingual or Indic coverage; most of them fail where deployments need them most. A bag of words or keyword rule fit on 780 dev items beats 15 of 22 public tools, and beats the best one on 2 benchmarks. Tools score higher on the languages their model cards list (15 of 18), romanised text is often the hardest style, and at their shipped settings 7 of 18 tools flag more than half of the benign inputs. Prompted language models beat every public tool on four (gpt-5.4-mini) and all six (the open-weight Gemma 4 31B) benchmarks, which shows how much room small detectors have left. On human-written text, emotion-tool scores carry over and phishing tools keep their order (though not their thresholds), but the safety guards' ranking does not hold on real abusive comments.

---


### 78. [One Image, Parallel Decisions: Structured Querying for Zero-Shot Multi-Label Recognition](https://arxiv.org/abs/2612.38425)

**<font color=#1a73e8>作者：</font>** Xiaowen Yan, Xiaohui Zhong, Jiangnan Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generative multimodal large language models (MLLMs) combine visual understanding with language-conditioned reasoning, offering considerable potential for zero-shot multi-label recognition. However, their generative interface does not naturally provide scores for multiple non-exclusive categories: label generation may omit candidates, while independent class-wise querying repeatedly processes shared context. We propose Structured Parallel Querying (SPQ), an inference framework that organizes class-presence questions as isolated suffixes over a shared visual and instructional prefix. class-isolated attention and aligned positions preserve the context of standalone queries, enabling parallel Yes/No scoring without autoregressive answer generation. We systematically evaluate SPQ across MLLM families and scales, examining recognition performance, component interactions, computational scalability, and sensitivity to input resolution and answer verbalizers. Category-level and qualitative analyses reveal pronounced advantages on several categories associated with small objects, alongside backbone- and dataset-dependent limitations. We further investigate parameter-efficient fine-tuning using only seen-category supervision and evaluate its transfer to unseen categories. Together, these experiments establish SPQ as a practical interface for studying and exploiting the potential of generative MLLMs in zero-shot multi-label recognition.

---


### 79. [FiT-QA: A Crop-Calendar Visual Question Answering Resource for Agricultural Document Understanding](https://arxiv.org/abs/2612.38426)

**<font color=#1a73e8>作者：</font>** Kosuke Takahashi, Hayato Aida, Kazuki Miyawaki 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Crop calendars are central to agricultural planning, but they are difficult for visual document QA because tables, figures, notes, and time-dependent operations are densely combined on a page. We present FiT-QA (Figures and Tables Question Answering), an image-grounded visual question answering resource for crop calendars. FiT-QA is designed to make two aspects of agricultural document understanding explicit: localized reading and integrated reasoning. It contains (1) easy-QA, where automatically generated QA pairs are manually edited and verified to balance scale and quality, and (2) difficult-QA, where QA pairs are manually authored from scratch to require multi-region reasoning. The dataset includes 1,941 Japanese QA pairs over 655 page images from 609 crop-calendar documents, with evidence regions for each item. Human evaluation of three strong VLMs reveals a consistent difficulty gap: mean scores are 0.861-0.909 on easy-QA but only 0.388-0.629 on difficult-QA. Further analysis identifies temporal reasoning, larger evidence regions, and multi-step calculation as major bottlenecks. FiT-QA provides a practical resource for studying evidence selection and document-structured reasoning in agricultural visual document QA.

---


### 80. [What the logit lens shows about continuous thoughts, and what it misses](https://arxiv.org/abs/2612.38452)

**<font color=#1a73e8>作者：</font>** Mohamed Amine Merzouk, Adam Oberman  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Latent reasoning models reason in continuous hidden states instead of text. Their reasoning cannot be read, so overseeing it depends on tools that decode those states, most often the logit lens. On arithmetic problems the lens reads many of these thoughts as the intermediate results of a worked solution. We test whether such a readout shows what the model uses. We copy the thought in which the lens reads an intermediate result from one problem into another, and check whether the answer computes with the copied number. In checkpoints from GPT-2 to Llama 3.1 8B, the lens finds the thought that carries the number, also on new unseen problems. Where the lens and the annotated solution name different numbers, a transplant passes on the lens-read number more often than the annotated one. The lens does not show how that value is held: in CODI GPT-2 checkpoints, removing the directions the lens reads costs the answer little, and exchanging them alone makes the lens read the other problem's number far more often than it brings the answer to that number. In one checkpoint, a thought whose top lens token is a separator carries the next operation. For oversight, a lens readout confirmed by such a transplant can locate the value a model computes with, but a separator as the top token does not mean an empty thought, and an edit along the lens's directions can change what the lens reads without moving the answer to match.

---


### 81. [Support-Safe Functional Spectra for Gauge-Invariant Language Model Interventions](https://arxiv.org/abs/2612.38454)

**<font color=#1a73e8>作者：</font>** Sihua Fu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Which weight directions matter depends on what an intervention is allowed to change. We derive a criterion for reversal under two perturbation budgets. Matching output energy on narrative text reversed the activation-versus-isotropic ranking with interval support in 18 of 18 eligible comparisons across three model families. A spectral pencil restricted to both calibration and task support (Proposition 5) beat the difference principal component and a random sixteen-dimensional frame in 18 of 18 comparisons each at a calibration KL of 0.001 nats per prediction. Median response ratios were 3.59 and 10.6. Our jointly optimal local editor, Safe-FSP-Direct (Theorem 4B), exceeded Null by 0.204 and 0.172 logits for terminal enhancement and suppression (both adjusted q below 0.0006). At the penultimate block its rank-four median enhancement was 2.7 times that of Null. Under thirtyfold SwiGLU rescaling, Direct drifted at most 2.24e-13 degrees compared with 58.8 for Null and 75.9 for the Euclidean gradient. Safe-FSP-BatchEdit also preserved its direction to numerical precision. On rescaled SmolLM2, terminal batches of sixteen raised blind perplexity less than all three controls. Moving the same targets to the middle block changed paraphrase hits from 2 to 4 on GPT-2 and from 2 to 1 on SmolLM2 out of 32, at considerable cost. Every positive compression weight raised perplexity over whitening. Sequential refitting improved both perplexity and accuracy in 5 of 6 comparisons at 30% rank but reduced accuracy in all 6 at 50%. The seven checkpoints represent only 5 independent training trajectories, limiting two-sided sign tests to p values of at least 0.0625.

---


### 82. [Skill Lock-In: Silent Retirement Failures in Self-Evolving LLM Skill Libraries](https://arxiv.org/abs/2612.38463)

**<font color=#1a73e8>作者：</font>** Xing Zhang, Guanghui Wang, Yanwei Cui 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Self-evolving LLM agents can retain harmful advice in growing skill libraries despite continued evaluation. Judge bias affects skill removal and admission differently. When feedback weakens measured effects without changing their sign, zero remains a meaningful decision boundary, while a permissive admission rule can allow much greater true harm. We identify sparse skill use, optimistic feedback and routing changes as interacting causes of this skill lock-in. We introduce PAWL (Paired Anytime-valid Watchdog for Libraries), a lifecycle that estimates a skill's contribution on the tasks where it is used. It randomly withholds skills to maintain task-matched no-skill references and uses confidence bounds valid under repeated inspection to govern removal and admission. Experiments across four solver families and two live LLM judges show stronger harmful-skill detection and more selective admission. In one matched optimistic-feedback setting, PAWL retires 16 of 18 planted harmful skills, versus two for the success-count baseline. Separate replays show that normalizing success counts by skill use remains insufficient. On screened, loop-synthesized coding skills, PAWL admits 15 of 18 helpful candidates and none of 18 harmful candidates under strong simulated optimistic feedback within the tested budget. These findings establish measurement, threshold choice and sustained exposure as central design considerations for self-evolving skill libraries.

---


### 83. [AfriNameBench: Evaluating Cultural Understanding and Fairness of Large Language Models on African Personal Names](https://arxiv.org/abs/2612.38467)

**<font color=#1a73e8>作者：</font>** Blessing Ngozi Uzor, Umar Faruk Abdullahi, Abdulhamid Abubakar 等 13 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> African personal names encode cultural meaning, lineage, birth circumstances, and gender. Yet multilingual benchmarks rarely test whether large language models (LLMs) understand these naming systems. We introduce AfriNameBench, a benchmark of 1,627 curated personal names from 10 African languages across West, East, Horn, and Southern Africa. The benchmark assesses meaning, language of origin, validity within a target language, and conventional gender usage. We evaluate 14 models (3 frontier and 11 open-weight). Frontier models lead the best open model by about 25 to 34 points on Meaning, but this advantage almost disappears on Gender. Models fail on most unisex names, and most models, including all frontier models, lean towards boys when wrong. Performance also splits sharply within a single country: frontier models identify almost every Igbo and Yoruba name, but only about a third of Hausa and Fulfulde names. Larger open models are more accurate, but they still trail frontier models and guess more often instead of abstaining. Native speakers of seven languages confirm that models often invent name meanings, and sometimes assign names to the wrong language.

---


### 84. [SchedAgent: Towards Closing Long-Standing Open Instances in Job Shop Scheduling with LLM Agents](https://arxiv.org/abs/2612.38480)

**<font color=#1a73e8>作者：</font>** Kuan Xu, Ni Zhang, Zhiguang Cao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Job shop and flexible job shop scheduling underlie production planning in discrete manufacturing, yet even extensively studied benchmarks retain long-standing gaps between the best known schedules and proven lower bounds. These gaps limit how precisely industrial scheduling software can be assessed. Large language model agents can write and run programs to narrow them, but many runs fail, and the failures differ in what they rule out. This article presents SchedAgent, an industrial informatics workflow in which agents develop programs for better schedules and stronger lower bounds under human-defined objectives and computing budgets. Each run is recorded with its outcome and the decisions that it held fixed, which together determine what the next experiment must reopen and whether a bound may change. An independent certification layer checks every schedule and proof before it enters the record. Starting from a frozen snapshot of 150 open benchmark instances, SchedAgent produced 70 strictly better schedules and 25 strictly stronger lower bounds and closed 10 flexible job shop instances, whose schedules now match a valid lower bound. On all 10 Taillard instances with one million operations, it improved both bounds and reduced the optimality gap by 10.3\% to 13.0\%. The workflow also carried over to sequence-dependent setup times, where two agents closed all 9 open instances of the SDST-HUdata benchmark.

---


### 85. [ENIGMA: Equivalent but Non-Isomorphic Computational Graphs for Model Training Acceleration -- LLM-Guided Optimization of Step Time, Peak Memory, and Numerical Error](https://arxiv.org/abs/2612.38482)

**<font color=#1a73e8>作者：</font>** Zheng Li, Jerry Cheng, Huanying Helen Gu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The growing hardware demands of large models have made training increasingly inaccessible to universities and small research institutions. How much of this computational cost is intrinsic to the model, and how much depends on how we compute it? We formulate the entire training process, including forward computation, loss evaluation, backpropagation, and optimization, as a unified state transition. The same mathematical state transition can be realized through numerous equivalent but non-isomorphic computation graphs. We propose ten claims to guide large language models in discovering such graphs for faster computation, lower memory consumption, and higher numerical accuracy. Across six model families on one RTX A6000, the rewritten updates achieved a median $1.408\times$ speedup over compiled baselines in 83 timed comparisons. Two further workloads fit only after rewriting. We plan to release the implementations at this https URL

---


### 86. [CONTRA-KD: Continuous Trajectory Alignment for Knowledge Distillation](https://arxiv.org/abs/2612.38488)

**<font color=#1a73e8>作者：</font>** Dat Dao, Bach Phan, Linh Ngo Van 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> While Knowledge Distillation (KD) enables efficient compression of LLMs, current methods focus on matching discrete layer outputs, which fails to capture the continuous, dynamic nature of feature evolution within these models. We propose CONTRA-KD, a new paradigm for KD that reframes the process through continuous-time dynamics and the ordinary differential equations (ODE)-based nature of LLMs. We first learn a student-to-teacher correction flow in feature space using Rectified Flow, which provides a geometrically simple and stable transport path between intermediate representations. We then introduce a curriculum-based distillation strategy that guides the student to progressively follow this flow, targeting dynamic intermediate targets throughout the training process. This design enables the student to align not only with the teacher's representations but also with its underlying feature dynamics, while remaining orthogonal and complementary to standard output-level distillation objectives. Extensive experiments across multiple teacher-student pairs and instruction-following benchmarks demonstrate that CONTRA-KD consistently improves distillation performance and training stability over strong baselines.

---


### 87. [Continual Learning Without Forgetting? An Empirical Study of Optimizer Choice](https://arxiv.org/abs/2612.38495)

**<font color=#1a73e8>作者：</font>** Ayush Singh, Ishan Jindal, Mahesh Chandran  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Muon, an optimizer that orthogonalizes its updates, has shown promising retention in continual learning. We ask whether this reflects better preservation of existing capabilities or simply weaker adaptation. On Llama-3.2-3B-Instruct, we train LoRA adapters with AdamW, Whole Muon and Per-Head Muon on medical, legal and code data at four ranks, using a shared learning rate. Both Muon variants retain more out-of-domain performance, but they also reduce the training-domain validation loss far less; pooled across 36 specialists, stronger adaptation goes with greater forgetting (Spearman $\rho = -0.92$). Muon takes smaller update steps that spread over more singular directions, yet neither property alone explains retention. In sequential Medical-to-Legal-to-Code training, the Muon variants keep more general performance but at rank 32 lose about 15 percentage points on Code execution, with one-fifth of their direct outputs failing to parse. Domain-specific response formats can also break answer extraction and inflate measured forgetting. Merging independently trained adapters preserves general performance better than sequential training in all 24 three-domain comparisons. Optimizers for continual learning should be compared at matched adaptation strength.

---


### 88. [Imagining: Text-Only Training for Streaming Omni-Modal Interaction](https://arxiv.org/abs/2612.38500)

**<font color=#1a73e8>作者：</font>** Haolin He, Zheqi Dai, Yuan Feng 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A streaming omni interaction model (SOIM) processes audio, video, audio-visual, or text input chunk by chunk. After each chunk, the SOIM decides whether to reply in text or remain silent. Learning to stay silent for long intervals and respond proactively requires diverse, precisely annotated streaming data. For example, a user may ask a question long before it can be answered. A single user query can also prompt the model to respond multiple times. User queries vary widely in type and span a broad range of scenarios. Video and audio-visual recordings of such interactions are hard to obtain. To address this challenge, we introduce Imagining, a text-only method that trains omni models for streaming interaction. During training, the model is instructed to imagine a multimodal stream from successive chunks of text descriptions. Each chunk is paired with a target reply or a silence marker. At inference, this instruction is removed, and real video and audio are processed by the original encoders. We convert turn-based Qwen3-Omni into a SOIM by fine-tuning its language component with Imagining on 36,000 text-only dialogues. Our model outperforms four open-source SOIMs on five of six benchmarks.

---


### 89. [BayesianRAG: Community-Grounded Belief Propagation for Adaptive Multi-Hop Retrieval-Augmented Generation](https://arxiv.org/abs/2612.38516)

**<font color=#1a73e8>作者：</font>** Tingkai Mu, Lesen Zhao, Jun Xu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Retrieval-Augmented Generation (RAG) remains challenging for complex multi-hop question answering, where evidence is scattered across multiple passages, entities, and reasoning steps. Existing graph-based or decomposition-based RAG methods often suffer from weakly grounded subquestion decomposition, local confidence-based expansion, and noisy graph retrieval. We propose BayesianRAG, a community-grounded probabilistic framework that models multi-hop RAG as adaptive answerability estimation over a query tree. BayesianRAG uses graph communities to guide decomposition and retrieval, estimates both local answerability and root-level contribution for each query-tree node, propagates answerability beliefs to estimate the root posterior, and applies Expected Posterior Improvement to select globally useful nodes for further retrieval. Experiments on four multi-hop QA benchmarks show that BayesianRAG improves answer quality and evidence recall over strong RAG and reasoning baselines, with ablations confirming the effectiveness of its key components.

---


### 90. [TailorSeg: Frequency, Scale, and Geometry Calibration for Open-Vocabulary Segmentation](https://arxiv.org/abs/2612.38521)

**<font color=#1a73e8>作者：</font>** Sicen Guo, Kuan-Hsun Chen, Ruiheng Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Open-vocabulary segmentation (OVS) aims to recognize and segment arbitrary categories beyond a predefined label set by leveraging large-scale vision-language models (VLMs). However, existing OVS frameworks suffer from severe performance degradation on tail and unseen categories due to the inherent class imbalance in training data and the boundary ambiguity of novel objects. To address these challenges, we propose TailorSeg, a framework that enhances zero-shot generalization through frequency, scale, and geometry calibration. Specifically, we first introduce the frequency-aware temperature scaler, which dynamically calibrates logit and loss scales based on class rarity to mitigate the confidence collapse of tail classes. Second, we propose the scale-aware temperature scaler, which adaptively rescales semantic confidence conditioned on object scale to balance the recognition of multi-scale instances. Third, we design the boundary-aware attention constraint module, which leverages geometric priors and VLMs to provide class-agnostic boundary cues, thereby sharpening object boundaries. Extensive experiments on multiple benchmarks show that TailorSeg exhibits strong performance, particularly on tail and unseen classes, while maintaining robust zero-shot generalization ability.

---


### 91. [BayesReAct: A Sequential Decision-Making Framework for LLM Agents](https://arxiv.org/abs/2612.38526)

**<font color=#1a73e8>作者：</font>** Haoting Zhang, Shekhar Jain  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In many applications, LLM agents make sequences of decisions while evidence accumulates and the relevant task state remains uncertain. ReAct grounds these decisions in observations, but leaves the organization of accumulated evidence and the comparison of candidate actions to free-form reasoning. Motivated by large-scale operational analytics for supply chains in e-commerce, we propose BayesReAct, an implicit Bayesian framework for LLM agents. BayesReAct maintains a persistent, evidence-linked qualitative belief state, updates it after each observation, and uses the updated belief to assess proposed actions before selection. Rather than compute calibrated posterior probabilities or numerical utilities, BayesReAct uses structured qualitative proxies for belief update and action assessment. We evaluate BayesReAct in both industrial applications and on public benchmarks. Across these settings, BayesReAct achieves favorable performance relative to the compared baseline agents.

---


### 92. [ProFiMoE: Promotion-Aware Multi-Fidelity Inference for Mixture-of-Experts Models](https://arxiv.org/abs/2612.38535)

**<font color=#1a73e8>作者：</font>** Zukang Xu, Xinpei Gao, Xing Hu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Sparse mixture-of-experts (MoE) models expand parameter capacity while routing each token through only a small subset of experts. Existing post-routing compression methods further reduce inference cost, but typically retain a binary execution space in which each routed expert either runs in Full or contributes nothing. We study a richer full-or-light execution space, where experts not assigned Full computation still execute a low-cost Light Subnet. This changes the allocation objective: once a nonzero Light response is available, an expert's Full Contribution no longer reflects the marginal value of upgrading it from Light to Full. We formalize this marginal value as Promotion Utility and introduce ProFiMoE, a post-routing multi-fidelity inference framework for frozen pretrained MoE models. ProFiMoE combines Promotion-Aware Allocation (PAA), which estimates Promotion Utility before Full execution and adaptively assigns Full/Light fidelity, with Observed-Mass Rescaling (OMR), which calibrates the resulting mixed-fidelity aggregate using Prefix Coverage. We further analytically characterize the promotion residual, equal-cost cumulative allocation, Promotion-Utility proxy error, and first-order OMR correction. Across three MoE architectures and effective FFN pruning ratios from 10% to 60%, ProFiMoE consistently improves quality under matched channel-equivalent FFN budgets, with the largest gains under aggressive compression. At 50% and 60% pruning, ProFiMoE improves the seven-task average over ACE by 2.83 and 2.81 points on Qwen3, while achieving gains up to 0.81 points on Qwen3.6 and 1.25 points on Gemma4. On an NVIDIA A100, ProFiMoE further achieves up to 50.7% lower TTFT and 22.7% lower TPOT relative to the BF16 baseline at 60% effective FFN pruning.

---


### 93. [Who Spoke When, Over the Phone](https://arxiv.org/abs/2612.38538)

**<font color=#1a73e8>作者：</font>** Tatiana Khaidukova, Husein Zolkepli  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> End-to-end models that write speaker turns as text lead open benchmarks on meetings and podcasts, but are untested on telephone calls. We adapt MOSS-Transcribe-Diarize, a 0.9B model with a Whisper-Medium encoder and a Qwen3-0.6B language model, to diarization of call-centre audio. We swap in a Whisper large-v3 encoder by distilling the released model's audio tokens from telephone audio. We label real stereo calls by their channels, measured against hand-marked turns, and simulate telephone conversations of up to sixteen voices. On 58 hand-marked calls from a private call-centre dataset the adapted model has 10.39% diarization error rate, against 17.35% for the released model and 11.38% for DiariZen. The simulated conversations let it follow sixteen speakers and lower its error on real CallHome calls. Training on calls where every voice has its own channel costs the ability to separate voices that share one, and real meeting and broadcast speech restores most of it. The same data take NVIDIA's Nemotron-3-Diarization from 9.91% to 8.38% on the hand-marked calls. A larger encoder, a larger language model and longer training each buy less than better data. A second round labels every call by a vote of three detectors and trains on half of CallHome: 8.29% on the hand-marked calls, and 2.7 to 4.7 points off the held-out half of every CallHome language. A third trains on windows of up to 40 minutes, and checking speakers with speaker embeddings after decoding brings VoxConverse from 15.09% to 8.70%, level with DiariZen. A fourth round relabels meetings by their aligned words, as NVIDIA does: our Nemotron-3-Diarization fine-tune reaches 7.93% on the calls and gains on every CallHome language. Four hours of annotated podcasts take it on Malaysian meetings from 25.89% to 23.90%. Five models are released at this https URL.

---


### 94. [ComAgent3D: An Agentic System for Point Cloud Completion in the Wild](https://arxiv.org/abs/2612.38553)

**<font color=#1a73e8>作者：</font>** Rui Chen, Zhe Zhu, An Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Point cloud completion aims to recover complete object geometry from partial observations, yet reliable completion of real-world scans remains challenging. Existing methods rely on learned mappings or predefined reconstruction pipelines, without explicitly reasoning about the observed object's structure to determine how it should be completed. We introduce ComAgent3D, an agentic system for zero-shot point cloud completion that uses a multimodal large language model (MLLM) to interpret partial observations, direct reconstruction tools, and iteratively verify and correct the resulting shapes. ComAgent3D translates its understanding of partial observations into completion instructions and coordinates image completion and image-to-3D generation to infer complete object structures. The completed image supports both structural verification and global shape alignment with the input in pose and scale. To recover instance-specific geometry, a refinement agent distinguishes shape errors from missing observations and selects geometric corrections that fit observed surfaces while preserving plausible unobserved structures. Feedback from intermediate results allows the agents to revise generation instructions and correction decisions. We further extend the system to single-image scene reconstruction. Extensive experiments demonstrate that ComAgent3D substantially outperforms existing methods on real-world point cloud completion benchmarks and achieves state-of-the-art performance in both tasks. Our code is available at this https URL.

---


### 95. [ReTranDrive: A Reinforced Transition-Aware Framework for Vision-Language-Action Autonomous Driving](https://arxiv.org/abs/2612.38559)

**<font color=#1a73e8>作者：</font>** Rongjing Wang, Ji Song, Hao Chen 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Autonomous driving policies are commonly optimized by evaluating the quality of each predicted plan in isolation, despite being executed through continuous replanning. This formulation overlooks a distinct aspect of sequential decision-making: the quality of transitions between consecutive plans. As a result, a planner can produce individually high-quality trajectories while exhibiting unstable behavior over time, repeatedly altering its intended motion without a corresponding change in the scene. The missing ingredient is an explicit objective over inter-plan transitions, capturing whether successive predictions evolve coherently with the changing scene rather than merely optimizing each plan in isolation. We present ReTranDrive, which defines this objective by shifting the optimization target from single-step planning quality to sequential execution coherence: scoring a plan against the current observation alone becomes a transition-aware formulation over consecutive plan pairs. Applied to a VLM-conditioned diffusion planner as a differentiable term during imitation and a simulator-verifiable reward during reinforcement, it regularizes only those inter-plan changes not warranted by scene evolution rather than enforcing unconditional temporal consistency. To resolve the credit-assignment challenge inherent in pairwise scoring, we introduce an asymmetric scheme that assigns inconsistency strictly to the decision responsible for it. On the NAVSIM benchmark, ReTranDrive attains a state-of-the-art EPDMS of 90.94 under the extended metric and a PDMS of 94.40, reaching 99.58% of human driving performance. Code is available at this https URL

---


### 96. [Memory as Program: Should Agents Run Their Experience Instead of Rereading It?](https://arxiv.org/abs/2612.38570)

**<font color=#1a73e8>作者：</font>** Tianyi Tang, Yuyang Li, Jie-Jing Shao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Memory allows LLM agents to carry experience from past interactions into new situations, where earlier successes and failures can inform their decisions. Yet many systems supply retrieved memories as context, leaving their influence on action selection to the model's interpretation. Memory used this way remains advisory, suggesting what to do without explicitly determining action admissibility or candidate values. We introduce Memory as Program (MemAP), a framework that expresses an agent's control policy through executable programs configured by accumulated experience. MemAP exposes memory traces through a programmable symbolic interface, allowing executable programs to compare their decision contexts and use the associated feedback. During execution, these programs retrieve transferable experience, compute return-grounded action values, and enforce admissibility constraints, using novelty to guide exploration when return support is insufficient. Interaction feedback updates MemAP's program state, revising where stored experience applies and how it influences subsequent decisions while leaving program definitions fixed. On WebArena, MemAP achieves 61.9% success with GPT-4o, outperforming the evaluated memory-based baselines in overall success, and reaches 68.7% with GPT-5. Ablations also show that executing the same experience outperforms contextual reuse and that program-state adaptation further improves success. MemAP also better preserves transferable-precedent retrieval as memory grows, achieving twice A-MEM's Hit@5 at the largest tested scale, and reuses fixed source-site memory on held-out real-world websites with higher success and shorter successful trajectories than A-MEM. Code is available at this https URL.

---


### 97. [Are Debate Topics Inherently Fair? Formalization, Empirical Analysis, and LLM-based Quantification of Topic Fairness Bias](https://arxiv.org/abs/2612.38578)

**<font color=#1a73e8>作者：</font>** Xiaoyong Huang, Guanlan Yue, Hao Wang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Debate topic fairness is a foundational yet under-explored issue in competitive argumentation: imbalanced topics grant one side structural advantages, causing outcomes to reflect inherent bias rather than debater capability. Despite its practical importance, existing work lacks formal definitions and ex-ante assessment methods. This paper addresses this gap through three contributions. First, we formally define fairness deviation as the departure of expected win probability from 50\% under equal-skill conditions, distinguishing structural bias from legitimate design asymmetry. Second, applying hierarchical modeling to tournament data, we find that while most topics are structurally balanced, a non-trivial subset exhibits severe intrinsic asymmetry in argumentation conditions. Third, to enable prospective screening beyond retrospective analysis, we propose Adversarial Debate Topic Simulation (ADTS), an LLM-based framework that estimates fairness deviation via simulated debates. Experiments demonstrate that ADTS reliably captures structural bias. This work establishes topic fairness as a foundational evaluation dimension and provides organizers with a diagnostic tool to screen biased topics pre-deployment. Code is available in the supplementary materials.

---


### 98. [Reversal Blocking: Which Steps Must Stay in a Transformer's Chain of Thought?](https://arxiv.org/abs/2612.38583)

**<font color=#1a73e8>作者：</font>** Boxuan Jiang, Lingyu Li, Yingyuan Pu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When must a language model write down an intermediate result to continue reasoning? We identify Reversal Blocking, a widespread asymmetry in reasoning without chain-of-thought (CoT). Along the same numerical trajectory, swapping which operation comes first (a lookup or a modular addition) drops accuracy from 76.5% to 16.0% in a looped model and 82.0% to 14.5% in a 27B non-looped model, even when a looped model chains six consecutive lookups in one forward pass. Across 31 Transformers from 13 families, every model blocks on some operation; 21 models from 10 families spanning a 250-fold parameter range stall on the same elementary arithmetic. Reversal Blocking exposes a gap between computing a result and reusing it. Internal serial composition requires intermediate results to form early enough and in a reusable representation. In the non-looped Transformers we inspect, most exact arithmetic emerges only in the final quarter of layers; in the two looped Transformers we analyze, it either completes after all loops end or fails to enter a reusable cross-pass state, so extra passes do not help. Invoking the model's own arithmetic module early and writing its result back into the loop restores composition with zero intermediate tokens. This distinction predicts which steps can vanish from CoT. After lightweight fine-tuning, a looped model (unlike a standard LLM) omits progressively more steps as passes grow while preserving accuracy. Yet which steps vanish matters: under an identical six-token budget on matched three-step chains, replacing the retained arithmetic result with a lookup drops accuracy from 100% to 37.5%. More broadly, a model's computational limits impose two nested structural lower bounds on CoT monitorability for accurate reasoning: some computations must leave their result on the page, while others must unfold their working across steps.

---


### 99. [Bottleneck Certificates: Counterfactual Distillation for Readiness-Aware Long-Horizon LLM Agents](https://arxiv.org/abs/2612.38589)

**<font color=#1a73e8>作者：</font>** Yiyang Zhao, Qingxuan Le, mingxi Zou 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Long-horizon LLM agents often fail not because they lack the ability to act, but because they act before the prerequisites for successful execution are satisfied. Existing outcome-based reinforcement learning provides limited supervision about when an agent should prepare rather than commit. We study this problem through readiness bottlenecks: route-dependent conditions whose completion can change the value of subsequent actions. To measure their impact, we compare downstream outcomes after verified prerequisite completion against matched controls. Because such interventions are too costly for dense training, we introduce readiness certificates, compact grounded representations of prerequisite states, and use a teacher's action-preference changes under counterfactual certificates to construct a readiness-specific learning signal. We validate these surrogate signals against real completions and distill the resulting supervision into a student policy alongside outcome reinforcement learning. Experiments across diverse long-horizon agent benchmarks show that Bottleneck Distillation consistently improves task success and reduces premature commitment, with benefits extending to unseen readiness structures and automatically constructed prerequisites. Our findings demonstrate that grounded readiness signals can provide effective supervision for teaching language agents not only how to act, but also when to act.

---


### 100. [Judge Before You Reuse: Experience Management with Decision Models for LLM Agents](https://arxiv.org/abs/2612.38590)

**<font color=#1a73e8>作者：</font>** Haoting Zhang, Te Xu, Heng-Yu Lee 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> An agent built on a large language model (LLM) that runs recurring tasks accumulates a history of completed attempts, each checked by a verifier to get the feedback. Reusing this history requires two judgments: which earlier steps apply to a new task, and whether the records support them. We propose the Experience Management Agent (EMA), a separate component that turns the history into a short package of cited advice for each task. The agent that executes the task stays unchanged. Inside EMA, a generative LLM writes the advice, and a decision model answers predefined questions about relevance and support with answer probabilities. EMA helped most when prior attempts were closely related to the current task. Because EMA judges applicability, its advice keeps improving as the history grows, where retrieval by similarity does not. A small package for each task also costs far less than a memory that the agent carries into every task. Practice on failed tasks improves the package further.

---


> [!TIP]
> 当前位于：**51-100**（第 2/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-221](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
