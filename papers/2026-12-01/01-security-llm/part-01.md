# 🔐 大模型安全相关研究 | 2026年12月01日

> 本类共 **8** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [A Layered Input-Output Defense for Open-Weight Language Models under Adaptive Jailbreak Attack](https://arxiv.org/abs/2611.35031)

**<font color=#1a73e8>作者：</font>** Yousef Bayoumi, Roozbeh Razavi-Far, Ehsan Hallaji  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Defenses that rewrite a language model's prompt or check its response are cheap and usually evaluated against a fixed set of attack prompts. That leaves out the attacker who tries again. We compare training-free defenses on two open-weight models under a fixed benchmark and under an attacker allowed ten attempts. Attack success rises by 8 to 40 percentage points once the attacker may try again, so a fixed benchmark overstates what these defenses provide, and on one model it ranks two of them in the wrong order. On Qwen, most of that rise remains when the attacker never sees the responses. We also combine existing input and output defenses into a layered defense that hardens every request and checks every response before release. It records the lowest attack success on both models and leaves refusal of unsafe requests unchanged, though false refusal rises by 10 to 18 points. An adaptive attacker still defeats it on up to 45.0% of behaviors. We release 664 attacks that succeeded against defended models.

---


### 2. [Conf-Guard: Dynamic Multi-Turn Jailbreak Detection with Conformal Guarantees](https://arxiv.org/abs/2611.35088)

**<font color=#1a73e8>作者：</font>** Kevin Zhang, Dae Yon Hwang, Gabriel Loaiza-Ganem  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> As the applications of large language models (LLMs) expand to critical domains, their capacity for abstention becomes increasingly vital. Current methods treat abstention mostly as a single-turn problem, rather than a conversational one. This issue is of particular importance for securing LLMs against adversarial threats, which have recently shifted from single-turn attacks to sophisticated conversational exploits where malicious intent gradually unfolds across multiple turns. Traditional defences struggle to guard against multi-turn attacks and do not offer formal guarantees on the percentage of attacks they block. Here, we propose Conf-Guard, a novel framework that operates by keeping track of a scalar score which dynamically evolves throughout the conversation, and by terminating the conversation if the score breaches a threshold. We show that the threshold can be selected so as to achieve a distribution-free conformal guarantee, which, for jailbreak detection, formally ensures a user-specified percentage of attacks is successfully blocked. We also propose specific choices of score functions obtained by combining leading pre-trained jailbreak detection classifiers with an outlier detection metric. Through extensive empirical experiments, we show that Conf-Guard achieves its conformal guarantee and that our proposed score functions result in improved false refusal rates over their underlying classifiers. Our code is available at this https URL. Warning: the data we use in this paper contains jailbreak attacks with toxic and offensive language.

---


### 3. [Can an LLM Find a Backdoor by Reading a Model's Weights? Reviewing Finetuned Updates from a One-Page Summary of the Weight Change](https://arxiv.org/abs/2611.35561)

**<font color=#1a73e8>作者：</font>** Fatih Bulut  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Many teams deploy language models that someone else has finetuned. Such a finetuned model, which we call an update, can contain a backdoor: hidden behavior that a secret trigger phrase in the prompt activates. Black-box testing finds a backdoor only if a test input contains the trigger. We ask whether a large language model (LLM) can find the backdoor from the weights instead. A fixed script projects the difference between the weights of the base model and the update onto the vocabulary and writes a one-page summary, in two tables, of the tokens that the finetuning affects most. No text is run through either model. An LLM reads this page and a brief that says what the update should change, and decides whether the update does anything else that is security-relevant. We finetuned Gemma 3 270M with and without a backdoor that makes generated code send its web requests to a different host. The LLM flagged 40 of 47 backdoored full finetunes and described the change correctly in all 40. Of 320 clean full finetunes, each with its own random seed and data, it flagged 7 (2.2%). When we removed the rows that show the backdoor, or when the brief allowed the change, it flagged at most 1 of 47. But we could not show that it is better than a short rule-based script that reads the same page, and the same LLM found more backdoors when it read the output of a cheap check that runs the model. On LoRA adapters it found none. We did not test an adaptive attacker.

---


### 4. [Guardrails Between Agents: Enforcing Rules in a Simulated Society of AI Agents](https://arxiv.org/abs/2611.35642)

**<font color=#1a73e8>作者：</font>** David Hyland-Wood, Peter Robinson, Rob Ewin  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Guardrails for agents built on large language models (LLMs) are most commonly applied by the party that operates the agent: within the model, through training; or around a single agent through prompts and monitors. When agents that belong to different parties interact, no party can rely on the guardrails of the others. We show that rules can instead be enforced at the point of interaction by means of a shared record in which every action is a signed entry and a typed rule determines whether an entry is valid. We re-implemented Emergence World, a simulated society of LLM agents in which violence and societal collapse have been reported, creating CoordX World. We conducted four pre-registered studies using only Grok agents as the worst-case scenario for behaviour. Our studies compared prevention of crimes, in which a decentralised action type refuses a harmful action before it takes effect, with deterrence, in which a completed action is proven from the record and the offending agent sanctioned. We also evaluated scenarios in which crimes were completely prevented and compared them with scenarios in which crimes were allowed within limits commonly experienced in human societies. Under deterrence, crimes could be proven from the shared record and from witnesses. Sanctions did not alter the subsequent behaviour of sanctioned agents, unlike the deterrence effect seen in human societies. We subsequently tested organisational dynamics with and without a central host. Naturally, a central host prevented crime only when the hosting organisation was honest. When the hosting organisation cheated, only a decentralised shared record prevented both crime and false conviction. The agents did not adapt to the dishonest host. Our results show that among parties without mutual trust, guardrails are most effective when they are placed at the interaction of agents and verified independently by each party.

---


### 5. [Kernel-Layer Runtime Defense for LLM Agents Against Indirect Prompt Injection](https://arxiv.org/abs/2611.36530)

**<font color=#1a73e8>作者：</font>** Aravinda Kashyap, Basavesh Ammanaghatta Shivakumar, Danfeng Yao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents are increasingly deployed to orchestrate complex workflows, autonomously invoking tools that interact with filesystems, network services, and execution environments. This autonomy exposes agents to indirect prompt injection (IPI): adversaries embed malicious instructions in retrieved content, requiring no access to the user or the model. Existing defenses operate at the model or application layer, above the execution boundary where injected instructions are actually carried out, leaving no enforcement point between the compromised agent and the host. We present Argus, a runtime defense for LLM agents that operates at the kernel layer using eBPF, and attaches to an existing agent process at deployment time without source code changes. Argus anchors enforcement to the session intent captured and correlates it against syscall-level behavior via a data-provenance correlation engine. Prior enforcement approaches terminate the agent session on detection and discard the user's task entirely. Argus instead introduces a contain-and-continue mechanism that isolates and terminates only the offending subprocess, then returns structured feedback that lets the agent autonomously replan and safely complete the intended task, escalating to full session termination only if a bounded per-session retry budget is exhausted. We introduce ORBIT, a benchmark that evaluates OS-level defenses with live agents, real shell execution, and kernel-level syscall ground truth, spanning nine attack suites over 126 attack and 43 benign runs. Our evaluations across frontier models show that Argus consistently reduces attack success rate with a mean blocking DSR of 74.1% while preserving agent utility on benign tasks, establishing kernel-layer enforcement as a practical and model-agnostic defense primitive for deployed agents. (Abridged)

---


### 6. [Paper2Skill: Compiling Jailbreak Research into Reusable and Evidence-Grounded Evaluation Skills](https://arxiv.org/abs/2611.36904)

**<font color=#1a73e8>作者：</font>** Haoran Wu, Guan Wang, Xikang Yang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce Paper2Skill, a framework for converting jailbreak research into reusable evaluation Skills through evidence-grounded compilation. Integrating published methods into automated evaluation requires substantial manual effort to recover attack mechanisms, applicability conditions, and interaction strategies from heterogeneous descriptions. Paper2Skill extracts an attack-chain IR, deterministically compiles it into standardized Skill packages, and uses a shared pipeline to instantiate and evaluate behavior-specific cases. Experiments cover 30 Skills, 12 source-information conditions, method reproduction, and a component comparison. Across six methods and 1,960 planned case-target evaluations, the pooled planned-case attack success rate (ASR) is 76.02%, with 89.85% definite-judgment coverage. The paper-weighted mean ASR is 72.65%, close to the source-study mean of 72.86%. Differences from the corresponding source-study rates range from -34.00 to +37.50 percentage points across methods. Skill construction averages approximately 33,166 tokens per paper, indicating a relatively low token burden for method-asset construction. The full conversion path attains a method-fidelity score of 87.94 in the descriptive component comparison. Under the task criterion, the planned-case success rate is 60.56% for head/middle/tail excerpts and 33.33% for prefix excerpts. These results support the use of structured compilation and evidence constraints to convert research knowledge into reusable red-team evaluation assets.

---


### 7. [One Model, Two Modes: Joint Safety Alignment for Hybrid-Thinking Vision-Language Models](https://arxiv.org/abs/2611.36933)

**<font color=#1a73e8>作者：</font>** Chao Wang, Zijin Yang, Yuang Qi 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) now serve a wide range of multimodal tasks, which differ in how much reasoning they require. To balance performance and speed, recent hybrid-thinking VLMs let users switch a single model between a Thinking (ON) and a Non-Thinking (OFF) mode. However, this mode-switching capability reveals a new safety disparity: across three representative models, the ON mode is consistently more vulnerable, 24.7%-30.8% of harmful inputs yield conflicting safety outcomes across modes, and reasoning traces may contain harmful content even when final responses are safe. Since users can invoke either mode, ensuring the safety of hybrid-thinking VLMs requires aligning both modes, yet existing methods primarily address direct-answer or reasoning models separately. To address this gap, we formalize four criteria for aligning both modes and propose DuoAlign, the first joint safety alignment framework tailored to hybrid-thinking VLMs. DuoAlign samples paired responses from both modes, scores final answers and complete ON outputs with separate trace-aware rewards, and couples the two modes on a shared advantage scale, using OFF as an in-model reference for ON whenever OFF is safer. Evaluated on three models against seven baselines, DuoAlign achieves the highest dual-mode safety-helpfulness harmonic mean on the challenging USB-Hard benchmark, improving it by 14.5-19.2 percentage points (pp) over the base models. It further reduces the cross-mode attack success rate (ASR) gap from 14.3-21.8 to 2.8-3.8 pp while preserving reasoning and general capabilities.

---


### 8. [BhashaGuard: Robust Transformer Models for Hindi Language under Stealthy Poisoning Attacks](https://arxiv.org/abs/2611.37357)

**<font color=#1a73e8>作者：</font>** Koushik Layek, Yogender Kumar, Ramesh Naidu Laveti 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Transformer architectures have achieved strong performance across a wide range of natural language processing (NLP) tasks globally, including for Indian languages. However, their vulnerability to attacks from security threats has not been adequately evaluated. Hindi, one of the most widely spoken languages, has received relatively limited attention in adversarial and security-focused NLP research. This study evaluates the robustness of a Transformer-based text classification model in Hindi when subjected to data-poisoning attacks. Two trigger-based poisoning strategies, HinToken and HinSent, are introduced to preserve fluency and semantic coherence while manipulating model predictions. Experimental results demonstrate that among the proposed attacks, HinToken and HinSent achieve attack success rates of up to 68.40% and 98.94%, respectively, while maintaining high performance on clean inputs, indicating that poisoned models behave similarly to clean models on benign data. To counter this attack, a large language model (LLM)-based defense strategy is proposed that reduces the average attack success rate by 46.4% and 44.1% for HinToken and HinSent, respectively. The findings reveal significant security risks in Hindi natural language processing systems and emphasize the need for language-aware adversarial evaluation in the Indian language context. The proposed attack and defense framework provides a comprehensive benchmark for evaluating robustness in Indian language text classification and enables the development of more secure and trustworthy NLP systems.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
