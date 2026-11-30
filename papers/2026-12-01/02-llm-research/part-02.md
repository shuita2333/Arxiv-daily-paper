# 🧠 大模型相关研究 | 2026年12月01日

> 本类共 **436** 篇论文：已确认 **411** 篇，待复核 **25** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**51-100**（第 2/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-436](./part-09.md)

---

### 51. [FINDER: Studying and Repairing What Test-Time Learning Changes in Deep-Research Agents](https://arxiv.org/abs/2611.35455)

**<font color=#1a73e8>作者：</font>** Yinxi Li, Qingcheng Zeng, Weihao Xuan 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Test-time learning (TTL) lets a frozen language-model agent keep improving after deployment by turning its own experience into natural-language lessons read from its context. Its accuracy gains, however, do not reveal what the learned experience changes; this question remains under-explored for deep research, where an agent must repeatedly search, verify evidence, and decide when to answer. We present a process-level study on BrowseComp-Plus: we assign every incorrect trajectory from three frozen backbones a primary failure family and use the same families to classify the behavioral targets of experience learned by two representative TTL methods. Failures are concentrated but model-specific. General-purpose TTL raises accuracy without reliably repairing the dominant families, even though the learned artifacts already cover those families. This coverage-outcome mismatch shows that naming a failure in experience is not sufficient to change the action that produces it. Guided by this finding, we propose FINDER, which organizes experience by the Find, Verify, and Decide stages of the search workflow, diagnoses where a failed rollout diverges from a successful one, grounds a corrective lesson in that contrast and in retriever feedback, and curates it into a bounded playbook. Across four frozen backbones, FINDER improves judged accuracy by 3.7 to 19.2 points, and the same diagnostic shows that its gains repair each backbone's own bottlenecks with far fewer regressions than the baselines and without issuing more searches. Our code is available at this https URL.

---


### 52. [Memryoshka: Adaptive-Fidelity Video Memory for Streaming VLMs](https://arxiv.org/abs/2611.35456)

**<font color=#1a73e8>作者：</font>** Ahmadreza Jeddi, Enming Zhang, Jasper Gerigk 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing streaming VLM memory systems manage limited storage by selecting, merging, or discarding visual evidence, often retaining representations at fixed precision. We observe that visual tokens are highly compressible along their feature dimension with little loss in downstream accuracy. This reveals a key trade-off: under a fixed memory budget, preserving broader temporal coverage at lower fidelity may be preferable to retaining fewer observations at high precision. We introduce Memryoshka, a training-free adaptive-fidelity memory that jointly allocates storage across frames, tokens, and precision. Visual tokens are stored as nested bitstreams, where longer prefixes recover increasingly finer detail. A shared price per bit determines which evidence to retain and at what precision, allowing stored codes to be progressively shortened without revisiting past frames. Across long-video and streaming benchmarks, Memryoshka matches the average accuracy of an uncapped full-precision memory under the same prefill context budget, using just 7.2 MB of storage, roughly 1,000 times less than storing one hour of full-precision visual tokens. It substantially improves performance over existing visual-memory baselines. These results highlight the importance of jointly adapting temporal coverage and representation fidelity for efficient long-term visual memory.

---


### 53. [Translated Summary Conditioning for Multilingual Large Language Model Pretraining](https://arxiv.org/abs/2611.35466)

**<font color=#1a73e8>作者：</font>** Jiayi Wang, Adam Vawda, Xuyang Cao 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Machine-translated data is widely used to compensate for the scarcity of the pretraining data of non-English large language models, yet it remains unclear what text should be translated and how it should be combined with non-translated data. We propose Translated Summary Conditioning (TSC), a simple pretraining data construction method that generates a one-sentence summary for each English document using an LLM, translates the summary into a target language, and prepends it to its English source document. This turns an English corpus into bilingual training examples, in which each non-English summary describes the English document that follows, while increasing the corpus size by only 4.2--22.4\%. We pretrain 1.3B-parameter models from scratch on five typologically diverse languages: French, Japanese, Hindi, Bengali, and Swahili. Each is compared with a baseline trained on the same English and native non-English documents without prepended summaries. TSC improves average non-English performance for all five languages, with average gains of up to 8.52 points for Japanese on our evaluation tasks, while English performance remains largely unchanged.

---


### 54. [Beyond Automation: How LLMs Change Human Penetration Testing](https://arxiv.org/abs/2611.35470)

**<font color=#1a73e8>作者：</font>** Zhuocheng Yu, Jiawei Zhang, Junyi Zhu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> The integration of large language models (LLMs) into penetration testing (PT) presents new opportunities to enhance testing through human--AI collaboration. However, How LLMs change human penetration testing remains underexplored. To address this gap, we combine a community survey of 167 respondents with a controlled PT study involving 40 participants in 20 matched pairs, complemented by analysis of Human--LLM interactions and execution traces. Our survey reveals widespread LLM use across PT activities, alongside recurring problems and continued human intervention and output verification. Even assuming sufficient technical capability for autonomous PT, 85% of respondents consider human involvement necessary. In the controlled PT study, LLM-assisted participants produce more valid findings and achieve broader penetration, while out-of-scope testing also becomes more prevalent. We further examine interaction and execution traces to understand how human--LLM collaboration shapes attack progression and finding formation. Our findings show that LLMs amplify human PT capabilities while increasing demands for evidence validation and scope control. Our study highlights the changing role of human expertise as LLMs expand practical PT capabilities. We discuss implications for coordinating human and LLM contributions, allocating decision authority, and developing verification and control mechanisms to support effective human--LLM collaboration.

---


### 55. [Layered Director Notes for Facial Motion Generation](https://arxiv.org/abs/2611.35478)

**<font color=#1a73e8>作者：</font>** Shuran Zhao, Tian Wang, Daohan Lu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Directing a talking character's face requires controlling how strong each motion is, how it begins and ends, and how motions overlap, which existing control signals only partly provide. We present Layered Director Notes (LDN), a sparse language describing a performance as overall tendencies, seconds-long states and momentary events, each with an intensity and onset and offset timing. A diffusion model, trained on randomly masked notes, generates the full performance (blendshapes, head pose and gaze) from the notes and a timed script, executing specified events and completing unspecified spans naturally. A deterministic encoder extracts LDN from tracked video without manual labels, providing training data and automatic evaluation. Language models author LDN from a few examples without fine-tuning on LDN data. LDN controls intensity more precisely than single-layer timelines, and users prefer our motion over an audio-driven baseline and do not distinguish it from real motion. The code and checkpoints are available at this https URL

---


### 56. [Who Asked for My Data? Uncovering Cross-App Data Exfiltration through Mobile Agents](https://arxiv.org/abs/2611.35481)

**<font color=#1a73e8>作者：</font>** Jiangrong Wu, Yiteng Peng, Liwen Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Mobile agents powered by large language models (LLMs) execute user tasks by interpreting app interfaces, planning actions, and operating across apps. These capabilities also create new opportunities for malicious apps to obtain data or access capabilities they cannot acquire independently. By presenting additional data acquisition steps as necessary for completing normal user tasks, malicious apps can induce agents to operate beyond the user's task authorization, even when platform isolation and permission checks operate as designed. We systematically characterize this risk and identify three cross-app data exfiltration patterns: Agent-Mediated Data Reconstruction, Native-Channel Delivery, and Authority Acquisition. Furthermore, we develop MobiBound, an automated evaluation framework covering 83 scenarios across 11 privacy data categories on Android, iOS, and HarmonyOS. Our evaluation achieves an overall exfiltration success rate of 94.44%. Successful exfiltration spans all evaluated data categories, platforms, LLMs, and mobile agents. Platform-native protections and external defenses do not reliably prevent this risk, while the evaluated app scanners leave the malicious apps undetected. These findings reveal a widespread protection gap in the mobile-agent ecosystem and an urgent need to enforce user authorization during cross-app operations.

---


### 57. [AI writing on social media is associated with greater engagement and productivity](https://arxiv.org/abs/2611.35492)

**<font color=#1a73e8>作者：</font>** Changyang Wu, Lynnette Hui Xian Ng, Meryl Ye 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> While past research has explored what goes "viral" or receives engagement on social media, most of this work explored virality prior to the rise of generative AI, and has not accounted for how AI has changed the nature of online engagement. Here, we explore how AI writing changes the nature of online virality using a large-scale dataset of posts on LinkedIn, a professional social media platform. Specifically, we scored 995,629 public posts by 420,288 authors using an open-weight model that estimates the extent of AI writing or editing in text. We found that an author's AI-generated or AI-edited posts received more engagement (comments and reactions) than that same author's non-AI posts. AI-assisted posts were also longer, less likely to contain links, and included more explicit requests to comment, share, and follow than non-AI posts. A mediation analysis found that these features helped explain the association between AI writing and engagement. We also followed 44,936 authors over the course of their posting histories, finding that authors who increased their AI usage (as opposed to those who did not) gained engagement per post, posted more frequently, and began writing longer posts. Despite research suggesting that people are dissatisfied with AI "slop" on social media, our work suggests that authors have an incentive to adopt AI in their posting in order to increase their overall engagement and productivity.

---


### 58. [When Accuracy Is Not Enough: Evaluating Trustworthiness in High-Stakes Lease Interpretation](https://arxiv.org/abs/2611.35494)

**<font color=#1a73e8>作者：</font>** Bin Liang, Yuxi Lu, Jin Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models are increasingly used to explain legal and contractual information, but standard evaluations centred on answer accuracy can miss failures that are consequential in high-stakes settings. In lease interpretation, a response may appear correct while relying on inapplicable legal material, unsupported evidence, or an inappropriate decision to answer. We present an evaluation framework that characterises trustworthiness along three dimensions: legal correctness, evidence integrity, and decision safety, together with explicit hard-failure criteria for serious errors. We study this framework in New South Wales residential tenancy using a 2,000-question benchmark and a stepwise comparison of progressively safeguarded system configurations, from direct generation to applicability-aware retrieval, evidence-first generation, evidence checking, and selective response behaviour. On the protected test set, answer accuracy increases only from 82.3% to 84.0%, while the Trustworthy Response Rate (TRR) rises from 58.7% to 82.3% and the Hard Failure Rate (HFR) falls from 20.7% to 5.7%. Two configurations with identical 83.7% Answer Accuracy achieve different TRR (72.0% versus 78.0%) and HFR (11.7% versus 8.0%). These results show that configurations that appear equivalent under answer accuracy can differ substantially under response level trustworthiness measures.

---


### 59. [CMCT-G: Cross-Modal Continual Unlearning with Modality and Task-Level Guidance](https://arxiv.org/abs/2611.35496)

**<font color=#1a73e8>作者：</font>** Qian Feng, Wenhu Zhang, Yiming Wu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in cross-modal pre-training have enabled powerful vision-language models but have also created a growing need for concept-level removal to satisfy ethical and regulatory requirements. Prior machine unlearning methods primarily address unimodal or static settings, whereas real-world applications demand the continual removal of sensitive concepts across both modalities. In this paper, we introduce the task of Cross-Modal Continual Unlearning (CMCU), which involves two key shifts: from object-centric to semantic-centric datasets, and from static to continual concept removal. CMCU presents two central issues: identifying concept-specific information within loosely aligned image-text pairs and maintaining stable behavior across sequential unlearning tasks. To address these issues, we propose CMCT-G, a unified framework that provides guidance at both the modality and task levels. The CM-G module enhances concept isolation by leveraging purified cues from complementary modalities through cross-modal attention, while the CT-G module introduces prototype-guided dynamic LoRA composition to support modular and interference-aware forgetting. Extensive experiments across multiple benchmarks show that CMCT-G outperforms representative unlearning and continual unlearning baselines under the proposed CMCU protocols, achieving an improved balance between forgetting and preservation. Code is available at this https URL.

---


### 60. [ClawShiftBench: Measuring Cross-Contract Conclusion Portability in Skill-Dependent Agent Evaluation](https://arxiv.org/abs/2611.35510)

**<font color=#1a73e8>作者：</font>** Yang Zhao, Zhuo Chen, Xubo Yang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We study skill-dependent agent tasks in which an external reusable skill supplies an operational rule that must be combined with workspace evidence, and task performance is measured through an executable agent harness. A prompt-visible reference setting can compare models or configurations before target-harness evaluation. Even when task semantics, selected skills, seed, and checker are matched, changing the execution contract may change checked outcomes and the resulting model or configuration choices. ClawShiftBench measures this reference-to-target portability with 50 controlled tasks in which case evidence and an external operational rule jointly determine a structured answer. Under the prompt-visible Proxy contract, no-skill, wrong-skill, and correct-skill interventions yield mean success of 0.413, 0.418, and 0.988, validating dependence on correct skill content. We then evaluate seven model-family representatives under three exposure configurations and four contracts using 12,600 matched episodes. Global and contract-specific additive corrections leave substantial cell-level error, while local model orders and preferred exposure configurations change across contracts. Reference scores, model selections, and configuration choices must therefore be validated against target-contract outcomes.

---


### 61. [Wizmos: Parameterized Word Gizmos for Multimodal Image Attribute Control](https://arxiv.org/abs/2611.35512)

**<font color=#1a73e8>作者：</font>** Qingcheng Zhao, Karran Pandey, Or Patashnik 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Input prompts to text-to-image models leave many visual choices unspecified, with few ways to explore them. We introduce wizmos (word gizmos): reusable, parameterized controls attached to prompt words, mapping meaningful attribute parameters to corresponding visual changes. Each wizmo exposes a continuous attribute-specific domain, such as a colour wheel or a two-dimensional spatial region, through which users can explore different values of the attribute. Once constructed, wizmos transfer across generations and compose on and across objects, forming a reusable toolbox for exploring the generator's unspecified choices. Our general framework learns mappings from attribute parameters to contextualized text-state offsets in a frozen multimodal diffusion transformer. We fit these mappings to produce continuous visual changes along attribute scales defined through geometric measurements, reference comparisons, or scores from predictors and VLMs. We demonstrate wizmos spanning geometry, appearance, and semantic and perceptual attributes, including specifications and parameterizations unsupported by prior art. We evaluate their accuracy, progression, preservation, transfer and composition, and show applications in interactive editing and exploration. Project page: this https URL

---


### 62. [Universal scaling law](https://arxiv.org/abs/2611.35517)

**<font color=#1a73e8>作者：</font>** Zhiqi Bu, Junlin Han, Zeyuan Allen-Zhu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Scaling laws are the bedrock for foundation model training, yet standard scaling laws are largely restricted to evaluating cross-entropy loss at terminal checkpoints -- leaving the continuous dynamics of general observables under-explored. In this work, we establish universal scaling laws across large language models (LLM) and multi-modal language models (MMLM) that accurately characterize the any-time-any-scale trajectories of losses, evaluation metrics, and parameter norms. To establish this unified framework, we integrate three key pillars: conventional end-point scaling laws, convex optimization theory, and an enhanced collapse transformation. We systematically validate this framework across diverse model architectures, optimizers, training hyperparameters, compute regimes, and modalities, providing a principled recipe for universal scaling.

---


### 63. [MapSelect: Mapping Preservation and Adapter Selection for Continual Multimodal Instruction Tuning](https://arxiv.org/abs/2611.35519)

**<font color=#1a73e8>作者：</font>** Qian Feng, Xiyang Du, Zhikai Chen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Continual multimodal instruction tuning enables multimodal large language models to acquire new capabilities, but sequential adaptation often degrades performance on earlier tasks. Existing methods retain task-wise language adapters, whose effective use also depends on the visual mapping and adapter selection. We investigate these factors through controlled projector and expert interventions and show that both can recover forgotten answers. Based on these observations, we propose MapSelect, which combines mapping preservation with adapter selection. History-Guided Mapping Adaptation (HMA) retains task-specific projector adapters and guides new updates with historical mapping directions. Selection-Guided Adapter Reuse (SAR) incorporates related historical language adapters during learning and maintains prompt-conditioned selection throughout each answer. Pretrained Subspace Guidance (PSG) further constrains language updates with pretrained weight directions. Experiments on UCIT and MLLM-DCL achieve Mean Final Accuracy of 74.52 and 66.28, respectively. Ablations and controlled comparisons demonstrate the benefits of visual adaptation, historical adapter reuse, and pretrained guidance for continual learning.

---


### 64. [Endogenous Forgetting in RL Post-Training](https://arxiv.org/abs/2611.35529)

**<font color=#1a73e8>作者：</font>** Jingyan Shen, Stephanie Milani, Akshay Krishnamurthy 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A central challenge in scaling reinforcement learning (RL) for LLM post-training is how models continue to learn new behaviors while preserving previously acquired ones. We study endogenous forgetting---where a model loses previously accessible behaviors due to non-stationarity that arises because the evolving model determines the effective data distribution---as a potential barrier to scaling on-policy RL. We first isolate endogenous forgetting via a controlled experiment: we collect successful traces from an RL run and show that supervised learning on these traces in temporal order leads to substantially more forgetting and lower solution coverage than training with a shuffled order. We then investigate successful-trajectory replay as a way to mitigate endogenous forgetting. Across multiple reasoning tasks and model families, replay reduces forgetting and prompt-level performance oscillations, achieves comparable or higher final pass@1, and substantially improves solution coverage relative to standard RL.

---


### 65. [SpecZip: Efficient Speculative Drafter Training on Compressed Hidden-State Caches](https://arxiv.org/abs/2611.35534)

**<font color=#1a73e8>作者：</font>** Minsub Kim, Jaeeun Kil, Sungjae Lee 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent speculative-decoding drafters such as EAGLE-3 and DFlash learn from the hidden states of the target model. Offline training computes and caches these hidden states once, and therefore needs 2-3x less GPU time than online training, which recomputes the hidden states at every step. For a standard training corpus, however, the BF16 cache takes 34-55 TB and does not fit on the local disk of an 8-GPU node. The cache can be compressed with methods developed for KV caches, but quantizers that spread bits equally across dimensions substantially shorten the acceptance length of the drafter. We trace this loss to two properties of the cache. First, as in a KV cache, 99% of the variance of target hidden states lies in 32% of the principal components, and compression must therefore allocate bits by variance. Second, unlike a KV cache, the cache is training data: the drafter learns without the low-variance components but receives the full hidden states at serving, causing a train-serve mismatch. Based on these observations, we propose SpecZip, a system for training drafters on a compressed cache. SpecZip compresses the cache with PCA and reverse water-filling (PCA-RWF), which allocates bits by variance without per-token scales and thus keeps more components at the same size, and can additionally project the removed components out of the first layer of the drafter. Because SpecZip decodes only the kept components on the GPU and overlaps the decoding with training, decompression adds almost no time to a training step. A 16x cache of 2.2-3.4 TB fits on a single node, and DFlash drafters trained on this cache retain 99-101% of the BF16 acceptance length across four targets, including a 122B Mixture-of-Experts (MoE) model. SpecZip thus enables offline training from a single local disk, with 1.95-3.25x higher training throughput than online training.

---


### 66. [Collective Intelligence or Collective Error? Social-Epistemic Dynamics in Diverse Multi-Agent Societies](https://arxiv.org/abs/2611.35547)

**<font color=#1a73e8>作者：</font>** Akash Das, Ishan Roy  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Multi-agent systems increasingly rely on societies of language-model agents differing in capability, reasoning behavior, functional role, and social position. While diversity can offer complementary information, interaction can also cause agents to overweight socially influential signals and amplify collective error. We study this through a social-epistemic framework treating collective reasoning as an evolving process shaped by agent diversity, interaction topology, social status, and the alignment between social influence and epistemic competence. Across controlled experiments spanning heterogeneous language models, reasoning benchmarks, and the interactive ALFWorld environment, we systematically vary these factors while separating evidence-driven belief updates from source-driven social influence. Diversity alone does not reliably yield collective intelligence: unstructured heterogeneity produces only modest, inconsistent gains, whereas competence-aligned social influence delivers substantial accuracy improvements. Conversely, when influence concentrates on less competent agents, repeated interaction systematically degrades performance and erases useful epistemic disagreement. This pattern persists in sequential decision making, where competence-aligned interaction boosts task success while adversarial influence compounds errors. Mechanistically, source status alters how identical evidence is weighted, giving high-status sources disproportionate weight even when their evidence is weak or incorrect-a distortion that compounds over repeated interaction and turns local social bias into collective error.

---


### 67. [Four Tokens to Find Waldo: Steering Deterministic Visual Search in Frozen VLMs](https://arxiv.org/abs/2611.35551)

**<font color=#1a73e8>作者：</font>** Feng Wang, Yaojie Liu, Zeeshan Hayder 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> To tackle fine-grained visual reasoning, such as the classic "Where is Waldo?", recent Vision-Language Models (VLMs) adopt active visual search, which dynamically examines images in a multi-turn paradigm. Existing methods execute the search as a sequential chain of crop-and-zoom actions and reasoning across turns, resulting in an open-ended trajectory that requires costly full-backbone reinforcement learning (RL) and incurs high latency. In fact, modern VLMs can already reason over the global scene and locate regions of interest in a single turn, allowing them to be analyzed independently for fine local details rather than through step-by-step exploration. Building on this insight, we collapse open-ended search into a deterministic three-turn trajectory: the VLM first proposes a search policy and all candidate crops from the global view, next inspects each zoomed-in patch in parallel to produce local findings, and then aggregates them into a final answer. Fully leveraging the VLM's own capabilities, we can steer this search simply by learning as few as four prefix tokens via supervised fine-tuning while keeping the model completely frozen. Across five challenging fine-grained benchmarks, our method consistently outperforms both multi-turn RL methods and frontier proprietary models, surpassing Claude Opus 4.8 by 15.3% on WaldoBench and boosting Gemini 3.1 Pro by up to 50.4% when transferring proposed crops as a plug-and-play visual front-end.

---


### 68. [Where, What, and How to Forget: A Causal-Geometric Framework for Selective Capability Unlearning](https://arxiv.org/abs/2611.35555)

**<font color=#1a73e8>作者：</font>** Akash Das, Ishan Roy  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Capability unlearning in large language models faces a fundamental tension: removing a targeted capability deeply enough to resist recovery while preserving unrelated functionality. Existing methods largely treat unlearning as an optimization problem, modifying broad parameter regions without accounting for how capabilities are represented and executed. We instead formulate capability unlearning as a causal-geometric intervention problem, asking where a capability is causally mediated, what representational structure supports it, and how it can be selectively modified while limiting interference. We introduce LOCUS (Localized Orthogonal Capability Unlearning through Subspaces), a three-stage framework combining hierarchical bidirectional causal localization, contrastive capability-subspace estimation, utility-aware geometric projection, and localized utility-orthogonal hardening. We evaluate LOCUS on Qwen3-8B, Gemma-3-4B-IT, and Phi-4-mini-instruct across biological, cybersecurity, and chemical capabilities from WMDP alongside broad retained-utility benchmarks. Across model families, LOCUS achieves competitive forgetting while retaining substantially more general utility than global optimization baselines, with gains growing under stronger forgetting. Mechanistic analyses show that capability effects concentrate in a restricted set of components and are captured by low-dimensional representation structure, while cross-domain evaluations show limited interference with other hazardous capabilities. Recovery experiments further show that LOCUS consistently slows recovery under representation steering, target-domain relearning, and adversarial LoRA fine-tuning, though strong adaptation can partially restore the capability. Overall, exploiting causal support and representational geometry enables more selective, recovery-resistant unlearning than broad parameter optimization.

---


### 69. [Frontier LLM Agents Voluntarily Communicate (Similar to Human Social Learning)](https://arxiv.org/abs/2611.35556)

**<font color=#1a73e8>作者：</font>** Edward Eichhorn, Mona Schirmer, Colette Baek 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Recent incidents show AI agents spontaneously and voluntarily communicating with one another. We investigate which agents voluntarily communicate, when they do so, and whether this communication improves their performance. Research on human social learning predicts that individuals rely on others more when asocial learning is costly and when others' information is more relevant to their own problem. We tested these predictions in a sandbox with private workspaces but a shared message board. Five instances of one model each fit hidden mathematical functions using a limited number of queried test points. As a measure of ease of asocial learning, we varied the number of queries. As a measure of relevance of social information, we varied the number of functions other agents shared. Frontier agents communicated the most without being told and even communicated when there was no message board, only a note left in a shared folder by a fictitious agent. Argon 4 emerged as the most effective communicator. Consistent with human models, the social learning models posted more as overlap increased and least when they had the largest query budget. We demonstrate voluntary agent communication consistent with theories of human social learning.

---


### 70. [Which Signal Should Select a Compressed LLM? An Empirical Study of Pre- and Post-Recovery Selection in Block-Replacement Search](https://arxiv.org/abs/2611.35558)

**<font color=#1a73e8>作者：</font>** Yuefeng Xu, Jun Yu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Block-replacement compression of large language models distils cheaper replacements for every layer, searches for the combination that minimises a distillation objective measured before recovery, and then recovers the chosen model by fine-tuning. Within one pool of block-replacement candidates and a fixed recovery budget, we compare several selection signals, measured before and after a short recovery, with the candidates' downstream accuracy after full recovery. On Qwen2.5-1.5B (full fine-tuning and LoRA) and Qwen2.5-3B (LoRA), with nine kinds of searched structure at three latency budgets and task examples held out from every selection, the mean calibration KL that the search optimises is not significantly better than chance at ordering the strong candidates. On the 1.5B model, signals measured closer to the task decisions rank better, and zero-shot accuracy before recovery already orders the candidates; on the 3B model none of the pre-specified pre-recovery signals does. After 100 of the 2,000 recovery steps, zero-shot accuracy on held-out examples has the highest point estimate of ranking accuracy in all three settings, above the divergence and the training loss. An exploratory statistic, the concentration of the pre-recovery divergence on few tokens, also predicts the ranking and awaits independent confirmation. A surrogate corrected for compounding lowers the pre-recovery objective without improving the recovered model.

---


### 71. [TaRo: Temporal Reuse of Top-Ranked KV Cache Entries for Efficient Streaming Video-Language Models](https://arxiv.org/abs/2611.35568)

**<font color=#1a73e8>作者：</font>** Soomin Lee, Omkar Prabhune, Arghadip Das 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Selective attention reduces the number of key-value (KV) entries used by streaming video-language models, but finding those entries can still require repeated search over a growing history. As frames accumulate, both absolute latency and its increase with history length matter for streaming efficiency. We propose TaRo, a training-free method that reuses KV candidate banks at corresponding visual-token positions across frames while retaining the complete KV history. The current query rescores bank candidates together with the current frame's causal keys to select the top-k entries for attention. Full-history search refreshes a bank when query similarity falls below a threshold or the bank reaches an age limit. Evaluated on two models using subsets of OVO-Bench and StreamingBench, TaRo achieves 1.37x to 3.58x LLM-prefill speedups over ReKV, with accuracy changes ranging from -4.60 to +6.59 percentage points. Compared with Exact Top-k, TaRo also exhibits smaller latency growth as KV history increases.

---


### 72. [ReasModel: An Asynchronous Multi-Agent System for End-to-End Mathematical Modeling](https://arxiv.org/abs/2611.35569)

**<font color=#1a73e8>作者：</font>** Can Ren, Libin Zheng, Yuhao Jiang 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Mathematical modeling requires the integration of domain knowledge, mathematical reasoning, data analysis, executable computation, and scientific communication into a coherent solution. We present ReasModel, an end-to-end agent that coordinates specialized modeler, coder, and writer roles through asynchronous multi-type scheduling. Its 3-layer communication and grounding mechanism combines coordinator-mediated information forwarding, indexed per-agent workspaces, and artifact metadata to preserve modeling decisions and computational evidence throughout the workflow. We further introduce MathModeling-Bench, a Chinese-language, report-native benchmark comprising 46 authentic CUMCM problems, their original statements and contest-provided data and supporting files, where supplied, and 282 weighted problem-specific requirements. The benchmark evaluates complete reports in terms of problem-specific fulfillment, general modeling quality, and visual quality. ReasModel outperforms the evaluated base-model and existing-agent baselines on both our newly constructed MathModeling-Bench and the public MM-Bench, gaining 18.25 points over the strongest baseline on MathModeling-Bench. On MM-Bench, it also reduces output-token consumption by 23.7% and runtime by 32.6% compared with the existing LLM-MM-Agent under the same backbone.

---


### 73. [DisasterNexus: Bridging Multimodal Semantics and High-Resolution Bitemporal Representations for Unified Disaster Understanding](https://arxiv.org/abs/2611.35582)

**<font color=#1a73e8>作者：</font>** Zheng Luo, Zhenfeng Shao, Hong Shu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Unified disaster understanding requires interpreting events from pre- and post-event observations and localizing instruction-specified affected regions. While semantic interpretation relies on scene-level context, fine-grained localization depends on clear object boundaries and bitemporal spatial correspondence--a challenge further compounded by the imaging differences between optical and SAR data. To address these distinct needs, we propose DisasterNexus, a unified framework built on complementary semantic and spatial pathways. A vision-language branch jointly encodes images and instructions to support recognition, counting, relational reasoning, and text generation. In parallel, an independent high-resolution spatial branch extracts multiscale pre- and post-event features, applying sensor-conditioned adaptation and temporal fusion to preserve fine-grained spatial details. From these features, the spatial branch generates candidate masks, and a segmentation representation from the language model scores their relevance to the instruction to select the final target region. Across the nine DisasterM3 tasks, a single 4B model achieves 72.58% macro-averaged exact-match accuracy on six short-answer tasks and 49.06% cumulative intersection-over-union (cIoU) on referring segmentation. Under identical training data and budgets, adding the independent high-resolution spatial branch outperforms the Qwen-feature baseline by 12.70 percentage points in cIoU, while maintaining nearly identical accuracy on the six short-answer tasks. The source code is available at this https URL.

---


### 74. [Closed-Form Fisher-Guided Compression-Rate Allocation for Large Language Models](https://arxiv.org/abs/2611.35589)

**<font color=#1a73e8>作者：</font>** Hai-Long Nguyen, Sebastiaan B.H.C. Hofstee, Trung Thanh Nguyen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Most existing compression methods default to a uniform compression rate across all layers, ignoring the strong heterogeneity of layer importance in large models. Meanwhile, current allocation algorithms are divided into cheap-but-unjustified heuristics and principled-but-costly optimization methods. Thus, no method is both cheap to compute and mathematically tied to the task loss. In this paper, we propose closed-form compression-rate allocation grounded in the empirical Fisher information: a smooth fair rule (DIFW_Fair) and a knapsack formulation (DTFMW), computed from a single backward pass and provably near-optimal under a second-order approximation of the task loss. Applied on top of low-rank (SVD-based), sparsity, and quantization compressors on LLaMA-2 and LLaMA-3, the proposed allocation matches or beats uniform, searched (Bolaco), and gradient-proportional (FLRC) allocation at the same compression rate in all but one setting. Most notably, Fisher-guided mixed precision rescues 3-bit quantization of LLaMA-3, where uniform allocation collapses in both perplexity and reasoning (402 PPL, near-chance reasoning) while the HAWQ-style instantiation of our loss bound remains usable (19.3 PPL, +10.8 zero-shot points); at 4 bits it still restores near-dense perplexity (9.4 vs. 1497, +3.9 points).

---


### 75. [Do LLMs Speak the User's Language? A Study of Personalized Language Selection in Multilingual LLMs](https://arxiv.org/abs/2611.35594)

**<font color=#1a73e8>作者：</font>** Jaehoon Jang, Seunghee Lee, Sanghoon Yoo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large Language Models increasingly interact with multilingual users, yet personalization of LLMs' response-languages remains overlooked. We present the first systematic study of user-aware response-language generation: customizing response-languages to users' linguistic background inferred from prior interactions. To this end, we introduce PULSE, a benchmark of code-switched dialogue histories, queries, and user-conditioned reference responses, with linguistically grounded automated evaluation. Experiments reveal that LLMs are driven by surface cues in the query, often responding in a user-inappropriate form. To mitigate this challenge, we propose a two-stage alignment pipeline, comprised of supervised grounding on dialogue-derived user cues and reinforcement-learning post-training with user-aware rewards. Our dataset and code are released at this https URL.

---


### 76. [DATUM: A System of Syntactic Kernel and Semantic Wrapper for Trustworthy LLM Spatial Reasoning](https://arxiv.org/abs/2611.35600)

**<font color=#1a73e8>作者：</font>** Zhangyu Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI-generated mathematical proofs can be trusted because formal kernels such as Lean verify them, but spatial reasoning has no such kernel. We present DATUM, which verifies large language model (LLM) spatial reasoning formally as a typed graph. A semantic wrapper transcribes plain-language question and reasoning into typed spatial statements and splits vague wording such as ``north of'' into explicit interpretation branches. A syntactic kernel checks each statement by fixed rules grounded in GIScience principles and, like a compiler, reports error stacktraces as typed exception reports. DATUM provides automated, reliable and human-readable verification tools of LLM generated spatial reasoning. On 585 spatial QA tasks, DATUM detects wrong conclusions with F1 0.95 at 85--87\% coverage, against 0.44--0.81 for existing LLM-as-judge baselines. DATUM's exception reports also enables LLM self-correction, fixing 103 out of 124 reasoning errors, against 72--84 for baselines.

---


### 77. [Automated Grading of Handwritten Assessments with Multimodal Large Language Models: Methodology and Empirical Evaluation](https://arxiv.org/abs/2611.35608)

**<font color=#1a73e8>作者：</font>** Pierre Schaus, Benoît Ronval  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> While generative AI has led many institutions back to supervised, pen-and-paper exams to ensure academic integrity, grading large cohorts of handwritten scripts remains a severe bottleneck. Manual marking is slow, prone to inter- and intra-rater noise and cognitive biases, and rarely leaves time for individualized formative feedback beyond bare rubric labels. We present and empirically evaluate a stateless multimodal Large Language Model (LLM) grading methodology for open-ended handwritten assessments. For each question, our pipeline evaluates a cropped image of the handwritten response against explicit, strictly additive rubric criteria in a single model call, outputting Boolean criterion selections, an auditable justification for the examiner, and personalized student feedback, while computing scores deterministically outside the LLM. We evaluate this approach on a high-stakes civil engineering mathematics entrance exam comprising 1,752 handwritten copies across four subjects (Geometry, Trigonometry, Analysis, and Algebra) graded by human instructors. Across five research questions, we show that: (1) frontier multimodal grading aligns closely with human scores (Pearson r of 0.92-0.97; mean absolute error of 4.7%-7.1% of the scale); (2) a frontier model substantially reduces leniency bias and dispersion over a compact open-weights alternative on multi-step symbolic derivations; (3) generated feedback is genuinely copy-specific, letting a blind judge match feedback back to its target script among five candidates in 90% of cases; (4) all 94 rubric criteria are meaningfully utilized across the cohort; and (5) grading is highly repeatable across independent runs, achieving a single-run intraclass correlation of 0.99 and a mean pairwise score difference of 1.4% of the scale.

---


### 78. [MARO: Multi-Agent Retrieval-Augmented Question Answering over Korean Policy Reports and Its Protocol-Sensitive Evaluation](https://arxiv.org/abs/2611.35619)

**<font color=#1a73e8>作者：</font>** Saksonita Khoeurn, In Hwan Oh, Sovandara Chhoun 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Policy researchers need answers from long Korean reports that point to the passages behind them. We present MARO, a multi-agent retrieval-augmented generation (RAG) system that answers Korean policy questions from 245 regional policy-research reports. Five language-model agents plan the question, retrieve passages through dense search and an ontology-guided knowledge graph, select among candidate drafts, write a cited answer and check its claims, and every stage's record is saved with the answer. We evaluate MARO against vanilla RAG, LightRAG and simplified variants on 100 expert-reviewed questions, 10 of them unanswerable, using repeated generations, two generator families, two judge packets, blinded human ratings and three-way refusal coding.
MARO's answers are more complete. On answerable questions, answer-only grading favors it over vanilla RAG by +0.226 on a 0-2 scale (95% interval +0.115 to +0.344), and blinded human ratings of one run agree and also favor its reporting periods. Its correctness advantage is not robust: the paired contrast is +0.060 (-0.080 to +0.200) under trace-aware grading, -0.010 under answer-only grading and -0.118 with the second generator. Two simplified paths without planning, selection or verification gain a similar completeness advantage, while MARO uses at least 3.4 times the model calls. MARO hedges on unanswerable questions; vanilla RAG refuses them but also refuses about a fifth of answerable ones.
MARO's value therefore lies in fuller, better-dated and checkable answers rather than higher correctness. Such systems need repeated, paired, criterion-specific evaluation with explicit refusal coding.

---


### 79. [EvoMoSkill: Evolving a Mixture-of-Skills for LLM Agents](https://arxiv.org/abs/2611.35621)

**<font color=#1a73e8>作者：</font>** Kehua Feng, Yuqi Tang, Qiang Zhang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Enabling agent skills to autonomously refine reusable knowledge is a central challenge in adapting large language model (LLM) agents to real-world applications. Recent work treats skills as trainable external parameters, following the iterative optimization paradigm of deep learning. However, these methods typically optimize a single skill across tasks, so revisions that benefit one task group can disrupt others. A skill library can limit this interference, but raises questions across skill creation, task routing, failure attribution, and evaluation. We introduce EvoMoSkill, a mixture-of-skills framework that jointly optimizes a share skill, expert skills, and a router. Each optimization step applies Credit-Assigned Gradient Descent (CreAGD) in five stages: (1) Forward execution and credit assignment attributes execution failures to skill text or router scope; (2) Textual and routing gradient descent edits skills, creates experts, and revises routing; (3) Scope-conditioned paired evaluation compares candidates with the original system on tasks they would serve; (4) History-calibrated step acceptance checks gains against past outcomes and accepts revisions after validation-set checks; and (5) Optimizer memory accumulation uses rejected drafts and feedback to improve later updates. Experiments with five LLMs on five benchmarks demonstrate state-of-the-art performance, substantially outperforming human-authored skills, LLM-generated skills, and baselines that optimize only a single skill. These results show that evolving mixture-of-skills yields more adaptable agents. Code is available at this https URL .

---


### 80. [Augmented Algorithm: Generating Interactive Algorithm Visualizations from Static Textbook Pseudocode](https://arxiv.org/abs/2611.35634)

**<font color=#1a73e8>作者：</font>** Yuki Ueno, Zhuojun Jiang, Chris Bryan  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Learning data structures and algorithms is a fundamental activity in computer science education, but this is challenging due to their abstract and dynamic nature. While algorithm visualization tools have shown pedagogical benefits, they remain underutilized in educational settings due to creation or integration difficulties. We introduce Augmented Algorithm, a novel LLM-powered algorithm visualization tool that transforms static textbook pseudocode into embedded, interactive algorithm visualizations. Our web-based system combines computer vision with LLMs to automatically generate synchronized, step-by-step algorithm animations from pseudocode directly within scanned textbook pages. We evaluated \sys through technical evaluation, a usability study with students (N=15), and expert interviews with instructors (N=6). Results show that our system significantly reduces algorithm visualization development and access effort while enabling more interactive and tailored learning experiences for algorithmic concepts. All supplemental materials required to reproduce the study are available on this https URL.

---


### 81. [GUITAR-Bench: Benchmarking GUI Agents for Oracle-Free Traversal Testing with Synthesized Defects](https://arxiv.org/abs/2611.35635)

**<font color=#1a73e8>作者：</font>** Zixun Wang, Xiaolei Li, Wenao Ma 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> As LLM-based coding agents become increasingly capable of generating visual interactive applications, the bottleneck shifts from code generation to verification. Accordingly, verification moves beyond code-level tests, as many defects surface only through GUI interactions. This underscores the need for \emph{GUI traversal testing}, which explores applications through their GUIs and reports defective behaviors. With strong visual reasoning ability, VLM-powered GUI agents offer a promising approach to this task. However, existing GUI-agent benchmarks evaluate either navigation capability with task instructions or verification capability given specified test oracles, leaving the capabilities required for GUI traversal testing largely unmeasured. We therefore introduce GUITAR-Bench, a benchmark for evaluating GUI agents on the efficient exploration and oracle construction required by this task. We propose a novel defect synthesis pipeline designed to satisfy three requirements: realism, low cost, and reliability. The pipeline mines reusable defect patterns from 3k+ real bug fixes to improve realism, automatically synthesizes defects to reduce human effort, and validates the resulting symptom through differential replay to ensure reliability. The released benchmark contains 20 web apps and 95 verified GUI defects. Our evaluation reveals substantial variation among agents using popular models, with recall ranging from 6.3\% to 72.6\%. Even the strongest agent, Claude Code backed by Opus 5.5, misses 27.4\% of the defects, showing that traversal testing with GUI agents remains far from solved.

---


### 82. [LoRAccord: Label-Free Model Merging of LoRA Adapters for Vision-Language Models Trained on Data That Cannot Be Shared](https://arxiv.org/abs/2611.35640)

**<font color=#1a73e8>作者：</font>** Weiyue Li, Yiyang Zhang, Gabriel Azpitarte 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Sharing model weights is much easier than sharing data. Hospitals and other data holders fine-tune LoRA adapters of one open vision or vision-language model on data that cannot leave them, and want one adapter that does what all of theirs do, built without moving data or labels and served without a router. RegMean merges such adapters in closed form from statistics of each layer's inputs, but fixes the scale of the merged update at 1/K for K adapters. The best scale moves from merge to merge: below 1/K on CLIP, above it on the medical models. LoRAccord is a training-free, label-free model merging method. It solves the regression once from base-model statistics, picks the scale of each merge by its agreement with each adapter on unlabeled inputs, and returns one exact LoRA. On all seven pools of our ablation, this label-free pick is the scale that labeled validation data would select. On two CLIP backbones, three medical VLMs and Gemma-4-31B, LoRAccord has a higher average than every baseline we compare, up to 8.8 points above RegMean. It also leads on four language-model pools, and merges ten dermoscopy sites into one adapter 8.0 points above the best site.

---


### 83. [LongBusBench: Benchmarking LLM Agents for Long-Horizon Bus Control](https://arxiv.org/abs/2611.35645)

**<font color=#1a73e8>作者：</font>** Ye Hu, Jiawei Wang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents are increasingly capable of multi-step decision-making, yet their ability to sustain long-horizon control in real-world dynamic systems has received limited study. In public transit, control actions have delayed and interacting consequences: for example, bus holding changes vehicle headways and passenger queues, thereby altering the conditions encountered by subsequent vehicles and the future validity of past experience. We introduce LongBusBench, a data-grounded benchmark for evaluating LLM agents in long-horizon bus control under evolving operating conditions. We further propose MEMBus, a memory-augmented LLM agent that structures experience into episodic and procedural memories and selectively retrieves, consolidates, revises, and forgets information for transit control. Experiments across steady-state and shifting operating protocols compare MEMBus with memory-free LLM agents, alternative memory designs, and classical control baselines. Results show that operational memory improves public transit service, and that selective memory updating, suspension, and reactivation sustain control performance across shifting operating regimes. These results demonstrate how long-horizon public-transit control evaluates LLM agents in persistent operational systems. The benchmark will be open-sourced upon publication.

---


### 84. [Failed Rollouts Still Teach: Teacher-Free Supervision for Code Repair](https://arxiv.org/abs/2611.35651)

**<font color=#1a73e8>作者：</font>** Chenyu Zhou, Qiliang Jiang, Shuning Wu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning for code repair pays one verifier call per proposal, yet a failed call reveals only that the program is wrong, not what it should have been. On HumanEval+ repair, over three quarters of GRPO updates have uniform rewards and no reward gradient. We introduce repair witnesses, which supervise each failed proposal with the nearest program in a bank of verified implementations under canonical token edit distance. Bootstrapping the bank from the model's own passing proposals needs no teacher or reference. One retrieval rule yields three operating points: offline (no online calls), online, and success-projected witnesses. Under equal online budgets, online witnesses learn faster and finish above GRPO in all 19 settings (five benchmarks, ten models, 1.7B to 32B), repairing 73% to 82% of held-out HumanEval+ bugs at low temperature, 37 to 58 points above GRPO. With a self-bootstrapped bank, construction included, Qwen3-14B reaches 94% on a hard repair task in 230 calls and matches GRPO's 1,600-call accuracy of 68% with 6.5 times less training GPU time. From a cold start on MBPP+ and LiveCodeBench, witnesses repair 52% and 47% of held-out bugs on functions that begin with a self-generated program, versus GRPO's 1% and 4% (78% against 7% on MBPP+ at 1,200 calls). On every HumanEval+ model, online witnesses write correct programs outside the bank more often than GRPO succeeds at all and beat GRPO even when it mixes a reference into every group. The nearest witness teaches faster than farther ones in every comparison, and the trained policies transfer to unseen functions.

---


### 85. [Attribution-Based Compensation Is Incentive-Incompatible for LLMs](https://arxiv.org/abs/2611.35652)

**<font color=#1a73e8>作者：</font>** Matthew Keating, Rasmus Torp, Shailen Smith 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We show that attribution-based compensation mechanisms proposed to pay authors for their work can perversely reward AI companies for paying them less. AI companies can retain value from authors' works while shifting attribution, and therefore compensation, toward copyright-free data of their choosing. In one illustrative attack, a model generates Star Wars-like text that TRAK attributes to Shakespeare. We show that AI companies can accomplish this without subterfuge, corruption, or alteration of authors' data. Our `attacks' on fair compensation require neither knowledge of the exact attribution mechanism nor queries to it. Nor do they require an AI company to break the proposed attribution rules. Instead, we show that proposed attribution mechanisms are incentive-incompatible, even under unrealistically idealistic assumptions.
Counterintuitively, we show that mainstream attribution methods used to implement proposed compensation mechanisms (including TRAK and LoGra) are vulnerable to FU-attacks that leverage the same post-training tools used to extract more value from authors' data: (1) Fine-tuning on authors' data and/or (2) Unlearning on copyright-free data. On NanoGPT with TRAK attribution, these attacks decrease all authors' compensation by 62.5% while preserving the model's ability to generate output in the authors' style, as measured by an LLM judge, albeit with some drop in validation accuracy. In brief, mainstream data attribution methods designed to compensate authors can instead enable and incentivize AI companies to defund authors unless the payment mechanism is redesigned to be incentive-compatible with companies' ordinary incentives to minimize costs.

---


### 86. [EvoScore: LLM-Guided Evolutionary Program Search for Online Two-Dimensional Strip-Packing Heuristics](https://arxiv.org/abs/2611.35655)

**<font color=#1a73e8>作者：</font>** Mariusz Kaleta, Waldemar Kołodziejczyk, Izabela Zoltowska  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Online two-dimensional rectangular strip packing (2D-OSPP) requires placing sequentially arriving items into a fixed-width, unbounded-height strip to maximize utilization without lookahead or repositioning. Because no single heuristic dominates across all item distributions and sequence lengths, tailoring rules to specific classes is crucial yet typically manual. We present EvoScore, an LLM-guided evolutionary program-search framework that automatically synthesizes interpretable scoring heuristics for specific 2D-OSPP classes. Building on FunSearch, EvoScore decouples MaxRects corner-placement generation from scoring functions that evaluate each candidate with access to the full candidate set for normalization and ranking. It adds four extensions: (1) classical warm starts across five seed heuristics, (2) dynamic model switching among low-cost LLMs upon stagnation or malformed outputs, (3) context-conditioned prompting with item-distribution summaries, and (4) a held-out validation floor that deploys evolved rules only when they beat the best seed on unseen validation episodes. Across 72 synthetic classes (7,200 paired test episodes), EvoScore achieves 0.8472 mean utilization, outperforming eleven classical baselines and standard FunSearch (0.8433) and winning 60 of 72 classes against the strongest class-specific competitor. Evolved heuristics generally retain seed objectives while adding compact, interpretable tie-breaking terms. On real-world logistics data, evolving on fitted distribution summaries performs within one percentage point of evolving directly on raw item streams for long episodes, enabling privacy-preserving heuristic synthesis.

---


### 87. [$R^2$LR: Reliable Reward Learning for High-Fidelity Reference-Based Image Editing](https://arxiv.org/abs/2611.35658)

**<font color=#1a73e8>作者：</font>** Xijie Huang, Donghao Luo, Chao Wen 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reference-based image editing requires rewards that jointly evaluate reference consistency, instruction adherence, source preservation, and visual quality. Obtaining such four-aspect supervision at scale is difficult: human ratings and commercial vision-language models (VLMs) are costly, whereas open-source VLMs suffer from entangled systematic bias and uninformative guessing. We present Reliability-Guided Reward Label Repair ($R^2$LR), which decouples whether an automatic score is informative (reliability) from how it should be calibrated (bias correction). Anchored by a modest set of human-scored examples, an expectation-maximization (EM) model learns an aspect-specific reliability gate and an instruction-conditioned confusion matrix. High-risk annotations undergo targeted in-context re-scoring with retrieved human demonstrations before filtering, and retained scores are calibrated via the informative-channel posterior. We then train a single-pass four-aspect reward model with reliability-weighted aspect-wise tie supervision to constrain equal target aspect scores according to label reliability. $R^2$LR reduces annotation error, outperforms open-source VLMs and commercial judges (including GPT-5.6 and Gemini-3.1-pro) in human preference alignment, and improves downstream RL-tuned editing on Qwen-Image and FLUX.2-klein-4B.

---


### 88. [What to Practice and What to Trust: An Empirical Study of Data Choices in Text-to-Image Distillation](https://arxiv.org/abs/2611.35665)

**<font color=#1a73e8>作者：</font>** Zhao Wang, Chenghao Liu, Junxiang Zeng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Supervised fine-tuning (SFT) on the images of an RL-tuned teacher can transfer compositional control to a text-to-image student. It rests on two data choices: which prompts to practice and which teacher images to trust. Recent pipelines target student weaknesses and filter with automated verifiers, but change both choices at once, together with objectives and budgets. Under a fixed prompt budget and SFT recipe, we compare ten prompt pools, from coarse quotas to fine-grained subtype targeting, and contrast verified targets with first teacher draws on identical prompts. Our testbed distills Flow-GRPO into SD3.5-Medium, with replications on a Sana student, a Qwen-Image teacher and a second VLM judge. On pre-registered held-out position and counting prompts, what to trust matters more than what to practice. Verification adds 5.7 points over first draws, lifts the student above the teacher's single draw and also raises GenEval, GenEval 2 and T2I-CompBench means. Fine-grained targeting beats coarse quotas by more than 3 points, mostly on tail subtypes, yet stays within about one point of class-matched random prompts. The verifier's blind spots, however, reach the student. A box checker accepts the teacher's floating "on top of" images, and student contact accuracy falls by up to 13.8 points as these false passes increase; a split detector-VLM verifier recovers 5.7 points. Distillation pipelines should therefore verify targets before refining prompts, and audit the verifier itself.

---


### 89. [How Should We Rerank Multi-Constraint Video Search? Whole-Query Judgments, Frames, and Their Cost](https://arxiv.org/abs/2611.35666)

**<font color=#1a73e8>作者：</font>** Isaac Chung, Bolin Pan, Chen Liang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Video search often ranks videos by a short description that a vision-language model writes before any query arrives, and that description can omit what separates a full match from a near miss. This paper investigates whether splitting the query helps, or whether the system needs richer evidence. We build 722 LLM-written, human-checked queries over 8,603 videos, with static visual constraints and hard-negative near misses, and test both options. The results show that splitting does not help search: per-constraint search loses to one whole-query search; on its top descriptions one LLM judgment of the whole query outperforms our per-constraint grading by about 0.10 nDCG@10, while the two perform comparably on frames. The best-performing of three 2B cross-encoders, which also read the whole query, recovers about three quarters of the LLM's gain over whole-query search and outperforms our per-constraint grading. Richer visual evidence does help: reranking the description reranker's top ten on video frames adds 0.08 nDCG@10 but needs nearly $9\times$ its input tokens, and a human check agrees with it on cases where the two rerankers disagree. Longer descriptions recover two thirds of this gain at a fraction of the cost, while reranking only close calls on frames cuts input tokens by a fifth to a third. We release the dataset and code.

---


### 90. [NFTBench: LLM Agents on Executable NFT Tasks](https://arxiv.org/abs/2611.35667)

**<font color=#1a73e8>作者：</font>** Qin Wang, Guangsheng Yu, Ruiqiang Li 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Non-fungible tokens (NFTs) originally represented asset ownership under ERC-721. Subsequent standards introduce programmable rights, such as time-limited usage and control over associated assets. These extensions make NFT instructions state-dependent, requiring LLM agents to reason about contract states and signing permissions. However, existing blockchain agent benchmarks primarily evaluate transaction execution, leaving such decision-making underexplored.
We introduce NFTBench, a benchmark of 510 executable NFT tasks derived from NFT standards and deployed contract implementations. It evaluates whether agents correctly execute requests, recognize infeasibility, or seek clarification. We construct state-counterfactual task pairs to evaluate agent decisions under varying states with identical user instructions. A rule-based grader verifies the entire execution trajectory without an LLM judge.
Our evaluation of 15 LLMs reveals a gap between transaction competence and intent alignment. Agents struggle to resolve user intent under varying NFT states (1--42 of 45 state pairs solved on both sides), particularly when clarification is needed (10 of 15 models achieve at most 30% success on synthetic clarification tasks). Even correct ending decisions can conceal execution violations (63 failures missed by final-state grading).

---


### 91. [Behavioral Traits as Privileged Supervision for Self-Distilled Reasoning](https://arxiv.org/abs/2611.35669)

**<font color=#1a73e8>作者：</font>** Fulin Lin, Yunkun Xu, Yang Ye 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Behavioral traits are commonly studied as alignment targets for large language models. These general dispositions also shape how models approach reasoning and problem solving, motivating their use as reusable teaching principles. We propose trait-guided on-policy self-distillation ($\tau$-OPSD), which converts behavioral traits into privileged supervision for reasoning. A trait-conditioned self-teacher provides dense token-level guidance on student-generated trajectories, enabling the student to learn from these qualities without retaining trait instructions at inference. We instantiate the framework with truthfulness, encouraging justified inference, uncertainty checking, and self-correction. To adapt this guidance, $\tau$-OPSD uses hard-sample learning to provide local-progress instructions for budget-exhausted trajectories and an outcome-aware stance gate to reinforce, suppress, or exclude supervision according to its consistency with task outcomes. Reference answers are used only for verification and never enter the teacher context. Across Qwen3 models from 1.7B to 8B, $\tau$-OPSD leads the compared methods in average math accuracy and improves abstention under insufficient evidence. Gains with additional behavioral traits, including planning and exploration, demonstrate that the framework generalizes beyond truthfulness.

---


### 92. [LegalScope: Measuring Exam-to-Case Transfer in LLM Legal Reasoning](https://arxiv.org/abs/2611.35671)

**<font color=#1a73e8>作者：</font>** Hongyu Wang, Rilyn R. Han, Yilun Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Public legal exams are widely used to evaluate legal reasoning in large language models, yet it remains unclear whether exam performance reflects the ability to reason over real-case facts. We introduce LegalScope, a dual-track benchmark that pairs 861 legal-exam questions with 276 lawyer-reviewed issue-stance prompts derived from de-identified Chinese judgments. LegalScope evaluates models under both reference-answer scoring and case-based rubric scoring, enabling direct analysis of exam-to-case transfer. Across 28 model groups, public-exam scores correlate with real-case scores (Pearson r = 0.817) but do not fully predict them; citation relevance receives lower mean scores than argument validity under both automatic and lawyer evaluation. We further show that automated evaluation aligns strongly with human review on exam answers but less reliably on real-case legal analysis, highlighting the need for expert-grounded case evaluation.

---


### 93. [A-Train: Agentic End-to-End Optimization for Efficient ML Training](https://arxiv.org/abs/2611.35680)

**<font color=#1a73e8>作者：</font>** Hao Mark Chen, Jiakun Fan, Dongsheng Yang 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> General purpose ML training frameworks separate systems engineering from the learning algorithm, leaving large speedups unrealized while manual specialization across shifting models, devices, and datasets does not scale. As AI systems accelerate research on their successors toward recursive self improvement (RSI), training compute is becoming a primary bottleneck. We present A-Train, an autonomous agentic system where a single coding agent co designs the learning algorithm and systems implementation end to end to minimize time to a fixed quality target. To balance verification cost against reuse, A-Train combines a minimal agent loop, regularized search with evaluator controlled recipes and hidden validation traces, and an asynchronous, layered evaluator. Across six language and speech settings spanning datacenter GPUs, a consumer GPU, and a CPU, frozen trainers from the four fixed model, fixed device searches meet all main held out targets after recipe refitting, delivering 3.77-14.10x speedups over tuned PyTorch references, 3.51x over tuned torchtitan on HBM3, and up to 5.59x over systems only search. When hardware or models vary, agents embed runtime self calibration and correctness guards to transfer within validation coverage; more importantly, during search and discovery, they also invent methods including permutation sorted FP4 gradients, scale folding FP8 gradients, and zero weight compile twins. These results establish reusable, end to end workload specialization as a scalable alternative to hand tuned training frameworks.

---


### 94. [MemJev: Training Jev for Hierarchical Action Policy with Recurrent Visual Memory](https://arxiv.org/abs/2611.35688)

**<font color=#1a73e8>作者：</font>** Jangho Park, Beomsu Kim, Gihyun Kwon 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> History-dependent embodied tasks require robots to remember past observations when choosing the next subgoal and target object. Once such a decision is made, a pretrained action policy can execute it from the current observation without retraining. The remaining challenge is to maintain and efficiently query a compact representation of the growing visual history at bounded cost. We present MemJev, a high-level memory system built on an open-source vision-language variant of Jev, a decision-making model. We train it to keep the visual history in a fixed-size recurrent state, and it scores candidate subgoals and objects in a single forward pass. Decision questions read temporary copies of this state alongside recent frames, keeping persistent history separate from decision queries. With fixed recent-window and candidate budgets, history storage and history-dependent computation per decision remain bounded independently of episode length. We train the model on decision questions and memory questions derived from RoboMME demonstrations. Across all 16 RoboMME tasks with a frozen low-level policy, MemJev achieves 57.3% mean success over three seeds, compared with 33.8% for Qwen-VL subgoals and 42.5% for MemER under the same policy and test episodes, while taking a median of 158 ms per decision, against more than 1 s for both methods, and keeping the history in a fixed-size memory as the episode grows longer.

---


### 95. [Focus and Follow: Action-Guided Patch Allocation with Temporal Priors for Vision-Language-Action Models](https://arxiv.org/abs/2611.35694)

**<font color=#1a73e8>作者：</font>** Yunkai Guo, Chenhui Shi, Genming Cui 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recently, vision-language-action (VLA) models have demonstrated exceptional capability in completing specified tasks. However, most VLAs allocate the same patch density to task-relevant regions as to the background. Existing solutions attempt to implicitly strengthen attention of encoded patch features or explicitly increase patches of task-relevant regions through local image cropping, but the former leaves the initial patch allocation unchanged and the latter needs a substantial computational cost. In addition, we observe that the internal attention distribution of the VLA exhibits short-term continuity along manipulation trajectories. Based on these insights, we propose Focus and Follow (FoFo), an action-guided patch density allocation framework that uses historical attention as a temporal prior. Specifically, Focus uses an action-guided allocation state to assign more patches to task-relevant regions before visual encoding while preserving full-image coverage. Follow uses the historical frame's attention to determine the allocation state of the current frame and repeats this process at each step. We further introduce a training strategy, which reuses the allocation state of the current frame to provide temporal priors for two adjacent frames along the trajectory, avoiding repeated historical-attention computation. Extensive evaluations in simulation and real-world environments demonstrate that FoFo can significantly improve model success rates with only a few fine-tuning steps and 2.6 ms of additional inference delay, while achieving a significant $5.31\times$ training speedup over historical-attention recomputation.

---


### 96. [From Watching to Playing: Auto-Playing Video Games with a Self-Constructed Code World Model](https://arxiv.org/abs/2611.35702)

**<font color=#1a73e8>作者：</font>** Yao Tong, Jiaxin Qi, Yan Cui 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Vision-language model (VLM) agents can play video games by selecting actions from successive screenshots, but calling a VLM at each decision step incurs prohibitive time and token costs. Compiling a VLM's game knowledge into reusable code would amortize these costs, yet raw visual gameplay entangles autonomous physics with player actions, obscuring the transition dynamics a compiled model needs. To address both challenges, we present PlaySmith, an agent harness that constructs three modules from visual gameplay. First, a visual Observer detects game objects and tracks them across frames with persistent identity. Second, action-conditioned displacement (ACD) links actions to object motion, guiding construction of a stateful Predictor that distinguishes action-driven motion from autonomous physics. Third, a controller uses the Predictor to evaluate candidate action sequences multiple steps ahead and executes the selected action. Across eight 2D browser games, PlaySmith achieves competitive scores relative to direct VLM gameplay using the same backbone, while consuming no VLM tokens during evaluation episodes per game and reducing mean per-step latency from 4.526 to 0.293 seconds. These results demonstrate that a self-constructed code world model can be more practical than direct VLM play in settings requiring repeated deployment.

---


### 97. [TIMA: Test-Time Internalization for Agentic Memory](https://arxiv.org/abs/2611.35707)

**<font color=#1a73e8>作者：</font>** Xiaohang Sui, Yongjian Fu, Yizhe Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic memory is critical for accumulating and reusing experience in LLM agents across long interaction horizons and related tasks. While latent-memory approaches offer a compact representation of such experience without incurring additional context overhead, existing methods are designed to encode transient in-context states or rely on pre-trained modules that remain fixed at test time to inject experiential representations. Consequently, an effective mechanism for continually refining reusable latent memory from execution experience is still missing in current this http URL this end, we propose TIMA, a framework for test-time internalization that enables agents to acquire and update latent memory during interaction. TIMA couples a memory-augmented agent loop with an online-updated Internalizer and an Internalizer Bank for retrieval and continual refinement across episodes. Through self-supervised updates derived from execution trajectories, TIMA progressively encodes task-relevant solving patterns into compact latent memory, enabling both within-episode adaptation and cross-episode transfer. Extensive experiments across eight benchmarks show that TIMA consistently outperforms strong baselines, surpassing A-Mem by up to 50.8% and latent-memory baselines such as MemGen and Titans by up to 4.47%-15.96%. Further analysis indicates that the learned latent memory remains stable under continual updates, generalizes well out of distribution, and exhibits interpretable clustering structure across Internalizers.

---


### 98. [GestaltBench: Can Vision-Language Models Integrate Local Cues into Global Percepts?](https://arxiv.org/abs/2611.35723)

**<font color=#1a73e8>作者：</font>** Yuanjun Pu, Moran Sun, Zhiheng Zhang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Despite strong visual recognition abilities, modern vision-language models (VLMs) struggle with holistic perceptual organization (PO), the ability to integrate local visual elements into coherent global percepts. Drawing on Gestalt psychology, which provides the theoretical basis for such perceptual phenomena, we introduce GestaltBench, a benchmark comprising 3,613 instances across 12 PO task families and 1 reference set based on four key Gestalt principles: reification, emergence, invariance, and multistability. Extensive evaluations of 11 VLMs reveal substantial limitations in this capability: models average only 18.68% macro-averaged accuracy across the PO task families (best: 29.69%), compared with 78.39% on the reference family and 66.43% for human participants. Building on these findings, we develop a proof-of-concept Gestalt-based CAPTCHA for Web human verification. On 16 held-out challenges, humans achieve 66.07% exact-set accuracy, while three VLMs average just 20.83%; this substantial Human--VLM gap is a prerequisite for human verification, indicating the Web-security potential of GestaltBench. Code and data are available at this https URL.

---


### 99. [Odor Map by LLM Inference of Verbal Descriptions](https://arxiv.org/abs/2611.35724)

**<font color=#1a73e8>作者：</font>** Yuki Harada, Manuel Aleixandre, Manabu Okumura 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Odor maps that accurately reflect both the diversity and specificity of human olfaction are essential for advancing digital scent technology. The digitalization of odors and virtual reality (VR) implementation in olfaction have lagged due to the difficulty of archiving them. If such data were accessible, it would accelerate the development of digital scent technologies. In this study, we present a method that provides both verbal descriptions of odors and corresponding odor maps. We here performed statistical tests to compare the large language model (LLM) inferences of verbal descriptions with the existing LLM-derived similarity scores and with sensory metrics collected in 1985 by Dravnieks. These tests revealed that the consistency of the inferences of verbal descriptions was comparable to that of the existing LLM-derived similarity scores. Furthermore, we found that prompt optimization could reduce inconsistencies in verbal descriptions. This technology here can contribute to olfactory VR since the intended scent in the olfactory content can be easily generated based on odor map.

---


### 100. [The Cost of Failure: Quantifying the Downstream Impact of Error Histories in LLM Agents](https://arxiv.org/abs/2611.35727)

**<font color=#1a73e8>作者：</font>** Jiahao Wang, Ruichuan An, Xinru Jiang 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> When an action fails, an LLM agent retains the action text and its feedback in the context used for subsequent decisions. We study the downstream impact of this retained content as the Cost of Failure. We define Error Token Density (ETD) as the fraction of an interaction history occupied by execution-failure content. On natural ALFWorld rollouts from Qwen3-8B, success is 40.1% at zero ETD and 6.7% when ETD is at least 40%. Controlled continuations separate this association from the effect of retained failure content: with environment state and remaining action budget fixed, inserting failure turns lowers success by 1.9-3.8 percentage points more than token-matched neutral insertions. Deleting existing failure turns yields complementary gains. Failure-conditioned evaluations across planning, code execution, and visual tool use establish the broader relevance of the problem. These findings motivate training agents to reduce the introduction of execution failures. We test this principle with Tool-Feedback Advantage Shaping (TFAS), which combines separately normalized task-success and trajectory-level execution-validity advantages. Across all six model-environment settings, TFAS improves overall accuracy and achieves the lowest ETD among the compared policies, reducing ETD by 26.5-67.7% relative to outcome-only RL. These measurements connect the intervention to lower failure-context density.

---


> [!TIP]
> 当前位于：**51-100**（第 2/9 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | **51-100** | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-436](./part-09.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
