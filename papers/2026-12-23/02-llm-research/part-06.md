# 🧠 大模型相关研究 | 2026年12月23日

> 本类共 **578** 篇论文：已确认 **530** 篇，待复核 **48** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**251-300**（第 6/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

---

### 251. [SSP: Self-Speculative Prefill](https://arxiv.org/abs/2612.33266)

**<font color=#1a73e8>作者：</font>** Jing Zhang, Zuqi Zhang, Yifeng Yuan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Long-context inference with short outputs, common in document question answering, retrieval, and code completion, is often dominated by prefill. Existing key-value (KV) construction methods accelerate prefill by avoiding exact computation, but often make open-loop decisions without assessing whether the constructed cache entries are acceptable, creating a difficult quality-speed trade-off. This motivates identifying which draft KV entries can be safely used, rather than requiring every draft to be exact. Therefore, we introduce Self-Speculative Prefill (SSP), a framework for verification-guided cache construction with four components: construction, verification, routing, and fallback. We analyze the theoretical boundaries of KV cache construction and verification. Our realization, ACSSP, constructs KV entries using low-rank residual KV maps with original model weights frozen, verifies drafts with a training-free attention-weighted verification score, uses token-level routing to select aggressive acceptance or continuation to a conservative anchor, and reuses verification-boundary states during continuation. Compared with POP, ACSSP improves average quality on LongBench and RepoBench by up to 7.47 points, delivers up to $1.25\times$ and $1.34\times$ TTFT speedups on RULER at 32K and 128K, respectively, and reduces mean prefill matmul FLOPs by up to 20.19% across seven downstream tasks on Llama-3.1-8B-Instruct. Code is available at this https URL

---


### 252. [QMemBench: Benchmarking Query-Conditioned Agent Memory for Personalized E-Commerce](https://arxiv.org/abs/2612.33267)

**<font color=#1a73e8>作者：</font>** Jiaxuan Shen, Yupei Yang, Xuefeng Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Agent memory is essential for personalized e-commerce agents to reuse user preferences and constraints across interactions. However, existing benchmarks primarily evaluate downstream responses or task outcomes, making it difficult to isolate the quality of the memory itself. We introduce QMemBench, a benchmark for directly evaluating query-conditioned agent memory in personalized e-commerce. Built from de-identified real-world order histories and queries from a large-scale instant-retail platform, the benchmark evaluates whether a memory system serves information that is both historically supported and relevant to the current query. Each instance is paired with a query-specific target memory, enabling multi-level evaluation at the parameter, semantic, slot, and preference-dimension levels. Experiments across five agent memory systems and reference baselines reveal substantial differences across systems, evaluation levels, and preference dimensions. We further validate the benchmark in a real-world production setting using an independently developed production-side memory evaluation protocol. Together, these results establish QMemBench as a direct and practically grounded evaluation framework for agent memory in personalized e-commerce.

---


### 253. [Edited, Rejected, Remembered: Conversation and Photo Editing with Generative AI in Everyday Remembering](https://arxiv.org/abs/2612.33277)

**<font color=#1a73e8>作者：</font>** Yufeng Wu, Qing Li, Elise van den Hoven 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Personal photographs are not only records of past experiences but objects people repeatedly revisit, discuss, and reinterpret. As AI assistants bring conversation and generative editing together around these photographs, we ask how the two become connected in everyday remembering and what remains after the interaction ends. We developed Memologue, a phone-based application combining real-time voice conversation and participant-authorised photo editing, and deployed it with 12 adults for seven days, followed by reflection interviews two weeks later. Conversation and editing were selectively connected: discussion sometimes informed visual changes, and generated versions could prompt further reflection. Yet version preference, later association, and source attribution did not always align. Even rejected edits could remain part of what the original photograph later brought back, while generated details could remain prominent despite being recognised as AI-produced. We derive implications for supporting reversible exploration and evaluating conversational GenAI photo editing for remembering beyond image retention.

---


### 254. [Defending LLM Agents That Write to Industrial Controllers](https://arxiv.org/abs/2612.33286)

**<font color=#1a73e8>作者：</font>** Veysel Alevcan, Nuno Mateus-Coelho, Luis Miguel Campos  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A layered defence that places deterministic process-limit checks and tracking of input origin before a language-model supervisor stopped most of the injected harmful actions that the supervisor alone let through, for an agent that writes to a simulated industrial plant. On a tank-and-heater plant with 137 attack cases, a 4-billion-parameter agent carried out the injected action in 74.5% of cases without defence, 29.9% with the supervisor alone and 10.9% with the layered defence. The layered result held under stress. An attacker that optimised its text against a proxy supervisor raised the misses of the supervisor alone on that proxy from 34.6% to 56.8%, while the layered defence stayed at or below 9.9%, and replacing the supervisor with a model of another family did not change it significantly. Because the supervisor and its instructions were identical in both configurations, the gain comes from the plant-side checks. Per-action checks failed against attacks spread over several writes that are each within limits: the layered defence missed 27 of 36 such attacks. A check that simulates the whole episode on a plant model missed none and blocked no benign task, an upper bound that assumes a correct model structure. Results cover one agent size, a simulated plant and scripted operators.

---


### 255. [Generative Co-Evolution: Rethinking Weakly-Supervised Video Highlight Detection in the MLLM Era](https://arxiv.org/abs/2612.33287)

**<font color=#1a73e8>作者：</font>** Shichao Li, Xinyu Li, Jinghang Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Weakly-supervised video highlight detection (WSVHD) aims to localize highlight moments using only video-level labels. While Multimodal Large Language Models (MLLMs) possess strong reasoning capabilities, adapting them to WSVHD remains underexplored and is severely bottlenecked by sparse supervision and complex topic semantics. Conventional supervised fine-tuning (SFT) struggles under this signal scarcity, whereas semi-supervised approaches are constrained by static unlabeled datasets and laborious manual curation that stall rapid model iteration. To address this problem, we introduce a novel generative-adversarial post-training framework that drives MLLM performance improvement for WSVHD without human-curated unlabeled data. Rather than relying on isolated multiple instance learning, we introduce a generative model that co-evolves with the MLLM using an efficient video synthesis tool. Through parameter updates guided by Group Relative Policy Optimization (GRPO), the generative model moves beyond a static data generator and synthesizes realistic, topic-relevant training video clips to increase the MLLM's discriminative capability for WSVHD. Extensive experiments demonstrate that our co-evolutionary paradigm consistently outperforms standard supervised fine-tuning and classical semi-supervised learning, establishing new state-of-the-art performance for WSVHD across three public benchmarks. Code will be made publicly available.

---


### 256. [Fusing Audio-Text Models with Large Language Models for Multimodal Depression Screening](https://arxiv.org/abs/2612.33290)

**<font color=#1a73e8>作者：</font>** Yuan Zhou, Changsong Liu, Jinhan Zou 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Adolescent depression is a major public-health concern, yet timely screening remains difficult to provide at scale. In China, school-based studies have reported substantial rates of depressive symptoms, making accessible assessment particularly important. Speech-based screening offers an opportunity to examine both what adolescents say and how they say it. We investigate whether combining Mental-Perceiver with Qwen improves adolescent depression screening. Using the depression subset of MMPsy, we evaluate Mental-Perceiver ensembles at the participant level, compare their predictions with few-shot and fine-tuned versions of Qwen, and combine the two using a small score-level classifier. On 425 held-out participants, the audio-text Mental-Perceiver model obtains average precision (AP) of .57, a fine-tuned LLM obtains .63, and their fusion reaches .69. Paired tests previously reported for this configuration found AP improvements over both components. Fixed-recall analysis further shows that acoustic evidence is most useful at particular operating points. These results support combining complementary predictions for questionnaire-based screening, rather than treating either model as a clinical diagnostic system.

---


### 257. [Personalization in the Age of Large Models](https://arxiv.org/abs/2612.33295)

**<font color=#1a73e8>作者：</font>** Omid Rafieian, Yuyan Wang, Asim Ansari 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models and other foundation models are fundamentally changing personalization. Consumers can express their preferences and needs in natural language, planners can generate personalized content rather than select from predefined alternatives, and AI agents can act on behalf of consumers and planners. In this paper, we develop a dynamic formulation of personalization that nests the classic problem of personalization and formally incorporates the personal AI agents as intermediaries between the planner and the individual. Building on this formulation, we examine how the key ingredients of personalization have evolved, what opportunities and challenges these developments create, and which fundamental aspects of the problem remain unchanged. Finally, we discuss the implications for firms, consumers, and policymakers and identify promising directions for future research.

---


### 258. [Ambiguity as Interface: Deferring Commitment in Generative Authoring](https://arxiv.org/abs/2612.33296)

**<font color=#1a73e8>作者：</font>** Kyung Hoon Hyun, Haeyoung Kim, Seung Won Lee 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Creators discover what they want as they create. Generative AI can expand this exploration but also fills in details creators would rather leave open. How can interfaces let creators indicate what is provisional, what remains open, and what they are ready to commit to? We treat ambiguity as a feature of interaction that creators can express and adjust. Bringing together creative practitioners and researchers in design, HCI, machine learning, cognition, and creativity, we connect four questions: how to capture tentative interests and deferred decisions, how to represent and model them, how creators manage commitment and revise system interpretations, and how to evaluate support as intentions evolve. In two in-person sessions, participants across creative domains identify where current tools encourage premature commitment, then prototype interactions that let creators keep decisions open, tentative, and revisable. We aim to develop a design space and shared research agenda for ambiguity-aware generative authoring.

---


### 259. [QADA: Quality-Aware Data Augmentation for Verilog Code Generation](https://arxiv.org/abs/2612.33301)

**<font color=#1a73e8>作者：</font>** Kexin Chen, Yi Liu, Dongsheng Zuo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models have shown promising capabilities in Verilog code generation, but their performance remains limited by training-data quality. Functionally equivalent RTL implementations are not equally valuable as training examples: different RTL structures can produce substantially different hardware after synthesis. Existing Verilog corpora and augmentation methods largely overlook this distinction, focusing on functional correctness and corpus scale without considering implementation quality. We present QADA, a quality-aware data augmentation framework that uses post-synthesis quality as an explicit signal for RTL training-data construction. QADA generates structurally diverse implementations through rule-guided e-graph rewriting, validates them against their original designs, and retains variants with favorable synthesis outcomes. On RTLLM v2.0, QADA improves Functional Pass@10 from 25.93% with the size-matched duplication control to 42.26%, surpassing the strongest prior-work-inspired augmentation baseline at 35.50%. On the six jointly synthesis-evaluable tasks, the QADA-trained model produces the most valid candidates on every task and achieves the lowest average ADP on five of them. These results show that synthesis feedback provides a useful data-construction signal beyond functional correctness and corpus scale alone.

---


### 260. [SAFER-IE at CCL2026-MGBIE: Schema-Constrained Candidate Arbitration and Entity-Closed Relation Fusion](https://arxiv.org/abs/2612.33312)

**<font color=#1a73e8>作者：</font>** Chenhao Hu, Shi Ho Yin, Jie Wei 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Training-free domain information extraction exhibits a structural precision-recall dilemma: diversified prompting improves candidate coverage but amplifies span drift, type conflicts, and unsupported relations. We present SAFER-IE (Schema-Aware Fusion and Evidence-grounded Revision for Information Extraction), our system for the CCL2026-MGBIE no-finetuning track. SAFER-IE constructs retrieval-conditioned proposal views, separates a precision backbone from a recall-oriented union, and restricts an LLM arbiter to keep, drop, or schema-valid local fix actions. After a full-graph audit, the entity set is frozen and relations are monotonically pruned. Final fusion treats the pruned graph as a precision core and recovers an edge from the full-audit and strict-consensus graphs only when global agreement, schema checks, independent arbitration, and endpoint closure all hold. On the official test set, SAFER-IE obtains 0.4967 overall, including 0.7358 NER and 0.3373 RE, improving the organizer baseline by 4.87 absolute points.

---


### 261. [Learning Soft Constraints from Reversed and Recoverable Preference Pairs](https://arxiv.org/abs/2612.33326)

**<font color=#1a73e8>作者：</font>** Yuetian Mao, Chunyang Chen  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Soft constraints shape how a response should be written, asking for a writing style, a situation to respect, or a scope of content. Unlike hard constraints, they cannot be verified by code, so existing pipelines build preference data for them by asking an LLM judge which response is better. Whether a response follows a soft constraint is a subjective call, so the judge's verdict carries its own biases, and a soft constraint does not always change the response enough to give the judge anything to compare. We present REVERB, whose principle is to plant, between the two responses of a pair, a difference that is easy to tell apart and to learn from. Reversing one soft constraint into its contrary gives two mirrored prompts, and each response is labeled as preferred under the prompt that produced it. Whether the two responses really separate along the reversed constraint is then verified: an LLM sees only the two responses and must recover the reversed constraint, a test with a known answer, and pairs that fail it are discarded. A single open-weight model runs the whole pipeline and produces 7,949 verified pairs. Direct preference optimization (DPO) on this data improves constraint following on two benchmarks by up to 18.4 points on two student models, outperforming every compared baseline, beating the judge-labeled pipeline by up to 12.3 points with fewer pairs, and preserving general abilities across five benchmarks.

---


### 262. [Invisible Script: Language Identification Systems Do Not Recognise Hausa Written in Ajami](https://arxiv.org/abs/2612.33349)

**<font color=#1a73e8>作者：</font>** Abdulhamid Abubakar, Abubakar Auwal Khalid, Faisal Muhammad Adam 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Hausa is written in Latin script (Boko) and in an Arabic-derived script (Ajami). Language identification (LID), the first filter of web-corpus construction, models Boko; what it does with Ajami has not, to our knowledge, been measured. We audit the labels of eleven LID tools, test them, six open-weight LLMs and four vision-language models on verse-aligned Boko/Ajami Bible text and handwritten manuscripts, and retrain OpenLID with a Hausa Ajami class. No tool release we evaluate has a label for Hausa in Arabic script, so none identifies it: script-aware tools confidently call it Kanuri in Arabic script, a label OpenLID ties to the vowel marks but withholds from fully vowelled Arabic. The LLMs and vision-language models name Hausa for at most 4.1% of Ajami verses and 10% of page images, against 95.8-100% for Latin script. The added class recovers 96% of 2,458 manuscript lines containing a Hausa-only letter (81% of lines without one), with at most 1.6% false positives on the languages we test. Recall depends on encoding: rewriting three letters of the Bible training text raises manuscript recall from 55% to 97%. A GlotLID label released during this work finds every Bible verse but half of the manuscript lines. Few-shot prompting labels up to 47% of Fulfulde Ajami lines as Hausa. Hausa Ajami needs a label trained across encoding conventions and tested on sibling Ajami languages. Code and prediction logs will be released upon acceptance.

---


### 263. [Pipelining the Loop Lattice: Exact Block-Speculative Decoding for Looped Language Models](https://arxiv.org/abs/2612.33353)

**<font color=#1a73e8>作者：</font>** Runguo Li, Zixiang Ni  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Looped language models apply the same layers repeatedly to each token. Block drafters accelerate generation, but drafting pauses while deeper loops verify a window of tokens. On Ouro-1.4B, simply overlapping these stages reduces throughput by 14% relative to a four-block schedule. A single mistake can invalidate work on several later blocks. We present LoopLattice, a decoder that pipelines existing block drafters without retraining. The drafter reads the deepest available key and value at each prefix position. Intermediate stages correct tentative tokens, and a confidence gate decides when the first stage should override the draft. Only the final stage commits tokens in order, preserving greedy autoregressive decoding in exact arithmetic. Across seven tasks on an H100, LoopLattice improves single-request throughput over the fastest LoopMax rule per task by 16% on Ouro-1.4B and 26% on Ouro-2.6B in the same engine. Under load, a controller chooses between pipelined and round-based decoding by estimating how many tokens each schedule commits per pass and how long each pass takes.

---


### 264. [DomainXiom: Auditable LLM Benchmarks for Closed Domains via Grounded Generation and Expert Interaction](https://arxiv.org/abs/2612.33357)

**<font color=#1a73e8>作者：</font>** Donghyun Yoon, Juneyoung Ro, Jisoo Yun 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Organizations that deploy large language models (LLMs) on their own documents need benchmarks built from those documents. Pub- lic benchmarks do not cover them, domain experts are scarce, and the resulting dataset must withstand audit. The standard recipe generates question-answer (QA) pairs from retrieved passages and filters them with an LLM judge. In this setting it cannot abstain when the retrieved evidence is insufficient, discards borderline items without human review, reduces expert review to a binary verdict, and verifies items in isolation. We present DomainXiom, a construction pipeline that answers each limitation with one ele- ment: a sufficiency check before generation; nine automatic checks that route each candidate to acceptance, rejection, or expert review; an expert interface that measures every edit and requires a sub- stantive one on free-form answers; and a dataset-level check. The pipeline records check results and expert actions so that the deliv- ered benchmark can be audited. Deployed on a 59-million-character Korean defense corpus, it delivered 2,100 items (1,378 generated, 722 paraphrases), filled all 45 category quotas, and had every item reviewed by a domain expert at about one expert-minute per item. We found no evidence that retrieval-side metrics predict item yield. Automatic checks and experts rarely flagged the same items. And the dataset-level check found defects that no item-level check can observe and that had survived full expert review, among them a skewed answer key: repairing it moved the accuracy of both evalu- ated models by nearly twice the gap between them, while the gap itself did not move.

---


### 265. [Trust-Region On-Policy Sparse Optimization for Pruning Reasoning Language Models](https://arxiv.org/abs/2612.33368)

**<font color=#1a73e8>作者：</font>** Doyoon Kim, Donghyun Oh, Minjae Oh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reasoning language models incur high inference costs because they generate long chains of thought before producing an answer, making model compression techniques such as pruning increasingly important. However, current pruning approaches typically cause severe performance degradation at high sparsity, leaving effective reasoning model pruning an open problem. In this work, we identify a key challenge in pruning reasoning models: pruning alters the prefixes - the prompts and partially generated sequences - encountered during generation, causing the fixed, off-policy calibration data to become increasingly mismatched with the evolving sparse model. To tackle this challenge, we introduce SCOUT, a novel sparse optimization framework that alleviates the distributional mismatch by leveraging on-policy data from the evolving sparse model, effectively curbing reasoning performance drop. At its core, SCOUT dynamically refines the sparsity mask through iterative pruning and reviving, while constraining each mask update within a KL divergence-based trust region to bound policy drift. We further establish a stationarity bound for an idealized form of this alternating procedure, where the trust-region budget and rollout staleness govern the resulting convergence neighborhood. Empirically, we show that SCOUT substantially outperforms existing pruning methods at high sparsity across Qwen3 models of varying scales. Code is available at this https URL.

---


### 266. [FrontierAnimation: Benchmarking the Limits of Coding Agents on Complex 2D and 3D Animation Tasks](https://arxiv.org/abs/2612.33372)

**<font color=#1a73e8>作者：</font>** Qihang Peng, Jiawen Qian, Chunjiang Ge 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Coding agents create editable animations via iterative code-render-inspect loops, yet sustaining coherent structural, causal, and cross-modal relations over time remains challenging. We introduce FrontierAnimation, the first comprehensive animation generation benchmark tailored to models' empirical weaknesses, unifying 115 event- and fact-grounded 2D and 3D tasks across fourteen domains, four rendering stacks, three specification-first instruction levels, and multimodal inputs. Cross-model filtering yields 1,437 binary criteria partitioning nine diagnostic categories across structural kinematics, causal interaction, and scene presentation. Our evaluation pairs prerequisite-gated rubric judging with anchored visual quality grading, grounding decisions in visual and audio evidence and inspection of code and project state. Across 1,265 deliverables from eleven frontier agents, Claude Opus 5.5 leads with an overall score of 70.1 out of 100, yet passes only 47.3% of the Physical Dynamics criteria, where even the strongest model reaches just 50.2%. Substantial gaps persist across all nine diagnostic categories, showing that these targeted weaknesses pose formidable challenges to code-driven video generation. Human evaluation confirms reliable model comparison, with rubric and overall scores exactly reproducing the human model ranking.

---


### 267. [W3B: Recreating Legacy Enterprise Software to Benchmark Web Agents](https://arxiv.org/abs/2612.33378)

**<font color=#1a73e8>作者：</font>** Borjan Sazdov, Stefan Krsteski  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Many organizations continue to rely on legacy enterprise software, and it is unclear how well current web agents can navigate these systems. Their limited availability in public data is a major complication. While it is possible to recreate legacy applications using human experts, this approach is costly and difficult to scale. We introduce the World Wide Web Benchmark (W3B) to study AI performance in legacy software. It consists of 165 programmatically verifiable tasks across six synthetic environments simulating old enterprise applications. Moreover, combining evolutionary methods for environment generation with prior techniques such as reverse task synthesis reduces the needed human effort. We evaluate ten large language models (LLMs) totaling 1,650 task attempts. Our findings reveal a large 34.6 percentage-point gap in average task success rates between proprietary and open-weight models (78.5% vs. 43.9%). In general, SAP R/3 is the hardest of the six, mainly attributed to its spread of information. In light of this, we find evidence that increasing the number of unique views in a task can double the failure rates and thereby increase difficulty. This is an important finding that may help environment and benchmark designers to calibrate difficulty at generation time. In essence, W3B offers empirical insights and a scalable methodology for agent training and evaluation, with potential applications beyond the web domain.

---


### 268. [Eliciting Visual Reasoning in Vision-Language Agents for Building Damage Assessment](https://arxiv.org/abs/2612.33401)

**<font color=#1a73e8>作者：</font>** Tan Shu, Yuanxin Ye, Yao Zheng  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Building damage assessment is critical to disaster response. Agents driven by vision-language models (VLMs) can autonomously orchestrate perception, reasoning, and tool use, offering greater flexibility than single-purpose algorithms. However, general-purpose visual agents and remote-sensing agents still suffer from generalization bottlenecks when applied to high-resolution disaster imagery: they often lack damage-specific knowledge and struggle to distinguish genuine damage from spurious changes caused by seasonal variation, illumination, and image misregistration. We propose EliA, a vision-language agent that elicits visual reasoning for building damage assessment. EliA integrates three complementary mechanisms. First, a Building-Damage Visual-Language Knowledge Base (BDVL-KB) aligns damage-specific domain knowledge with representative visual exemplars of damaged buildings, overcoming the limitations of text-only knowledge bases. Second, progressive dynamic visual capture and four-stage evidence reasoning mitigate the loss of fine-grained semantic information during VLM encoding of high-resolution imagery. Third, a VLM counterfactual verification mechanism uses frozen DINOv3 representations to compute prototype support distributions and cross-check VLM confidence, eliciting the model's reasoning ability. Without training or fine-tuning either the VLM or its visual tools, EliA achieves building localization F1 scores of 0.751 and 0.853 and overall F1 scores of 0.559 and 0.614 on xBD and RescueNet datasets, respectively, outperforming existing agent baselines. EliA provides an evidence-driven, interpretable, and extensible agentic framework for building damage assessment from high-resolution remote-sensing imagery.

---


### 269. [Overjet-1: A Multi-modal Generalist Vision-Language Model for Grounded Dental Image Understanding](https://arxiv.org/abs/2612.33403)

**<font color=#1a73e8>作者：</font>** Chenjun Li, Sri Kalyan Yarlagadda, Xinyu Yuan 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A complete dental examination is an inherently multi-modal, multi-view diagnostic task. With the advent of vision-language models (VLMs), significant progress has been made in dental image analysis. However, current VLMs and task-specific models process single images in isolation, missing cross-modal context. We present Overjet-1, a generalist dental VLM built on Gemma 4 26B-A4B that natively processes multi-image, multi-modal inputs. Overjet-1 is post-trained on 1,631,594 supervised records spanning 122 dental tasks. These records are organized through the Dental Graph, a case-level representation that unifies tooth segmentations, finding regions, clinical measurements, and 3D geometry across all available multi-modal sources. The graph supplies the spatial coordinates for each training target, links observations of the same tooth across views, and constructs chain-of-thought (CoT) reasoning paths through graph traversal. We introduce Dental Consistency Reinforcement Learning (DC-RL), a novel framework extending Group Relative Policy Optimization (GRPO). DC-RL computes verifiable, deterministic reward signals directly from grounded facts in the Dental Graph, simultaneously optimizing diagnostic correctness and spatial localization without relying on extensive manual annotation or CoT distillation. Evaluated on MMOral-OPG-Bench, Overjet-1 achieves a new state of the art of 71.5%, compared to the best baseline of 61.3%. We also introduce Overjet Dental Bench, a more comprehensive benchmark covering 9 task families across single-image, multi-image, and multi-modal setups. Overjet-1 achieves a composite score of 73.5% on Overjet Dental Bench, outperforming top proprietary and open-source baselines (37.2%) significantly on real-world tasks. To our knowledge, Overjet-1 is the first model natively trained and evaluated on both multi-image and multi-modal dental tasks with grounded supervision.

---


### 270. [Evidence First, Adapt Second: Selective Evidence-Guided Low-Rank Optimal Transport for Test-Time Adaptation of Vision-Language Models](https://arxiv.org/abs/2612.33411)

**<font color=#1a73e8>作者：</font>** Maoqi Liu, Quan Fang, Yuhao Wu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Test-time transformations can expose discriminative content, but they may also remove the target object or emphasize spurious regions. Existing VLM test-time adaptation methods commonly use confidence both to select views and to supervise adaptation through their aggregate prediction. Confidence can rank observations for evidence construction, but it does not specify how their potentially conflicting class support should guide adaptation; aggregation further removes this observation-level structure. We therefore introduce Selective Evidence-Guided Low-Rank Optimal Transport (SELOT), which constructs evidence before using it to adapt the classifier. SELOT first selects views by predictive entropy and fixes reference-view-anchored candidate support, then uses a view-to-candidate transport plan to steer normalized text prototypes through a shared low-dimensional spectral code. Both pretrained encoders remain frozen. Under a matched five-dataset control, structured transport improves over marginal-entropy steering by 1.30 accuracy points, with lower calibration error and fewer harmful changes to initially correct predictions. SELOT is evaluated on ImageNet distribution shifts and ten fine-grained datasets; on ImageNet-A with ViT-B/16, it reduces peak memory by 88.4% and latency by 29.1% relative to TPT. Code will be released at this https URL.

---


### 271. [Theoretical Analysis of On-Policy Distillation: Generalization and Pass@k](https://arxiv.org/abs/2612.33415)

**<font color=#1a73e8>作者：</font>** Wei Yao, Zhenxing Dou, Yong Liu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> On-policy distillation trains a student using teacher feedback on its own generated responses. We provide a theoretical analysis of its generalization and its Pass@k performance. First, we establish a uniform finite-sample upper bound relating distillation error to empirical training loss, sample size, student description length, and the shift in prefix distributions between training and evaluation. A complementary lower bound quantifies the unavoidable error from unobserved prefixes and recovers the same dependence on sample size and distribution shift in a worst-case construction. Second, we establish upper and lower bounds on the student-teacher Pass@k gap that match in order when KL error is small. Finally, we theoretically show that an exact KL proximal update can reduce distillation error and improve Pass@1 while lowering Pass@k. We identify a mechanism for this trade-off: teacher preferences can suppress correct responses on harder prompts, while gains on easier prompts raise Pass@1 but contribute little at larger sampling budgets. Synthetic experiments verify our theory, and experiments on large language models support the practical relevance of our analysis.

---


### 272. [Escaping the All-Fail Dead Zone: On-Policy Self-Distillation for Agentic Abstention](https://arxiv.org/abs/2612.33416)

**<font color=#1a73e8>作者：</font>** Jiaxu Li, Renjie Gu, Rui Wang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tool-using language agents must complete valid requests while abstaining before unauthorized or irreversible state changes. On matched-pair abstention tasks, however, on-policy GRPO stalls in an asymmetric all-fail dead zone where most prompt groups carry zero advantage, abstention dominates all-fail trajectories, and ternary executable rewards trap mixed-failure groups between reward inversion and signal loss. We introduce AF-OPD, a two-stage on-policy self-distillation method pairing a lightweight Analyzer warm-start with exclusive all-fail routing, dual-role self-diagnosis, and low-weight symmetric bidirectional KL without auxiliary regularizers. Across three Qwen3.5 thinking model scales on AgentAbstain, AF-OPD outperforms GRPO on every accuracy metric with shorter responses. Whereas GRPO regresses at the largest scale, AF-OPD scales monotonically to 52.9% paired accuracy (+8.6 points over GRPO), retains execution accuracy close to the base model, and sweeps every abstention scenario. Controlled ablations confirm that the warm-start alone yields zero direct task gain and that AF-OPD beats warm-started GRPO (+4.8 points) and every unidirectional or role-split KL variant.

---


### 273. [DeepVisualMath: Comprehensive Evaluation of Visual Mathematical Reasoning in Large Multimodal Models](https://arxiv.org/abs/2612.33417)

**<font color=#1a73e8>作者：</font>** Azmine Toushik Wasi, Wahid Faisal, Mohammed Eunus Ali 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Visual mathematical reasoning requires integrating visual evidence with mathematical concepts, yet its evaluation in multimodal large language models (MLLMs) remains fragmented across benchmarks targeting limited domains and skills. We introduce DeepVisualMath, a unified benchmark and evaluation framework for holistic assessment of visual mathematical reasoning. The benchmark comprises 10,298 questions, organized into 7 categories, 18 subcategories, and 80 tasks, spanning applied sciences, continuous mathematics, relational geometry across dimensions, discrete mathematics and formal logic, plane geometry, contextual mathematics, and solid geometry. Beyond the benchmark, we provide an automated curation pipeline, a reproducible evaluation harness, and an automated error analysis framework for detailed diagnosis across the task hierarchy. Evaluation of 10 MLLMs reveals substantial and uneven performance gaps: across models scored on all questions, overall accuracy ranges from 15.50% to 51.36%, and the strongest model trails high school students by 34.38 points. Performance also varies markedly across mathematical domains; the leading model achieves 70.94% in continuous mathematics but only 13.89% on physics-grounded applied problems, highlighting limitations obscured by aggregate scores. These findings demonstrate that strong performance in one mathematical domain does not imply broad visual mathematical competence. DeepVisualMath provides a systematic foundation for evaluating these capabilities and identifying priorities for improving mathematical reasoning grounded in visual evidence.

---


### 274. [Diving in Pairs: Probing-Driven Injection for Difference Perception in MLLMs](https://arxiv.org/abs/2612.33419)

**<font color=#1a73e8>作者：</font>** Yudi Shi, Shangzhe Di, Jiayin Cai 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite strong general visual understanding, multimodal large language models (MLLMs) remain unreliable at identifying subtle differences between images. We ask whether this failure arises only during reasoning or earlier, from visual representations that do not readily expose the relevant differences. To investigate this question, we introduce a controlled probing framework that measures the strength, coverage, and spatial accessibility of pairwise difference information across frozen visual representations. The probe reveals that difference accessibility depends jointly on the representation and its encoding strategy, and identifies V-JEPA-2.1 as the strongest and most consistent representation tested. Building on this diagnosis, we propose DAVEI (Difference-Aware Visual Evidence Injection), a parameter-efficient, encoder-flexible interface that projects and interleaves probing-selected auxiliary features with MLLM's native visual tokens. Using this probing-selected evidence, DAVEI trains only a 21M-parameter projector while preserving Qwen's native single-image pathway. DAVEI improves over Qwen3.5-9B by 11.8 on FGVQA and 7.0 on VLM-SubtleBench. Its gains also extend to image-edit ranking and embodied-trajectory selection, highlighting the potential of difference perception as a reusable primitive for multimodal verification and decision-making.

---


### 275. [M$^3$MoE: Multi-Level Routing Capacity Allocation for Extremely Sparse Multimodal MoE Inference](https://arxiv.org/abs/2612.33424)

**<font color=#1a73e8>作者：</font>** Baihui Liu, Yanqi Shi, Kaiyuan Tian 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Mixture-of-Experts (MoE) has become a prevalent architecture for scaling multimodal large language models (MLLMs), yet activating multiple experts for hundreds of visual tokens can still incur substantial inference overhead. In this work, we investigate routing redundancy in MoE-based MLLMs and identify two complementary forms of heterogeneity: (i) different MoE layers exhibit markedly different sensitivities to routing-capacity reduction, and (ii) visual tokens within the same layer exhibit substantially different routing-weight distributions. Motivated by these observations, we propose M$^3$MoE, a multimodal-specific multi-level routing-capacity allocation framework for efficient MoE inference under a fixed visual-token expert budget. M$^3$MoE first profiles layer sensitivity through output-distribution perturbation and allocates routing capacity across MoE layers accordingly. It then redistributes each layer's budget among visual tokens by prioritizing token-expert pairs with larger routing weights, thereby preserving more routing mass under the same budget. Experiments on two representative MoE-based MLLMs across eight vision-language benchmarks show that M$^3$MoE achieves the highest normalized average performance compared with existing routing strategies across multiple capacity budgets. Under aggressive sparsity, it improves normalized average performance by up to 5.57% over the strongest baseline while skipping more than 91% of visual-token expert activations, and achieves up to 1.41$\times$ prefill speedup under a shared optimized backend on Kimi-VL-A3B-Instruct.

---


### 276. [Interpretable classifiers teach a small language model to predict context-dependent perturbation response](https://arxiv.org/abs/2612.33432)

**<font color=#1a73e8>作者：</font>** Barbara Bodinier, Gaetan Dissez, Lucile Ter-Minassian 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Predicting from baseline transcriptomics which cancer models are sensitive to a perturbation underpins drug discovery. Perturbation-specific classifiers require screening data per perturbation and provide no biological rationale. Large language models (LLMs) perform at chance, preventing their direct use as teachers for post-training. Here, we curate a question-answer benchmark of 26,624 context-dependent responses, spanning 111 perturbations across 1,385 cancer cell lines and organoids, and combine machine learning with LLM post-training. Mechanism reports with predictive genes from regularized regressions serve as privileged information for the teacher. We introduce relative accuracy with cited genes, quantifying the predictive signal recovered and rewarding it during reinforcement learning. Post-training a 4-billion-parameter model raises balanced accuracy from 51% to 67% and relative accuracy from 60% to 86%, approaching perturbation-specific classifiers and outperforming larger commercial models. While accuracy on unseen perturbations remains modest, cited genes are predictive and scaling trends suggest potential for better generalisation.

---


### 277. [Signed but Never Verified: Securing OAuth Delegation against Prompt-Injected LLM Assistants](https://arxiv.org/abs/2612.33442)

**<font color=#1a73e8>作者：</font>** Rabimba Karanjai, Yang Lu, Wujie Xiong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> When an AI agent operates as an OAuth client, the IETF Transaction Tokens draft permits issuers to incorporate request values into signed claims without verifying their provenance. An adversary who steers the agent's inputs can obtain valid signatures over adversarial claims and gain unauthorized access even in fully compliant deployments, a vulnerability we term claim laundering. We formalize a steerable agent that retains uncompromised keys and faithfully executes the protocol while its request values are influenced by an adversary. We prove that claim copying is sound if and only if the requester faithfully conveys the user's statement. Across 88 Tamarin variants of Transaction Tokens and token exchange, including 19 independently verified in ProVerif, we demonstrate violations of context provenance and robust authorization without compromising any participant, while scope attenuation and actor chain integrity remain intact. Conventional security guarantees conditioned on the absence of corruption fail to capture these attacks, revealing a certification gap that we reproduce in an independent public model. Validation without consulting authoritative sources also fails to prevent claim laundering. We propose origin marks to distinguish verified claims from requester assertions, restrict authorization to verified claims, permit assertions only to narrow privileges, and prohibit trust elevation without authoritative validation. We establish the necessity of each condition and prove their joint sufficiency in Lean 4 over arbitrary issuer chains, provided agents cannot modify authoritative records. Preventing lateral steering within existing user privileges additionally requires a mandate specific to each task. Empirically, both examined open source implementations sign request values without verification, and steering attacks succeed against five of seven evaluated LLMs.

---


### 278. [FPD-KG: LLM-Scored Frontier Posterior Distillation for Efficient Knowledge Graph Question Answering](https://arxiv.org/abs/2612.33447)

**<font color=#1a73e8>作者：</font>** Haihui Liu, Yanzeng Li, Jialun Zhong 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) provide strong semantic guidance for knowledge graph question answering (KGQA), but repeatedly invoking them during multi-hop reasoning introduces substantial inference latency and cost. Distilling this capability into a lightweight model is challenging: answer-only supervision does not guide local graph decisions, while single-path imitation is brittle because multiple answer-reaching trajectories can differ substantially in semantic quality. We propose FPD-KG, an LLM-scored Frontier Posterior Distillation framework for efficient KGQA. FPD-KG mines answer-reaching trajectories, uses a frozen LLM to assign graded semantic preferences over canonicalized trajectory units, and normalizes these preferences into a soft trajectory distribution. This distribution is projected onto the frontier actions and terminal candidates available to the student at inference time, providing supervision for both local reasoning decisions and complete candidate ranking. The resulting lightweight cross-encoder student performs standard inference without online LLM calls. For uncertain questions, an optional verifier can select only from the student's existing top-K candidates. Experiments on MetaQA, WebQSP, ComplexWebQuestions, and GrailQA demonstrate competitive KGQA performance with substantially lower inference latency and no online LLM cost during standard inference.

---


### 279. [Remember Before You Sharpen: Memory-Routed Test-Time Prompt Tuning for Calibrated VLMs](https://arxiv.org/abs/2612.33449)

**<font color=#1a73e8>作者：</font>** Hariseetharam Gunduboina, Biplab Banerjee  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Test-Time Prompt Tuning (TPT) adapts Vision-Language Models (VLMs) at inference without any labelled target data, yet its standard entropy-based objective treats every test sample identically: it sharpens predictions indiscriminately, producing overconfident errors on ambiguous or out-of-distribution inputs and degrading confidence calibration. We present CR-TPT (Continuously Routed Test-Time Prompt Tuning), a calibration-aware framework that replaces this one-size-fits-all strategy with two complementary objectives whose relative contribution is continuously regulated by a per-sample routing signal derived from an online memory. A Euclidean Knowledge Base (EKB) accumulates high-confidence past predictions and constructs entropy-weighted, topology-smoothed supervision targets through nearest-neighbour retrieval. The normalised entropy of the retrieved target then drives a continuous routing gate $\phi \in [0,1]$: when memory retrieval is confident (low retrieval entropy), $\phi$ routes the update toward Objective A, a knowledge-anchored sharpening loss; when retrieval is uncertain (high retrieval entropy), $\phi$ routes toward Objective B, a confidence-capped distillation loss that prevents overconfident collapse. A final confidence-weighted inference gate combines the adapted and frozen zero-shot outputs, bounding adaptation damage on genuinely ambiguous inputs. Evaluated across 31 benchmarks (ten standard datasets, four ImageNet variants, eleven biomedical datasets, and seven remote-sensing datasets), CR-TPT achieves state-of-the-art calibration while maintaining competitive accuracy, confirming that memory-grounded, continuously routed adaptation yields both accurate and trustworthy predictions. Code: this https URL

---


### 280. [Absence Is Not Permission: Completeness Failures in Financial AI Agents](https://arxiv.org/abs/2612.33455)

**<font color=#1a73e8>作者：</font>** Yang Lu, Rabimba Karanjai, Wujie Xiong 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI agents are increasingly authorized to execute payments and trades. Their authority records may be digitally signed, but a signature attests to integrity and authenticity, not completeness: a signed record may still lack information needed to authorize an action. We study this gap using 34 scenarios built from trading authorizations and ISO 20022-based payment records, evaluated on four open-weight LLMs (27B--123B parameters) over 65,280 trials. Ground truth follows from rules written into each record, not human labels. Agents apply stated constraints but interpret missing ones as implicit authorization, a behavior that violates the fail-safe defaults principle and is invisible to signature verification. When the permitted-instruments field excluded a request, agents declined to act in 100\% of trials; when the field was deleted, the rate fell to 0.4\%. A rule declaring the field mandatory raised detection to 81.9\%; keeping the field but marking it unknown yielded only 9.7\% alone, yet 99.4\% with the rule. Omissions are thus caught mainly when the record draws attention to them. Two limitations qualify this finding. First, a rule is effective only if the agent can evaluate it: a 90-day reconciliation rule, which requires date arithmetic, was enforced by two models (97\%, 100\%) but almost never by the other two (0\%, 6\%). Second, a record cannot signal its own absence: when an upstream agent withheld it and asserted it had been verified, the receiving agent declined to act in only 22.3\% of trials. Completeness is therefore a requirement separate from integrity, with implications for record design, inter-agent protocols, and rule formulation.

---


### 281. [Should We Let the LLM Decide? Diagnosing How Model Priors Bias Annotations and Downstream Estimates](https://arxiv.org/abs/2612.33457)

**<font color=#1a73e8>作者：</font>** Joan C. Timoneda  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Social scientists are converging on decoder-only LLM methods for text classification through prompting or QLoRA fine-tuning. Yet encoders still outperform decoders on many tasks, and recent work shows that errors across model families are structurally different, affecting both measurement and downstream bias. To explore these error structures, I introduce an encoder-decoder bridge that connects a frozen bidirectional encoder to a frozen decoder via a small trained projection. While the bridge performs on par with a fine-tuned encoder and a QLoRA-fine-tuned decoder, its key benefit is to decompose LLM annotation error: by removing or replacing each of the bridge's components and comparing them to base model annotations, we can separate the role of model priors and text difficulty in LLM labeling errors. I use datasets on political nostalgia, COVID-19 misinformation, Supreme Court opinions, and party civility and produce three main findings. First, pattern knowledge from pretraining helps decoders annotate without labeled examples, but their priors about concepts and groups in the text lead to biased annotations. For instance, most prompted decoders label a tweet as uncivil more often if it mentions Democrats and not Republicans. Second, the error structure is compositional, and fine-tuning does not undo it. A bridge with a pretrained decoder inherits that decoder's errors. Third, annotation errors bias downstream estimates in two opposing directions, which can cancel out and hide the bias. Prompted decoders err at different rates across groups of interest, which biases regression coefficients beyond what their lower accuracy explains. This bias can cancel out in a validation sample and reappear in the full data. Failing to understand the complete error structure of LLM annotations risks reaching conclusions based on LLM priors and expectations, not the content of the texts themselves.

---


### 282. [FisherQuant: Trajectory-Sensitive Low-Bit Quantization for Reasoning Models](https://arxiv.org/abs/2612.33476)

**<font color=#1a73e8>作者：</font>** Qihong Lin, Zongzuo Wang, Huabing Yan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When reasoning models are quantized to low bit-widths, long chains of thought can collapse even when overall weight error is small: tiny rounding errors on a handful of critical weights can redirect decisions at reasoning forks. Existing methods focus on local numerical error and cannot separate harmless perturbations from errors that steer reasoning trajectories off course. We propose FisherQuant (FQ), an offline, rotation-free quantization framework that requires neither answer labels nor long target-domain calibration traces. Sampling multiple short responses per easy prompt and observing which weight perturbations cause competing solutions to trade probability mass yields the prompt-centered trajectory Fisher sensitivity, identifying the weights that govern reasoning forks. Whereas fixed, uncompensated online rotations (such as RHT) smear large and ordinary weights together and degrade long-chain closure rates, we adjust block scales before packing according to trajectory sensitivity, prioritizing critical weights rather than rounding small sensitive weights to zero to accommodate isolated outliers. Across identical affine 3-bit grids with zero BF16 retention, FisherQuant improves AIME accuracy over unweighted MSE search by 28.1 percentage points on Qwen3-8B and 15.0 percentage points on Qwen3.5-35B-A3B, while shortening mean response length by about 18%. Under W4A4, adding our mixed-precision extension (FQ-H) to retain 2% of linear weights in BF16 based on trajectory sensitivity lifts coarse single-level MXFP4 by another 6.5 percentage points. In contrast, three-level HiFloat4 with fine nested scaling requires no mixed precision: pure 4-bit alignment alone restores cross-domain accuracy close to BF16.

---


### 283. [Score-Stratified Risk Control for Large Language Models under Distribution Shift](https://arxiv.org/abs/2612.33482)

**<font color=#1a73e8>作者：</font>** Yuanchang Ye, Zhiyuan Wang, Hao Cheng 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Risk guarantees for selective prediction in large language models (LLMs) may fail under distribution shift, even when the conditional error rate at each uncertainty score remains unchanged. Yet existing approaches often depend on density ratio estimation, whose errors can compromise risk guarantees or substantially reduce acceptance. We propose Score-Stratified Risk Control (S$^2$RC), a framework that transfers risk guarantees using labeled calibration data and unlabeled target scores without estimating a continuous density ratio. Our key insight is that the ordering of uncertainty scores enables risk transfer even when score distributions shift within individual bins. Specifically, S$^2$RC bounds the error rate of each target bin using the calibration error rate of the next higher bin and aggregates these bounds according to target bin frequencies. Under a shared, nondecreasing conditional error function, we establish finite-sample, high-probability guarantees on target selective risk and quantify their degradation when this assumption fails. Across five question-answering benchmarks and 13 LLMs, S$^2$RC satisfies the empirical risk criterion in all evaluated semi-synthetic settings and achieves the highest acceptance among eligible deployable methods in 81% of 429 rank-tilt settings.

---


### 284. [Vision at the Edge of Compression](https://arxiv.org/abs/2612.33490)

**<font color=#1a73e8>作者：</font>** Maximilian Kalcher  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We show that a compact 2- to 16-byte code per image, obtained from a frozen image embedding via residual k-means, is enough both to search large image collections and to serve as the sole visual input to a vision-language model (VLM). Rather than storing a 1.5 KB embedding or re-running a vision encoder on the raw image for every query, each image is encoded once into a code up to 768x smaller; after that, the language model answers questions directly from those bytes without ever seeing the pixels again. At 2.5 bytes (614x compression), a single large first codebook still preserves the high-level concept of an image, reaching 59.5% ImageNet zero-shot accuracy (78% of the uncompressed embedding) whereas product and additive quantizers at the same size reach at most 22.8%. Below 2 bytes, performance drops sharply, losing about 22 points per half byte removed. Additional residual codebooks progressively refine the representation, and every prefix remains a valid code, so a single stored value supports both coarse category search and finding a specific image. When a LLaVA-style model is conditioned solely on this code, 8 bytes retain 85% of the uncompressed embedding's visual gain over a wrong-image control. Information survives compression in a clear order: scene type emerges at 2 bytes and object identity around 4 bytes, while attributes and counting remain partly lost even at 16 bytes. At web scale, a billion images fit in 2.5 GB plus a shared 1.6 GB codebook instead of 1.5 TB, and a text query can be scored against all of them in seconds.

---


### 285. [IDS-LLMBench: Benchmarking Different Large Language Models for Network Intrusion Detection](https://arxiv.org/abs/2612.33507)

**<font color=#1a73e8>作者：</font>** Mustafa Abdallah  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Classical machine-learning approaches to network intrusion detection offer limited adaptability and interpretability, motivating growing interest in large language models (LLMs). However, existing studies typically evaluate a single model with one prompt, focus on accuracy, and overlook strong classical baselines, significance tests, failed requests, and the influence of provided examples. We develop IDS-LLMBench, a controlled benchmark of 21 open-weight LLMs for binary intrusion detection on the recent IDS2025 dataset. Each model is evaluated in three prompting modes (zero-shot, few-shot with 10 fixed examples, and retrieval of the 8 nearest labeled flows) on 1,009 test flows, and compared with random forest and k-nearest-neighbour baselines. We add exact McNemar tests, a 909-flow held-out check, a few-shot example-draw ablation, a leave-one-attack-family-out test and a controlled latency measurement. Retrieval gives the highest accuracy for every model, with Gemma4:26b-a4b reaching 0.966. However, 13 of the 21 retrieval runs are statistically indistinguishable from one-nearest-neighbor (0.957), none significantly outperforms it, and all 21 are significantly worse than random forest (0.988). Few-shot accuracy depends strongly on which examples are drawn, and the best few-shot model changes with the draw. For an attack family absent from the pool, retrieval performs comparably to kNN (mean recall 0.11), while few-shot learning keeps partial, model-dependent recall (0.63-0.71) at the cost of more false alarms. In a controlled timing run in retrieval mode, the median time per request is 0.28 to 3.85 s for non-reasoning models and 1.6 to 19.8 s for reasoning models, and the most accurate retrieval model is also the fastest. We release the code, splits and prompts to reproduce the benchmark and extend it with new models and datasets.

---


### 286. [How Reliable Are LLMs on Arabic Content? A Survey of Hallucination](https://arxiv.org/abs/2612.33513)

**<font color=#1a73e8>作者：</font>** Aisha Alansari, Hamzah Luqman  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The emergence of large language models (LLMs) has reshaped the landscape of natural language generation (NLG), extending high-quality text-generation capabilities beyond English into many languages, including Arabic. Despite the breakthroughs of LLMs, they remain susceptible to hallucination, which is the generation of fabricated, distorted, or unsupported information and poses a major challenge to the reliability and trustworthiness of AI-generated content. Although hallucination has become an active area of research, existing efforts have predominantly focused on English, leaving the Arabic language comparatively underexplored. This survey consolidates the literature on hallucination in LLM-generated Arabic content, providing a comprehensive perspective on the current research landscape and identifying key opportunities for future work. The survey first examines the characteristics of hallucination in Arabic NLG. Then, it analyzes existing Arabic and multilingual hallucination benchmarks, as well as state-of-the-art approaches to hallucination detection and mitigation, highlighting their strengths, limitations, and remaining research gaps. By synthesizing the existing literature and identifying open research opportunities, this survey aims to serve as a comprehensive reference for researchers and practitioners working toward more reliable, trustworthy, and robust Arabic LLMs.

---


### 287. [FrontierSpatial: Holistic Evaluation of Spatial Reasoning in Large Multimodal Models](https://arxiv.org/abs/2612.33522)

**<font color=#1a73e8>作者：</font>** Wahid Faisal, Azmine Toushik Wasi, Mohammed Eunus Ali 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Spatial reasoning is foundational to intelligent systems, yet its evaluation in multi-modal large language models (MLLMs) remains fragmented across narrow benchmarks that test isolated skills. We introduce FrontierSpatial, a unified bench- mark and evaluation framework for large-scale spatial reasoning. We consolidate 22 existing datasets into 7,838 questions paired with 11,825 images, organizedinto 7 categories, 19 sub-categories, and 65 fine-grained tasks spanning physical,geometric, knowledge-grounded, relational/causal, temporal, quantitative, and perceptual reasoning. Beyond the benchmark, we provide (1) an automated curation pipeline that distills over 60,000 source instances (50,000 admitted to the pipeline) into a balanced dataset and generalizes to other domains, (2) an automated evaluation harness for reproducible assessment of 16 state-of-the-art MLLMs, and (3) an automated error-analysis harness for fine-grained diagnosis across the task hierarchy. Our evaluation reveals large and uneven performance gaps across spatial skills (best model 45.20% vs. human 91.22%), with model rankings that shift across reasoning families, exposing systematic weaknesses that remain hidden in isolated benchmarks. FrontierSpatial provides a rigorous foundation for systematic, fine-grained evaluation and deeper understanding of multimodal spatial reasoning

---


### 288. [Simplicial Language Models](https://arxiv.org/abs/2612.33531)

**<font color=#1a73e8>作者：</font>** Layal Bou Hamdan, Gunnar E. Carlsson, Vasileios Maroulas  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Many real-world systems involve multiway interactions that cannot be fully captured by pairwise graph representations. We introduce a Hodge-structured framework for sequence modeling on simplicial complexes that represents simplices across dimensions as discrete tokens and explicitly incorporates orientation, dimension, and boundary structure into their representations. To generate topology-aware sequences, we construct a local Markov walk from the weighted Hodge $k$-Laplacian. Because the Hodge Laplacian contains signed, orientation-dependent interactions, we lift the process to a doubled orientation space and derive a nonnegative, column-stochastic Markov kernel whose antisymmetric component recovers the signed Hodge operator. We model the resulting simplex trajectories with a transformer to learn contextual representations and support autoregressive next-simplex prediction. We further show that representations restricted to incidence information up to the current simplex dimension can lose predictive information contained in higher-dimensional cofaces, yielding a strict Bayes-optimal log-loss gap for next-simplex prediction. Empirically, the proposed framework achieves competitive or improved performance across link prediction, node classification, and autoregressive next-simplex prediction on ten datasets spanning both graph-derived simplicial complexes and datasets with directly observed higher-order interactions. These results demonstrate that explicitly coupling Hodge-theoretic structure with transformer-based sequence modeling provides a principled approach to both representation learning and autoregressive modeling on higher-order relational data.

---


### 289. [Can language models forecast inductively?](https://arxiv.org/abs/2612.33534)

**<font color=#1a73e8>作者：</font>** Liv G. d'Aliberti, Lillio Mok, Kate Sieck 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Judgmental forecasting involves predicting uncertain events like elections or geopolitical conflicts where abundant historical data is lacking. A key challenge is induction: forecasters must generalize from sparse evidence and contextual knowledge to infer how available evidence predicts future outcomes. Here, we investigate whether language models (LMs) recover and use such predictive relationships when forecasting, rather than relying on base rates or surface cues. Across a battery of experiments spanning real-world prediction markets and controlled synthetic environments, we test whether models: 1) update their beliefs coherently; 2) correctly recover predictive relationships, and 3) transfer what they learn to new settings. Our results provide evidence for each capability. Models selectively update their forecasts in response to causally relevant evidence, use contextual information to infer predictive relationships when observations are sparse, and revise these inferences as direct evidence accumulates. Training on families of predictive relationships improves forecasting across new domains, although transfer to unseen predictive structures is less consistent. Together, our experiments provide behavioral evidence that LMs can forecast inductively.

---


### 290. [Beyond the Mask: Auditing Open-Vocabulary Segmentation Datasets with Confusable-Concept Margins](https://arxiv.org/abs/2612.33540)

**<font color=#1a73e8>作者：</font>** Lucas Coimbra, Gustavo Moreira  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Promptable concept segmentation models such as SAM 3 can return geometrically precise masks for semantically wrong concepts: a poster person segmented as person, a statue, a reflection. CAFE established this dissociation in controlled benchmarks; we address the operational counterpart -- datasets these models have already produced. Re-querying the frozen generator with explicit confusable concepts yields a per-instance semantic competition margin (target score minus best confusable score on the same region) that ranks semantic errors far better than the model's own confidence. For person against {poster, statue, reflection, mannequin}, margin AUC is 0.933 in London (generator score 0.417, worse than chance), replicated without tuning in Brno (0.926 vs. 0.694; precision@10 1.00 vs. 0.20), and 0.875 on the full retail population. Negative margin occurred in 16/44 LLM-adjudicated errors and 0/251 real annotations (London+Brno). Blind human review by the authors, with metrics recomputed from the preserved labels for all 473 items behind these numbers, reproduces or exceeds them (margin AUC 0.939 in Brno; trigger precision 24/26 = 0.92, so the point criterion >= 0.90 passes but statistical superiority over 0.90 is not demonstrated). At the same review budget, the margin queue beats a DINO embedding kNN queue, the generator score, and random in every scope. On CAFE's human ground truth, an oracle competitor reaches AUC 0.904, while generic competitors fall below the generator score (0.739 vs. 0.865): the competitor must be an error hypothesis, not a guess. The validated contribution is restricted to person and, under a frozen protocol, car (AUC 0.846); bicycle and bench fail their gates. No inter-rater agreement statistic is claimed; the blinded 593-item package is released for independent checking.

---


### 291. [BRACE: Blue/Red Agentic Confidentiality-Enforcing EDA Flow](https://arxiv.org/abs/2612.33582)

**<font color=#1a73e8>作者：</font>** Kathryn Adiletta, Berk Sunar, Patrick Schaumont  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Human designers typically optimize a chip for performance first, then add security while limiting the performance impact. We introduce BRACE, which automates design and verification using Blue Agents and integrates confidentiality enforcement with a Red Agent. BRACE integrates performance and security constraints through iterative refinement in an agentic flow that alternates design improvement with security evaluation. Our flow adopts a formal specification through leakage contracts, which allows a strict separation of design concerns between the designer and attacker. The leakage contracts can be chosen from a repository of existing contracts or new ones can be generated using LLM tools. A Red Agent challenges each Blue Team design candidate with a contract-derived victim-and-probe differential fast test and reports confirmed violations for revision. A candidate design is accepted when it passes the fast check, a self-composition bounded model check if it exists, and the performance metrics.
We demonstrate BRACE by synthesizing a RISC-V processor design against a constant-time contract. The Blue Team's branch predictor passes all functional tests yet is flagged by the Red Agent to leak branch outcomes. BRACE iterates the Blue Team to a passing predictor with less than 1\% CPI overhead. As a proxy for a multi-cycle instruction, BRACE finds no violation in a fixed four-cycle multiplier design, but catches two deliberately leaky variants to confirm the check. For the instruction cache, it finds that a fetch discarded after a mispredicted branch changes cache timing, and repairs it while improving performance. These results show that an autonomous Agentic flow that integrates security into the design process can design, verify, and fix confidentiality leaks, while meeting security goals and performance constraints.

---


### 292. [MetaPlan: GenAI Scaffolding as Metacognitive Support in Task Management for University Students with ADHD](https://arxiv.org/abs/2612.33599)

**<font color=#1a73e8>作者：</font>** Zihao Zhu, Xiaoyu Zhang, Yu Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> University students with ADHD face task management challenges in self-directed academic work, placing demands on their metacognitive capacity to plan tasks, monitor progress, and adapt strategies. Generative AI (GenAI) can offer support but risks displacing effortful thinking through which metacognitive capacity develops. We developed MetaPlan, a task management tool that embeds GenAI scaffolding across task initiation, execution, and reflection to support metacognitive development by engaging students in reflection and decision-making. In a two-week deployment with 22 university students with ADHD, self-reported scores increased significantly for knowledge and regulation of cognition and four of five task-management items. Participants evaluated AI suggestions selectively, appropriated stuck-point reporting to clarify goals and express emotions, and identified previously unrecognized work patterns through AI dialogue about their behavioral traces. These findings inform the design of GenAI-enabled metacognitive support that helps students interpret task experiences and develop, evaluate, and adapt their own strategies.

---


### 293. [Separating Recall from Precision in Static Application Security Testing: Recall-First Rules and the Limits of LLM-Based Verification](https://arxiv.org/abs/2612.33607)

**<font color=#1a73e8>作者：</font>** Sarah Ali, Jana El Feky, Mohamed Amgad 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Static Application Security Testing (SAST) rulesets are usually tuned for precision, because developers abandon tools whose output is noisy. The cost is lower recall, and that cost is hard to see, because a vulnerability the rules miss never appears in the report. This study evaluates a different division of labour, in which the ruleset aims for recall and a large language model (LLM) removes false positives in a second stage. The recall-first ruleset comprises 2,070 permissively licensed rules across 15 languages, built from per-language inventories of taint sources, sinks and sanitizers. It is evaluated on production code, on publicly recorded vulnerabilities used during development, and on a pre-registered sample of 252 vulnerabilities drawn after the ruleset was frozen. On that held-out sample, it detects about 1.8 times as many vulnerabilities as the community baseline (75 against 42) at similar site-level precision, and it also leads when a detection must fall silent after the maintainers fix (31 against 17). About half of the lead remains when a deliberately broad tier of sink-flagging rules is removed. Both rulesets, like pattern-based tools generally, still miss most vulnerabilities, and on production code the recall-first ruleset raises more alerts per confirmed issue. The verifier raises precision, but none of the models tested improves F1 on the publicly recorded vulnerabilities. First rules built from source and sink inventories therefore keep their detection advantage on new data, while low-cost LLM verification, as evaluated here, trades recall for precision without a net gain.

---


### 294. [DP-Diffuse: Differentially Private Inference for Masked Diffusion Language Models](https://arxiv.org/abs/2612.33609)

**<font color=#1a73e8>作者：</font>** Rushil Thareja, Yulian Wu, Praneeth Vepakomma 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Sensitive text is increasingly processed by external models and services. The common safeguard, removing Personally Identifiable Information (PII), leaves surrounding tokens that can still reveal what was removed, and removing more of them destroys utility. Paraphrasing with a local language model preserves utility but gives no control over how much private information reaches the output. Differentially private inference (DPI) provides this control: the sensitivity of the paraphrase to the private input is bounded by a budget {\epsilon} that the data owner sets. Its cost is compute and latency, since a model must generate every document and autoregressive models emit one token per forward pass. Masked diffusion language models such as LLaDA and Dream commit multiple tokens per pass, but DPI has not been developed for them. We introduce DP-Diffuse, which makes both decisions of each denoising step differentially private and composes them into one document-level guarantee: each token is sampled from a mixture of public and private predictions with bounded Rényi divergence from the public prediction, and the positions to commit are selected by an exponential mechanism anchored to the public model's confidence. Because diffusion models denoise a canvas step by step from placeholder tokens into text, an adversary may observe the intermediate canvases, so our guarantee covers the release of this entire trajectory. Inference attacks on the PII that observe the final text, an intermediate canvas, or the full trajectory remain near chance at budgets that yield useful text, and at matched budgets DP-Diffuse achieves a five times lower negative ELBO than adapted baselines.

---


### 295. [Beyond Correctness: Measuring Reasoning Diversity in Large Language Models](https://arxiv.org/abs/2612.33618)

**<font color=#1a73e8>作者：</font>** Itai Mondshine, Ido Amos, Liat Ein-Dor 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reasoning benchmarks are evaluated primarily with correctness-based metrics such as pass@k, which measure whether a model can solve a problem but not whether its solutions use different strategies, e.g., solving a quadratic equation by factoring or by the quadratic formula. We study this overlooked dimension as reasoning diversity: the ability to solve the same problem in multiple valid ways. Automatic metrics mostly capture surface variation, while human and LLM judgments require a new inference per solution and yield no shared strategy representation. We instead learn a strategy-organized embedding space. We introduce the Mathematical Reasoning Strategies corpus (MaRS), 7,626 solutions labeled under a shared taxonomy of 71 strategies, and use it to train an encoder that represents solutions by strategy rather than problem content or surface form. Our encoder outperforms all embedding baselines within problems and substantially improves cross-problem retrieval and clustering, generalizing to unseen problems with one encoding pass per solution. Using it to study diversity across ten LLMs, we find that post-training narrows strategy diversity, scale does not restore it, and the largest observed decline occurs during direct preference optimization (DPO). Together, these results establish strategy-level diversity as a transferable complement to correctness.

---


### 296. [Cut Where Tokens Conflict, Keep What Will Be Read:Learned First-Stage KV Compression for Sparse Attention](https://arxiv.org/abs/2612.33628)

**<font color=#1a73e8>作者：</font>** Yanxi Xu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Compressed sparse attention first compresses the key-value cache into fewer entries and then reads only the entries a query needs; the second stage can only retrieve what the first preserved, yet the first stage usually pools tokens at a fixed stride. We study first-stage compression of a frozen model under an exact entry budget, applied causally while the text is read and without knowing the question. Our method places run borders where merging would mix tokens with conflicting keys and values, sharing the budget across layers and heads by marginal gain; keeps half of the budget as exact tokens chosen by a write-time scorer that uses the token's hidden state and the attention it has already received inside the exact window; and merges the rest with a merger retrained for each layout, also for every control. On Qwen3-8B and Llama-3.1-8B at 8x compression, in confirmations frozen before their data existed and judged once, it beats a DMC-style control, the KVzap scorer and an NCA-style layout on next-token fidelity (KL 35-71% lower) and short-fact recall (+5 to +22 points), with task scores never significantly lower. With the exact tokens held fixed, our borders beat equal-length runs and GraceKV-style borders. The advantage grows at 16x and holds for a second seed; at 16K-32K tokens the fidelity advantage persists. We report the full development history, including a rule change and negative results.

---


### 297. [PAVER: Turning Multi-LLM Agreement into Higher-Yield Biomedical Review Queues](https://arxiv.org/abs/2612.33629)

**<font color=#1a73e8>作者：</font>** Shuheng Cao, Ruiqi Chen, Renjie Cao 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multi-LLM extraction often surfaces more biomedical entity candidates than experts can review, making review order consequential. Raw vote counts tie distinct candidates, while strict consensus drops valid minority mentions. We introduce PAVER (Panel-Aware Verification for Entity Review), a lightweight supervised scorer combining panel support with gold-free candidate metadata (mention form, surface availability, and entity type) to predict corpus-convention compatibility. On our five-corpus benchmark of 23,700 aligned candidate rows from eight LLMs across 2,500 documents, PAVER-base beats voting, probabilistic aggregators, and zero-shot LLM verification. At 1,275 reviews, it surfaces 1,207 corpus-compatible rows versus 1,015 for agreement-of-four (74% fewer false positives), with gains persisting beyond unanimity and under exact-span alignment. Equal-weight fusion with BiomedBERT lifts AUROC from 0.933 to 0.949 (0.953 with matched Full PAVER) and cuts top-1,340 false positives by 56-63% (from 54 to 24 and 20). Standalone Full PAVER matches BiomedBERT on identical training rows (0.929 vs. 0.933 AUROC, 0.934 refitted) while scoring 414-518x faster on CPU than the encoders from precomputed base features. Adding BERN2 lifts corpus recall to 0.709, and panel-derived ranking transfers across five held-out corpora without target labels, exceeding fine-tuned encoders by 0.17-0.24 macro AUROC.

---


### 298. [LLM-Guided Factor Evolution via Fertility-Aware Selection and Structured Program Variation](https://arxiv.org/abs/2612.33636)

**<font color=#1a73e8>作者：</font>** Ruitao Feng, Qinhong Lin, Hongwei Mo 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models can discover alpha factors by translating financial hypotheses into executable programs and revising them under evaluation feedback. However, two fundamental limitations constrain this evolution: fitness-based parent selection ignores lineage stagnation, concentrating effort on parents whose offspring plateau, and single-implementation proposals force enumeration of alternatives that joint search could resolve. We address them with two components. Fertility-aware lineage selection combines a lineage-trajectory prior with Beta--Bernoulli estimates of offspring improvement and a recoverable reuse discount, allocating evolution to parents whose offspring improve. Joint VariantTree Search lets the language model declare code alternatives that a local optimizer resolves jointly with numerical parameters, and later generations inherit the winning program. Across 40 seed factors, the mean best IC-based score rises from 0.1377 to 0.4593, every endpoint improves, and removing either component lowers performance. In out-of-sample backtests over 2017--2024, our method attains 21.02\% annualized return on CSI300 and 6.44\% on CSI500, exceeding the strongest compared method by 3.83 and 0.88 percentage points.

---


### 299. [UConStance: From Utterance-Level to Evidence-Grounded User-Level Conversational Stance Detection](https://arxiv.org/abs/2612.33653)

**<font color=#1a73e8>作者：</font>** Yifan Xiang, Bin Liang, Yuqi Huang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Conversational stance detection aims to interpret attitudes toward specific targets in discussions, yet understanding a user's overall stance requires identifying evidence across turns rather than in an isolated utterance. However, existing studies largely focus on utterance-level stance toward predefined topics or entities, leaving users' overall stances in the conversation and their evidence underexplored. To address this gap, we introduce UConStance, a user-level conversational stance detection benchmark containing 2,250 conversations, 204,803 utterances, 10,328 annotated users, and 19,648 evidence annotations. UConStance uses natural-language claims from social-media discussions as targets, annotates a user's overall stance across the conversation, and grounds a stance in the user's own utterances. We evaluate seven large language models (LLMs) under multiple input settings to systematically evaluate their capabilities in user-level conversational stance detection and evidence grounding. We further propose TRACE, Tree-path Reasoning with Anchored Confidence Evidence, which constructs a user-centric information-relation tree, identifies evidence from its reasoning paths, and predicts stance by aggregating evidence-grounded paths. Experimental results show that TRACE consistently outperforms representative baselines, demonstrating the effectiveness of structured reasoning paths for user-level conversational stance detection. Data is available on this https URL

---


### 300. [Affine Concept Fields: A Unified Framework for Activation Steering](https://arxiv.org/abs/2612.33654)

**<font color=#1a73e8>作者：</font>** Luqing Wang, Xinyue Xu, Lijie Hu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Activation steering has been considered a promising way to control language models at inference time, typically by adding a constant vector. However, constant translation can even have the opposite effect, pushing activations away from the target. Representation studies offer one explanation, showing that many concepts lie on nonlinear manifolds such as circles, helices, and cones. This spurs nonlinear steering methods, yet they typically assume a specific geometry or fit local curves, and lack a general model of concept change that would broaden their applicability. We propose a unified theoretical framework based on the composition and linear readability of concepts: concept change follows an affine vector field organized around a pole or polar axis. As a result, observed manifolds emerge as trajectories of its flow under different spectra and drifts. In this framework, the linear representation hypothesis is the limit where the pole recedes to infinity, and existing steering methods appear as restricted fields with quantifiable bias. Identifying the full field from paired activation states yields an affine steering method that guides each input along its own trajectory. Across 15 steering tasks on Llama 3.1 8B and Qwen2.5 7B, it leads baselines on nearly every task metric within the same MMLU budget and has the lowest paired counterfactual error.

---


> [!TIP]
> 当前位于：**251-300**（第 6/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | **251-300** | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
