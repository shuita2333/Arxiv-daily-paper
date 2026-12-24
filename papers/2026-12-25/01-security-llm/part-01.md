# 🔐 大模型安全相关研究 | 2026年12月25日

> 本类共 **2** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [Safety and KV Compression Do Not Couple: Harmfulness-Refusal-Guided Token Deletion against Jailbreaks](https://arxiv.org/abs/2612.37759)

**<font color=#1a73e8>作者：</font>** Xue Piao, Xuying Li, Huizhen Shu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> KV-cache compression has recently been repurposed as a training-free, input-level jailbreak defense, on the assumption that attention-importance rankings (RobustKV) and key-space geometry (AnchorKV) can contribute to a safety decision. We show that safety and KV compression do not couple on the models we test. We find that (i) attention-based token importance is uncorrelated with harmfulness and with refusal, so eviction ordered by it cannot localize the harmful request, and (ii) no direction we find in the key projection causally mediates refusal, since keys route attention but do not determine the content that is refused. We identify a Harmfulness-then-Refusal Trajectory, in which the harmfulness signal peaks at the request and the refusal signal immediately after it; the model identifies the request as harmful before it constructs a refusal. We therefore propose HaRD (Harmfulness-Refusal-guided token Deletion), a defense against three major families of jailbreak attack, semantic manipulation, automated adversarial search and context accumulation, which deletes tokens before prefill and leaves the model and its inference unchanged. HaRD reads harmfulness and refusal directions to detect the jailbreak and locate the harmful query, then deletes the jailbreak prompt around it, exposing the query and leaving the model's own alignment to refuse. We evaluate HaRD on three models across seven jailbreak attacks. On Llama-3.1-8B-Instruct, relative to the undefended model, our method cuts the aggregate harm rate from 69% to 10% and raises explicit refusal from 30% to 86%. HaRD achieves this at minimal utility cost, without increased over-refusal or latency, and substantially reduces both memory and KV cache size on attack prompts. Our code is available at this https URL.

---


### 2. [Pruning Awakens the Jailbreak: Training-Free Pruning-Activated Backdoors in Safety-Aligned Language Models](https://arxiv.org/abs/2612.38785)

**<font color=#1a73e8>作者：</font>** Ziyad Fahoum, Ameen Ali, Lior Wolf 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We introduce PAJ (Pruning Awakens the Jailbreak), a training-free, pruning-activated jailbreak: a supply-chain attack that embeds a dormant vulnerability into an open-weight large language model (LLM) via only closed-form weight edits, without fine-tuning. The released model keeps the attack success rate (ASR) low on standard safety benchmarks, close to the unmodified model, but applying standard pruning automatically activates the hidden exploit, causing the model to comply with harmful requests. The attack exploits the linear geometry of refusal by placing an injection on pruning-resistant weights and a cancelling repair on pruning-sensitive weights, both computed in closed form from cached activations. Across four models and three pruning algorithms, ASR increases sharply after pruning while performance on MMLU, HellaSwag, and ARC remains close to the unmodified baseline. Crucially, embedding vulnerabilities with PAJ is cheap and possible even without a GPU.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
