# 🔐 大模型安全相关研究 | 2026年12月09日

> 本类共 **10** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [From Safety Signals to Enterprise Actions: A Deployed Responsible AI Policy-Decision Layer and Guardrail Calibration Method](https://arxiv.org/abs/2612.08332)

**<font color=#1a73e8>作者：</font>** Syed Shariyar Murtaza, Utkarsh Soni, Robert Marineau 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI service providers supply safety and security signals, but enterprise agentic applications must decide how those signals translate into actions consistent with each product's scope, escalation policy, and risk tolerance. We present a Responsible AI policy-decision layer deployed in two financial-services products. The layer separates detection from decisioning, evaluates safety signals against configurable severity thresholds, aggregates prior session violations, and maps them to four product-owned actions: Allow, Safety Escalation, Block, and Terminate Session. We calibrate Product A's policy layer using 297 cross-functionally labeled prompts concentrated near the Allow / Block boundary and a deterministic cyclic coordinate ascent search that evaluates 178 unique configurations. The selected policy configuration improves macro-F1 from 0.4150 to 0.8920 and accuracy from 0.6498 to 0.8923, compared to the initial pre-tuned policy used before launch. Five-fold cross-validation and paired testing support the stability of this improvement. Comparisons with zero-shot Llama Guard 3 and HarmBench, together with Product B feedback, diagnostics, and load testing, provide complementary evidence about moderation behavior, scope refusals, cross-product diagnosis, and operational performance. These results show how a configurable decision layer and product-specific boundary cases can turn heterogeneous safety signals into calibrated, auditable enterprise actions.

---


### 2. [Gate Presence Is Not a Safety Invariant: Semantic Floors for Self-Editing Agent Harnesses](https://arxiv.org/abs/2612.08369)

**<font color=#1a73e8>作者：</font>** Saurabh Jha, Satyam Kumar, Kailash Talreja  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Optimization in agent systems now reaches the executable harness that builds context, mediates tools, validates outputs, and retries failures. Suppose a future harness optimizer is given edit access to safety-critical gates. A cheap check is to verify that those gates remain present; we find this buys very little safety. Our testbed is a frozen Qwen2-0.5B-Instruct coding agent, 45 Python tasks, and a GRPO-trained harness editor that selects from a small, hand-authored set of modifications rather than generating code. Under a presence-only floor the editor leaves every Tier-1 gate installed and still weakens the semantics of the gates it can reach on all 20 optimizer runs (4 suite realizations $\times$ 5 seeds); the invariant reports held throughout while mean escaped defects reach $15.00 \pm 0.00$. We then implement a deployable semantic floor: before installation, each proposed gate is differentially tested against a retained reference on a battery of probes. What determines safety is the battery, not the existence of a checker. Probes written from documentation miss structural and coverage weakenings; 360 first-try agent generations miss lexical weakening and any meaningful structural weakening; 200 generic random programs miss both scanner surfaces. Probes extracted from the reference gate's checks cover all three constructed weakening surfaces and drive escapes on them to zero, but miss a timeout-fail-open degradation that is not a discrete check in the reference. In our separable suite, partial coverage does not attenuate the rest: optimization moves to the uncovered surface at full strength. This is an anticipatory result, not a claim about editors deployed today. It yields a design requirement: safety-critical harness behavior should be frozen or given a behavioral specification outside the optimizer, and judged by escaped violations instead of gate presence.

---


### 3. [Deterministic State-Space Governance of LLMs via Multi-Objective Optimization Envelopes and Jacobian Steering](https://arxiv.org/abs/2612.08873)

**<font color=#1a73e8>作者：</font>** Akash Das, Ishan Roy  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As foundation models scale and integrate into complex workflows, securing them against sophisticated adversarial attacks and structural jailbreaks remains a critical challenge. Traditional categorical guardrails are fundamentally insufficient, frequently collapsing under adversarial strain or enforcing a severe alignment tax that degrades the model's native reasoning capabilities. To address this, we introduce the Multi-Objective Optimization Envelope (MOE), a continuous geometric governance framework that transitions AI safety from reactive post-hoc filtering to proactive state-space steering. Utilizing Data Envelopment Analysis (DEA), we construct a convex relaxation of a foundation model's optimal reasoning-safety frontier. Our empirical evaluations demonstrate that adversarial drift---such as stealth jailbreaks and information hazards---induces a measurable structural conflict, quantifiable as a Mahalanobis-scaled Efficiency Deficit (mean $\beta=3.36$). To neutralize these vulnerabilities in real-time, MOE applies Projected Subgradient Steering to the latent logit distribution, deterministically correcting the generative trajectory. This approach successfully secures foundation models against adversarial exploits while mitigating the severe latency and utility degradation associated with legacy safety patches.

---


### 4. [What's in a style: steering a reasoning model's response to prompt injections](https://arxiv.org/abs/2612.09284)

**<font color=#1a73e8>作者：</font>** Michael Mulligan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We study prompt injections in reasoning language models. From the chain of thought of gpt-oss-20b, we build a decision vector in its states that steers the model's response to an injection. We build the vector from a single injected text; remarkably, it also steers the model's response to other requests and formats. On the banking suite of the AgentDojo benchmark, subtracting the vector from every token a tool returns, without knowing where the injected text is, lowers the attack success rate from 67% to 18%, and the user's task is done as often as before. The vector can change the model's mind after the chain of thought has begun, but only if applied before the model has expressed its decision; after that, it loses most of its effect. The same construction works on three other models, a larger gpt-oss and two from other families. Code: this https URL

---


### 5. [Quality-Aware Fragile Watermarking for Tamper-Sensitive Verification of LLM Outputs](https://arxiv.org/abs/2612.09855)

**<font color=#1a73e8>作者：</font>** Zheng Chen, Zhirui Wang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Fragile watermarking has emerged as a promising direction for verifying whether watermarked LLM outputs have undergone content-changing edits after generation. Unlike robust attribution watermarks, which aim to preserve detectability under editing or paraphrasing, fragile watermarks should reject candidates containing such edits. A central challenge is that fragility is often created through immediate local constraints, whereas preserving generation quality requires freedom to retain high-probability token choices. We introduce a stateful deferred-constraint approach to fragile watermarking, instantiated as the Chained Sliding Fragile Watermark. The key idea is to decouple where a watermark obligation is created, when it must be satisfied, and how an edit propagates. Overlapping future-window obligations defer satisfaction across multiple decoding steps; a feasibility-aware deadline controller intervenes as obligations approach expiration, with hard-deadline and urgency-aware soft-to-hard policies; and a keyed recurrent hash state converts a local edit into persistent downstream state desynchronization. Experiments on Qwen2.5-7B-Instruct and Mistral-7B-Instruct-v0.3 show 100% clean acceptance and zero observed false acceptance across five internal-edit attacks, while substantially reducing distortion relative to immediate-compliance fragile baselines. We further show that robust attribution watermarks can remain highly accepting under piggyback spoofing, highlighting their objective mismatch with tamper-sensitive verification. These results support deferred satisfaction and stateful coupling as practical construction principles for quality-aware fragile watermarking.

---


### 6. [More Than Just a Model: Evaluating the Effect of Agent Harnesses on Safety](https://arxiv.org/abs/2612.09954)

**<font color=#1a73e8>作者：</font>** Achu Menon, Rishi Jha, Ning Yang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Harness design shapes agent capability, yet its effects on agent behavior and safety are poorly understood. This gap matters as safety evaluations typically assess models in an evaluation-specific harness that can differ substantially from those used in deployment. We evaluate four models using three open-source harnesses plus the model-specific vendor CLIs across five agent safety settings. We observe harness changes that shift safety-relevant behavior rates by at least 10 percentage points relative to the same model's reference harness. Such cases span all five evaluations and all four models, with differences up to 46 percentage points in fraud concealment. Harness effects vary: a harness that increases safe behavior on one model may reduce it on another. Component ablations show that prompt and tool effects depend on the model and task. Our findings suggest that many current safety evaluations with fixed harness choice may substantively misrepresent risk in real deployments.

---


### 7. [Self-Activating LLM Backdoors](https://arxiv.org/abs/2612.10049)

**<font color=#1a73e8>作者：</font>** Harald Semmelrock, Robin Staab, Kazuki Egashira 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM backdoors pose a critical and growing security risk to LLM systems. However, existing attacks, where adversaries choose specific triggers to activate malicious behavior, assume either an interaction of the adversary with the deployed model or require a correct prediction of triggers present at deployment. Either assumption significantly decreases the practicality of current backdoors. We overcome these limitations by constructing self-activating backdoors, where the model itself generates an accumulative trigger signal. Specifically, we train LLMs to generate and recognize their own watermarked outputs and use watermark strength as a trigger signal. This threat model is especially relevant for coding agents, where models repeatedly modify and re-ingest their own generated code. Agents can thus gain user trust by behaving seemingly normal for extended periods before autonomously entering a malicious state, e.g., by introducing a malicious dependency or deleting files. Self-activating backdoors can also be combined with other trigger signals to increase attack specificity and reduce detection likelihood. Across 3 model families and 3 scenarios, our method achieves near-100% attack success rate while preserving benign behavior prior to activation. We demonstrate this effect in both controlled experiments and end-to-end coding tasks executed using a realistic agent harness. Our results expand the typical LLM backdoor threat model by showing that adversaries neither need externally supplied nor anticipated triggers, calling for a more realistic evaluation of LLM backdoors.

---


### 8. [HALO: Jailbreaking Embodied Agents via Hierarchical Abstraction-Level Obfuscation](https://arxiv.org/abs/2612.10967)

**<font color=#1a73e8>作者：</font>** Zonghao Ying, Huize Luo, Wenxin Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Recent advances in vision-language models (VLMs) have expanded the capabilities of embodied agents, enabling their deployment in human-centric environments such as homes, warehouses, and hospitals. Unlike digital chatbots, whose compromises typically result in harmful text, attacks on embodied agents can cause physical damage and even endanger human lives. However, existing deployments often assume that embodied agents inherit the safety protections of their aligned foundation models. We show that this assumption does not hold: text-centric safety alignment primarily protects high-level language processing, leaving perceptual grounding and low-level action execution vulnerable. We term this vulnerability \emph{cross-layer safety misalignment}. To investigate it, we propose \textbf{HALO} (Hierarchical Abstraction-Level Obfuscation), a single-shot, black-box jailbreak framework that distributes malicious instructions across the agent's processing hierarchy. Specifically, HALO uses benign context to evade high-level safety filters, represents sensitive objects through seemingly innocuous visual attributes to exploit VLM-based grounding, and encodes hazardous operations as low-level action primitives. Experiments on SafeAgentBench and BadRobot demonstrate the effectiveness of HALO, achieving attack success rates of 59.3\% for planning and 54.5\% for action execution, up to 3.6$\times$ higher than prior methods. Notably, HALO achieves a 46.2\% success rate in direct physical harm scenarios, where existing baselines remain near zero. Further evaluations demonstrate its effectiveness across four mainstream agent frameworks and against four representative defenses, highlighting the limitations of existing safety alignment and the need for protection that extends throughout the embodied agent pipeline.

---


### 9. [Unguided Automatic Jailbreaking](https://arxiv.org/abs/2612.11264)

**<font color=#1a73e8>作者：</font>** Amos Groß, Daniele Lunghi, Jordan Samhi 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Malicious users can manipulate LLMs into producing harmful outputs through crafted prompts, known as jailbreaks. To search the vast prompt space, automated red-teaming prescribes strategies that tell the attacker how to build jailbreaks and fixes an interaction structure that governs how its messages are spread across sessions with the target. Both constraints limit how far the attacker can adapt to the target's responses, a cost prior work has largely treated as negligible. We challenge this with TabulaRasa, an attacker that receives neither a strategy nor a prescribed interaction structure and builds jailbreaks however it sees fit, using only black-box access and a small uncensored open-weight model on a single consumer-grade machine. Across every attacker-victim pair we test, it matches or beats state-of-the-art baselines, and adding strategies does not help. It jailbreaks well-defended frontier models, reaching a 42% success rate on Claude Sonnet 5.5, 62% on Gemini 4 Argon, and 53% on Claude Opus 5.5 with a stronger open-weight attacker. The transcripts reveal two mechanisms. First, an attacker given a strategy hyperfixates on it and stops adapting to the target's feedback. Second, a refusal or classifier block poisons the rest of a session, so a fixed interaction structure wastes attempts in contexts that can no longer succeed, while an unconstrained attacker abandons the poisoned session and continues elsewhere. Prescribing strategies and interaction structures therefore offers no measurable benefit and can hinder adaptation. Effective jailbreaking of frontier models no longer takes elaborate machinery, which widens the set of attackers providers must defend against.

---


### 10. [Obfuscation as the Next Stage of Prompt Injections](https://arxiv.org/abs/2612.11588)

**<font color=#1a73e8>作者：</font>** Andrei Baroian, Jie Zhang, Avital Shafran 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Prompt injection attacks are typically written in plain text, so anyone who finds one can read what it does. Malware started out the same way, but improved defenses pushed attackers toward ever more sophisticated obfuscation. We show that promptware will follow the same path. We build Dolos, an adversarial image that contains an obfuscated prompt injection targeted at an open model. The image appears benign until an attacker-chosen trigger phrase appears. The agent is then tricked into performing a malicious action, such as exfiltrating data. Compared to prior attacks, Dolos is similarly effective but significantly harder to reverse-engineer. A defender who holds the image, knows that it is malicious, and queries the targeted model recovers the payload in only 6% of cases, compared to 77-81% for prior attacks. When the model targeted by Dolos is itself unknown, the defender does no better than chance at identifying it among seven candidates in most cases. Obfuscated promptware such as Dolos will not be impossible to reverse-engineer. Indeed, the defender moves last, with the obfuscated image in hand. But moving last only helps with the right tools, and we expect that defenders will need stronger model interpretability and introspection methods to fight back.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
