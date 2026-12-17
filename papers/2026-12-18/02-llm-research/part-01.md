# 🧠 大模型相关研究 | 2026年12月18日

> 本类共 **218** 篇论文：已确认 **193** 篇，待复核 **25** 篇

> 聚焦 LLM / MLLM / Agent / MoE 等大模型研究，并包含使用 LLM 完成网络安全任务的研究；待复核论文合并展示在本章末尾。

> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-218](./part-05.md)

---

### 1. [RSIGraph: A Recursively Self-Improving Planner for Scalable Graph Reasoning](https://arxiv.org/abs/2612.25152)

**<font color=#1a73e8>作者：</font>** Amal Alamri, Jiaming Cui  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have demonstrated strong capabilities in mathematical reasoning, yet graph algorithmic tasks remain challenging, particularly as graph size and topological complexity increase. A natural approach is to partition a graph into subgraphs and distribute the resulting reasoning subtasks across a multi-agent system. However, the effectiveness of this divide-and-conquer strategy depends critically on graph partitioning and task decomposition. The structural information needed for reasoning varies with both the graph topology and the query, making a single fixed decomposition strategy poorly suited to diverse tasks. To address this challenge, we propose RSIGraph, a recursively self-improving planner that refines explicit agent skills for graph partitioning through execution feedback. Specifically, the planner produces task-aware partitions, decomposes the original problem into subgraph-specific questions, and assigns these questions to specialized agents for local reasoning. A master agent then combines their outputs with inter-subgraph information to reconstruct the final solution. Through successive rounds of skill evolution, RSIGraph improves how reasoning is organized, reducing the burden on individual agents while preserving the structural relationships required for global inference. Extensive experiments show that RSIGraph consistently outperforms existing methods across diverse tasks and scales, especially on larger instances where direct end-to-end reasoning is less reliable.

---


### 2. [CLI-First: What an Agent Knows About an Interface Matters More Than Its Protocol](https://arxiv.org/abs/2612.25155)

**<font color=#1a73e8>作者：</font>** Chandra Irugalbandara  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Coding agents now build and operate much of the software they touch, mostly from a terminal. We propose CLI-first development: a capability is done only when it works from the product's command-line interface (CLI), and that CLI is the reference client against which the other clients are checked. In a personal-finance product that adopted the rule, coverage fell behind until a dedicated phase restored it, and an agent's pass through the CLI found a safety control that held only on the web path. We then test a popular claim: that CLIs cost agents less than Model Context Protocol (MCP) servers. In 704 runs on one product, we varied the protocol, what the agent knew about the interface, and whether it could compose operations. Knowledge mattered more than protocol. On chains of dependent steps, agents that learned the CLI from its help cost 1.6 to 2 times as much as agents given the curated MCP server, while a composed CLI with a compact command sheet could not be told apart from the server for the stronger model. On two tasks that repeat an operation, the composed CLI cost 36 to 39% less, at the price of coarser oversight. In 1,440 follow-up runs, the parts of the sheet that mattered depended on the model. On the product's rewritten version, the composed CLI with a sheet cost less than its MCP server, partly because that server had grown.

---


### 3. [Calibrating Agentic LLMs for Clinical Prediction](https://arxiv.org/abs/2612.25160)

**<font color=#1a73e8>作者：</font>** Zheqi Lv, Fuying Ding, Meihan Wei 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Agentic Large Language Models (LLMs) show great promise in clinical prediction using real-world clinical data. While recent studies have primarily examined their discrimination performance, their calibration performance (that is, whether predicted probabilities accurately reflect absolute clinical risk) remains largely unknown. This gap limits their use in high-stakes medical settings, where well-calibrated risk estimates are essential for guiding treatment and prevention decision-making. In this work, we provide conditional theoretical analyses of how agentic LLM architectures, task knowledge, and tool use affect calibration performance in clinical prediction. Motivated by these analyses, we propose $C^2$Align, a Calibrated and Clinically Aligned framework, to optimize calibration while maintaining or even improving discrimination. $C^2$Align aligns two complementary agent branches: an ensemble of task-homogeneous LLM agents and a set of clinical task-inspired LLM agents. This alignment is achieved through a novel discrimination- and calibration-aware loss that encourages clinically meaningful agreement while controlling probabilistic miscalibration. We evaluate this framework on four clinical prediction benchmarks (spanning prognostic prediction and disease diagnosis tasks) using diverse LLMs, agent architectures, and calibration methods over both MIMIC-III and MIMIC-IV datasets, and on an external in-hospital mortality cohort from an independent hospital (TJH). Extensive experiments, supported by theoretical motivation under assumptions, demonstrate that $C^2$Align improves calibration while maintaining or enhancing discrimination. Our work provides a theoretical, methodological, and benchmark reference for developing well-calibrated agentic LLMs for trustworthy clinical prediction.

---


### 4. [Closed-Loop Observability and Reasoning for Layout Optimization in Enterprise Web Journeys](https://arxiv.org/abs/2612.25175)

**<font color=#1a73e8>作者：</font>** Michal Buczek, Sachi Sisodia, Sharlize De Guzman-Ganuelas 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Enterprise digital journeys like account-opening flows suffer from high abandonment rates that are difficult to diagnose without tailored observability data and cross-team coordination. We present Coral, a system that observes customer interactions and proposes interface improvements without requiring application teams to instrument their code. Coral combines zero-code browser telemetry with LLM-driven analysis to identify user friction points, visualize digital flows, and generate UI optimization recommendations that maintain brand conformance. We evaluate our system on an account-opening flow using blinded LLM-based pairwise comparisons of the generated redesigns and their corresponding baseline pages. Our evaluation shows that Coral's redesigned pages achieve 5.38% higher aggregate evaluation scores than the baseline across criteria related to clarity, reduced friction, and visual appeal. These results provide initial evidence that Coral can generate promising interface recommendations from user interaction data, establishing a foundation for scaling Coral across enterprise digital journeys.

---


### 5. [Does Performance on Educational Tasks Depend on LLMs' Math Ability?](https://arxiv.org/abs/2612.25177)

**<font color=#1a73e8>作者：</font>** Nisarg Parikh, Andrew Lan  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) increasingly serve as base models for math educational tasks, yet the role of their math ability in downstream educational task performance remains unclear. We introduce GradeDescent, which directly studies this relationship by progressively removing grade-level math ability from a pre-trained model, producing a series of grade-level models that have shared architecture and pretraining. Across three downstream student-facing tasks, knowledge tracing, answer scoring and student simulation, math ability generally correlates with zero-shot performance but matters primarily when task data is scarce: lower math ability models require 2.5\times more data to match higher math ability models. With sufficient finetuning, all grade-level models converge without recovering the removed math ability. These results show that student-facing tasks require a different set of skills than solving math problems, so an LLM's math ability matters only when task data for these tasks is scarce.

---


### 6. [DarkPattern Teaming: Adaptive Discovery of LLM Dark Patterns in Multi-Turn Conversations](https://arxiv.org/abs/2612.25191)

**<font color=#1a73e8>作者：</font>** Yike Shi, Mingyuan Zhong, Longjie Guo 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> LLMs can use manipulative or deceptive tactics, termed dark patterns, even while helping users pursue legitimate goals. Such dark patterns often surface only after several turns and depend on the user's needs and circumstances, so single-turn benchmarks and adversarial red teaming miss many of them. We introduce DarkPattern Teaming, a framework that simulates multi-turn conversations across 24 combinations of user needs and everyday contexts, detects dark patterns turn by turn, and uses the outcomes to select which conditions to simulate next. On Qwen 3.5 27B, 44.9% of detected conversations show their first dark pattern only after the opening response. Under equal simulation budgets, adaptive sampling yields 22.1% more flagged conversations than balanced stratified sampling, and blinded annotators confirm 90% of sampled detections (compared with 72-86% for baselines). Across five open- and closed-weight LLMs, DarkPattern Teaming reveals differences in the types of manipulation detected among models with similar discovery yields. The discovered failures also provide mitigation data: we pair manipulative responses with revisions that remove manipulation while preserving help with the user's goal. Activation steering with 100 pairs reduces Qwen 3.5 27B's held-out dark-pattern rate from 42.2% to 13.0%.

---


### 7. [How Fine-Grained Audience Profiling Shapes LLM Audience Simulation: A Study of Chinese Cultural Short Videos](https://arxiv.org/abs/2612.25202)

**<font color=#1a73e8>作者：</font>** Ye Wang, Wenduo Du, Hongxi Liu 等 7 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> Short videos have become an important medium for disseminating Chinese culture, yet evaluating their communication effectiveness has long relied on human-subject testing, which is often costly. Focusing on Chinese cultural short videos, this study draws on evaluations from human audiences to examine how fine-grained audience profiles affect the performance of large language models (LLMs) in audience simulation. Five LLMs are compared across multiple experimental conditions, including the full persona condition, profile-ablation conditions, Chain of Thought prompting, and coarse-grained baselines. Performance is evaluated using mean absolute error, exact match rate for scalar ratings, +/-1 tolerance rate for scalar ratings, and emotion-type accuracy. The results show that fine-grained audience profiles reduce prediction errors for most models, bringing model-generated evaluations closer to human ratings. Among the profile components, demographic information emerges as the most important and consistent predictive cue, whereas personality information has only a limited effect, and the individualism score yields no clear improvement. Further analysis indicates that the models are more capable of evaluating the content presented in the videos than of accurately reproducing audiences' emotional experiences and behavioral intentions. These findings support the low-cost assessment of the communication effectiveness of Chinese cultural short videos.

---


### 8. [AIDE: End-to-end agentic AI for inverse structural design of stretchable electronics](https://arxiv.org/abs/2612.25217)

**<font color=#1a73e8>作者：</font>** Xinyi Lin, Zheliang Wang, Lezhi Gu 等 12 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Stretchable electronics enable intimate integration with soft, curvilinear and dynamic biological tissues, but their structural design remains slow and expertise-intensive because features that improve stretchability often compromise electrical performance. Here we present AIDE, an autonomous multi-agent framework in which large language models and vision-language models drive an end-to-end reasoning-simulation-optimization loop, coupling finite-element analysis with active-learning optimization to guide each design decision. An AIDE-designed serpentine interconnect for chest-mounted e-tattoos reaches a measured stretchability of 121.6%, eightfold that of the initial user-provided design and within 1% of the simulation prediction. For stretchable interconnects with motif design, AIDE identifies more than three times as many mechanical-electrical Pareto-optimal geometries as random sampling within the same 50-simulation budget. In a human benchmark on a buckling-dominated filamentary serpentine network, AIDE completes inverse design 93-fold faster than novices and 35-fold faster than a domain expert, with the highest score in blinded expert evaluation. These results demonstrate autonomous, efficient and simulation-grounded inverse design of stretchable electronic structures and suggest a scalable route to structural design under coupled mechanical and electrical constraints.

---


### 9. [From AI Reviewers to Evidence Assistants: Quantifying the Human-AI Responsibility Boundary in Peer Review](https://arxiv.org/abs/2612.25241)

**<font color=#1a73e8>作者：</font>** Zhouyang Wang, Qiujie Xie, Minjun Zhu 等 17 位作者  
**<font color=#188038>arXiv所属领域：</font>** Human-Computer Interaction

**<font color=#5f6368>摘要：</font>**
> The rapid growth of AI conference submissions is putting new pressure on peer review. AI reviewer systems are increasingly proposed as support, but prior work leaves unresolved what responsibility their outputs should carry when they can surface useful critiques yet remain risky as independent judgments. We frame this as a responsibility-boundary problem. Using 600 ICLR 2026 submissions, 2,231 human reviews, and 3,600 AI reviews, we operationalize this boundary through usable feedback, rating calibration, panel breadth, and grounded synthesis. AI can prepare critiques and organize evidence, while scoring, independent panel judgment, high-level synthesis, and final responsibility remain human-led. A GLM-5.2 validation on 100 NeurIPS 2022 papers with pre-ChatGPT reviews reproduces the workflow and calibration patterns. Motivated by this boundary, we develop Review Copilot, a workflow in which AI suggestions are inspected, edited, or rejected by human reviewers. In an initial controlled reviewer-in-the-loop study, Human+AI reviews improve actionability, evidence support, and professionalism relative to standalone baselines, while scores and recommendations remain human-authored. A user study of 275 reviewers across 411 papers further supports its practical usefulness. Together, these results support a review paradigm in which AI expands evidence-grounded critique while humans retain judgment, synthesis, and accountability.

---


### 10. [Template-Guided General-Purpose Agent for Closed-Loop TCAD Device Optimization](https://arxiv.org/abs/2612.25247)

**<font color=#1a73e8>作者：</font>** Junjie Zhou, Chenhua Wang, Kang Wang 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Conventional technology computer-aided design (TCAD) automation faces challenges arising from complex scripting syntax and demanding debugging requirements. Although existing TCAD agents have established an initial paradigm for natural-language-driven device optimization using large language models, their heavy reliance on domain-specific fine-tuning and fixed prompting workflows makes preliminary data preparation laborious. With the rapid development of harness-style coding agents, it has become increasingly feasible to use brief initial instructions to drive task decomposition, code editing, command execution, and iterative refinement. We present a template-driven general-purpose coding-agent paradigm as an alternative to the conventional route based on specialized fine-tuned models. Executable device templates provide structural priors, while the coding agent autonomously performs code editing, simulation execution, error recovery, and iterative parameter optimization based on physical feedback. Given only an initial prompt, a template, and optimization objectives, the proposed agent workflow completes closed-loop optimization without human intervention, successfully optimizing nanosheet and SiGe fin field-effect transistor devices. These results point to a shift in TCAD automation from fine-tuning specialized models and constructing fixed prompting workflows toward building closed-loop agent workflows based on templates, tool calls, and physical feedback.

---


### 11. [TRIDENT: Post-Selection Evidence Accountability for Token-Efficient RAG](https://arxiv.org/abs/2612.25259)

**<font color=#1a73e8>作者：</font>** Wutong Zhang, Jiong Lou, Richard Liu 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> RAG systems often verify citations only after retrieval and shortlisting have selected which passages will be tested. A verifier calibrated on random passage--claim pairs is therefore applied to a different population: shortlisted pairs chosen by the retrieval policy. This makes support verification a post-selection inference problem. We introduce TRIDENT, a contract-scoped framework for post-selection evidence accountability. Safe-Cover emits structural-facet support certificates with query-level Bonferroni FWER control, or abstains when the logged contract cannot certify support. Pareto-Knapsack relaxes certification and uses the same frozen facet table as a token-efficient multi-hop QA selector. Across HotpotQA, 2Wiki, and MuSiQue, TRIDENT controls false certificates under deployed contracts, identifies higher-quality answer-linked slices when certificates are emitted, and improves the matched-budget multi-hop QA frontier. The accountable unit is therefore not a retrieved passage or generated citation, but a support claim calibrated under the policy that selected it.

---


### 12. [Inverse Grounding Under Attack: The Recurrent State of VLMs as a Security Surface](https://arxiv.org/abs/2612.25271)

**<font color=#1a73e8>作者：</font>** Mikhail Tregubov, Pavel Kuznetsov, Yaroslav Starikov  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> A vision-language model reading a document is routinely handed a localisation hint - a bounding box from an OCR or layout model upstream, or from an annotator - and treats it as evidence it did not verify. We call reading such a box inverse grounding and show that it is a security interface: an attacker who controls only those four integers breaks answers a VLM gives correctly without a box: on Qwen3.5-9B its ANLS falls from 0.83 with the correct box to 0.41. A box acts through its authority, which a correct and a random box share and an attack raises, and its content, which decides whether it helps or hurts; no signal we found inside the model tells per item which content to trust, so filtering boxes does little better than dropping them. We therefore defend inside the model. In hybrid backbones, whose linear-attention layers carry an explicit recurrent state, the hint is written at the keys of its own tokens and its influence reaches later reads only through their span, where authority is one direction and content a low-rank rest. A training-free, norm-preserving permutation of the content, drawn afresh per request, keeps the authority and makes the content less informative: the hint is moved rather than erased, and a correct box still helps. Against an adaptive attacker re-run on the defended model, on the same backbone it keeps 62% of the benefit while recovering 73% of the damage.

---


### 13. [Zero Entropy Speculative Decoding](https://arxiv.org/abs/2612.25280)

**<font color=#1a73e8>作者：</font>** Morris Yau, Chris Re, Percy Liang  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> In speculative decoding, a lightweight draft model proposes a sequence of tokens that a target language model then verifies in parallel across the sequence dimension. A key challenge of speculative decoding is the entropy of the target model can be large, the distribution is unpredictable, and therefore speculation is statistically challenging. However, by fixing the random bits used for stochastic sampling, the target rollout becomes deterministic. In this work we investigate Zero Entropy Speculative Decoding, a natural class of inference algorithms that exploits this fixed randomness to accelerate speculation. Our first algorithm, Zero Entropy Speculation (ZE), is an exact decoding algorithm that conditions on the fixed randomness to construct its draft tree. On the ten benchmarks of the DFlash-2 model release for Muse Glimmer 30B on a single H100 GPU, ZE achieves $1.15\times$ the decoding throughput of DFlash-2. Our second algorithm, Monotone Zero Entropy Speculation (MZE), relaxes exactness while providing a certifiable counterfactual guarantee: at every prefix of the returned sequence, the next committed token is at least as likely under the target model as the token the target would draw at that prefix using the fixed randomness. Across 2,111 prompts from ten modern benchmarks, MZE achieves a $1.32\times$ end-to-end decoding speedup over DFlash-2, whilst remaining within 1% of exact decoding in aggregate benchmark accuracy.

---


### 14. [Agentic Programming of Articulated Motion for Video Authoring and Editing](https://arxiv.org/abs/2612.25288)

**<font color=#1a73e8>作者：</font>** Maxwell Jones, Ashley Hu, Ruslan Salakhutdinov 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent video generation models can produce compelling motion from images and language, yet following precise sequences of articulated actions within a scene remains challenging. Existing motion controls such as 3D bounding boxes do not specify the relative motion of articulated parts, while direct video editing can alter motion and scene content that should remain unchanged or simply fail to perform the edit. We present a method that represents the scene and motion as an executable 3D program and retains it across edits. Given a scene photograph, an actor image, and a motion description, a vision tool-aided LLM agent constructs the scene and authors the actor's articulated motion. A video model synthesizes the final video from a render of the program and a scene reference. Subsequent instructions revise the same program before rendering the video again, enabling localized changes to the underlying motion. To help the agent write motions with appropriate contact and timing, we retrieve procedural motion code as in-context examples, which the agent adapts to the actor and scene. To evaluate our method, we present ComplexMotionIndoors, a new benchmark for scene-based motion generation and successive editing with diverse articulated subjects. In a user study, our method improves generation prompt following from 81.9% to 91.5% and edit success from 21.0% to 78.1% over direct video generation and editing, while better preserving unaffected video content. Compared with bounding-box control and neural motion authoring, our method achieves substantially higher geometric control adherence and motion naturalness, respectively.

---


### 15. [Frames: The Prompt Cache as a Third Category of Agent Context, Beside Memory and Skills](https://arxiv.org/abs/2612.25352)

**<font color=#1a73e8>作者：</font>** Bing Dai, Junlin Liu  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language agents manage two categories of context: Memory holds what the agent knows (Park et al., 2023; Packer et al., 2023), and Skills hold how it works (Wang et al., 2023; Anthropic, 2025). Both decide what enters the prompt, but neither governs what the prompt costs. For long-running agents, input cost is dominated by the provider's prompt cache. Across 206,753 model calls and 14,022 sessions recorded in a single developer's production workspace on an agent harness for coding and productivity work between July and November 2026, 89.9% of prompt tokens were served from cache. Cache writes were only 9.3% of prompt tokens, yet they accounted for 54-68% of input spend. A hit-rate dashboard reports such an agent as healthy while most of its input budget goes to rewrites.
We propose Frames as a third category of agent context. A Frame is a named, versioned, byte-stable prompt prefix paired with a sharing and lifetime policy, a per-call cost and reset ledger, and a replay evaluation that prices policy changes on recorded traffic before deployment. Like a skill, a Frame is a declarative file (this http URL) owned and versioned by the user.

---


### 16. [AutoCOLMAP: An Agentic Harness for Tuning SfM in 3D Gaussian Splatting](https://arxiv.org/abs/2612.25372)

**<font color=#1a73e8>作者：</font>** Hairong Yin, Srujan Deolasee, Jonathan Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> 3D Gaussian Splatting (3DGS) relies on Structure from Motion (SfM), typically COLMAP, to estimate camera poses. COLMAP has $\approx$100 parameters for feature extraction, matching, and incremental mapping. 3DGS pipelines rarely tune these parameters, and instead rely on default configurations or poses from the dataset/device when available. In this work, we introduce AutoCOLMAP, an agentic harness that automatically tunes COLMAP for each capture. The harness first diagnoses the capture by measuring image statistics and inspecting the capture's metadata. This diagnosis is then used to set an initial configuration and a search space. An LLM agent then explores this space, scoring each candidate configuration by training a short 3DGS run and evaluating it on held-out views. Empirically, on handheld mobile captures, e.g., ARKitScenes, ScanNet++, and MuSHRoom, AutoCOLMAP registers over 91% of frames and yields the best rendering quality among all COLMAP baselines across five 3DGS-based backbones.

---


### 17. [Grounding Beats Evolution: An Ablation Study of Literature-Grounded LLM Agents for Alpha Factor Research](https://arxiv.org/abs/2612.25399)

**<font color=#1a73e8>作者：</font>** Luca Würker  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Alpha factors are the predictive market signals at the core of systematic investing. Their discovery is automated today by evolutionary search over candidate formulas, and the newest systems place large language models inside that loop for mutation and recombination. In this paper, we built an agentic alpha-research system built in this tradition and then measured which of its parts actually earn their place. Agents ground their hypotheses in a knowledge graph over 1,723 papers whose queries point them at documented but still unexploited economic mechanisms; every candidate becomes executable code, is scored by a deterministic multi-objective evaluator, and counts toward a multiple-testing correction, and the decisive evidence is a five-year walk-forward record in which each half-year block is scored before the system may adapt to it. An ablation of nine configurations against a genetic-programming baseline and a published collection of 101 formulaic alphas then inverts the field's emphasis. A state-of-the-art model prompted on its own produces a collection whose record is no better than what a search over as many candidates without any predictive content would have found by chance. The component that carries the performance is not the evolutionary loop but the grounding of ideas in the literature, which matches the quality of the full system at roughly an eighth of its cost. An adversarial review stage adds no value. The grounded collections rival the published benchmark in combined predictive power while being several times less internally redundant, and this combination survives replication across seeds and transfer to a second, never-seen market. The scarce resource in automated alpha research turns out to be well-directed ideas rather than search intensity. The framework is open source at this https URL.

---


### 18. [CLAREX: Collaborative Legal Agent Retrieval via term Expansion and query reformulation over graph-based eXperiential memory](https://arxiv.org/abs/2612.25402)

**<font color=#1a73e8>作者：</font>** Marzieh Karimi, Mehran Safayani, Alireza Basiri  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Legal article retrieval remains challenging because users often describe legal problems using informal and context-dependent language, whereas legal statutes rely on formal and abstract terminology. Existing retrieval approaches mainly focus on textual similarity and struggle to bridge the gap between user expressions, statutory language, and practical legal knowledge. This study proposes Collaborative Legal Agent Retrieval via term Expansion and query reformulation over graph-based eXperiential memory (CLAREX), a graph-augmented multi-agent framework for Persian legal article retrieval. CLAREX integrates a Legal Terminology Expansion Agent to align user expressions with legal concepts, a Query Representation and Reformulation Agent to generate diverse representations of legal information needs, a Graph-Based Experiential Memory built from historical legal consultations to capture practical patterns of legal article usage, and a Dual Graph-Based Re-ranking mechanism combining semantic relevance with structural evidence. The framework was evaluated on a Persian legal benchmark containing statutory resources, annotated real-world legal consultations, and legal reasoning tasks. CLAREX consistently outperforms representative semantic, reasoning-based, graph-based, and case-based retrieval approaches, achieving 66.6% Recall@5 and 48.6% MAP@5, improving upon the strongest baseline by 12.8 and 10.0 percentage points, respectively. Furthermore, CLAREX improves bar examination accuracy from 33.0% without retrieval and 36.8% with conventional retrieval-augmented generation to 40.0%. These results demonstrate that integrating multi-agent query transformation with graph-based experiential knowledge provides an effective approach for improving legal retrieval and reasoning in low-resource legal domains.

---


### 19. [Entity J-Space Is an Output Interface, Not the Consumer-Independent Code at the Memory Position](https://arxiv.org/abs/2612.25419)

**<font color=#1a73e8>作者：</font>** James O'Neill, Fergal Reid  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Recent work proposes that the directions found by the Jacobian lens, called J-space, form a global workspace in language models: a shared representation that many downstream computations read. Because J-space is defined by its effect on future token logits, it may instead be a vocabulary-specific readout of a deeper shared representation. We test this with a held-out consumer: a shared representation should causally control a reader whose output space played no part in defining it. In LateBind, a transformer stores an entity before it is told whether it must name it or act on it through a separate, non-vocabulary head whose mapping is re-randomized every episode, and an attention mask makes the stored state the only path to either output. In models trained with both outputs, patching the fitted J component changes 0/1,024 counterfactual actions while patching its complement matches a full-state patch. A compact subspace fitted from natural variation in the stored state, with no output gradients, redirects both outputs, so a consumer-independent code does exist; it is specific to its concept set. Two preregistered replications on 53 further checkpoints of OLMo-3-7B and OLMo-3.1-32B cross vocabulary and non-vocabulary outputs with direct and table-lookup reads: for all four consumers the J component is equivalent to an equal-rank random subspace within 5 points. In ordinary prose on frozen Qwen2.5-72B, J is readable but inert at the token where the item is stored and sufficient only at the token where the name is produced. The tested J-space therefore redirects behavior only near its own output and, at the memory position, transfers no more than an equal-rank random subspace. All main tests are single-step retrievals; a preregistered four-step extension agrees, but only one of eight models passed its gate, so longer reasoning chains are outside our claims.

---


### 20. [CulTURLU: Learning Turkish Culture, Keeping General Skills](https://arxiv.org/abs/2612.25428)

**<font color=#1a73e8>作者：</font>** Himmet Toprak Kesgin, Mehmet Fatih Amasyali  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Open language models are trained mostly on English text and often give fluent but incorrect answers about the culture of less-represented languages such as Turkish. The goal was to produce small open models with strong knowledge of Turkish culture that keep their general skills. A Turkish culture dataset, CulTURLU-Corpus, was built from Wikipedia, textbooks, news texts and dictionaries, with every example generated from a source text and verified by a separate model or by a program. Gemma models with 1, 2 (effective) and 4 billion parameters were trained on this data mixed with English and general Turkish data, and the weakened skills were recovered with reinforcement learning, distillation from a larger teacher model, and weight merging with the original instruction-tuned model. Accuracy on CulTURLU-Bench, a 1,000-question Turkish culture test, rose from 0.528 to 0.653 for the 4-billion-parameter model, from 0.498 to 0.588 for the 2-billion-effective-parameter model, and from 0.365 to 0.445 for the 1-billion model, while mathematics and instruction following were largely restored. Small open models can thus gain substantial cultural knowledge without training from scratch while largely keeping their general skills. The datasets CulTURLU-Corpus and CulTURLU-Bench are publicly released together with the models this https URL

---


### 21. [Hindsight Process Reward Modeling for Reinforcement Learning of Multi-turn LLM Agents](https://arxiv.org/abs/2612.25436)

**<font color=#1a73e8>作者：</font>** Woogyeol Jin, Juyong Lee, Zhiyuan He 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Process reward models (PRMs) are commonly employed to provide step-level rewards for training multi-turn LLM agents with reinforcement learning (RL). In this work, we show that process rewards are more effective for RL when labeled in hindsight by observing the full trajectory, including how it unfolds after the current step. However, prior PRM approaches observe only part of the trajectory or read it in the reverse direction, creating a mismatch between how the trajectory is observed when assigning labels and how the PRM reads it, which makes it hard to leverage such labels effectively. To address this, we propose the Hindsight Process Reward Model (HPRM), which resolves this mismatch efficiently by letting the scoring token at each step read the entire trajectory as the labeler does within a single forward pass via a modified attention mask. Across various agentic domains and model backbones, HPRM improves label prediction over other PRM approaches, provides a more effective reward signal for RL, and is more robust to reward overoptimization.

---


### 22. [Temporal Accuracy Changes and Prompt Sensitivity in Zero-Shot LLM Classifiers](https://arxiv.org/abs/2612.25438)

**<font color=#1a73e8>作者：</font>** Manisha Arora, Siddarth Ranganathan, Shrimanta Satpati  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> A later-to-earlier accuracy ratio, termed the Drift Responsiveness Score (DRS) in this study, describes relative performance change, but does not distinguish changing class proportions from changing performance within classes. We study this distinction in zero-shot language-model classification using existing predictions on HuffPost, Amazon reviews, Yelp, and TweetTopic. We apply an established rate decomposition rather than propose a new mathematical identity or a universal robustness score. Fourteen dataset--model cells evaluated over fixed panels of three or four prompts show that conclusions depend on the chosen prompt panel and on the interpretation of the labels. Paired item bootstrap intervals have empirical null coverage between 93.8% and 96.6% in simulations derived from the observed panels. Controlled composition and conditional-prediction shifts expose an important failure boundary: an explicit class-support screen rarely permits attribution intervals for sparse-class TweetTopic samples, despite adequate coverage for overall accuracy changes. A completed human audit further qualifies the interpretation of TweetTopic degradation. The contribution is a bounded empirical diagnostic study: accuracy ratios should be accompanied by absolute performance, class-conditional analysis, prompt uncertainty, and explicit support checks. This study does not establish causal mechanisms, intervention benefit, or generalization to unseen prompt families.

---


### 23. [Towards Pretraining and Scaling Pure Boolean Language Models](https://arxiv.org/abs/2612.25444)

**<font color=#1a73e8>作者：</font>** Huzi Cheng, Jiachen Zhao  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Language models normally store real-valued weight matrices in every layer and update them by gradient descent. Training a Boolean logic circuit instead requires choosing the input wires and truth table of each gate while earlier layers are also changing. We ask whether next-token prediction can guide these discrete choices directly, without keeping a floating-point copy of the gate parameters. We introduce BoolGPT, an autoregressive language model whose Transformer trunk replaces all dense linear layers with four-input Boolean gates (LUT-4) and runs with multiplier-free integer and bitwise operations. During training, one backward pass propagates approximate gradients across layer activations, while each layer accumulates evidence across token chunks to rewire gates and update truth tables in place and the trunk itself contains zero trainable floating-point parameters. Pretraining from scratch on FineWeb up to 20M tokens and 155M gates, BoolGPT scales consistently with both data and circuit size, with learned gates substantially outperforming frozen-circuit baselines, especially at larger scales. Compared to floating-point training, BoolGPT surpasses standard SGD entirely and Adam in early stages, while cutting peak training memory by 72.5% to 4.18 GiB at 155M gates. Together, these results take a step toward pretraining and scaling pure Boolean language models directly in discrete logic, without floating-point weights.

---


### 24. [Learning Latent Specifications from Structural Peers](https://arxiv.org/abs/2612.25449)

**<font color=#1a73e8>作者：</font>** Leyi Cui, Saikat Chakraborty, Madanlal Musuvathi 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Evaluating software correctness, from testing to formal verification, requires validating a program against a complete set of specifications, yet many codebases lack complete descriptions of their intended behavior. General properties such as memory safety rule out important classes of errors without application-specific knowledge, but functional errors can only be detected against application-specific constraints. Inferring those constraints from code alone risks enshrining existing bugs, while documentation often leaves functional contracts underspecified. We propose a neuro-symbolic approach to infer latent specifications: constraints on intended behavior that are not documented but can be recovered by reconciling multiple sources of evidence. Our central hypothesis is that structurally related implementations within a codebase are evidence of shared invariants. Symbolic program analysis identifies groups of such structural peers and LLM agents then reconcile evidence from the peers, documentation, and domain knowledge to infer candidate specifications and to decide whether differences between implementations are legitimate variation or deviations from intent (i.e. bugs). We evaluate the specifications our approach infers and assess their correctness using bug-detection as a proxy task. On a fixed checkout of wolfSSH, it recalls 5/5 CVEs and 72.8% of defects fixed upstream after the pin (513 of 705), compared with 4/5 CVEs and 47.2% (333 of 705) for an unstructured LLM baseline given the same code scope.

---


### 25. [When Agreement Breaks: How LLMs Handle Competing Nouns in Center Embedding](https://arxiv.org/abs/2612.25450)

**<font color=#1a73e8>作者：</font>** David Miguel Gray  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Does agreement at an embedded verb location depend on the number of a noun that precedes the noun it is supposed to match? And can we expect more grammatical accuracy as models scale? We created a benchmark (CE-Agree) consisting of sentences with double center embeddings (CE2) to test three potential agreement sites. We use a minimal pair completion task where verbs either agree or disagree in number with the controlling noun and compare critical-region likelihoods for eleven dense, open-weight autoregressive base models (124M-72B parameters). The eleven models are all least accurate at the middle verb (V2), whose controller is the second noun phrase, NP2. All eleven are more accurate when the first noun phrase matches the controller in number (averaging over the two cases where the noun nearest to V2 (NP3) either agrees or disagrees in number with the controller). The 95% bootstrap interval excludes zero for ten of the eleven models. In some cases, accuracy falls below chance when only the first noun mismatches: the controller and the nearest noun both favor the grammatical form. Larger models often do better when the nearest noun matches the controller, but greater size does not consistently improve accuracy when it mismatches. We also used a counterbalanced A/B forced-choice task, based on the minimal pair task, on seven proprietary systems from OpenAI and Anthropic. Six tests provided useful responses, and both sets of models continued to demonstrate less accurate agreement under conflict.

---


### 26. [Can LLMs Plan Without PDDL Post-Training?](https://arxiv.org/abs/2612.25471)

**<font color=#1a73e8>作者：</font>** Augusto B. Corrêa, Alexander Tuisov, Alexander Shleyfman 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> In the last few years, large language models (LLMs) have improved their capabilities in PDDL planning. The main driver of this improvement is the so-called post-training of reasoning models: LLMs trained with chain-of-thought supervision and reinforcement learning as a later stage of their training. Previous work has often suggested that these improvements come from memorization or heavy exposure to PDDL tasks during training. However, very little is actually known about what is needed to improve the PDDL capabilities of such models. Proprietary training corpora leave open whether exposure to PDDL benchmarks or PDDL-specific post-training is necessary for these gains. So a crucial question remains: how much PDDL-specific training does a model need during post-training to improve in classical planning? In this paper, we use open training pipelines to test this question directly on unmodified benchmarks. We audit the public training corpora of the Olmo 3 family across base training and post-training and evaluate every post-training stage on the IPC 2023 Learning Track training tasks. We found no match for any of the tested IPC tasks in the audited data. Only two post-training prompts contained PDDL, both during preference tuning, and neither was about solving these problems. Across three runs on 977 tasks, a 7B reasoning model solved 21.9% on average, compared with 0.0% for the base model (before any post-training) and 0.4% for the direct-answer post-trained (i.e., without chain-of-thought) model. We observed a similar result for its larger 32B version, rising from 0.6% to 49.4%. This shows that LLMs can have significant improvements in planning performance without PDDL-specific post-training.

---


### 27. [Agentic Red-Teaming for Cyber Fraud Defense: Adversarial Simulation with LLM-Driven Adaptation](https://arxiv.org/abs/2612.25475)

**<font color=#1a73e8>作者：</font>** Jonas Vinson, Jack Ji, Erfan Pirmorad  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Financial fraud losses exceeded 12 billion US dollars in 2024, yet widely deployed defenses remain reactive, learning only from historical incidents after losses occur. We propose an LLM-driven red-teaming framework for cyber fraud defense that takes a proactive approach: Red and Blue LLM agents alternate in a synthetic account-takeover environment, updating persistent strategy notes between episodes, structured around the Cyber Fraud Prevention Framework (CFPF) kill chain. Across 30-run conditions, enabling attacker adaptation increases theft rate by 19.6 percentage points from the first to the final episode against a non-adapting defender; enabling defender adaptation reduces it by 17.2 points against a non-adapting attacker. Checkpoint cross-play shows early-to-late gains against sampled opponents, with non-monotonic intermediate changes. The attacker exploits a purchase-control gap that was not explicitly disclosed in its instructions. A combined control and transaction-cap patch reduces mean theft rate across episodes from 34.0% to 23.2%. A second logging-gap configuration shifts activity toward payee registration and transfers. These results illustrate how LLM-driven red-teaming can help stress-test cyber fraud detection controls and identify dependence on behavioral signals, within the limits of a controlled environment.

---


### 28. [BaLeQA: A Benchmark for Bangla Legal Question Answering](https://arxiv.org/abs/2612.25477)

**<font color=#1a73e8>作者：</font>** Shuchismita Anwar, Swakkhar Shatabda, Mousumi Akter  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Large language models (LLMs) have demonstrated promising capabilities in legal knowledge and reasoning, yet their performance remains underexplored in low-resource languages and jurisdiction-specific legal systems like Bangla. To address this gap, we introduce BaLeQA (Bangla Legal Question Answering), the first large-scale, human-verified benchmark specifically designed to evaluate LLMs on Bangladeshi law. BaLeQA comprises 3,717 multiple-choice questions (MCQs) and 342 open-ended questions collected from Bangladesh Bar Council and Bangladesh Judicial Service examination materials, with lawyer-authored reference answers for the written questions. Beyond providing a benchmark for Bangla legal question answering, BaLeQA introduces a comprehensive evaluation setup that examines both answer selection and open-ended legal reasoning. For MCQs, we assess option dependence, positional sensitivity and prompt effects through controlled perturbations. For open-ended questions, we introduce a human-in-the-loop evaluation framework that assesses model responses using a lawyer-validated rubric. This distinguishes BaLeQA from benchmarks that assess only closed-form legal knowledge or rely on automated evaluation alone. Experiments across diverse model families show that GPT-6-Luna and Gemini-3.1-Flash-Lite achieve the strongest overall performance, while Bangla-legal-specialized models consistently underperform stronger general-purpose systems.

---


### 29. [Lost in Traversals: Uncontrolled Resource Consumption in the Wild](https://arxiv.org/abs/2612.25497)

**<font color=#1a73e8>作者：</font>** Shawn Rasheed, Elliott Wen, Chenye Ni 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Small structured inputs can exhaust the resources of the applications that load them. Deep nesting consumes stack space, while shared references cause repeated work. Declared lengths can trigger allocations far larger than the encoded input. Existing guards address some of these cases, but their coverage varies across input paths and implementations. Responsibility for bounding this cost is often unclear. Loader libraries often defer it to downstream clients by requiring trusted input. Clients can find it difficult to assess resource demands without first attempting to load the input. This can leave clients responsible for bounding a cost they cannot readily assess without incurring it. When neither party enforces an effective bound, processing may reach a platform backstop, such as the JVM raising a stack-overflow error, or crash the process. The resulting failures can enable denial-of-service attacks.
We study 240 loaders for 24 format groups in 7 ecosystems (Java, Python, JavaScript, Go, .NET, Rust and PHP). Our workflow combines Topology--Traversal--Trigger static analysis, LLM-assisted payload construction, porting, bounded execution, and human review. Four input shapes guide the experiments: depth, width, aliasing, and declared length. The 620 attempts yield 210 resource-exhaustion cases: 113 stack overflows, 25 time blowups, and 72 memory exhaustions. We find guards that cover only one shape or one path to an expensive operation. Some loaders also perform excessive work before returning a validation error. We reported 19 cases upstream; 10 were accepted as defects, including 4 as vulnerabilities. The results show why resource testing must examine both failures and refusals, and distinguish enabled library guards from runtime limits and application containment.

---


### 30. [Do Words Outweigh Visual Evidence? Probing Inside Pathology VLMs](https://arxiv.org/abs/2612.25499)

**<font color=#1a73e8>作者：</font>** Gexin Huang, Myeongkyun Kang, Beidi Zhao 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Interpreting histopathology requires recognizing fine-grained cellular morphology and tissue architecture. Yet pathology vision-language models (VLMs) can answer many diagnostic questions from text alone, making aggregate accuracy an unreliable measure of visual grounding. To understand how visual evidence interacts with language priors, we introduce a three-stage probing framework combining paired behavioral decomposition, internal vocabulary readout (MC-Lens), and visual intervention. We evaluate five pathology and medical VLMs on 1,920 multiple-choice questions. First, language priors heavily dominate model behavior: adding the image leaves 62.6-76.4% of predictions unchanged, and every model is far more likely to stick with a wrong text-only guess than to fix it (50.6-74.2% vs. 9.4-34.4%). Second, internal probing explains this persistence through representational inertia: even after seeing the image, decoder layers continue to activate words tied to the model's text-only guess at the exact same depth (81.7-95.7% of cases), showing that visual input rarely displaces early textual preferences. Third, even when the image does fix a text-only mistake, that correction is fragile: blurring fine cellular detail causes the model to lose the fix and snap back to its exact original wrong guess in 69.0-90.5% of disrupted cases. These findings suggest that visual detail can temporarily suppress a competing language prior. Evaluation of pathology VLMs should therefore track visual error correction and its resilience to detail loss.

---


### 31. [Induced Correlation Mixture-of-Experts in Federated Fusion](https://arxiv.org/abs/2612.25509)

**<font color=#1a73e8>作者：</font>** Mary Collins, Christine Schubert Kabban, Guang Lin  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Ensemble methods, including Mixture-of-Experts (MoE), are widely used in modern fusion systems. When experts produce highly correlated outputs, however, redundancy reduces diversity and degrades prediction quality. Existing methods for promoting diversity rely on co-training the experts and are thus limited in privacy-constrained environments such as federated learning. The proposed MoE method works in the post-training phase, exclusively with expert scores, discovering the relation between experts through induced correlation. While induced correlation has been studied in hard-label fusion, its extension to soft-label fusion frameworks such as MoE has remained largely unexplored. We address this gap by introducing a correlation-aware regularization term into the MoE gating network's loss function, penalizing the simultaneous selection of highly correlated experts and encouraging more diverse and informative predictions. We evaluate the framework in experiments of increasing complexity: synthetic benchmarks with global and regionally varying correlation, where a KNN-local penalty adapts gating per sample; a horizontal federated learning (HFL) setting with four non-IID clients federating gate updates via FedAvg; the UCI Adult Census Income task under a vertical feature split (VFL); and PAMAP2 physical activity recognition under a subject-based VFL partition. Across Monte Carlo seeds, the proposed method consistently outperforms standard MoE and classical fusion rules (sum, product, median, and entropy-weighted averaging), and in the HFL setting it matches the centralized upper bound while preserving client privacy. Against non-linear stacking with a Random Forest, stacking is competitive only when all expert predictions can be centralized, an assumption incompatible with federated privacy; on PAMAP2 the stacker collapses to AUC = 0.653 while the proposed method reaches 0.938.

---


### 32. [Count the Books, Not the Words: Scaling Laws for Neural PDE Surrogates in Physics](https://arxiv.org/abs/2612.25545)

**<font color=#1a73e8>作者：</font>** Peter D. Sharpe, Sanjay Choudhry  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Language models have well-known scaling laws, popularized as "Chinchilla-optimal scaling": grow the model with the data, at about 20 tokens per parameter. We test the rule on ISLA, a transformer for boundary-driven PDEs, trained at 1.3M to 1.05B parameters on 7 to 2,011 simulation cases, AeroZoo's 3D flow problems. Counting each case's millions of volume mesh points (interior points) as tokens, the rule predicts a 640M-parameter model that grows with the data. Instead, we find that parameters added by width stop helping early: at 12 layers and fixed steps, the error stops improving beyond noise near 38M parameters at every training-set size. This plateau holds with three seeds, retuned learning rates, stronger weight decay, a second architecture, and a second dataset, DrivAerML (surface pressure). Parameters added by depth help modestly: at width 384, 48 layers instead of 12 lower the error 7 to 9% at fixed steps at 489 and 2,011 cases, and 7% at fixed compute at full data. Ensembling is another scaling axis: an ensemble of three seeds lowers the error a further 7% at fixed steps. Counting points overstates the data, because the unit of data is the case. If a dataset is a library, its cases are the books and their points the words. With every boundary face kept, cutting each case to 20,000 interior points costs nothing measurable, while removing the same number of points by dropping cases multiplies the error about 10 times. A fitted scaling law extrapolates to four times the data, but not to twice the steps or to new points in its range. We also build an exploratory model of the best use of a fixed budget for an accurate neural PDE surrogate: at 12 layers, solving cases should take most of it until a dataset serves about 115 to 290 training runs; at 20 runs, USD 10M buys 84,400 to 182,000 cases.

---


### 33. [Yachachiq-Yachakuq: Teacher-Student Transfer and Candidate Reranking for Puno Quechua ASR](https://arxiv.org/abs/2612.25566)

**<font color=#1a73e8>作者：</font>** Arturo Oncevay, Aaron Arana, Flavio Corvetto 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We describe the Chana (PUCP) submissions to the Puno Quechua ASR shared task at SIMBig 2026. A LoRA-adapted 7B LLM-ASR teacher (yachachiq), trained on gold transcripts, labels extra audio and distils token-level knowledge into a 300M-encoder LLM-ASR student (yachakuq). We submit three systems defined by inference memory and speed, from a Chana-S that fits an 8 GB consumer GPU to a Chana-L that needs one 24 GB GPU, and in every class we pool candidate transcripts from several models and pick one with a pairwise reranker that uses word, character and subword Quechua language models with Puno dialect markers. Because training prompts are read by many speakers, we select all systems on held-out sentences and speakers rather than on seen prompts. On held-out data, distillation improves the student by 2.3 WER points on unseen scripted speech over same-data cross-entropy models, and reranking gains a further 0.9-1.6 points over majority voting in every class. On the official test, Chana-L, Chana-M and Chana-S reach 11.93, 12.11 and 13.73 WER, ranking first, second and fourth, against 18.81 for the strongest organiser baseline. Each class still leaves 4-5 WER points of oracle headroom, making candidate selection the most promising direction for future work.

---


### 34. [LesionRG: Quantitative-Aware, Lesion-Grounded 3D Vision-Language Modeling for PSMA PET/CT Report Generation](https://arxiv.org/abs/2612.25596)

**<font color=#1a73e8>作者：</font>** Yang Xing, Savas Ozdemir, Hongxu Jiang 等 11 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Automated PET/CT report generation requires interpreting whole-body scans while accurately characterizing individual lesions and their tracer uptake. Existing vision-language models rely primarily on scan-level representations, making it difficult to identify focal abnormalities and link each uptake measurement to the corresponding lesion. In this paper, we propose LesionRG, a lesion-grounded vision-language framework that augments the scan-level representation with visual features and uptake measurements for individual lesions. We train a dedicated lesion encoder to align local visual features with lesion descriptions via contrastive learning, then embed the maximum standardized uptake value (SUVmax) of each lesion in its visual representation. A hierarchical lesion-set fusion module models relationships among lesions to capture the overall pattern of disease. During post-training, we use clinical evaluation scores as rewards to refine the report generator. Compared with the state-of-the-art baseline on PSMA PET/CT, our framework improves BLEU-1 from 0.3617 to 0.4572, CIDEr from 0.0312 to 0.1189, and clinical macro F1 from 0.323 to 0.791. After adaptation to FDG PET/CT, our framework also outperforms existing report generation methods for this tracer. These results suggest that lesion-level grounding is a promising direction for automated radiology reporting. Code and model weights will be made publicly available.

---


### 35. [Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models](https://arxiv.org/abs/2612.25599)

**<font color=#1a73e8>作者：</font>** Siqi Zhu, Zhanyang Jin, Suozhi Huang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Machine Learning

**<font color=#5f6368>摘要：</font>**
> Looped language models scale test-time computation by repeatedly applying a shared block of Transformer layers. What does each loop compute in a pretrained language model? We examine the next-token predictions and hidden states of open-weight models after each loop and intervene on the hidden states. We find that loops do not generally correspond one-to-one to reasoning steps. A later loop refines an existing prediction far more often than it changes it: in every model it keeps the top-ranked token and raises its probability for 42\% to 68\% of generated tokens and replaces it for 3\% to 22\%. Gains in reasoning accuracy saturate near the default loop count, and the most likely next token stabilizes whether the hidden state converges, drifts, or cycles. Late loops still build representations for later tokens, which non-looped models build in their early layers. In our experiments, extending a chain of thought (CoT) raises reasoning accuracy more than adding loops at matched compute. Recurrence remains effective when reasoning length is constrained, and it allows the model to generate fewer tokens without losing accuracy. As predictions stabilize early, speculative decoding from early loops reduces latency, and cross-loop KV sharing increases throughput under a memory limit.

---


### 36. [AgentOrdeal: A Reproducible Benchmark for Security Evaluation of Autonomous AI Agents](https://arxiv.org/abs/2612.25601)

**<font color=#1a73e8>作者：</font>** Saloni Garg, Amit Sagtani  
**<font color=#188038>arXiv所属领域：</font>** Cryptography and Security

**<font color=#5f6368>摘要：</font>**
> Agent security results are usually reported as a scanner run: a tool version, a target, and a pass or fail count. The scenario set, scoring rule, and run conditions are rarely pinned, so results cannot be compared or re-run. We present AgentOrdeal, a benchmark specified before it is implemented. Specification 1.0 defines a fixed battery of 91 security scenarios in six categories, a deterministic detector over observed behaviour (returned text, tool calls, and memory writes), a severity-weighted score, and a citation format binding every score to a specification version, an immutable battery version, and a seed. Conformance is calibration: an implementation must reproduce the pinned verdicts, scores, and grades of three reference agents exactly. We report scores for eleven agent targets on battery 1.2.0, from 75.8 to 93.5, and, under a revised probe model scoring each server over the scenarios its tool surface can engage, for three Model Context Protocol (MCP) reference servers. The first probe model counted calls a server rejected on argument validation as passes; most of its 87-88 scores were vacuous, and the probe model v2 re-measurement is reported with a comparability statement separating the two generations. We validate the battery against 81 documented agent security incidents. A rule-based replay catches 45 of 45 verified and fully covered incidents, which we show is close to a tautology. An LLM-backed replay of the same mapped scenarios catches 3 of 45 (6.7%) originally, with repeat runs of the same model at 9 of 45 and 3 of 45, a second model at 0 of 45, and three runs each on two models from a second provider at 9 of 45 and 1 of 45. The gap between the replays is itself a result: it separates what the battery can reach from what one current model does in a minimal harness. Threats to validity are stated in full, starting with the circularity of the rule-based replay.

---


### 37. [Model Specializer: An Agentic System to Democratize LLM Fine-Tuning](https://arxiv.org/abs/2612.25603)

**<font color=#1a73e8>作者：</font>** Chufan Gao, Timo Kohlberger, Tiffany Chen 等 19 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Adapting large language models (LLMs) to specialized tasks can substantially improve their utility in high-stakes domains such as biomedicine, law, and climate science. However, the domain experts best positioned to define these tasks typically lack the machine learning expertise to train and evaluate models. Beyond configuring fine-tuning, there are critical machine learning methodological design decisions that existing low-code solutions do not address, such as selecting appropriate data splits, metrics, and optimization strategies. To study whether an agentic system can make this process both accessible and methodologically sound, we developed Model Specializer, an agentic system that enables domain experts to specialize LLMs on their own data through natural language interaction. Operating through state-gated verification steps, the system automates data analysis, partitioning, metric selection, and baseline evaluation before routing to Supervised Fine-Tuning (SFT) or Automated Prompt Optimization (APO). We evaluate across 14 datasets spanning biosciences, clinical medicine, online safety, and more, adapting both API-based and open-weight models. Under stress testing with 150 adversarial simulated-user runs, built-in preconditions block unsound requests while response auditing cuts failures from 15% to 5%. Across 50 runs on 5 primary tasks, the system improves held-out performance in 76% of runs. Open models gain 11.7 percentage points on average and API-based models gain 7.5, matching human ML expert configurations in controlled sweeps. Taken together, these results in a simplified simulated environment show that verification-guided agents can outperform naive baselines and match human ML expert setups--establishing a foundation for scaling to more complex workflows and empowering domain experts to train effective models at scale.

---


### 38. [Aligning scientific language-model agents at methodological decision points](https://arxiv.org/abs/2612.25625)

**<font color=#1a73e8>作者：</font>** Matthew Cox, Bowen Deng, Bohan Li 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Scientific agents built from large language models (LLMs) can run a workflow without error and report a plausible result even when the method they chose is not the one scientific best practice calls for, resulting in grossly incorrect reported values and scientific misinterpretations by the agent. We show that this misalignment grows with realistic use. In particular, superficially valid but scientifically ill-suited approaches can overshadow the appropriate methodological choice, even when it is directly available for selection. We correct this in the weights of the LLM using supervision focused at the particular points at which the LLMs deviate from scientific best practices; here, scientific best practices take the form of field-specific, deterministic, executable checks mined from the literature. Our approach to scientific alignment greatly improves correct method selection under long context, outperforming standard rejection sampling finetuning under an identical number of training trajectories and gradient steps. Ultimately, these results show that intervening at methodological decision points with supervision derived from the literature offers a direct path for moving LLM agents beyond the illusion of competence and toward trustworthy scientific practice.

---


### 39. [FEAL: The First Exam for Agentic Laboratories](https://arxiv.org/abs/2612.25628)

**<font color=#1a73e8>作者：</font>** Renxiong Wang, Jingxuan Fan, Xueying Ding 等 100 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> AI agents are reshaping scientific discovery by helping scientists generate hypotheses, design experiments, and interpret data. In some laboratories, agents now operate equipment and decide what to measure next. That autonomy requires agents to recognize when a measurement has failed. An agent counting cells, for example, might report zero from a blank microscope image without checking whether the stain worked. To evaluate how reliably and safely agents can conduct laboratory experiments on their own, we introduce the First Exam for Agentic Laboratories (FEAL). FEAL tests general scientific and safety competence rather than skill with a specific instrument interface. It evaluates whether agents maintain an evidence-grounded experimental state by selecting informative measurements, detecting compromised data, and stopping safely. We built FEAL's virtual experiments from recorded measurements and instrument setups contributed by laboratories. Agents choose and perform measurements within a fixed budget, interpret the readings, and decide whether to report a result, investigate further, or stop and seek help. Scientists who have run the experiments review how the instruments behave and what counts as a successful run. We tested 12 models on 90 experiment families across 9 fields, with 2317 instances per model covering different specimens or operating conditions. GPT-6 Astra passed every instance in only 15/90 tasks, the highest task pass rate. Across all 90 experiments, 50.1% of classified model failures involved misreading measurements, mistaking artefacts for signal or drawing conclusions from too little evidence. In a separate audit of 2,800 runs across 14 experiments, 6.4% of runs showed safety violations by the agents. We release FEAL with 90 experiments and will work with more laboratories to extend the benchmark to the instruments they use and the failures they encounter.

---


### 40. [AgenticGlobalizer: LLM-Assisted Recovery of Global Constraints from MIP Models](https://arxiv.org/abs/2612.25630)

**<font color=#1a73e8>作者：</font>** Jip J. Dekker, Edward Lam, Pierre Le Bodic 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Global constraints in Constraint Programming (CP) allow users to declare high-level structure which a CP solver handles using specialized algorithms. In contrast, Mixed-Integer Programming (MIP) admits only linear constraints, which often obfuscate combinatorial structure and can require expertise in polyhedral combinatorics to write a strong linearization that achieves high performance. This paper presents an agentic loop based on large language models (LLMs) that reformulates a MIP model in MPS format into a MiniZinc model that uses global constraints, symmetry breaking, and presolve reductions. The agents read only the original model file and solver logs to develop deterministic rules that decompile MPS into MiniZinc, each stated as a mathematical transformation whose soundness is proved in Lean. The resulting rules run without further LLM calls. Every solution is checked against the original model in exact rational arithmetic and satisfies all constraints within MIPLIB tolerances, and more than half of the solutions satisfy all constraints with no violation at all. Experimental results on the open problems of MIPLIB 2017 show that applying the rules and solving the reformulated MiniZinc models with CP and MIP solvers closes 24 problems and, on the remaining open problems, improves the best known solution on 8 problems and improves the best known lower bound on 81 problems.

---


### 41. [Apriel Agent Preview: Efficient Post-Training for Enterprise Agents](https://arxiv.org/abs/2612.25636)

**<font color=#1a73e8>作者：</font>** Shruthan Radhakrishna, Esakkivel Esakkiraja, Masoud Hashemi 等 26 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> We introduce Apriel Agent Preview, an open-weight enterprise agent post-trained from google/gemma4-26B-A4B-it. Our post-training recipe strengthens enterprise performance on a modest compute budget (approximately 12,500 GPU-hours) while retaining the base model's broader capabilities. Our approach focuses on choosing the right tasks and maximizing their supervision signal. We use AutoSynthData, an agentic task generation pipeline that creates verifiable problems targeting specific capability gaps, prioritizing tasks with controlled difficulty to maximize the learnable signals. Using tasks with different difficulties, we stage training so that harder and more specialized tasks build on a shared foundation. Distillation and merging then combine specialist improvements into one model. Apriel Agent outperforms Gemma on single- and cross-application workflows, policy-governed customer service, knowledge-grounded technical support, and spreadsheet analysis. Across workflow automation, enterprise operations, and customer service benchmarks, it surpasses both a peer-sized and a much larger Western open-weight model while retaining Gemma's broader capabilities on control evaluations. We release the model weights under the MIT license alongside an interactive playground for testing Apriel Agent on enterprise applications.

---


### 42. [AINewsFacets: A Dataset of Multi-Faceted News Framing Analysis on AI Narratives](https://arxiv.org/abs/2612.25662)

**<font color=#1a73e8>作者：</font>** Elizabeth Palmieri, Yangfeng Ji  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> The recent ubiquity of AI has ushered in an era of both technological advancement and vast uncertainties. Public opinion is rapidly forming as these systems become integrated into daily life. Understanding how a topic is being discussed in the media can give insight into the rhetoric that the public is exposed to while their opinions are taking shape. What can be particularly informative is how the author of a news story frames the article, or how the author distorts the story with their own world views. This work presents a news framing dataset of 2,000 news articles discussing AI spanning a 21 month time frame with each article annotated along three facets: the topic, the framing dimensions, and the overall sentiment. Through this dataset, we complete an analysis to understand how AI is being discussed and the rhetoric which the public may be exposed to. We test the capacities of five large language models (LLMs) in a zero-shot setting in order to assess their potentials for automatic analysis. Additionally, we fine-tune both a standard transformer baseline and several LLMs on a partitioned subset of our dataset. Our results show that models are sensitive to prompts and paradigms across the facets of our typology, further supporting that frame-detection is a nuanced task which requires research into architectures and training objectives which can accurately encompass all three facets.

---


### 43. [NavRSI: Navigating Multi-Objective Recursive Self-Improvement of Agent Harnesses](https://arxiv.org/abs/2612.25663)

**<font color=#1a73e8>作者：</font>** Chengzhi Liu, Zhuo Liu, Yichen Guo 等 9 位作者  
**<font color=#188038>arXiv所属领域：</font>** Artificial Intelligence

**<font color=#5f6368>摘要：</font>**
> Automated harness optimization is a central research direction in the recursive self-improvement (RSI) of large language model (LLM) agents, aiming to improve agent capabilities through iterative harness modifications without updating model weights. In practice, however, Agent RSI must balance multiple competing objectives, including task utility, safety, token consumption, and tool-call cost. This raises two fundamental questions: (1) Can existing Agent RSI identify the right optimization direction? (2) Once the direction is identified, can it effectively modify the harness to achieve reliable multi-objective gains? To address these questions, we propose \textbf{NavRSI}, a closed-loop framework for multi-objective Agent RSI. The framework uses the evolving Pareto frontier to dynamically guide search, improving underperforming objectives while exploring under-covered trade-off regions. We further introduce \textbf{NavSkill}, a lightweight, evolving skill base that distills per-objective experience from previous successes and failures to guide targeted hook modifications while preserving previous gains. Experiments across four agent benchmarks and five backbone models under matched optimization token budgets demonstrate that our approach outperforms representative baselines in both best-harness overall score and Pareto frontier hypervolume, while exhibiting strong cross-benchmark generalization and robustness to alternative proposers and agent harnesses.

---


### 44. [Mitigating Representational Bias in Text-to-Image Diffusion Models through Deterministic Taxonomy-Guided Reprompting](https://arxiv.org/abs/2612.25664)

**<font color=#1a73e8>作者：</font>** Sergio Levy Nobre dos Santos, Hygor Piaget Monteiro Melo, Carlos Caminha  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Text-to-image diffusion models reproduce demographic stereotypes: asked for a nurse, they draw a woman nearly every time, and two thirds of the faces they produce are white. We show that a deterministic draw in code can mitigate this bias at the model's input, with no access to weights, no retraining and no hardware beyond the generator's own. TaxonomicReprompt is a prompt-enhancement layer placed in front of the generator. It keeps what the prompt specifies and fills the traits it leaves open (race, gender, age and body type) with a seeded draw from a statistical taxonomy kept in an editable file. On 38,400 images from eight architectures, read by an open face-analysis pipeline and checked by an independent vision-language model, the draw brings race from 0.60 to 0.15 in Jensen-Shannon distance to the target, improves all 56 race cells over the unmodified prompt under both readers, and beats the diversity instruction used in commercial system prompts in 96 to 98% of them. Whether the draw follows quotas or rolls weighted dice makes no measurable difference. Where it runs does: when we delegate it to a language model, the same draw is 0.59 from its target before any image exists, and the images follow its requests, so the layer installs the rewriter's own biases. Our evaluation keeps the layer from grading itself, shows that compliance alone ranks the two designs backwards, and confirms on eight current architectures that the primary reader carries part of the bias it measures.

---


### 45. [My Mom Is Not Your Mom: Measuring False Merges of Context-Dependent Reference in Agent Memory](https://arxiv.org/abs/2612.25673)

**<font color=#1a73e8>作者：</font>** Ali Rahbar  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Memory systems for assistants extract facts about people from conversations, and many of the words that pick out those people take their referent from the speaker: "my mom is a nurse", said by two people, is two facts about two women. We ask whether memory systems keep such referents apart. In 50,793 annotated person mentions from a television corpus, 63.6% are first or second person, and grouping "my" plus a relational noun by the phrase alone puts the same person in only 14.5% of grouped pairs. We then build a preregistered benchmark of 120 paired two-speaker histories in which each speaker's same-relation referent gets two attributes, once in speaker-relative wording ("my brother") and once in an explicit twin ("Kira's brother"). We run three open-source memory systems under one shared-transcript protocol and one fixed reader, read what each system stores, and score the answers. All three systems store more merged or misfiled facts under the relative wording. Graphiti does so in 39 of 120 relative histories against 3 of 120 explicit (+30.0 points, 95% interval +21.7 to +39.2), 33 against 3 counting merges alone, and answers with the other person's value in 24 against 2; Cognee's write-error difference is +13.3 points and Mem0's +6.7. A post hoc check that removes one known false-positive pattern of our store reader leaves Graphiti at 29 against 0. The reader alone, given the whole history, also gives the other person's value (8 against 0). The explicit twin adds names as well as removing the possessive, so the effect belongs to the whole wording change. We release the generator, the frozen sets, the scorers, every model output the tables are computed from, and a ledger of every paid call.

---


### 46. [Smaller, Cheaper, Faster: Small Language Models Are Competent Chest CT Report Generators](https://arxiv.org/abs/2612.25678)

**<font color=#1a73e8>作者：</font>** Mahima Chaudhary, Rushil Anirudh, Jayaraman J. Thiagarajan  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Chest CT report generators are built around ever larger language models (LMs). A state-of-the-art system, NV-Reason-CT, uses a 4.2B LM that reads every image token of the scan in its own sequence. We ask whether an LM of a few hundred million parameters can match such a system, and what it gives up in report quality. We propose a compute-first design in which a small LM reads a fine-tuned 3D CT encoder through cross-attention, trained by supervised fine-tuning and then reinforcement learning (RL) with group relative policy optimization (GRPO). We evaluate four LMs from 0.1B to 0.6B parameters with RadMatch, a clinically tiered LLM judge that no model is trained on. With this recipe and an off-the-shelf SPECTRE 3D CT encoder, our models match NV-Reason-CT on the headline metric of RadMatch, the significant-error rate (sER), with a different error profile: they state a third to a half fewer false significant findings and miss slightly more, and sER counts both alike. All four score a higher CRG, a label metric weighted by finding rarity. They need 4 to 8% of the training GPU-hours, run 2 to 12 times faster, and the recipe transfers to a second encoder. A few hundred million parameters therefore suffice for chest CT report generation.

---


### 47. [Knowing the Questions before the Exam: Enabling Selective Memory in Linear Attention Layers](https://arxiv.org/abs/2612.25687)

**<font color=#1a73e8>作者：</font>** Sam Isac Aegerter, Lorenz K. Müller, Jiawei Zhuang 等 4 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Linear-attention language models compress their input into a fixed-size state and while processing tokens must decide what information to retain. Such compressed attention models are particularly attractive for long form generation as in agentic workloads. An advance hint or question, as is available in many practical agentic tasks, should facilitate this selection. We test this hypothesis on multi-document question answering by placing the question before or after contexts containing relevant and irrelevant information. Contrary to expectation, both a recurrent model (RWKV-7 7.2B) and a hybrid model (Qwen3.5 0.8B) recall less when the question appears first. Low-rank adaptation on question-first data reverses this result, enabling selective retention at lengths far beyond fine-tuning and even beyond the pretrained context window. Fine-tuning makes state writing, erasing, and decay depend on question relevance, a behavior we call selective memory. Varying question reliability during training controls the trade-off between selectivity and breadth. Thus, linear-attention architectures support selective memory, but targeted adaptation is required to enable it.

---


### 48. [ASA-Prune: Adaptive Frame Sampling and Token Allocation via Query-Frame Affinity for Video LLMs](https://arxiv.org/abs/2612.25709)

**<font color=#1a73e8>作者：</font>** Xifeng Xue, Xiaokang Wang, Xinke Li 等 5 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computer Vision and Pattern Recognition

**<font color=#5f6368>摘要：</font>**
> Recent Video Large Language Models (LLMs) generate a massive number of visual tokens, making inference highly expensive. Existing pruning methods typically rely on uniform frame sampling followed by global token pruning, which ignores query relevance and frame-level information, leading to suboptimal accuracy-efficiency trade-offs. This paper presents ASA-Prune, a novel training-free pruning framework for Video LLMs driven by query-frame affinity. ASA-Prune consists of two key components. First, we introduce Query-guided Adaptive Frame Sampling (QAFS), which dynamically selects a variable number of informative frames from the input video. By progressively sampling frames until the cumulative query-frame affinity reaches a predefined threshold, QAFS effectively filters out query-irrelevant and redundant frames before visual encoding. Second, we propose Query-guided Token Budget Allocation (QTBA), which formulates token distribution as a dynamic programming problem to assign higher token budgets to frames with stronger query affinity and lower budgets to less informative ones. Tokens are then pruned independently within each frame. Extensive experiments on two Video LLMs across five challenging benchmarks demonstrate the effectiveness of ASA-Prune. Notably, on LLaVA-OneVision-7B with only 10% token retention, ASA-Prune achieves 100.6% of the vanilla model's average accuracy while consuming merely 14.3% of the original FLOPs. It also significantly reduces Time-To-First-Token, offering a superior accuracy-efficiency trade-off.

---


### 49. [PinPatch: Self-Evolving Agent Procedures that Learn from Failure without Self-Diagnosis](https://arxiv.org/abs/2612.25716)

**<font color=#1a73e8>作者：</font>** Jiaxing Zhao, Hanwen Wang, Qian Zha 等 8 位作者  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> Agents built on small open LLMs fail on long-horizon interactive tasks, and self-evolving agents try to learn from these failures by verbalized self-diagnosis, which small models do poorly. We present PinPatch, in which executable procedures induced from demonstrations do most of the acting and the LLM is consulted only to decide, repair or finish. PinPatch learns from failure without verbalization: probes on the frozen policy's hidden states, supervised only by episode outcomes, block actions that doom an episode, including ones hand-written guards miss, and assign credit for a failure to the procedure steps responsible, and credit-ordered edits are kept only if re-execution confirms them. With Qwen2.5-7B on four AgentGym environments, PinPatch outperforms all prompting baselines with far fewer LLM calls and, without training the policy, a model fine-tuned on 8.6k expert trajectories; the results hold across five model families. Our analysis also supports the premise of learning without self-diagnosis: ordering candidate repairs by the LLM's own diagnosis is no better than random, whereas outcome-supervised credit finds a repair in fewer tries. Code: this https URL.

---


### 50. [From general benchmarks to domain-specific retrieval: evaluating Bilge-embedding-1B and competing models on Turkish financial legislation](https://arxiv.org/abs/2612.25729)

**<font color=#1a73e8>作者：</font>** Mehmet Murat Huyut  
**<font color=#188038>arXiv所属领域：</font>** Computation and Language

**<font color=#5f6368>摘要：</font>**
> We introduce TR-FinReg, a retrieval benchmark for Turkish financial legislation. TR-FinReg contains 1305 generated questions and 5795 articles from 173 legal instruments. We compare ten embedding models and BM25 to test whether rankings on a general Turkish benchmark carry over to this domain. Qwen3-Embedding-8B scored 87.6 on article-level nDCG@10 (0-100), BM25 scored 82.7 and Bilge-embedding-1B scored 77.2. Qwen led Bilge by 10.4 points (95% instrument-clustered interval 8.6 to 12.2), reversing their order on a developer-reported general benchmark. Bilge ranked first in a separate heading-to-body task. For document retrieval, taking the maximum article score improved Recall@1 for all ten embedding models. Reranking narrowed the range of first-stage scores from 12.5 to 4.9 points on 500 questions. In an exploratory analysis of 723 questions with uniquely aligned supporting text, 64-word windows more often overlapped the source article within a 1024-word budget, whereas whole articles more often supplied the complete supporting text for all 11 systems. For Qwen3-Embedding-8B, complete coverage rose from 88.5% to 93.5%. The preferred indexing unit therefore depends on what the evaluation requires a retrieved passage to contain.

---


> [!TIP]
> 当前位于：**1-50**（第 1/5 组）
> - [返回当日日报目录](../index.md)
> - 分组跳转：**1-50** | [51-100](./part-02.md) | [101-150](./part-03.md) | [151-200](./part-04.md) | [201-218](./part-05.md)

*本日报由 AI 自动生成，数据来源：[arXiv.org](https://arxiv.org)*
