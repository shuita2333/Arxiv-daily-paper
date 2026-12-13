# 🔐 大模型安全相关研究 | 2026年12月14日

> 本类共 **4** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [Sink-Scoped Control and Recovery for LLM Agents under Indirect Prompt Injection](https://arxiv.org/abs/2612.15592)

**<font color=#1a73e8>作者：</font>** Geonwoo Kim, Taehyeon Yun, Dongho Kim 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Indirect prompt injection can redirect tool-using LLM agents toward unintended execution targets. Blocking unsafe actions may prevent misuse but also disrupt legitimate tasks, while trusted targets need not be task-correct. We present sink-scoped provenance-aware minting, a runtime that checks authority-bearing tool arguments and recovers rejected values through trusted-reference resolution or candidate-based state matching, without an external judge LLM. We evaluate the approach using ScopeBench, a controlled benchmark with simulated tools that separates fixed-action replay (SinkPoison) from live recovery under varying trusted-source conditions (RecoveryBoundary). Across five planners in SinkPoison, minting with recovery achieves 100.0% clean and attacked utility with 0.0% unsafe execution under supplied trusted mappings, whereas blocking-only policies eliminate task completion. In the three-planner live comparison, resolver access enables complete attacked utility, while state matching can select wrong but trusted targets despite zero malicious-target execution. In the evaluated no-source condition, execution is withheld at a clean-utility cost. These findings highlight the need to evaluate recovery through both task completion and target correctness.

---


### 2. [Towards Membership Inference on the Pretraining Data of Diffusion Language Models](https://arxiv.org/abs/2612.16080)

**<font color=#1a73e8>作者：</font>** Yuanhong Huang, Huili Wang, Yufeng Ma 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Diffusion language models (DLMs) generate text through iterative masked-token denoising and have emerged as a promising alternative to autoregressive language models (ARLMs). Like ARLMs, DLMs may memorize sensitive or copyrighted training data, creating an urgent need for practical auditing methods. However, to the best of our knowledge, no prior work has investigated pretraining membership inference for DLMs. To address this gap, we present DL-MIA, the first systematic framework for pretraining membership inference in DLMs. Our key insight is that DLM pretraining jointly shapes token preferences across sequence positions and denoising steps, yielding discriminative spatiotemporal membership signals. DL-MIA first selects salient tokens that capture distinctive, memorization-relevant content and then models the temporal evolution of their preferences relative to syntactically compatible alternatives. Moreover, we instantiate DL-MIA under both gray- and black-box settings by extracting observable positional and temporal signals for practical membership inference. Experiments across three DLMs and two datasets show that DL-MIA consistently achieves the highest AUC and reveals memorization behaviors unique to DLMs. Code, data and appendix are available at this https URL

---


### 3. [SnapClaw: Enforcing Stepwise Least Privilege via Permission-Flow Control for Tool-Using LLM Agents](https://arxiv.org/abs/2612.16134)

**<font color=#1a73e8>作者：</font>** Yifei Wang, Kaiyao Hou, Junqin Huang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Tool-using large language model (LLM) agents can manipulate local files, system processes, and external web services to automate complex real-world workflows. However, existing agent platforms adopt persistent full-task permission models. Such overbroad, long-lived privileges substantially expand the attack surface, enabling indirect prompt injection adversaries to chain cross-step privileges and cause sensitive data leakage or unauthorized system manipulation. To mitigate this critical security vulnerability, we present SnapClaw, a security framework that enforces stepwise least privilege via a novel permission-flow control paradigm. SnapClaw decouples untrusted agent reasoning from privilege governance through sandbox isolation and an external trusted controller. It transforms agent-generated multi-step workflows into fine-grained, step-bounded resource permission flows with a dedicated reviewer LLM. All permission specifications are statically validated and compiled into an immutable runtime plan to prevent runtime policy tampering. During execution, the controller activates only step-specific privileges and fully revokes all permissions before workflow transitions, preventing cross-step privilege accumulation and blocking out-of-step compound exploits. We implement SnapClaw and evaluate it on 140 adversarial and 120 benign tasks. Experimental results demonstrate that SnapClaw boosts the defense success rate from OpenClaw's 43.6% to 96.4%, while achieving 97.5% benign-task success with $1.41\times$ P95 latency and $0.88\times$ token use relative to OpenClaw.

---


### 4. [BadRoute: Content-Agnostic Backdoor Attacks on Vision-Language Retrieval-Augmented Generation](https://arxiv.org/abs/2612.16247)

**<font color=#1a73e8>作者：</font>** Abdullah Arafat Miah, Navid Khoshavi, Yu Bi  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Vision-language retrieval-augmented generation (VL-RAG) pipelines are widely adopted to improve the performance of vision-language models (VLMs) on knowledge-intensive tasks. However, the addition of an external vision-language knowledge base introduces a new attack surface. To examine the security vulnerabilities of VL-RAG systems, we propose BadRoute, the first backdoor attack on VL-RAG. BadRoute optimizes a pair of imperceptible visual triggers, stamped on the query image and on the document image, that pull the two embeddings close together irrespective of image content, so that a triggered query retrieves the attacker's poisoned documents while a clean query retrieves only clean ones. We develop this trigger optimization in both training-based and training-free settings. We further propose a poisoned document construction method that induces the backdoor behavior in the victim VLM, and extend BadRoute to a multi-target setting in which multiple trigger pairs are optimized, allowing the adversary to steer the VLM toward several distinct attacker-defined answers for the same query simply by changing the query trigger. Across multiple VQA benchmarks, retrievers and VLMs, BadRoute attains up to 100\% poisoned-document retrieval and 80.1\% end-to-end attack success while leaving clean accuracy largely unaffected, and remains effective under multiple defenses. The code is publicly available at this https URL.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
