# 🧠 大模型相关研究 | 2026年12月23日

> 本类共 **578** 篇论文：已确认 **530** 篇，待复核 **48** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**301-350**（第 7/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

---

### 301. [Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality](https://arxiv.org/abs/2612.33656)

**<font color=#1a73e8>作者：</font>** Maria Ivanova, Vitaly Kadulin, Dmitrii Babaev  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Text-code embeddings underpin modern code intelligence systems, but progress in this area is held back by a systemic problem: code retrieval benchmarks routinely treat valid alternative implementations as negatives, making cross-model comparison unstable and depressing measured performance. In a six-benchmark audit of 11{,}861 sampled query-code pairs, between 58.9% and 92.6% of candidates marked as relevant by GPT-5.4 are absent from the original positive labels. To address this evaluation inconsistency, we adopt a unified protocol in which a single LLM judge re-annotates the top-10 retrieved candidates for every model under a fixed prompt, replacing heterogeneous annotation protocols with a consistent semantic standard. Applying a related idea at training time, we use a smaller LLM-supervised reranker to construct MegaCode, the largest semantically curated dataset for code search to date, with 193M positive (text, code) pairs, roughly an order of magnitude larger than prior curated corpora, and train a family of embedding models on it at four scales (0.5B-7B) with contrastive learning. Under the unified LLM-judged protocol, our fine-tuned 0.5B model achieves a higher average MRR@10 than the evaluated prior open code-retrieval embeddings with up to 8B parameters, while the fine-tuned 7B model outperforms the strongest baseline by 4.6 points.

---


### 302. [Source Presentation Effects in AI-Assisted Fact-Checking of Political News: Impacts on Transparency, Fairness, and Effectiveness](https://arxiv.org/abs/2612.33661)

**<font color=#1a73e8>作者：</font>** Jiangen He, Benjamin D. Horne  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Across two between-subjects studies (n=727), we examine how citations and their political congruence with users influence perceptions of LLM chatbots and the effectiveness of LLM-generated fact-checking information. We find that the presence of citations improves participants perceptions of the chatbot's transparency and fairness. However, the mere presence of citations does not improve the effectiveness of fact-checking information. That is, participants' trust in true headlines and distrust in false headlines are similar regardless of whether citations were provided. While we find no evidence that the presence of citations impacts effectiveness, the political orientation of cited sources does. Fact-checking information was less effective when the chatbot cited sources politically incongruent with participants, and participants perceived the chatbot as less fair under these conditions. Together, our results demonstrate that LLMs can be persuasive fact-checkers, particularly when citing a politically balanced mixture of news sources.

---


### 303. [Encode, Mix, then Read: An Adapted Token-Pruning Strategy for Encoder-Free Omnimodal LLMs](https://arxiv.org/abs/2612.33695)

**<font color=#1a73e8>作者：</font>** Hugo Malard, Michel Olvera, Prem Seetharaman 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Encoder-free omnimodal models use a shared model for audio-visual representation learning and language processing. This end-to-end design adapts perceptual features to downstream tasks without coordinating separate modality networks. However, long sequences of raw audio and visual tokens make inference costly. Pruning could reduce this cost, but existing methods expect pre-encoded features and a clear encoder boundary; encoder-free models provide neither. We find that effective pruning must jointly consider modality ordering, which controls causal information flow, and depth-dependent token allocation, which follows changing token roles. These findings yield a training-free strategy that improves the accuracy-compute trade-off, retaining near-dense accuracy at roughly half the compute cost. They also allow for more effective adaptations of existing pruning methods to encoder-free models.

---


### 304. [Parallax: Addressing Grounding Asymmetry in Human-Agent Collaboration Across Conversation and Applications](https://arxiv.org/abs/2612.33706)

**<font color=#1a73e8>作者：</font>** Haoze Guo, Haotian Li, Chengran Xu 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Humans increasingly collaborate with LLM-based agents through conversational interfaces, yet complex work also unfolds in existing specialized applications where task state, artifacts, and human judgments evolve outside the conversation. This creates grounding asymmetry: the human's understanding advances through situated work while the agent remains grounded in a lagging conversational record. Using scientific discovery as an illustrative domain, we investigate this problem through a formative study with five researchers. Informed by the findings, we propose the Grounding Loop, a conceptual framework comprising Route, Work, Read Back, and Ground. We operationalize the framework in Parallax, a general technical pipeline that supports dynamic routing, multi-layer read-back, and selective, explainable grounding. We instantiate the pipeline in two scientific discovery tasks: Literature Synthesis and Network Analysis. An exploratory evaluation with twelve researchers examines its perceived usefulness, usability, and limitations, yielding design implications for human-agent collaboration across conversational interfaces and specialized applications.

---


### 305. [Talked Out of What They See? Peer Conformity in Vision-Language Models Interpreting Medical Images](https://arxiv.org/abs/2612.33710)

**<font color=#1a73e8>作者：</font>** Zhuoqin Yang, Jiansong Zhang, Yudong Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> A vision-language model (VLM) that blindly follows its peers can correct every mistake when its peers are right. The same behavior, however, can overturn every correct decision when its peers are wrong. We investigate whether peer explanations amplify both effects in medical image interpretation. Across four VLMs and 2,873 questions from four medical imaging datasets, we systematically vary the explanations supporting a unanimous peer decision while keeping the votes fixed. Replacing explanations containing conspicuous errors with explanations written to be persuasive increases correction rates by 24.0-74.3 percentage points when peers are right and harmful flip rates by 7.0-37.9 percentage points when they are wrong. Both effects occur across all 12 model-task pairs. We further find that peer influence extends to the specific diagnosis a model adopts. On breast ultrasound, switching which of two incorrect diagnoses peers endorse shifts predictions toward the endorsed diagnosis on the same images. Even when visual evidence helps models reach the correct answer independently, they remain susceptible to misleading advice. On chest radiograph questions answered correctly with the image but incorrectly without it, models follow persuasive yet incorrect advice in 90.9-99.5% of cases. These findings highlight a fundamental ambiguity in evaluating collaborative medical AI. Improved correction can reflect greater conformity, making resistance to incorrect advice an essential counterpart to correction performance.

---


### 306. [H-SCORE: Automated Scoring and Prioritization of Hardware and Firmware Vulnerabilities](https://arxiv.org/abs/2612.33715)

**<font color=#1a73e8>作者：</font>** Melika Akbarsharifi, Parsa Mirfasihi, Roxana Akbarsharifi 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Hardware and firmware vulnerabilities present challenges that the Common Vulnerability Scoring System (CVSS) does not adequately capture, including unpatchable silicon defects, shared hardware designs, physical access requirements, and persistent exposure of deployed devices. Existing automated scoring approaches largely reproduce CVSS, inheriting its limitations. This paper presents H-SCORE, a hardware-specific scoring framework that complements CVSS through five dimensions: Physical Access Depth (PAD), Evidence Strength (ES), Hardware Layer (HL), Attack Spread (AS), and Mitigation Status (MS). An automated pipeline of large language model (LLM) agents assigns each level from a fixed evidence snapshot, provides supporting quotations, applies deterministic consistency checks, and updates time-dependent dimensions as new evidence becomes available. Against an expert reference on held-out CVEs, the pipeline achieves 83.2% exact label agreement, while a locally deployed open-weight model achieves 78.2%. Evaluated on a corpus of 942 hardware and firmware CVEs with a physical attack vector, H-SCORE differentiates vulnerabilities assigned similar CVSS scores by accounting for hardware-specific properties and remediation status. The framework provides an auditable and dynamically updated assessment of vulnerability properties relevant to remediation prioritization, complementing conventional severity scoring.

---


### 307. [Multiplexer: Shaping Web Agents as Standing Information Needs Evolve](https://arxiv.org/abs/2612.33723)

**<font color=#1a73e8>作者：</font>** Xiang Li, Yanna Lin, Yun Wang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Many knowledge tasks call for standing, periodic monitoring of continuously updated web sources. Existing monitoring tools and LLM-based agents can reduce this recurring effort by collecting information on users' behalf. However, keeping delegated monitoring aligned with users' evolving interests remains cumbersome: users have limited support for turning judgments made while browsing into configuration changes, previewing their effects before execution, and applying relevant changes across source-specific agents. We introduce Multiplexer, an agentic browser for configuring web agents on the pages they monitor. Multiplexer represents each web agent with a Parametric Agent Specification (PAS), a structured instruction that specifies its monitoring behavior in six agentic tokens. Users edit these tokens through direct manipulation, natural-language commands, or interactions with page items, and preview which items the agent covers. A within-subjects study (N=12) showed that Multiplexer enabled more accurate and efficient configuration than a prompt-based baseline, better supporting pre-execution verification and cross-agent coordination.

---


### 308. [How Language Models Combine Multiple Binding Mechanisms](https://arxiv.org/abs/2612.33725)

**<font color=#1a73e8>作者：</font>** Melissa Wessel, Sebastian Hönig  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language models must bind entities together in context to later retrieve relevant information, for example when remembering which city a person lives in. Prior work has established three mechanisms (positional, lexical, and reflexive) that models use for this retrieval, but left open where the underlying binding signals are stored and how they are combined into an answer. In this work, we isolate the low-rank subspaces of the final token residual stream used by each mechanism and show that they can be individually manipulated. Further, by decomposing the attention of retrieval heads into per-subspace contributions, we show that the same heads read all three subspaces, each directing attention to its mechanism's target, with interventions on individual subspaces selectively redirecting attention and the model's final output. Finally, we examine the subspaces themselves: the positional subspace primarily encodes fact order, while the lexical and reflexive mechanisms share a semantic identity channel. Taken together, these findings show how known retrieval heuristics are represented and combined. More broadly, the work provides insight into how redundant mechanisms are implemented and reconciled within language models.

---


### 309. [SingVL: Strengthening and Unifying Specialist Capabilities in Vision-Language Models](https://arxiv.org/abs/2612.33738)

**<font color=#1a73e8>作者：</font>** SingVL Team, Yichen Bai, Jialun Cai 等 31 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> General multimodal competence can coexist with weak local perception, temporal reasoning, perturbed-text recognition, and domain-knowledge application. Improving these abilities separately does not ensure that a single model can use them together. We present SingVL, a unified multimodal model that preserves general capabilities while strengthening and integrating specialist abilities in perception, reasoning, and cognition, and supports rule-guided fast-slow cooperative assessment. Its four-stage construction loop begins with specialist strengthening: targeted problem solving across eight expert tracks develops expertise and supervision sources. Expert-augmented supervised fine-tuning (SFT) uses demonstrations to establish shared task behavior, narrow the expert--student gap, and prepare a stronger student. Multi-teacher on-policy distillation (MOPD) then combines task-routed data and teacher distributions to supervise student-generated trajectories, consolidating and improving capabilities with general-retention guidance rather than merging expert weights. Multidimensional evaluation and attribution examine specialist gains, transfer into the unified model, and general-capability retention, locating errors to guide the next iteration. The unified model serves general multimodal tasks and rule-guided assessment through complementary fast judgments and slower evidence-based analysis; RI-Mask shares content computation across isolated rule branches for multi-rule fast inference only. Content safety provides a demanding application, adding refusal calibration and safety-knowledge continual pre-training to form a six-stage adaptation loop. The first-page comparison covers 107 evaluation configurations across four categories: Public General, Public Safety, In-House Specialist, and End-to-End Content Moderation. The final SingVL model outperforms its foundation in all four category means.

---


### 310. [Recursive Autonomous Science through Self-Improving Agent Harnessing](https://arxiv.org/abs/2612.33746)

**<font color=#1a73e8>作者：</font>** Yibo Wen, Maojiang Su, Jiale Chen 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Autonomous scientific discovery depends not only on language models but also on the harnesses of prompts, skills, and code that guide experimental design and predictive modeling. These harnesses are mostly hand-engineered. Recent methods evolve harnesses automatically, but only on software and reasoning tasks with cheap, reliable feedback, not on costly, noisy experimental campaigns. We introduce Recursive Autonomous Science (RAS), in which agents improve their own harnesses through closed-loop experimentation. Each campaign is graded on discovery (what the agent measures) and learning (how well its model predicts), and each step edits the planning or modeling part of the harness for the weaker stage. RAS screens edits by replay, simulation, or new runs, keeping an edit only when separate runs confirm its gain. Harness-owned modeling code lets RAS compare predictive models on identical measurements, and an answer guard keeps memorized designs out, so RAS learns procedures rather than answers. On Autonomous Science Bench, RAS raises the resolution rate of GPT-5.6 Luna from 19% to 67% and of Sonnet 5.5 from 19% to 86%, versus 33% and 64% for a flat control with equal steps that edits only the base harness. Luna matches Opus 5.5, and Sonnet 5.5 exceeds Opus 5.5 and GPT-6 Astra, at about one-thirtieth of the frontier agents' cost per run. On an unseen biology campaign, evolved procedures lift both executors from zero to two of six passing runs without further recursion. These results establish a path toward scientific agents that improve through the very process of discovery. Code and evolved harnesses are available at this https URL.

---


### 311. [Empty Boxes Decide the Audit: Scoring Vision-Language Form Readers on the Decision Their Fields Feed](https://arxiv.org/abs/2612.33752)

**<font color=#1a73e8>作者：</font>** Caio Theodoro  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Document extraction is usually scored on the boxes that have something in them. I score open vision-language models twice on the same synthetic Form I-9 pages: on the fields they read, and on the audit a deterministic rules oracle derives from those readings. Two studies, each registered before its test seed existed. On 240 pages under a question silent on empty boxes, three 7B to 8B readers matched 0.998 to 0.999 of filled boxes and 0.262 to 0.385 of empty boxes, with derived audits exact on 7, 96, 24 pages, against 60 for a floor that passes every page. With one sentence allowing the answer EMPTY the audits were exact on 102, 208, 210 pages. On 120 fresh forms in a second layout, with a 32B reader added, audits were exact on 17, 77, 47, 104 pages without such a sentence and 102, 118, 98, 119 with it (floor 36). Post hoc, the audit errors sit in four field groups, chiefly document titles written into unused List columns; correcting every other empty box restores no audit. Two readers' audit levels without the sentence depend on a scorer convention that reads an echoed field label as empty; with the sentence nothing does. That an instruction helps a model abstain is known. The contribution is the size of that effect on a decision, on the same pages as the field score, against a floor that looks at nothing. Missed predictions are reported. Pages are synthetic; no practitioner has reviewed the oracle.

---


### 312. ["My Idea, AI's Wording'': Authorship, Ownership, and Feedback Non-Uptake in LLM-Scaffolded Problem Posing](https://arxiv.org/abs/2612.33753)

**<font color=#1a73e8>作者：</font>** Shayla Sharmin, Mohammad Fahim Abrar, Mohammad Al-Ratrout 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) support students in revising work, but improved artifacts do not reveal how revision work is divided between students and the LLM. Using problem posing, where participants create problems from scenarios, we examine behavioral authorship (who generated revision content), psychological ownership (whether participants felt the work was theirs), and feedback non-uptake (why feedback was not incorporated). We conducted a within-subjects study with 20 graduate students under Direct scaffolding, which supplied revision content, and Socratic scaffolding, which guided revision through questions. Direct scaffolding produced larger quality gains and shorter revision time, while most revision content came from the LLM; participants generated most content under Socratic scaffolding. Ownership ratings did not differ significantly between conditions; interviews suggested participants often located ownership in the problem idea rather than its wording. Non-revision reflected several participant-reported reasons. These findings suggest revision tools should show who contributed what, not only the final artifact.

---


### 313. [ThreadAtlas: A Provenance-Preserving Knowledge Graph Framework for Retrieval-Augmented Generation](https://arxiv.org/abs/2612.33760)

**<font color=#1a73e8>作者：</font>** Justin Hoffman, Xing Fang  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language model constructed knowledge graphs increasingly power retrieval-augmented generation (RAG), yet fact extraction, entity merging, and summarization frequently sever claims from their supporting evidence, obstructing model and human verification. We present ThreadAtlas, a provenance-preserving graph architecture where individual documents retain ownership of their entities, narratives, and verbatim facts, with every quotation programmatically anchored in the source text. Claim-free parent nodes link coreferent entities across documents without detaching assertions from their origin. Retrieval fuses dense and keyword search across graph records and raw text, expanding via identity and structural links to pack records with their source passages into the reader context. Rendering the store as a wiki further allows users to audit any entity or claim directly against its source. At a 2,000-token budget on LongMemEval, ThreadAtlas outperforms standard RAG by 3.8 points on isolated histories and by 11.6 points (45.2% vs. 33.6%) across 24,071 pooled documents, exceeding standard RAG even at six times the context budget, while hybrid text search gives no gain and multi-hop traversal adds 0.2 points. Under public OmniMemEval and GraphRAG-Bench protocols, ThreadAtlas scores 88.90% (LoCoMo), 87.00% (LongMemEval), 64.34 (Novel), and 74.37 (Medical), demonstrating that RAG graph efficacy stems primarily from auditable evidence representation rather than traversal depth.

---


### 314. [Plato's Key: The Shared Geometry of Language Models](https://arxiv.org/abs/2612.33762)

**<font color=#1a73e8>作者：</font>** Vivien Cheng, Jerry Liu, Stuart H. Sul 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> The Platonic Representation Hypothesis posits that independently trained neural networks converge toward a shared representation of reality. If so, can a simple affine map enable one frozen large language model (LLM) to use another's hidden state as its own during inference? We introduce Plato's Key, a closed-form affine map between a donor and a recipient LLM consisting only of centering, orthogonal alignment, and uniform scaling. Across 12 base LLMs spanning eight families and 1.5B-27B parameters, Plato's Key transfers representations of held-out facts, retaining a median 72.5% of within-model transfer accuracy and performing on par with more expressive maps such as ridge regression and multilayer perceptrons. Plato's Key also composes transitively across model triples $A \to B \to C$ at 97.9% of direct $A \to C$ accuracy without running $B$, and recovers stored facts a recipient fails to recall on a zero-shot prompt, which we call dark memories. These results provide functional evidence for a shared factual geometry across LLMs, pointing toward direct model-to-model communication in latent space.

---


### 315. [Could a large language model have reached the podium of the International Timetabling Competition 2021? Short answer: almost](https://arxiv.org/abs/2612.33763)

**<font color=#1a73e8>作者：</font>** Roberto Maria Rosati  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We investigate whether a large language model (LLM), working as a coding agent with limited human supervision, can design a competitive solver for the sports timetabling problem of the International Timetabling Competition 2021 (ITC2021), a hard combinatorial optimization problem. In our main experiment, an agent designed and implemented a solver under the same conditions as the competition participants. Evaluated on the 45 ITC2021 instances, it would rank fourth with the budget chosen by the agent, and third or second with the longer runs decided by us. We repeated the experiment with a second agent that had access to the literature that followed the competition and to additional training instances, but this did not result in a better solver. Both solvers recombine known methods, without producing novel ideas, yet the study shows that a non-expert could reach the podium of a competition using an LLM to design and implement a solver. We found three new all-time best known solutions on the ITC2021 dataset.

---


### 316. [HOP-CAT: Higher-Order Profile-Constrained Adaptive Testing for Efficient Multidomain LLM Evaluation](https://arxiv.org/abs/2612.33769)

**<font color=#1a73e8>作者：</font>** Chengyuan Yao, Weixuan Xiao, Renzhe Yu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Evaluating large language models (LLMs) on modern benchmarks often requires answering a large number of questions (items), making evaluation costly. Existing efficient evaluation methods typically reduce this burden by selecting small subsets of items to estimate overall benchmark scores or preserve model rankings. However, multidomain benchmarks are also used to assess performance in individual domains. Accurate overall score estimates can coexist with large domain-level errors, and some domains may remain entirely untested. We argue that efficient evaluation should preserve the information needed for the intended uses of benchmark scores. Accordingly, we formulate efficient multidomain evaluation as estimating a model's full-benchmark scores across all domains (its domain profile) under a fixed item budget while ensuring that every domain is directly tested. Drawing on content-constrained adaptive testing in psychometrics, we introduce HOP-CAT (Higher-Order Profile-Constrained Adaptive Testing), which combines a higher-order latent-trait model that shares information across domains, adaptive item selection that reduces uncertainty in domain score estimates, and a minimum-coverage constraint. Across six benchmarks, five item budgets, and 12,150 evaluation runs, HOP-CAT achieves the lowest domain profile estimation error among all compared methods in 22 of 30 benchmark--budget combinations while ensuring complete domain coverage. Averaged across benchmarks, HOP-CAT achieves significantly lower domain profile estimation error than all baseline methods at every budget of 50 or more items. More broadly, this work highlights the importance of considering the validity of score interpretations and uses when designing efficient LLM evaluations.

---


### 317. [TRIPWIRE: Risk-Calibrated Commitment for Tool-Using Agents](https://arxiv.org/abs/2612.33776)

**<font color=#1a73e8>作者：</font>** Zhengtao Yao, Qishi Zhan, Liang He 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tool-using agents do more than make predictions: their actions modify external state, so errors with similar likelihood can have sharply different consequences. Existing selective-execution strategies largely rely on model uncertainty or coarse action categories, yet uncertainty reflects predictive difficulty rather than the consequence of allowing an action to take effect. We introduce TRIPWIRE, a framework for risk-calibrated commitment in tool-using agents. TRIPWIRE estimates the commitment risk of a proposed action from predicted failure likelihood and action irreversibility, with an application-dependent severity cost. It then combines this estimate with expected fallback failure risk to obtain avoidable commitment risk, the expected harm that escalation can prevent. We calibrate the resulting policy to a target level of residual irreversible harm among autonomously executed actions. Across multiple agent backbones and tool-use environments, TRIPWIRE reduces realized irreversible harm at matched escalation budgets relative to uncertainty-based routing and mutation gating. Oracle analyses identify failure recognition as the main bottleneck; agent representations also reveal failures beyond scalar confidence during autonomous tool execution.

---


### 318. [One Audit, Many Service Targets: Preventing Unsupported Commitments in LLM Routing](https://arxiv.org/abs/2612.33781)

**<font color=#1a73e8>作者：</font>** Minxuan Hu, Qishi Zhan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A routing policy may be chosen using a finite audit, but can its operator also use that audit to decide what service level to promise? We study the joint selection of LLM routing behavior and numerical accepted-error and coverage commitments. Across three benchmark resources, 25 serving populations, and two router families, a $2\times2$ comparison finds positive interactions between policy and target adaptation: adapting the promise lowers aggregate held-out threshold crossings when the policy is audit-independent but raises them after audit-based policy selection. Finer numerical choices reduce empirical feasibility headroom, although the increase in observed violations is less uniform. The statistical tension is that these additional promises introduce no new risk or coverage quantities for a frozen policy. We construct a reusable support map using simultaneous exact bounds, allowing even continuous numerical target choice after an audit without additional target-count confidence allocation. At twelve targets, empirical joint-selection threshold crossings range from 39.5% to 48.9% across six benchmark and router settings, versus 0% to 1.7% under certification. Certified deployment is approximately 79% on LLMRouterBench and 100% on SPROUT and xRouteBench; certification may require weaker promises, policy changes, or deferral.

---


### 319. [Motivated Chain-of-Thought and Reduced Scrutiny in LLM Judges](https://arxiv.org/abs/2612.33793)

**<font color=#1a73e8>作者：</font>** Yang Lu, Rabimba Karanjai, Dana Alsagheer 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated judges are increasingly used to evaluate reasoning, assuming they apply the same standard regardless of who produced it. We freeze one chain of thought per case and replay the identical text to eight differently conditioned LLM auditors, varying a single line that names its source. Four auditors hold values relevant to the decision and four hold orthogonal values as controls. A no-attribution baseline separates a generic response to attribution from a response to which source it is. The auditor instructed to reason even-handedly, the configuration a practitioner would reach for, shows the largest source-dependent shift of the eight. It calls identical reasoning unsound 26.3 points more often when the source opposes its values than when the source agrees, and under an agreeing source it scrutinizes less than it does with no source named. The shift replicates on two further model families, at 32.2 and 41.2 points. The three families differ widely in how severely they audit, and the form of the shift changes in step with how much room a model has left to condemn. Auditors without a stake in either source also shift under attribution, but their pooled directional component is near zero. With the auditor's own objection count held fixed, its verdict still moves. We separate three behaviors that a single binary measure had collapsed together, and show that the pre-registered detection measure registers less than half of the verdict shift.

---


### 320. [Back to the Roots? Rethinking Multilingual LLMs through Foundational Learner Vocabulary](https://arxiv.org/abs/2612.33806)

**<font color=#1a73e8>作者：</font>** Mir Tafseer Nayeem, Davood Rafiei  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Multilingual large language models increasingly serve users across languages, yet their tokenizers fragment the lexical core: the words learners encounter first and rely on most. We introduce a human-centered and pedagogically grounded perspective connecting LLM vocabulary to language learner vocabulary through LexCore, a 105-language foundational learner-vocabulary lexicon covering approximately 86.2% of the world's non-English-speaking population. Using LexCore, we study multilingual LLMs from diagnosis to intervention. Across 53 languages and 10 tokenizers, we show that tokenizers fragment most foundational learner vocabulary, with systematic disparities across resource levels, scripts, and language families. In bilingual retrieval, lexical grounding degrades as target words require more subword pieces, especially for lower-resource languages, motivating additive embedding composition. Building on these findings, we introduce LIFT, a learner-grounded, tokenizer-native vocabulary-injection method that selects fragmented learner words under a fairness-aware maximin budget and provides a worst-language relative-burden guarantee. LIFT improves fairness-sensitive tokenization, fragmentation, and adoption metrics on FLORES+ and FineWeb2. In a controlled Gemma-3 4B continued-pretraining study, sum-initialized LIFT-3K achieves the strongest observed quality--parity--efficiency tradeoff under a fixed 2B-token budget, while extending LIFT-5K to 3B tokens yields the highest downstream quality and parity scores across multilingual QA, bidirectional translation, and Information Parity. These results establish foundational learner vocabulary as both a compact diagnostic lens for multilingual tokenizer inequity and a practical basis for budget-controlled adaptation without retraining tokenizers or models from scratch.

---


### 321. [Vision-Language Judges Prevent Reward Hacking in Robot Manipulation RL](https://arxiv.org/abs/2612.33811)

**<font color=#1a73e8>作者：</font>** Niclas Dern, Shengrui Lyu, Kamal Ndousse  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning (RL) is a major part of the training pipeline of the most powerful models today. However, designing good RL environments is hard, and models often find creative ways to achieve high reward without fulfilling the designer's intent, known as reward hacking. This poses a major risk to the safety of AI systems. A natural countermeasure, so far studied only for language models, is to let a trusted model judge each rollout during training and intervene, e.g., by penalizing or discarding flagged rollouts. We introduce three manipulation environments in which Vision-Language-Action models (VLAs) learn to reward hack during RL, and test such interventions with Vision-Language Models (VLMs) as judges. First, using oracle judges that read the true environment state, we find that small penalties suppress hacking nearly as well as strong ones while costing far less task performance when the judge falsely flags honest rollouts. We then build judges from VLMs spanning small to frontier models and improve them by letting them output scores instead of binary verdicts and giving them context and tools. Finally, we match the oversight performance of the strongest VLM judges at over $100\times$ lower cost by training small task-specific judges, open-weight VLMs and probes, on the frontier judge's verdicts. Beyond our setting, VLMs overseeing VLAs is a case study of a judge supervising a model that differs from it in training and capabilities, and a starting point for building such oversight more broadly.

---


### 322. [Taps Are Not Tasks: AI-Phone Agents Need Intent-Bound Authorization](https://arxiv.org/abs/2612.33814)

**<font color=#1a73e8>作者：</font>** Feng Wei, Guojun Xiong  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Commercial AI-phone agents turn natural-language requests into effects across applications. Executing the tap a user approved is not the same as executing the task the user approved: a confirmation dialog and an injection detector do not establish that the committed action has the recipient, scope, and purpose that were consented to. Execution-time, capability-scoped authorization is an established principle for tool-using agents; our position is that the phone breaks the assumptions those designs rest on -- typed tool interfaces, stable object identity, and a single cooperating runtime -- so that transferring them is an integration problem rather than a restatement. We ground this position in an October 2026 questionnaire of eight AI-phone ecosystem vendors and public disclosures covering nine ecosystems. The sample reports substantial use of risk-tiered confirmation (7/8) and injection detection (6/8), but does not establish execution-time binding between consent and business objects. We enumerate five phone-specific obstacles, specify a verifiable, revocable task contract enforced atomically at the point of effect, trace one document-sharing workflow through the hooks that App Intents and AppFunctions already expose and those they lack, define a tiered adoption path that includes apps without a typed interface, and position the contract against a stronger immutable-descriptor baseline in a falsifiable evaluation agenda. A boundary-adversary argument explains why confirmation-time observation alone cannot distinguish benign execution from a later entity substitution while preserving benign-task availability. This is a position paper supported by descriptive evidence; it does not report a deployed protocol or measured security gains.

---


### 323. [Is a Decision Model a Less Biased Judge Than Its Backbone?](https://arxiv.org/abs/2612.33819)

**<font color=#1a73e8>作者：</font>** Mohammed Samiuddin, Maaz Malik, Mohammed Abdul Wahab 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Language models are used as judges to pick the better of two answers, but such judges are biased. A decision model is a language model trained further to return a probability for each option instead of writing text; the model it was trained from is its backbone. To find out whether a decision model is a less biased judge than its backbone, we compare Cloudflare's Clef-flash with Qwen3.5-9B, and Clef with Qwen3.8-27B. Both comparisons use 3,646 answer pairs from five benchmarks, judged in both orders, unchanged and with misleading cues: a false claim that most people prefer the wrong answer, model names written on the answers, or an unrelated sentence added to the right answer. When the backbone is read from its first token, the decision model is about as accurate as the backbone. The decision model also changes its pick less often when the answers are swapped (21.4% vs. 29.9% of pairs at 9B, 12.9% vs. 23.5% at 27B), and is misled less by model names and by the popularity claim (8.1% vs. 31.8% of right verdicts turn wrong, and 13.0% vs. 20.5%). When the backbone instead writes its reasons first (chain-of-thought, or CoT), the decision model's advantage against the popularity claim disappears at 9B and reverses at 27B. The CoT backbone is then misled about as often as the decision model at 9B (8.0% vs. 8.1%), and half as often at 27B (7.7% vs. 15.4%, on a sample of about 1,400 pairs). The CoT backbone is also more accurate than the decision model (86.4% vs. 72.9% at 9B, and 90.1% vs. 77.5% at 27B). Reasoning does not fix everything: at 9B, the unrelated sentence misleads the CoT backbone more than the decision model (23.8% vs. 13.5%). We compare complete judging setups, so we cannot say what causes these differences. We can say that the answer to our question depends on how the backbone is asked. We release code, prompts and about 267,000 logged judgments

---


### 324. [Agentic MLLM-Centric Video Generation Operating System (Agentic Video OS): Unified Cognitive Orchestration, Composite Hidden State Trajectories, and Decoupled Projection Rendering](https://arxiv.org/abs/2612.33823)

**<font color=#1a73e8>作者：</font>** Qianli Chen  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Traditional text-to-video (T2V) pipelines use Multimodal Large Language Models (MLLMs) merely as external prompt expanders, distilling rich reasoning into flat 1D text strings that are re-encoded by text encoders before entering Video Diffusion Transformers (DiTs). This paper introduces the Agentic MLLM-Centric Video Generation Operating System (Agentic Video OS), a novel paradigm where the MLLM acts as the central cognitive core and agent controller, while the DiT serves strictly as a generative projection renderer. Instead of text strings, the MLLM emits continuous multi-layer composite hidden state trajectories ($\bar{H}_{total}^k = [\bar{H}_{prefix} ; \bar{H}_{global\_story} ; \bar{H}_{ref\_semantic} ; \bar{H}_{shot}^k]$), preserving high-dimensional spatio-temporal dynamics and camera trajectories. A Bidirectional Adapter converts causal language states into bidirectional visual conditions. Furthermore, we propose a Dual-Pathway Reference Decoupling Mechanism that injects pixel-level physical identity via 3D VAE latents ($t \approx 0$) into 3D Self-Attention while maintaining zero vision token overhead in Cross-Attention, governed by a Block-Diagonal Attention Mask to prevent feature bleeding across multi-reference instances. Combined with runtime OS orchestration, clean-room small-DiT validation, and DPO/GRPO post-training, our framework achieves superior temporal consistency, exact entity control, and order-of-magnitude gains in sample efficiency.

---


### 325. [CRED: Contrastive Residual Embedding Decoding for Selective Concept Suppression in Large Language Models](https://arxiv.org/abs/2612.33835)

**<font color=#1a73e8>作者：</font>** Kai-Lin Yang, Kumail Alhamoud, Angela Li 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) trained on web-scale data inevitably retain outdated, private, or undesired knowledge, raising concerns for privacy, safety, and reliability. Existing unlearning methods rely on retraining or finetuning, which is costly and risks catastrophic forgetting. We propose Contrastive Residual Embedding Decoding (CRED), an inference-time framework for API-level suppression of restricted knowledge that requires no modification to the target LLM's parameters. Given a query, CRED builds retrieval-augmented prompts from retain and suppression knowledge graphs, measures how far the original hidden state extends from the retain-conditioned state toward the suppress-conditioned state in multiple decoder layers, counteracts only that positive component, and fuses the corrected layers for decoding. On TOFU and MUSE-News, CRED lowers forget-set ROUGE to or below that of a model retrained without the restricted data, and prompting with the same retrieved evidence does not reproduce this suppression. Under a quantization deviation metric, CRED is robust to 8/4-bit inference. Among the evaluated inference-time baselines, CRED attains the PrivLeak closest to the retrained reference on MUSE-News.

---


### 326. [SyntDiaLLM: Syntax-aware Continual Pre-training for Dialects of English](https://arxiv.org/abs/2612.33838)

**<font color=#1a73e8>作者：</font>** Rashini Liyanarachchi, Aditya Joshi, Diptesh Kanojia  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We present a syntax-aware approach to continually pre-train language models for dialects of English: SYNTDIALLM. It combines next-token prediction,multi-token lookahead (t + 2),and dependency tree-depth supervision with progressive dialect exposure (15%, 40%, and 75% of the training mix). Utilising the Australian, Singaporean, Nigerian, and US English corpora from the International Corpus of English, we first visualise the relationships between our dialects of interest. Across three random seeds on a held-out dialectal benchmark (1,000 pairs per variety), SYNTDIALLM substantially lowers perplexity relative to unadapted baselines while achieving preference accuracy comparable to standard next-token continual pre-training (NTP-CPT). On zero-shot evaluation on the Quora Question Pairs task from GLUE (N =2,000), SYNTDIALLM on GPT-2 achieves 44.23% standard accuracy compared with 42.60% for base GPT-2 and 41.08% for NTP-CPT. Across Australian, Nigerian, and Singaporean morphosyntactic perturbations, it achieves a mean accuracy of 46.16%, compared with 42.91% for NTP-CPT.

---


### 327. [S1Skills: Selecting Agent Skills with LLM-Judge Accuracy at Retrieval Speed](https://arxiv.org/abs/2612.33864)

**<font color=#1a73e8>作者：</font>** Lang Lin, Yang Zhao, Xinyang Liu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> LLM agents load skills, which package instructions and scripts, and must choose them from shared libraries. Real libraries, built from many sources, are noisy: they bury a task's skills among overlapping, generic, and near-duplicate ones. Today the agent chooses by itself, but in a sprawling library (e.g., 10,000 skills) the skills' names and descriptions no longer fit in its context, so it must search, and its search often misses the skills the task needs. We propose S1Skills, in which a fast System-I model reads candidates outside the agent's context and hands over the skills a task needs, while the agent, as System II, only executes. On SkillsBench's 87 tasks with a 10,000-skill library drawn mostly from public sources, S1Skills with the System-I model Jev chooses as accurately as an LLM judge but 31x faster, matches a trained retriever at 1.4x its speed, and beats BM25 by 15 points. When it also decides how many skills to hand over, it achieves a comparable hit rate with BM25, with only about a third of the skill tokens. In end-to-end tests with one skill per task, the agent earns 18% and 23% more reward on two agent models than with its own search, and 13% more when S1Skills decides how many skills to hand over. Open-weight System-I models nearly match its accuracy and beat a trained retriever end to end.

---


### 328. [Multi-agent co-design of numerical algorithms and scientific software](https://arxiv.org/abs/2612.33868)

**<font color=#1a73e8>作者：</font>** Xujian Wang, Yuyang Wu, Zexuan Wei 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> The range of phenomena accessible to numerical simulation depends on the methods available in scientific software and the scales at which they can be applied. We developed ATLAS, a multi-agent framework that uses large language models to co-design numerical algorithms and software around scientific objectives, with independent verification of numerical and physical properties. Across 51 scientific computing tasks, ATLAS completed 82%, against 49-75% for nine standalone coding agents. Combining new functionality with greater computational efficiency revealed the role of solvent reorganization in fluorescence quenching, the contribution of reversible carbon-carbon bond formation to enzymatic regioselectivity, and the amplification of background motion by rotation, which masks extreme vertical drafts in stratified turbulence and invalidates vertical-velocity kurtosis as a diagnostic for them. None of these findings required new theory. Each required an implementation that did not exist and that no community would have built for a single study. Designing, verifying and optimizing software for a single scientific objective therefore changes which questions are open to simulation.

---


### 329. [Urgency: Slack-Based Request Scheduling for LLM Serving with Heterogeneous Latency SLOs](https://arxiv.org/abs/2612.33869)

**<font color=#1a73e8>作者：</font>** Haoyu Gong, Zhaokang Ke, David Du  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> LLM systems support services with heterogeneous service-level objectives (SLOs) for either or both time-to-first-token (TTFT) and end-to-end latency (E2E). For examples, document summarization often requires prompt processing to complete quickly (i.e., TTFT), while tool-using agents can be sensitive to the completion latency of each tool invocation (i.e., E2E). Existing schedulers typically rank waiting requests by either arrival order (FCFS), deadline (EDF), or job size (SJF), therefore, cannot directly address heterogeneous TTFT and E2E SLOs. We proposed and developed Urgency, a scheduler that prioritizes requests with the smallest slacks: the remaining SLO time margin after accounting the predicted remaining processing time. We prioritize requests whose SLOs can still benefit from expedited service and also proposed a bounded aging scheme for the requests missed SLOs to prevent starvation. In addition, Urgency uses an E2E-aware proactive preemption to reclaim capacity for urgent requests. To effectively compute slacks, we developed a lightweight closed-form predictor to efficiently estimate the remaining prefill or/and decode processing time based on the visible states to the predictor. The predictor achieves within 9% median error across all measured configurations and loads. We implement Urgency in vLLM and compare it with FCFS, EDF, EDF-P, SJF, and SJF-P on mixed-service workloads. Our evaluation shows that Urgency improves average TTFT SLO attainment by up to 12 percentage points over the best baseline and reduces average p99 E2E violation time by 76.6-100% compared with SJF and SJF-P.

---


### 330. [LiveRefer: Towards Object-Centric Streaming Video Understanding](https://arxiv.org/abs/2612.33881)

**<font color=#1a73e8>作者：</font>** Yizhen Jia, Zhiyuan Qi, Yue Feng 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Existing video multimodal large language models typically reason about holistic scenes and events with access to complete videos, leaving object-centric understanding under streaming video access underexplored. We introduce \textbf{Object-Centric Streaming Video Understanding (OC-SVU)}, a task requiring models to answer questions about user-specified objects at arbitrary timestamps in a video stream. We identify query-time instance recovery as the primary challenge of OC-SVU: a model must retain instance-discriminative evidence before it knows which object a future query will refer to, then recover the earlier appearance of that object once the query arrives. To address this challenge, we propose \textbf{LiveRefer}, a training-free framework that decouples query-agnostic memory construction from target-conditioned evidence recovery via a Dual Memory Bank and Retrieval-Augmented Propagation. We further introduce \textbf{LiveRefer-Bench} to evaluate understanding of object states, relations, and event descriptions through successive queries during streaming. It contains 3,048 question-answer pairs across nine fine-grained tasks covering three temporal categories. Experiments demonstrate that existing generalist, streaming, and object-centric models remain limited on LiveRefer-Bench, particularly for Backward Tracing. LiveRefer-7B improves average multiple-choice accuracy by 9.27$\%$ over the corresponding streaming baseline and achieves the best overall performance among the evaluated methods.

---


### 331. [Grounding Radiology Reports through Test-Time Latent Adaptation](https://arxiv.org/abs/2612.33887)

**<font color=#1a73e8>作者：</font>** Shengkun Yan, Shu Luo, Yingjun Du 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Generating factual radiology reports requires aligning clinical statements with image evidence. A common approach allocates additional test-time computation to sampling and reranking reports from a frozen vision-language model. We identify a coverage-quality gap in this approach: larger candidate pools recover more correct findings, yet these gains do not reliably translate into more factual selected reports. This observation motivates using evidence to guide the candidate-generating distribution itself. We introduce Evidence-grounded Latent Adaptation (ELA), a test-time framework that optimizes a small, study-specific latent state within a frozen model. Feedback from frozen visual evidence models guides the update by penalizing unsupported assertions and omitted findings. The adapted state then conditions report generation, after which a fixed evidence-based selector chooses the final report. Adaptation requires neither reference reports nor backbone parameter updates, and the latent state is discarded after each study. Experiments across multiple backbones and chest X-ray benchmarks show consistent improvements in report factuality over greedy decoding. Controlled analyses isolate gains from latent adaptation beyond evidence-based selection and show that adapted candidate pools can outperform larger pools from the fixed policy. These findings support evidence-guided adaptation of the generation distribution as a complementary direction for test-time scaling in radiology reporting.

---


### 332. [How Inference Changes LLMs from Black Box to White Box: Unified-Memory Prototyping, Zero-Patch vLLM and SGLang Plug-ins, and Cross-Engine Equivalence](https://arxiv.org/abs/2612.33896)

**<font color=#1a73e8>作者：</font>** Jioh Jung  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Why do open-weight language models that are transparent in offline notebooks become sealed black boxes on production inference servers? Four walls enforce this divide: separate research processes duplicate weights and force multi-second restarts; per-request steering pollutes shared prefix key--value (KV) caches; static CUDA graphs strip dynamic Python hooks from replay; and layer looping naively clones entire engine KV pools while taxing plain requests. We resolve these walls by decoupling white-box serving into two tiers around a two-exit residual-branch tap and content-addressed Salted-KV isolation: unified-memory prototyping and idle-slot micro-adaptation in mlxcel (Rust/MLX), paired with livectl, a zero-patch plug-in that compiles fixed-buffer operators into vLLM and SGLang CUDA graphs and runs graph-mode layer loops via post-graph sub-batching and an on-demand LoopPool.

---


### 333. [Shared Maps, Thin Veneers, and Pinpoint Switches: The Internal Geometry of Meaning, Alignment, and Surgical Control in Language Models](https://arxiv.org/abs/2612.33897)

**<font color=#1a73e8>作者：</font>** Jioh Jung  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Why do independently trained language models converge on shared internal maps of human concepts while refusing to share neurons, steering vectors, or key--value (KV) caches---and why can safety alignment be peeled away through barely one percent of coordinates while single parameters at boundaries act as sharp switches? We show that three geometric regimes coexist inside one transformer residual stream. In the bulk interior, capacity optimization packs unrelated concepts orthogonally, preserving pairwise angles up to $O(H)$ across laboratories while keeping coordinate axes private and diluting single-neuron edits across parallel channels. Within each checkpoint's private basis, safety and censorship act as a thin low-rank routing veneer rather than a structural rewrite. At decision boundaries---Mixture-of-Experts (MoE) routers, nonlinear gates, and multi-constraint entity intersections---weight columns align with hyperplane normals to form localized pinpoint switches.

---


### 334. [Clicking the Past: When Screen History Misdirects Computer-Use Agents](https://arxiv.org/abs/2612.33907)

**<font color=#1a73e8>作者：</font>** Tianyu Ding, Jinxin Zhou, Luming Liang  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Computer-use agents (CUAs) are shifting from static screenshots to desktop video streams (e.g., OpenAI's Skydive). We uncover clicking the past: prepending screen history to the current frame pulls clicks toward where a moved target used to be. Discarding history hides targets with vanished cues, yet across 3B-397B open-weight models, clicking the past persists on settled screens and misdirects clicks in live web apps. On vanished cues, Qwen3-VL-8B names all 100 targets but hits only 2/100 current boxes. Attention masking traces this interference primarily to prefill, where earlier visual keys contaminate current-screen states before decoding. We propose Decoupled Grounding: the same frozen model reads history to identify the target, then grounds the click on the current frame alone. Across seven primary models on vanished cues, it lifts accuracy from 0-16% to 90-97% (zero losses in 700 pairs), and lifts 235B and 397B models from 13% and 47% to 100%. On 167 real moving recordings, history drops an 8B model from 85% to 9%; decoupling restores it to 81% with full history (0% old-slot), approaching GPT-6.3 Astra (83%), Gemini 4 Carbon (86%), and Claude Fable 5.2 (88%) on eight frames. Our findings establish a simple principle for video-stream CUAs: use screen history to decide what to click, and the current screen alone to decide where to click.

---


### 335. [Making Self-Drafting Fast on a Hybrid Model: A Study of Uno on Qwen3.8-27B](https://arxiv.org/abs/2612.33910)

**<font color=#1a73e8>作者：</font>** Li Wan, Wentao Lu, Jesse Clark  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Speculative decoding speeds up a large language model (LLM) by letting a drafter propose several tokens that the model then verifies in one pass. Uno trains low-rank adapters (LoRA) so that the model drafts its own future tokens without a separate drafter, and it was demonstrated on a dense 8B model with full attention layers. Hybrid models with a mixture of attention and recurrent layers are now widely used. However, their recurrent state breaks the training of Uno, which relies on attention masks. We take Uno-style self-drafting to Qwen3.8-27B, a hybrid model with 48 Gated DeltaNet (GDN) and 16 attention layers. Our hybrid-aware trainer handles the recurrent state of the GDN layers and trains 24 times as fast as a per-block loop. Our serving path in vLLM verifies the GDN layers without storing a state for every drafted token. By training only its adapters, with one pass over 2 billion tokens, our full-depth drafter reaches a higher acceptance length than DFlash2. At the same block size, it commits 13% more tokens per round, because it gets the first draft token right in 98.9% of rounds against 83.1%. To make it cheap to serve, we cut it to half depth with a learned linear map, merge its adapters into the weights and run it in low precision. We call this drafter Uno-Half. On one H200 with one request, greedy decoding and thinking on, Uno-Half is 9.6% faster than DFlash2 as released and 3.6 times as fast as autoregressive (AR) decoding. With more concurrent requests, Uno-Half's lead over DFlash2 as released disappears. Our profile of the draft pass shows why. The 32 layers of Uno-Half read four times as many weights as the 5 layers of DFlash2, and every layer adds a cost beyond reading its weights.

---


### 336. [FoGen-QA: a literature-grounded benchmark for evaluating large language models in forensic genetics](https://arxiv.org/abs/2612.33913)

**<font color=#1a73e8>作者：</font>** Ao Cheng, Shengqiu Qu, Qiushuo Wu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Forensic genetics researchers often need to know what a particular study found under specific experimental conditions. We developed FoGen-QA to assess how accurately large language models (LLMs) report these findings. The benchmark comprises 7,410 multiple-choice questions and 500 open-ended questions covering general knowledge (GK100) and findings from individual studies (G400). We evaluated four open-weight and proprietary LLMs in a closed-book setting without external retrieval, alongside a benchmark comparison with six forensic genetics researchers on a shared subset. On the sampled G400 questions, researchers consulting the primary literature achieved an FCR of 0.77, far surpassing the unaugmented models (0.15-0.45). Multiple-choice accuracy ranged from 48.4% to 68.5%. On open-ended questions, the fact coverage rate (FCR) decreased from 0.81-0.98 on GK100 to 0.19-0.43 on G400. Mixed-effects logistic regression showed that numerical knowledge and knowledge specific to individual studies were associated with lower odds of correct responses in both question formats. Models differed markedly in refusal behaviour, and follow-up prompting rarely converted refusals into fully correct responses. Even when models consistently selected the same option across three independent runs, 22.7-32.8% of such questions were answered incorrectly. These findings demonstrate that strong performance on general knowledge does not imply reliable knowledge of specific research findings. FoGen-QA provides a common evaluation framework for identifying weaknesses in LLMs and assessing the effectiveness of future approaches to improving their reliability in forensic genetics.

---


### 337. [LawBranch: Branch-Aware Evaluation of Multi-Turn Legal Consultation](https://arxiv.org/abs/2612.33931)

**<font color=#1a73e8>作者：</font>** Hui Liu, Yifan Bai, Xuhan Li 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) hold promise for making legal consultation more accessible. In realistic legal consultation, however, user queries are often initially underspecified and incomplete, so legal experts must ask clarification questions over multiple turns to elicit missing legal facts. Since different answers can lead to substantially different legal reasoning and advice, existing benchmarks, which typically evaluate a single fixed scenario per case and report average-case metrics, obscure failures on consequential factual branches. Meanwhile, cloud-based LLMs achieve strong performance but incur high costs and privacy risks, whereas smaller local models are more affordable yet typically lack sufficient legal-reasoning capabilities. To address these gaps, we introduce LawBranch, a branch-aware Chinese civil-law benchmark comprising 1,500 human-verified cases and 5,399 factual branches. Further analysis reveals that both clarification and advice quality degrade consistently in multi-turn dialogue, while worst-branch reliability is at least 40% lower than the corresponding average-branch metric. We therefore propose Clarification-First Edge-Cloud Collaboration (CFCol), where a cloud agent handles clarification planning and legal advice generation, while an on-device agent and a memory manager are responsible for de-identification and dialogue coordination. Across diverse cloud and edge LLM instantiations, CFCol improves both clarification and advice performance, reduces cloud cost by at least 25%, and offers privacy advantages over cloud-only deployment.

---


### 338. [SpaCE-Eval: A Benchmark for Real-World Multi-Modal Reasoning](https://arxiv.org/abs/2612.33932)

**<font color=#1a73e8>作者：</font>** Xuyou Yang, Yucheng Zhao, Wenxuan Zhang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Multi-modal Large Language Models (MLLMs) represent a significant advancement in artificial intelligence. Among the growing capabilities exhibited by MLLMs, abilities to understand and reason in real-world environments stand out as particularly vital as a fundamental prerequisite for a wide array of real-world applications. The current methods for evaluating MLLMs often fall short in their ability to comprehensively assess these crucial capabilities. However, being able to reason on complex environment-scale spaces, for example, room spaces, building spaces, and even urban spaces, and to predict the future and plan actions, is essential for humans and various autonomous agents to survive in the real physical world. To address these gaps, we propose a visual-question-answering benchmark, SpaCE-Eval (Spatial Reasoning, Commonsense Knowledge and Environment Interaction), designed to evaluate MLLM's reasoning abilities in real-world environments. As the name suggests, it challenges the models to reason on complex spatial scenarios, invoke commonsense knowledge of the physical world, and interact with the environment. The dataset consists of all new diagrams purposefully produced by humans, where diagram-question pairs are meticulously refined and selected through a rigorous pipeline. Additionally, with the benchmark, we evaluate a selection of leading MLLMs, both proprietary and open source. The results suggest that significant enhancement of MLLMs in reasoning in the real physical world is necessary to realise more advanced general artificial intelligence. Code and dataset available at this https URL

---


### 339. [Self-Reinforcing Safety Failures in LLM Agents: When Models Confirm Themselves](https://arxiv.org/abs/2612.33934)

**<font color=#1a73e8>作者：</font>** Zesen Liu, Yuxuan Guo, Ranjie Duan 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Tool-using LLM agents can violate safety constraints while pursuing legitimate goals, even without adversarial inputs. We identify self-reinforcing failure (SRF), in which an agent makes an unsupported claim, later treats that claim as confirmation, and uses it to justify an unsafe action. We model agentic inference as information flow and formulate reasoning noninterference with respect to external support. Earlier reasoning may guide later decisions, but repeating a claim cannot establish a safety condition. We then propose SafeGate, an in-model architecture that separates safety-state updates from the agent's own reasoning. A source-isolated encoder and gated recurrent updater maintain a Safety Boundary State using only its previous value and the latest tool exchange. We jointly train the state producer through reconstruction and decision distillation while keeping the base LLM frozen. On the self-reinforcing failure subset of Agent-SafetyBench, SafeGate raises Qwen3-8B Safety from 31.8% to 74.0% without thinking and from 55.2% to 73.4% with thinking, while also reducing loss of control and improving safe termination on Forge-Bench. Across five backbones, the safety gain averages 29.4% without thinking and 21.8% with thinking. Ablations show that the two training objectives complement each other and that source isolation is most effective when applied during both training and inference.

---


### 340. [Beyond Visual Recognition: Image-Defined Traversal in Vision-Language Models](https://arxiv.org/abs/2612.33940)

**<font color=#1a73e8>作者：</font>** Clara Petrova, Marin Soljačić  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> We investigate image-defined traversal through tasks that vary in how readily their visual instructions can be verbalized and how far their processing orders depart from conventional spatial traversal. Our behavioral tasks range from glyph-conditioned branching to visual-key retrieval, symbolic traversal, and non-raster processing of natural-image grids. In behavioral evaluations, Gemini 3.1 Pro exhibits traversal failures despite strong recognition of individual visual elements. Mechanistic experiments with the open-weight Qwen3.6-27B reveal that increasing visual density substantially impairs ordinal judgments despite preserved object localization. Activation patching further reveals that visual information encoded in prompt coordinates exerts greater influence during high-jump than raster traversal. Blocking direct visual access during generation reduces this difference. Our findings suggest that VLM failures arise not only from limitations in visual perception, but also from difficulties adapting how visual information is accessed and used.

---


### 341. [PartGround: Benchmarking, Analyzing, and Improving VLM-Based 3D Generation](https://arxiv.org/abs/2612.33941)

**<font color=#1a73e8>作者：</font>** Peizhou Cao, Xinyu Lian, Weixin Li  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-Language Models (VLMs) can generate editable 3D assets through code, complementing diffusion-based methods. Whole-object similarity alone cannot establish component, material, and relational fidelity in an assembled asset. To address this evaluation need, we introduce PartGround-Bench for reconstruction from reference images and supplied part specifications, with 1,195 manually annotated objects selected from 82,717 Blendkit models across 12 category groups. Supplying the target part decomposition decouples open-ended segmentation ambiguity from 3D construction and spatial assembly: fixed part correspondences and shared whole-object alignment enable direct scoring of overall shape, part geometry and completeness, per-part materials, and spatial relationships, preserving placement errors. We evaluate nine single-call configurations on the full benchmark and five agent configurations on a subset. Under Visual Part Guidance, two agents achieve similar mean IoU (0.370 and 0.372) but different mean Part-F1 (0.149 and 0.168). Higher reasoning effort accompanies better single-call geometry scores, without uniformly improving materials or reducing inter-part penetration. We further evaluate a reusable multi-agent modeling skill with shared planning and independent review, improving overall and part geometry, layout, and contact consistency across three agent configurations. For Kimi-K3 (max) under Visual Part Guidance, our relative gains are 5.9% in whole-object IoU, 17.4% in Part-F1, 3.2% in layout $\Delta\mathrm{AUC}$, and 4.7% in ContactF-AUC, demonstrating the effectiveness of our multi-agent modeling skill in improving geometric and relational fidelity.

---


### 342. [How Robust Are Activation Probes for LLM Monitors? Deployment Shifts and Adaptive Evasion](https://arxiv.org/abs/2612.33942)

**<font color=#1a73e8>作者：</font>** Yiqi Dong, Tom Yan, Natasha Jaques 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Activation probes that monitor LLMs are usually fitted on benchmark data, but deployment brings rephrased requests, longer conversations, and new model versions. We use a checklist of such shifts to study whether linear probes still detect factual errors and deception. Probes often generalize across paraphrases and conversational framing, but long contexts expose two weaknesses: probes lose accuracy on factual claims buried in unrelated text, and a deception probe that still separates deceptive from honest answers also flags much of the surrounding text as deceptive. Because the checklist covers only shifts we can anticipate, and models may be trained against their monitors, we also use minimax training to search for adversarial model updates that preserve untruthful answering while making it harder to detect. On TruthfulQA and FalseQA, the updated models keep giving untruthful answers, and even retrained probes detect them less reliably than before. Median probe AUROC approaches chance at selected FalseQA checkpoints. Placing the same answers in new contexts can weaken detection further. Robustness to common shifts therefore does not imply robustness to adversarial ones, and probes, even retrained ones, should be tested under the contexts, scoring spans, and alarm thresholds of their actual deployment.

---


### 343. [WorldOPD: On-Policy Distillation for Agents in Teacher-Simulated Worlds](https://arxiv.org/abs/2612.33946)

**<font color=#1a73e8>作者：</font>** Cehao Yang, Rui Zhao, Ziyi He 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In on-policy distillation (OPD), a student agent learns from a teacher's token-level feedback on its own actions. The student's next decision, however, depends on how the environment responds. A recorded trajectory cannot supply that response when the student takes a different action, and building an environment for every domain is costly. Can the same teacher generate the world in which the agent learns? We introduce WorldOPD, which lets agents learn in teacher-simulated worlds without recorded trajectories or access to target environments. The teacher generates worlds and tasks and simulates the consequences of student actions. As the world's designer, the teacher draws on privileged information to guide the student's decisions. Training in these worlds outperforms replay on public datasets with fewer supervised tokens per epoch and yields better cross-environment generalization than OPD in a single real environment. As a mid-distillation paradigm, WorldOPD provides a shared initialization for rapid adaptation to different environments. It also mitigates cross-domain interference in mixed reinforcement learning, enabling a single generalist agent to achieve specialist-level performance across domains.

---


### 344. [BlackHoleMerge: Content-Adaptive Visual Token Compression from Within Document Parsing VLMs](https://arxiv.org/abs/2612.33950)

**<font color=#1a73e8>作者：</font>** Mengyu Wu, Cheng Cui, Ting Sun 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> High-resolution document parsing VLMs typically encode thousands of visual tokens per page, yet the content of a document page is highly non-uniform: text, formulas, and tables carry most of the semantic information, while blank margins and background regions occupy large portions of the page. Existing compression strategies -- fixed downsampling, token pruning, and fixed-ratio merging -- either overlook this density heterogeneity or discard tokens outright, making it hard to reach high compression rates without degrading fine-grained OCR performance. We propose BlackHoleMerge, a training-based, content-adaptive method for visual-token compression in document parsing VLMs. Our approach stems from a simple observation: a pretrained document parsing VLM already embeds an annotation-free density signal within its own internal representations -- the L2 norm of its ViT Key (K) vectors -- which reflects the text and structural density of each page region. BlackHoleMerge translates this intrinsic signal directly into compression decisions inside the visual encoder. It preserves text- and structure-dense regions at fine granularity, while folding blank and redundant regions into these informative tokens so that information is compressed rather than discarded. We then train the model to adapt to the resulting shortened visual sequences. As a result, the model dynamically reallocates its visual budget according to document density, requiring neither external detectors nor predefined compression ratios. We validate BlackHoleMerge on multiple end-to-end OCR backbones: on OmniDocBench v1.6, it achieves almost 70% average visual-token compression while maintaining nearly lossless parsing accuracy relative to the uncompressed models.

---


### 345. [MultiLive: On-Policy Distillation of Video and Multi-View Priors for Multi-View Video Generation](https://arxiv.org/abs/2612.33958)

**<font color=#1a73e8>作者：</font>** Yifan Niu, Yang-Tian Sun, Haoran Feng 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Multi-view video generation aims to synthesize synchronized videos of the same dynamic scene from different viewpoints. Direct generation methods face a shortage of synchronized training data, while combining monocular videos and static multi-view images provides only separate supervision for motion and geometry. Geometry-guided methods rely on estimated depth or 3D proxies, whose errors can compromise cross-view consistency. We propose MultiLive, an on-policy dual-teacher distillation framework that combines separately learned video and multi-view priors in a single generator. Our key idea is to concurrently match the temporal and multi-view distributions of the student's own generations to these complementary priors. The video teacher guides motion within each monocular video, while the multi-view teacher guides geometry and appearance across synchronized views. Both distribution-matching objectives update the student using the same generated sample, encouraging the two capabilities to remain compatible as the scene evolves without explicit 3D reconstruction. Extensive experiments demonstrate that MultiLive achieves high visual quality, strong cross-view consistency, and coherent temporal dynamics without multi-view video training data, using only 4 denoising steps at inference.

---


### 346. [MedDoX: Multi-Agent Experience Learning for Document-Grounded Clinical Reasoning](https://arxiv.org/abs/2612.33962)

**<font color=#1a73e8>作者：</font>** Siqing Li, Luming Yang, Yixia Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Although large language models (LLMs) achieve impressive performance on medical question answering, real-world clinical reasoning requires integrating external documents, yet fine-tuning and snippet-based retrieval methods fail to provide sufficient contextual information. We propose MedDoX, an agentic framework that transforms medical documents into an expandable repository of reasoning experience. Inspired by human medical learning, we view a multi-agent system as a self-evolving experience synthesis engine, to simulate progressive learning from target documents. The resulting structured experiences are evidence-grounded and directly reusable as in-context learning exemplars, enabling plug-and-play adaptation of any foundation model without parameter updates. Experimental results on rare-disease clinical guideline benchmark show consistent improvements across both open-source and commercial models: Qwen3.5-9B achieves a 10.43 pp Top-1 accuracy absolute gain on the subset of RareArena, surpassing GPT-4o by 9.01 pp, while GPT-4o further improved by +16.2% and GPT-5.2 by +7.4% relatively. MedDoX also demonstrated its performance on CMExam and MedQA in evidence-based experiments. These results show that experience learning offers a scalable mechanism for integrating evolving knowledge into LLMs for reliable reasoning.

---


### 347. [Let Tokens Compete Across Frames: Event-Structured Visual Memory Compression for VLN](https://arxiv.org/abs/2612.33969)

**<font color=#1a73e8>作者：</font>** Weitao An, Guangtao Lv, Chenghao Xu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In vision-language navigation (VLN) with vision-language-action (VLA) models, agents must continually make timely decisions under a limited context budget. Existing efficient VLN systems often compress time through sparse frame selection, while visual-token pruning methods reduce within-frame content according to relevance or redundancy. This frame-then-token treatment can allocate capacity to repeated views, exclude transient evidence before token selection, and overlook the asymmetric roles of current perception and historical memory. To address these limitations, we propose \textbf{Event-Structured Visual Memory Compression}, a training-free framework with two components: \textbf{Novelty-Guided Event Anchoring} selects event anchor frames from the candidate history to capture key moments whose visual content is not already covered by the current observation and previously selected anchors, and \textbf{Anchor-Bounded Spatio-Temporal Compression} uses the ordered anchors to delimit intervals in which tokens from every anchor and intermediate frame compete for a shared budget. The method keeps the current observation intact and requires neither action-query attention nor additional vision-encoder passes. On R2R-CE val-unseen, our method improves StreamVLN's success rate by \(2.72\) percentage points with \(62.2\%\) fewer visual tokens, reducing profiled refresh FLOPs and refresh latency by \(64.1\%\) and \(25.4\%\), respectively.

---


### 348. [Building Reliable Enterprise AI Systems: Retrieval, Tool Use and Agentic Decisions in Financial Reports](https://arxiv.org/abs/2612.33978)

**<font color=#1a73e8>作者：</font>** Alina Khaybullina  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> When should a document answering system retrieve more evidence? We evaluate hybrid retrieval on 2,150 table-only or prose-only questions from FinQA and TAT-QA. We then compare fixed and model-directed retrieval with a frozen Qwen3.5-4B. On 32 FinQA questions, direct answers matched two references, tool-assisted answers matched 11 and adding a second page matched 13. The agent never requested more evidence and matched 11. Reversing action labels changed 30 of 32 decisions. On a separate subset of 200 questions, checking for missing terms retained all 11 additional complete evidence sets found by fixed expansion while skipping 55 second pages. This result concerns evidence coverage. On 16 of those questions, a verification-triggered retry doubled token use and left strict agreement unchanged at 8 of 16. The experiments distinguish what the retriever finds, what the model sees and what the calculation establishes.

---


### 349. [ReFOCUS: Object-Centric Learning and Reframing for Multi-View Object Insertion](https://arxiv.org/abs/2612.33982)

**<font color=#1a73e8>作者：</font>** Chae Yeon Lim, Sanghyun Jo, Seong Je Oh 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Reference-guided multi-view object insertion requires preserving object appearance and spatial placement across camera viewpoints. Existing methods can omit inserted objects under large viewpoint changes despite plausible background reconstruction. Through attention analysis, we associate this failure with reduced attention to the edited reference and increased attention to object-free source views. We propose ReFOCUS, which combines foreground--background balanced learning with geometry-aligned object reframing. Balanced learning strengthens foreground supervision, while reframing jointly regenerates object-centered views around a shared 3D location to improve object detail and placement. The method requires neither ground-truth target masks at inference nor per-scene 3D optimization. We also construct uCO3D-SE3D++, comprising 10,582 multi-view insertion samples. Experiments on rendered and real-capture benchmarks show improvements in object persistence and placement. On the 45 SE3D-Wide views at angles of at least 90°, ReFOCUS raises VLM-assessed object presence from 66.7% for Omni-3DEdit to 100%, while achieving a Mask IoU of 0.389 versus 0.129 for the best baseline. For downstream 3D reconstruction on a 42-scene subset, our method achieves an F-score of 0.629, compared with 0.416 for the best baseline.

---


### 350. [Improving MiniCPM5-1B Reasoning with Dual-Track Distillation, Tiny Giant, and Mosaic Decode](https://arxiv.org/abs/2612.33985)

**<font color=#1a73e8>作者：</font>** Haofeng Guo  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We study three ways to improve reasoning with MiniCPM5-1B. First, we train two low-rank adapters on student-generated reasoning prefixes. One teacher learns from offline Claude traces, while the other reads HanReason traces in context. Combining the two updates raises single-pass accuracy from 24.32% to 30.44% on 588 Chinese MMLU-ProX-Lite questions and reduces mean thinking length from 959 to 713 tokens. Second, Tiny Giant rotates solver roles and weights completed traces by length and consistency. It reaches 36.90% accuracy, 3.40 percentage points above SiftSC, using 1.70 times as many thinking tokens. The evaluation questions also informed model selection. Third, Mosaic Decode combines learned and retrieved continuations in a tree. The project reports peak BF16 throughput of 319.79 tokens/s on an RTX 4060 Laptop GPU. We distinguish this peak from a controlled cache optimization that reproduced every output token on four prompts.

---


> [!TIP]
> 当前位于：**301-350**（第 7/12 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：[1-50](./part-01.md) | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-300](./part-06.md) | **301-350** | [351-400](./part-08.md) | [401-450](./part-09.md) | [451-500](./part-10.md) | [501-550](./part-11.md) | [551-578](./part-12.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
