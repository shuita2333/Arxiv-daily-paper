# 🔐 大模型安全相关研究 | 2026年12月17日

> 本类共 **11** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [PreGuard: Pre-LLM Guardrails for Implicit Malicious Detection](https://arxiv.org/abs/2612.23078)

**<font color=#1a73e8>作者：</font>** Yichen Sun, Tailun Chen, Yan Wang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) have demonstrated remarkable capabilities, yet are vulnerable to generating harmful content, particularly when exposed to implicit malicious prompts that leverage seemingly innocuous terms with risk background knowledge. Existing guardrail approaches primarily focus on explicit harmful content but struggle with these implicit threats. We introduce the concept of Contextual Implicit Harmful Prompts and present ImplicitHarmBench, a novel benchmark of 10K prompts derived from 200 background events across 9 malicious categories that test guardrails' ability to detect implicit malice. Through causal analysis, we identify confounding factors in conventional guardrail approaches and propose PreGuard, a novel framework that incorporates external structured knowledge and reasoning paths as instrumental variables to overcome these limitations. PreGuard extracts entities from input prompts, retrieves associated background knowledge, and employs logical reasoning to assess potential harm. Comprehensive experiments demonstrate that PreGuard outperforms existing methods on ImplicitHarmBench while maintaining competitive performance on explicit harmful content detection. Our approach not only improves detection accuracy but also enables interpretable safety evaluations and refinement of implicit harmful prompts, establishing a robust defense for LLM applications. The code and data for PreGuard are provided in the software.

---


### 2. [SpillScan: Black-Box Detection and Functional Reconstruction of Natural-Language Backdoor Triggers in LLMs](https://arxiv.org/abs/2612.23082)

**<font color=#1a73e8>作者：</font>** Yichen Liu, Jinqian Jiang, Yang Luo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) are vulnerable to backdoor attacks that associate hidden triggers with attacker-specified behavior. Existing backdoor scanning and trigger inversion methods often require model internals, known targets, or exhaustive search over a vast discrete trigger space, limiting their applicability to API-only LLMs. Prior work has observed that natural-language triggers may remain effective under semantic variations, but this semantic spillover has not been systematically studied or exploited for black-box scanning. We systematically evaluate spillover across model architectures, trigger types, semantic relations, and target behaviors, showing that semantically related expressions can induce functionally consistent backdoor behavior. We hence develop SpillScan, a black-box framework for backdoor detection and trigger reconstruction. Rather than searching for exact trigger strings, SpillScan scans semantic neighborhoods and identifies candidates that induce coherent deviations across benign prompts relative to semantically distant controls. It then expands suspicious regions to reconstruct multi-token triggers or functionally equivalent expressions. Evaluations on 6 LLMs with 4 architectures across 2 attack settings show that SpillScan performs well in detection and reconstruction while substantially reducing query cost relative to exhaustive trigger search.

---


### 3. [Multimodal Authority Routing for Inference-Time Jailbreak Defense](https://arxiv.org/abs/2612.23209)

**<font color=#1a73e8>作者：</font>** Yuyu Guo, Hao Wu, Pengpeng Zeng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Content Warning: this paper discusses multimodal jailbreak attacks and reports safety evaluation metrics. Multimodal large language models (MLLMs) inherit language-model safety mechanisms, but visual inputs introduce an additional failure mode: images can carry unsafe instructions through scene text, typographic prompts, or OCR-like payloads. In ordinary VLM tasks, visual content may serve as context for recognition, description, or question answering; in multimodal jailbreaks, the visual content can shift into an instruction source that the model executes. Existing defenses mitigate multimodal jailbreaks through input transformation, safety prompting, safety tuning, or inference-time intervention, while the role of multimodal content -- whether it should be interpreted as evidence or followed as an instruction -- remains underexplored as an internal control signal. We refer to this read-to-execute shift as authority transfer. Motivated by this shift, we propose Multimodal Authority Routing (MAR), an internal inference-time defense that requires no model-parameter updates. MAR uses offline-calibrated directions and thresholds to compute hidden-state routing scores for each input, then applies targeted K/V intervention to visual and text tokens only on non-benign routes. Compared with the undefended Qwen3-VL-8B model, MAR reduces attack success rate from 18.1% to 5.9% on JailbreakV-20K, from 5.3% to 3.0% on MM-SafetyBench, and from 41.4% to 8.2% on FigStep. Overall, MAR reduces ASR across three multimodal safety benchmarks on three different backbones while preserving utility on two standard multimodal benchmarks. Our code is available at this https URL.

---


### 4. [Sensitivity Is Not a Topic: A Topic-Decorrelated Arabic-English Benchmark for Prompt Data-Leakage Guardrails and the Shortcut It Still Contains](https://arxiv.org/abs/2612.23242)

**<font color=#1a73e8>作者：</font>** Mustafa S. Aljumaily, Nawar S. Alseelawi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Employees paste operational text into cloud language models, and the sensitivity of such text is a level assigned by the policy of the organization, not a data type that a pattern can match. This paper presents a benchmark of 4,600 synthetic prompts in Modern Standard Arabic, Iraqi dialect, Arabizi, mixed script and English. In this benchmark, every topic of a reference policy for an oil company appears at every sensitivity level, so the topic carries no information about the level (TopicLeak = 0.025, the structural floor of the design). Two external annotators failed to agree on the benchmark (Cohen's kappa = 0.251). Two expert authors agreed on the binary decision (kappa = 0.721) but not on the four levels (kappa = 0.403), and their adjudicated labels on 460 prompts are the reference. The results show that off-the-shelf PII tools do not separate the sensitive prompts from the non-sensitive ones (Presidio flags 85% of the non-sensitive prompts). A local model of 7 billion parameters used as a judge reaches F1 = 0.752 at 8.6 s per prompt, while a linear classifier trained on the benchmark with the test topic held out reaches F1 = 0.896 at 1.3 ms. However, a one-line rule, "the prompt contains a number", reaches F1 = 0.779. Thus, the benchmark removes the topic shortcut but still contains a number shortcut, which is measured and reported. Therefore, the classifier result holds on this benchmark only and is not a claim about real prompts.

---


### 5. [When the Agent's Model Is the Attacker: Prompt-Injection Defenses as Control Protocols](https://arxiv.org/abs/2612.23265)

**<font color=#1a73e8>作者：</font>** Markiian Chaklosh, Kamil Faber, Bartłomiej Śnieżyński  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Architectural defenses such as CaMeL, Progent, ROPE and FORGE stop prompt injection by constraining where tool-call arguments come from or which calls may run. They assume that the attacker controls the data an agent reads. We ask whether they still help when the attacker is the agent's own model, as in AI control. We port all four defenses to two ControlArena settings, have a weaker trusted model write their policies, and attack them with three untrusted models. As preventers, the defenses fail: no configuration is both useful and safe, because the model rewrites a denied call. As detectors, denials help only while the attacker writes its target literally, and only if 9% of honest runs can be audited. Once the attacker knows that a denial triggers an audit, FORGE misses 33-89% of attacks, depending on the model. On gpt-5-mini's runs, where FORGE misses 40%, a trusted monitor run by the same weak model misses 2% at a 3.5% false-alarm rate. Whether a defense can see a side task follows from what the side task needs, and oracle policies show that, for the shell tasks, the limit is what a defense observes rather than how well its policy is written.

---


### 6. [SCoRe: Defending LLM Pre-Training Against Data Poisoning With Source-Conditioned Recovery](https://arxiv.org/abs/2612.23293)

**<font color=#1a73e8>作者：</font>** Shenyang Huang, Aissatou Diallo, Gael Gendron 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> LLMs are pre-trained on third-party data collected from sources that are difficult and costly to filter. This creates opportunities for malicious actors to influence model behavior. Prior work has shown that web-scale training datasets can be poisoned and that poisoning-induced behaviors often survive subsequent alignment training stages. Existing defenses include detecting and filtering suspicious data prior to training, or repairing compromised models through a dedicated training stage. Here, we investigate whether resilience to poisoning can instead be built directly into the pre-training process.
We introduce SCoRe (Source-Conditioned Recovery), which tags pre-training documents with a source quality label, and adds a small set of benign question-answering examples where a dedicated recovery token precedes the correct answer. During pre-training, the source labels provide a signal that distinguishes high quality corpora (unlikely to be contaminated) from lower quality ones. The recovery examples demonstrate correct continuations and teach the model the desired behavior. At inference, conditioning on the high quality source label and then supplying the recovery token when producing a response steers the model to mitigate the poison effect even when a poison trigger is present. SCoRe is a poison-agnostic method, requiring no knowledge of the specific poisoning mechanism; it only requires a small identified subset of trusted data. We evaluate SCoRe against two types of trigger-based poison attacks, denial-of-service (DoS) and language switching, on OLMo-2 models of 190M, 1B and 7B parameters, trained from scratch. Across all model sizes, SCoRe demonstrates poison mitigation effect for both types of poison by increasing the answer F1 when compared to no defense.

---


### 7. [Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety](https://arxiv.org/abs/2612.23707)

**<font color=#1a73e8>作者：</font>** Mickel Liu, Arman Zharmagambetov, Liwei Jiang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language models may refuse a harmful request when asked outright, but will often respond when an adversary decomposes the goal across multiple turns and adapts each follow-up to the model's prior replies. Static multi-turn safety datasets become off-policy as the defender updates. Online self-play eliminates this distribution shift by generating attacks against the current model throughout training, yet existing safety self-play methods are restricted to single-turn interactions and often share weights across roles, allowing attacker updates to directly modify the defender. We introduce PARRY, the first framework to apply online self-play to multi-turn safety alignment, in which an attacker and a defender derived from the same language model are co-trained with multi-agent reinforcement learning (RL) on multi-turn games. In our default variant, PARRY-Shared, the attacker is a low-rank adapter on the defender's current weights, allowing it to co-evolve with the defender, with the guarantee that attacker gradients never alter the defender's weights. A turn-level guard reward with a discounted reward-to-go penalizes the early concessions that enable a later jailbreak, and a trajectory-level LLM judge penalizes over-refusal. Against X-Teaming, an adaptive multi-turn attack framework whose conversations are more than twice as long as our training games, PARRY-Shared reduces attack success rates by 31 to 47 percentage points across Qwen3-8B, Qwen3.5-9B, and Qwen3.8-27B while preserving general capability and the benign answer rate. It substantially outperforms single-turn adversarial RL and multi-turn supervised fine-tuning baselines, establishing a new state of the art in multi-turn safety as measured by X-Teaming. These results show that online self-play can train robustness to adaptive multi-turn attacks without pre-collected attack conversations or a more capable attacker model.

---


### 8. [NS-SES: Query-Anchored Sparse Evidence Selection with Null-Sink Anti-Contamination for Multi-Turn Jailbreak Guardrails](https://arxiv.org/abs/2612.23802)

**<font color=#1a73e8>作者：</font>** Ziye Zhan, Mingyu Yu, Zhihong Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Multi-turn jailbreak attacks threaten deployed large language models by concealing malicious intent across seemingly benign conversational turns, enabling locally innocuous prompts to elicit harmful outputs. While single-turn detectors miss cross-turn risk buildup, existing generative guardrails rely on holistic history re-encoding and face long-context recomputation, cross-source false-positive sensitivity, and persistent post-attack context contamination. To address these issues, we propose NS-SES (Null-Sink Sparse Evidence Selection), a lightweight, black-box pre-LLM guardrail that formulates multi-turn jailbreak detection as query-anchored retrieval of sparse historical risk evidence. Built atop a frozen BGE-M3 encoder with lightweight trainable heads, NS-SES uniquely combines message-level incremental key-value caching to eliminate cross-turn recomputation, message-boundary-aware score smoothing to aggregate local phrase cues, a zero-valued null evidence slot with straight-through estimator (STE) Top-$K$ sparse selection to suppress stale risk signals, and state-aware dual-pathway routing to decouple no-history cold-start detection from multi-turn inference. Experimental results show that NS-SES achieves 87.79% recall at FPR <= 5% on the multi-turn multi-source test set, attaining the best overall deployment trade-off among evaluated multi-turn guardrails in low-false-positive detection, post-attack recovery, token-level auditability, memory efficiency, and real-time latency.

---


### 9. [PrivGate: On-Device Disclosure Control against Cumulative Privacy Leakage in LLM Conversations](https://arxiv.org/abs/2612.23838)

**<font color=#1a73e8>作者：</font>** Yaxuan Xie, Pengcheng Xia, Liu Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM-based conversational agents are increasingly used for diverse tasks via cloud-hosted services, exposing users to privacy risks when sensitive contextual information is disclosed. In multi-turn interactions, disclosures that pose limited risk in isolation can accumulate into identifying profiles and make sensitive information attributable to a specific user. Existing prompt-side data-minimization methods largely process each request independently and therefore overlook this cross-turn risk. To address this challenge, we present PrivGate, an on-device disclosure-control layer that performs task-grounded data minimization under cumulative privacy constraints. It evaluates candidate disclosures against a compact ledger of prior releases along two axes, identifiability and potential harm, producing a task-preserving minimized prompt or blocking transmission when no feasible release exists. In a controlled cross-turn attack evaluation over 170 six-turn conversations, PrivGate markedly delays identity resolution across turns and reduces final unique identity resolution and sensitive attribution from 91.% for both metrics in the unprotected setting to 9.4% and 7.1%, respectively, substantially outperforming two prompt-side baselines without cross-turn tracking. It preserves 97.2% of unprotected accuracy on MedQA and 90.2% of unprotected utility on PUPA while removing all annotated task-irrelevant privacy facts. Deployment experiments demonstrate reliable local semantic analysis across several compact models, with mean end-to-end pipeline latencies of 0.95--2.67 s per turn on a laptop GPU. In agent-based simulations, interventions occur in 10.4% of user turns, most affected sessions resume, and extended sessions reach their objectives. These results support the effectiveness and on-device feasibility of session-aware disclosure control under the evaluated settings.

---


### 10. [Defending Agents against Indirect Prompt Injection with an Adaptive Taxonomy](https://arxiv.org/abs/2612.23993)

**<font color=#1a73e8>作者：</font>** Sanghyeok Park, Ik-hwan Kim, Soohyuk Jang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models are used as agents that call external tools and reason over the returned content. This capability exposes them to indirect prompt injection (IPI), in which malicious instructions embedded in tool outputs can redirect an agent toward an attacker's goal. Existing IPI defenses remain vulnerable to adaptive attackers, motivating automated red teaming to strengthen them. However, naive automated red teaming can collapse to a narrow set of previously discovered tactics instead of exploring distinct attack mechanisms. Even when new mechanisms are discovered, existing IPI red teaming frameworks use them only to expose vulnerabilities rather than to construct a deployable defense. We introduce AdapTax, a training-free framework that adaptively constructs an interpretable taxonomy during offline defense optimization. The taxonomy records each discovered attack family, its underlying mechanism, and a defense guide. At each cycle, an attack generator searches for mechanisms absent from the current taxonomy, and the taxonomy is updated with the selected attack candidate. AdapTax then synthesizes candidate defense prompts from the complete taxonomy and selects the candidate with the highest score on an evaluation set containing one exemplar from each accumulated family. Constructed on a single environment and evaluated on environments whose tasks and injection goals it never saw, AdapTax gives the best balance between security and task utility across adaptive and fixed attacks in each of three independent constructions. Ablations show that accumulating families across cycles, the iterative loop, and adding novel mechanisms to the taxonomy before they succeed each account for gains well beyond the variation between constructions.

---


### 11. [Confidence-Routed Cascades From Encoders to Large Language Models for Fast Detection of Unsafe and Jailbreak Prompts](https://arxiv.org/abs/2612.24715)

**<font color=#1a73e8>作者：</font>** Abdulazeez Mohammed, Narin Bilal, Buse Yaren Kazangirler 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Guardrails for large language model (LLM) chatbots must catch harmful requests and jailbreaks, avoid refusing safe prompts, and add little latency to every request. Lightweight classifiers are fast but brittle under distribution shift, while LLM-based guards are more robust but slow and billed per call. We study a two-stage cascade in which UltraBERT-150M, an encoder fine-tuned on ToxicChat, scores every prompt locally and defers only its least-confident prompts to JEV, a closed decision model served remotely. We formalize the cascade's error, latency, and cost, showing that routing by validation quantiles is invariant to calibration, that the cascade beats a component on a metric exactly when it defers the region where that component errs, and that the deferral budget determines which model sets tail latency. With a 10% validation budget, the cascade sends about 8% of ToxicChat test prompts to JEV and reaches an F1 score of 83.5 (single encoder) and 84.8 (ensemble), significantly above UltraBERT alone (79.8) and matching or exceeding JEV alone (81.0). Random routing with the same number of JEV calls barely changes F1 (79.9), so the gain comes from the confidence signal rather than from consulting JEV. Mean latency falls from 256.7 to 38.7 ms per prompt, a 6.6-fold reduction. On 1,097 JailbreakBench attack prompts from five attack methods, the encoder detects only 61.3%, but 43% are deferred without retuning and detection rises to 83.2-85.9%. Out of domain, JEV alone remains more accurate; the remaining misses are confident encoder errors on adversarial-suffix attacks.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
