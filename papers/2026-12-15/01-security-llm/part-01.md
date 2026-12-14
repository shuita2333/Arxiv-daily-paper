# 🔐 大模型安全相关研究 | 2026年12月15日

> 本类共 **6** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [TOAST: Requirement Compilation and Trusted Refinement against Prompt Injection](https://arxiv.org/abs/2612.17952)

**<font color=#1a73e8>作者：</font>** Ruofan Liu, Yun Lin, Jin Song Dong  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Indirect prompt injection (IPI) hijacks LLM-based tool-calling agents through instructions hidden in tool outputs. System-level defenses enforce security outside the model, but decide which data may affect the run in coarse or uncertain ways. Plan-based and policy-based defenses fix the plan or the rules before any data is read, so they block the values and steps that data-dependent tasks need. Alignment-based defenses let the run change, but rely on a model that reads the attacker's text to decide whether each call fits the task.
We propose TOAST, which reformulates IPI defense as online trust inference over a compiled security requirement. It builds on two insights. Trust follows who can write the data rather than what it says, and the user request fixes the preconditions of its actions before the values are known. (i) Requirement compilation turns the request, before any tool output is read, into a security requirement in a domain-specific language. (ii) Trust propagation infers the trust of each part of a tool output from the tool spec, and lets only trusted parts refine the requirement. (iii) A security harness checks every state-changing call against the current requirement and returns feedback on violations, so the agent can revise it. No model reads untrusted content when deciding whether a call may run. We evaluate TOAST on AgentDojo and AgentDyn with four agent models, under the important instructions attack, the tool knowledge attack, and adaptive attacks, against six system-level and four prompt-level defenses. On AgentDyn, TOAST retains at least 86% of the undefended agent's utility under attack and lowers the attack success rate from 21.1-44.6% to at most 3.6%, comparable to the most secure baselines. There, its utility under attack exceeds that of the strongest system-level defense on every model, by up to 43.5 points, at a comparable runtime cost.

---


### 2. [No Words Needed: Automated Semantic Prompt Injection via Text-Free Images](https://arxiv.org/abs/2612.18611)

**<font color=#1a73e8>作者：</font>** Chih Yang, Jia-Hong Wang, Jiahao Peng 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Input guardrails for multimodal large language models (MLLMs) mostly look for harmful intent that is written: in the prompt, in text rendered into an image, or in a caption derived from it. We study what happens when the intent is depicted instead. Semantic Prompt Injection (SPI), an automated black-box attack, draws a malicious coding objective as a text-free procedural diagram of icons and arrows and sends it with an empty text prompt. Unguarded, SPI is weak. On 24 HarmBench cyber-intrusion behaviors and six commercial MLLMs, it succeeds on 11.1% of behavior--victim pairs in our archived run, and all 16 of these successes pass execution tests. Over three replications at a 30-query budget, it reaches 10.6%, several times below text jailbreaks, mostly because the victims misread the diagrams. However, attack success rate (ASR) alone misranks attacks once a guard is deployed, since an attacker needs success and evasion on the same input. We therefore measure \emph{guarded} success per input. On HarmBench and RMCBench, TAP falls from 74% to 17% behind WildGuard and to 10% behind a layered guard stack, whereas SPI keeps 28% behind both. Behind the layered stack, this is the most of all seven attacks we test; behind WildGuard alone, FC-Attack keeps a similar 28%, and behind Llama Guard 4 alone, TAP keeps 41%. SPI evades not because its payload is hidden, but because most of the tested small guards do not read depicted intent. WildGuard and Llama Guard 4 pass 99.8% and 99.1% of SPI inputs, yet they also pass every style-matched benign diagram and every diagram with overt harm icons, so their detection advantages stay below one point. Victims prompted as moderators catch the most, about a fifth of SPI inputs.

---


### 3. [HAIG: Human--AI Interpretation Gap in Agent Security](https://arxiv.org/abs/2612.18697)

**<font color=#1a73e8>作者：</font>** Kazumasa Omote  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI agents based on large language models can interpret natural-language instructions and autonomously perform external actions such as sending emails, manipulating files, calling APIs, updating databases, and conducting financial transactions. In such systems, natural language functions not only as a communication medium but also as a de facto execution and authorization interface. Unlike conventional APIs and access-control mechanisms, however, the scope of authorization expressed in natural language is not precisely defined. In this study, we formalize the difference between the range of actions that a human believes to have authorized through natural language and the range of actions that an AI agent infers to be authorized as the Human--AI Interpretation Gap (HAIG). This gap can lead to excessive disclosure of confidential information, failure to perform necessary security actions, or operations on unintended resources. We distinguish HAIG from existing AI-agent security problems and organize its sources and security effects. We also present design requirements for an interpretation-aware security architecture based on Executable Intent Representation and external authorization enforcement.

---


### 4. [Argox: A Framework for Securing Large Language Models from Model Inversion Attacks](https://arxiv.org/abs/2612.18849)

**<font color=#1a73e8>作者：</font>** Mansi Krishnakant Modi, Robert Hortua Leal, Maryam Tanha 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly vulnerable to privacy attacks at inference time, including model inversion, training data extraction, and prompt injection. Prior research on privacy attacks against LLMs has largely emphasized improving attack success, while practical defenses for deployed models remain limited. Existing mitigation approaches mainly rely on training-time techniques such as differential privacy, data filtering, or unlearning, which are often infeasible for proprietary or already deployed systems. This leaves a critical gap in real-world protection, as no unified inference-time framework currently detects privacy leakage by jointly monitoring multiple signals during generation. This paper presents Argox, an opensource framework for real-time protection of LLMs through a multi-evaluator council architecture that intercepts and classifies incoming prompts before they reach the target model. The system dispatches each prompt to a heterogeneous council of five independently trained LLMs, which return structured threat assessments that are aggregated through an adaptive consensus mechanism. When inter-model disagreement is high, the system applies outlier-robust filtering; when agreement is strong, it uses confidence-weighted averaging. To support systematic evaluation, we have created a multilingual benchmark dataset of 1,878 prompts spanning six languages, covering adversarial attack families such as model inversion, data exfiltration, jailbreak attempts, and system prompt extraction, alongside balanced benign samples. Experimental results show clear separation between benign and adversarial inputs, with 95.58% benign accuracy and no malicious prompts misclassified as benign. Performance is consistent across six languages, confirming multilingual robustness, while council disagreement in over 60% of prompts supports the need for multi-model aggregation.

---


### 5. [Text Preprocessing for Red Teaming of Large Language Models](https://arxiv.org/abs/2612.18946)

**<font color=#1a73e8>作者：</font>** Erion Çano, Ivan Habernal  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The growing popularity of LLMs (Large Language Models) comes with additional safety, security, and ethical risks because of potential misuses. Jailbreak attacks based on prompt optimizations or encryption transformations are able to obfuscate the malicious intentions of the adversary queries and retrieve unsafe responses from the models, reaching high success rates.
In this work, we perform LLM red teaming by exploring attacks based on simple text preprocessing operations which are very common in computational linguistics. They preserve both prompt and output readability, contrary to more complex attack methods such as those that encipher prompt transformations which render the adversary queries and the model responses unreadable for the humans. We stack the preprocessing steps one after another and direct them to the LLMs in the form of a decoding task.
Our attacks reach success rates between 0.119 and 0.599, indicating that this strategy is comparable to those of similar studies. On the other hand, unlike the similar attacks, it preserves human readability of both prompts and model responses which enables drawing extra insights. Furthermore, our attacks are harder to detect, simpler and easier to implement, and also faster to run, requiring almost no computation load on the side of the adversary. We hope that our findings will help future works about strengthening the defense mechanisms against advancing attacks.

---


### 6. [The Scar of RL: Membership Inference Attack for Reasoning Models](https://arxiv.org/abs/2612.18954)

**<font color=#1a73e8>作者：</font>** Ilia Mahrooghi, Emmanuel Abbe, Antoine Bosselut  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) is a critical post-training stage of frontier reasoning models. However, the prompts used during RL training are rarely disclosed, making it difficult to determine whether benchmark questions used to evaluate post-trained models were included during RL training, which would bias downstream evaluations. Existing membership inference attacks, developed primarily for pretraining and supervised fine-tuning, typically exploit reduced loss on observed target sequences. However, this principle does not translate directly to RL, where training optimizes rewards over model-generated trajectories rather than computing loss on fixed ground-truth sequences. To adapt membership inference to the RL regime, we examine how RL training leaves traces in generated outputs rather than loss values. We find that RL prompt exposure can leave complementary signals in the model's generated outputs, such as higher confidence in sampled continuations, more consistent solution paths and final answers, more saturated verifier outcomes, and reduced variance across independent rollouts. However, because the magnitude of these signatures varies substantially across model and tasks, no single signal reliably distinguishes seen prompts from unseen ones. In response, we introduce SCAR, which defines 15 measurable signatures of RL exposure, organized into four axes (Self-sharpening, Collapse, Answer saturation, and Rollout-sharpening), and combines them through label-free multi-axis aggregation, avoiding reliance on any single signature. Across eleven unsupervised aggregation rules, combining the four axes consistently improves macro-average performance over individual signatures. Evaluated on the task of prompt membership inference across diverse model-dataset pairs, our strongest aggregation reaches a mean ROC-AUC of 0.764, compared to 0.673 for the strongest individual baseline.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
