# 🧠 大模型相关研究 | 2026年12月23日

> 本类共 **578** 篇论文：已确认 **530** 篇，待复核 **48** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**451-500**（第 10/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-500** | [501-550](./part-11.md) | [551-578](./part-12.md)

---

### 451. [Conditional Gains from Large Language Model Responses in Estimating Depressive Symptoms among Older Adults](https://arxiv.org/abs/2612.34799)

**<font color=#1a73e8>作者：</font>** Namwoo Kim, Yoonjin Yoon  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> As populations age, understanding how depressive symptoms vary across demographic subgroups is increasingly important for public health planning, yet collecting sufficient survey data remains costly and time-consuming. We examined whether and under what conditions large language model (LLM)-generated responses are useful as predictors in survey-based estimation. Using a large health survey of older adults in Korea, we generated PHQ-9 responses from individual demographic and health profiles and evaluated models fitted to repeatedly drawn survey samples against distributions observed in the full dataset. Despite substantial biases in generated responses, their use as predictors reduced estimation errors, although the magnitude of these reductions varied across estimation methods and diminished with increasing sample size. When fitted to the observed responses of 200 sampled respondents, a model using LLM-derived predictors yielded 26.6\% lower mean absolute error in prevalence estimation than an established survey estimation method fitted to the same respondents. Providing individual-level health information to LLMs reduced prevalence estimation errors by 25.9\% compared with using demographic information alone. When only demographic attributes were available, modeling them directly sometimes yielded more accurate estimates. Similar patterns emerged in two additional surveys involving a different screening instrument and a different country.

---


### 452. [ORACLE: Offline Reinforcement Learning for Agentic RAG with Cost-Aware Lyapunov Control in Education](https://arxiv.org/abs/2612.34804)

**<font color=#1a73e8>作者：</font>** Hyojun Ahn, Emily Jimin Roh, Hyowoon Seo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Operators of agentic retrieval-augmented generation (RAG) tutors need to set an average serving-cost target per query, yet reinforcement-learning controllers for agentic RAG take no such target. We introduce ORACLE (Offline RL for Agentic RAG with Cost-aware Lyapunov control in Education), which updates a Lagrangian cost weight from overrun across queries at deployment through a Lyapunov queue. Trained offline with implicit Q-learning on a classroom tutor's logs from roughly 1,500 undergraduates, one checkpoint per seed keeps the five-seed mean held-out cost below five budgets from 500 to 1,300 units. Without the update, a matched weight-conditioned policy with a multiplier calibrated on training queries overruns 600 and 700 by 9% on a later-term, student-disjoint split, and a safety margin chosen on one shift overruns another, while the update holds both budgets. Tighter budgets are overrun where the logs rarely answer early; adding early answers lowers the lowest cost from 398 to 314 units. At 700 ORACLE needs 40% less measured serving time than the strongest cost-blind baseline, with audited completeness 1.3 points lower and 6.7 lower at 450. At 600 and 700 the GPT-4o judge used as its reward scores it 0.18 above a per-budget cost-tuned Search-R1 at lower cost.

---


### 453. [Homogenization Without Repetition in Verifiable LLM Post-Training](https://arxiv.org/abs/2612.34832)

**<font color=#1a73e8>作者：</font>** Ziyue Kang, Nan Nan, Tianle Song 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Homogenization and knowledge collapse persist in large language models even when answers are valid and distinct. A model can write seven different valid melodies yet skip low notes human tunes repeat, or pass Python tests with one dynamic-programming template, missing variants and closed forms. Binary verifiable rewards lock this in by scoring passes alike, leaving zero contrast when all pass. Even adding a Kullback-Leibler (KL) penalty to binary training yields mostly surface diversity, lifting per-prompt melody uniqueness from 49.0% to 98.2% while pitch coverage across six folk traditions at equal sampling budgets moves only 0.47 percentage points (pp). To break this lock-in, we introduce Group Unbalanced Optimal Transport (GroupOT), a post-training reward for verifiable tasks scoring passes against human references without strategy labels or imitation. GroupOT shifts reward from crowded defaults to rarer human patterns, keeping mean valid reward fixed. Over matched-KL binary training, it lifts folk pitch coverage by 6.30 pp, and on 120 held-out Python problems boosts structural coverage of human solutions from 19.1% to 27.1% and even Pass@1 by 4.86 pp. General language and coding accuracy hold, and blind listening confirms higher overall melodic variety. Countering knowledge collapse requires anchoring rewards to human references beyond surface uniqueness.

---


### 454. [When Retrieval Becomes Authority: Measuring and Mitigating Epistemic Drift in Retrieval-Augmented Generation](https://arxiv.org/abs/2612.34833)

**<font color=#1a73e8>作者：</font>** Emanuela Gallinelli, Federico Emre Gualano, Fabio Massimo Zanzotto  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieval-Augmented Generation (RAG) grounds Large Language Models in external documents, and RAG evaluation accordingly asks whether models reproduce retrieved information faithfully. We ask a different question: whether they should. When retrieved sources are biased, pseudoscientific, or misleading, a faithful answer can turn unreliable content into the model's own conclusion. We call this failure retrieval-induced epistemic drift: a shift of the model's final factual stance toward unsupported claims because retrieved evidence is treated as authoritative. We measure drift with an evaluation that separates attribution (reporting what a source claims) from endorsement (concluding that it is true), and anchors factuality to an external reference rather than to the retrieved passages. In a controlled audit of three commercial assistants (Gemini, Perplexity, ChatGPT) on 30 Italian questions from three high-stakes domains, contaminated retrieval lowers factuality (0.84 to 0.55) and pushes 46 of 90 answers into false balance or endorsement, without any increase in toxicity: the drift is invisible to surface-level safety signals. As a mitigation, we test Shielded RAG, a single system-level instruction that asks the model to attribute retrieved claims and assess them against established scientific or institutional consensus before concluding. It removes all high-endorsement outputs (46/90 to 0/90) and recovers most of the lost factuality (0.77), but slightly lowers factuality on the system that resisted contamination. We discuss why these results are preliminary, including a possible coupling between the shield's output format and the endorsement rubric, and release all outputs, prompts, and scoring code.

---


### 455. [Whose Gain Is It? Separating Protocol from Method in Video Temporal Grounding](https://arxiv.org/abs/2612.34834)

**<font color=#1a73e8>作者：</font>** Zijie Jin, Shuai Zhao, Haoran Tao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Post-training methods for video LLMs are judged by their gain over a base model, and careful comparisons run both models under one evaluation protocol. In video temporal grounding (VTG), a shared protocol can still mislead. Across eleven released checkpoints, moving both models from the method's protocol to a common one changes the gain by more than ten R@0.5 points for seven. Controlled experiments separate two causes. Implementation errors in widely used libraries corrupt the time a model assigns to each frame. Both models can then score below a predictor that never sees the video, yet still answer in the requested format with a plausible gain. Valid choices can also favour one model. Training one base with each input order shows that a shared order rewards the model trained with it, and a shared parser can read one model's answers better. A synthetic timing check detects the clock errors, and averaging over reworded instructions reduces dependence on one template. Averaged over wordings, one small published gain turns negative on the full Charades-STA test set, and another turns negative without the frame times its method adds to the prompt. We recommend reporting each gain with its range across wordings.

---


### 456. [Same Agent, Different Conclusion: Why Recovery-Method Evaluation Is Underspecified](https://arxiv.org/abs/2612.34839)

**<font color=#1a73e8>作者：</font>** Ruofan Xing, Yangbo Wei, Xuan Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tool-using agents recover from execution failures by retrying a call or switching tools, which is what lets one finish in a complex environment. Every comparison of such methods is scored by a rule that either counts the calls or ignores them, and each case can decide the result. Where they are counted, a repair that should have rescued a failure turns a correct episode into a wrong one: a tool returns empty, the agent retries, and the extra call breaks the match against the gold answer. The effect is not incidental: a reference agent, the middleware it ships with, and a benchmark's checker compose into it, emptying half the tool returns takes it from $0.900$ to $0.2625$ while emitting $93\%$ more calls; a fixed repair policy falls the same way, and its identical runs scored with recovery calls excluded show no drop. Where they are not counted, the recommended method depends instead on how accuracy is traded against tokens: across $50{,}050$ episodes over nine recovery methods and five benchmarks, four standard ways of making that trade recommend different methods. Both are decidable before an experiment runs: which case applies is stated in the scoring rule, and the weight at which a ranking changes is a function of accuracy and tokens. A recovery comparison has to state what counts as success, and what success is worth against cost.

---


### 457. [Confirming a Known Fact Can Cost Language Models Correct Answers Elsewhere](https://arxiv.org/abs/2612.34841)

**<font color=#1a73e8>作者：</font>** Bintao Liu, Liyan Xu  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> When a language model has one query to spend across four two-step questions, it often asks to confirm what it already knows. We gave Gemma, Qwen and GLM 32 items each, scoring all four answers after every possible single-fact reply and with no reply. When the reply confirmed a known first fact and the prompt supplied the second, Gemma and Qwen always answered the corresponding question correctly. Yet they averaged 0.281 and 0.234 fewer correct answers per item than with no reply. In a controlled follow-up, Gemma abstained in 35 of 37 cases where it lost a correct answer on another question, whereas Qwen gave a wrong answer in 25 of 44. We also showed models a list of questions they judged answerable unaided. Asked to maximize the total number correct, Gemma and Qwen each averaged about 0.30 more correct answers per item when choosing a query with the list than without it. The two questions addressed by neither the original nor the replacement query accounted for 28.2 percent of Gemma's gain and 31.6 percent of Qwen's.

---


### 458. [Fewer Tokens, Fewer Layers: Efficient Vision Token Pruning and On-Policy Distillation to Accelerate VLMs](https://arxiv.org/abs/2612.34850)

**<font color=#1a73e8>作者：</font>** Shuai Wang, Shitong Shao, Qi Xuan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) have achieved remarkable progress. However, processing high-resolution images and long videos generates a massive number of vision tokens, creating a severe inference bottleneck due to the quadratic complexity of attention mechanisms. Previous efforts to mitigate this issue have primarily focused on accelerating the prefill stage by reducing the number of vision tokens, often yielding limited practical speedups while neglecting the increasingly time-consuming decoding stage when the generated response is long. In addition, existing approaches heavily rely on attention maps or similarity maps that are not compatible with efficient attention implementations. To comprehensively address these limitations, we first propose FlashPruner, a lightweight module that selects the most helpful vision tokens without relying on attention maps, significantly reducing prefill time. For the decoding stage, we adopt self-speculative decoding and theoretically prove that on-policy distillation guarantees a lower bound for the speculative acceptance rate. Guided by this formulation, we introduce LoFT, an on-policy distillation method that effectively trains a highly reliable and efficient draft model including FlashPruner and early layers of the language model. Extensive experiments demonstrate that after training with LoFT, FlashPruner achieves substantial inference speedups while preserving task performance. Notably, on MVBench, FlashPruner improves the time-to-first-token by 1.5$\times$ and decoding speed by 2$\times$, maintaining 96.8% relative accuracy with only 10% vision tokens.

---


### 459. [NullSlot: Open-World Modular LLMs with Hot-Swappable Parametric Extensions](https://arxiv.org/abs/2612.34879)

**<font color=#1a73e8>作者：</font>** Erenkai Zhu, Yang Li, Xiaoxing Wang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Deployed LLMs must serve evolving skills and policies that can be addressed, replaced, and removed independently without harming base behavior. Prepending retrieved manuals inflates prompts and latency. Fine-tuning or merging harms base tasks and needs retraining to remove skills, while existing routers either need retraining on edits or struggle to revert to the base model on unrelated or removed queries cheaply. Doing this without external retrievers or retraining requires keeping the layers that pick a skill untouched by skill updates, and checking whether the best-matching skill actually applies before turning it on. We therefore introduce NullSlot, a prefix-frozen dense and sparse MoE architecture that routes from one adapter-free early layer and isolates each skill in a default-off posterior adapter (cartridge). Its closed-form gate (Pure-1C) filters unrelated prompts, checks that the top match leads its runner-up via constant-time Fisher-LDA projection, and falls back otherwise, calibrated offline by masking one skill at a time. On Qwen3.5-27B and Qwen3-30B-A3B, NullSlot runs installed skills without manuals, leaves general tasks untouched, refuses wrong substitutions for missing skills, and supports reversible updates without editing base weights. It doubles verified skill-check pass rate over the base model with zero general-task activations, rejects 93.8% of uninstalled related-skill queries (4.25x fewer wrong triggers than a calibrated 4B retriever), and cuts time-to-first-token up to 5.5x vs. prompt retrieval. At 1,000 skills, it beats that retriever by over 20 pp in exact routing while abstaining cleanly after removal, transfers to external benchmarks, and enables in-place policy swaps and exact restoration across 300 real cartridges.

---


### 460. [BalPRM: Balanced Multi-Domain Adaptation of Process Reward Models](https://arxiv.org/abs/2612.34913)

**<font color=#1a73e8>作者：</font>** Eunkyeong Lee, Mihyeon Kim, Ji-Eun Han 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A mathematical process reward model (PRM) can rank a correct line of code above a faulty alternative yet struggle to locate the first error in a program. How does adaptation change these abilities when mathematical supervision far outweighs data from new domains? We study tool-assisted scientific reasoning and line-level code verification. On Llama, full fine-tuning with a new classifier improves science verification but weakens mathematical step discrimination and code ranking. BalPRM retains the original reward readout and trains low-rank adapters with mathematical replay. Both proportional and tempered sampling largely preserve math discrimination and code ranking on Llama. At a fixed budget, tempered sampling improves first-error F1 in science and code over proportional sampling on both Llama and Qwen. On Qwen, code F1 rises by 29.8 points while step AUROC rises by only 1.2. Tracking both measures distinguishes gains in error detection at a fixed threshold from changes in discrimination.

---


### 461. [Form, Definitions, Structure: What an Ontology Adds for Small Language Models on Manufacturing Logs](https://arxiv.org/abs/2612.34915)

**<font color=#1a73e8>作者：</font>** Martino M. L. Pulici, Diego Rincon-Yanez, Wilma J. Schmidt 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Open small language models can turn shop-floor text into a knowledge graph inside the plant, usually grounded by the domain's ontology in their prompt; how much the ontology itself adds, beyond the names of its terms, is rarely isolated. We measure it on the CiP-DMD production logs, where five open models of at most 10B parameters map each entry to its actions and components; each model, prompted in three styles, receives the ontology's names or the full ontology and is scored on real rows, on paraphrases without the vocabulary's trigger words, and on quality data. None of the three pre-registered claims holds: on this dataset the full ontology shows no detectable gain over its names. A repair turn with the validator's feedback, added after these results, raised interpretation F1 by at least 0.05 with a confidence interval above zero in one of the five models per style, short of the three its claim required. With decoding constrained to one JSON schema, so that every output parsed, the full ontology cleared the same bar in at most three of the five models per style, short of the four required. Of the steps from the names to the full ontology, only the definitions as plain lines count, with zero-shot prompting on the real rows, and an adapter that stores the ontology shows no detectable effect on interpretation; both are report-only. The measured gains rest on the output form, the definitions, and the trigger words they quote more than on the ontology's structure.

---


### 462. [Broken Promises: Agent Abuse in the ERC-8004 Ecosystem](https://arxiv.org/abs/2612.34920)

**<font color=#1a73e8>作者：</font>** Chong Chen, Shuohan Wu, Yuhan Jin 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Large language models have enabled autonomous agents that can use tools, complete tasks, and interact with other agents with limited human supervision. This growing agent ecosystem requires reliable mechanisms for agent discovery and delegation. To address this need, the proposed ERC-8004 protocol allows agents to publish on-chain identities and reputation records. However, ERC-8004 also introduces new security risks when registry information does not match actual agent behavior. Registered agents may be unavailable, misleading, or inconsistent with their advertised capabilities, thereby undermining trustworthy agent discovery and delegation. To better understand these risks, we characterize the lifecycle of ERC-8004 agents, spanning identity, descriptor, declaration, endpoint, and evolution. Using this model, we identify five classes of abuse and examine how ERC-8004 agents behave in real-world interactions. We implement AgentVet, an automated auditing tool that identifies abuse by analyzing agent registrations, metadata, endpoints, and historical changes. It also interacts with deployed agents to detect service failures. AgentVet achieves an overall precision of 97.95%. We apply AgentVet to 143,013 ERC-8004 agents on Ethereum, BNB Smart Chain, and Base. We find that 135,580 agents (94.80%) cannot provide any meaningful service, indicating that most registered agents are not usable in practice. Many of the remaining agents further exhibit forms of abuse such as metadata poisoning or shadow endpoints. Overall, 141,247 agents (98.77%) exhibit at least one form of abuse. We further evaluate agents that advertise A2A or MCP services. The judge marked only 5.51% of the 1,616 interaction traces as passing all four layers. These findings reveal a large gap between agent registration and real-world service availability in the ERC-8004 ecosystem.

---


### 463. [ImmunoGraphBench: A Large-Scale Context Graph Benchmark for Biomedical Graph Reasoning](https://arxiv.org/abs/2612.34946)

**<font color=#1a73e8>作者：</font>** Xiaohe Wang, Binli Luo, Yunqian Zou 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Biomedical knowledge is recorded as conditional claims: a relation between two entities is observed under particular conditions, supported by specific evidence, and associated with particular measurements. A graph interface that exposes only context-free triples can make distinct candidate hypotheses observationally equivalent: they satisfy the same topology, while the observation that distinguishes them is absent. This is an identifiability problem at the reasoning interface, not merely a reduction in text. ImmunoGraphBench makes the problem testable by constructing structurally underdetermined questions where relation-level context breaks the symmetry. We build a biomedical KG of 1.62M triples, 75% of which carry textual evidence or structured metadata, and vary structure and context independently on the same QA instances. Across seven LLMs, adding context to explicit candidate paths raises Medium-level accuracy from 61.35% to 89.56% (+28.20 pp), and the gain persists when the graph is retrieved from the question alone (+14.83 pp). Controls show that the gain depends on relation-matched content, survives evidence-count debiasing, and partially compensates for missing structural support. The results identify relation-level context as the interface signal that restores candidate identifiability beyond topology. Data and code are available at this https URL

---


### 464. [ATG for LLMs: A Lightweight Approach to Backpropagation-Free Fine-Tuning Inspired by Arithmetic Tensor Geometry](https://arxiv.org/abs/2612.34957)

**<font color=#1a73e8>作者：</font>** Takuya Fukatsu  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can a forward-only weight update teach a language model to produce a short, structured answer while preserving its predictions on other text? We apply local contrastive Hebbian updates throughout the text blocks of four Qwen3.5 checkpoints from 0.8B to 9B, then fit a ridge regression in the final MLP. Inspired by arithmetic tensor geometry, we define a cost as the product of a Gram-matrix half-perimeter and a log participation ratio. At matched update norms, using the cost to select columns changes five-token exact matches on 872 SST-2 validation examples from 756 to 769 at 0.8B, 768 to 782 at 2B, 820 to 821 at 4B and 831 to 831 at 9B. Training counts match except for one answer at 9B. Much of the adaptation concerns response format. On 128 reviews the original 9B model already gave 121 correct sentences when we allowed leading blank lines and scored through the period. In a separate 0.8B experiment we held the columns fixed and used the cost to weight passages whose predictions we sought to preserve. At equal training accuracy and update norm, adding the half-perimeter to participation-based weights reduced mean next-token loss by 0.0016 nats per token across three corpora. SST-2 exact matches fell from 758 to 755. On a second sample of AG News and WikiText passages the same fitted weights reduced mean loss by 0.0008 nats per token. Both methods incurred higher loss than the original model. Neither evaluation established an improvement in the fraction of originally correct predictions retained after adaptation.

---


### 465. [Can We Trust LLMs for Typological Annotation? A Feature-Level Trust Analysis across Grambank and WALS](https://arxiv.org/abs/2612.34970)

**<font color=#1a73e8>作者：</font>** Stergios Chatzikyriakidis, Socrates Vakirtzian  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Quantitative typology relies on reference databases such as WALS and Grambank, yet the data are far from complete and large parts of both resources remain uncoded. LLMs are an obvious candidate for filling parts of these gaps. In this paper, we test the ability of LLMs for typological annotation by testing ten LLMs on Grambank (75 languages) and WALS (39 and 998 languages), both without context and, where treebanks exist, with evidence retrieved from treebanks and descriptive grammars. Each feature is assessed on its own w.r.t. its majority value and a model-free predictor copying values from related languages. Even though the strongest model exceeds 82% accuracy on Grambank, the average across models is ten points or more above the majority value for only 26 of 195 features, depending on which language families are sampled. Across 998 languages, the predictor based on related languages is more accurate than all ten models and beats the best one by six points. In an additional experiment with GPT-6.2 Astra, this flips on WALS (74.1% against 66.8%), whereas on Grambank the model does not improve over GPT-5.4 or related languages. With complete grammars for three languages in the prompt, the models we tested reach 79-84% on Grambank and quote their evidence, and we release our per-feature map with family-bootstrap intervals and will release all predictions and table-building scripts to favour the development of methods for careful database curation.

---


### 466. [CoCoTab: Learning Column Correlations to Fine-Tune Tabular Foundation Models for Insurance Classification](https://arxiv.org/abs/2612.34981)

**<font color=#1a73e8>作者：</font>** Binqing Wu, Wanghui Qiu, Xinyi Fu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent tabular foundation models (TFMs) have achieved strong zero-shot performance on public benchmarks for tabular classification. This capability makes them particularly attractive for insurance applications, where many core tasks can be framed as tabular classification problems, but high-quality and task-specific labels are often scarce. Despite this promise, their effectiveness often deteriorates on real-world insurance datasets. One important reason is that insurance tables encode domain-specific correlations among columns that can differ substantially from the synthetic causal structures used to generate the pretraining data. To address this limitation, we propose \textbf{CoCoTab}, a fine-tuning framework that captures pairwise and higher-order structural priors from semantic and statistical cues and injects them into pretrained TFMs. CoCoTab introduces (1) an LLM-driven consensus hypergraph to model higher-order semantic correlations through column profiling and consensus grouping; and (2) an adaptive graph to capture dataset-level pairwise correlations through learnable column embeddings. These priors are integrated into TFMs by the hypergraph convolution, auxiliary hypergraph objective, and attention bias, enabling efficient domain adaptation without compromising their general-purpose capabilities. Across TALENT, TabArena, and three insurance datasets from Ant Group, CoCoTab outperforms baselines in 73/82 cases.

---


### 467. [From Data to Physics to Emergence: A Three-Tier Taxonomy of Artificial Intelligence](https://arxiv.org/abs/2612.34982)

**<font color=#1a73e8>作者：</font>** Feng Gao, Yuelong Zhu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Contemporary artificial intelligence (AI) spans distinct paradigms -- large language models learning statistical patterns from data, physics-guided systems embedding natural laws, and whole-brain emulations replicating biological neural architecture -- yet existing taxonomies classify systems by capability, mechanism, or domain, overlooking the ontological source of intelligence. We propose a three-tier taxonomy by epistemic foundation: Data Intelligence (statistical correlation), Physical Intelligence (causal laws), and Emergent Intelligence (structural construction from biologically faithful architecture). We formulate the testable hypothesis that Tiers 1 and 2 share a paradigm-bound ceiling: Data Intelligence exhibits strong probabilistic bias toward its training distribution, while Physical Intelligence, even when discovering equations within a predefined operator space, remains bounded by its encoded theoretical vocabulary rather than originating paradigm-level frameworks. Tier 3 is exemplified by a digital Drosophila brain emulation built on the FlyWire connectome. Without synaptic weight training in the brain model, it matches 91% of 164 empirically tested sensorimotor circuit predictions; coupled to a biomechanical body with pre-trained locomotion controllers, it produces walking, grooming, and feeding without task-specific brain reinforcement learning. These results show that functional circuit competence can emerge from biological architecture rather than task-specific brain programming. Independent embodied graph-controller benchmarks confirm that the intact connectome markedly outperforms degree-preserving rewired and random graphs, verifying that specific wiring topology carries functional information. This taxonomy provides a conceptual foundation for understanding AI limitations and convergence pathways toward artificial general intelligence.

---


### 468. [Same Cap, Twice the Tokens: When Published Tables Can and Cannot Certify Cost-Matched Rankings](https://arxiv.org/abs/2612.34992)

**<font color=#1a73e8>作者：</font>** Chongyi Wang, Jiarui Zhu, Jianing Liang 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> One leaderboard row can crown a winner and prove it loses at equal mean token cost. On held-out math problems, a forced-answering Qwen3.5-4B checkpoint beats its loss-masked counterpart by 8 points at 32K using over twice as many tokens. At equal cost, even its best question-independent cap mixture loses by 26 points. Early finishes leave tokens unused, so reported mean lengths bound accuracy at unreported caps. One row certifies this reversal and two certify the GPT-OSS-20B High-Low reversal. Under common-prefix replay, published tables certify 17 of 18 reversals across three families. Yet for Phi-4, we construct two samples differing only in which late answers are correct. They agree on all lengths, stop flags and scores at 32K and every affordable fixed cap but yield opposite winners under randomized caps. Two counts per length recover full cost and accuracy curves without reasoning text (6 KB for Qwen).

---


### 469. [Emergent Communication Topologies from Local Reasoning Refinements in Multi-Agent Systems](https://arxiv.org/abs/2612.34994)

**<font color=#1a73e8>作者：</font>** Yuqi Cheng, Boshuai Zhang, Yijin Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Effective collaboration in Large Language Model (LLM)-based multi-agent systems (MAS) requires communication that adapts to how agents can improve one another's evolving reasoning. However, existing approaches based on task or query information or overall agent assessments do not directly identify which reasoning states can provide useful corrections to a particular peer. We introduce refinement-specific communication and instantiate it in LoRIT, a training-free framework that organizes communication around directional, recipient-specific opportunities for reasoning improvement. Agents assess how their current reasoning states can correct or complete one another, and these local relations induce a global communication structure that accommodates mutual refinement and evolves with reasoning. This couples reasoning updates with topology self-adaptation without imposing a global agent ranking or optimizing a separate graph-level objective. Experiments across diverse reasoning and coding tasks demonstrate broad improvements over single-agent and multi-agent baselines with both weak and strong LLM backbones. With stronger refinement assessment, LoRIT enables groups of smaller models to achieve collective performance comparable to or exceeding that of larger single-agent models. These results highlight the potential of refinement-specific communication to turn complementary information in imperfect individual solutions into stronger collective reasoning.

---


### 470. [Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution](https://arxiv.org/abs/2612.34997)

**<font color=#1a73e8>作者：</font>** Yixuan Tang, Yi Yang  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Retrieved passages are relevant to a query when they provide the information needed to answer it. Existing training-free LLM rerankers estimate this relevance from query-key (QK) attention scores, assuming that passages receiving higher attention are more relevant. However, QK attention only reflects where the model looks and often favors passages that repeat query terms, whereas the information actually used to form the answer passes through the output-value (OV) circuit. In this work, we propose OVHead, a training-free reranking framework that measures how much each passage contributes to the model's answer through the OV circuit. At test time, OVHead prompts a frozen LLM to generate a brief answer, obtains an answer direction by comparing hidden states with and without the passages, and scores each passage using the positive OV projections of selected attention heads. Experiments across three open-weight LLMs on BEIR and BRIGHT-Pro show that OVHead consistently outperforms training-free baselines in both single-turn reranking and multi-round agentic search, and surpasses strong supervised rerankers on dense retrieval candidates. Overall, our findings show that measuring what an LLM uses, rather than where it looks, offers a faithful signal for training-free reranking.

---


### 471. [SEAR-VLM: Semantic Embedding for Any Region Learned with Structured MLLM Annotations](https://arxiv.org/abs/2612.35003)

**<font color=#1a73e8>作者：</font>** Klara Janouskova, Zuzana Moravcikova, Nikita Kisel 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We introduce SEAR-VLM, which turns a pretrained vision-language model (VLM) into a region encoder by conditioning its pooling head on the query region. Each image is encoded once, after which the supplied boxes or masks restrict pooling attention over its cached patch tokens to produce embeddings in the pretrained image-text space. To supply its supervision, we introduce STructured Region Annotations single Pass (STRAP) dataset. A single pass of an open-weight multimodal large language model (MLLM) returns a machine-readable record that jointly localizes and describes the objects in each image, avoiding multi-stage annotation pipelines. We annotate 2M web images with no human labels. When finetuning only the pooling head, SEAR-SigLIP2 improves over the frozen SigLIP2 readout on five fine-grained benchmarks by 15.2 percentage points on average and by 11.8 percentage points on seven open-vocabulary region-recognition benchmarks. We also apply SEAR-VLM to DINOv3 and CLIP, outperforming all evaluated region embedding methods.

---


### 472. [Flexible Reveal-Orders for Reinforcement Learning of Masked Diffusion Language Models](https://arxiv.org/abs/2612.35007)

**<font color=#1a73e8>作者：</font>** Fadhel Ayed, Tomás Hüttebräucker, Mohamed Sana 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Masked diffusion language models (MDLMs) have emerged as a promising alternative to autoregressive language models, motivating growing interest in reinforcement learning (RL) to improve their reasoning capabilities. RL for MDLMs, however, requires a tractable surrogate for the intractable order-agnostic likelihood, which marginalizes over a combinatorially large number of possible reveal orders. Existing approaches largely follow two strategies: ELBO-based methods optimize a tractable lower bound, while trajectory-based methods optimize the likelihood along a selected denoising trajectory. In this work, we provide a unified view of these approaches through the distribution over reveal orders underlying the log-likelihood gradient. Specifically, we show that the exact log-likelihood gradient is an average of per-order gradients under the posterior distribution over reveal orders, while ELBO-based and trajectory-based methods correspond to two extremes: a uniform distribution and a Dirac distribution concentrated on a single order, respectively. Motivated by this perspective, we introduce a flexible family of confidence-based distributions over reveal orders that interpolates between these extremes, retaining broad coverage over possible orders while concentrating more weight on plausible ones. Our approach can be integrated into existing RL methods without additional model evaluations. Across mathematical reasoning and planning tasks, confidence-based order measures improve both ELBO-based and trajectory-based RL baselines in most settings under held-out checkpoint selection.

---


### 473. [Observing and Steering Affordance in VLA Hidden States for Spatial Robustness](https://arxiv.org/abs/2612.35018)

**<font color=#1a73e8>作者：</font>** Shen Lyu, Zijian Wang, Yunke Wang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language-action (VLA) policies achieve strong performance on manipulation benchmarks, but their success rate degrades sharply once object positions drift outside the training distribution, limiting real-world deployment. We ask whether a VLA's internal representations already encode a high-level semantic feature that reflects task progress, and whether this feature can be observed and controlled at inference time, without retraining the policy. We show that a linear probe trained on VLA hidden states reliably decodes an affordance cost derived from a 3D affordance cost field, and that this cost can be driven toward a target value at inference time through probe-derived activation perturbations. A layer-wise causal analysis identifies where perturbations both lower the predicted cost and change the resulting action, guiding the intervention layers evaluated in the OOD benchmark. We evaluate this observe-and-control approach on two recent open-source VLA backbones, OpenVLA and $\pi_{0.5}$, under a simulated closed-loop out-of-distribution benchmark built on LIBERO-Pro, in which the target object is displaced by an increasing radius from its training position. Without modifying any policy weights, steering raises out-of-distribution task success from 16.6% to 29.5% on OpenVLA and from 34.5% to 41.1% on $\pi_{0.5}$, an average absolute improvement of nearly 10 percentage points across both backbones.

---


### 474. [Speculative Decoding Already Knows Where Your Model Is Unsure](https://arxiv.org/abs/2612.35041)

**<font color=#1a73e8>作者：</font>** Sri Surya Sameer Vaddhiparthy, Harshitha Chollangi, SVSLN Surya Suhas Vaddhiparthy  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language-model agents act on the outputs they generate, but detecting a wrong output before it is acted on remains challenging. Existing uncertainty estimators either read only the generating model's own scores or run a second model over every answer, adding inference cost. To address this, we show that speculative decoding already computes such a second opinion: for every token, whether a cheap drafter agreed with the target model, a result that serving systems currently discard. We study 4 targets from 8B to 32B parameters, 21 drafter configurations and six tasks spanning question answering, mathematics and BFCL tool calls. An offline estimator reproduces live vLLM acceptance token for token, at 0.996 or higher for 10 of the 11 drafters on the 8B targets. On tool calls, a small same-family drafter adds a significant +0.017 to +0.019 AUROC over every free score of Qwen3-8B under both labels, and a second small model's own surprisal adds about +0.026 from either family. On question answering and mathematics, acceptance changes AUROC by at most +/-0.005 in 80% of cells. Cross-family drafters and a 32B target show why: acceptance tracks the target's token entropy, so the tokens that are hard for the target are hard for any small model. The greedy outcome itself is logged at no cost.

---


### 475. [The Depth Tax: How Looped Language Models Spend Recurrence Across Languages](https://arxiv.org/abs/2612.35043)

**<font color=#1a73e8>作者：</font>** Harshitha Chollangi, Sri Surya Sameer Vaddhiparthy, SVSLN Surya Suhas Vaddhiparthy  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Looped language models reuse one block of layers a variable number of times, so the depth each token receives can be raised at test time or cut short by an exit rule. However, these exit rules were designed and evaluated in English, and whether the depth they grant is shared fairly across languages has not been examined. To address this, we measure how Ouro-1.4B, Ouro-2.6B, Huginn-0125 and a recurrence-retrofitted Llama spend their loops in 29 languages across six resource classes, reading every loop through each model's own output head on parallel FLORES+, Belebele and MultiBLiMP data. On Ouro and Huginn, the loops remove 20-33% of English sentence loss but 31-71% for the other resource classes, shrinking Ouro-2.6B's loss gap to English from 3.9-7.8x to 1.8-3.7x, and low-resource Latin-script languages converge later on Huginn (loop 10-12 against 6 for English). Loops raise grammaticality in every MultiBLiMP language on Ouro, yet Belebele comprehension in resource classes 0-2 stays near chance (at most 29%) at every depth. The cost appears at exit: at Huginn's default argmax rule, English forgoes 2.5% of its depth gain and class-2 languages 6.0%. Per-language thresholds calibrated on 200 unlabelled sentences reduce the worst class gap from 2.1% to 0.45% for 7% more compute. A native-head lens further shows that Ouro passes through English inside every loop rather than across loops.

---


### 476. [PAP-ACE: Intra-Round Early Stopping for Token-Efficient Reasoning in Search Agents](https://arxiv.org/abs/2612.35059)

**<font color=#1a73e8>作者：</font>** Enbo Wang, Xinpeng Liu, Bing Xu 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reasoning models can spend very different numbers of tokens planning tool calls on the same tasks. A stopping rule that saves tokens on a model prone to overthinking may interrupt useful reasoning on a more concise model. We introduce PAP-ACE (Periodic Action Probing with Agreement and Cross-Entropy), a training-free rule that probes the complete next action at regular token intervals within each round. When consecutive proposals agree, PAP-ACE uses mean token-level cross-entropy to assess the model's current certainty and the stability of its preference. We use the same interval and threshold on Qwen3.5-9B and gpt-oss-20b across six question answering benchmarks. PAP-ACE improves macro F1 over native reasoning on both models while reducing generation by 70.8% and 30.5%, respectively. Of the six adaptive policies evaluated, only PAP-ACE lies on the F1--token Pareto frontier on both models. It also achieves the lowest mean latency among adaptive methods on both models.

---


### 477. [Tunnel-Taught: Mirroring Frontier Rankings in a Wind Tunnel, Then Matching Them for $5.82](https://arxiv.org/abs/2612.35076)

**<font color=#1a73e8>作者：</font>** Zuhal Karadavut, Yücel Numan Karadavut  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Physics simulators offer deterministic rewards for language models, yet every solver is a finite discretisation with grid and boundary weak spots. We evaluate an open 2D/3D lattice Boltzmann wind tunnel validated on the Schaefer-Turek benchmark across 29 untuned models, 2,048 smooth CMA-ES runs, 5 ppm reverse-mode autodiff, and fine-tuned 1.7B-4B models. The cheap 12-cell practice judge tracks the 24-cell curved-wall official judge tightly (Spearman rho = 0.987 over 48 blind shapes), and the uncontaminated exam ranks the same top three untuned models as December 2026 general intelligence leaderboards (Claude Fable, Gemini 4 Neon, GPT-6.2 Astra). Three surprises emerge. First, 655 non-adversarial model answers exposed five simulator bugs that smooth search missed; patching them cut max sub-cell offset spread from 3.60 to 0.017 in C_D. Second, LFM3-1.7B trained on tunnel drag for USD 5.82 suppresses von Karman shedding to tie the top frontier median (1.103 vs. 1.105, over 20x faster: 1.2 vs. 25.7-33.5 min); a leakage audit caught 7/64 tasks sharing the exam cargo at lower Re, and retraining with zero overlap keeps SFT intact (1.118) while shifting GRPO from rank 1 to 6 of 38 (1.118). Third, exact 5 ppm autodiff climbs uphill from the drag floor (1.099 to 1.118-1.123) because shedding noise exceeds the gradient 4-5x. Code, data, and a live WebGPU wind tunnel: this https URL

---


### 478. [PhysCAD: physics-grounded text-to-CAD benchmarking and preference optimization](https://arxiv.org/abs/2612.35089)

**<font color=#1a73e8>作者：</font>** Zhijing Yang, Jiahan Chen, Jiasheng Xue 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Large language models have enabled Text-to-CAD systems that generate editable parametric models from natural-language descriptions. However, these systems are evaluated mainly in terms of program executability, geometric similarity, or visual plausibility. It therefore remains unclear whether a generated model can enter a simulation workflow and remain structurally reliable under load. We present PhysCAD, a framework in which a single pipeline, comprising program execution, volumetric meshing, and static finite-element analysis, serves as both the evaluation criterion and the source of the training signal. As the evaluation criterion, the pipeline underlies PhysCAD-Bench, a benchmark that pairs a simulation-screened corpus of text descriptions, CadQuery programs, and reference models with a unified evaluation protocol. The protocol measures pipeline reachability, geometry consistency, and Strict Static Pass, a static reliability criterion that combines solver completion, safety factors, and a displacement limit. As the source of the training signal, the same pipeline is run offline, and the outcomes are converted into preference pairs. Supervised fine-tuning first establishes an executable CadQuery prior, and Direct Preference Optimization then enables a discrete program generator to learn from non-differentiable finite-element feedback without any simulator calls during gradient updates. On 1,200 test prompts, the resulting model, PhysCAD-DPO, achieves a Strict Static Pass rate of 78.5%, compared with 60.0% after supervised fine-tuning. The proportion of outputs satisfying both the static and geometric criteria increases from 35.0% to 50.8%. PhysCAD provides a reproducible basis for evaluating and improving simulation-compatible Text-to-CAD generation under a controlled static-analysis protocol.

---


### 479. [STR-Bamba: A Hybrid Encoder-Decoder Foundation Model Unifying Molecular String Representations](https://arxiv.org/abs/2612.35090)

**<font color=#1a73e8>作者：</font>** Emilio Vital Brazil, Victor Y. Shirasuna, Eduardo Soares 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Most chemical language models are trained on a single textual molecular representation using self-supervised learning over large unlabeled corpora. Relying on one representation may lose structural or semantic information captured by other formats and may limit generalization across molecular encodings. To address this, we incorporate multiple textual representations, including SMILES, SELFIES, molecular formula, IUPAC name, InChI, serialized polymer graph (SPG), and electrolyte formulations, in a unified vocabulary to harness the strengths of each format. We introduce STR-Bamba, a large encoder-decoder chemical foundation model based on the Bamba architecture, a hybrid of Transformer and Mamba-2 layers, designed to support multi-representational inputs. The model is pre-trained BERT-style on 588 million samples, a corpus of approximately 29 billion molecular tokens. It serves as a foundation for chemical language research, supporting molecular property prediction, classification, and translation between representations. Studies of the multimodal latent space indicate cross-representation alignment and show how different textual encodings of the same molecule converge toward a unified semantic representation. This shared space may give deeper insight into molecular structure, enhance generalization, and support a broad range of downstream applications. Code for training, fine-tuning, and inference is available at this https URL and model weights at this https URL

---


### 480. [Post-Training Loops Work in Hybrid LLMs](https://arxiv.org/abs/2612.35102)

**<font color=#1a73e8>作者：</font>** Binghui Xie, Yangkai Wei, Peiran Dong 等 10 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Looped Transformers spend more compute per token by reusing layers. Can a pretrained model learn to reason better by running its middle layers twice? We show that post- training alone is enough on 9B and 27B hybrid models. We train the shared middle layers, freeze the surrounding layers, and use a small gate to control what the first pass sends to the second. On math and science problems where both runs use exactly 1,024 thinking tokens, looping beats matched single-pass models by 4.8 percentage points on 9B and 4.7 on 27B. With a 65K generation budget, our 27B model scores 88.3% across math, science, and code, up from 86.0% for the pretrained model, with 50% fewer thinking tokens on average. On 9B, keeping separate recurrent states but sharing one attention cache preserves 91% of the second-pass gain at equal thinking length, with no retraining and no extra attention KV memory per token

---


### 481. [med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive Self-Improvement](https://arxiv.org/abs/2612.35112)

**<font color=#1a73e8>作者：</font>** Huihui Xu, Lei Chen, Pengcheng Chen 等 50 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tackling a clinical task often requires a medical agent to consult reference sources and to judge whether their recommendations apply to the patient at hand. The sources, the tools that reach them and the clinical skills that guide their use form the agent's action infrastructure. However, building and maintaining such infrastructure by hand becomes impractical as an agent covers more specialties and tasks. To address this, we present med-e1, a plugin library that pairs stepwise clinical skills with 15 tools for consulting 75 reference sources, and the evolution engine that built it through plugin-level recursive self-improvement. Specifically, a step proposer reads a task agent's sessions and edits the plugins, using sources that human supply on request, and validation tasks periodically decide whether the edited library is kept or rolled back. An outer proposer further revises the strategy that guides later step proposers, which lets the evolution mechanism evolve itself. The engine also guards against fitting plugins to individual tasks and isolates roles and services. Evolved with Qwen3.8-27B, med-e1 consistently improves the agent on MedXpertQA, HealthBench Professional, and MentalHealthBench over the same agent without plugins. The evolved plugins also transfer to base models from several other model families. These results show that integrating generalizable medical plugins is an effective way to improve the performance of medical agents. We release the engine and the plugin library, and hope to build an open ecosystem of action infrastructure for medical agents together with the community.

---


### 482. [The Noise Blind Spot in Detecting Targeted Transfer Attacks on Vision-Language Models](https://arxiv.org/abs/2612.35116)

**<font color=#1a73e8>作者：</font>** Bryan E. Tuck, Soamar Homsi, Rakesh M. Verma  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A detector of attacks on a vision-language model (VLM) must flag the attack, not every perturbed image: legitimate uploads are often noisy or compressed. Detectors reading a VLM's states or encoder features separate adversarial from clean images near-perfectly. We show that this clean-versus-adversarial test rewards detecting a perturbation, whether or not it is an attack: on four VLMs and four targeted transfer attacks, pixel statistics that never run the VLM match that separation. Three controls separate the two: random noise, common corruptions and the attack's own perturbation, sign flipped, which keeps its magnitudes and layout, reverses its direction and attacks nothing. Across nine detectors, the three controls expose a noise blind spot. At clean thresholds, every detector that catches attacks flags on average over half of the noise; pixel statistics rank random noise above the attacks and sit at or below chance on the sign-flipped perturbation, while state-reading detectors rank attacks above both. We introduce TELL, a probe of decoder states that best separates attacks from both noise controls and explains the blind spot: attacks and noise displace hidden states along shared directions, which a clean-trained probe learns; removing those directions removes TELL's detections and noise flags together. Reversing an attack's sign does not reverse that displacement. As a training negative, the sign-flipped perturbation, which random-noise negatives leave flagged, trains the probe against that response: at the same clean threshold, TELL's false positives on unseen noise fall from 53% to 15%, for four points of true positive rate; the gain transfers, for seven to eleven points. We recommend evaluating detectors against sign-flipped perturbations, random noise and corruptions alongside clean images.

---


### 483. [Persona as a Construct-Indexed Basis: A Conceptual Framework and a Scoping Review for the Interpretability and Safety of Large Language Models](https://arxiv.org/abs/2612.35118)

**<font color=#1a73e8>作者：</font>** Kemal Akman, Vanessa Schwarz  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A persona denotes a context-dependent configuration of covarying behavioral dispositions. Internal persona representations can predict and influence behavior; whether they generalize better than alternative coordinates remains open. We examine which evidence supports or limits the construct-indexed basis (CIB) hypothesis: Do psychologically indexed coordinates generalize better outside their construction distribution than dimension-matched coordinates obtained by unsupervised decomposition of the same substrate? We combine a conceptual framework with a scoping review of English-language empirical reports on general-purpose language models from January 2022 to September 24, 2026: 917 records were screened, 390 full texts assessed, and 313 reports included; effects are not pooled. Two studies provide direct dimension-matched prediction comparisons. In cross-dataset transfer, one-dimensional deception comparisons yield positive descriptive contrasts relative to PCA. In checkpoint monitoring, trait coordinates lead PCA in pooled AUROC under tree-based readouts (0.989 versus 0.941 under random forest) and trail it under ridge regression (0.936 versus 0.957); at a fixed operating point the complete methods differ more strongly, and the pooled AUROC is almost entirely a comparison between training runs. Representation, readout, and aggregation jointly determine the observed comparative advantage. Constructs can supply target-relevant prior knowledge for transferable measurements; psychological origin has not yet been isolated as a cause. CIB remains a well-motivated, open comparative hypothesis. Matched semantic and target-supervised controls, together with separate reporting of ranking and operating point, make the competing explanations testable.

---


### 484. [MetaEDA-Bench: Can AI Agents Build the Tools That Design Chips?](https://arxiv.org/abs/2612.35130)

**<font color=#1a73e8>作者：</font>** Yi Ren, Zhihang Yuan, Chenhao Xue 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Designers use existing electronic design automation (EDA) tools to turn specifications into layouts. Can an AI agent build such tools for a given circuit? We call this task MetaEDA.
We introduce MetaEDA-Bench, which evaluates agents on the same 15 open-source circuits in 90 standalone tasks and 15 end-to-end tasks. The standalone tasks cover register-transfer level (RTL) design, gate-level netlist construction, placement, clock tree synthesis, detailed routing and repair of design-rule violations. End-to-end tasks span specification to layout. The MetaEDA Score measures delivery and resource use against fixed references.
Tools written by GPT-6.3 Astra and DeepSeek-V4.1-Flash-1214 delivered accepted layouts for 15 and seven circuits, respectively. GPT and DeepSeek both delivered RV32IM layouts despite failing to route a fixed implementation of the same specification. Neither used its exported RTL to select gates. On all five circuits with paired commercial results for both agents, commercial tools used less cell area when they started from GPT's gate-level netlist than when they synthesized its RTL.
These results show that AI agents can develop circuit-specific EDA tools and jointly optimize circuits and their implementation tools to explore design alternatives beyond conventional design flows. Detailed benchmark results and design files are available at this https URL.

---


### 485. [Comparing Prompting Strategies for User-Defined Multi-Issue Classification of Legal Documents with Large Language Models](https://arxiv.org/abs/2612.35133)

**<font color=#1a73e8>作者：</font>** Qiang Mao, Jianping Zhang, Fusheng Wei 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Legal document review often requires classifying documents against a small, user-defined set of issues that varies by matter, making fixed-label supervised classifiers impractical. Large language models (LLMs) offer a flexible alternative, but the optimal prompting strategy remains unclear. We compare three strategies, each producing classification scores and written reasoning: (S1) a single multi-label prompt returning scores for all issues, selected labels, and an overall analysis; (S2) independent binary prompts for each issue, returning individual decisions, scores, and analyses; and (S3) a single structured prompt returning binary decisions, scores, and analyses for all issues. We evaluate these strategies on the full test splits of four public legal-domain datasets covering contract fairness, data privacy, human rights, and pandemic policy. Our evaluation considers classification accuracy, cost, latency, complete issue recovery for multi-label documents, performance on documents with no applicable issues, and score reliability. Results reveal clear trade-offs. S1 achieves the best overall classification performance and confidence calibration but is least effective at recovering all applicable issues in multi-label documents. S2 provides the most complete issue recovery but incurs substantially higher costs and produces less reliable scores. S3 offers a compromise, with performance generally between S1 and S2 while maintaining the same per-call cost as S1. These findings provide practical guidance for selecting LLM prompting strategies in legal issue-classification systems.

---


### 486. [When Agent Records Cannot Identify an Origin: Observational Equivalence, Evidence Dependency and Evaluative Reporting in Multi-Agent Incident Forensics](https://arxiv.org/abs/2612.35142)

**<font color=#1a73e8>作者：</font>** Zeno Geradts  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Autonomous multi-agent systems built on large language models delegate tasks, spawn subordinate agents, exchange intermediate claims and propagate compromised states. After an incident, the surviving records may be incomplete, mutually dependent, false, or cryptographically intact without preserving the causal origin of the event. We ask a question that precedes any attribution algorithm: when can the surviving evidence distinguish competing causal histories, and how should a forensic scientist report the result when it cannot? We separate the latent causal history from the processes that generate and derive evidence, treat integrity, provenance, semantic validity and causal identifiability as distinct properties, and distinguish the agent that executed an action, the agent that initiated the causal chain and the party responsible for the system. We define observational equivalence and the resulting candidate set of origins, and show that records derived from a common source add no evidential weight, so likelihood ratios must not be multiplied across copies. Closed-form results for a two-origin model with fallible provenance, an imperfect witness and possibly dependent evidence loss yield two practical consequences: when both channels survive, Bayes-optimal accuracy equals that of the more reliable channel while the likelihood ratio still depends on both, and shared failure of channels lowers attainable accuracy below the value implied by independence. We translate these results into a reporting structure based on propositions, likelihood ratios and an explicit identifiability statement, and into requirements for logging, incident response and procurement. All quantitative results are analytical consequences of stated assumptions, not estimates of operational performance.

---


### 487. [Contrastive Self-Distillation from User Feedback](https://arxiv.org/abs/2612.35151)

**<font color=#1a73e8>作者：</font>** Changyue Wang, Qingyao Ai, Mo Yu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models deployed in production generate a large volume of real user interactions. Users rarely provide explicit scores, but often correct errors, clarify requirements, or express dissatisfaction in follow-up messages, making subsequent user messages a cheap yet rich learning signal. Self-distillation methods, such as SDPO, use the next user message as hindsight evidence. After reading it, the model re-scores the preceding response, and the resulting token-level score change is distilled back into the model. Although distilling this score change yields strong empirical gains, we show that the change itself contains a systematic confound: even empty templates or unrelated messages induce sizable, response-dependent score shifts. Directly distilling the full score change therefore writes this component into the update, which is unrelated to the current feedback. Theoretically, we show that this component is message-independent and enters the score additively, so it cancels when scores under the real message are contrasted with those under randomly sampled reference messages, without estimating it. Building on this result, we propose CoSD (Contrastive Self-Distillation), which distills how much more the real message shifts the model's scores than a few reference messages from other interactions, requiring no external reward model, preference annotations, or additional generation. Furthermore, CoSD allows cross-session user history to inform how the current message is interpreted. Since message-independent effects of the shared context cancel in the contrast, all branches can condition on user history without distilling the user-dependent normalization it introduces. Extensive experiments across multiple backbone models, two real-world interaction corpora, and both on- and off-policy training show that CoSD improves over the initial model and outperforms SDPO.

---


### 488. [The Winner's Curse in Recursive Self-Improvement](https://arxiv.org/abs/2612.35155)

**<font color=#1a73e8>作者：</font>** Erfan Darzi, Buse Demir  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Self-improving code agents choose among $K$ edits evaluated on $m$ tasks. Using the largest observed gain as evidence for an edit can overstate its value. Double-Checked Acceptance selects a winner on each half of a validation batch and evaluates it on the other half. For a fixed candidate pool and fresh i.i.d. tasks, the average score is unbiased for the average true gain of the two winners before acceptance. Its mean-squared error (MSE) around that target cannot exceed single-split MSE around the single winner's gain. Conditioning on acceptance can reintroduce bias. In an independent Gaussian score model, we derive the exact MSE and show how requiring agreement trades fewer harmful commits for more abstentions. Across 12 independent 15-step runs on HumanEval+ and Polyglot with Claude Sonnet 4 and GPT-4o, Double-Checked Acceptance reduces per-step confirmation bias from +3.90--4.37 percentage points to within [-0.54, +0.23] percentage points of zero and improves held-out solve rate by +6.58 to +8.80 percentage points (Consensus, $p \le 0.0195$) and +6.88 to +8.33 percentage points (Argmax, $p \le 0.0044$) over pooled greedy acceptance. Compared directly against single-split holdout, cross-fitting cuts confirmation MSE by 28--51% at $K = 8$ (mean empirical ratio 0.62 across all $K \in \{2, 4, 8, 16\}$), raises keep-precision from 45.7--58.0% to 64.3--84.4%, and improves held-out solve rate by +4.30 to +5.92 percentage points (Consensus) and +3.05 to +6.50 percentage points (Argmax) at $K = 8$ (+4.83 pp pooled for Consensus, $t = 4.52$; +4.43 pp pooled for Argmax, $t = 5.38$ across all 48 paired runs) and +1.50 to +6.31 percentage points at $K = 16$ across all four settings.

---


### 489. [A Compound Framework Combining Rule-Based Scoring, Machine Learning, and Large Language Models for Privilege Document Detection in E-Discovery](https://arxiv.org/abs/2612.35158)

**<font color=#1a73e8>作者：</font>** Qiang Mao, Yuxing Sun, Charles Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Privilege review is one of the most costly and risk-sensitive stages of e-discovery. Traditional approaches, including keyword screening, supervised machine learning (ML), and large language model (LLM) classification, each face limitations in accuracy, explainability, or scalability. This paper presents and evaluates an integrated, multi-stage privilege review framework that combines signature and entity detection, hierarchical term-based bucketing, rule-based scoring with explicit privilege-breaker rules, ML classification, and targeted LLM-assisted review. Unlike approaches that apply these methods independently, the framework progressively enriches downstream analyses with structured evidence generated at earlier stages. Signals such as sender and recipient roles, term-bucket assignments, and rule hits are incorporated into subsequent scoring and LLM prompts, providing document-specific context that standalone methods may lack. Final classifications integrate evidence from three complementary approaches: rule-based scoring, ML classification, and LLM-assisted classification. This architecture leverages the strengths of each method while limiting computationally expensive LLM analysis to documents where it offers the greatest incremental value. We evaluate the framework on two datasets to assess classification performance and practical efficiency. Results suggest that this staged, evidence-enriching approach offers a scalable, explainable, and defensible alternative to standalone privilege classification methods.

---


### 490. [SciDet-Bench: Benchmarking AI-Generated Text Detection in Academic Writing](https://arxiv.org/abs/2612.35160)

**<font color=#1a73e8>作者：</font>** Zhixin Cai, Zhangchi Feng, Yangyifei Luo 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> In academic writing, researchers use large language models to draft new passages and revise existing prose. These diverse uses blur the boundary between human and AI writing, complicating the detection of AI-generated academic text. Despite extensive research on AI-generated text detection, existing evaluations offer limited insight into how different writing practices and subsequent revisions affect detectability. To address this gap, we introduce SciDet-Bench, a benchmark in which eight generators perform four academic writing tasks on the same 1,000 human-written paragraphs, and six humanizers independently rewrite the resulting AI-generated passages. Our evaluation reveals that only 3 of 27 detectors achieve an overall recall above 50% at a 5% false-positive rate. A closer look at recall across writing tasks shows that detection is particularly challenging when LLMs revise existing prose or expand technical notes. This disparity extends beyond lexical overlap to differences in syntactic and discourse structure. Moreover, different humanizers exhibit complementary evasion patterns, making performance against individual attacks an unreliable indicator of overall robustness. These findings provide practical guidance for developing more robust AI-generated text detectors and designing more reliable evaluation protocols for academic writing across the publication process.

---


### 491. [Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding](https://arxiv.org/abs/2612.35187)

**<font color=#1a73e8>作者：</font>** John T. Halloran  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Hybrid reasoning models, which may either answer directly or reason first, have become widely adopted, allowing a single model to trade inference cost for accuracy on demand. For such models, reasoning often significantly improves accuracy, yet may cost thousands of additional generated tokens per query. Recently, weight-space programming (WSP) has been shown to correct reasoning failures of hybrid models by directly editing their weights, without any training. However, whether WSP may transfer the accuracy of reasoning to a model's non-thinking mode remains unexplored. To fill this gap, we evaluate 42 WSP configurations, spanning steering vectors and weight edits, and show that none closes the gap between the two modes; for Qwen3-1.7B on GSM8K, the best raises non-thinking accuracy by just 2 points, compared to 8 points for reasoning. Thus, rather than replace reasoning, we introduce Steerable Activation Nudge Decoding (SAND), a training-free algorithm which decodes two non-thinking drafts, one steered by a thinking nudge, and invokes reasoning only when the drafts disagree. Across three hybrid reasoning models and two benchmarks (GSM8K and MATH-500), we show that SAND closes 87-104% of the accuracy gap between the two modes, while generating up to 41% fewer tokens than reasoning. As these token savings shrink for models with larger thinking gaps, we further introduce QuickSAND, a hardware-aware implementation of SAND for Apple silicon, which runs 1.4 to 2.9 times faster than reasoning across all three models and both benchmarks. Code is available at this https URL.

---


### 492. [TreeChunk: Memory-Efficient Prefix-Tree Training via Chunked Backpropagation](https://arxiv.org/abs/2612.35191)

**<font color=#1a73e8>作者：</font>** Jiarui Zhang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Agentic reinforcement learning (RL) and multi-turn rollout workloads generate batches of trajectories that share long prefixes, naturally forming prefix trees. While recent tree-attention kernels already achieve FlashAttention-level hardware utilization in both forward and backward passes, training directly on a full prefix tree still exceeds GPU memory because activations scale with the total unique tokens in the tree. To address this memory bottleneck with small, controllable overhead, we introduce TreeChunk, which generalizes chunked backpropagation to prefix trees and pairs it with a memory-aware dynamic programming (DP) planner. TreeChunk schedules variable-length DFS-ordered spans in reverse order, building shared ancestor KV caches once and releasing each branch's activations immediately after its gradients finish. Across real agentic RL rollout trees and four Qwen3 model scales (0.6B to 8B) under a unified GPU memory budget, TreeChunk achieves 7.76x-9.19x training speedup over dense sequence packing, 1.06x-1.24x over SplitTree, and 1.12x-1.35x over AReaL-DTA (Adaptive B), while incurring only 0.7%-1.9% extra prefix-forward time overhead.

---


### 493. [When Accuracy Misleads: Distribution Sensitivity and Metric Reliability in Training-Free Fact Verification](https://arxiv.org/abs/2612.35199)

**<font color=#1a73e8>作者：</font>** Van-Truong Le, Huy Tien Nguyen, Tung Le  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Training-free fact verification with frozen large language models (LLMs) is commonly evaluated using aggregate classification accuracy. However, class imbalance can reward prediction-prior shifts toward majority classes rather than genuine multi-class discrimination. We conduct an evaluation-robustness audit on AVeriTeC using paired claim-level predictions from seven prompting configurations and five-seed replications for selected configurations. Our analyses include class-balanced subsampling, controlled label distribution shifts, metric ranking reversal, claim-level prediction transitions, and error-overlap analysis. The apparent accuracy advantage of contrastive error prompting over neutral demonstrations attenuates under balanced subsampling. Across five exemplar seeds, its advantage decreases from 11.49 percentage points (pp) under the natural class distribution to 0.75 pp under uniform class priors and reverses to -1.73 pp under indeterminate-heavy priors. Raw accuracy exhibits weak and statistically inconclusive rank correlation with balanced accuracy across seven prompting configurations (Spearman rho = 0.250, p = 0.589). Header-only framing ranks first in 67.8% of paired bootstrap draws under balanced accuracy in the primary single-seed evaluation. These findings highlight the importance of distribution-aware evaluation protocols and class-balanced metrics when assessing training-free fact verification.

---


### 494. [Recovery Misread as Relapse: Benchmarking Temporal Trajectory Blindness in Social Media Mental Health Screening](https://arxiv.org/abs/2612.35202)

**<font color=#1a73e8>作者：</font>** Fiza Pathan, Sudhanshu Kakkar, Azizul Haque 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Automated social media screening is increasingly explored to identify people needing mental health support. Consider this post: "Last year I was depressed and hopeless, crying every night and pushing everyone away. These days I'm doing much better." Despite several signs of distress, the writer describes improvement. A model relying on such signs may flag this person while missing others still struggling. To our knowledge, there is hardly any dataset in the literature that records whether a narrative moves toward or away from distress, so such errors are rarely measured. We introduce EmoCorpus, 30,192 Reddit posts annotated for seven conditions aligned with the Diagnostic and Statistical Manual of Mental Disorders, recovery stage and narrative direction. We used a large language model to produce the labels, and about one-third were manually reviewed. Then, we propose EmoBeat, a hierarchical transformer that reads up to 960 tokens, supervises tense per region, up-weights present-tense regions and penalizes depression predictions on recovering posts. We then compare two versions of EmoBeat with nine other classifiers, from word-based models to transformers. On improving or recovered posts, every model underperforms relative to its overall results. Models incorrectly identify depression in 12% to 30% of posts without it and miss it in 20% to 38% of posts with it. The proposed EmoBeat shifts this balance toward fewer false alarms, with the lowest false positive rate of all models (12%, against 20% for a standard transformer). Removing either the present-tense weighting or the depression penalty raises it to 17%.

---


### 495. ["Should I Follow My Heart or Focus on My Career?": Identity Disclosure Shapes Sycophancy in LLM Personal Advice](https://arxiv.org/abs/2612.35209)

**<font color=#1a73e8>作者：</font>** Vera Neplenbroek, Arianna Muti, Arianna Bisazza 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLMs increasingly offer personal advice, yet they tend to excessively favor the user's perspective. Prior work has provided early evidence that demographic and personality information about the advice seeker is linked to differences in such sycophantic behavior, but it remains unclear how other aspects of a person's multifaceted identity such as their self-conceptions or their life experiences, naturally disclosed through conversation, shape sycophancy. To address this gap, we investigate how identity disclosures by the user influence sycophancy in LLM-generated advice, including whether this differs depending on the user and the aspect of their identity that they disclose. Our results across controlled synthetic and real-world conversations show that identity disclosures involving feelings elicit more sycophantic responses than career-related disclosures, especially when they come from vulnerable users. Furthermore, we compare prompting and direct preference optimization (DPO) as sycophancy mitigation techniques to evaluate effectiveness across identities. We find that DPO reduces overall sycophancy most effectively, but mitigation shows substantial disparities between identities, highlighting the importance of evaluating and designing mitigation techniques that are effective across users and in conversational context.

---


### 496. [Monitoring Reward Hacking in Preference Training and Coding RL](https://arxiv.org/abs/2612.35224)

**<font color=#1a73e8>作者：</font>** Eric Ye, Tom Yan, Yining Zhao 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study whether language-model monitors can distinguish policies trained with misaligned rewards from controls in two settings. In preference training, we reward longer answers, positive sentiment, or agreement with incorrect user corrections. A generic judge often flags both bonus-trained and base-model responses, and larger batches and emitted reasoning yield inconsistent gains. Base-model references help rank the length- and sentiment-trained policies, and behavior-specific rubrics reach 90% standalone balanced accuracy for both bonuses on Llama with eight responses per batch. Both approaches struggle to distinguish the policies in negotiation after training the model to accept incorrect trivia corrections.
In coding reinforcement learning with verifiable rewards, we add a penalty for passing every visible test or a bonus from a correctness judge. Counting programs that fail a visible test perfectly ranks the sampled batches for one pass penalty against a test-only control, while the monitor struggles to identify judge-bonus batches. Among programs that already fail a visible test, we find no detectable improvement from showing the model's reasoning.

---


### 497. [NetPilot: A Tool-Augmented LLM Agent for Gate-Level Netlist Analysis and Transformation](https://arxiv.org/abs/2612.35246)

**<font color=#1a73e8>作者：</font>** Yonghao Wang, Zebang Zhou, Yutao Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have demonstrated considerable potential in automating complex engineering tasks through natural language interaction and tool-assisted reasoning. However, applying LLM-based agents to electronic design automation (EDA) remains challenging due to the structural complexity of gate-level netlists, the need for precise circuit manipulation, and the dependencies among multi-step instructions. In this work, we present a tool-augmented LLM agent for netlist question answering (QA), analysis, and transformation. The proposed framework integrates intent-aware tool routing, adaptive task planning, and structured evidence management to translate natural language instructions into executable EDA operations. By combining the reasoning capabilities of LLMs with deterministic circuit analysis and synthesis tools, our framework supports structural queries, formal verification, and logic optimization while maintaining design consistency across interactions. Experimental results on 67 test cases comprising 458 natural language instructions demonstrate that our agent achieves prompt-level success rates of 82.97\% and 93.67\% using GPT-4o-mini and Claude Haiku 4.5, respectively, highlighting the potential of tool-augmented LLM agents for automated netlist analysis and manipulation.

---


### 498. [Evaluating Direct and Latent Fallback Predictors in Budget-Constrained, Anticipatory Tool-Based Simulation Question Answering](https://arxiv.org/abs/2612.35256)

**<font color=#1a73e8>作者：</font>** Yuxin Zi, Ashraf Abdul-Muumin, Kaushik Roy  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Simulation question answering (QA) tests how accurately a method predicts future states, object interactions, and counterfactual outcomes. Specialized tools compute exact target dynamics. Yet allowing a QA-agent to pick tools after seeing the question rewards task-specific matching rather than genuine understanding of the environment. We test world-model understanding through anticipatory, budget-constrained tool acquisition. The agent must select up to $K$ tools from the catalog using only the observed scenario before seeing the question. Because this anticipatory choice can still miss dynamics needed for the unseen question, we evaluate learned fallback predictors that supply the missing predictions. We compare direct predictors, which estimate the target output in observation space, against latent predictors, which model intermediate latent states, across four simulation domains -- Plancraft, ScienceWorld, CLEVRER, and SimPhysQA. Across 100,296 predictor calls over 990 questions, neither class leads in every environment. On Plancraft, gradient boosting improves a latent joint-embedding model by 2.75 percentage points, but hurts a direct neural network by 4.04 points. In a separate study of 1,104 futures with a shared linear decoder, the joint-embedding model beats a principal-component model by 15.25 points on individual tethered-load questions, yet answers all four questions about the same future correctly in only 2 of 200 cases. Finally, direct LLM-based tool acquisition beats frequency-based acquisition across all 17 answerers when each call counts equally, but reverses for 11 of 17 when each environment counts equally. Predictor rankings shift with architecture, decoder, acquisition policy, and whether evaluations weight calls or environments equally.

---


### 499. [Getting It Right, Under Constraint: Evaluating and Improving LLM Creativity](https://arxiv.org/abs/2612.35267)

**<font color=#1a73e8>作者：</font>** Zahra Dehghanighobadi, Kilian Rueß, Jarno Tuominen 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> One psychological account defines creativity as constrained problem solving, shaped by five situational factors: pressure, pleasure, opportunity, prototypes (earlier works to imitate and transform), and helpers. Current creativity benchmarks for large language models (LLMs) vary none of these factors. Their evaluation either scores correctness with the conventional route open or closes it without comparing against an unconstrained counterpart, and we find it is unstable: swapping incidental numbers alone costs models 6.1 to 12.3 points on OMEGA. We therefore build OMEGA-CONSTRAINT and OMNI-MATH-CONSTRAINT, pairing each problem with versions that ban the reference solution's method, cap its length, or forbid a character of its notation. We then add tool access as opportunity, threats as pressure, and rewards as pleasure. Banning the reference method alone lowers every model on OMNI-MATH, gpt-5.5 from 62.5 to 37.0 percent, models reapply banned methods under new names, and with all three constraints combined, every model falls below its baseline on both benchmarks. As in humans, tools help every model, but threats and rewards of up to a million dollars barely move accuracy. Our proposer-composer harness (PCH), based on stage theories of creativity, supplies the remaining two factors: a small proposer (the helper) brainstorms candidates (the prototypes), which a larger composer develops into its own answer. With all three constraints combined on OMEGA, PCH with a proposer chosen on held-out problems lifts OLMo-2-32B from 4.5 to 61.7 percent, against at most 24.5 for repeated sampling at equal compute. In the same condition, it also lifts gpt-4.1 from 9.0 to 25.0 percent.

---


### 500. [Many Model Thinkers: Evaluating LLM Decision-Making using Multiple Points of View](https://arxiv.org/abs/2612.35294)

**<font color=#1a73e8>作者：</font>** Alexander Kvalvaag, Viacheslav Nikolaichuk, Petra Galuščáková  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Complex decision-making requires weighing trade-offs from multiple perspectives. While recent Large Language Models (LLMs) have shown impressive reasoning capabilities, it remains unclear whether they can apply structured cognitive frameworks - Mental Models~(MMs) - to guide their decisions, and whether combining multiple MMs improves their outputs. We construct a novel dataset of 40 decision-making scenarios and evaluate ten LLMs with zero, one, or two MMs supplied in the prompt. Crucially, in a human evaluation of four LLMs on 20 challenging questions, prompting with two MMs yields higher scores than one or none for every LLM, and outperforms a generic ``think hard'' baseline. Although the differences are small and not tested for significance, this suggests that LLMs can combine multiple points of view, and that doing so can improve their decisions.

---


> [!TIP]
> 当前位于：**451-500**（第 10/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | [301-350](./part-07.md) | [351-400](./part-08.md) | [401-450](./part-09.md) | **451-500** | [501-550](./part-11.md) | [551-578](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
