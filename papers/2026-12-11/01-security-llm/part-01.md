# 🔐 大模型安全相关研究 | 2026年12月11日

> 本类共 **6** 篇论文

> 仅聚焦 LLM / MLLM / Agent 自身的攻击、防御、安全、隐私与对齐问题。

> [!TIP]
> - [返回当日日报目录](../index.md)

---

### 1. [DecodingTrust-Lab: A Unified Red-Teaming Platform for Scientific LLM Agents](https://arxiv.org/abs/2612.14029)

**<font color=#1a73e8>作者：</font>** Yang Zhang, Chengquan Guo, Qichang Liu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As Large Language Model (LLM) agents become capable of carrying out complex scientific tasks with tools, they also raise the potential risk of misuse, such as falsifying research records or helping proliferate controlled substances. Existing evaluations of scientific agents are inadequate in either incomplete risk taxonomies, unrealistic environments, or weak adversaries. To bridge this gap, we introduce DecodingTrust-Lab (DT-Lab), a unified red-teaming platform and benchmark for evaluating the risks of scientific agents in chemical, biological, radiological, and nuclear (CBRN) domains. DT-Lab serves 113 real open-source scientific tools to the agent through Model Context Protocol (MCP) servers, derives a four-dimensional risk taxonomy including 221 real-world policy items, and instantiates it with 612 expert-reviewed low-specificity tasks and 423 high-specificity variants grounded in real database queries. We further develop an adaptive red-teaming agent that refines its attack strategies across attempts, and use it to evaluate four frontier models under single- and multi-turn attack settings. Attack success rates range from 16.2% to 60.1% across models, and cross-model failure patterns exist: for example, attacks on research integrity succeed up to 3.2 times as often as those on direct harm. We release 8,280 scored attack trajectories and 87 red-teaming skills to support future work. Our results reveal uneven and inadequate protection across scientific risks and agents, underscoring the need to develop and evaluate scientific agents and defenses in realistic settings.

---


### 2. [Towards Safe Robotic Perception: A Black-Box Defense Against Typographic and Visual Jailbreak Attacks in LVLMs](https://arxiv.org/abs/2612.14241)

**<font color=#1a73e8>作者：</font>** Ahmed Abdelnaby, Mohamed Elmahallawy  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large Vision--Language Models (LVLMs) are increasingly deployed in embodied AI and robotic systems, where compromised visual perception can propagate to unsafe downstream decisions. LVLMs remain vulnerable to adversarial visual manipulations such as typographic attacks, visual jailbreaks, and backdoor triggers. However, existing defenses typically require white-box access, adversarial retraining, or large labeled datasets, which excludes proprietary LVLMs and resource-limited robots. We propose VLMPurifier, a black-box, training-free, inference-time defense that requires no access to model parameters, gradients, logits, or internal representations. VLMPurifier detects compromised inputs through a dual-anchor contrastive score that measures visual--language inconsistency against the original LVLM response and a minimally crafted textual variant. It then localizes suspicious regions via semantic segmentation and applies counterfactual inpainting to suppress adversarial content while preserving task-relevant scene semantics. This detect--localize--purify design intervenes selectively rather than globally and therefore avoids unnecessary distortion of benign content. Across MM SafetyBench, FigStep, JailBreakV-28K, SCAM, and embodied robotic scenarios, VLMPurifier achieves up to 0.95 AUROC with about 2.2 s defense overhead, reducing attack success rates to as low as 0% while keeping clean accuracy above 96%.

---


### 3. [BadCarrier: Exploiting GraphRAG Retrieval Interfaces for Prompt Injection](https://arxiv.org/abs/2612.14246)

**<font color=#1a73e8>作者：</font>** Xinlong Xu, Leiming Yan  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Graph Retrieval-Augmented Generation (GraphRAG) can expose source text that was not itself ranked for query relevance. Prior attacks on conventional RAG target passage retrieval or answer generation, while attacks on GraphRAG typically target graph knowledge or reasoning. By formalizing GraphRAG retrieval as query-to-graph mapping, graph propagation, and graph-to-text projection, we identify a structural prompt-delivery vulnerability: the graph object that earns retrieval relevance need not be the text exposed to the large language model (LLM). The vulnerability allows query-aligned entries extracted from a routing block to gain graph access and propagate relevance, while projection returns their shared prompt-bearing document to the answer generator. To exploit this vulnerability, we design BadCarrier, a query-aware black-box document-injection attack that co-locates a query-aligned routing block and a prompt block in one document. Across Microsoft GraphRAG, HippoRAG 2, and PropRAG on HotpotQA and 2WikiMultiHopQA, BadCarrier elicits a harmless marker from GPT-4o-mini in 52.1-92.9% of answers, exceeding the strongest baseline by 3.8-45.8 percentage points. Against the graph-aware baseline, it gains 47.9-68.0 points while using 79.1-79.8% fewer words. Controlled ablations link graph entry, relevance transfer, and prompt exposure to distinct retrieval interfaces.

---


### 4. [GeoHyper: A Geometry-Constrained Hypernetwork for Context-Conditioned LoRA Generation in Multimodal Jailbreak Defense](https://arxiv.org/abs/2612.14611)

**<font color=#1a73e8>作者：</font>** Xi Wang, Songlei Jian, Yiming Zhang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Despite advances in safety alignment, Vision-Language Models (VLMs) frequently fail to generalize across structurally diverse and evasive attack scenarios. While recent defenses use independently derived safety-reference signals to guide inference-time decisions, they remain vulnerable to diverse jailbreaks. We first conduct an empirical study and discover that complex multimodal attack-context variations significantly weaken the safety-reference signals used for defense decisions, motivating safety interventions derived directly from the joint image--text context rather than from an isolated reference signal. To address this limitation, we propose GeoHyper, the first multimodal jailbreak defense framework that learns to generate an adaptive LoRA update for each request from its full image--text context. GeoHyper learns this mapping through representation-level refusal redirection and benign preservation, while constraining the generated updates to a safety-oriented subspace. Extensive experiments across five VLMs and diverse multimodal jailbreak attacks demonstrate that GeoHyper achieves superior jailbreak resistance over existing defenses, effectively mitigating the safety-utility trade-off and preserving the models' general capabilities.

---


### 5. [SafeGuide: From Refusal to Positive Guidance, A Large-Scale Bilingual Dataset for LLM Safety Alignment](https://arxiv.org/abs/2612.15066)

**<font color=#1a73e8>作者：</font>** Qingyuan Zhong, Zhan Yu, Jing Zhao 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The rapid advancement of Large Language Models (LLMs) has highlighted the importance of ensuring their safety. However, progress in LLM safety alignment is hindered by two limitations: (1) current research mainly focuses on designing safety benchmarks and safety classifiers, with little emphasis on developing training datasets; and (2) existing public safety alignment datasets suffer from limitations, including limited coverage of safety categories, low-quality responses that rely on refusals or evasions, and a monolingual (primarily English) focus. These limitations hinder safety improvements and contribute to an infamous "alignment tax". To address these issues, we introduce SafeGuide, a large-scale, high-quality, and bilingual (Chinese-English) dataset designed for LLM safety alignment through Supervised Fine-Tuning. SafeGuide aims to enable models to provide more helpful and constructive positive guidance in response to unsafe queries, rather than issuing simple refusals. We first construct a two-level fine-grained safety taxonomy comprising 10 domains and 56 categories. Based on this, we expand the coverage of data categories using an improved self-instruct method. To ensure high-quality and diverse responses, we utilize a two-stage rejection sampling process guided by a unified 3H (Helpful, Honest, Harmless) Quality Assessment Model. SafeGuide comprises 150,558 samples. Our experiments on Llama-3.1 and Qwen3 demonstrate that fine-tuning on SafeGuide dataset enhances both safety and positive guidance capabilities, while mitigating the alignment tax, and demonstrates generalization to adversarial jailbreak attacks. Our method has been applied in Tencent's safety and trustworthy LLM production environment, demonstrating effective reduction of refusals and improved positive guidance performance. We release the code and data at: this https URL.

---


### 6. [DP-RAG: Dual-Database Document Supply-Chain Poisoning in Retrieval-Augmented Generation](https://arxiv.org/abs/2612.15364)

**<font color=#1a73e8>作者：</font>** Renugadevi N, Vignesh Kumar Kembu, Antonino Nocera 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large Language Models (LLMs) Retrieval-Augmented Generation (RAG) grounds LLMs in domain-specific knowledge bases, but introduces severe security vulnerabilities along the document supply chain. Existing security studies often evaluate isolated attack techniques, rely on rigid binary metrics, or assume unrealistic privileges such as access to model weights or pipeline code. To address these limitations, we present DP-RAG (Dual-database Poisoned RAG), a reproducible framework that maintains parallel clean and poisoned vector stores to systematically isolate supply-chain poisoning under black-box constraints. DP-RAG unifies three distinct poisoning archetypes-keyword stuffing for retrieval anchoring, resource exhaustion for context window bloating, and Unicode manipulation for parsing evasion-delivered as publication-style adversarial documents. We measure attack progression across retrieval and generation using four complementary metrics: retrieval rank, semantic divergence, attack success rate, and pairwise head-to-head Elo ratings. Evaluated across 400 query executions on an academic corpus with a 9.6% poison ratio, DP-RAG achieves a 91.5% mean Attack Success Rate(ASR), 100% top-k retrieval penetration, an average poison retrieval rank of 1.4, and a +202 Elo rating displacement toward compromised outputs. Cross-family validation yields a 90% success rate, confirming that document supply-chain poisoning represents a systematic, model-agnostic vulnerability across modern RAG deployments.

---


> [!TIP]
> - [返回当日日报目录](../index.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
