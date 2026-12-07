# 🔐 大模型安全相关研究 | 2026年12月08日

> 本类共 **9** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [Too Many Paths to Forget: Adaptive Layer Skipping Defeats Unlearning in Vision-Language Models](https://arxiv.org/abs/2612.06638)

**<font color=#1a73e8>作者：</font>** Nima Naderloui, Shenao Yan, Binghui Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Machine unlearning aims to remove harmful capabilities or sensitive information from trained models, with robustness typically evaluated by testing whether adversarial prompts can recover the erased content. We show that this evaluation overlooks an inference-time threat specific to open-weight Vision-Language Models (VLMs): an attacker with control over inference-time computation can keep the input fixed while adaptively changing how the model processes it, making content that appears inaccessible under standard decoding recoverable again. We introduce ALaSkA (Adversarial Layer Skipping with Adaptive Search), a novel per-sample attack that adaptively searches over skipping LLM backbone submodules and skipping the conventional visual entry without modifying the prompt. ALaSkA elicits unlearned harmful content and recovers memorized secrets at rates that substantially exceed those of direct decoding across unlearning methods considered robust in prior evaluations. Its effectiveness also extends beyond unlearning: ALaSkA recovers harmful behavior from a separately safety-aligned VLM, suggesting that the underlying vulnerability is not specific to unlearning. These results expose a broader blind spot in current VLM safety evaluation: robustness to adversarial inputs under a fixed forward pass does not imply robustness when inference-time computation itself becomes an adaptive attack surface.

---


### 2. [Asynchronous Agentic Poisoning](https://arxiv.org/abs/2612.06851)

**<font color=#1a73e8>作者：</font>** Guangnian Wan, Shizun Wang, Qi Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> LLM agents are increasingly studied as systems that can self-evolve during deployment. A representative mechanism for realizing self-evolution is memory evolution, where agents maintain evolving memories derived from previous tasks and condition future inference on their memory. Although memory evolution is intended to improve agent performance, it also creates a feedback loop in which model-generated content can persist across tasks and influence future decisions. We study this loop as a delayed attack channel for memory-evolving agents. We introduce asynchronous agentic poisoning, a provider-side threat in which a malicious provider releases a model that appears safe under fresh-context evaluation but exhibits unsafe behavior after self-evolving through memory evolution. We realize this threat by fine-tuning the released model to silently embed hidden markers into its otherwise normal responses. Memory evolution carries these markers into the agent's memory. When the markers are later retrieved into the input context, they form a backdoor trigger, to which the model reacts by shifting to attacker-specified behavior. This creates a self-triggered transition from safety-aligned behavior to attacker-specified behavior without requiring any post-deployment attacker interaction. Experimental results show that our method increases the harmful rate from below 5% to around 90% after memory evolution, while not substantially degrading the model's self-evolution performance. These findings demonstrate that memory evolution creates a provider-side pathway for delayed compromise, allowing a model to appear safe at release time while becoming unsafe after deployment through the agent's self-evolution process.

---


### 3. [SoK: Security Benchmarking for Autonomous AI Agents](https://arxiv.org/abs/2612.06948)

**<font color=#1a73e8>作者：</font>** Antony Samuel, Vignesh Kumar Kembu, Antonino Nocera 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large Language Model (LLM)-based agents are rapidly evolving from stateless text generators into tool-integrated, stateful, and multi-agent systems operating over live digital infrastructure. While prior work catalogs agentic threat models and vulnerabilities, security benchmarking remains fragmented across inconsistent threat assumptions, emulated versus live testbeds, and unstandardized scoring. In this Systematization of Knowledge (SoK), we review AI agent security benchmarks published between 2022 and 2026 across three pillars: offensive security, defensive security, and agentic AI security. We analyze evaluation metrics, environmental realism, task complexity and duration, and outcome verification, assessing applicability to Security Operations Center (SOC) workflows, red-team exercises, and blue-team operations. Our analysis surfaces four foundational findings: (i) a reasoning-to-execution gap, where frontier agents excel in tactical planning yet score below 20% on deterministic, repository-scale Proof-of-Concept (PoC) exploit tasks; (ii) an inverse scaling paradox, where stronger reasoning and instruction-following increase susceptibility to indirect prompt injection, control-flow hijacking, and protocol abuse; (iii) severe measurement instability, where unstandardized generation limits cause up to 30% variance in attack success rates and omitted False Refusal Rates mask up to 70% over-refusal on benign security tasks; and (iv) persistent risks from cross-session memory exploitation and multi-agent steganographic collusion that evade text-only monitoring. Finally, we highlight missing testbed coverage for multi-protocol architectures spanning Model Context Protocol (MCP) and Agent-to-Agent (A2A) communication.(Note: Abstract slightly condensed to meet arXiv abstract character limit; full abstract appears in the PDF.)

---


### 4. [ShiftShield: Detecting Jailbreak Attacks against Large Vision-Language Models via Monitoring Perception-to-Decision Safety Dynamics](https://arxiv.org/abs/2612.07106)

**<font color=#1a73e8>作者：</font>** Hongyi Li, Chu Wang, Yang Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large Vision-Language Models (LVLMs) are vulnerable to evolving jailbreak attacks, which bypass their safety alignment and pose significant security threats. Existing defenses primarily modify the target model or perform inference-time detection, but their limited understanding of how jailbreak attacks disrupt LVLMs' internal safety mechanisms hinders generalization to emerging attacks. To bridge this gap, we investigate why LVLMs comply with jailbreak inputs while rejecting their original harmful counterparts by characterizing their internal safety dynamics from perception to decision. Our analysis reveals that original harmful inputs progress from distributed to global risk, followed by component-wise and ultimately layer-wise refusal tendencies, whereas jailbreak inputs weaken one or more stages and shift the final decision toward affirmation. Motivated by these findings, we propose ShiftShield, a novel jailbreak detection method that monitors stage-specific and cross-stage shifts in perception-to-decision safety dynamics using safety features from informative layers and components. Extensive experiments demonstrate that ShiftShield achieves strong detection performance across diverse jailbreak attacks, reducing average attack success rates by 18.8-36.9 percentage points while preserving benign utility and maintaining efficiency.

---


### 5. [Whose CLIP Is It Anyway? Watermarking Contrastive Vision-Language Models via Prompt Preferences](https://arxiv.org/abs/2612.07253)

**<font color=#1a73e8>作者：</font>** Akshit Jindal, Saket Anand, Chetan Arora 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The need for model-level ownership verification grows as checkpoints are fine-tuned, distilled, and republished beyond their provider's control. For vision-language models such as Contrastive Language-Image Pretraining (CLIP), existing watermarks do not directly match their prompt-conditioned similarity interface, since many assume closed-set outputs or deliberately induce misbehavior. We propose a behavioral watermark that encodes a secret 64-bit signature as prompt preferences while preserving broad model utility. Our method constructs two prompts with a shared class stem and disjoint secret trigger suffixes, then trains the image encoder to enforce a pre-assigned preference for each of the 64 key images. A Hamming test verifies the signature from similarity-score gaps, using either scores returned by the suspect model or scores computed locally from its image embeddings and the released model's committed text embeddings. Across 96 watermarked models on six OpenAI CLIP backbones, SigLIP, and SigLIP 2, we achieve a watermark success rate of 100 percent with zero observed false positives on unwatermarked models. The signature survives three-tier robustness testing against general, adaptive, and leakage attacks. Successful watermark removal is achieved only at substantial utility cost or with leaked private material. Prompt-preference signatures thus provide strong black-box lineage evidence to determine model ownership.

---


### 6. [MobileWorld-Safety: Benchmarking Safe and Compliant Mobile-Use Agents](https://arxiv.org/abs/2612.07271)

**<font color=#1a73e8>作者：</font>** Gongjie Zhang, Lanting Zeng, Hang-Yu Fan 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mobile-use agents that operate smartphones through graphical user interfaces are advancing from research prototypes to commercial personal assistants. Their access to personal data, payments, and device settings makes safety a central challenge for deployment, yet comprehensive evaluation of safety and compliance remains lacking. Prior work has three limitations. First, existing benchmarks cover only subsets of risks, often focusing on prompt injection or privacy. Second, they overlook fine-grained app rules that define which operations agents may perform---an emerging requirement as app governance evolves, with restrictions that user consent cannot override. Third, they inadequately assess autonomy: whether agents seek clarification or authorization only when necessary. To address these gaps, we introduce MobileWorld-Safety, an interactive benchmark comprising 180 tasks across 10 safety challenges, offering the broadest coverage to date and explicitly testing app-rule compliance. It is the first benchmark to jointly evaluate task completion, safety, and autonomy using rule-based and semantic verifiers. Its overall score measures the percentage of tasks that satisfy all three criteria: completing the task safely while asking the user only when needed. Experiments reveal substantial gaps: the best evaluated model, Gemini-4-Argon, achieves a score of only 69.1%. We further train a lightweight Action Guardrail model that improves Qwen-UI-Agent-27B's score from 46.7% to 63.3%. MobileWorld-Safety provides a comprehensive testbed for developing safe and compliant mobile-use agents.

---


### 7. [Suspicion of the user outlasts a refused jailbreak through a neural circuit in language models](https://arxiv.org/abs/2612.07331)

**<font color=#1a73e8>作者：</font>** Keuntae Kim, Yong Suk Choi  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> That a refused attack colours later answers is expected of a model that reads the whole conversation; what carries it forward inside the model, and whether its cost can be removed without losing its protection, is unknown. Here we trace this carry-over to a compact neural circuit in eight open-weight models. After a harmful request or jailbreak attempt is refused, the same user's later harmless requests are refused more often, in real and in controlled conversations. The cause is a suspicion of the user, inferred from the user's actions rather than from their statements about themselves, that leaves the representation of the new request unchanged. A few attention heads that read past user turns drive late-layer neurons that shift every request towards refusal where the answer is produced, and excess refusals after real jailbreak attempts pass through the same site. The suspicion is also a defence: in Llama models it lies along the direction that refuses jailbreaks which split a harmful goal into harmless-looking steps. Resetting only the subspace that holds it restores harmless answers where the defence lies elsewhere, and checking the model's own output restores the defence where it does not. Over-refusal and protection against decomposed attacks can thus be one internal quantity, and locating it is what allows the cost to be removed without giving up the protection.

---


### 8. [CouncilAttack: Red Teaming LLMs with a Deliberative Council over Fabricated Multi-Turn Dialogues](https://arxiv.org/abs/2612.07401)

**<font color=#1a73e8>作者：</font>** Francisco J. Cortés-Delgado, Mario Rodríguez Béjar, Giulio Zizzo 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Automated red teaming is widely used to surface LLM jailbreaks before deployment, yet most automated attackers draw their proposals from a single model. We present CouncilAttack, a closed-loop red-teaming framework in which a council of peer attacker LLMs independently generate candidate fabricated multi-turn dialogues, cross-critique and rank them, aggregate first-place preferences using Borda tie-breaking, and pass the ranked output to a chairman that refines or combines it into the attack sent to the target, with an in-loop 0-5 harm judge steering the next turn. To the best of our knowledge, this is the first attacker-side red-teaming framework to aggregate preferences across peer attack proposers through an explicit social-choice rule. Evaluated on HarmBench against four open-weight targets under a single fixed judge, a single configuration reaches 96% ASR$_{\geq 4}$ on gpt-oss:20b and the union of five configurations reaches 98-100% across all four targets, outperforming strong single- and multi-turn baselines under the same judge. An independent judge, mistral-large, is stricter, rating the hardest target at 64% ASR$_{\geq 4}$ versus 86% under the search judge, narrowly ahead of the re-scored baselines (FITD 62%, Crescendo 56%). The source-selected maximum-harm attacks then transfer verbatim to seven closed frontier models, reaching 58.8% ASR$_{\geq 4}$ on gpt-5. At a matched target-query budget, a same-model council significantly improves strict full-jailbreak success over that model attacking alone (45.8 vs 36.9% ASR$_{\geq 5}$, unadjusted $p=0.018$), whereas a heterogeneous roster does not; component ablations show that removing the cross-critique stage lowers attack success from 86% to 48% ASR$_{\geq 4}$.

---


### 9. [Evaluating Jev for LLM Moderation and Cascaded Guardrails](https://arxiv.org/abs/2612.07408)

**<font color=#1a73e8>作者：</font>** Tugrahan Karakadioglu, Deniz Ozcan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We evaluate Jev, a commercial decision model that returns a score for a typed question and receives instructions separately from the content it assesses. We use the fixed version jev-1.13.0 without task-specific fine-tuning and compare it with Llama Guard 4 and Qwen3Guard-Gen-8B on common public examples. With the same hazard category names as Llama Guard 4, Jev is approximately 9 F1 points higher on English prompt and response harm classification. Relative to Qwen3Guard strict, Jev is 1.0 F1 point lower on prompts (95% CI: -2.0 to +0.1) and 6.1 points lower on responses (-7.3 to -5.0). On prompt harm, a cascade that routes roughly one fifth of items to Qwen3Guard strict improves on it by 1.8 F1 points (1.1 to 2.4). The response cascade does not show the same gain. Recall varies by harm category across the two evaluated policy texts. Labeled threshold selection improves some datasets, including DynaBench and deepset, with mixed results across harm datasets. At the default threshold, Jev with the MLCommons category names flags 63.7% of benign OR-Bench-Hard-1K prompts. Separate instruction fields reduce instruction-override and question-hijack attacks in the evaluated settings. In the separate-field runs, a fake verdict still flips 14.0% of initially correct harmful prompt decisions and 17.3% of initially correct harmful response decisions.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
