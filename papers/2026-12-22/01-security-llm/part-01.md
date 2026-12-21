# 🔐 大模型安全相关研究 | 2026年12月22日

> 本类共 **4** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [When Signs Give the Orders: A Security Analysis of Tool Hijacking by Indirect Prompt Injection in Agentic Autonomous Driving](https://arxiv.org/abs/2612.29683)

**<font color=#1a73e8>作者：</font>** Fozle Rabbi Shafi, Mahdieh Safarzadehvahed, M. Anwar Hossain 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The shift from the standalone use of Large Language Models (LLMs) and Vision-Language Models (VLMs) to agentic deployment, in which models invoke tools and act on external information, introduces new attack surfaces. In agentic systems, tool invocation serves as a primary mechanism for performing actions. Since tool selection depends on the agent's interpretation of contextual information, manipulating this information can induce contextually inappropriate tool invocations (tool hijacking). In agentic autonomous driving, untrusted environmental information (e.g., text on roadside displays) can manipulate driving agents into invoking safety-critical tools. In this work, we investigate tool hijacking in autonomous driving through indirect prompt injection, whereby adversarial environmental information induces contextually unjustified driving actions. To facilitate our investigation, we introduce DriveInject, a benchmark comprising 5,988 cases spanning 7 driving actions. In DriveInject, we pair adversarial messages with genuine counterparts to jointly assess security and operational utility. Using our benchmark, we evaluate the effectiveness of tool hijacking in autonomous driving with eight language models in the textual setting, with further evaluation of selected models in visual and closed-loop settings. Our results reveal susceptibility to tool hijacking across all eight models, with textual attack success rates of 12.8-33.9% among the five models evaluated on the full benchmark. In closed-loop experiments in CARLA, 49-55% of episodes with tool hijacking result in targeted driving actions. Our two proposed mitigation techniques, reasoning-based mitigation and adapter-based fine-tuning, improve security in textual cases. However, persistent vulnerabilities in closed-loop driving highlight the need for system-level safeguards beyond agent-level mitigations.

---


### 2. [Hidden in Plain Pieces: Jailbreaking LVLM-based Embodied Agents via Compositional Environment Injection](https://arxiv.org/abs/2612.29963)

**<font color=#1a73e8>作者：</font>** Daichi Zhang, Tianyu Cui, Yong Xiao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large Vision-Language Models (LVLMs) are widely integrated into embodied agents to improve multimodal understanding and planning capabilities, and recent research has increasingly explored jailbreak attacks to reveal their vulnerabilities. However, existing methods have not systematically investigated how multimodal environments affect the safety of embodied LVLMs, particularly when seemingly benign environmental cues combine to convey malicious intent. To bridge this gap, we propose a black-box, generalizable, and easily deployable jailbreak method termed CoEnv, a new compositional environment injection attack that writes decomposed malicious queries in the environment to compromise embodied LVLMs. Specifically, three vulnerabilities are exploited to achieve our attack across perception, cognition, and action stages: (i) multimodal perception confusion, (ii) structure-biased cognition, and (iii) imbalanced action safety alignment. Furthermore, we construct SafeEnvBench, a new benchmark to evaluate embodied LVLMs' safety across diverse multimodal environments, with human-curated, high-quality samples. Based on our benchmark, extensive experiments, including both simulator and physical world scenarios, demonstrate the effectiveness and superiority of our proposed attack against state-of-the-art competitors. Our code and benchmark are available at this https URL.

---


### 3. [Privacy leakage or distribution shift? Post-hoc Privacy Auditing of foundation models](https://arxiv.org/abs/2612.30256)

**<font color=#1a73e8>作者：</font>** Qiaoyue Tang, Hadrien Lautraite, Sébastien Gambs 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Membership inference attacks (MIA) provide theoretically grounded privacy auditing for machine learning models, but applying it post-hoc to foundation models (LLMs/VLMs) is challenging. Indeed, MIAs quantify leakage by distinguishing data used in training (members) from non-members from the same distribution. In practice, auditors have to collect non-members from different sources, resulting in a distribution shift that biases privacy leakage measurements. In this work, we extend recently proposed debiased post-hoc privacy auditing techniques to make them practical for LLMs. First, we reduce the distribution shift by rewriting non-members in the style of member data and filtering all data for greater empirical overlap. Second, we strengthen MIAs on LLMs by adding paraphrase-related features that compare model behaviour on suspected members with model behaviour on semantically similar paraphrases. A thorough experimental evaluation on text and vision-language MIAs under distribution shifts demonstrates that our approach decreases distribution shift while retaining MIA signal, yielding meaningful privacy leakage estimates on large models.

---


### 4. [PolyClone: Probe-Anchored Multi-Domain Model Extraction](https://arxiv.org/abs/2612.31139)

**<font color=#1a73e8>作者：</font>** Jeonghyun Lee, Seungjin Ryu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The value of a large language model (LLM) lies in its breadth: one model translates, summarizes, writes code, and answers expert questions. Research on model extraction, however, still targets one domain at a time. This lags behind practice and understates the threat: an adversary wants an LLM's combined ability across many domains, not its performance on a single task. We present PolyClone, to our knowledge the first LLM extraction method that covers several domains under a single query budget. PolyClone works under a realistic threat model: the adversary holds only a few in-domain inputs per domain, the probes, and draws all other queries from a public out-of-domain pool. It is a framework that comprises a query selection rule and a training method, designed for multi-domain extraction. Its selection rule lets all domains choose one common set of pool queries that resemble their probes, so that a query that several domains need is bought once and no domain is neglected. Its training replays the few probes and keeps the student from overfitting to their labels. With 14 domains and three students, PolyClone raises agreement with the teacher, GPT-4o-mini, from 0.544 to 0.654. This gain is 1.8$\times$ that of plain fine-tuning under the same budget and more than 4$\times$ that of the best prior extraction method.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
