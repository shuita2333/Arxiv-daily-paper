# 🧠 大模型相关研究 | 2026年12月17日

> 本类共 **264** 篇论文：已确认 **236** 篇，待复核 **28** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-264](./part-06.md)

---

### 1. [An Evidence-Constrained Multi-Agent Framework Driven by LLM for Auditable Mechanical Design with Closed-Loop Design-Analysis Verification](https://arxiv.org/abs/2612.22966)

**<font color=#1a73e8>作者：</font>** Haoxuan Liu, Mingjiu Yang, Yaxuan Bo 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> To address issues in applying large language model (LLM) agents to long-cycle mechanical design, such as knowledge retrieved via retrieval-augmented generation (RAG) not being enforced as computational prerequisites, unreliable representation of engineering states through dialogue history, outdated results propagating due to lack of dependency-aware failure mechanisms for parameter changes, and process standards relying on fragile prompting rather than code-level enforcement, this paper proposes an evidence-constrained multi-agent framework based on LLMs to support auditable mechanical design. The framework introduces a constructive auditability paradigm comprising three interrelated mechanisms: evidence admission rules, which require every parameter to carry source, justification, rationale, and lifecycle status before downstream propagation; a dependency-aware recursive failure mechanism that recursively flags affected computations and geometric data as expired upon input changes; and a hard-coded gating mechanism at the code level that rejects invalid or incomplete operations at the tool layer. A master design agent coordinates CAD modeling and CAE analysis agents, driving Autodesk Inventor and ANSYS Workbench through an MCP bridge. Frozen parameters are compiled into modeling contracts, structurally preventing geometry generation from invalid data. The effectiveness of this approach is validated through four institutional experiments and two engineering case studies. The recursive failure mechanism reduces downstream leakage of stale values by 86.9% without any false positives. The code-level gating mechanism lowers the success rate of incorrect tool execution sequences from 9.2% to 2.6%. Both cases achieve closed-loop integration between Inventor and ANSYS with full parameter traceability.

---


### 2. [SkillRefiner: Offline Skill Refinement from Historical Agent Traces](https://arxiv.org/abs/2612.22969)

**<font color=#1a73e8>作者：</font>** Anirudh Khatry, Calvin Smith, Greg Durrett 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Skills capture procedural knowledge that helps agents solve complex tasks. Existing skill-refinement methods improve these instructions by generating new rollouts with candidate skills, which can be costly or impractical when environments are not replayable or supervision arrives only after deployment. We introduce SkillRefiner, an offline method that refines deployed agent skills from historical execution traces and observed outcomes. SkillRefiner summarizes long trajectories, clusters recurring behaviors and failure modes, and derives targeted edits from each cluster. Successful clusters reinforce effective behavior, while failure clusters produce guardrails and procedural corrections that are checked against supporting evidence. We evaluate SkillRefiner on spreadsheet manipulation, mathematical reasoning, and production pull-request review. SkillRefiner improves over both LLM- and human-authored skills across all settings while using 1.4-42x fewer refinement tokens than competing refinement methods.

---


### 3. [Beyond Getting It Done: Decoupling What Agents Achieve from How They See and Act](https://arxiv.org/abs/2612.22981)

**<font color=#1a73e8>作者：</font>** Luyang Si, Dongsheng Ma, Zhixiong Han 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Task completion and visually grounded interface control are related but distinct objectives for computer-use agents. When an agent fails a computer task, the outcome alone does not reveal whether the difficulty lies in solving the task or interacting with its interface. We introduce ScreenPlay, a benchmark of 90 tasks from six native open-source game projects, with screenshot observations, keyboard-and-mouse control, and native outcome verification. For 45 tasks, we additionally provide natural-language states and bounded symbolic actions while preserving the initial scenarios, game rules, and goals. Across five evaluated models, changing the interface changes the winner---even though every model improves. On the 45 paired tasks, GPT-6 Sol leads GUI execution at 84.4\%, yet its improved text score of 86.7\% ranks last among the five models; DeepSeek V4.1 Flash rises from 75.6\% to lead in text at 95.6\%. These aggregate gains also conceal opposing task-level effects: every model improves on Net, whereas four of five decline on Fifteen. The interface therefore shapes both the challenge agents face and the strengths the benchmark rewards.

---


### 4. [Let Solvers Reason and Models Understand: Proof-Obligation-Guided Bridging](https://arxiv.org/abs/2612.22994)

**<font color=#1a73e8>作者：</font>** Huan Sun, Zhongyu Huang, Chaozhou Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Neuro-symbolic approaches aim to combine the flexible language understanding of neural models with the rigorous reasoning of symbolic solvers. These approaches typically use a large language model (LLM) to translate the problem expressed in natural language (NL) into formal representations and a symbolic solver to reason over these representations. However, even when individual NL statements are faithfully formalized, their semantically related expressions may still be mapped to symbolically unrelated predicates, leading to failures in downstream symbolic reasoning. To overcome this challenge, we propose Proof-Obligation-Guided Bridging (POGB). During autoformalization, POGB maintains a grounding table that records the NL semantic grounding for each formal element. When the solver encounters an unresolved proof obligation, POGB identifies candidate semantic bridges and uses an LLM to evaluate them against the recorded grounding information, thereby recovering semantic relations missing from the formal representations. This design keeps all logical reasoning under the solver's control while restricting the LLM's role to autoformalization and the evaluation of candidate semantic bridges. By letting solvers reason and models understand, POGB leverages their complementary strengths to advance neuro-symbolic integration. Theoretical analysis proves the soundness of POGB, and extensive experiments on diverse logical reasoning benchmarks demonstrate its superior performance.

---


### 5. [Chain-of-Thought Reliance does not Guarantee Monitorability](https://arxiv.org/abs/2612.22997)

**<font color=#1a73e8>作者：</font>** Connor Dilgren, Sarah Wiegreffe  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> A prevailing hypothesis in chain-of-thought (CoT) monitorability, the ability of a monitor to determine whether a model is taking an undesirable action, is that models are more monitorable when working on difficult tasks. Simply increasing task difficulty increases a model's reliance on its CoT, which in turn makes the CoT more monitorable because it cannot be used for post-hoc rationalization. We find that this optimistic view often does not play out in practice. This paper presents the first systematic, empirical study of how monitorability varies with task difficulty and CoT reliance. In hint-based monitorability evaluations, which monitor for a model's usage of a biasing input feature, increasing CoT reliance does not improve monitorability, and can even reduce it by up to 30 percentage points. In some settings, this decrease is correlated with models generating longer CoTs for more difficult tasks; we propose a simple truncation heuristic that recovers up to 16 percentage points. Increased CoT reliance proves more helpful in secret-side-task evaluations, which adversarially prompt the model to complete a side task without the monitor noticing. There, increased CoT reliance eliminates a model's ability to complete the side task without verbalization. We observe other strategies for monitor evasion that are not diminished by increased CoT reliance. Overall, while increased CoT reliance can improve the narrow class of monitor errors caused by non-verbalization, it alone does not guarantee CoT monitorability.

---


### 6. [Human-LLM Workflows in Knowledge Engineering: Patterns, Design Dimensions and Opportunities](https://arxiv.org/abs/2612.23005)

**<font color=#1a73e8>作者：</font>** Lise Stork, Yihang Zhao, Antonio De Santis 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Knowledge Engineering (KE) requires knowledge engineers and subject matter experts (SMEs) to collaborate effectively to translate human expertise into formal semantic representations, a process that is difficult, time-consuming, and costly. Hybrid workflows that integrate large language models (LLMs) with human expertise aim to combine the complementary strengths of each: seeking to enhance reliability while improving scalability. Fully realising this potential, however, requires a more systematic consideration of how work is decomposed, allocated, and coordinated across human and LLM agents. This paper examines hybrid human-LLM workflows through the lens of crowdsourcing and human-AI interaction research, two fields that have studied these questions extensively. We derive design dimensions and operationalise them as a coding scheme for annotating hybrid KE workflow papers. Our analysis of 25 papers reveals that in current practice, workflows are predominantly sequential pipelines organised around coarse-grained tasks that mirror conventional KE methodology steps. Humans act primarily as operators and reviewers of LLM-generated content rather than as equal collaborators, parallel redundancy, which is a key quality mechanism in crowdsourcing, is largely absent from LLM generation steps, and task decomposition remains underexplored, limiting opportunities for targeted human oversight and quality control. Based on our analysis, we discuss gaps and underexplored design opportunities for hybrid KE workflows.

---


### 7. [Multimodal Learning Analytics for Engagement Pattern Recognition in Collaborative Learning](https://arxiv.org/abs/2612.23008)

**<font color=#1a73e8>作者：</font>** Stella Xin Yin, Zhengyuan Liu, Dion Hoe-Lian Goh 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Understanding student engagement in collaborative learning environments requires capturing multimodal interactions that unfold dynamically over time. Traditional assessments rely on static, outcome-based measures that fail to reveal the underlying mechanisms of active learning. While recent advances in multimodal learning analytics (MMLA) have begun addressing these limitations, existing approaches mainly focus on individual learners, prioritize visual signals over conversational dynamics, and reduce rich behavioral data to numerical predictions. In this paper, we address these gaps by introducing a novel hierarchical MMLA framework that leverages large language models to dynamically recognize engagement patterns in collaborative settings. Our approach moves beyond static scoring by integrating verbal dialogue and non-verbal behavioral cues, and identifies and represents evolving engagement trajectories in an interpretable, descriptive form. We demonstrate the framework's effectiveness on a dataset of 1,072 video recordings from 13 groups performing 102 pair-programming tasks in a computational thinking course. Results show that the framework effectively extracts and aggregates multimodal features to track engagement patterns. Our work presents a novel method for gaining actionable, data-driven insights into collaborative learning processes, with significant implications for pedagogical practice and intervention design.

---


### 8. [OPTAgent: From Standalone Solvers to Deployment-Aware Solver Ecosystems](https://arxiv.org/abs/2612.23020)

**<font color=#1a73e8>作者：</font>** Hanyang Jiang, Changkun Guan, Miao Li 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Much of numerical optimization research develops and evaluates individual algorithms or solver components within fixed problem settings. As a result, continued advances in numerical optimization have steadily expanded the toolbox of potential solver methods, configurations, and complementary procedures. This has made it increasingly difficult to identify which method to use on a particular problem instance. Moreover, available computational resources add an important dimension to method selection and configuration, in particular when many problems must be solved in a limited amount of time using shared resources. To address this challenge, we introduce OPTAgent, an agentic policy-synthesis framework that leverages LLMs to construct method selection and configuration policies from a toolbox of optimization solvers. During offline discovery, an LLM proposes and searches a space of compact decision-tree policies that allocates a computational budget to method(s) and their configurations to solve collections of problems. At deployment, the compiled deterministic policy replaces the LLM, avoiding the reliability risks of black-box method selection during execution.

---


### 9. [Self-Evolving LLM Counseling Agents with Auditable Human-in-the-Loop Control](https://arxiv.org/abs/2612.23032)

**<font color=#1a73e8>作者：</font>** Joongho Ahn, Moonsoo Kim  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Large language model (LLM) agents in client-facing services should improve without regressing on what already works, yet frequent revisions and shifting evaluation criteria make changes hard to trace. This paper presents a controlled self-evolution loop for LLM counseling agents and applies it to five employment counselors of a Korean artificial intelligence (AI) service. In each cycle, an AI coding assistant drafts revised counselor instructions; simulated clients converse with baseline and revised versions; a blind LLM judge, supplemented by code checks in later runs, scores the dialogues; and the revision is promoted automatically only if it passes decision rules stated before each run. Changes were tested singly, combined, then bundled into redesigns. Human reviewers set the direction of revisions and read the dialogues, and release is reserved for management. Forty-two runs, with the main comparisons re-judged under one rubric by judges from two vendors, address four research questions. (1) Instruction form mattered: situational rule sentences reduced the failures they targeted, the same knowledge given as lists did not measurably change them, and restructuring mainly reduced input length. (2) Narrow rules removed or reduced specific risky behaviors, most clearly unanswered eligibility questions. (3) Human reading revealed an echo habit that the rubric itself had rewarded. (4) Within the loop, the gains depended on how rules were combined and on the judge. On ten held-out scenarios with a protocol fixed in advance, loop-selected versions outscored production versions in all three counselor-model and judge conditions. The results suggest that counseling agents can evolve largely automatically while remaining auditable and under human control, provided that promotions are required to hold across judges.

---


### 10. [MPMMine Leaderboard: a platform for systematic evaluation of Mathematical Programming model mining algorithms](https://arxiv.org/abs/2612.23039)

**<font color=#1a73e8>作者：</font>** Tomasz P. Pawlak, Rafał Stachowiak  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Constraint Acquisition and Mathematical Programming (MP) model mining from domain knowledge artifacts have been reported in ways that are hard to compare and reproduce. This is due to the absence of broadly accepted experimental protocols, the use of bespoke benchmarks, ad-hoc quality measures, incompatible data formats, and differing MP model representations. This paper presents the MPMMine Leaderboard, a benchmarking and reporting platform that supports fair, reproducible, and statistically grounded comparisons of MP model-discovery approaches based on a common experimental basis. It runs each algorithm inside an isolated container, using a lightweight adapter to map standardized training data into implementation-specific input formats and to translate the mined MP models back into MiniZinc. Benchmarks come from the MPMMine dataset and can be executed either locally or on distributed clusters via Slurm. Evaluation uses k-fold cross validation over multiple ground-truth formulations, parameter instances, and training-set sizes, yielding informative measures along with aggregated means and confidence intervals. The platform enables researchers to study how much MP model structure can be recovered from different types of domain knowledge, such as solutions, non-solutions, natural-language descriptions, and combinations of these artifacts. It also provides an evaluation infrastructure for testing new methods against established results, supporting regression testing, ablation studies, and reproducibility. It allows controlled comparisons of otherwise incompatible implementations of entirely different approaches, including symbolic methods, evolutionary search, formal techniques, and generative AI.

---


### 11. [Fast Decisions Like Jev: Dissecting System One Modeling for Multimodal Medical Reasoning](https://arxiv.org/abs/2612.23041)

**<font color=#1a73e8>作者：</font>** Raza Imam, Dwarikanath Mahapatra, Mohammad Yaqub  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Many medical decisions are naturally bounded: selecting among diagnostic alternatives, answering structured clinical questions, or choosing among predefined findings does not require generating arbitrary text. Yet modern vision-language models (VLMs) typically approach these problems through autoregressive (AR) generation, producing an answer token by token before mapping it back to a decision. The emerging System One paradigm like Typesafe's Jev offers a different approach: when the possible outcomes are known, models can make the decision directly. However, these design choices have not been systematically disentangled for multimodal medical decision making under shared backbones, tasks, and evaluation conditions. We present Medical SysOne, a controlled empirical study of this design space across seven medical QA and VQA benchmarks. Rather than treating generation and direct decision models as two endpoints, we progressively examine what is gained by removing autoregressive decoding, learning specifically for decision making, adapting the underlying model, and ultimately moving from autoregressive to non-autoregressive (NAR) decision models. We further investigate how model confidence can support selective answering and abstention at inference time. Our study reveals that moving from generation to direct medical decisions is not a single-step improvement: choices that benefit efficiency do not necessarily produce the best predictions, and choices that improve accuracy do not always yield more reliable confidence. The resulting trade-offs also change across text and vision tasks and between AR and NAR models. These findings challenge the assumption that there is a single best route to System One medical reasoning and instead expose a set of design choices governing when generation can be removed, when decision-specific learning helps, and when a model should answer at all.

---


### 12. [From Description to Interactive VR Scene: An LLM Agent for Authoring Immersive Experiences](https://arxiv.org/abs/2612.23044)

**<font color=#1a73e8>作者：</font>** Rongqian Chen, Allison Andreyev, Xuan Wang 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Authoring interactive immersive scenes for healthcare training and patient education today requires sustained collaboration between developers, 3D-modeling artists, and clinicians, putting immersive medical visualization out of reach for most domain experts. We present an LLM-based multi-module agent that turns a single natural-language description into a fully populated, interactive VR scene, lowering the authoring barrier from code and 3D tooling to natural language commands. A closed loop between a Python reasoning core and a Unity runtime combines a frontier-LLM planner with lightweight VLM critics grounded in three orthogonal screenshots. A separate interaction layer compiles affordances and story logic into a JSON so runtime response is LLM-free. Across fifteen diverse healthcare scenarios (45 trials), the agent recovers the correct object set in every scene at 5.1 frontier-LLM calls and 113 s per trial, and generates coherent multi-beat story lines averaging 5.0 beats per scenario.

---


### 13. [Bridging the Visual-to-Code Gap in Android Fault Localization via Polyglot Code Graphs](https://arxiv.org/abs/2612.23051)

**<font color=#1a73e8>作者：</font>** Hridya Dhulipala, Tien N. Nguyen  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Functional UI bugs in Android apps are difficult to localize because they manifest as incorrect GUI behavior rather than crashes or exceptions, and their root causes often span UI interactions, XML layouts, Kotlin/Java code, resource bindings, and framework callbacks. We present Raven, a framework for localizing such bugs from issue reports. It uses a vision-language model to reconstruct UI interaction sequences from reproduction steps, screenshots, or videos, and adaptively replays them on an Android emulator to ground GUI-level symptoms in runtime evidence. It then builds an execution-guided Polyglot Heterogeneous Dependency Graph (HDG) by combining parser-derived candidate dependencies, emulator execution, and validated LLM-assisted cross-artifact links among UI actions, widgets, XML layouts, resources, Kotlin/Java code, generated bindings, and lifecycle callbacks. Finally, Raven performs iterative graph-guided root-cause analysis, progressively traversing execution-grounded HDG dependencies and inspecting connected source artifacts while retaining localization history until it identifies the code that best explains the observed failure.

---


### 14. [Artificial Intelligence for Predicting Patient Reported Outcome Measures (PROMs) Scores from Free Text: A Proof-of-Concept Study with the EuroQol-5D-3L and Transformer Models](https://arxiv.org/abs/2612.23052)

**<font color=#1a73e8>作者：</font>** Arivazhagan Karunakaran, Mehul Motani, Evangelos Kontopantelis 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Background: Patient-reported outcome measures (PROMs) typically use standardized questionnaires that may not capture individual health experiences. Natural language processing offers opportunities to predict PROM scores from free-text patient narratives, but feasibility and data requirements remain uncertain. Objective: To evaluate transformer-based models for predicting EQ-5D-3L scores from patient narratives and examine the effects of sample size, narrative length, and data augmentation. Methods: This proof-of-concept study used synthetic patient narratives representing all 243 EQ-5D-3L health states. BERT, BioBERT, and DistilBERT were fine-tuned for regression using sample sizes of 100-850, narrative lengths of 100-1000 words, and different augmentation conditions. Performance was evaluated using fivefold cross-validation and additional datasets generated by ChatGPT and DeepSeek. Results: All models predicted EQ-5D-3L scores across the evaluated configurations. Optimal performance was achieved with 850 samples and 100-word narratives, yielding a mean squared error of 0.03 (95% CI: 0.02-0.04), mean absolute error of 0.13 (95% CI: 0.13-0.15), explained variance of 0.77 (95% CI: 0.64-0.77), and intraclass correlation coefficient of 0.85 (95% CI: 0.81-0.87). Shorter narratives generally outperformed longer narratives, while data augmentation improved predictive performance. Conclusions: Transformer models show promise for predicting EQ-5D-3L scores from synthetic patient narratives. Reliable performance was observed with as few as 250 samples of approximately 100 words each. These findings provide a methodological basis for AI-based PROM assessment, although validation using real patient-authored narratives is essential before clinical implementation.

---


### 15. [VI-DFER: A Vietnamese audio-visual dataset for dynamic facial expression recognition with soft labels](https://arxiv.org/abs/2612.23063)

**<font color=#1a73e8>作者：</font>** Cong Khanh Nguyen, Vu Nhat Minh Pham, Minh Tuan Le 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Audio-visual emotion benchmarks are mostly in English or Chinese. To cover Vietnamese, we present the Vietnamese Dynamic Facial Expression Recognition dataset (VI-DFER): 13,532 in-the-wild speech clips (11.0 hours) from 881 YouTube channels. Each clip has a main face track, scene audio, and a transcript. For every clip, two multimodal large language models and three face, voice, and action-unit models score seven emotion classes. Native speakers label 500 gold clips, divided into development and test sets. On development clips, we weight the models by class-specific reliability and calibrate their combined scores to human vote shares, giving the soft label. The hard label is the human majority for 327 clips and otherwise the machine label, the top soft-label class. We select and evaluate this combination on the same gold test set. On 254 test clips with a human majority, 74.0% of machine labels match the majority. Of the 130 sampled at random, 62 of 66 machine labels that meet a confidence threshold match. The 64 clips below the threshold, flagged for review, contain 26 of 30 errors, against 14.8 expected by chance. We benchmark six audio, visual, and audio-visual baselines on five channel-disjoint folds. Unweighted average recall (UAR) against hard labels ranges from 22.92% for AudioMAE to 60.13% for ABVnet. Against human majorities, training without audio lowers both audio-visual baselines' UAR by 4.7 to 7.4 points, and soft-label training gives no consistent UAR gain despite lower cross-entropy against human votes. VI-DFER supports benchmarking recognizers and evaluating rules that flag clips for review.

---


### 16. [GaussW: Momentum with Per-Weight Step Sizes from the Weight Distribution](https://arxiv.org/abs/2612.23077)

**<font color=#1a73e8>作者：</font>** Muhammad Irfan  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Adaptive optimizers set each weight's step size from a second-moment estimate of its gradient. We study a different signal: the weight's own position in its tensor. GaussW keeps a single momentum buffer, normalises the momentum to unit root-mean-square per tensor or per row, and multiplies each coordinate's step by a Gaussian of the weight's z-score, exp(-z^2/2tau^2), applied only to steps that move the weight away from the tensor mean. Without the Gaussian it reduces to normalised momentum SGD, which gives a direct ablation. In exploratory runs, GaussW reaches a lower validation loss than tuned AdamW on a small character-level GPT (1.448 against 1.496). A confirmation fixed in advance, with settings chosen on held-out data and 8 fresh seeds, does not reproduce an advantage: the 95% intervals of the paired difference to AdamW include zero on GPT, CIFAR-10 and SST-2, while GaussW beats SGD with momentum on all three and keeps half of AdamW's optimizer state. Removing the Gaussian makes GaussW worse on both from-scratch tasks. On a language model trained in a single pass over its data, where overfitting cannot help, AdamW is better than GaussW (test loss difference +0.044, interval [+0.036, +0.052]). A variant with gradient pre-normalisation and median-based z-scores, tested under a second pre-registration on 8 further seeds, is better than AdamW on CIFAR-10 (+0.59 points) but worse on the GPT and the language model, and tied on SST-2; on those seeds GaussW itself is also behind AdamW on the GPT and SST-2. No version of GaussW we tested is better than AdamW overall. All results are from small models.

---


### 17. [Length Feedback and Reversed Sample Rankings in Direct Preference Optimization](https://arxiv.org/abs/2612.23080)

**<font color=#1a73e8>作者：</font>** Hua Qu, Yifan Li, Xiaodong Yuan 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Even when its inputs distinguish flipped from intact preference pairs, a meta-learner may assign more weight to the flips. We observe this reversal in direct preference optimization (DPO) for summarization under injected label noise. Among pairs whose observed labels favor the shorter summary, the implicit reward margin supplied to a two-network model ranks intact pairs above flips with an AUC of 0.739, whereas the learned weights yield only 0.261. A supervised outer loss can reward this reversal: when it favors shorter responses, a flipped label that conflicts with the policy can exert a particularly strong push toward brevity. In this http URL, by contrast, a length component can reverse the input-margin ranking. We derive a negative-feedback law along the length coordinate and quantify how adaptive weights attenuate it. In Llama 2 7B experiments with 30% label noise, removing the fitted length component from the weighting score (SDR) raises weight AUC from 0.266 to 0.687 among pairs originally labeled in favor of brevity. Aligning the outer length equilibrium with recent training (SH1-Align) yields 0.742 among observed preferences for brevity, compared with 0.458 for a shared-network baseline. Against a common reference, SDR and SH1-Align improve win rates over their respective baselines by 8.66 and 8.85 percentage points.

---


### 18. [FleetAlign: Aligning Embodied Multi-Agent Systems against Compounding Gray Failure](https://arxiv.org/abs/2612.23083)

**<font color=#1a73e8>作者：</font>** Wonyong Jeong, Sowon Kim, Gunhee Kim  
**<font color=#188038>arXiv所属领域：</font>** Multiagent Systems

**<font color=#5f6368>摘要：</font>**
> Multi-Agent Systems (MAS), widely studied with language-model agents, are increasingly extending to embodied agents that collaborate toward a shared goal. In these systems, agents hand off physical work, and each agent builds on the state left by its predecessors. Small errors in the resulting physical states can persist across handovers and compound through subsequent work, jeopardizing the shared goal. We term this error propagation across successive handovers Compounding Gray Failure (CGF), as errors can remain undetected even when an agent considers its own work complete. Preventing CGF is particularly challenging in real-world online scenarios, where unknown future inputs make downstream feasibility difficult to assess using geometric algorithms or predefined geometric checks alone. Existing approaches use vision-language models and world models to assess completed work, monitor execution, or predict immediate action outcomes; these checks can detect local errors yet overlook how seemingly acceptable outputs compromise downstream work. Moreover, practical deployments may combine agents from different vendors accessible only as black boxes, limiting approaches that require inspecting or modifying the agents' internal models. We therefore introduce FleetAlign, a method that aligns black-box agents' decisions with the shared goal by planning across handovers under uncertainty about future inputs. It estimates whether choices keep the acting role's remaining work attainable and, when needed, compares rollouts over sampled future inputs using a world model predicting next states and violation probabilities. We also introduce CGF-Bench, a benchmark for evaluating error propagation across online physical handovers among embodied agents, and demonstrate that FleetAlign achieves lower mean CGF and task failure degree than all evaluated baselines at larger handover scales.

---


### 19. [Reasoning Without Generation: Constraint Solving with a Frozen Decision Model and a Symbolic Controller](https://arxiv.org/abs/2612.23085)

**<font color=#1a73e8>作者：</font>** Deepak Babu Piskala  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Most language-model reasoning methods have the model write. We ask how far a frozen 4B decision model, which returns only a calibrated distribution over caller-supplied options and generates no text, can solve multi-step constraint problems. A symbolic controller owns the state, schedules queries, and locks and erases answers, but never checks a constraint or removes an option; every judgment comes from the model. It does restate the digits each Sudoku unit contains, and much of the gain depends on these unit lists. Per-solve calibration removes a label prior, and confidence-ordered decoding, masked diffusion's adaptive unmasking schedule, locks the surest answers and re-asks. On 60 held-out 9$\times$9 puzzles this solves 15/60 (95% CI 16-37%), while one-shot prediction and Qwen3-4B reasoning under a 16k-token budget, which most of its chains exhaust, solve none. The model made no errors on locked cells whose digit can be read off the unit lists (683/683) and was right on 53% of unforced ones. Supervised readout heads raise solves to 23/60. On ZebraLogic the procedure more than doubles one-shot solves (27/200 to 61/200), but Qwen3-4B with thinking solves more on 50 puzzles (33/50 vs. 15/50).

---


### 20. [Can a weight editor still identify its target after quantization?](https://arxiv.org/abs/2612.23086)

**<font color=#1a73e8>作者：</font>** Dekun Yang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> A language model can keep every tested answer after compression while losing the information a particular editor needs to decide whom to update. We study corrections that identify an employee by a previous assignment. A valid move requires exactly one holder. We encode site counts in a single existing projection and prove that, under a span condition, a rank-one perturbation can change the inferred counts while preserving every logit along fixed transcripts. We derive an integer uniqueness test and a sharp worst-case bound for concentrating the count response into one column during storage. On 48 new panels, a direct readout restores all decision triples for Qwen2.5-3B-Instruct after four-bit rounding. On SmolLM2-135M-Instruct, the same readout passes no panel with a dense probe and all 48 with a coordinate probe. The model also answers correctly for both movers on 29 panels. In a separate 32-panel SmolLM2 experiment, a storage-only reflection preserves all outward and return decisions on every panel, compared with none for an angle-matched random reflection. Stochastic rounding also preserves every decision cycle. Only ten aligned panels recover all four mover answers, and none recovers every person's answers across the cycle. These results separate the information required to authorize an edit from the information required to generate its consequences.

---


### 21. [Asymmetric 2D Transform-Coding Autoencoders for Low-Compute LLM Weight Compression](https://arxiv.org/abs/2612.23087)

**<font color=#1a73e8>作者：</font>** Harsh Kumar  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Compressing the weights of Large Language Models (LLMs) with learned autoencoders promises a single tiny shared codec instead of per-layer codebooks or heavy matrix factorizations. However, we identify two barriers that limit naive weight autoencoders: (1) continuous dimensionality-reducing bottlenecks (2x latent reduction in FP16) hit an information-theoretic approx 3.01 dB Signal-to-Noise Ratio (SNR) ceiling because trained LLM weight tiles are locally near-white rather than low-pass like natural images; and (2) standard Conv2d/ConvTranspose2d codecs require hundreds of multiply-accumulate operations (MACs) per reconstructed weight, making dequantization far costlier than microscaling formats such as MXFP6.
We propose 2D-TCAE (2D Transform-Coding Autoencoder), an asymmetric single-codec architecture shared across all target linear layers of an LLM. Offline, a depthwise-separable 2D Conv encoder (98.5 MACs/weight) predicts residual outlier-smoothing corrections around an orthogonal 4x4 Walsh--Hadamard backbone over 8x8 weight tiles (64 dimensions preserved), trained under Straight-Through Estimator (STE) quantization and variance-normalized NMSE loss. Online, a lightweight split-matrix nonlinear decoder combines grouped 1x1 convolutions, SiLU activation, a zero-MAC cross-group transpose shuffle, and the inverse 4x4 Hadamard transform in only 8.0 MACs/weight (of which 4.0 are multiply-free additions) using fewer than 5K codec parameters (4,784 trainable parameters) for the entire model. Across INT8 (8.25 BPW) and packed INT4 (4.25 BPW) regimes, 2D-TCAE bridges the gap between neural weight codecs and fast hardware-friendly quantization.

---


### 22. [Large Language Models as Graph Computational Solvers via Topology-aware Residual Attention](https://arxiv.org/abs/2612.23088)

**<font color=#1a73e8>作者：</font>** Wei Zhuo, Siqiang Luo  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) increasingly serve as general-purpose reasoning engines, yet they remain unreliable on graph computation tasks whose inputs are discrete, permutation-equivalent, and algorithmic. We propose TRACER, a post-training framework that turns LLMs into native graph computational solvers. Our central thesis is that graph computation failures arise from mismatches within the Transformer computation itself: token order obscures graph symmetries, self-attention is biased toward textual proximity instead of graph topology, and autoregressive decoding weakly constrains algorithmic traces. TRACER addresses these challenges at three coupled levels. At the input level, we introduce permutation-invariant graph encoding, which encourages the LLM to map different serialization variants of a graph to a shared internal graph representation, thereby preserving graph symmetries. At the representation level, we enhance self-attention with the Topology-aware Residual Attention mechanism to inject graph topological signals into the attention kernel. At the reasoning level, we employ process-reward RL to encourage faithful execution of graph algorithmic traces. Across linear-time, polynomial-time, and NP-complete graph tasks, TRACER delivers substantial gains over baselines. These results suggest that equipping LLMs with graph-aware internal computation offers a practical path toward reliable neural solvers for structured algorithmic reasoning.

---


### 23. [PACE: Progress-Aware Curriculum from Execution Feedback for Agentic Reinforcement Learning](https://arxiv.org/abs/2612.23090)

**<font color=#1a73e8>作者：</font>** Hongyu Wang, Li Wang, Zhechen He 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Reinforcement learning for LLM agents is costly because trajectory collection requires repeated model generation and environment interaction. Partial rollouts from historical pre-error contexts avoid regenerating prefixes and concentrate exploration near failures, but their allocation must account for learning progress across failure modes and the changing relevance of historical contexts to the evolving policy. We propose PACE, a Progress-Aware Curriculum from Execution Feedback that combines hierarchical curriculum scheduling, skill-conditioned on-policy self-distillation, and error-incidence-weighted policy updates. PACE maintains a pool of pre-error contexts grouped by task type and diagnosed error type, then prioritizes categories with larger recent reductions in diagnosed error incidence. Within each selected category, it favors contexts with lower prefix policy drift, less recent reuse, and larger predictive entropy differences relative to the task's initial context. The current policy learns jointly from fresh partial and full-task rollouts using outcome advantages and skill-derived token-level advantages, with current category error incidence scaling their combination for local updates. Full-task rollouts preserve learning from initial states and continually refresh the error statistics and context pool. Experiments on ALFWorld, WebShop, and search-based question answering across two model sizes demonstrate the effectiveness of PACE.

---


### 24. [VulRef: Historical Fixes as References Help LLMs Tell Vulnerable Code from Its Patch](https://arxiv.org/abs/2612.23103)

**<font color=#1a73e8>作者：</font>** Wenjing Cai, Hao Han, Weisong Sun 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs)often fail to dis-tinguish vulnerable functions from their patched versions. On 435 Prime Vul test pairs, Qwen3.8-Max with chain-of-thought prompting fags both versions in 329 pairs (76%). We present Vu LREF, a two-stage vulnerability detector that uses historical fixes as references. An LLM-free index built from code property graphs retrieves three training fixes by matching patch-modified operations to operations in the target function. Each retrieved fix islinked to the matching target operation and I presented to the LLM as a code diff. The LLM audits the target using these fixes,and a second-stage protection check re-examines each flagged function. In a preregistered same-model evaluation, Vu LREF cor-rectly distinguishes 96 of 435 Prime Vul pairs (22.1%), compared with 55 (12.6%) for chain-of-thought prompting (95% CI for the 9.4-point difference:5.7-13.2; significant in all three runs). It raises MCC from 0.122 to 0.204 with 1.81 LLM calls per function,thehighest MCC among the compared detectors; the multi-agent and retrieval-augmented baselines need 2.2andabout12 times as many calls. On Pair Vul, Vu LREF correctly distinguishes 183of 586 pairs (31.2%), compared with 107 (18.3%), a statistically significant improvement.

---


### 25. [What Should a Planner Tell an Action Model? An Empirical Study of Context Conditioning in Vision-Language-Action Models](https://arxiv.org/abs/2612.23105)

**<font color=#1a73e8>作者：</font>** Shuai Liu, Jiawei Gu, Li Siyao 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> In agentic robotic systems, a vision-language model (VLM) planner can call a vision-language-action (VLA) model as a tool to execute instructions. This division of labor raises a natural question: what should the VLM tell the VLA? Existing work shows that added text can help, but bundles text cues, phrasings, and training recipes together without isolating what actually matters. To uncover the properties of context conditioning in VLAs, we decompose context into four levels (perception, knowledge, memory, and prediction) and vary one factor at a time across six VLA families and three benchmarks through controlled experiments. Across the tested settings, we find that (1) visible details fail and only unobserved information helps when trained in, (2) VLAs encode useless text anyway, with layer-wise probing showing even zero-gain text carried into action prediction, (3) redundant context is not free, as longer rewrites and alternative formats add no consistent gain, yet success can still drop by up to 91 points when it is removed, and (4) in our main comparison on seven RoboMME tasks, training VLAs on full outputs from 9B and 27B planners improves success by 15 to 35 points over instruction only. When only the current subgoal is passed, VLAs trained on ground-truth subgoals also benefit from both planners. These findings suggest passing concise, action-relevant information the policy cannot see or infer and matching training to the context provided at deployment.

---


### 26. [Would It Say That About Any System? Swap Tests Expose Generic Credit in LLM Threat-Model Evaluation](https://arxiv.org/abs/2612.23106)

**<font color=#1a73e8>作者：</font>** Samrudh Vandakudari, Pranav Aggarwal  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> LLM threat-modelling tools are usually scored by coverage: the fraction of an expert's threat list that the model reproduces, as decided by an LLM judge. Coverage cannot tell a threat model written for this system from one that would fit any system. We add three cheap controls to an existing benchmark, ACSE-Eval: a swap test, which scores each output against a different system's expert list; a fixed checklist of 20 generic STRIDE cloud threats, scored like a model; and two model-free component templates that attach canned threats to the system's own components. Lenient coverage, our approximation of common practice, does not reliably separate the checklist from nine frontier and open-weight models: one judge ranks it first of ten, another eighth. Under a strict, component-aware judge, validated on near-miss decoys and in moderate agreement with adjudicated human labels (kappa 0.44-0.57), every model's swap-discounted specificity beats the checklist's by +0.43 to +0.68 on 20 pilot systems. Lists that only name the system's components reach most of that margin: on all 100 systems, models beat the better template by +0.11 to +0.24 and, at an equal 20-threat cap, the strongest single model-free list each judge scored by +0.11 to +0.17 and +0.11 to +0.21, every CI above zero. About one expert threat in ten is reached by a model but by none of eight model-free lists pooled (about 135 threats per system), an upper bound on what such lists leave; on the pilot, about half of what models add beyond the checklist and templates is also reached from the system's name alone. On ten CNCF projects, the margin over a component-named cloud-native checklist, not written blind, is not significant after correction. Judges rank models differently, so specificity should test models against baselines, not rank them. We release code, data, human labels and all generations.

---


### 27. [Subliminal Priming: Models Trained on Mixture Preference Data are More Susceptible to Subliminal Transfer](https://arxiv.org/abs/2612.23123)

**<font color=#1a73e8>作者：</font>** Yitian Sun, Yuxiao Li  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Subliminal learning transfers a behavioral trait from a teacher model to a student model through semantically unrelated data, such as number sequences, but the transfer typically requires more than 10k unique rows of data. We ask whether this data cost is paid separately for each trait or is shared across traits and can be paid in advance. We study this with \emph{subliminal priming}: a model is first finetuned on pooled number data from 50 teachers, each prompted to prefer a different item, none of which is the target trait, and then on data from a teacher that prefers the target. On Llama-3.1-8B and Qwen2.5-7B, priming with animal-preferring teachers lowers the number of unique rows needed for transfer by $\gtrsim 10$ times. Priming with teachers that prefer generic nouns from unrelated categories lowers it by $\gtrsim 3$ times, while priming with unbiased teachers raises it. A single primed model lowers the thresholds for several target traits, so most of the data cost is shared, and a generic preference in the teachers is sufficient. In activation space, the shift vectors of all biased teachers align with a shared preference direction; priming slowly builds a component along it, which the installing stage then grows quickly. How susceptible a model is to subliminal transfer therefore depends on its finetuning history, not only on subliminal data associated with the trait.

---


### 28. [Numbers Matter: Rethinking Numerical Reasoning for CAD Generation](https://arxiv.org/abs/2612.23178)

**<font color=#1a73e8>作者：</font>** Zhenshan Tan, Kesen Zhao, Zhouli Yu 等 14 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent advances in multimodal large language models have enabled the generation of executable parametric CAD programs from images, combining modeling operations with numerical parameters. Yet, knowing which operations to perform is not enough to reconstruct the correct geometry; the numerical parameters determine what these operations actually construct. Unlike ordinary text, CAD numbers are continuous and spatially interdependent, jointly defining the final 3D shape. While existing methods largely focus on planning modeling operations, numerical parameters are still commonly predicted as text tokens, without fully capturing their underlying structure. To address this, we propose NumCAD, which models numerical structure both across parameters and within individual values. First, we propose a Numeric Structure-Aware Loss that incorporates numerical proximity and place-value information into token-level supervision through digit-wise interval distances. Second, we introduce a Numeric Blueprint that establishes the coarse spatial layout of each construction step in a canonical coordinate system, guiding precise parameter generation. Furthermore, we leverage the executability of CAD programs to develop geometry-feedback-guided self-distillation, which selects high-quality construction trajectories through geometric verification and distills them back into the model. Experimental results show that our method outperforms existing approaches conditioned on both multi-view images and point clouds, despite using only a single image as input. Project link: this https URL.

---


### 29. [Evidence-Bound Is Not Evidence-Sufficient: Quote-Gated Findings and In-Code Scope Enforcement in an LLM Security-Testing Agent](https://arxiv.org/abs/2612.23195)

**<font color=#1a73e8>作者：</font>** Juhani Merilehto  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agents built on large language models (LLMs) now run security tools against live systems. Their safeguards usually live in the prompt, so the model is trusted to stay in scope and to report only what it observed. We evaluate the opposite design in ARTEX Lite, an open-source agent that enforces both properties in code: every connection passes a deny-by-default scope gate, and a finding is accepted only if each quote it cites occurs verbatim in a stored response. Across 29 runs (29.2M tokens) with two GLM models against OWASP Juice Shop, the VAmPI vulnerable API and a hardened VAmPI control, we adjudicated all 230 accepted findings by hand against their stored evidence. The quote gate works as designed: it rejected 14 of 269 report attempts (fabricated or misremembered quotes), and the agent re-cited correctly in 12 of those. Yet 18 accepted findings (7.8%) are not supported by the evidence they cite, even though every quote is genuine. In 16 of the 18 the claim concerns authentication or authorization, and in 15 the missing piece is a control request, for example an "alg=none token accepted" on an endpoint that requires no token at all. In engagement mode, all 26 state-changing requests were approved by the operator first, and no out-of-scope host was contacted. Content the agent does not fetch from the target, from third-party programs or created inside the browser, was the weak seam for both guarantees: 7 of 23 egress tricks reached an out-of-scope canary by switching off the enforced proxy, and echo, curl -w or a page's blob: fetch could launder chosen text past the quote gate. We closed all three paths. Applied to all 230 findings, strict differential-evidence rules catch 16 of the 18 unsupported ones but would send 24 true findings back for more evidence; verbatim grounding is a first layer only.

---


### 30. [Prompt Optimization for Decision Models](https://arxiv.org/abs/2612.23206)

**<font color=#1a73e8>作者：</font>** Benjamin Jacob Bodner  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Decision models are LLM APIs that take a list of options, each a name and a short description, and return a probability for every option. With the model fixed, the option texts are what a user can change. We show how to adapt open prompt optimizers to this setting and what to expect from them. Each option description becomes its own optimizable field, the decision model becomes the metric, feedback names the chosen and the correct option, text rules are checked in code, and all methods share the same data, splits and decision-model budget. Under this setup we run six optimizers (MIPROv2, GEPA, TextGrad, Trace/OptoPrime, ReAPO and FAPO) on five intent and tool-selection datasets with 60 to 199 options, using Jev 1.14, and four more on Banking77. Writing one sentence per option gains +3.5 points over the bare names. On top of that, pooled over 5,035 held-out items, the optimizers add from +0.02 (MIPROv2, which edits only the instruction) to +5.3 points (ReAPO). The two agentic optimizers, which may rewrite every description, gain most; the library optimizers, run with two options editable per step, add +1.3 to +1.9. Gains are largest on MetaTool (199 overlapping tools; up to +15.6), hold on fresh test sets where measured, and carry over to two other decision models. On Banking77, none of the four extra optimizers beats the one-line start on fresh items. We release the adapters, a setup checklist and every per-item score file at this https URL.

---


### 31. [Bundle Within, Hand Off Across: Decision Ownership for LLM Kernel Optimization](https://arxiv.org/abs/2612.23217)

**<font color=#1a73e8>作者：</font>** Lin Gao, Ziqi Liu, Zhe Xiao  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> LLM agents can now write GPU kernels, but each of their optimization steps is judged only by a single measured speedup, and the decisions of the optimization have no clear owners. Free-scope agents mix several changes in one edit, so it is unclear which change helped, and the edit history of every kernel is hard to read. Staged agents follow a preset order and cannot track a bottleneck that moves as the kernel is optimized. We propose decision ownership, which gives each of these decisions a clear owner. We implement this principle in MEAKO, Mixture of Expert Agents for Kernel Optimization. Tuning decisions are divided into optimization directions, and each direction belongs to one expert, which bundles the related changes within its direction into one edit, using its own profile filter, playbook, and private memory. Search decisions belong to an LLM router: at each step it reads the profiles and lineages of the candidate kernels, selects one from the dynamic pool, and hands it off across directions to the experts that address its measured bottleneck. A rule-based progress monitor controls the exploration mode. On KernelBench with an NVIDIA A100 GPU, under an evaluation protocol that closes known loopholes, MEAKO reaches a geometric mean speedup of 3.23x over PyTorch across all three levels, 1.28x to 1.54x that of existing agent frameworks, and it also leads them at equal cost.

---


### 32. [CoCo-Alpha: Continual Co-Evolving Long-Horizon Agentic On-Policy Self-Distillation for Alpha Mining](https://arxiv.org/abs/2612.23219)

**<font color=#1a73e8>作者：</font>** Gaochen Wu, Yuehan Jin, Junhui Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Alpha mining aims to discover valuable predictive signals from financial markets, yet the high dimensionality, time-varying volatility, heavy-tailed, and low signal-to-noise ratio of markets make it challenging to find profitable alphas that remain effective beyond the period in which they are discovered. Existing LLM-based methods either orchestrate frozen, typically proprietary LLMs in multi-agent frameworks, accumulating experience in external memory rather than in model weights, or train a single agent with reinforcement learning driven solely by sparse trajectory-level rewards, which provide only coarse credit assignment over long-horizon interactions. We propose CoCo-Alpha, a continual co-evolving framework that formulates alpha mining as a long-horizon agentic task with partially observable Markov decision processes and trains a single LLM agent through interaction with the stock markets. CoCo-Alpha lets the agent analyze and summarize its own agent-market interaction histories into genuine structural alpha-skills and, conditioned on these alpha-skills, serve as its own teacher that provides token-level dense supervision through on-policy self-distillation (OPSD). Jointly optimized with group relative policy optimization (GRPO), the policy and the alpha-skill researcher share parameters and thus co-evolve, while the deployed agent requires no alpha-skill researcher, or external memory. On unseen test seeds in the CSI500 market, CoCo-Alpha-4B, trained from Qwen3-4B-Thinking, achieves an annualized excess return (AER) of 0.582 within the evolution window and retains an AER of 0.407 with an information ratio (IR) of 3.657 out of the window, where all single- and multi-agent baselines driven by frontier LLMs such as Kimi-K3 and DeepSeek-V4-Pro suffer negative AER and IR.

---


### 33. [Vetting What AI Coding Agents Install: Threats, Requirements and a Reference Implementation](https://arxiv.org/abs/2612.23238)

**<font color=#1a73e8>作者：</font>** Mohannad Alhanahnah, Yazan Boshmaf  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> AI coding agents install packages on their own. The OWASP Top 10 for Agentic Applications covers such installs under risk ASI04, agentic supply chain vulnerabilities. Recent studies show that coding agents install malicious and known-vulnerable packages, and that their models hallucinate package names that an attacker can register. Each install must therefore be vetted before it runs, with its whole dependency tree, because a vulnerable release can sit deep in that tree. ECMA-434, a security standard for agents that use the Natural Language Interaction Protocol (NLIP), has no item that says what to check before an agent installs a package. We propose such an item for ECMA-434, item 7.3.4, Third-Party Component Vetting. We state four threats to the installs of a coding agent and derive from item 7.3.4 seven test assertions for a control that vets them. We design such a control with two parts. A guard decides "allow," "warn" or "block" for each install by a policy and without a language model. An adapter at the agent's tool boundary asks the guard before each install and carries out the guard's answer. We implement the design as nlip-depsguard, a reference implementation for PyPI on NLIP. The guard is an NLIP service that vets the whole dependency tree against the registry and public advisory and malware records. The adapter provides two integrations: a hook for Claude Code and a decorator for LangChain agents. We evaluated nlip-depsguard with two models on 21 tasks, 9 of which lead toward a risky install, in 630 runs with and without the guard. The guard stopped every risky install command that a model issued, a recall of 100%. Auto mode in Claude Code had a recall of 12.5% with claude-haiku-5-5 and 9.1% with claude-opus-5-5. Of the 252 runs with the guard, 14 had a false alarm, and the precision was 78.5%. The median time to check an uncached package ranged from 1.25 to 1.42 seconds.

---


### 34. [SoloSpec: Turning Any LLM into Its Own Diffusion Drafter](https://arxiv.org/abs/2612.23239)

**<font color=#1a73e8>作者：</font>** Pavlo Molchanov, Ali Taghibakhshi, Gongfan Fang 等 15 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> We show that a frozen autoregressive (AR) model can serve as its own speculative drafter. SoloSpec trains only a LoRA on the attention layers: with it on, the model drafts a block bidirectionally in one forward pass; with it off, the same weights verify the block causally, preserving the output distribution. It needs no separate draft model, no extra KV cache (reuses from verifier), and adds up to 19x fewer parameters than released external drafters. SoloSpec introduces (1) a prediction carry that seeds each draft with the verifier's distributions on rejected tokens, (2) a new training objective that maximizes the expected accepted length, (3) LiteTree, a learned head that re-scores draft candidates for tree verification, (4) lossy drafting (lower precision, fewer experts, sparse attention) under exact verification, and (5) a one-pass variant that verifies one block while drafting the next in a single forward pass. Across seven dense, MoE, hybrid, looped, and diffusion-trained targets and three GPUs, it accepts 1.3-2.3x as many tokens per verification as the fastest released drafter and, at batch size one, is up to 3.7x as fast as AR and 1.5x as fast as DFlash.

---


### 35. [VideoGeneralist: Coding Agents Are Strong Video Reasoners](https://arxiv.org/abs/2612.23244)

**<font color=#1a73e8>作者：</font>** Joseph Fioresi, Fabian Caba Heilbron, Shwetha Ram 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Answering questions about long recordings or multiple related videos requires finding and relating a small fraction of their visual content. Which moments matter can depend on earlier observations, making visual inspection an iterative part of reasoning. Agentic video methods support this process, but rely on specialized tools, memory structures, and search procedures designed for the settings they target. We demonstrate that coding agents, designed for open-ended, multi-step problem solving in a terminal, are strong video reasoners without specialized design. We present VideoGeneralist, which adapts a minimally configured coding agent to video understanding, allowing it to compose visual reasoning procedures through a vision--language model (VLM) query interface rather than a hand-designed visual toolset. For each query, the agent selects the videos, temporal windows, and frame rate, then uses the response to decide what to inspect next. Its initial instructions describe only this interface, without prescribing reasoning strategies. Across cross-video reasoning, long-video understanding, and temporal action localization, \method matches or exceeds hand-designed agentic frameworks that use the same backbones. VideoGeneralist can also improve from experience: a separate proposer agent refines reusable instructions, or skills, from execution traces and task feedback while all model parameters remain frozen. With learned skills, VideoGeneralist achieves 65.6% accuracy on CrossVid, surpassing the prior best method by 2.7 percentage points. We also demonstrate cross-dataset skill transfer, with skills evolved on one dataset improving performance on other benchmarks. Project page: this https URL

---


### 36. [Validate, Diagnose, Distill: Meaning-First Evaluation of LLM Text Simplification for Accessible Psychosocial Counselling](https://arxiv.org/abs/2612.23275)

**<font color=#1a73e8>作者：</font>** Eric Rudolph, Philipp Steigerwald, Jens Albrecht  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> For readers with cognitive or language impairments, text-based psychosocial counselling is often written in inaccessibly complex German. Our mobile counselling app therefore translates counsellor messages into simplified language on demand. The scenario is critical because a simplification error can distort therapeutic meaning. We present a three-stage study (validate, diagnose, distill) of this setting and show that the simplifications that an LLM judge scores better often lose more meaning. Validate: against 1,465 human ratings, a pairwise LLM judge prompted with the domain's plain-language rules reaches the correlation of trained raters and is robust to position bias and self-preference. Diagnose: a critic-refine loop (the loop) built from this judge wins its duels. But the criterion favours simplicity over meaning preservation, and in counselling an omission may remain invisible to the reader. When we score meaning first, the verdict flips in the duels that meaning decides: the loop silently drops or dilutes twice as many of the source's core messages as a larger zero-shot model. A blind human study confirms the reversal. Distill: a 3B on-premise student model reaches meaning parity with its $\sim 40\times$ larger teacher when distilled from the meaning-preserving zero-shot outputs rather than from the loop. The teacher's remaining advantage (65:35) lies entirely in simplicity.

---


### 37. [A Benchmark for Long-Horizon Reasoning with Dispute Resolution](https://arxiv.org/abs/2612.23283)

**<font color=#1a73e8>作者：</font>** Chu Fei Luo, Kevin Wang, Charles Zhu 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Applying large language models (LLMs) to legal applications has significant social implications. While law is a domain that could significantly benefit from recent advances in LLMs, evaluating these systems remains an open challenge, at the core to which is measuring proficiency in legal reasoning, due to its inherent importance for legal tasks. In this paper, we introduce new datasets for evaluating the quality of execution in open-ended, long-horizon legal research tasks grounded in real-world disputes and their resolutions. This dataset is seeded with expert-written annotations, then synthetically augmented through legally equivalent but semantically distinct variations. We propose ten expert-informed criteria that characterize a high-quality legal answer, covering dimensions such as factual accuracy, legal relevance, reasoning quality, citation support, and practical usefulness. We develop test datasets and synthetically expand them through controlled ablations of individual facts, enabling fine-grained analysis of model robustness and sensitivity to case-specific evidence. Based on this, we establish the performance of frontier LLMs across multiple environments, providing comparative insights into their strengths and weaknesses in the complex legal research setting.

---


### 38. [Meta-Learning Adaptations for Pretrained Language Models](https://arxiv.org/abs/2612.23287)

**<font color=#1a73e8>作者：</font>** Mohammed Mazin, Mishal Muneer  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Can a language model learn a classification task from examples once and then classify new cases without reading those examples again? We train the Experience Updater, a 7.9-million-parameter network that predicts how each example should change one layer of a frozen language model. Ridge regression combines these predictions into a single update. With 32 examples per task, the updated model reaches 74.9% accuracy across 53 public tasks, a gain of 4.7 percentage points over prompting (95% interval 0.8 to 8.7). A linear classifier on features from the same layer reaches 77.8%, although it loses more accuracy when we corrupt the labels. On a private expense classification task, the default update reduces accuracy in two time periods, showing the risk of using one strength for every task.

---


### 39. [How Programmers Express Emotions About Coding Agents: An Exploratory Analysis of Comments on Critical YouTube Videos](https://arxiv.org/abs/2612.23300)

**<font color=#1a73e8>作者：</font>** Ville Heilala, Pauliina Rikala, Sami Lehesvuori 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Coding agents shift programming from writing code to directing and verifying AI output, changing what programming learners need to master. We analyzed 38,938 comments on 20 YouTube videos critically discussing agentic coding. We compared two transformer emotion classifiers with different label schemes, clustered their outputs into emotion profiles, and characterized the profiles with psycholinguistic features. Most representative comments took evaluative stances on agentic coding rather than expressing emotion. Where emotional tone was found, it centered on two appraisals central to control-value theory: control over one's work and the value of programming. Agents could restore or erode the enjoyment of programming depending on where representative commenters located its value. Other expressions concerned losses already experienced and risks to software and society in addition to representative commenters' own careers. For artificial intelligence in education (AIED), the findings call for validating text-based affect detection across multiple tools and content, explicitly teaching students how to delegate well-specified tasks to agents and verify their output, and designing agents that foster learners' reasoning.

---


### 40. [Global Geometry Hides Local Conflict: Coordinate-Level Control of Preference Drift Under Continual Learning](https://arxiv.org/abs/2612.23314)

**<font color=#1a73e8>作者：</font>** Subramanyam Sahoo, Aman Chadha, Divya Chaudhary 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Later post-training can change a language model's learned preferences, but geometric controls typically summarize interference through a global norm or inner product. We test whether aggregation hides preference-conflicting structure in realized updates. Starting from preference-tuned Qwen3-8B and Qwen3-14B LoRA adapters, we run six phases of benign web-text learning or conflicting rejected-response training. At each phase, a disjoint preference-control gradient $g$ is compared with the raw update $u$. Coordinate Mortality removes coordinates satisfying $g_i u_i>0$, projecting $u$ onto the cone of non-positive coordinatewise first-order preference-loss contributions. On seven paired Qwen3-8B seeds, it improves held-out preference accuracy by 6.07 percentage points under benign learning and 4.22 under conflict, exceeding Global Projection and unconstrained learning after Holm correction. A direction-preserving Norm-Matched control matches the counterfactual Coordinate Mortality norm to approximately $1.34\times10^{-7}$ maximum relative error, yet Coordinate Mortality exceeds it by 5.91 and 3.93 points, respectively (adjusted $p=0.03125$ in both regimes). Across scales and regimes, 46.6--49.2% of coordinates have positive local risk while 93.6--95.4% of opposing contributions cancel globally. The benign 8B gain retains 89.4% of unconstrained shift learning; under conflict, the 8B gain largely reflects resistance to the new objective, whereas 14B retains 81.2% of unconstrained conflict plasticity. An independently calibrated ArmoRM evaluator does not consistently reproduce the likelihood gains; the descriptive 14B benign behavioral contrast is unfavorable despite the likelihood gain. Coordinate decomposition supplies objective-specific control information hidden by global geometry, not a general behavioral alignment guarantee.

---


### 41. [Fewer Flags, More Silent Failures: Verifier-Guided Repair Shifts Risk onto the Human Reviewer of SLM-Written Clinical Workflows](https://arxiv.org/abs/2612.23323)

**<font color=#1a73e8>作者：</font>** Mouhammed Soliman, Moritz Langenberg, Benjamin Hamm 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Hospitals that cannot send data to cloud models can instead use small language models (SLMs) that run on premises to draft analysis workflows from a clinician's plain-language request. Such a system is safe only as a human-machine team: an automatic verifier accepts some drafts and routes the rest to an engineer. Two error types matter to that engineer: rejected drafts cost review time; accepted but wrong drafts (silent failures) are never reviewed at all. We study this split, deliberately restricted to small models that fit modest clinical hardware, on a 60-request benchmark for the Kaapana medical-imaging platform. Across 9 SLMs from four families (0.5-7B parameters, 540 workflows), a reference-free verifier grounded in a knowledge graph (KG) of the platform's operators cuts silent failures by 66% (95% CI 52-79%) relative to a cheap validity check, and raises the share of accepted workflows that are correct from 0.57 to 0.79. We then let two models repair rejected drafts with the verifier's explanation as feedback, against content-free feedback and plain resampling. KG feedback empties the review queue fastest (41->22 and 14->2 drafts), but it does so largely by producing drafts that satisfy the verifier without being correct: silent failures rise from 3 to 13 and from 9 to 18. Content-free feedback changes almost nothing, because the models mostly return the same draft. A verifier that is also used to steer the generator stops being a trustworthy signal for the human downstream; we discuss what this means for the design of human-in-the-loop review.

---


### 42. [Scalable Runtime Safety Enforcement for Tool-Using LLM Agents via Learned Safety Games](https://arxiv.org/abs/2612.23339)

**<font color=#1a73e8>作者：</font>** Ruiyang Xu, Shimeng Dai, Xinyu Qiu 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Tool-using large language model (LLM) agents increasingly operate as stateful software systems, making safe execution of external actions a key reliability concern. Prompt-injection attacks can induce harmful tool calls, while runtime defenses based on exact model checking face state-space explosion. We propose a scalable runtime shielding framework that formulates tool-call enforcement as a two-player safety game and learns intervention strategies through self-play and policy/value-guided Monte Carlo tree search. On AgentDojo with a live open-weight LLM agent, our shield reduces in-distribution attack success from 24.2% to 0.0%, with protection comparable to a probabilistic-monitoring baseline and more stable results than model-free reinforcement learning in the tested seeds. In controlled scaling experiments, exact graph analysis exceeds a preset 60-second budget beyond six million reachable states; learned-shield inference remains around 230 us per decision, excluding training and other deployment overhead. We further show that specification-free safety policies generalize to unseen attacks, with domain-dependent trade-offs between protection and benign task utility. These results demonstrate a practical approach to scalable runtime monitoring and enforcement for autonomous, tool-using software systems.

---


### 43. [How Far Must Gradients Travel in Fast-Weight Language Models?](https://arxiv.org/abs/2612.23341)

**<font color=#1a73e8>作者：</font>** Marcus Armstrong  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Linear-time fast-weight language models compress context into a fixed $O(1)$ inference state, yet standard training backpropagates across all $L$ tokens, incurring $O(L)$ activation memory or multi-pass checkpointing. We ask how far temporal gradients must travel when exact forward memory crosses $C$-token chunks while backward gradients stop at chunk boundaries via \texttt{stop\_gradient}. Under this decoupled regime (\textbf{DUCK}: \textbf{D}ecoupled \textbf{U}pdates for \textbf{C}hunkwise \textbf{K}ey-Value Memory), zero cross-chunk Jacobians enable single-pass streaming accumulation (\textbf{Stream $O(1)$}) with activation memory constant in $L$. On FineWeb-Edu ($10\text{M}$--$125\text{M}$ parameters, up to $500\text{M}$ tokens, $L=2048$) and 3-seed MQAR, we find: (1) truncation cost falls with $C \in \{64,128,256\}$ at $45\text{M}$ ($+8.8\% \to +3.6\% \to +1.0\%$) and $125\text{M}$ ($+9.1\% \to +3.9\% \to +1.1\%$); (2) post-boundary evaluation ($\text{pos} \ge 1024$) confirms confound-free decay ($+14.9\% \to +1.2\%$, $C=64$--$512$); (3) 3-seed $500\text{M}$-token runs separate $C=64$ ($+11.9\%$) from $C=128$ ($+2.5\%$); (4) decoupling transfers to RetNet, GLA, Additive DUCK, and Gated Delta-DUCK ($+22$--$+27$ PPL survival), with Delta-DUCK retaining $98.7$--$99.9\%$ MQAR recall at $d=512$ across eight boundaries. On 125M BF16 RTX 6000 Ada benchmarks ($B=8$), \textbf{Stream $O(1)$} beats matched-$C$ checkpointing ($1.28$--$5.39\times$ less memory at $L=16384$, $1.19$--$1.29\times$ faster), surpasses cuDNN FlashAttention at $L=8192$ ($29.3\times$ less memory, $1.17\times$ faster at $C=128$; $15.2\times$ and $1.33\times$ at $C=256$), and trains flat under a $2.0\text{ GB}$ temporary activation budget at $L=16384$ where FlashAttention and Flash + Checkpointing run out of memory.

---


### 44. [HiMAR: Rethinking CVE-to-CWE Mapping as Multi-Label Hierarchical Retrieval](https://arxiv.org/abs/2612.23344)

**<font color=#1a73e8>作者：</font>** Ainaz Jamshidi, Lei Zhang  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Accurate mapping from Common Vulnerabilities and Exposures (CVEs) to Common Weakness Enumeration (CWE) categories supports vulnerability triage, remediation, and security automation. Existing methods primarily formulate this task as fixed-label classification or direct text-similarity matching. However, these formulations inadequately address vulnerabilities with multiple valid CWE labels, evolving label inventories, and the hierarchical overlap among weakness categories. For example, conventional contrastive training can introduce false-negative supervision when a CVE is paired with one valid CWE but another CWE valid for that CVE, introduced by a different example in the same batch, is treated as a negative candidate. In this paper, we present HiMAR, a multi-label-aware Siamese retrieval framework that maps CVE and CWE descriptions into a shared representation space. HiMAR prevents annotated valid labels from becoming in-batch negatives and refines the resulting encoder using mined negatives. We compare nearest non-exact, hierarchy-aware, and semi-hard negative-selection strategies, and evaluate predictions using both exact and hierarchy-aware ranking metrics. Across five random seeds, HiMAR outperforms the evaluated lexical, dense-retrieval, cross-encoder, and LLM-based baselines in both a 324-class fine-grained setting and a 92-class higher-support setting. Semi-hard refinement performs best overall, achieving Recall@10 of 0.9292 and 0.9695, respectively. When evaluated on 2026 CVEs without further fine-tuning, HiMAR retains Recall@10 of 0.9020 and 0.9553. These results support multi-label-aware hierarchical retrieval as a promising foundation for analyst-facing CVE-to-CWE recommendation.

---


### 45. [SurgJev: System One Surgical VQA Model with Intermediate-Layer Ensembling](https://arxiv.org/abs/2612.23356)

**<font color=#1a73e8>作者：</font>** Shyam Nandan Rai, Francesco Di Salvo, Sebastian Doerrich 等 6 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Vision-language models (VLMs) enable question answering about surgical scenes, from the instruments and tissue in view to the current phase and action. Such a model must answer with low latency and reliable confidence to be used during a real-time surgical procedure. However, a VLM decodes its answer autoregressively, so its latency grows with the length of the answer. Moreover, the probability it reports refers to the next token prediction, not the decision. Decision-native models instead write the candidate answers into the prompt and score them in a single forward pass, which removes decoding and returns a distribution over the candidates. Existing decision-native models read this decision from a single layer. On EndoVis18, at least one intermediate layer answers correctly for 61% of the questions that the final layer answers incorrectly. We therefore introduce SurgJev, a decision-native VLM for surgical visual question answering that ensembles intermediate decision heads of the backbone. SurgJev has two variants, SurgJev-Small and SurgJev-Large, that combine head scores with one learned weight per intermediate head, adding only 5 and 7 parameters, respectively. Across five benchmarks, SurgJev outperforms seven fine-tuned VLMs by 4.91 to 7.06 points in mean balanced accuracy and lowers expected calibration error by 1.50 to 1.82 points. SurgJev-Small also answers 1.8 times faster than LLaVA-Surg, the strongest baseline, using 8.6 times less GPU memory.

---


### 46. [Where Coders Disagree: Locating the Active--Constructive Boundary in the Requested Cognitive Demand of AI Writing Feedback](https://arxiv.org/abs/2612.23360)

**<font color=#1a73e8>作者：</font>** Zewei, Tian, Michael Xiao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI tools increasingly write formative feedback for K--12 students, but little is known about how reliably such feedback can be coded for the cognitive demand it requests. We adapted the ICAP framework into a rubric for requested cognitive demand and applied it to 500 AI-generated feedback messages on public grade 6--12 essays (PERSUADE 2.0). Every message ended with a request, so coding was in practice a choice between Active and Constructive. Two human coders, who saw the feedback but not the essays, agreed moderately ($\kappa = 0.48$, 95\% CI 0.33--0.63). Of 27 disagreements, 25 separated Active from Constructive. Most concerned requests to add or develop examples, typically on tasks without source texts. For such requests the rubric decides by the wording, whereas ICAP's distinction turns on whether the requested content is given or generated. Three language models from one vendor were more often split on the disputed items (11/27) than on the agreed items (9/73), but their disagreement missed most disputes. We discuss implications for rubric design and for auditing AI feedback.

---


### 47. [What Does an LLM Know about a Corgi? Discovering Interpretable Visual Properties through Self-Guided Counterexample Reasoning](https://arxiv.org/abs/2612.23368)

**<font color=#1a73e8>作者：</font>** Jihyeon Je, William Wells Speiser, Hsueh-Ti Derek Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> The classical view defines a concept by a set of properties that together determine class membership. For instance, to distinguish a corgi from other types of dogs, a person might check that "its legs are short" or "its body is elongated". We investigate whether LLMs can discover class-defining property sets from a text description. A property set can fail to define a class by either being too permissive or too restrictive. Thus, our approach iteratively asks an LLM to propose counterexamples that expose missing or overly restrictive properties. A non-member that satisfies the set indicates a new property should be added, while a valid member that violates a property indicates that the property should be relaxed. We direct the LLM to express each property in a predicate logic DSL, so we can simplify the set and identify logical issues (e.g. contradictions). On visual concepts from four domains we show that our algorithm produces human-interpretable properties that determine class membership more accurately than zero-shot classification alternatives. Checking interpretable properties provides an explanation behind each membership decision. We find that this supports applications including verification and repair of generated visual content and hybrid-concept generation.

---


### 48. [Argonaut: Evidence-Aware Multimodal Scenario Mining for Autonomous Driving](https://arxiv.org/abs/2612.23374)

**<font color=#1a73e8>作者：</font>** Zhijie Qiao, Xiangzhong Ye, Kunda Yang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Scenario mining retrieves events of interest from large collections of multimodal autonomous vehicle (AV) driving logs. Existing methods struggle to identify and evaluate the evidence required by open-ended natural-language queries with sufficient accuracy and efficiency. To address this limitation, we present Argonaut, an evidence-aware framework for natural-language scenario mining. In Argonaut, a large language model planner identifies the evidence required by each query and selects the appropriate retrieval pathway. For queries defined by structured evidence such as actor motion and map geometry, the symbolic matching pathway translates open-ended descriptions into logical combinations of predefined atomic functions and evaluates them deterministically. For queries requiring visual evidence such as object appearance or scene context, the visual reasoning pathway uses a vision-language model to localize events directly in camera footage and link the observed actors to their 3D tracks. In the CVPR 2026 Argoverse 2 Scenario Mining Challenge, Argonaut ranks first in log-level retrieval (80.75 Log Balanced Accuracy) and actor-level tracking (55.11 HOTA-Track), and second in timestamp-level localization (75.50 Timestamp Balanced Accuracy) and temporal actor tracking (37.04 HOTA-Temporal), substantially outperforming existing code-generation baselines across all four metrics. Ablation studies show that evidence-aware routing improves all four retrieval metrics over relying on either pathway alone, enabling Argonaut to retrieve diverse driving scenarios with high accuracy and low inference cost. These results establish Argonaut as a practical framework for building targeted collections of real-world driving events for AV development and evaluation. Our code will be available at this https URL.

---


### 49. [Understanding LLM Failures in Cyberbullying Detection and Participant-Role Classification](https://arxiv.org/abs/2612.23378)

**<font color=#1a73e8>作者：</font>** Layla Payton, Manuel Sandoval, Sam Kramer 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Reliable cyberbullying analysis requires not only detecting harmful interactions but also identifying each participant's role. We evaluate large language models (LLMs) on these tasks by comparing model-generated annotations with human annotations of Instagram conversations under a multi-role classification scheme. Our accountability-oriented evaluation combines quantitative mismatch analysis, qualitative failure analysis, model-reported certainty, and prompting interventions. We organize recurrent errors into four mechanisms: pragmatic and social-meaning failure, surface-language interpretation failure, conversational and role-reasoning failure, and contextual decision errors. These errors indicate that toxic or negative language alone does not reliably determine interactional roles, particularly when distinguishing bullies from aggressive defenders or reasoning about multiparty and external incidents. The models also frequently express high certainty when assigning incorrect roles, raising concerns about the reliability of self-reported confidence. Prompting interventions do not substantially improve overall performance relative to direct prompting. These findings highlight the importance of evaluating interactional context, role-specific failures, error propagation, and confidence reliability when assessing LLM accountability in cyberbullying analysis.

---


### 50. [PhysAgentGym: Physical-Law Verifiers for Training Small Code-Reasoning Agents](https://arxiv.org/abs/2612.23406)

**<font color=#1a73e8>作者：</font>** Lama Moukheiber  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Code-reasoning agents trained from rollouts rely on verifiers, such as expert annotation, hand-written unit tests, or learned reward models, each of which needs human effort for every new domain. However, in domains governed by closed-form physical laws, whether the laws themselves can serve as automatic verifiers remains unclear. We propose PhysAgentGym, an agentic code-execution gym for classical mechanics of point masses, in which a language model writes a Python program that simulates a physics scenario and a rule-based verifier compiles natural-language standards into checks on the emitted trajectory. The scores are annotation-free, since physical laws supply the ground truth and neither the agent nor the verifier reads the exact solution, and an audit against these withheld solutions shows that every highly scored test trajectory from Claude Sonnet 4.5, Claude Opus 4.8, GPT-5, and our trained 7B model matches its exact solution. Fine-tuning Qwen2.5-Coder on Claude Sonnet 4.5 rollouts selected by the verifier brings the 7B model statistically on par with Sonnet 4.5 and GPT-5. It matches Sonnet 4.5 on held-out Circular Motion and comes close on held-out Damping, a phenomenon absent from training. Frontier models already reach the highest score the verifier gives in practice, but on harder composite tasks with drag, orbits, and driven and coupled oscillators, where the exact solution earns nearly the full score, the verifier separates correct from wrong physics and Claude Opus 4.8 scores measurably above Sonnet 4.5.

---


> [!TIP]
> 当前位于：**1-50**（第 1/6 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-250](./part-05.md) | [251-264](./part-06.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
