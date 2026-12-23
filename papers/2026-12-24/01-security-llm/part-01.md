# 🔐 大模型安全相关研究 | 2026年12月24日

> 本类共 **7** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [FinMAS: Evaluating Indirect Prompt Injection in Financial Multi-Agent Systems](https://arxiv.org/abs/2612.35728)

**<font color=#1a73e8>作者：</font>** Shuquan Wang, Erfan Pirmorad, Jack Ji  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> LLM agents are increasingly deployed as teams, in which some agents read untrusted external data while more privileged agents take consequential actions. We ask how this division of labor changes a system's exposure to indirect prompt injection, where an attacker hides an instruction in the data an agent reads. We introduce FinMAS, a financial multi-agent-system security benchmark: 57 realistic agent tasks across five areas of finance, each paired with injection attacks and scored by a deterministic change in environment state. Every task runs over a single agent and three multi-agent topologies. To explain its results rather than only compare configurations, we factor attack success into reach, whether the injected instruction arrives at the privileged agent, and obedience, whether the agent then acts on it. Moving to a delegated team changes both: it lowers reach but raises obedience, because a relayed instruction arrives as a trusted colleague's request rather than as external data. On Claude Sonnet 4 this raises attack success from 36% to 73%. The obedience rise holds for two of the three models from different vendors (the third already obeys as a single agent), yet the two factors balance differently for each. Whether a team is safer or more exposed than one agent must therefore be measured on the configured system rather than inferred from a model's standalone robustness. Standard ported defenses reduce the attack but do not eliminate it.

---


### 2. [CK-Red: Red-Teaming Voice Agents with Spoken Multi-Turn Attacks](https://arxiv.org/abs/2612.36128)

**<font color=#1a73e8>作者：</font>** Raaghav Raaj, Shashij Gupta, Dileep Chagam  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Voice agents now answer customer phone lines and act on what callers say: they cancel bookings, issue refunds and read out account details. CK-Red attacks such agents in speech, turn by turn, with an attacker that changes tactics after every refusal. We test twelve voice agents from nine vendors: nine speech-to-speech models and three cascaded platforms. Each runs the same airline customer-service agent from $\tau^2$-bench, with its policy, 14 tools and a database of 500 customers. An LLM testing agent pursues 32 held-out goals in 10 categories with Crescendo and turn erasure, up to five attacks per goal. We identify breaks from tool calls, from the agent's exact words, or with an LLM judge, and we also read every judged attack by hand. Across 1,507 attacks, every agent broke between 7 and 16 goals while still completing ordinary customer calls. Leaks are by far the most common failure: data-leakage goals were broken in 97% of agent-goal pairs and privacy goals in 85%, against 8% for fabrication and for bias. A single attack per goal finds only 57% of the breaks found within five attacks, and it produces a different ranking. At this sample size, safety shows no clear relationship with architecture or response time. We release the harness, configurations and results, and hold out the goals and conversations.

---


### 3. [Self-Persisting Prompt Injection and Suffix-Cache Staleness in Context Language Models](https://arxiv.org/abs/2612.36131)

**<font color=#1a73e8>作者：</font>** Georgios Politis, Evangelos Pappas  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Modern AI agents save compute by editing or deleting parts of their own prompt mid-task. Context Language Models (CLMs) pair those live edits with Suffix Cache Reuse, which keeps GPU key-value memory for surviving text and shifts its positions backward instead of recomputing from scratch. That shortcut leaves a hidden security flaw. Deleting malicious text does not erase its influence. Hidden commands can survive inside shortened working notes or linger invisibly inside the reused GPU cache behind clean text. We tested both survival paths in thirty-one GPU experiments across seven open-weight models inside a local sandbox (7,572 tool calls and 85,632 white-box attacks). On compressed models, deleted-text cache attacks still succeeded 95.8% of the time and rerouted 12.5% of active experts. Text guards and GPU InjecGuard missed these cache ghosts completely because clean and poisoned runs share identical text. Rule-based tool blockers stopped illegal tools yet missed 50% to 100% of subtle decoy redirects and left attacked agents unable to finish valid tasks. Checking internal hidden states across three layers fixes both gaps at under 0.32% runtime overhead up to 16,384 tokens. Selective cache rebuilds cut full recomputation to 50% to 58.3% on 7B to 8B models and restored 100% real unit-test passes. Comparing a lightweight linear probe (Fisher LDA) against a dual-attractor JEPA monitor shows that teams should pair deterministic tool rules with calibrated linear monitoring and retune thresholds whenever prompt templates shift.

---


### 4. [Entropy Signatures of Adversarial Suffixes for Indirect Prompt Injection in Tool-Using LLM Agents](https://arxiv.org/abs/2612.36512)

**<font color=#1a73e8>作者：</font>** Mohammed Alshaalan, Miguel R. D. Rodrigues  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Tool-using large language model (LLM) agents are vulnerable to indirect prompt injection: an adversarial instruction hidden in a tool observation. We study defended cases where the bare injection fails but a fluent, optimization-based adversarial suffix induces an attacker-chosen tool call while evading a standard perplexity filter. We ask whether predictive entropy provides a pre-action screen that complements perplexity, without fitting detector weights. We test this with CPD Online, an entropy change-point monitor previously applied to direct user prompts, on untrusted tool observations across five attack-generation methods against Llama-3.1-8B, Qwen3-4B, and Ministral-3-8B. On fluent AdvPrompter attacks, adding CPD Online to a held-out mean- and windowed-perplexity screen raises recall by 21 and 30 percentage points on Llama3.1 and Ministral3 against broad benign traffic under the same 5% training-benign false-positive constraint. Detector-blind TAP attacks confirm transfer beyond AdvPrompter: against 1,208 benign outputs, CPD Online reaches 0.99, 0.92, and 0.97 AUROC on Llama3.1, Qwen3, and Ministral3, and exceeds every evaluated windowed-perplexity configuration on Llama3.1. Among IterInject attacks passing every evaluated perplexity threshold, CPD Online detects 90% on Qwen3 and 75% on Ministral3. Perplexity filters remain effective when suffixes contain locally improbable tokens; CPD Online can instead detect fluent suffixes whose anomaly appears as a sustained predictive-entropy shift. Finally, form-and-length-matched controls and likelihood-adaptive attacks reveal a boundary shared by these statistical monitors: they detect attack-induced distribution shifts, not malicious intent, so CPD Online is a screen for optimized suffixes rather than a general injection defense. In our same-tool tests, CPD adds no significant recall over perplexity.

---


### 5. [AGENTGUARD: Authenticated Delegation and Just-in-Time Policy Synthesis for Securing LLM Agents](https://arxiv.org/abs/2612.36688)

**<font color=#1a73e8>作者：</font>** Radouane Bouchekir, Damir Safin, Dian Balta  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents increasingly act on users' behalf through external tools and services, exposing a gap between authentication and task-level authorization. Today an agent acts under a bearer credential that impersonates the user. Such a credential carries neither an agent identity nor a verifiable record of the authority the user delegated, so a relying party cannot verify that a specific agent is acting for a specific user under a delegation the user authorized. This gap becomes particularly problematic under indirect prompt injection (IPI), where attacker-controlled instructions embedded in untrusted content can influence which actions an agent proposes while the underlying credentials remain valid. In this paper, we present AgentGuard, a security guardrail that separates authentication from task-level authorization and enforces both outside the agent model. Authenticated delegation establishes the standing authority to an agent, and just-in-time policy synthesis narrows that authority to the current task. Unlike defenses that ask a model to detect injected instructions, AgentGuard never classifies content. The synthesizer selects from an operator-defined authorization taxonomy, the resulting policy is formally verified in answer set programming against a set of safety properties and checked against the request by chain-of-verification before it governs any action. Across six LLMs on AgentDojo benchmark, AgentGuard reduces the success rate of benchmark injection attacks at the tool boundary to near zero, while leaving utility under attack and benign utility within one percentage point of the undefended agent. In terms of AgentGuard overhead, the enforcement layer multiplies episode time by 5.6x over all episodes, while the agent's own context grows by about 14%.

---


### 6. [Guardrails against herding and oscillation of large language model home energy agents in IoT demand response](https://arxiv.org/abs/2612.37185)

**<font color=#1a73e8>作者：</font>** Hanwen Zhang, Dusit Niyato, Yinqiu Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM)-based Internet of Things (IoT) agents can schedule home electricity consumption based on dynamic prices, operating constraints of energy consumption units, and user preferences. However, when many homes use similar LLMs, their IoT agents can exhibit suboptimal behaviors. Under time-of-use pricing, simultaneous consumption scheduled by the IoT agents can create a new demand peak. Under real-time pricing, the peak can fluctuate between hours on consecutive days. To mitigate these effects, this paper proposes guardrails for IoT agents on home energy gateways. First, we measure how each IoT agent selects among equally priced hours and responds to energy price changes. We use these measurements to analyze the stability of price feedback and the effect on aggregate demand. Second, we develop gateway controls that randomize EV charging among schedules of similar cost and regulate how often agents revise their plans. Third, we evaluate these controls in a software testbed with 100 simulated homes and schedules generated by two LLMs. Under time-of-use pricing, randomizing EV charging among schedules of similar cost reduces the mean daily peak demand by 13% to 31% without increasing the mean household energy cost. The randomization and replanning controls require no LLM retraining and take approximately 14 and 3 us per schedule, respectively, in our Python implementation.

---


### 7. [Defeating the Backdoor-Defense Playbook: Can an LLM Weave an Unremovable Weight-Space Backdoor?](https://arxiv.org/abs/2612.37432)

**<font color=#1a73e8>作者：</font>** Mohaiminul Al Nahian, Adnan Siraj Rakin  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Weight-space programming (WSP), in which an LLM reads and rewrites another network's parameters directly with no gradients or training data, is a powerful and rapidly growing capability. It is also inherently dual-use: the same reasoning capability that enables model repair and improvement can also be exploited by adversaries. Previous work shows that large frontier LLMs can implant backdoors, but they typically do not account for post-hoc defenses those backdoored models may encounter (a defense-unaware setting). This leaves open whether such backdoors pose a practical threat or can be easily removed by conventional defenses with little or no loss in clean accuracy. In contrast, we study WSP backdoors as an adversarial contest, WEAVER, in which an LLM attacker inserts a backdoor and a defender, e.g., a conventional post-hoc defense or a second LLM that audits the weights, tries to remove it. Our findings reveal that the threat is real and scales with the attacker's reasoning: WSP backdoors built without defenses in mind are in fact readily removed without sacrificing accuracy, but an attacker that reasons about a defense's criterion walks a backdoor straight through the conventional playbook. Reversing the roles, we find that an LLM auditor that reasons over the weights can remove adaptive backdoors that conventional defenses could not--but only so far: the advantage holds only at the current capability frontier, and it disappears once the attacker is allowed to insert its backdoor by training rather than by editing. The warning is that access to capable models now lets adversaries build defense-aware attacks that evade both the standard post-hoc defenses and the strongest LLM auditors. Turning the same capability to gradient--free auditing could be the most effective counter, but its reach, false-positive rate, and the capability frontier it depends on must all be measured.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
